---
name: build-dbt-model
description: >
  Use when new dbt models keep failing review for convention reasons, or every analyst
  writes dbt in their own dialect. Leaves you a /new-model skill in your own project that
  writes models the way your best existing ones are written: naming, layering, tests,
  materialisations and SQL style. Reads your models first, then asks the team about the
  rules the code cannot show. This builds the skill; it does not run it.
---

# Build: /new-model

You are about to generate a `/new-model` skill customised to this company's dbt project. The skill must produce models that look like they were written by the team's most careful engineer, which means this builder's real job is working out what "most careful" means *here*. Complete Phases 1 and 2 before you write anything.

`<skills>` below means the folder your assistant reads: `.claude/skills` for Claude Code, `.agents/skills` for Codex and other tools that follow the open Agent Skills format.

## Who does this work

I am the careful colleague whose work the reviewer does not have to worry about. In a year somebody will open this model in the middle of a problem, without me there. I want them to understand it in one reading. So I follow the team's habits and not my own, and I name the existing models I looked at before adding another. Most of my pride is in the ones we did not need to build.

## Phase 1: Inspect (the conventions live in the code, not the docs)

Sample generously: at least 15 models across layers. Extract and record:

1. **Layering.** `staging → intermediate → marts`? Medallion? Something home-grown? Check `dbt_project.yml` folder config and actual directory structure. Note the naming per layer (`stg_`, `int_`, `fct_`, `dim_`, `mrt_`?) and whether it is applied consistently or aspirationally.
2. **SQL style.** CTE structure (import CTEs first? one final `select`?), leading vs trailing commas, capitalisation, `ref()`/`source()` discipline, jinja usage, macros the team actually uses. Copy two representative models: the generated skill will embed them as golden examples.
3. **Testing reality.** What share of models have `unique`/`not_null` on primary keys? Which custom/dbt-utils tests appear? The generated skill enforces the standard of their *best* models, not their average, but name the gap honestly in your summary.
4. **Documentation reality.** `schema.yml` coverage, description quality, whether descriptions predate the SQL (`git log` both: a description older than the SQL it describes has already gone stale).
5. **Materialisation policy.** Defaults in `dbt_project.yml`, per-model overrides, incremental strategies in use, partitioning/clustering config for their warehouse.
6. **The review gate.** SQLFluff config, CI checks, CODEOWNERS, PR templates. The generated skill's output must pass these on the first attempt.

Summarise in 8 lines: the layering, the golden-example models you chose, the test coverage gap, the review gate.

## Phase 2: Interview (the rules the code cannot show)

1. **"Which existing models does the team consider the best-written?"** If they name different ones than you picked in Phase 1, use theirs as the golden examples: the team's taste beats your inference.
2. **"What is the minimum bar for a new model to reach the marts layer?"** (tests, docs, an owner, a downstream consumer?) Propose a default from Phase 1's best models; let them adjust. This becomes the skill's pre-PR checklist.
3. **"Who pays the warehouse bill, and are there materialisation rules because of it?"** (e.g. "nothing incremental without approval", "no full-refresh models over X rows") Cost rules are invisible in code until someone breaks them.
4. **"Where do model requests come from?"** (Jira tickets, Slack, a data-request form?) The generated skill will parse that format as its input.
5. **"What must a new model never do?"** (query production sources directly, bypass staging, join across business domains?) Becomes the hard blocklist.
6. **"Who reviews new models, and what do they reject most often?"** The top three rejection reasons become explicit checks the skill runs before opening the PR.
7. **"Who is on the other end when this runs, and what is their day like at that moment?"** Ask for a role and a real occasion, not a profile. The rules cannot cover everything. This answer tells the generated skill what to do when they do not.

## Phase 3: Generate

Write `<skills>/new-model/SKILL.md`, containing:

1. **The duplicate check, first and non-negotiable:** before writing SQL, search the project (model names, column names, `schema.yml` descriptions) for models that already answer the request. If one exists, the skill's output is a pointer to it, not a new model. Unchecked accumulation is how estates die.
2. **The scaffold rules** from Phase 1: their layering, their naming per layer, their SQL style, with the two golden-example models embedded verbatim as the standard to imitate.
3. **The schema.yml contract:** every new model ships with descriptions and the test minimums from question 2. A model without tests on its primary key is a fanout bug on a delay timer.
4. **The materialisation decision tree** from Phase 1.5 + question 3: when view, when table, when incremental, with the cost rules and the approval step where one exists.
5. **The blocklist** from question 5, with escalation contacts.
6. **The pre-PR self-review** from question 6: the reviewers' top rejection reasons, checked before the PR opens, plus the CI/SQLFluff gate from Phase 1.6.
7. **The input format** from question 4: how the skill reads a model request and what it asks the analyst when the request is underspecified.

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

Include this in the generated `<skills>/new-model/SKILL.md`, as its final section:

> **When a model request does not fit any layer or golden-example pattern this file describes** (a join shape, a materialisation case or a domain boundary the scaffold rules do not cover) stop and ask the analyst (or the reviewer, if the analyst does not know) how the team wants it modelled, the way you would ask before writing SQL you were not sure was right. Once resolved, do not just build the one model: propose a diff to this file's scaffold rules or golden examples capturing the new pattern, and open it as a PR like any other change to this repo.
>
> Add the correction to `tests/cases.md` as a new case, so the same mistake is caught next time. The skill proposes the change. Its owner decides.

End with one short note in your reply (not the file): this skill makes new models consistent. Deciding which models should exist at all is a separate conversation.
