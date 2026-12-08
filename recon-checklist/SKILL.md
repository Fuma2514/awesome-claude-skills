---
name: recon-checklist
description: Use to map attack surface methodically within scope before testing, so coverage is deliberate rather than random.
---

# Recon Checklist

Recon answers "what exists and what is interesting" before any vulnerability testing. Stay inside the scope contract.

## Checklist

- [ ] Assets: subdomains/hosts in scope, resolved and alive, with owner confirmed.
- [ ] Tech fingerprint: frameworks, versions, CDNs, auth providers.
- [ ] Entry points: forms, APIs, file uploads, webhooks, OAuth flows, password reset, invites.
- [ ] Roles & tenancy: account types, org/team boundaries, admin surfaces.
- [ ] Data objects: IDs in URLs/APIs, enumerable resources, export/download features.
- [ ] Trust boundaries: where user input crosses into privileged contexts (SSRF candidates, template rendering, deserialization).
- [ ] Change signals: new features, recent deploys, deprecated endpoints still reachable.

## Prioritize

Rank surfaces by: (1) auth/tenancy boundaries, (2) money or PII, (3) new/changed code, (4) complex parsers. Test in that order.

## Output

A surface map table: asset | entry point | auth needed | notes | priority. Update it as you learn; do not rely on memory.

## Rules

- Passive first; active probing only within program rules and rate limits.
- Anything discovered outside scope: note it, do not test it, report via scope-contract process if relevant.
