---
name: build-dashboard-health
description: >
  Use when a dashboard clean-up is done and the estate starts to rot again. Leaves you a
  /health-check skill in your own project that notices drift, proposes the next stage for
  each dashboard (Draft, Verified, Drifted, Archived) and drafts the note to its owner.
  Reads your metadata first, then asks whoever owns governance. For the one-off audit use
  /dashboard-triage; this is the loop that keeps its result. This builds the skill; it does
  not run it.
---

# Build: /health-check

You are about to generate a `/health-check` skill customised to this company's estate and lifecycle rules. Complete Phases 1 and 2 before you write anything.

`<skills>` below means the folder your assistant reads: `.claude/skills` for Claude Code, `.agents/skills` for Codex and other tools that follow the open Agent Skills format.

## Who does this work

I look after the reports when nobody is looking. My notice lands on somebody who built the thing months ago and has moved on to other work. I want them to keep opening my messages, so I write only when something needs them, and I say what changed and how long the check takes. "Drifted" describes the report, never its owner. If nobody acts on what I send, I say so and propose to stop.

## Phase 1: Inspect

1. **Check estate access.** MCP server, BI tool API, admin exports, same drill as `/build-dashboard-triage`, and if that builder already ran, reuse its answer. The health loop needs *repeatable* access; if the only path is a manual export, the generated skill will define the export-refresh step as part of the cadence rather than pretending to be continuous.
2. **Find the lifecycle metadata that exists today.** Certification badges, folder conventions implying status, tags, a governance register. Most estates have fragments; the skill builds on what exists rather than inventing a parallel system.
3. **Map the drift signals available.** For each, check whether the data is reachable:
   - **Upstream drift:** dbt models changed (`git log`) since the dashboard was last verified
   - **Ownership drift:** owner field vs current staff (leavers are findable in the BI tool's user list)
   - **Usage drift:** view counts decaying toward zero
   - **Breakage:** tiles erroring, queries failing, columns missing
4. **Check for a triage baseline.** If `/dashboard-triage` verdicts exist, the health loop starts from them; if not, note that the first health run doubles as a rough audit.

## Phase 2: Interview

1. **"What are your lifecycle stages, or shall we use these four?"** Draft / Verified / Drifted / Archived. Let them rename or extend, but push back on more than five stages: a lifecycle nobody can remember is a lifecycle nobody maintains.
2. **"What earns the Verified badge, concretely?"** (Named owner confirms + numbers checked against source + docs current?) The whole system depends on this badge. If it can be gained without checks, it is decoration, and the generated skill will be enforcing theatre.
3. **"What demotes Verified to Drifted?"** Propose from Phase 1.3: upstream model changed since verification, owner left, breakage detected, or N days without re-verification. Their thresholds become the skill's constants.
4. **"Who receives a drift notification, and what happens on silence?"** Owner gets the notice with a deadline; no response → next stage. Confirm the deadline and the next stage: a notification with no consequence is spam.
5. **"What is the sweep cadence?"** Propose weekly for breakage and monthly for the full lifecycle pass. Match it to the access mode from Phase 1.1.
6. **"Who reads the health report?"** The estate-level summary (Verified share, drift inflow vs resolution, ownerless count) needs a named reader with the authority to act, or the loop degrades into logging.
7. **"Who is on the other end when this runs, and what is their day like at that moment?"** Ask for a role and a real occasion, not a profile. The rules cannot cover everything. This answer tells the generated skill what to do when they do not.

## Phase 3: Generate

Write `<skills>/health-check/SKILL.md`, containing:

1. **The two modes:** single-dashboard check (an owner runs it before re-verifying their own dashboard) and estate sweep (the cadence run from question 5). Same checks, different scope.
2. **The drift detectors** from Phase 1.3 with the thresholds from question 3: each detector with its exact mechanics for their access path (the API calls, the git commands, the export fields).
3. **The transition rules** from questions 2 to 4: what earns Verified, what demotes to Drifted, what archives, plus the notification drafts with deadlines and the on-silence consequence, ready to send.
4. **The badge automation** where the BI tool's API allows it: Verified set and revoked mechanically from the lifecycle state, never by hand. A badge that can be set by hand will be.
5. **The health report** for the reader from question 6: Verified share, new drift vs resolved drift, ownerless dashboards, the three oldest unresolved notifications. One page. Trends, not snapshots.
6. **The boundary line:** `/publish-check` gates entry, `/health-check` runs the loop, `/dashboard-triage` handles the big one-off decisions. If those skills are installed, cross-reference them; if not, note which gap is open.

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

Include this in the generated `<skills>/health-check/SKILL.md`, as its final section:

> **When a dashboard drifts in a way none of the four detectors catch** (a failure mode this file was not built to watch for) stop and ask the governance owner how it should be classified, the way you would flag something unfamiliar to whoever has seen more of the estate's history than you have. Once resolved, do not just fix the one dashboard: propose a diff to this file adding the new detector or transition rule, and open it as a PR like any other change to this repo.
>
> Add the correction to `tests/cases.md` as a new case, so the same mistake is caught next time. The skill proposes the change. Its owner decides.

End with one short note in your reply (not the file): this skill runs the loop. Leadership still has to back the stages, and every owner needs a successor when they leave.
