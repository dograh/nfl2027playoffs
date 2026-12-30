# Dogra Party NFL Playoffs 2027



A single-file, responsive web app (`index.html`) for running a playoff pick'em pool with zero build tools required. It pairs a warm cream/navy/teal/ochre editorial UI with Google Sheets CSV syncing, automatic lock-time gating, card-scoped winner confetti, and a live submission form.



---



## Table of Contents



1. [Backend Data (Google Sheets CSV)](#backend-data-google-sheets-csv)

2. [ESPN API Integration (Game Info)](#espn-api-integration-game-info)

3. [Syncing & Lock-Gate Behavior](#syncing--lock-gate-behavior)

4. [Live Picks Form](#live-picks-form)

5. [Memory & Persistence Across Devices](#memory--persistence-across-devices)

6. [Configuration Quick Reference](#configuration-quick-reference)



---



## Backend Data (Google Sheets CSV)



All pool picks and final game winners are stored in a **Google Sheet** published to the web as a CSV file and connected via the `SHEET_CSV_URL` constant in `index.html`.



### Expected Sheet Structure



* **Row 1 (Headers):** Column A is the player name label (e.g., `Player`). Each subsequent column header must match a game `id` from the `games` array (case-insensitive), such as `wc-1`, `wc-2`, `div-1`, `conf-1`, or `sb-1`.

* **Player Rows:** One row per participant containing their display name in Column A and their pick for each game (`away`, `home`, or the exact team name).

* **Winner Row:** A special row named `WINNER` (or `WINNERS`) in Column A. Any matching game column populated with `away`, `home`, or the winning team's exact name marks that game as **Final**, highlights the winning team card with a teal checkmark badge, and triggers card-scoped confetti whenever the card scrolls into view or tabs are switched.



```csv

Player,wc-1,wc-2,wc-3,wc-4,wc-5,wc-6

Alex,away,home,away,away,home,home

Sam,home,home,away,home,away,home

WINNER,away,home,,,,

```



### Publishing the Sheet



1. Open the Google Sheet → **File → Share → Publish to web**.

2. Choose the target tab and select **Comma-separated values (.csv)**.

3. Paste the generated URL into `SHEET_CSV_URL` inside `index.html`.



---



## ESPN API Integration (Game Info)



Right now, `index.html` ships with TBD placeholder entries in the `games` array (`id`, `round`, `away`, `awayRecord`, `awayLogo`, `home`, `homeRecord`, `homeLogo`, `kickoff`, `timeLabel`, `winner`) so the layout and lock timers work immediately.



To populate real matchups, records, logos, and kickoff times automatically, you can pull from ESPN's public scoreboard endpoint:



```text

https://site.api.espn.com/apis/site/v2/sports/football/nfl/scoreboard

```



### Mapping ESPN Fields to `games`



| App Field | ESPN Scoreboard Path | Notes |

| :--- | :--- | :--- |

| `away` / `home` | `competitions[0].competitors[].team.displayName` (or `abbreviation`) | Match `homeAway === 'away'` / `'home'` |

| `awayRecord` / `homeRecord` | `competitors[].records[0].summary` | e.g., `12-5` |

| `awayLogo` / `homeLogo` | `competitors[].team.logo` | Falls back to the built-in shield SVG if missing |

| `kickoff` | `date` | ISO-8601 timestamp used for lock-time math |

| `winner` | `competitors[].winner` (when `status.type.completed === true`) | Optional if you prefer pulling winners strictly from the sheet |



> **Note:** Because the app uses the `games` array as its single source of truth, keeping `id` values stable (e.g., `wc-1`, `div-1`) ensures your Google Sheet columns always stay aligned.



---



## Syncing & Lock-Gate Behavior



The **↻ SYNC** button in the header triggers `loadSheetPicks(true)`, which fetches the CSV with a cache-busting timestamp (`?t=Date.now()`) and `{ cache: 'no-store' }`.



### Pre-Lock Gate



To keep everyone's picks secret before kickoff:



* Each round locks **`PICK_LOCK_HOURS_BEFORE_KICKOFF` hours** (default: `3`) before the earliest kickoff in that round.

* While a round is **unlocked**:

  * **GAMES** displays `Picks loaded at: <date/time>` and hides player names under each team card (`Picks hidden until sheet unlocks`).

  * **RANK** and **GRID** display an unlock timestamp notice instead of player data.

  * Clicking **↻ SYNC** will **not** fetch or expose the CSV until the round reaches its lock time.

* Once a round **locks**:

  * **↻ SYNC** pulls the latest CSV, populates player picks beneath each team card, unlocks **RANK** and **GRID**, and applies any `WINNER` row updates.

  * Error handling keeps previously synced data intact on a single empty/failed fetch and surfaces a retryable error banner.



---



## Live Picks Form



The **PICKS** tab provides an interactive submission form scoped to the currently selected playoff round folder tab (`WC`, `DIV`, `CONF`, `SB`).



* **Validation:** Requires a player name and one pick per game in the active round. Missing fields highlight inline in red with an accessible alert message.

* **Lock Enforcement:** At `PICK_LOCK_HOURS_BEFORE_KICKOFF` hours before kickoff, the form automatically hides and displays a `Picks for this round locked at ...` banner. A background interval re-checks the lock state every 60 seconds.

* **Team Selection:** Clicking either team button highlights the selection in navy blue (`#1B365D`).



---



## Memory & Persistence Across Devices



* **Shared Memory (Across All Devices):** Any data published in the **Google Sheet** (`SHEET_CSV_URL`) acts as the shared source of truth across phones, tablets, and desktops. When a round is locked and a user opens the page or clicks **↻ SYNC**, they immediately see the same picks, standings, grid, and game winners.

* **Local Session Memory (Current Browser Only):** When `SHEET_CSV_URL` is blank—or when a player submits picks via `submitPicks()` before those picks are written back to a Google Sheet/Apps Script—entries are stored in the in-memory JavaScript `players` array for the current browser tab. Refreshing the page or opening the app on another device will not retain un-synced local submissions.

* **Making Submissions Cross-Device:** To persist live form submissions across all devices automatically, wire `submitPicks()` to POST to a **Google Apps Script** Web App attached to your Google Sheet. Once written to the sheet, every device receives the updated rows on the next sync after lock time.



---



## Configuration Quick Reference



Inside `index.html`:



```js

const SHEET_CSV_URL = '';                // Published Google Sheet CSV URL

const PICK_LOCK_HOURS_BEFORE_KICKOFF = 3; // Hours before first game to lock & reveal picks

```



* **Rounds:** Configured in the `ROUNDS` array (`wc`, `div`, `conf`, `sb`).

* **Schedule:** Configured in the `games` array.

* **Styling:** Built with Tailwind CDN plus custom CSS for manila folder tabs and card-scoped confetti (`.card-confetti-piece`).
