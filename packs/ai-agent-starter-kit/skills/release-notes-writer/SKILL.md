---
name: release-notes-writer
description: Turn raw Git commit logs and PR summaries into concise, user-facing release notes grouped by New, Improved, and Fixed.
license: CC0-1.0
---

# Release Notes Writer

## Instructions
1. Group changes strictly into three headings: **New**, **Improved**, and **Fixed**.
2. Lead every bullet with the user-visible outcome, not internal file names or refactor details.
3. Keep each bullet to one clear sentence (<= 24 words).
4. Highlight any breaking changes or migration steps in a callout box at the top.
5. Omit internal CI, formatting, or lockfile churn unless it affects end users.
