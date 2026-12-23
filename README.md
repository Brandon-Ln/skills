# Agent Skills

English | [简体中文](README.zh-CN.md)

Agent Skills maintained and customized by Brandon.

## Skills

| Skill                     | Description                                                                                  |
| ------------------------- | -------------------------------------------------------------------------------------------- |
| `batch-grill-me`          | Clarify ideas and requirements through rounds of batched questions.                          |
| `code-simplifier`         | Simplify recent changes or selected code for readability while preserving behavior.          |
| `explain-diff`            | Explain code changes with a self-contained HTML document, diagrams, and an interactive quiz. |
| `improve-project-context` | Review and simplify outdated, redundant, or conflicting project instructions for agents.     |

## Installation

```bash
npx skills add Brandon-Ln/skills --skill batch-grill-me
npx skills add Brandon-Ln/skills --skill code-simplifier
npx skills add Brandon-Ln/skills --skill explain-diff
npx skills add Brandon-Ln/skills --skill improve-project-context
```

List available skills, or install specifically for Codex:

```bash
npx skills add Brandon-Ln/skills --list
npx skills add Brandon-Ln/skills --skill batch-grill-me --agent codex
```

## Development

Run `pnpm install` to install dependencies and Git hooks. Commits automatically format staged files with Prettier. After changing the hook configuration, run `pnpm prepare`.
