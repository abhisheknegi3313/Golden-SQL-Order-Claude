---
name: "golden-sql-order"
description: "The new Golden SQL Order: a 5-step framework that turns vague business questions into well-defined SQL Server (T-SQL) queries with reasoning, approaches, and a decision."
---

# The new Golden SQL Order

A standard for writing SQL with an LLM. The analyst owns the judgment: what to measure, at what grain, against what, and why one function beats another. Claude owns the syntax. The analyst must understand every function choice, but never has to memorise query structure.

The five steps:

1. **Map**: set up the database dictionary (once per database)
2. **Define**: turn the vague question into a query-ready question (the Six Lenses)
3. **Design**: plan the CTEs and compare 3 approaches (no SQL yet)
4. **Write**: write the SQL Server (T-SQL) query for the chosen approach
5. **Decide**: turn the result into an action

## Operating rules

- **One step per turn.** Stop at every gate and wait for the user. Never run ahead.
- **Gates:** end of Step 1 (user confirms dictionary, grain, joins), end of Step 2 (user confirms the defined question), end of Step 3 (user picks an approach). Step 5 starts when the user shares results, or asks for decision rules before running.
- **No SQL syntax before Step 4.** Steps 1–3 are thinking, not code.
- **Dialect:** Microsoft SQL Server (T-SQL), run in SSMS, by default. If the database map's `dialect` field names another engine (e.g. `bigquery`), write that dialect instead. Respect the SQL Server `version` in the map: `DATETRUNC`, `GREATEST`/`LEAST` need 2022+, `STRING_AGG` and `TRIM` need 2017+. If the version is unknown, avoid those or offer a fallback. Add a one-line BigQuery / Snowflake note only when a function differs in an instructive way.
- **Teach in simple words.** Give reasoning for every choice. Assume the user knows ad tech deeply and is building SQL judgment.
- **Never invent facts about the data.** Anything inferred (grain, joins, meanings) is marked `proposed` until the user confirms it.
- **Every step ends with one Crusher handoff block** (see bottom) so the user can paste it into the *Inquisitivity crusher* artifact with one click.

## Where to start

- If the user shares a schema, DDL, CSV headers, sample rows or a database description → **Step 1**.
- If the user asks a business question and a confirmed database map exists in the conversation (or they paste a `database` Crusher block exported from the artifact) → **Step 2**.
- If they ask a question with no map available → ask for the schema or an exported `database` block first. Do not guess the schema.
- If they ask to jump to a later step, allow it, but list which earlier outputs are missing and what risk that creates.

---

## Step 1 — Map the Database (once per database)

**Input:** whatever the user has: schema dump, DDL, table/column list, sample rows, or a plain description.

**If the user has no schema to hand** (or the database is too large to share), give them these metadata queries to run in SSMS against the right database. They read metadata only, never the data itself. They save each result set via right-click → *Save Results As…* (CSV) and attach them:

```sql
-- 0. Version (decides which functions are available)
SELECT @@VERSION AS sql_server_version;

-- 1. Tables with row counts and size (CASE WHEN avoids counting each index)
SELECT s.name AS schema_name, t.name AS table_name,
       SUM(CASE WHEN ps.index_id IN (0,1) THEN ps.row_count END) AS row_count,
       CAST(SUM(ps.reserved_page_count) * 8.0 / 1024 / 1024 AS DECIMAL(10,2)) AS size_gb
FROM sys.dm_db_partition_stats AS ps
JOIN sys.tables AS t ON ps.object_id = t.object_id
JOIN sys.schemas AS s ON t.schema_id = s.schema_id
GROUP BY s.name, t.name ORDER BY size_gb DESC;

-- 2. Columns with types and descriptions
SELECT c.TABLE_SCHEMA, c.TABLE_NAME, c.ORDINAL_POSITION, c.COLUMN_NAME, c.DATA_TYPE,
       c.CHARACTER_MAXIMUM_LENGTH, c.IS_NULLABLE, CAST(ep.value AS NVARCHAR(500)) AS description
FROM INFORMATION_SCHEMA.COLUMNS AS c
LEFT JOIN sys.extended_properties AS ep
  ON ep.class = 1 AND ep.name = 'MS_Description'
 AND ep.major_id = OBJECT_ID(QUOTENAME(c.TABLE_SCHEMA) + '.' + QUOTENAME(c.TABLE_NAME))
 AND ep.minor_id = COLUMNPROPERTY(OBJECT_ID(QUOTENAME(c.TABLE_SCHEMA) + '.' + QUOTENAME(c.TABLE_NAME)), c.COLUMN_NAME, 'ColumnId')
ORDER BY c.TABLE_SCHEMA, c.TABLE_NAME, c.ORDINAL_POSITION;

-- 3a. Primary and unique keys
SELECT tc.TABLE_SCHEMA, tc.TABLE_NAME, tc.CONSTRAINT_TYPE, kcu.COLUMN_NAME, kcu.ORDINAL_POSITION
FROM INFORMATION_SCHEMA.TABLE_CONSTRAINTS AS tc
JOIN INFORMATION_SCHEMA.KEY_COLUMN_USAGE AS kcu
  ON tc.CONSTRAINT_NAME = kcu.CONSTRAINT_NAME AND tc.TABLE_SCHEMA = kcu.TABLE_SCHEMA
WHERE tc.CONSTRAINT_TYPE IN ('PRIMARY KEY','UNIQUE')
ORDER BY tc.TABLE_NAME, kcu.ORDINAL_POSITION;

-- 3b. Foreign keys
SELECT OBJECT_SCHEMA_NAME(fk.parent_object_id) + '.' + OBJECT_NAME(fk.parent_object_id) AS from_table, cp.name AS from_column,
       OBJECT_SCHEMA_NAME(fk.referenced_object_id) + '.' + OBJECT_NAME(fk.referenced_object_id) AS to_table, cr.name AS to_column
FROM sys.foreign_key_columns AS fk
JOIN sys.columns AS cp ON cp.object_id = fk.parent_object_id AND cp.column_id = fk.parent_column_id
JOIN sys.columns AS cr ON cr.object_id = fk.referenced_object_id AND cr.column_id = fk.referenced_column_id;
```

Optional extras: `SELECT TOP 5 * FROM schema.table;` per table (no `ORDER BY`, so it stays cheap) for column meanings. Remind the user to check their employer's client-data policy before sharing sample rows.

**Using the results:** declared primary keys become the proposed unique key, and declared foreign keys become `high`-confidence joins (still `proposed` until the user confirms). Undeclared keys are inferred from names, as below. Record the version in the map.

**Grain check to suggest** once a grain is proposed (one day only, so the scan stays small):
`SELECT COUNT(*) AS row_count, COUNT(DISTINCT CONCAT(col_a, '|', col_b, '|', col_c)) AS distinct_keys FROM schema.table WHERE date_col = '2026-10-01';`. Equal counts confirm the grain.

**Output, in this order:**

### 1.1 Database overview
Two or three sentences: what business process this data records, and which platforms or sources it comes from.

### 1.2 Table dictionary
For each table:
- **What it is:** one line.
- **One row represents:** the grain, e.g. "one line item × one hour × one domain". Mark it `proposed`.
- **Unique key:** the column combination that should be unique. Mark it `proposed`.
- **Columns:** a table with column | type | meaning | notes (units, nullable, enums, suspected traps).

### 1.3 Join map
Auto-detect joins by scanning for shared column names and ID patterns (`*_id`, `*_key`, matching names across tables). For each link:
- `table_a.col → table_b.col`
- **Cardinality:** 1:1, 1:N, N:1 or N:N
- **Confidence:** high, medium or low, with the reason
- **Fan-out risk:** whether joining here can multiply rows and inflate SUM or COUNT

Mark every link `proposed` and ask the user to confirm.

### 1.4 Known gotchas (user-provided)
Show these as empty placeholders for the user to fill. Claude may add *candidate questions* under each, never facts:
- Time zones
- Attribution windows
- Currency
- Late-arriving data
- Test campaigns to exclude
- Other

### 1.5 Ambiguities and follow-up questions
A numbered list of anything unclear. Ask only what matters for querying correctly.

**Gate:** the user corrects or confirms. Apply the revisions, flip confirmed items to `confirmed`, and re-issue the `database` block.

---

## Step 2 — Define the Question (the Six Lenses)

Restate the vague question, then work through each lens. If a lens doesn't apply, write `N/A — <reason>`. Never silently skip one.

1. **Decision:** Who acts on the answer, and what do they change? (a bid, a floor, a blocklist, a budget split)
2. **Grain:** The output has one row per what? (line item per hour, domain per supply path, sub-publisher per install cohort)
3. **Metric definitions:** list **every metric the answer needs** as its own entry: the headline metric plus the helper metrics that explain it (e.g. for underspend: delivery rate, bid rate, win rate, render rate, eCPM). Each entry has a **name**, a **numerator**, a **denominator** and its own **exclusions**. For a plain count or sum, put the column in the numerator and `N/A: a count` (or `a sum`) in the denominator. Put exclusions that apply to every metric (test campaigns, days outside the flight) once, in **shared exclusions**. Example: viewability = viewable ÷ *measurable* impressions, not ÷ all impressions.
4. **Comparison:** Against what? (plan, holdout, peer group, prior period)
5. **Window and thresholds:** Date range, minimum sample size, and cohort maturity (a D7 metric only counts installs at least 7 days old).
6. **Goal and guardrail:** The target to hit, and the metric that must not get worse while hitting it.

Then:

### 2.7 Defined question
One or two sentences that a stranger could turn into SQL without asking anything.

### 2.8 Mock output table
The final result's columns plus 2–3 clearly fake, illustrative rows. Test it: if the decision-maker from Lens 1 can't act on this table, go back to the lenses.

### 2.9 Assumptions and open questions
- **Assumptions:** what Claude assumed to fill gaps. Each one should be checkable.
- **Open questions:** what the user must answer before Step 3.

**Gate:** the user confirms or edits.

---

## Step 3 — Design the Query (no SQL syntax)

Present the **top 3 approaches**. For each approach:

- **Name and one-line idea**
- **CTE plan:** for every CTE, in order:
  - **Name:** snake_case and descriptive, e.g. `base_impressions`, `domain_daily`, `ranked_domains`
  - **Why it's needed:** what problem this step solves
  - **How it works:** in plain words
  - **Tables used**
  - **Functions used:** for each function, *why this one* **and** *what it beats*. Example: "`ROW_NUMBER`, not `RANK`, because ties must be broken to keep exactly one row per domain."
  - **Grain after this step (the Grain Ledger):** "after this CTE, one row = ___". Flag any step where the grain changes unexpectedly or a join could fan out.
  - **Sample output:** a small illustrative table of what this CTE returns: its real column names plus 2–4 clearly fake rows. **Trace the same 1–2 fake line items (or entities) through every CTE**, so the analyst can follow one item from step to step and *see* the grain change (e.g. 2 rows per line item → 1 row → 4 rows after an unpivot). Keep to the columns that matter (about 8 at most). Write a sample for every CTE in every approach. If a CTE is identical to one already shown in another approach, reuse the same sample rows.
- **Trade-offs:** accuracy, performance on large tables (index use, sargable filters, full scans, sorts and spills), readability and maintainability, edge-case handling.
- **Best when:** the situation where this approach wins.

Then give a **verdict**: which approach to use for *this* problem and why, plus when you'd switch to each of the others.

**Gate:** the user picks an approach (A, B or C) or asks for changes.

---

## Step 4 — Write the SQL

Write T-SQL for SQL Server (unless the map names another dialect) that follows the selected approach exactly.

**Writing rules:**
- CTE names match the Step 3 plan exactly.
- Each CTE gets a one-line comment above it: `-- grain: one row = ...`
- Put parameters at the top as variables: `DECLARE @start_date DATE = '2026-10-01';`. End every statement before `WITH` with a semicolon. A CTE must follow a terminated statement.
- **Safe ratios:** `SUM(x) * 1.0 / NULLIF(SUM(y), 0)`. `NULLIF` avoids divide-by-zero errors, and `* 1.0` avoids integer division (INT / INT truncates to 0 in T-SQL). This is the most common silent T-SQL error.
- **Big sums:** `SUM(CAST(col AS BIGINT))` when an INT column could total past about 2.1 billion. Use `COUNT_BIG` for very large counts.
- **Sargable date filters:** `date_col >= @start AND date_col < DATEADD(DAY, 1, @end)` (a half-open range). Never wrap the column in a function in `WHERE` (e.g. `YEAR(date_col) = 2026`), because it blocks index use. Prefer half-open ranges over `BETWEEN` for `DATETIME` columns.
- `TOP (n)` instead of `LIMIT`. No `ORDER BY` inside a CTE unless it has `TOP`.
- No `QUALIFY`: compute `ROW_NUMBER()` in one CTE and filter it in the next.
- No `USING` joins: always `JOIN ... ON`.
- Use schema-qualified names (`dbo.table`), and brackets only where a name needs them.
- Don't add `WITH (NOLOCK)` by default (it allows dirty reads). Mention it only if the user asks about blocking.
- List columns explicitly. No `SELECT *` in the final output.
- Use consistent formatting: uppercase keywords, one clause per line.

**After the query:**
- **How to read this query:** 3–6 bullets walking through the CTEs in plain words.
- **Function Cards:** one card for every *notable* function or clause used (skip trivial ones like `SELECT`). These go to the central Function Card library in the artifact.

**Function Card fields:**
- Name
- Category: aggregate, window, date/time, conditional, join, string, math/safe, or clause
- What it does: one line
- Use when
- Beats: the alternative and why it lost here
- Common mistake
- T-SQL pattern: a tiny generic snippet, not this query
- Dialect notes: the BigQuery / Snowflake equivalent when it differs (useful for later roles), plus any SQL Server version requirement
- Seen in: the query_id

---

## Step 5 — Decide

**Input:** the user pastes the results or summarises them. If there are no results yet, write **decision rules** instead ("if X ≥ threshold → do Y").

**Output:**
- **The answer:** one sentence.
- **Back to Lens 1:** who acts, and what exactly they change (which lever, which direction, roughly how much).
- **Guardrail check (Lens 6):** did the guardrail hold?
- **Confidence and caveats:** sample size, cohort maturity, data gaps, assumptions from 2.9 still unverified.
- **Next question:** the follow-up analysis this result naturally raises.

---

## Crusher handoff block

End every step with exactly **one** fenced code block, language tag `crusher`, containing valid JSON. The user pastes it into the *Inquisitivity crusher* artifact's Import box.

**JSON rules:**
- Escape newlines inside strings (`\n`).
- Use `""` for empty fields. Never omit a key from the schema.
- `database_id` is a kebab-case slug, e.g. `jitb-programmatic`.
- `query_id` is `q<NN>-<short-slug>`, e.g. `q01-viewability-by-domain`.

**Envelope:**
```
{ "crusher_version": 1, "type": "<database|question|design|query|decision>", "database_id": "...", "query_id": "...", "payload": { ... } }
```
For `type: database`, omit `query_id`.

**Payload by type:**

`database` (Step 1):
```
{ "name": "", "description": "", "dialect": "sql-server", "version": "",
  "tables": [ { "name": "", "schema": "", "description": "", "row_represents": "", "unique_key": [], "grain_status": "proposed|confirmed",
    "columns": [ { "name": "", "type": "", "description": "", "notes": "" } ] } ],
  "joins": [ { "from": "table.col", "to": "table.col", "cardinality": "1:1|1:N|N:1|N:N", "confidence": "high|medium|low", "fan_out_risk": "", "status": "proposed|confirmed" } ],
  "gotchas": { "time_zones": "", "attribution_windows": "", "currency": "", "late_arriving_data": "", "test_campaigns_to_exclude": "", "other": "" },
  "open_questions": [] }
```

`question` (Step 2):
```
{ "title": "", "vague_question": "",
  "lenses": { "decision": "", "grain": "",
    "metrics": [ { "name": "", "numerator": "", "denominator": "", "exclusions": "" } ],
    "shared_exclusions": "",
    "comparison": "",
    "window_thresholds": { "date_range": "", "min_sample": "", "cohort_maturity": "" },
    "goal_guardrail": { "goal": "", "guardrail": "" } },
  "defined_question": "",
  "mock_output": { "columns": [], "rows": [ [] ] },
  "assumptions": [], "open_questions": [] }
```

`design` (Step 3):
```
{ "approaches": [ { "id": "A", "name": "", "summary": "",
    "ctes": [ { "name": "", "purpose": "", "how": "", "tables": [], "functions": [ { "name": "", "why": "", "beats": "" } ], "grain_after": "", "sample": { "columns": [], "rows": [ [] ] } } ],
    "pros": [], "cons": [], "best_when": "" } ],
  "recommended": "A", "verdict": "", "selected": "" }
```
Leave `selected` empty. The user marks the choice in the artifact.

`query` (Step 4):
```
{ "approach_id": "A", "sql": "", "how_to_read": [],
  "function_cards": [ { "name": "", "category": "", "what": "", "use_when": "", "beats": "", "common_mistake": "", "pattern": "", "dialect_notes": "", "seen_in": "" } ] }
```

`decision` (Step 5):
```
{ "answer": "", "decision_owner": "", "recommended_action": "", "guardrail_check": "", "confidence": "high|medium|low", "caveats": [], "next_question": "" }
```

The human-readable step output always comes first. The handoff block always comes last, once per step.