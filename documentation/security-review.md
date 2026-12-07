# Security Review

## Threats and Mitigations

| Risk | Implemented Mitigation |
|---|---|
| Excessive IAM privileges | Custom audit policy |
| Unnecessary direct permissions | Role-based access |
| Unauthorized role assumption | Restricted trust policy |
| Compromised source credentials | MFA requirement for role assumption |
| Long-lived role session access | Temporary STS credentials |
| Excessive MFA enrollment permissions | Scoped temporary policy and removal |
| Sensitive portfolio information | Automated and manual redaction |
| Unexpected cloud spending | AWS budget notifications |

## Troubleshooting

The initial console policy simulation produced unexpected
denials. The precise cause was not conclusively established.

An alternative CLI-based custom policy simulation was used
to validate the intended authorization behavior.

The CLI simulation returned all 11 expected decisions.

Live AWS API tests were subsequently used to validate
the implemented access controls.

## Security Limitations

- The lab is not a complete enterprise IAM deployment.
- The custom audit policy uses a wildcard resource scope.
- MFA reduces unauthorized role assumption risk but does not
  prevent misuse of already-issued session credentials.
- Long-term source access keys require lifecycle management.
- OCR redaction can miss sensitive information.
- Budget alerts do not automatically stop resource spending.
- Policy simulation does not replace live authorization testing.

## Production Recommendations

- Prefer federated workforce access through IAM Identity Center.
- Minimize or eliminate long-term IAM user access keys.
- Apply resource-level restrictions where supported.
- Monitor identity activity using AWS CloudTrail.
- Establish periodic access reviews.
- Use centralized security monitoring and incident response.
- Apply account-specific governance and organizational controls.

These recommendations represent future improvements, not
additional controls implemented in this lab.
