# Validation Roadmap

The roadmap is organized as decision gates. Do not advance merely because the previous phase produced activity.

## Gate 0 — Define the decision

**Question:** What must be true for this to be a company rather than a project or brokerage?

Deliverables:

- Evaluation scorecard.
- Hypothesis register.
- Risk register.
- Target decision date and acceptable discovery budget.
- Explicit founder constraints and ethical red lines.

**Pass:** The team agrees on measurable go, pivot, and stop criteria.

## Gate 1 — Validate buyer pain

Run structured interviews with medical-AI developers, data intermediaries, evaluation vendors, and—separately—physical-AI buyers.

Deliverables:

- Ten or more sanitized interview records.
- Exact cohort or expert-task requirements.
- Minimum volumes, fields, quality, rights, geography, and delivery constraints.
- Budget, decision process, and procurement timeline.

**Pass:** At least two buyers describe active, specific requirements and one offers a credible written commercial or paid-pilot path.

**Fail response:** Change buyer segment or pause; do not collect speculative datasets.

## Gate 2 — Validate founder access and supply

Approach hospitals, imaging centres, pathology labs, and clinicians through the founder network.

Deliverables:

- Written interest from authorized decision-makers.
- Aggregate inventories only.
- System, format, quality, and report-linkage profile.
- Map of who controls records, contracts, and approvals.

**Pass:** At least three providers can support discovery, and one appears capable of authorizing the buyer-defined pilot.

**Fail response:** Treat the doctor network as useful introductions, not privileged supply.

## Gate 3 — Validate rights and governance

For one buyer-defined cohort or prospective expert task:

- Map purpose, authority, legal basis, consent or waiver, ethics review, de-identification, processing location, cross-border issues, security, retention, and audit.
- Obtain current India-specific legal advice and institutional review.
- Define prohibited uses and withdrawal or termination mechanisms.

**Pass:** Counsel, provider governance, and the relevant ethics process support a clear pilot path.

**Fail response:** Narrow the cohort, keep compute in an approved environment, switch to prospective expert work, or stop.

## Gate 4 — Validate product and economics

Create a public-safe data brief and a bottom-up pilot model.

Include:

- Required fields and provenance.
- Volume and quality thresholds.
- Extraction, de-identification, clinical review, annotation, QA, hosting, transfer, legal, insurance, and sales costs.
- Pricing structure, payment timing, provider share, refunds or rework, and gross margin range.

**Pass:** Buyer accepts the proposed specification and the conservative case supports more than 50% gross margin without hiding unpaid labor.

**Fail response:** Reprice, reduce scope, automate a repeatable bottleneck, or reject the opportunity.

## Gate 5 — Run one governed paid pilot

Select one buyer, one provider or expert group, one narrow requirement, and one success metric.

No patient- or worker-level data may move until contracts, authority, approvals, infrastructure, and controls are complete.

Measure:

- Contract and approval time.
- Usable yield.
- Quality and rework.
- Full delivery cost.
- Buyer acceptance and payment.
- Provider satisfaction.
- Whether the capability is reusable.

**Pass:** Paid acceptance, responsible delivery, attractive actual margin, and a credible repeat or expansion path.

## Gate 6 — Decide

Choose one:

- **Go:** repeat the same wedge with additional buyers and suppliers.
- **Pivot:** pursue expert data, evaluation, annotation, secure compute, or another validated wedge.
- **Pause:** evidence is promising but timing or regulation is unfavorable.
- **Stop:** demand, rights, quality, economics, or defensibility fails.

Record the decision in `docs/decisions/` with supporting evidence.

## Expansion gate

Evaluate factories, nurses, waiters, drivers, fleets, and other physical-AI environments only after a buyer supplies a written collection specification and credible funding path. Each environment needs its own consent, worker protection, safety, surveillance, site-access, hardware, and economics assessment.
