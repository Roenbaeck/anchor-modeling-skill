# The databases

What differs between databases, and what has been run. Load this as soon as the database is known. The facts are those of the Anchor repository at the commit in `AnchorGenerator.version`; its `docs/ANCHOR.md` (*Generated objects and naming*, *Loading through the latest views*, *Keys and identifiers*, and a section on each database) has the rules in full.

## What each database has

| | SQL Server | Snowflake | PostgreSQL | Vertica | BigQuery | Oracle | StarRocks |
|---|---|---|---|---|---|---|---|
| Generator file in `generators/` | yes | yes | yes | yes | yes | yes | yes |
| Temporalizations | uni, bi, crt | uni, bi, crt | uni, bi, crt | uni, bi, crt | uni, bi, crt | uni, bi, crt | uni, bi, crt |
| Perspectives | `l` `p` `n` `d` (and `t`, time traveling, in bi and crt) | the same | the same | `l` and `n` only; no function returns a table, so rewinders are views | the same as Snowflake, with table functions | the same as PostgreSQL; `p`, `d` and the keys are SQL table macros (19.7 or later), and the latest and now ones are views | the same as Snowflake, all **views**: one that takes a time reads it from a session variable (see *StarRocks* below) |
| Triggers on the latest views (load with `INSERT`/`UPDATE`/`DELETE`) | yes, all three | none | yes, all three (row-level) | none | none | yes, all three (`INSTEAD OF`, per row); the rules of attributes and ties are in procedures `ip_<name>`, because a row trigger cannot read its own table in Oracle | none |
| Primary and foreign keys enforced | yes | **no**: declared `RELY`, metadata only | yes | not run | **no**: `NOT ENFORCED`; no unique constraints either | yes | primary keys **replace** (a row with a key that is there already replaces it, without an error); unique and foreign keys **no**: table properties that the optimizer trusts |
| Integrity checks (views over what the keys do not enforce) | not needed: keys and triggers enforce | `IntegrityViolations` and an `ic_` view per table | not needed: keys and triggers enforce | none | `IntegrityViolations` and an `ic_` view per table | not needed: keys and triggers enforce | `IntegrityViolations` and an `ic_` view per table |
| Natural key views (`key_`, `pkey_`, `ic_key_`) | yes, with key tables | yes | yes, no key tables | no | yes | yes, no key tables | yes (`pkey_` reads `@changingTimepoint`) |
| Equivalence (uni) | yes | yes | yes | no | no | no | no |
| Encryption groups (uni) | yes | no | no | no | no | no | no |
| Generated and **run on a real server** | yes (all models deployed, trigger, key and perspective tests) | yes (account, same tests) | yes (PostgreSQL 16, same tests) | **no**: generated and linted | **no**: generated and linted | **no**: generated, parsed with a PL/SQL grammar and cross-checked, never run | yes (StarRocks 4.1.8: all models deployed, the perspective, key and integrity tests of Snowflake) |

## Names, types and quoting

| | SQL Server | Snowflake | PostgreSQL | Vertica | BigQuery | Oracle | StarRocks |
|---|---|---|---|---|---|---|---|
| Default schema (`encapsulation`) | `dbo` | `public` | `public` | `public` | `public` (a dataset) | none: a schema is a user; `public` (or none) stands for the schema the script is run in | `public`, a database: StarRocks has no schemas, so each capsule is a database |
| Names written | `[name]` | `"name"`, case sensitive; the schema is not quoted | `"name"`, case sensitive; at most **63 bytes** (the generator keeps within it) | `"name"` | `` `name` ``; table names are case sensitive | not quoted, so the case does not matter (Oracle folds to upper case); at most 128 bytes, and not starting with `_` (the table of positors is `Positor_`) | `` `name` ``; table names are case sensitive, column names are not; a database name is letters A-Z, digits and `_` |
| Integer identities | `tinyint`, `smallint`, `int`, `bigint` | `int` (all integer types are `NUMBER(38,0)`) | `smallint`, `integer`, `bigint` | `integer` | `int64` | `number(n)` | `smallint`, `int`, `bigint` |
| Time stamps (`chronon`, `timeRange`) | `datetime2` | `timestamp_ntz(9)` | `timestamp` | `timestamp(9)` / `timestamp` | `datetime` | `timestamp(9)` / `timestamp` | `datetime` |
| Text | `varchar(n)`, `nvarchar(n)` | `varchar(n)` | `varchar(n)`, `text` | `varchar(n)` | `string(n)`, `string` | `varchar2(n)`, `nvarchar2(n)`, `clob` | `varchar(n)`, n in bytes (UTF-8) |
| *Now* (`now`) | `sysdatetime()` | `sysdate()` | `current_timestamp` | `current_timestamp` | `current_datetime()` | `current_timestamp` | `utc_timestamp()` |
| Ids | `IDENTITY(1,1)` columns | sequence default | sequence default | sequence default | **none: the load gives every id** | sequence default | **none: the load gives every id** |
| Comments | extended properties | `COMMENT` | `COMMENT ON` | `COMMENT ON` | `OPTIONS(description=...)` | `COMMENT ON` | `COMMENT` in `CREATE TABLE` |

**Time zone.** *Now* decides what the now perspectives show and the default of a changing time, so it should be UTC like the data. `sysdate()` in Snowflake is UTC, and so are `current_datetime()` in BigQuery and `utc_timestamp()` in StarRocks. `sysdatetime()` is the **server's local time** in SQL Server (`sysutcdatetime()` is UTC), and `current_timestamp` cast to a `timestamp` is the **session's** local time in PostgreSQL and Vertica. If the model must be UTC, ask the user, and change `now` in the metadata (or fix the time zone of the database) before generating. The generator does not decide it.

To write a type for another database, `AnchorGenerator.defaults()` shows the database's choices for identities, time stamps and *now*.

## How each database loads

- **SQL Server and PostgreSQL** have triggers on the latest views of anchors, nexuses and ties, so data can be loaded with plain `INSERT`, `UPDATE` and `DELETE` against `l...` views, and every statement is turned into new rows (`loading.md`). A load may also insert straight into the tables; the triggers on the attribute and tie tables of the uni-temporal model reject a contradiction or a restatement the model forbids. PostgreSQL's triggers run for each row and see that a column has another value than before, not what the `SET` list was.
- **Snowflake, Vertica, BigQuery, StarRocks and any database without triggers** load into the tables (`loading.md`). On standard Snowflake tables, `NOT NULL` and `CHECK` are enforced, but PK/UNIQUE/FK are not. BigQuery declares its keys `NOT ENFORCED`. Validate sources and check `IntegrityViolations` before publishing. BigQuery and StarRocks have no sequences, so the load draws IDs itself (the maximum so far plus a row number with one writer, or a key it can derive); see `loading.md`.
- **StarRocks** tables are Primary Key tables: an insert of a key that is there already **replaces the row** without an error, so a load that repeats a batch is idempotent, but a load that gives two rows the same key keeps only one of them, silently. The unique and foreign keys are declared and not enforced, and the optimizer trusts them: a knot value stored twice gives wrong results in queries, not an error. Run `IntegrityViolations` after every load.

## StarRocks

StarRocks has no function that returns a table, so every perspective is a view, and one that takes a time reads it from a user variable of the session, which a view reads when it is queried. The variables have the names of the arguments on Snowflake:

```sql
SET @changingTimepoint = '2024-06-01 00:00:00';
SELECT * FROM pAC_Actor;                          -- point in time; also the rewinders r... and the keys pkey_...
SET @intervalStart = '2024-01-01', @intervalEnd = '2024-12-31', @selection = 'NAM PLV';
SELECT * FROM dAC_Actor;                          -- difference; @selection NULL for every attribute
SET @positor = 0, @changingTimepoint = '2024-06-01', @positingTimepoint = '2024-07-01', @assertion = '+';
SELECT * FROM tAC_Actor;                          -- time traveling (bi, crt); @positor and @assertion in crt only
```

A variable that is not set is NULL: a point-in-time perspective then has no value of a historized attribute, and a difference perspective no row. In crt the latest, point-in-time and now perspectives show every positor in the table `_Positor` (positor 0 is there from the start); add a positor to it to see its view.

**Table pruning** (leaving out the joins of a perspective that a query does not use) is off by default in StarRocks. Turn it on for every session, or set it in the session that queries:

```sql
SET GLOBAL enable_rbo_table_prune = true;
SET GLOBAL enable_cbo_table_prune = true;
```

Every table of an anchor (its attributes, and in bi and crt their posit tables) is hashed on the anchor's identity into the same number of buckets, in one colocation group, so its joins are made where the rows are; a tie is placed by its first anchor or nexus role, and a knot is sent whole to every node. The number of buckets is the model's `buckets` setting, 8 without one (the modeler has no field for it yet; write `buckets="16"` on the `<metadata>` element of the model by hand). Run a script with the MySQL client, since StarRocks's HTTP SQL API runs only queries. The tested version is 4.1.8; versions before 4.1.9 (and 4.0.18) fail in the optimizer on a filter that compares an expression of columns of both sides of a join with a constant, with table pruning on (StarRocks issue 82546): turn `enable_rbo_table_prune` off for such a query.

## Other databases

For MySQL and MariaDB, Redshift, Databricks, DuckDB, Db2, Teradata and the rest there is no generator at all. What to do:

1. For a uni-temporal model use `by-hand.md`, and take the dialect from the database's own documentation: the types, `IF NOT EXISTS`, identity or sequences, how a perspective that takes a time (a table function) is written, `COMMENT`.
2. For bi and crt, generate with the closest file and adapt the script by hand only if the user accepts that it is untested: **PostgreSQL's** for a database with enforced keys, sequences or identity and table functions; **Snowflake's** or **BigQuery's** for a cloud warehouse that keeps keys as metadata (BigQuery's when there are no sequences either); **StarRocks's** for a massively parallel database without table functions or sequences that speaks MySQL (Apache Doris, from which StarRocks was forked, is the nearest). Change the types and the functions that differ, and keep to the generator's names. Say it plainly: a hand-adapted script has not been run by anyone yet.
3. Always show the user what you changed, and run the script in an empty schema first.

## What has not been run

Vertica, BigQuery and Oracle output has never been run on a server (Oracle's has been parsed with a PL/SQL grammar and cross-checked, which finds typos and wrong names but not what the server rejects); Snowflake's showed what that finds (statements that a server rejects although they look right). If the user's database is one of those, say so before running the script, run it in a scratch schema, and expect to report what the server rejects at `https://github.com/Roenbaeck/anchor/issues`.
