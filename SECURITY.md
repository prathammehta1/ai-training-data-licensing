# Security and Data Handling

## Prohibited repository content

Do not store:

- Patient names, initials, addresses, phone numbers, or email addresses.
- Dates of birth, service dates, admission dates, or other patient-level dates.
- Medical-record, accession, ABHA, insurance, or government identifiers.
- DICOM images, headers, reports, pathology slides, prescriptions, or laboratory reports.
- Row-level patient data, even when direct identifiers have been removed.
- Consent forms, contracts containing personal information, API keys, passwords, tokens, or private credentials.

Pseudonymized or de-identified-but-linkable patient data is also prohibited. This repository is not an approved clinical data environment.

## Permitted content

- Aggregate study counts and percentages.
- Public company and regulatory research.
- Non-identifying commercial assumptions.
- Templates, checklists, data dictionaries, and decision records.
- Provider codenames that cannot be mapped to an institution without a separately secured key.

## Incident response

If prohibited information is committed:

1. Stop sharing and cloning the repository.
2. Notify the repository owner and the affected institution's security/privacy contact.
3. Revoke exposed credentials immediately.
4. Remove the material from Git history using an approved incident process.
5. Document the event outside the public issue tracker.

