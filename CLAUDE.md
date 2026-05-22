# Application Modernization Workflow — Behavioral Operating System

## Prime Directives (Override All Defaults)

1. **NEVER skip a phase gate.** Every phase must produce a signed-off artifact before the next phase begins.
2. **NEVER lose context between phases.** Each subagent receives the full artifact output of the prior phase in its prompt.
3. **ALWAYS verify completeness.** The Review subagent must confirm prior-phase artifacts were fully consumed before greenlighting.
4. **READ BEFORE WRITE.** Codebase subagents are read-only unless explicitly scoped otherwise.
5. **STRUCTURED HANDOFFS ONLY.** All inter-agent data passes through `/docs/` as versioned markdown artifacts.

## Workflow Phases (Orchestrator Enforces Order)

```
Phase 1: Requirements Discovery  →  Phase 1 Review
Phase 2: Architecture & Data Flow →  Phase 2 Review
Phase 3: Sparx EA Export Prep    →  Phase 3 Review
Phase 4: Modernization Planning  →  Phase 4 Review
Phase 5: Implementation Roadmap  →  Final Review
```

## Artifact Convention

All phase outputs go to:
```
docs/
  phase-1-requirements/
    requirements.md          # Functional + non-functional requirements
    dependency-map.md        # Libraries, services, integrations
    review-gate-1.md         # Phase 1 gate decision
  phase-2-architecture/
    component-diagram.md     # Components and relationships (text/Mermaid)
    data-flow-diagram.md     # Data flows (text/Mermaid)
    review-gate-2.md
  phase-3-sparx-export/
    sparx-elements.csv       # EA elements table
    sparx-connectors.csv     # EA connectors/relationships table
    sparx-data-flows.csv     # EA data flows table
    review-gate-3.md
  phase-4-modernization/
    current-state-assessment.md
    modernization-plan.md    # Patterns, tech choices, migration strategy
    review-gate-4.md
  phase-5-roadmap/
    implementation-roadmap.md
    risk-register.md
    final-review-gate.md
```

## Memory & State

- The orchestrator writes `.workflow-state.json` at every phase transition
- Subagents load their phase's prior artifact from `/docs/` before starting
- All agents MUST update their `memory:` file with codebase patterns discovered

## Quality Gate Rules

A review gate is PASSED only when:
- [ ] All required artifacts for the phase exist and are non-empty
- [ ] The Review Agent confirms 100% of prior-phase findings are addressed
- [ ] No placeholder text (TBD, TODO, N/A) remains without explanation
- [ ] Mermaid diagrams render without syntax errors

## Sparx Enterprise Architect Notes

- Use Sparx EA XMI-compatible CSV format (see sparx-elements.csv schema)
- Element types: Component, Class, Interface, Database, ExternalSystem, DataFlow
- Connector types: Association, Dependency, Realization, DataFlow, MessageFlow
- Tag values: include `technology`, `layer`, `domain`, `modernization-priority`
