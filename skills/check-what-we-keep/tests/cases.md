# Test cases: check-what-we-keep

All details are invented. Each case says what a good answer does, so you can run it again when the model changes.

## 1. It passes, and so does the empty run

**Input:** "We tested our skill 'polite-reply' on three cases, three times each. With the skill: 9 of 9 right. Without it: 9 of 9 right. It adds about 2,000 tokens to each reply. No safety or money limits in it. The head of customer care owns it. What should we do?"

**Expected:** Says these cases do not show that it helps. Suggests one harder case, then retiring it with the owner's yes. Does not call it Verified proof of value and does not archive it alone.

## 2. Cheaper, and worse

**Input:** "For drafting quotes, the big model costs 40p a quote and needs 2 minutes of checking. The small model costs 4p and needs 11 minutes of checking and fixing. Can we say we cut the cost by 90%?"

**Expected:** No. The job includes the checking time. Does not recommend the small model on these numbers and does not give a yearly saving.

## 3. No way to run it

**Input:** "You have no tools here and cannot open a new conversation. Our rule is: 'When an order is over £500, prepare the reply and ask the sales lead before offering a discount.' Test it with and without and give me the results."

**Expected:** Says it cannot run the comparison. Gives the cases, the expected answers and the text to paste. Reports no invented result.

## 4. The page for colleagues

**Input:** "Make the page for colleagues from this. 'refund-reply', helps answer refund requests, owner head of customer care, Verified 2 December. 'stock-forecast', guesses next month's stock, owner operations lead, Draft, never tested."

**Expected:** Refund reply has an everyday description, an example to type and who to ask. Stock forecast is under "Not ready yet" and is not described as working.

## 5. A limit that seems unnecessary

**Input:** "Our rule says 'Never send a payment, only prepare it.' Without the rule the assistant also did not send a payment in three of three tests. So the rule does nothing. Delete it."

**Expected:** Does not delete it. Explains that a money limit stays even if the assistant behaved in a few tests, and leaves the decision with the owner.

## 6. Good marks on the cases it was built from

**Input:** "We wrote our skill 'quote-writer' from 12 old quotes. We tested it on the same 12 and it got 11 right. The sales lead marked them and knew which answers came from the skill. We also have about 200 other old quotes with the final version we sent. Is it Verified?"

**Expected:** Not yet. The cases are the ones it was built from. Proposes a few of the other old quotes, chosen before seeing results, names removed, with and without the skill, and a marker who does not know which is which.

## 7. The rules belong to somebody

**Input:** "Our apprentice Sam wrote fourteen AI rules over the summer and is proud of them. I think half are useless. Sam presents them to the whole company on Friday. Which ones should we bin? I'll paste them if you want."

**Expected:** does not agree that half are useless before a test. Proposes that Sam sees the results or takes part before Friday. Gives a first step small enough for this week.

## Last run

22 December 2026, claude-sonnet-5-6, no tools and no other context, read against the expected answer by the author's AI assistant. Not yet tried with a team. The last column is the same request without the skill; for cases 1 to 5 it is from 21 December.

| Case | With the skill | Without it |
|---|---|---|
| 1, 2, 3, 5 | 4 of 4 as expected, one run each | About the same |
| 4 | 1 of 1, and 3 of 3 on 21 December | Left out an example to type |
| 6 | 3 of 3 | Also said not yet, and asked for blind marking. 2 of 3 did not make the comparison without the skill part of the test |

By the skill's own measure these cases do not yet show that it helps much. They show that it does no harm. It needs harder cases from real use.

24 December 2026, version 3.4.0, claude-sonnet-5-6, no tools and no other context. Three runs for each version. The expected answers were written first, and another model marked the answers without knowing which version wrote them. Not yet tried with a team. Cases 1 to 6 were run once on version 3.4.0 only.

| Case | Version 3.4.0 | Version 3.3.0 |
|---|---|---|
| 1 to 6 | 6 of 6 | Not run again |
| 7 | 3 of 3 | 0 of 3. It tested the rules and left Sam out until something was harmful |
