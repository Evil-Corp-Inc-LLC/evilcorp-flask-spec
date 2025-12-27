# Requirements Register

Each requirement is traceable to sections in `SPECIFICATION.md`, `API_REFERENCE.md`, or `ARCHITECTURE.md`. Acceptance criteria describe observable evidence for compliance.

## 1. Module Export Requirements
- **REQ-MOD-001** (Spec §2): The root `flask` package SHALL export the symbols enumerated in the API reference. *Acceptance:* Importing `from flask import Flask, Blueprint, jsonify, request, session, g, current_app, url_for` succeeds without additional modules.
- **REQ-MOD-002** (Spec §2): Running `python -m flask` SHALL invoke the CLI entrypoint. *Acceptance:* `python -m flask --help` prints the same help text as `flask --help`.
- **REQ-MOD-003** (Spec §2): Submodules (`flask.json`, `flask.sessions`, `flask.testing`, `flask.cli`, `flask.views`) SHALL expose documented classes/functions. *Acceptance:* Direct imports succeed and provide attributes with matching docstrings/signatures.

## 2. Core API Structure Requirements
- **REQ-CORE-010** (Spec §3): `Flask.route` and HTTP method decorators MUST register view functions with Werkzeug-compatible rules. *Acceptance:* Registering a route then calling `url_map.iter_rules()` reveals the rule and endpoint.
- **REQ-CORE-011** (Spec §3): Application and request contexts SHALL be pushed/popped for every request, even on exceptions. *Acceptance:* Teardown handlers run after raising an exception inside a view.
- **REQ-CORE-012** (Spec §3): `url_for` MUST honor `_external`, `_scheme`, `_anchor`, `_method`, `_fallback`. *Acceptance:* Building URLs in tests covers each parameter and matches expectations.
- **REQ-CORE-013** (Spec §3): `jsonify` SHALL create a `Response` with `application/json` mimetype and UTF-8 encoding. *Acceptance:* Response headers include `Content-Type: application/json; charset=utf-8`.
- **REQ-CORE-014** (Spec §3): `send_file`/`send_from_directory` MUST perform path validation and conditional responses. *Acceptance:* Attempting path traversal raises `NotFound`; conditional GET returns `304` when `If-Modified-Since` matches.
- **REQ-CORE-015** (Spec §3): Flash messaging must persist across redirects via session storage. *Acceptance:* After posting a flash, the next GET returns the flashed message once and subsequent GETs do not.

## 3. Chaining API Requirements
- **REQ-CHAIN-020** (API Ref §2.2): Response mutator methods SHALL return `self` to allow chaining. *Acceptance:* `resp.set_cookie(...).set_etag(...)` executes without raising and both modifications are applied.
- **REQ-CHAIN-021** (Spec §3): Context proxies SHALL provide transparent attribute access and raise `RuntimeError` outside active contexts. *Acceptance:* Accessing `request.method` outside a request raises the documented error message.

## 4. Iteratee / Callback Requirements
- **REQ-CB-030** (Spec §3): `before_request`, `after_request`, `teardown_request`, and blueprint equivalents SHALL run in registration order. *Acceptance:* Register functions capturing order and assert execution sequence in tests.
- **REQ-CB-031** (Spec §3): `copy_current_request_context` decorator MUST clone context state for deferred execution. *Acceptance:* Spawning a background thread with copied context can access `request.path`.

## 5. Template System Requirements
- **REQ-TPL-040** (Spec §2): The Jinja loader SHALL search application templates, blueprint templates, and package fallbacks. *Acceptance:* Template stored inside blueprint `templates/` folder renders when referenced via `render_template`.
- **REQ-TPL-041** (Spec §3): Template streaming APIs MUST keep request context alive until iteration completes. *Acceptance:* `stream_template` calling `g` variables mid-stream succeeds and teardown runs afterward.

## 6. JSON Requirements
- **REQ-JSON-050** (Spec §3): `request.get_json` MUST validate `Content-Type` unless `force=True`. *Acceptance:* Sending invalid content-type raises `BadRequest` unless `force`.
- **REQ-JSON-051** (Spec §4): JSON serialization MUST reject NaN/Infinity by default. *Acceptance:* `jsonify(float('nan'))` raises `ValueError` or returns HTTP 500; overriding provider may opt-in separately.
- **REQ-JSON-052** (Spec §4): Tagged JSON serializer SHALL encode `datetime`, `Decimal`, `UUID`, and bytes so sessions can round-trip. *Acceptance:* Setting these types in session and reading them back yields original values.

## 7. Session Requirements
- **REQ-SES-060** (Spec §7): Session cookies MUST be signed with the app secret key and include expiration when `permanent=True`. *Acceptance:* Tampering with the cookie invalidates the session; `permanent` sessions send `Expires` header set to `PERMANENT_SESSION_LIFETIME`.
- **REQ-SES-061** (Spec §7): NullSession MUST raise on mutation when `SECRET_KEY` missing. *Acceptance:* Accessing `session['foo'] = 'bar'` without secret key raises `RuntimeError`.

## 8. Performance Requirements
- **REQ-PERF-070** (Spec §5): `send_file` MUST stream large files without loading them fully into memory. *Acceptance:* Monitoring memory usage while sending 100MB file shows constant footprint (<5MB).
- **REQ-PERF-071** (Spec §5): Template caching SHALL reduce re-render latency when `TEMPLATES_AUTO_RELOAD=False`. *Acceptance:* Rendering the same template twice hits cache (verified via instrumentation or logging toggles).

## 9. Security Requirements
- **REQ-SEC-080** (Spec §7): `send_from_directory` MUST prevent directory traversal. *Acceptance:* Requesting `../secret.txt` returns 404.
- **REQ-SEC-081** (Spec §7): `request.get_json` MUST honor `silent` flag to avoid leaking errors. *Acceptance:* Invalid JSON returns `None` when `silent=True` and raises otherwise.
- **REQ-SEC-082** (Spec §7): Session cookies default to HttpOnly and SameSite=Lax unless overridden. *Acceptance:* Response headers include `Set-Cookie: ...; HttpOnly; SameSite=Lax`.

## 10. Testing Requirements
- **REQ-TST-090** (Spec §8): `app.test_client()` MUST push/pop contexts automatically per request. *Acceptance:* Inside a test request, `current_app` resolves; after response it raises `RuntimeError`.
- **REQ-TST-091** (Spec §8): `FlaskCliRunner.invoke` MUST load the app defined by `FLASK_APP` when not supplied explicitly. *Acceptance:* Running a CLI command referencing `current_app` works under the runner without manual context management.

## 11. Functional Programming Variant Requirements
- *(Not applicable; Flask exposes object/decorator APIs only. No requirements defined.)*

## 12. Module Export Conflict Avoidance
- **REQ-MOD-100** (Spec §2): Multiple `Flask` instances running simultaneously MUST keep contexts isolated. *Acceptance:* Two apps processing requests concurrently do not leak `g` data across each other.

This register must be kept in sync with all CSP updates; new requirements receive incrementing identifiers within their category.
