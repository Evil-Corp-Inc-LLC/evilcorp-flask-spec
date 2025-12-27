# Flask API Reference (Clean Room)

This reference enumerates every public symbol exported by `flask` and documented submodules. Signatures use Python type hint notation. Examples are conceptual and independently written.

## 1. Application Core

### 1.1 `class Flask(import_name: str, static_url_path: str | None = None, static_folder: str | os.PathLike | None = 'static', template_folder: str | os.PathLike | None = 'templates', instance_path: str | None = None, instance_relative_config: bool = False, root_path: str | None = None)`
**Purpose.** Represents a WSGI application with routing, config, and extension hooks.

**Key Parameters.**
- `import_name` *(str, required)*: Dotted path of the package/module containing the application.
- `static_url_path` *(str | None, optional)*: URL where static files are served. Defaults to `/static` when `static_folder` is provided.
- `static_folder` *(pathlike | None)*: Filesystem directory for static assets. When `None`, no static route is added.
- `template_folder` *(pathlike | None)*: Directory containing Jinja templates relative to the package.
- `instance_path` *(str | None)*: Absolute path to instance-specific files. Autodetected when `instance_relative_config=True`.
- `instance_relative_config` *(bool)*: Indicates configuration files are loaded relative to `instance_path`.
- `root_path` *(str | None)*: Overrides the root path detection; rarely needed.

**Attributes.**
- `config: Config` – dict-like store of configuration keys as described in the specification.
- `jinja_env: Environment` – lazily created Jinja environment.
- `url_map: werkzeug.routing.Map` – routing table.
- `view_functions: dict[str, Callable]` – endpoint -> view mapping.
- `blueprints: dict[str, Blueprint]` – registered blueprints.
- `shell_context_processors`, `template_context_processors`, `before_request_funcs`, etc. – hook registries.
- `session_interface: SessionInterface` – handles session storage/signing.
- `json: JSONProvider` – active JSON provider instance.

**Key Methods & Decorators.**
- `route(rule: str, **options)`: Register a view function for HTTP methods. Methods default to `['GET']`, include `OPTIONS` automatically, and respect `endpoint`, `strict_slashes`, `defaults`, `subdomain`.
- `add_url_rule(rule, endpoint=None, view_func=None, provide_automatic_options=True, **options)`: Low-level registration; raises `AssertionError` on duplicate endpoint without `replace=True`.
- `get/post/put/delete/patch(rule, **options)`: Shortcut decorators restricting HTTP verb.
- `before_request(f)`, `before_app_request(f)`: Register functions executed before request dispatch (per-blueprint or global). Returning a response short-circuits view execution.
- `after_request(f)`, `after_app_request(f)`: Receive response objects post-dispatch for last-mile mutation; must return a response.
- `teardown_request(f)`, `teardown_appcontext(f)`: Always called after response finalization; receive exception info and must not raise unless intentionally crashing.
- `url_value_preprocessor(f)`, `url_defaults(f)`: Manage URL build/match defaults.
- `context_processor(f)`: Injects extra template variables.
- `template_filter(name=None)`, `template_test(name=None)`, `template_global(name=None)`: Register callables accessible in Jinja.
- `errorhandler(code_or_exception)`, `register_error_handler(code_or_exception, f)`: map errors/exceptions to handlers.
- `shell_context_processor(f)`: Provide objects to the interactive shell.
- `blueprint.record(f)`: Run callback during blueprint registration.
- `register_blueprint(blueprint, **options)`: Attach blueprint to app with optional `url_prefix`, `subdomain`, `url_defaults`, `name_prefix`.
- `iter_blueprints()`: Iterate registered blueprint objects.
- `dispatch_request(ctx)`, `full_dispatch_request(ctx)`: Internal orchestrators for request handling.
- `make_response(rv)`: Normalize return value into `Response`.
- `ensure_sync(func)`: Guarantee a callable can run in sync context, awaiting async views when necessary.
- `async_to_sync(func)`: Wrap asynchronous functions for synchronous use (internal helper exposed for testing).
- `app_context()`: Returns context manager that pushes an application context.
- `request_context(environ)`: Returns context manager binding both app and request contexts to a WSGI environ.
- `test_request_context(*args, **kwargs)`: Convenience wrapper around Werkzeug `EnvironBuilder` for tests.
- `test_client(use_cookies=True, **kwargs)`: Provide `FlaskClient` instance bound to the app.
- `test_cli_runner(**kwargs)`: Provide `FlaskCliRunner` for Click-based tests.
- `run(**options)`: Launch Werkzeug development server. Accepts `host`, `port`, `debug`, `load_dotenv`, `use_reloader`, `use_debugger`, `extra_files`, `ssl_context`.
- `wsgi_app(environ, start_response)`: Core WSGI callable.
- `__call__(environ, start_response)`: Delegates to `wsgi_app`.

**Edge Cases & Errors.**
- Registering blueprints after first request raises `AssertionError` unless `Blueprint` declares itself deferred.
- Calling request-only hooks outside an application context raises `RuntimeError`.
- `run()` refuses to execute in production if `debug=False` unless explicitly invoked (mirrors Werkzeug warnings).

**Example.**
```python
app = Flask(__name__)

@app.route('/hello', methods=['GET', 'POST'])
def hello():
    if request.method == 'POST':
        flash('Saved')
        return redirect(url_for('hello'))
    return render_template('hello.html', user=g.user)
```

### 1.2 `class Blueprint(name: str, import_name: str, static_folder: str | os.PathLike | None = None, static_url_path: str | None = None, template_folder: str | os.PathLike | None = None, url_prefix: str | None = None, subdomain: str | None = None, url_defaults: dict | None = None, cli_group: str | None = None)`
**Purpose.** Package routes, templates, static assets, and hooks for reuse across applications.

**Behavior.**
- Each blueprint maintains its own `name`, `url_prefix`, and `subdomain`. Registration merges rules into the parent app’s `url_map`.
- Provides the same decorator interface as `Flask` (`route`, HTTP verb shortcuts, `before_app_request`, etc.) but scopes them to the blueprint or to the parent app (prefixed with `before_app_*`).
- `record(func)` receives a `BlueprintSetupState` instance when the blueprint is registered, allowing delayed configuration.
- Blueprints may register CLI commands via `cli.command`.

**Edge Cases.**
- Re-registering the same blueprint object with different options is permitted; stateful attributes must not leak between apps beyond the blueprint definition.
- Conflicting blueprint names raise `ValueError` unless `name_prefix` is used.

**Example.**
```python
admin = Blueprint('admin', __name__, url_prefix='/admin')

@admin.before_request
def ensure_staff():
    if not g.user.is_staff:
        abort(403)
```

## 2. Request & Response Layer

### 2.1 `class Request(werkzeug.wrappers.Request)`
**Purpose.** Encapsulates HTTP request data with Flask-specific helpers.

**Key Attributes.**
- `method`, `scheme`, `root_path`, `path`, `full_path`, `url`, `base_url`, `url_root`, `host`, `host_url`, `script_root`.
- `args`: immutable MultiDict of query parameters (str -> list[str]).
- `form`: immutable MultiDict of form fields.
- `files`: MultiDict mapping field name to `FileStorage` (provides `.save`, `.stream`).
- `cookies`: dict of cookie values.
- `headers`: case-insensitive structure.
- `data`: raw request body (bytes).
- `json`: property returning parsed JSON payload or `None`.
- `get_json(force=False, silent=False, cache=True)`: parse JSON with content-type validation. Raises `BadRequest` unless `silent=True`.
- `blueprint`: the name of the matched blueprint, if any.
- `endpoint`: matched endpoint string.
- `view_args`: dict of variables extracted from the URL route.
- `max_content_length`: derived from app config.
- `on_json_loading_failed(e)`: hook for customizing JSON errors.

**Behavior & Edge Cases.**
- Access to data/form/args lazily reads the underlying stream; once consumed, the input stream cannot be rewound unless `stream` is manually reset.
- JSON caching reuses parsed object per request unless `cache=False`.
- `is_secure` returns true for HTTPS, `is_xhr` removed (no longer available).

### 2.2 `class Response(werkzeug.wrappers.Response)`
**Purpose.** Outgoing HTTP response with Flask sugar.

**Key Methods.**
- `set_cookie(key, value='', max_age=None, expires=None, path='/', domain=None, secure=False, httponly=True, samesite='Lax')`
- `delete_cookie(key, path='/', domain=None, samesite=None)`
- `freeze()` to make underlying iterator reusable.
- `.json`: property returning parsed JSON body when `mimetype` matches `application/json`.
- `get_json(force=False, silent=False)` similar to request counterpart.
- `calculate_content_length()` ensures `Content-Length` header is set when possible.

**Behavior.**
- Response objects may wrap streaming iterables; `direct_passthrough=True` prevents Flask from iterating during `process_response`.

## 3. Context Proxies & Utilities

### 3.1 Proxies
- `current_app`: resolves to the active `Flask` instance within an app context. Access outside context raises `RuntimeError("Working outside of application context")`.
- `request`: resolves to `Request` during an active request context.
- `session`: resolves to `SessionMixin` instance specific to the current request.
- `g`: resolves to `_AppCtxGlobals` namespace for storing request scoped data.

### 3.2 Context Helpers
- `has_app_context() -> bool`: True when an application context is on the stack.
- `has_request_context() -> bool`: True when a request context (implies app context) exists.
- `copy_current_request_context(f)` decorator: clones current context so the wrapped function can run later (e.g., background thread) with the same request/app references.
- `after_this_request(f)`: registers a callback executed after the current request returns a response.

**Behavior.** Context copying duplicates request-specific proxies but not the underlying socket; running copied contexts after the original has torn down results in `RuntimeError`.

## 4. Routing & URL Utilities

### 4.1 `url_for(endpoint: str, **values) -> str`
**Purpose.** Build a URL for a given endpoint and values, optionally forcing external URLs.

**Parameters.**
- `_external` *(bool)*: build absolute URL using `SERVER_NAME` or active request context.
- `_scheme` *(str)*: override scheme when `_external=True`.
- `_anchor` *(str)*: append `#fragment`.
- `_method` *(str)*: pick rule variant registered for a method other than GET.
- `_fallback` *(str | None)*: when provided, return fallback string instead of raising `BuildError`.
- Additional keyword arguments populate dynamic route segments or query string.

**Returns.** URL string.

**Behavior/Errors.** Raises `BuildError` when endpoint or arguments do not match any rule. Uses blueprint `url_defaults` to fill missing values.

### 4.2 `redirect(location: str | Response, code: int = 302, Response=ResponseClass) -> Response`
- Returns a response object with `Location` header. Accepts absolute or relative URLs. Validates status code is in 3xx range; else raises `ValueError`.

### 4.3 `abort(code_or_response, *args, **kwargs)`
- With integer HTTP code: raises a `werkzeug.exceptions.HTTPException` (e.g., 404). With `Response` object: raises it directly. Additional kwargs passed to the exception constructor.

### 4.4 `make_response(*args)`
- Accepts string/bytes, dict (converted with `jsonify`), tuple `(body, status, headers)`, or existing `Response`. Returns `Response` object.

### 4.5 `send_file(path_or_file, mimetype=None, as_attachment=False, download_name=None, conditional=True, etag=True, max_age=None, last_modified=None)`
- Streams a file or file-like object. Sets `Content-Disposition` for attachments, handles range requests, and supports `pathlib.Path`. Requires application context for config lookups.

### 4.6 `send_from_directory(directory, path, **kwargs)`
- Validates `path` is within `directory`, optionally resolves `Path` objects, then delegates to `send_file`.

### 4.7 `stream_with_context(generator)`
- Wraps an iterator/generator so the request context stays active while streaming. Ensures teardown handlers execute after iteration completes or fails.

## 5. Messaging & Flashing

### 5.1 `flash(message: str, category: str = 'message')`
- Stores message and category in the session under `_flashes`. Requires session support.

### 5.2 `get_flashed_messages(with_categories=False, category_filter=())`
- Pops flashed messages from the session (removes them). When `with_categories=True`, returns list of `(category, message)` tuples; otherwise just messages. `category_filter` restricts categories.

## 6. JSON Support (`flask.json`)

### 6.1 `jsonify(*args, **kwargs)`
- Serializes dict/list/kwargs to JSON, sets mimetype to `application/json`, ensures ASCII escaping per config, sorts keys when `JSON_SORT_KEYS=True`, and sets status code 200 unless overriding `status` via `Response`.

### 6.2 `dumps(obj, *, app=None, **kwargs)` / `dump(obj, fp, *, app=None, **kwargs)`
- Use active app JSON provider (if context exists) for serialization; fallback to `json` module defaults. Accepts `indent`, `separators`, `sort_keys` overrides.

### 6.3 `loads(data, *, app=None, **kwargs)` / `load(fp, *, app=None, **kwargs)`
- Parse JSON strings/bytes/streams using provider. Raise `BadRequest` equivalents if invalid when `app` context active.

### 6.4 `class JSONProvider`
- Abstract base defining `dumps`, `loads`, `default` (serialization fallback), `ensure_ascii`, `sort_keys`, `response_class` references, and `iterencode`.

### 6.5 `class DefaultJSONProvider(JSONProvider)`
- Implements JSON behavior conforming to Flask defaults (UTF-8, ASCII escaping). Provides `load/load`, `dumps/dump`, `loads/load` wrappers and registers tag system.

### 6.6 `flask.json.tag`
- Provides serializer tags for advanced types (e.g., `UUID`, `datetime`). Implementers must support registration hooks (`TaggedJSONSerializer`, `TagManager`).

## 7. Template Rendering

### 7.1 `render_template(template_name, **context)`
- Loads template from app and blueprint loaders, merges `context_processor` values, renders to string. Raises `TemplateNotFound` when missing. Uses `select_jinja_autoescape` for safety.

### 7.2 `render_template_string(source, **context)`
- Renders inline template text.

### 7.3 `stream_template(template_name, **context)` / `stream_template_string(source, **context)`
- Return a streaming Jinja generator; first chunk contains rendered head and ensures headers are sent immediately.

### 7.4 `get_template_attribute(template_name, attribute)`
- Loads template and returns named attribute (e.g., macro) callable. Useful for testing template-level functions.

## 8. Sessions (`flask.sessions`)

### 8.1 `class SessionMixin` / `class SecureCookieSession(dict, SessionMixin)`
- Dict-like object tracking modifications via `modified` flag. `SecureCookieSession` stores data client-side via HMAC-signed cookie.

### 8.2 `class NullSession(SessionMixin)`
- Raises `RuntimeError` on mutation; used when secret key missing to warn about disabled sessions.

### 8.3 `class SessionInterface`
- Defines methods `open_session(app, request)`, `save_session(app, session, response)`, `get_cookie_domain`, `get_cookie_path`, `get_cookie_httponly`, `get_cookie_secure`, `get_cookie_samesite`, `get_expiration_time`. Clean-room implementation must match call order.

### 8.4 `class SecureCookieSessionInterface(SessionInterface)`
- Default implementation storing session payload in cookies via itsdangerous signer. Configurable attributes: `session_class`, `serializer`, `salt`, `digest_method`, `key_derivation`. Must honor `SESSION_REFRESH_EACH_REQUEST` and `PERMANENT_SESSION_LIFETIME`.

## 9. CLI & Environment Helpers (`flask.cli`)

### 9.1 `load_dotenv(path=None)` / `get_load_dotenv(default=True)` / `get_debug_flag()`
- Determine whether `.env`/`.flaskenv` files should be loaded and whether debug mode is active based on `FLASK_DEBUG`/`FLASK_ENV` environment variables. `load_dotenv` returns bool indicating whether files were loaded.

### 9.2 `with_appcontext(f)`
- Click decorator ensuring the wrapped command runs within an application context resolved from `FLASK_APP`.

### 9.3 `pass_script_info(f)`
- Click decorator injecting `ScriptInfo` (holds app-factory metadata) into commands.

### 9.4 `class ScriptInfo`
- Resolves application object (import string or factory), caches the result, tracks app context reference counts.

### 9.5 `class FlaskGroup(click.Group)` / `class AppGroup(click.Group)`
- Provide CLI command groups aware of Flask applications. `FlaskGroup` extends `flask --help` with built-ins (`run`, `shell`). `AppGroup` registers CLI commands within blueprints or extensions.

### Built-in Commands
- `flask run`: starts dev server, honors `--host`, `--port`, `--debug`, `--reload`, `--with-threads`, `--cert/--key`.
- `flask shell`: opens Python shell with app context and registered objects from `shell_context_processor`.
- `flask routes`: lists registered routes.
- `flask test`, `flask db` (extensions) rely on CLI scaffolding.

## 10. Testing Utilities (`flask.testing`)

### 10.1 `class FlaskClient(werkzeug.test.Client)`
- Factory: returned by `app.test_client(use_cookies=True)`. Maintains cookie jar between requests, exposes HTTP verb helpers (`get`, `post`, `put`, `delete`, `options`, `patch`) plus `open` for generic invocation.
- `session_transaction()` context manager yields a mutable session object for editing between requests.
- Accepts `json` argument to automatically serialize payload and set `Content-Type` when sending requests.

### 10.2 `class FlaskCliRunner(click.testing.CliRunner)`
- Provides `invoke(command=None, args=None, app=None, **kwargs)` which automatically pushes app context unless `standalone_mode=False`.

## 11. Views (`flask.views`)

### 11.1 `class View`
- Base for class-based views. Requires overriding `dispatch_request` method. Instances are callable and can be registered as view functions.

### 11.2 `class MethodView(View)`
- Dispatches HTTP methods (`get`, `post`, etc.) to corresponding methods on subclass, falling back to `options`. Raises `NotImplementedError` when method not defined.

## 12. Signals (`flask.signals`)

Signals fire via Blinker only when the library is installed; otherwise, accessors return `None` and connecting is a no-op.

- `template_rendered(sender, template, context)`
- `before_render_template(sender, template, context)`
- `request_started(sender)`
- `request_finished(sender, response)`
- `request_tearing_down(sender, exc)`
- `got_request_exception(sender, exception)`
- `appcontext_pushed(sender, app_ctx)`
- `appcontext_popped(sender, app_ctx)`
- `appcontext_tearing_down(sender, exc)`
- `message_flashed(sender, message, category)`

Subscribers must accept `sender` plus keyword arguments; return values are ignored.

## 13. Logging (`flask.logging`)

- `create_logger(app)` returns configured `logging.Logger` using `app.import_name` as namespace, sets default handlers when not configured, and respects `FLASK_ENV` for log level.
- `default_handler` is a stream handler writing to stderr with level `INFO`.

## 14. JSON Tagging Utilities

- `class TaggedJSONSerializer`: serializes Python types unsupported by JSON by emitting `{'__type__': tag, 'value': ...}` structures. Methods: `tag(value)`, `untag(value)`, `register(tag, serializer, deserializer)`.
- Built-in tags: for `datetime`, `decimal.Decimal`, `bytes`, `UUID`. Clean-room implementation must provide identical tag names to remain interoperable with serialized session data.

## 15. Request/Response Lifecycle Support

### 15.1 `class AppContext`
- Manages `g`, `app`, and `url_adapter`. Methods: `push()`, `pop(exc=None)`, `__enter__`, `__exit__`. Maintains reference counting for CLI usage.

### 15.2 `_AppCtxGlobals`
- Attribute container (supports `.get`, `.pop`, `.setdefault`, iteration). Reset on each context creation.

### 15.3 `flask.ctx.has_app_context`, `flask.ctx.has_request_context`
- Equivalent to root-level helpers; included for completeness.

## 16. Utility Decorators & Helpers

- `with_appcontext`: described above, ensures CLI commands run with an app context.
- `pass_script_info`: described above.
- `stream_with_context`: ensures context persistence for streaming.
- `get_template_attribute`: fetches macros/test functions from templates.
- `BlueprintSetupState`: captures app, blueprint, and options during registration; accessible in `record` callbacks with attributes `app`, `blueprint`, `first_registration`, `options`.

## 17. Example Usage Patterns

### Request Context Copying
```python
@app.route('/long-task')
def long_task():
    @copy_current_request_context
    def worker(user_id):
        send_email(user_id)
    threading.Thread(target=worker, args=(g.user.id,)).start()
    return '', 202
```

### Custom JSON Provider
```python
class ISOJSONProvider(DefaultJSONProvider):
    def default(self, obj):
        if isinstance(obj, datetime):
            return obj.isoformat()
        return super().default(obj)

app.json_provider_class = ISOJSONProvider
app.json = app.json_provider_class(app)
```

### Template Streaming
```python
@app.get('/events')
def events():
    def generate():
        yield 'data: start\n\n'
        for chunk in stream_source():
            yield f'data: {chunk}\n\n'
    return Response(stream_with_context(generate()), mimetype='text/event-stream')
```

This reference, together with `SPECIFICATION.md`, enumerates every callable surface the clean-room implementation must reproduce.
