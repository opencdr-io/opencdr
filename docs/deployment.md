# Deployment

This is the **source build** reference. For a guided installation use
[ocdr](https://opencdr.io/docs/) and choose [one account](https://opencdr.io/docs/start/one-account/)
or [multiple accounts](https://opencdr.io/docs/start/multiple-accounts/).
For a Core checkout, start with the [source setup checklist](setup.md).

## Prerequisites

- [Node.js](https://nodejs.org/) >= 18 and [Serverless Framework](https://www.serverless.com/) v4 (`npm install -g serverless`)
- Python 3.12 (matches `provider.runtime` in `serverless.yml`)
- Docker available during packaging. Serverless builds native Python dependencies inside the AWS Python 3.12 Linux image so a macOS/ARM virtualenv can never leak incompatible Mach-O modules into Lambda.
- AWS credentials for the target account (`aws configure`, or environment variables, or — for CI — the OIDC role below)
- `jq` (used by the rule-loading and integration-test scripts)
- [A logging CloudTrail trail](../README.md#cloudtrail-must-be-enabled) in the target account for CloudTrail rules. GuardDuty delivery is separate.
- Authenticate with Serverless Framework v4 before a source build. Check the [current terms](https://www.serverless.com/) for your organization.

- **Rule content**, if you'll be running `load_rules.sh`: `support_files/detection_rules` is a git submodule ([opencdr-io/opencdr-detection-rules](https://github.com/opencdr-io/opencdr-detection-rules)) — clone with `--recurse-submodules`, or run `git submodule update --init` after the fact.

## Manual deploy

Use [ocdr](https://github.com/opencdr-io/ocdr) to manage named installations.
If you deploy directly with Serverless, first check the active AWS profile,
account and Region. The following source build changes the selected AWS account.

```bash
npm install    # installs the locked Serverless build toolchain
serverless deploy --stage dev
```

Check the CloudFormation stack against the [release template](../serverless.yml).
Inspect its functions and event mappings, queues, tables, topics, API and
[monitoring resources](observability.md). Enabled features determine which
paths receive traffic. A completed stack does not confirm event delivery.

> **Production use follows a shared-responsibility model.** OpenCDR Core is
> production-ready with a secure baseline and optional hardened resource profile.
> The customer decides whether its threat model requires stronger API identity,
> networking, backups, retention, or promotion controls. These are deployment
> choices, not missing product features; see the [security shared-responsibility
> model](shared-responsibility.md).

Five deploy-time parameters are worth knowing about, all optional:

```bash
serverless deploy --stage dev \
  --param="alarmEmail=ops@example.com" \
  --param="alertEmail=security@example.com" \
  --param="xrayEnabled=false" \
  --param="archiveEnabled=false" \
  --param="securityProfile=hardened"
```

`alarmEmail` subscribes that address to infrastructure alarms (Lambda errors, DLQ depth) via the `AlarmsSnsTopic`. `alertEmail` subscribes to security detection alerts via the separate `AlertsSnsTopic`. Both default to unset. `xrayEnabled` and `archiveEnabled` default to `false` and are explicit opt-ins. Enabling archival activates the three DynamoDB-to-archiver event mappings; the managed archive resources remain idle while it is off. **DynamoDB TTL remains enabled and data from the disabled interval is not backfilled.** `securityProfile` defaults to `standard`; `hardened` adds reversible deletion protection, retain policies, and scoped DLQ use to OpenCDR-owned resources without changing API exposure or configuring customer account services. See [Observability](observability.md), [Data Archival](data-archival.md), and [Resource security profiles](security-profiles.md).

For an optional security-account [Fleet Manager](https://github.com/opencdr-io/opencdr-fleet-manager)
polling once per minute, increase `managementMonthlyRequestQuota` explicitly as
part of the agent deployment. The default remains 10,000 requests/month, which is
insufficient for that cadence. A deployment parameter such as
`--param="managementMonthlyRequestQuota=1000000"` provides headroom for small
configuration inventories; size it from measured polling requests and operator
activity. `/status` reports this quota and the deployed archive/X-Ray flags. These
fields describe deployed configuration, not proof of data delivery or AWS drift.

## What's automatic vs. what needs a one-time step

This is the general pattern worth internalizing, not just an observability-specific one:

| Automatic on every deploy | One-time manual step |
|---|---|
| All core Lambdas, tables/queues/topics, and the encrypted archive bucket; Firehose data flow is opt-in | Enabling CloudTrail (prerequisite, not part of the stack); deciding whether to enable archival before relying on TTL |
| The home account's IR role (`OpencdrIrRole`), wired to `responder` | Onboarding *additional* AWS accounts for cross-account IR — see [Incident Response](incident-response.md) |
| CloudWatch Dashboard, custom metrics, alarms, and opt-in X-Ray tracing | Alarm delivery destination (`alarmEmail` param, or the Slack SSM parameter); enable traces with `xrayEnabled=true` — see [Observability](observability.md) |
| Cost-allocation tags (`Project`/`Stage`) on every resource, monthly `CostBudget` alert | Enabling Cost Explorer and activating those tags as cost allocation tags in Billing preferences — see [Cost tracking](observability.md#cost-tracking) |
| The receiving side of cross-region event forwarding (`RegionForwarderRole`, bus policy) | Onboarding *additional regions* your account operates in — otherwise CloudTrail/GuardDuty activity outside the deployment region is silently missed. See [Cross-Region Event Forwarding](region-forwarding.md) |
| Stack termination protection (CI only — see below) | Subscribing to the alerts SNS topic if you want email delivery for security alerts too |
| Detection rule storage | Select and verify the [reviewed rule package](https://opencdr.io/docs/detection-packages/) or follow a separately managed legacy import |
| IAM-authorized management routes | Assign scoped permissions and confirm the connection identity. Check any existing legacy API-key clients before migration. |
| PITR/retain/versioning controls on the ingestion table and bucket | Classifying and protecting all remaining Core state, defining RPO/RTO, and proving restoration |

## CI/CD (GitHub Actions, OIDC)

Public CI validates changes without deploying to AWS. To deploy from your own workflow, configure it to assume the role for your repository and branch. See [OIDC setup](../ci-bootstrap/README.md).

## After deploying

1. Confirm the account, Region and stage returned by [Core status](management-contract.md).
2. Review [rule configuration and delivery](detection-rules.md) and
   [forwarding for additional Regions](region-forwarding.md).
3. Test an isolated [notification destination](notifications.md) if configured.
   [Operational alarms](observability.md) have a separate delivery path.
4. Check a known test event end to end. If it is missing, follow
   [Troubleshoot missing detections](https://opencdr.io/docs/troubleshoot/no-detections/).
5. Review the [production checklist](production-deployment.md) and
   [response permissions](https://opencdr.io/docs/respond/) before authorizing actions.

## Related pages

- [Architecture](architecture.md) — what actually gets provisioned
- [Security](security.md) — the IAM model behind the per-function roles and the OIDC deploy role
- [Observability](observability.md) — the dashboard/metrics/traces/alarms every deploy includes
- [`ci-bootstrap/README.md`](../ci-bootstrap/README.md) — OIDC role setup in full
- [`docs/stack-protection.md`](stack-protection.md) — termination protection and drift detection
- [Security shared-responsibility model](shared-responsibility.md) — authoritative OpenCDR/customer ownership boundary
- [Customer production deployment decisions](production-deployment.md) — optional authentication, recovery, and promotion guidance
- [Cross-Region Event Forwarding](region-forwarding.md) — onboarding additional regions
