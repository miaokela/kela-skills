---
name: kela-top5-audit
description: Audit an existing codebase, module, or business flow for real bugs and logic risks while keeping output short, prioritized, and statically verified — never executing business code, network calls, DB writes, queues, or third-party APIs. Use when the user asks to analyze/review an existing project for problems, says AI review output is too long/noisy/hard to check, wants only a few high-impact verified findings, or wants read-only static verification instead of running code. 中文触发：分析已有项目有哪些问题、检查业务逻辑/代码隐患、AI 审查输出太多太散看不过来、只读静态审查、不要执行代码/不要影响线上。
---

# Evidence-first audit

Audit existing code for real problems under a strict contract: **read-only, static evidence first, bounded output, expand only on request**. The failure mode to eliminate is a long exhaustive list of speculative findings that the user cannot act on.

## Contract (non-negotiable)

- **READ-ONLY.** Do not execute, import, build, install, or run the project's business code. Do not run tests, migrations, seeds, scripts, package lifecycle hooks (`npm install`, `postinstall`), servers, workers, cron jobs, queues, or browser automation against the target system.
- **No side effects.** No writes to databases, files outside the audit report, object storage, caches, message queues, emails, payments, or third-party APIs. No production/staging credentials or tokens. No `curl`/HTTP calls to the target app's endpoints.
- **Allowed tools:** file reading, search/ripgrep, `git log`/`git diff`/`git blame`, reading existing tests and configs, and read-only static analyzers that do not execute project code or install dependencies (e.g. `tsc --noEmit` only if it has no project plugins/hooks; otherwise read types and skip). When a command's side effects are uncertain, do not run it — read the code instead.
- **Execution is never part of verification.** Verification means tracing code, callers, schemas, configs, framework guarantees, and existing tests. If the user asks to run code, refuse within this skill and propose an isolated sandbox plan as a separate, explicitly confirmed step. Never use real credentials or production endpoints.
- **Output budget.** Default reply is one short summary: at most 5 findings, one table, each row one line, no code blocks, no nested detail bullets. Aim for under ~40 lines of chat. Full evidence is written to a report file or expanded only when the user selects an ID.
- **No filler.** Drop style, naming, formatting, “could be optimized”, and hypothetical “might be an issue” without a concrete trigger path. Say “未发现可静态确认的问题” when true, with coverage and limits.

## Modes

Infer the mode from the user's message; default is `audit`.

- `map` — build and show the scope map only.
- `audit` — map → static audit → at most 5 verified findings.
- `expand <ID>` — show detail only for the selected ID(s).
- `more` — next batch of up to 5 findings (only if any remain), never a full dump.
- `fix <ID>` — plan the minimal fix for the selected finding; do not edit code unless the user explicitly asks to implement.
- `report` — write the full ledger/report to a file and reply with path + summary table only.

## Workflow

### 1. Scope map first (no findings yet)

Read the repo layout, entry points, core modules, schemas, and recent `git log` hotspots. Do not report problems in this step. Produce a compact map:

1. Tech stack and key entry points (≤3 lines).
2. Core business flows, **max 8**, each named with its entry → core service → data/state (one line each).
3. Highest-risk areas, **max 5**, one-line reason each (change frequency, state machine, money/auth/data consistency, external callbacks).
4. Up to 3 questions that materially change the audit scope. If none, skip.

Ask the user to pick 1–2 flows for deep audit. If the user already said “audit everything”, choose the 2–4 highest-risk flows yourself and state the chosen scope; do not stall. For a small repo, up to 3 flows is fine. Never claim whole-repo coverage when only sampled — state what was and was not covered.

### 2. Static evidence collection (per selected flow)

Read the flow end-to-end before judging. Prefer business flows over file-by-file review. Check the logic-risk categories in `references/static-audit-checklist.md`; open it when auditing the selected flow.

- Trace entry → validation/auth → business logic → persistence/external calls → response/callback/async continuation.
- Check callers and upstream guarantees: many “bugs” are already prevented elsewhere.
- Check framework/ORM/schema constraints, config, feature flags, migrations, and existing tests.
- Build an internal candidate list (≤8). Each candidate must have: a concrete trigger path, expected vs actual behavior, and file:line evidence. Drop anything lacking a trigger path.
- Ignore: style/naming/formatting, pure refactors, missing docs, generic best practices with no concrete impact, duplicated candidates.

### 3. Adversarial static verification

For each candidate, try to **refute** it before accepting it:

- Is there a guard, unique constraint, transaction, retry, feature flag, or caller check that prevents the trigger?
- Is the input impossible from real entry points, or only reachable from already-privileged/test code?
- Does framework/ORM behavior contradict the assumption? Read the relevant config/version if unsure.
- Do existing tests prove the path is covered or intended? Read tests only; never run them.

If a subagent tool is available, delegate verification to a **fresh-context read-only verifier**: give it the candidate, file paths, and an explicit instruction that it may only read/search and must not run commands that execute, modify, or network. Otherwise do a separate refutation pass yourself.

Assign each candidate:
- **Verification grade:** `static-confirmed` (code evidence chain is complete), `needs-business-confirm` (code behavior is clear but whether it is a bug depends on product rules), `unverified` (evidence incomplete). Only the first two enter the main list; `unverified` is excluded (or at most 2 in a separate “待确认” note if useful).
- **Severity:** P0 = data loss/corruption, money/security breach, or widespread outage; P1 = core-flow functional failure, data inconsistency, auth/permission flaw; P2 = edge-case failure with workaround; P3 = minor.
- **Confidence:** high/medium/low, based on evidence completeness.
- **Rank:** impact × reachability × confidence. Keep the top 5 for the default output.

### 4. Output (default: short summary only)

Reply in the user's language. Use this shape and nothing more:

```
审查范围：<flow/scope>（已读 <N> 条链路，未覆盖 <...>）
结论：发现 <M> 条可静态确认的问题，展示优先级最高的 <K> 条。

| ID | 级别 | 问题（≤20字） | 影响（一句话） | 证据 | 验证等级 |
| --- | --- | --- | --- | --- | --- |
| F1 | P1 | ... | ... | path:line | static-confirmed |
...

未列入主表：<0 或 “另有 N 条证据不足，未列入”>
回复 `展开 F1` 查看证据链与最小修复建议；回复 `报告` 写完整台账到文件。
```

Rules:
- Max 5 rows. No per-finding paragraphs, no code snippets, no “建议/优化” section in the summary.
- Do not include low-value items just to fill the table. Zero findings is a valid result.
- Do not expose internal chain-of-thought or every candidate you rejected; mention rejected count only if asked.

### 5. Detail on demand (`expand <ID>`)

Expand **only** the requested ID(s). Use the detail template in `references/report-template.md`:

- 问题摘要 + 级别 + 验证等级/置信度
- 触发条件（具体输入/操作顺序/状态）
- 证据链（入口 → 校验 → 缺陷点，`file:line` ≤5 处，引用关键代码行）
- 实际 vs 预期结果
- 现有保护为何挡不住
- 最小修复建议（≤3 条，不写完整实现）
- 静态验证结论 / 仍待业务确认的点
- 如建议测试：仅描述“在隔离环境应验证什么”，不要执行

Never expand other IDs in the same reply unless the user asked for them.

### 6. Report / ledger file (`report` or user asks for file)

Write the full ledger to `docs/audits/<YYYY-MM-DD>-<scope>.md` (or the path the user gives; if the project has a docs convention, follow it). The chat reply contains only the path, coverage, and summary table. Use the ledger format in `references/report-template.md`. Ask before writing if the repo is read-only or the user only wants chat output; the audit itself stays read-only otherwise.

### 7. Fix planning (`fix <ID>`)

Only when the user selects an ID: propose a minimal patch plan (files, change, regression test idea, rollout/rollback risk). Do not modify code until the user explicitly asks to implement; implementation is a separate task, not part of this audit.

## Guardrails

- **Never pretend verification.** Do not say “已运行/已复现/测试通过”. Say `static-confirmed` only when the code path is fully traced.
- **Never leak credentials or sensitive values** in findings; redact tokens/secrets in evidence.
- **Do not ask more than 3 scoping questions**, and never require the user to answer before doing useful read-only work when scope can be inferred.
- **Large repos:** sample by core flow and state coverage limits explicitly; do not scan every file and dump results.
- **Business ambiguity is not a bug:** label it `needs-business-confirm` with the exact rule that needs confirmation.
- **No side-effect commands**, not even “quick” tests, migrations, seed scripts, or API probes. If a command is not clearly read-only, skip it.
- **Follow-ups:** `more` returns the next ≤5 ranked findings, never the full list; `展开 F1 F3` expands only those; “全部展开” writes a file instead of flooding chat.

## References

- `references/static-audit-checklist.md` — open when auditing a selected business flow; logic/data/auth/async risk checklist.
- `references/report-template.md` — open when expanding a finding or writing the ledger/report file; exact templates and schema.
