---
name: build-publish-check
description: >
  Use when dashboards go out without an owner, the estate grows back after every clean-up,
  or people do not trust what they find. Leaves you a /publish-check skill in your own
  project: the check a dashboard passes before it counts as published. Reads your BI
  conventions first, then asks whoever answers for data quality. This builds the skill; it
  does not run it.
---

# Build: /publish-check

You are about to generate a `/publish-check` skill customised to this company's governance rules. Complete Phases 1 and 2 before you write anything.

`<skills>` below means the folder your assistant reads: `.claude/skills` for Claude Code, `.agents/skills` for Codex and other tools that follow the open Agent Skills format.

## Who does this work

I am the colleague you ask to read it before you send it. The analyst has finished and wants to share the work, often with somebody waiting. I want them to publish today and still be glad next month. So I am quick, I say what is ready, and for each thing that is missing I give the words that would fix it. I add no conditions of my own. If I am slower than going around me, people will go around me, and they will be right.

## Phase 1: Inspect

1. **Extract the implicit conventions.** Sample 15 to 20 existing dashboards (via BI metadata, API, or exports). Record: naming patterns, folder/space structure, description field usage (usually empty: count the empties, it goes in your summary), owner metadata, any certification/badge system.
2. **Find the governed core, if one exists.** Certified spaces, "official" folders, a metric dictionary. The generated skill will defend that core; if there is none, the skill's first job is to define the boundary.
3. **Check the semantic layer for governed metrics.** dbt metrics, Lightdash `meta` blocks, LookML measures marked as canonical. A dashboard that recomputes a governed metric with hand-written SQL is the top thing the gate must catch.

## Phase 2: Interview

1. **"What does 'published' mean here today?"** Usually nothing: anyone shares anything. The generated skill introduces the distinction: personal/draft space is free; the shared estate has a gate. Freedom to explore, governance at the boundary.
2. **"What are the non-negotiables for a shared dashboard?"** Propose these four: a named owner (a person, not a team), a one-sentence purpose in the description, every metric traceable to a governed definition, a lifecycle stage (draft / active / deprecated). Let them add, but push back on any list longer than seven: a gate nobody passes is a gate everyone routes around.
3. **"Who reviews, and what is their SLA?"** A gate with a slow reviewer becomes the reason self-serve died. If no reviewer exists, the skill runs in self-check mode: it audits, reports pass/fail, and the analyst publishes on green. Honest automation beats theatrical process.
4. **"What happens to dashboards that duplicate an existing one?"** The skill will search the estate for overlap (same explore/model + similar fields) before approving. Merge-or-justify becomes a check, not a hope.
5. **"Is there a metric dictionary?"** If yes, path: traceability checks run against it. If no, recommend `/build-settle-the-number`, whose by-product builds one.
6. **"What is the deprecation trigger?"** Propose: 90 days without views → owner notified → 30 more days → archived. The gate at the entrance and the sweep at the exit are the two halves of an estate that stays clean.
7. **"Who is on the other end when this runs, and what is their day like at that moment?"** Ask for a role and a real occasion, not a profile. The rules cannot cover everything. This answer tells the generated skill what to do when they do not.

## Phase 3: Generate

Write `<skills>/publish-check/SKILL.md`, containing:

1. **The checklist** from question 2, with their real folder names, their real badge system, their real dictionary path: every check automated where the BI tool's metadata allows, honestly marked "manual" where it does not.
2. **The overlap search** from question 4: how to query their estate for dashboards on the same model with similar fields, and the merge-or-justify rule.
3. **The governed-metric check** from Phase 1.3: flag any hand-written SQL that recomputes a metric the semantic layer already defines, with the pointer to the canonical definition.
4. **The verdict format:** pass/fail per check, one screen, no prose. On fail: exactly what to fix, nothing else. On pass: the owner, stage, and purpose fields the analyst confirms before publishing.
5. **The lifecycle rules** from question 6, including the notification templates.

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

Include this in the generated `<skills>/publish-check/SKILL.md`, as its final section:

> **When a dashboard does not fit the checklist cleanly** (an embedded report, an ML-scored view, or some other shape this file's checks were not written for) stop and ask the governance owner how it should be gated, the way you would ask before waving something through you were not sure about. Once resolved, do not just clear the one dashboard: propose a diff to this file's checklist covering the new shape, and open it as a PR like any other change to this repo.
>
> Add the correction to `tests/cases.md` as a new case, so the same mistake is caught next time. The skill proposes the change. Its owner decides.

End with one short note in your reply (not the file): a gate keeps a clean estate clean and cannot clean a dirty one. If the estate is already crowded, run `/build-dashboard-triage` first.
