# CampusConnect

College event management system built with React, Flask, and MySQL.

## Requirements
- Node.js 18+
- Python 3.10+
- MySQL

## Setup
See the backend and frontend folders for the application source. Configure database settings in a local `backend/.env` file (do not commit secrets).

### Backend
```powershell
cd backend
py -m venv .venv
.venv\\Scripts\\python -m pip install -r requirements.txt
.venv\\Scripts\\python app.py
```

### Frontend
```powershell
cd frontend
npm install
npm run dev
```

Open http://localhost:5173.

## Database
The MySQL schema dump is in `database/campusconnect.sql`. Review it before importing; it may contain sample account data. The application expects a database named `campusconnect`.

## Security note
This project is configured for local development. Before deploying publicly, configure secure environment variables, HTTPS, secure cookies, and a production-grade server.
