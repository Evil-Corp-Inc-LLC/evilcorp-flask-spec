# Flask Clean Room Specification

## 1. Problem Statement & Scope Boundaries

**Problem Statement.** Flask is a Python microframework that exposes a WSGI-compatible application object with batteries-included helpers for routing, request/response handling, templating, JSON, sessions, CLI tooling, and extension hooks. The clean-room objective is to reproduce the externally observable behavior of Flask 3.2, enabling developers to build and deploy WSGI (and async-enabled) web applications without depending on the original Pallets implementation.

**Scope Inclusions.**
- Application factory pattern, request/app context stacks, and proxy objects (`current_app`, `g`, `request`, `session`).
- URL routing, view dispatch, error handling, and method-specific decorators.
- Blueprint registration, nesting, and deferred configuration.
- Template rendering pipelines (Jinja-compatible), context processors, filters/tests/globals, and streaming APIs.
- JSON provider abstraction, `jsonify`, request parsing helpers, and custom tagging API.
- Session management via signed cookies, pluggable session interfaces, and config-driven lifetimes.
- CLI (`flask` command) and Click-based integration helpers, including dotenv loading.
- Signals (Blinker), message flashing, file sending, and streaming utilities.
- Testing primitives (test client, CLI runner, context managers).

**Out of Scope.**
- Vendor-specific deployment adapters (gunicorn config templates, etc.).
- Non-public symbols, private helpers, or deprecated aliases removed prior to Flask 3.2.
- Implementation details of Werkzeug, Jinja, Click, or itsdangerous—only the interactions/interfaces are specified.

**Version Compatibility Targets.**
- Python ≥ 3.10.
- Werkzeug ≥ 3.1, Jinja2 ≥ 3.1, Click ≥ 8.1, ItsDangerous ≥ 2.2, Blinker ≥ 1.9, MarkupSafe ≥ 2.1.
- Optional async path integrates with `asgiref` ≥ 3.2 when installed.

## 2. External Interfaces

### Module Export Formats
- Primary distribution is a Python package importable as `import flask`. Modules follow standard Python packaging; no AMD/CommonJS formats apply.
- `python -m flask` must invoke the CLI entry point defined in `flask.cli:main`.

### Public API Structure
- Root package exposes: `Flask`, `Blueprint`, `Config`, `Request`, `Response`, context helpers (`after_this_request`, `copy_current_request_context`, `has_app_context`, `has_request_context`), proxies (`current_app`, `g`, `request`, `session`), helper functions (`abort`, `flash`, `get_flashed_messages`, `get_template_attribute`, `make_response`, `redirect`, `send_file`, `send_from_directory`, `stream_with_context`, `url_for`), JSON helpers (`jsonify`), template helpers (`render_template`, `render_template_string`, `stream_template`, `stream_template_string`), CLI utilities (`with_appcontext`, `pass_script_info`), signals, and wrappers.
- Subpackages (`flask.json`, `flask.sessions`, `flask.testing`, `flask.cli`, `flask.views`, `flask.logging`, `flask.typing`, `flask.sansio`) expose the documented classes and decorators.

### Value Wrapping / Chaining APIs
- Context-local proxies expose attribute access identical to the underlying objects. They must raise `RuntimeError` describing missing contexts when accessed outside their valid scopes.
- Response creation supports method-chaining for cookie manipulation (`set_cookie(...).set_etag(...)` etc.) consistent with Werkzeug’s response object.

### Functional Programming Variant
- Not applicable; Flask focuses on class/decorator APIs. Functional helpers (e.g., `url_for`, `redirect`) are specified individually.

### Template System
- Integrates with Jinja2 environment. Implementations must honor `Flask.jinja_env`, autoescaping selection, template loader search paths (application templates, blueprint templates, package-provided loaders), and template streaming.

### Extension Mechanisms
- Blueprints: support deferred registration, `record` callbacks, CLI/URL/teardown hooks, and the ability to mount at url/prefix/subdomain.
- Signals: support custom subscribers via Blinker.
- JSON provider: customizable via `Flask.json_provider_class` and `app.json` attribute.
- Session interface: pluggable via `Flask.session_interface`.

### Global Conflict Avoidance
- `flask.helpers.get_flashed_messages` must consume category queues without interfering with concurrent requests (per-context storage).
- `Flask.app_ctx_globals_class` instances must be isolated per app context to prevent bleed between threads.

### Isolated Instances
- Multiple Flask application instances may coexist within the same process. Each must maintain separate config, Jinja environment, blueprints, and context stacks.

### Configuration Options
- Core keys: `DEBUG`, `TESTING`, `SECRET_KEY`, `PERMANENT_SESSION_LIFETIME`, `SESSION_COOKIE_NAME`, `SESSION_COOKIE_DOMAIN`, `SESSION_COOKIE_PATH`, `SESSION_COOKIE_SAMESITE`, `SESSION_COOKIE_SECURE`, `SESSION_COOKIE_HTTPONLY`, `SERVER_NAME`, `APPLICATION_ROOT`, `PREFERRED_URL_SCHEME`, `MAX_CONTENT_LENGTH`, `SEND_FILE_MAX_AGE_DEFAULT`, `TEMPLATES_AUTO_RELOAD`, `JSON_AS_ASCII` (deprecated), `JSON_SORT_KEYS`, `JSONIFY_MIMETYPE`, `TRAP_HTTP_EXCEPTIONS`, `EXPLAIN_TEMPLATE_LOADING`.
- Config loader APIs: `from_file`, `from_pyfile`, `from_object`, `from_prefixed_env`, `from_mapping`.

### Function Categories
- Application lifecycle (routing, hooks, blueprint registration).
- Request/response helpers.
- Context utilities and proxies.
- JSON serialization/deserialization.
- Template rendering and streaming.
- Messaging and flashing.
- File transfer utilities.
- CLI helpers and dotenv integration.
- Testing harness.

## 3. Behavioral Contracts

### Preconditions
- WSGI `environ` objects passed to `Flask.wsgi_app` must conform to PEP 3333; otherwise raise `TypeError`.
- View functions must return either a response object, a tuple convertible to a response `(body, status, headers)`, or a valid WSGI iterable. Invalid return types raise `TypeError`.
- Blueprint names must be unique per application unless `name` and `url_prefix` combination resolves collisions.
- Registered error handlers must accept the exception instance as first argument.

### Postconditions
- Requests push both app and request contexts during dispatch and pop them regardless of success or failure, running teardown handlers even after unhandled exceptions.
- `url_for` must generate absolute URLs respecting `_external`, `_scheme`, `_method`, and blueprint-specific defaults.
- `jsonify` produces `Response` objects with `application/json` mimetype, UTF-8 charset, and ensures ASCII preservation per config.
- `send_file` and `send_from_directory` set correct `Content-Length`, `Content-Type`, conditional headers, and respect `as_attachment`, `download_name`, `max_age` parameters.

### Invariants
- Context-local proxies resolve to the top of their respective stacks; nested contexts shadow earlier ones until popped.
- Equality for headers, dict-like objects follows case-insensitive semantics provided by Werkzeug’s storage (preserve insertion order).
- Iteration order for `url_map.iter_rules()` and blueprint registration order must match user registration order, affecting error handler precedence.
- Cookie signatures remain stable for given secret key, session payload, salt, and timestamp.

### Error Cases
- Accessing `request`, `session`, or `current_app` without an active context raises `RuntimeError` with a descriptive message.
- Duplicate route endpoint names raise `AssertionError` unless `replace=True` semantics are provided.
- Template rendering errors raise `TemplateNotFound`, `TemplateSyntaxError`, or propagate user exceptions via `jinja2` types.
- `abort` with invalid arguments raises `ValueError`; HTTP error codes produce `werkzeug.exceptions.HTTPException`.
- `send_file` with non-existent paths raises `FileNotFoundError` before any headers are sent.
- CLI command resolution failures exit with non-zero status and descriptive Click usage errors.

### Edge Cases
- `None` JSON payloads produce `null` body with 200 OK unless overridden.
- `NaN`/`Infinity` serialization must raise `ValueError` unless `app.json_provider_class` explicitly enables non-standard values.
- Empty streaming generators still send headers; `stream_with_context` must close contexts even if generator raises.
- Sparse form/query structures must preserve missing keys (leave absent) and allow multi-dict access.
- Circular references in JSON inputs raise `ValueError`.
- `url_for` gracefully handles blueprints mounted at subdomains and `SERVER_NAME` mismatches by raising `BuildError`.

## 4. Data Model

- **Serialization formats**: JSON responses default to UTF-8 text; `jsonify` ensures canonical key ordering only when `JSON_SORT_KEYS` is true.
- **Canonicalization**: URL rules convert multiple slashes to single canonical form unless `strict_slashes=False`. Trailing slash behavior must match Werkzeuge route converter behavior.
- **Ordering rules**: Config preserves insertion order; session cookie payload retains dict ordering when round-tripped through JSON serializer.
- **Type system**: Requests expose typed accessors (`args`/`form`: MultiDict, `files`: FileStorage, `json`: dict/list) and convert raw bytes to str using `charset` negotiation. Response headers store str/bytes per WSGI spec.

## 5. Performance & Resource Envelopes

- Routing lookup is O(R) in number of rules by default (Werkzeug Map). Documented expectation: practical applications rely on Werkzeug’s optimized matching; no additional overhead may exceed 5% compared to baseline for identical rule sets.
- Template loading caches compiled templates; reloading occurs only when `TEMPLATES_AUTO_RELOAD` or debug mode enables file mtime checks.
- `send_file` must stream files in chunks (default 8192 bytes) without loading entire content into memory; memory usage should remain O(1) relative to file size.
- Session signing and verification operate in time proportional to payload length; enforcing max cookie size (<4KB) avoids fragmentation.
- CLI startup should read `.flaskenv`/`.env` files once; repeated command invocations should not reparse more than necessary.

## 6. Interoperability Constraints

- Comply with WSGI 1.0.1 and HTTP/1.1 semantics for header casing, response iteration, and start_response usage.
- Provide `asgi_app` compatibility via `asgiref.wsgi.WsgiToAsgi` (async optional dependency) and ensure async views can run through event loops when `async_to_sync` bridging is engaged.
- Honor Werkzeug URL converters, request/response wrappers, and `werkzeug.exceptions.HTTPException` contract.
- Jinja environment must support Pallets-provided extensions (autoescape, package loader) and integrate `url_for`, `get_flashed_messages`, and `config` as template globals.
- Click integration must expose `flask` command with `--app`, `--debug`, `run`, `shell`, and extension-provided subcommands.

## 7. Security Properties

- Input validation: `request.get_json` must refuse invalid JSON unless `silent=True` is specified, raising `BadRequest` otherwise.
- Path traversal prevention: `send_from_directory` must normalize and reject paths escaping the target directory.
- Prototype pollution: JSON decoding must map to Python primitives only, never injecting attributes on custom objects.
- Threat assumptions: Attackers control all HTTP input; defenders control secret keys and configuration.
- Safe defaults: Sessions default to HttpOnly, same-site `LAX`, and use `secure=True` when `PREFERRED_URL_SCHEME == "https"` or `SESSION_COOKIE_SECURE` is set.
- Resource limits: `MAX_CONTENT_LENGTH` enforces request body size, raising `RequestEntityTooLarge` when exceeded.

## 8. Test Suite Specification

- **Unit tests**: Validate each decorator, context helper, routing helper, JSON provider override, template helper, session interface, CLI option, and signal emission.
- **Integration tests**: Cover full request lifecycle, blueprint stacking, nested contexts, streaming responses, websocket-like long polling (simulated), and CLI command discovery.
- **Compatibility tests**: Run against multiple WSGI servers (Werkzeug dev server stub), ensure templates auto-reload in debug, exercise Click env loading, confirm Blinker signals fire sequentially.
- **Property-based tests**: For `url_for` round-trips (build vs match), session cookie tamper detection, JSON dumps/loads invariants, and request context reentrancy.
- **Golden tests**: Snapshot HTTP responses for blueprint/static routing examples, CLI help output, and templated emails to ensure deterministic formatting.
- **Fuzzing plan**: Randomized header/value injection through test client to confirm robust error handling (no crashes, consistent HTTP errors).
- **Coverage target**: ≥95% line coverage on the clean-room codebase, including async branches.

## 9. Prohibited Content Checklist

- No direct source, docstrings, comments, or identifiers copied from pallets/flask.
- No verbatim reproduction of README/tutorial prose or examples.
- No reuse of upstream unit tests, test data, or fixtures.
- No replication of internal algorithm descriptions beyond behavioral effects stated here.
- Only behavioral expectations, interfaces, and constraints may be referenced; implementation strategies must be original.
