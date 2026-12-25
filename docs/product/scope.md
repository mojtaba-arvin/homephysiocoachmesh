# Product scope and boundaries

## Scope statement

HomePhysioCoachMesh focuses on supporting therapist-prescribed home exercises between clinical appointments through exercise context, movement observation, adherence tracking, pain and difficulty reporting, and progress summaries for the treating professional.

The scope below describes capability areas and product requirements to validate. It is not an architecture or implementation decision.

## Included capability areas

### Therapist-prescribed exercise context

- Present exercises and instructions that have been prescribed by the treating professional.
- Preserve the context of the prescribed plan and any clinician-provided guidance.
- Make the origin and currency of exercise instructions visible.
- Avoid creating or changing an exercise plan independently.

### Movement observation

- Organize movement observations relevant to the prescribed exercises.
- Make the observation method, limitations, and uncertainty explicit.
- Distinguish observed movement from clinical interpretation.
- Avoid presenting movement observations as diagnosis or proof of recovery.

### Adherence and patient-reported context

- Track exercise completion and adherence as reported or observed.
- Record patient-reported pain and difficulty over time.
- Make skipped exercises, missing check-ins, and changes in reported difficulty visible.
- Avoid treating adherence records as a complete measure of clinical progress.

### Progress summaries for the treating professional

- Summarize relevant adherence, movement observations, pain, and difficulty.
- Preserve the time period and source of each reported item.
- Support clinician review and follow-up between appointments.
- Keep clinical assessment and treatment decisions with the treating professional.

## Explicit exclusions and boundaries

- **Autonomous diagnosis:** the product does not diagnose an injury or medical condition.
- **Exercise prescription:** it does not independently prescribe, modify, or progress exercises.
- **Treatment changes:** it does not change the therapist's plan without clinician direction.
- **Replacement of care:** it does not replace clinical appointments, qualified physiotherapists, or professional assessment.
- **Emergency service:** it does not replace urgent or emergency care.
- **Guaranteed recovery:** no guarantee of recovery, pain reduction, adherence, or clinical efficacy is claimed.
- **Unreviewed movement conclusions:** movement observations must not be presented as definitive clinical findings.

## Patient safety and escalation requirements to validate

- How exercise instructions are confirmed as therapist-prescribed and current.
- Which patient-reported symptoms or changes require stopping an exercise and contacting the treating professional.
- How worsening pain, unexpected difficulty, or concerning observations are surfaced.
- How a treating professional reviews, corrects, or withdraws an exercise plan.
- How movement-observation limitations and false or incomplete observations are communicated.
- What safety review is required before a feature is used with patients.

These are requirements to investigate, not claims that a particular clinical safety process has already been implemented.

## Privacy and data requirements to validate

- Patient notice, consent, and lawful purpose for collecting exercise and movement information.
- Data minimization for movement observations and any media used.
- Access, retention, correction, and deletion of patient information.
- Separation between patient-reported data, movement observations, and clinical records.
- Appropriate access for the patient and treating professional.
- Security and audit expectations for health information.

## Open boundaries

The initial patient population, exercise types, clinical setting, movement-observation method, clinician workflow, safety escalation, data retention, and commercial model remain unresolved. They should be narrowed through direct discovery with patients and treating professionals.
