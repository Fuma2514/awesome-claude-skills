---
name: scope-contract
description: Use before any testing to lock in scope, authorization, and hard stops so work stays in-bounds and reportable.
---

# Scope Contract

Before touching a target, write the contract. Testing without it produces findings you cannot submit and risk you cannot defend.

## Procedure

1. Record: program name, platform, policy URL, last-updated date.
2. List in-scope assets exactly as written (domains, apps, versions). Anything not listed is out.
3. List out-of-scope items and prohibited techniques (e.g. DoS, social engineering, automated scanning limits, no data exfiltration beyond proof).
4. Note safe-harbor terms and disclosure rules.
5. Set hard stops: actions you will not take even if they would prove impact (accessing other users' real data, modifying production data, persistence).
6. Decide test accounts: how many, whose, and what data is synthetic.

## Output template

```markdown
## Scope contract — <program> (<date>)
- Policy: <url> (updated <date>)
- In scope: ...
- Out of scope: ...
- Prohibited: ...
- Safe harbor: ...
- Hard stops: ...
- Test accounts/data: ...
```

## Rules

- If scope is ambiguous, assume out of scope until the program clarifies in writing.
- Re-check the policy when a program updates; scope changes invalidate old assumptions.
- Every later skill (recon, triage, submit) references this contract. If an asset is not in it, stop.
