# Decision 0001: Positioning and Initial Wedge

Date: 2026-12-12

## Decision

Position the venture as a **Clinical Real-World Data Licensing and Partnerships Platform**. Begin with an aggregated network of Indian imaging providers rather than attempting to collect broad hospital EHR data immediately.

## Evidence

- Imaging has an established supplier channel through Gradient Health, Segmed, and OneMedNet.
- Gradient publicly lists X-ray, CT, MRI, mammography, ultrasound, and linked radiology reports.
- Gradient's NCI profile names OpenAI, Anthropic, and Meta as customers.
- Imaging centres generally have more bounded systems and data types than full hospital EHR estates.
- Linked reports provide immediate clinical context and ground truth.

## Alternatives considered

### Broad hospital EHR aggregation

Potentially more valuable longitudinally, but governance, interoperability, consent, integration, and security complexity are substantially higher.

### Standalone laboratory-result data

Operationally easier but less differentiated without diagnoses, treatments, imaging, or outcomes.

### Digital pathology first

Potentially high value, but many smaller laboratories lack whole-slide digitization. Physical material introduces separate transfer and ethics requirements.

## Consequences

- First provider inventory will emphasize DICOM and radiology-report linkage.
- Pathology and laboratory data become multimodal enrichment after demand validation.
- The venture will not hold patient-level data in ordinary business systems or GitHub.
- Buyer demand will be validated before building expensive technical infrastructure.

## Open questions

- Will Gradient contract with Indian provider networks?
- Can data remain in India through secure compute or federation?
- How does Gradient weight modality, rarity, and clinical context?
- What legal structure best protects the operator's origination economics?

