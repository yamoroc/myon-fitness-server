---
name: myon-fitness
description: Read workout logs, review progress, manage training plans, and schedule sessions on a self-hosted Myon Fitness (米亚健身) server (`myon-fitness-server`) through its OpenAPI REST endpoints. Use when the user asks to inspect workouts, review weekly/monthly strength training, create or adjust workout plans, or schedule upcoming sessions in Myon Fitness.
---

# Myon Fitness Skill

Connect any AI coding or personal assistant (Claude Code, Codex, Cursor, OpenClaw, etc.) directly to your self-hosted **Myon Fitness** (`myon-fitness-server`) instance.

Myon Fitness is a hands-free iOS workout player: the app executes explicit numbers (sets, reps or seconds, tempo, rests, supersets/circuits) with voice guidance and metronome cues, while you (the coach agent) handle progression, deloads, injury constraints, and scheduling.

## Configuration

Read credentials from environment variables (never hardcode or print tokens):

- `MYON_BASE_URL` — your server HTTPS origin, e.g. `https://fit.example.com` (no trailing slash)
- `MYON_COACH_TOKEN` — the server's `FITNESS_COACH_TOKEN` (records changes as `coach`; preferred over `FITNESS_APP_TOKEN`)

Authoritative machine-readable contract: `GET $MYON_BASE_URL/openapi.json` (no auth required).

Common header snippet:

```bash
H=(-H "Authorization: Bearer $MYON_COACH_TOKEN" -H "Content-Type: application/json")
```

## Choose The Workflow

- **Read / Review**: inspect exercise library, recent workouts, current plans, and upcoming sessions. Safe, read-only.
- **Write / Schedule**: create or update plans and schedule sessions into the next 14 days. Only write when the user clearly asks to save, update, or schedule; otherwise show the proposed plan and ask for confirmation first.

## Read Commands

### 1. Filter Exercise Library (always look up real `exerciseId`s before creating plans)

```bash
# List exercises with optional filters: pattern, muscle, equipment (none = bodyweight), tag
curl -s "${H[@]}" "$MYON_BASE_URL/v1/exercises?equipment=none&pattern=squat"
```

Supported `pattern` values: `squat`, `hinge`, `lunge`, `push`, `pull`, `core`, `calf`, `mobility`, `cardio`, `other`.
Each exercise includes `id`, `name`, `mode` (`reps` or `time`), `unilateral` (counts are per side), `tempoSec`, `pauseSec`, `level` (1–5), `muscles`, `equipment`, `tags`.

### 2. Pull Recent Workouts

```bash
# By date range (YYYY-MM-DD, inclusive)
curl -s "${H[@]}" "$MYON_BASE_URL/v1/workouts?from=2026-12-01&to=2026-12-14"

# Incremental pull for nightly/weekly recaps
curl -s "${H[@]}" "$MYON_BASE_URL/v1/workouts?updatedSince=2026-12-01T00:00:00Z"
```

There is no monthly-summary endpoint: for a monthly review, pull the month with `from`/`to` and total it yourself
(sessions, minutes from `startedAt`/`endedAt`, sets per exercise).

Workout records contain: `sessionId`, `date`, `startedAt`, `endedAt`, `status` (`completed` or `ended_early`), `effort` (1–10 Apple Workout scale; `null` if unrated), `heartRateAvg`, `activeKcal`, `note`, and per-set `sets[]` (`itemIndex`, `exerciseId`, `set`, `side`, `plannedReps|plannedSeconds`, `actualReps|actualSeconds`, `weightKg`, `status`: `done|partial|skipped`).

### 3. Inspect Existing Plans & Upcoming Schedule

```bash
curl -s "${H[@]}" "$MYON_BASE_URL/v1/plans"
curl -s "${H[@]}" "$MYON_BASE_URL/v1/sessions?from=2026-12-05&to=2026-12-19"
```

## Write Commands

### 1. Create a Plan (reusable template, no date)

```bash
PLAN_ID=$(curl -s "${H[@]}" -X POST "$MYON_BASE_URL/v1/plans" -d '{
  "title": "Lower Body Strength A",
  "note": "Control eccentric, pause at bottom",
  "items": [
    { "exerciseId": "bodyweight-squat", "section": "warmup", "sets": 2, "reps": 12, "restSec": 30, "restAfterSec": 60 },
    { "exerciseId": "dumbbell-rdl", "section": "main", "sets": 3, "reps": 10, "weightKg": 12.5, "restSec": 75, "restAfterSec": 90 },
    { "exerciseId": "plank", "section": "main", "sets": 3, "seconds": 45, "restSec": 45, "restAfterSec": 0 }
  ]
}' | jq -r .id)
```

Optional target-duration check: append `?targetMinutes=30` on `POST /v1/plans` or `PUT /v1/plans/{id}` so the server rejects drift beyond `max(3, round(N * 0.2))` and returns the top-3 longest items to trim.

### 2. Schedule a Plan onto a Date (today through +14 days)

```bash
curl -s "${H[@]}" -X POST "$MYON_BASE_URL/v1/sessions" -d "{
  \"date\": \"2026-12-07\",
  \"planId\": \"$PLAN_ID\",
  \"remindAt\": \"19:30\"
}"
```

### 3. Update or Shelve a Plan

```bash
# Full replace of an unlocked, unarchived plan
curl -s "${H[@]}" -X PUT "$MYON_BASE_URL/v1/plans/$PLAN_ID" -d '{ ... }'

# Retire an old plan cleanly (reversible; preferred over DELETE)
curl -s "${H[@]}" -X POST "$MYON_BASE_URL/v1/plans/$PLAN_ID/shelve"
```

## Mandatory Write Rules

1. **Concrete numbers only**: never send ranges like `"12-15"` or fuzzy cues like `"RPE 8"`. Pick explicit integers/numbers based on recent workouts and effort.
2. **Valid `exerciseId` only**: always look up IDs from `GET /v1/exercises`; never invent IDs or schedule archived exercises.
3. **Mode match**: `mode == "reps"` requires `reps` (1–200, omit `seconds`); `mode == "time"` requires `seconds` (1–3600, omit `reps`). Unilateral exercises count **per side**.
4. **Numeric bounds**: `items` 1–50; `sets` 1–20; `weightKg` 0–500 in **0.25 kg steps** (omit for bodyweight); `restSec` 0–600; `restAfterSec` 0–900 (0 on last item); `tempoSec` 0.5–20; `pauseSec` 0–30.
5. **Supersets / circuits (loop groups)**: 2+ contiguous items in the same `section` share a `groupId` (≤40 chars); set `rounds` (2–20) and `roundRestSec` (0–900) on the **first item only**.
6. **Sessions point to plans**: a session only holds `{date, planId, remindAt?, remindNote?, skipped?}`. To run a modified or deload session once, create a separate plan rather than overwriting an active master plan.
7. **Respect locked plans (`locked: true`)**: locked plans return `409 plan_locked` on `PUT`/`DELETE`/`/shelve` (scheduling is allowed). Never ask the user to unlock — copy into a new plan via `POST /v1/plans` and schedule the new copy.
8. **Respect trained sessions**: never change `date` or `planId` on a session whose `workoutIds` is non-empty (`409 session_trained`). Plan the next day instead.
9. **Duration guardrails**: read `estimate` (`totalSec`, `workSec`, `restSec`) from the server response instead of hand-calculating. Do not put minute numbers in `title` (the app displays `~N min` automatically and rejects mismatched titles with `400 duration_mismatch`).
10. **Avoid overwriting user edits**: before `PUT /v1/plans/{id}` or `PUT /v1/sessions/{id}`, `GET` it first and check `updatedBy`; if `app` edited it more recently than your last write, preserve or confirm the user's changes.
11. **Reminders**: only set `remindAt` (`"HH:mm"`) / `remindNote` (≤60 chars) when the user asked for reminders.
