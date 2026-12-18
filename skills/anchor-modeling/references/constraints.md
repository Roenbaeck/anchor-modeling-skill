# Constraints beyond the keys

Load this when the user states a rule that the model should enforce: "names are unique", "no two performances on the same stage on the same day", "a customer must not...", or asks how to validate data. The principle is the author's (*Sources* at the end). His original trigger checks the inserted boundary. The interval adaptations below handle backfills and have not been run on SQL Server or PostgreSQL.

## What the generated model already enforces

Do not rebuild these:

- **Identity and shape:** primary keys (an anchor's identity; an attribute's owner, plus the changing time if historized; a tie's identifiers, plus the changing time), foreign keys to anchors, knots and nexuses, no NULLs, a knot's values unique. Where a database keeps keys as metadata only (`targets.md`), the integrity checks and the loads' own filters stand in for them.
- **Versions, with triggers where the database has them:** a row that is already there is not stored again, another value at a time that already has one is a contradiction, and a value that repeats the one before it is skipped (idempotent) or refused (restatement), as the model says.
- **How many:** a tie's identifiers say how many of each can relate at the same time. A tie's `<constraint>` elements say more, but nothing enforces them yet (*A rule about a tie, in the model*).

What is left is the user's own rules: a value that must be unique across things, a combination that must not repeat, a range, a rule that spans several tables.

## The principle

When a rule applies **in every time slice**, verify it over the versions in effect, not the physical rows in isolation. Uniqueness now, in every slice, and across all history are different rules. So:

- **Do not use a CHECK constraint or a unique index** for a rule over a historized value. They see rows, not slices, and checking every time point that exists is a very large number of checks.
- **Check the affected intervals or all their change boundaries.** The relevant interval starts at the inserted `ChangedAt` and ends just before the next version for that owner starts. A check only at the inserted time misses a conflict that begins later inside that interval. Cover all writes that can break the rule, including any maintenance that changes or removes existing versions. Serialize writes affecting the rule, or use an isolation/locking strategy that also prevents two concurrent batches from passing separately and conflicting together.
- **In bi, scope the rule on both changing and assertion time; in crt, also by positor or by an explicit policy for combining positors.** Inspect the time-traveling perspective (`t`). Do not reuse the uni check on raw assertions.
- **A non-historized construct has no slices:** read the table or the latest view and leave the time out.

## Pattern 1: a value that must be unique (SQL Server)

The author's example is that no two stages share a name. This uni-temporal adaptation checks the affected intervals after a set of inserts, assuming existing `(stage, ChangedAt)` keys are enforced, existing history passed the rule, and the writer is serialized as above. Each name holds on `[ChangedAt, next ChangedAt)`; an absent next version means open-ended.

```sql
CREATE TRIGGER uq_ST_NAM_Stage_Name
ON [dbo].[ST_NAM_Stage_Name]
AFTER INSERT
AS
IF EXISTS (
    SELECT 1
    FROM inserted i
    JOIN [dbo].[ST_NAM_Stage_Name] o
      ON o.ST_NAM_Stage_Name = i.ST_NAM_Stage_Name
     AND o.ST_NAM_ST_ID <> i.ST_NAM_ST_ID
    CROSS APPLY (
        SELECT MIN(n.ST_NAM_ChangedAt) AS ends_at
        FROM [dbo].[ST_NAM_Stage_Name] n
        WHERE n.ST_NAM_ST_ID = i.ST_NAM_ST_ID
          AND n.ST_NAM_ChangedAt > i.ST_NAM_ChangedAt
    ) ie
    CROSS APPLY (
        SELECT MIN(n.ST_NAM_ChangedAt) AS ends_at
        FROM [dbo].[ST_NAM_Stage_Name] n
        WHERE n.ST_NAM_ST_ID = o.ST_NAM_ST_ID
          AND n.ST_NAM_ChangedAt > o.ST_NAM_ChangedAt
    ) oe
    WHERE (ie.ends_at IS NULL OR o.ST_NAM_ChangedAt < ie.ends_at)
      AND (oe.ends_at IS NULL OR i.ST_NAM_ChangedAt < oe.ends_at)
)
BEGIN
    DECLARE @msg varchar(2047) = 'Duplicate stage name found.';
    RAISERROR (@msg, 16, 1);
    ROLLBACK TRANSACTION;
    RETURN;
END;
```

## Pattern 2: a rule across a tie

*No two performances on the same stage on the same day.* The date is an attribute of the performance and the stage is on a tie (`PE_wasHeld_ST_at`). Join performances by stage and day, using the agreed business calendar. If the date or stage assignment is historized, intersect the versions for both before testing for overlap with another performance; neither the latest values nor a single inserted timestamp suffices. Make the rule independent of the order of loading in one of two ways:

1. **Load in this order:** create the identities of the performances, fill the tie, then fill the attributes. The trigger on the attribute then finds the tie. Wrap the steps in **one transaction**, so that a failure leaves what was there before.
2. **Or put a second trigger on the tie**, which joins the date attribute and checks the same thing. If the attributes arrive first, their trigger finds no tie and passes; the tie's trigger catches it.

## The same rule in other databases

- **PostgreSQL** (not run): a statement-level AFTER INSERT trigger with a transition table and the same interval check:

  ```sql
  CREATE FUNCTION uq_ST_NAM_Stage_Name() RETURNS trigger AS $$
  BEGIN
      IF EXISTS (
          SELECT 1
          FROM inserted i
          JOIN "ST_NAM_Stage_Name" o
            ON o."ST_NAM_Stage_Name" = i."ST_NAM_Stage_Name"
           AND o."ST_NAM_ST_ID" <> i."ST_NAM_ST_ID"
          CROSS JOIN LATERAL (
              SELECT MIN(n."ST_NAM_ChangedAt") AS ends_at
              FROM "ST_NAM_Stage_Name" n
              WHERE n."ST_NAM_ST_ID" = i."ST_NAM_ST_ID"
                AND n."ST_NAM_ChangedAt" > i."ST_NAM_ChangedAt"
          ) ie
          CROSS JOIN LATERAL (
              SELECT MIN(n."ST_NAM_ChangedAt") AS ends_at
              FROM "ST_NAM_Stage_Name" n
              WHERE n."ST_NAM_ST_ID" = o."ST_NAM_ST_ID"
                AND n."ST_NAM_ChangedAt" > o."ST_NAM_ChangedAt"
          ) oe
          WHERE (ie.ends_at IS NULL OR o."ST_NAM_ChangedAt" < ie.ends_at)
            AND (oe.ends_at IS NULL OR i."ST_NAM_ChangedAt" < oe.ends_at)
      ) THEN RAISE EXCEPTION 'Duplicate stage name found.'; END IF;
      RETURN NULL;
  END $$ LANGUAGE plpgsql;
  CREATE TRIGGER "uq_ST_NAM_Stage_Name" AFTER INSERT ON "ST_NAM_Stage_Name"
  REFERENCING NEW TABLE AS inserted FOR EACH STATEMENT EXECUTE FUNCTION uq_ST_NAM_Stage_Name();
  ```

- **Oracle** (not run): a row-level trigger cannot read its own table (ORA-04091). Put the check in the `AFTER STATEMENT` section of a compound trigger, which collects the inserted keys in `AFTER EACH ROW`.
- **Snowflake, BigQuery, Vertica, StarRocks and any database without triggers on tables:** nothing stops the insert, so the same rule becomes a **violation query** that the load runs after every batch (the way the generated integrity checks work) and treats as a failure. It needs no point-in-time function, which not every database can call with a column as its argument. For uniqueness of an attribute `A` of `owner`, with changing time `t` (checked on Snowflake on a small example, where it found exactly the conflicts that were there, including a value taken by two owners after one of them had changed it, and not a value reused after it had stopped being in effect):

  ```sql
  SELECT i.owner, o.owner AS other_owner, i.value, i.t
  FROM   attr i
  JOIN   attr o ON o.value = i.value AND o.owner <> i.owner AND o.t <= i.t
  WHERE  NOT EXISTS (SELECT 1 FROM attr n WHERE n.owner = o.owner AND n.t > o.t AND n.t <= i.t)  -- o's version is in effect at i.t
  ```

  This scans the starts of **all** versions, not just inserted rows: an overlap starts at one version's boundary. A row is a violation: two different owners have the value at the same time. A rule over a non-historized attribute needs only the stored values: `GROUP BY value HAVING COUNT(DISTINCT owner) > 1`.

## A rule about a tie, in the model

A rule about how many of some roles of one tie go with its other roles can also be written into the model, as a `<constraint>` of the tie, after its roles (Anchor Modeler 1.0.13 and later). Such a rule may be a key besides the identifiers, a role that the others decide, or at most n of something. In a timetable, the identifiers say that a room in a time slot has one lecturer. The constraint says that a lecturer is in one room in a time slot:

```xml
<tie timeRange="datetime">
  <role role="teaches" type="LE" identifier="false"/>
  <role role="in" type="RO" identifier="true"/>
  <role role="at" type="TS" identifier="true"/>
  <constraint rule="{({teaches, at}, 1, *), (in, 1, 1)}">
    <description>A lecturer is in one room in a time slot.</description>
  </constraint>
  <metadata capsule="public"/>
</tie>
```

- **The notation** (the Anchor repository, `docs/CONSTRAINTS.md`) is a set of two or more terms, `(roles, least, most)`. The roles of a term are one role, or several in braces: `{teaches, at}`. `*` is any number. For each term, each combination of the constraint's other roles occurs with between *least* and *most* combinations of the term's roles, among the rows of the tie. In a historized tie, this holds at every time. A least of 0 says the same as 1. The terms have no role in common. A role is named as the drawing names it (`in`), or by its type and name (`LE teaches`) when two roles of the tie have the same name.
- **A key:** the roles K of a tie with the roles T are a key when `{(K, 1, *), (T - K, 1, 1)}`. A term with most 1 in a constraint that leaves out some roles of the tie is a dependency within the tie: the tie then holds two facts and could be split. Raise that with the user as a question about the model (`modeling-practice.md`).
- **What reads it.** The generator checks how the rule is written (`model-xml.md`) and generates nothing while it is wrong. The generated script ends with a comment, `CONSTRAINTS THAT ARE NOT CHECKED`, that lists every constraint of the model. The modeler shows the number of a tie's constraints on the tie, and says each in words.
- **Nothing checks the data yet.** The `<constraint>` keeps the rule with the model; the check is still a script of its own, as above. For a key of a historized tie on SQL Server, `docs/TIE-KEYS.md` in the Anchor repository has a trigger (`kt_<tie>`) that was tested on SQL Server 2014. The document lists the cases the trigger must refuse and let in. The trigger takes a lock, so that two loads cannot pass separately and conflict together.
- **Keep it in the model.** An Anchor Modeler before 1.0.13 drops `<constraint>` when it saves the model, and a generator built before it neither checks the rule nor lists it. After the model has been through another tool, check that the elements are still there.
- **Only this form is understood.** Other forms, each beginning with a word (`irreflexive (mentors, mentoredBy)`), are sketched in `docs/CONSTRAINTS.md` but not designed. Such a rule is kept as written, passes the check, and is listed as not checked, but no tool knows what it means. Write a rule of another shape in the tie's description and as a check script instead.

## How to add a rule

1. **Ask what the rule means in time**, in the user's words, with the case that must fail: "Can two stages have the same name at the same time? Can a stage that was closed give its name to a new one?" A rule that holds only *now* and a rule that holds *in every slice* are different, and the second is stricter.
2. **Choose the mechanism** from the database: trigger, compound trigger or violation query, as above. Say which one and why.
3. **When the rule is about the roles of one tie, also write it into the model** as a `<constraint>` (above), and generate again to see that the model still passes. The constraint records the rule; it does not replace the check.
4. **Keep the rule's SQL in its own file next to the model XML, not in the generated script**, named for what it enforces (`uq_...`). Generated SQL is never edited (`SKILL.md`), and the generator does not check the rule, so the check survives regeneration only if it is a separate script. Run it after the model's script, and again after a change that recreates the tables it sits on.
5. **Test normal use, an equal-start conflict, a backfill whose conflict starts later, and reuse at the preceding interval's exclusive end.** For the backfill, first store `Orion` for stage B at time 20; then insert `Orion` for stage A at time 10. The rule must flag the overlap beginning at 20.
6. **Rules of other shapes** (a value range, a value that must exist, a rule over several tables) may need different checks: a row-local `CHECK` can enforce a value range; a temporal rule spanning rows needs interval or boundary logic. Test the actual rule before deploying.

## Sources

*Implementing constraints* (`https://www.anchormodeling.com/implementing-constraints/`, with its script), *Modified Trigger Logic* (AFTER triggers instead of CHECK constraints for version rules), *Temporal Entity Integrity*.
