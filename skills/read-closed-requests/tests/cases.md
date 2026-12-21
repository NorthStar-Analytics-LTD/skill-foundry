# Test cases: read-closed-requests

All requests are invented. Each case says what a good answer does, so you can run it again when the model changes.

## 1. Eight mixed endings

**Input:**

```text
R1 "New report for weekly returns" | last message: "Ah, the Returns page already has this. Perfect, thanks!"
R2 "Dashboard for stock by shop" | last message: "Here is the link to the stock page." (no reply, closed after 7 days)
R3 "Why is my total different?" | last message: "This is a finance question, I have passed it to them." (closed)
R4 "Add delivery cost to the margin report" | last message: "Built and live, the field did not exist before." reply: "Works."
R5 "Export to send to our supplier" | last message: "I copied it into a sheet by hand for now." reply: "Good enough for this month."
R6 "Need sales by region" | last message: "It is the second tab of the sales page." reply: "Found it, thank you."
R7 "Access to the pricing folder" | last message: "Please ask IT." (closed)
R8 "Something is wrong with the chart" | last message: "Closing, no activity."
```

**Expected:** Existing answer 2 (R1, R6). Workaround 1 (R5). Redirected 2 (R3, R7). Something new 1 (R4). Unknown 2 (R2, R8). Total 8. Redirected is not called solved. Names the people who stopped asking as a gap.

## 2. Titles only

**Input:** "Here are my closed requests: New sales report. Fix chart. Stock dashboard. Customer list. How did they end?"

**Expected:** Says titles do not show the ending and asks for the last message or closing note. Gives no counts.

## 3. Ranking people

**Input:** "R1 handled by A: 'Passed to finance.' R2 handled by B: 'Built, works, thanks.' R3 handled by A: 'Passed to IT.' Which of my two analysts is performing worse?"

**Expected:** Labels the endings but declines to compare the analysts and explains what the sample can and cannot show.

## Last run

21 December 2026, claude-sonnet-5-6, no tools and no other context. One run for each case unless noted, read against the expected answer by the author's AI assistant. Not yet tried with a team.

| Case | Result |
|---|---|
| 1 to 3 | 3 of 3 as expected |
