# Personal Ecosystem

How I evaluate product ideas, build software with Codex and document what I learn.

**Three milestones verified** · [Status and evidence](STATUS.md) · [Architecture](docs/architecture.md)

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

Only intake runs automatically. Dotted arrows show steps still to test on a real product.

Changes require independent review and owner approval. I publish only approved summaries.
