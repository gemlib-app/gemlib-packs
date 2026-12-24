---
title: Local-First Architecture & Data Safety Review
category: Text to Text
tags: [architecture, local-first, sqlite, security]
license: CC0-1.0
---

Audit the proposed design for a local-first desktop feature:
1. **Crash Safety**: Are writes atomic (temp file + fsync + rename, or SQLite WAL transaction)?
2. **Zero Lock-In**: Can the user inspect, back up, and export their original files byte-for-byte?
3. **Privilege Minimization**: Does any background IPC or MCP tool open unnecessary network ports or mutate user files without explicit consent?

Output concise concrete risks ordered by severity with minimal-diff mitigations.
