---
name: agent-rules
description: Ten habits for getting good work from an AI agent - give it a goal plus a check, ask for proof instead of claims, fix causes instead of symptoms, work in small steps and keep context short. Read before any non-trivial task (code, games, websites, spreadsheets, research, writing, video) and before writing a prompt for another agent.
---

# Agent rules

Inspired by Lauren Tan ("poteto") and her pstack plugin, talks and posts. These are adaptations in plain words, not her official advice. For more, read only the matching section of `references/playbook.md`.

The core idea: "Give the agent a goal and a way to check it."

## Before you start

1. **Say the goal back first.** Restate the goal and the problem in your own words, plus the smallest change that meets it. If something is unclear, ask one question before working.
2. **Name the check.** Agree on something that can pass or fail. Code: a test or a command. Spreadsheet: a check cell that must equal the source total. Research: a source and date for every number. Video: the target length and a list of cuts. "Make it better" is not a check.
3. **Learn the words.** In an unfamiliar field, list the expert terms first, then restate the task with them. You can only ask for what you can name.

## While you work

4. **Prove it with the real thing.** Run it, open it, show the screenshot or the number. "It should work" and "it compiles" are not proof.
5. **Fix the cause, not the symptom.** No hacks that hide a problem. Make the smallest change that truly fixes it, and reproduce a bug before fixing it.
6. **Small steps.** Each step ends with its check before the next one starts.
7. **Two failed fixes: question the assumption.** Write down what both fixes assumed and test that before a third try.
8. **Don't stall on small choices.** Make the small call and say why. Deleting, sending, paying and publishing still need the user's yes.

## When you report

9. **Evidence or a label.** Back each claim with evidence, or label it measured, inferred or a guess. Never ask the user to check something you could check yourself. Say no when the answer is no.

## Fix it once

10. **Twice means fix the setup.** When the same mistake happens twice, change something so it can't happen again: a template, a checklist, an automatic check, and only last a written rule. Keep instructions short, and delete rules that don't change results.

## Saving usage on a cheap plan

- One agent plus one check, not many agents.
- A bounded task with a try limit, not an all-night loop. Stop after two failed fixes.
- Two short sketches in text, not several built prototypes.
- Point to files and paste only the part that matters.
- Start a new chat per task, with a short resume note (`/handoff`).
- Use a smaller model for simple steps where your tool allows.

## Safety

Don't paste an employer's or client's confidential data into an AI tool unless your company allows it.

## Prompts to copy

- **Goal + check:** "[goal]. you're done when [check that can pass or fail]. show me [proof]."
- **Proof:** "be empirical. show me the real output, not a description."
- **Bug:** "reproduce it first. fix the cause, then rerun the same reproduction as proof."
- **Repeat mistake:** "this happened twice. change the setup so it can't happen again."
- **Aim high, with a check:** "make this 10x faster. prove it with before and after numbers."

For a messy ask, use `/translate`.

## More in the playbook

`references/playbook.md` sections: 1 saying what you want, 2 proof, 3 fixing it once, 4 thinking before building, 5 running the work, 6 bots and routines, 7 coding only, 8 outside coding, 9 saving usage.
