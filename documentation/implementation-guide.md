# Implementation Guide

## Phase 1: Custom IAM Policy

Created a customer-managed IAM policy permitting:

- iam:ListUsers
- iam:ListRoles
- iam:ListPolicies
- iam:GetUser
- iam:GetRole
- iam:GetPolicy

Validated the policy against authorized and unauthorized actions.

## Phase 2: Role-Based Access

Created a security analyst IAM role and attached the custom
audit policy.

Configured a trust relationship for the authorized IAM user.

Configured an AWS CLI role profile named security-audit.

Validated successful role assumption and authorized IAM access.

## Phase 3: MFA Enrollment

Reviewed the IAM user's existing MFA configuration.

Created a temporary policy permitting scoped creation and
enrollment of the user's own virtual MFA device.

Enrolled the MFA device and verified its association with
the IAM user.

Removed the temporary enrollment permissions.

## Phase 4: MFA Enforcement

Updated the role trust policy to require:

    aws:MultiFactorAuthPresent = true

Tested role assumption without MFA and confirmed denial.

Tested role assumption with MFA and confirmed success.

Configured the CLI role profile to support MFA authentication.

## Phase 5: Least-Privilege Hardening

Reviewed the IAM user's direct permissions and access key usage.

Removed the directly attached IAMReadOnlyAccess policy.

Validated that direct IAM user enumeration was denied while
authorized role-based enumeration remained functional.

Repeated fresh role-assumption tests with and without MFA.

## Phase 6: Cost Monitoring

Configured a monthly AWS budget of $10 with actual spending
thresholds and forecast notifications.

Budget notifications are monitoring controls, not hard
spending limits.

## Phase 7: Evidence Sanitization

Standardized screenshots to PNG.

Created a local Python OCR-based redaction workflow.

Performed manual screenshot review and sanitized policy files.

Prepared a separate publication directory to exclude
original sensitive working materials.
