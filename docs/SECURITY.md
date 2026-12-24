# DeepSynaps Clinical Admin: security

## Threat model and limits

- No keys in `dist/`, localStorage or URLs.
- Fictional data only.
- Patient data must never cross a clinic, account or role boundary. Every patient-scoped path checks ownership on the server, and has a negative test.
- Never fabricate a clinical value, a clinician sign-off, evidence or a readiness status. When something is not computed, say so.
