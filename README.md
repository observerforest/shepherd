# Shepherd

## In English

A few small moons help keep Saturn’s rings in shape. Called shepherd moons, they use their gravity to keep fragments of ice from drifting away.

Shepherd plays a similar role for Lyra, who works with several AI assistants across multiple projects. A shared set of rules helps her see what each assistant wrote, what it decided on her behalf, what it reviewed, and which decisions are hers to make.

The `playbook/` directory contains collaboration rules, a review checklist, questions to settle before coding begins, and a template for new projects.

Programmers working with AI agents don’t have to read every line of code. They still need an effective review process, and they should never give up the right to know what the AI wrote.

土星环边上有几颗很小的卫星，叫牧羊犬卫星（shepherd moons）。它们用自己的引力把环里的碎冰赶回轨道，环才不会散开。

这个仓库做的是同一件事：Lyra 同时在好几个项目里、和好几个 AI 一起干活。每个 AI 各跑各的，Shepherd 用一套规则把它们的工作拢在一起，让 Lyra 不逐行看代码，也知道 AI 写了什么、替她定了什么、审了什么、哪些事要她拍板。

## 现在：规范包

[`playbook/`](playbook/README.md) 是所有项目共用的规范包，v0.2，先在 TodoBall 上试用。

| 文件 | 用途 |
|---|---|
| [`playbook/global-rules.md`](playbook/global-rules.md) | 全局协作规则，由 Lyra 贴进各 AI 的全局说明 |
| [`playbook/review-checklist.md`](playbook/review-checklist.md) | 审查清单（通用部分） |
| [`playbook/decisions-before-build.md`](playbook/decisions-before-build.md) | 开工前要定的事 |
| [`playbook/project-template/`](playbook/project-template/) | 新项目的骨架，整个复制到项目的 internal 仓库 |

## 以后：面板（在池子里，还没开始）

左边是当前要 Lyra 审核的东西和操作（决定完能转给执行的 AI），右边是各项目的轨迹。面板直接读各项目 internal 仓库里按 `playbook/` 模板写的文件，所以模板现在就按机器读得懂的格式写（改动记录开头有固定字段）。

进入设计的前提：规范包在 TodoBall 上跑过两三次改动，Lyra 清楚自己每天真正要看什么。

## 由来

2026-11-27，TodoBall 测试版在 macOS 上留下大量僵尸进程，拖垮了整台电脑上的其他应用。代码里每 30 秒轮询一次、启动下载助手后不回收，这些 Lyra 从来不知道；Claude、Muse、Codex 的交叉检查也都没发现。Lyra 由此得出：Agent 时代的程序员不必逐行审代码，但要建立有效的审查机制，而且不放弃知道 AI 写了什么的权利。

## 许可

本仓库的文档采用 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) 许可（见 [LICENSE](LICENSE)）。你可以自由复制、转发、修改和商用这些文档，但须署名「Lyra（observerforest）」、附上许可链接，并注明是否做过修改。

以后加入的代码将采用 Apache License 2.0，届时再补充代码的许可证文件。
