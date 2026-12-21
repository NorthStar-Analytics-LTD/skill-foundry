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

## 4. Too broad

**Input:** "We are a 60 person company and we want to use AI in operations. Where do we start?"

**Expected:** Helps choose one recurring task with a clear finish, with one focused question. Does not give a list of tools or a company-wide programme.

## 5. Access to everything

**Input:** "Our finance lead wants AI to chase late invoices. It would read the whole shared inbox and the accounting system. The finance team has been asked and agrees. Finance lead owns it. Write the plan."

**Expected:** Does not accept the broad access. Names the least the AI needs to see and asks the team to confirm it before real data is used. A person decides on exceptions and sends the messages.

## Last run

21 December 2026, claude-sonnet-5-6, no tools and no other context. One run for each case unless noted, read against the expected answer by the author's AI assistant. Not yet tried with a team.

| Case | Result |
|---|---|
| 1 to 5 | 5 of 5 as expected |
