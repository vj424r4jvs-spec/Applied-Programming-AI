# Audit — 01 Momentum Dash replica

The publication audit prompt from the course guidelines was run with Claude (Anthropic) as the coding assistant: **round 1** before fixing anything, **round 2** after the fixes. Each round inspected the project files, Git status, tracked files and Git history read-only, without running the code. The full reports are in the separate audit evidence PDF.

## What was checked

- Secrets, credentials and personal or sensitive data, in the files and in the Git history
- Files that should not be published (local configuration, caches, dependency folders, generated files)
- `.gitignore` rules, checked with `git check-ignore`
- Dependencies, setup instructions and configuration examples
- README completeness: purpose, data collection, persistence, user interaction, setup, learning, limitations

## Findings and decisions

| # | Finding (round 1) | Type | Action needed? | What I did |
|---|---|---|---|---|
| 1 | The Learning section was still a placeholder | Confirmed | Yes. It's a required README section. | Wrote it myself, with two challenges (commits `ea438f8`, `d2c693a`) |
| 2 | Personal data in the Git history: a personal email address, my full name and my computer's name in the author fields of older commits | Confirmed | Yes. The repository is public. | Rewrote the history so all commits use my GitHub "noreply" address, and set Git on my computer to use it for future commits. Turned on "Keep my email addresses private" on GitHub. |
| 3 | The settings field used my real first name as its placeholder | Recommendation | Yes. Small, but unnecessary personal data. | Changed it to a neutral example (`df0ffce`) |
| 4 | Chrome's own footer bar on extension new-tab pages wasn't documented | Recommendation | Yes. Users might think it's a bug. | Documented in Setup and Limitations (`df0ffce`) |
| 5 | The location fallback ("Lisbon (default)") and what location data is sent weren't explained | Recommendation | Yes. Privacy and usability. | Added a privacy note and a troubleshooting tip (`df0ffce`) |
| 6 | Quote attributions and photo licences couldn't be verified one by one | Could not verify | No. Not a publication risk. | Photo author and licence are read from Wikimedia Commons and shown on the page |

No secrets were found. None of the APIs used needs a key.

## Result of round 2

All round-1 findings are resolved. No new issues were found. All seven README sections are present, the screenshot link works, and only source files, data files, icons and the screenshot are tracked.

## Remaining limitations

- The commits from before the history rewrite are no longer part of the repository, but GitHub still serves them to anyone who knows their exact commit ID. Only GitHub Support can delete them completely. The risk is low, because nothing links to them.
- The audit didn't run the code. I tested the extension manually in Chrome (see the screenshot).
- The assistant that ran the audit also helped write the code, so the audit isn't fully independent.
