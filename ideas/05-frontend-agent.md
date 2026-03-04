# Frontend Agent

## Summary

Cyber Fabric should include an **autonomous agent** that acts on frontend repositories without developer invocation — handling routine maintenance, reviews, and cross-repo tasks.

## Idea

- **Event-driven** — triggered by MR opened, dependency release, schedule, issue created — not by a developer sitting down to implement a spec
- **Cross-repo scope** — operates across all MFEs/fragments, not just one repo at a time
- Capabilities: dependency updates across repos, automated MR review against conventions, documentation generation, scaffolding new MFEs, CI failure triage
- **Complements Cyber Pilot** — Cyber Pilot handles spec-driven development (BRD → PRD → CODE); the Frontend Agent handles ongoing maintenance that has no spec as input
- **Safety model** — autonomous for safe tasks (lint fixes, doc updates, dep bumps); requires human approval for logic changes, deletions, cross-MFE modifications
