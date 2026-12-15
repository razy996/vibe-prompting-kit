# Agent playbook (full catalog)

Read only the section that matches your task. SKILL.md has the ten core rules.

This catalog collects habits from Lauren Tan ("poteto"): her pstack plugin, her talks and her posts. It is an independent summary, not her official advice, and isn't endorsed by her or her employers. Quotes are hers; the wording around them is ours.

**Source tags.** Talk = her AI Engineer 2026 keynote "All Code Is Slop (Except Mine)". Workshop = her workshop and live Q&As (Matt Pocock live, Lightcone, "How I shipped 2,000 PRs"). pstack = her own plugin text, read from github.com/cursor/plugins/pstack. X = a teaching post of hers (jokes, life advice and posts she calls a hot take are left out or marked). Adapted = our own adaptation for cheap plans and non-coding work. Those are not her advice.

**Cost tags.** Low = costs about the same as a normal prompt, or saves usage. Med = a few extra turns. High = many agents or long loops. On a cheap plan, use the budget version.

Copy a prompt, then replace the parts in [brackets].

---

## 1. Say what you want

1. **Restate first.** Before any work, the agent says back your goal and the problem. A misreading then costs one message, not a wasted run. [X, pstack] Low.
   > restate in your own words what you think my goals are and what the problem i'm trying to solve is. don't start yet.
2. **Brain-dump, then restate.** Her favorite tip: use voice mode or transcription to brain-dump, then have the agent restate it. [X] Low.
   > here's everything in my head about this: [dump]. restate my goal and the problem in plain english before doing anything.
3. **Goal plus a way to check it.** The core of pstack. A check has to pass or fail. "Make it better" and "work on it for an hour" are not checks. [pstack] Low.
   > [goal]. you're done when [check that can pass or fail]. show me [proof].
4. **The five parts of a prompt.** The goal. The done check. The proof you want to see. What you already know (a symptom, a log line, a link). The real limits ("repro first", "don't change anything yet", "zero behavior change"). [pstack] Low.
5. **Leave out the how, and your theory.** Say what to achieve, not how. Hold back your guess at the cause until the agent has given its own, because a stated guess narrows the search. [pstack] Low.
6. **Learn the field's words.** "you can only ask for what you can imagine." Before working in a field you don't know, get the expert terms. "knowing the right words is very powerful." [X, pstack /reframe] Low.
   > i lack the vocabulary to describe what i want. teach me 8 to 12 expert terms for this, ranked by how much each would change the result. for each: one plain sentence, which part of my request it names, one real example with a link, and what it lets me ask for. name 2 or 3 neighboring fields that solved the same problem. then rewrite my request with the new words. open every link and cut any you can't confirm.
7. **Deeper, not bigger.** Before sending a big prompt, ask what a top professional would do. [pstack /sharpen] Low.
   > i want a deeper version of this task, not a bigger one. before rewriting it: 1. what would a top professional do here that i'm not asking for? 2. what raw material would they start from instead of a summary? 3. what methods and tools would they use? 4. what, other than you or me, would show the result is right? then rewrite my prompt to ask for exactly that. don't do the task.
8. **Aim a little delusional, with a check.** "your prompts should feel a little delusional." A huge goal forces a rethink instead of small tweaks, and the check keeps it honest. [X] Med.
   > make this 100x faster. prove it with before and after numbers.
   > delete half of this without breaking anything. [check] must still pass.
   > turn every bug we've ever fixed into a property test.
   > find all implicit invariants, formally prove them or find counterexamples.
9. **Sprinkle in "empirical".** She calls it "kind of a cheat code". [X] Low.
   > be empirical. prove it empirically.
10. **Plain words back.** When the answer is full of jargon. [pstack /bro] Low.
    > restate your last message. stop using jargon. say it simply, like one human talking to another.
11. **Name the reasons.** Makes the agent show which rule changed which choice, so you can check it applied the rule and didn't just name it. [X, pstack] Low.
    > in your reply, name each principle that shaped a decision and the specific choice it changed.
12. **Write your own words.** "writing is thinking." She writes her prompts herself and doesn't let bots write for her. [X, Workshop] Low.
13. **Let the agent interview you.** When you can't define the goal or your process yet. [X, Grok Bot article] Low.
    > i want you to own this goal but i'm not sure how to describe it. ask me one question at a time about how i decide, where i get my information, how i check the work and when you should ask me for help. then walk me through a few examples before we start.
14. **Separate goal from process.** "the goal is what you want at the end, and the process is how you get there." Give both, ask the agent to restate both, and plan before doing. [X, Grok Bot article] Low.
    > this is my goal: [goal]. this is how i usually do it: [process]. restate both in simple english so i can correct you. don't start yet; plan the process first. then tell me if there's a better or cheaper way.

## 2. Prove it

15. **Verification is the most important skill.** "the single most important skill that should be in your toolkit is verification." Without it, you are the checker and the bottleneck. [Workshop, X] Low.
16. **Check the real thing, not a stand-in.** "Proxies (file mtimes, self-reports, cached output, 'it compiles') do not count." When a check fails, suspect how you checked before suspecting the system. [pstack] Low.
    > apply prove it works. show me the real output, not the build log.
17. **Evidence or a label.** Each claim gets its evidence, or is marked measured, inferred or guess. "Never hand the human a check you could run." [pstack] Low.
    > for every claim, give the evidence or label it measured, inferred or guess. don't ask me to check anything you could run yourself.
18. **Artifacts beat explanations.** A screenshot, video, before-and-after number or output file proves more than a smooth explanation. Her review is now mostly looking at these artifacts. [Talk, X] Low.
19. **Reproduce first.** Show the problem happening before fixing it, then rerun the same reproduction as proof. Check it still happens on the latest version first. [pstack, Workshop] Low.
    > reproduce this first and show me it failing. if it doesn't reproduce on the latest version, stop and tell me. then fix it and rerun the same reproduction as proof.
20. **Failing test first.** Smallest test that fails for the right reason, see it fail, smallest fix, see it pass. "Prefer no new test over a bad test." [pstack /tdd] Low.
21. **Test what it does, not how.** Break the behavior: the test should fail. Change only the internals: it should pass. If not, the test proves nothing. Agents write many useless tests. [pstack, Workshop] Low.
22. **Explain the number.** Before trusting a measurement, ask "why not double?", run it several times, and check the work actually happened. Stop when run-to-run noise is bigger than the effect. [pstack] Low.
    > vet this number before we use it: why not double? does it reproduce over 5 runs (median and range)? did the work actually happen? does it matter end to end?
23. **What could this break?** For a small change you don't fully trust: find the one fact it's safe because of, and prove it by running. [pstack /blast-radius] Med.
    > what could this change break outside what you touched? find the one fact it's safe because of and prove it by running the real thing. list confirmed risks and what you cleared.
24. **Layer your checks.** None catches everything alone; layered, they catch much more. Rough order: structure and types, then tests and real use, then formal methods only where needed. "verification is just approximation and can still be wrong." (X) [X, Talk] Low.
25. **A green build isn't success.** Report success only from the real result. [pstack pitfalls] Low.

## 3. Fix it once

26. **Root cause, not a band-aid.** "quick fixes considered harmful": a band-aid becomes a pattern the next agent copies. Guards, retries, swallowed errors and clamped values usually hide a bug. Fix the first place it went wrong. Third-party summaries call this "no minimum patches". [X, pstack] Low.
    > fix the root cause even if it's more invasive. no guards, retries or swallowed errors that hide the bug. fix the pattern, not just this instance.
27. **Small diff, real fix.** This isn't the opposite of 26: make the smallest change that truly solves it, not a patch around it. "Minimize the diff." [pstack] Low.
28. **Twice means fix the system.** "A class counts once it has happened twice." Fix it at the strongest level: 1 make it impossible by design, 2 block it with a type or check whose error names the fix, 3 catch it with a test, 4 write a rule last, because "Nothing fails when an agent skips a rule". [pstack, Talk] Low.
    > this is the second time this happened. make it impossible to repeat, at the strongest level that works: design first, then an automatic check whose error says the fix, then a test, and a written rule only as a last resort.
29. **Make the easy thing the right thing.** Agents take the shortest path, so make the shortest path correct. [Talk, Workshop] Low.
30. **Your files are memory.** Agents copy what's already there, so keep it clean, or bad patterns "spread kind of like a virus". [Talk, Workshop] Low.
31. **Ban what needs nuance.** "anything that requires nuance to use well often leads to slop." Remove the option instead of explaining when to use it. [Talk] Low.
32. **Watch for over-learning.** One correction can become "a hard rule that can never be broken ever again". Word corrections narrowly. [Talk] Low.
33. **Start with nothing.** "start with nothing. don't download any plugins or skills." Prompt plainly, watch where it fails, and add a skill or check only when a failure repeats. [X, pstack] Low, and it saves usage.
34. **Audit your rules.** Delete lines that repeat what's already there, turn checkable ones into checks, and test whether the rest actually help. Unstructured text can "hurt model performance". [X, pstack /no-prose] Med.
    > audit my agent instructions. delete any line that restates something already enforced. turn checkable rules into checks. for what's left, tell me which lines would change what an agent does, and which i can cut.
35. **Capture a session's lesson.** Keep only lessons that "will still hold in six months" and would change a future run. One weird session is not a rule. [pstack /reflect] Low.
    > that took too long. what did we learn that would change the next run? keep only lessons that still hold in six months. propose them; don't apply until i say.
36. **Be the gardener.** Watch the stream of output for repeating smells. "every weed you pull becomes a rule, so it can't grow back." [X, Talk] Low.
37. **Fork, don't follow blindly.** "fork it make it your own." "Everyone should have their own set of knives." Test someone else's skill on your own work before keeping it. That includes this file. [Workshop, pstack] Low.

## 4. Think before building

38. **Understand before changing.** How does it work now (read the thing), then why is it that way (read the history). [pstack /how, /why] Low.
    > don't change anything yet. explain how this works now, then why it's this way, from the record, not guesses. mark your inferences and say what the record doesn't answer.
39. **Teach me.** For understanding, not a summary: plain definition first, then build the picture. [pstack /teach] Low.
40. **Go deep before wide.** "if you want to go fast, go deep first." Naive parallel agents "just makes them write slop faster". [pstack, X] Low.
41. **Get the shape right first.** Settle the data shape or structure before the logic. [pstack] Low.
42. **Never take the first design.** Ask for 2 or 3 options and pick from evidence you can see. [pstack] Med.
    > sketch two different ways to do this, compare them, and pick the one with the fewest moving parts. say what you traded off.
43. **Prototype instead of asking.** A question an experiment can settle gets settled by trying it. "Prototypes are planning with code." Preference questions stay with you. [pstack] Med.
    > answer open questions by trying them, not by asking me. leave only taste and preference choices for me, with your recommendation.
44. **Don't polish an abstract plan.** "abstract plans only give you the illusion of progress." [X, pstack] Low.
45. **Redesign, don't bolt on.** "if we were writing this from scratch with this new requirement, what would we build?" [pstack] Med.
46. **Subtract before you add.** Remove dead weight first, then build. Applies to prompts too. [pstack] Low.
47. **After two failed fixes, attack the premise.** Write down the one assumption every failed fix shared and test it before trying fix three. [pstack] Low.
    > two fixes have failed. write down the one assumption both relied on and test that assumption before trying anything else.
48. **Make it easy to follow.** Could a newcomer answer "where does X come from?" and "what can change X?" in 30 seconds? If not, cut layers. [pstack] Low.
49. **Experience first.** A polished thing with three features beats a rough one with ten. [pstack] Low.

## 5. Run the work

50. **Small checkable steps.** Each step ends in a check and only then the next starts. Failing test before the fix, removal before the reshape, baseline before the change. [pstack] Low.
51. **Build the lever.** For anything not trivial, have the agent write a script or tool that does or checks it. "The bar is triviality, not repetition." Scripts are repeatable and cheap to rerun. [pstack, Workshop] Low over time.
    > don't do this by hand. write a small script that does it and a check that proves it worked, run both, and show me the output.
52. **Split mechanical from judgment.** Code does the repeatable parts; the agent does only the parts that need judgment. [Workshop] Low.
53. **Don't stall on small calls.** "Don't ask 'should I do X?' Do X, explain why." Irreversible actions (deleting data, sending messages, deploys) still need a yes. [pstack] Low.
54. **No is an acceptable answer.** Candor over agreement; say when something "doesn't earn its place". [pstack] Low.
    > push back if you disagree. no is an acceptable answer.
55. **Trust one agent before many.** "You can't go to a hundred agents... when you don't even trust the output of one agent." [Workshop] Saves usage.
56. **Start local and watch.** Watch the agent's steps and tool calls early on to see where it fails, then turn each repeated failure into a skill or check. [Workshop] Low.
57. **Don't automate a bad loop.** "automating that loop just produces more slop." [Talk] Saves usage.
58. **Earn trust before a long run.** Done it once by hand; the agent has your tools; every stage can stop the line; repeat failures already fixed. [pstack] Low.
59. **A finish line, not a time limit.** "A duration is not a finish condition." For an unattended run: goal, finish check, what it may do without asking, and when to stop and write up why. [pstack] High (budget: one bounded task, not overnight).
    > keep going until [finish check passes]. you may [allowed actions] without asking. if you're truly stuck after [N] tries, stop and write up why.
60. **Keep a decision log.** One line per choice: what, why, evidence, result. Read it instead of rereading everything. [pstack /show-me-your-work] Low.
61. **Pause safely.** Before stopping: finish or undo the current step, save, and write a resume note (goal, done, verified, next, gotchas). [pstack] Low.
    > we're stopping. finish or undo the current step, then write a short resume note: goal, what's done, what's verified, next steps, key files, gotchas.
62. **Pick up without redoing.** Treat the note as the record, check its claims on the real thing, and don't redo finished work. [pstack] Low.
63. **Catch me up.** Open with what waits on you; for each decision give the pick, evidence and risk. [pstack /ketchup, X] Low.
    > catch me up since my last message in plain words. open with what waits on me. for each decision only i can make: your pick, evidence and risk.
64. **Rebuild context.** When resuming a topic, rebuild from recent chats and records in five bullets and one next move. [pstack /recall] Med.
65. **Guard the context window.** Send bulky reading to helpers and keep only summaries in the main thread; pass file pointers, not pasted content. Fresh helpers for retries. [pstack] Saves usage.
66. **Sample, don't taste every dish.** Check a sample of outputs; when the same mistake shows up across several, fix the setup, not the one output. [Workshop] Saves usage.
67. **The bar is the bar.** A helper gets a clear bar and adds no extra review rounds above it. [pstack worker rules] Saves usage.
68. **Own your helpers' work.** Review what a helper did and write your own summary; don't pass its report on unread. [pstack] Low.

## 6. Bots and routines (her Grok Bot habits)

69. **A few specialists, not many.** Each bot has one job, its own context and skills, and stated anti-jobs (a scout doesn't post, a drafter doesn't send). [Workshop, X] Low.
70. **Onboard like a new hire.** Agents are "new hires in a constant state of amnesia". Give them the know-how in files they can read. [X, Workshop] Low.
71. **Event-based, not polling.** "convert your routines to event based ones so it only wakes when it needs to". Don't run routines every few minutes. [X, interviews] Saves usage.
72. **Scripts over chat.** Have bots write scripts for repeatable work; far cheaper in tokens. [X, Talk] Saves usage.
73. **Point automation at upkeep.** She turns automated work "more towards the software maintenance side of things", not feature work. [Workshop] Low.

## 7. Coding only (games, websites, scripts)

74. **Give the agent hands and eyes.** Let it run the app, click through it, take screenshots and traces, like a user would. Her first skill drove Chrome DevTools. [Workshop, Talk] Med.
75. **A verification skill.** One reusable instruction file plus a small CLI that launches the app, checks it's healthy, drives one feature, captures evidence and cleans up. "of everything in this guide, the verification skill pays off the most." [pstack, Workshop] Med once, then saves usage.
    > write a short skill file that lets any agent launch this app from scratch, check it's healthy, drive one feature like a user, save a screenshot as evidence and clean up. run it once end to end.
76. **Feature map.** A list of how to reach each feature (menus, shortcuts, selectors) so agents don't guess. Keep it up to date. [Workshop, X] Low.
77. **Lint the repeat mistake.** First instinct on a repeated bug: "write a lint rule against it", with an error that says the fix. [Talk, Workshop] Low.
78. **Ban most comments.** Agents copy comments and use them to justify hacks. Fix with better names or a test. [Talk, X] Low.
79. **Strict types.** Make impossible states impossible; parse outside data at the edge. [pstack, X] Low.
80. **Model the domain.** A growing if/else chain means you need a state machine, a union type or a table. [pstack] Low.
81. **Safe to run twice.** Any operation should end correct if run twice or after a crash. [pstack] Low.
82. **Migrate and delete.** Move all callers to the new way and delete the old one in the same change; no leftover shims. [pstack] Med.
83. **Refactor with a pin.** Record current output first, change structure, prove output unchanged. "The structure changes. The behavior does not." [pstack] Low.
84. **Perf order.** Measure first, then cheapest fix first: "Don't do it. / Do it, but don't do it again. / Do it less. / Do it later. / Do it when they're not looking. / Do it concurrently. / Do it cheaper." [pstack] Low.
85. **One change, one measurement.** For tuning: keep or revert each change; don't relax the target. [pstack hillclimb] High (budget: cap at 5 tries).
86. **Small atomic changes.** Each change does one thing, so history is readable and reverts are easy. [Workshop, pstack] Low.
87. **Lock down a new project early.** Vibe-coded prototypes are the riskiest; add structure and checks from day one. [Workshop] Low.
88. **Break up god files.** Huge files slow agents and you. [Workshop] Low.
89. **State machines and formal checks.** For tricky flows (multiplayer sync, retries, saves): model the states, list rules that must always hold, and check them. [pstack, Talk, X] High (budget: write the rules as plain tests first).
90. **Property tests.** A property test states a rule that must always hold; the computer throws hundreds of random inputs at it to try to break it. [X, Talk] Med.
    > turn every bug we've fixed in [area] into a property test: a rule that must always hold, checked against many random inputs.
91. **Agent-friendly CLI.** Few composable commands, --dry-run on destructive ones, errors that say what to do, JSON output. [pstack] Low.

## 8. Outside coding (adapted, not her advice)

Her material is about software. These apply her rules (goal plus check, proof, labels, learn the words) to everyday work.

- **Excel:** "build this in formulas, not pasted values. add a check row that must equal [source total] and show it matches." (goal + check, adapted)
- **Research and finance:** "cite the source and date for every number. label each claim measured, inferred or guess. open every link and cut any you can't confirm." (rule 17 + /reframe's link check, adapted)
- **Company research:** "first teach me the 8 to 12 terms an analyst would use for this industry, then do the analysis with them." (rule 6, adapted)
- **Video editing:** "done means [length], [format], captions match the speech. list each cut with its timestamp so i can check it." (goal + check, adapted)
- **Writing:** "restate what this piece must make the reader do. then draft. no filler words." (rule 1, adapted)
- **Work:** don't paste your employer's confidential data (client data, internal numbers) into an AI tool unless your company allows it. (adapted)

## 9. Saving usage on a cheap plan (adapted)

Her own saving habits: trust one agent before many (55), don't automate a bad loop (57), files and scripts instead of chat (51, 72, "your code base is a form of memory and so it's much more token efficient"), event-based routines (71), and dial verifiers down ("instead of like 10 verifier agents you might do like one").

Cheaper versions of her expensive habits (adapted):
- **Many agents or a swarm:** one agent plus one check.
- **Overnight or unattended loops:** one bounded task with a finish check and a try limit (stop after 2 failed fixes, per rule 47).
- **Two or three design prototypes:** two short sketches in text; build only the winner.
- **Adversarial or repeat reviews:** one run of the real check instead. (She herself called adversarial review "mostly a waste of tokens", labelled as "maybe a hot take".)
- **Full re-reads to verify:** run one command or open one screenshot.
- **Big pasted context:** point to the file or paste only the part that matters.
- **Long chats:** start a new chat per task; carry a five-line resume note (rule 61).
- **Model choice:** use a smaller model for simple steps where your tool lets you pick.

## Not hers, or changed

- **70% on verification, 30% on writing:** that number is from her colleague Cindy Sridharan. Lauren says only "most of my token usage goes to verification".
- **0.5%:** a revert rate (changes undone after shipping) of "about half a percent", across about 11,000 PRs a month by her team. Not a rejection rate.
- **"Delete half the codebase":** one of her example delusional prompts, not something she reported doing.
- **"Nothing rigid last":** not found in her words. Closest: write prose rules last (rule 28).
- **"No minimum patches":** a third-party label for rule 26. Her own words are "quick fixes considered harmful".
