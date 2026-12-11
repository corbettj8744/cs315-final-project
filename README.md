# Gridiron Analytics

Gridiron Analytics is a CS 315 NFL statistics dashboard created by Josh
Corbett, Calin Ewing, Colin Cahill, and Braiden Elsea. It provides a React and
Vite frontend, a Python Flask REST API, and a PostgreSQL database hosted by
Supabase.

The database contains nflverse regular-season player totals for 2022, 2023,
and 2024. The application supports quarterbacks (QB), running backs (RB), wide
receivers (WR), and tight ends (TE). Users can browse and search players, view
passing, rushing, and receiving statistics, see passing leaders, and compare
two players from the same position.

## Application architecture

The data flow is:

1. The importer in `scripts/` downloads nflverse data.
2. The importer stores normalized season totals in PostgreSQL on Supabase.
3. The Flask backend validates API requests and queries PostgreSQL.
4. The React frontend calls the Flask API and displays the returned JSON.

Database creation and import instructions are in
[DATABASE_SETUP.md](DATABASE_SETUP.md). The schema is stored in
`supabase/migrations/`.

## Requirements

Local development requires:

- Python 3.12 or newer
- Node.js 22 or newer and npm
- A Supabase PostgreSQL connection string
- PowerShell or another terminal

## Local setup (PowerShell)

Run the following commands from the repository root:

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
if (-not (Test-Path .env)) { Copy-Item .env.example .env }
```

Open `.env` and replace its placeholder with the team's Supabase connection
string:

```dotenv
DATABASE_URL=your_supabase_postgresql_connection_string
```

The `.env` file contains confidential credentials. Do not commit it, include
it in a submission, or share it in screenshots. The tracked `.env.example`
file documents the required variable without exposing a password.

### Start the backend

From the repository root with the virtual environment activated, run:

```powershell
python backend/app.py
```

The local API runs at `http://127.0.0.1:5000/api`.

### Start the frontend

Keep the backend terminal open. In a second terminal, run:

```powershell
cd frontend
npm install
npm run dev
```

Open `http://localhost:5173` in a browser. When `VITE_API_BASE_URL` is not
set, the frontend uses `http://127.0.0.1:5000/api`.

To run the local frontend against the deployed backend instead, create
`frontend/.env.local` containing:

```dotenv
VITE_API_BASE_URL=https://cs315-final-project-pt3.vercel.app/api
```

Restart the Vite development server after creating or changing an environment
file. Values beginning with `VITE_` are embedded in the browser application,
so they must never contain passwords or other secrets.

## API endpoints

All current endpoints use HTTP GET and return JSON.

### Available seasons

```text
GET /api/seasons
```

Local example:

`http://127.0.0.1:5000/api/seasons`

A successful response lists the regular seasons currently stored in the
database.

### Players

```text
GET /api/players?position=POSITION&season=YEAR&search=NAME
```

- `position` supports `QB`, `RB`, `WR`, and `TE` and defaults to `QB`.
- `season` supports the imported seasons and defaults to `2024`.
- `search` is optional, ignores case, and matches part of a player's name.

Examples:

- `http://127.0.0.1:5000/api/players?position=QB&season=2024`
- `http://127.0.0.1:5000/api/players?position=RB&season=2023`
- `http://127.0.0.1:5000/api/players?position=WR&season=2022`
- `http://127.0.0.1:5000/api/players?position=TE&season=2024`
- `http://127.0.0.1:5000/api/players?position=QB&season=2024&search=Allen`

A successful response contains `count`, `position`, `season`, and `players`.
An unsupported position or invalid season value returns HTTP 400.

### Player comparison

```text
GET /api/compare?season=YEAR&player_ids=FIRST_ID,SECOND_ID
```

Use two `player_id` values returned by the players endpoint. Example:

`http://127.0.0.1:5000/api/compare?season=2024&player_ids=00-0033873,00-0034857`

The players must be different, belong to the same supported position, and
have statistics for the requested season. Invalid selections return HTTP 400.
Missing season records return HTTP 404. A successful response returns the two
player records in the order requested.

## Manual verification

After starting Flask, verify these items in a browser or Postman:

1. `/api/seasons` returns HTTP 200 and lists 2024, 2023, and 2022.
2. Each supported position returns player records for an imported season.
3. A partial, case-insensitive name search returns matching players.
4. A valid comparison returns two same-position players.
5. `position=K` and `season=abc` return HTTP 400 with JSON error messages.

If the frontend reports that it cannot load data, first open
`http://127.0.0.1:5000/api/seasons`. If that request fails, confirm that Flask
is running, `.env` contains `DATABASE_URL`, and the Python dependencies were
installed into the active virtual environment.

## Deployed application

- Frontend: <https://gridiron-analytics-frontend-three.vercel.app>
- Backend test: <https://cs315-final-project-pt3.vercel.app/api/seasons>
- Backend API base: `https://cs315-final-project-pt3.vercel.app/api`

The backend API base does not define a response at `/api` by itself. Use a
complete route such as `/api/seasons`, `/api/players`, or `/api/compare`.

## Deploying to Vercel

Deploy the repository as two Vercel projects from the same GitHub branch.

### Backend project

1. Import the repository and leave the Root Directory at `.`.
2. Use the Flask framework preset if Vercel does not detect Flask.
3. Add `DATABASE_URL` as a Secret environment variable for Production.
4. Set the intended Git branch under **Settings > Environments > Production >
   Branch Tracking**.
5. Deploy and verify `https://YOUR-BACKEND.vercel.app/api/seasons`.

Vercel loads `backend.app:app` using the entry point configured in
`pyproject.toml`. The Python dependencies are also declared in
`pyproject.toml` so Vercel installs Flask, Flask-Cors, psycopg, and
python-dotenv.

### Frontend project

1. Import the same repository into a second Vercel project.
2. Set the Root Directory to `frontend`.
3. Select the Vite framework preset.
4. Add `VITE_API_BASE_URL` as a Config environment variable with the value
   `https://YOUR-BACKEND.vercel.app/api`.
5. Set the same intended production branch under Branch Tracking.
6. Deploy the frontend.

The expected frontend settings are:

```text
Install Command: npm install
Build Command: npm run build
Output Directory: dist
```

Vite embeds `VITE_API_BASE_URL` during the build. Redeploy the frontend after
changing that variable. Share the frontend project's short production domain,
not a generated deployment-specific URL that may require Vercel
authentication.

## Current scope

The project currently provides regular-season data for 2022 through 2024 and
supports QB, RB, WR, and TE records. Defensive players, kickers, punters,
postseason statistics, and live game updates are outside the current scope.
