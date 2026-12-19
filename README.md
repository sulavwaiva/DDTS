# DDTS

DDTS (District Data Management System) is a full-stack application for viewing and managing Nepal district information. It includes district data, development projects, facilities, and citizen feedback, with separate citizen and administrator capabilities.

## Features

- Citizen signup and login
- JWT-authenticated sessions and password changes
- Interactive Nepal district map and district demographic data
- Project and facility browsing and administration
- Citizen feedback submission and feedback status management for admins
- Role-based access for administrative actions

## Technology

- **Frontend:** React, Vite, Chart.js, Leaflet, Lucide React
- **Backend:** Node.js, Express, MySQL (`mysql2`), JWT, bcrypt

## Repository Layout

```text
DDTS/
├── backend/
│   ├── config/          # Database configuration
│   ├── controllers/     # API handlers
│   ├── middleware/      # Authentication and role checks
│   ├── routes/          # API routes
│   └── server.js        # Express entry point
├── frontend/
│   ├── src/             # React application
│   └── public/
└── schema.sql           # Base MySQL schema
```

## Requirements

- Node.js and npm
- MySQL

## Database

Start MySQL, then import the provided base schema from the repository root:

```powershell
mysql -u root -p < schema.sql
```

The schema creates the `Dts` database and the initial `districts`, `users`, and `district_info` tables. The API also uses project, facility, and feedback-related tables, which must be present in the database for those features.

## Configure and Run the Backend

```powershell
cd backend
npm install
```

Create `backend/.env` with your local MySQL details and a private JWT signing secret:

```dotenv
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=your_mysql_password
DB_NAME=Dts
JWT_SECRET=replace_with_a_long_random_secret
PORT=3000
```

The backend defaults to `localhost`, MySQL user `root`, an empty password, database `ddms`, and port `3000` when settings are omitted. The included SQL schema uses database name `Dts`, so set `DB_NAME=Dts` unless you have configured a different database.

Start the API:

```powershell
node server.js
```

The API listens at `http://localhost:3000`.

## Configure and Run the Frontend

In another terminal:

```powershell
cd frontend
npm install
npm run dev
```

Open the local URL printed by Vite, typically `http://localhost:5173`. The frontend currently requests the API at `http://localhost:3000/api`; update the API URL constants in `frontend/src` if your backend uses another address.

## API Overview

| Base path | Purpose | Access |
|---|---|---|
| `/api/auth` | Signup, login, and password changes | Public/authenticated |
| `/api/districts` | District list and detail data | Public |
| `/api/projects` | Project browsing and management | Reads public; changes admin-only |
| `/api/facilities` | Facility browsing and management | Reads public; changes admin-only |
| `/api/feedback` | Submit and view feedback | Authenticated; admin management |

## Frontend Scripts

Run these from `frontend/`:

```text
npm run dev       Start the Vite development server
npm run build     Build the production frontend into dist/
npm run preview   Preview the production build
npm run lint      Run ESLint
```

The backend does not currently define an npm start script; run it with `node server.js` from `backend/`.
