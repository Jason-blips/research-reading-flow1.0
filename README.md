# 科研论文研读工作流 · Research Reading Flow

从读者熟悉的知识进入一篇陌生领域的论文。每课用一个例子解释新概念，再回到原文、图表、实验或证明。读者作答后，下一课根据具体的理解缺口调整。

Research Reading Flow is an Agent Skill for reading papers across disciplines. It builds on what you already know and turns a paper into a sequence of source-grounded lessons, practice questions, and feedback.

## 快速开始

1. 下载这个仓库，解压后将文件夹命名为 `research-reading-flow`。用 Git 时，可以运行 `git clone https://github.com/Jason-blips/research-reading-flow1.0.git research-reading-flow`。
2. 将整个 `research-reading-flow` 目录放入 Codex 的技能目录，保留 `SKILL.md` 与它旁边的支撑文件。也可以在聊天里指定这个仓库里的 `SKILL.md`。
3. 附上论文，说明你熟悉的领域和想读到的深度。

> 用 `$research-reading-flow` 带我读这篇论文。我熟悉线性代数，但第一次读因果推断论文。先给一个短路线，再讲第一课。最后出题，等我回答后再继续。

## 工作流

1. **搭桥**。用读者已经掌握的概念解释新问题，指出类比的边界。
2. **读证据**。从例子回到论文原文。实证论文读研究设计与对照，理论论文读假设与证明，定性研究读取样与解释，综述读纳入标准与证据边界。
3. **出题与反馈**。让读者复述、迁移到新例子，或说明哪条证据支撑结论。根据回答决定补讲哪里。
4. **接续**。用论文位置、已掌握的概念和下一步问题保留进度。需要时可继续做文献比较、研究讨论和实验设计。

## 示例

- [从操作日志读到 Raft 分布式共识](references/example-raft.md)
- [从边界框 IoU 读到长视频事件定位](references/example-event-stvg.md)
- [怎样设计考核和给出反馈](references/assessment.md)

## 许可

本仓库的原创工作流与示范文本按 [MIT License](LICENSE) 发布。示范中链接的论文由原出版方提供，论文权利适用各自的授权条款。
