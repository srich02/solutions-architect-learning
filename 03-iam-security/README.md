# 03 — Cloud Security with AWS IAM

**Status:** Complete — validated and cleaned up

## Goal

Apply least-privilege IAM design to a realistic scenario: a person who publishes files to the portfolio bucket should be able to upload and read website assets, but should not be able to administer AWS, inspect other buckets, or use unrelated services.

## Cost assessment

**Expected cost:** $0. IAM identities, groups, and policies do not have direct charges. Do not create access keys, paid support plans, or unrelated AWS resources for this exercise.

## Architecture scenario

```text
Learning administrator ── administers IAM ──> account
Portfolio publisher ── assumes/uses limited identity ──> portfolio S3 bucket only
Public visitor ── reads published object ──> portfolio S3 bucket only
```

The publisher identity is deliberately separate from the administrator identity. This limits blast radius if the publisher credentials or session are misused.

## Implementation plan

We will first inspect what the student account permits. Then, if IAM creation is allowed, create a least-privilege identity using IAM Identity Center permission sets when available, or an IAM group/user if it is not.

**Do not create long-lived access keys.** Use console federation, IAM Identity Center, or temporary credentials only.

### Proposed publisher policy

Replace `BUCKET_NAME` only after a future portfolio bucket exists. This policy is kept locally now as an architecture artifact; do not attach it broadly.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ListOnlyThePortfolioBucket",
      "Effect": "Allow",
      "Action": "s3:ListBucket",
      "Resource": "arn:aws:s3:::BUCKET_NAME"
    },
    {
      "Sid": "PublishOnlyPortfolioObjects",
      "Effect": "Allow",
      "Action": ["s3:GetObject", "s3:PutObject", "s3:DeleteObject"],
      "Resource": "arn:aws:s3:::BUCKET_NAME/*"
    }
  ]
}
```

`ListBucket` is scoped to one bucket. Object actions are scoped to objects in that same bucket. The policy grants no IAM administration, no access to other buckets, and no access to compute, databases, or billing.

## Validation checklist

- [x] Confirmed the signed-in identity is an IAM user.
- [x] Confirmed the student account permits IAM users, groups, and roles.
- [x] Created a separate publisher lab identity and group with a least-privilege policy.
- [x] No access keys or console credentials were created for the lab user.
- [x] Administrator MFA was confirmed in Project 1.
- [x] Validated identity-based policy behavior with the IAM Policy Simulator.
- [x] Recorded the least-privilege policy design without account IDs or usernames.
- [x] Deleted the temporary lab user, group, and customer-managed policy.

## Cleanup

If a temporary IAM user, group, role, or permission set is created only for this lab, remove it after validation. Never delete the student environment's pre-provisioned lab role or identity.

## Learning capture

Complete after validation:

### Practical experience gained

- Identified the active IAM-user sign-in model and confirmed the account can administer IAM lab resources.
- Created a publisher-focused group and attached a customer-managed policy scoped to one bucket and its objects.
- Used IAM Policy Simulator to prove that `GetObject`, `PutObject`, `DeleteObject`, and `ListBucket` are allowed only in scope, while `DeleteBucket`, `ListAllMyBuckets`, and `iam:CreateUser` are implicitly denied.

### Solutions architect concepts

- **Least privilege and blast radius:** the publisher can perform its narrow publishing function but cannot expand privileges or damage account-wide resources.
- **Policy evaluation:** an identity-based policy supplies an explicit allow; requests without a matching allow are denied by default. An explicit deny, permissions boundary, resource policy, or organization policy can further restrict an allow.
- **Policy types:** identity-based policies attach to users, groups, or roles; resource-based policies attach to resources such as S3 buckets. A real S3 publishing solution commonly uses both: an identity policy for the publisher and a bucket policy for the public read path.
- **Credential strategy:** human users should use MFA-protected console federation or temporary sessions where possible. Long-lived access keys were intentionally not created.

### Interview framing

> For a portfolio publisher, I would create a separate identity rather than reuse an administrator. Its policy would allow listing one named bucket and reading, uploading, or deleting objects only within that bucket. It would have no permission to delete the bucket, enumerate other buckets, administer IAM, or access unrelated services; I would validate both the intended allows and the critical implicit denies with IAM Policy Simulator.
