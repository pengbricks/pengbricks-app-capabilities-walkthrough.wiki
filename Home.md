# Capability Atlas

Capability Atlas is a Databricks App with 45 hands-on guides to the Databricks platform: ingestion, data engineering, analyst workflows, CI/CD, governance, ML, and AI agents. Every guide is backed by real code that runs on Databricks.

Each guide has three parts:

1. **A visual walkthrough** that explains the pattern on screen, step by step.
2. **Runs you can open**: the guide page's **Run it** card links to the latest job run, the guide's workspace folder, its `00_start_here` notebook, and any pipeline. **Quick run** starts the job again from the app.
3. **Reference code**: a Declarative Automation Bundle under `reference/` that you can deploy to your own workspace. Each guide has its own folder of notebooks, which the job runs and which you can also run one at a time.

Most guides also have an on-screen visual walkthrough, key functions with hover descriptions, and links to the Databricks documentation.

The guides are general. They use generated sample data and aren't tied to any customer, provider, or dataset. To adapt one, write a new use-case spec and pass it as a parameter; you don't need to change the code.

## Pages

- [[Guides]]: every guide, grouped by area, with links to its one-pager and bundle
- [[Architecture]]: how the app finds jobs, records runs, and renders code
- [[Deploying the reference bundles]]: put the reference code and its runs in your workspace
- [[Deploying the app]]: run Capability Atlas standalone or inside a Pengbricks wrapper
- [[Adding a guide]]: the files a new guide needs, and the checks it must pass

## Quick start

```bash
git clone https://github.com/pengbricks/pengbricks-app-capabilities-walkthrough.git
cd pengbricks-app-capabilities-walkthrough
npm install
python -m pip install -r requirements.txt
npm run build:client
python -m server.app
```

Open `http://localhost:8000/capability-guides/`. Without a workspace connection, guides show their recorded runs instead of live ones.
