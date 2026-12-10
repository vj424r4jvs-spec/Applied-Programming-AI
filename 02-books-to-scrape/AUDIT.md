# Audit — 02 Books to Scrape

The publication audit prompt from the course guidelines was run with Claude (Anthropic) as the coding assistant: **round 1** before fixing anything, **round 2** after the fixes. Each round inspected the project files, Git status, tracked files and Git history read-only, without running the code. The full reports are in the separate audit evidence PDF.

## What was checked

- Secrets, credentials and personal or sensitive data, in the files and in the Git history. This included the files from the earlier Supabase version.
- Files that should not be published: the database file, the virtual environment, Python caches, local settings
- `.gitignore` rules, checked with `git check-ignore`
- Dependencies (`requirements.txt`), setup instructions and configuration
- README completeness: purpose, data collection, persistence, user interaction, setup, learning, limitations

## Findings and decisions

| # | Finding (round 1) | Type | Action needed? | What I did |
|---|---|---|---|---|
| 1 | The Learning section was still a placeholder | Confirmed | Yes. It's a required README section. | Wrote it myself, with two challenges (`1f279b4`) |
| 2 | Personal data in the Git history (email address, full name, computer name in commit metadata) | Confirmed | Yes. The repository is public. | Rewrote the history to my GitHub "noreply" address (see 01 AUDIT.md) |
| 3 | An older version of the screenshot in the history showed my personal browser tabs and bookmarks | Possible concern | Yes. It's personal data in a public repository. | Removed that file from the whole history. The current screenshot is cropped to the app (`d0c1c22`). |
| 4 | The start message said "2 pages" even when `--max-books` stopped earlier | Recommendation | Yes. It's confusing for users. | Fixed the message (`58680e6`) |
| 5 | Streamlit sends anonymous usage statistics by default | Recommendation | Yes. It's an unnecessary data transfer. | Added `.streamlit/config.toml` with `gatherUsageStats = false`. It contains no secrets. (`58680e6`) |
| 6 | The tested setup wasn't documented | Recommendation | Yes. It helps reproducibility. | The README now names macOS, Python 3.9 and Streamlit 1.50 (`58680e6`) |
| 7 | The earlier Supabase version had `.env.example` and `.vscode/settings.json` files in the history | Checked | No | Both contained only placeholders (`[YOUR-PASSWORD]`), no real values. The real password was never committed. |

No secrets were found in the files or the history. The current version uses a local SQLite file and needs no password or API key.

## Result of round 2

All round-1 findings are resolved. No new issues were found. `books.db`, `.venv/` and `__pycache__/` are ignored and not tracked, all seven README sections are present, and the screenshot link works.

## Remaining limitations

- Old commits from before the history rewrite can still be opened on GitHub by their exact ID until GitHub removes them (only possible via GitHub Support). The risk is low, because nothing links to them.
- The audit didn't run the code. I ran the scraper and the app myself (100 books, see the screenshot).
- The unused Supabase project from the first version still exists in my Supabase account (paused, no data). It's not part of this repository.
- The assistant that ran the audit also helped write the code, so the audit isn't fully independent.
