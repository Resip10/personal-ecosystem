---
name: docs-maintenance
description: Check and update repository documentation when a workflow, setup command, milestone, user-facing behavior or diagram changes. Use for README and documentation audits before a PR. Skip unrelated edits and ordinary note capture.
---

# Maintain documentation

1. Read AGENTS.md and inspect the relevant diff, implementation and test evidence. For an audit, compare documented steps with the current files. Identify what a reader would do incorrectly.
2. Update only affected guidance. Lead with the outcome or next action. Link to one detailed source. Separate verified behavior, manual approvals and planned work. Preserve historical records.
3. Compare README.md, STATUS.md and docs/architecture.md. Keep the public summary self-contained. Check every new link and diagram label for private names, URLs and internal plans. Obtain explicit publication approval before pushing.
4. Resolve changed relative links from the source file, including case, URL encoding and anchors. Check diagram transitions against the workflow. Render changed diagrams locally when possible. Report any unverified rendering. Keep private content local.
5. Run `git diff --check` and check staged changes with `git diff --cached --check`. Summarize edits, evidence and remaining gaps. If nothing is stale, report that without rewriting files.
