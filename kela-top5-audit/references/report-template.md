# Report templates

## A. Chat summary (default output)

Keep under ~40 lines. Replace placeholders; omit sections that do not apply.

```markdown
审查范围：<flow/scope>（已读 <N> 条链路；未覆盖：<...>）
结论：发现 <M> 条可静态确认的问题，展示优先级最高的 <K> 条。

| ID | 级别 | 问题（≤20字） | 影响（一句话） | 证据 | 验证等级 |
| --- | --- | --- | --- | --- | --- |
| F1 | P1 | ... | ... | path:line | static-confirmed |

未列入主表：<无 / 另有 N 条证据不足>
回复 `展开 F1` 查看证据链与最小修复建议；回复 `报告` 写完整台账。
```

If zero findings:

```markdown
审查范围：<flow/scope>（已读 <N> 条链路；未覆盖：<...>）
结论：未发现可静态确认的问题。
限制：<仅在静态审查下无法覆盖的运行时/外部系统假设，≤2 句>
```

## B. Expanded finding (only on explicit request)

```markdown
### F1 · P1 · <标题> · static-confirmed / high

**触发条件**
<具体输入、操作顺序或状态；一句话或编号列表>

**证据链**
1. `path:line` — <入口/校验/写入点做了什么>
2. `path:line` — <关键分支/约束/调用>
3. `path:line` — <缺陷点；引用 ≤1 行关键代码>

**实际结果 vs 预期**
- 实际：...
- 预期：...

**现有保护为何无效**
<已检查的校验/事务/约束/调用方，为什么挡不住；没有则写“未发现相关保护”>

**最小修复建议**
1. <最小改动点，不写完整实现>
2. <必要时的回归测试应在隔离环境验证什么；不执行>

**待确认（可选）**
<仅当存在产品规则歧义时>
```

Rules: evidence ≤5 `file:line` references; no full code dumps; no fix implementation; do not include other findings.

## C. Ledger / report file (`report` mode)

Default path: `docs/audits/<YYYY-MM-DD>-<scope>.md` unless the user specifies another.

```markdown
# Audit: <scope>

- Date: <YYYY-MM-DD>
- Commit: <git rev-parse --short HEAD, if available>
- Mode: read-only static audit (no code executed)
- Coverage: <flows/modules reviewed; explicitly not covered>

## Summary

| ID | Severity | Title | Impact | Status | Verification | Confidence |
| --- | --- | --- | --- | --- | --- | --- |
| F1 | P1 | ... | ... | open | static-confirmed | high |

## Scope map

<flows, entry points, high-risk areas>

## Findings

### F1 · <title>
<use template B>

## Needs business confirmation

- <ID>: <exact product rule to confirm>

## Excluded / unverified candidates

<optional; only if useful, max 5 one-line entries; do not pad>

## Next steps

1. User selects IDs to expand or fix.
```

## D. JSON ledger (optional, if the user wants machine-readable output)

Write alongside the markdown report as `docs/audits/<date>-<scope>.json`; keep the same IDs.

```json
{
  "scope": "...",
  "commit": "...",
  "mode": "read-only-static",
  "coverage": {"reviewed": ["..."], "not_covered": ["..."]},
  "findings": [
    {
      "id": "F1",
      "title": "...",
      "severity": "P1",
      "verification": "static-confirmed",
      "confidence": "high",
      "status": "open",
      "trigger": "...",
      "evidence": [{"file": "src/x.ts", "line": 42, "note": "..."}],
      "expected": "...",
      "actual": "...",
      "why_existing_guards_fail": "...",
      "minimal_fix": ["..."],
      "needs_business_confirm": null
    }
  ]
}
```
