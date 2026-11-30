# SkillSphere

An online learning platform where people browse skill-based courses, search and filter by category, and sign in to see full course details and curricula.

- **Live site:** https://z-anim7-skillsphere-ph13-a8.vercel.app/
- **Client repo (this repo):** https://github.com/anim710/z.anim7_skillsphere_ph13_a8
- **Course data API:** https://github.com/anim710/z.anim7_skillsphere_json_data_deployserver

---

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | Next.js 16 (App Router), React 19, Tailwind CSS v4, DaisyUI |
| Auth | BetterAuth (email/password + Google OAuth) with the MongoDB adapter |
| Database | MongoDB (users and sessions) |
| Course data | REST API served by json-server, deployed on Render |
| UI extras | Swiper (hero slider), Lottie animations, Animate.css, Font Awesome, react-hot-toast |
| Hosting | Vercel (client), Render (course API) |

---

## Architecture

```
┌────────────────────────┐   GET /courses, /courses/:id   ┌──────────────────────┐
│  Next.js app           │ ─────────────────────────────▶ │  Course API          │
│                        │                                │  json-server on      │
│  /api/auth/[...all]  ──┼──▶ BetterAuth ──▶ MongoDB       │  Render (db.json)    │
│  (sessions, OAuth)     │    (users, sessions)           └──────────────────────┘
└────────────────────────┘
```

- **Authentication runs inside Next.js.** BetterAuth is mounted at `/api/auth/[...all]` and stores users and sessions in MongoDB. Sessions last 7 days and are refreshed every 24 hours.
- **Course content is a separate read-only API.** It's kept apart from the auth data so it can be deployed and updated on its own.

---

## Features

- **Sign in your way.** Email/password sign-up and login, or Google OAuth.
- **Course catalog.** Browse courses with title search and category filters, plus a live "showing N courses" count.
- **Protected course details.** The details page checks the session first. Signed-out users are redirected to login, and the `redirect` parameter brings them back to the same course afterwards.
- **Course curriculum** listed as numbered lessons, along with instructor, duration, level, and rating.
- **Profile.** View your profile, and update your name and photo through BetterAuth's `updateUser`. If you have no photo, an avatar is generated from your name.
- **Polished UI.** Swiper hero slider, Lottie animations, a background video in the call-to-action section, toast notifications, loading states, and a 404 page.
- **Responsive** on mobile, tablet, and desktop.

---

## Project Structure

```
src
├── app/
│   ├── api/auth/[...all]/   BetterAuth route handler
│   ├── courses/             catalog + [id] protected details page
│   ├── login/  register/
│   ├── my-profile/          profile + update
│   ├── loading/  notfound/
│   └── page.js              home (hero slider, popular courses, CTA)
├── components/              Navbar, Footer, CourseCard, AuthProvider
└── lib/
    ├── auth.js              BetterAuth server config (MongoDB adapter, Google)
    ├── auth-client.js       BetterAuth React client
    └── api.js               course API helpers (getCourses, getCourseById)
```

---

## Run Locally

**Prerequisites:** Node.js 20+, a MongoDB database, and Google OAuth credentials.

### 1. Course API (optional, a deployed one is the default)

```bash
git clone https://github.com/anim710/z.anim7_skillsphere_json_data_deployserver.git skillsphere-api
cd skillsphere-api
npm install
npm start        # http://localhost:3001/courses
```

### 2. App

```bash
git clone https://github.com/anim710/z.anim7_skillsphere_ph13_a8.git skillsphere
cd skillsphere
npm install
# create .env.local (see below)
npm run dev      # http://localhost:3000
```

### Environment Variables (`.env.local`)

| Variable | Description |
|---|---|
| `MONGODB_URI` | MongoDB connection string (BetterAuth users and sessions) |
| `GOOGLE_CLIENT_ID` | Google OAuth client ID |
| `GOOGLE_CLIENT_SECRET` | Google OAuth client secret |
| `BETTER_AUTH_SECRET` | BetterAuth secret |
| `BETTER_AUTH_URL` | URL of this app (e.g. `http://localhost:3000`) |
| `NEXT_PUBLIC_APP_URL` | URL of this app, used by the auth client |
| `NEXT_PUBLIC_API_URL` | Course API base URL (e.g. `http://localhost:3001`) |

Never commit real values. `.env*` files are git-ignored.

---

## Roadmap

- Working enrollment, saved to the database, with an "Enrolled courses" page
- Lesson progress tracking
- Server-side search and pagination once the catalog grows

---

## Author

**MD Zahidul Hoque Anim** · [GitHub](https://github.com/anim710)
