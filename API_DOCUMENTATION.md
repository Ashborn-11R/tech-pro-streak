# Tech Pro Streak API Documentation

| Environment | Base URL |
|-------------|----------|
| Production | `https://tech-pro-streak.onrender.com/api` |
| Local | `http://127.0.0.1:8000/api` |

All endpoints require a JWT access token, except `register`, `login`, `refresh` and `health`:

```
Authorization: Bearer <access_token>
```

Requests with a missing or invalid token return `401`. Staff-only endpoints return `403` for non-staff users.

> The production backend runs on a free tier and sleeps when idle, so the first request can take up to a minute.

## Endpoint overview

| Method | Path | Auth | Purpose |
|--------|------|------|---------|
| POST | `/auth/register/` | None | Create an account, returns tokens |
| POST | `/auth/login/` | None | Log in, returns tokens |
| POST | `/auth/refresh/` | None | Get a new access token |
| GET | `/auth/me/` | User | Current user |
| PUT | `/auth/profile/` | User | Update profile (e.g. timezone) |
| GET | `/dashboard/` | User | Everything the dashboard needs in one call |
| GET | `/missions/today/` | User | Today's missions |
| POST | `/missions/complete/` | User | Complete a mission |
| POST | `/missions/undo/` | User | Untick a mission (rolls the streak back if needed) |
| GET | `/missions/history/` | User | Past days |
| GET | `/streak/status/` | User | Streak, level and countdown |
| GET | `/streak/history/` | User | Past (broken) streaks |
| GET | `/health/` | None | Health check |
| GET | `/admin/missions/` | Staff | List mission templates |
| GET, PUT, PATCH | `/admin/missions/<id>/` | Staff | View or edit a mission template |
| GET, POST | `/admin/quotes/` | Staff | List or add quotes |
| GET, PUT, PATCH, DELETE | `/admin/quotes/<id>/` | Staff | View, edit or delete a quote |

## Streak rules

- A day counts when all 3 missions are completed.
- "Today" is calculated in the user's own timezone (set at registration).
- Completing a day continues the streak only if the last completed day was yesterday. Otherwise the streak starts again at 1.
- If a full day is missed, the streak resets to 0 the next time the user opens the app, and the broken streak is saved to history.
- Levels: Beginner (days 1-7), Builder (8-14), Pro (15-21), Elite (22-30).
- Undoing a mission on a completed day restores the streak, total days and level to what they were before that day was completed.

## Authentication

### Register
`POST /auth/register/`

```json
{
  "username": "johndoe",
  "email": "john@example.com",
  "password": "SecurePass123!",
  "password2": "SecurePass123!",
  "timezone": "Africa/Lagos"
}
```

Response `201`:
```json
{
  "user": { "id": 1, "username": "johndoe", "current_streak": 0, "level": "Beginner" },
  "tokens": { "access": "eyJ...", "refresh": "eyJ..." },
  "message": "User registered successfully"
}
```

Validation errors return `400` with a field-by-field message object.

### Login
`POST /auth/login/`

```json
{ "username": "johndoe", "password": "SecurePass123!" }
```

Response `200`:
```json
{ "access": "eyJ...", "refresh": "eyJ..." }
```

### Refresh token
`POST /auth/refresh/`

```json
{ "refresh": "eyJ..." }
```

Response `200`: a new `access` token. Access tokens last 60 minutes and refresh tokens 7 days.

### Current user
`GET /auth/me/`

```json
{
  "user": {
    "id": 1,
    "username": "johndoe",
    "email": "john@example.com",
    "timezone": "Africa/Lagos",
    "current_streak": 5,
    "longest_streak": 12,
    "total_days_completed": 25,
    "last_completion_date": "2026-12-17",
    "level": "Beginner",
    "is_staff": false
  },
  "streak_reset": false,
  "days_missed": 0
}
```

`streak_reset` is `true` when this request detected missed days and reset the streak.

### Update profile
`PUT /auth/profile/` with any of `timezone`, `username` or `email`:

```json
{ "timezone": "Europe/London" }
```

Streak fields are read-only and cannot be changed through this endpoint.

## Dashboard

### Get dashboard
`GET /dashboard/`

Returns the user, today's mission record, mission templates, a random active quote, streak stats and level information.

```json
{
  "user": { "current_streak": 5, "level": "Beginner" },
  "mission": {
    "mission_date": "2026-12-18",
    "mission_1_completed": true,
    "mission_2_completed": false,
    "mission_3_completed": false,
    "all_completed": false
  },
  "templates": [
    { "id": 1, "mission_number": 1, "title": "Communicate & Learn", "description": "..." }
  ],
  "quote": { "id": 3, "quote": "First, solve the problem. Then, write the code.", "author": "John Johnson" },
  "streak_stats": { "current_streak": 5, "should_reset": false },
  "level_info": {
    "current_level": { "name": "Beginner", "icon": "🌱" },
    "next_level": { "name": "Builder", "icon": "🔨" },
    "progress_percentage": 71,
    "days_to_next_level": 3
  },
  "streak_reset": false,
  "days_missed": 0,
  "time_until_midnight": { "hours": 8, "minutes": 30, "total_seconds": 30600, "formatted": "8h 30m" }
}
```

## Missions

### Today's missions
`GET /missions/today/` returns `mission`, `templates`, `is_new`, `streak_reset` and `time_until_midnight`.

### Complete a mission
`POST /missions/complete/`

```json
{ "mission_number": 1, "notes": "Explained REST APIs to a friend" }
```

`mission_number` must be 1, 2 or 3 (otherwise `400`). `notes` is optional.

Response `200`:
```json
{
  "mission": { "mission_1_completed": true, "all_completed": false },
  "user": { "current_streak": 5 },
  "streak_increased": false,
  "streak_reset": false,
  "level_info": { },
  "message": "Mission 1 completed!"
}
```

`streak_increased` is `true` on the request that completes the third mission of the day.

### Undo a mission
`POST /missions/undo/`

```json
{ "mission_number": 1 }
```

Response `200` includes `mission`, `user`, `streak_rolled_back` and `level_info`. `streak_rolled_back` is `true` when the day had been fully completed and the streak was restored. Returns `404` if there is no mission record for today.

### Mission history
`GET /missions/history/?limit=30` returns the user's past days, newest first.

## Streak

### Streak status
`GET /streak/status/` returns current and longest streak, total days, level, time until midnight, `streak_reset` and `level_info`.

### Streak history
`GET /streak/history/` returns past streaks:

```json
[
  { "id": 1, "streak_count": 7, "started_at": "2026-11-01", "ended_at": "2026-11-07", "is_active": false }
]
```

## Health

`GET /health/` returns `{ "status": "ok" }`. It needs no authentication and is used by the uptime monitor.

## Admin (staff only)

Requires an account with `is_staff = true`.

| Method | Path | Notes |
|--------|------|-------|
| GET | `/admin/missions/` | All mission templates |
| GET, PUT, PATCH | `/admin/missions/<id>/` | Edit `title`, `description`, `active` |
| GET | `/admin/quotes/` | All quotes, including hidden ones |
| POST | `/admin/quotes/` | Body: `{ "quote": "...", "author": "..." }` |
| GET, PUT, PATCH, DELETE | `/admin/quotes/<id>/` | Edit, hide (`"active": false`) or delete |

Mission templates cannot be created or deleted through the API, because the dashboard shows one card per active template.

## Errors

| Status | Meaning |
|--------|---------|
| 400 | Invalid input |
| 401 | Missing, invalid or expired token |
| 403 | Authenticated but not staff |
| 404 | Not found |