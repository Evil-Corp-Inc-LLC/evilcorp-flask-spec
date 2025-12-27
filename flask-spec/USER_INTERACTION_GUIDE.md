# User Interaction Guide

This guide illustrates how developers interact with the clean-room Flask implementation using conceptual examples.

## 1. Quick Start
```python
from flask import Flask, request, jsonify

app = Flask(__name__)

@app.route('/status')
def status():
    return jsonify(service='payments', healthy=True)

if __name__ == '__main__':
    app.run(debug=True)
```
- Setting `debug=True` enables auto-reload and interactive debugger per config.
- Use environment variable `FLASK_APP=proj:create_app` for factory-based deployments.

## 2. Context Patterns
- **Application context**: Use `with app.app_context():` when accessing `current_app`, `url_for`, or `g` outside a request (e.g., CLI scripts).
- **Request context**: In tests, wrap logic in `with app.test_request_context('/path?foo=1'):` to inspect `request.args`.
- **Copying contexts**: Decorate background tasks with `@copy_current_request_context` when they need the same proxies.

## 3. Routing & Blueprints
```python
blog = Blueprint('blog', __name__, url_prefix='/blog')

@blog.route('/')
def index():
    posts = get_recent_posts()
    return render_template('blog/index.html', posts=posts)

app.register_blueprint(blog)
```
- Prefixes (`/blog`) and subdomains are applied automatically.
- Blueprint-level hooks (`@blog.before_app_request`) run in the parent app context.

## 4. Templates & Streaming
```python
@app.context_processor
def inject_user():
    return {'current_user': g.user}

@app.get('/report')
def report():
    def render_rows():
        yield from generate_csv_rows()
    headers = {'Content-Disposition': 'attachment; filename=report.csv'}
    return Response(stream_with_context(render_rows()), mimetype='text/csv', headers=headers)
```
- Use `render_template` for HTML, `render_template_string` for quick snippets, and `stream_template` for long-running renders.

## 5. JSON, Sessions, and Flashing
- `request.get_json()` parses JSON payloads when `Content-Type` is `application/json`.
- Modify session data like `session['user_id'] = 42`; mark `session.permanent = True` for long-lived cookies.
- Flash messages: `flash('Saved profile', 'success')` and display them with `get_flashed_messages(with_categories=True)`.

## 6. CLI & Environment
```bash
$ export FLASK_APP=proj:create_app
$ flask run --host=0.0.0.0 --debug
$ flask shell
```
- `.flaskenv` or `.env` files set default environment variables when `FLASK_RUN_FROM_CLI` is unset.
- Custom commands: decorate Click commands with `@app.cli.command()` and `@with_appcontext` to run inside the app context.

## 7. Testing & Clients
```python
def test_profile(client):
    rv = client.get('/profile', headers={'X-Auth': 'token'})
    assert rv.status_code == 200
    data = rv.get_json()
    assert data['username'] == 'demo'
```
- Use `app.test_client()` fixture for HTTP tests. Provide `json={...}` to automatically serialize payloads.
- CLI tests: `runner = app.test_cli_runner(); runner.invoke(args=['routes'])`.

## 8. Extensions & Best Practices
- Register third-party extensions inside the application factory, passing `app` or using lazy init (e.g., `db.init_app(app)`).
- Keep secret keys in environment variables; never commit them.
- Use blueprints to separate large apps, and leverage `app.config.from_prefixed_env('MYAPP')` for environment-driven settings.

## 9. Module Loading Patterns
- Package layouts typically include `proj/__init__.py` exposing `create_app` and `proj/routes.py` containing blueprint registrations.
- To serve via WSGI servers (gunicorn, uWSGI), point them to `proj:app` or `proj:create_app()` per server docs.

## 10. Functional Variant
- Flask does not ship a functional-programming namespace. For function chaining, rely on decorators and helper functions documented in `API_REFERENCE.md`.

Adhering to these patterns ensures applications built atop the clean-room implementation behave like those built on upstream Flask.
