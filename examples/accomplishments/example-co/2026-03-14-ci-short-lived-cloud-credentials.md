---
title: Replaced long-lived cloud keys in CI with short-lived OIDC credentials
employer: Example Co
role: Platform Engineer
date: 2026-03-14
status: done (all 14 pipelines); org-wide policy planned
evidence: "PR #212, #219, #224 (merged 2026-03-04 to 2026-03-14); ticket PLAT-381"
skills: [identity-and-access, ci-cd, infrastructure-as-code]
---

# Replaced long-lived cloud keys in CI with short-lived OIDC credentials

## Summary

Our 14 deployment pipelines authenticated to the cloud with static access keys stored as CI
secrets, some of them over two years old. I moved every pipeline to OIDC federation, so each
run gets credentials that expire after an hour and are scoped to one repository and branch.
The static keys were deleted, with no failed deployment during the switch.

## Context and problem

- A leaked CI secret would have given standing write access to production until someone
  noticed. Rotating the keys was manual and had been skipped twice.
- An audit finding (PLAT-381) asked for "no long-lived credentials in CI" by the end of Q1.

## What I did

1. Inventoried which pipeline used which key, and what each actually needed.
2. Defined the cloud identity provider and one role per repository in Terraform, trusting
   only that repository's `main` branch and tags.
3. Migrated pipelines in three batches, keeping the old key as a fallback for one week per
   batch.
4. Deleted the 9 static keys, and added a CI check that fails any new long-lived secret.
5. Wrote the how-to for new pipelines. A teammate reviewed the trust policies.

## Outcome and impact

- **Credential lifetime: up to 2+ years → 1 hour**, scoped per repository and branch.
- 9 static keys deleted; the audit finding closed two weeks early.
- Zero failed deployments during the migration.

## Evidence

- PRs #212 (identity provider and roles), #219 (batches 1–2), #224 (batch 3, key removal,
  CI check). Ticket PLAT-381.

## Skills shown

[Identity & access](../../skills/identity-and-access.md) (OIDC federation, least
privilege) · CI/CD · Infrastructure as code (Terraform).

## Still open

- An organization-wide policy that blocks static keys at the account level.

## CV bullets (draft)

- Eliminated long-lived cloud credentials from 14 CI/CD pipelines by moving them to OIDC
  federation with 1-hour, repository-scoped roles; closed an audit finding two weeks early
  with zero failed deployments.
