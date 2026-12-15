# vibe-prompting-kit

Simple skills that help anyone, not just engineers, get better results from AI agents like Claude and ChatGPT.

[简体中文说明](README.zh-CN.md)

Most bad AI results come from a vague ask with no way to tell when the job is done. These skills fix that. They turn a messy idea into a clear prompt, make the AI prove its work, and keep long chats cheap.

They're adapted from Lauren Tan's ("poteto") [pstack](https://github.com/cursor/plugins/tree/main/pstack), rewritten in plain words for non-engineers and people on a cheap plan.

## Start here: which skill when

| You want to... | Type this |
|---|---|
| Turn a messy or voice-typed ask into a clear prompt | `/translate` + your ramble |
| Learn the expert words for a big or new task | `/translate deep` + your ramble |
| Stop the AI repeating the same mistake | `/translate` + your complaint ("still broken!") |
| Think a half-formed idea through before building | `/think-with-me` + your idea |
| Get the last answer again in plain words | `/bro` |
| Get caught up after you've been away | `/bro catch up` |
| Make writing sound less like AI | `/unslop` + your text |
| Move a long chat into a fresh one without losing track | `/handoff`, then `/handoff pickup` |

`agent-rules` isn't a command. It's ten habits the AI reads by itself before real work: say the goal back, agree on a check, prove it with the real thing, fix causes and work in small steps.

## Before and after

You type:

> ok so the landing page, it looks kinda cheap?? like when you scroll nothing happens and the buttons are boring, i want it to feel premium like apple, and DONT change my pricing section again

`/translate` plays back your goal, teaches you words like "scroll animation" and "hover state", and gives you a prompt with a goal, a check ("loads in under 2 seconds, nothing overlaps on a phone"), the proof you want (screenshots), and your limits ("don't change the pricing section"). You say "go" and the AI works from that.

## Install

### Claude Code

Skills go in your personal skills folder. Copy the English set (`skills`) or the Chinese set (`zh-CN/skills`). The names are the same, so install one language only.

Mac or Linux:

```
git clone https://github.com/razy996/vibe-prompting-kit ~/vibe-prompting-kit
mkdir -p ~/.claude/skills
cp -R ~/vibe-prompting-kit/skills/* ~/.claude/skills/
```

Windows (PowerShell):

```
git clone https://github.com/razy996/vibe-prompting-kit "$HOME\vibe-prompting-kit"
New-Item -ItemType Directory -Force "$HOME\.claude\skills" | Out-Null
Copy-Item -Recurse -Force "$HOME\vibe-prompting-kit\skills\*" "$HOME\.claude\skills\"
```

No git? On this page, press **Code**, then **Download ZIP**, unzip it, and copy the folders inside `skills` into your `.claude/skills` folder.

Then start a new Claude Code session and type `/translate`.

The commands load only when you type them, so they cost no usage until you use them.

### ChatGPT, the Claude app and other chat apps

Chat apps don't have slash commands, so use the copy-paste versions in [prompts/chat-apps.md](prompts/chat-apps.md). Paste a prompt, add your text at the end, and send. Put the short agent rules in your app's custom instructions or project instructions so they apply to every chat.

## Make them yours

In pstack's own words: "fork it. improve it. make it yours." Edit the skills, add your own voice mishearings to `/translate`, and delete anything that doesn't help you. Keep instructions short: add a rule only when a mistake repeats.

## Credit and license

Adapted from Lauren Tan's pstack (MIT). `agent-rules` and its playbook also draw on her talks and posts, quoted with credit. This project is independent and isn't affiliated with or endorsed by Lauren Tan or Cursor. MIT license, see [LICENSE](LICENSE).
