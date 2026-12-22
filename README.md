# OpenCDR Core

[![CI](https://github.com/opencdr-io/opencdr/actions/workflows/ci.yml/badge.svg)](https://github.com/opencdr-io/opencdr/actions/workflows/ci.yml)
![Coverage](coverage-badge.svg)
[![License: MPL 2.0](https://img.shields.io/badge/License-MPL_2.0-brightgreen.svg)](https://opensource.org/licenses/MPL-2.0)
[![Release](https://img.shields.io/github/v/release/opencdr-io/opencdr)](https://github.com/opencdr-io/opencdr/releases)
![Python 3.12](https://img.shields.io/badge/python-3.12-blue.svg)
[![CodeQL](https://github.com/opencdr-io/opencdr/actions/workflows/github-code-scanning/codeql/badge.svg)](https://github.com/opencdr-io/opencdr/security/code-scanning)

OpenCDR Core is an open-source, account-local Cloud Detection & Response data plane for AWS. One deployment protects one AWS account: it ingests CloudTrail and GuardDuty events, evaluates configurable rules, correlates activity, and delivers alerts with optional automated incident response. A home-region deployment plus lightweight regional collectors provides multi-region coverage without making detection depend on an organization-level service.

OpenCDR Core is production-ready within its documented product boundary. It
provides secure defaults and an optional reversible hardened profile for the
resources it deploys. Customer-specific identity, network, backup, retention,
regional-coverage, and production-promotion policies remain deployment-owner
decisions—not missing Core features. See the [security shared-responsibility
model](docs/shared-responsibility.md).

The deployed service and resource names remain `opencdr` for upgrade compatibility. See [OpenCDR Core](docs/core.md) for the product boundary and [Management contract](docs/management-contract.md) for the stable interface an optional fleet manager can use.

**[Start with one AWS account](https://opencdr.io/docs/start/one-account/)** ·
[Monitor multiple accounts](https://opencdr.io/docs/start/multiple-accounts/) ·
[Connect an existing Fleet Manager](https://opencdr.io/docs/fleet/connect/)

The [OpenCDR guides](https://opencdr.io/docs/) cover the operator journey.
See the [Core reference](docs/README.md) for architecture, configuration,
APIs and building from source.

---

## How It Works

```mermaid
%%{init: {"theme":"base","themeVariables":{"fontFamily":"\"Helvetica Neue\", Arial, sans-serif","lineColor":"#0a6849","edgeLabelBackground":"#e9ece9","primaryTextColor":"#18201d"}}}%%
flowchart LR
    EB["EventBridge<br/>CloudTrail · GuardDuty"]
    P["<b>processor</b><br/>detect"]
    AL["<b>alerter</b><br/>correlate"]
    PUB["<b>publisher</b><br/>fan out"]
    NOT["notify<br/>Slack · Jira · …"]
    ACT["respond<br/>automated IR"]

    EB --> P --> AL --> PUB
    PUB --> NOT
    PUB --> ACT

    classDef proc fill:#e2e6e3,stroke:#b8c1bc,stroke-width:1px,color:#18201d;
    classDef bound fill:#e9ece9,stroke:#0a6849,stroke-width:1.5px,color:#0a6849;
    class P,AL,PUB proc;
    class EB,NOT,ACT bound;
```

> **This is the 30-second view** — `signalWriter`, `responder`, `rollbackHandler`, and the archival/alarm paths are collapsed out. See the [full event-flow diagram](docs/architecture.md#data-flow) for the event path. Check [serverless.yml](serverless.yml) at your release tag for the actual function definitions.

A REST API lets you query signals, logs, and rules, and manage configuration at runtime.

---

## Prerequisites

Use Python 3.11 or newer for [ocdr](https://pypi.org/project/ocdr/), a terminal,
and an authorized AWS profile for the intended account and Region. Review
[permissions and data flows](https://opencdr.io/docs/security/access-and-data/)
and [supported versions](https://opencdr.io/docs/reference/compatibility/).
A deployment creates AWS resources and can incur charges. Building Core from
source has [additional prerequisites](docs/deployment.md#prerequisites).

<a id="cloudtrail-must-be-enabled"></a>

### Check the event sources

For rules that depend on CloudTrail, check that an active trail records the
required event category in the account and Region you want to monitor. Confirm
that the event can reach Core through EventBridge. GuardDuty findings use a
separate input. See [event sources by package](https://opencdr.io/docs/detection-packages/)
and [regional forwarding](docs/region-forwarding.md).

## Quickstart

**Terminal** — For a new installation, create a fresh environment (macOS,
Linux or WSL). Keep older `opencdr-deploy` installations separate. Preserve
existing plans and receipts when [migrating](docs/operator-cli-migration.md).

```bash
python3 -m venv "$HOME/.ocdr-cli"
. "$HOME/.ocdr-cli/bin/activate"
python -m pip install --upgrade ocdr
ocdr --version
```

1. **Terminal** — For one account, run `ocdr install core` and choose
   **One AWS account**. For multiple accounts in AWS Organizations, start
   with `ocdr install fleet` in the security account. Use `ocdr install`
   to resume a saved setup.
2. **Terminal** — Review the account, Region, stage and proposed AWS changes
   before approval. Review the [detection package](https://opencdr.io/docs/detection-packages/)
   for the event sources you collect. Keep response actions off for setup tests.
3. **Terminal** — Run `ocdr rules status` and select the intended installation.
   Check the installed rule and the latest evaluator report. To simulate a match
   without a real sign-in, follow [the rule test](docs/detection-rules.md#managing-a-guided-installation).
4. **AWS console and Core** — For a test event in an authorized test account,
   match its source ID, account, Region and time to a detection in Core.
   For a connected Fleet, confirm the same detection in the selected workspace.
   [Troubleshoot missing detections](https://opencdr.io/docs/troubleshoot/no-detections/)
   if registration or simulation succeeded but the event did not arrive.

## OpenCDR CLI & MCP Server

The `ocdr` package provides the guided installer and command line tools.
For MCP, check the [compatible runtime and setup instructions](https://opencdr.io/docs/integrate/mcp/)
before creating a separate environment. An existing MCP installation and a new
private installation can support different versions.

For source builds, see the [source setup checklist](docs/setup.md). For
permissions and recovery, read the [response guide](https://opencdr.io/docs/respond/).

---

## Running Tests

```bash
pip install -r requirements-dev.txt
python scripts/qa.py

# With coverage
pytest tests/ --cov=src --cov=scripts --cov-report=term-missing
```

The QA command runs the complete regression suite, including real-handler integration
journeys backed by emulated AWS services. Open `artifacts/qa/report.html` for results;
JUnit XML, JSON, and a run log are saved alongside it. Public CI runs pytest with coverage. To run just the new integration journeys:

```bash
python scripts/qa.py --integration-only
```

See [QA coverage and limitations](docs/qa.md) for what this verifies and how to add journeys.

Contributing a rule or code change? See [`CONTRIBUTING.md`](CONTRIBUTING.md).

---

## License

[MPL 2.0](LICENSE)

Engine-owned detection handling, audit and manual SIEM references: see the
[operator and acceptance guide](docs/detection-handling.md).

## Operational cases (P2 candidate)

The local candidate adds shared operational cases: Core owns standalone cases,
Fleet owns multi-account cases. Read `capabilities.operational_cases == "1.0.0"`
before using `/cases` (Core) or `/v1/cases` (Fleet). Create, edit, notes, verified
attachments, retained evidence, close/reopen and immutable history use IAM,
revision checks and stable request IDs. Cases track SIEM work; they do not run
investigations or change detection handling. Fleet requires explicit principal
account grants, even for administrators, and never fans out case reads to Core.

Use the [owner deployment/test and KPI guide](docs/operational-cases.md) for grants, Deploy commands,
limits, failure scenarios and remaining live/retention/migration gates. This
candidate is locally tested; it has not been deployed or publicly promoted.

P2 candidate: [case connector reports, active lookup and retained response outcomes](docs/case-connectors-and-outcomes.md)
includes deployment boundaries, manual negative tests and cost measurement points.
