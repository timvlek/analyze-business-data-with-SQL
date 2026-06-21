# Analyze business data with SQL

Off-platform Codecademy workspace for SQL-based business analysis projects.

## Project overview

This repository contains materials for the Analyze Business Data with SQL track, with a current focus on the Marketing Attribution project.

At the moment, this folder is organized around course/project reference links (`.URL`) and is ready for adding SQL query files, notes, and analysis outputs.

## Repository structure

```text
Analyze business data with SQL/
├── Marketing Attribution/
│   └── Marketing Attribution.URL
├── Analyze Business Data with SQL.URL
└── README.md
```

## Included resources

- `Analyze Business Data with SQL.URL`
  - Main course entry point.
- `Marketing Attribution/Marketing Attribution.URL`
  - Project link for the marketing attribution case study.

## Suggested workflow

1. Open the course and project links to review requirements.
2. Create local SQL scripts for each task, for example:
   - `01_data_exploration.sql`
   - `02_attribution_logic.sql`
   - `03_summary_metrics.sql`
3. Keep one query per logical question, with comments for assumptions.
4. Save final result tables/screenshots in a dedicated output folder as you progress.

## Recommended file organization (as you build)

```text
Analyze business data with SQL/
├── Marketing Attribution/
│   ├── sql/
│   │   ├── 01_data_exploration.sql
│   │   ├── 02_attribution_logic.sql
│   │   └── 03_summary_metrics.sql
│   ├── outputs/
│   │   ├── tables/
│   │   └── charts/
│   └── notes.md
└── README.md
```

## Typical analysis goals for attribution projects

- Identify first-touch and last-touch channels.
- Compare channel contribution to conversions.
- Calculate conversion rates by campaign/source.
- Surface trends over time (daily/weekly/monthly).
- Flag high-performing and under-performing channels.

## Learning outcomes

By completing this workspace, you can practice:
- writing analytical SQL queries with filtering, grouping, and window functions,
- translating business questions into measurable SQL outputs,
- validating attribution assumptions with reproducible query logic,
- communicating insights from SQL results.
