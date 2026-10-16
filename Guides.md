# Guides

The app has 45 guides in 8 areas. Each row links to the guide folder (its one-pager, `00_start_here`, and the notebooks the job runs) and the bundle that produces its runs. In the app, a guide lives at `/capability-guides/guides/<slug>`.

## Ingestion

| Guide | What it shows | Bundle |
|---|---|---|
| [Configuration-driven ingestion](https://github.com/pengbricks/pengbricks-app-capabilities-walkthrough/tree/main/reference/ingestion/guides/configuration-vs-code) | Separate provider-specific adapters from reusable control-plane services. | [`ingestion`](https://github.com/pengbricks/pengbricks-app-capabilities-walkthrough/tree/main/reference/ingestion) |
| [Reusable ingestion templates](https://github.com/pengbricks/pengbricks-app-capabilities-walkthrough/tree/main/reference/ingestion/guides/reusability-templatization) | Prove that a second source can be onboarded without rebuilding the framework. | [`ingestion`](https://github.com/pengbricks/pengbricks-app-capabilities-walkthrough/tree/main/reference/ingestion) |
| [Batch and streaming ingestion](https://github.com/pengbricks/pengbricks-app-capabilities-walkthrough/tree/main/reference/ingestion/guides/batch-real-time-ingestion) | Demonstrate priority batch and supported streaming ingestion patterns. | [`ingestion`](https://github.com/pengbricks/pengbricks-app-capabilities-walkthrough/tree/main/reference/ingestion) |
| [Feature preparation from source data](https://github.com/pengbricks/pengbricks-app-capabilities-walkthrough/tree/main/reference/ml-lifecycle/guides/data-ingestion-feature-preparation) | Create reproducible, governed model inputs from source data. | [`ml-lifecycle`](https://github.com/pengbricks/pengbricks-app-capabilities-walkthrough/tree/main/reference/ml-lifecycle) |
| [File format ingestion](https://github.com/pengbricks/pengbricks-app-capabilities-walkthrough/tree/main/reference/source-ingestion/guides/file-format-ingestion) | Land CSV, delimited text, Excel, JSON, and XML through one pipeline. | [`source-ingestion`](https://github.com/pengbricks/pengbricks-app-capabilities-walkthrough/tree/main/reference/source-ingestion) |
| [Authenticated REST API ingestion](https://github.com/pengbricks/pengbricks-app-capabilities-walkthrough/tree/main/reference/source-ingestion/guides/rest-api-ingestion) | Pull a paginated, authenticated API into Delta. | [`source-ingestion`](https://github.com/pengbricks/pengbricks-app-capabilities-walkthrough/tree/main/reference/source-ingestion) |
| [SFTP file retrieval](https://github.com/pengbricks/pengbricks-app-capabilities-walkthrough/tree/main/reference/source-ingestion/guides/sftp-ingestion) | Fetch files from an SFTP server and ingest them. | [`source-ingestion`](https://github.com/pengbricks/pengbricks-app-capabilities-walkthrough/tree/main/reference/source-ingestion) |
| [Multi-source pipeline](https://github.com/pengbricks/pengbricks-app-capabilities-walkthrough/tree/main/reference/source-ingestion/guides/multi-source-pipeline) | Combine database, file, and API sources in one pipeline. | [`source-ingestion`](https://github.com/pengbricks/pengbricks-app-capabilities-walkthrough/tree/main/reference/source-ingestion) |
| [Relational database extracts](https://github.com/pengbricks/pengbricks-app-capabilities-walkthrough/tree/main/reference/source-ingestion/guides/relational-db-ingestion) | Full extracts and custom SQL from a relational database. | [`source-ingestion`](https://github.com/pengbricks/pengbricks-app-capabilities-walkthrough/tree/main/reference/source-ingestion) |

## Data engineering

| Guide | What it shows | Bundle |
|---|---|---|
| [Transformation patterns](https://github.com/pengbricks/pengbricks-app-capabilities-walkthrough/tree/main/reference/data-engineering/guides/transformation-patterns) | Ten common ETL patterns as declarative SQL. | [`data-engineering`](https://github.com/pengbricks/pengbricks-app-capabilities-walkthrough/tree/main/reference/data-engineering) |
| [SCD and change capture](https://github.com/pengbricks/pengbricks-app-capabilities-walkthrough/tree/main/reference/data-engineering/guides/scd-change-capture) | SCD type 1, type 2, and change detection with Auto CDC. | [`data-engineering`](https://github.com/pengbricks/pengbricks-app-capabilities-walkthrough/tree/main/reference/data-engineering) |
| [Target loading and file outputs](https://github.com/pengbricks/pengbricks-app-capabilities-walkthrough/tree/main/reference/data-engineering/guides/target-loading-outputs) | Upsert to a target table and write CSV, Excel, and JSON files. | [`data-engineering`](https://github.com/pengbricks/pengbricks-app-capabilities-walkthrough/tree/main/reference/data-engineering) |
| [Orchestration patterns](https://github.com/pengbricks/pengbricks-app-capabilities-walkthrough/tree/main/reference/orchestration/guides/orchestration-patterns) | Chain, parallelize, schedule, retry, alert, and pause jobs. | [`orchestration`](https://github.com/pengbricks/pengbricks-app-capabilities-walkthrough/tree/main/reference/orchestration) |
| [Lineage and drift detection](https://github.com/pengbricks/pengbricks-app-capabilities-walkthrough/tree/main/reference/orchestration/guides/data-observability) | Trace lineage, catch schema drift, and flag data drift. | [`orchestration`](https://github.com/pengbricks/pengbricks-app-capabilities-walkthrough/tree/main/reference/orchestration) |

## Analysts

| Guide | What it shows | Bundle |
|---|---|---|
| [SQL and notebooks at scale](https://github.com/pengbricks/pengbricks-app-capabilities-walkthrough/tree/main/reference/analyst/guides/sql-notebook-analysis) | Explore with SQL, Python, and R notebooks, including large data. | [`analyst`](https://github.com/pengbricks/pengbricks-app-capabilities-walkthrough/tree/main/reference/analyst) |
| [Bring your own data](https://github.com/pengbricks/pengbricks-app-capabilities-walkthrough/tree/main/reference/analyst/guides/bring-your-own-data) | Upload a spreadsheet and join it to governed tables. | [`analyst`](https://github.com/pengbricks/pengbricks-app-capabilities-walkthrough/tree/main/reference/analyst) |
| [Connecting local tools](https://github.com/pengbricks/pengbricks-app-capabilities-walkthrough/tree/main/reference/analyst/guides/local-tool-connectivity) | Reach Databricks from Python, R, and statistics tools on a laptop. | [`analyst`](https://github.com/pengbricks/pengbricks-app-capabilities-walkthrough/tree/main/reference/analyst) |
| [No-code data preparation](https://github.com/pengbricks/pengbricks-app-capabilities-walkthrough/tree/main/reference/analyst/guides/no-code-data-prep) | Browse, filter, transform, and save flows without code. | [`analyst`](https://github.com/pengbricks/pengbricks-app-capabilities-walkthrough/tree/main/reference/analyst) |
| [Self-service extracts and subscriptions](https://github.com/pengbricks/pengbricks-app-capabilities-walkthrough/tree/main/reference/analyst/guides/self-service-extracts) | Subscribe to reports and export data to Excel or flat files. | [`analyst`](https://github.com/pengbricks/pengbricks-app-capabilities-walkthrough/tree/main/reference/analyst) |
| [Charts and dashboards in the platform](https://github.com/pengbricks/pengbricks-app-capabilities-walkthrough/tree/main/reference/analyst/guides/in-platform-visualization) | Chart in notebooks and publish an AI/BI dashboard. | [`analyst`](https://github.com/pengbricks/pengbricks-app-capabilities-walkthrough/tree/main/reference/analyst) |

## CI/CD and version control

| Guide | What it shows | Bundle |
|---|---|---|
| [Developer workflow in the IDE](https://github.com/pengbricks/pengbricks-app-capabilities-walkthrough/tree/main/reference/developer-experience/guides/ide-developer-experience) | Capture a representative author, debug, and test workflow. | [`developer-experience`](https://github.com/pengbricks/pengbricks-app-capabilities-walkthrough/tree/main/reference/developer-experience) |
| [GitHub-based CI/CD](https://github.com/pengbricks/pengbricks-app-capabilities-walkthrough/blob/main/docs/guides/github-cicd.md) | Promote one traceable release across development and test. | [`ingestion`](https://github.com/pengbricks/pengbricks-app-capabilities-walkthrough/tree/main/reference/ingestion) |
| [Data contract versioning](https://github.com/pengbricks/pengbricks-app-capabilities-walkthrough/tree/main/reference/versioning/guides/versioning) | Show compatible evolution and governed breaking-change handling. | [`versioning`](https://github.com/pengbricks/pengbricks-app-capabilities-walkthrough/tree/main/reference/versioning) |
| [Pipeline operations](https://github.com/pengbricks/pengbricks-app-capabilities-walkthrough/tree/main/reference/ingestion/guides/dataops) | Exercise day-two controls across isolated environments. | [`ingestion`](https://github.com/pengbricks/pengbricks-app-capabilities-walkthrough/tree/main/reference/ingestion) |

## Governance and monitoring

| Guide | What it shows | Bundle |
|---|---|---|
| [Automated data documentation](https://github.com/pengbricks/pengbricks-app-capabilities-walkthrough/tree/main/reference/documentation/guides/documentation-generation) | Generate governed technical and usage documentation from platform metadata. | [`documentation`](https://github.com/pengbricks/pengbricks-app-capabilities-walkthrough/tree/main/reference/documentation) |
| [Platform observability](https://github.com/pengbricks/pengbricks-app-capabilities-walkthrough/tree/main/reference/monitoring/guides/monitoring) | Unify operational, usage, cost, and audit signals. | [`monitoring`](https://github.com/pengbricks/pengbricks-app-capabilities-walkthrough/tree/main/reference/monitoring) |
| [Support and recovery](https://github.com/pengbricks/pengbricks-app-capabilities-walkthrough/tree/main/reference/platform-ops/guides/operational-support) | Exercise support ownership and a representative recovery path. | [`platform-ops`](https://github.com/pengbricks/pengbricks-app-capabilities-walkthrough/tree/main/reference/platform-ops) |
| [Governed data sharing](https://github.com/pengbricks/pengbricks-app-capabilities-walkthrough/tree/main/reference/open-data/guides/data-sharing) | Exercise governed sharing, entitlement, and revocation. | [`open-data`](https://github.com/pengbricks/pengbricks-app-capabilities-walkthrough/tree/main/reference/open-data) |
| [Workspace and account administration](https://github.com/pengbricks/pengbricks-app-capabilities-walkthrough/tree/main/reference/platform-ops/guides/platform-administration) | Walk through the core enterprise administration operating model. | [`platform-ops`](https://github.com/pengbricks/pengbricks-app-capabilities-walkthrough/tree/main/reference/platform-ops) |
| [Access management](https://github.com/pengbricks/pengbricks-app-capabilities-walkthrough/tree/main/reference/governance/guides/access-management) | Groups, environments, object permissions, and service principals. | [`governance`](https://github.com/pengbricks/pengbricks-app-capabilities-walkthrough/tree/main/reference/governance) |
| [Row and column security](https://github.com/pengbricks/pengbricks-app-capabilities-walkthrough/tree/main/reference/governance/guides/row-column-security) | Mask columns and filter rows by user, then test the policies. | [`governance`](https://github.com/pengbricks/pengbricks-app-capabilities-walkthrough/tree/main/reference/governance) |
| [Compute and capacity management](https://github.com/pengbricks/pengbricks-app-capabilities-walkthrough/tree/main/reference/governance/guides/compute-capacity-management) | Size, scale, isolate, pause, and monitor compute. | [`governance`](https://github.com/pengbricks/pengbricks-app-capabilities-walkthrough/tree/main/reference/governance) |
| [Cost tracking and chargeback](https://github.com/pengbricks/pengbricks-app-capabilities-walkthrough/tree/main/reference/governance/guides/cost-chargeback) | Spend by product, team, and workload, with budgets and forecasts. | [`governance`](https://github.com/pengbricks/pengbricks-app-capabilities-walkthrough/tree/main/reference/governance) |

## Machine learning

| Guide | What it shows | Bundle |
|---|---|---|
| [Model release pipeline](https://github.com/pengbricks/pengbricks-app-capabilities-walkthrough/tree/main/reference/model-deployment/guides/model-deployment-cicd) | Release an approved model through an auditable automated path. | [`model-deployment`](https://github.com/pengbricks/pengbricks-app-capabilities-walkthrough/tree/main/reference/model-deployment) |
| [Training and bringing existing models](https://github.com/pengbricks/pengbricks-app-capabilities-walkthrough/tree/main/reference/ml-lifecycle/guides/model-training-compatibility) | Reproduce baseline model behavior in the target runtime. | [`ml-lifecycle`](https://github.com/pengbricks/pengbricks-app-capabilities-walkthrough/tree/main/reference/ml-lifecycle) |
| [Reproducible experiments](https://github.com/pengbricks/pengbricks-app-capabilities-walkthrough/tree/main/reference/ml-lifecycle/guides/experiment-tracking) | Replay a recorded experiment from tracked inputs. | [`ml-lifecycle`](https://github.com/pengbricks/pengbricks-app-capabilities-walkthrough/tree/main/reference/ml-lifecycle) |
| [Online model scoring](https://github.com/pengbricks/pengbricks-app-capabilities-walkthrough/tree/main/reference/realtime-scoring/guides/real-time-scoring) | Measure a secured online inference path under normal and failure conditions. | [`realtime-scoring`](https://github.com/pengbricks/pengbricks-app-capabilities-walkthrough/tree/main/reference/realtime-scoring) |
| [Model quality and drift](https://github.com/pengbricks/pengbricks-app-capabilities-walkthrough/tree/main/reference/ml-lifecycle/guides/model-performance-drift) | Detect a simulated breach and route action to the owner. | [`ml-lifecycle`](https://github.com/pengbricks/pengbricks-app-capabilities-walkthrough/tree/main/reference/ml-lifecycle) |

## AI and agents

| Guide | What it shows | Bundle |
|---|---|---|
| [Assistant user experience](https://github.com/pengbricks/pengbricks-app-capabilities-walkthrough/tree/main/reference/genie/guides/user-experience) | Observe representative users completing core discovery tasks. | [`genie`](https://github.com/pengbricks/pengbricks-app-capabilities-walkthrough/tree/main/reference/genie) |
| [Business terms and synonyms](https://github.com/pengbricks/pengbricks-app-capabilities-walkthrough/tree/main/reference/genie/guides/ontology) | Improve discovery through governed concepts and synonyms. | [`genie`](https://github.com/pengbricks/pengbricks-app-capabilities-walkthrough/tree/main/reference/genie) |
| [Agents, MCP, and model gateway](https://github.com/pengbricks/pengbricks-app-capabilities-walkthrough/tree/main/reference/agents/guides/agent-framework-support) | Evaluate governed MCP, A2A, and model-gateway operations end to end. | [`agents`](https://github.com/pengbricks/pengbricks-app-capabilities-walkthrough/tree/main/reference/agents) |
| [Building and shipping agents](https://github.com/pengbricks/pengbricks-app-capabilities-walkthrough/tree/main/reference/agents/guides/agent-build-deployment) | Document the full assistant build-to-operations lifecycle. | [`agents`](https://github.com/pengbricks/pengbricks-app-capabilities-walkthrough/tree/main/reference/agents) |

## General

| Guide | What it shows | Bundle |
|---|---|---|
| [Apache Iceberg interoperability](https://github.com/pengbricks/pengbricks-app-capabilities-walkthrough/tree/main/reference/open-data/guides/iceberg-support) | Validate governed Iceberg interoperability and table evolution. | [`open-data`](https://github.com/pengbricks/pengbricks-app-capabilities-walkthrough/tree/main/reference/open-data) |
| [Partner tool integrations](https://github.com/pengbricks/pengbricks-app-capabilities-walkthrough/tree/main/reference/open-data/guides/external-integrations) | Connect two priority tools through supported integration patterns. | [`open-data`](https://github.com/pengbricks/pengbricks-app-capabilities-walkthrough/tree/main/reference/open-data) |
| [Legacy workload migration](https://github.com/pengbricks/pengbricks-app-capabilities-walkthrough/tree/main/reference/legacy-conversion/guides/legacy-conversion) | Assess conversion coverage and the remaining human effort. | [`legacy-conversion`](https://github.com/pengbricks/pengbricks-app-capabilities-walkthrough/tree/main/reference/legacy-conversion) |
