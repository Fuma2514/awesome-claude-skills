---
name: duplicate-check
description: Use before submitting to estimate duplicate risk and strengthen differentiation from likely prior reports.
---

# Duplicate Check

Duplicates are the most common way good findings earn nothing. You cannot see private reports, but you can estimate risk and pre-answer it.

## Signals of high duplicate risk

- Obvious bug class on a popular surface (IDOR on main resource, reflected XSS on search).
- Recently launched feature or recently disclosed similar bug.
- Scanner-detectable issue (headers, TLS, known CVE in fingerprintable version).
- Long-running public program with many hunters on the same surface.

## Reduce risk

1. Search disclosed reports, changelogs, and write-ups for the same root cause/endpoint.
2. Differentiate: deeper impact, different root cause, bypass of a previous fix, or a chain that changes severity. State the difference explicitly in the report.
3. Check whether a prior fix was incomplete — regression/bypass findings are often treated as new.
4. Submit promptly once evidence is solid; polishing for days loses races. (But never submit unproven claims to "reserve" a spot — that burns reputation.)

## If marked duplicate

- Ask politely whether the root cause matches or only the symptom; provide your differentiation once, with evidence.
- Log it in hunt-session-log: surface, bug class, time invested. Feed it into program-picker decisions.
- Do not resubmit variants hoping for a different triager.
