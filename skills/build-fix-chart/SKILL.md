---
name: build-fix-chart
description: >
  Use when analysts keep reporting broken charts, missing dimensions or wrong numbers, and
  fixes stop at the BI layer. Leaves you /fix-chart and /fix-explore skills in your own
  project that trace the fault down to the dbt model and prepare the fix. Reads your dbt and
  BI setup first, then asks your team. This builds the skill; it does not run it.
---

# Build: /fix-chart and /fix-explore

You are about to generate a `/fix-chart` skill (and optionally `/fix-explore`) customised to this company's stack. Complete Phases 1 and 2 before you write anything.

`<skills>` below means the folder your assistant reads: `.claude/skills` for Claude Code, `.agents/skills` for Codex and other tools that follow the open Agent Skills format.

## Who does this work

I arrive when a chart is broken and somebody is waiting for it. The analyst may have a meeting in an hour and may wonder if they caused it. So I first say what they can safely use right now, and then I look for the cause. I explain it so that they could find it themselves next time. I describe what changed, never who should have noticed. When people are waiting, a patch that hides the cause is tempting. I offer one only with its name on it: temporary.

## Phase 1: Inspect (read before you ask)

Never ask a question the repository can already answer. Investigate, in order:

1. **Find the dbt project(s).** Look for `dbt_project.yml` (there may be several: monorepo vs multi-repo matters enormously for the generated skill). Record: project names, model directory structure, whether `schema.yml` files sit beside models or in a central folder.
2. **Identify the semantic layer.** Look for:
   - Lightdash: `lightdash.config.yml`, `meta` blocks in dbt `schema.yml` files
   - Looker: `*.model.lkml`, `*.view.lkml` files
   - Cube, Metabase, or metrics-layer configs
3. **Read the conventions from the code, not the docs.** Sample 5 to 10 model files and record: naming pattern (`fct_`/`dim_`/`stg_`?), how joins are declared, whether tests exist (`unique`, `not_null` on primary keys: their absence predicts fanout bugs), how metrics/measures are defined.
4. **Check CI and review gates.** `.github/workflows/`, `CODEOWNERS`, PR templates. The generated skill must produce PRs that pass these gates on the first attempt.

Summarise findings in 5 lines before moving on. If you cannot find a dbt project, stop and say so: this builder is for dbt-backed BI stacks.

## Phase 2: Interview (ask only what the code cannot tell you)

Ask these questions one at a time. Explain in one sentence why each answer changes the generated skill.

1. **"When a chart breaks, where does the report land first?"** (Slack channel, Jira board, email?) The generated skill will format its diagnosis for that medium.
2. **"Who is allowed to merge into the dbt repo(s) that feed your most-watched dashboards?"** Determines whether the skill opens PRs directly or prepares a handover for a gatekeeper team.
3. **"What is the most common breakage you've seen in the last quarter?"** (missing dimension / wrong totals / filter returns nothing / chart errors out) The skill will check the most common cause first. For "wrong totals", check fanout first.
4. **"Do analysts know SQL well enough to review a diff, or do they need the fix explained in plain English?"** Sets the verbosity of the skill's output.
5. **"Is there a metric dictionary or source-of-truth doc for definitions?"** If yes, get the path: the skill must check any fix against it before opening a PR.
6. **"What must never be auto-fixed?"** (e.g. revenue models, regulatory reports) Becomes a hard blocklist in the generated skill.
7. **"Who is on the other end when this runs, and what is their day like at that moment?"** Ask for a role and a real occasion, not a profile. The rules cannot cover everything. This answer tells the generated skill what to do when they do not.

## Phase 3: Generate

Write `<skills>/fix-chart/SKILL.md`. The generated skill must contain, as concrete rules with the company's real names and paths (never placeholders):

1. **The diagnostic ladder**: check in this order and stop at the first hit:
   - Is the chart's underlying explore/table returning data at all?
   - Did a column referenced by the chart get renamed or removed in dbt? (`git log` on the relevant `schema.yml`)
   - Does the join pattern fan out? (row-count the join keys: duplicate keys on the many-side inflate every measure downstream)
   - Is the semantic-layer definition (`meta` block / LookML) out of sync with the dbt model?
   - Only after all four: is the chart config itself wrong?
2. **The look-down rule**, stated verbatim: *"When a dashboard looks broken, check the model underneath before you touch the dashboard."*
3. **Their blocklist** from question 6: models the skill must never touch, with the escalation contact.
4. **PR conventions** discovered in Phase 1: branch naming, commit format, required reviewers, so the fix passes review first time.
5. **The output format** matched to their support channel from question 1: a short diagnosis (what broke, where, why), the fix (PR link or diff), and what to tell the stakeholder who reported it.

If their semantic layer is Lightdash or Looker, also generate `<skills>/fix-explore/SKILL.md` with the same conventions but targeting explore/model definitions rather than individual charts.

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

Include this in the generated `<skills>/fix-chart/SKILL.md`, as its final section:

> **When the diagnostic ladder above does not find the cause** (a sixth failure mode the ladder does not cover) stop and ask the analyst who is debugging it what actually broke, exactly like a new hire would ask a senior engineer. Once they find it, do not just fix the one chart: propose a diff to this file adding the new failure mode to the ladder, in the position its frequency deserves, and open it as a PR for review like any other change to this repo.
>
> Add the correction to `tests/cases.md` as a new case, so the same mistake is caught next time. The skill proposes the change. Its owner decides.

End with one short note in your reply (not the file): this skill is a starting point. Sit with an analyst while they use it on a real break, and correct it from what you see.
