# Dustin Arrington

Cloud Engineer focused on cloud security and AI engineering. I build security controls for AWS, including GovCloud, and build, test and secure LLM agent tooling.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/dustyarrington/)

## Cloud security

- [**aws-org-guardrails**](https://github.com/DustyStudy/aws-org-guardrails): Terraform guardrails for AWS Organizations: SCPs, a permissions boundary, and controls for Bedrock and SageMaker. [Live results](https://github.com/DustyStudy/aws-org-guardrails/blob/main/docs/PROOF.md)
- [**aws-remediation-orchestrator**](https://github.com/DustyStudy/aws-remediation-orchestrator): fixes Security Hub findings with rate limits, human approval for disruptive changes, and an audit trail. [Live results](https://github.com/DustyStudy/aws-remediation-orchestrator/blob/main/docs/PROOF.md) · [Case study](https://github.com/DustyStudy/aws-remediation-orchestrator/blob/main/docs/CASE-STUDY.md)
- [**fedramp-terraform-library**](https://github.com/DustyStudy/fedramp-terraform-library): Terraform modules for hardened AWS accounts, mapped to NIST 800-53 and FedRAMP. All 25 were deployed and tested in GovCloud. [Live results](https://github.com/DustyStudy/fedramp-terraform-library/blob/main/docs/LIVE-PROOF.md)
- [**grc-evidence-automation**](https://github.com/DustyStudy/grc-evidence-automation): collects tamper-evident audit evidence for SOC 2, ISO 27001, NIST 800-53 and FedRAMP 20x. [Live results](https://github.com/DustyStudy/grc-evidence-automation/blob/main/docs/live-deployment-verification.md)
- [**prowler-aws-template**](https://github.com/DustyStudy/prowler-aws-template): weekly Prowler scans of a whole AWS organization from GitHub Actions, with no stored AWS keys and optional AI triage. [Live results](https://github.com/DustyStudy/prowler-aws-template/blob/main/docs/PROOF.md)
- [**wiz-cloud-config-rules**](https://github.com/DustyStudy/wiz-cloud-config-rules): custom Wiz rules in Rego, tested against real AWS and GovCloud configurations but not yet in a Wiz tenant. [Live results](https://github.com/DustyStudy/wiz-cloud-config-rules/blob/main/docs/GOVCLOUD-LIVE-TEST.md)
- [**cs-iis-bouncer**](https://github.com/DustyStudy/cs-iis-bouncer): a free web application firewall module for IIS that blocks exploits using CrowdSec rules. [Test results](https://github.com/DustyStudy/cs-iis-bouncer/blob/main/docs/testing.md#live-test-results)
- [**cloud-security-skills**](https://github.com/DustyStudy/cloud-security-skills) and [**fedramp-cloud-compliance-skill**](https://github.com/DustyStudy/fedramp-cloud-compliance-skill): map AWS attack techniques to detections and controls, and FedRAMP requirements to cloud services. Packaged as Claude Code skills.

## AI engineering

- [**ai-agent-security-toolkit**](https://github.com/DustyStudy/ai-agent-security-toolkit): a Python library on PyPI that limits what a prompt-injected agent can do and measures how well that works. Integrates with LangGraph, the OpenAI Agents SDK, Bedrock Agents, MCP and LiteLLM. [Evaluation results](https://github.com/DustyStudy/ai-agent-security-toolkit#measured-results)
- [**issue-factory**](https://github.com/DustyStudy/issue-factory): a multi-agent pipeline that turns a labeled GitHub issue into a tested pull request. By default, a person reviews and merges it.
- [**pr-risk-gate**](https://github.com/DustyStudy/pr-risk-gate): combines fixed rules with an LLM review to rate each pull request and set how many approvals it needs. The LLM can raise the rating but never lower it.
- [**claude-code-guardrails**](https://github.com/DustyStudy/claude-code-guardrails): helps stop AI coding agents from running risky AWS and Terraform commands or writing secrets to files.

Live tests ran in my own AWS organizations, not in production. The [engineering notes](ENGINEERING.md) list what each run covered and what is still open.

## Threat-informed hardening

The [threat response log](THREAT-RESPONSE.md) maps recent AWS attack techniques to the controls I added and the tests I ran.

## Skills

- **Cloud and infrastructure as code:** AWS, GovCloud, Terraform, GitHub Actions (OIDC)
- **Security:** Security Hub, GuardDuty, AWS Config, IAM Access Analyzer, Prowler, Wiz, OPA/Rego, Checkov, Trivy, Gitleaks, MITRE ATT&CK
- **AI:** LLM agents, evaluation, Claude API, MCP, LiteLLM, Amazon Bedrock, prompt injection defense, OWASP Top 10 for LLM Applications
- **Languages:** Python, TypeScript, C++, HCL, Rego, PowerShell, Bash
- **Compliance:** NIST 800-53 Rev5, FedRAMP Rev5 and 20x, SOC 2, ISO 27001:2022

I use AI coding assistants (Claude Code) for drafting and review. I design each system and verify it with tests.
