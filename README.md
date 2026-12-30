# Family Playoff Bracket Competition for NFL Playoffs (2027 edition)

A browser-based **Family Playoff Bracket Competition** web app built for GitHub Pages with a manila folder aesthetic, backed by Google Sheets and Google Apps Script.

## Why This Exists

Running a family playoff bracket competition with Google Forms, raw Google Sheets, and WhatsApp threads creates a lot of friction:

* **Mobile usability:** Forms and spreadsheets are awkward to navigate on phones when everyone is passing links around in WhatsApp.
* **Manual setup overhead:** Rebuilding forms, wiring columns, and formatting sheets for each round takes repetitive manual labor on the organizer's end.
* **One-place experience:** This app consolidates round tabs, pick entry, standings, and matchup grids into a single lightweight page hosted on GitHub Pages.

## Accessing the Site

Open the live tracker through its **GitHub Pages** URL rather than opening `index.html` from disk so `fetch` calls, cache-busting syncs, and Apps Script submissions run under a proper HTTP(S) origin.

## Architecture & Backend Data (Google Sheets + Apps Script)

* **Data store:** A Google Sheet (`1TLbL5y4YcYKdUl5JNSevOqtqB2cyUgR0ki7ScclUkdQ`) holds player submissions and scoring rows aligned to stable game IDs (such as `wc-1`, `div-1`, `conf-1`, and `sb-1`), including a `WINNER` row.
* **HTML-to-Sheet flow:** `index.html` sends picks from the browser to a deployed Google Apps Script Web App endpoint, which appends or writes the structured picks into the sheet without exposing edit permissions to the public sheet.
* **Read / fallback path (`doGet`):** Apps Script also serves as a CORS-friendly read/fallback layer so the front end can pull sheet data cleanly.
* **Validation & throttling:** Incomplete entries are filtered out before standings and tie-breakers are computed. Sync and submit buttons disable immediately on click to mask network latency, prevent duplicate submissions, and transition smoothly to the confirmation view.

Example `doGet` handler:

~~~javascript
function doGet(e) {
  const ss = SpreadsheetApp.openById('1TLbL5y4YcYKdUl5JNSevOqtqB2cyUgR0ki7ScclUkdQ');
  const sheet = ss.getSheets()[0];
  const rows = sheet.getDataRange().getValues();
  const csv = rows
    .map(row => row.map(cell => `"${String(cell ?? '').replace(/"/g, '""')}"`).join(','))
    .join('\n');

  return ContentService
    .createTextOutput(csv)
    .setMimeType(ContentService.MimeType.CSV);
}
~~~

### Publishing / CSV Sync

1. Open the Google Sheet -> **File -> Share -> Publish to web**.
2. Select the target tab and choose **Comma-separated values (.csv)**.
3. Configure `SHEET_CSV_URL` (or your Apps Script endpoint) in `index.html`.
4. **↻ SYNC** calls `loadSheetPicks(true)` with a cache-busting timestamp and `{ cache: 'no-store' }`, preserving previously synced data if a fetch fails or returns empty.

## Anti-Cheating & Lockout Controls

* **Pre-kickoff hard lock:** Each round locks `PICK_LOCK_HOURS_BEFORE_KICKOFF` hours (default: `3`) before kickoff (`wc-1` can be adjusted in `games` for testing). A background timer re-checks lock state every 60 seconds.
* **Hidden picks until lock:** While a round is unlocked, player picks are not loaded/exposed in **GAMES**, **RANK**, or **GRID**—views show lock/unlock notices instead so family members cannot copy others' picks before kickoff.
* **Post-lock reveal:** Once locked, syncing pulls the latest picks, populates team cards, unlocks **RANK** and **GRID**, and applies `WINNER` scoring updates.

## ESPN API Integration

`index.html` includes a `games` array (`id`, `round`, `away`, `awayRecord`, `awayLogo`, `home`, `homeRecord`, `homeLogo`, `kickoff`, `timeLabel`, `winner`) so layout and timers work out of the box. You can populate live matchup metadata from ESPN's public scoreboard endpoint:

~~~text
[https://site.api.espn.com/apis/site/v2/sports/football/nfl/scoreboard](https://site.api.espn.com/apis/site/v2/sports/football/nfl/scoreboard)
~~~

| App Field | ESPN Scoreboard Path | Notes |
| :--- | :--- | :--- |
| `away` / `home` | `competitions[0].competitors[].team.displayName` (or `abbreviation`) | Match `homeAway === 'away'` / `'home'` |
| `awayRecord` / `homeRecord` | `competitions[0].competitors[].records[0].summary` | e.g., `12-5` |
| `awayLogo` / `homeLogo` | `competitions[0].competitors[].team.logo` | Falls back to built-in shield SVG if missing |
| `kickoff` | `date` | ISO-8601 timestamp used for lock-time math |
| `winner` | `competitions[0].competitors[].winner` (when `status.type.completed === true`) | Optional if winners come strictly from the sheet |

## Design Choices

* **Manila folder & round tabs:** Folder-style tabs (`WC`, `DIV`, `CONF`, `SB`) and tactile outer-shadow buttons with `:active` press states make mobile navigation obvious.
* **Colorblind-friendly pick cards:** Each team option pairs navy selection state (`#1B365D`) with an explicit checkbox/checkmark indicator and ARIA state (`role="checkbox"`, `aria-checked`).
* **Leader callout:** The `#1` ranked player gets distinct leader styling (extra emphasis, badge/ring treatment, larger rank/score hierarchy) in standings.
* **Scoped celebration:** Card-scoped confetti (`.card-confetti-piece`) keeps visual feedback contained.

## Configuration

* **Rounds:** `ROUNDS` array (`wc`, `div`, `conf`, `sb`)
* **Schedule & lock times:** `games` array and `PICK_LOCK_HOURS_BEFORE_KICKOFF`
* **Styling:** Tailwind CDN plus custom CSS in `index.html`
