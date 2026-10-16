# Deploying the reference bundles

Every folder under `reference/` is a Declarative Automation Bundle. The bundles run on serverless jobs, serverless Lakeflow Declarative Pipelines, and serverless SQL warehouses. See [`reference/README.md`](https://github.com/pengbricks/pengbricks-app-capabilities-walkthrough/blob/main/reference/README.md) for which bundle backs which guide.

## One shared schema

All bundles write to one schema: `capability_guides`. In development mode it is `dev_<user>_capability_guides`, and in the test target it is `test_capability_guides`. The `foundation` bundle owns the schema, so **deploy `foundation` first**. The other bundles don't declare schemas.

Where two bundles would otherwise create a table with the same name, the table carries a bundle prefix, for example `analyst_orders`, `gov_customers`, or `sharing_products`. Check the schema's existing tables before you add a new one. The access-management guide keeps two demo schemas of its own (`<base>_dev` and `<base>_prod`) on purpose.

## Variables

| Variable | Notes |
|---|---|
| `catalog` | Required. The catalog in your workspace. |
| `warehouse_id` | Required by bundles that run SQL or dashboards. |
| `app_service_principal` | Required. The application ID of the app's service principal, so **Quick run** can start the jobs. |
| `notification_email`, `alert_email` | Optional. Where job and alert notifications go. |

None of them have defaults, because they belong to the target workspace.

## Deploy and run

```bash
cd reference/foundation
databricks bundle deploy --target dev --profile <profile> \
  --var catalog=<catalog> --var app_service_principal=<application-id>

cd ../<bundle>
databricks bundle validate --strict --target dev --profile <profile> --var catalog=<catalog> ...
databricks bundle deploy --target dev --profile <profile> --var catalog=<catalog> ...
databricks bundle run <job-key> --target dev --profile <profile> --var catalog=<catalog> ...
```

Each workspace deploys its own copy, and runs, tables, and run history stay in that workspace.

**Deploying one checkout to two workspaces:** bundle state is cached locally by target, not by workspace. If you deploy the same folder to two workspaces with the same target, the second deploy reads the first workspace's state. Use a separate target per workspace, or deploy each workspace from its own copy of `reference/`.

## Guide folders and notebooks

Each guide deploys as a workspace folder, `<bundle files>/guides/<slug>/`. It holds `00_start_here`, then one numbered notebook per job task, plus `pipeline/` when the guide has a pipeline. The guide page's **Run it** card links to the folder and to `00_start_here`.

- **In the job:** the job's parameters fill each notebook's widgets.
- **On its own:** open any notebook and Run all. Blank widgets take the deployed job's parameter defaults, so deploy the bundle first. Type a value into a widget to override it for one run.
- **Pipelines:** the job runs the pipeline, then a notebook inspects the results. Run that notebook on its own and it starts the pipeline update itself.
- **Steps that depend on an earlier job task** compute the value directly when run on their own.
- Run standalone notebooks on serverless environment version 4 or later. Older environments ship an older Python and SDK.

## Reruns

Every job is safe to run again without clearing anything first. Sample and result tables keep their row counts on a rerun; only run-log, audit, and history tables grow. Landed files use fixed names, quarantine writes replace their own rows, and Genie spaces, shares, and groups are updated by name.

## Serving endpoints

The real-time scoring, agent, and model release guides create serving endpoints. Run the teardown job after the demo (`capability_guides_realtime_scoring_teardown`, `capability_guides_agent_teardown`). The model release bundle has no teardown, so delete its endpoint by hand:

```bash
databricks serving-endpoints delete capability-guides-model-dev --profile <profile>
```

## Privileges and resources outside the bundles

Some jobs create workspace objects that a bundle can't own, so the identity that runs them needs extra privileges:

| Guide | The job creates | The run identity needs |
|---|---|---|
| Workspace and account administration | The group `capability-guides-analysts`, the cluster policy `capability-guides-policy`, and the budget policy `capability-guides-budget` | Workspace admin |
| Access management | A reader group, if it doesn't already exist | Workspace admin |
| SFTP file retrieval | The secret scope and the secrets named in the use-case spec | Permission to create secret scopes |
| Relational database extracts, partner integrations | A Unity Catalog connection and foreign catalog over Lakebase | `CREATE CONNECTION` and `CREATE CATALOG` on the metastore, plus an existing Lakebase project, which is named in the bundle's use-case spec |
| Governed data sharing | A share and a recipient | `CREATE SHARE` and `CREATE RECIPIENT` on the metastore. Without them, the job records the share step as blocked and continues. |

`databricks bundle destroy` doesn't remove these objects. Delete them by hand when you tear a workspace down.
