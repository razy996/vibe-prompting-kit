---
name: handoff
description: Write a short resume note so a fresh chat can pick up without rereading everything, which saves usage on long work. Use for /handoff when a chat gets long, and /handoff pickup in the new chat.
disable-model-invocation: true
argument-hint: "[pickup]"
---

# Handoff

Adapted from Lauren Tan's pstack playbooks pause-safely and session-pickup (MIT).

## /handoff

1. Finish or undo the step in progress, so nothing is left half done.
2. Write HANDOFF.md in the project folder, replacing any old one, in 15 lines at most:
   - Goal:
   - Done when:
   - Done and checked: with how it was checked
   - Done, not checked:
   - Decisions: one line each, with why
   - Next step:
   - Watch out: what failed, and what not to retry
   - Read first: up to 5 file paths
   With no project folder, print the note in a code block instead.
3. Tell me: "Run /clear, then /handoff pickup", or "Paste this note into a new chat."

## /handoff pickup

Read HANDOFF.md (or the pasted note), and don't reread the whole project. Quickly check the "done" claims on the real thing (run it or open it). Don't redo finished work. Start at the next step, and tell me in two lines where we are.
