---
name: submit-gate
description: Use as the final checklist before submitting a bounty report; every item must pass or the report waits.
---
# Submit Gate
The last gate before you hit submit. A bounced report costs more than a delayed one.
## Gate checklist
- [ ] In scope per scope-contract (asset + technique), policy re-checked today.
- [ ] Reproduced from clean state using only the written steps in the report.
- [ ] Impact demonstrated, not speculated; severity calibrated (severity-calibration).
- [ ] Duplicate risk assessed; differentiation stated (duplicate-check).
- [ ] PoC is minimal and safe; no real user data accessed or included (minimal-poc).
- [ ] Evidence attached: requests/responses, timestamps, test account IDs, screenshots/video.
- [ ] Report follows bounty-report-writing structure; title states impact + asset.
- [ ] No prohibited content: no credentials, tokens, or PII beyond your own test data.
- [ ] Correct program, correct asset selected in the submission form, correct severity field.
## Decision
- **All pass** → submit, then log in hunt-session-log with report ID and timestamp.
- **Any fail** → fix that item; do not submit "to reserve" the finding.
## After submitting
- Respond to triager questions with evidence, not argument.
- If asked for more proof, provide the smallest additional demonstration within scope.
- Record outcome (accepted/duplicate/informative) for program-picker feedback.
