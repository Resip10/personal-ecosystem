# Personal Ecosystem

An evolving overview of my approach to building independent software products, capturing engineering knowledge and developing publishable technical content with AI-assisted workflows.

## Working today

**Three milestones verified** · [Status and evidence](STATUS.md)

```mermaid
flowchart TD
    brief["Brief from chat or Obsidian"] -->|Approved pull request| main["GitHub · main"]
    main -->|GitHub Actions| inbox["Projects · Inbox"]
    inbox -->|Manual selection| research["Research"]
    research -->|On request| report["Report and decision"]
    report --> pause["Archive"]
    report -->|Proceed| plan["Specification and issue plan"]
    plan -.-> issues["Product issues"]
    issues -->|On request| queue["Read-only queue check"]
    queue -.-> delivery["Implementation and review"]
```

Only intake runs automatically. Dotted arrows mark handoffs still to be tested on a real product.

## Working principles

- Validate product demand before investing heavily in development.
- Use Git and Markdown as portable foundations.
- Keep project-specific decisions with code.
- Record evidence, alternatives, limitations and lessons learned.
- Use Codex by default, with independent review and owner approval.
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
