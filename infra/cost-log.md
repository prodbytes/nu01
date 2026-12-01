# Cost log

What was done to the nu01 AWS account's cost, newest first: cost reviews,
the savings they found, and what came of each. Amounts are usage before
credits (credits cover nearly all of it, so the net is about $0). Detailed
reports stay out of git ([specs/cost-report.md](../specs/cost-report.md)).

A **cost review** is: daily cost per project over the last 7 days, the
expected monthly cost per project (7-day run-rate × days in the month, plus
monthly fixed fees such as hosted zones), and saving opportunities (idle or
orphaned resources, unused KMS keys, untagged spend, one-off spikes).

Status: **done**, **pending** (approved, not yet applied) or **deferred**
(not worth doing now, with the reason).

## 2026-11-30 / 2026-12-01: cost review, RC teardown

### Review

| Project | Avg/day, 11-23 to 11-29 | Expected/month |
|---|---|---|
| presence | $0.19 | ~$5.90 |
| tabcam | $0.11 | ~$4.90 (incl. 3 hosted zones) |
| nu01, grigri, uplink | ~$0 | ~$0.50 each (1 hosted zone) |
| untagged | $0.05 | ~$0.30, plus Bedrock |
| rbacr, home-assistant, tatyx, pokertour | ~$0 | ~$0 |
| **Total** | **$0.35** | **~$12.60** |

KMS keys ($1/month each) are about 70% of the steady cost. November's
$35.40 was mostly one day: $22.60 of untagged Bedrock usage on 11-13.
The two account budgets ($30 warning, $50 max) already exclude credits
and refunds, so they do fire on usage.

### Actions

| Status | Action | Saving/month |
|---|---|---|
| done | Deleted the 17 `tenancy=RC` stacks: grigri-rc-api, grigri-rc-web, nu01-rc-web, presence-rc-{auth-api, health, identity, ingest, payments, user-data, web}, rbacr-rc, rbacr-rc-artifacts, rbacr-rc-tables, tabcam-rc-old-domain, tabcam-rc-web, uplink-rc-acm-cert, uplink-rc-web. Emptied 3 buckets that blocked it: grigri's RC crag photos (the GA bucket has the same set), and rbacr's RC build artifacts and assets. CloudFormation scheduled the presence RC session-signing KMS key for deletion | ~$1 (KMS key); the rest was idle |
| done | Tagged the `tabs.cam` hosted zone `project=tabcam`, `tenancy=shared` | (attribution) |
| done | `nu01-monitor` stopped checking the 7 `rc.` endpoints, which kept its alarm in ALARM (#22) | — |
| pending | `nu01-dns`: remove the 10 `rc.` aliases left pointing at deleted distributions (#23, change set `drop-rc`) | — |
| pending | Delete the resources the RC stacks retained (`DeletionPolicy: Retain`): 10 `*-rc-*` S3 buckets (1.5 GB, mostly the versioned presence RC user-data bucket) and 14 `*-rc*` DynamoDB tables (204 items) | ~$0.05 |
| pending | Schedule deletion of KMS key `9fbb9d2e…` (presence RC Apple refresh tokens, never used since creation) | $1 |
| pending | Schedule deletion of KMS key `62a75c91…`: a duplicate TabCam sessions key, no alias, never used (`alias/tabcam-sessions` is the live one) | $1 |
| deferred | Merge the remaining subzones (grigri., tabscan., uplink., tabcam.nu01.com) into nu01.com: round 2 needs changes and GA deploys in the grigri, tabcam and uplink repositories (certificate validation moves zone), and their releases require an RC that no longer exists | $2 |
| deferred | Attribute Bedrock usage: calls come from `julio@nu01.com` and the `tabcam-ocr` role. Route tabcam-ocr through an application inference profile tagged `project=tabcam` | (attribution) |
| kept | RC IAM deploy roles, the `*-rc-app-boundary` policies and the 2 RC SSM parameters: free, and still referenced by the `*-github-deploy` stacks | — |

No idle EC2 instances, volumes, Elastic IPs, NAT gateways or RDS
databases.

## 2026-11-11: tagging and cleanup

Tagged 128 resources with `project` and `tenancy` by name prefix. Deleted
the orphaned `rds-pgsql-*` snapshots, stale log groups, and IAM users,
roles, key pairs and an ECR repository with no known owner. Added
`nu01-log-retention`, which caps every log group at 14 days (#20).
Left untagged on purpose: account defaults, AWS-managed KMS keys and
service-linked roles.
