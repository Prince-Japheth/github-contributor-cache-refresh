# GitHub Contributor Cache Refresh

Automation skill to remove an unwanted co-author (e.g. Claude) from GitHub's Contributors sidebar.

## What it does
1. Verifies git history has no `Co-Authored-By` trailers for the unwanted author.
2. Rewrites history with `git rebase --root` to strip them if present.
3. Force-pushes cleaned history.
4. Uses the default-branch rename trick to force GitHub's contributors widget to rebuild its cache (instant, instead of 24-72h).

## Usage
See `SKILL.md` for the full procedure.

## Requirements
- `gh` CLI authenticated
- `git`
