---
name: build-training-programme
description: >
  Skill builder. Inspects your repo to find real, safe practice material, interviews
  whoever owns analyst enablement, then generates a training programme built on your
  actual backlog: session plans, exercises from your own codebase, and a /coach skill
  analysts run to practise between sessions. Use when AI adoption is stuck
  with one or two enthusiasts and everyone else watching.
---

# Build: your analyst training programme + /coach

You are about to generate a training programme customised to this team: session plans built on their actual backlog, plus a `/coach` skill for practice between sessions. Complete Phases 1 and 2 before you write anything.

`<skills>` below means the folder your assistant reads: `.claude/skills` for Claude Code, `.agents/skills` for Codex and other tools that follow the open Agent Skills format.

## Phase 1: Inspect (find the real practice material)

1. **Find the safe sandbox.** Which parts of the repo can a trainee touch without risk? Look for: dev/staging targets in `profiles.yml` or CI config, non-production dbt targets, draft spaces in the BI config. The generated exercises happen there.
2. **Harvest real exercises.** Search for the backlog in code form: `TODO`/`FIXME` comments, models missing tests, `schema.yml` files with empty descriptions, charts referencing renamed columns. Every one is a training exercise with real stakes and a mergeable outcome. List 10 to 15 candidates, easiest first.
3. **Check what skills already exist.** `<skills>/` in their repos, if `/fix-chart` or `/new-model` are already installed (perhaps from this foundry), the curriculum trains analysts on *their* skills, not generic prompting.
4. **Gauge the stack's teachability.** dbt + semantic layer present? Then the first session can end with a small merged fix. No semantic layer? The curriculum starts a step earlier, and the generated programme says so honestly rather than overpromising.

## Phase 2: Interview

1. **"How many analysts, and what is their SQL comfort, honestly?"** (Can review a diff / can write a CTE / copies queries from others) Sets the entry point. Training pitched one level too high produces silent dropouts, not questions.
2. **"How much time can you actually protect?"** (One 90-minute session? Weekly hour for six weeks?) The generated programme fits the protected time, not the ideal time. An unprotected calendar is where curricula go to die.
3. **"Who are your two strongest candidates for internal champions?"** The programme trains them separately and slightly ahead: the ambassador model is how adoption survives after the external trainer leaves. Without named champions, nobody carries the habit after the last session.
4. **"What does success look like in your ticket queue?"** (Fewer chart-fix tickets? Faster PR turnaround? Business teams self-serving?) Becomes the programme's measurable outcome, checked at week four, not vibes.
5. **"What is off-limits during training?"** (Production models, Finance dashboards, customer data?) The sandbox boundary, stated in every session plan.
6. **"Remote, in-person, or mixed, and across which time zones?"** Session plans change shape: remote sessions need shorter blocks and more checkpoints.

## Phase 3: Generate

Write into the target repo:

1. **`training/PROGRAMME.md`**: the curriculum:
   - Session-by-session plans fitted to the protected time from question 2, each ending with something shipped: session one is always *fix a real thing from the Phase 1 exercise list, open the PR, merge it*.
   - The exercise list from Phase 1.2, ordered by difficulty, each with the file path and what "done" looks like.
   - The ambassador track from question 3: what the champions learn early, and the train-the-trainer notes for them.
   - The success check from question 4, scheduled for week four, with the metric named.
2. **`<skills>/coach/SKILL.md`**: the practice skill analysts run between sessions:
   - Serves the next unfinished exercise from the list, calibrated to what the analyst has completed.
   - Enforces the sandbox rules from question 5 and Phase 1.1: it never lets a trainee touch the off-limits list.
   - Reviews the analyst's attempt against the repo's conventions and says what a reviewer would say, before a human reviewer has to.
   - Tracks completion in a simple `training/progress.md` the enablement owner can read.

## Phase 4: Test before anyone relies on it

Write `tests/cases.md` next to the generated skill. Take the cases from the interview and use invented details where the real ones are sensitive:

- two ordinary cases
- one exception a colleague named in Phase 2
- one with a missing fact, where the skill must stop and ask
- one it must refuse or hand to a person

State the expected answer before running each case, then run them and show expected against actual. A case you did not run is recorded as not run.

At the top of the generated skill, record its **owner** (one named role), its **status** and the **date and model of the last test**:

- **Draft** until the cases pass and the owner approves it
- **Verified** after that
- **Drifted** when the model, the data underneath or the owner changes, until the cases are run again
- **Archived** when nobody uses it, with the reason

## Phase 5: Learn from corrections

Include this in the generated `<skills>/coach/SKILL.md`, as its final section:

> **When a trainee gets stuck on an exercise in a way the review-against-conventions step cannot resolve** (the hint runs out and they still need a human) stop and ask the ambassador or trainer how they would explain it, the way a new hire would ask their buddy. Once resolved, do not just get the one trainee unstuck: propose a diff to `training/PROGRAMME.md` adding the explanation, the hint, or a new exercise class that covers this gap, and open it as a PR like any other change to this repo.
>
> Add the correction to `tests/cases.md` as a new case, so the same mistake is caught next time. The skill proposes the change. Its owner decides.

End with one short note in your reply (not the file): this is the structure. Somebody still has to notice when a session stalls and change it.
