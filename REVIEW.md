# Review guide

Report a finding only if you can name the file, the input or state, and what goes wrong. Skip style that a linter covers.

Always check:

- Does it do what was asked, and does a test prove it?
- Was any test, threshold, baseline or guard weakened?
- Does it break a rule in `docs/PRODUCT.md`, `docs/DESIGN.md` or `docs/SECURITY.md`?
- Could it expose a secret or personal data?
- Do the claims in the PR match the evidence?

The reviewer is never the session that wrote the change.
