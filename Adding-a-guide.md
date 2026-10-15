# Adding a guide

A guide is complete when it has a one-pager, reference code that deploys, and a successful run.

## 1. Write the reference code

Add it to an existing bundle under `reference/`, or create a new bundle.

- Use serverless compute only.
- Tag every job `capability_guide_job: <job-key>`. The app finds jobs by this tag.
- Write to `${var.schema}`, and don't declare a schema. If the table name could clash with another bundle's, add a bundle prefix.
- Make job and pipeline values parameters (catalog, schema, use case) instead of hard-coding them.
- Grant `${var.app_service_principal}` `CAN_RUN` in the bundle's top-level `permissions`.
- Keep the code public-safe: no workspace hosts, IDs, credentials, customer names, or home-directory paths.

Deploy it and run the job until it succeeds.

## 2. Write the one-pager

Add `reference/<bundle>/guides/<slug>.md`: what the guide shows, how to run it, the steps of the demo, the artifacts it produces, and its limits.

## 3. Register the guide

- `client/src/data/guides.ts`: slug, title, area, summary.
- `server/artifacts.json`: bundle, one-pager, code links, docs links, `highlights` (file and line range, plus notes), job keys, and `recordedRuns` with the run's URL.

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
