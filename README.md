# Spring Statement personal calculator (retired)

The [Spring Statement 2026 page](https://policyengine.org/uk/spring-statement-2026) replaced this calculator in December 2026, and its old addresses forward there. The code stays here for reference: nothing deploys the backend any more.

## The calculator as it was

See how the Spring Statement policy changes affect your household's taxes and benefits compared to the Autumn Budget baseline.

## How it works

The calculator runs two [PolicyEngine UK](https://policyengine.org) microsimulations:

1. **Baseline** — Autumn Budget parameters (current law)
2. **Reform** — Spring Statement policy changes

The difference shows the per-program impact on your household: income tax, National Insurance, Universal Credit, child benefit, state pension, and council tax.

## Architecture

| Layer | Stack | Host |
|-------|-------|------|
| Frontend | React + D3 + Vite | Vercel |
| Backend | FastAPI + PolicyEngine UK | Modal |

## Local development

**Backend:**

```bash
conda activate python313
python -m uvicorn src.uk_budget_data.api:app --port 5002 --reload
```

**Frontend:**

```bash
VITE_API_URL=http://localhost:5002 npm run dev
```

## Deployment

- **Vercel** auto-deploys on push to `main`

Manual deploy:

```bash
modal deploy src/uk_budget_data/modal_app.py
```
