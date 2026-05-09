<p align="center">
  <img src="public/logo.svg" alt="AI Movie Recommendation Platform logo" width="140" height="140" />
</p>

<h1 align="center">AI Movie Recommendation Platform</h1>

<p align="center">
A production-deployed Netflix-style streaming UI with GPT-powered movie discovery — built end-to-end in React, Redux Toolkit, Firebase Auth, and the TMDB API, backed by a custom Node service that bridges OpenAI and TMDB.
</p>

**Live demo →** https://netflix-gpt-en39.onrender.com/

---

## What it demonstrates

- **Modern React SPA architecture** — functional components, custom hooks, and a clean separation between data, presentation, and routing.
- **Global state with Redux Toolkit** — slices for user, movies, GPT search, and language config; selectors drive every screen.
- **Auth + protected routes** — Firebase email/password sign-in/sign-up, validation, session persistence via `onAuthStateChanged`, and conditional routing.
- **AI integration** — natural-language movie search hits a backend GPT endpoint, parses the response, and fans out to TMDB to fetch real metadata in parallel via `Promise.all`.
- **Reusable data hooks** — `useNowPlayingMovies`, `usePopularMovies`, `useTopRatedMovies`, `useUpcomingMovies`, `useMovieTrailer` encapsulate fetch + dispatch logic.
- **Multi-language UI** — language slice + lookup table powers the GPT search experience in multiple locales.
- **Responsive design** — Tailwind-driven layouts that adapt from mobile through desktop.
- **Shipping discipline** — environment-secured API keys, CI/CD via GitHub Actions, hosted deployment.

## Tech stack

| Layer        | Tools                                                       |
| ------------ | ----------------------------------------------------------- |
| Frontend     | React 18, React Router 6, Redux Toolkit, React-Redux        |
| Styling      | Tailwind CSS                                                |
| Auth         | Firebase Authentication                                     |
| Backend      | Node.js, Express, OpenAI SDK, node-fetch, CORS              |
| Data         | TMDB REST API, OpenAI GPT-3.5-turbo                         |
| Tooling      | Create React App, GitHub Actions, Firebase Hosting / Render |

## Repo layout

```
.
├── src/        React frontend (Redux, routes, components, hooks)
├── public/     Static assets, including the logo
└── server/     Express backend that proxies TMDB and calls OpenAI
```

## Feature tour

- **Auth flow** — sign-up / sign-in form with input validation, error handling, and automatic redirect to the browse experience on success.
- **Browse page** — hero video with trailer autoplay over a featured title, plus horizontal rows for *Now Playing*, *Popular*, *Top Rated*, and *Upcoming*.
- **GPT Search** — prompt-driven discovery (e.g. *"feel-good sci-fi from the 90s"*); GPT returns a curated list, the app resolves each title against TMDB, and surfaces the matching posters and metadata.
- **Language switcher** — toggle the GPT search UI between supported languages without a reload.

## Engineering notes

- Routing is centralized in `App.js` with two top-level routes; auth state in Redux gates the browse experience.
- Movie fetches live in custom hooks, keeping components declarative and easy to test.
- The GPT search dispatches a single async chain — fetch GPT suggestions → split → parallel TMDB lookups — and surfaces a loading state throughout.
- The Express backend keeps the OpenAI and TMDB API keys server-side, so the React bundle never exposes them. The frontend talks to a single `REACT_APP_SERVER_URL` and the backend handles fan-out.
- Secrets (Firebase, backend URL) are read from environment variables; nothing sensitive ships in the bundle.

## Run locally

**Frontend** (root):

```bash
git clone <repo-url>
cd ai-movie-recommendation-platform
npm ci
npm start
```

`.env` at the root:

```
REACT_APP_FIREBASE_API_KEY=...
REACT_APP_SERVER_URL=http://localhost:8080
```

**Backend** (in a second terminal):

```bash
cd server
npm install
node index.js
```

`server/.env`:

```
PORT=8080
REACT_APP_TMDB_KEY=...        # TMDB v4 read access token
REACT_APP_OPENAPI_KEY=...     # OpenAI API key
```

## About me

Built by Harshith Pendyala as a hands-on study in shipping a real product: auth, third-party APIs, AI integration, state management, and deployment — the whole pipeline, not just the UI.
