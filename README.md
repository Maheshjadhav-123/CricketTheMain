# CricketPro

CricketPro is a full-stack cricket management and live-scoring application built with React, Express, and MongoDB. It manages teams, players, matches, tournaments, points tables, statistics, authentication, and ball-by-ball scoring.

## Technology Stack

| Area | Technology | Purpose |
|---|---|---|
| Frontend | React 18, React Router, Vite | Single-page application and routing |
| UI | Custom CSS, Lucide React | Responsive interface and icons |
| Charts | Recharts | Dashboards and analytics |
| API client | Axios | HTTP requests, JWT headers, error handling |
| Backend | Node.js, Express 5 | REST API |
| Database | MongoDB, Mongoose | Persistent application data |
| Authentication | JSON Web Tokens, bcryptjs | Login and password security |

## Application Features

### Administration

- Role-based access for `admin` and `user` accounts.
- First-account setup, login, registration, profile updates, and password changes.
- Admin-only create, update, and delete operations for teams, players, matches, and tournaments.
- Public `GET` endpoints allow application data and live match state to be read without a write token.

### Teams

- Create, edit, delete, search, and view teams.
- Store team name, short name, city, home ground, logo URL, and other team details.
- Team detail pages show the squad and related match information.
- Protect teams that participate in matches from accidental deletion.

### Players

- Create, edit, delete, search, and filter player records.
- Filter by team and role.
- Store personal, role, jersey, image, batting, bowling, and performance fields.
- Player statistics are calculated from ball-by-ball records rather than stored independently.

### Matches

- Schedule T20, ODI, and Test matches.
- Select teams, venue, date, time, match format, tournament, and innings-over limits.
- Filter and search matches by status, format, team, tournament, and date range.
- Prevent one team from being scheduled against itself.

### Live Scoring

- Start innings and choose the batting team.
- Record runs, extras, wickets, batter, non-striker, and bowler.
- Undo the last delivery or cancel an empty innings.
- End an innings, abandon a match, or complete a match result.
- Automatically switch batting teams, set targets, enforce innings limits, and derive match outcomes.

### Live Match Center

- View the current score, wickets, overs, run rate, required run rate, target, recent deliveries, and scorecard.
- Refresh match state every 4 seconds while the browser tab is visible.
- Automatically stop polling when the tab is hidden.

### Tournaments and Points

- Create tournaments and select participating teams.
- View tournament matches and a calculated points table.
- Award points, wins, ties, no-result points, losses, and net run rate.

### Analytics

- Highest run scorers and wicket takers.
- Highest individual scores and team totals.
- Best bowling figures, win percentages, and result distribution.
- Recharts-based performance visualizations.

## Project Structure

```text
CRICKETPRO/
├── package.json                 # Workspace-style root scripts
├── README.md                    # Project documentation
├── backend/
│   ├── app.js                   # Express middleware and route registration
│   ├── server.js                # Environment loading, database connection, server startup
│   ├── package.json             # Backend dependencies and scripts
│   ├── config/
│   │   └── db.js                # MongoDB connection
│   ├── controllers/
│   │   ├── authController.js    # Registration, login, profiles, and passwords
│   │   ├── matchController.js   # Match CRUD and validation
│   │   ├── playerController.js  # Player CRUD and queries
│   │   ├── scoringController.js # Live scoring and innings-summary endpoints
│   │   ├── statsController.js   # Dashboard and analytics responses
│   │   ├── teamController.js    # Team CRUD and dependency checks
│   │   └── tournamentController.js
│   ├── middleware/
│   │   ├── admin.js             # Administrator authorization
│   │   ├── auth.js              # JWT validation
│   │   ├── errorHandler.js      # Not-found and application error responses
│   │   └── rateLimit.js         # Login/register request limiter
│   ├── models/
│   │   ├── BallByBall.js        # One document per delivery
│   │   ├── Match.js             # Fixture, status, result, and team details
│   │   ├── Player.js            # Player profile and team assignment
│   │   ├── Score.js             # Recomputed innings summary
│   │   ├── Team.js              # Team information
│   │   ├── Tournament.js        # Tournament details and participants
│   │   └── User.js              # Account credentials and role
│   ├── routes/
│   │   └── index.js             # All REST route definitions
│   ├── services/
│   │   ├── cricketRules.js      # Pure scoring, extras, result, and over rules
│   │   ├── dbStats.js           # Dashboard and analytics database queries
│   │   ├── matchState.js        # Live match response contract
│   │   ├── matchViews.js        # Populated match relationships
│   │   ├── playerStats.js       # Player statistics derived from deliveries
│   │   ├── pointsTable.js       # Tournament ranking and net run rate
│   │   └── scoringService.js    # Database orchestration for live scoring
│   ├── seed/
│   │   ├── seed.js              # Demo data and administrator generator
│   │   └── simulator.js         # Match simulation utilities
│   ├── tests/
│   │   ├── cricketRules.test.js # Scoring-rule unit tests
│   │   └── matchState.test.js   # Match-state unit tests
│   └── utils/
│       ├── AppError.js          # Structured application errors
│       ├── helpers.js           # Shared async and validation helpers
│       └── token.js             # JWT creation helper
└── frontend/
    ├── index.html
    ├── package.json
    ├── vite.config.js           # Dev server and API proxy
    ├── vercel.json             # Static deployment configuration
    ├── public/
    │   └── favicon.svg
    └── src/
        ├── App.jsx              # Application route map
        ├── main.jsx             # React entry point and providers
        ├── index.css            # Global responsive styles
        ├── assets/
        │   └── Logo.jsx
        ├── components/          # Reusable cards, tables, forms, dialogs, charts
        ├── context/
        │   ├── AuthContext.jsx  # Session and user state
        │   └── ToastContext.jsx # Application notifications
        ├── hooks/
        │   ├── useFetch.js      # Request loading helper
        │   └── usePolling.js    # Visibility-aware polling helper
        ├── layouts/
        │   └── AppLayout.jsx    # Sidebar, mobile menu, and protected content
        ├── pages/
        │   ├── Dashboard.jsx    # Administrator dashboard
        │   ├── UserDashboard.jsx  # Authenticated user dashboard
        │   ├── Login.jsx
        │   ├── RegisterPage.jsx
        │   ├── Teams.jsx
        │   ├── TeamDetail.jsx
        │   ├── Players.jsx
        │   ├── PlayerDetail.jsx
        │   ├── Matches.jsx
        │   ├── MatchDetail.jsx
        │   ├── LiveScore.jsx
        │   ├── LiveCenter.jsx
        │   ├── Tournaments.jsx
        │   ├── TournamentDetail.jsx
        │   ├── PointsTable.jsx
        │   ├── Analytics.jsx
        │   ├── Settings.jsx
        │   └── NotFound.jsx
        ├── services/
        │   └── api.js           # Axios client and API methods
        └── utils/
            └── format.js        # Formatting helpers
```

## Important Implementation Concepts

### Ball-by-ball is the source of truth

`BallByBall` is the primary scoring record. A delivery stores runs off the bat, extra type and runs, ball legality, batter, bowler, dismissal, innings, sequence, and teams.

After every delivery or undo, `scoringService.js` recomputes the `Score` innings summary from the delivery collection. This keeps innings totals, wickets, overs, extras, player statistics, and scorecards synchronized.

### Overs and extras

- A wide or no-ball is not a legal delivery and is normally re-bowled.
- Six legal deliveries complete an over.
- Overs are stored as completed overs plus balls from `0` to `5`, not as decimal values.
- Runs from wides and no-balls are separated into extra runs and runs off the bat.
- Byes and leg byes are legal deliveries.
- Byes and leg byes are not charged to the bowler.

### Innings and match endings

T20 matches default to 20 overs, ODI matches to 50 overs, and Test matches have no automatic over limit. A match can override the default innings limit through `maxOvers`.

An innings ends when the over quota is reached, ten wickets are lost, the required target is reached, or an innings is ended manually. T20 and ODI matches use two innings. Test matches support up to four innings.

Match outcomes can be calculated as a win with runs or wickets, tie, draw, or no result. An undo can reopen a previously completed match.

### Authentication and authorization

- Passwords are hashed with bcryptjs using cost `12`.
- Login creates a signed JWT.
- The frontend stores only the token in `localStorage`; application data is loaded from MongoDB.
- `protect` validates JWT bearer tokens and resolves the current user.
- `adminOnly` restricts mutation operations to administrators.
- Invalid or expired sessions trigger logout/redirect behavior.

### API architecture

The request flow is:

```text
React page
  -> services/api.js
  -> Express route
  -> controller or scoring service
  -> Mongoose model
  -> MongoDB
```

Pure cricket rules are separated from database orchestration:

- `cricketRules.js`: calculations and normalization.
- `scoringService.js`: loading and saving Mongoose documents.
- `matchState.js`: response shape for the frontend.
- `playerStats.js`, `pointsTable.js`, and `dbStats.js`: derived statistics.

### Live updates

CricketPro uses database-backed polling instead of WebSockets. The Live Match Center calls the state endpoint every 4 seconds while the tab is visible. This provides consistent state, simple deployment, and no in-memory socket state.

### Data integrity

- A team cannot be the same as its own opponent.
- A batter and non-striker must be different players.
- Strike, non-strike, and dismissed players must belong to the batting team.
- A bowler must belong to the bowling team.
- A dismissed batter cannot bat again in the same innings.
- A bowler cannot bowl consecutive overs.
- Wicket kinds are restricted by delivery type.

## REST API Summary

API prefix: `/api`

| Area | Public operations | Protected operations |
|---|---|---|
| Authentication | `GET /auth/setup-status`, `POST /auth/register`, `POST /auth/login` | `GET /auth/me`, `PUT /auth/profile`, `PUT /auth/password` |
| Teams | `GET /teams`, `GET /teams/:id` | `POST /teams`, `PUT /teams/:id`, `DELETE /teams/:id` |
| Players | `GET /players`, `GET /players/:id` | `POST /players`, `PUT /players/:id`, `DELETE /players/:id` |
| Matches | `GET /matches`, `GET /matches/:id` | `POST /matches`, `PUT /matches/:id`, `DELETE /matches/:id` |
| Scoring | `GET /scoring/overview`, `GET /scoring/:matchId` | Start innings, score balls, undo, end innings, and end matches |
| Scores | `GET /scores`, `GET /scores/:id` | `DELETE /scores/:id` |
| Tournaments | `GET /tournaments`, `GET /tournaments/:id`, `GET /tournaments/:id/points` | `POST /tournaments`, `PUT /tournaments/:id`, `DELETE /tournaments/:id` |
| Statistics | `GET /stats/dashboard`, `GET /stats/analytics`, `GET /health` | None |

All protected requests use:

```http
Authorization: Bearer <jwt>
```

## Setup

### Prerequisites

- Node.js 18 or newer
- npm
- Local MongoDB or MongoDB Atlas

### 1. Install dependencies

From the project root:

```bash
npm run install:all
```

This installs both `backend` and `frontend` packages.

### 2. Configure the backend

```bash
cd backend
copy .env.example .env
```

Set `MONGODB_URI`, `JWT_SECRET`, and optional server values.

Generate a JWT secret:

```bash
node -e "console.log(require('crypto').randomBytes(48).toString('hex'))"
```

Backend environment variables:

| Variable | Purpose |
|---|---|
| `PORT` | Express port, default `5000` |
| `MONGODB_URI` | MongoDB connection string |
| `JWT_SECRET` | Secret used to sign and verify JWTs |
| `JWT_EXPIRES_IN` | Token lifetime, for example `8h` |
| `CLIENT_URL` | Comma-separated CORS origins |
| `SEED_ADMIN_*` | Demo administrator created by the seed script |

### 3. Seed demo data, optionally

```bash
npm run seed
```

The seed script creates demo teams, players, tournaments, matches, and an administrator. The default seed account is:

```text
Email: admin@cricketpro.local
Password: ChangeMe123
```

Change this password after your first login. The seed script refuses to run in production.

### 4. Start the backend

```bash
cd backend
npm run dev
```

API URL:

```text
http://localhost:5000
```

### 5. Start the frontend

In a second terminal:

```bash
cd frontend
npm run dev
```

Application URL:

```text
http://localhost:5173
```

During development, Vite proxies `/api` to `http://localhost:5000`. Set `VITE_PROXY_TARGET` if the backend uses another port.

For a production frontend, set `VITE_API_URL` to the full API URL, for example:

```text
VITE_API_URL=https://api.example.com/api
```

## Scripts

### Root

```bash
npm run install:all
npm run backend
npm run frontend
npm run seed
npm test
```

### Backend

```bash
cd backend
npm start
npm run dev
npm run seed
npm test
```

### Frontend

```bash
cd frontend
npm run dev
npm run build
npm run preview
```

## Testing

Backend tests use Node's built-in test runner:

```bash
cd backend
npm test
```

Current test suites cover cricket rules and match-state behavior:

- `backend/tests/cricketRules.test.js`
- `backend/tests/matchState.test.js`

Before a demo or release, manually verify team/player CRUD, match scheduling, live scoring, undo behavior, innings transitions, target calculation, points table updates, analytics, login/logout, and responsive navigation.

## Production Build

Build the frontend:

```bash
cd frontend
npm run build
```

The result is written to `frontend/dist`. Deploy it to a static host, configure `VITE_API_URL` before the build, and allow the frontend origin in the backend `CLIENT_URL` variable.

## Troubleshooting

### MongoDB connection failed

- Confirm MongoDB is running.
- Verify `MONGODB_URI`.
- For Atlas, add the current network address and confirm the database user credentials.

### JWT_SECRET is missing or too weak

Set a long random value in `backend/.env`. The server rejects placeholder or short secrets.

### Cannot reach the API

- Confirm the backend is running.
- Confirm `PORT` and the Vite proxy target match.
- Confirm `CLIENT_URL` includes `http://localhost:5173`.

### Login is temporarily blocked

Wait for the login rate limit window to expire or restart the backend to reset the in-memory limiter.

### Seed command fails

Check MongoDB connectivity and ensure `NODE_ENV` is not set to `production`. The seed script is explicitly destructive and removes existing cricket data before inserting demo data.
