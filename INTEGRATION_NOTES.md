# KAVACH Integrated Build

This build keeps the simulation/GIS/YOLO/ML application as the master project and adds SQLite authentication from the authentication donor.

## Run

### Backend
```powershell
cd backend
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
$env:AUTH_SECRET="replace-with-a-long-random-secret"
uvicorn predict:app --reload --host 0.0.0.0 --port 8000
```

### Frontend
```powershell
npm install
npm run dev
```

Open http://localhost:5173.

The first screen is the secure KAVACH login. Use **Create account** once to create a SQLite user, then sign in. The SQLite database is `backend/kavach_auth.db` and is intentionally ignored by Git.

Authentication uses an HttpOnly signed session cookie and PBKDF2-HMAC-SHA256 password hashing. GIS, simulation, YOLO, and risk endpoints are served by the same FastAPI backend and require the authenticated session where appropriate.
