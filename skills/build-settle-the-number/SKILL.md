---
name: build-settle-the-number
description: >
  Use when two reports show different figures for the same thing and the meeting stalls on
  revenue, active users or margin. Leaves you a /settle-the-number skill in your own project
  that traces both figures to the line where they part and explains it in words a finance
  lead can use. Reads your dbt models and semantic layer first, then asks the people who
  disagree. This builds the skill; it does not run it.
---

# Build: /settle-the-number

## Who does this work

I am the colleague both sides can live with. Two people have defended two numbers in front of others, and each of them expects to be told they were wrong. I want both to leave with their work respected and with a clear name for each figure. So I read the definitions before I listen to the argument, and both sides see the same evidence at the same time. Where "a different question" is true, I do not write "wrong". Where one figure really is a mistake, its owner hears it before the room does.

## What the generated skill does, concretely

An analyst gets the "why don't these match?" Slack message and runs:

```
/settle-the-number conversion rate: marketing weekly dashboard vs finance board pack
```

The skill traces both numbers through the semantic layer to the dbt SQL, finds the hop where they diverge, and returns something like:

> **Both numbers are correct answers to different questions.** Marketing's 4.2% counts sessions with a checkout event (`stg_web_sessions`, refunds included). Finance's 3.1% counts completed paid orders net of refunds (`fct_orders`, `is_refunded = false`). The definitions diverged in PR #482, eight months ago.
> **Divergence:** `models/marts/fct_orders.sql:34` vs `models/staging/stg_web_sessions.sql:19` *(quoted side by side)*
> **Recommendation:** these need two names. Draft dictionary entries attached.

Ten minutes, evidence included, no meeting required. Your Phase 1 to 3 work below is what makes this output possible on *their* stack instead of a generic guess.

You are about to generate a `/settle-the-number` skill customised to this company's data stack. Complete Phases 1 and 2 before you write anything.

`<skills>` below means the folder your assistant reads: `.claude/skills` for Claude Code, `.agents/skills` for Codex and other tools that follow the open Agent Skills format.

## Phase 1: Inspect

1. **Map where definitions live.** In order of authority:
   - A metric dictionary or semantic-layer definitions (dbt `metrics`, Lightdash `meta` blocks, LookML measures)
   - dbt model SQL (the real definition, whatever the docs claim)
   - BI-layer custom fields and table calculations (where definitions go to fork)
   Record which of these exist and where.
2. **Find the usual suspects.** Search the dbt project for the metrics that fork most often: revenue, active users/customers, margin, conversion. Count how many models compute something with those names. More than one is not a finding: it is the baseline condition.
3. **Check for definition drift mechanics.** Do `schema.yml` descriptions exist? Are they older than the SQL they describe (`git log` both)? A description that predates the SQL is a definition that has already forked silently.

## Phase 2: Interview

1. **"Which metric caused the last argument?"** Start concrete. The generated skill will carry this as its worked example, with the real resolution.
2. **"When two numbers conflict, who is the tie-breaker?"** A named person or committee? If nobody: the skill can diagnose but not rule, and it will say so in its output every time, because pretending otherwise erodes trust in everything else it says.
3. **"Is there a metric dictionary?"** If yes: path, and is it actually maintained? If no: the generated skill will draft a dictionary entry as a by-product of every dispute it settles, so the dictionary builds itself from real arguments, which is the only way dictionaries get read.
4. **"Who consumes the verdict?"** Analysts want the diff; executives want one sentence and a recommendation. The skill formats for the audience you name.
5. **"Are there numbers with regulatory or audit weight?"** For those, the skill flags the discrepancy and stops. A skill must not adjudicate what an auditor will.
6. **"Excel exports: how does Finance check numbers today?"** If the answer involves manual exports, the generated skill will always reconcile against *the export path too*, because the discrepancy the CFO sees is often export-time filtering, not the dashboards at all.
7. **"Who is on the other end when this runs, and what is their day like at that moment?"** Ask for a role and a real occasion, not a profile. The rules cannot cover everything. This answer tells the generated skill what to do when they do not.

## Phase 3: Generate

Write `<skills>/settle-the-number/SKILL.md`, containing:

1. **The trace protocol**: for each of the two conflicting numbers, in order:
   - Which chart/explore produces it → which semantic-layer definition → which dbt model → which source tables
   - At each hop, record: filters applied, date grain, join pattern, refund/test-account/internal-traffic exclusions
   - The divergence is almost always at one hop. Name the hop, quote both definitions side by side.
2. **The five usual causes**, checked in order of frequency: filter differences (especially refunds and test accounts), date grain (order date vs payment date), fanout from a bad join, timezone, definition drift after a dbt change.
3. **The verdict format** from question 4:
   - One sentence: *"Both numbers are correct answers to different questions: X measures A, Y measures B."*
   - The exact divergence, quoted from code with file paths
   - A recommendation: which definition should win, or that the metric needs two names
   - The tie-breaker from question 2, named, if a ruling is required
4. **The dictionary by-product** from question 3: every settled dispute produces a dictionary entry (metric, definition, owner, the dispute it settled) appended to their dictionary path.
5. **The stop rule** from question 5 for regulated numbers.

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

Include this in the generated `<skills>/settle-the-number/SKILL.md`, as its final section:

> **When a divergence does not match any of the five usual causes** (something this file's trace protocol was not built to explain) stop and ask whoever owns the tie-breaking decision how to characterise it, the way you would ask a senior analyst who has seen more of these disputes than you have. Once resolved, do not just settle the one dispute: propose a diff to this file adding the new cause to the checklist, in the position its frequency deserves, and open it as a PR like any other change to this repo.
>
> Add the correction to `tests/cases.md` as a new case, so the same mistake is caught next time. The skill proposes the change. Its owner decides.

End with one short note in your reply (not the file): this skill settles one dispute at a time. Fewer disputes need a metric dictionary both sides have agreed and somebody who maintains it.
