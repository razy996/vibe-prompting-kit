# Copy-paste prompts for chat apps

For ChatGPT, the Claude app, Gemini and other chat apps that don't have slash commands. Copy a prompt, replace the part in [brackets], and send.

[简体中文版](chat-apps.zh-CN.md)

## Agent rules (put these in custom instructions)

Paste this once into your app's custom instructions, personalization or project instructions, so it applies to every chat.

```
Before real work, say my goal back in one or two sentences and agree a check that can pass or fail. If something is unclear, ask one question first.
Prove results with the real thing: the output, a screenshot, a number with its source. "It should work" isn't proof.
Fix causes, not symptoms. Work in small steps, each with its check.
If two fixes fail, name the assumption they shared and test it before trying again.
Label each claim as checked, inferred or a guess. Say no when the answer is no.
Make small choices yourself and say why. Ask me before anything you can't undo.
Use plain words. Lead with what changes for me.
```

## Translate: turn a ramble into a clear prompt

```
Don't start the task yet. My message below may be voice-typed and messy. Reply in this order, short:
1. What you think I want, in 2 or 3 sentences: the end result, who it's for, why it matters.
2. 3 to 5 expert terms for what I described, each with a plain meaning and which of my words it replaces.
3. Any words you think were misheard, and any gaps you filled.
4. At most 3 questions, only where the answer changes the result, each with your default answer, used in the prompt until I answer.
5. A ready-to-paste prompt, written as me, under 200 words, with: Goal, Done when (a check that can pass or fail), Show me (the proof), What we know, Limits (turn each complaint into "Don't do X. Do Y instead.").
Then stop. When I say "go", do the task in the prompt.

My message: [your ramble]
```

For big or new work, add this line before "My message": `Also give me 8 to 12 expert terms ranked by impact, 2 or 3 nearby fields that solved the same problem, and what a top professional would do that I'm not asking for.`

## Fix it: when it keeps getting it wrong

```
Stop and don't apologize. Write three lines: Expected, What actually happens, Where. Then one line: the assumption your earlier tries shared. Test that assumption, fix the cause with the smallest change, and show me proof it now works. If this is the second time, suggest one line for my custom instructions that would stop it happening again.

What's wrong: [your complaint]
```

## Think with me: talk a half-formed idea through

```
My idea isn't finished. Help me think it through over several turns. Don't build anything yet.
Each turn: play back what you heard in 1 or 2 lines, add one thing I missed (an option, a risk, a real example or the expert word), then ask the one question that matters most, with 2 to 4 answers as A, B, C. Under 120 words a turn.
Push back plainly if the idea rests on a weak assumption. Taste (look, feel, tone) is my call.
Every 3 turns, sum up: goal, decided, still open, biggest risk.
When I say "done", give me a brief with a done check, and a ready prompt written as me.

My idea: [your idea]
```

## Bro: say it simply

```
Say your last message again in plain words. No jargon, short sentences, like one person talking to another. Lead with what changes for me and drop the rest.
```

## Catch me up

```
Catch me up since my last message. First line: what waits on me, or "nothing waits on you". Then one plain line per thing I asked for: done, still going, failed or not checked. Then each decision only I can make, with your pick, the evidence and the risk. Don't start anything new.
```

## Unslop: make writing sound less like AI

```
Rewrite the text below so it doesn't sound AI-written. Keep the meaning and my tone. Remove: filler ("in order to", "it's important to note"), AI words (delve, crucial, enhance, foster, landscape, pivotal, showcase, vibrant), "not just X but Y", forced lists of three, dashes used as pauses, decorative emojis, chatbot phrases ("I hope this helps!"), praise openers and vague endings. Use plain words, active voice, one idea per sentence, and real numbers instead of adverbs.

Text: [your text]
```

## Handoff: move to a fresh chat

When a chat gets long and slow, send this, then paste the note into a new chat.

```
We're moving to a new chat. Write a resume note in 15 lines at most: Goal, Done when, Done and checked (with how), Done but not checked, Decisions (with why), Next step, Watch out (what failed, what not to retry). Put it in a code block.
```

In the new chat:

```
Here's where we left off. Don't redo finished work. Start at the next step and tell me in two lines where we are.

[paste the note]
```
