# CloudWise

## Project overview
- Project: CloudWise
- Name: Kanav Gupta
- Roll number: 2026b01030015
- Problem chosen: 2 (CloudWise)
- Summary: Advises service model, deployment model and monthly cloud cost.

## System parameters
Set in `config.js`: target utilisation 70%, minimum 1 instance, scale-up delay 1 hour, 30-day month, and the ABES Cloud rate card.

## Technical architecture


| Layer | Runs on | Service model | Why |
|---|---|---|---|
| Frontend (Next.js pages) | Vercel | PaaS | We push code; Vercel builds and hosts it |
| Backend (API routes) | Vercel serverless functions | PaaS (serverless) | No server to manage, scales with requests |
| Database (Postgres) | Neon | PaaS (managed database) | Managed, free tier, scales to zero |
| Object storage | Not used | - | The problem does not need files |

The app keeps nothing in server memory or disk, so it is stateless.

## Proof of zero cost
Vercel Hobby, Neon Free and GitHub Free. No card was entered and no paid plan was started.

## Scaling to 800 users
Vercel runs more function instances as requests arrive. The likely first limit is the free database: its compute hours and the delay when it wakes from idle. Calculation needs no database, so it keeps working; only saving and loading scenarios would slow down. Caching saved scenarios would reduce database load.

## Setup and API
```
npm install
npm run dev
```
Environment variable (see `.env.example`): `DATABASE_URL`

| Endpoint | Purpose |
|---|---|
| `GET /health` | Roll number, problem and commit |
| `POST /api/estimate` | Workload JSON in, cost breakdown out |
| `POST /api/scenarios` | Save a scenario, returns `id` |
| `GET /api/scenarios` | List saved scenarios |

Example body for `POST /api/estimate`:
```json
{ "users": 100, "traffic": [5,5,5,5,5,10,30,80,200,300,320,280,200,260,300,250,180,100,60,50,40,20,10,5],
  "storageGb": 50, "transferGb": 100, "osControl": false, "onCampus": false }
```

Assumptions are listed on the `/how` page.

## Important links
- Live demo: https://cloud-hackathon-cloudwise-costadvis.vercel.app
- Health: https://cloud-hackathon-cloudwise-costadvis.vercel.app/health
- Demo video & architecture image (drive): https://drive.google.com/drive/folders/1mhUmnD8eRDaY141B5n2nnX--w_JQjgOC?usp=sharing

## Declaration
This is my own submission. AI was used to make this README and the architecture diagram.
