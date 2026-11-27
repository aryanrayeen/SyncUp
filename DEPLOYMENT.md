# SyncUp - Deployment

SyncUp is deployed as two separate services:

| Part     | Host   | Config                      |
|----------|--------|-----------------------------|
| Frontend | Vercel | `vercel.json` (repo root)   |
| Backend  | Render | `render.yaml` (`backend/`)  |

## Frontend (Vercel)

`vercel.json` installs and builds only the `frontend/` app and serves `frontend/dist`
as a single-page app (every path rewrites to `index.html`).

The frontend talks to the Render backend directly, using `VITE_BACKEND_URL`
(see `frontend/.env.production`; the fallback is set in `frontend/src/lib/axios.js`).

**Do not add an `api/` folder at the repo root.** Vercel turns every file in it into a
serverless function, and the frontend-only install step does not install the backend's
dependencies, so the deployment breaks.

## Backend (Render)

Defined in `render.yaml`, with root directory `backend`. Set these environment variables
in the Render dashboard:

```
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
GEMINI_API_KEY=your_gemini_api_key
NODE_ENV=production
```

Allow the Vercel domain in the backend's CORS configuration so that cookies work.
