# Core setup from source

For the guided path, start with [one account](https://opencdr.io/docs/start/one-account/)
or [multiple accounts](https://opencdr.io/docs/start/multiple-accounts/).
If you already installed Core, skip redeployment and
[verify the detection path](https://opencdr.io/docs/troubleshoot/no-detections/).

Use the following checklist only when building from a reviewed Core checkout.
Confirm the AWS profile, account, Region, stage and expected costs before
deploying. The Bash examples use `local-dev` as the saved installation name.
Run them in the same shell from the Core checkout.

## 1. Prerequisites

- [Node.js](https://nodejs.org/) >= 18, [Serverless Framework](https://www.serverless.com/) v4, Python 3.12 (matches `provider.runtime` in `serverless.yml`), and Docker for packaging Lambda-compatible Linux native dependencies
- Serverless Framework v4 authentication for source builds. Check [Deployment](deployment.md#prerequisites).
- AWS credentials for the target account (`aws configure`, environment variables, or CI's OIDC role — see step 10)
- `jq` (used by the rule-loading and integration-test scripts)
- For CloudTrail rules, [verify the trail and event routing](../README.md#cloudtrail-must-be-enabled).

**Terminal** — Install the [ocdr CLI](../README.md#quickstart) in a new
environment and stop after `ocdr --version`. Set `AWS_PROFILE` and
`EXPECTED_ACCOUNT_ID` to your authorized test profile and account ID.
Register your source checkout.

```bash
ocdr installations add local-dev --repository . --stage dev --region us-east-1 \
  --aws-profile "${AWS_PROFILE:?Set the intended AWS profile}" \
  --expected-account-id "${EXPECTED_ACCOUNT_ID:?Set the intended 12-digit account ID}"
DEPLOY=(ocdr --deployment local-dev)
```

## 2. Deploy the stack

```bash
"${DEPLOY[@]}" prepare
"${DEPLOY[@]}" deploy
```

Optional deploy-time parameters, all can be changed on a later redeploy:

```bash
"${DEPLOY[@]}" features set \
  alarmEmail=ops@example.com \
  alertEmail=security@example.com \
  monthlyBudgetUsd=50 \
  archiveEnabled=false \
  securityProfile=hardened --deploy
```

**AWS console** — In CloudFormation, confirm that the intended stack completed
successfully. Compare its Resources tab with the [template](../serverless.yml) for
your release and selected features. Check [runtime health](observability.md)
separately from stack creation.

Archival and X-Ray are opt-in; `archiveEnabled=true` activates the three DynamoDB event mappings while the pipeline resources remain managed but idle by default. DynamoDB TTL remains active, so records written while archival is off expire without an OpenCDR archive and are not backfilled. `securityProfile=hardened` adds reversible protection only to resources OpenCDR owns; see [Resource security profiles](security-profiles.md). Full detail: [Architecture](architecture.md), [Deployment](deployment.md), [Data Archival](data-archival.md).

## 3. Choose one rule source

For installer-managed deployments, follow [the reviewed package guide](https://opencdr.io/docs/detection-packages/).
Use `ocdr rules packages` to inspect a compatible release and `ocdr rules status`
to check the selected Core. A profile name alone does not confirm installation.

**Legacy source bootstrap only** — If this checkout uses the original submodule
catalog, initialize the pinned `support_files/detection_rules` submodule and run
`"${DEPLOY[@]}" catalog load --dry-run` first. Check the target and definitions
before using `"${DEPLOY[@]}" catalog load`. The original catalog has 24 signal
and 6 correlation rules. It is independent of the reviewed package catalog.
Never import both into the same rule set by default. See [Detection rules](detection-rules.md).

Reusable lists are intentionally not loaded with rule releases. Create only the lists your rules
reference, replacing example values with your own:

```bash
"${DEPLOY[@]}" manage lists create admin-users \
  --matcher exact --value-type iam_user \
  --description "Approved administrative users" \
  --values alice-admin break-glass-admin

"${DEPLOY[@]}" manage lists create corporate-networks \
  --matcher cidr --value-type cidr \
  --values 192.0.2.0/24 2001:db8:100::/48
```

The rules repository's [`lists/`](https://github.com/opencdr-io/opencdr-detection-rules/tree/main/lists)
folder contains examples for both matchers and every supported value type.

Keep response modules disarmed during tests. Confirm dry-run settings before
loading legacy rules. Review [response modules](incident-response.md#response-modules)
with the account owner before any live action.

## 4. Optional notifications

Run `ocdr notifications setup` on a compatible installer and runtime.
Select one destination, review the change and confirm delivery with
`ocdr notifications test`. See [Notifications](notifications.md) for
supported destinations, access and test side effects.

## 5. Set up alarm delivery (operational health, separate from security alerts)

`alarmEmail` in step 2 already covers this if you set it. Otherwise, a Slack option that needs no redeploy:

```bash
aws ssm put-parameter --name /opencdr-dev/ops-alerts/slack-webhook --type SecureString --value "<webhook-url>"
```

This is *ops* health (Lambda errors, queue depth) — distinct from the security detections step 4 configures. Full detail: [Observability](observability.md#alarms-exist-automatically--delivery-is-the-one-time-step).

## 6. Enable cost tracking

Two manual AWS-console steps, neither automatable via CloudFormation:

1. Enable Cost Explorer (Billing console → Cost Explorer).
2. Activate the `Project`/`Stage` tags as cost allocation tags (Billing console → Cost allocation tags) — takes up to 24h to start appearing.

```bash
"${DEPLOY[@]}" cost
```

Full detail: [Cost tracking](observability.md#cost-tracking).

## 7. Onboard additional regions — only if your account operates in more than one

Skip this for a genuinely single-region account. Otherwise, a fresh deploy is silently blind outside its deployment region:

```bash
"${DEPLOY[@]}" coverage regions --regions eu-west-1
```

Repeat per region, or pass a comma-separated list. Full detail, including exactly which signal rules are affected and why: [Cross-Region Event Forwarding](region-forwarding.md).

## 8. Review response permissions separately

For monitoring, leave response permissions unchanged. Cross-account incident
response requires separate authorization. Review [response roles](ir-role.md)
and [execution and rollback](https://opencdr.io/docs/respond/) with the account
owner before enabling actions. A Fleet observer connection only provides read access.

## 9. Repeat Core deployment for additional accounts

Use [Fleet and Core across multiple accounts](https://opencdr.io/docs/start/multiple-accounts/)
for organization rollout, or deploy a separate Core in each account.
[Connect Fleet](https://opencdr.io/docs/fleet/connect/) to the hosted Control
Plane when you want a workspace view. Check reporting for each account.

The previous central-ingestion workflow remains documented in [Org-Wide Account Forwarding](org-forwarding.md) for compatibility with existing installations, but is not recommended for new Core deployments.

## 10. Set up CI/CD — optional

Public CI validates changes without deploying to AWS. For your own pipeline,
review the [deployment role and OIDC trust](../ci-bootstrap/README.md) and
[deployment workflow](deployment.md#cicd-github-actions-oidc). Keep trust
limited to the intended source, repository and branch.

## 11. Verify each step of delivery

1. **Terminal** — Confirm that [rule evaluation](detection-rules.md#managing-a-guided-installation)
   matches a fictional event. A simulation cannot verify ingestion.
2. **AWS console** — In an isolated test account, select an authorized test event
   for an enabled rule. Confirm the account, event ID, time and Region at the source.
   Keep notifications isolated and response actions off.
3. **Core** — Find the matching detection. If Fleet is connected, check that
   Fleet collected the same detection. If the source event is missing downstream,
   [check the delivery path](https://opencdr.io/docs/troubleshoot/no-detections/).
4. Verify notification delivery separately with a test destination if needed.

## 12. Record customer production security decisions

OpenCDR Core is
production-ready within its documented boundary; it does not choose the customer's
identity boundary, network restriction, retention policy, recovery objectives, or
approval process.

For a production stage, review the [security shared-responsibility
model](shared-responsibility.md) and record whether the customer will implement,
accept, or mark as not applicable each environment-specific control. Examples
include:

- which IAM identities can access management routes and whether any legacy API access remains necessary.
- whether API Gateway needs principal, resource-policy, WAF, or private-network restrictions;
- whether each state class needs PITR, retention, or an accepted-loss decision;
- whether archive-bucket versioning or additional retention is appropriate;
- whether formal RPO/RTO and isolated restore exercises are required; and
- whether the customer's production process requires protected promotion of the exact staging artifact.

These controls belong to the AWS account owner/deployer because their correct
settings and costs depend on the customer's identities, network, legal retention,
recovery targets, and production account boundary. They are recommendations and
risk decisions, not unresolved OpenCDR defects.

## What this guide doesn't cover

- **Writing your own detection rules** beyond the selected package — see [opencdr-io/opencdr-detection-rules](https://github.com/opencdr-io/opencdr-detection-rules) for the schema.

## Related pages

- [Architecture](architecture.md) — what actually gets provisioned and why
- [Deployment](deployment.md) — the automatic-vs-manual breakdown this guide's steps are drawn from
- [Security](security.md) — the IAM model and known, deliberate limitations
- [Security shared-responsibility model](shared-responsibility.md) — authoritative OpenCDR/customer security boundary
- [Customer production deployment decisions](production-deployment.md) — optional controls, tradeoffs, and installation evidence
