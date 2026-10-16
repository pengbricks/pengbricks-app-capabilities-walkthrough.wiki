# Adding a guide

A guide is complete when it has a guide folder of notebooks, a job that runs them, and a successful run.

## 1. Write the reference code

Add it to an existing bundle under `reference/`, or create a new bundle.

- Use serverless compute only.
- Tag every job `capability_guide_job: <job-key>`. The app finds jobs by this tag.
- Write to `${var.schema}`, and don't declare a schema. If the table name could clash with another bundle's, add a bundle prefix.
- Put the guide in `reference/<bundle>/guides/<slug>/`:
  - `00_start_here.py` says what the guide shows, lists the notebooks in order, explains how to run them, and prints the current variables and links to the job and pipeline.
  - `01_<step>.py`, `02_<step>.py`, ... hold one notebook per job task, in Databricks source format. Keep shared or tested logic in `src/` and import it.
  - `pipeline/` holds pipeline source, if the guide has a pipeline. Follow the pipeline task with a notebook that inspects the output, and give that notebook a `run_pipeline` widget so it starts the pipeline itself when run by hand.
- Make every value a notebook reads a job-level parameter, with its default taken from a bundle variable. Read the values with `load_params(dbutils, "<job-key>", [...])` from `src/guide_params.py`, copied unchanged from `reference/_shared/`. Inside the job, the parameters fill the widgets. Run on its own, a blank widget takes the deployed job's default.
- When a notebook installs packages, put them in the bundle's `requirements.txt`. Install them with `%pip install -q -r ../../requirements.txt`, and make the next cell `dbutils.library.restartPython()`.
- Make every run safe to repeat: overwrite or `MERGE` sample and result tables, use fixed file names for landed files, and update named objects (Genie spaces, shares, groups) by name instead of creating new ones.
- Grant `${var.app_service_principal}` `CAN_RUN` in the bundle's top-level `permissions`.
- Keep the code public-safe: no workspace hosts, IDs, credentials, customer names, or home-directory paths.

Deploy it and run the job twice. Both runs must succeed, and the second must leave the sample tables' row counts unchanged. Then open `00_start_here` and one step notebook and Run all with blank widgets.

## 2. Write the one-pager

Add `reference/<bundle>/guides/<slug>/README.md`: what the guide shows, how to run it, the steps of the demo, the artifacts it produces, and its limits.

## 3. Register the guide

- `client/src/data/guides.ts`: slug, title, area, summary.
- `server/artifacts.json`: bundle, one-pager (the guide folder's `README.md`), code links (the notebooks), docs links, `highlights` (file and line range, plus notes), job keys, and `recordedRuns` with the run's URL.

## 4. Add a walkthrough (optional)

Add a data-driven walkthrough at `client/src/data/walkthroughs/<slug>.ts`, or a designed HTML page at `client/public/walkthroughs/<slug>.html`. `walkthroughs.test.ts` checks the diagram label lengths.

## 5. Build and check

```bash
npm run build          # also regenerates server/artifact_snippets.json
npm test
npm run test:python    # fails if a path in artifacts.json is missing or snippets are stale
npm run typecheck
npm run lint
```

Commit the rebuilt `client/runtime/` along with the source.
