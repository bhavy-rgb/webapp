# ♞ Chessify — Learn How Every Piece Moves

A scroll-animated chess piece-learning app. Six piece cards (one per piece type),
each with a live 8×8 movement diagram, plus auth, a lobby, training mode, a
bot to practice against — and live **1v1 friend games via invite link**.

Live app: <https://chessify-web.onrender.com>

## Quick start

```bash
npm install                          # installs the client + server workspaces
cp server/.env.example server/.env   # set JWT_SECRET (see Configuration)
npm run dev                          # server on :3001, client on :5173
```

No database setup is needed locally: without `MONGODB_URI` the app keeps its data in
JSON files under `server/data/`. Point `MONGODB_URI` at Atlas and the same code runs
against MongoDB instead.

## What's in it

| Area | Where it lives |
| --- | --- |
| Piece library (training mode) | `client/src/pages/Training.tsx`, `PieceCard` + `BoardDiagram`, piece data in `client/src/lib/pieces.ts` |
| Play the bot | `client/src/pages/Bot.tsx` over `client/src/engine/` — the Rust engine compiled to WebAssembly, in a Web Worker |
| 1v1 by invite link | `client/src/pages/Play.tsx`, `server/src/routes/games.ts` |
| Lobby | `client/src/pages/Lobby.tsx` — training, bot, friend game, join by code |
| Accounts | `client/src/pages/Login.tsx`, `server/src/routes/auth.ts` — bcrypt hashes, JWT in an httpOnly cookie |
| Admin panel | `client/src/pages/Admin.tsx`, `server/src/routes/admin.ts` |
| Terms and privacy | `/terms` and `/privacy`, written to match what the app actually stores (`client/src/pages/Legal.tsx`) |

## Play a friend (1v1 via link)

From the **Lobby**, the *Play a friend* card creates a live game:

1. Pick a time control (3+0 / 5+2 / 10+0 / 15+10 / unlimited) and your color.
2. Share the 6-character code or the **invite link** (`/play/<CODE>`).
3. Your friend opens the link — they're seated automatically and the game starts.

**Login is optional.** Anyone can open the lobby, create a game, or join via an
invite link as an anonymous guest (a stable per-browser guest id is generated
automatically). Signed-in users appear with their username; guests appear as
`Guest-XXXX`.

### Game API (session cookie **or** `X-Guest-Id` header)

| Method | Route | What it does |
| --- | --- | --- |
| `POST` | `/api/games` | Create a game → `{ code, color, timeMinutes, incrementSeconds }` |
| `POST` | `/api/games/:code/join` | Take the open seat (re-join safe) |
| `GET`  | `/api/games/:code/state` | Poll full state — moves, FEN, clocks, draw offers |
| `GET`  | `/api/games/:code/events` | Server-Sent Events channel: pushes state on every change, heartbeats every 20s |
| `POST` | `/api/games/:code/move` | Submit a move — **server-side turn, legality (chess.js) & clock enforcement**, server-side game-end detection |
| `POST` | `/api/games/:code/resign` | Resign |
| `POST` | `/api/games/:code/draw` | `{ action: "offer" \| "accept" \| "decline" }` |

Identity comes from the signed-in user's cookie or a per-browser guest id, and move
legality plus game end (checkmate / stalemate / draws / flag falls) are verified on
the server with `chess.js`. Live games are persisted through the same store layer as
everything else — MongoDB when `MONGODB_URI` is set, `server/data/games.json` otherwise.

## Play the bot

The bot is a **real chess engine written in Rust** (`bot/`), compiled to
WebAssembly and run inside a Web Worker so the UI never blocks. It uses
negamax alpha-beta search with a transposition table, quiescence search,
null-move pruning, killer/history move ordering and a tapered evaluation
(pawn structure, passed pawns, bishop pair, rook files, king safety, and an
exchange-simplification principle for winning positions). Five difficulty
levels from *Beginner* to *Max*, play as White or Black, live eval bar.

Finished and abandoned games are recorded through `POST /api/bot-games` — including
on tab close, via `navigator.sendBeacon` — and the admin panel reads them back.
See `bot/README.md` for the full engine write-up, the perft results and the native CLI.

## Accounts and guests

- **Sign up / sign in** with a username, email and password. Passwords are bcrypt
  hashes; the session is a 7-day JWT in an httpOnly, SameSite=Lax cookie (`secure`
  in production), so the token never touches page JavaScript. A `Bearer` header also
  works for scripted calls.
- **Brute-force protection:** 10 auth attempts per 10 minutes per IP.
- **Admin:** the first account that signs up with the username in `ADMIN_USERNAME`
  gets `isAdmin`. Further admins are promoted from the admin panel's Users table.
  Every `/api/admin` route re-checks the flag on the server.
- **Guests** play 1v1 and the bot without an account, identified by `X-Guest-Id`.

## Scripts

| Command              | What it does                                            |
| -------------------- | ------------------------------------------------------- |
| `npm run dev`        | Server + client together, both with hot reload          |
| `npm run dev:server` | Express API only, on port 3001                          |
| `npm run dev:client` | Vite dev server only, on port 5173                      |
| `npm run check`      | `tsc --noEmit` for server + client                      |
| `npm run build`      | Production build of the client into `client/dist`       |
| `npm start`          | Start the API server (`tsx server/src/index.ts`)        |

`npm start` runs the API; it does not serve the client. The client is a static
bundle — in production it is hosted separately and `/api/*` is rewritten to the API
host (see `render.yaml`).

## Stack rationale (and deviations from the brief)

| Requirement | Chosen | Why |
| --- | --- | --- |
| React | **React 19 + Vite** | Vite is the default CRA replacement — faster dev server and first-class Tailwind v4 support. |
| Styling | **Tailwind CSS v4** | Zero-config via the official Vite plugin. |
| Animation | **Framer Motion** + **react-intersection-observer** | `whileInView` / `useInView` give scroll-triggered reveals with proper staggering; plain CSS would need manual JS for the same feel. |
| Backend | **Node + Express** | Straightforward REST API for auth and games. |
| Auth | **JWT + bcrypt** (`jsonwebtoken`, `bcryptjs`) | Stateless, well-understood, no session store needed. The token rides an httpOnly cookie rather than localStorage. |
| Database | **MongoDB** (official driver), **JSON files as fallback** | `MONGODB_URI` set → Mongo collections (`users`, `games`, `botGames`, `auditEntries`); unset → the original file-backed stores, so local dev needs no database. The switch lives in one file, `server/src/stores/index.ts`, and both sides expose the same async methods, so routes never change. |
| Routing | **React Router v7** | Spec requirement, matches the multi-page structure. |
| State | **React Context** | Auth state only — Redux/Zustand would be overkill at this size. |
| Board / bot | **`chess.js` + `react-chessboard` + the Rust engine** | Legal move logic and drag-and-drop board come from battle-tested libs; the opponent is the engine in `bot/`, not a random-move placeholder. |

### Note on "32 pieces"

Movement rules are per **piece type**, not per instance — a pawn on a2 moves exactly
like a pawn on h7. Showing all 32 pieces would render 32 identical diagrams, so
Chessify shows **6 cards** (Pawn, Knight, Bishop, Rook, Queen, King). Happy to switch
to 32 individual cards (White/Black × all 8 pawns, etc.) if that's really wanted.

## Project structure

```
chessify/
├── client/                     React 19 + Vite + Tailwind v4 + Framer Motion
│   ├── src/
│   │   ├── lib/pieces.ts       piece data + movement → diagram squares
│   │   ├── engine/             WASM engine wrapper + Web Worker (+ pkg/ build output)
│   │   ├── components/         BoardDiagram, BoardPreview, PieceCard, Navbar, ScrollReveal, …
│   │   ├── context/AuthContext.tsx
│   │   └── pages/              Home, Login, Lobby, Training, Bot, Play, Admin, Legal
│   └── vite.config.ts          `@` alias + /api proxy to port 3001
├── server/                     Express + JWT + bcrypt
│   └── src/
│       ├── index.ts            app wiring, security headers, route mounts
│       ├── middleware/auth.ts  requireAuth, requireAdmin, identifyPlayer (user or guest)
│       ├── routes/             auth, games, botGames, admin
│       ├── stores/index.ts     Mongo ↔ JSON store switch
│       ├── db.ts / gameStore.ts / botGameStore.ts / auditLog.ts   JSON stores
│       ├── mongo.ts            shared MongoClient
│       ├── migrate-to-mongo.ts one-time JSON → Mongo migration
│       └── consoleLogs.ts      ring buffer behind the admin console view
├── bot/                        Rust engine: native CLI + WebAssembly (see bot/README.md)
├── render.yaml                 Render blueprint: API service + static client
└── ecosystem.config.cjs        PM2 config used for sandbox development
```

## API

Auth and health:

| Method | Route | Body / notes |
| ------ | ----- | ------------ |
| POST   | `/api/auth/signup` | `{ username, email, password }` → `{ user }` and sets the session cookie |
| POST   | `/api/auth/login`  | `{ identifier, password }` → `{ user }` and sets the session cookie |
| POST   | `/api/auth/logout` | Clears the session cookie |
| GET    | `/api/auth/me`     | Session cookie (or `Bearer`) → `{ user }` |
| GET    | `/api/health`      | Liveness check |

Bot games — records of finished human-vs-bot games (user or guest):

| Method | Route | Notes |
| ------ | ----- | ----- |
| POST   | `/api/bot-games` | Submit a finished or abandoned game; accepts JSON, or `text/plain` from `sendBeacon` |
| GET    | `/api/bot-games` | Your own games, paginated |
| GET    | `/api/bot-games/:id` | One of your games |

Admin (`requireAdmin` on the whole router):

| Method | Route | Notes |
| ------ | ----- | ----- |
| GET    | `/api/admin/stats` | Totals, bot games today, result and difficulty distribution, average game length |
| GET    | `/api/admin/users` | User table, searchable |
| PATCH  | `/api/admin/users/:id` | Promote / demote / edit a user |
| DELETE | `/api/admin/users/:id` | Delete a user |
| GET    | `/api/admin/bot-games` | Every bot game |
| GET    | `/api/admin/bot-games/:id` | One bot game in full |
| GET    | `/api/admin/1v1-games` | Live and finished friend games |
| POST   | `/api/admin/training-set` | Flatten every eval history into `server/data/training_set.json` |
| GET    | `/api/admin/export?format=json\|pgn` | Download all bot games as JSON or PGN |
| GET    | `/api/admin/audit` | Audit trail, filterable by action and actor |
| GET    | `/api/admin/console` | Captured server console output, filterable by level |

## Data and storage

`server/src/stores/index.ts` is the only place that decides where data lives:

| `MONGODB_URI` | Backend | Collections / files |
| --- | --- | --- |
| set | MongoDB (Atlas, or any URI) | `users`, `games`, `botGames`, `auditEntries` in the database named by `MONGODB_DB` (default `chessify`) |
| unset | File-backed JSON | `server/data/{db,games,botGames,audit}.json` |

The JSON stores are wrapped so callers always `await`, which lets the same routes run
against either backend. To carry existing local data into Mongo, run
`npx tsx src/migrate-to-mongo.ts` from `server/` — it is safe to re-run and skips
records that already exist.

## Configuration

| Variable | Default | Meaning |
| --- | --- | --- |
| `CHESSIFY_PORT` | `3001` | API port. Deliberately not `PORT`, so an ambient shell variable cannot hijack it |
| `JWT_SECRET` | `dev-secret-change-me` | Signs session JWTs. **Set a long random string in production** |
| `MONGODB_URI` | *(unset)* | Enables MongoDB. Unset means JSON files under `server/data/` |
| `MONGODB_DB` | `chessify` | Database name — the name inside the URI is ignored |
| `ADMIN_USERNAME` | `admin` | The first account to sign up with this username becomes an admin |

## Deploy

`render.yaml` describes both halves as a Render blueprint — New → Blueprint → pick
the repo → Apply:

1. **`chessify-api`** — Node service from `server/`, `npm install --include=dev`
   (because `tsx` is a devDependency), health check on `/api/health`. Set
   `MONGODB_URI` to your Atlas connection string; `JWT_SECRET` is generated.
2. **`chessify-web`** — static site from `client/`, built with Vite. `/api/*` is
   rewritten to the API service, everything else falls through to `index.html` so
   `/play/<CODE>` links survive a refresh. Hashed assets and `.wasm` are cached
   immutably.

Because the client is static and the API is separate, the browser must reach the API
through that rewrite — a client built without it will load and then fail every request.

`vercel.json` at the repo root is a leftover template from an earlier experiment
(it points at Next.js and example hosts) and is not used by this deployment.

## Roadmap ideas

- Timed training quizzes per piece.
- Dark theme.
- Openings explorer alongside the piece library.

## Honest limitations

- **Auth rate limiting is in-process.** One instance is protected; several want a
  shared store behind `express-rate-limit`.
- **No email verification and no password reset.** Both need an email provider.
- **1v1 live updates are Server-Sent Events** with a polling fallback; there are no
  websockets, and the game store is read per event.
- **The bot searches on the client.** On a slow phone the search budget buys fewer
  nodes than on a laptop, so the same level plays a little weaker.
- **The Vite proxy target is hardcoded** to port 3001 in `client/vite.config.ts`.
  `VITE_API_PROXY_TARGET` in `.env.example` is not read yet, so changing the API
  port for dev also means editing that file.
