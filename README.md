# FCU Course Search

A course search and timetable planning tool for Feng Chia University (FCU) students, live at **[fcu-coursesearch.com](https://fcu-coursesearch.com)**.

> **Annual reminder:** the FCU NID API key expires every **July 31** and must be renewed with the university each year. After renewing, re-test the login callback.

## Contents

- [Features](#features)
- [How it works](#how-it-works)
- [Quick start](#quick-start)
- [Configuration](#configuration)
- [Deploying to Railway](#deploying-to-railway)
- [Course data](#course-data)
- [API reference](#api-reference)
- [Testing and CI](#testing-and-ci)
- [Privacy and security](#privacy-and-security)
- [Project structure](#project-structure)
- [License](#license)

## Features

- **Course search** across the official offerings for the current semester (115-1: 3,570 sections).
- **Course details** with the official syllabus, grading breakdown, short AI summaries of the syllabus, and student reviews (with links to the original Dcard posts where available).
- **AI course analysis** that tells a student whether a course fits their background.
- **Timetable planner** that suggests a schedule from the student's goals, fills free periods, and can read an uploaded timetable PDF.
- **Planner assistant**, a chat that discusses the current schedule using student reviews as evidence.
- **FCU NID login** (official OAuth) to save favorites, AI analyses and timetables.
- **Feedback form** that emails the maintainer.
- Interface in **Traditional Chinese, English and Japanese**.

## How it works

Everything runs as a single Railway service. One Node.js/Express server (`server.js`) serves both the frontend and the API on the same domain, so API keys never reach the browser.

```text
Browser
  │  same domain
  ▼
Railway: Node.js / Express (server.js)
  ├─ serves the static frontend in public/
  ├─ serves the API under /api/*
  ├─ calls FCU NID, FCU's official course data, and the AI provider
  └─ connects to Railway PostgreSQL
```

The frontend calls `/api/*` with relative URLs, so there is no separate frontend deployment and no backend URL to configure.

## Quick start

Requires Node.js 22 (the version CI uses).

```bash
npm install            # install dependencies
cp .env.example .env   # create your local config, then fill in the values
npm start              # start the server at http://localhost:3000
npm test               # run syntax checks and tests
```

At minimum, set one AI provider key in `.env` (see below). Login and saved data also need the NID and database settings.

## Configuration

All settings are environment variables. `.env.example` is the template.

**AI provider** (pick one)

| Variable | Purpose |
| --- | --- |
| `AI_PROVIDER` | `anthropic` (default) or `openai` |
| `ANTHROPIC_API_KEY` | Anthropic key |
| `ANTHROPIC_MODEL` | Optional; defaults to `claude-haiku-4-5-20251001` |
| `OPENAI_API_KEY` | OpenAI or OpenRouter key |
| `OPENAI_BASE_URL` | Set to `https://openrouter.ai/api/v1` for OpenRouter |
| `OPENAI_MODEL` | e.g. `openai/gpt-4o-mini` |
| `OPENROUTER_PDF_MODEL` | Model used to read uploaded timetable PDFs |
| `OPENROUTER_PDF_ENGINE` | `mistral-ocr` (better for scanned PDFs) or `cloudflare-ai` (cheaper) |

Example OpenRouter setup:

```env
AI_PROVIDER=openai
OPENAI_API_KEY=sk-or-v1-xxxxxx
OPENAI_BASE_URL=https://openrouter.ai/api/v1
OPENAI_MODEL=openai/gpt-4o-mini
OPENROUTER_PDF_MODEL=openai/gpt-4o-mini
OPENROUTER_PDF_ENGINE=mistral-ocr
```

**Syllabus summaries** (optional; fall back to the AI settings above): `COURSE_SUMMARY_PROVIDER`, `COURSE_SUMMARY_API_KEY`, `COURSE_SUMMARY_MODEL`, `COURSE_SUMMARY_BASE_URL`.

**Server, login and storage**

| Variable | Purpose |
| --- | --- |
| `DATABASE_URL` | PostgreSQL connection string |
| `NID_CLIENT_ID` | FCU NID OAuth client ID |
| `NID_CALLBACK_URL` | Must be `/callback` on the public domain, e.g. `https://fcu-coursesearch.com/callback` |
| `JWT_SECRET` | A long random string. Never reuse the example value |
| `CORS_ORIGIN` | The public site URL, e.g. `https://fcu-coursesearch.com` |
| `PORT` | Defaults to `3000`; Railway sets it automatically |
| `STATIC_DIR` | Frontend folder; defaults to `public` |
| `RESEND_API_KEY`, `FEEDBACK_EMAIL` | Optional; enable feedback emails |
| `DCARD_COOKIE` | Only needed to run the Dcard crawler |

## Deploying to Railway

1. Create a Railway project and connect this GitHub repo.
2. Add PostgreSQL to the same project and pass its `DATABASE_URL` to the web service.
3. Set the environment variables listed above on the web service.
4. Railway installs dependencies and runs `npm start`. No `railway.json` or separate frontend service is needed.
5. Add a public domain or a custom domain.
6. Set the health check path to `/api/health`. After deploying, confirm it returns `{"ok":true,"service":"course-search"}`, then test search, NID login, favorites and PDF upload.

## Course data

**Where the data lives**

- `public/fcu_courses.json` is the **only** source of offered courses. Search, favorites, planner candidates, free-period suggestions and the planner assistant all use it.
- `public/course_reviews.json` adds student reviews. Reviews never create selectable courses, and they are never converted into made-up difficulty scores.
- `public/course_outlines.json` stores official syllabi and their AI summaries.
- `data/legacy/` keeps historical raw data. It is not served to users.

Saved timetables keep courses from older semesters, but they are marked and cannot be added again or recommended.

**Updating for a new semester**

1. Fetch the official course list (replace the year and semester):

   ```bash
   npm run scrape-fcu -- --year 115 --sms 1
   ```

   This replaces the old list and keeps existing course IDs so favorites survive. If the result is empty or any request fails, the old file is kept. `--include-history` and `--merge` only work with `--out` pointing outside `public/`.

2. Fetch official syllabi (resumable, 2 parallel workers by default):

   ```bash
   npm run crawl-outlines -- --semester 115-1
   ```

   Useful flags: `--limit 20` for a small test batch, `--refresh` to update saved entries, `--concurrency 1` to slow down. It stops after 3 consecutive failures; rerunning skips finished entries. Don't run two crawlers on the same file at once. Only course content and official grading are saved, never tokens or teacher contact details.

3. Generate AI summaries (this costs AI API credits):

   ```bash
   npm run summarize-outlines -- --semester 115-1 --limit 20
   # check the batch, then rerun without --limit
   ```

   Summaries are based only on official content: one short sentence, up to 5 learning topics and 3 themes. Grading numbers are copied from the official data, never estimated by AI. If the official syllabus changes, the old summary is hidden until regenerated. Without an AI key the site still shows official content.

4. Run `npm test`.

**Updating Dcard review links**

```bash
npm run crawl-dcard             # needs DCARD_COOKIE; fetches the public post index
npm run attach-review-sources   # attaches post URLs, titles and public counts to reviews
```

Review the diff of `public/course_reviews.json` before committing. The raw crawl (`scripts/dcard_raw.json`) is git-ignored and never published; the frontend keeps at most five source links per review.

`npm run merge-data` only updates `data/legacy/courses.json`.

## API reference

Routes marked 🔒 need a logged-in user (JWT).

**Health and course data**

- `GET /api/health`: returns `{"ok":true,"service":"course-search"}`. Does not touch the database or AI.
- `GET /api/course-outlines?semester=115-1`: lightweight syllabus index and coverage counts for cards.
- `GET /api/course-outline?semester=115-1&selCode=0869`: full syllabus for one course. If it isn't saved yet, it is fetched from FCU with rate limiting and caching.
- `GET /api/course-grade-rules?semester=115-1&selCode=0870`: grading items and percentages. Kept for older clients; the details page now uses `/api/course-outline`.

**AI** 🔒

- `POST /api/analyze`: whether a course fits the student. Body: `{ "courseName", "tags", "userContext" }`.
- `POST /api/planner-keywords`: extracts course keywords from the student's background. Body: `{ "userContext" }`.
- `POST /api/planner-pdf`: reads course names, teachers, credits and periods from an uploaded timetable PDF.
- `POST /api/planner-chat`: planner assistant chat about the current schedule.

**Login**

- `GET /api/auth/nid-url`: the FCU NID login URL.
- `POST /api/auth/nid-callback`: exchanges the NID `user_code` for user data and issues a JWT. The site never receives NID passwords.
- `GET /api/auth/me`: the current user.

**Saved data** 🔒

- `GET` / `POST /api/favorites`, `DELETE /api/favorites/:course_id`
- `GET /api/analyses`
- `GET` / `POST /api/planners`, `PUT` / `DELETE /api/planners/:id`

**Feedback**

- `POST /api/feedback`: sends feedback by email (rate limited).
- `GET /api/feedback/email-test`: sends a test email to check the Resend setup.

## Testing and CI

```bash
npm test
```

- `npm run check` checks the syntax of the server and frontend JavaScript.
- `node --test` runs tests for the API, static pages, login protection, the NID login URL, course data integrity, and translated privacy text.
- `.github/workflows/ci.yml` runs the same tests on every pull request and every push to `main`.

## Privacy and security

- Uploaded timetable PDFs are sent through the server to the configured AI provider. The original PDF is not stored, but the provider may handle it under its own terms. Users should hide personal details they don't need before uploading.
- The database stores basic NID profile data, favorites, AI analyses, saved timetables and feedback the user sends.
- Never put API keys in the frontend or commit them to git.
- Use a strong `JWT_SECRET` in production and set `CORS_ORIGIN` to the public domain.
- Login goes only through FCU's official NID OAuth. Never add a form or endpoint that collects NID passwords.

## Project structure

```text
course-search/
├── public/              # frontend served by Express, plus course data JSON
├── lib/                 # syllabus and review helpers
├── scripts/             # data scraping and processing scripts
├── data/legacy/         # historical data, not served
├── tests/               # Node.js tests
├── .github/workflows/   # CI
├── server.js            # Express server (frontend + API)
└── .env.example         # environment variable template
```

## License

[MIT](LICENSE)
