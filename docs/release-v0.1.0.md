# NEURALINP v0.1.0 — Research Prototype

## Release notes
Initial scientific prototype for longitudinal monitoring of biopsychosocial indicators in mental health. Copyright 2026 Paulo Henrique Andrade de Oliveira. Developed within NEURONAPIS. Apache-2.0.

Features: six-stage self-report, deterministic scoring, local storage, longitudinal summaries and Chart.js visualizations.

## Static review
Reviewed index.html (blob cc3c52d4d93a82268e448b520bd7c9d584fe07de). Main chronological operations are consistent. Demo backdated insertion may compare against later records. Demo credentials and local storage do not provide secure authentication or confidentiality. User-controlled strings are interpolated into innerHTML. Consent is not persisted or versioned. Submission messages imply transmission although no backend exists. Safety alerts are independent of score categories. CDN dependency is version-pinned but lacks integrity verification.

No browser, functional, penetration, usability or clinical tests were performed in this review. No real patient data should be entered. Not intended for diagnosis, treatment, triage or emergency monitoring. Preserve the original source as the manuscript research snapshot; remediation belongs in a subsequent version.

## Publication checklist
- Confirm bibliographic software authorship.
- Create GitHub tag and pre-release v0.1.0 (not yet created).
- Review public disclosure and third-party notices before changing visibility.
- Archive the released version in Zenodo and record its DOI when available.
