# /modernize — Start or Resume the Modernization Workflow

Invoke the modernization orchestrator to begin a full hub-and-spoke 
application analysis and modernization planning pipeline.

## Usage

```
/modernize
/modernize resume
/modernize status
/modernize phase <N>
```

## What This Does

This command hands control to @modernization-orchestrator, which will:

1. Ask you for the codebase path (on first run)
2. Run 5 analysis phases with review gates between each
3. Produce structured artifacts in `/docs/`
4. Export Sparx EA-compatible CSV files

## Phases

| Phase | Agent | Output |
|-------|-------|--------|
| 1 — Requirements Discovery | @requirements-discoverer | Functional + NFRs, dependency map |
| 1R — Review Gate | @modernization-reviewer | Gate decision with gaps |
| 2 — Architecture Mapping | @architecture-mapper | C4 diagrams, data flows (Mermaid) |
| 2R — Review Gate | @modernization-reviewer | Gate decision |
| 3 — Sparx EA Export | @sparx-exporter | CSV files for EA import |
| 3R — Review Gate | @modernization-reviewer | Gate decision |
| 4 — Modernization Plan | @modernization-planner | Current state + target arch + strategy |
| 4R — Review Gate | @modernization-reviewer | Gate decision |
| 5 — Implementation Roadmap | @roadmap-builder | Gantt, work breakdown, risk register |
| 5R — Final Review | @modernization-reviewer | Final gate decision |

## Resuming

If a previous run was interrupted:
```
/modernize resume
```
The orchestrator reads `.workflow-state.json` and picks up from the last passed gate.

## Output Location

All artifacts land in:
```
docs/
  phase-1-requirements/
  phase-2-architecture/
  phase-3-sparx-export/
  phase-4-modernization/
  phase-5-roadmap/
```

---
Use @modernization-orchestrator if you need direct orchestrator access.
