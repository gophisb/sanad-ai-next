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

The first user-facing capability is a **voice-first personal appointment and reminder assistant**:

1. Accept an explicit spoken request (push-to-talk initially; no always-listening microphone by default).
2. Convert speech to text and understand Arabic first, while designing for English too; evaluate Algerian Arabic dialect performance rather than assuming it works.
3. Extract appointment/task details into a validated structured form, including date, time, title, and `Africa/Algiers` time zone.
4. Read back the interpreted appointment/reminder and ask for clarification or confirmation when details are ambiguous or consequential.
5. Create, edit, cancel, list, and postpone tasks/appointments through application services—not directly through the language model.
6. Persist reminder state and deliver a spoken alert at the due time, with confirmation/snooze actions and duplicate protection.
7. Keep speech recognition and speech synthesis replaceable behind interfaces; select providers only after device, language, privacy, cost, and offline tests.

Use the `Africa/Algiers` time zone for this initial scope. Do not claim delivery guarantees until measured on the target Android device, including app closed, locked screen, battery optimization, and device restart.

Advanced semantic memory, autonomous agents, external search, and APK packaging remain later phases. Voice interaction is part of the first capability; English support is a planned language target, with Arabic prioritized for initial validation.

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


## 8. First-phase voice requirements

### A. Voice interaction
- Start with user-initiated recording (push-to-talk). Do not enable continuous listening by default.
- Support spoken input and spoken responses as separate capabilities: speech-to-text (STT) and text-to-speech (TTS).
- Arabic is the first validation language. Include Modern Standard Arabic and real Algerian dialect samples; plan for English support without claiming parity before testing.
- After recognition, show or speak the interpreted text and the proposed date/time before committing when confidence is insufficient or ambiguity exists.
- Provide a text fallback for noisy environments, unsupported languages, or unavailable speech services.

### B. Spoken reminders
- A due reminder must be deliverable independently of an open browser tab.
- The reminder engine must persist due state, recover after process/device restart, avoid duplicate delivery, and record delivery attempts/outcomes.
- Spoken output should use an available device TTS engine where suitable, with an explicitly tested fallback. Verify Arabic and English voice availability on the target device; do not assume a voice or language pack is installed.
- Test app foreground/background/closed states, locked screen, reboot, network loss, battery restrictions, and user permission changes. State clearly which cases are supported and which are best-effort.

### C. Privacy and network boundaries
- Microphone access is explicit and visible; no background or always-on capture in the first phase.
- Do not upload recordings or transcripts to an external provider unless the user has approved that provider, the data sent, and the purpose.
- Prefer local/on-device processing when it meets quality and device constraints; otherwise present the trade-off before enabling a remote provider.
- Keep provider credentials and sensitive audio data out of source control and logs. Apply retention limits to any recordings; default to not retaining raw audio.

### D. Tool-assisted engineering
- The SANAD agent coordinates work; specialized tools may assist implementation, independent code review, speech evaluation, and CI testing.
- Evaluate tools by measurable benefit, compatibility, security, cost, licensing, and maintenance burden. Do not add a tool or dependency because it is popular.
- Do not allow multiple agents to modify the same files concurrently without explicit coordination.
- Require an independent review and automated tests for security-sensitive or reminder-delivery changes. Human owner approval remains required for external services, paid usage, deployment, database migrations, and changes to `main`.

### E. Initial acceptance evidence
- Record a representative Arabic/Algerian-dialect test set and an English test set; measure recognition accuracy and appointment-field extraction separately.
- Test date phrases such as "tomorrow", "after an hour", and ambiguous expressions; ambiguous time must trigger clarification, not guessing.
- Verify spoken reminder output in Arabic and English on the target Android device, including missing voice-data and unavailable-language cases.
- Demonstrate persistence and duplicate prevention after app/process restart.
- No claim of reliable delivery until device-level results are recorded.

### F. Technology selection is not yet frozen
- Android `SpeechRecognizer` may use remote recognition services; on-device recognition availability must be checked at runtime and must not be assumed.
- Android `TextToSpeech` can synthesize spoken text, but language and voice availability must be checked on the device.
- These APIs are candidates for evaluation, not a final provider decision. Compare them with suitable open-source/on-device alternatives before choosing.
- The current target includes Android 10-class devices; verify actual API compatibility and behavior before implementation.

**Phase-one boundary:** this update records requirements only. It does not add application code, select a final STT/TTS provider, request microphone permission, create a database schema, install dependencies, or configure an external service.
