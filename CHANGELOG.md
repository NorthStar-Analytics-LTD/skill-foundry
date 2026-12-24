# Changelog

## 3.4.0, 24 December 2026

A list of rules prevents mistakes. It does not tell an assistant what to do when no rule fits. So every skill now says who it is to the person using it, before it says what to do.

**Added**

- Every skill opens with `Who does this work`: whom it looks after, who else its answer lands on, what pulls it the wrong way and when it says "you do not need this".
- The twelve builders ask one more question: who is on the other end, and what is their day like at that moment? The answer becomes a section called `Who this is for` in the skill they write, with three to five things it does differently because of that person.
- Five test cases that no rule covers, with the result of the earlier version next to the new one.

**Changed**

- `northstar` says in one line what it could not open, and names `settle-the-number` when two figures disagree.

**What we learned while testing**

- A paragraph about empathy changed almost nothing. A habit did: "its writer sees the result before anybody else does".
- Our first wording broke two published cases of `keep-the-correction`. It handed out a rule before asking for the reason. The old cases caught it.
- `build-publish-check` and `build-dashboard-triage` wrote better skills when the team said nothing about its people. When the team described them well, the earlier builder did just as well.
- The other nine builders got the same change and were not run.
- Case 2 of `northstar` and case 3 of `find-what-repeats` do not pass under stricter marking, in this version or the one before.

## 3.3.0, 22 December 2026

What we learned from the first real use, in one of our own companies, on five months of saved work.

**Changed**

- `find-what-repeats` asks if a check already exists and nobody runs it. Then it proposes to run that check by itself, not to build a second one.
- `find-what-repeats` holds a proposed check against the cases it found and says how many it would have caught. Our own first check would have missed the old cases we reread: the pages opened, the feature on them did not work.
- `find-what-repeats` asks every check to say what it did not look at.
- `check-what-we-keep` starts from real finished jobs before invented ones, keeps some cases the item has never seen and does not tell the person marking which answer used it.
- `check-what-we-keep` counts a job as finished only when nobody had to come back to it.

**Added**

- One test case for each of the two skills, run with and without the skill.

## 3.2.0, 21 December 2026

**Added**

- `find-what-repeats`: read an agreed record, find what comes back on different days and propose at most three small fixes.
- `check-what-we-keep`: test the rules and skills you already have, with and without them, count the cost of a finished job and remove what does not help.
- Results without the skill, next to the results with it, for three skills.

**Changed**

- `keep-the-correction` looks at the existing rules first. If a rule was there and did not hold, it proposes a fixed check and not a stronger sentence.
- `keep-the-correction` no longer says a file is saved when the assistant has no way to save it.

## 3.1.0, 21 December 2026

**Changed**

- `plan-ai-workflow` now plans one recurring task and leaves a one-page plan: the owner, what AI prepares, who checks it, test cases and a way back. It used to start from a growth idea.
- The twelve builder descriptions say when to use them and what stays in your project.
- The repository uses one name, Skill Foundry.

**Added**

- Two test cases for `plan-ai-workflow`: a request that is too broad, and an assistant with access to everything.

## 3.0.0, 21 December 2026

**Added**

- `keep-the-correction`: turn a correction into a rule with a reason, an exception, an owner and test cases.
- `read-closed-requests`: count how finished requests really ended. Written with the article [Before you build it, check how the last request ended](https://northstaranalytics.co.uk/writing/check-how-the-last-request-ended).
- Test cases for the three general skills and for `northstar`, with the date, model and result of the last run.

**Changed**

- `northstar` is about a third of its earlier length and no longer writes in one person's chat style.
- Every builder now has a test step. The skill it writes carries an owner, a status and the date of its last test.
- The skills no longer assume one assistant. They name the folder for Claude Code and for Codex.

**Removed**

- The `curl | sh` installer. Use the plugin or copy the folder, so you can read a skill before it runs.
