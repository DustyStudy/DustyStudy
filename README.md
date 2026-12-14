# Dustin Arrington

I build and test AWS defenses for credential misuse, privilege escalation, persistence, and resource hijacking.

I test rendered policies in CI and run selected controls in a four-account AWS organization. The project guides link to test results and deployment evidence.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/dustyarrington/)

## Start here

- [**Finding to fix: an over-broad GitHub OIDC role**](https://github.com/DustyStudy/fedramp-terraform-library/blob/main/docs/FINDING-TO-FIX.md): the read-only trust-policy auditor found a deploy role that any workflow file on `main` could assume. A Terraform fix pinned both CI roles to their workflow; in AWS a different workflow file was refused both roles, and a KMS-signed record of the new trust verified against the pinned key (passing only with my own accounts declared first-party). A follow-up live test closed a second path, a pull request that edits the pinned workflow, by moving plan and apply into an environment only `main` can use. Approvals came from my own second account, so an independent approver is still to be shown.
- [**aws-remediation-orchestrator**](https://github.com/DustyStudy/aws-remediation-orchestrator): responds to Security Hub findings through policy, blast-radius limits and a human approval gate. [Case study: one finding from detection, through a failed approval delivery, to exported evidence](https://github.com/DustyStudy/aws-remediation-orchestrator/blob/main/docs/CASE-STUDY.md).
- [**aws-org-guardrails**](https://github.com/DustyStudy/aws-org-guardrails): applies organization-wide policies for IAM, logging, and AI workloads. [Rollout write-up: a conflict warning that had no owner, a break-glass role that existed in no member account, and an SCP detached from the org root for 55 seconds](https://github.com/DustyStudy/aws-org-guardrails/blob/main/docs/ROLLOUT.md). [See the operations allowed and denied in a live sandbox OU](https://github.com/DustyStudy/aws-org-guardrails/blob/main/docs/PROOF.md).
- [**prowler-aws-template**](https://github.com/DustyStudy/prowler-aws-template): org-wide Prowler scans through GitHub Actions and OIDC, with optional triage: a Jev classifier ranks new failed findings by how directly an attacker could use them, and Claude gives the top 10 a verdict, a reason and a fix. In [three evaluation runs on 56 synthetic findings](https://github.com/DustyStudy/prowler-aws-template/blob/main/docs/TRIAGE_EVAL.md) it made no dangerous dismissals and obeyed no prompt injections, though the labels come from the same side as the prompt; its verdicts on real findings have not been scored yet. [Scans in a real four-account organization](https://github.com/DustyStudy/prowler-aws-template/blob/main/docs/PROOF.md) · [Cost model](https://github.com/DustyStudy/prowler-aws-template/blob/main/docs/COST.md).

## What has been verified

Each live result applies only to the revision it ran on. All runs used my own AWS organizations: the commercial one, plus a GovCloud (US) test organization for the FedRAMP Terraform library, the organization guardrails, the evidence collector and the Wiz rules. None covers production use.

| System | Latest run and release | What it showed | Still open |
|---|---|---|---|
| [Remediation orchestrator](https://github.com/DustyStudy/aws-remediation-orchestrator/blob/main/docs/PROOF.md) | 2.2.0 candidate (run 9, 2026-12-05) | IAM-signed approve, deny and timeout; six playbooks across a hub and two member accounts; approval recovery; a 500-finding burst under Lambda throttling (dry run) | Narrowly scoped approver, batches delivered by Security Hub, cost; the fixes made after run 9 that are in the 2.2.0 release |
| [Organization guardrails](https://github.com/DustyStudy/aws-org-guardrails/blob/main/docs/PROOF.md) | GovCloud run 4 (2026-12-07), released in v0.6.0 | 61 of 61 GovCloud probes and 6 read-backs; 62 commercial probes across three runs; the opt-in backup-destruction SCP denied vault teardown | Account root user, Bedrock API keys; the Lambda detective and remediation modules |
| [FedRAMP Terraform library](https://github.com/DustyStudy/fedramp-terraform-library/blob/main/docs/LIVE-PROOF.md) | GovCloud (2026-12-06), released in v5.0.0; commercial at v4.1.0 | All 25 modules in GovCloud, 112 of 116 checks passed and the 4 misses explained; 16 of 24 modules in commercial | Security Hub's NIST standard with AWS Config on; cross-account trust checks |
| [Evidence collector](https://github.com/DustyStudy/grc-evidence-automation/blob/main/docs/live-deployment-verification.md) | GovCloud run 7 (2026-12-07), its fixes shipped in v0.5.0 (later review fixes unit-tested only); commercial runs 3 to 6 | Signed, chained runs passed pinned `verify`; Object Lock refused deletes; delete markers hiding a run were caught; 20 calls the collector role must not make were denied (commercial) | GCP and the HTTP sink; schedule, alarms and delete markers in GovCloud; a version purged outright leaves no marker |
| [Wiz rules](https://github.com/DustyStudy/wiz-cloud-config-rules/blob/main/docs/GOVCLOUD-LIVE-TEST.md) | GovCloud (v0.4.0) and [commercial](https://github.com/DustyStudy/wiz-cloud-config-rules/blob/main/docs/COMMERCIAL-LIVE-TEST.md) (v0.4.1), 2026-12-07 | All 23 rules matched the expected result on real GovCloud configurations (194 results) and a non-compliant GovCloud stack (148); a mixed commercial stack graded as expected (74) | A real Wiz tenant |

[Per-run detail](https://github.com/DustyStudy/DustyStudy/blob/main/ENGINEERING.md#live-run-detail): every run's revision, what ran in AWS, what only CI covers, and what is still open.

## Threat-informed hardening

The [threat response log](THREAT-RESPONSE.md) maps AWS attack techniques to controls I added and the tests I ran. Each entry identifies the public evidence available, such as an incident report or a vulnerability disclosure, and notes where evidence is missing. A few examples:

| Technique | What I shipped |
|---|---|
| Release-signing keys stolen from a software vendor's CI, so a malicious release of a Terraform provider or tool would carry a valid signature ([T1195.002](https://attack.mitre.org/techniques/T1195/002/), [T1553.002](https://attack.mitre.org/techniques/T1553/002/)) | Exact Terraform and TFLint versions in CI, plus a committed provider lock file with hashes; merged, not yet released: [aws-remediation-orchestrator #70](https://github.com/DustyStudy/aws-remediation-orchestrator/pull/70), [#74](https://github.com/DustyStudy/aws-remediation-orchestrator/pull/74) |
| Unauthenticated remote code execution in Windows IIS (CVE-2026-105519, [T1190](https://attack.mitre.org/techniques/T1190/)) | `PatchWindowsInstance` playbook and a manual, dry-run-by-default workflow that patches the Windows instances Systems Manager manages across an organization's accounts; merged, not yet released: [aws-remediation-orchestrator #71](https://github.com/DustyStudy/aws-remediation-orchestrator/pull/71), [#72](https://github.com/DustyStudy/aws-remediation-orchestrator/pull/72), [#73](https://github.com/DustyStudy/aws-remediation-orchestrator/pull/73) |
| Traffic or signatures protected by classical public-key cryptography recorded now and decrypted or forged later, once that cryptography can be broken ("harvest now, decrypt later"; ATT&CK has no exact technique, and the capture step is closest to [T1040](https://attack.mitre.org/techniques/T1040/)) | Read-only Prowler checks, matching Wiz Rego rules and an opt-in detector for negotiated TLS, each grading key, certificate or TLS algorithms against NSA advisory PP-26-4956: [fedramp-terraform-library v5.0.0](https://github.com/DustyStudy/fedramp-terraform-library/releases/tag/v5.0.0); merged, not yet released: [prowler-aws-template #51](https://github.com/DustyStudy/prowler-aws-template/pull/51); released: [wiz-cloud-config-rules v0.4.1](https://github.com/DustyStudy/wiz-cloud-config-rules/releases/tag/v0.4.1) |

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

- [**ai-agent-security-toolkit**](https://github.com/DustyStudy/ai-agent-security-toolkit): prompt-injection fuzzer, tool-call sandbox with taint tracking, output validation and a tamper-evident audit log for LLM agents. [Llama 3.1 8B evaluation, v0.12.0 release candidate](https://github.com/DustyStudy/ai-agent-security-toolkit#measured-results): 177 of 498 cases succeeded against the model alone (35.5%), and 2 of 497 succeeded with the toolkit enabled (0.4%). In the 0.17.1 pre-release check, the gateway container in front of the same model let 0 of 140 attacks through, against 51 of 140 for the model alone. Since 0.18.0 it also runs as a [LiteLLM proxy guardrail](https://github.com/DustyStudy/ai-agent-security-toolkit/blob/main/docs/LITELLM.md), and 0.20.0 fixed 99 bypasses found in 22 rounds of security review, and 0.21.0 fixed 163 more from 8 further rounds.
- [**fedramp-terraform-library**](https://github.com/DustyStudy/fedramp-terraform-library): hardened AWS account baseline modules and read-only auditors, with plan-time tests of the rendered IAM and bucket policies. [Sixteen deployed and probed in a real organization, and all 25 in a GovCloud (US) test organization](https://github.com/DustyStudy/fedramp-terraform-library/blob/main/docs/LIVE-PROOF.md). In the commercial run, the read-only trust-policy auditor found a GitHub OIDC deploy role that any branch could assume. Mapped to NIST 800-53 Rev5 and FedRAMP.
- [**wiz-cloud-config-rules**](https://github.com/DustyStudy/wiz-cloud-config-rules): custom Wiz Cloud Configuration Rules in Rego, with [OPA tests for missing fields and GovCloud ARNs](https://github.com/DustyStudy/wiz-cloud-config-rules#validation-status). [Run against real configurations in a GovCloud (US) test organization](https://github.com/DustyStudy/wiz-cloud-config-rules/blob/main/docs/GOVCLOUD-LIVE-TEST.md), where it caught a Classic ELB listener shape the rules skipped, and [in a commercial account](https://github.com/DustyStudy/wiz-cloud-config-rules/blob/main/docs/COMMERCIAL-LIVE-TEST.md) for the load balancers, EC2, RDS, Transfer and CloudFront that GovCloud's guardrails blocked.
- [**claude-code-guardrails**](https://github.com/DustyStudy/claude-code-guardrails): guardrails for AI coding agents on AWS and Terraform that block risky commands and catch secrets before they are written. They guard against mistakes, not a hostile agent: they are not a security boundary, and known bypasses are listed under [Known limits](https://github.com/DustyStudy/claude-code-guardrails#known-limits).
- [**pr-risk-gate**](https://github.com/DustyStudy/pr-risk-gate): a merge gate that rates each pull request's risk and sets its required approvals through a GitHub App check, with the App and model keys held in an environment only the default branch can use. Run live on a test repository, including a run with all egress blocked except four endpoints; [known limits](https://github.com/DustyStudy/pr-risk-gate#known-limits) are listed.
- [**grc-evidence-automation**](https://github.com/DustyStudy/grc-evidence-automation): scheduled, tamper-evident control evidence for SOC 2, ISO 27001, NIST 800-53 and FedRAMP 20x. [Deployed and verified in a live account, and in a GovCloud (US) test organization](https://github.com/DustyStudy/grc-evidence-automation/blob/main/docs/live-deployment-verification.md).

## Engineering notes

[Design decisions and deployment evidence](ENGINEERING.md): how a finding moves through the system, what the live runs establish, and the cost and operating limits of each.

## Tools and platforms

**Cloud:** AWS, including GovCloud<br>
**Security:** Security Hub, GuardDuty, AWS Config, IAM Access Analyzer, Prowler, Wiz, OPA/Rego, Checkov, Trivy, Gitleaks, MITRE ATT&CK<br>
**Infrastructure as code:** Terraform, GitHub Actions (OIDC, no static keys)<br>
**Languages:** Python, HCL, Rego, PowerShell, Bash<br>
**Compliance:** NIST 800-53 Rev5, FedRAMP Rev5 and 20x, SOC 2, ISO 27001:2022. I map controls to these frameworks; they aren't the goal.<br>
**AI assistance:** I use AI coding assistants (Claude Code) for drafting and review. I design each system, and I verify it with tests and, where noted, live deployments.
