# Agent Skills

[English](README.md) | 简体中文

由 Brandon 个人维护和定制的 Agent Skills。

## Skills

| Skill                     | 说明                                                 |
| ------------------------- | ---------------------------------------------------- |
| `batch-grill-me`          | 通过多轮批量提问，梳理想法、细化需求并达成共同理解。 |
| `code-simplifier`         | 简化近期改动或指定代码，保持行为不变，提高可读性。   |
| `explain-diff`            | 生成自包含的 HTML 代码变更说明，包含图示与交互测验。 |
| `improve-project-context` | 审查并精简项目中已过时、重复或冲突的 Agent 指令。    |

## 安装

```bash
npx skills add Brandon-Ln/skills --skill batch-grill-me
npx skills add Brandon-Ln/skills --skill code-simplifier
npx skills add Brandon-Ln/skills --skill explain-diff
npx skills add Brandon-Ln/skills --skill improve-project-context
```

查看可用 skills，或指定安装到 Codex：

```bash
npx skills add Brandon-Ln/skills --list
npx skills add Brandon-Ln/skills --skill batch-grill-me --agent codex
```

## 开发

运行 `pnpm install` 安装依赖和 Git hooks。提交时自动使用 Prettier 格式化暂存文件。修改 hook 配置后，运行 `pnpm prepare`。
