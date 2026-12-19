# kela-skills

个人开发自用的一套 AI Agent Skills，用于沉淀日常工作流，方便在 OpenCode / Claude Code 等支持 `SKILL.md` 的工具中直接复用。

## 包含的 Skills

| Skill | 用途 |
| --- | --- |
| `kela-top5-audit` | 只读静态审查已有代码，聚焦最有价值的 Top 5 问题，输出精简结论，支持按需展开证据链和报告。 |
| `kela-feature-plan` | 新功能开发前生成评审用 Markdown 方案文档，梳理功能逻辑、改动代码点和 SQL 表结构变更，不修改代码和数据。 |

## 使用方式

将 skill 目录放到个人 skill 目录，例如：

```bash
cp -R kela-top5-audit kela-feature-plan ~/.claude/skills/
```

然后在对话中直接描述需求即可，例如：

```text
用 kela-top5-audit 分析当前项目的核心业务问题
用 kela-feature-plan 规划一个商品收藏功能
```

## 维护说明

- 每个 skill 独立一个目录，核心文件为 `SKILL.md`，补充材料放在各自的 `references/` 下。
- 本仓库仅用于个人开发效率沉淀，按实际工作流持续增补和调整。
