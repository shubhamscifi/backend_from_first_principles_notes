# 12. Mastering Databases with Postgres

**Video:** [12. Mastering Databases with Postgres](https://www.youtube.com/watch?v=F7Vwp2Xo5Do)
**Channel:** Sriniously
**Duration:** 165:24 (9,924s)
**Uploaded:** 2025-03-03
**Series:** Backend from first principles (video 12/25)

From the video description: *"New to backend development and databases? This video provides a clear and practical introduction to databases using Postgres. Learn about data persistence, database design, SQL, and essential techniques for building robust backend systems."* The channel also links a Discord community and a "fascinating tech history" site.

The video explicitly skips SQL/Postgres basics (assumes the viewer already knows `CREATE TABLE`, `SELECT`, `ORDER BY`, `GROUP BY`, etc. from elsewhere) and instead focuses on the concepts and patterns a backend engineer actually needs day to day. It continues directly from an earlier video in the series where the presenter designed the APIs for a **project management platform**; this video designs that platform's **database** and writes the SQL queries behind several of its API endpoints. All demos use **Table Plus** ("a graphical software for interacting with your databases... it has a very modern UI") as the SQL client, and **dbmate** as the CLI migration tool.

A short prerequisite note appears on screen around 31:38–32:44: the presenter recommends pausing the video to watch a dedicated SQL/Postgres basics course (from 1 hour to 20 hours long, per personal comfort) if unfamiliar with the basics, since this video will not cover them.

Quote/ASR notes are collected once in `transcript.md`'s header rather than repeated inline here (e.g. "dis"/"dis based" = disk-based; "dbate" = dbmate; "Vare" = VARCHAR; "care" = CHAR; "pigate" = paginate; "the letter G" at ~126:31 is almost certainly "J", since the two results returned are John and Jane).

---

## 1. Why Do We Need Databases? [0:00 – 8:40]

### Persistence and what "database" means [0:00 – 4:13]

- Handling databases is called out as "one of the most important and one of the most frequent operation" a backend engineer performs.
- **Persistence**: storing data "in a way so that it survives even after the program that created it has been stopped." Example used: a to-do list app — you add entries, check off tasks, close the app, and reopen it later to find the same state. Without persistence, "every time you open that app you'd have to create new to-do list items and you'd lose all your progress."
- The term "database" is described as "surprisingly very very broad": *"in the simplest sense any kind of structured storage can be considered as a database."* Examples given live on screen:
  - A phone's contact list.
  - A browser's **localStorage** (demoed via DevTools → Application tab on the excalidraw.com site being used for drawing — it stores its own entries as a key-value store), plus **sessionStorage** and **cookie storage** as other browser-provided storage mechanisms.
  - Even a plain text file of notes "can be considered as a very very basic database."
- Distilled definition: a database is *"some kind of persistent system which offers ways to create, read, update and delete data from it"* (CRUD). This is the generic definition; in a backend/server context specifically, "database" means **disk-based databases** — storage on a hard disk or SSD ("whatever modern technology of storage we have available").

### Disk vs. RAM — why databases are disk-based [4:13 – 8:40]

- A CPU can access **primary memory** (RAM, "main memory") and **secondary memory** (disk — HDD or SSD).
- RAM is very fast but "relatively costly" and lower-capacity: typical consumer systems have 8GB/16GB/32GB, with 64GB or "max to max 128GB" on the high end.
- Disk storage is "relatively cheap" with much greater capacity: typical range from "5 12 GB" (512GB) up to 2TB.
- **Trade-off**: RAM = fast, expensive, scarce; disk = slow(er), cheap, abundant. This is exactly why caching layers (Redis, in-memory caches) live in RAM — fast reads/writes — while traditional databases accept slower disk I/O in exchange for far more capacity at far lower cost.
- Explicitly out of scope: the deep internals of how data is physically stored/retrieved on disk ("that's a very technically deep area and we are not going to cover that in this video").
- Takeaway line drawn for backend engineers: caching technologies like Redis store data in RAM; traditional databases — relational (Postgres) or non-relational (MongoDB, mentioned here as "mongod Debi") — store data on disk, trading speed for capacity and cost.

![RAM vs disk storage hierarchy](images/01_ram_disk_hierarchy.jpg)
*[~6:29] Whiteboard: CPU connected to RAM (circled) and to disk ("D" icon). RAM capacity figures 8/16/32/64/128 (GB) vs. disk capacities 512GB up to 2TB.*

## 2. What Is a DBMS? [8:40 – 18:29]

### DBMS responsibilities [8:40 – 12:32]

- Just storing data isn't enough — a database also needs efficient ways to retrieve, change, and delete that data, and it must do so efficiently "since we are talking about hundreds and thousands of GBs of data."
- **DBMS (Database Management System)**: software whose "sole responsibility is to efficiently provide all these CRUD operations to the clients... and storing that data," alongside other responsibilities like security, scaling, and load balancing.
- Four core responsibilities drawn out on the board:
  1. **Data organization** — efficiently organize data so that fetching, updating, and creating are all efficient.
  2. **Access** — provide CRUD operations (create, read, update, delete).
  3. **Integrity** — accuracy/validity of the data. Worked example: an e-commerce platform storing a `payment` amount as a number field — it's the DBMS's job to reject an attempt to insert a string like `"something"` into that field: *"the dbms software should not allow it because it's their responsibility to maintain the integrity of the data... the correctness of the data... the validity of the data."*
  4. **Security** — protecting data from unauthorized access via different users/roles.

![DBMS responsibilities diagram](images/02_dbms_responsibilities.jpg)
*[~12:18] Whiteboard: "1) Organization, 2) Access – CRUD, 3) Integrity – [struck through], 4) Security", with a side note "payment 'something'" illustrating the integrity example.*

### Why not just store data in text files? [12:32 – 18:29]

Before DBMS software existed, people stored data directly in plain text files. Three problems are given for why this doesn't scale:

1. **Parsing.** Every lookup requires writing application code (in any language — Python, Java, JavaScript, Go, Rust) to parse the text file, split it into lines, and compare fields one at a time. This is called "very slow" — Rust is comparatively fast at this kind of parsing, while "languages like JavaScript, Python are relatively slower," and "if your programming language is something like JavaScript or Ruby then you'll also face a huge performance hit." It's also "very error prone" — a parsing mistake can corrupt data or return wrong information to customers.
2. **No structure.** Text files "do not have a formal structure" — you cannot enforce, e.g., that a given field must always be numeric. "Since it is all text file, since it is all string, it will take any kind of data and it will put it there" — no data-consistency guarantee is possible.
3. **Concurrency.** Worked example: a text file has an `amount` field with value `40`. Two users read it at the same time (both see `40`), one wants to *increase* it by 20, the other wants to *decrease* it by 20. Both computed their new values (60 and 20 respectively) from the same starting read, so *"there is no consistency here"* — whichever write happens to land last simply overwrites the other, non-deterministically ("it all depends on what CPU cycle it is running and... a thousand different parameters"). The final stored value could end up being 60 or 20 depending on timing, with no way to know in advance.

These three limitations are given as the motivation for why "people came up with softwares like DBMS."

![Text file problems: parsing and structure](images/03_text_file_problems.jpg)
*[~15:18] Whiteboard: "DBMS → TXT → 1) Parsing, 2) Structure" with a scroll/document icon.*

![Concurrency race-condition example](images/04_concurrency_problem.jpg)
*[~17:48] Whiteboard: "3) Concurrency" with the amount=40 example: one branch +20 → 60, another branch −20 → 20, both starting from the same read of 40 — illustrating a lost-update race condition.*

## 3. Relational vs. Non-Relational Databases [18:29 – 26:22]

- Two major categories of DBMS software: **relational** and **non-relational**.
- **Relational**: organizes data in **tables, rows, and columns**; relationships between tables are defined using concepts like **foreign keys**. Data must conform to a **predefined schema** — "you have to beforehand define all the columns of a table and all the data types of those columns... everything has to be pre-decided, you cannot do anything on the fly." This strictness buys **data integrity**: "at any point of time you can bet on the state of your data." Query language: **SQL** (Structured Query Language). Examples: MySQL, Postgres, SQL Server.
- **Non-relational**: does not enforce a schema — "you can put any kind of data" and two entries in the same collection can have different shapes. Terminology mapping vs. relational: table → **collection**, row → **document** (MongoDB terms). Example: MongoDB. Advantage: flexible schema — good for moving fast/prototyping without locking in a schema up front. Trade-off: because there are no built-in schema constraints/relationships, "it is easier to introduce inconsistencies into the data," and integrity has to be enforced in application code instead — "which adds more complexity to your code and... is more error prone since application code is generally changed a lot."

![Relational vs. non-relational diagram](images/05_relational_vs_nonrelational.jpg)
*[~22:27] Whiteboard: "Relational" → tables/rows/columns, predefined schema, data integrity, SQL, with examples SQL/MySQL/Postgres listed; "Non-relational" → MongoDB.*

### Worked use-case examples

- **CRM (Customer Relationship Management)** — needs to "maintain accurate and consistent data about customers... contacts and all the sales opportunity details," and benefits from complex queries/relationship analysis between customers — *"a relational database like Postgres is a very good choice because it provides strong data integrity and allows for complex queries and analyze relationships between customers."*
- **CMS (Content Management System)** — e.g. a blogging platform that pulls articles dynamically from a CMS (the presenter names "sanity" as an example CMS product) instead of hand-editing code and redeploying for every new article. Content here is inherently unstructured: "an article can have an image, it can have a code blog, it can have a YouTube embedding" — a non-relational database like MongoDB "makes a lot of sense when you don't know beforehand what are all the different types of data that are going to be stored."

![CRM vs. CMS use-case diagram](images/06_crm_vs_cms.jpg)
*[~25:47] Whiteboard: "process / data integrity / SQL" pointing to CRM on one side, and a flexible-schema/JSON-style note pointing to CMS on the other.*

## 4. Why Postgres? [26:22 – 32:44]

With many similar-feature relational and non-relational products available (MySQL, Postgres, SQLite, SQL Server, MongoDB, ...), the presenter gives five reasons for standardizing on **Postgres**:

1. **Open source and free** — not proprietary; the source is publicly viewable; companies favor open-source software for self-hosting on their own infrastructure.
2. **Sticks to the SQL standard** — a standard SQL query "will perform the same way it performs in a different database system like MySQL or SQL Server." Practical benefit: if you ever need to migrate to a different database (e.g. to MySQL), and your migration/insert/fetch statements were written in standard SQL, "you can just change your database and do some minor changes... it is very easy to migrate to a different system if you need it."
3. **Extensible** — *"if you go to the postgres documentation it is around 1400 pages long"* and "pretty much covers every single use case a typical SaaS might encounter," plus "a very good extension based system so you can customize it depending on your own needs."
4. **Reliability and scalability.**
5. **Very good JSON support** — Postgres offers a native JSON data type "with very good indexing and query capabilities," removing the main reason people reach for MongoDB (flexible/dynamic data) — "there is no other reason to go for a different database just for dynamic data... there is no need to switch to a non-relational database just for the needs of your dynamic data."

The presenter states Postgres is "pretty much the number one choice" among startups and big companies alike, acknowledging that MySQL performance-benchmark articles exist but arguing they don't matter "until you are serving millions of users and you want to optimize a very specific bottleneck."

![Why Postgres — five reasons](images/07_why_postgres.jpg)
*[~29:52] Whiteboard: "Postgres: 1) Open source, 2) SQL, 3) Extensible ("Enter[nsible]"), 4) [Reliability — unlabeled], 5) JSON" (circled).*

## 5. Postgres Data Types [32:44 – 53:41]

A deliberately high-level tour of Postgres data types ("we won't be going very deep into each data type"), demonstrated via a `CREATE TABLE data_types_demo (...)` statement, then populated with a matching `INSERT`.

![CREATE TABLE data_types_demo](images/08_create_table_datatypes.jpg)
*[~51:45] Table Plus: the complete `CREATE TABLE data_types_demo (...)` statement covering every type discussed below, in order.*

- **SERIAL** — an auto-incrementing integer; each new row increments the value automatically (e.g. starts at some default, then 1, 2, 3, 4...). **BIGSERIAL** is the same idea with a much larger maximum capacity, and is the one recommended for production **primary keys**: "usually when you're dealing with production systems we go with big serial." A **primary key** is defined as "a unique field using which we can identify a particular row in a table."
- **SMALLINT / INTEGER / BIGINT** — all whole-number integer types, differing only in maximum storable value. As stated on screen: *"we have integer, which is less than small end [smallint], which is less than big end [bigint]"* — **note**: this ordering as spoken contradicts Postgres's actual byte sizes (`smallint` 2 bytes < `integer` 4 bytes < `bigint` 8 bytes); it is reproduced here exactly as presented, flagged as a likely misstatement rather than corrected.
- **DECIMAL / NUMERIC** — "mostly considered identical," used interchangeably. Syntax example `DECIMAL(10, 2)`: the `2` means exactly two digits are always kept to the right of the decimal point; the `10` means the *total* count of digits across the whole number (both sides of the decimal point combined) cannot exceed 10 — example given: `12345678.90` is valid (10 digits total, 2 after the decimal); you could not add an 11th digit.
- **REAL / DOUBLE PRECISION** (floating point) — represented internally very differently from DECIMAL/NUMERIC. Rule of thumb: *"if accuracy is an important aspect for that field"* (example: a `price` field, "involved in a lot of calculation") — always use DECIMAL/NUMERIC, because floating-point representations "can have different different values across different different systems" due to how they're stored/processed. Conversely, for a field like `size` where small discrepancies don't matter (example given: `567.8987` drifting to `567.8967` "does not impact a lot of difference in your systems") — floating point is preferable, because it's faster for storage and computation, which is why "in a lot of scientific computation based domains, floating points are preferred."

![Decimal/numeric precision example](images/09_decimal_numeric_precision.jpg)
*[~40:06] Annotated code editor: the 10-digit / 2-decimal example number `12345678.90`, with "price" (needs accuracy → decimal) and "size" (tolerant of drift → float) called out.*

- **CHAR / VARCHAR / TEXT** — three string types, all storing text, differing in length handling:
  - **CHAR(n)** — fixed length; storing a shorter value than `n` pads the remainder with empty spaces (example: `CHAR(10)` storing `'AB'` is stored padded out to length 10).
  - **VARCHAR(n)** — variable character; `n` is only the *maximum* allowed length. Storing `'AB'` in `VARCHAR(255)` stores it at length 2 (no padding); storing `'abcd'` stores it at length 4; exceeding the declared maximum (255 here) causes "a database level error."
  - **TEXT** — "a very modern alternative to varchar... imagine varchar without any length field" — any length of text, with only some very large practical upper bound ("like 250 MB or something").
  - Guidance: *"never choose char"* unless the value is genuinely always a fixed length (example: 2-letter day codes like `Mo`, `Tu`, `We`) — CHAR wastes space otherwise via padding. For general text (names, descriptions, etc.) use VARCHAR or TEXT.
  - VARCHAR vs. TEXT: the presenter's personal recommendation is to **always use TEXT**, per the official Postgres documentation's own recommendation, because "there is pretty much no performance difference between VARCHAR or TEXT" in Postgres — unlike MySQL/SQL Server/SQLite, where different conventions apply and cause confusion when people switch database systems. The extremely common `VARCHAR(255)` convention is explicitly called out as inherited from MySQL, where the number 255 has real historical meaning; *"but when it comes to postgres, people just use the number 255 as a random number... it has no meaning whatsoever in a postgres database."* Reasons to prefer TEXT: (a) enforcing a length limit at the application layer avoids a risky future database-level migration if the requirement changes; (b) it keeps migration/SQL statements simpler to read — a newcomer seeing an arbitrary `VARCHAR(255)` may assume the `255` is meaningful and waste time investigating, when "the person who just created it, they just added it without thinking." Backend engineers typically interact with SQL through a language-specific **driver** rather than directly (unlike data engineers/analysts who write SQL directly), which is part of why enforcing constraints at the app layer is a natural fit.

![CHAR / VARCHAR / TEXT example](images/10_char_varchar_text.jpg)
*[~45:25] Annotated code editor: CHAR (fixed length, "AB" padding example), VARCHAR(255) ("AB" → length 2, "abcd" → length 4), and TEXT compared side by side.*

- **BOOLEAN** — true/false.
- **DATE** — date only.
- **TIME** — hour:minute:seconds.
- **TIMESTAMP** — date and time together.
- **TIMESTAMP WITH TIME ZONE** ("timestamptz") — timestamp plus time-zone information.
- **INTERVAL** — durations, e.g. "10 days" or "one week."
- **UUID** — "a very popular choice when it comes to making table primary keys... because of their URL-friend[liness] and their unique nature"; Postgres offers a native UUID type.
- **JSON** and **JSONB** — Postgres has native JSON support. Plain **JSON** is stored as literal text in the usual key-value format. **JSONB** ("JSON binary") is Postgres's own internal serialized format, used "for efficiency purpose so that it can perform better... it can perform a lot of query capabilities" — it is Postgres-specific (not part of the SQL standard). Recommendation: *"most of the times you should go with JSONB because of the performance advantage that it offers."*
- **Array types** — can store an array of any other data type (integer arrays, JSON arrays, date/time arrays, etc).
- **Other, rarer types** — network addresses, MAC addresses, geometric points, XML, etc. — "we don't really use on our databases" day to day, but documented for reference in Postgres's own docs.

![INSERT INTO data_types_demo example](images/11_insert_datatypes_demo.jpg)
*[~53:04] Table Plus: the full sample `INSERT` statement populating every column of `data_types_demo` with example values (integers, decimal/real numbers, char/varchar/text, boolean, date/time/timestamp/timestamptz, interval, UUID, JSON/JSONB, array, network/geometric/XML types).*

## 6. Database Migrations — the Concept [53:41 – 61:36]

Before modeling the actual project-management database, the presenter introduces **migrations**.

- **Problem**: in a production system, you don't just open a GUI tool (like Table Plus) and freely run ad-hoc queries against the database — doing so leaves "no way to track what all changes that are applied to a particular database over time or who applied it," and no way to control or roll back the database's state over time.
- **Migrations**: a folder of sequentially-ordered SQL files, conventionally under something like `db/migrations/`, containing files such as `1.sql`, `2.sql`, `3.sql` — either numbered sequentially or timestamp-prefixed (timestamps naturally sort in sequence). A **command-line migration tool** (examples named: **dbmate**, **go-migrate**) reads these files in order and executes their SQL statements (`CREATE TABLE`, `CREATE INDEX`, `DROP TABLE`, etc.) against whichever database is configured for the current environment.
- **Up vs. down migrations**:
  - **Up migrations** — the forward change itself (e.g. `CREATE TABLE`, `CREATE TYPE ... AS ENUM`, index creation).
  - **Down migrations** — the exact reverse of the up migration, so that a rollback restores the prior database state. "Some of the modern approaches of handling databases... don't really implement down migrations, but this is the standard way of operating." Tools like dbmate split a single file into an up section and a down section via a comment marker, rather than using two separate files.
- The migration tool maintains its own tracking table in the target database (generically referred to on screen as a "schema" table) holding the **current applied version** — e.g. if migrations `1.sql`–`4.sql` exist and have been applied, the tracked version is `4`; adding a new `5.sql` file doesn't change the tracked version until that migration is actually applied. This prevents re-running already-applied SQL (which would otherwise error, e.g. "table already exists").
- **Why migrations matter** — two reasons given:
  1. **Keeping track of database changes over time** — migration files live alongside application code and get committed to version control (Git/GitHub/GitLab/Bitbucket, whichever the team uses).
  2. **Rollback** — if something goes wrong after applying a migration, you can roll back to a previous, known-good version of the schema using the down migrations.
- Because relational databases enforce a strict schema, *any* schema change (new table, altered table, new index, new trigger, etc.) requires writing and applying a new migration via the CLI tool — "you cannot just insert data randomly into the databases, you have to follow a particular schema."

![Migrations folder structure and up/down concept](images/12_migrations_diagram.jpg)
*[~58:14] Whiteboard: a `db/migrations/` folder containing `1.sql`, `2.sql`, `3.sql`, feeding into a migration tool that applies "up"/"down" changes automatically.*

## 7. Modeling the Project Management Database [61:36 – 98:38]

Continuing the same project-management-platform example designed (API-wise) in the previous video, the presenter now designs its database schema and, later, some of its API queries.

- **Setup**: VS Code is opened for writing the SQL migration files. **dbmate** is the chosen migration CLI. A `.env` file is created holding a `DATABASE_URL` variable, which dbmate reads to know which Postgres instance to target.
- First migration created via `dbmate new create_users_table` → generates `db/migrations/<timestamp>_create_users_table.sql`, containing a `-- migrate:up` comment marker (everything above/after it up to the down marker is the up migration) and a `-- migrate:down` marker (everything after that is the down migration). (The terminal running this command is captured further below, at the point the full migration file — and the `dbmate up` command — is actually applied; see Section 8.)

### Enum types [63:48 – 69:00]

Three custom **ENUM** types are created first — "all those values for which you have a predefined set of allowed values":

- `CREATE TYPE project_status AS ENUM ('active', 'completed', 'archived');`
- `CREATE TYPE task_status AS ENUM ('pending', 'in_progress', 'completed', 'cancelled');`
- `CREATE TYPE member_role AS ENUM ('owner', 'admin', 'member');`

Two reasons given for using ENUM instead of plain TEXT:

1. **Data integrity** — the database itself rejects any insert/update that isn't one of the allowed values, moving part of the validation responsibility off application code and onto the database: *"we leave the responsibility of checking the validity, the checking the accuracy of the data to the database instead of our application code."*
2. **Documentation** (called out as *more* important than #1) — a future teammate reading through old migration files (debugging, onboarding, or "going through all the database migration statements" to understand the database's history) can immediately see the full set of legal values for a field. With plain TEXT, "there is no way for them to find out this piece of information" without hunting through all the application code that touches that field.

![Enum benefits: data integrity + documentation](images/14_enum_benefits_diagram.jpg)
*[~66:33] Annotated code editor over the `CREATE TYPE ... AS ENUM` statements and the `users` table: "1) Data integrity" and "2) Documentation," with a "'some[thing]'" callout illustrating the rejected bad-insert example.*

### `users` table [69:00 – 77:52]

```sql
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email TEXT NOT NULL UNIQUE,
    full_name TEXT NOT NULL,
    password_hash TEXT NOT NULL,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);
```

![users table SQL](images/15_users_table_sql.jpg)
*[~69:30] Full migration file view: the enum types, the `users` table, and the start of `user_profiles`/`projects`.*

- **Primary key**: implicitly carries **NOT NULL** and **UNIQUE** constraints simultaneously — "if you write primary key for a particular field, that field cannot be null... and it also has a unique constraint." If `id` isn't supplied on insert, Postgres auto-generates a random UUID via the `gen_random_uuid()` default — "this is by default natively provided by postgres."
- **NOT NULL**: by default, *every* Postgres column allows NULL unless explicitly marked otherwise. Guidance: *"more than 70% of your table's fields should have the not null constraint"* — because without it, application bugs (including buggy automated scripts) can silently push NULLs into the table, degrading consistency. Only leave a column nullable when there's a genuine reason for it to be optional.
- **UNIQUE**: no two rows may share the same value in that column (`email` here) — inserting a duplicate produces a database-level error ("violates the unique constraint"). Chosen for `email` specifically because "we don't want to create two users with the same email."
- **Naming conventions**:
  - Table names are **plural** (`users`, `projects`) — called the industry-standard convention, though some teams prefer singular.
  - All table and field names are **lowercase**, and multi-word names use **snake_case** (`full_name`, `password_hash`, `created_at`) rather than camelCase — because Postgres identifiers are **case-insensitive by default**: an unquoted `fullName` is silently treated the same as `fullname`. Forcing real case sensitivity requires wrapping identifiers in double quotes everywhere (e.g. `"fullName"`), which the presenter calls "very difficult" and something that "can make the code very ugly" to maintain — hence snake_case avoids ever needing quoted identifiers.

![NOT NULL / UNIQUE annotation](images/16_notnull_unique_diagram.jpg)
*[~71:13] Annotated code editor over the `users` table: "NOT NULL / UNIQUE" called out next to the `email` field and the primary key.*

### `user_profiles` table — one-to-one [77:52 – 80:35]

```sql
-- one-to-one with users
CREATE TABLE user_profiles (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),      -- later replaced, see below
    user_id UUID NOT NULL UNIQUE REFERENCES users ON DELETE CASCADE,
    avatar_url TEXT,
    bio TEXT,
    phone TEXT,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);
```

- **Why a separate table at all?** The only times a user's row needs to change in `users` itself is essentially never (beyond account fields); profile-type data (avatar, bio, phone, and potentially many more fields later — "social media accounts... websites... projects") would otherwise force repeated migrations onto the core `users` table. Splitting it out means the profile table "can scale over time, can get bigger over time, and... does not affect the primary users table directly."
- **One-to-one implementation pattern**: since each `users` row maps to at most one `user_profiles` row, the table reuses the referenced table's primary key as its *own* primary key, named `<table>_id` instead of a fresh `id` — i.e. `user_id UUID PRIMARY KEY REFERENCES users ON DELETE CASCADE` (the presenter explicitly walks back the initial separate `id` column and rewrites `user_id` to be `PRIMARY KEY` instead of just `NOT NULL UNIQUE`) — "this user_id field is both the primary key and the foreign key in this table."
- `avatar_url`, `bio`, `phone` are all left nullable (no NOT NULL) since "a user can choose not to have a bio, they can choose not to provide the phone number."

### `projects` table [80:35 – 85:11]

```sql
CREATE TABLE projects (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name TEXT NOT NULL,
    description TEXT,
    status project_status NOT NULL DEFAULT 'active',
    owner_id UUID NOT NULL REFERENCES users ON DELETE RESTRICT,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);
```

![Projects, tasks, and start of project_members SQL](images/17_projects_tasks_members_sql.jpg)
*[~80:50] Full migration file view: `projects` (owner_id / ON DELETE RESTRICT), `tasks` (project_id / ON DELETE CASCADE, priority CHECK, assigned_to / ON DELETE SET NULL), and the start of `project_members`.*

- `description` is nullable ("we don't care much of the description") but `name` is `NOT NULL`.
- `status project_status NOT NULL DEFAULT 'active'` — uses the custom enum, defaulting new projects to `'active'` so the app doesn't have to always pass it explicitly.
- **Foreign key shorthand**: `REFERENCES users` (without naming a column) implicitly points to the referenced table's primary key — "because the ID field is the primary key in the users table we can omit this part... it means owner_id references the ID field in the users table."
- **Referential integrity** — explained via a `users.id = 1` → `projects.owner_id = 1` example, with four possible `ON DELETE` behaviors:
  1. **RESTRICT** (used here for `owner_id`) — deleting a user who still owns project rows *fails*: "you cannot delete a user unless you delete the project first."
  2. **CASCADE** — deleting the parent row automatically deletes every dependent child row too.
  3. **SET NULL** — dependent rows' foreign-key column is set to NULL when the parent is deleted (this only works if that column isn't itself `NOT NULL`).
  4. **SET DEFAULT** — dependent rows' foreign-key column reverts to its declared default value when the parent is deleted.

![Referential integrity: restrict / cascade / set null / set default](images/18_referential_integrity_diagram.jpg)
*[~85:01] Whiteboard: "Users → Projects" relationship annotated with "Referential integrity," "Cascade," "Restrict," "SET NULL," "SET DEF[ault]."*

### `tasks` table — one-to-many [85:11 – 92:34]

```sql
-- one-to-many with projects
CREATE TABLE tasks (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id UUID NOT NULL REFERENCES projects ON DELETE CASCADE,
    title TEXT NOT NULL,
    description TEXT,
    priority INTEGER NOT NULL DEFAULT 1 CHECK (priority BETWEEN 1 AND 5),
    status task_status NOT NULL DEFAULT 'pending',
    due_date DATE,
    assigned_to UUID REFERENCES users ON DELETE SET NULL,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);
```

- `project_id` is `NOT NULL` because "there cannot exist a task without an associated project ID — that cannot be an orphan task." Its `ON DELETE CASCADE` means deleting a project deletes every task under it.
- **CHECK constraint** on `priority` — a custom condition that a write must satisfy to succeed: `CHECK (priority BETWEEN 1 AND 5)` means only values 1–5 are accepted (rejecting, e.g., `55`); if the app doesn't supply a value, it defaults to `1`.
- `status task_status NOT NULL DEFAULT 'pending'` — same enum-default pattern as `projects.status`.
- `due_date DATE` — deliberately date-only, no time/time-zone component.
- `assigned_to UUID REFERENCES users ON DELETE SET NULL` — if the assigned user is deleted, the task's `assigned_to` becomes NULL for that row (rather than the task being deleted or the delete being blocked).
- **Foreign key constraint (general rule)**: you cannot insert *any* value into a foreign-key column unless a matching row already exists in the referenced table — "it can be a valid UUID but that UUID has to be present in the users table as a valid ID; if that is not present then your insertion will fail."
- **One-to-many implementation pattern**: take the "one" side's primary key and add it as a plain (non-primary) foreign key column on the "many" side — contrasted explicitly with the one-to-one pattern (where the FK *becomes* the PK): "the way we implement one-to-many relationship is we take the ID field and we create another table but we don't make that as a primary key, we keep that as a foreign key only."

![One-to-many relationship diagram](images/19_one_to_many_diagram.jpg)
*[~92:11] Annotated code editor over the `tasks` table: "Users → id → [1] → project_id" fanning out to multiple "1"s, illustrating one project having many tasks.*

### `project_members` table — many-to-many [92:34 – 97:57]

```sql
-- many-to-many between projects and users
CREATE TABLE project_members (
    project_id UUID NOT NULL REFERENCES projects ON DELETE CASCADE,
    user_id UUID NOT NULL REFERENCES users ON DELETE CASCADE,
    role member_role NOT NULL DEFAULT 'member',
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    PRIMARY KEY (project_id, user_id)
);
```

- **Why many-to-many**: "a user can be part of multiple projects at the same time... [and] a project can have multiple users at the same time" — the relationship holds in both directions, which is the definition of many-to-many used here. It's tracked via a separate **linking table** (`project_members`) rather than being embeddable in either `projects` or `users` directly.
- `role member_role NOT NULL DEFAULT 'member'` lives on the linking table (not on `users` or `projects`) because a role is specific to *that user's membership in that particular project* — "role is specific to the situation where a user is part of a project."
- **Composite primary key**: `PRIMARY KEY (project_id, user_id)` — the *combination* of the two foreign keys is the primary key, inheriting PRIMARY KEY's implicit NOT NULL + UNIQUE guarantees; a given user/project pairing can only appear once — "user one being part of project two is a single event... that cannot be duplicated."
- **Many-to-many implementation pattern (generalized)**: create a linking table holding a foreign key to each side, and make the pair of foreign keys the composite primary key.

![Many-to-many / composite primary key diagram](images/20_many_to_many_diagram.jpg)
*[~96:50] Annotated code editor over `project_members`: "Unique / Not [Null]" plus "Users" and "Projects" numbered 1/2/3 crossing into each other, with the `PRIMARY KEY (project_id, user_id)` line highlighted.*

### Down migrations [97:57 – 98:38]

```sql
-- migrate:down

-- Drop tables
DROP TABLE IF EXISTS project_members;
DROP TABLE IF EXISTS tasks;
DROP TABLE IF EXISTS projects;
DROP TABLE IF EXISTS user_profiles;
DROP TABLE IF EXISTS users;

-- Drop enum types
DROP TYPE IF EXISTS member_role;
DROP TYPE IF EXISTS task_status;
DROP TYPE IF EXISTS project_status;
```

Tables are dropped in reverse dependency order, then the enum types are dropped in reverse creation order.

![project_members table + full down migration](images/21_project_members_down_migration_sql.jpg)
*[~97:30] Full migration file view: the complete `project_members` table (with its composite `PRIMARY KEY`) followed by the complete `-- migrate:down` block (all `DROP TABLE`/`DROP TYPE` statements).*

## 8. Applying Migrations & Seeding Test Data [98:38 – 105:01]

- **Apply the migration**: running `dbmate up` reports it was "applied in [some number of] milliseconds." Refreshing Table Plus shows all five tables created (`users`, `user_profiles`, `projects`, `tasks`, `project_members`) — all empty (0 rows), since nothing has been inserted yet — plus a special table, **`schema_migrations`**, auto-created and maintained by dbmate. It holds a single `version` column tracking "what is the current state of the database," so future migrations only apply what's new instead of re-running already-applied SQL (which would otherwise error — "this table already exists, you cannot run the same statements again").

![dbmate CLI in the VS Code terminal](images/13_dbmate_cli_terminal.jpg)
*[~98:50] VS Code integrated terminal, at the point of applying this migration: `dbmate new create_users_table` already run earlier (the resulting migration file — scrolled to the `tasks`/`project_members` tables — shown open in the editor), with `dbmate up` about to be executed.*

![Tables after migration](images/22_tables_after_migration.jpg)
*[~99:19] Table list after `dbmate up`: `project_members`, `projects`, `schema_migrations`, `tasks`, `user_profiles`, `users` — with the empty `users` table structure shown (id/email/full_name/password_hash/created_at/updated_at).*

- **Seeding**: in production, real data arrives through normal user flows (sign-up forms, project-creation forms, etc.); but while developing/testing, engineers need sample data to work against. This is called **seeding** — "seeding basically means putting some test data into your database for testing purposes in development environments." Best practice: put seed data in **its own migration file** (`dbmate new seed_data`) rather than mixing it into schema migrations.
- The seed SQL uses **CTEs** (Common Table Expressions, `WITH ... AS (...)`) to chain related inserts together for readability:
  - `inserted_users` — `INSERT INTO users (email, full_name, password_hash) VALUES (...)` for four users: `john@example.com`/"John Doe"/`hash1`, `jane@example.com`/"Jane Smith"/`hash2`, `bob@example.com`/"Bob Wilson"/`hash3`, `alice@example.com`/"Alice Brown"/`hash4`, with `RETURNING id, email`.
  - `inserted_profiles` — `INSERT INTO user_profiles (user_id, avatar_url, bio, phone) SELECT id, 'https://example.com/avatar' || row_number() OVER () || '.jpg', CASE WHEN email LIKE 'john%' THEN 'Project Manager with 5 years experience' WHEN email LIKE 'jane%' THEN 'Senior Developer' WHEN email LIKE 'bob%' THEN 'UX Designer' ELSE 'Business Analyst' END, '+123456789' || row_number() OVER () FROM inserted_users` — a `CASE WHEN ... LIKE ...` expression assigns a different bio per seeded user, and `row_number() OVER ()` generates distinct per-row avatar URLs/phone numbers.
  - `inserted_projects` — `INSERT INTO projects (name, description, status, owner_id) SELECT unnest(ARRAY['Website Redesign', 'Mobile App Development', 'Database Migration'], ...)` continuing similarly to seed three projects.

![Seed data SQL (CTEs)](images/23_seed_data_sql.jpg)
*[~102:30] Full `seed_data.sql`: `WITH inserted_users AS (...), inserted_profiles AS (...)` (with the CASE/row_number logic), and the start of `inserted_projects AS (...)`.*

- Applying the seed migration (`dbmate up` again) populates all the tables — confirmed in Table Plus by opening `projects`, `project_members`, and `users` and seeing populated rows (e.g. the seeded `users` rows with their emails/full names/password hashes, and matching bios/avatar URLs in `user_profiles`).

![Seeded projects table](images/24_seeded_projects_results.jpg)
*[~104:23] `projects` table after seeding, showing the three seeded rows (Website Redesign, Database Migration, Mobile App Development) with status, owner_id, created_at, updated_at populated.*

## 9. Writing the "Get All Users" API Query [105:01 – 112:51]

Goal: an endpoint that returns the full list of users, with each user's profile info embedded in the same response so the frontend doesn't need a second call.

- Convention: write the query starting from the **FROM** clause rather than SELECT first, "so that you know exactly where you are drawing your data from."
- `FROM users u` — assigns `u` as an **alias** for `users`; a short alias "makes it more convenient to refer to that table again and again in that query."
- `LEFT JOIN user_profiles up ON u.id = up.user_id` — a **LEFT JOIN** is used (not INNER JOIN) because it's possible for a user to exist with no corresponding `user_profiles` row (they may have "never edited their user profile"). An INNER JOIN would silently drop such users from the results, since it requires a match on both sides; LEFT JOIN still returns the user row (with a null profile) even without a match.
- `SELECT u.*, to_jsonb(up.*) AS profile` — `to_jsonb()` is a built-in Postgres function that converts an entire matched row into a JSON(B) value; this embeds the whole `user_profiles` row as a nested `profile` field inside each returned user row.
- `ORDER BY u.created_at DESC` — because relational query results come back "in a random format" with no guaranteed order, any list-returning query should explicitly sort; here, newest-first, since the presenter wants "to return the data in the reverse order of when they were created so that the user can see all the latest users."

Final query:

```sql
select u.*, to_jsonb(up.*) as profile
from users u
left join user_profiles up
on u.id = up.user_id
order by u.created_at desc;
```

Demoed result: all 4 seeded users returned, each with the standard `users` columns (id, email, full_name, password_hash, created_at, updated_at) plus a nested `profile` JSONB object — e.g. John Doe's profile shows `{"bio": "Project Manager with 5 years experience", "phone": "+1234567891", "user_id": "...", "avatar_url": "https://example.com/avatar1.jpg", "created_at": "...", "updated_at": "..."}`.

This maps to an endpoint like `GET /v1/users`. The presenter notes that the serialization/deserialization overhead from here on varies by backend language — lighter in JavaScript/TypeScript/Node.js, heavier in Go, "because it has to deserialize into its own struct, then that struct will be sent by serializing into a JSON format" before going out over the network.

![GET all users — query and results](images/25_get_all_users_query_results.jpg)
*[~110:35] Table Plus: the `select u.*, to_jsonb(up.*) as profile from users u left join user_profiles up on u.id = up.user_id` query, its 4-row result set, and John Doe's expanded `profile` JSONB panel on the right.*

## 10. Parameterized Queries, SQL Injection & Getting a Single User [112:51 – 119:52]

Target endpoint: `GET /v1/users/:userId` (a dynamic path parameter).

- **Parameterized query** — described as "a safety mechanism provided by databases": before running a query you declare a named placeholder ("slot") for a value, and supply that value separately at execution time. Critically, "whatever information I provide here, it will be a string" — it is *always* treated as literal data, never as part of the executable SQL structure: "no more power should be given to this particular string."
- **SQL injection** — the vulnerability this prevents. If a query were built by concatenating raw strings together instead of using parameters, a malicious value like `DELETE FROM users` placed into an unguarded slot could get executed as part of the SQL statement. With a true parameterized query, that same string is simply escaped as inert text and "will not be considered as a SQL query."
- In a real backend, the database driver or ORM for whatever language is being used (Node.js, Go, Rust, Python, etc.) handles the actual parameter binding; Table Plus's SQL editor offers its own "Variables" dialog to fill in placeholder values purely for the purposes of this demo, standing in for what the driver would normally do.

![Parameterized query / SQL injection diagram](images/26_parameterized_query_sql_injection_diagram.jpg)
*[~116:58] Whiteboard: "Parameterized Query" and "SQL Injection," with a slot/arrow diagram between them.*

Demoed query:

```sql
select u.*, to_jsonb(up.*) as profile
from users u
left join user_profiles up
on u.id = up.user_id
where u.id = :userId
order by u.created_at desc;
```

The on-screen Variables dialog is first shown with a placeholder value, `'something'`, sitting in the `:userId` slot (the transcript's own example of a "dangerous" string at this point is spoken only conceptually, using `DELETE FROM users` — the literal word `'something'` visible on screen is not narrated as an SQL-injection test, just an unfilled/placeholder value at that moment) before the real UUID is pasted in.

![GET single user — parameter dialog](images/27_get_single_user_param_dialog.jpg)
*[~118:15] Table Plus "Variables" dialog: `:userId` = `'something'`, alongside the full query including the `WHERE u.id = :userId ORDER BY u.created_at DESC` clause.*

Then run again with an actual valid user UUID — returns exactly that one user's row plus their embedded profile JSON.

![GET single user — result](images/28_get_single_user_result.jpg)
*[~118:50] Result for a real user ID: 1 row (John Doe) with full columns and expanded `profile` JSON in the side panel.*

Conceptually: the frontend calls the endpoint with a real user ID from a URL path parameter; that value is routed through handler → service → repository layers in the backend and ultimately bound into the parameterized query's slot before execution; the result is serialized to JSON and returned to the frontend.

## 11. Dynamic Filtering, Sorting & Pagination [119:52 – 131:39]

Motivation: list-returning endpoints (get-all-users, get-all-projects, get-all-tasks, ...) commonly need to support some combination of dynamic filtering, sorting, and pagination via query parameters, on top of the base query. Constructing that dynamically inside a plain SQL editor (rather than in actual backend code with a real query builder/ORM) is awkward to show directly, so the presenter demonstrates the underlying mechanics conceptually using more parameters:

- **`page`** — defaults to 1 if the client doesn't supply it.
- **`limit`** — defaults to something sensible (e.g. 10 or 20) if not supplied.
- **`letter`** — a filter parameter (first letter of the name to filter by). In a real backend, if the client doesn't supply it, it should be **omitted from the query entirely** (not set to null) — "when constructing our query dynamically we check that if the user has passed this query parameter or not; if they have, we include it in the WHERE clause; if they have not, then we don't include it at all."
- **`sortBy`** — only a safelisted set of fields should ever be accepted as a sort target (example given: `full_name`, `email`, or `created_at`) — user input should never be allowed to name an arbitrary column directly. Defaults to `created_at` if not supplied.
- **`sortOrder`** — `ascending` or `descending`; defaults to descending if not supplied.
- With no query parameters supplied at all, the effective default request becomes: page 1, limit 10, sorted by `created_at` descending.

![Dynamic query parameters diagram](images/29_dynamic_query_params_diagram.jpg)
*[~124:18] Whiteboard: `page = ||1`, `limit = ||10`, `letter = ||null`, `sortBy = "full_name"|"email"|"created_at"`, `sortOrder = "asc"|"desc"`.*

### Filtering with ILIKE

```sql
where u.full_name ILIKE :letter || '%'
```

`ILIKE` is a case-insensitive `LIKE` pattern match ("it does not matter [if it] is upper case or lower case, it will still try to match the pattern"). Concatenating the supplied letter with `%` means "give us all the names which is starting with the letter [x] but we don't care whatever comes after that." Demoed with `:letter = 'j'` → 2 rows (John Doe, Jane Smith); with `'x'` → 0 rows (no users start with X); with `'a'` → 1 row (Alice Brown).

![ILIKE filter demo](images/30_ilike_filter_demo.jpg)
*[~126:40] Full query with `WHERE u.full_name ILIKE :letter || '%'` and `:letter = 'j'`, returning John Doe and Jane Smith.*

### Dynamic sorting

```sql
order by :sortBy :sortOrder
```

Demoed with `:sortBy = u.email`, `:sortOrder = desc` → John Doe, then Jane Smith (descending by email). Re-run with `sortOrder = asc` → Jane Smith, then John Doe. Note called out: because the base query aliases the table as `u`, any dynamically-supplied sort column must match that alias (e.g. pass `u.email`, not a bare `email`), to keep the constructed query valid.

![Dynamic ORDER BY demo](images/31_orderby_dynamic_demo.jpg)
*[~129:00] Full query including `ORDER BY :sortBy :sortOrder`, plus the Variables dialog with `letter='j'`, `sortBy=u.email`, `sortOrder` being set.*

### Pagination

```sql
... offset :page limit :limit
```

The presenter is careful to separate the **user-facing "page" concept** (1-indexed — page 1, page 2, ...) from the **actual SQL `OFFSET` value** (0-indexed): *"in the actual backend the user will pass pages from one to whatever the maximum amount... but since we are talking about the actual database query here, we have to pass the first page as zero."* Demoed with `page = 0, limit = 1` → returns Jane Smith (first row of the `j`-filtered, email-ascending set); with `page = 1 (offset 1), limit = 1` → returns John Doe (second row) — confirming the pagination behaves correctly against the sorted/filtered set.

![Pagination demo](images/32_pagination_demo.jpg)
*[~130:45] Full query (`ILIKE` filter + dynamic `ORDER BY` + `OFFSET :page LIMIT :limit`) with the Variables dialog: `letter='j'`, `sortBy=u.email`, `sortOrder=asc`, `page=0`, `limit=1`.*

## 12. Creating and Updating Users [131:39 – 139:12]

### `POST /v1/users` — create user

```sql
insert into users (email, full_name, password_hash)
values (:email, :fullName, :passwordHash)
returning *;
```

`password_hash` would be computed by hashing the plaintext password in application code before being passed as a value here — "we don't directly store the plain text value of the password, we hash the password and store it." `RETURNING *` returns the newly-created row directly from the `INSERT` statement. Demoed with `email='test@gmail.com'`, `full_name='Test Test'`, and a placeholder hash value → returns the one new row, also confirmed afterward by looking directly at the `users` table.

![INSERT ... RETURNING for a new user](images/33_insert_user_returning.jpg)
*[~133:20] Full `INSERT INTO users (...) VALUES (...) RETURNING *` query and its result: the new `test@gmail.com` / "Test Test" row with generated `id`/`created_at`/`updated_at`.*

### `PATCH .../profile` — partial update

```sql
update user_profiles
set bio = :bio, phone = :phone
where user_id = :userId
returning *;
```

For a **PATCH**-style update, the query must be constructed dynamically based on exactly which fields the client actually sent — "depending on what are the fields they are passing we only have to update that field; for all the other fields we don't touch that." In the demoed example the client sent only `bio` and `phone` (not `avatar_url`), so only those two columns appear in the `SET` clause. Demoed with `bio='Updated bio'`, `phone='+91234534534'`, and a real `userId` → confirms both fields update for that user.

![UPDATE user_profiles (partial update)](images/34_update_user_profile.jpg)
*[~136:55] Full `UPDATE user_profiles SET bio = :bio, phone = :phone WHERE user_id = :userId RETURNING *` query with the Variables dialog (`bio`, `phone`, `userId` filled in).*

This section closes by pointing out that the `updated_at` column doesn't automatically reflect "now" after such an update unless the app explicitly sets it — which the presenter defers to a **trigger**-based solution, but first detours into **indexes**.

## 13. Database Indexes [139:12 – 161:13]

Revisits the get-all-users query as motivation: it has a **JOIN condition** (`u.id = up.user_id`, an equality match) and an **ORDER BY** (`u.created_at DESC`, a sort) — both are exactly the kinds of operations indexes accelerate.

- **Book-index analogy**: a book's index lets a reader jump straight to a specific chapter's page number instead of manually flipping through dozens of preceding pages one at a time. The presenter gives this example twice with two different page numbers for the same "chapter 4" example — "chapter 4 starts from page 54" (~142:15) and later "chapter 4... it starts from page 28" (~145:53) — reproduced here as a flag rather than resolved, since the transcript itself is inconsistent on the exact number.
- **Without an index**: because these are **disk-based** databases (as established earlier in the video), rows are physically scattered across the disk with no guaranteed order. Looking up a row by some field without an index means a **sequential scan**: the database checks every row, one at a time, across different physical disk locations, until it finds a match — "it is a very tedious and a very time-taking and a very inefficient" approach once a table has millions or billions of rows (fine at ~6 rows, catastrophic at scale).
- **With an index**: Postgres maintains a separate, compact lookup structure mapping the indexed column's value → the row's actual disk location. Because that lookup structure is itself stored densely/sequentially, searching *it* is fast; once a match is found there, the database jumps straight to the corresponding disk location instead of scanning everything — "index is basically a lookup table... it can directly access whatever value that you have passed... and it can find the corresponding location of the entry."
- **Two properties of an index**:
  1. It's a lookup table from a field's value to a row's location, enabling direct lookups instead of full scans.
  2. It has an **order** (ascending or descending) — matching an index's order to a query's `ORDER BY` direction lets the database return already-sorted results straight from the index instead of re-sorting on the fly.
- **General rule of thumb** — a field is a candidate for indexing if it's involved in:
  - a **JOIN condition**, or
  - a **WHERE clause**, or
  - a **sort (ORDER BY) condition**
  ...*and* the query using it is executed frequently enough to justify the cost.
- **Cost/trade-off**: every `INSERT` or `UPDATE` must also update every index touching the affected row, adding overhead — "as a backend engineer you have to evaluate these conditions [and decide] whether the overhead of maintaining an index is worth it or not... it depends on how frequently your database query is executed." Indexes can be created speculatively and dropped later if a query turns out to be rarely used: "if in the future you see that that query is not being frequently called, then you can just go ahead and delete that index."
- Aside: a table's **primary key column is automatically indexed by default** by Postgres — no manual index is needed for it, which is why the reasoning below only targets *foreign key* and *sort/filter* columns explicitly.

![Book-index analogy and index ordering](images/35_book_index_diagram.jpg)
*[~149:15] Whiteboard: book-index lookup analogy ("chapter → page → location") alongside "asc / desc" index-ordering notes.*

### Concrete indexes created

```sql
CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_users_created_at ON users(created_at DESC);
CREATE INDEX idx_tasks_project_id ON tasks(project_id);
CREATE INDEX idx_tasks_assigned_to ON tasks(assigned_to);
CREATE INDEX idx_tasks_created_at ON tasks(created_at DESC);
CREATE INDEX idx_tasks_status ON tasks(status);
CREATE INDEX idx_project_members_project_id ON project_members(project_id);
CREATE INDEX idx_project_members_user_id ON project_members(user_id);
CREATE INDEX idx_projects_owner_id ON projects(owner_id);
CREATE INDEX idx_projects_created_at ON projects(created_at DESC);
```

Reasoning given for each:

- `idx_users_email` — `email` appears in JOIN/WHERE conditions when looking a user up by email.
- `idx_users_created_at` (descending) — matches the default `ORDER BY created_at DESC` used by the get-all-users endpoint.
- `idx_tasks_project_id` — `tasks.project_id` is a foreign key (not auto-indexed the way a primary key is) used in the JOIN for "get all tasks of a particular project."
- `idx_tasks_assigned_to` — supports "get all tasks of a particular user" (joining `users` to `tasks` on `assigned_to`).
- `idx_tasks_created_at` (descending) — supports returning the latest tasks first.
- `idx_tasks_status` — supports filtering the get-all-tasks endpoint by a given status (e.g. only `pending` tasks) via a WHERE clause.
- `idx_project_members_project_id` / `idx_project_members_user_id` — same JOIN-column reasoning applied to the many-to-many linking table.
- `idx_projects_owner_id` / `idx_projects_created_at` — same reasoning applied to `projects`' foreign key and default sort field.

![All CREATE INDEX statements + trigger function](images/36_index_and_trigger_function_sql.jpg)
*[~152:14] Full migration file: all ten `CREATE INDEX` statements above, followed by `CREATE OR REPLACE FUNCTION update_updated_at_column()` and the start of the `CREATE TRIGGER` statements (see next section).*

## 14. Triggers [161:13 – 165:23]

Returns to the unresolved `updated_at` problem: after an `UPDATE`, `updated_at` should reflect "now," but nothing does that automatically. Two approaches are named:

1. **Manual** — explicitly set `updated_at = <current timestamp>` via an extra parameter in every UPDATE statement from application code.
2. **Trigger-based** (the approach taken) — "you can set a particular condition, and when that condition is met you can perform some action."

Trigger function:

```sql
CREATE OR REPLACE FUNCTION update_updated_at_column()
RETURNS TRIGGER AS $$
BEGIN
    NEW.updated_at = CURRENT_TIMESTAMP;
    RETURN NEW;
END;
$$ language 'plpgsql';
```

Triggers created on every table that has an `updated_at` column, each firing `BEFORE UPDATE ... FOR EACH ROW` and executing the shared function above:

```sql
CREATE TRIGGER update_users_updated_at
    BEFORE UPDATE ON users
    FOR EACH ROW
    EXECUTE FUNCTION update_updated_at_column();

CREATE TRIGGER update_user_profiles_updated_at
    BEFORE UPDATE ON user_profiles
    FOR EACH ROW
    EXECUTE FUNCTION update_updated_at_column();

CREATE TRIGGER update_projects_updated_at
    BEFORE UPDATE ON projects
    FOR EACH ROW
    EXECUTE FUNCTION update_updated_at_column();

CREATE TRIGGER update_tasks_updated_at
    BEFORE UPDATE ON tasks
    FOR EACH ROW
    EXECUTE FUNCTION update_updated_at_column();

CREATE TRIGGER update_project_members_updated_at
    BEFORE UPDATE ON project_members
    FOR EACH ROW
    EXECUTE FUNCTION update_updated_at_column();
```

The down migration for this file drops all five triggers, then the function, then all ten indexes.

![All CREATE TRIGGER statements](images/37_create_trigger_sql.jpg)
*[~162:14] Full migration file: the trigger function, then all five `CREATE TRIGGER ... BEFORE UPDATE ... FOR EACH ROW ...` statements (users, user_profiles, projects, tasks, project_members), with a highlight circle around the `users` trigger.*

- Applied via `dbmate up`. Re-running the earlier `UPDATE user_profiles` query with a new bio value and then inspecting that row confirms `updated_at` now reflects the actual current timestamp (differing from the original `created_at`) — "this is the current time when I am recording this video and this is the current date and time, the timestamp accurately matches, so our trigger accurately worked."

![Trigger demo: updated_at auto-refreshed](images/38_trigger_demo_result.jpg)
*[~163:45] Result row after an `UPDATE`, with `updated_at` (circled) showing a new timestamp distinct from `created_at`, confirming the trigger fired.*

### Wrap-up [163:56 – 165:23]

Writing out the database query for every single endpoint of the project-management API "is going to take a lot of time — at least a few hours more," so the presenter stops here, leaving the remaining endpoints as an exercise for the viewer to complete using the same JOIN / parameterized-query / index / trigger patterns covered in this video, pointing back at the full endpoint list designed in the earlier API-design video.

![Full API endpoint list (from the earlier API-design video)](images/39_api_endpoints_wrapup.jpg)
*[~164:05] The presenter scrolls back to this whiteboard (originally drawn in the earlier API-design video) as a closing reference: color-coded endpoint list — users (GET/POST/PATCH/DELETE `/api/users[...]`), projects, tasks, project members, and search endpoints (`GET /api/search/...?q=query`) across all four resource types.*

Closing statement: this covers *"pretty much 80% of what you are going to be doing as a backend engineer while you are dealing with databases"* — analyzing what payload comes from the client, dynamically constructing the right query, using parameterized queries to safely pass user-supplied values, executing that query, and returning the data.

---

## Key Takeaways

- A **database**, broadly, is any structured, persistent CRUD-capable storage system; in a backend/server context specifically it means a **disk-based** database (HDD/SSD), chosen over RAM-only storage because disk is far cheaper and more abundant, at the cost of speed — which is exactly why caches (Redis) live in RAM while primary databases live on disk.
- A **DBMS** exists to provide efficient CRUD, plus data organization, integrity, and security — problems that plain text files cannot solve (slow/error-prone parsing, no enforceable structure, and unsafe concurrent writes/lost updates).
- **Relational** databases (Postgres, MySQL, SQL Server) enforce a predefined schema for strong data integrity and use SQL; **non-relational** databases (MongoDB) trade schema enforcement for flexibility, pushing integrity checks into application code.
- **Postgres** is recommended as a strong default: open source, standard SQL (portable), highly extensible (~1400-page docs), reliable/scalable, and has first-class native JSON/JSONB support that removes most reasons to reach for MongoDB just for "flexible" data.
- Prefer `BIGSERIAL`/UUID primary keys; use `DECIMAL`/`NUMERIC` when accuracy matters (e.g. money) and `REAL`/`DOUBLE PRECISION` when small drift is tolerable and speed matters; prefer `TEXT` over `VARCHAR(n)`/`CHAR(n)` in Postgres specifically, enforcing any length limits at the application layer instead.
- **Migrations** (ordered, version-controlled SQL files applied by a CLI tool like dbmate) are how schema changes are tracked and rolled back over time; **seed data** belongs in its own migration, separate from schema changes.
- **ENUM** types buy both data integrity (DB-level validation) and documentation (a self-describing set of legal values) for fields with a small fixed set of allowed values.
- Key constraints: `PRIMARY KEY` (implies NOT NULL + UNIQUE), `NOT NULL` (should be the default for most columns), `UNIQUE`, `CHECK` (custom validation conditions), and foreign keys with **referential integrity** actions (`RESTRICT`, `CASCADE`, `SET NULL`, `SET DEFAULT`).
- Relationship patterns: **one-to-one** (child table's PK = FK to parent), **one-to-many** (FK column on the "many" side, not its PK), **many-to-many** (a separate linking table with a composite primary key over both foreign keys).
- **Parameterized queries** are the standard defense against **SQL injection** — user-supplied values are always bound as inert data, never as executable SQL structure.
- Dynamic list endpoints should safelist sortable columns, omit absent filters entirely (rather than passing null), and remember that a user-facing "page" (1-indexed) must be translated to a 0-indexed SQL `OFFSET`.
- **Indexes** turn an O(n) sequential scan into a fast lookup for columns used in JOINs, WHERE clauses, or ORDER BY — at the cost of extra write-time overhead on every INSERT/UPDATE, so they should be added deliberately based on real query frequency (and primary keys are already indexed automatically).
- **Triggers** (e.g. `BEFORE UPDATE ... FOR EACH ROW`) can automate bookkeeping like refreshing an `updated_at` timestamp, without relying on every piece of application code to remember to do it manually.

---

*Method: transcript, chapters (none available), and storyboard sprite sheets fetched via yt-dlp; segment boundaries located via frame-diff on the screen-recording region (excluding the presenter's webcam PiP) cross-referenced against the transcript; frames captured at native 1920×1080 by downloading the video (format 299) and extracting exact timestamps with PyAV, refining several targets with brightness/temporal scans to land on the clean, most-complete state of each whiteboard drawing or code screen.*
