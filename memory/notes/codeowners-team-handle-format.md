---
title: CODEOWNERS teams use organization/team handles
type: gotcha
scope: .github/CODEOWNERS
confidence: 0.99
sources: [35]
updated: 2026-12-24
---
GitHub CODEOWNERS team references must use `@organization/team-slug`, not nested team paths.
The checked-out file uses `@burnt-labs/burnt-engineering/burnt-protocol` and `@burnt-labs/burnt-engineering/burnt-devops`; these extra path components invalidate the owner references.
PR #35 proposes `@burnt-labs/burnt-protocol` and `@burnt-labs/burnt-devops` while preserving the ownership patterns.
When reviewing ownership edits, check handle syntax and GitHub's CODEOWNERS validation rather than treating a matching path pattern as proof of effective ownership.
