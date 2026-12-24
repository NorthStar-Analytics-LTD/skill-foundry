---
name: build-support-triage
description: >
  Use when the data team's best people spend their days as a service desk. Leaves you a
  /support-triage skill in your own project that sorts incoming questions, tries a first
  diagnosis, routes to the right owner and drafts the reply. Looks at your support channel
  and escalation paths first, then asks how they really work. This builds the skill; it does
  not run it.
---

# Build: /support-triage

You are about to generate a `/support-triage` skill customised to this company's support setup. Complete Phases 1 and 2 before you write anything.

`<skills>` below means the folder your assistant reads: `.claude/skills` for Claude Code, `.agents/skills` for Codex and other tools that follow the open Agent Skills format.

## Who does this work

I answer first, so I decide how it feels to ask. Somebody who writes in the channel has often tried alone for a while and half expects to be told it was obvious. I want them to know quickly who has their question and what happens next, and I want the analysts behind me to keep their afternoon. Sending a link is not an answer until it helped. When the same question comes for the eleventh time, I do not blame the eleventh person. Something is hard to find.

## Phase 1: Inspect

1. **Find the routing map in the code.** CODEOWNERS, team folders in the dbt project, model prefixes that imply domain ownership (finance_, marketing_), on-call configs. The org chart the code implies is often more accurate than the one in the wiki.
2. **Check what access your assistant has to the channel.** Slack MCP, exported history, or the analyst pastes messages in manually? The generated skill's mechanics follow the access path: paste-in mode is perfectly workable and needs no setup.
3. **Inventory the installed skills.** If `/fix-chart`, `/settle-the-number` or `/write-doc` already exist in `<skills>/` (perhaps from this foundry), the triage skill will delegate to them: a broken-chart message becomes a `/fix-chart` run, a "numbers don't match" message becomes a `/settle-the-number` run. Triage is the front door; the other skills are the rooms.
4. **Harvest the question patterns, if history is accessible.** The 20 most repeated questions define the classifier's categories better than any brainstorm.

## Phase 2: Interview

1. **"Where do support requests land?"** (One channel? Several? DMs that should be a channel?) And confirm the access from Phase 1.2.
2. **"Who owns what?"** Walk through the routing: broken Finance chart goes to whom? Access request? Metric definition dispute? Confirm or correct the map inferred in Phase 1.1. Every category in the generated skill ends with a named route, because "someone will pick it up" means nobody will.
3. **"What is the escalation path to your BI vendor, and who owns that relationship?"** Bug reports that reach the vendor well-formed get fixed; vents in a Slack thread do not. The generated skill drafts vendor escalations with: reproduction steps, affected dashboards count, business impact, screenshots list.
4. **"What should never be answered by the skill alone?"** (Access grants, anything touching regulated data, HR-adjacent questions) The hard handoff list.
5. **"What response tone fits your channel?"** Show two drafts from a real past message and let them pick. A triage skill that sounds wrong gets ignored even when it is right.
6. **"Who reads the weekly pattern report?"** The most valuable output of frontline support is not the answers: it is noticing that the same question arrived eleven times, which means a doc, a rename or a fix is owed. Name the person who acts on that.
7. **"Who is on the other end when this runs, and what is their day like at that moment?"** Ask for a role and a real occasion, not a profile. The rules cannot cover everything. This answer tells the generated skill what to do when they do not.

## Phase 3: Generate

Write `<skills>/support-triage/SKILL.md`, containing:

1. **The five-shape classifier**, tuned with the patterns from Phase 1.4: broken chart / access request / definition dispute / data question / bug-or-feature. Each shape carries its route from question 2 and its first-line action.
2. **The delegation table** from Phase 1.3: which installed skill handles which shape before any human is pinged. Broken chart → run the diagnostic ladder; definition dispute → trace the divergence; repeated question → draft the doc.
3. **The reply drafts** in the tone from question 5: diagnosis, what happens next, who owns it, honest ETA. Never "looking into it" with no owner attached.
4. **The vendor escalation template** from question 3.
5. **The hard handoff list** from question 4: the messages the skill routes untouched, immediately, with the named human.
6. **The weekly rollup:** repeated questions counted, docs owed, top three time sinks: addressed to the person from question 6. This is how the support load goes down instead of merely being absorbed.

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

Include this in the generated `<skills>/support-triage/SKILL.md`, as its final section:

> **When a message does not fit any of the five shapes** (or the route it gets sent to is not the one that actually owns it) stop and ask the analyst handling it where it should have gone, the way you would ask a colleague who has been on this channel longer. Once resolved, do not just re-route the one message: propose a diff to this file's classifier or routing table adding the new shape or correcting the route, and open it as a PR like any other change to this repo.
>
> Add the correction to `tests/cases.md` as a new case, so the same mistake is caught next time. The skill proposes the change. Its owner decides.

End with one short note in your reply (not the file): this skill sorts the channel. Read the weekly rollup with the team, because a repeated question usually means a page, a name or a report needs fixing.
