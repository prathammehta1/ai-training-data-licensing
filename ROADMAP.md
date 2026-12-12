# Roadmap

## Phase 0 — Research foundation

- Maintain buyer, regulatory, economics, and competitive-intelligence profiles.
- Record decisions and unresolved assumptions.
- Keep a source ledger with access dates and confidence ratings.
- Define a no-PHI information architecture.

## Phase 1 — Supply validation

- Identify five to ten Indian imaging centres or small hospitals.
- Obtain written authority to perform an aggregate inventory and make anonymized buyer introductions.
- Collect only counts and technical metadata using `data/templates/provider-inventory.csv`.
- Do not copy patient-level records or samples.
- Estimate total studies by modality, year, report-linkage rate, scanner manufacturer, and available clinical context.

## Phase 2 — Demand validation

- Prepare a provider-network prospectus using aggregate information only.
- Contact Gradient Health, Aribase, OneMedNet, and Segmed in parallel.
- Determine active cohort demand, minimum volume, India eligibility, in-country processing options, and commercial terms.
- Request written indications of interest before funding integrations.

## Phase 3 — Governed pilot

- Select one provider, one cohort, and one buyer.
- Obtain institutional approval and an Institutional Ethics Committee opinion.
- Confirm consent or waiver basis, anonymization specification, data-use terms, cross-border position, security controls, and audit rights.
- Prefer India-hosted secure compute or federated access where practical.
- Release no patient-level data before all approvals and contracts are complete.

## Phase 4 — Repeatable network

- Standardize provider onboarding and metadata inventory.
- Establish provenance, rights, consent, and ethics evidence for every cohort.
- Build reusable de-identification validation and quality-assurance processes outside this Git repository.
- Add recurring ingestion only after a successful pilot.

## Phase 5 — Expansion

- Add digital pathology whole-slide images with diagnosis and biomarker context.
- Add longitudinal EHR, laboratory, ECG, and outcome data.
- Develop expert annotation, evaluation, and controlled-compute services.

