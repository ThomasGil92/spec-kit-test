---

description: "Task list template for feature implementation"
---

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

- **Single project**: `src/`, `tests/` at repository root
- **Web app**: `backend/src/`, `frontend/src/`
- **Mobile**: `api/src/`, `ios/src/` or `android/src/`
- Paths shown below assume single project - adjust based on plan.md structure

<!-- 
  ============================================================================
  IMPORTANT: The tasks below are SAMPLE TASKS for illustration purposes only.
  
  The /speckit.tasks command MUST replace these with actual tasks based on:
  - User stories from spec.md (with their priorities P1, P2, P3...)
  - Feature requirements from plan.md
  - Entities from data-model.md
  - Endpoints from contracts/
  
  Tasks MUST be organized by user story so each story can be:
  - Implemented independently
  - Tested independently
  - Delivered as an MVP increment
  
  DO NOT keep these sample tasks in the generated tasks.md file.
  ============================================================================
-->

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Project initialization and basic structure

- [ ] T001 Create project structure per implementation plan
- [ ] T002 Initialize Next.js project with latest stable version and TypeScript strict mode
- [ ] T003 [P] Configure ESLint, Prettier, and strict TypeScript settings
- [ ] T004 [P] Setup Tailwind CSS with design system foundation
- [ ] T005 [P] Configure Jest, React Testing Library, and Playwright for testing
- [ ] T006 [P] Setup Lighthouse CI for Core Web Vitals monitoring

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Core infrastructure that MUST be complete before ANY user story can be implemented

**⚠️ CRITICAL**: No user story work can begin until this phase is complete

Examples of foundational tasks (adjust based on your project):

- [ ] T007 Setup Clean Architecture directory structure (domain/, use_cases/, adapters/, infrastructure/)
- [ ] T008 [P] Implement domain entities and value objects with TypeScript interfaces
- [ ] T009 [P] Setup repository interfaces and dependency injection container
- [ ] T010 [P] Configure API routing with Next.js App Router
- [ ] T011 Create base models/entities that all stories depend on
- [ ] T012 Configure error handling and logging infrastructure
- [ ] T013 Setup environment configuration management
- [ ] T014 [P] Implement accessibility testing setup and baseline checks

**Checkpoint**: Foundation ready - user story implementation can now begin in parallel

---

## Phase 3: User Story 1 - [Title] (Priority: P1) 🎯 MVP

**Goal**: [Brief description of what this story delivers]

**Independent Test**: [How to verify this story works on its own]

### Tests for User Story 1 (MANDATORY - 80% coverage requirement) ⚠️

> **CRITICAL: Tests MUST be written FIRST and FAIL before implementation**
> **Target**: 80% minimum coverage for all business logic

- [ ] T015 [P] [US1] Unit test for [Entity] business logic in tests/unit/test_[entity].ts
- [ ] T016 [P] [US1] Unit test for [Service] business logic in tests/unit/test_[service].ts
- [ ] T017 [P] [US1] Integration test for [endpoint] in tests/integration/test_[endpoint].ts
- [ ] T018 [P] [US1] E2E test for critical user journey in tests/e2e/test_[journey].spec.ts
- [ ] T019 [P] [US1] Accessibility test for UI components in tests/a11y/test_[component].ts

### Implementation for User Story 1

- [ ] T020 [P] [US1] Create [Entity] domain model in domain/entities/[entity].ts
- [ ] T021 [P] [US1] Create [ValueObject] in domain/value_objects/[object].ts
- [ ] T022 [US1] Implement [UseCase] in use_cases/[use_case].ts (depends on T020, T021)
- [ ] T023 [US1] Implement [Repository] adapter in adapters/repositories/[repository].ts
- [ ] T024 [US1] Implement [Controller/Handler] in adapters/controllers/[controller].ts
- [ ] T025 [US1] Add UI components following UI/UX Pro Max standards
- [ ] T026 [US1] Add validation and error handling with TypeScript strict types
- [ ] T027 [US1] Add logging and monitoring for user story 1 operations
- [ ] T028 [US1] Performance optimization to meet Core Web Vitals targets

**Checkpoint**: At this point, User Story 1 should be fully functional and testable independently

---

## Phase 4: User Story 2 - [Title] (Priority: P2)

**Goal**: [Brief description of what this story delivers]

**Independent Test**: [How to verify this story works on its own]

### Tests for User Story 2 (MANDATORY - 80% coverage requirement) ⚠️

- [ ] T029 [P] [US2] Unit test for [Entity] business logic in tests/unit/test_[entity].ts
- [ ] T030 [P] [US2] Unit test for [Service] business logic in tests/unit/test_[service].ts
- [ ] T031 [P] [US2] Integration test for [endpoint] in tests/integration/test_[endpoint].ts
- [ ] T032 [P] [US2] E2E test for critical user journey in tests/e2e/test_[journey].spec.ts
- [ ] T033 [P] [US2] Accessibility test for UI components in tests/a11y/test_[component].ts

### Implementation for User Story 2

- [ ] T034 [P] [US2] Create [Entity] domain model in domain/entities/[entity].ts
- [ ] T035 [US2] Implement [UseCase] in use_cases/[use_case].ts
- [ ] T036 [US2] Implement [Repository] adapter in adapters/repositories/[repository].ts
- [ ] T037 [US2] Implement [Controller/Handler] in adapters/controllers/[controller].ts
- [ ] T038 [US2] Add UI components following UI/UX Pro Max standards
- [ ] T039 [US2] Integrate with User Story 1 components (if needed)
- [ ] T040 [US2] Performance optimization to meet Core Web Vitals targets

**Checkpoint**: At this point, User Stories 1 AND 2 should both work independently

---

## Phase 5: User Story 3 - [Title] (Priority: P3)

**Goal**: [Brief description of what this story delivers]

**Independent Test**: [How to verify this story works on its own]

### Tests for User Story 3 (OPTIONAL - only if tests requested) ⚠️

- [ ] T024 [P] [US3] Contract test for [endpoint] in tests/contract/test_[name].py
- [ ] T025 [P] [US3] Integration test for [user journey] in tests/integration/test_[name].py

### Implementation for User Story 3

- [ ] T026 [P] [US3] Create [Entity] model in src/models/[entity].py
- [ ] T027 [US3] Implement [Service] in src/services/[service].py
- [ ] T028 [US3] Implement [endpoint/feature] in src/[location]/[file].py

**Checkpoint**: All user stories should now be independently functional

---

[Add more user story phases as needed, following the same pattern]

---

## Phase N: Polish & Constitution Compliance

**Purpose**: Final quality assurance and constitution compliance validation

- [ ] TXXX [P] Documentation updates in docs/
- [ ] TXXX Code cleanup and TypeScript strict compliance validation
- [ ] TXXX Performance optimization across all stories (Core Web Vitals verification)
- [ ] TXXX [P] Final test coverage validation (must meet 80% minimum)
- [ ] TXXX Accessibility audit and WCAG 2.1 AA compliance verification
- [ ] TXXX Clean Architecture compliance review
- [ ] TXXX UI/UX Pro Max standards validation
- [ ] TXXX Security hardening
- [ ] TXXX Run quickstart.md validation
- [ ] TXXX Constitution compliance final check

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: No dependencies - can start immediately
- **Foundational (Phase 2)**: Depends on Setup completion - BLOCKS all user stories
- **User Stories (Phase 3+)**: All depend on Foundational phase completion
  - User stories can then proceed in parallel (if staffed)
  - Or sequentially in priority order (P1 → P2 → P3)
- **Polish (Final Phase)**: Depends on all desired user stories being complete

### User Story Dependencies

- **User Story 1 (P1)**: Can start after Foundational (Phase 2) - No dependencies on other stories
- **User Story 2 (P2)**: Can start after Foundational (Phase 2) - May integrate with US1 but should be independently testable
- **User Story 3 (P3)**: Can start after Foundational (Phase 2) - May integrate with US1/US2 but should be independently testable

### Within Each User Story

- Tests (if included) MUST be written and FAIL before implementation
- Models before services
- Services before endpoints
- Core implementation before integration
- Story complete before moving to next priority

### Parallel Opportunities

- All Setup tasks marked [P] can run in parallel
- All Foundational tasks marked [P] can run in parallel (within Phase 2)
- Once Foundational phase completes, all user stories can start in parallel (if team capacity allows)
- All tests for a user story marked [P] can run in parallel
- Models within a story marked [P] can run in parallel
- Different user stories can be worked on in parallel by different team members

---

## Parallel Example: User Story 1

```bash
# Launch all tests for User Story 1 together (if tests requested):
Task: "Contract test for [endpoint] in tests/contract/test_[name].py"
Task: "Integration test for [user journey] in tests/integration/test_[name].py"

# Launch all models for User Story 1 together:
Task: "Create [Entity1] model in src/models/[entity1].py"
Task: "Create [Entity2] model in src/models/[entity2].py"
```

---

## Implementation Strategy

### MVP First (User Story 1 Only)

1. Complete Phase 1: Setup
2. Complete Phase 2: Foundational (CRITICAL - blocks all stories)
3. Complete Phase 3: User Story 1
4. **STOP and VALIDATE**: Test User Story 1 independently
5. Deploy/demo if ready

### Incremental Delivery

1. Complete Setup + Foundational → Foundation ready
2. Add User Story 1 → Test independently → Deploy/Demo (MVP!)
3. Add User Story 2 → Test independently → Deploy/Demo
4. Add User Story 3 → Test independently → Deploy/Demo
5. Each story adds value without breaking previous stories

### Parallel Team Strategy

With multiple developers:

1. Team completes Setup + Foundational together
2. Once Foundational is done:
   - Developer A: User Story 1
   - Developer B: User Story 2
   - Developer C: User Story 3
3. Stories complete and integrate independently

---

## Notes

- [P] tasks = different files, no dependencies
- [Story] label maps task to specific user story for traceability
- Each user story should be independently completable and testable
- Verify tests fail before implementing
- Commit after each task or logical group
- Stop at any checkpoint to validate story independently
- Avoid: vague tasks, same file conflicts, cross-story dependencies that break independence
