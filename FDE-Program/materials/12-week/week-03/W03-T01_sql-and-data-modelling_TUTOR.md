# W03-T01 · SQL and data modelling — TUTOR GUIDE
> Week 3 · Mon (D11) 09:00–10:00 instruction, 10:00–12:00 lab · Duration: 1 h instruction / 2 h lab · Domain D1 · Block SWF
> Learner companion: W03-T01_sql-and-data-modelling_LEARNER.md

## 1. Outcomes
By the end a learner can:
- Model a small domain as tables with primary keys, foreign keys and the right cardinality (one-to-many, many-to-many through a join table).
- Enforce business rules in the database with `NOT NULL`, `CHECK`, `UNIQUE`, foreign keys (and, as a stretch, an exclusion constraint), and explain why the application layer alone is not enough.
- Write a re-runnable, versioned migration and say what "re-runnable" does and does not mean.
- Write reporting queries: joins (inner, left, anti-join), `GROUP BY`/`HAVING`, a light use of window functions, and date bucketing with time zones handled on purpose.
- Say at concept level what an index is, what it costs, and how to check whether a query uses one.

## 2. Place in the program
- Prerequisites: Python and pytest habits (W01-T04), the shell and `psql`-style command-line work (W01-T02), the "assertions before opinions" habit from W01-T07.
- Later topics that depend on this: W03-T02 (the database that RDS hosts), W03-T06 and W03-T08 (the API lab W3-L7 and the import lab W3-L8: idempotency and de-duplication are constraints in disguise), P1-M2 design (the exception tracker "names data stored").
- Kestrel link: the Monday on-time KPI is wrong because the spreadsheet has no rules. A schema is the first place a rule becomes impossible to break. The lab (W3-L1) models Kestrel's exceptions; the reading and your demos use a **clinic scheduling** domain so nothing from the lab is given away.

## 3. Teaching outline

### 3.1 Why a database, why relational (10 min)
Overview: Open with the spreadsheet failure modes (duplicate rows, free-text status, a date typed three ways). A relational database is a spreadsheet that refuses nonsense and can be queried by many programs at once.
- Tables, rows, columns, types; a row is a fact; the schema is the contract.
- Transactions: a group of statements succeeds or fails together.
- Postgres is the target engine (RDS Postgres follows in T02).
Teaching cue: show a messy spreadsheet-style table and ask the room to list rules they would want enforced. Collect them on the board; return to the list in 3.3.
Check: "Name two things a spreadsheet allows that a typed table would reject."

### 3.2 Keys and relationships (10 min)
Overview: Primary key identifies a row; foreign key points at another table's primary key; the database guards that pointer.
- Surrogate (`GENERATED ALWAYS AS IDENTITY`) versus natural keys; why email is `UNIQUE`, not the primary key.
- One-to-many (patient has many appointments); many-to-many needs a join table.
- `ON DELETE` choices: the default blocks deleting a referenced row; `CASCADE` is a loaded gun.
Teaching cue: draw the three-table clinic ER sketch (patient, clinician, appointment) on the board; ask where the foreign keys live.
Check: "Why is the foreign key on `appointment` and not on `patient`?"

### 3.3 Constraints as business rules (15 min)
Overview: The heart of the session. Each business rule is written once, in the database, so every writer (API, script, import, a hurried human in `psql`) obeys it.
- `NOT NULL`, `CHECK`, `UNIQUE`, `REFERENCES`; named constraints give readable errors.
- A `CHECK` passes on NULL, so a rule often needs `NOT NULL` as well.
- Exclusion constraint (no overlapping appointments for one clinician) as a taste of what a database can do; Postgres-specific.
- Application validation stays for friendly messages; the database is the last line of defence.
Teaching cue: live demo. Run the migration, then try five bad inserts and read the error text aloud. Ask the room to predict each error before you run it.
Check: "A rule says appointment end must be after start. Where does it live, and why not only in the form?"

### 3.4 Normalisation to the level a practitioner needs (5 min)
Overview: One fact in one place. Spot the update anomaly; stop at third normal form most of the time; denormalise on purpose and say why.
- Repeating the clinician's name on every appointment row means a rename touches many rows.
- Do not teach formal normal-form proofs.
Teaching cue: show the flat table, change one name, show the inconsistent result.
Check: "Where would you store a patient's phone number, and why?"

### 3.5 Migrations (10 min)
Overview: A schema changes over time; changes live in numbered files, applied once, recorded in a table.
- Re-runnable means safe to run twice (`IF NOT EXISTS`, a version table), not "magic".
- One migration, one transaction; a failed migration leaves no half-state (demo).
- Never edit an applied migration; add a new one.
Teaching cue: run the runner twice, then run a deliberately broken migration and show the rollback.
Check: "You edited migration 002 after it ran in production. What happens on the next deploy?"

### 3.6 Reporting queries (20 min)
Overview: Joins to assemble, `GROUP BY` to summarise, windows to compare a row with its neighbours.
- Inner join versus left join; the anti-join (`LEFT JOIN ... WHERE right.id IS NULL`).
- `count(*)` versus `count(column)` with a left join: the classic wrong-count bug.
- `GROUP BY` plus `HAVING`; `FILTER` for conditional counts.
- Windows: `row_number`, `lag`, share of total. Rows keep their identity, unlike `GROUP BY`.
- Dates: `timestamptz`, `date_trunc`, half-open ranges, `generate_series` to show zero weeks.
Teaching cue: run each query on the seeded fixture; before pressing enter ask for the row count.
Check: "Why does `count(*)` return 1 for a clinician with no no-shows?"

### 3.7 Indexes at concept level (5 min)
Overview: An index trades write cost and space for fast lookup; foreign keys are not indexed automatically in Postgres.
- Use `EXPLAIN` to see if an index is used; small tables ignore indexes, and that is fine.
- Primary keys and `UNIQUE` constraints already create indexes.
Teaching cue: show `EXPLAIN` output before and after an index on a larger generated table.
Check: "Name one cost of adding an index."

## 4. Labs and project work linked to this topic
- `W3-L1` SQL and data modelling for Kestrel exceptions · D1 · 2 h · Deliverable: Schema, constraints, migration and 6 reporting queries · Pass criteria: Schema enforces 3 business rules via constraints; migration is re-runnable; queries return the expected rows on a fixture.
- Feeds `P1-M2` (design names data stored) and `W3-L7` (idempotent POST relies on a uniqueness rule).

## 5. Common misconceptions and stall points
- "Validation in the app is enough." Counter: the import script, the notebook and the next developer do not go through the app.
- `CHECK` allows NULL; learners forget `NOT NULL`.
- `count(*)` with a left join; a `WHERE` on the right table silently turns a left join into an inner join (the condition belongs in `ON`).
- "Re-runnable" read as "edit the file and re-run". It means idempotent and versioned, not mutable.
- Comparing timestamps across time zones; `timestamp` versus `timestamptz`.
- Stall point (plan): none listed for this topic; if more than 40% stall at one point, log it (plan W3.7).

## 6. Checks for understanding
1. Q: What is the difference between `UNIQUE` and `PRIMARY KEY`? A: Primary key is unique plus not null, one per table; a table can have several unique constraints and unique columns may allow NULL.
2. Q: A `CHECK (price > 0)` column receives NULL. Accepted? A: Yes, unless the column is also `NOT NULL`.
3. Q: What does `LEFT JOIN ... WHERE b.id IS NULL` find? A: Rows in the left table with no match on the right (anti-join).
4. Q: Why store timestamps as `timestamptz`? A: It stores an instant (UTC internally) and converts for display; no ambiguity across zones.
5. Q: Migration 003 fails halfway in a single transaction. State of the database? A: Unchanged; the transaction rolled back and the version is not recorded.
6. Q: Does an index on a foreign key column come for free in Postgres? A: No; create it if you join or delete on that column.

## 7. Facilitation notes
- Pairs for the lab; one drives, one reads the constraint list aloud; swap at the break. Escalation ladder: 0 min try, 10 min ask your pair, 25 min ask the floating instructor, 40 min instructor takes over. Blameless language.
- Pre-stage: a Postgres (a local container or the lab environment's instance) with `psql`, the seeded clinic fixture from the reading, and a deliberately broken migration for the rollback demo. The `btree_gist` extension ships with standard Postgres builds; confirm it is present in the lab image before demoing the exclusion constraint. The reading's SQL was tested on PostgreSQL 15.
- Hazard: learners paste `DROP TABLE` into the wrong database; point everyone at a throwaway database name first.
- No AWS cost this session.
- Do not hand out the Kestrel exception rules; learners find the three rules from the fixture and the customer story.

## 8. Sources
- https://www.postgresql.org/docs/current/ddl-constraints.html (opened)
- https://www.postgresql.org/docs/current/tutorial-window.html (opened)
- https://www.postgresql.org/docs/current/datatype-datetime.html (opened)
- Local test: PostgreSQL 15.15 on the author's machine; SQL in the learner file tested locally.
- Normalisation guidance and index trade-offs are standard practice stated from general knowledge [Unverified against a single cited source].
