# Operator CLI migration

Install [ocdr from PyPI](https://pypi.org/project/ocdr/) in a **fresh Python
environment** using the [quickstart](../README.md#quickstart). The ocdr 0.16
distribution supplies both commands, `ocdr` and the compatibility alias
`opencdr-deploy`. Installing the old distribution alongside it can leave
conflicting files. Keep saved plans and configuration private.

After activating the new environment, use `ocdr --version` and `ocdr list` to
verify your tool and saved installations. Updating the CLI leaves the AWS
runtime unchanged. Check [version compatibility](https://opencdr.io/docs/reference/compatibility/)
before planning a deployment upgrade.

## Compatibility policy

- Direct Core script execution is deprecated as of 2026-10-28.
- The compatibility scripts remain functional through the current release line.
- Removal requires a separately announced major Core release and a migration
  note in both Core and `ocdr`.
- CI/development utilities such as `qa.py`, validation, dependency locking, and
  package verification remain Core-owned and are not deprecated.

## Command mapping

Set the selected installation once:

```bash
DEPLOY=(ocdr --deployment production)
```

| Previous Core command | Supported command |
|---|---|
| `opencdr-deploy --deployment <name> manage <args>` | `"${DEPLOY[@]}" manage <args>` |
| `opencdr-deploy --deployment <name> catalog load <args>` | `"${DEPLOY[@]}" catalog load <args>` |
| `python3 scripts/test_rules_local.py <args>` | `"${DEPLOY[@]}" test local <args>` |
| `opencdr-deploy --deployment <name> test deployed <args>` | `"${DEPLOY[@]}" test deployed <args>` |
| `opencdr-deploy --deployment <name> coverage regions <args>` | `"${DEPLOY[@]}" coverage regions <args>` |
| `opencdr-deploy --deployment <name> coverage accounts <args>` | `"${DEPLOY[@]}" coverage accounts <args>` |
| `opencdr-deploy --deployment <name> cost <args>` | `"${DEPLOY[@]}" cost <args>` |
| `python3 scripts/check_s3_ingestion.py <args>` | `"${DEPLOY[@]}" ingestion canary <args>` |

The deployer injects the selected stage, region, AWS profile, and expected
account guard. Explicit child arguments can still override stage or region when
the underlying workflow supports that. New source registrations use IAM and require the expected account ID.
Existing installations can retain legacy settings. Check
[authentication](api-reference.md#authentication) before migration.

The low-level `scripts list`, `scripts run`, and `api core-cli` deployer paths
also remain temporarily available as deprecated escape hatches.
