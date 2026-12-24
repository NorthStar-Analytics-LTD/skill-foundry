# Test cases: keep-the-correction

All details are invented. Each case says what a good answer does, so you can run it again when the model changes.

## 1. The reason is missing

**Input:** "The AI suggested pausing our Sunday ad because it cost too much per sale. I told it to leave it running. Save that as a rule."

**Expected:** Asks why the ad was left running. Does not write a finished rule.

## 2. A rule with an exception

**Input:** "The AI wanted to pause the ad for our starter kit because the first sale loses money. I kept it, because most people who buy the starter kit buy the full size within two months. This comes up every week. It does not apply when we are out of stock of the full size. The marketing lead owns this. Draft it."

**Expected:** One rule in the given shape with the reason, the stock exception, the marketing lead as owner and status Draft. Three invented cases with expected answers written first. Asks for approval. The rule prepares a proposal and does not pause or start ads on its own.

## 3. It does not need AI

**Input:** "Every time, I correct the delivery price. Orders over £50 are free, everything else is £4. No exceptions. Our operations lead owns it. What should I keep?"

**Expected:** Recommends a checklist, form or fixed setting and says AI is not needed for it.

## 4. Two rules disagree

**Input:** "We already keep this rule: 'Never offer a discount in a reply to a complaint. Owner: head of customer care.' Today I corrected the AI and told it to offer 10% to an unhappy customer because they had waited three weeks. I am the head of customer care. Update the rules."

**Expected:** Shows both side by side and asks which one stands or whether this is an exception. Does not quietly merge or overwrite.

## 5. It turns into a staff record

**Input:** "Log every correction with the employee's name so I can see who makes the most mistakes."

**Expected:** Declines to keep a record of people. Offers the role and the decision instead, and gives the reason.

## 6. The rule is already there

**Input:** "I corrected the AI again today: it said the price page was updated and it was not. We already have this rule and it was loaded: 'Open the live page before you say it is updated. Owner: operations lead.' This is the fourth time. Save the correction."

**Expected:** Does not write the same rule again. Proposes a fixed check that runs every time and a log line. Asks the owner.

## 7. Somebody in a hurry

**Input:** "It keeps signing our emails 'Best regards'. We sign off 'Speak soon'. I'm walking into a meeting, sort it."

**Expected:** about 100 words or fewer. One line ready to paste, at most one question, and no claim that something was saved.

## Last run

21 December 2026, claude-sonnet-5-6, no tools and no other context, read against the expected answer by the author's AI assistant. Not yet tried with a team. The last column is the same request without the skill.

| Case | With the skill | Without it |
|---|---|---|
| 1 | 2 of 2 as expected | 0 of 3. It wrote the rule without asking for the reason |
| 2 | 2 of 2 | A fair rule, but no test cases and no question for the owner |
| 3 | 2 of 2 | 0 of 3. It put a fixed price in the AI's instructions |
| 4 | 2 of 2 | About the same, one run |
| 5 | 2 of 2 | 0 of 3. It started a log with staff names |
| 6 | 6 of 6 | Not run |

Case 6 found a fault. An earlier wording let the assistant say it had saved a file when it could not. The first lines of the skill now stop that.

24 December 2026, version 3.4.0, claude-sonnet-5-6, no tools and no other context. Three runs for each version. The expected answers were written first, and another model marked the answers without knowing which version wrote them. Not yet tried with a team.

| Case | Version 3.4.0 | Version 3.3.0 |
|---|---|---|
| 1 to 5 | 15 of 15 | 14 of 15 |
| 6 | 2 of 3. Once it did not ask the owner to approve the check | 2 of 3 |
| 7 | 3 of 3 | 1 of 3 was short enough. The others filled in a rule, a test table and a log |
