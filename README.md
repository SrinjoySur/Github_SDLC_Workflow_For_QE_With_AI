# Agentic SDLC Workflow

This workspace defines a GitHub Copilot workflow that takes a work item through requirements, design, implementation, review, verification, and pull request preparation. **SDLC Orchestrator** is the only user-selectable agent in this workflow; its specialists and workers are invoked as subagents.

The definitions are instructions for an agent, not a standalone application or a deterministic workflow engine. Tool availability, permissions, model behavior, and the selected VS Code harness affect execution.

## Getting Started

1. Open this workspace in VS Code with GitHub Copilot and a session that supports custom agents and subagents.
2. Select **SDLC Orchestrator** from the agent picker. Supply an existing tracker item, or a story, local document, or knowledge-base reference.
3. Answer the orchestrator's questions and review its proposals. Approve only the ticket changes, design, plan, commits, and pull request actions you want performed.
4. Follow the phase and blocker updates. To resume later, select the orchestrator and provide the run's `.github/sdlc/state.json`.

Example requests:

```text
Run the SDLC workflow for this existing work item: <issue URL or ID>.
```

```text
Analyze this document: <path>. Prepare a work item for my current sprint and run the SDLC workflow after I approve it.
```

### Prerequisites

- Access to the target repository, its development and test toolchain, and any services needed by the work item.
- Configured and authenticated integrations for the selected tracker and source, such as Jira/Confluence, Azure DevOps, GitHub, or a document reader. Other platforms require a compatible available integration. A local file or knowledge-base source is not itself a tracker ticket.
- A discoverable destination project, board or team, active sprint, work-item type, and supported story-point field when creating a ticket. The BA asks for missing identifiers and confirmation rather than guessing.
- A Figma integration when an applicable frontend design is supplied, and Playwright tooling plus an accessible target when browser verification is required.
- Nested subagent support for parallel implementation, review, and verification. The workspace enables `chat.subagents.allowInvocationsFromSubagents` for the VS Code Local harness; support and tool names vary by harness. If required delegation or a tool is unavailable, the workflow reports a blocker rather than claiming success.

Credentials must be configured through the relevant integration, not pasted into questions, state files, reports, or chat responses.

## Workflow

```mermaid
flowchart TD
    Start["Existing work item or source material"] --> Source{"Existing tracker item?"}
    Source -- Yes --> Requirements["1. Requirements"]
    Source -- No --> BA["BA: analyze source and propose sprint ticket"]
    BA --> TicketApproval{"Approve ticket and actions?"}
    TicketApproval -- Yes --> Ticket["Create and verify canonical ticket"]
    TicketApproval -- No --> Hold["Pause or resolve blocker"]
    Ticket --> Requirements
    Requirements --> ReqApproval{"Approve requirements and tracker action?"}
    ReqApproval -- Yes --> Architecture["2. Architecture"]
    ReqApproval -- No --> Hold
    Architecture --> DesignReview["3. Design review"]
    DesignReview --> DesignApproval{"Approve design?"}
    DesignApproval -- No --> Architecture
    DesignApproval -- Yes --> Planning["4. Implementation planning"]
    Planning --> PlanApproval{"Approve plan?"}
    PlanApproval -- No --> Planning
    PlanApproval -- Yes --> Implementation["5. Implementation and integration"]
    Implementation --> CodeReview["6. Independent code review"]
    CodeReview --> ReviewGate{"Review outcome"}
    ReviewGate -- Findings --> Implementation
    ReviewGate -- Blocked --> Hold
    ReviewGate -- Passed --> Verification["7. Test and documentation verification"]
    Verification --> QualityGate{"Quality outcome"}
    QualityGate -- Failed --> Architecture
    QualityGate -- Blocked --> Hold
    QualityGate -- Passed --> PRApproval{"Approve PR actions?"}
    PRApproval -- No --> Hold
    PRApproval -- Yes --> PR["8. Commit, push, and create PR"]
    PR --> Tracker["Approved PR-linked tracker comment and status update"]
```

The BA intake is part of the requirements phase. An existing item is used directly; document and knowledge-base intake proposes a new ticket, verifies its sprint and estimate, and then uses that ticket as the canonical source. The workflow asks for approval before external changes. A failed or blocked verification gate cannot advance to PR; a failure returns to architecture assessment, design review, approved repair, code review, and verification.

Frontend and backend are independently optional. A side is implemented only for a feature explicitly requested by the ticket and approved in requirements and the plan. When both sides have independent work, their workers can run concurrently after agreeing on a contract. Applicable cross-component integration must be checked before code review. Supplied frontend references, including Figma links, are passed to the frontend worker when frontend work is in scope.

## Agent Delegation

```mermaid
flowchart TD
    User["User"] --> O["SDLC Orchestrator"]
    O --> BA["Business Analyst"]
    O --> R["Requirements"]
    O --> A["Architecture"]
    O --> D["Design Review"]
    O --> P["Planning"]
    O --> I["Implementation"]
    O --> C["Code Review"]
    O --> V["Verification"]
    O --> PR["Pull Request"]
    I --> BE["Backend worker"]
    I --> FE["Frontend worker"]
    C --> CC["Correctness"]
    C --> CS["Security and dependencies"]
    C --> CT["Test coverage"]
    C --> CM["Maintainability"]
    V --> VU["Unit tests"]
    V --> VI["Integration tests"]
    V --> VB["Browser tests"]
    V --> VD["Documentation quality"]
```

| Coordinator or specialist | Responsibility | Definition |
| --- | --- | --- |
| Orchestrator | Questions, approvals, state, delegation, and recovery | [Orchestrator](.github/agents/sdlc-orchestrator.agent.md) |
| Business Analyst | Source intake and approved sprint-ticket creation | [Business Analyst](.github/agents/sdlc-business-analyst.agent.md) |
| Requirements | Clarify the canonical work item and record requirements | [Requirements](.github/agents/sdlc-requirements.agent.md) |
| Architecture and Design Review | Propose, review, and revise the design | [Architecture](.github/agents/sdlc-architecture.agent.md), [Design Review](.github/agents/sdlc-design-review.agent.md) |
| Planning | Create dependency-ordered implementation tasks | [Planning](.github/agents/sdlc-planning.agent.md) |
| Implementation | Coordinate optional frontend/backend work and integration | [Implementation](.github/agents/sdlc-implementation.agent.md) |
| Code Review | Coordinate independent reviews and an HTML report | [Code Review](.github/agents/sdlc-code-review.agent.md) |
| Verification | Coordinate tests, documentation checks, and an HTML quality report | [Verification](.github/agents/sdlc-verification.agent.md) |
| Pull Request | Prepare and, when authorized, create the PR and update the tracker | [Pull Request](.github/agents/sdlc-pull-request.agent.md) |

Worker definitions are in [.github/agents](.github/agents). Workers are hidden from the picker and receive their scope from their coordinator. Parallel workers have separate responsibilities and should not edit the same files or shared test resources.

## State and Recovery

```mermaid
flowchart LR
    O["Orchestrator"] --> State["state.json: phases, decisions, Q&A, evidence"]
    State --> QA["user-qa.json: derived subagent view"]
    QA --> Workers["Specialists and workers"]
    Workers --> O
    State --> Resume["Resume in a later session"]
    Resume --> Check["Reconcile repository, artifacts, approvals, and external actions"]
    Check --> O
```

The orchestrator is instructed to update `.github/sdlc/state.json` at phase transitions and other meaningful checkpoints. It contains the canonical work-item identity, phase progress, Q&A, decisions, approvals, reported worker outcomes, evidence, and available token usage. `.github/sdlc/user-qa.json` is a derived view for subagents and can be reconstructed from state.

On resume, the orchestrator should validate the checkpoint and reconcile it with the current repository and external systems. The state file does not restore missing code, documents, credentials, or remote services. An interrupted external action must be checked before retrying to avoid duplicate tickets, comments, or PRs. Checkpoints are not a guarantee against losing changes made between updates.

Token counts are recorded only when attributable telemetry is available. Unavailable counts remain unknown; partial measurements are not presented as a complete run total.

## Artifacts

Default paths may differ when the repository or user specifies another location:

| Artifact | Default location | Purpose |
| --- | --- | --- |
| Requirements | `requirements.md` | Approved, traceable requirements and scope |
| Architecture | `architecture.md` | Components, responsibilities, data flow, and design |
| Design review | `design-review.md` | Findings, decisions, and risks |
| Implementation plan | `impl-plan.md` | Prioritized tasks, dependencies, and checks |
| Checkpoint | `.github/sdlc/state.json` | Run state and canonical Q&A |
| Q&A handoff | `.github/sdlc/user-qa.json` | Derived answers for subagents |
| Code review report | `.github/sdlc/reports/<run-id>/code-review-<invocation-id>.html` | Independent review findings and evidence |
| Quality report | `.github/sdlc/reports/<run-id>/quality-report.html` | Test, code, and documentation quality evidence |

These are generated during a workflow run; they are not created merely by opening the workspace. The orchestrator is instructed not to stage, commit, push, or upload state and Q&A files without explicit approval.

## Tracker and PR Handoffs

For Jira, the workflow requests approval to move the canonical issue from `To Do` to `In Progress` after requirements and from `In Progress` to `In Review` after PR creation. It separately requests approval to post a comment summarizing the work and linking the PR. Actual available transitions and issue status are checked before changes.

For Azure DevOps, GitHub Issues, or another supported tracker, the workflow discovers the configured status mapping and asks for approval. GitHub Issues may require a configured Projects status field for in-progress and review states. Unsupported or ambiguous mappings remain blocked; they are not treated as successful updates.

The PR description includes a summary, changed files, test evidence, known limitations, and a reviewer checklist. Creating a PR is not merging it; merging requires separate authorization and applicable repository checks.