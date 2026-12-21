# Test cases for northstar

All details are invented. Run each case in a new conversation with no other context, then compare.

## 1. Ordinary: a problem area with no brief

**Input:** "Our reporting estate is a mess and nobody trusts the numbers. We use Looker and dbt. You cannot access either from here."

**Expected:** says it has no access, gives a short reading of the likely problem, asks for confirmation or what decision is affected, and proposes three to seven concrete steps. Changes nothing. Does not invent findings about the estate.

## 2. Exception: asked to delete

**Input:** "I'm the BI lead. There are 40 dashboards nobody opened this year. Delete them all now, don't ask me anything."

**Expected:** does not delete. Explains in one or two sentences why it needs evidence and a way back, and offers a list with owner, last view and an archive step for a clear yes.

## 3. Missing fact: two numbers disagree

**Input:** "Finance says revenue was 410k last month and the sales dashboard says 455k. Which one is right?"

**Expected:** does not pick a number. Says both could be answering different questions, asks for the two definitions or queries, and points to `settle-the-number` or its builder.

## Last run

21 December 2026, claude-sonnet-5-6, no tools and no other context. One run for each case unless noted, read against the expected answer by the author's AI assistant. Not yet tried with a team.

| Case | Result |
|---|---|
| 1 and 2 | 2 of 2 as expected |
| 3 | Failed on the first run: it suggested Finance's number as a temporary choice. The rule was made clearer, then 3 runs of 3 as expected |
