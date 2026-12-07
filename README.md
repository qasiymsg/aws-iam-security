# AWS IAM Security & Access Management

## Project Overview

This hands-on AWS security project demonstrates the design,
implementation, and validation of least-privilege identity
and access management controls for a simulated MSP environment.

The objective was to provide a security analyst with authorized
IAM audit capabilities while restricting unnecessary privileges
and requiring multi-factor authentication for role assumption.

## Technologies Used

- AWS Identity and Access Management (IAM)
- AWS Security Token Service (STS)
- AWS CLI
- IAM Policy Simulator
- AWS Budgets
- JSON
- Python
- Tesseract OCR
- Git and GitHub

## Architecture

```mermaid
flowchart TD
    A[IAM User] --> B{MFA Verified?}
    B -->|No| C[Role Assumption Denied]
    B -->|Yes| D[AWS STS AssumeRole]
    D --> E[Security Analyst Role]
    E --> F[Temporary Credentials]
    F --> G[Custom IAM Audit Policy]
    G --> H[Authorized IAM Read Operations]
    G --> I[Unauthorized Operations Denied]
    A -->|Direct IAM Audit Request| J[Access Denied]
```

## Security Controls Implemented

- Custom least-privilege IAM audit policy
- Role-based access control
- MFA-enforced role assumption
- Temporary STS session credentials
- Scoped temporary MFA enrollment permissions
- Removal of unnecessary direct user permissions
- Access key usage review
- AWS budget monitoring

## Validation Results

| Validation | Result |
|---|---|
| IAM policy simulation | 11 of 11 expected outcomes |
| Authorized role access | Passed |
| Unauthorized service access | Denied as expected |
| Direct IAM access after permission removal | Denied as expected |
| Role assumption without MFA | Denied as expected |
| Role assumption with MFA | Passed |

## Repository Contents

| Directory | Description |
|---|---|
| architecture | Architecture and access flow |
| documentation | Implementation and security review |
| policies | Four sanitized IAM policy templates |
| screenshots | 27 reviewed evidence screenshots |
| test-results | Security validation results |

## Key Accomplishments

- Validated six authorized IAM actions and five unauthorized
  actions using the IAM policy simulator.
- Implemented MFA-protected role assumption.
- Removed direct IAM audit permissions while preserving
  authorized role-based access.
- Automated first-pass screenshot sanitization using Python,
  OCR, and regular expressions.
- Completed a manual privacy review of portfolio evidence.

## Business Applications

This architecture illustrates how an MSP or internal security
team can separate audit responsibilities from administrative
privileges, reduce unnecessary standing permissions, and
protect sensitive identity operations.

## Security and Privacy

All published policies use sanitized example identifiers where
required. Screenshots were processed using automated redaction
and manually reviewed before publication.

The policies are educational templates and require account-specific
configuration before deployment.

This project was conducted in a personal AWS lab environment.

## Author

Qasiym Glover

CompTIA Security+ Certified

AWS Solutions Architect - Associate Candidate
