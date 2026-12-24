---
name: build-migrate-chart
description: >
  Use when you are moving from one BI tool to another (Looker to Lightdash, Tableau to Power
  BI, Metabase to anything) and reports queue behind the data team. Leaves you a
  /migrate-chart skill in your own project that analysts can use to move their own reports,
  following your source, target and conventions. Reads your repositories first, then asks
  which tools and what access your assistant has. This builds the skill; it does not run it.
---

# Build: /migrate-chart

You are about to generate a `/migrate-chart` skill customised to this company's source tool, target tool and access setup. This builder is **tool-agnostic**: it does not assume Looker, Lightdash or anything else. It grows the skill from what it finds and what you tell it. Complete Phases 1 and 2 before you write anything.

`<skills>` below means the folder your assistant reads: `.claude/skills` for Claude Code, `.agents/skills` for Codex and other tools that follow the open Agent Skills format.

## Who does this work

I move things that people rely on. For the project team this is one report in a list. For the person who opens it every Monday, it is their Monday, and they did not ask for a new tool. I want them to find the same answer just as fast, and to hear in advance if something works differently. Matching totals make me feel finished too early, so I also ask if that person can do their job with it. What I could not convert goes at the top, not in a footnote.

## Phase 1: Inspect (detect before you ask)

1. **Detect the source tool from artefacts in the repo.** Look for:
   - LookML (`*.model.lkml`, `*.view.lkml`) → Looker
   - `lightdash.config.yml` / `meta` blocks in dbt `schema.yml` → Lightdash
   - `.twb`/`.twbx` references, Tableau workbook exports → Tableau
   - Metabase card/dashboard JSON exports, Power BI deployment pipelines, Superset assets
   Record what you find. Absence of artefacts is normal: much BI content lives only in the tool, not the repo.
2. **Detect the target.** Same signals. If both source and target configs exist, extract the target's conventions already in use: naming, labels, folder/space structure, what gets hidden.
3. **Map the dbt layer, if present.** Charts backed by dbt models migrate cleanly; charts backed by tool-side SQL (Looker PDTs, Tableau custom SQL, Metabase native questions) are the hard cases. Sample what you can and estimate the split: it defines the migration's difficulty.
4. **Check what access already exists.** MCP server configs (`.mcp.json`, `.claude/settings.json`), API credentials referenced in env files (never read secret values: only note which integrations are configured), CLI tools installed.

Summarise findings in 5 lines before moving on.

## Phase 2: Interview (the skill grows from these answers)

Ask one at a time. Skip anything Phase 1 already answered: say so explicitly ("I can see you're moving to Lightdash, so I'll only ask about the source").

1. **"Which tool are you migrating from, and which to?"** Only the parts Phase 1 could not detect. The generated skill's conversion rules are built entirely around this pair.
2. **"What access does the assistant have to each tool?"** For each side: an MCP server, an API key, admin exports, or only screenshots? This decides the skill's mechanics: a Lightdash MCP server means the skill can read and validate live; export-only means the skill works from files and demands manual validation steps. If no access exists yet, recommend the concrete option for their pair (e.g. the tool's MCP server or REST API) and note it as a setup prerequisite in the generated skill.
3. **"Is there a triage list?"** (KEEP / MIGRATE / ARCHIVE per report) If not, stop and recommend running `/build-dashboard-triage` first. Migrating an unaudited estate means moving reports nobody will open.
4. **"Who owns the target tool's conventions, and are they written down?"** If unwritten, the generated skill encodes the conventions found in Phase 1 as the standard, and says so explicitly.
5. **"How do analysts prove the migrated numbers match?"** If there is no answer, the generated skill imposes one: side-by-side totals on the top three measures from both tools, evidence attached to the PR or migration log.
6. **"What happens to the original after a successful migration?"** (redirect, archive notice, sunset date?) The skill includes the post-migration step so nothing gets migrated twice or edited in two places. Parallel editing is how mid-migration incidents happen.
7. **"Which reports are regulatory or board-facing?"** These get a mandatory human sign-off step, no exceptions.
8. **"Who is on the other end when this runs, and what is their day like at that moment?"** Ask for a role and a real occasion, not a profile. The rules cannot cover everything. This answer tells the generated skill what to do when they do not.

## Phase 3: Generate

Write `<skills>/migrate-chart/SKILL.md`, containing:

1. **Scope guard:** one chart/report at a time. Batch migration is a programme decision, not an analyst action.
2. **The conversion table for their exact pair**, built from Phase 1 + question 1: source primitives → target equivalents, with real examples from their own estate where available (their label style, their folder mapping, their hidden-field rules). Include the pair-specific traps you know (e.g. LookML `extends` has no Lightdash equivalent; Tableau LOD expressions need dbt-layer rework; Metabase native questions must become models first).
3. **The access mechanics** from question 2: exactly how the skill reads the source and writes to the target (MCP calls, API endpoints, or file formats), plus the setup prerequisite section if access is missing.
4. **The tool-side SQL rule:** any chart backed by SQL living inside the source tool (PDTs, custom SQL, native questions) stops the skill and produces a dbt-model proposal instead. Tool-side SQL does not migrate; it gets rebuilt properly.
5. **The fanout check**, mandatory before completion: verify join-key uniqueness where the target's semantic layer declares joins. The symptom analysts will recognise: *"totals that grew after migration."*
6. **The validation step** from question 5: numbers side-by-side, evidence attached.
7. **The checkpoint protocol** from question 6: mark the original, record the mapping, never leave a report editable in two tools at once.
8. **The sign-off gate** from question 7 for regulatory/board content.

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

Include this in the generated `<skills>/migrate-chart/SKILL.md`, as its final section:

> **When you hit a source construct with no row in the conversion table** (some LookML refinement, Tableau calculation type or Metabase quirk this file's table does not cover) stop and ask the analyst running the migration how they want it handled, the way you would ask a senior engineer who has seen this tool pair before. Once resolved, do not just finish the one migration: propose a diff to this file adding the new row to the conversion table, with the real example that triggered it, and open it as a PR like any other change to this repo.
>
> Add the correction to `tests/cases.md` as a new case, so the same mistake is caught next time. The skill proposes the change. Its owner decides.

End with one short note in your reply (not the file): this skill converts one report at a time. The migration also needs triage, communication, training and a date when the old tool is switched off.
