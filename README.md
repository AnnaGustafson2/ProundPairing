# Pround Pairing App

## Overview

A web app for the Maryland Debate Society to manage its roster, build practice rounds with drag-and-drop, record practice and tournament attendance, and explore the results in interactive charts. A Java/Javalin server provides a small REST API over a SQLite file and serves a plain HTML/CSS/JS frontend. There is no frontend framework and no build step.

Three pages:

| Page | File | What it does |
|---|---|---|
| Practice (home) | `index.html` | Build practice rounds, save/load practice attendance |
| Tournament attendance | `tournament_attendance.html` | Record who attended a tournament and who partnered with whom |
| Statistics | `statistics.html` | Attendance bar charts, practice vs. tournament comparison, pairing network, cross-level pairing charts |

## Stack

| Layer | Tool / version |
|---|---|
| Language | Java 17+ (compiles to 17, has run on newer JDKs) |
| Web framework | Javalin 5.6.3 (on Jetty) |
| Build | Maven |
| Database | SQLite via sqlite-jdbc 3.43.2.2 |
| JSON | Jackson 2.15.0 for responses, Gson 2.10.1 for parsing requests |
| Frontend | Vanilla JS, HTML, CSS |
| Charts | D3 (statistics page) |
| External data | Google Sheets CSV export |

## Running it

From the project root (`pround-pairing-app/`, the folder containing `pom.xml`):

```bash
mvn clean compile
mvn compile exec:java -Dexec.mainClass="com.pround.pairing.App"
```

Then open http://localhost:7070. A quick sanity check is http://localhost:7070/api/health, which should return `{"status":"ok",...}`.

`roster.db` must sit in the project root, because the JDBC URL is the relative path `jdbc:sqlite:roster.db`.
Java changes need a server restart. Changes to `web/` files only need a browser refresh.

## Project layout

```
pround-pairing-app/
  pom.xml
  roster.db
  schema.sql
  src/main/java/com/pround/pairing/
    App.java         # server setup, all routes, request/response classes
    Database.java    # SQLite connection helper (enables foreign keys)
  web/
    index.html                   # practice / round-building page
    tournament_attendance.html   # tournament attendance + pairings page
    statistics.html              # statistics page (tabbed)
    <practice page script>       # logic for index.html
    <tournament page script>     # logic for tournament_attendance.html
    <statistics page script>     # logic for statistics.html (D3 charts)
    style.css
    data/                        # static JSON fallbacks used by the statistics page
      attendance.json
      tournament-attendance.json
      tournament-pairings.json
      practice-pairings.json
```

## Database

```sql
members(id, name, start_year, experience_level CHECK IN ('Varsity','Novice','Dino'), years_on_team DEFAULT 1)
sessions(id, session_date 'YYYY-MM-DD', label)
attendance(session_id, member_id)  -- composite primary key
```

Tournament data lives in additional tables: tournaments, `tournament_descriptions`, `tournament_attendance`, and `tournament_partners`. Practice role and round layout data is also stored per session so that old practices can be reloaded. See `schema.sql` for the exact columns.

`schema.sql` is the source of truth. Re-running it on an existing database fails because the tables already exist, so use targeted ALTER or rebuild statements instead. SQLite can’t change column defaults or CHECK constraints in place, so that means renaming the table, recreating it, copying the rows over, and dropping the old one.

## API

| Method | Path | Purpose |
|---|---|---|
| `GET` | `/api/health` | Confirms the server and database connection are working. |
| `GET` | `/api/members/search?q=` | Prefix search on member names. Returns a maximum of 5 results as a list of name strings. |
| `GET` | `/api/members` | Returns the full roster, including `id`, `name`, `experience_level`, `start_year`, and `years_on_team`. |
| `GET` | `/api/attendance` | Lists saved practices: `id`, `date`, `label`, `attendeeCount`. Feeds the practice dropdown. |
| `GET` | `/api/attendance/{id}` | Returns one practice: `id`, `date`, `label`, `attendees[]` (`name`, `role`), and `rounds[]` (`side1`, `judges`, `side2`). |
| `POST` | `/api/attendance` | Creates or updates a practice session with its round layout (see below). |
| `GET` | `/api/tournaments` | Lists all tournaments with `id`, `name`, `date`, description, `attendeeCount`, and team pair counts. |
| `GET` | `/api/tournaments/{id}` | Returns a tournament including attendee roster, judges, and paired teams. |
| `POST` | `/api/tournaments` | Saves a tournament, description, attendance, judges, and pairings. |
| `GET` | `/api/statistics/attendance` | Practice attendance statistics calculated from SQLite. |
| `GET` | `/api/statistics/tournament-attendance` | Tournament attendance statistics calculated from SQLite. |
| `GET` | `/api/statistics/pairings` | Tournament pairings network data (nodes, links, judging, attendance) with years on team. |

### `POST /api/attendance`

**Request body:**

```json
{
  "id": 12,                  // optional: present when updating a loaded practice
  "date": "2026-09-04",
  "label": "Optional label", // may be null
  "rounds": [
    {
      "side1":  ["Name 1", "Name 2"],
      "judges": ["Name 3"],
      "side2":  ["Name 4", "Name 5"]
    }
  ]
}
```

**Validation and behavior:**

1. Looks up each submitted name in the `members` table using an exact name match.
2. If any name does not match a member exactly:
   - Rolls back the transaction.
   - Returns **`400 Bad Request`** with a `notFound` list of unmatched names.
   - Writes no data to the database.
3. If all names match:
   - Creates the attendance session (or updates it when `id` is supplied) with its attendance rows and round layout.
   - Returns the saved `sessionId`.

**Note:** Attendance submissions are transactional: either the entire session is recorded successfully, or nothing is written. Only people placed inside a round are saved. The frontend sends `date` and at least one non-empty round, and it drops completely empty rounds before posting.

### `POST /api/tournaments`

**Request body:**

```json
{
  "id": 1,                       // optional, for updating existing
  "name": "Drexel",
  "date": "2026-09-04",
  "description": "Optional note",
  "attendees": ["Jack Beery", "Pranika Singh", "Pranav Sasikumar"],
  "judges": ["Pranav Sasikumar"],
  "pairs": [
    { "partner1": "Jack Beery", "partner2": "Pranika Singh" }
  ]
}
```

- `attendees` is every unique name on the page (pool and team slots). `judges` is the subset whose chip is judge-colored.
- `partner2` may be `null` for a team with one person. If only the second slot was filled, the frontend shifts that person into `partner1`.

Transactionally records the tournament, updates `tournament_descriptions`, inserts attendees into `tournament_attendance`, and records pairings in `tournament_partners`. Returns `tournamentId`, or `notFound` (list of unmatched names) on failure.

**Note:** `GET /api/tournaments/{id}` returns each pair as `{ partner1: { name }, partner2: { name } }`, while `POST` sends plain name strings.

### Statistics endpoints

The two attendance endpoints return one row per member with `id`, `name`, `attended`, `rate`, `experience_level`, `start_year`, `years_on_team`, and the total (`total_sessions` or `total_tournaments`). The pairings endpoint returns `{ nodes, links, judging, attendance }`:

- `nodes`: members with `name`, `status` (Novice/Varsity), `start_year`, `years_on_team`
- `links`: pairings with `source`, `target`, and `tournament` / `date` / `year`
- `judging` and `attendance`: per-event records with `name` and `date` / `year`

## Frontend behavior

### Practice page (`index.html`)

- **Add flow:** typing in the input triggers a debounced (300 ms) search. The top match appears in `#current-name`, and the **Neutral / Judge / No Pref** buttons add that person as a draggable chip. Stale search responses are ignored.
- **Chip colors by role:** neutral (debater), judge, and no-preference (attendee). Hovering an Add button previews its color on the matched name.
- **Duplicate prevention:** `isAlreadyAdded()` checks every chip on the page. The manual buttons alert on a duplicate. The sheet import skips duplicates silently.
- **Rounds:** **Add Round** prepends a new round with two slots per side plus a judge box. Debater slots hold one chip each (dropping onto a filled slot sends the old chip back to the pool). The judge box can hold several chips. Deleting a round returns its chips to the pool.
- **Chip color follows the box:** dropping a chip in the judge box makes it a judge chip. Dropping a judge or no-pref chip in a debater slot makes it neutral.
- **Pool:** chips can be dragged back out of rounds into the participants pool.
- **Practice picker:** the dropdown lists saved practices (`date – label – N attendees`). Choosing one rebuilds its rounds in saved order and puts anyone saved but not in a layout into the pool. Choosing **New Practice** clears everything and resets the date to today.
- **Save Attendance:** requires a date and at least one person in a round, then asks for confirmation. The prompt shows how many people are in rounds and warns that people left in the pool will **not** be saved. Once a practice has been saved or loaded, saving again updates that same session.
- **Sheet import:** “Populate from Form” fetches a published Google Sheet as CSV. Names (column index 1) are fuzzy-matched to the roster with Levenshtein distance. Near-matches trigger a `confirm()`, and unmatched names are summarized in one alert at the end. Column index 3 decides the chip type: `Debate` becomes neutral, `Judge` becomes judge, anything else becomes no-pref.

### Tournament page (`tournament_attendance.html`)

- Pick an existing tournament from the dropdown or create a new one (name, date, optional description are entered in the form; name and date are required).
- Same add flow as the practice page, with **Debater** and **Judge** buttons. Chips live in a participants pool and are dragged into **team cards** (two slots each). **Add Team** creates a card, deleting a team returns its members to the pool, and teams are renumbered automatically.
- A live attendee count shows the number of unique names on the page.
- **Save** asks for confirmation (attendee and team totals) and posts attendees, judges, and pairs. Saving while a tournament is loaded updates it.

### Statistics page (`statistics.html`)

The page is split into tabs (the active tab is kept in the URL hash). All charts share one tooltip.

- **Attendance bar charts:** one for practices and one for tournaments, showing attended vs. total. A dropdown colors bars by years on team, tournaments attended (binned), or practices attended (binned).
- **Practice vs. tournament comparison:** a dumbbell chart of each member’s practice attendance rate vs. tournament attendance rate.
- **Tournament pairing network:** a force-directed graph. Node size is the number of events, line thickness is the number of times two people paired, and nodes can be dragged. Two sliders filter by term (Spring Jan–May, Summer Jun–Aug, Fall Sep–Dec), and a dropdown colors nodes by years on team or experience. Tooltips break each person’s events into debated, judged, and attended.
- **Cross-level pairing charts:** separate Novice and Varsity scatter plots, with practices attended on the y-axis and novice–varsity pairings per practice on the x-axis. Points are jittered randomly so they don’t overlap, so positions shift slightly on each load.

**Data loading:** most charts try the API first and fall back to the static JSON in `web/data/`. The pairing graph does the reverse (static file first, API second), and the cross-level charts read `practice-pairings.json` only. If a chart is empty, check both sources.

## Gotchas

1. SQLite JDBC doesn’t implement `getGeneratedKeys()`. Use `SELECT last_insert_rowid()` after an insert.
2. Jackson only serializes public fields. Any class passed to `ctx.json(...)` needs public fields. Request classes parsed with Gson can be package-private.
3. Every page script must null-guard its element lookups, especially anything shared across pages (the hamburger menu code is copied into all three scripts). An unguarded `getElementById(...).addEventListener(...)` crashes on any page missing that element, and it silently kills all code below it in the file. This caused several bugs, including the broken back button on the stats page. Guard anything new, including `.closest()` calls and the `hoverConfigs` loop.
4. Static files are served from the filesystem (`Location.EXTERNAL`, directory `web`), relative to the directory the server is launched from.
5. The page scripts declare top-level `const`s with the same names (`menuToggle`, `participantsContainer`, and so on). That is fine while each page loads only its own script, but loading two of them on one page will throw redeclaration errors.

## Known limitations and decisions to revisit

- **Names are the identifiers.** Two members with the same name will collide, and typos fail the save. Moving to member IDs (for example `data-id` on chips) is the proper fix.
- **Duplicate sessions:** saving a loaded (or just-saved) practice updates it, but two separate new practices on the same day still create two sessions. There is no upsert by date.
- **Unplaced people are not saved.** Only people inside a round are recorded for a practice. Someone who attended but wasn’t placed has to be put in a round first.
- **Loaded practice colors:** chips inside rounds are recolored by the box they sit in, so the original no-pref vs. neutral distinction is not preserved for placed people.
- **Loaded tournaments:** `populateTournamentData` colors every unpaired attendee as a judge instead of using the saved judge list, so non-judges in the pool appear judge-colored after loading. Judges placed in teams are not affected.
- **Hardcoded year:** years on team falls back to `2026 - start_year + 1`, and the default term is Fall 2026. Update these (or use the current year) each season.
- **Hardcoded sheet parsing:** the sheet ID and GID are in the practice script, the name is read from column index 1, and column 3 decides debater vs. judge. The first row is dropped as a header. The sheet must be shared as “anyone with the link can view.” The CSV parser splits on newlines, so it breaks if a cell contains one.
- **Fuzzy-match threshold** is `max(2, floor(length / 2))`. That is quite loose and can match the wrong person for long names. `length / 4` is stricter. This was changed deliberately at one point, so decide which you want.
- **Statistics page redundancy:** each attendance chart fetches both statistics endpoints to merge counts, and the comparison chart fetches them again. Fine at this scale, but worth caching if the roster grows.
- **No authentication,** and it only runs locally. Anyone who can reach port 7070 can read and write data.

## Images
![Main Attendance Screen](./ProundPairingMainScreen.png)
![Tournament Entry Screen](./ProundPairingTournamentEntry.png)
![Attendance Bar Graphs Entry Screen](./ProundPairingBarCharts.png)
![Attendance Graph](./ProundPairingDumbellChart.png)
![Partnership Graph](./ProundPairingForceGraph.png)

## Initial Wireframe designed using Figma
![Wireframe of website](./ProundPairing_Wireframe.png)