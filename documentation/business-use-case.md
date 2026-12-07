# Business and MSP Use Case

## Scenario

An MSP needs to provide a security analyst with visibility
into a customer's IAM configuration without granting
unrestricted administrative access.

## Business Requirements

- Allow authorized identity and access reviews.
- Prevent unnecessary modification of IAM resources.
- Require MFA for sensitive role assumption.
- Reduce unnecessary standing privileges.
- Maintain evidence of security control validation.

## Proposed Lab Solution

A custom IAM audit policy is attached to a dedicated
security analyst role.

An authorized source identity assumes the role through
AWS STS after satisfying the MFA trust condition.

The role provides temporary credentials and a restricted
set of IAM audit operations.

## Business Benefits

- Reduced unnecessary privileges.
- Separation of audit and administrative responsibilities.
- Stronger authentication for role assumption.
- Repeatable security validation.
- Documented implementation and troubleshooting.
- Reduced risk of sensitive information exposure.

## Skills Demonstrated

AWS IAM, AWS STS, role-based access control, least privilege,
MFA, policy simulation, AWS CLI, JSON, Python automation,
security troubleshooting, technical documentation, and
privacy-aware evidence handling.
