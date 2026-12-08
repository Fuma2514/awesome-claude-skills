---
name: severity-calibration
description: Use to set severity from demonstrated impact - who is affected, what data or action, preconditions - not bug-class vibes.
---

# Severity Calibration

Use to set severity from demonstrated impact - who is affected, what data or action, preconditions - not bug-class vibes.

## Checklist

- [ ] Who is affected: any user, authenticated, specific role, victim interaction needed?
- [ ] What is demonstrated: data read/write, account action, privilege change?
- [ ] Preconditions and realistic exploitability stated
- [ ] Compared against program's severity table or past disclosed reports
- [ ] CVSS or program scale filled from demonstrated facts only
- [ ] If uncertain, claim the lower severity and explain the uncertainty

## Gate

Do not submit until every item is checked. If an item cannot be checked, say why in the report rather than omitting it.
