# 03 · TVmaze API — TV Series Episode Finder

| Step 1: search by name → choose the show (ID) | Step 2: all episodes of the show |
|---|---|
| ![Search results for "the big bang theory" with the show IDs](screenshots/search.png) | ![All episodes of The Big Bang Theory, grouped by season](screenshots/episodes.png) |

## Purpose

A web page that uses the public [TVmaze API](https://www.tvmaze.com/api) to search for a TV series
by name and list **all of its episodes**, grouped by season. Example from the lecture: search
"The Big Bang Theory" → choose the show → see all 279 episodes.

The page follows the two-step flow from the lecture and makes it visible:

1. **Name → ID:** the API is searched by name and returns matching shows, each with an `id` (shown on each result card).
2. **ID → episodes:** with that `id`, the page requests the show's details and its full episode list.

A panel at the bottom ("API requests made by this page") lists every request the page sends.

## Data collection

All data comes live from the TVmaze REST API (JSON, free, no API key, CORS enabled):

| Step | Request | Returns |
|------|---------|---------|
| 1 | `GET https://api.tvmaze.com/search/shows?q=big bang theory` | list of `{ score, show }`; each `show` has `id`, `name`, `premiered`, `network`, `image`, `rating` |
| 2a | `GET https://api.tvmaze.com/shows/66` | details of the show with ID 66 |
| 2b | `GET https://api.tvmaze.com/shows/66/episodes` | every episode: `season`, `number`, `name`, `airdate`, `runtime`, `rating`, `summary`, `url` |

The requests are made with `fetch()` in `app.js`. Steps 2a and 2b run in parallel (`Promise.all`).
TVmaze allows about 20 requests per 10 seconds; a "too many requests" (HTTP 429) answer is shown as a readable message.

## Data persistence

- **Recent searches:** the last 6 search terms are saved in the browser's `localStorage` (key `tvmaze-recent-searches`) and shown as buttons under the search box, so you can repeat a search with one click. Only the search words are stored, nothing personal.
- **Current show in the URL:** after choosing a show, the address becomes `index.html#show=66`. Reloading or sharing the page opens the same show again.
- **CSV export:** the **Download CSV** button saves the episode list as a file on your computer (`The_Big_Bang_Theory_episodes.csv`).
- Show and episode data is **not** stored permanently. It is always fetched fresh from TVmaze, because episode lists of running shows change and the API is fast and free.

## User interaction

1. Type a series name (e.g. `The Big Bang Theory`) and press **Enter** or **Search**.
2. Click the right show among the results (posters, year, network, **ID**, rating).
3. See the show's details and all episodes in one table per season: code (`S01E01`), title (links to TVmaze), short summary, air date, runtime, rating.
4. Use the **season** drop-down or the **title filter** to narrow the list; **Download CSV** exports all episodes.
5. **← back to results** returns to the search results.

## Setup

Requirements: a modern web browser and an internet connection. No installation, no packages, no API key.

- **Simplest:** open `03-tvmaze/index.html` by double-clicking it.
- **Or with a local server** (e.g. VS Code's *Live Server* extension, or in a terminal):
  ```bash
  cd 03-tvmaze
  python3 -m http.server 8000
  # then open http://localhost:8000
  ```

| File | Role |
|------|------|
| `index.html` | page structure |
| `style.css` | layout and design |
| `app.js` | API requests, rendering, filters, recent searches, CSV export |

## Learning

I learned what an API is: a service on the internet that other programs can ask questions and that answers with data instead of a normal web page. In this project, my page asks the TVmaze API about TV series. Searching only by name is not enough, because several shows can have similar names (searching "the big bang theory" also finds a podcast). That is why each show has its own number, the ID. My page first searches by name to find the right ID, and then uses that ID to get the list of all episodes, which is exactly the "name → ID → episodes" idea from the lecture.

**Challenge 1: my changes did not arrive on GitHub.** I saved and uploaded my work, but it did not appear online. The reason was that I had two copies of the project open in VS Code, and I had saved the changes in the old copy. I learned to check which project I am working in before I save and upload.

**Challenge 2: the screenshot only showed half of the result.** My first screenshot only showed the search results, not the list of episodes, which is the main goal of the task. I took a second screenshot, and now the README shows both steps.

## Limitations and assistance

- **Limitations:** English interface only; very long series (1000+ episodes) are shown on one page without paging; no information about cast or seasons beyond the episode list; there is no offline mode.
- **Data and images:** TVmaze data is licensed under [CC BY-SA](https://www.tvmaze.com/api#licensing); the page credits TVmaze in the footer. Show posters (also visible in the screenshots) are loaded from TVmaze and belong to their respective rights holders; they are not stored in this repository except as part of the screenshots.
- **AI assistance:** I used Claude (Anthropic) as a coding assistant to write the page and draft this README. I tested it myself in the browser with several series and reviewed the code.
- **External code:** none; plain HTML, CSS and JavaScript without libraries.
