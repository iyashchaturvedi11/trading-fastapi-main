# Trading Dashboard

A full-stack mutual fund investment dashboard built with React, Vite, FastAPI, and SQLAlchemy. It displays investment performance, fund allocations, sector and stock breakdowns, market-cap distribution, and overlap analysis.

## Features

- Mutual fund investment summary
- Fund performance and return information
- Sector, stock, and market-cap allocation views
- Mutual fund overlap analysis
- Responsive dashboard interface
- FastAPI REST API
- Local SQLite database with optional external SQLAlchemy database support

## Tech Stack

### Frontend

- React 19
- Vite
- TypeScript
- Tailwind CSS
- TanStack Query
- Axios
- Recharts

### Backend

- Python
- FastAPI
- SQLAlchemy
- Uvicorn
- SQLite by default

## Project Structure

```text
.
|-- backend/
|   |-- app/
|   |   |-- database/
|   |   |-- dependencies/
|   |   |-- models/
|   |   |-- routers/
|   |   |-- schemas/
|   |   `-- services/
|   `-- requirements.txt
|-- frontend/
|   |-- src/
|   |   |-- components/
|   |   |-- hooks/
|   |   `-- api/
|   `-- package.json
|-- docker-compose.yml
`-- README.md
```

## Prerequisites

- Python 3.9 or later
- Node.js 18 or later
- npm

## Local Setup

### 1. Start the Backend

Open a terminal in the project root:

```powershell
cd backend
python -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python -m app.database.seed
python -m uvicorn app.main:app --reload --host 127.0.0.1 --port 8000
```

By default, the backend creates a local SQLite database at `backend/trading.db`.

To use another SQLAlchemy-compatible database, set `DATABASE_URL` before starting the backend:

```powershell
$env:DATABASE_URL="postgresql://user:password@host:5432/database"
python -m uvicorn app.main:app --reload --host 127.0.0.1 --port 8000
```

The backend will be available at:

- API: http://127.0.0.1:8000
- Swagger UI: http://127.0.0.1:8000/docs
- ReDoc: http://127.0.0.1:8000/redoc

### 2. Start the Frontend

Open a second terminal in the project root:

```powershell
cd frontend
npm install
npm run dev -- --host 127.0.0.1
```

The frontend will be available at http://127.0.0.1:3000.

The frontend uses `VITE_API_URL` when it is set. Otherwise, it connects to:

```text
http://localhost:8000/api
```

To override it, create `frontend/.env`:

```env
VITE_API_URL=http://localhost:8000/api
```

## API Endpoints

| Method | Endpoint | Description |
| --- | --- | --- |
| `GET` | `/` | API health check |
| `GET` | `/api/mutual-funds` | Get all mutual funds |
| `GET` | `/api/allocations/{fund_id}` | Get allocations for a fund |
| `GET` | `/api/overlaps` | Get mutual fund overlap data |

## Running with Docker

Docker Compose can start both services:

```powershell
docker compose up --build
```

The services are exposed at:

- Frontend: http://localhost:3000
- Backend: http://localhost:8000

Stop the containers with:

```powershell
docker compose down
```

## Production Build

Build the frontend:

```powershell
cd frontend
npm run build
```

The optimized static files are created in `frontend/dist`.

## Database Seeding

The seed script creates the database tables and inserts sample mutual fund, allocation, and overlap data:

```powershell
cd backend
python -m app.database.seed
```

Running the seed script again replaces the existing sample data.

## License

This project is available for personal and educational use.
