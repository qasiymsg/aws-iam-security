# IAM Security Architecture

## Design Objective

Provide controlled IAM audit access without granting
administrative privileges or unnecessary direct permissions.

## Access Flow

```mermaid
flowchart LR
    A[IAM User] --> B[MFA Authentication]
    B --> C[STS AssumeRole]
    C --> D[Security Analyst Role]
    D --> E[Temporary Session Credentials]
    E --> F[Custom IAM Audit Permissions]
    F --> G[IAM Read Operations]
```

## Architecture Components

| Component | Responsibility |
|---|---|
| IAM User | Source identity |
| MFA | Additional authentication factor |
| Trust Policy | Controls authorized role assumption |
| AWS STS | Issues temporary session credentials |
| IAM Role | Provides authorized audit access |
| Permissions Policy | Defines allowed IAM operations |
| AWS Budgets | Monitors configured cost thresholds |

## Authorization Boundaries

```mermaid
flowchart TD
    A[Access Request] --> B{Request Type}
    B -->|Direct IAM ListUsers| C[Denied]
    B -->|AssumeRole without MFA| D[Denied]
    B -->|AssumeRole with MFA| E[Authorized Role Session]
    E --> F{Allowed by Audit Policy?}
    F -->|Yes| G[Access Granted]
    F -->|No| H[Implicit Deny]
```

MFA is evaluated during role assumption. Subsequent API calls
use the temporary role session credentials.

The design does not require MFA re-entry for every API request.
