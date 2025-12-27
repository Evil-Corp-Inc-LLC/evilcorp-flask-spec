# Flask Clean Room Specification Pack (CSP)

This pack distills the externally observable behavior of the Flask web microframework so that an independent team can reimplement the library without consulting the original source, documentation, or tests. It consolidates the functional, behavioral, architectural, and compliance expectations for Flask 3.2 (Python 3.10+) in a verifiable format.

## Directory Overview

- `README.md` – Purpose statement, usage guidance, verification principles.
- `SPECIFICATION.md` – Formal behavioral specification and scope definition.
- `API_REFERENCE.md` – Exhaustive description of public classes, functions, and proxies.
- `ARCHITECTURE.md` – High-level system and module decomposition constraints.
- `REQUIREMENTS_REGISTER.md` – Numbered requirements with acceptance criteria.
- `IMPLEMENTATION_PLAN.md` – Phase-based build plan aligned with requirements.
- `AMBIGUITIES_ASSUMPTIONS.md` – Documented unknowns plus working assumptions.
- `PROHIBITED_CONTENT.md` – Explicit list of artifacts barred from the clean-room effort.
- `CSP_FILE_INDEX.md` – Quick index tying each document to its main sections.
- `USER_INTERACTION_GUIDE.md` – Conceptual usage and integration patterns for developers.

## Using the CSP

**For implementers**
- Treat every MUST/SHOULD statement as a requirement to be satisfied by independently authored code.
- Cross-reference API details in `API_REFERENCE.md` with behavioral contracts in `SPECIFICATION.md` before implementing any feature.
- Use the `IMPLEMENTATION_PLAN.md` checklist to stage work so that shared foundations (contexts, routing, templating, JSON, sessions) are available ahead of dependent features.
- When ambiguities arise, consult `AMBIGUITIES_ASSUMPTIONS.md`; if the assumption is insufficient, raise a clarification request and document the outcome.

**For reviewers/auditors**
- Begin with `CSP_FILE_INDEX.md` to orient yourself, then validate design/behavior conformance against `SPECIFICATION.md`.
- Use `REQUIREMENTS_REGISTER.md` to trace each acceptance test or code review finding back to its authoritative clause.
- Ensure no prohibited content types in `PROHIBITED_CONTENT.md` have leaked into the clean-room implementation.

## Key Principles

- **Behavioral compliance**: The new implementation must match Flask’s externally observable behavior (APIs, error types, semantics, performance envelopes) for all documented scenarios, including edge cases and async support.
- **Independence**: No source, tests, comments, identifiers, or prose may be copied from pallets/flask. Specifications must stand on their own.
- **Completeness**: All public APIs exported from `flask` and its documented submodules must be supported, including CLI integration, JSON providers, blueprints, signals, sessions, test utilities, and streaming helpers.

## Implementation Guidelines

- Group work by functional areas: application core, contexts, routing, templating, JSON, sessions, CLI, testing, and signals.
- Preserve extension hooks (blueprints, template filters/tests, error handlers, shell/CLI processors) so that third-party extensions behave identically.
- Honor Flask’s request/application context model, including proxy objects (`request`, `session`, `current_app`, `g`).
- Respect asynchronous entry points (async views, CLI commands) by implementing the sync/async orchestration layer defined in `SPECIFICATION.md`.

## Testing Expectations

- **Unit tests**: Cover all API functions, context managers, decorators, and lifecycle hooks, including failure paths.
- **Property/property-based tests**: Validate idempotence, ordering guarantees, cookie/session signing, JSON round-trips, and routing rules.
- **Edge case tests**: Exercise null/None inputs, malformed headers, streaming generators, large file sends, blueprint nesting, and CLI env resolution.
- **Compatibility tests**: Verify interoperability with Werkzeug WSGI adapters, Jinja templates, Click CLI, Blinker signals, and asynchronous ASGI adapters (through `asgiref` contract).

## Performance and Security

- Enforce the same big-O expectations (e.g., route matching linear in number of rules, template rendering dominated by Jinja, cookie signing O(n) in payload size).
- Protect secrets and session cookies with HMAC signing, secure defaults, and configurable `PERMANENT_SESSION_LIFETIME`.
- Avoid blocking operations in the request dispatch path; streaming responses must begin sending data promptly once headers are ready.

## Module Support Targets

- Python 3.10+ runtime.
- WSGI 1.0 compliance; ASGI bridging through `asgiref` when async dependencies are installed.
- Optional features: dotenv loading, asynchronous views, Blinker-powered signals.

## Versioning

This CSP targets Flask 3.2 behavior (per `pyproject.toml`). Deviations for backward or forward compatibility must be documented in `AMBIGUITIES_ASSUMPTIONS.md` and `SPECIFICATION.md`.

## Questions & Clarifications

- Use the `AMBIGUITIES_ASSUMPTIONS.md` log to record open questions.
- When a clarification is resolved, update the relevant spec section plus the requirements register to keep traceability intact.

## Verification Checklist

- [ ] All ten CSP files present and in-sync.
- [ ] Each requirement in `REQUIREMENTS_REGISTER.md` maps to at least one spec clause.
- [ ] No prohibited content is present.
- [ ] Behavioral descriptions include edge cases and error semantics.
- [ ] Testing plan covers success, failure, and concurrency scenarios.
- [ ] Version/compatibility statements align with targeted runtime/dependency set.
