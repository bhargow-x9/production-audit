# vibeshipping

A Claude Code skill with 103 pre-launch checks: security, database, performance, reliability, deployment, payments, privacy and AI features.

- While you build, Claude applies the checks that fit the change.
- `/vibeshipping` gives a full report: pass, fail, untested or not applicable, security first.

## Install on another computer (Windows PowerShell)

This repo is private, so sign in to GitHub as its owner first (`gh auth login`).

```powershell
gh repo clone bhargow-x9/vibeshipping "$HOME\.claude\skills\vibeshipping"
```

To use it routinely while building, add this line to `~/.claude/CLAUDE.md`:

```markdown
When building or changing a website, web app or backend, use the vibeshipping skill.
```

Start a new Claude Code session afterwards. To update later, run `git pull` in the skill folder.

## Source

Checks condensed from "103 Things Developers Should Know Before Shipping to Production" by VikasBuilds (vikasbuilds.com), reviewed 29 November 2026. The original content belongs to its author; get permission before publishing this repo.
