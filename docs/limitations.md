# Known limitations

- No clinical, usability or psychometric validation; weights and thresholds are preliminary.
- The original source is preserved for reproducibility, not certified as safe or production-ready.
- Review chronological handling and longitudinal summaries, especially demonstration data insertion and comparison with previous records. `selectPatient()` sorts ascending and selects the final entry; chart ordering follows that input. Do not infer a chronology defect without reproducing it.
- Conditional safety alerts are separate from score categories; no emergency response or notification service exists.
- Local storage and simulated authentication are unsuitable for real health information. Consent checkbox is not a complete consent-management system.
- No real patient data or clinical outcomes are included as evidence. Demonstration generator is not a study dataset.
- Future work: secure architecture, systematic software testing, usability evaluation, psychometric validation and appropriate ethics/privacy review.
