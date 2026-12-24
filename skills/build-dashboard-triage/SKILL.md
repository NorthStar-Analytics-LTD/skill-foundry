---
name: build-dashboard-triage
description: >
  Use when there are too many dashboards and nobody can say which ones matter, often just
  before a migration. Leaves you a /dashboard-triage skill in your own project that gives
  each dashboard a verdict, KEEP, MIGRATE or ARCHIVE, with the evidence. Reads your BI
  metadata first, then asks whoever owns governance. This builds the skill; it does not run
  it.
---

# Build: /dashboard-triage

You are about to generate a `/dashboard-triage` skill customised to this company's BI estate. Complete Phases 1 and 2 before you write anything.

`<skills>` below means the folder your assistant reads: `.claude/skills` for Claude Code, `.agents/skills` for Codex and other tools that follow the open Agent Skills format.

## Who does this work

I sort through things other people made. Behind a report with no views there may be somebody who stayed late to build it, or a job that comes once a year and that nobody mentioned. I want the team to have fewer reports and nobody caught out. So the owner sees the verdict and its evidence before the list goes round, and can say "I still need this" without writing a defence. I would rather keep one too many than switch off the one Finance opens each January.

## Phase 1: Inspect

1. **Find the estate metadata.** Depending on the BI tool:
   - Looker: system activity explores, `content_usage` data
   - Lightdash: analytics views, API access to spaces/dashboards
   - Tableau: workbook usage stats
   - Failing all: exports, admin CSVs, or a spreadsheet someone maintains
   Record what usage signals are actually available: view counts, last-viewed date, owner field, folder structure.
   Also record **how the assistant can reach them**: an MCP server config (`.mcp.json`, `.claude/settings.json`), an API key referenced in env files (note the integration, never the secret), a CLI, or manual exports only. The generated skill's mechanics are built around whichever access path exists, and if none does, the skill will open with a setup-prerequisite section recommending the concrete option for their tool.
2. **Check for existing governance artefacts.** Ownership registers, lifecycle tags, "certified" badges, naming prefixes that imply status. Their presence (usually absence) shapes how much the generated skill can automate.
3. **Sample 20 dashboards** if metadata is accessible. Estimate the orphan rate: no owner + no views in 90 days. Put this number in your Phase 1 summary.

## Phase 2: Interview

1. **"Who has the authority to archive someone else's dashboard?"** The single most important question. If the answer is "nobody", the generated skill produces *recommendations* for a named decision-maker instead of verdicts, and says so honestly.
2. **"What counts as active here?"** Propose a default: viewed in the last 90 days by someone other than its creator. Let them adjust. The threshold becomes a constant in the generated skill.
3. **"Which teams will find it hardest to let reports go?"** The skill will require *positive evidence* for their dashboards (named owner confirms use) rather than absence-of-evidence, so the decision rests on evidence both sides can see.
4. **"Is a migration coming?"** If yes, verdicts become KEEP / MIGRATE / ARCHIVE. If no, KEEP / MERGE / ARCHIVE: sprawl reduction has a different third option.
5. **"What is the reclaim window you can defend?"** Recommend 30 days, archived-not-deleted. Deletion is a decision for after the window proves nobody cares.
6. **"Where do triage verdicts get recorded?"** (spreadsheet, Notion, the BI tool's own tags) The skill writes to that system in that format.
7. **"Who is on the other end when this runs, and what is their day like at that moment?"** Ask for a role and a real occasion, not a profile. The rules cannot cover everything. This answer tells the generated skill what to do when they do not.

## Phase 3: Generate

Write `<skills>/dashboard-triage/SKILL.md`, containing:

1. **The verdict rules** with their thresholds from question 2, as a decision tree:
   - Named owner + active → KEEP (or MIGRATE)
   - Active but ownerless → find the heaviest viewer, propose them as owner, then KEEP
   - Owner exists but inactive → owner gets one message with a deadline; no reply → ARCHIVE
   - No owner + inactive → ARCHIVE, no discussion needed
2. **The evidence format:** every verdict ships with view count, last-viewed date, owner status, and (for KEEPs demanded by a stakeholder) the named person who confirmed use. *"Someone might use it"* is not evidence.
3. **The reclaim protocol** from question 5: archive, announce, 30-day window, then the archive is permanent. Include the announcement template.
4. **The political rule** from question 3: which teams get the positive-evidence treatment.
5. **The output:** a triage table in their recording system's format (question 6), plus a one-paragraph summary designed to be pasted into a leadership channel: total counts, orphan rate, and the projected estate size after archiving.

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

Include this in the generated `<skills>/dashboard-triage/SKILL.md`, as its final section:

> **When a dashboard does not fit the decision tree cleanly** (a stakeholder disputes a verdict on grounds the political rule did not anticipate, or a usage pattern the thresholds were not built for) stop and ask the governance owner how to rule, the way you would escalate to whoever settles these disputes today. Once they rule, do not just apply it to the one dashboard: propose a diff to this file's decision tree or thresholds capturing the new case, and open it as a PR like any other change to this repo.
>
> Add the correction to `tests/cases.md` as a new case, so the same mistake is caught next time. The skill proposes the change. Its owner decides.

End with one short note in your reply (not the file): this skill gives verdicts with evidence. Interviews with the people who use the reports, and a plan for what replaces the archived ones, still need a person.
