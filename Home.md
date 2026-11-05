Pick the part for what you are doing. The [README](https://github.com/Gooseankles/cirrus-watch/blob/main/README.md) has the tool list and the quick start.

## Using the dashboard

- [Using the dashboard](Using-the-dashboard): scan pages, accepting findings, monthly report, trends,
  compliance pages.
- [Tools](Scan-tools): what every scan checks.
- [Fixing Azure Monitor findings](Fixing-Azure-Monitor-findings): machines with no agent, broken alerts, full
  workspaces.

## Setting it up

- [Sign-in and roles](Sign-in-and-roles): local admin, SSO, roles, areas.
- [Permissions](Permissions): what each identity needs.
- [Customer tenants](Customer-tenants): scanning other organizations' tenants.
- [Notifications](Notifications): Teams, Slack, webhook or email.
- [Terraform module](https://github.com/Gooseankles/terraform-azurerm-ops-dashboard#readme): every input.

## Running it

- [Operations](Operations): upgrade, roll back, back up, rotate secrets, audit log, server load.
- [Troubleshooting](Troubleshooting): common problems by symptom.
- [Where data is kept](Where-data-is-kept).
- [Changelog](https://github.com/Gooseankles/cirrus-watch/blob/main/CHANGELOG.md), with the **Upgrading** steps.

## How it is built

- [High-level design](High-level-design): purpose, scope, building blocks, main choices, on one page.
- [Setup low-level design](Setup-low-level-design): what the Terraform module creates and how start-up, sign-in and a scan
  run step by step.
- [Architecture](Architecture): every part, with diagrams.
- [Decision records](Architecture-decision-records): why it is built this way.
- [Contributing](https://github.com/Gooseankles/cirrus-watch/blob/main/CONTRIBUTING.md): run locally, add a tool, what a change brings with it.
- [Security](https://github.com/Gooseankles/cirrus-watch/blob/main/SECURITY.md): reporting a problem, running it safely.
