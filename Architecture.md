# Architecture

Capability Atlas is a React front end served by a FastAPI back end. It runs as a Databricks App, under the path `/capability-guides/`.

```
Browser ──> FastAPI (server/app.py)
              ├─ /capability-guides/...         React app (client/runtime build)
              └─ /api/capability-guides/...     artifacts, quick runs, Auto Loader drops
                     │
                     ├─ Jobs and Pipelines APIs  (as the app service principal)
                     └─ Lakebase Postgres        (run history, optional)
```

## Guide content

| What | Where |
|---|---|
| Guide titles, areas, and summaries | `client/src/data/guides.ts` |
| One-pagers, code links, docs links, key functions, job keys, recorded runs | `server/artifacts.json` |
| Data-driven visual walkthroughs | `client/src/data/walkthroughs/<slug>.ts` |
| Designed HTML walkthroughs | `client/public/walkthroughs/<slug>.html` |
| Reference code | `reference/<bundle>/` |

`scripts/build_artifact_snippets.py` runs before every client build. It reads the files and line ranges listed under `highlights` in `artifacts.json` and writes `server/artifact_snippets.json`, which holds the code excerpts, the function docstrings used for hover text, the Auto Loader samples, and each guide's last-updated date from Git. `npm run test:python` fails if that file is stale.

## Finding jobs and runs

The app never stores job IDs. Every job in `reference/` carries the tag `capability_guide_job: <job-key>`, and `artifacts.json` maps each guide to its job keys. When a guide page opens, the back end searches the workspace's jobs for those tags and lists their recent runs. The same code works in any workspace where the bundles are deployed.

If the app can't reach a workspace, for example when running locally, the guide shows the links under `recordedRuns` instead.

## Quick run

**Quick run** starts the guide's job as the app service principal. Each bundle grants that principal `CAN_MANAGE_RUN` through its `app_service_principal` variable. The back end only starts jobs that belong to the guide being viewed.

## Auto Loader drop

The batch and streaming ingestion guide lets you drop a sample event into the pipeline's landing volume and watch the pipeline update pick it up. The back end writes the file under `app-drops/` and starts a pipeline update.

## Run history

When these variables are set, the app records every quick run in a Lakebase Postgres table (`guide_runs`):

| Variable | Value |
|---|---|
| `CAPABILITY_GUIDES_LAKEBASE_ENDPOINT` | Endpoint resource path, usually `valueFrom: postgres` |
| `CAPABILITY_GUIDES_LAKEBASE_DATABASE` | Postgres database name (default `databricks_postgres`) |
| `CAPABILITY_GUIDES_LAKEBASE_SCHEMA` | Schema the app owns (default `capability_guides`) |

Without them, history comes straight from the Jobs API. Give each workspace its own database, so runs in one workspace never show up in another.
