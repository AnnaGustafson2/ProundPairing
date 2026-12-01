# Pround Pairing

**A full-stack team management tool for the Maryland Debate Society: build practice rounds with drag-and-drop, track attendance, and explore participation through interactive data visualizations.**
 
Used to manage a roster of **80 members**, Pround Pairing replaces manual round-building and attendance tracking and saves **around an hour of work per practice**.

![Java](https://img.shields.io/badge/Java-17+-ED8B00?logo=openjdk&logoColor=white)
![Javalin](https://img.shields.io/badge/Javalin-5.6.3-4B8BBE)
![SQLite](https://img.shields.io/badge/SQLite-3-003B57?logo=sqlite&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla-F7DF1E?logo=javascript&logoColor=black)
![D3.js](https://img.shields.io/badge/D3.js-Data_Viz-F9A03C?logo=d3dotjs&logoColor=white)
![Maven](https://img.shields.io/badge/Build-Maven-C71A36?logo=apachemaven&logoColor=white)

![Main practice screen](./ProundPairingMainScreen.png)

---

## Table of Contents

- [Impact](#impact)
- [Features](#features)
- [Screenshots](#screenshots)
- [Tech Stack](#tech-stack)
- [Getting Started](#getting-started)
- [Architecture](#architecture)
- [API Reference](#api-reference)
- [Technical Highlights](#technical-highlights)
- [Limitations and Roadmap](#limitations-and-roadmap)
- [Design Process](#design-process)

---

## Impact
 
- **Scale:** supports a roster of 83 members, with search, import, and charts built to stay fast at that size.
- **Time saved:** cuts roughly an hour of setup and record-keeping from every practice by combining roster search, sign-up form import, drag-and-drop round building, and one-click saving.
- **Better data:** because practices and tournaments are saved in a database, the team can see attendance and pairing patterns over time instead of starting from scratch each week.

---

## Features

**Practice management**
- Search the roster as you type and add members as color-coded chips (debater, judge, or no preference).
- Drag and drop people into rounds: two debaters per side plus a judge box. Chips change color to match the slot they land in.
- Save a practice with its date, label, and full round layout, then reload or update it later from a dropdown.
- Import a sign-up form directly from a published Google Sheet, with fuzzy name matching to catch typos.

**Tournament tracking**
- Record tournament attendance, designate judges, and build two-person teams with the same drag-and-drop interface.
- Create new tournaments or edit saved ones.

**Statistics dashboard**
- Practice and tournament attendance bar charts, recolorable by years on team or attendance level.
- A dumbbell chart comparing each member's practice rate against their tournament rate.
- A force-directed graph of who has partnered with whom, filterable by season with a time slider.
- Scatter plots of cross-level (novice and varsity) pairings per practice.

---

## Screenshots

| Practice rounds | Tournament entry |
|---|---|
| ![Practice rounds](./ProundPairingMainScreen.png) | ![Tournament entry](./ProundPairingTournamentEntry.png) |

| Attendance comparison | Partnership network |
|---|---|
| ![Dumbbell chart](./ProundPairingDumbellChart.png) | ![Force graph](./ProundPairingForceGraph.png) |

---

## Tech Stack

| Layer | Technology |
|---|---|
| Language | Java 17+ |
| Web framework | Javalin 5.6.3 (on Jetty) |
| Build tool | Maven |
| Database | SQLite via sqlite-jdbc 3.43.2.2 |
| JSON | Jackson 2.15.0 (responses), Gson 2.10.1 (requests) |
| Frontend | Vanilla JavaScript, HTML, CSS (no framework, no build step) |
| Visualization | D3.js |
| External data | Google Sheets CSV export |

---

## Getting Started

### Prerequisites
- JDK 17 or newer
- Maven

### Run locally

From the project root (the folder containing `pom.xml`):

```bash
mvn clean compile
mvn compile exec:java -Dexec.mainClass="com.pround.pairing.App"
```

Then open **http://localhost:7070**. To confirm the server and database are connected, visit http://localhost:7070/api/health, which should return `{"status":"ok",...}`.

> **Notes**
> - `roster.db` must be in the project root, since the JDBC URL is the relative path `jdbc:sqlite:roster.db`.
> - Java changes need a server restart. Changes to files in `web/` only need a browser refresh.

---

## Architecture

```
pround-pairing-app/
├── pom.xml
├── roster.db                       # SQLite database
├── schema.sql                      # Source of truth for the schema
├── src/main/java/com/pround/pairing/
│   ├── App.java                    # Server setup, routes, request/response classes
│   └── Database.java               # SQLite connection helper (foreign keys enabled)
└── web/
    ├── index.html                  # Practice page
    ├── tournament_attendance.html  # Tournament page
    ├── statistics.html             # Statistics dashboard (tabbed)
    ├── *.js                        # One script per page
    ├── style.css
    └── data/                       # Static JSON fallbacks for the dashboard
```

A Javalin server exposes a small REST API over SQLite and serves the static frontend from the `web/` directory. Each page has its own vanilla JS script that talks to the API with `fetch`.

### Data model

```sql
members(id, name, start_year, experience_level CHECK IN ('Varsity','Novice','Dino'), years_on_team)
sessions(id, session_date, label)
attendance(session_id, member_id)   -- composite primary key
```

Tournament data is stored in `tournaments`, `tournament_descriptions`, `tournament_attendance`, and `tournament_partners`. See `schema.sql` for full definitions.

---

## API Reference

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/health` | Server and database health check |
| `GET` | `/api/members` | Full roster with experience level and years on team |
| `GET` | `/api/members/search?q=` | Prefix search on names (max 5 results) |
| `GET` | `/api/attendance` | List saved practices |
| `GET` | `/api/attendance/{id}` | One practice with attendees and round layout |
| `POST` | `/api/attendance` | Create or update a practice and its rounds |
| `GET` | `/api/tournaments` | List tournaments |
| `GET` | `/api/tournaments/{id}` | One tournament with attendees, judges, and teams |
| `POST` | `/api/tournaments` | Create or update a tournament |
| `GET` | `/api/statistics/attendance` | Practice attendance statistics |
| `GET` | `/api/statistics/tournament-attendance` | Tournament attendance statistics |
| `GET` | `/api/statistics/pairings` | Pairing network data (nodes, links, judging, attendance) |

<details>
<summary><strong>POST /api/attendance</strong></summary>

```json
{
  "id": 12,
  "date": "2026-09-04",
  "label": "Optional label",
  "rounds": [
    { "side1": ["Name 1", "Name 2"], "judges": ["Name 3"], "side2": ["Name 4", "Name 5"] }
  ]
}
```

`id` is optional and is supplied when updating an existing practice. Every name is matched exactly against the roster. If any name is not found, the transaction rolls back, nothing is written, and the server responds with `400` and a `notFound` list. Otherwise it returns the saved `sessionId`.
</details>

<details>
<summary><strong>POST /api/tournaments</strong></summary>

```json
{
  "id": 1,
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

`id` is optional. The tournament, description, attendees, and pairings are written in a single transaction, and the response includes the `tournamentId`.
</details>

---

## Technical Highlights

- **Transactional saves.** Attendance and tournament writes are all-or-nothing. Unknown names roll back the whole transaction and are reported back to the user.
- **Fuzzy roster matching.** The Google Sheet import uses Levenshtein distance to match typed names to the roster. Exact matches go through automatically, near matches ask for confirmation, and misses are listed at the end.
- **Race-safe live search.** Roster search is debounced, and each request carries an ID so a slow, stale response can never overwrite a newer one.
- **Event-delegated drag and drop.** Drop handling is attached to the round container, so rounds created at runtime work without extra wiring. Slot rules (one chip per debater slot, many in the judge box, displaced chips return to the pool) live in one place.
- **D3 visualizations.** The dashboard includes a force-directed graph with draggable nodes, season filtering, and size and thickness encodings, a dumbbell chart, and a jittered scatter plot, all sharing a single tooltip component.
- **Resilient data loading.** Charts fetch from the API and fall back to static JSON in `web/data/`, so the dashboard still renders with sample data when the API is unavailable.
- **No build step.** The frontend is plain HTML, CSS, and JavaScript, so any change shows up on a browser refresh.

---

## Limitations and Roadmap

This project is designed for local use by a single team, and a few things are deliberately simple:

- [ ] **Member IDs instead of names.** Chips and API payloads currently identify people by name. Moving to IDs would remove the risk of name collisions and typo failures.
- [ ] **Authentication.** The app has no login and is meant to run locally on port 7070.
- [ ] **Configurable import.** The Google Sheet ID and column positions are hardcoded in the practice script and should move to configuration.
- [ ] **Date handling.** The "current year" used for years-on-team calculations is hardcoded and should be derived from the current date.
- [ ] **Per-date upsert.** Two separate new practices on the same day currently create two sessions.
- [ ] **Stricter fuzzy matching.** The match threshold (`max(2, length / 2)`) is intentionally loose and could be tightened to reduce false matches on long names.

### Development notes
- SQLite JDBC does not implement `getGeneratedKeys()`, so inserts use `SELECT last_insert_rowid()`.
- Jackson only serializes public fields, so any class passed to `ctx.json(...)` needs public fields.
- Page scripts must null-guard element lookups, since an unguarded `getElementById(...)` on a page that lacks the element stops the rest of the script from running.
- Static files are served from the filesystem (`Location.EXTERNAL`, directory `web`) relative to where the server is launched.

---

## Design Process

The interface was wireframed in Figma before implementation.

<<<<<<< HEAD
![Wireframe](./ProundPairing_Wireframe.png)
=======
## Images
![Main Attendance Screen](./ProundPairingMainScreen.png)
![Tournament Entry Screen](./ProundPairingTournamentEntry.png)
![Attendance Graph](./ProundPairingDumbellChart.png)
![Partnership Graph](./ProundPairingForceGraph.png)
>>>>>>> main

---

## Author

**Anna Gustafson** · [LinkedIn](https://linkedin.com/in/anna-gustafson-93127a303) · [GitHub](https://github.com/AnnaGustafson2)