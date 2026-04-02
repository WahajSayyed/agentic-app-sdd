# Implementation Plan: [FEATURE]

**Branch**: `[###-feature-name]` | **Date**: [DATE] | **Spec**: [link]
**Input**: Feature specification from `/specs/[###-feature-name]/spec.md`

**Note**: This template is filled in by the `/speckit.plan` command. See `.specify/templates/plan-template.md` for the execution workflow.

## Summary

[Extract from feature spec: primary requirement + technical approach from research]

## Technical Context

**Agent Framework**: LangGraph
**Backend**: FastAPI, SQLAlchemy 2.0 async, Alembic, asyncpg, PostgreSQL 14+
**Frontend**: Next.js 14 App Router, TypeScript, Tailwind CSS, Recharts
**Tooling**: uv (Python), npm (Node), ruff (linting)
**Architecture**: Microservice-ready, Three-layer (Agent, API, Frontend)

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

- [ ] **I. Spec-First**: Is there a written specification?
- [ ] **II. Three-Layer Architecture**: Does the design respect `src/`, `web/`, and `ui/` boundaries?
- [ ] **III. Async-First**: Are all DB operations and API endpoints asynchronous?
- [ ] **IV. Observability**: Is structured logging and SSE status events planned for transitions?
- [ ] **V. Microservice Architecture**: Is the feature designed for a microservice environment?

## Project Structure

### Documentation (this feature)

```text
specs/[###-feature]/
├── plan.md              # This file (/speckit.plan command output)
├── research.md          # Phase 0 output (/speckit.plan command)
├── data-model.md        # Phase 1 output (/speckit.plan command)
├── quickstart.md        # Phase 1 output (/speckit.plan command)
├── contracts/           # Phase 1 output (/speckit.plan command)
└── tasks.md             # Phase 2 output (/speckit.tasks command - NOT created by /speckit.plan)
```

### Source Code (Three-Layer Architecture)

```text
src/                     # Agent Framework (LangGraph)
├── <agent_name>/   
    ├── nodes/
    ├── graphs/
    └── schema/

├── web/                                # FastAPI backend
│   ├── main.py                         # App entry point, CORS, router registration
│   ├── database.py                     # SQLAlchemy async engine and session
│   ├── <app_name aka feature module>/                     # feature module
│   │   ├── models.py                   # Execution ORM model
│   │   ├── schemas.py                  # Pydantic request/response schemas
│   │   ├── crud.py                     # DB operations
│   │   └── router.py                   # REST endpoints + SSE stream

ui/                      # Frontend (Next.js)
├── components/
├── hooks/
└── app/
```

**Structure Decision**: [Document the selected structure and reference the real
directories captured above]

## Complexity Tracking

> **Fill ONLY if Constitution Check has violations that must be justified**

| Violation | Why Needed | Simpler Alternative Rejected Because |
|-----------|------------|-------------------------------------|
| [e.g., 4th project] | [current need] | [why 3 projects insufficient] |
| [e.g., Repository pattern] | [specific problem] | [why direct DB access insufficient] |
