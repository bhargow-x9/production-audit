# production-audit

**Your AI wrote the app. Can you ship it?**

A Claude Code skill that audits your project against 103 production checks: security, database, performance, reliability, deployment, payments, privacy and AI features.

One rule: **a check passes only when the behavior was tested.** Code that merely looks right is marked `UNTESTED`, not `PASS`.

## Install

Inside Claude Code:

```
/plugin marketplace add bhargow-x9/production-audit
/plugin install production-audit@production-audit
```

Then open your project in a new session and ask:

```
Run a production audit on this project
```

## What you get

Every check ends up as `PASS` (with evidence), `FAIL` (with file and line), `UNTESTED` (with how to test it) or `N/A` (with the reason). Failures come first: security, data loss and money before everything else.

Illustration of the format, for a made-up app:

```
FAIL      49  SQL injection       api/search.ts:31 builds the query from user input
FAIL      22  Idempotency         double-clicking "Pay" creates two orders
UNTESTED   7  Restore test        backups configured; restore one to a test server
PASS      54  Password hashing    bcrypt, verified by signing up a test user
N/A       80  Proration           no subscriptions
```

It also works while you build: Claude applies the checks that fit the change you are making.

It reports, then stops. It changes nothing until you ask.

## Without the plugin system

```bash
git clone https://github.com/bhargow-x9/production-audit ~/.claude/skills/production-audit
```

Update later with `git pull` in that folder. To use it routinely, add to `~/.claude/CLAUDE.md`:

```markdown
When building or changing a website, web app or backend, use the production-audit skill.
```

## Limits

This is a review aid, not proof that a system is secure. Load tests, attack payloads and payment tests belong on local or staging systems, not production.

## Help

Found a check that is wrong or missing? [Open an issue](https://github.com/bhargow-x9/production-audit/issues). If the audit caught something real, a star helps others find it.

## Credit

The checks are condensed from "103 Things Developers Should Know Before Shipping to Production" by [VikasBuilds](https://vikasbuilds.com). This project is independent of VikasBuilds.
