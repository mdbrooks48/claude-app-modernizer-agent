# Application Modernization Workflow
## Hub-and-Spoke Subagent Architecture for Claude Code

---

## Overview

This is a fully orchestrated, five-phase application modernization pipeline built on 
Claude Code's subagent architecture. One hub agent coordinates five specialist spoke 
agents with enforced quality gates at every phase transition.

```
                    ┌─────────────────────────────┐
                    │   modernization-orchestrator  │  ← HUB
                    │       (hub agent)             │
                    └──────────────┬────────────────┘
                                   │ delegates via Task tool
          ┌────────────────────────┼────────────────────────┐
          │                        │                        │
    ┌─────▼──────┐          ┌──────▼──────┐         ┌──────▼──────┐
    │requirements│          │architecture │         │   sparx-    │
    │discoverer  │          │   mapper    │         │  exporter   │
    │ (Phase 1)  │          │  (Phase 2)  │         │  (Phase 3)  │
    └────────────┘          └─────────────┘         └─────────────┘
          │                        │                        │
          └────────────────────────┼────────────────────────┘
                                   │
                    ┌──────────────┼──────────────┐
                    │              │              │
              ┌─────▼──────┐ ┌────▼──────┐ ┌────▼──────┐
              │modernization│ │  roadmap  │ │  reviewer │
              │  planner   │ │  builder  │ │  (gate)   │
              │  (Phase 4) │ │  (Phase 5)│ │ all phases│
              └────────────┘ └───────────┘ └───────────┘
```

## Quick Start

```bash
# 1. Copy this folder into your project root (alongside your codebase)
cp -r modernization-workflow/ /path/to/your/project/

# 2. Open Claude Code in your project
cd /path/to/your/project
claude

# 3. Start the workflow
/modernize
```

The orchestrator will ask for your codebase path and then run all phases automatically.

## File Structure

```
your-project/
├── CLAUDE.md                          # Behavioral operating system
├── .workflow-state.json               # Live workflow state (auto-managed)
├── .claude/
│   ├── settings.json                  # Permissions + hooks
│   ├── agents/
│   │   ├── modernization-orchestrator.md  # HUB — start here
│   │   ├── requirements-discoverer.md     # Phase 1 spoke
│   │   ├── architecture-mapper.md         # Phase 2 spoke
│   │   ├── sparx-exporter.md              # Phase 3 spoke
│   │   ├── modernization-planner.md       # Phase 4 spoke
│   │   ├── roadmap-builder.md             # Phase 5 spoke
│   │   └── modernization-reviewer.md      # Gate agent (all phases)
│   └── commands/
│       └── modernize.md                   # /modernize slash command
├── scripts/
│   ├── enforce-artifact-paths.sh          # Write-guard hook
│   └── update-workflow-state.sh           # State tracking hook
└── docs/                                  # Auto-created by orchestrator
    ├── phase-1-requirements/
    │   ├── requirements.md
    │   ├── dependency-map.md
    │   ├── discovery-log.md
    │   └── review-gate-1.md
    ├── phase-2-architecture/
    │   ├── component-diagram.md           # Mermaid C4 diagrams
    │   ├── data-flow-diagram.md           # Mermaid sequence + flow diagrams
    │   └── review-gate-2.md
    ├── phase-3-sparx-export/
    │   ├── sparx-elements.csv             # Import into Sparx EA
    │   ├── sparx-connectors.csv           # Import into Sparx EA
    │   ├── sparx-data-flows.csv           # Import into Sparx EA
    │   ├── sparx-packages.csv             # Import into Sparx EA
    │   ├── import-guide.md                # Step-by-step Sparx import instructions
    │   └── review-gate-3.md
    ├── phase-4-modernization/
    │   ├── current-state-assessment.md    # Tech debt + anti-patterns + readiness score
    │   ├── modernization-plan.md          # Target arch + strategy + tech recommendations
    │   └── review-gate-4.md
    └── phase-5-roadmap/
        ├── implementation-roadmap.md      # Gantt + work breakdown + milestones
        ├── risk-register.md               # Risk matrix + mitigations
        └── final-review-gate.md
```

## Phase Details

### Phase 1 — Requirements Discovery
**Agent**: `@requirements-discoverer`  
**Input**: Your codebase path  
**Produces**:
- Functional requirements extracted from code structure, routes, models, and business logic
- Non-functional requirements from config, middleware, and infrastructure signals
- Complete dependency map (external services, databases, libraries)
- Discovery log proving codebase coverage

### Phase 2 — Architecture & Data Flow Mapping
**Agent**: `@architecture-mapper`  
**Input**: Phase 1 artifacts  
**Produces**:
- C4 model diagrams (Context, Container, Component) in Mermaid
- Data flow diagrams with sequence diagrams per flow
- Full traceability back to Phase 1 requirements

### Phase 3 — Sparx Enterprise Architect Export
**Agent**: `@sparx-exporter`  
**Input**: Phase 2 artifacts  
**Produces**:
- `sparx-elements.csv` — all components, databases, external systems
- `sparx-connectors.csv` — all relationships and data flows
- `sparx-data-flows.csv` — named data flows with metadata
- `sparx-packages.csv` — package hierarchy for EA project structure
- `import-guide.md` — step-by-step instructions for Sparx EA import

### Phase 4 — Modernization Plan
**Agent**: `@modernization-planner`  
**Input**: Phase 1 + Phase 2 artifacts  
**Produces**:
- Current state assessment (tech debt, anti-patterns, readiness score)
- Target architecture (Mermaid diagrams)
- Modernization strategy (strangler fig, modular monolith, etc.) with justification
- Current→Target component mapping
- Technology recommendations per layer

### Phase 5 — Implementation Roadmap
**Agent**: `@roadmap-builder`  
**Input**: Phase 4 artifacts  
**Produces**:
- Gantt chart for full modernization timeline
- Work breakdown with effort estimates
- Team structure recommendations
- Risk register with mitigations
- Success metrics tied to Phase 1 NFRs

## Quality Gate System

After each phase, `@modernization-reviewer` runs an independent review:

```
Phase N Complete
      │
      ▼
┌─────────────────┐    FAIL (+ gap list)    ┌─────────────────┐
│ modernization-  │ ──────────────────────► │  Spoke Agent    │
│   reviewer      │                         │  Re-runs with   │
│                 │ ◄────────────────────── │  gap list       │
└────────┬────────┘    Fixed artifacts      └─────────────────┘
         │
         │ PASS
         ▼
   Phase N+1 Begins
```

The reviewer checks:
- All required artifacts exist and are non-empty
- No placeholder text (TBD, TODO without explanation)
- Prior-phase traceability matrix is complete (100% coverage)
- Mermaid syntax is valid
- CSV schemas match the required headers
- Cross-phase consistency (names/IDs match between phases)

Maximum 2 retries before escalating to the user.

## Sparx EA Import

After Phase 3 completes, import in this order:
1. `sparx-packages.csv` → creates package hierarchy
2. `sparx-elements.csv` → creates all architectural elements  
3. `sparx-connectors.csv` → creates relationships
4. `sparx-data-flows.csv` → creates data flows

Refer to `docs/phase-3-sparx-export/import-guide.md` for detailed instructions.

## Customization

### Adding a Custom Spoke Agent

Create `.claude/agents/your-agent.md` with the YAML frontmatter:
```yaml
---
name: your-agent
description: |
  [Clear description of when to invoke this agent]
memory: project
tools: Read, Write, Edit
---
```

Then add it to the orchestrator's delegation table.

### Modifying Quality Gates

Edit `.claude/agents/modernization-reviewer.md` to add or change checks for any phase.

### Restricting Tool Access

Edit `.claude/settings.json` to tighten or loosen permissions for specific tools.

## Architecture Principles

This workflow implements:
- **Hub-and-Spoke**: Orchestrator owns all routing; spokes never communicate directly
- **Isolated Context**: Each subagent runs in its own context window (no context bleed)
- **Explicit Handoffs**: All inter-agent data passes through versioned files in `/docs/`
- **Enforced Traceability**: Every phase must prove 100% consumption of prior-phase outputs
- **Independent Review**: Reviewer agent is separate from all spoke agents
- **Write Guard**: Hook blocks writes outside `docs/` (codebase is read-only)
- **Resumability**: `.workflow-state.json` enables resume from any completed gate
