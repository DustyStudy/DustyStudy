# Dustin Arrington

I build and test AWS defenses for credential misuse, privilege escalation, persistence, and resource hijacking.

I test rendered policies in CI and run selected controls in a four-account AWS organization. The project guides link to test results and deployment evidence.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/dustyarrington/)

## Start here

- [**Finding to fix: an over-broad GitHub OIDC role**](https://github.com/DustyStudy/fedramp-terraform-library/blob/main/docs/FINDING-TO-FIX.md): the read-only trust-policy auditor found a deploy role that any workflow file on `main` could assume, a router filed it as one issue in the owning private repository, and a Terraform fix pinned both CI roles to their workflow. In AWS the intended workflow kept its deploy and pull-request plan access, a different workflow file on `main` was refused both roles, and a KMS-signed record of the new trust verifies against the pinned key (passing only with my own accounts declared first-party). The first replay filed a duplicate issue, fixed in [fedramp-terraform-library #104](https://github.com/DustyStudy/fedramp-terraform-library/pull/104); the replay after the fix created nothing. Not yet shown: an independent approver (approvals came from my own second account, and the approval ruleset was added after the fix merged), and a signed record from before the fix. A live test then found a gap: a pull request that edited the pinned workflow ran it with the plan role, which made its 5 plan reads and was denied 12 sensitive calls but could still read the billing state (including alert emails), the account list, key policies and the repository's Actions secrets. That path is now closed. Plan and apply run only on `main`, in a GitHub environment that only `main` can use and that holds the secrets, and a pull request that edited the workflow got no secret, was refused both roles, and was refused the environment. Not checked: a repository admin can still bypass the environment's branch rule, and Dependabot, Codespaces and organization secrets were not tested. A [solo change-and-rollback rehearsal](https://github.com/DustyStudy/fedramp-terraform-library/blob/main/docs/FINDING-TO-FIX.md#8-change-and-rollback-rehearsal-solo-done-live) then applied one tag to a live resource and reverted it through the protected `main` workflow, with each step read back from AWS and a final plan showing no changes. Both approvals came from my own second account, and `main` applies straight after its plan, so the merge is the approval point.
- [**aws-remediation-orchestrator**](https://github.com/DustyStudy/aws-remediation-orchestrator): responds to Security Hub findings through policy, blast-radius limits and a human approval gate. [Case study: one finding from detection, through a failed approval delivery, to exported evidence](https://github.com/DustyStudy/aws-remediation-orchestrator/blob/main/docs/CASE-STUDY.md).
- [**aws-org-guardrails**](https://github.com/DustyStudy/aws-org-guardrails): applies organization-wide policies for IAM, logging, and AI workloads. [Rollout write-up: a conflict warning that had no owner, a break-glass role that existed in no member account, and an SCP detached from the org root for 55 seconds](https://github.com/DustyStudy/aws-org-guardrails/blob/main/docs/ROLLOUT.md). A narrower exception with an expiry was then tested in a one-account canary OU: all 18 DryRun probes matched, and it ended at its expiry with no edit to the SCP. That pattern is not in the production SCPs. [See the operations allowed and denied in a live sandbox OU](https://github.com/DustyStudy/aws-org-guardrails/blob/main/docs/PROOF.md).
- [**prowler-aws-template**](https://github.com/DustyStudy/prowler-aws-template): org-wide Prowler scans through GitHub Actions and OIDC, with optional triage of which new failed findings an analyst should look at first. [Triage design](https://github.com/DustyStudy/prowler-aws-template#new-findings-ranked-by-jev-optional): a Jev classifier ranks new checks by how directly an attacker could use them, and Claude gives the top 10 a verdict, a reason and a fix. Without an API key, or if the ranker fails, findings are listed by Prowler severity; retries are bounded, and a failed triage job is named in the email subject. [Triage evaluation](https://github.com/DustyStudy/prowler-aws-template/blob/main/docs/TRIAGE_EVAL.md): three runs on 56 synthetic findings had zero dangerous dismissals and zero obeyed prompt injections, and separate pattern checks put a review warning on 50 of 168 suggested fixes. A correct verdict and a safe fix are measured separately. The labels come from the same side as the prompt. The triage job succeeded on a live four-account scan, but Claude's verdicts and fixes have not been scored on real findings. [Cost model](https://github.com/DustyStudy/prowler-aws-template/blob/main/docs/COST.md) · [Scans in a real four-account organization](https://github.com/DustyStudy/prowler-aws-template/blob/main/docs/PROOF.md).

## What has been verified

Each live result applies only to the revision it ran on. All runs used my own AWS organizations: the commercial one, plus a GovCloud (US) test organization for the FedRAMP Terraform library. None covers production use.

| System | Revision tested live | What ran in AWS | CI only | Still open |
|---|---|---|---|---|
| [Remediation orchestrator](https://github.com/DustyStudy/aws-remediation-orchestrator/blob/main/docs/PROOF.md) | [`f2ac7c0`](https://github.com/DustyStudy/aws-remediation-orchestrator/commit/f2ac7c0001b7b985d01ef52d0712773537d100f3) (case study); 2.0.0, 2.0.1 and 2.1.0 (runs 6 to 8) | Approval recovery, playbooks in member accounts, execution time limit, and a 500-finding burst under Lambda throttling (dry run, no playbooks) | The 2.1.1 ledger entry for timed-out executions | Narrowly scoped approver, batches delivered by Security Hub, cost |
| [Organization guardrails](https://github.com/DustyStudy/aws-org-guardrails/blob/main/docs/PROOF.md) | v0.2.1 (run 1); runs 2 and 3 name no release | 62 policy probes across three runs, plus Identity Center checks; the opt-in backup-destruction SCP, applied at the root at `9a99bc4`, denied two vault teardown calls on 2026-11-29 ([ROLLOUT.md](https://github.com/DustyStudy/aws-org-guardrails/blob/main/docs/ROLLOUT.md)) | Releases v0.4.0 and v0.5.0 have no probe run in PROOF.md | Account root user, Bedrock API keys, customer managed policies in Identity Center |
| [FedRAMP Terraform library](https://github.com/DustyStudy/fedramp-terraform-library/blob/main/docs/LIVE-PROOF.md) | v4.1.0 (latest commercial run); GovCloud run on [PR 125](https://github.com/DustyStudy/fedramp-terraform-library/pull/125) (2026-12-06); earlier runs name no release | Commercial: 16 of 24 modules deployed and probed, plus the burst detector and AWS Backup expiring a recovery point under governance-mode Vault Lock in the v4.1.0 run. GovCloud (`us-gov-west-1`, FIPS endpoints): all 25 modules deployed and probed, 112 of 116 checks passed, the 4 misses explained; the run found two settings that showed a change on every plan and a GuardDuty setup-order bug, all fixed | The Moderate and High roots as a whole | Security Hub's NIST standard with AWS Config on; cross-account trust checks from the management account |
| [Evidence collector](https://github.com/DustyStudy/grc-evidence-automation/blob/main/docs/live-deployment-verification.md) | [`df02dc4`](https://github.com/DustyStudy/grc-evidence-automation/commit/df02dc4d17a53a19993b2c1d6e948823f8c61826) (run 3) | 22 collectors with no errors, KMS manifest signing, the run hash chain, and pinned `verify` against real S3 and KMS, including tampered copies. Deleting the newest run went undetected in runs 2 and 3 (`verify` reported `OK: 2 run(s) verified`); S3 delete markers did show the deletion | The collector role's denials were simulated in this run (live in run 5) | See run 5 |
| [Evidence collector: delete-marker fix](https://github.com/DustyStudy/grc-evidence-automation/pull/62) | [`0a566bc`](https://github.com/DustyStudy/grc-evidence-automation/commit/0a566bcb3480fb2705945bea66f68c510824c659) ([run 4](https://github.com/DustyStudy/grc-evidence-automation/blob/main/docs/live-deployment-verification.md#run-4-2026-12-01-delete-markers-and-oidc-trusts-from-the-cli), CLI, unsigned) | In a versioned sandbox bucket, `verify s3://` passed three runs, then failed once the newest run was deleted with a plain `DeleteObject`, naming its delete marker | None | Lifecycle expiry; a version purged outright leaves no marker (in run 5, Object Lock refused deleting a retained version) |
| [Evidence collector: Lambda with Object Lock](https://github.com/DustyStudy/grc-evidence-automation/blob/main/docs/live-deployment-verification.md#run-5-2026-11-29-to-2026-12-02-the-lambda-stack-with-object-lock-the-schedule-and-two-accounts) | [`2e89830`](https://github.com/DustyStudy/grc-evidence-automation/commit/2e898300861f8b63de585e119c9e539b36857dc8) (run 5) | Two days on the daily schedule with a second account and Object Lock COMPLIANCE: 5 signed runs passed pinned `verify`; on a copy of three signed runs, delete markers hiding the newest or a middle run were caught; 20 calls the collector role must not make were denied as that role; separately, from a workstation, an SSO token refreshed over `oidc-fips`. The released missed-run alarm stayed `OK` and was replaced ([PR 68](https://github.com/DustyStudy/grc-evidence-automation/pull/68)) | Every run hidden, then a new chain (moto) | GCP, GovCloud, the HTTP sink |
| [Evidence collector: OIDC drift to fix](https://github.com/DustyStudy/grc-evidence-automation/blob/main/docs/live-deployment-verification.md#run-6-2026-12-02-to-2026-12-03-oidc-drift-to-a-terraform-pr-to-signed-evidence) | [`126e4bc`](https://github.com/DustyStudy/grc-evidence-automation/commit/126e4bc0d94b6d933a3ace9a73e7d3e665d81133) and [`c17c473`](https://github.com/DustyStudy/grc-evidence-automation/commit/c17c473da6da8201e8c07981ff5964863febb413) (run 6, CLI) | From the CLI, a hand-widened OIDC trust became a ticket in a local ledger, a re-collect marked it a duplicate, and after a Terraform fix was applied from `main` the next run marked it resolved; a tampered evidence file was refused; 4 signed runs verified | Other OIDC rules and reopening | A signed or locked ticket ledger; a real repository's pipeline applying the fix |

## Threat-informed hardening

The [threat response log](THREAT-RESPONSE.md) maps AWS attack techniques to controls I added and the tests I ran. Each entry identifies the public evidence available, such as an incident report or a vulnerability disclosure, and notes where evidence is missing. A few examples:

| Technique | What I shipped |
|---|---|
| Traffic or signatures protected by classical public-key cryptography recorded now and decrypted or forged later, once that cryptography can be broken ("harvest now, decrypt later"; ATT&CK has no exact technique, and the capture step is closest to [T1040](https://attack.mitre.org/techniques/T1040/)) | Read-only Prowler checks, matching Wiz Rego rules and an opt-in detector for negotiated TLS, each grading key, certificate or TLS algorithms against NSA advisory PP-26-4956: [fedramp-terraform-library v5.0.0](https://github.com/DustyStudy/fedramp-terraform-library/releases/tag/v5.0.0); merged, not yet released: [prowler-aws-template #51](https://github.com/DustyStudy/prowler-aws-template/pull/51), [wiz-cloud-config-rules #25](https://github.com/DustyStudy/wiz-cloud-config-rules/pull/25) |
| GitHub Actions OIDC role with no `sub` condition, or a wildcard owner or repository name in `sub`, assumable by workflows in other repositories ([T1078.004](https://attack.mitre.org/techniques/T1078/004/)) | Privileged-access check that reports those trusts and lists every OIDC role's claim conditions: [grc-evidence-automation v0.3.0](https://github.com/DustyStudy/grc-evidence-automation/releases/tag/v0.3.0) |
| Session Manager preferences document changed to run commands in other users' sessions or to redirect session logging ([T1562.008](https://attack.mitre.org/techniques/T1562/008/)) | Opt-in SCP denying changes to `SSM-SessionManagerRunShell` except by listed roles: [aws-org-guardrails v0.4.0](https://github.com/DustyStudy/aws-org-guardrails/releases/tag/v0.4.0) |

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

## More projects

- [**ai-agent-security-toolkit**](https://github.com/DustyStudy/ai-agent-security-toolkit): prompt-injection fuzzer, tool-call sandbox with taint tracking, output validation and a tamper-evident audit log for LLM agents. [Llama 3.1 8B evaluation, v0.12.0 release candidate](https://github.com/DustyStudy/ai-agent-security-toolkit#measured-results): 177 of 498 cases succeeded against the model alone (35.5%), and 2 of 497 succeeded with the toolkit enabled (0.4%). In the 0.17.1 pre-release check, the gateway container in front of the same model let 0 of 140 attacks through, against 51 of 140 for the model alone.
- [**fedramp-terraform-library**](https://github.com/DustyStudy/fedramp-terraform-library): hardened AWS account baseline modules and read-only auditors, with plan-time tests of the rendered IAM and bucket policies. [Sixteen deployed and probed in a real organization, and all 25 in a GovCloud (US) test organization](https://github.com/DustyStudy/fedramp-terraform-library/blob/main/docs/LIVE-PROOF.md). In the commercial run, the read-only trust-policy auditor found a GitHub OIDC deploy role that any branch could assume. Mapped to NIST 800-53 Rev5 and FedRAMP.
- [**wiz-cloud-config-rules**](https://github.com/DustyStudy/wiz-cloud-config-rules): custom Wiz Cloud Configuration Rules in Rego, with [OPA tests for missing fields and GovCloud ARNs](https://github.com/DustyStudy/wiz-cloud-config-rules#validation-status).
- [**claude-code-guardrails**](https://github.com/DustyStudy/claude-code-guardrails): guardrails for AI coding agents on AWS and Terraform that block risky commands and catch secrets before they are written.
- [**grc-evidence-automation**](https://github.com/DustyStudy/grc-evidence-automation): scheduled, tamper-evident control evidence for SOC 2, ISO 27001, NIST 800-53 and FedRAMP 20x. [Deployed and verified in a live account](https://github.com/DustyStudy/grc-evidence-automation/blob/main/docs/live-deployment-verification.md).

## Engineering notes

[Design decisions and deployment evidence](ENGINEERING.md): how a finding moves through the system, what the live runs establish, and the cost and operating limits of each.

## Tools and platforms

**Cloud:** AWS, including GovCloud<br>
**Security:** Security Hub, GuardDuty, AWS Config, IAM Access Analyzer, Prowler, Wiz, OPA/Rego, Checkov, Trivy, Gitleaks, MITRE ATT&CK<br>
**Infrastructure as code:** Terraform, GitHub Actions (OIDC, no static keys)<br>
**Languages:** Python, HCL, Rego, PowerShell, Bash<br>
**Compliance:** NIST 800-53 Rev5, FedRAMP Rev5 and 20x, SOC 2, ISO 27001:2022. I map controls to these frameworks; they aren't the goal.<br>
**AI assistance:** I use AI coding assistants (Claude Code) for drafting and review. I design each system, and I verify it with tests and, where noted, live deployments.
