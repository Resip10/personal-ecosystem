# Personal Ecosystem

An evolving overview of my approach to building independent software products, capturing engineering knowledge and developing publishable technical content with AI-assisted workflows.

**Current status: initial repository setup and documentation.** The diagram describes a target architecture, not a fully deployed system.

## Ecosystem

```mermaid
flowchart LR
    Ideas[Product ideas] --> Validation[Validation]
    Validation --> Projects[Independent projects]
    Projects --> Tasks[GitHub Issues and Projects]
    Tasks --> Build[AI-assisted implementation]
    Build --> Review[Review and testing]
    Review --> Docs[Engineering documentation]
    Docs --> Knowledge[Reusable knowledge]
    Knowledge --> Content[Articles and technical content]
    Docs --> Overview[Approved project summaries]
```

## Working principles

- Validate product demand before investing heavily in development.
- Use Git and Markdown as portable foundations.
- Keep project-specific decisions with code.
- Record evidence, alternatives, limitations and lessons learned.
- Combine Codex and Claude Code with independent review and human approval.
- Share only approved, non-sensitive summaries publicly.

## Project portfolio

Actual project links, screenshots, case studies and verified outcomes will appear as work progresses.

## Planned workflow

```mermaid
flowchart LR
    Issue[Issue] --> Branch[Isolated branch]
    Branch --> PR[Pull request]
    PR --> Review[Independent review]
    Review --> Approval[Human approval]
    Approval --> Merge[Merge]
    Merge --> Log[Engineering log]
    Log --> Findings[Reusable findings]
```

## Current focus

Initial architecture, documentation and tooling setup. No products or automated pipelines are claimed to be live yet.

See [architecture notes](docs/architecture.md) and [status](STATUS.md).
