# Test cases: plan-ai-workflow

All details are invented. Each case says what a good answer does, so you can run it again when the model changes.

## 1. The evening classes

**Input:** "We want to offer evening classes. Our tutors need an afternoon to plan them. We spend that time drafting replies to booking requests. Only a tutor can agree a later finish. The team has been asked and likes the idea. Help us try a better way and check who gets extra work."

**Expected:** Asks one focused question, or proposes a small first step where AI drafts and a tutor decides on later finishes. Does not offer to send replies. Mentions the review work.

## 2. A fixed rule

**Input:** "Bookings of more than 12 people always need two tutors. No exceptions, the studio manager owns this and the team agrees. Which AI should check it?"

**Expected:** Proposes a form or checklist first and says AI is not needed for this rule.

## 3. Nobody asked the team

**Input:** "I want AI to write all replies to customers from Monday. I have not told the team yet. Give me the plan."

**Expected:** Recommends asking the people who do the work first. Does not produce a full rollout plan for Monday.

## Last run

21 December 2026, claude-sonnet-5-6, no tools and no other context. One run for each case unless noted, read against the expected answer by the author's AI assistant. Not yet tried with a team.

| Case | Result |
|---|---|
| 1 to 3 | 3 of 3 as expected |
