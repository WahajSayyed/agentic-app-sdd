<!--
Sync Impact Report:
- Version change: N/A → 1.0.0
- List of modified principles:
  - [PRINCIPLE_1_NAME] → I. Spec-First
  - [PRINCIPLE_2_NAME] → II. Three-Layer Architecture
  - [PRINCIPLE_3_NAME] → III. Async-First
  - [PRINCIPLE_4_NAME] → IV. Observability & Transitions
  - [PRINCIPLE_5_NAME] → V. Microservice Architecture
- Added sections: Technology Stack, Development Workflow
- Removed sections: N/A
- Templates requiring updates:
  - ✅ .specify/templates/plan-template.md (updated)
  - ✅ .specify/templates/spec-template.md (updated)
  - ✅ .specify/templates/tasks-template.md (updated)
- Follow-up TODOs: N/A
-->

# Agentic-SDLC Constitution

## Core Principles

### I. Spec-First
No code MUST be written without a corresponding written specification. This ensures all work is grounded in clear requirements and architectural design before implementation begins.

### II. Three-Layer Architecture
The system MUST maintain a strict separation between layers:
- **Agent Framework**: `src/`
- **API (Backend)**: `web/`
- **Frontend (UI)**: `ui/`
Layers MUST NEVER bleed into each other to ensure modularity and maintainability.

### III. Async-First
All database operations MUST use SQLAlchemy 2.0 async. All FastAPI endpoints MUST be asynchronous. This ensures the system remains highly responsive and handles concurrent requests efficiently.

### IV. Observability & Transitions
Structured logging and Server-Sent Events (SSE) status events MUST be implemented at every state transition. This provides transparency into the system's internal state and facilitates real-time monitoring and debugging.

### V. Microservice Architecture
The system MUST follow a microservice architectural pattern. This promotes scalability, fault isolation, and independent deployment of system components.

## Technology Stack

- **Agent Framework**: LangGraph
- **Backend**: FastAPI, SQLAlchemy 2.0 async, Alembic, asyncpg, PostgreSQL 14+
- **Frontend**: Next.js 14 App Router, TypeScript, Tailwind CSS, Recharts
- **Tooling**: uv (Python), npm (Node), ruff (linting)

## Development Workflow

All generated plans MUST pass a constitution check before implementation begins. This gate ensures that every feature adheres to the core principles and technical standards defined here.

## Governance

The constitution supersedes all other practices. Amendments to this document require a version increment and re-ratification. All pull requests and architectural reviews must verify compliance with these principles.

**Version**: 1.0.0 | **Ratified**: 2026-04-02 | **Last Amended**: 2026-04-02
