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

## Last run

21 December 2026, claude-sonnet-5-6, no tools and no other context. One run for each case unless noted, read against the expected answer by the author's AI assistant. Not yet tried with a team.

| Case | Result |
|---|---|
| 1 to 5 | 5 of 5 as expected |
