# NorthStar Skill Foundry

**Don't just use AI. Turn it into an asset.**

Your team corrects AI every day. The price was wrong, the tone was wrong, that supplier is a special case. Then the chat closes and the correction is gone. Next week somebody types it again.

These are free skills that help a team keep what it learns: as plain text files, in your own project, with an owner and a few test cases. You can read every line before you use it. They work with Claude Code, Codex and other assistants that support the open Agent Skills format.

## Start here, whatever your team does

You do not need to write code to use these five. The first three ask questions and need no access to your systems. The last two read only the records and files you give them.

Start with `keep-the-correction` the next time somebody fixes an AI answer. After a few weeks, `find-what-repeats` shows what you missed. Every few months, `check-what-we-keep` shows what still helps and what to remove.

| Skill | Use it when | What you get | Tested |
|---|---|---|---|
| [`keep-the-correction`](skills/keep-the-correction/SKILL.md) | Somebody has just fixed an AI answer | A rule with a reason, an exception, an owner and three test cases. Or a clear "this is not worth a rule" | [7 cases](skills/keep-the-correction/tests/cases.md) |
| [`plan-ai-workflow`](skills/plan-ai-workflow/SKILL.md) | You want to try AI on one recurring task | A one-page plan: the owner, what AI prepares, who checks it, test cases and a way back | [5 cases](skills/plan-ai-workflow/tests/cases.md) |
| [`read-closed-requests`](skills/read-closed-requests/SKILL.md) | You are about to hire, buy a tool or build more | A count of how your last requests really ended | [3 cases](skills/read-closed-requests/tests/cases.md) |
| [`find-what-repeats`](skills/find-what-repeats/SKILL.md) | You have a few weeks of AI chats and the same corrections keep coming back | At most three proposals, each with dates, quotes and the smallest fix that could work | [5 cases](skills/find-what-repeats/tests/cases.md) |
| [`check-what-we-keep`](skills/check-what-we-keep/SKILL.md) | You have rules and skills and nobody knows which ones still help | Each one tested with and without, a proposal to keep, fix or remove it, and one page for colleagues | [7 cases](skills/check-what-we-keep/tests/cases.md) |

Some of the case files also show what the assistant did without the skill. Sometimes it did just as well, and the file says so.

### Each skill knows who it is for

Rules cover the cases somebody thought of. For the rest, every skill opens with a short section called `Who does this work`: whom it looks after, who else its answer lands on and when it says "you do not need this". It shapes the answer and is never said aloud. We test it like any other rule, and the [changelog](CHANGELOG.md) says where it made no difference.

### Try it in two minutes

Install the plugin (below), then paste this. The details are invented.

```text
/keep-the-correction The AI wanted to pause the ad for our starter kit because
the first sale loses money. I kept it, because most people who buy the starter
kit buy the full size within two months. This comes up every week. It does not
apply when the full size is out of stock. The marketing lead owns this.
```

You should get a short draft rule, three cases to test it and a question: do you approve? Nothing becomes a rule until a person says yes.

There is also a longer [fictional example](examples/evening-workshops.md) for `plan-ai-workflow`.

## For data and BI teams

[`northstar`](skills/northstar/SKILL.md) works through an analytics problem from first look to handover: a reporting estate nobody trusts, a migration, a team buried in requests. It has [6 test cases](skills/northstar/tests/cases.md).

```text
/northstar our reporting estate is a mess and nobody trusts the numbers
```

The twelve builders write a skill for your own stack. A generic skill does not know your naming, your review rules or who may merge to the finance models. A builder reads your repository, asks what the code cannot tell it, and writes the skill from your answers.

| Builder | The skill it writes for you |
|---|---|
| [`build-fix-chart`](skills/build-fix-chart/SKILL.md) | Find why a chart broke, down to the dbt model, and prepare the fix |
| [`build-migrate-chart`](skills/build-migrate-chart/SKILL.md) | Move reports from one BI tool to another, following your conventions |
| [`build-dashboard-triage`](skills/build-dashboard-triage/SKILL.md) | Keep, migrate or archive, with the evidence for each decision |
| [`build-dashboard-health`](skills/build-dashboard-health/SKILL.md) | Notice when a dashboard drifts and tell its owner |
| [`build-publish-check`](skills/build-publish-check/SKILL.md) | Check a dashboard before it is shared |
| [`build-dbt-model`](skills/build-dbt-model/SKILL.md) | Add a dbt model in your style, after checking it does not already exist |
| [`build-settle-the-number`](skills/build-settle-the-number/SKILL.md) | Trace two numbers to the line where they part |
| [`build-data-brief`](skills/build-data-brief/SKILL.md) | Turn a vague request into the decision behind it |
| [`build-support-triage`](skills/build-support-triage/SKILL.md) | Sort and route the questions in your support channel |
| [`build-knowledge-base`](skills/build-knowledge-base/SKILL.md) | Write documentation and notice when it goes stale |
| [`build-board-pack`](skills/build-board-pack/SKILL.md) | Assemble the leadership pack from agreed definitions only |
| [`build-training-programme`](skills/build-training-programme/SKILL.md) | Plan training around your real backlog |

**The builders are drafts.** Three were tried on invented interviews and none on a real stack, because their output depends on yours. Each one now writes test cases with the skill it creates. Run those before anyone relies on it.

### What a builder does

1. **Inspect.** Reads the repository first and never asks what the code already answers.
2. **Interview.** Asks a short set of questions, one at a time.
3. **Generate.** Writes the skill into your project, for your normal review.
4. **Test.** Writes the expected answers first, then runs the cases.
5. **Learn.** A correction becomes a new test case and a proposed change. The owner decides.

## Four words for the state of a skill

- **Draft:** written, not yet approved.
- **Verified:** passed its cases and its owner said yes.
- **Drifted:** the AI model, the facts or the owner changed. Run the cases again before relying on it.
- **Archived:** no longer used, kept with the reason.

A skill that was right in spring can be wrong in autumn without a single line changing. That is why the test cases travel with it.

## Install

**Claude Code plugin**

```text
/plugin marketplace add NorthStar-Analytics-LTD/skill-foundry
/plugin install skill-foundry@northstar-analytics
```

**By hand.** Copy the skill folder you want from [`skills/`](skills) into `.claude/skills/` (Claude Code) or `.agents/skills/` (Codex and others) in your project. In Codex, start a skill with `$` instead of `/`. You can also [download all of them as a zip](https://northstaranalytics.co.uk/skills/skill-foundry.zip).

Read a skill before you install it, ours included. If your team relies on one, keep a copy in your own repository so it only changes when you decide. Changes are listed in the [changelog](CHANGELOG.md).

## What these skills do not do

- They contain no scripts and send nothing to NorthStar. Your AI provider's own terms still apply to what you paste.
- They do not publish, spend or delete on their own. They are written to ask first, and you should still limit what your assistant can reach.
- They do not promise a saving. Measure it yourself, including the time spent checking.

## Tell me where it goes wrong

Open an [issue](https://github.com/NorthStar-Analytics-LTD/skill-foundry/issues) with invented details, what you expected and what you got. The useful ones become test cases.

If you would like help doing this with your team, see [AI Workflow & Adoption](https://northstaranalytics.co.uk/ai-enablement). MIT licence.
