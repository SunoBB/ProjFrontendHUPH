# frontend-react

React 19 + Vite frontend for Kong -> FastAPI controllers, with XuloProj workspace UI.

## Features
- React 19 + Vite
- React Router DOM navigation
- Login with form validation
- JWT auth (access token + refresh token)
- API service with structured error handling
- Auto token refresh when API returns 401
- Responsive XuloProj-style UI with pure CSS
- Clickable modules: dashboard overview, inventory/material management, API user data panel

## Run

```bash
cd frontend-react
cp .env.example .env
npm install
npm run dev
```

Open: `http://localhost:5173`

## Env
- `VITE_API_BASE_URL` (default: `http://localhost:8000/api/v1`)
