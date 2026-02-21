<!--
Sync Impact Report:
- Version change: 0.0.0 → 1.0.0 (MAJOR - Complete constitution replacement with new principles)
- Modified principles: All 5 placeholder principles replaced with specific requirements
- Added sections: Technology Standards, Development Workflow
- Removed sections: None (restructured from template placeholders)
- Templates requiring updates: 
  ✅ .specify/templates/plan-template.md (Updated Constitution Check section)
  ✅ .specify/templates/spec-template.md (Added Constitution Compliance Requirements)
  ✅ .specify/templates/tasks-template.md (Updated for Next.js, TypeScript, testing, architecture)
- Follow-up TODOs: None
-->

# Spec Kit Constitution

## Core Principles

### I. Next.js-First Development
All web applications MUST use the latest stable version of Next.js. Framework features including SSR/SSG, App Router, and optimized bundling are mandatory unless explicitly waived for technical reasons.

### II. TypeScript Strict Mode
All code MUST use TypeScript strict mode. No `any` types allowed without explicit justification and approval. Interface definitions are required for all data structures and API contracts.

### III. Test-Driven Development (NON-NEGOTIABLE)
80% test coverage minimum is required for all business logic. Unit tests are mandatory for all business logic, integration tests for service boundaries, and E2E tests for critical user journeys. Red-Green-Refactor cycle strictly enforced.

### IV. UI/UX Excellence (Pro Max Standards)
All user interfaces MUST follow UI/UX Pro Max standards including accessibility (WCAG 2.1 AA), responsive design, Core Web Vitals compliance, and professional design patterns. Component libraries and design systems are required.

### V. Clean Architecture Mandate
All backend and frontend systems MUST implement Clean Architecture principles with clear dependency inversion, domain-driven design, and hexagonal patterns. Business logic MUST be independent of frameworks and external infrastructure.

### VI. Performance-First Development
All applications MUST meet Core Web Vitals targets: LCP < 2.5s, FID < 100ms, CLS < 0.1. Performance budgets, monitoring, and optimization are required for all features.

## Technology Standards

### Frontend Requirements
- **Framework**: Next.js latest stable version
- **Language**: TypeScript strict mode
- **Styling**: Tailwind CSS with design system and shadcn ui
- **Testing**: Jest + React Testing Library + Playwright
- **Performance**: Lighthouse CI with Core Web Vitals enforcement

### Backend Requirements
- **Architecture**: Clean Architecture with hexagonal patterns
- **Language**: TypeScript strict mode
- **Testing**: 80% coverage minimum, unit tests for business logic
- **Documentation**: OpenAPI/Swagger for all endpoints

### Quality Gates
- **Code Quality**: ESLint + Prettier + strict TypeScript
- **Testing**: 80% coverage threshold, all business logic unit tested
- **Performance**: Core Web Vitals monitoring and budgets
- **Accessibility**: WCAG 2.1 AA compliance mandatory

## Development Workflow

### Code Review Requirements
- All PRs MUST verify constitution compliance
- Architecture patterns MUST be reviewed for adherence
- Test coverage MUST meet 80% minimum
- Performance impact MUST be assessed

### Quality Assurance
- Automated testing enforces coverage requirements
- Performance testing validates Core Web Vitals
- Accessibility testing ensures WCAG compliance
- Architecture reviews validate Clean Architecture principles

## Governance

This constitution supersedes all other practices and guidelines. Amendments require:
- Documentation of proposed changes
- Team review and approval
- Migration plan for existing code
- Version bump according to semantic versioning

All development MUST verify compliance with these principles. Complexity beyond these standards MUST be justified with documented business requirements. Use project-specific guidance for runtime development decisions while maintaining constitution adherence.

**Version**: 1.0.0 | **Ratified**: 2025-02-21 | **Last Amended**: 2025-02-21
