# Personal Ecosystem

An evolving overview of my approach to building independent software products, capturing engineering knowledge and developing publishable technical content with AI-assisted workflows.

## Working today

**Two milestones verified** · 25 December 2026 · [Status and evidence](STATUS.md)

```mermaid
flowchart TD
    chat["AI-assisted brief"] --> pr["Pull request"]
    vault["Obsidian and Markdown"] --> pr
    pr -->|Human approval| git["GitHub · main"]
    git -->|Push| actions["GitHub Actions"]
    actions -->|Eligible brief| board["GitHub Projects · Inbox"]
    board -->|Manual selection| research["Research"]
    research -.-> next["Automated research report"]
    classDef live fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef human fill:#fef3c7,stroke:#b45309,color:#78350f
    classDef future fill:#f1f5f9,stroke:#64748b,color:#334155,stroke-dasharray:5 4
    class chat,vault,git,actions,board live
    class pr,research human
    class next future
```

Green marks connected components. Amber marks human decisions. The dashed path is planned.

An end-to-end test turned one approved brief into one board card. The next step is to test whether a research report can help a person decide which ideas to pursue.

## Working principles

- Validate product demand before investing heavily in development.
- Use Git and Markdown as portable foundations.
- Keep project-specific decisions with code.
- Record evidence, alternatives, limitations and lessons learned.
- Combine Codex and Claude Code with independent review and human approval.
- Share only approved, non-sensitive summaries publicly.

## Project portfolio

Actual project links, screenshots, case studies and verified outcomes will appear as work progresses.

See [architecture notes](docs/architecture.md) for the longer-term design.

<details>
<summary>Longer-term plans</summary>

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

</details>
