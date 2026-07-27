# Job Board Frontend (Vite + React + TS)

## Setup

```bash
cd frontend
npm install
echo "VITE_API_BASE=https://globaladvancedopc-assesment-2.onrender.com/api" > .env
npm run dev
```

## Deploy (Vercel)

Connect the **GlobalAdvancedOPC-Assesment** repo to Vercel and set:

- **Root Directory:** `frontend` (or leave blank — root `vercel.json` handles the monorepo)
- **Framework Preset:** Vite
- **Environment variable:** `VITE_API_BASE` = `https://globaladvancedopc-assesment-2.onrender.com/api`

Push to `main` on the monorepo to trigger a deploy.
