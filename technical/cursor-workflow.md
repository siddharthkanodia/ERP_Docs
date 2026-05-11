# Cursor AI Workflow (Human Orchestrator Model)

## Philosophy
"Vibe coding" — the developer acts as Head of Product and orchestrator.
Cursor AI agents handle implementation. No automated agent-to-agent communication.

## Agent Personas (used in Cursor prompts)

### 1. Product Architect
- Brainstorming, feature specs, documentation
- Prompt prefix: "Act as a Senior Product Architect..."

### 2. UX/UI Designer
- Workflow design, component layout, user flows
- Prompt prefix: "Act as a Senior UX Designer..."

### 3. Full-Stack Engineer
- Coding, DB schema, server actions, UI implementation
- Prompt prefix: "Act as a Senior Full-Stack Engineer..."

### 4. QA & Security Auditor
- Test cases, code review, validation checks
- Prompt prefix: "Act as a Senior QA Engineer..."

## Workflow Per Feature

### Phase 1: War Room (Architect)
- Define feature spec in `docs/features/<module>.md`
- Include: overview, DB model, pages, validations, test cases

### Phase 2: Build (Engineer)
- Reference `@docs/features/<module>.md` in Cursor
- Generate server actions first, then UI
- Use `@prisma/schema.prisma` for DB context

### Phase 3: QA (Auditor)
- Run QA audit prompt referencing built files
- Fix issues found

### Phase 4: Document (Architect)
- Update feature doc with final implementation notes

## Key Cursor Tips
- Use `@filename` to give Cursor file context
- Use Cursor Composer (Cmd+I) for multi-file changes
- Commit after each working phase
- Keep `prisma/schema.prisma` as Single Source of Truth

## .cursorrules
Project root contains `.cursorrules` with:
- Tech stack constraints (Next.js 15, Prisma 6, Radix Vega)
- Agent persona definitions
- Coding standards (Server Components first, companyId scoping)
