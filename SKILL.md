---
name: production-audit
description: This skill should be used while building or changing any website, web app or backend (database, API, auth, uploads, payments, deployment, AI features), and to report whether it is ready to ship, using 103 checks covering security, database, performance, reliability, privacy and more. Trigger on writing or editing such code, and on "production audit", "vibeshipping", "am I ready to launch", "security report", "production readiness", "review before deploy" or "can I ship this".
---

# Production Audit

Review an app against 103 pre-launch checks and report what is actually proven.

**Core rule: a check passes only when the behavior was tested, not just configured. A missing test is not a pass.**

## Two modes

- **Building** (writing or changing code): read only the sections of `references/checks.md` the change touches and meet those checks in the code as it is written. Do not add features nobody asked for (status page, feature flags, 2FA); mention a missing one once if it matters. End with a line naming anything relevant that is still untested. No report.
- **Report** (`/production-audit`, or asked whether the app is ready or secure): follow the workflow below.

## Report workflow

1. Identify the stack from the repository: framework, database, hosting, auth, email, payments, AI providers.
2. Read `references/checks.md`. For a narrow request ("check security"), use only that section.
3. Mark checks the app has no use for as N/A, with the reason (for example, no payments means 77 to 83 do not apply).
4. For each remaining check, inspect the code and config, then test the behavior locally or in staging where possible.
5. Give each check one status:
   - **PASS** - tested; record the command, request or screenshot that shows it.
   - **FAIL** - broken or missing; record the file and line.
   - **UNTESTED** - present in code or config but not exercised, or only the user can verify it (provider dashboard, DNS, backups). Say how to test it.
   - **N/A** - does not apply; record why.
6. Report, then stop. Fix only what the user asks to have fixed.

## Report

Start with counts per status and a one-line verdict, then a short security summary (checks 48-62, 91 and 101). Then list FAIL items, worst first (security, data loss and money before everything else), then UNTESTED items with how to test each, then PASS with evidence, then N/A. Keep the original check numbers. Never leave a check out silently; if the review covered only some sections, say which.

## Safety

- Run load tests, restore drills, attack payloads and payment tests only against local or staging systems, never production, unless the user explicitly says so.
- Never print secrets found during the review; name the file and line only.
- These checks are a review aid, not proof that a system is secure. Verify provider-specific limits against current provider docs.

Source: "103 Things Developers Should Know Before Shipping to Production", VikasBuilds (vikasbuilds.com), reviewed 29 November 2026. Condensed from the original.
