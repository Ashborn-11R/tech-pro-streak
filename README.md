# 🔥 Tech Pro Streak

A gamified web app that helps computer science students and junior developers build soft skills and discipline through a 30-day streak challenge. Think Duolingo's streak, GitHub's contribution graph and a discipline coach in one dark, game-style interface.

**Live app:** https://tech-pro-streak.vercel.app
**API health check:** https://tech-pro-streak.onrender.com/api/health/ · Full reference: [API_DOCUMENTATION.md](API_DOCUMENTATION.md)
> Hosted on free tiers. The backend sleeps when idle, so the first request after a quiet period can take up to a minute.

## Screenshots

<!-- Add your screenshots to docs/screenshots and uncomment these lines -->
<!--
![Dashboard](docs/screenshots/dashboard.png)
![History](docs/screenshots/history.png)
![Settings](docs/screenshots/settings.png)
-->

## How it works

Every day the user completes three missions:

1. **Communicate & Learn:** explain a tech concept and learn for 10 minutes
2. **Build & Think:** work on a real project and write a dev log
3. **Reflect & Connect:** reflect on the day and reach out to someone

Completing all three extends the streak. Missing a day resets it. Users move through four levels as the streak grows: Beginner (days 1-7), Builder (8-14), Pro (15-21) and Elite (22-30).

## Features

- **Accounts:** sign-up, login and JWT authentication with automatic token refresh
- **Timezone-aware streak engine:** "today" is calculated in each user's own timezone, and gaps are detected from the last completed date
- **Undo with rollback:** untick a mission and the streak, total days and level are restored exactly
- **Levels and progress:** 30-day progress bar with milestones, level badges and next-level progress
- **Achievements:** unlockable badges with a celebration modal
- **Streak calendar:** a 12-week contribution-style grid plus a day-by-day log
- **Reminders:** optional browser notifications 2 hours and 30 minutes before midnight
- **Admin tools:** staff accounts can edit the global missions and motivational quotes from inside the app
- **Polished UI:** dark theme, animations, toasts and a floating bottom navigation

## Tech stack

| Layer | Technology |
|-------|------------|
| Frontend | React (Vite), React Router, Axios, react-hot-toast, custom CSS |
| Backend | Python, Django, Django REST Framework |
| Auth | JWT (djangorestframework-simplejwt) |
| Database | PostgreSQL (Neon) in production, SQLite locally |
| Hosting | Vercel (frontend), Render (backend), Neon (database) |
| Other | WhiteNoise, Gunicorn, django-cors-headers, dj-database-url, pytz |

## Technical highlights

- **Gap-aware streaks:** the streak only continues if the last completed day was yesterday in the user's timezone, otherwise it restarts. The reset check runs inside the API views, because JWT authentication is resolved by Django REST Framework after middleware, so middleware cannot see the logged-in user.
- **Undo snapshots:** each completed day stores the user's stats from before completion, so undo can restore them precisely instead of guessing.
- **Permissions:** the admin endpoints use `IsAdminUser`, so non-staff accounts receive `403`.
- **Production config:** secrets, database URL, allowed hosts and CORS origins all come from environment variables.

## Project structure

```
tech-pro-streak/
├── manage.py
├── techprostreak/        # Django project settings and URLs
├── streaks/              # Models, serializers, views, streak logic, seed command
├── frontend/             # React (Vite) app
│   └── src/
│       ├── components/   # Auth, Dashboard, Layout
│       ├── services/     # Axios API client
│       └── utils/        # Auth, toasts, achievements, reminders
├── build.sh              # Render build script
├── requirements.txt
└── API_DOCUMENTATION.md
```

## Run it locally

You need Python 3.10+ and Node.js (LTS).

### Backend

```bash
git clone https://github.com/Ashborn-11R/tech-pro-streak.git
cd tech-pro-streak

python -m venv venv
venv\Scripts\activate          # macOS/Linux: source venv/bin/activate
python -m pip install -r requirements.txt

python manage.py migrate
python manage.py seed_data      # default missions and quotes
python manage.py createsuperuser
python manage.py runserver      # http://127.0.0.1:8000
```

### Frontend

In a second terminal:

```bash
cd frontend
npm install
npm run dev                     # http://localhost:3000
```

In development, Vite proxies `/api` requests to the Django server.

### Staff access

To use the in-app mission and quote editor, make your account staff:

```bash
python manage.py shell
>>> from streaks.models import User
>>> User.objects.filter(username="YOUR_USERNAME").update(is_staff=True)
```

## Environment variables

### Backend (Render)

| Variable | Purpose |
|----------|---------|
| `SECRET_KEY` | Django secret key |
| `DEBUG` | `False` in production |
| `DATABASE_URL` | PostgreSQL connection string |
| `ALLOWED_HOSTS` | Comma-separated hostnames |
| `CORS_ALLOWED_ORIGINS` | Frontend origin, e.g. `https://tech-pro-streak.vercel.app` |
| `CSRF_TRUSTED_ORIGINS` | Same as above |

### Frontend (Vercel)

| Variable | Purpose |
|----------|---------|
| `VITE_API_URL` | Backend base URL including `/api` |

## Deployment

- **Backend:** Render web service. Build command `bash build.sh`, start command `gunicorn techprostreak.wsgi`.
- **Database:** Neon PostgreSQL, connected through `DATABASE_URL`.
- **Frontend:** Vercel, with root directory `frontend` and a rewrite rule so client-side routes work on refresh.

## Roadmap

- Streak freeze (one skip per month)
- Push notifications when the app is closed
- Friends and leaderboards
- Weekly progress summary

## Author

**Adeyemi Ademola**
[GitHub](https://github.com/Ashborn-11R) · [LinkedIn](https://linkedin.com/in/adeyemi-ademola-a655702b5)