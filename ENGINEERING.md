# Engineering notes: governing cloud changes

These projects explore one operating model: prevent avoidable changes, use
short-lived access, detect drift, govern remediation, and retain evidence of
what happened. The [repository diagram](#how-the-repos-fit-together) shows the intended integration; the
evidence below identifies the components exercised in live AWS accounts.

## A finding's path through the system

Consider an exposed resource reported to Security Hub. The remediation
orchestrator normalizes the finding, selects a policy, checks the circuit
breaker and resource exemptions, then either records a no-op or runs an SSM
playbook. Disruptive actions require approval. The ledger records the
decision and the scheduled exporter produces evidence for downstream review.

The policy lives outside the playbook so an operator can change the response
mode without editing remediation code. Dedicated member-account roles limit
where a playbook can act. The circuit breaker gives the operator a single
way to stop new actions during an incident.

[Pipeline and live playbook evidence](https://github.com/DustyStudy/aws-remediation-orchestrator/blob/main/docs/PROOF.md)
covers twelve runs, including seven playbooks, approval denial, timeout, delivery
recovery and cross-account execution. The
[case study](https://github.com/DustyStudy/aws-remediation-orchestrator/blob/main/docs/CASE-STUDY.md)
follows one finding through a failed approval delivery to exported evidence.
These results apply to the revision each run names, not to every later change.

## How the repos fit together

```mermaid
flowchart LR
  subgraph prevent["Prevent"]
    org["aws-org-guardrails<br/>org SCPs, permissions boundary,<br/>Bedrock and SageMaker guardrails"]
    lib["fedramp-terraform-library<br/>hardened baselines and auditors"]
  end
  subgraph detect["Detect"]
    prowler["prowler-aws-template<br/>org-wide CSPM scans"]
    wiz["wiz-cloud-config-rules<br/>custom Wiz CSPM rules"]
    sh["Security Hub findings"]
  end
  subgraph respond["Respond"]
    rem["aws-remediation-orchestrator<br/>governed auto-remediation"]
  end
  subgraph prove["Evidence"]
    grc["grc-evidence-automation<br/>tamper-evident control evidence"]
  end
  prevent --> detect --> respond
  sh --> rem
  respond --> prove
```

## What the live runs establish

The [live-run detail](#live-run-detail) lists, for each
system run in AWS, the revision tested, what ran in AWS, what only CI covers and what is
still open.

The collector and remediation exporter share related evidence formats. Each
report covers its own system. One finding has now been taken across the
trust-policy auditor, the owning repository and the evidence collector
([runbook](https://github.com/DustyStudy/fedramp-terraform-library/blob/main/docs/FINDING-TO-FIX.md));
a run across every project, including downstream ingestion, with an
independent second operator, is still to record.

## Verification summary

Each live result applies only to the revision it ran on. All runs except the IIS module's, which use GitHub's Windows runners, used my own AWS organizations: the commercial one, plus a GovCloud (US) test organization for the FedRAMP Terraform library, the organization guardrails, the evidence collector, the Wiz rules and the remediation orchestrator. None covers production use.

| System | Latest run and release | What it showed | Still open |
|---|---|---|---|
| [Remediation orchestrator](https://github.com/DustyStudy/aws-remediation-orchestrator/blob/main/docs/PROOF.md) | [v2.3.0](https://github.com/DustyStudy/aws-remediation-orchestrator/releases/tag/v2.3.0) (2026-12-23); runs 10 to 12 tested its code before the tag | IAM-signed approve, deny and timeout; six playbooks across a hub and two member accounts; approval recovery; a 500-finding burst under Lambda throttling (dry run); an approver role limited to one permission; the 2.2.0 fixes made after run 9; cost, about $2.70 a month plus $0.00025 per dry-run finding; the core checks and playbooks in GovCloud; the Wiz bridge with made-up payloads; patch now installing Windows updates | A real Wiz tenant; patching in waves; the Wiz bridge and patch now in GovCloud |
| [Organization guardrails](https://github.com/DustyStudy/aws-org-guardrails/blob/main/docs/PROOF.md) | GovCloud run 5 (2026-12-23), released in v0.7.0 | 69 of 69 GovCloud probes, including Bedrock API keys, and 6 read-backs; 19 of 19 checks on the three Lambda modules; 62 commercial probes across three runs; the opt-in backup-destruction SCP denied vault teardown | A signed-in account root user (the SCPs blocked creating its password); the cost guardrail and Claude gateway modules; the model allow-list on the `bedrock-mantle` endpoint; [listed exceptions](https://github.com/DustyStudy/aws-org-guardrails/blob/main/docs/PROOF.md#not-covered-by-these-runs) |
| [FedRAMP Terraform library](https://github.com/DustyStudy/fedramp-terraform-library/blob/main/docs/LIVE-PROOF.md) | GovCloud (2026-12-24), released in v5.1.0; commercial at v4.1.0 | All 25 modules in GovCloud, 145 of 145 checks passed, including blocked web attacks, a Fargate task with a logged ECS Exec session, Security Hub's NIST standard, cross-account trust and patching a real server; the run found and fixed two VPC endpoint bugs; 16 of 24 modules in commercial | The WAF IP reputation rule and four Windows CVE rules firing; `us-gov-east-1`; ECS Exec through the commercial endpoint defaults; [listed exceptions](https://github.com/DustyStudy/fedramp-terraform-library/blob/main/docs/LIVE-PROOF.md#later-run-aws-govcloud-gaps-closed) |
| [Evidence collector](https://github.com/DustyStudy/grc-evidence-automation/blob/main/docs/live-deployment-verification.md) | GovCloud run 9 (2026-12-24 to 25) on unreleased `main`, run 8 (2026-12-08) on the released v0.5.0; commercial runs 3 to 6 | Signed, chained runs passed pinned `verify`; Object Lock refused deletes; delete markers hiding a run were caught; the collector role was denied calls it must not make (20 in commercial, 16 in GovCloud); in GovCloud the schedule fired, the errors and missed-run alarms went off, and the HTTP sink delivered to a test endpoint | A real GRC vendor's API; a delegated Identity Center administrator; real findings from GuardDuty, Security Hub, Config or Inspector. Known limit: `verify` can't detect the newest run being purged outright, which only Object Lock prevents |
| [Wiz rules](https://github.com/DustyStudy/wiz-cloud-config-rules/blob/main/docs/GOVCLOUD-LIVE-TEST.md) | GovCloud (v0.4.0) and [commercial](https://github.com/DustyStudy/wiz-cloud-config-rules/blob/main/docs/COMMERCIAL-LIVE-TEST.md) (v0.4.1), 2026-12-07 | All 23 rules matched the expected result on live resources: 17 in GovCloud (194 results on real configurations, 148 with a non-compliant stack), the other 6 in a commercial stack (74 results) | A real Wiz tenant |
| [Prowler scan template](https://github.com/DustyStudy/prowler-aws-template/blob/main/docs/PROOF.md) | [v1.2.0](https://github.com/DustyStudy/prowler-aws-template/releases/tag/v1.2.0) (2026-12-02), commercial only | A four-account organization scanned from GitHub Actions through OIDC with no stored AWS keys and egress blocked; reports stored in S3 and emailed; a scan with triage passed on the v1.2.0 triage code | GovCloud; the post-quantum checks added on `main` since; access-log delivery; more than five accounts; a fresh setup from the setup guide |
| [IIS web application firewall module](https://github.com/DustyStudy/cs-iis-bouncer/blob/main/docs/testing.md#live-test-results) | [v0.5.2](https://github.com/DustyStudy/cs-iis-bouncer/releases/tag/v0.5.2) (2026-12-26), on GitHub's Windows runners, not in AWS | Real IIS with CrowdSec and the OWASP Core Rule Set on Windows Server 2022 and 2025: 214 of 214 pass/fail checks on each; the same test must pass on a tag before it is released. The v0.5.2 fixes themselves are covered by unit and script tests | URL Rewrite and ARR; a remote AppSec; several worker processes under load; code signing; [listed limits](https://github.com/DustyStudy/cs-iis-bouncer/blob/main/docs/limits.md) |

## Live-run detail

Each live result applies only to the revision it ran on. All runs used my
own AWS organizations: the commercial one, plus a GovCloud (US) test
organization. None covers production use.

| System | Revision tested live | What ran in AWS | CI only | Still open |
|---|---|---|---|---|
| [Remediation orchestrator](https://github.com/DustyStudy/aws-remediation-orchestrator/blob/main/docs/PROOF.md) | [`f2ac7c0`](https://github.com/DustyStudy/aws-remediation-orchestrator/commit/f2ac7c0001b7b985d01ef52d0712773537d100f3) (case study); 2.0.0, 2.0.1 and 2.1.0 (runs 6 to 8); the 2.2.0 candidate [`788a88c`](https://github.com/DustyStudy/aws-remediation-orchestrator/commit/788a88ca6a516ff8470ee5c767283d69ea27b169) (run 9, 2026-12-05); `main` after 2.2.0, [`2754835`](https://github.com/DustyStudy/aws-remediation-orchestrator/commit/2754835) (run 10, 2026-12-23); the run 10 code in GovCloud (run 11) and with four fixes (run 12), both 2026-12-23. Runs 10 to 12 came before the [v2.3.0](https://github.com/DustyStudy/aws-remediation-orchestrator/releases/tag/v2.3.0) tag, which adds one patch-now tag check covered by unit tests only | Approval recovery, playbooks in member accounts, execution time limit, and a 500-finding burst under Lambda throttling (dry run, no playbooks). Run 9: IAM-signed approve, deny and timeout, six playbooks across the hub and two member accounts, and the evidence export. Run 10: an approver role limited to the approval route, the 2.2.0 fixes made after run 9, the ledger entries for a timed-out execution of seven findings, and one finding per Security Hub event. Run 11: the same checks and the playbooks in GovCloud (`us-gov-west-1`), one hub and one member. Run 12: the Wiz bridge with made-up payloads, and patch now signing in from GitHub and installing Windows updates; it found four defects, all fixed | That patch now sends its wave size and error limit to Systems Manager | A real Wiz tenant; patching several servers in waves; the reviewer rule on the patch-now environment; the Wiz bridge and patch now in GovCloud; an Identity Center permission set as the approver; FIPS endpoints inside the Lambda functions; `us-gov-east-1` |
| [Organization guardrails](https://github.com/DustyStudy/aws-org-guardrails/blob/main/docs/PROOF.md) | v0.2.1 (run 1); runs 2 and 3 name no release (run 5 is in the summary above); GovCloud run 4 on [PR 67](https://github.com/DustyStudy/aws-org-guardrails/pull/67) (2026-12-07); released in [v0.6.0](https://github.com/DustyStudy/aws-org-guardrails/releases/tag/v0.6.0) | Commercial: 62 policy probes across three runs, plus Identity Center checks; the opt-in backup-destruction SCP, applied at the root (commit `9a99bc4` in a private org repo), denied two vault teardown calls on 2026-11-29 ([ROLLOUT.md](https://github.com/DustyStudy/aws-org-guardrails/blob/main/docs/ROLLOUT.md)). GovCloud (`us-gov-west-1`, FIPS endpoints): 61 of 61 probes and 6 read-backs matched across the baseline SCPs, the permissions boundary, five of the seven AI/ML SCPs and Identity Center. The first plan found that the permissions boundary module could not be planned in GovCloud, and the run showed that allowing only one GovCloud region denies Bedrock `us-gov.*` cross-region inference; the module bug is fixed | The `bedrock-mantle` model allow-list, the boundary's scoped-Allow change made after run 5, and v0.7.0 statements no run names | A signed-in account root user; Bedrock API keys and the Lambda detective and remediation modules in commercial AWS; customer managed policy attachments and group assignments in Identity Center; the cost guardrail and Claude gateway modules; a completed Bedrock model call in GovCloud; [listed exceptions](https://github.com/DustyStudy/aws-org-guardrails/blob/main/docs/PROOF.md#not-covered-by-these-runs) |
| [FedRAMP Terraform library](https://github.com/DustyStudy/fedramp-terraform-library/blob/main/docs/LIVE-PROOF.md) | v4.1.0 (latest commercial run; the 2026-12-24 GovCloud run is in the summary above); GovCloud run on [PR 125](https://github.com/DustyStudy/fedramp-terraform-library/pull/125) (2026-12-06), released in [v5.0.0](https://github.com/DustyStudy/fedramp-terraform-library/releases/tag/v5.0.0); earlier runs name no release | Commercial: 16 of 24 modules deployed and probed, plus the burst detector and AWS Backup expiring a recovery point under governance-mode Vault Lock in the v4.1.0 run. GovCloud (`us-gov-west-1`, FIPS endpoints): all 25 modules deployed and probed, 112 of 116 checks passed, the 4 misses explained; the run found two settings that showed a change on every plan and a GuardDuty setup-order bug, all fixed | The Moderate and High roots as a whole | The WAF IP reputation rule and four Windows CVE rules firing; `us-gov-east-1`; two stricter `member-dataplane` checks; the ECS Exec fix in commercial; the [modules not deployed in commercial](https://github.com/DustyStudy/fedramp-terraform-library/blob/main/docs/LIVE-PROOF.md#not-covered) |
| [Evidence collector](https://github.com/DustyStudy/grc-evidence-automation/blob/main/docs/live-deployment-verification.md) | [`df02dc4`](https://github.com/DustyStudy/grc-evidence-automation/commit/df02dc4d17a53a19993b2c1d6e948823f8c61826) (run 3) | 22 collectors with no errors, KMS manifest signing, the run hash chain, and pinned `verify` against real S3 and KMS, including tampered copies. Deleting the newest run went undetected in runs 2 and 3 (`verify` reported `OK: 2 run(s) verified`); S3 delete markers did show the deletion | The collector role's denials were simulated in this run (live in run 5) | See run 5 |
| [Evidence collector: delete-marker fix](https://github.com/DustyStudy/grc-evidence-automation/pull/62) | [`0a566bc`](https://github.com/DustyStudy/grc-evidence-automation/commit/0a566bcb3480fb2705945bea66f68c510824c659) ([run 4](https://github.com/DustyStudy/grc-evidence-automation/blob/main/docs/live-deployment-verification.md#run-4-2026-12-01-delete-markers-and-oidc-trusts-from-the-cli), CLI, unsigned) | In a versioned sandbox bucket, `verify s3://` passed three runs, then failed once the newest run was deleted with a plain `DeleteObject`, naming its delete marker | None | Lifecycle expiry; a version purged outright leaves no marker (in run 5, Object Lock refused deleting a retained version) |
| [Evidence collector: Lambda with Object Lock](https://github.com/DustyStudy/grc-evidence-automation/blob/main/docs/live-deployment-verification.md#run-5-2026-11-29-to-2026-12-02-the-lambda-stack-with-object-lock-the-schedule-and-two-accounts) | [`2e89830`](https://github.com/DustyStudy/grc-evidence-automation/commit/2e898300861f8b63de585e119c9e539b36857dc8) (run 5) | Two days on the daily schedule with a second account and Object Lock COMPLIANCE: 5 signed runs passed pinned `verify`; on a copy of three signed runs, delete markers hiding the newest or a middle run were caught; 20 calls the collector role must not make were denied as that role; separately, from a workstation, an SSO token refreshed over `oidc-fips`. The released missed-run alarm stayed `OK` and was replaced ([PR 68](https://github.com/DustyStudy/grc-evidence-automation/pull/68)) | Every run hidden, then a new chain (moto) | The HTTP sink (GovCloud: see runs 7 to 9) |
| [Evidence collector: OIDC drift to fix](https://github.com/DustyStudy/grc-evidence-automation/blob/main/docs/live-deployment-verification.md#run-6-2026-12-02-to-2026-12-03-oidc-drift-to-a-terraform-pr-to-signed-evidence) | [`126e4bc`](https://github.com/DustyStudy/grc-evidence-automation/commit/126e4bc0d94b6d933a3ace9a73e7d3e665d81133) and [`c17c473`](https://github.com/DustyStudy/grc-evidence-automation/commit/c17c473da6da8201e8c07981ff5964863febb413) (run 6, CLI) | From the CLI, a hand-widened OIDC trust became a ticket in a local ledger, a re-collect marked it a duplicate, and after a Terraform fix was applied from `main` the next run marked it resolved; a tampered evidence file was refused; 4 signed runs verified | Other OIDC rules and reopening | A signed or locked ticket ledger; a real repository's pipeline applying the fix |
| [Evidence collector: GovCloud](https://github.com/DustyStudy/grc-evidence-automation/blob/main/docs/live-deployment-verification.md#run-7-2026-12-07-aws-govcloud-us-the-cli-and-the-lambda-stack) | GovCloud run 7 on [PR 78](https://github.com/DustyStudy/grc-evidence-automation/pull/78) (2026-12-07) | GovCloud (`us-gov-west-1`, FIPS endpoints): the CLI in the management and a member account, then the Lambda stack with Object Lock COMPLIANCE and a second account through `reader_role`. Two signed, chained runs passed pinned `verify`; Object Lock refused deleting or shortening a locked version. The run found four bugs, all fixed: with no regions set, GovCloud credentials went to `us-east-1`; the CloudTrail check missed the organization trail in member accounts; the GovCloud root user, which can't hold MFA, was a critical finding; Identity Center errored in member accounts. The Terraform needed no change | The collector role's denials were simulated in this run (live in run 8) | See run 8. The fixes shipped in [v0.5.0](https://github.com/DustyStudy/grc-evidence-automation/releases/tag/v0.5.0) |
| [Evidence collector: v0.5.0 in GovCloud](https://github.com/DustyStudy/grc-evidence-automation/blob/main/docs/live-deployment-verification.md#run-8-2026-12-08-the-v050-release-in-govcloud) | [v0.5.0](https://github.com/DustyStudy/grc-evidence-automation/releases/tag/v0.5.0) (run 8, 2026-12-08) | The released CLI and Lambda zip on the run 7 stack: release-review fixes (one with an injected missing field), `us-gov-east-1` from the Lambda, 16 calls denied as the collector role, a pinned `verify` as an auditor role, a delete marker caught, the errors alarm, and HIGH findings on a test security group and bucket. The one scheduled run used the run 7 build | Handling of an unreadable or throttled organization trail and of a skipped plus empty Identity Center instance; the STS region fix in commercial | Delegated Identity Center administrator in GovCloud; log-archive account; findings from populated services. The missed-run alarm, HTTP sink and secret lookups ran in run 9 |
| [Evidence collector: HTTP sink and missed-run alarm in GovCloud](https://github.com/DustyStudy/grc-evidence-automation/blob/main/docs/live-deployment-verification.md#run-9-2026-12-24-to-2026-12-25-the-http-sink-secret-lookups-and-the-missed-run-alarm-in-govcloud) | [`c941267`](https://github.com/DustyStudy/grc-evidence-automation/commit/c941267) (run 9, unreleased `main`) | A new Lambda stack in one member account: delivery to a test HTTPS endpoint with bearer and OAuth2, a retry after 429, secrets from Secrets Manager and SSM; writes without `If-None-Match` denied; one scheduled run; the missed-run alarm 26 hours after the last run. Object Lock refused purging a locked manifest; after the newest run's lock expired, purging its manifest worked and `verify` could not detect it. Found: the missed-run alarm fires once on a new stack (documented) | The sink's redirect refusal (local server) | A real GRC vendor's API; the sink's failure paths over real TLS; a released build |
| [Wiz rules: GovCloud](https://github.com/DustyStudy/wiz-cloud-config-rules/blob/main/docs/GOVCLOUD-LIVE-TEST.md) | [PR 26](https://github.com/DustyStudy/wiz-cloud-config-rules/pull/26) (2026-12-07); released in [v0.4.0](https://github.com/DustyStudy/wiz-cloud-config-rules/releases/tag/v0.4.0) | GovCloud (`us-gov-west-1` and `us-gov-east-1`, FIPS endpoints), no Wiz tenant: 17 of the 23 Rego rules run with OPA, first against real configurations captured read-only from four accounts (194 results), then against a short-lived proof stack of non-compliant fixtures (148 results). Every result matched the expected one. The run found that a Classic ELB listener in its real API shape was skipped instead of failed, and two misleading fail messages, all fixed. It also showed that ML-DSA KMS keys can be created in GovCloud, and that API Gateway there refused the non-FIPS post-quantum TLS policy but accepted the FIPS one | 433 OPA tests; the Terraform module against a mocked Wiz provider | A real Wiz tenant (native types, Wiz's field names); ELB listeners, EC2 instances and Transfer servers (ruled out by the test organization's SCPs), RDS (cost) and CloudFront (no GovCloud endpoint) were run in a commercial account (next row) |
| [Wiz rules: commercial](https://github.com/DustyStudy/wiz-cloud-config-rules/blob/main/docs/COMMERCIAL-LIVE-TEST.md) | [PR 28](https://github.com/DustyStudy/wiz-cloud-config-rules/pull/28) (2026-12-07); released in [v0.4.1](https://github.com/DustyStudy/wiz-cloud-config-rules/releases/tag/v0.4.1) | Commercial (`us-east-1`, FIPS endpoints), no Wiz tenant: a short-lived proof stack of internal ALB, NLB and Classic ELB listeners, EC2 instances with and without IMDSv2, encrypted and unencrypted RDS, VPC-only Transfer servers and a CloudFront distribution, graded with OPA (74 results, every one as expected), then destroyed the same day. The release review behind v0.4.1 (Opus, then Codex) found 10 rule and capture gaps on malformed or merged inputs, all fixed or rejected with reasons, including CloudFront capture writing origin header values to disk | 454 OPA tests; the Terraform module against a mocked Wiz provider | A real Wiz tenant; a CloudFront pass case (no public hosted zone); ML-KEM KMS keys, which the Terraform AWS provider does not accept yet |
| [Prowler scan template](https://github.com/DustyStudy/prowler-aws-template/blob/main/docs/PROOF.md) | [`1eeaa61`](https://github.com/DustyStudy/prowler-aws-template/commit/1eeaa61) (2026-10-04); the v1.1.0 release candidate (2026-11-24); the v1.2.0 triage code in a private copy (2026-12-02, [release checklist](https://github.com/DustyStudy/prowler-aws-template/blob/main/RELEASE_CHECKLIST.md)) | Commercial, four accounts: discovery, four parallel scans through GitHub OIDC and role chaining, reports to S3, one SES email; on the v1.1.0 candidate, a KMS-encrypted versioned bucket and the scan workflow pinned in the role trust; on 2026-12-02, a scan with findings ranked by Jev and advised by Claude | Handling of unreadable reports and malformed baselines; the AWS provider bump made before v1.2.0 | GovCloud; the post-quantum checks; access-log delivery; queueing beyond five accounts; a fresh setup from the setup guide |

## Decisions exposed by deployment

The remediation runs found IAM resource-ARN mismatches and a DynamoDB
attribute-type error (Terraform coerced a `NULL` marker to the string
`"true"`) that static checks and unit tests had missed. The fix needed to
match the service's authorization and type behavior, then be verified at the
actual API boundary.

The evidence collector's first deployment hit a sandbox Lambda concurrency
quota. Making the reservation configurable preserved the production default
while allowing low-quota accounts to run the same module.

## Cost and operating limits

[Prowler's cost model](https://github.com/DustyStudy/prowler-aws-template/blob/main/docs/COST.md)
makes account count, region count, scan frequency and report retention explicit.
Those assumptions matter more than an unconditional low-cost claim.

The orchestrator's
[operating numbers](https://github.com/DustyStudy/aws-remediation-orchestrator/blob/main/docs/CASE-STUDY.md#operating-numbers)
record latency for one finding. In a
[500-finding burst](https://github.com/DustyStudy/aws-remediation-orchestrator/blob/main/docs/PROOF.md#run-7-2026-11-24-a-finding-burst-through-lambda-throttling),
Lambda throttled 2,155 invocations at a concurrency limit of 10, and all 500
executions succeeded within 82 seconds of the first import. Those findings were
dry run: the burst shows that none were lost, not that 500 remediations ran.

The orchestrator's
[cost](https://github.com/DustyStudy/aws-remediation-orchestrator/blob/main/docs/PROOF.md#cost)
is about $2.70 a month fixed, plus about $0.00025 for a dry-run finding and
$0.004 to $0.006 for a remediated one, at list prices.

Still to record: collection duration and cost for the evidence collector, at
stated account and resource counts.
