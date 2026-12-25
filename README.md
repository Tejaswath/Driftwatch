# DriftWatch

Checks whether new data still looks like the data a model was trained on, and opens a ticket when it doesn't.

## What it does

- **Makes test data.** Batches of made-up bank transactions in four scenarios: a stable salary, rising prices, more subscriptions, and a lower income.
- **Keeps a baseline.** One batch is the reference, with a small logistic regression model trained on it.
- **Checks each new batch twice.** Did the input data change? Did the model's scores change?
- **Gives each run a colour.** Green, yellow or red, shown on a dashboard with the history.
- **Reacts to red.** It creates a ticket and a GitHub issue. After three red runs in a row it asks an admin to approve retraining.

## How it works

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Tejaswath/Driftwatch/main/docs/how-it-works-dark.webp">
  <img src="https://raw.githubusercontent.com/Tejaswath/Driftwatch/main/docs/how-it-works-light.webp" width="820" alt="The steps: make a batch, work out 10 features, check whether the input changed (Evidently) and whether the scores changed (PSI), and mark the run green, yellow or red. Every run shows on the dashboard. A red one also creates a ticket and a GitHub issue.">
</picture>

A run gets the worse of the two colours:

| Check | Green | Yellow | Red |
| --- | --- | --- | --- |
| Input drift: share of features that changed | under 20% | 20% to 50% | 50% or more |
| Score drift: population stability index (PSI) | under 0.10 | 0.10 to 0.25 | 0.25 or more |

## Built with

| Part | Tools |
| --- | --- |
| Checks | Python, pandas, scikit-learn, [Evidently](https://www.evidentlyai.com/) |
| Runs on | GitHub Actions, started by hand |
| Data | Supabase: PostgreSQL and file storage |
| Dashboard | Next.js, TypeScript, Tailwind CSS, Recharts |

The browser can only read. Only GitHub Actions holds the key that writes to the database.

## Run it

You need Node 20, Python 3.11, your own fork of this repo and a free [Supabase](https://supabase.com) project.

1. In the Supabase SQL editor, run `supabase/schema.sql`, then `migration_v2.sql` and `migration_v3.sql`.
2. Copy `.env.example` to `.env.local` and fill it in. Add the GitHub Actions secrets listed in the same file.
3. Start the dashboard:

   ```bash
   npm install
   npm run dev
   ```

4. In the Actions tab of your fork, run `baseline_refresh`, `generate_batch` and `monitor_run`, in that order. Pick another scenario
   in `generate_batch` and run `monitor_run` again to see drift.

## Tests

```bash
npm run test                              # 7 tests for the dashboard
pip install -r scripts/requirements.txt
pytest tests/                             # 27 tests for the checks
```

## Status

The hosted dashboard is offline, because its free database no longer answers. The workflows are
switched off in this repo too, so run them in your own fork.

All data is made up. Reading real transactions from Nordea's open banking API was started in
`scripts/nordea_sync.py`, but the sign-in it needs isn't finished.
