# Partner Due Diligence Plan

## Purpose

Create one controlled evidence package for review by the legal entity, GitHub, Vercel, and a licensed banking/payment partner.

## Scope

- Legal and corporate identity
- Payment-system authorization and architecture
- Security, compliance, risk, and operations
- Commercial terms and references
- Evidence provenance and approval

## Status model

- `missing`: evidence has not been collected
- `in-progress`: evidence is being prepared
- `verified`: evidence was reviewed and approved
- `restricted`: evidence exists but must not be committed publicly

## Workstreams

### 1. Legal package

| Item | Owner | Status | Evidence |
|---|---|---|---|
| Corporate identity and registration | Legal | missing | Registration certificate, tax/registry identifiers |
| Payment-provider licence and regulator proof | Compliance | missing | Licence certificate and regulator register reference |
| Articles of association and authority | Legal | missing | Articles and appointment/power of attorney |
| KYC/AML and beneficial ownership | Compliance | missing | KYC file and ownership register |
| Registered address and operating location | Operations | missing | Address and location evidence |

### 2. Payment system and technology

| Item | Owner | Status | Evidence |
|---|---|---|---|
| Architecture and API agreement | Engineering | missing | Diagram and signed service/API agreement |
| Sandbox and production controls | Engineering | missing | Environment matrix and promotion approval |
| Webhook signing and idempotency | Engineering | missing | Signature verification and replay tests |
| Ledger and reconciliation | Finance/Engineering | missing | Ledger scheme and reconciliation report |
| Chargeback and refund procedure | Operations | missing | Runbook and approval matrix |
| Secrets management and MFA | Security | missing | Secret-store and MFA configuration |

### 3. Security and compliance

| Item | Owner | Status | Evidence |
|---|---|---|---|
| Privacy notice and DPA | Legal/Privacy | missing | Published notice and DPA |
| Incident response | Security | missing | IR plan and exercise report |
| RBAC, audit logs, and least privilege | Security | missing | Access matrix and audit export |
| Retention, RTO, RPO, and backup | Operations | missing | Policy and recovery test |
| Sanctions screening and fraud controls | Compliance | missing | Screening policy and test report |
| ISO 27001 or SOC 2 evidence | Security | missing | Certification or gap-assessment roadmap |

### 4. Commercial package

| Item | Owner | Status | Evidence |
|---|---|---|---|
| GitHub pricing | Finance | missing | Approved budget and quote |
| Vercel pricing | Finance | missing | Approved budget and quote |
| Billing, settlement, and SLA terms | Legal/Finance | missing | Contract, SLA, and settlement policy |
| References | Executive sponsor | missing | Customer/public-sector/commercial reference list |
| Chargeback/refund liability | Legal/Finance | missing | Allocation in contract and runbook |

## Delivery steps

1. Assign each evidence item to an owner and due date.
2. Store restricted evidence outside the public repository.
3. Commit sanitized metadata and verification references only.
4. Independently review legal, security, and technical claims.
5. Generate one sponsor-approved PDF for each target audience.
6. Keep evidence records timestamped and append-only.

## Release gates

- No production credentials or secret values in Git.
- No live charge endpoint before legal and human approval.
- Sandbox proof precedes production review.
- Every claim has an accountable owner and evidence reference.
- A designated reviewer marks evidence `verified` in the evidence index.

## Recommended folder structure

```text
docs/partner-due-diligence/
├── checklist.md
├── legal-profile.md
├── technical-profile.md
├── references.md
└── evidence-index.csv
```
