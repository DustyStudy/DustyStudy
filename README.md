# Dustin Arrington

**Open-source tools that lock down AWS and keep AI agents under control.** MIT-licensed and tested.

I'm a Cloud Engineer focused on cloud security and AI engineering. I build security controls for AWS, including GovCloud, and build, test and secure LLM agent tooling.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/dustyarrington/)

## Try one now

Attack a simulated AI agent and watch the toolkit block it. No API key needed:

```bash
pip install "ai-agent-security-toolkit[fuzz]"
agentsec fuzz --target builtin:guarded --categories tool_misuse,exfiltration,prompt_leak --quiet
```

## Threat response

When a new attack is reported, I map it to MITRE ATT&CK, check my tools for gaps and add a control. The [full log](THREAT-RESPONSE.md) gives the evidence and limits for each one.

- **Stolen AWS credentials used to read production secrets** (AntiFox-linked intrusions): a [detector](https://github.com/DustyStudy/fedramp-terraform-library/pull/93) for bursts of denied calls followed by a secret read, tested live in AWS and GovCloud.
- **Exploited Windows IIS flaw** (CVE-2026-105519): a ["Patch now" workflow](https://github.com/DustyStudy/aws-remediation-orchestrator/pull/71) that patched Windows servers in two test accounts.
- **Backdoored LiteLLM package stealing AWS role credentials**: an [organization policy](https://github.com/DustyStudy/aws-org-guardrails/pull/29) that keeps bridge-networked containers from reaching them.

## Cloud security

- [**aws-org-guardrails**](https://github.com/DustyStudy/aws-org-guardrails): Terraform guardrails for a whole AWS organization, including Bedrock and SageMaker. [Live results](https://github.com/DustyStudy/aws-org-guardrails/blob/main/docs/PROOF.md)
- [**aws-remediation-orchestrator**](https://github.com/DustyStudy/aws-remediation-orchestrator): fixes Security Hub findings, with rate limits, an audit trail and human approval for disruptive changes. [Live results](https://github.com/DustyStudy/aws-remediation-orchestrator/blob/main/docs/PROOF.md) · [Case study](https://github.com/DustyStudy/aws-remediation-orchestrator/blob/main/docs/CASE-STUDY.md)
- [**fedramp-terraform-library**](https://github.com/DustyStudy/fedramp-terraform-library): hardened AWS modules mapped to NIST 800-53 and FedRAMP, all deployed and tested in GovCloud. [Live results](https://github.com/DustyStudy/fedramp-terraform-library/blob/main/docs/LIVE-PROOF.md)
- [**grc-evidence-automation**](https://github.com/DustyStudy/grc-evidence-automation): collects tamper-evident audit evidence for SOC 2, ISO 27001, NIST 800-53 and FedRAMP 20x. [Live results](https://github.com/DustyStudy/grc-evidence-automation/blob/main/docs/live-deployment-verification.md)
- [**prowler-aws-template**](https://github.com/DustyStudy/prowler-aws-template): scans a whole AWS organization every week from GitHub Actions, with no stored AWS keys. [Live results](https://github.com/DustyStudy/prowler-aws-template/blob/main/docs/PROOF.md)
- [**cs-iis-bouncer**](https://github.com/DustyStudy/cs-iis-bouncer): a web application firewall for IIS that blocks exploits using CrowdSec rules. [Test results](https://github.com/DustyStudy/cs-iis-bouncer/blob/main/docs/testing.md#live-test-results)
- [**wiz-cloud-config-rules**](https://github.com/DustyStudy/wiz-cloud-config-rules): custom Wiz rules, tested against real AWS and GovCloud configurations but not yet in a Wiz tenant. [Live results](https://github.com/DustyStudy/wiz-cloud-config-rules/blob/main/docs/GOVCLOUD-LIVE-TEST.md)
- [**cloud-security-skills**](https://github.com/DustyStudy/cloud-security-skills) and [**fedramp-cloud-compliance-skill**](https://github.com/DustyStudy/fedramp-cloud-compliance-skill): Claude Code skills that map AWS attacks to detections and controls, and FedRAMP requirements to cloud services.

## AI engineering

- [**ai-agent-security-toolkit**](https://github.com/DustyStudy/ai-agent-security-toolkit): limits what a prompt-injected agent can do and keeps a tamper-evident log. In a test on one local model, 314 of 949 attacks succeeded with no defense and none with its scanner. Integrates with LangGraph, the OpenAI Agents SDK, Bedrock Agents, MCP, LiteLLM and Claude Code. [Evaluation results](https://github.com/DustyStudy/ai-agent-security-toolkit#measured-results) · [1.6.0 security release](https://github.com/DustyStudy/ai-agent-security-toolkit/releases/tag/v1.6.0)
- [**claude-code-guardrails**](https://github.com/DustyStudy/claude-code-guardrails): helps stop AI coding agents running risky AWS and Terraform commands or writing secrets.
- [**mcp-authz-tester**](https://github.com/DustyStudy/mcp-authz-tester): tests whether MCP servers refuse the tokens, users and calls they should. [Lab results](https://github.com/DustyStudy/mcp-authz-tester#tested-with)
- [**pr-risk-gate**](https://github.com/DustyStudy/pr-risk-gate): rates every pull request and sets its required approvals. By default, the LLM can only raise the rating.
- [**issue-factory**](https://github.com/DustyStudy/issue-factory): turns a labeled GitHub issue into a tested pull request. By default, a person merges it.

Live AWS tests ran in my own organizations, not in production. The [engineering notes](ENGINEERING.md) list what each run covered and what is still open.

## Skills

- **Cloud and IaC:** AWS, GovCloud, Terraform, GitHub Actions (OIDC)
- **Security:** Security Hub, GuardDuty, AWS Config, IAM Access Analyzer, Prowler, Wiz, OPA/Rego, Checkov, Trivy, Gitleaks, MITRE ATT&CK
- **AI:** LLM agents, evaluation, Claude API, MCP, LiteLLM, Amazon Bedrock, prompt injection defense, OWASP LLM Top 10
- **Languages:** Python, HCL, Rego, PowerShell, Bash
- **Compliance:** NIST 800-53 Rev5, FedRAMP Rev5 and 20x, SOC 2, ISO 27001:2022

I use AI coding assistants (Claude Code) for drafting and review. I design each system and verify it with tests.
