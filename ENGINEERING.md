# Engineering notes: governing cloud changes

These projects explore one operating model: prevent avoidable changes, use
short-lived access, detect drift, govern remediation, and retain evidence of
what happened. The repository diagram shows the intended integration; the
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
covers eight runs, including six playbooks, approval denial, timeout, delivery
recovery and cross-account execution. The
[case study](https://github.com/DustyStudy/aws-remediation-orchestrator/blob/main/docs/CASE-STUDY.md)
follows one finding through a failed approval delivery to exported evidence.
These results apply to the revision each run names, not to every later change.

## What the live runs establish

The [verification table](README.md#what-has-been-verified) lists, for each
system, the revision tested, what ran in AWS, what only CI covers and what is
still open.

The collector and remediation exporter share related evidence formats. Each
report covers its own system. One finding has now been taken across the
trust-policy auditor, the owning repository and the evidence collector
([runbook](https://github.com/DustyStudy/fedramp-terraform-library/blob/main/docs/FINDING-TO-FIX.md));
a run across every project, including downstream ingestion, with an
independent second operator, is still to record.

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

Still to record: observed cost for the orchestrator, and collection duration
and cost for the evidence collector, at stated account and resource counts.
