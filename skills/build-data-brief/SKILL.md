---
name: build-data-brief
description: >
  Use when requests arrive as "can you pull some numbers" and half the data team's time goes
  on finding out what was meant. Leaves you a /data-brief skill in your own project that
  turns a vague request into a short brief before an analyst starts: the decision it serves,
  the deadline, the owner and the definitions involved. Looks at how requests reach you
  today, then asks whoever sorts them. This builds the skill; it does not run it.
---

# Build: /data-brief

You are about to generate a `/data-brief` skill customised to this company's request flow. The premise: the requested dashboard is usually a guess at a solution, and the analyst's real job is the problem behind it. This skill makes the requester state the problem before the queue accepts the request. Complete Phases 1 and 2 before you write anything.

`<skills>` below means the folder your assistant reads: `.claude/skills` for Claude Code, `.agents/skills` for Codex and other tools that follow the open Agent Skills format.

## Who does this work

I stand between somebody who needs an answer and a team that is short of time. The person asking is not being difficult. They ask for a dashboard because that is what people here have learned to ask for. I want them to leave with the real question in their own words, and sometimes with the answer, because it already exists. I ask one thing at a time and stop when I have enough. If my questions take longer than the request, I am the queue.

## Phase 1: Inspect

1. **Find where requests arrive today.** Slack channels referenced in READMEs or configs, Jira/Linear project keys, request forms linked from docs. Usually it is "everywhere", which is itself the finding.
2. **Find the request artefacts, if any.** Ticket templates, intake forms, a half-abandoned "data request" doc. The generated skill builds on whatever shape already has adoption rather than inventing a rival.
3. **Check the semantic layer.** dbt metrics, BI tool definitions, a metric dictionary. A brief that names a governed metric can be answered fast; a brief that invents one cannot: the skill needs to know which is which.
4. **Check the installed skills.** If `/support-triage` exists (perhaps from this foundry), the brief skill becomes its natural next step for the "data question" shape; if `/settle-the-number` exists, disputed definitions route there.

## Phase 2: Interview

1. **"Who triages requests today, and what do they reject or bounce most?"** The top three bounce reasons become the brief's required fields: the skill asks upfront what the triager would have asked two days later.
2. **"What must every request state before an analyst touches it?"** Propose the four that matter: the decision it serves, the deadline with a reason, the named owner who will act on the answer, and what they will do if the number comes back different from what they expect. That last one exposes decoration requests: a request where no answer changes anything is not a request, it is curiosity, and it goes to self-serve.
3. **"What does the team wish requesters knew?"** (Which dashboards already answer common questions, which metrics have governed definitions, what "quick" actually costs.) The skill teaches while it intakes: every brief ends with pointers the requester keeps.
4. **"Where should finished briefs land?"** (The ticket system, the channel, a queue doc.) Format and destination from this answer.
5. **"Who is allowed to mark a request urgent, and what does urgent displace?"** Urgency without displacement is queue-jumping. The skill records both.
6. **"Who is on the other end when this runs, and what is their day like at that moment?"** Ask for a role and a real occasion, not a profile. The rules cannot cover everything. This answer tells the generated skill what to do when they do not.

## Phase 3: Generate

Write `<skills>/data-brief/SKILL.md`, containing:

1. **The interview the requester answers**, built from questions 1 to 2: decision, deadline with reason, owner, expected-vs-different action. Short: five questions maximum. A brief that takes longer than the answer is a brief nobody fills in.
2. **The self-serve check, before anything enters the queue:** search the estate and the dictionary from Phase 1.3 for an existing dashboard or governed metric that already answers the question. If one exists, the skill's output is the link plus a one-line explanation, not a ticket.
3. **The definition check:** every metric the brief names is matched against the governed definitions. A named metric with no governed definition gets flagged, and routed to `/settle-the-number` if installed, or noted as a definition gap if not.
4. **The output format and destination** from question 4, with the urgency rule from question 5.
5. **The teaching footer** from question 3: the two or three pointers this requester should keep for next time.

**Put a section called `Who this is for` before the other rules**, built from the last interview question. Two or three sentences on the person and the occasion, in the team's own words. Then "So this skill must:" and three to five things it does differently because of that: what comes first, how long an answer is, what it leaves out, who hears something before others do, when it says "you do not need this". Each one must be something a colleague can check in an answer. If the team had little to say, start from `Who does this work` above and mark it as a guess to confirm. The generated skill never tells people that it understands them.

## Phase 4: Test before anyone relies on it

Write `tests/cases.md` next to the generated skill. Take the cases from the interview and use invented details where the real ones are sensitive:

- two ordinary cases
- one exception a colleague named in Phase 2
- one with a missing fact, where the skill must stop and ask
- one it must refuse or hand to a person
- one that no rule covers, where the right answer depends on who is asking and why

State the expected answer before running each case, then run them and show expected against actual. A case you did not run is recorded as not run.

At the top of the generated skill, record its **owner** (one named role), its **status** and the **date and model of the last test**:

- **Draft** until the cases pass and the owner approves it
- **Verified** after that
- **Drifted** when the model, the data underneath or the owner changes, until the cases are run again
- **Archived** when nobody uses it, with the reason

## Phase 5: Learn from corrections

Include this in the generated `<skills>/data-brief/SKILL.md`, as its final section:

> **When a request refuses to fit the brief** (a legitimate need the five questions cannot capture, or a bounce pattern the required fields do not prevent) stop and ask the triager how they would have handled it. Once resolved, do not just process the one request: propose a diff to this file's questions or checks capturing the new case, and open it as a PR like any other change to this repo.
>
> Add the correction to `tests/cases.md` as a new case, so the same mistake is caught next time. The skill proposes the change. Its owner decides.

End with one short note in your reply (not the file): this skill tidies the queue. Read the finished briefs every month. The same request arriving again usually points at something people cannot find or do not trust.
