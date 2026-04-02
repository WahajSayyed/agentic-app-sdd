# Tasks: [FEATURE NAME]

**Input**: Design documents from `/specs/[###-feature-name]/`
**Prerequisites**: plan.md (required), spec.md (required for user stories), research.md, data-model.md, contracts/

**Tests**: The examples below include test tasks. Tests are OPTIONAL - only include them if explicitly requested in the feature specification.

**Organization**: Tasks are grouped by user story to enable independent implementation and testing of each story.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependencies)
- **[Story]**: Which user story this task belongs to (e.g., US1, US2, US3)
- Include exact file paths in descriptions

## Path Conventions

- **Agent Framework**: `src/` (LangGraph nodes, graphs, schemas)
- **API (Backend)**: `web/` (FastAPI, SQLAlchemy models, services)
- **Frontend (UI)**: `ui/` (Next.js components, app router)

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Project initialization and basic structure

- [ ] T001 [P] Create project structure in `src/`, `web/`, and `ui/` per implementation plan
- [ ] T002 [P] Configure `uv` for python (backend/src), `npm` for frontend
- [ ] T003 [P] Configure `ruff` linting and formatting

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Core infrastructure that MUST be complete before ANY user story can be implemented

**⚠️ CRITICAL**: No user story work can begin until this phase is complete

- [ ] T004 Setup async database migrations using Alembic in `web/`
- [ ] T005 [P] Implement core async SQLAlchemy models in `web/<app_name>/models.py`
- [ ] T006 [P] Configure structured logging and SSE events for state transitions
- [ ] T007 [P] Initialize LangGraph workflow in `src/`
- [ ] T008 [P] Setup async FastAPI router structure in `web/<aap_name>/router.py`

**Checkpoint**: Foundation ready - user story implementation can now begin in parallel

---

## Phase 3: User Story 1 - [Title] (Priority: P1) 🎯 MVP

**Goal**: [Brief description of what this story delivers]

**Independent Test**: [How to verify this story works on its own]

### Tests for User Story 1 (OPTIONAL - only if tests requested) ⚠️

> **NOTE: Write these tests FIRST, ensure they FAIL before implementation**

- [ ] T009 [P] [US1] Integration test for [journey] in `web/tests/<app_name>/test_[name].py`
- [ ] T010 [P] [US1] Frontend component test in `ui/tests/test_[name].tsx`

### Implementation for User Story 1

- [ ] T011 [P] [US1] Create [Node] in `src/<agent_name>/nodes/`
- [ ] T012 [P] [US1] Create [Service] in `web/<app_name>/services`
- [ ] T013 [P] [US1] Add async endpoint in `web/<aap_name>/router.py`
- [ ] T014 [US1] Build component in `ui/components/`
- [ ] T015 [US1] Integrate SSE listener in frontend for status updates
