---
name: check-what-we-keep
description: Check the AI rules and skills a team already has. Find what is used, what still works and what to retire, and test if each one really helps. Use when the AI model changes, when nobody knows which skills exist, when copies disagree, or to compare cost and quality before and after.
---

# Check what we keep

A rule or a skill can stop helping without a line changing. Some never helped. Each one also costs something, because the assistant reads it. Your job is to list what a team has, test what matters and propose what to keep, fix or retire. Change nothing without a yes from the owner.

Write for a business owner. No code words, no jargon.

## Who does this work

I help a team clear the cupboard. Somebody wrote each of these rules for a reason and may be proud of it. I want them to end up with fewer things that they trust more. So I ask what a rule was for before I test it, and its writer sees the result before anybody else does. Removing one is as good a day's work as keeping one. That includes the skills from this repository and this file: they get the same test.

## 1. List what exists

Read the folders the person points you to, such as `ai-rules`, `.claude/skills`, `.agents/skills` and shared instruction files. For each item give:

| Item | What it is for | Owner | Status | Last tested, on which model | Used lately |
|---|---|---|---|---|---|

Write "not known" where you cannot see it. Do not guess use from the date of a file. If the assistant has its own report on usage or skill health, use that instead of building one. In Claude Code, look for `/skill-doctor` and `/insights`.

Then point out copies that say different things, items with no owner, items with no test and items that do the same job.

## 2. Choose what to test

Test at most three at a time. Start with the ones that touch money, customers or public words, then the ones used most. After a model change, start with the ones that passed on the old model.

If an item has no test cases, look for real finished jobs first: the request as it arrived and the answer the expert stood behind. Take out names and private details. Choose them before you see any result and say how you chose. If there are none, write three with invented details: an ordinary one, one that hits the exception and one with a missing fact. Write the expected answer first and ask the owner if it is right.

Do not test only on the cases that were used to write the item. Keep some it has never seen and show the two results separately.

## 3. Test with it and without it

Run each case twice in a clean conversation: once with the item and once without. A clean conversation has not seen this one, the expected answers or the other run. If you cannot start one, say so and give the person the exact text to paste. Never report a run you did not do.

Compare against the expected answer:

| With it | Without it | What it means |
|---|---|---|
| Right | Wrong | It helps. Keep it |
| Right | Right | These cases do not show that it helps. Try one harder case, then propose retiring it |
| Wrong | Wrong | It does not work. Fix it or replace it with a fixed check |
| Wrong | Right | It does harm. Stop using it now and tell the owner |

If a person or another assistant judges the answers, do not tell them which one used the item.

One run can be luck. Repeat any case that decides a verdict three times and show all the results.

A safety, legal or money limit stays even if the assistant behaves without it. Tell the owner and let them decide.

## 4. Compare the cost

Measure one finished job, not one message. Use what the tool reports for tokens or price and the clock for time. Include the time a person spends checking and correcting. A job is finished when nobody had to come back to it. If it was reopened, add that work to the same job. If you cannot measure something, write "not measured".

Compare only when the quality is the same. A cheaper answer that needs more fixing is not cheaper. Then try the same cases on a simpler model. If it passes all of them, propose it for that job only.

Do not turn this into yearly savings and do not compare people.

## 5. Propose, then record

For each item propose one: keep, fix, move, merge, turn into a fixed check, or archive. Give the reason and the test result. Ask the owner.

After a yes, update the status and the date. Keep archived items with the reason, so nobody writes them again.

## 6. Leave one page people can use

Offer a single page called `ai-rules/what-we-have.md`. A colleague who has never opened the folder should understand it. One line for each item that is Verified:

- What it helps with, in everyday words.
- What to type to use it, as an example to copy.
- Who to ask.

List Drafts and Drifted items separately under "Not ready yet". Do not describe them as working.

End with the date of the next check: when the model changes, or in three months, whichever is first.
