# Security Validation Results

## IAM Policy Simulation

| Action | Expected | Observed |
|---|---|---|
| iam:ListUsers | Allowed | Allowed |
| iam:ListRoles | Allowed | Allowed |
| iam:ListPolicies | Allowed | Allowed |
| iam:GetUser | Allowed | Allowed |
| iam:GetRole | Allowed | Allowed |
| iam:GetPolicy | Allowed | Allowed |
| iam:CreateUser | Implicit deny | Implicit deny |
| iam:DeleteUser | Implicit deny | Implicit deny |
| iam:AttachUserPolicy | Implicit deny | Implicit deny |
| s3:ListAllMyBuckets | Implicit deny | Implicit deny |
| ec2:DescribeInstances | Implicit deny | Implicit deny |

Result: 11 of 11 expected simulation outcomes.

## Final Live Validation

| Checkpoint | Result |
|---|---|
| Baseline authorized role access | Passed |
| MFA enrollment verified | Passed |
| Direct IAM permissions removed | Passed |
| Direct IAM enumeration denied | Passed |
| Authorized role enumeration retained | Passed |
| Fresh role assumption without MFA denied | Passed |
| Fresh role assumption with MFA successful | Passed |

Result: 7 of 7 final validation checkpoints.

## Evidence

See screenshots 21 through 27 for the final validation
sequence.

Screenshot 07 documents the CLI policy simulation.

Screenshot 25 documents successful authorized IAM access.

Screenshots 26 and 27 document fresh role-assumption
tests without and with MFA.

## Conclusion

The observed results demonstrate the intended IAM audit
access restrictions and MFA-protected role assumption
within the scope of this lab.

They do not constitute a comprehensive AWS account
security assessment.
