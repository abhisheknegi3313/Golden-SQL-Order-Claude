# The new Golden SQL Order

**A five-step framework for writing SQL with AI: the analyst owns the thinking, the AI owns the syntax.**

Modern analysts don't need to memorise query syntax. They do need to know *what* to measure, *at what grain*, *against what*, and *why one function beats another*. The new Golden SQL Order turns that judgment into a repeatable process. A companion workbench, **Inquisitivity crusher**, keeps every decision on record.

This repository contains:

| Part | What it is |
|---|---|
| **The skill** (`skill/golden-sql-order/SKILL.md`) | A Claude skill that walks Claude and the analyst through the five steps, one gate at a time |
| **Inquisitivity crusher** (`index.html`) | A single-page workbench that stores each database map, question, design, query and decision, and colour-codes the SQL |

---

## The five steps

| Step | Name | What happens |
|---|---|---|
| 1 | **Map** | Document the database once: what each row means (grain), the unique keys, how tables join (and where joins multiply rows), and the gotchas every query must respect. |
| 2 | **Define** | Turn a vague business question into a precise one through **six lenses**: decision, grain, metric definitions (numerator, denominator and exclusions for each metric), comparison, window and thresholds, goal and guardrail. End with a mock output table and a list of assumptions. |
| 3 | **Design** | Compare three query plans *before writing any code*. Each CTE states why it exists, which functions it uses and what they beat, what one row means after it runs (the **Grain Ledger**), and a sample of its output. |
| 4 | **Write** | Write the SQL for the chosen plan, with a plain-words walkthrough and **Function Cards** that explain each function choice. |
| 5 | **Decide** | Close the loop: the answer, the action, who takes it, and whether the guardrail held. With no results yet, it produces "if X, do Y" decision rules. |

Claude stops after Steps 1, 2 and 3 for the analyst to confirm or correct. No SQL is written before Step 4.

---

## How the two parts work together

```
Claude chat (skill)  ──►  ```crusher { … }```  ──►  Inquisitivity crusher
        ▲                  (a JSON handoff block)            │
        └──────────  "Copy Step N prompt"  ◄─────────────────┘
```

1. Every step Claude completes ends with a **Crusher block**: a small JSON handoff.
2. Paste it into the workbench with **Paste a Crusher block**, and that step's fields fill themselves.
3. Edit anything in the workbench, then use **Copy Step N prompt** to send your current version back to Claude for the next step.

The workbench is the source of truth: your edits travel forward automatically.

---

## Getting started

### 1. Add the skill to Claude

Add the `skill/golden-sql-order` folder to Claude as a custom skill. See Claude's help pages for how to upload custom skills on your plan. Then start a chat with:

> Use the Golden SQL Order skill. Step 1: map this database.

### 2. Open the workbench

- **Hosted on Claude (saves your work):** [Inquisitivity crusher on claude.ai](https://claude.ai/artifact/MFPafF7bBGvMKG7E6BfzSr). Each signed-in person's databases and queries are stored privately to their own account.
- **This repository's `index.html` (GitHub Pages or a local file):** the full interface works, but **nothing is saved** between visits, because saving relies on Claude's artifact storage. Use **Copy backup** in the sidebar before closing the tab, and paste the backup into **Paste a Crusher block** to restore it.

### 3. Give Claude your schema without sharing your data

Step 1 needs table and column metadata, not rows. In the workbench, open a database and click **Get the SSMS schema queries**. Those queries read SQL Server's metadata views (`INFORMATION_SCHEMA`, `sys.*`): table sizes, columns, primary keys and foreign keys. A filtered version covers just a handful of tables from a large database.

---

## Dialect

The skill writes **Microsoft SQL Server (T-SQL)** by default and respects the server version recorded in Step 1 (for example, it avoids `DATETRUNC` before SQL Server 2022). Set a database's dialect to `bigquery` in its map and Claude writes BigQuery instead. Function Cards include BigQuery and Snowflake equivalents.

---

## Repository structure

```
.
├── index.html                      # Inquisitivity crusher (single self-contained page)
├── skill/
│   └── golden-sql-order/
│       └── SKILL.md                # The Claude skill
├── README.md
├── LICENSE
└── .gitignore
```

---

## A note on data privacy

Never commit real client data to this repository: no schema exports, query results, CSVs or workbench backups. The `.gitignore` blocks the most common file types, but check before every commit.

---

## License

Released under the [MIT License](LICENSE).

## Author

Built by **Abhi**, a programmatic advertising analyst moving into ad tech product, as a new standard for writing SQL with AI.
