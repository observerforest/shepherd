# 项目规范包 v0.2

2026-11-28 · Lyra + Claude · 从 TodoBall 0.6 的踩坑和 11-27 僵尸进程事故里长出来

位置：私有仓库 `observerforest/shepherd` 的 `playbook/`。这里是唯一的正本，各项目引用这里，不各自维护副本。

## 为什么有这个包

Lyra 不逐行看代码，但不放弃知道 AI 写了什么的权利。这个包让每个项目都把四件事摆到明面上：

1. **AI 写了什么**：改动记录里的「做了什么」和「新增的后台行为」
2. **AI 替 Lyra 定了什么**：改动记录里的「我自己定了的事」，以及决策记录
3. **审了什么、没审什么**：改动记录里的审查记录
4. **哪些事必须 Lyra 拍板**：改动记录里的「待 Lyra 决定」

## 包里有什么

| 文件 | 用途 | 放在哪 |
|---|---|---|
| `global-rules.md` | 所有项目共用的协作规则 | Lyra 自己贴进 `~/.codex/AGENTS.md` 和 `~/.claude/CLAUDE.md` |
| `decisions-before-build.md` | 开工前要定的事 | 留在包里，各项目引用 |
| `review-checklist.md` | 审查清单的通用部分 | 留在包里，各项目引用 |
| `project-template/` | 新项目的骨架 | 整个复制到新项目的 internal 仓库 |

`project-template/` 里：

| 文件 | 谁写 | 什么时候更新 |
|---|---|---|
| `PROJECT.md` | Lyra 定内容，AI 起草 | 开工时写，定位变了就改 |
| `collaboration/README.md` | AI | 每加一份文档就加一行目录 |
| `collaboration/changes/_template.md` | — | 每次改动复制一份 |
| `collaboration/reviews/_audit-template.md` | 审查的 AI | 全仓审查、事故排查、复审时复制一份 |
| `collaboration/runtime-behaviors.md` | 执行的 AI | 每次改动涉及后台行为时 |
| `collaboration/decisions.md` | 执行的 AI 记，Lyra 确认 | 每次有新决定时 |
| `collaboration/pitfalls.md` | AI 整理，Lyra 确认 | 每次踩坑、每次漏网 |
| `collaboration/handoffs/_template.md` | 要换窗、换 AI 时 | 交接时 |

## 新项目开工

1. 把 `project-template/` 复制到新项目的 internal 仓库。
2. 和 AI 一起写 `PROJECT.md`。
3. 按 `decisions-before-build.md` 第 1–3 节，逐条回答，答案记进 `collaboration/decisions.md`。
4. 在项目自己的 `AGENTS.md` 里加一行：「协作规则见全局规则；项目文档入口见 internal 仓库的 PROJECT.md」。

## 这个包怎么长

- 每踩一个坑，先判断：**是这个项目特有的，还是哪个项目都会犯的？**
  - 特有的：记在项目自己的 `pitfalls.md`。
  - 通用的：同时补进这个包对应的文件（审查清单、开工前要定的事、模板）。
- 模板里哪一栏 AI 总填不好、Lyra 从来不看，就改掉或删掉。
- 改动这个包时，在下面记一笔。

## 版本记录

- v0.2（2026-11-28）：加全仓审查报告模板 `reviews/_audit-template.md`，开头固定写审查者、被审代码的作者、日期、基线、方法。每条发现加「证据等级」（静态推断 / 已复现 / 真机复现），只读代码得出的严重程度算暂定。起因：Gemini 按 v0.1 对 TodoBall 0.6.0-7 做了一次全仓审查，报告按清单逐类写得很完整，但没写谁审的、哪天审的，31 条新发现也都没跑测试验证——因为 v0.1 只设计了改动内的审查，没有全仓审查的模板。

- v0.1（2026-11-28）：骨架。改动记录模板（开头带给面板读的固定字段）、通用审查清单、全局规则、项目模板。`decisions-before-build.md` 以这里为正本。先在 TodoBall 试用。
