---
name: kela-feature-plan
description: Turn a newly described feature into a review-ready Markdown design plan before any implementation — covering feature logic, affected code locations, and table/schema changes written only as SQL. Never edits application code, configs, migrations, or data; never executes SQL or data operations. Use when the user describes a new feature/requirement and wants a plan, spec, impact analysis, schema design, or review document first. 中文触发：我要做一个新功能、帮我先出方案/设计文档、梳理功能逻辑和要改的代码、表结构怎么改、先不要改代码只生成文档给我审核。
---

# Feature plan document

Produce a **reviewable Markdown plan** from a feature description. The deliverable is the document; implementation is out of scope.

## Contract

- **Only write the plan document.** Do not edit application code, configs, migration files, tests, or scripts. The single permitted write is the Markdown plan file.
- **Schema changes are SQL text in the document only.** Never execute SQL, run migrations, change database state, or modify data. Provide DDL statements for review; do not provide or run data backfills/updates.
- **Read-only analysis first.** Use file reading, search, and `git` history to inspect the repo. Do not run the app, tests, migrations, seeders, package installs, or network calls.
- **Be concrete, not speculative.** Every code-impact point must cite real `file:line` locations found in the repo. Mark assumptions clearly; never invent tables, fields, or endpoints.
- **Ask only the important questions.** No fixed question count. Include only questions about core logic or decisions that materially affect functionality, data, permissions, billing, or delivery. Skip minor or self-evident details; if a sensible default exists, state it as an assumption instead of asking. Each question must be short, plain-language, one sentence with options and a recommended default. No nested or multi-part questions.
- **Respect the user's language.** Write the document and chat reply in the user's language.

## Workflow

1. **Understand the feature and inspect the repo.**
   - Extract goal, actors, inputs/outputs, main flow, permissions, states, and edge cases from the user's description.
   - Locate relevant modules, entry points, models/tables, APIs, jobs/async flows, and similar existing features.
   - Infer project conventions: framework, DB dialect, naming, response/error style, existing doc location, and migration style.
   - If something is genuinely blocking and cannot be inferred, record it as a confirmation question instead of guessing.

2. **Choose the output path.**
   - Prefer the repo's existing docs convention; otherwise use `docs/feature-plans/<YYYY-MM-DD>-<feature-slug>.md`.
   - If the target file already exists, use a suffix such as `-v2` rather than overwriting without confirmation.

3. **Write the plan document** using `references/plan-template.md`.
   - Fill every section that applies; remove instruction placeholders, keep the structure clean.
   - Include:
     - feature logic and state/flow rules;
     - explicit scope and non-goals;
     - affected code files/functions and what changes conceptually (no implementation code);
     - API/data contract changes if relevant;
     - table/schema changes as **SQL-only DDL blocks** with purpose and index/constraint notes; never data-change SQL;
     - implementation order and risks;
     - simple confirmation questions with defaults;
     - acceptance checklist.
   - Keep it reviewable: concise prose, tables/bullets, no full code implementations, no oversized dumps.

4. **Reply briefly in chat.**
   - Give the document path.
   - Summarize the scope, main code impact, and schema change in 1–3 short bullets.
   - List only the key confirmation questions that materially affect the feature (one line each with default), or say “无待确认问题”.
   - State clearly that no code, config, migration, SQL, or data was changed.
   - Do not paste the whole document into chat.

## Rules for schema section

- Include only DDL (`CREATE TABLE`, `ALTER TABLE`, index/constraint statements) that matches the project's database dialect and conventions.
- Separate **forward SQL** and optional **rollback SQL** clearly if rollback DDL is practical.
- Explain each column/index change in one line; call out nullable/default/backfill implications in prose only — never emit or execute data adjustment SQL.
- Do not create ORM migration files or edit model code in this skill.

## Guardrails

- Do not start implementing even if the feature looks simple; the output is still a plan.
- Do not ask the user to restate the hard constraints (doc-only, SQL-only schema, review first) — the skill already enforces them.
- Do not pad questions to a fixed count or list trivial details; ask only decisions that materially change the feature, and prefer a stated default when the answer is low-risk.
- If the repo is too large, focus on the directly affected flows and state what was not inspected.
- If the user later explicitly asks to implement, treat that as a separate task outside this skill.
