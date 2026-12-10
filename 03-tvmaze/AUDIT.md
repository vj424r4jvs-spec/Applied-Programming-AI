# Audit — 03 TVmaze API

The publication audit prompt from the course guidelines was run with Claude (Anthropic) as the coding assistant: **round 1** before fixing anything, **round 2** after the fixes. Each round inspected the project files, Git status, tracked files and Git history read-only, without running the code. The full reports are in the separate audit evidence PDF.

## What was checked

- Secrets, credentials and personal or sensitive data, in the files and in the Git history
- Files that should not be published (generated files such as CSV exports, local settings)
- `.gitignore` rules, checked with `git check-ignore`
- Dependencies, setup instructions and configuration
- How data from the API is displayed (safety of inserting outside text into the page)
- README completeness: purpose, data collection, persistence, user interaction, setup, learning, limitations

## Findings and decisions

| # | Finding (round 1) | Type | Action needed? | What I did |
|---|---|---|---|---|
| 1 | The Learning section was still a placeholder | Confirmed | Yes. It's a required README section. | Wrote it myself, with two challenges (`1f279b4`) |
| 2 | Personal data in the Git history (email address, full name, computer name in commit metadata) | Confirmed | Yes. The repository is public. | Rewrote the history to my GitHub "noreply" address (see 01 AUDIT.md) |
| 3 | The screenshots show show posters that belong to their rights holders | Recommendation | Yes. Give credit. | The README now credits TVmaze and the rights holders (`b80eef0`) |
| 4 | Rate limit and recent searches in the browser | Checked | No | Both are already handled and documented: an HTTP 429 message, and only search words are stored |
| 5 | Whether the TVmaze data licence also covers the poster images | Could not verify | No. They're only used in documentation screenshots. | Noted as a limitation |

No secrets were found. The TVmaze API needs no key. Text from the API is inserted as plain text, not as HTML, so it can't run as code on the page.

## Result of round 2

All round-1 findings are resolved. No new issues were found. All seven README sections are present, and both screenshot links work.

## Remaining limitations

- Old commits from before the history rewrite can still be opened on GitHub by their exact ID until GitHub removes them (only possible via GitHub Support). The risk is low, because nothing links to them.
- The audit didn't run the code. I tested the page myself with "The Big Bang Theory" (279 episodes, see the screenshots).
- The assistant that ran the audit also helped write the code, so the audit isn't fully independent.
