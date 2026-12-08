# Restricted Evidence Handling Plan

## Purpose and boundary

This workflow describes how the organization can collect and review confidential due-diligence evidence without placing source documents or sensitive values in GitHub. The repository stores only sanitized metadata and non-sensitive references. Restricted evidence remains in an organization-approved encrypted data room controlled by its owner.

This plan does not grant Copilot or repository contributors access to that data room, verify the underlying documents, certify a licence, or confirm that any payment occurred. The authorized evidence owner and reviewer perform those steps and record their attestation.

## 1. Assign ownership and approve the channel

Before collecting evidence:

1. Name an accountable evidence owner for each item and a separate reviewer where practicable.
2. Select an approved restricted repository/data room with encryption at rest and in transit, MFA, named-user access, access logging, and a documented retention/deletion policy.
3. Confirm the channel is approved for the document's jurisdiction, sensitivity, and intended recipient.
4. Restrict access to named people with least privilege; prohibit public links and shared credentials.
5. Record the data-room reference internally. Do not put credentials, invitation links, personal identifiers, account numbers, document contents, or unrestricted file URLs in GitHub.

If no approved channel is available, mark the evidence `blocked` in the internal workflow and do not transmit the document.

## 2. Classify and minimize evidence

For each requested item, the owner should:

1. Confirm the exact requirement and recipient using an official request or contract.
2. Collect only the minimum documents and fields needed to meet that requirement.
3. Classify the source as restricted, confidential, or public before upload.
4. Redact irrelevant personal, financial, and credential data where the recipient permits it.
5. Keep original files in the controlled data room; do not attach them to issues, pull requests, commits, chat, or public storage.
6. Use a neutral evidence ID (for example `LEG-002`) rather than a person's name or account number in filenames and repository references.

Never place passwords, API keys, private keys, OTPs, full identity numbers, bank-account numbers, payment-card data, or raw bank statements in this repository.

## 3. Record sanitized metadata

The evidence owner may add only the following safe metadata to `evidence-index.csv` after checking that it does not reveal sensitive data:

- evidence ID and category;
- generic document title and issuing authority;
- owner role (not private contact details);
- status (`missing`, `in-progress`, `verified`, or `restricted`);
- issue and expiry dates, if safe to disclose;
- a sanitized reference, such as a public regulator-register URL or an internal opaque evidence ID;
- reviewer role and review date;
- a short note such as `stored in approved restricted data room`.

Do not include a data-room URL, access token, document hash where it could enable correlation, private contact details, account identifiers, or a claim that the evidence is verified unless an authorized reviewer actually reviewed it.

## 4. Review and attest

The reviewer must be authorized for the material and must inspect the original source in the restricted channel. The reviewer records the outcome outside GitHub, then the owner updates the sanitized index:

- `missing`: evidence not obtained;
- `in-progress`: evidence collection or review underway;
- `restricted`: evidence exists but is not available for repository publication, or access is pending;
- `verified`: authorized reviewer inspected the evidence and confirmed it meets the named requirement.

For `verified`, record reviewer role, review date, evidence reference, and any expiry/renewal date that is safe to publish. Verification is scoped to the stated requirement and date; it is not legal advice or a guarantee of partner acceptance. Use two-person review for licences, beneficial ownership, settlement details, and production authorization when required by policy.

## 5. Maintain the repository index

1. Make changes on the existing `docs/partner-due-diligence-plan` branch.
2. Update only sanitized rows in `docs/partner-due-diligence/evidence-index.csv` and, if needed, the checklist.
3. Have a second contributor review the diff for secrets, personal data, internal links, and unsupported claims before commit/PR.
4. Do not commit any source documents, screenshots, exports, credentials, or unrestricted data-room links.
5. If sensitive material is accidentally committed, treat it as an incident: revoke/rotate exposed credentials, restrict access, notify the security owner, remove the material from repository history using the approved incident procedure, and assess notification obligations. A later deletion alone may not remove exposure from Git history or caches.

## 6. Prepare recipient-specific packages

Create a separate export for each recipient (for example GitHub, Vercel, or a bank/payment partner):

1. Verify the recipient's official request and secure submission channel.
2. Include only evidence relevant to that recipient and purpose.
3. Obtain required legal, compliance, and executive approvals before release.
4. Share through the recipient's authenticated portal or an explicitly approved encrypted transfer channel, with expiry and access logging where available.
5. Record who approved and sent the package, its evidence IDs, date, recipient, and acknowledgement in the internal audit log—not the sensitive documents in Git.
6. Track recipient follow-up, document expiry, and deletion/retention obligations.

## 7. Periodic review and incident handling

- Review access lists and outstanding evidence at least quarterly and when personnel or partner scope changes.
- Revalidate expiring licences, certificates, and attestations before their expiry.
- Remove data-room access promptly when no longer needed.
- Follow the organization's incident-response and privacy-notification procedures for misdelivery, unauthorized access, or suspected disclosure.
- Preserve the minimum audit metadata required by policy; securely delete source copies when retention obligations permit.

## Completion criteria

The workflow is ready for use when an evidence owner and reviewer are assigned, an approved restricted channel is selected, access and retention controls are documented, the sanitized index is reviewed, and recipient-specific release approvals are defined. This plan does not imply that any evidence has already been supplied, reviewed, or accepted.
