# Changelog

## 3.0.0, 21 December 2026

**Added**

- `keep-the-correction`: turn a correction into a rule with a reason, an exception, an owner and test cases.
- `read-closed-requests`: count how finished requests really ended. Written with the article [Before you build it, check how the last request ended](https://northstaranalytics.co.uk/writing/check-how-the-last-request-ended).
- Test cases for the three general skills and for `northstar`, with the date, model and result of the last run.

**Changed**

- `northstar` is about a third of its earlier length and no longer writes in one person's chat style.
- Every builder now has a test step. The skill it writes carries an owner, a status and the date of its last test.
- The skills no longer assume one assistant. They name the folder for Claude Code and for Codex.

**Removed**

- The `curl | sh` installer. Use the plugin or copy the folder, so you can read a skill before it runs.
