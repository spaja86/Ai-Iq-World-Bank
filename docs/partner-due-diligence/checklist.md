# Partner Due Diligence Checklist

Use this checklist to collect evidence. Do not attach personal IDs, bank statements, passwords, private keys, OTPs, or raw sensitive records to Git.

| ID | Category | Requirement | Owner | Status | Evidence reference | Reviewer | Reviewed at |
|---|---|---|---|---|---|---|---|
| LEG-001 | Legal | Corporate identity and registration | Legal | missing | | | |
| LEG-002 | Legal | Payment licence/certificate and regulator proof | Compliance | missing | | | |
| LEG-003 | Legal | Articles of association and authority | Legal | missing | | | |
| LEG-004 | Legal | KYC/AML and beneficial ownership | Compliance | restricted | | | |
| LEG-005 | Legal | Address and operating-location proof | Operations | missing | | | |
| TEC-001 | Technical | Architecture and API agreement | Engineering | missing | | | |
| TEC-002 | Technical | Sandbox and production environment controls | Engineering | missing | | | |
| TEC-003 | Technical | Webhook signing and replay protection | Engineering | missing | | | |
| TEC-004 | Technical | Idempotency and duplicate prevention | Engineering | missing | | | |
| TEC-005 | Technical | Ledger and reconciliation | Finance/Engineering | missing | | | |
| TEC-006 | Technical | Chargeback/refund workflow | Operations | missing | | | |
| TEC-007 | Technical | Secrets management and MFA | Security | missing | | | |
| SEC-001 | Security | Privacy notice and data-processing agreement | Legal/Privacy | missing | | | |
| SEC-002 | Security | Incident response plan and exercise evidence | Security | missing | | | |
| SEC-003 | Security | RBAC, least privilege, and audit logs | Security | missing | | | |
| SEC-004 | Security | Retention, RTO/RPO, and backup tests | Operations | missing | | | |
| SEC-005 | Compliance | Sanctions screening and fraud controls | Compliance | missing | | | |
| SEC-006 | Compliance | ISO 27001 or SOC 2 evidence or roadmap | Security | missing | | | |
| COM-001 | Commercial | GitHub pricing and approved budget | Finance | missing | | | |
| COM-002 | Commercial | Vercel pricing and approved budget | Finance | missing | | | |
| COM-003 | Commercial | Billing, settlement, SLA, and liability terms | Legal/Finance | missing | | | |
| COM-004 | Commercial | References and reference contacts | Executive sponsor | missing | | | |

## Verification rule

A reviewer may change `missing` or `in-progress` to `verified` only after inspecting the evidence named by the evidence reference. Restricted evidence remains outside Git and is represented only by its sanitized index entry.
