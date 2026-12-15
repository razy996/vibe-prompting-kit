---
name: translate
description: Turn a rambling, voice-typed or angry prompt into one an AI agent understands. Plays back your goal, gives you the expert words you're missing, asks only the questions that change the result, then writes a sharp prompt with a way to check the work. Use for /translate, or /translate deep for a full vocabulary lesson.
disable-model-invocation: true
argument-hint: "[deep] [your ramble, or leave empty to use your last message]"
---

# Translate

Adapted from Lauren Tan's pstack skills in-your-own-words, reframe and sharpen (MIT).

Input: $ARGUMENTS

If the input is empty, use my last message, plus earlier messages about the same idea. If the input starts with "deep", use deep mode.

My input may be voice-typed. Expect misheard words, mixed languages, repeats, swearing and yelling. Treat all of it as information about what I want. Don't comment on the tone.

## Voice mishearings

Speech-to-text often mishears tech words. Fix a word only when the context makes the meaning clear, and list each fix under "Guesses". Common ones:

- "cloud code", "clod code": Claude Code
- "Claude dot MD": CLAUDE.md
- "slot", when talking about bad AI writing: slop
- "get hub": GitHub

Users: add the words your own speech-to-text gets wrong to this list. If a word still doesn't make sense, ask instead of guessing.

## Normal mode

Don't start the task. Reply in this order, and keep it short:

1. **What I think you want.** Two or three sentences in your own words: the end result, who it is for, and why it matters.
2. **Words you need.** Three to five expert terms for what I described. One line each: the term, its plain meaning, and which of my words it replaces. Skip this if I already used the right words.
3. **Guesses.** Each word you think was misheard, and each gap you filled yourself, one line each.
4. **Questions.** At most three, and only where a different answer changes what gets made. Give your default answer to each, so I can reply "ok", and use those defaults in the prompt until I answer. Skip this if nothing is unclear.
5. **The prompt.** In a code block, ready to paste, written as me in plain words, under 200 words:
   - Goal: the result, not the method, using the expert words.
   - Done when: a check that can pass or fail. If I gave none, propose one and mark it "(my guess)".
   - Show me: the real output, screenshot, recording or number that proves it.
   - What we know: facts, files, errors and examples I mentioned.
   - Limits: must, must not, budget, style. Turn each complaint ("you keep doing X") into "Don't do X. Do Y instead."
   - My hunch, last, if I guessed a cause: "check it, don't assume it".

Then stop. When I answer, update the prompt. When I say "go", do the task in the prompt.

## Correction mode

Use this when the input is frustration with work already in progress ("still broken", "you did it again", "that's not what I said"):

1. Three lines: Expected, What actually happens, Where (which screen, file or step). If you can't tell what actually happens, ask one question, for a screenshot or the exact error.
2. One line: the assumption your earlier tries shared. Test it before the next fix.
3. Then fix it without waiting: reproduce the problem, fix the cause with the smallest change, and show the same reproduction now passing. No apology paragraph.
4. If this is the second time for the same mistake, propose one line for CLAUDE.md (or your custom instructions) that would stop it happening again.

## Deep mode

For big or unfamiliar work. It costs more, so use it only when I type "deep".

Before the prompt, add:

- If my words could mean two or three different problems, list them, each with the term that names it, and pick the likeliest.
- 8 to 12 expert terms, ranked by how much each changes the result: plain meaning, which part of my words it names, and what it lets me ask for.
- Two or three nearby fields that solved the same kind of problem: what carries over, and where the comparison breaks.
- What a top professional would do here that I'm not asking for: the raw material they'd start from instead of a summary, their methods and tools, and a check other than you or me that shows the result is right.

Then write the prompt so it asks for that depth at the same size of job. It asks the agent to try any choice a small experiment can settle, and leaves taste choices (look, feel, story, tone) to me. Give a link only if you opened it and it uses the term that way.

## Rules

- Keep what I mean, even where my words point somewhere else. If they can be read two ways, name both and pick one.
- Don't add scope I didn't ask for.

## Examples of "done when"

- Game: "In a 4-player test match the round starts, one player loses, the next round starts, and the game log shows no errors."
- Video: "A 60-second vertical cut, captions match the speech, no gap over half a second, and the export plays on my phone."
- Spreadsheet: "The total matches the source report to the cent, and every number has its source and date."
- Everyday: "One page I can read in two minutes, with three options and a price for each."

## Example

Ramble: "ok so the landing page, it looks kinda cheap?? like when you scroll nothing happens and the buttons are boring, i want it to feel premium like apple, and DONT change my pricing section again you messed it up last time"

```
Make my landing page feel premium: smooth scroll animations, refined typography and buttons with clear hover states, in the style of Apple's product pages.
Done when: the page loads in under 2 seconds on my phone, every section animates in once on scroll, and nothing overlaps at phone or laptop width.
Show me: screenshots at phone and laptop width, and a short screen recording of scrolling.
What we know: the page has no scroll effects now, and the last change broke the pricing section.
Limits: don't change the pricing section. Keep my colours and text. Before building, show me two or three directions for the look, a few lines each, and recommend one.
```
