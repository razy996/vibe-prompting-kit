# vibe-prompting-kit

一套简单的技能（skills），帮助任何人（不只是工程师）从 Claude、ChatGPT 这类 AI 那里得到更好的结果。

[English](README.md)

AI 给出糟糕的结果，大多是因为要求说得含糊，又没有办法判断什么时候算完成。这些技能就是用来解决这个问题的：把乱糟糟的想法变成清晰的提示词，让 AI 拿出证据证明它做对了，并让长对话保持省用量。

它们改编自 Lauren Tan（“poteto”）的 [pstack](https://github.com/cursor/plugins/tree/main/pstack)，用白话重写，面向非工程师和用便宜套餐的人。

## 从这里开始：什么时候用哪个

| 你想要…… | 输入 |
|---|---|
| 把乱糟糟或语音输入的要求变成清晰的提示词 | `/translate` + 你的原话 |
| 为一个大型或陌生的任务学会专业词汇 | `/translate deep` + 你的原话 |
| 让 AI 别再犯同一个错 | `/translate` + 你的抱怨（“还是坏的！”） |
| 动手前先把一个没成形的想法想清楚 | `/think-with-me` + 你的想法 |
| 用大白话把上一个回答再说一遍 | `/bro` |
| 离开一阵后快速了解进展 | `/bro catch up` |
| 让文字少点 AI 味 | `/unslop` + 你的文字 |
| 把很长的对话搬到新对话里，又不丢进度 | `/handoff`，然后 `/handoff pickup` |

`agent-rules` 不是命令，而是 AI 在正式干活前会自己读的十个习惯：先复述目标、约定检查标准、用真实结果证明、修根本原因、小步推进。

## 改写前后对比

你输入：

> 那个落地页，看起来有点廉价？？滚动的时候什么都没有，按钮也很无聊，我想要那种像苹果一样的高级感，还有不要再改我的价格区了

`/translate` 会先复述你的目标，教你“滚动动画（scroll animation）”“悬停效果（hover state）”这类词，然后给你一段提示词，包含：目标、检查标准（“2 秒内加载完，手机上没有元素重叠”）、你要看的证据（截图），以及你的限制（“不要改价格区”）。你说 “go”，AI 就照这个去做。

## 安装

### Claude Code

技能放在你的个人技能文件夹里。复制英文版（`skills`）或中文版（`zh-CN/skills`）。两套的名字相同，所以只装一种语言。

Mac 或 Linux：

```
git clone https://github.com/razy996/vibe-prompting-kit ~/vibe-prompting-kit
mkdir -p ~/.claude/skills
cp -R ~/vibe-prompting-kit/zh-CN/skills/* ~/.claude/skills/
```

Windows（PowerShell）：

```
git clone https://github.com/razy996/vibe-prompting-kit "$HOME\vibe-prompting-kit"
New-Item -ItemType Directory -Force "$HOME\.claude\skills" | Out-Null
Copy-Item -Recurse -Force "$HOME\vibe-prompting-kit\zh-CN\skills\*" "$HOME\.claude\skills\"
```

想用英文版，把上面路径里的 `zh-CN/skills` 换成 `skills`。

没有装 git？在这个页面点 **Code**，再点 **Download ZIP**，解压后把 `zh-CN/skills` 里的文件夹复制到你的 `.claude/skills` 文件夹。

然后开一个新的 Claude Code 会话，输入 `/translate`。

这些命令只在你输入时才会加载，不用的时候不耗用量。

### ChatGPT、Claude 应用和其他聊天应用

聊天应用没有斜杠命令，所以请用 [prompts/chat-apps.zh-CN.md](prompts/chat-apps.zh-CN.md) 里可直接复制的版本。粘贴提示词，在最后加上你的内容，发送即可。把简短版的工作守则放进应用的自定义指令或项目指令里，这样每个对话都会生效。

## 改成你自己的

用 pstack 自己的话说：“fork it. improve it. make it yours.”（复制它，改进它，变成你自己的。）随意修改这些技能，把你自己常被听错的词加进 `/translate`，删掉对你没用的部分。指令保持简短：只有同样的错误重复出现时，才加一条规则。

## 致谢和许可

改编自 Lauren Tan 的 pstack（MIT 许可）。`agent-rules` 和它的手册还参考了她的演讲和帖子，引用处均注明出处。本项目是独立项目，与 Lauren Tan 或 Cursor 没有关联，也未获得其认可。采用 MIT 许可，见 [LICENSE](LICENSE)。
