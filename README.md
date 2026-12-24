# Dustin Arrington

I build and test security controls for two kinds of systems:

- **Cloud:** AWS organizations, including GovCloud, with controls that address credential misuse, privilege escalation, persistence, and resource hijacking.
- **AI:** LLM agents and AI workloads, with controls that address prompt injection, unsafe tool calls, and leaks through model output.

I test rendered policies in CI and run selected controls in a four-account AWS organization. The project guides link to test results and deployment evidence.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/dustyarrington/)

## Start here: cloud security

- [**Finding to fix: an over-broad GitHub OIDC role**](https://github.com/DustyStudy/fedramp-terraform-library/blob/main/docs/FINDING-TO-FIX.md): the read-only trust-policy auditor found a deploy role that any workflow file on `main` could assume. A Terraform fix pinned both CI roles to their workflow; in AWS a different workflow file was refused both roles, and a KMS-signed record of the new trust verified against the pinned key (passing only with my own accounts declared first-party). A follow-up live test closed a second path, a pull request that edits the pinned workflow, by moving plan and apply into an environment only `main` can use. Approvals came from my own second account, so an independent approver is still to be shown.
- [**aws-remediation-orchestrator**](https://github.com/DustyStudy/aws-remediation-orchestrator): responds to Security Hub findings through policy, blast-radius limits and a human approval gate. [Case study: one finding from detection, through a failed approval delivery, to exported evidence](https://github.com/DustyStudy/aws-remediation-orchestrator/blob/main/docs/CASE-STUDY.md).
- [**aws-org-guardrails**](https://github.com/DustyStudy/aws-org-guardrails): applies organization-wide policies for IAM, logging, and AI workloads. [Rollout write-up: a conflict warning that had no owner, a break-glass role that existed in no member account, and an SCP detached from the org root for 55 seconds](https://github.com/DustyStudy/aws-org-guardrails/blob/main/docs/ROLLOUT.md). [See the operations allowed and denied in a live sandbox OU](https://github.com/DustyStudy/aws-org-guardrails/blob/main/docs/PROOF.md).
- [**prowler-aws-template**](https://github.com/DustyStudy/prowler-aws-template): org-wide Prowler scans through GitHub Actions and OIDC, with optional triage: a Jev classifier ranks new failed findings by how directly an attacker could use them, and Claude gives the top 10 a verdict, a reason and a fix. In [three evaluation runs on 56 synthetic findings](https://github.com/DustyStudy/prowler-aws-template/blob/main/docs/TRIAGE_EVAL.md) it made no dangerous dismissals and obeyed no prompt injections, though the labels come from the same side as the prompt; its verdicts on real findings have not been scored yet. [Scans in a real four-account organization](https://github.com/DustyStudy/prowler-aws-template/blob/main/docs/PROOF.md) · [Cost model](https://github.com/DustyStudy/prowler-aws-template/blob/main/docs/COST.md).

## Start here: AI security

- [**ai-agent-security-toolkit**](https://github.com/DustyStudy/ai-agent-security-toolkit): prompt-injection fuzzer, tool-call sandbox with taint tracking, output validation and a tamper-evident audit log for LLM agents. [In the 0.21.0 evaluation of Llama 3.1 8B](https://github.com/DustyStudy/ai-agent-security-toolkit#measured-results), attack success fell from 37.9% (184 of 486) with the model alone to 0.0% (0 of 494) with the full toolkit enabled. In a separate 0.21.0 release check, the gateway container in front of the same model let 0 of 140 attacks through, against 53 of 140 for the model alone. It also runs as a [LiteLLM proxy guardrail](https://github.com/DustyStudy/ai-agent-security-toolkit/blob/main/docs/LITELLM.md). Version 0.20.0 fixed 99 bypasses found in 22 rounds of security review, and 0.21.0 fixed 163 more found in 8 further rounds.
- [**AI and ML guardrails**](https://github.com/DustyStudy/aws-org-guardrails#ai-and-ml-guardrails) in aws-org-guardrails: SCPs that protect Bedrock invocation logging and Guardrails, with optional controls against LLMjacking (Bedrock use by IAM users) and SageMaker bucket sniping, plus an auditor for over-permissioned AI agent roles, live-tested in GovCloud except its Bedrock agent scan.
- [**claude-code-guardrails**](https://github.com/DustyStudy/claude-code-guardrails): guardrails for AI coding agents on AWS and Terraform that block risky commands and catch secrets before they are written. They guard against mistakes, not a hostile agent: they are not a security boundary, and known bypasses are listed under [Known limits](https://github.com/DustyStudy/claude-code-guardrails#known-limits).
- [**pr-risk-gate**](https://github.com/DustyStudy/pr-risk-gate): a merge gate that rates each pull request's risk with deterministic rules and a model that can only raise the rating, then sets its required approvals through a GitHub App check, with the App and model keys held in an environment only the default branch can use. Run live on a test repository, including a run with all egress blocked except four endpoints; [known limits](https://github.com/DustyStudy/pr-risk-gate#known-limits) are listed.

## What has been verified

Each live result applies only to the revision it ran on. All runs used my own AWS organizations: the commercial one, plus a GovCloud (US) test organization for the FedRAMP Terraform library, the organization guardrails, the evidence collector, the Wiz rules and the remediation orchestrator. None covers production use.

| System | Latest run and release | What it showed | Still open |
|---|---|---|---|
| [Remediation orchestrator](https://github.com/DustyStudy/aws-remediation-orchestrator/blob/main/docs/PROOF.md) | [v2.3.0](https://github.com/DustyStudy/aws-remediation-orchestrator/releases/tag/v2.3.0) (2026-12-23); runs 10 to 12 tested its code before the tag | IAM-signed approve, deny and timeout; six playbooks across a hub and two member accounts; approval recovery; a 500-finding burst under Lambda throttling (dry run); an approver role limited to one permission; the 2.2.0 fixes made after run 9; cost, about $2.70 a month plus $0.00025 per dry-run finding; the core checks and playbooks in GovCloud; the Wiz bridge with made-up payloads; patch now installing Windows updates | A real Wiz tenant; patching in waves; the Wiz bridge and patch now in GovCloud |
| [Organization guardrails](https://github.com/DustyStudy/aws-org-guardrails/blob/main/docs/PROOF.md) | GovCloud run 5 (2026-12-23), released in v0.7.0 | 69 of 69 GovCloud probes, including Bedrock API keys, and 6 read-backs; 19 of 19 checks on the three Lambda modules; 62 commercial probes across three runs; the opt-in backup-destruction SCP denied vault teardown | A signed-in account root user (the SCPs blocked creating its password); the cost guardrail and Claude gateway modules; the model allow-list on the `bedrock-mantle` endpoint; [listed exceptions](https://github.com/DustyStudy/aws-org-guardrails/blob/main/docs/PROOF.md#not-covered-by-these-runs) |
| [FedRAMP Terraform library](https://github.com/DustyStudy/fedramp-terraform-library/blob/main/docs/LIVE-PROOF.md) | GovCloud (2026-12-24), merged but not yet released; commercial at v4.1.0 | All 25 modules in GovCloud, 145 of 145 checks passed, including blocked web attacks, a Fargate task with a logged ECS Exec session, Security Hub's NIST standard, cross-account trust and patching a real server; the run found and fixed two VPC endpoint bugs; 16 of 24 modules in commercial | The WAF IP reputation rule and four Windows CVE rules firing; `us-gov-east-1`; ECS Exec through the commercial endpoint defaults; [listed exceptions](https://github.com/DustyStudy/fedramp-terraform-library/blob/main/docs/LIVE-PROOF.md#later-run-aws-govcloud-gaps-closed) |
| [Evidence collector](https://github.com/DustyStudy/grc-evidence-automation/blob/main/docs/live-deployment-verification.md) | GovCloud run 7 (2026-12-07), its fixes shipped in v0.5.0 (later review fixes unit-tested only); commercial runs 3 to 6 | Signed, chained runs passed pinned `verify`; Object Lock refused deletes; delete markers hiding a run were caught; 20 calls the collector role must not make were denied (commercial) | GCP and the HTTP sink; schedule, alarms and delete markers in GovCloud; a version purged outright leaves no marker |
| [Wiz rules](https://github.com/DustyStudy/wiz-cloud-config-rules/blob/main/docs/GOVCLOUD-LIVE-TEST.md) | GovCloud (v0.4.0) and [commercial](https://github.com/DustyStudy/wiz-cloud-config-rules/blob/main/docs/COMMERCIAL-LIVE-TEST.md) (v0.4.1), 2026-12-07 | All 23 rules matched the expected result on real GovCloud configurations (194 results) and a non-compliant GovCloud stack (148); a mixed commercial stack graded as expected (74) | A real Wiz tenant |

[Per-run detail](https://github.com/DustyStudy/DustyStudy/blob/main/ENGINEERING.md#live-run-detail): every run's revision, what ran in AWS, what only CI covers, and what is still open.

## Threat-informed hardening

The [threat response log](THREAT-RESPONSE.md) maps AWS attack techniques, such as recent IIS and ASP.NET exploits and stolen release-signing keys, to the controls I added and the tests I ran, with the public evidence for each and where evidence is missing.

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

- [**fedramp-terraform-library**](https://github.com/DustyStudy/fedramp-terraform-library): hardened AWS account baseline modules and read-only auditors, with plan-time tests of the rendered IAM and bucket policies. [Sixteen deployed and probed in a real organization, and all 25 in a GovCloud (US) test organization](https://github.com/DustyStudy/fedramp-terraform-library/blob/main/docs/LIVE-PROOF.md). In the commercial run, the read-only trust-policy auditor found a GitHub OIDC deploy role that any branch could assume. Mapped to NIST 800-53 Rev5 and FedRAMP.
- [**wiz-cloud-config-rules**](https://github.com/DustyStudy/wiz-cloud-config-rules): custom Wiz Cloud Configuration Rules in Rego, with [OPA tests for missing fields and GovCloud ARNs](https://github.com/DustyStudy/wiz-cloud-config-rules#validation-status). [Run against real configurations in a GovCloud (US) test organization](https://github.com/DustyStudy/wiz-cloud-config-rules/blob/main/docs/GOVCLOUD-LIVE-TEST.md), where it caught a Classic ELB listener shape the rules skipped, and [in a commercial account](https://github.com/DustyStudy/wiz-cloud-config-rules/blob/main/docs/COMMERCIAL-LIVE-TEST.md) for the load balancers, EC2, RDS, Transfer and CloudFront that GovCloud's guardrails blocked.
- [**grc-evidence-automation**](https://github.com/DustyStudy/grc-evidence-automation): scheduled, tamper-evident control evidence for SOC 2, ISO 27001, NIST 800-53 and FedRAMP 20x. [Deployed and verified in a live account, and in a GovCloud (US) test organization](https://github.com/DustyStudy/grc-evidence-automation/blob/main/docs/live-deployment-verification.md).

## Engineering notes

[Design decisions and deployment evidence](ENGINEERING.md): how a finding moves through the system, what the live runs establish, and the cost and operating limits of each.

## Tools and platforms

**Cloud:** AWS, including GovCloud<br>
**Security:** Security Hub, GuardDuty, AWS Config, IAM Access Analyzer, Prowler, Wiz, OPA/Rego, Checkov, Trivy, Gitleaks, MITRE ATT&CK<br>
**AI security:** OWASP Top 10 for LLM Applications, prompt injection, tool-call sandboxing and taint tracking, MCP, LiteLLM, Amazon Bedrock and SageMaker guardrails<br>
**Infrastructure as code:** Terraform, GitHub Actions (OIDC, no static keys)<br>
**Languages:** Python, HCL, Rego, PowerShell, Bash<br>
**Compliance:** NIST 800-53 Rev5, FedRAMP Rev5 and 20x, SOC 2, ISO 27001:2022. I map controls to these frameworks; they aren't the goal.<br>
**AI assistance:** I use AI coding assistants (Claude Code) for drafting and review. I design each system, and I verify it with tests and, where noted, live deployments.
