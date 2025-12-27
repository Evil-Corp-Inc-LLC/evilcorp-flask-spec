# Flask Architecture Blueprint (Clean Room)

## Overview
Flask orbits around a composable WSGI application object that orchestrates URL routing, context stacks, templating, JSON serialization, sessions, and CLI/tooling. The architecture partitions into Sans-I/O primitives (routing/registration metadata) and runtime adapters (WSGI, JSON provider, CLI) that bind those primitives to actual network or process boundaries.

## High-Level Architecture
1. **Sans-I/O Layer (`flask.sansio`)** – Contains mixins (`Scaffold`, `App`) that manage registration of routes, blueprints, hooks, and template artifacts without touching actual WSGI objects.
2. **Runtime Layer (`flask.app`, `flask.ctx`)** – Wraps Sans-I/O classes with WSGI contexts, request/response wrappers, and lifecycle management.
3. **Interface Modules** – Helpers (`flask.helpers`), JSON (`flask.json`), templates (`flask.templating`), sessions (`flask.sessions`), CLI (`flask.cli`), and testing (`flask.testing`).
4. **Extension Points** – Blueprints, signals, CLI command factories, template filters/tests/globals, JSON provider overrides, and session interfaces.

## Core Components

### Wrapper & Context System
- **Application Context Stack**: Maintains `_app_ctx_stack` consisting of `AppContext` instances, each holding `app`, `g`, `url_adapter`.
- **Request Context Stack**: Combined with application context in Flask 3.2; includes `request`, `session`, `before/after_request` registries, and references to the environment.
- **Proxy Objects**: `LocalProxy` instances defer attribute access to the active context; they must be threadsafe via context-local storage.

### Routing & Dispatcher
- Based on Werkzeug’s `Map` and `Rule`. Flask’s `Flask` class collects route metadata via decorator-based registration; request dispatch resolves `MapAdapter.match`, then invokes the view. Error handling funnel (`handle_exception`, `handle_user_exception`) maps exceptions to HTTP responses.
- Blueprint registration defers rule creation until attached to an app, allowing reuse.

### Type Checking System
- Runtime type hints inform developers but are not enforced. Static typing files (`py.typed`) ensure type checkers know the package provides annotations.

### Equality/Comparison Utilities
- Werkzeuge structures (e.g., `Headers`, `ImmutableDict`) provide equality semantics. Flask does not override but must honor them when wrapping responses or request contexts.

### Template System
- Jinja environment created lazily via `Flask.create_jinja_environment`, connecting loaders for app templates, blueprint templates, and built-ins. Template streaming uses Jinja’s `TemplateStream` and `stream_with_context` to keep contexts alive during chunked responses.

### JSON System
- `JSONProvider` abstraction centralizes serialization behaviors, referencing `TaggedJSONSerializer` for session cookies and `jsonify` for HTTP responses.

### Session System
- Default `SecureCookieSessionInterface` stores session payload in signed cookies. It depends on `itsdangerous.TimestampSigner` semantics and exposes hooks to swap in server-side stores.

### CLI System
- `flask.cli` builds on Click: `FlaskGroup` loads applications via `ScriptInfo`, optionally using dotenv files. Commands can request app context via decorators.

### Testing System
- `FlaskClient` extends Werkzeug’s test client to maintain cookies and provide JSON helpers. `FlaskCliRunner` extends Click’s runner with app loading semantics.

## Module Organization
- `flask/__init__.py`: re-exports curated API surface.
- `flask/app.py`: runtime application, request dispatch, server entrypoint.
- `flask/sansio/*`: registration logic shared by Blueprint and app objects.
- `flask/helpers.py`: HTTP helpers, file serving, streaming wrappers.
- `flask/json/*`: provider abstraction, tagged serializer.
- `flask/templating.py`: glue to Jinja environment and template streaming.
- `flask/sessions.py`: session classes and interfaces.
- `flask/cli.py`: Click integration, dotenv loader, CLI command grouping.
- `flask/testing.py`: test client and CLI runner.
- `flask/views.py`: base classes for class-based views.
- `flask/logging.py`: default logger configuration.

## Chaining Architecture
- While Flask does not implement lodash-style chaining, it ensures `Response` mutator methods return `self` for fluent usage (e.g., `resp.set_cookie(...).set_etag(...)`).
- Context proxies behave like chainable wrappers by delegating attribute access without exposing the underlying storage.

## Module Export Strategy
- Primary exports defined in `flask/__init__.py`. Submodules (e.g., `flask.json.tag`, `flask.testing`) must present `__all__` for documented symbols. The package includes `py.typed` to advertise typing support.

## Property Path System
- Flask itself does not implement generic property paths. Routing variables (`<path:name>`) are handled via Werkzeug converters; spec ensures converters behave identically to Werkzeug (e.g., `string`, `int`, `float`, `uuid`, `path`, `any`).

## Circular Reference Handling
- Request contexts must break references on teardown (e.g., `ctx.request.environ = None`) to avoid leaks.
- JSON serialization must detect circular data structures and raise `ValueError`.

## Performance Optimizations
- Lazy creation of Jinja environment and CLI objects until first use.
- Use of Werkzeuge streaming and `wsgi.file_wrapper` when provided by servers.
- Template caching keyed by filename and blueprint to avoid repeated parsing.
- Background reloader (when debug) monitors file timestamps efficiently.

## Security Considerations
- Sessions signed via itsdangerous with per-app secret key. NullSession used when key missing to prevent silent failures.
- `send_from_directory` sanitizes paths using `werkzeug.utils.safe_join`.
- CLI `--debug` is opt-in; production warnings emitted if auto-detected.
- Request context denies usage outside active context, preventing cross-thread data leakage.

## Testing Architecture
- Test client uses `EnvironBuilder` to craft WSGI environments and automatically pushes/pops contexts on each request.
- CLI runner mirrors `click.testing.CliRunner` but injects app contexts for commands decorated with `with_appcontext`.

## Build System
- Packaged via `flit`, with `pyproject.toml` describing metadata and dependencies. Clean-room implementation may use any build backend but must expose equivalent wheel/SDist contents and metadata fields.

## Dependencies
- Mandatory runtime: Werkzeug, Jinja2, ItsDangerous, Click, MarkupSafe, Blinker (optional but recommended). Async optional: `asgiref`.
- Development/test dependencies (pytest, tox, ruff) inform testing strategy but need not be reimplemented.

## Extension Points
- Blueprint registration callbacks (`record`, `record_once`).
- Template filters/tests/globals for both app and blueprint scopes.
- CLI command groups via `AppGroup` and `FlaskGroup`.
- Session interface pluggability, JSON provider overrides, logger customization, URL map converters (extend `BaseConverter`).
- Signals enabling external subscribers to hook into template render, request lifecycle, flashing, and app context events.
