# Shepherd

## In English

A few small moons help keep Saturn’s rings in shape. Called shepherd moons, they use their gravity to keep fragments of ice from drifting away.

Shepherd plays a similar role for Lyra, who works with several AI assistants across multiple projects. A shared set of rules helps her see what each assistant wrote, what it decided on her behalf, what it reviewed, and which decisions are hers to make.

The `playbook/` directory contains collaboration rules, a review checklist, questions to settle before coding begins, and a template for new projects. The `skills/` directory contains five optional Skills, and the TodoBall case studies in `cases/` are read separately and excluded from the playbook installation.

Programmers working with AI agents don’t have to read every line of code. They still need an effective review process, and they should never give up the right to know what the AI wrote.

土星环边上有几颗很小的卫星，叫牧羊犬卫星（shepherd moons）。它们用自己的引力把环里的碎冰赶回轨道，环才不会散开。

这个仓库做的是同一件事：Lyra 同时在好几个项目里、和好几个 AI 一起干活。每个 AI 各跑各的，Shepherd 用一套规则把它们的工作拢在一起，让 Lyra 不逐行看代码，也知道 AI 写了什么、替她定了什么、审了什么、哪些事要她拍板。

## 从哪里开始

- **[安装使用](playbook/README.md)** · 规范包 v0.3 可以直接复制到项目里。只用 Markdown 就能开工、记录改动、独立审查、全仓审查和交接。也可以按需加装 [五个 Skill](skills/) 中的任意一个。
- **[阅读案例](cases/todoball/README.md)** · 看 TodoBall 的 28 个开工决定、一次后台进程事故，以及团队怎样重新理解审查证据。案例供单独阅读，不随规范安装。

## 由来

Lyra 由一次测试事故得出一个原则。Agent 时代的程序员不必逐行审代码，但要建立有效的审查机制，而且不放弃知道 AI 写了什么的权利。[当时发生了什么](cases/todoball/zombie-process.md)

## 以后可能有的面板

面板还没有开始设计。设想中，左边列出等待负责人审核的事项，右边展示各项目的轨迹。改动记录开头保留了固定字段，方便以后读取。[最初的试用安排](cases/todoball/README.md)

## 许可

本仓库的文档采用 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) 许可（见 [LICENSE](LICENSE)）。你可以自由复制、转发、修改和商用这些文档，但须署名「Lyra（observerforest）」、附上许可链接，并注明是否做过修改。

以后加入的代码将采用 Apache License 2.0，届时再补充代码的许可证文件。
