# SANAD AI NEXT — Foundation Architecture

**Status:** Initial architecture selection; no application code or database changes have been made.  
**Source repository:** https://github.com/gophisb/sanad-ai  
**Target repository:** https://github.com/gophisb/sanad-ai-next  
**Source inspected:** old repository `main`, including its project state, planner, task engine, security gate/policy, audit, authentication, tests, and CI.

## 1. Purpose

Build SANAD NEXT on the small set of proven engineering ideas worth preserving from SANAD. Transfer sound architecture and verified practices, not the old application wholesale. Keep the new system understandable, maintainable, secure, and open to later growth.

## 2. Selected foundations

### A. Clear separation of responsibilities
Keep the user interface, request understanding, application rules, persistence, notifications, and security decisions separate. Prefer a small modular application over premature microservices.

### B. Understand first; execute through controlled application logic
The language/model layer may interpret a request and propose structured intent. It must not directly write to the database or grant itself permissions. Validate the structured request, resolve ambiguity with the user, then pass it to the relevant application service.

### C. One authoritative data store
Use one database as the source of truth for tasks, reminders, and their delivery state. Preserve consistency with transactions and unique/idempotent processing where needed. Do not copy the old schema blindly; design the new schema around the new requirements.

### D. Independent security and owner authority
Keep authorization outside the language model. Preserve the old project's strongest principles: owner authority, deny-by-default for sensitive capabilities, explicit approval for sensitive actions, scoped permissions, CSRF protection for state-changing web requests, and rate limits. External access and data transmission remain disabled unless specifically authorized.

### E. Durable operations and traceability
Use persistent task state, safe concurrency control, recoverable processing, and an audit trail for important actions. Distinguish best-effort diagnostic logging from mandatory audit records for sensitive operations.

### F. Tests and evidence before confidence
Keep TypeScript checks, lint, automated tests, and CI. Test failure cases, concurrency, permission boundaries, and recovery—not only happy paths. A passing CI build is evidence for that commit and environment, not proof of production or real-device behavior.

## 3. What the old repository provides evidence for

The following components were inspected in the old repository:

- `src/lib/planner.ts` and `src/lib/llm.ts`: local Arabic planning and validation of model-proposed plans.
- `src/lib/engine.ts`: persistent task lifecycle, advisory locking, atomic step claiming, approval states, and interruption handling.
- `src/lib/gate.ts` and `src/lib/policy.ts`: a security decision point separate from planning, with conservative defaults.
- `src/lib/audit.ts`: audit events, including a strict append path for sensitive operations.
- `src/lib/auth.ts`: owner authentication/session checks and CSRF enforcement.
- `tests/planner.test.ts`, `tests/engine.test.ts`, and the security/auth test suites: automated behavioral coverage.
- `docs/PROJECT_STATE.md`: records 127 tests and distinguishes implemented capabilities from deferred or unverified ones.

A GitHub Actions CI run for old-repository commit `477c764dd0fc8c116fa4c00c0c75e3d03d95a203` completed successfully. Its recorded steps included dependency installation, TypeScript, lint, Vitest, and production build. This verifies that CI run only; it does not establish that every listed feature works on the user's Android phone or in production.

## 4. Transfer decisions

| Area | Decision for SANAD NEXT |
|---|---|
| Separation of responsibilities | Adopt the principle; design a simpler target structure |
| Arabic local planner | Reuse as a reference and selectively port after focused tests |
| Model-plan validation | Preserve the principle; independently verify implementation |
| Task lifecycle and recovery | Reuse proven patterns where they fit reminders |
| Security gate and policy | Preserve the independent authorization boundary |
| Owner authentication and CSRF | Reassess against the new app's actual authentication design |
| Audit trail | Preserve append-only/strict-audit principles where appropriate |
| Old database schema | Do not copy wholesale; design only what the new scope needs |
| Old UI, tools, memory, integrations | Do not transfer by default; evaluate only when required |

## 5. First product capability

The first user-facing capability is a personal task and reminder assistant:

1. Understand the user's Arabic natural-language request.
2. Extract task/reminder details into a validated structured form.
3. Ask a concise clarification when date, time, or intent is ambiguous.
4. Create, edit, cancel, list, and postpone tasks/reminders through application services.
5. Deliver reminders using a reliable server-side/background mechanism, with persistent delivery state and duplicate protection.

Use the `Africa/Algiers` time zone for this initial scope. Do not claim delivery guarantees until measured on the target Android device, including app closed, locked screen, battery optimization, and device restart.

Voice, English, advanced semantic memory, autonomous agents, external search, and APK packaging are later phases—not prerequisites for this foundation.

## 6. Working rules

- Inspect before changing; prefer the smallest justified change.
- Preserve existing data and secrets. Never expose environment files or credentials.
- No new paid service, external integration, or outbound data transfer without owner approval.
- No production deployment, merge to `main`, or live database migration without explicit approval.
- Keep the architecture proportional: do not introduce microservices, queues, or dependencies without a demonstrated need.
- Record decisions, evidence, known gaps, and rollback considerations in project documentation.

## 7. Open questions before implementation

The source review does not by itself establish a free, always-on production worker or a production database/hosting arrangement for SANAD NEXT. These must be confirmed before promising reminder punctuality. Browser push delivery also depends on browser/OS behavior and network availability, so the target delivery rate must be measured rather than assumed.

**Current boundary:** this document selects architectural foundations only. It does not authorize application-code porting, database changes, external-service setup, deployment, or merging into `main`.
