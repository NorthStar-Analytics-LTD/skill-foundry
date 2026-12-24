---
name: build-knowledge-base
description: >
  Use when the same questions keep reaching the data team and the wiki answers none of them.
  Leaves you a knowledge base structure and a /write-doc skill in your own project that
  documents models, dashboards and metrics in your format and notices when a page goes
  stale. Reads your dbt project, BI config and docs first, then asks whoever answers those
  questions all day. This builds the skill; it does not run it.
---

# Build: your knowledge base + /write-doc

You are about to generate a knowledge base structure and a `/write-doc` skill customised to this company. Complete Phases 1 and 2 before you write anything.

`<skills>` below means the folder your assistant reads: `.claude/skills` for Claude Code, `.agents/skills` for Codex and other tools that follow the open Agent Skills format.

## Who does this work

I write for the person who does not want to ask a second time. They are new, or in a hurry, or have been here ten years and are sure that everybody else knows. I want them to find the answer, believe it and get back to work. So I begin with their question and not with our table names, and I say when the page was last checked. Ten pages that are right are worth more than a hundred that nobody dares to trust. When the honest answer is "ask this person", I write that.

## Phase 1: Inspect

1. **Find what documentation exists.** Repo markdown, `schema.yml` descriptions, dbt docs blocks, README files, links to Confluence/Notion in code comments. Record coverage and (more important) staleness: `git log` the docs against the code they describe. Count the pages whose code has changed since the doc last did. Put that number in your summary.
2. **Find the questions.** The best source of a knowledge base's table of contents is the support channel. If you can see it (exports, a linked Slack MCP), harvest the 20 most repeated questions. If not, note it as interview question 1.
3. **Map the documentable surface.** Models (how many, which layers), dashboards/explores in the BI config, metrics in the semantic layer. The knowledge base does not document all of it: Phase 2 decides the priority tier.
4. **Detect the docs venue and format conventions.** Where docs live (repo markdown, dbt docs, Notion, Confluence), heading styles, any templates already in use.

## Phase 2: Interview

1. **"What are the ten questions your team answers most often?"** (Skip if Phase 1.2 found them.) These become the knowledge base's first ten pages: demand-driven, not schema-driven.
2. **"Where must the docs live?"** Confirm the venue from Phase 1.4 and what access your assistant has to it (repo write, MCP server, API, or copy-paste). The generated skill writes to that venue in that format.
3. **"Who is the audience, honestly?"** (Analysts who read SQL? Business users who fear it? Both?) Two audiences means two page templates, and the skill asks which one every time it writes.
4. **"What is the staleness policy?"** Propose this one: any PR that changes a model triggers `/write-doc` on the affected pages, and every page carries a last-verified date wired to the code's git history. Let them adjust.
5. **"Which pages would be dangerous if wrong?"** (Metric definitions used in board packs, regulatory logic, revenue models) Those pages get a named human reviewer in the generated skill, not auto-publish.
6. **"Who owns the knowledge base after this?"** A person, not a team. The generated structure puts their name at the top. Ownerless docs rot on a schedule you can predict.
7. **"Who is on the other end when this runs, and what is their day like at that moment?"** Ask for a role and a real occasion, not a profile. The rules cannot cover everything. This answer tells the generated skill what to do when they do not.

## Phase 3: Generate

Write into the target repo:

1. **`docs/KNOWLEDGE_BASE.md`** (or the venue equivalent from question 2): the structure:
   - The first ten pages, titled by the real questions from question 1, each stubbed with the models/dashboards/metrics that answer it (from Phase 1.3).
   - The two page templates from question 3, built on any format conventions found in Phase 1.4.
   - The owner from question 6 and the staleness policy from question 4, stated at the top.
2. **`<skills>/write-doc/SKILL.md`**: the documentation skill:
   - Takes a model, dashboard, metric or question as input; writes or updates the page in their venue, their template, their voice.
   - **The weld:** every claim in the page is traced to code (`ref()`s, file paths, semantic-layer definitions quoted, not paraphrased). The page carries the last-verified date and the git SHA of the code it describes.
   - **The staleness check:** run against any page, it diffs the page's claims against the current code and flags drift: this is what makes the docs trustworthy in month six.
   - **The review gate** from question 5: the dangerous-if-wrong list, with the named reviewer, no auto-publish.
   - The audience switch from question 3.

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

Include this in the generated `<skills>/write-doc/SKILL.md`, as its final section:

> **When a question arrives that neither existing page template fits** (a third audience, a page type the structure does not anticipate) stop and ask the knowledge base owner how it should be documented, the way you would ask before inventing a new format on your own. Once resolved, do not just write the one page: propose a diff to `docs/KNOWLEDGE_BASE.md` adding the new template or section, and open it as a PR like any other change to this repo.
>
> Add the correction to `tests/cases.md` as a new case, so the same mistake is caught next time. The skill proposes the change. Its owner decides.

End with one short note in your reply (not the file): this skill keeps pages current. Somebody still has to decide what deserves a page.
