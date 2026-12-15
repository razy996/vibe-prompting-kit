---
name: handoff
description: 写一份简短的交接笔记，让新对话不用重读所有内容就能接着做，长任务能省不少用量。用法：对话太长时输入 /handoff，在新对话里输入 /handoff pickup。
disable-model-invocation: true
argument-hint: "[pickup]"
---

# Handoff（交接）

改编自 Lauren Tan 的 pstack 流程 pause-safely 和 session-pickup（MIT 许可）。

## /handoff

1. 完成或撤销正在进行的那一步，不要留下做了一半的东西。
2. 在项目文件夹里写 HANDOFF.md（覆盖旧的），最多 15 行：
   - 目标：
   - 完成标准：
   - 已完成并验证：以及怎么验证的
   - 已完成但未验证：
   - 决定：每条一行，附原因
   - 下一步：
   - 注意：什么失败过，什么不要再试
   - 先读这些：最多 5 个文件路径
   如果没有项目文件夹，就把笔记放在代码块里直接输出。
3. 告诉我：“运行 /clear，然后输入 /handoff pickup”，或者“把这份笔记粘贴到新对话里。”

## /handoff pickup

读 HANDOFF.md（或粘贴进来的笔记），不要重读整个项目。在真实的东西上快速核对“已完成”的说法（运行它或打开它）。不要重做已完成的工作。从下一步开始，用两行告诉我现在进展到哪里。
