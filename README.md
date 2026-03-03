# LeadRadar

Automated local lead generation system.

## Quick Start

### 1. Backend

    cd backend
    cp .env.example .env   # fill in your keys
    npm install
    npm run dev

### 2. Frontend

    cd frontend
    echo "NEXT_PUBLIC_API_URL=http://localhost:4000" > .env.local
    npm install
    npm run dev

## API Keys Needed

- **GOOGLE_PLACES_API_KEY** - console.cloud.google.com (enable Places API)
- **OPENAI_API_KEY** - platform.openai.com/api-keys
- **DATABASE_URL** - neon.tech (free PostgreSQL, copy connection string)

## Test

    curl -X POST http://localhost:4000/search \
      -H "Content-Type: application/json" \
      -d '{ "query": "plumbers", "city": "Boca Raton", "limit": 5 }'

## Endpoints

| Method | Path | Description |
|---|---|---|
| POST | /search | Find leads + generate AI previews |
| GET | /leads | List all leads (filterable) |
| GET | /leads/:slug | Single lead + preview HTML |
| PATCH | /leads/:id/status | Update pipeline status |
| DELETE | /leads/:id | Remove lead |

## Status Flow

    new -> contacted -> interested -> closed
                                   -> rejected

## Frontend Routes

- **/** Dashboard with search, activity log, lead grid
- **/preview/[slug]** AI-generated landing page preview# leadgen
# leadgenerator
