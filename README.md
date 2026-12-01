# CampusFix

A campus issue reporting and management application for students and administrators.

## Features

- Report and track campus maintenance issues
- Map and location views for reported issues
- Student and administrator dashboards
- Notifications, analytics, and duplicate issue detection
- Express API with SQLite-backed data

## Project structure

- `client/` — React and Vite frontend
- `server/` — Express and TypeScript API
- `data/` — local runtime database files are not included in this public repository
- `uploads/` — ignored by the project and not uploaded

## Run locally

Start the API:

```bash
cd server
npm install
npm run dev
```

Start the frontend in a second terminal:

```bash
cd client
npm install
npm run dev
```

Configure the server's environment variables before deployment. Do not commit real credentials or local user data.
