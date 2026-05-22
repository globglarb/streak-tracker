# Agents.md

## 1. Project overview

### 1.1 Goals

This project is for developing an app. The app should create and manage streaks of tasks defined by the user. 
The user gets a notification at configurable intervals (hourly, daily, weekly, monthly, etc.) and selects the status of the streak from multiple variants.

**Completed work packages:**
- `start_screen` — Welcome screen, streak creation form, basic overview list
- `streak_view` — Expandable streak list with status badges, SVG line chart of check-in history, CheckIn model + API
- `streak_view_vitest_hoisting_bug` — Fixed Vitest mock hoisting issue in OverviewScreen.test.tsx using `vi.hoisted()`
- `streak_view_e2e_tests` — Added API e2e tests (pytest + httpx, 25 tests) and UI e2e tests (Playwright, 12 tests) at project root `/tests/`
- `streak_creation` — Added plus button + modal dialog for creating streaks, replaced single "status" field with configurable options (2-5 text inputs with presets), added interval-specific time/day pickers (minute, hour, day-of-week, day-of-month)
- `edit_streak` — Added edit button on each streak list item, EditStreakDialog modal for editing name/options/interval config (not interval type), PUT /api/streaks/{id} backend endpoint
- `edit_streak_build_error_unused_parameter` — Fixed production build TS6133 error by removing unused `interval` parameter from `parseIntervalConfig` in `EditStreakDialog.tsx`
- `adjust_chart` — Dynamic Y-axis labels from streak options (any 1-5 options), interval-based X-axis formatting (hourly→"14:00", daily→"Jan 5", weekly→"W3", monthly→"Jan"), wider viewBox (600x250), -30° X-axis labels, full-width chart. StreakChart now accepts `options` and `interval` props. Seed data expanded to 4 streaks covering all interval types (25 total check-ins).
- `adjust_chart_colors` — Colored line segments between data points with green→red spectrum based on option position. Same-status segments use solid colors, different-status segments use SVG linear gradients. Added `getOptionColor` palette function. Circles colored by option. Replaced single `<polyline>` with individual `<line>` segments. Added 7 e2e tests and `getOptionColor` unit tests.
- `refactor_item` — Refactored streak item header: removed goal text, centered items (name, status badge, interval, edit button, chevron) with equal spacing. Chart now full-width (edge-to-edge) in expanded items. X-axis labels font size increased to 12.
- `add_tests` — Added 38 new tests across all layers: 19 backend tests (validation, edge cases, schema unit tests), 15 frontend tests (interval config verification, API edge cases, validation edge cases), 4 e2e tests (hourly/weekly/monthly creation via dialog, interval badge verification).
- `e2e_split_and_edge_cases` — Split monolithic e2e test file (1213 lines) into 6 per-page/per-component spec files. Added 7 new edge case / bad input tests (special chars, unicode, duplicates, max options, long name, save without changes). Fixed 3 pre-existing test failures (strict mode violations). Total e2e tests: 64 (previously 57). Total suite: 286 tests all passing.

**Open work packages:**
- Check-in creation mechanism (planned)
- Notification system (future)

**Open bugs:**
- Space-delimited options storage breaks multi-word option labels (Reading streak). Options "done not done" are space-joined into "done not done" then split on space → `["done","not","done"]` instead of `["done","not done"]`. See `docs/work_packages/bugs/adjust_chart_space_delimited_options_misparse.md`

**Known limitations:**
- Check-in creation API endpoint (`POST /api/streaks/{id}/checkins`) does not exist yet — returns 405. This prevents e2e testing of same-consecutive-status solid colored segments and other custom check-in scenarios.

**Current status:** The app can create and edit streaks with check-in history on a chart. Streak creation uses an options-based mechanism with a modal dialog accessible via a plus button. The edit feature adds an edit button (&#9998;) on each streak item opening a pre-populated dialog to modify name, options, and interval configuration (not interval type). Backend has `PUT /api/streaks/{id}` for partial updates. The chart now dynamically reads options and interval from the streak data for Y-axis labels (any 1-5 custom labels) and X-axis formatting (hourly/daily/weekly/monthly). Chart viewBox is 600×250, fills full width edge-to-edge, with -30° rotated labels (fontSize 12). Seed data has 4 streaks across all interval types (25 check-ins). The chart uses colored line segments (no `<polyline>`) with solid colors for same-status transitions, SVG `<linearGradient>` references for different-status transitions, and gray for unknown statuses. The `getOptionColor` function maps option index to a green→yellow→red spectrum. The streak item header was restructured: goal text removed, header items (name, status badge, interval, edit button, chevron) centered as a group with equal spacing. Test coverage was expanded with validation, edge case, and schema tests. The production build (`npm run build`) succeeds with zero TypeScript errors.

### 1.2 Technology

- Backend: Python
- Frontend: React
- Database: SQLite

### 1.3 UI

- **OverviewScreen**: Shows expandable list of streaks. Each collapsed item has a centered header with: streak name, latest status badge (green ✓ yes / red ✗ no / gray No data), interval badge, edit button (&#9998;), and expand chevron (▼) — all centered with equal spacing. Has a plus button (`+`) next to the "Your Streaks" heading that opens a modal creation dialog.
- **StreakChart**: Pure SVG line chart in expanded detail section — dynamically reads `options` and `interval` from streak data. X-axis formatted per interval (hourly→"14:00", daily→"Jan 5", weekly→"W3", monthly→"Jan") with fontSize 12 and -30° rotation. Y-axis shows streak option labels with dashed grid lines at each level. viewBox 600x250, width 100%, edge-to-edge horizontal. Line segments between data points are colored based on option status: same-status segments get the option's color (green→red spectrum), different-status segments use SVG `<linearGradient>` transitions. Circles have white fill with option-colored stroke.
- **CreateStreakDialog**: Modal dialog for creating streaks with name, interval (hourly/daily/weekly/monthly), interval-specific pickers (minute, hour, day-of-week, day-of-month), and configurable options (2-5 text inputs with presets).
- **EditStreakDialog**: Modal dialog for editing a streak. Pre-populated with existing name, options, and interval config. Interval is displayed as read-only text (not editable). Supports all 4 interval-specific pickers. Save calls `PUT /api/streaks/{id}`.
- **StartScreen**: Welcome page with streak creation form (shown only when no streaks exist). Uses the same options mechanism and interval pickers as the dialog.

### 1.4 API

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/health` | Health check |
| `GET` | `/api/streaks/` | List all streaks (trailing slash required, otherwise 307 redirect) |
| `POST` | `/api/streaks/` | Create a new streak (trailing slash required). Payload: `{ name, interval, options: string[], interval_config?: object }` |
| `GET` | `/api/streaks/{id}` | Get a single streak by ID (no trailing slash) |
| `GET` | `/api/streaks/{id}/checkins` | List check-ins for a streak (ordered by created_at asc) |
| `PUT` | `/api/streaks/{id}` | Update a streak (partial). Payload: `{ name?, options?, interval_config? }`. Interval is NOT editable. Returns full updated streak. |

**Note:** The API has inconsistent trailing-slash behavior:
- List (`/api/streaks/`) and create (`POST /api/streaks/`) require trailing slash
- Single streak (`/api/streaks/{id}`) must NOT have trailing slash
- Check-ins (`/api/streaks/{id}/checkins`) works both with and without trailing slash

### 1.5 Database

- **streaks**: `id`, `name`, `interval`, `options` (space-delimited labels e.g. "yes no"), `interval_config` (nullable JSON), `created_at`, `updated_at`
- **check_ins**: `id`, `streak_id` (FK→streaks), `status` (individual check-in status value, e.g. "yes"), `created_at`

### 1.6 Docs

- work packages in /docs/work_packages/specs

### 1.7 Glossary and Definitions

## 2. Build commands

```sh
# Backend
cd backend
python -m venv venv && source venv/bin/activate
pip install -r requirements.txt

# Frontend
cd frontend
npm install
```
## 3. Run commands

### 3.1 Manual (developer)

```sh
# Backend
cd backend
uvicorn app.main:app --reload          # dev server on :8000

# Frontend
cd frontend
npm run dev                           # dev server on :5173
npm run build                         # production build
```

### 3.2 As Agent

When starting services from an agent session, use `setsid` to fully detach processes from the shell so they survive after the bash tool terminates:

```sh
# Backend (start first)
cd /home/christianbaczynski/streak-tracker/backend
source venv/bin/activate
setsid uvicorn app.main:app --reload --host 0.0.0.0 --port 8000 > /tmp/backend.log 2>&1 &

# Frontend
cd /home/christianbaczynski/streak-tracker/frontend
setsid npm run dev > /tmp/frontend.log 2>&1 &
```

Verify both are running:
```sh
curl -s http://localhost:8000/api/health     # expect: {"status":"ok"}
curl -sL http://localhost:8000/api/streaks    # expect: 4 streaks (when seeded)
curl -s http://localhost:5173 | head -1       # expect: <!doctype html>
```

Check logs on failure:
```sh
cat /tmp/backend.log
cat /tmp/frontend.log
```

Stop the services (port-based):
```sh
kill $(lsof -t -i:8000)   # stop backend
kill $(lsof -t -i:5173)   # stop frontend
```

## 4. Code style guidelines

- Python: follow PEP 8, use type hints, prefer FastAPI async routes
- React: functional components with hooks, TypeScript strict mode
- Use named exports for utilities, default exports for pages

## 5. Testing instructions

### 5.1 Test suites overview

| Suite | Location | Command | Description |
|-------|----------|---------|-------------|
| Backend unit tests | `backend/tests/` | `cd backend && source venv/bin/activate && python -m pytest tests/ -v` | Pytest API tests (42 tests: CRUD + validation + schema unit tests) |
| Frontend unit tests | `frontend/tests/` | `cd frontend && npm test` | Vitest unit tests (180 tests across 7 files) |
| UI e2e tests | `tests/e2e/` | `npx playwright test tests/e2e/ --config=tests/e2e/playwright.config.ts` | Playwright browser tests (64 tests across 6 spec files) |

### 5.2 Prerequisites for e2e tests

Before running e2e tests, ensure:
1. Backend server is running on port 8000 (see Section 3)
2. Frontend dev server is running on port 5173 (see Section 3)
3. Database is seeded with test data:
   ```sh
   rm -f /home/christianbaczynski/streak-tracker/backend/streak_tracker.db
   cd /home/christianbaczynski/streak-tracker/backend
   source venv/bin/activate
   python3 seed_data.py
   ```
4. ⚠️ **Important**: If you deleted and recreated the database while the backend was running, the old backend process may hold a stale file handle causing `sqlite3.OperationalError: attempt to write a readonly database`. After reseeding, **restart the backend** to ensure it uses the new database:
   ```sh
   kill $(lsof -t -i:8000)   # stop backend
   # Then start it again (see Section 3.2)
   ```

### 5.3 Running all tests

```sh
# 1. Frontend unit tests
cd /home/christianbaczynski/streak-tracker/frontend
npm test

# 2. UI e2e tests (all 6 spec files)
cd /home/christianbaczynski/streak-tracker
npx playwright test tests/e2e/ --config=tests/e2e/playwright.config.ts

# 3. Backend unit tests
cd /home/christianbaczynski/streak-tracker/backend
source venv/bin/activate && python -m pytest tests/ -v
```

### 5.4 TypeScript & Build verification

```sh
cd /home/christianbaczynski/streak-tracker/frontend
npx tsc --noEmit       # TypeScript type check
npm run build          # Production build
```

### 5.5 Test data

The seed script (`backend/seed_data.py`) deletes all existing data then creates 4 streaks:

| Streak | Interval | Options | Check-ins | Pattern |
|--------|----------|---------|-----------|---------|
| Morning Run | daily | yes, no | 5 | yes/no/yes/no/yes (hourly timestamps) |
| Workout | hourly | good, okay, bad | 8 | good/okay/bad cycling (hourly timestamps) |
| Reading | weekly | done, not done | 6 | done/not done alternating (weekly timestamps) |
| Meditation | monthly | great, ok, poor | 6 | great/ok/poor cycling (~monthly timestamps) |

**Note:** The Reading streak has a known bug where options `"done not done"` are stored space-delimited → parsed as `["done", "not", "done"]` (3 items) instead of `["done", "not done"]` (2 items). This causes "not done" check-in statuses to not match any option label (defaults to y=0 on chart).

- Check-in timestamps are spread across the appropriate interval duration
- Re-running the seed script drops and recreates all data
- Total: 25 check-ins across all streaks

## 6. Security considerations

- Validate all user input on the backend
- Use parameterized queries (SQLAlchemy ORM handles this)
- CORS restricted to frontend origin only
- No secrets in code — use environment variables

## 7. Deployment

## 8. Project Structure

```
streak-tracker/
├── Agents.md                          # Project runbook
├── package.json                       # Root package for Playwright e2e tests
├── tests/
│   ├── playwright.config.ts           # Playwright configuration (workers:1, testMatch: **/*.spec.ts)
│   ├── helpers.ts                     # Shared test utilities (runSql, getStreakId)
│   ├── overview_screen.spec.ts        # Overview Screen e2e tests (11 tests)
│   ├── streak_chart.spec.ts           # StreakChart e2e tests (22 tests)
│   ├── streak_creation.spec.ts        # CreateStreakDialog e2e tests (16 tests)
│   ├── edit_streak.spec.ts            # EditStreakDialog e2e tests (10 tests)
│   ├── loading_error.spec.ts          # Loading & Error state e2e tests (3 tests)
│   └── zzz_start_screen.spec.ts       # StartScreen e2e tests (2 tests, runs last)
├── backend/
│   ├── requirements.txt
│   ├── seed_data.py                   # Seeds 4 streaks with 25 check-ins across all intervals
│   ├── tests/
│   │   ├── conftest.py                # Pytest fixtures (in-memory SQLite, TestClient)
│   │   └── test_routes_streaks.py     # API tests (42 tests: CRUD + validation + schema)
│   ├── app/
│   │   ├── database.py                # SQLAlchemy engine & session
│   │   ├── main.py                    # FastAPI entry point, CORS, lifespan
│   │   ├── models.py                  # Streak + CheckIn ORM models
│   │   ├── schemas.py                 # Pydantic: StreakCreate, StreakUpdate, StreakResponse, CheckInResponse
│   │   └── routes/
│   │       └── streaks.py             # CRUD: GET/POST/PUT /api/streaks/, GET /checkins
├── frontend/
│   ├── package.json
│   ├── vite.config.ts
│   ├── tsconfig.json / tsconfig.app.json / tsconfig.node.json
│   ├── index.html
│   ├── src/
│   │   ├── main.tsx                   # React entry point
│   │   ├── App.tsx                    # Root: loading → StartScreen | OverviewScreen
│   │   ├── App.css                    # All component styles
│   │   ├── api.ts                     # API client (getStreaks, createStreak, updateStreak, getCheckIns)
│   │   ├── components/
│   │   │   ├── CreateStreakDialog.tsx # Modal: create streak (name, interval, options, config)
│   │   │   └── EditStreakDialog.tsx   # Modal: edit streak (name, options, config; interval read-only)
│   │   └── pages/
│   │       ├── StartScreen.tsx        # Welcome page (shown when no streaks exist)
│   │       ├── OverviewScreen.tsx     # Streak list with expand/collapse, edit buttons, + button
│   │       └── StreakChart.tsx        # SVG line chart of check-in history
│   └── tests/
│       ├── setup.ts                   # Vitest setup (jest-dom matchers)
│       ├── api.test.ts                # API client tests (10 tests)
│       ├── App.test.tsx               # App integration tests (7 tests)
│       ├── CreateStreakDialog.test.tsx # Create dialog tests (31 tests)
│       ├── EditStreakDialog.test.tsx  # Edit dialog tests (26 tests)
│       ├── OverviewScreen.test.tsx    # Overview screen tests (15 tests)
│       ├── StartScreen.test.tsx       # Start screen tests (21 tests)
│       └── StreakChart.test.tsx       # Chart tests (39 tests)
└── docs/
    ├── work_packages/
    │   ├── bugs/
    │   │   ├── adjust_chart_space_delimited_options_misparse.md
    │   │   ├── edit_streak_build_error_unused_parameter.md
    │   │   └── streak_view_vitest_hoisting_bug.md
    │   └── specs/
    │       ├── start_screen.md
    │       ├── streak_view.md
    │       ├── streak_creation.md
    │       ├── edit_streak.md
    │       ├── adjust_chart.md
    │       ├── adjust_chart_colors.md
    │       ├── notification_input.md
    │       ├── refactor_styles.md
    │       ├── refactor_item.md
    │       └── add_tests.md
    └── logs/
        ├── implementation/            # Task instructions for software_engineer
        │   ├── adjust_chart_streakchart.md
        │   ├── adjust_chart_overview_css.md
        │   ├── adjust_chart_seed_data.md
        │   ├── adjust_chart_tests.md
        │   ├── adjust_chart_colors_streakchart.md
        │   ├── adjust_chart_colors_tests.md
        │   ├── adjust_chart_colors_e2e_tests.md
        │   ├── refactor_item_header.md
        │   ├── refactor_item_styles.md
        │   ├── refactor_item_tests_frontend.md
        │   ├── refactor_item_tests_e2e.md
        │   ├── add_tests_backend.md
        │   ├── add_tests_frontend.md
        │   └── add_tests_e2e.md
        └── testing/                   # Test context documents
            ├── adjust_chart.md
            ├── adjust_chart_colors.md
            ├── refactor_item.md
            └── add_tests.md
```