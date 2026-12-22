# InfraLine

InfraLine is a web application for reporting and fixing campus infrastructure problems. Requesters report a fault, administrators review it and assign technicians, and technicians carry out and close the work order. Closed work orders are kept as a maintenance history.

This is the source code for Team 08, Software Design (24C05), VNUHCM - University of Science.

| Part | Technology | Hosted on |
|---|---|---|
| `backend/` | Python, Django 6, Django REST Framework, Gunicorn | Render |
| `frontend/` | React 19, Vite, React Router | Vercel |
| Database and file storage | PostgreSQL and Supabase Storage | Supabase |
| Closure emails | Mailjet (HTTPS API) | Mailjet |

## Repository layout

```
src/
├── README.md             this file
├── backend/
│   ├── apps/             one Django app per module (see below)
│   ├── config/           settings, URLs, WSGI/ASGI
│   ├── docs/             API.md (API reference), RELEASE.md (deploy checklist)
│   ├── loadtest/         Locust load test (NFR-01, NFR-05)
│   ├── scripts/          attack_suite.py (NFR-03)
│   ├── gunicorn.conf.py  Gunicorn settings for Render
│   ├── requirements.txt
│   └── .env.example
└── frontend/
    ├── src/
    │   ├── api/          every backend call (client.js adds the token)
    │   ├── components/   pieces shared by several pages
    │   ├── context/, hooks/
    │   └── pages/        one folder per screen (S01 to S11)
    ├── vercel.json
    └── .env.example
```

### Backend modules

Every module in `backend/apps/` uses the same layers: `views.py` and `serializers.py` (API), `services.py` (business logic, one transaction per use case), and `selectors.py` and `models.py` (data access).

| Module | Responsibility |
|---|---|
| `accounts` | Users, login, roles and role permissions |
| `catalog` | Locations and tags |
| `reports` | Reports, moderation, priority, edit revisions |
| `workorders` | Work orders, assignments, status, closure, closure email |
| `notifications` | In-app notifications, Mailjet email client |
| `chat` | Private chat between requester and technician |
| `files` | Attachment validation and Supabase Storage |
| `common` | Soft delete, throttling, error handling, health check |

## Requirements

- Python 3.12 or newer
- Node.js 20.19 or newer, with npm
- For the deployed setup only: a Supabase project, a Mailjet account, a Render service and a Vercel project

## Run it locally

Start the backend first, then the frontend.

### 1. Backend

From `src/backend/`:

```bash
python -m venv .venv
source .venv/bin/activate            # Windows: .venv\Scripts\activate
pip install -r requirements.txt

cp .env.example .env                 # Windows: copy .env.example .env
```

Open `.env` and set at least `SECRET_KEY` to any long random string. You can generate one with:

```bash
python -c "import secrets; print(secrets.token_urlsafe(64))"
```

Leave `DATABASE_URL` empty. With `DEBUG=True` and no `DATABASE_URL`, the backend uses a local SQLite file, so you do not need Supabase for development.

```bash
python manage.py migrate
python manage.py seed_catalog        # tags and sample locations
python manage.py createsuperuser     # creates an ADMINISTRATOR account
python manage.py runserver           # http://127.0.0.1:8000
```

Check that it works: open `http://127.0.0.1:8000/api/health`.

Optional, to get demo reports and accounts (only works with `DEBUG=True`):

```bash
python manage.py seed_demo_reports
```

This creates the accounts `demo_admin`, `demo_requester1`, `demo_requester2`, `demo_technician` and `demo_technician2`. They all use the password `Passw0rd!`. Never run this against a real deployment.

To create more users, log in to Django admin at `http://127.0.0.1:8000/admin/` (the path is set by `ADMIN_URL`) and add a user with the role you need.

### 2. Frontend

From `src/frontend/`:

```bash
npm install
npm run dev                          # http://localhost:5173
```

Open `http://localhost:5173` and log in. The port is fixed because the backend only allows this origin in its CORS settings.

By default the frontend calls `http://127.0.0.1:8000/api`. To use another backend, copy `.env.example` to `.env.local` and change `VITE_API_BASE_URL`.

## Configuration

All backend settings are environment variables, read from `.env` (see `backend/.env.example`).

| Variable | Purpose | Needed for local run |
|---|---|---|
| `SECRET_KEY` | Django secret key | Yes |
| `DEBUG` | `True` locally, `False` when deployed | Yes |
| `ALLOWED_HOSTS` | Allowed host names | Default is fine |
| `CORS_ALLOWED_ORIGINS` | Frontend origin(s), no trailing slash | Default is fine |
| `DATABASE_URL` | Supabase PostgreSQL connection string | No (required when `DEBUG=False`) |
| `SUPABASE_URL`, `SUPABASE_SERVICE_ROLE_KEY`, `SUPABASE_BUCKET` | File storage. The service-role key must stay on the server. | No (needed to upload real photos and PDFs) |
| `MAILJET_API_KEY`, `MAILJET_SECRET_KEY`, `MAILJET_SENDER_EMAIL`, `MAILJET_SENDER_NAME` | Work order closure email | No (needed to send real emails) |
| `ADMIN_URL` | Path of the Django admin site | No |
| `NUM_PROXIES` | Number of proxies in front of the app, used for login rate limits | No |
| `LOGIN_RATE_PER_IP`, `LOGIN_RATE_PER_IDENTIFIER` | Login throttling, for example `30/min` | No |

Frontend: `VITE_API_BASE_URL` is the only variable. It is built into the site, so never put a secret in it.

Do not commit `.env` or `.env.local`.

## Build

```bash
# frontend, from src/frontend/
npm run build        # production build in dist/
npm run lint

# backend, from src/backend/
python manage.py collectstatic --noinput
python manage.py check --deploy
```

## Test

From `src/backend/`:

```bash
python manage.py test                              # all tests
python manage.py test apps.common.test_archiving   # NFR-06: delete archives, history kept
python manage.py test apps.common.test_security    # NFR-03: scripted attacks
```

Tests use SQLite unless `TEST_DATABASE_URL` is set.

Evidence against a deployed copy (see `backend/docs/RELEASE.md`, section 7, for the exact commands):

- NFR-01 and NFR-05: `loadtest/locustfile.py`
- NFR-03: `scripts/attack_suite.py`

## Deploy

The deployment follows the PA3 deployment diagram. Deploy the backend first.

**Backend on Render.** The full checklist, including every environment variable, is in `backend/docs/RELEASE.md`. In short:

- Build command: `pip install -r requirements.txt && python manage.py collectstatic --noinput`
- Start command: `python manage.py migrate && python manage.py createcachetable && python manage.py lock_supabase_tables && gunicorn config.wsgi -c gunicorn.conf.py`
- Health check path: `/api/health`
- After the first deploy, run `python manage.py seed_catalog`, `python manage.py createsuperuser` and `python manage.py storage_smoke_test` in the Render shell.

**Frontend on Vercel.**

1. Import the repository and set **Root Directory** to `src/frontend`. The other build settings come from `vercel.json`.
2. Set `VITE_API_BASE_URL` to `https://infraline.onrender.com/api` before the first deploy.
3. Add the Vercel address to `CORS_ALLOWED_ORIGINS` on Render. Until you do, nobody can log in.

## More documentation

- `backend/docs/API.md`: every endpoint, error codes, pagination and upload rules
- `backend/docs/RELEASE.md`: deploy and security checklist
- `pa/PA3/T08-PA3.pdf`: the design report that this code follows