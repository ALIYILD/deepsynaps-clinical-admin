# DeepSynaps Clinical Admin

## How we work

- **Goal, not steps:** requests say the outcome. Choose the method, and ask only when a decision cannot be undone.
- **Prove it:** run the `verify` skill before saying a change is done, and show the evidence.
- **Review:** run `/code-review` in a fresh session before merging, using `REVIEW.md`.
- **Merging:** Netlify publishes `main`. Merge after the `verify` checks pass and the changed screens have been looked at.
- **Target:** All delivery loops pass, and browser tests cover every main screen.
- **Principles:** read `docs/PRODUCT.md`, `docs/DESIGN.md` and `docs/SECURITY.md` when a change touches them.
