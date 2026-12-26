# NEDConnect

A campus events platform for NED University. Students find and register for events, societies post them, and admins approve both.

**Prototype demo:** https://nedconnect.vercel.app (React + Supabase version)

## What it does

- **Students:** browse approved events, register or cancel, and see their own schedule.
- **Societies:** sign up, wait for admin approval, create and edit events, and see who registered.
- **Admins:** approve or reject societies and events.
- Login with JWT, separate permissions for each role, and rate limiting on sign-in.

## Tech stack

| Part | Technology |
|---|---|
| Backend | Django, Django REST Framework, PostgreSQL |
| Web | React, Vite, Tailwind CSS |
| Mobile | React Native (Expo) |

## Project structure

```
backend/   Django REST API
web/       React website
android/   Expo mobile app
docs/      Proposal, design and test report
```

## Run it locally

You need Python 3.11+, Node.js 20+ and PostgreSQL 14+.

**1. Database** (in `psql`):

```sql
CREATE USER nedconnect WITH PASSWORD 'choose-a-password' CREATEDB;
CREATE DATABASE nedconnect OWNER nedconnect;
```

**2. Backend**

```bash
cd backend
python -m venv .venv
.venv\Scripts\activate        # macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
copy .env.example .env        # macOS/Linux: cp .env.example .env
```

Open `.env` and set `DJANGO_SECRET_KEY`, `DATABASE_URL`, `ADMIN_PASSWORD` and `DEMO_PASSWORD`. Then:

```bash
python manage.py migrate
python manage.py create_admin
python manage.py seed_demo      # optional sample data
python manage.py runserver
```

**3. Web**

```bash
cd web
npm install
copy .env.example .env          # macOS/Linux: cp .env.example .env
npm run dev
```

Open http://localhost:5173.

**4. Mobile (optional)**

```bash
cd android
npm install
copy .env.example .env          # set EXPO_PUBLIC_API_URL to your backend
npx expo start
```

## Sample logins

After `seed_demo`, all sample accounts use your `DEMO_PASSWORD`:

| Role | Username |
|---|---|
| Admin | `admin_demo` |
| Society | `lps` |
| Student | `ayesha` |

## Tests

```bash
cd backend
python manage.py test campus
```

## Status

The backend (45 tests) and web app work. The mobile app has not been tested on a real device yet.

## Team

Team Array yar: Arsal, Haris, Usman and Shaji.
