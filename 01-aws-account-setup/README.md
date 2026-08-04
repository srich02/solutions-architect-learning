# 01 — Set Up An AWS Account

**Status:** Complete — confirmed by learner

## Goal

Verify that the existing AWS account is ready for safe hands-on learning without using root credentials for daily work.

## Completion checklist

- [x] Root user has MFA enabled.
- [x] Root user has no access keys.
- [x] A monthly AWS Budget and alert are configured.
- [x] An administrative learning identity is available through IAM Identity Center (preferred) or an IAM user with MFA.
- [x] Daily work will use the learning identity, not root.
- [x] Default AWS Region is chosen privately.
- [x] Account ID is recorded privately (not committed here).

## Evidence to capture

Record only non-sensitive confirmation in this file or a local note:

- MFA enabled: date/time
- Budget amount and alert threshold
- Identity method used: IAM Identity Center or IAM user
- Default Region

Never commit passwords, access keys, MFA recovery codes, account IDs, or screenshots containing them.

## Learning capture

### Practical experience gained

- Established a secure AWS operating baseline before deploying workloads.
- Applied the operational discipline of separating root-account recovery from daily administration.
- Put a cost-control guardrail in place before creating billable resources.

### Solutions architect concepts

- **Shared responsibility model:** AWS secures the cloud infrastructure; you secure identities, configuration, data, and the resources you deploy.
- **Least privilege:** privileged access should be deliberate, traceable, and limited. Root credentials are an emergency/recovery mechanism, not an engineering identity.
- **Governance is architecture:** identity controls, MFA, budgets, and region choices are foundational decisions that constrain risk, cost, and operations for every later workload.

### Interview framing

> Before building, I establish guardrails: separate privileged identities, strong MFA, a cost budget, and a consistent regional strategy. This reduces the blast radius of mistakes and makes later architecture decisions safer to operate.

## Cleanup

No AWS resources need deletion for this account-readiness exercise.
