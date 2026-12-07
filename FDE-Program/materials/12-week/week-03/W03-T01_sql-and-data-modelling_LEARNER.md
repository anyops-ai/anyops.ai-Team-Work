# SQL and data modelling
> Week 3 · Topic W03-T01 · Read before Monday 09:00 and again after the lab · About 45 min to read

## What you will learn
- How to turn a business description into tables, primary keys and foreign keys.
- How to make the database enforce business rules (`NOT NULL`, `CHECK`, `UNIQUE`, foreign keys, and one exclusion constraint), and why that beats checking only in application code.
- What "normalised" means in practice, and when to stop.
- How to write a versioned, re-runnable migration and what happens when one fails.
- How to write reporting queries: joins, anti-joins, `GROUP BY`, a few window functions, and date bucketing without time zone surprises.
- What an index is, what it costs, and how to see whether a query uses one.

## Why this matters for a Forward Deployed Engineer
At Kestrel Freight, supervisors retype delivery-exception notes into a shared spreadsheet. Nothing in a spreadsheet stops a status being typed three different ways, a date being entered as text, or the same exception appearing twice. When the Monday on-time KPI comes out wrong, nobody can say which rows to trust. An FDE who walks into that room needs to do one thing early: move the data into a structure that refuses nonsense. A schema with constraints is the cheapest, most durable fix for "the data is dirty", because it works for every program that writes to it, not just the one you wrote today. This chapter teaches that skill on a different domain, a small clinic booking system, so you can practise the ideas without touching the lab's answers.

## Before you start
- You can read basic SQL (`SELECT ... FROM ... WHERE`). If not, spend 20 minutes on any beginner tutorial first.
- You can use a terminal (W01-T02) and have access to a Postgres database (the lab environment or a local container). You need to be able to run `psql` against a throwaway database.
- All SQL here was **tested locally** on PostgreSQL 15.15 unless marked `illustrative`. Postgres is the engine you will meet on RDS in the next topic (W03-T02). Other engines differ in details (for example, SQLite has no `timestamptz` and no exclusion constraints).

## 1. Tables, rows and types: a schema is a contract
A relational database stores data in **tables**. A table has **columns**, each with a **type**, and **rows**, each of which records one fact. The set of tables, columns, types and rules is the **schema**. The schema is a contract: it says what data is allowed to exist.

Why bother with types? Because a `date` column cannot hold the text `"next Tuesday"`, and a `timestamptz` column cannot hold two different readings of the same moment. Every rule you move from convention ("we always type the status in lower case") into the schema is one fewer thing to review by eye.

A **transaction** is a group of statements that succeed or fail together. Postgres runs each single statement in its own transaction; you open a larger one with `BEGIN` and close it with `COMMIT` (keep the changes) or `ROLLBACK` (discard them). Migrations rely on this (section 6).

Our running example is a clinic. Three things matter: patients, clinicians (the people who see patients) and appointments. An appointment links one patient to one clinician for a time range.

```text
patient 1 ----< appointment >---- 1 clinician
  (one patient has many appointments; one clinician has many appointments)
```

## 2. Keys and relationships
A **primary key** (PK) is a column (or columns) that identifies each row uniquely. It is `UNIQUE` and `NOT NULL`, and a table has at most one.

A **foreign key** (FK) is a column whose values must match the primary key of a row in another table. The database refuses to store an appointment for a patient who does not exist.

Two common PK styles:
- **Surrogate key**: a number the database invents, such as `patient_id integer GENERATED ALWAYS AS IDENTITY`. It never changes, so references stay valid.
- **Natural key**: a real-world value such as an email address. Real-world values change (people change email), and every table that references it would need updating. Keep natural identifiers as `UNIQUE` columns instead and use a surrogate PK.

**Cardinality** describes how many rows relate. Patient to appointments is one-to-many: the foreign key goes on the "many" side (`appointment.patient_id`). A many-to-many relationship (a clinic where each clinician works in several locations, and each location has several clinicians) needs a **join table** holding two foreign keys, one for each side. You never store a list in one cell.

### What happens when you delete a referenced row
By default, Postgres refuses to delete a row that another row still points at. You can change this per foreign key with `ON DELETE`:

| Option | Effect (from the PostgreSQL manual) |
|---|---|
| `NO ACTION` (the default) | The delete is refused if the reference would be left dangling; the check can be deferred. |
| `RESTRICT` | Refuses the delete; cannot be deferred. |
| `CASCADE` | Deletes the referencing rows too. |
| `SET NULL` / `SET DEFAULT` | Sets the referencing column to NULL or its default. |

`CASCADE` is convenient and dangerous: deleting one patient silently deletes their whole appointment history. For records that matter (appointments, payments, exceptions), prefer the default and mark rows as inactive or cancelled instead of deleting. Here is `CASCADE` on a throwaway table (tested locally):

```sql
BEGIN;
CREATE TEMP TABLE parent(id int primary key);
CREATE TEMP TABLE child(id int, pid int REFERENCES parent(id) ON DELETE CASCADE);
INSERT INTO parent VALUES (1);
INSERT INTO child VALUES (10,1),(11,1);
DELETE FROM parent WHERE id = 1;
SELECT count(*) AS children_left FROM child;   -- 0: both children vanished
ROLLBACK;
```

## 3. Constraints are business rules
A **constraint** is a rule the database checks on every insert and update. The business rules for our clinic, in plain English:

1. Every patient has a name, a unique email and a birth date that is not in the future.
2. Every appointment belongs to a real patient and a real clinician.
3. An appointment must end after it starts.
4. An appointment status is one of: booked, attended, cancelled, no_show.
5. One clinician cannot have two overlapping appointments (cancelled ones do not count).

Each rule becomes one line of schema. This is migration 001 (tested locally; the `btree_gist` extension ships with standard Postgres builds but must be allowed on your server; on RDS see the note in section 6):

```sql
-- 001_create_core_tables.sql
CREATE EXTENSION IF NOT EXISTS btree_gist;

CREATE TABLE IF NOT EXISTS clinician (
    clinician_id  integer GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    full_name     text NOT NULL CHECK (length(trim(full_name)) > 0),
    specialty     text NOT NULL
);

CREATE TABLE IF NOT EXISTS patient (
    patient_id    integer GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    full_name     text NOT NULL CHECK (length(trim(full_name)) > 0),
    email         text NOT NULL UNIQUE,
    date_of_birth date NOT NULL CHECK (date_of_birth <= CURRENT_DATE)
);

CREATE TABLE IF NOT EXISTS appointment (
    appointment_id integer GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    patient_id     integer NOT NULL REFERENCES patient (patient_id),
    clinician_id   integer NOT NULL REFERENCES clinician (clinician_id),
    starts_at      timestamptz NOT NULL,
    ends_at        timestamptz NOT NULL,
    status         text NOT NULL DEFAULT 'booked'
                   CHECK (status IN ('booked', 'attended', 'cancelled', 'no_show')),
    CONSTRAINT appointment_ends_after_start CHECK (ends_at > starts_at),
    CONSTRAINT appointment_no_double_booking
        EXCLUDE USING gist (clinician_id WITH =, tstzrange(starts_at, ends_at) WITH &&)
        WHERE (status <> 'cancelled')
);
```

Notice: rules 1 to 4 are one line each. Rule 5 (no overlap) uses an **exclusion constraint**: "for any two rows, the clinician must differ or the time ranges must not overlap". That is a Postgres feature (listed in the manual as `EXCLUDE`); you will not need it often, but it shows how far a database can go. Without it, rule 5 is a check-then-insert race in application code: two requests both see an empty slot and both insert.

### Seeing the rules work
Load a small fixture (tested locally):

```sql
INSERT INTO clinician (full_name, specialty) VALUES
 ('Dr Amara Okafor','general'), ('Dr Ben Lindqvist','physio'), ('Dr Chen Wei','general');
INSERT INTO patient (full_name, email, date_of_birth) VALUES
 ('Ana Silva','ana@example.com','1990-04-02'),
 ('Bo Larsen','bo@example.com','1985-11-23'),
 ('Cleo Dube','cleo@example.com','2001-07-15'),
 ('Dev Patel','dev@example.com','1978-01-30');
INSERT INTO appointment (patient_id, clinician_id, starts_at, ends_at, status) VALUES
 (1,1,'2026-03-02 09:00+00','2026-03-02 09:30+00','attended'),
 (2,1,'2026-03-02 09:30+00','2026-03-02 10:00+00','attended'),
 (1,2,'2026-03-03 14:00+00','2026-03-03 14:45+00','no_show'),
 (3,1,'2026-03-09 09:00+00','2026-03-09 09:30+00','attended'),
 (1,1,'2026-03-16 09:00+00','2026-03-16 09:30+00','cancelled'),
 (2,3,'2026-03-16 11:00+00','2026-03-16 11:30+00','attended'),
 (1,3,'2026-03-30 11:00+00','2026-03-30 11:30+00','booked'),
 (3,2,'2026-04-06 15:00+00','2026-04-06 15:45+00','booked');
```

Now break each rule. Real output from PostgreSQL 15 (trimmed to the first two lines of each error; your clock-based fields may differ):

```text
-- duplicate email
ERROR:  duplicate key value violates unique constraint "patient_email_key"
DETAIL:  Key (email)=(ana@example.com) already exists.

-- ends before it starts
ERROR:  new row for relation "appointment" violates check constraint "appointment_ends_after_start"

-- overlaps Dr Okafor's 09:00-09:30 slot
ERROR:  conflicting key value violates exclusion constraint "appointment_no_double_booking"

-- unknown status 'done'
ERROR:  new row for relation "appointment" violates check constraint "appointment_status_check"

-- patient 99 does not exist
ERROR:  insert or update on table "appointment" violates foreign key constraint "appointment_patient_id_fkey"
DETAIL:  Key (patient_id)=(99) is not present in table "patient".

-- delete a patient who has appointments
ERROR:  update or delete on table "patient" violates foreign key constraint "appointment_patient_id_fkey" on table "appointment"
DETAIL:  Key (patient_id)=(1) is still referenced from table "appointment".
```

**What to notice**
- The constraint name appears in the error. `appointment_ends_after_start` tells a developer (or a log reader at 02:00) exactly what went wrong. Name your constraints.
- Failed inserts still consume identity numbers. After the failed attempts above, the next appointment got an id larger than 9. Gaps in surrogate ids are normal. Never build logic that assumes ids are consecutive.
- A new row that "bounces" never reaches the table, so there is nothing to clean up.

### `CHECK` and NULL: a trap
The manual says a `CHECK` is satisfied if the expression is true **or null**. So `CHECK (price > 0)` on a nullable column accepts NULL. Where a value is required, add `NOT NULL` as well. In SQL, `NULL = NULL` is not true; use `IS NULL`:

```sql
SELECT 1 WHERE NULL = NULL;        -- 0 rows
SELECT (NULL IS NULL) AS is_null;  -- t
```

### Why not just check in the application?
Application checks still matter: they produce friendly messages and avoid a round trip. But they are not enough because:
- Many writers exist: the web app, an import script, a data fix someone types into `psql`, and the next service built next year. Each would have to repeat every rule, perfectly.
- Concurrency: two requests can both pass the same check and both write. A constraint is checked atomically by the database.
- Time: the rule outlives the code that first enforced it.

The practical pattern is **both**: validate in the application for user experience, and enforce in the database for truth. When a database constraint fires, that is a bug report about the application, not something to hide.

## 4. Normalisation: one fact, one place
Imagine the appointment table was a spreadsheet export (`illustrative`):

```text
appointment_id | patient_name | patient_email   | clinician_name   | clinician_specialty | starts_at
1              | Ana Silva    | ana@example.com | Dr Amara Okafor  | general             | ...
2              | Bo Larsen    | bo@example.com  | Dr Amara Okafor  | general             | ...
3              | Ana Silva    | ana@exmaple.com | Dr Ben Lindqvist | physio              | ...
```

Three problems follow, all with the same root cause: facts are repeated.
- **Update anomaly**: Dr Okafor changes her name. You must update every row, and if you miss one, the data disagrees with itself.
- **Insert anomaly**: you cannot record a new clinician until she has an appointment.
- **Inconsistency**: row 3 spells Ana's email differently (a typo). Which is right?

**Normalisation** means arranging tables so each fact is stored once and referenced by key. In practice:
1. Each column holds one value (no lists in a cell).
2. Every non-key column depends on the whole key (in our design, an appointment's `status` depends on the appointment, not on the patient).
3. Non-key columns depend only on the key, not on each other (the clinician's specialty belongs on `clinician`, not on `appointment`).

That is "third normal form" in plain words. For most business systems, stop there. You **denormalise on purpose** only when you can state a reason (a reporting table rebuilt nightly, a snapshot of the price at the time of sale, which is a different fact from the current price). Do not memorise normal-form proofs; do ask "if this changes, how many places do I edit?"

## 5. Reporting queries
A **reporting query** answers a business question from many rows. All queries below were run against the fixture above, with the session time zone set to UTC so output is predictable: `SET timezone = 'UTC';`.

### 5.1 Joins
An **inner join** keeps only rows that match on both sides:

```sql
SELECT a.appointment_id, p.full_name AS patient, c.full_name AS clinician, a.starts_at, a.status
FROM appointment a
JOIN patient p   ON p.patient_id   = a.patient_id
JOIN clinician c ON c.clinician_id = a.clinician_id
WHERE a.starts_at >= '2026-03-01' AND a.starts_at < '2026-03-10'
ORDER BY a.starts_at;
```
```text
 appointment_id |  patient  |    clinician     |       starts_at        |  status
----------------+-----------+------------------+------------------------+----------
              1 | Ana Silva | Dr Amara Okafor  | 2026-03-02 09:00:00+00 | attended
              2 | Bo Larsen | Dr Amara Okafor  | 2026-03-02 09:30:00+00 | attended
              3 | Ana Silva | Dr Ben Lindqvist | 2026-03-03 14:00:00+00 | no_show
              4 | Cleo Dube | Dr Amara Okafor  | 2026-03-09 09:00:00+00 | attended
```

Note the date range: `>= start AND < next_start`. This **half-open range** has no gap and no double-counting at the boundary, and works for both dates and timestamps. Avoid `BETWEEN` for timestamps.

A **left join** keeps every row from the left table and fills the right side with NULL when nothing matches. That enables the **anti-join**: "which patients have no attended appointment?"

```sql
SELECT p.full_name
FROM patient p
LEFT JOIN appointment a ON a.patient_id = p.patient_id AND a.status = 'attended'
WHERE a.appointment_id IS NULL;
```
```text
 full_name
-----------
 Dev Patel
```

**Where a condition goes matters.** Put a filter on the right-hand table in `ON`, not `WHERE`. Compare (both tested):

```sql
-- WHERE on the right table: unmatched patients are filtered out, so this behaves like an inner join
SELECT p.full_name, count(a.appointment_id) AS attended
FROM patient p LEFT JOIN appointment a ON a.patient_id = p.patient_id
WHERE a.status = 'attended' GROUP BY p.patient_id, p.full_name ORDER BY 1;
-- Ana 1, Bo 2, Cleo 1   (Dev Patel has disappeared)

-- condition in ON: every patient stays
SELECT p.full_name, count(a.appointment_id) AS attended
FROM patient p LEFT JOIN appointment a ON a.patient_id = p.patient_id AND a.status = 'attended'
GROUP BY p.patient_id, p.full_name ORDER BY 1;
-- Ana 1, Bo 2, Cleo 1, Dev 0
```

### 5.2 `GROUP BY`, `HAVING` and conditional counts
`GROUP BY` collapses rows into one row per group, and aggregate functions (`count`, `sum`, `min`, `max`) summarise each group. `HAVING` filters groups after aggregation (`WHERE` filters rows before). `FILTER` counts only some rows:

```sql
SELECT c.full_name,
       count(*)                                        AS total,
       count(*) FILTER (WHERE a.status = 'no_show')    AS no_shows,
       count(*) FILTER (WHERE a.status = 'cancelled')  AS cancelled
FROM clinician c
LEFT JOIN appointment a ON a.clinician_id = c.clinician_id
GROUP BY c.clinician_id, c.full_name
HAVING count(*) >= 1
ORDER BY total DESC, c.full_name;
```
```text
    full_name     | total | no_shows | cancelled
------------------+-------+----------+-----------
 Dr Amara Okafor  |     4 |        0 |         1
 Dr Ben Lindqvist |     2 |        1 |         0
 Dr Chen Wei      |     2 |        0 |         0
```

**The classic wrong-count bug.** `count(*)` counts rows, including the NULL-filled row a left join produces. `count(a.appointment_id)` counts only real matches:

```sql
SELECT c.full_name, count(*) AS wrong, count(a.appointment_id) AS right
FROM clinician c LEFT JOIN appointment a
  ON a.clinician_id = c.clinician_id AND a.status = 'no_show'
GROUP BY c.clinician_id, c.full_name ORDER BY c.full_name;
```
```text
    full_name     | wrong | right
------------------+-------+-------
 Dr Amara Okafor  |     1 |     0
 Dr Ben Lindqvist |     1 |     1
 Dr Chen Wei      |     1 |     0
```
Two of those "1" values are lies. Whenever you count over a left join, count a column from the right side.

### 5.3 Window functions (lightly)
A **window function** computes across a set of rows related to the current row **without collapsing them into one row** (PostgreSQL manual: "the rows retain their separate identities"). `OVER` marks a window function; `PARTITION BY` splits rows into groups; `ORDER BY` orders rows inside each group.

Number each patient's visits and measure the gap since the previous one:

```sql
SELECT p.full_name, a.starts_at::date AS day,
       row_number() OVER (PARTITION BY a.patient_id ORDER BY a.starts_at) AS visit_no,
       a.starts_at::date - lag(a.starts_at::date)
           OVER (PARTITION BY a.patient_id ORDER BY a.starts_at) AS days_since_prev
FROM appointment a JOIN patient p USING (patient_id)
WHERE a.status <> 'cancelled'
ORDER BY p.full_name, a.starts_at;
```
```text
 full_name |    day     | visit_no | days_since_prev
-----------+------------+----------+-----------------
 Ana Silva | 2026-03-02 |        1 |
 Ana Silva | 2026-03-03 |        2 |               1
 Ana Silva | 2026-03-30 |        3 |              27
 Bo Larsen | 2026-03-02 |        1 |
 Bo Larsen | 2026-03-16 |        2 |              14
 Cleo Dube | 2026-03-09 |        1 |
 Cleo Dube | 2026-04-06 |        2 |              28
```

A window over the whole result gives "share of total". Here an aggregate (`sum(count(*))`) is used as a window:

```sql
SELECT c.full_name, count(*) AS n,
       round(100.0 * count(*) / sum(count(*)) OVER (), 1) AS pct_of_all
FROM appointment a JOIN clinician c USING (clinician_id)
GROUP BY c.clinician_id, c.full_name ORDER BY n DESC;
```
```text
    full_name     | n | pct_of_all
------------------+---+------------
 Dr Amara Okafor  | 4 |       50.0
 Dr Ben Lindqvist | 2 |       25.0
 Dr Chen Wei      | 2 |       25.0
```

"Latest row per group" is a very common need. Postgres offers `DISTINCT ON` (a Postgres extension, not standard SQL); the portable alternative is `row_number()` in a subquery and filtering on 1:

```sql
SELECT DISTINCT ON (patient_id) patient_id, starts_at, status
FROM appointment ORDER BY patient_id, starts_at DESC;
```

### 5.4 Dates and time zones
Rules that prevent most date bugs:
1. Store instants as `timestamptz`. Per the PostgreSQL manual, it is stored internally as UTC and converted to the session `TimeZone` for display. The originally supplied zone is not retained.
2. `timestamp` (without time zone) silently ignores any offset you give it. A literal `TIMESTAMP '2004-10-19 10:23:54+02'` is a plain `timestamp` and the `+02` is thrown away.
3. Convert for display with `AT TIME ZONE`:

```sql
SELECT starts_at, starts_at AT TIME ZONE 'America/New_York' AS local_ny
FROM appointment WHERE appointment_id = 1;
```
```text
       starts_at        |      local_ny
------------------------+---------------------
 2026-03-02 09:00:00+00 | 2026-03-02 04:00:00
```

4. Bucket by week with `date_trunc`. **Caution:** for `timestamptz`, `date_trunc` uses the session time zone, so "which week is 23:30 on Sunday" depends on `SET timezone`. For business reports, decide the reporting zone and set it explicitly.

```sql
SELECT date_trunc('week', starts_at)::date AS week_start, count(*) AS appointments
FROM appointment GROUP BY 1 ORDER BY 1;
```
```text
 week_start | appointments
------------+--------------
 2026-03-02 |            3
 2026-03-09 |            1
 2026-03-16 |            2
 2026-03-30 |            1
 2026-04-06 |            1
```

Week 2026-03-23 is missing because no rows fall in it. A chart of this would hide the quiet week. To show zero rows, generate the calendar and left join onto it:

```sql
SELECT w::date AS week_start, count(a.appointment_id) AS appointments
FROM generate_series('2026-03-02'::date, '2026-04-06'::date, interval '1 week') AS w
LEFT JOIN appointment a ON date_trunc('week', a.starts_at) = w
GROUP BY w ORDER BY w;
```
```text
 week_start | appointments
------------+--------------
 2026-03-02 |            3
 2026-03-09 |            1
 2026-03-16 |            2
 2026-03-23 |            0
 2026-03-30 |            1
 2026-04-06 |            1
```
(This worked because the session zone was UTC; in another zone, cast carefully so both sides of the `=` mean the same instant.)

## 6. Migrations: versioned, re-runnable, atomic
A **migration** is a file of SQL that moves the schema from one version to the next. The rules:
1. **Versioned**: files are numbered (`001_...`, `002_...`) and applied in order.
2. **Recorded**: a table (`schema_migrations`) remembers which versions ran, so each runs once.
3. **Atomic**: each migration runs in one transaction; if any statement fails, nothing in that migration is kept.
4. **Immutable**: once applied anywhere, a migration file is never edited. Mistakes are fixed by a new migration.
5. **Re-runnable**: running the whole set again is safe. Two things provide this: the version table (skip what has run) and defensive statements (`IF NOT EXISTS`) inside the files.

Here is a tiny runner (`illustrative` of the idea; real teams use a tool such as Flyway, Alembic or Liquibase, or the framework's own migrator). It was run locally against Postgres 15:

```sh
#!/bin/sh
# usage: runner.sh DBNAME file1.sql file2.sql ...
DB=$1; shift
P="psql -d $DB -v ON_ERROR_STOP=1 -q -t -A"
$P -c "CREATE TABLE IF NOT EXISTS schema_migrations (
         version text PRIMARY KEY, applied_at timestamptz NOT NULL DEFAULT now())"
for f in "$@"; do
  v=$(basename "$f" .sql)
  already=$($P -c "SELECT 1 FROM schema_migrations WHERE version = '$v'")
  if [ -n "$already" ]; then echo "skip   $v"; continue; fi
  echo "apply  $v"
  ( echo "BEGIN;"; cat "$f"; echo "INSERT INTO schema_migrations (version) VALUES ('$v');"; echo "COMMIT;" ) | $P
done
```

First run, then second run (real output):

```text
apply  001_create_core_tables
apply  002_add_appointment_indexes
...
skip   001_create_core_tables
skip   002_add_appointment_indexes
```

### Re-runnable changes to an existing table
Adding a column and a rule to a table that already has data. `ADD COLUMN IF NOT EXISTS` is safe to repeat; `ADD CONSTRAINT` has no `IF NOT EXISTS`, so guard it (tested locally):

```sql
-- 003_add_patient_phone.sql
ALTER TABLE patient ADD COLUMN IF NOT EXISTS phone text;

DO $$
BEGIN
    IF NOT EXISTS (SELECT 1 FROM pg_constraint WHERE conname = 'patient_phone_format') THEN
        ALTER TABLE patient
            ADD CONSTRAINT patient_phone_format
            CHECK (phone IS NULL OR phone ~ '^\+[0-9]{8,15}$');
    END IF;
END $$;
```

Running the body a second time printed only a harmless `NOTICE: column "phone" ... already exists, skipping`, and a bad phone number was rejected:

```text
ERROR:  new row for relation "patient" violates check constraint "patient_phone_format"
```

Adding a constraint to a table that already holds rows checks the existing rows. If old data breaks the rule, the migration fails; you must clean the data first. That is why you add constraints early, when the table is small and clean.

### What a failed migration looks like
A fourth file added a column and then inserted a duplicate email (tested locally). The runner printed `apply  004_broken` followed by the unique-constraint error. Afterwards the new column did not exist and `schema_migrations` had no row for 004, because the whole migration ran inside one transaction that never committed. Fix the file (it was never applied), or add 005 if it had been.

**Notes for real systems**
- Some changes cannot run inside a transaction in Postgres (for example `CREATE INDEX CONCURRENTLY`). Know your tool's rule for those.
- Large tables: adding a column with a default, or a constraint, can lock the table. On production data, plan these changes; do not discover the lock at noon.
- `CREATE EXTENSION btree_gist` may require extra privileges and the extension to be allowed on a managed service. On RDS, check the list of supported extensions for your engine version in the RDS documentation before relying on it [Unverified: RDS extension list not opened].

## 7. Indexes at concept level
An **index** is a separate, sorted structure that lets the database find rows by a column's value without reading the whole table. Without one, the database does a **sequential scan**: read every row.

Costs:
- Each index takes disk space.
- Each insert, update or delete must also update every index on the table.
- More indexes do not mean faster; unused indexes are pure cost.

Facts to carry:
- A `PRIMARY KEY` or `UNIQUE` constraint creates an index automatically (that is how the database enforces it).
- A foreign key does **not** automatically index the referencing column in Postgres. If you often query appointments by patient, or delete patients (which checks appointments), index `appointment.patient_id`. That is what migration 002 did.
- Tiny tables are fast anyway; the planner may ignore an index, correctly.

See it with `EXPLAIN` (tested locally on a temporary table of 200,000 rows):

```sql
EXPLAIN (COSTS OFF) SELECT * FROM big WHERE patient_id = 42;
```
```text
 Seq Scan on big
   Filter: (patient_id = 42)
```
After `CREATE INDEX big_patient_idx ON big (patient_id); ANALYZE big;`:
```text
 Bitmap Heap Scan on big
   Recheck Cond: (patient_id = 42)
   ->  Bitmap Index Scan on big_patient_idx
         Index Cond: (patient_id = 42)
```
The plan changed from reading everything to using the index. `EXPLAIN` shows the plan without running the query; `EXPLAIN ANALYZE` runs it and shows real timings (do not use it on a destructive statement).

## Common mistakes and how to avoid them
- **Rules only in code.** Fix: write the rule as a constraint first; keep the app check for the friendly message.
- **Forgetting `NOT NULL` next to `CHECK`.** NULL passes a `CHECK`.
- **A `WHERE` on the right table of a left join.** Put it in `ON`.
- **`count(*)` over a left join.** Count a right-side column.
- **Using `BETWEEN` with timestamps.** Use `>= start AND < next`.
- **`timestamp` instead of `timestamptz`.** You lose the instant.
- **Editing an applied migration.** Add a new one.
- **Cascade deletes on important records.** Keep the default; mark rows inactive.
- **Building logic on consecutive ids.** Gaps are normal.
- **Running destructive SQL in the wrong database.** Check the prompt, use a throwaway database, wrap risky statements in `BEGIN ... ROLLBACK` first.

## Try it yourself
1. **Add a rule.** Patients younger than 18 must have a guardian name recorded. Add a `guardian_name` column and a constraint that enforces it, in a new migration file that can be run twice. A good answer: a `DO` block guarding `ADD CONSTRAINT`; a `CHECK` using `date_of_birth` and `guardian_name`; tested by inserting a failing row. (Hint: think about what `CURRENT_DATE - interval '18 years'` gives you, and whether the rule changes as time passes. If it does, say why a `CHECK` on a moving value is a poor fit, and what you would do instead.)
2. **Fix a flat table.** Take the three-row flat table in section 4 and write the `CREATE TABLE` statements that normalise it. A good answer has three tables, surrogate keys, and foreign keys on the `appointment` side.
3. **A report.** For each clinician, show the percentage of their appointments that were `no_show`, including clinicians with none. A good answer uses a left join with the filter in `ON` (or `FILTER`), `count(a.appointment_id)`, and guards against divide-by-zero (`nullif`).
4. **Latest per group, two ways.** Write "the latest appointment per patient" once with `DISTINCT ON` and once with `row_number()`. A good answer returns identical rows and notes which one is portable.
5. **Index or not.** `appointment` has 5 million rows. Reports filter by `clinician_id` and a date range. Propose one index and justify it, naming one downside. A good answer: a composite index on `(clinician_id, starts_at)`; the downside is slower writes and extra space.

## Self-check
1. Why is the foreign key placed on the "many" side?
2. What does `CHECK (age >= 0)` do when `age` is NULL?
3. Name three things an application-only rule can miss that a constraint will not.
4. What is the difference between `WHERE` and `HAVING`?
5. A left join returns an unmatched left row. What do the right-side columns contain, and how does that change `count(*)`?
6. Why is "re-runnable" not the same as "editable"?
7. Why store appointment times as `timestamptz`?
8. Does a foreign key create an index in Postgres?

<details>
<summary>Answers</summary>

1. Each child row points at one parent; storing the parent's key in the child gives one value per row. The reverse would need a list in one cell.
2. The check passes (NULL is treated as satisfied). Add `NOT NULL` to forbid NULL.
3. Other writers (scripts, manual fixes, other services), concurrent requests that both pass the same check, and future code that forgets the rule.
4. `WHERE` filters rows before grouping; `HAVING` filters groups after aggregation.
5. NULLs. `count(*)` still counts that row as 1; `count(right_col)` counts 0.
6. Re-runnable means running again is safe (version table plus `IF NOT EXISTS`). Editing an applied file means the environments that already ran it no longer match the file.
7. It records an exact instant (stored as UTC), converting for display, so there is no ambiguity across zones.
8. No. The referenced primary key is indexed, but the referencing column is not; create the index yourself.
</details>

## Glossary
- **Schema**: the tables, columns, types and rules of a database.
- **Primary key (PK)**: column(s) uniquely identifying a row; unique and not null.
- **Foreign key (FK)**: column whose values must exist in another table's key.
- **Constraint**: a rule the database enforces on each write.
- **Cardinality**: how many rows on one side relate to the other (one-to-many, many-to-many).
- **Join table**: a table of two foreign keys that models many-to-many.
- **Normalisation**: arranging tables so each fact is stored once.
- **Migration**: a versioned SQL file that changes the schema.
- **Idempotent**: safe to run more than once with the same result.
- **Window function**: a calculation across related rows that keeps each row.
- **Anti-join**: left join filtered to the unmatched rows.
- **Index**: sorted lookup structure that speeds reads and slows writes.
- **Half-open range**: `>= start AND < end`.

## Further reading
- PostgreSQL manual, constraints: https://www.postgresql.org/docs/current/ddl-constraints.html (opened; the definitive list of constraint types and `ON DELETE` actions).
- PostgreSQL tutorial, window functions: https://www.postgresql.org/docs/current/tutorial-window.html (opened; the clearest short explanation of `OVER`, `PARTITION BY`).
- PostgreSQL manual, date/time types: https://www.postgresql.org/docs/current/datatype-datetime.html (opened; read the `timestamptz` section before you ever store a time).

## How this connects to your lab
W3-L1 asks you to model Kestrel's delivery exceptions: a schema, a migration that can be run twice, three business rules enforced by constraints rather than application code, and six reporting queries that return the expected rows on a fixture. Use the Kestrel story and the fixture to discover the rules yourself. The pattern from this chapter (rules as named constraints, a versioned migration, queries checked against a small fixture) is what you will apply. The lab's Kestrel rules, tables and queries are deliberately not shown here. Clean up any practice database you created when you finish.
