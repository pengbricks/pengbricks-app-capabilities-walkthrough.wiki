# Deploying the app

Capability Atlas can run on its own or as a child app inside a Pengbricks wrapper.

## Standalone

The repository ships suffixed templates, so a wrapper never mistakes it for a second app:

```bash
cp app.yaml.standalone app.yaml
cp databricks.yml.standalone databricks.yml
databricks bundle validate --strict --target dev --profile <profile>
databricks bundle deploy --target dev --profile <profile>
```

Git ignores the copied `app.yaml` and `databricks.yml`. The root URL redirects to `/capability-guides/`. Pass `--var app_name=<name>` if the default name is taken in your workspace.

Then grant the app's service principal access to the jobs: deploy the [[reference bundles|Deploying the reference bundles]] with `--var app_service_principal=<application-id>`.

## Inside a Pengbricks wrapper

In a wrapper, the repository is a child app. It has no `app.yaml` or root `databricks.yml` of its own. The wrapper owns the single Databricks App, the deployment bundle, the external port, and the reverse proxy.

- `child-app.json` declares the runtime (Python), port, start command, health check, and routes (`/capability-guides` and `/api/capability-guides`).
- `single-child-wrapper.json` declares the export for a thin wrapper that hosts only this app.
- `client/runtime/` is the built front end the wrapper serves. Run `npm run build` after any front-end change and commit the result.

For run history, give the wrapper a `postgres` app resource and set the `CAPABILITY_GUIDES_LAKEBASE_*` variables (see [[Architecture]]). To let **Quick run** start jobs, deploy the reference bundles with the wrapper app's service principal.

## Checks

```bash
npm test
npm run test:python
npm run typecheck
npm run lint
npm run build
```
