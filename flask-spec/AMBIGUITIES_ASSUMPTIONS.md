# Ambiguities & Assumptions

Each ambiguity receives an ID (AMB-XXX). Associated assumptions (ASM-XXX) explain the chosen interpretation and its risk.

## AMB-001 – Async View Execution Order
- **Ambiguity:** Upstream code interleaves async and sync views via `ensure_sync`, but the precise scheduling guarantees (e.g., thread vs event loop) are not explicitly documented.
- **Missing Detail:** Whether async views must always run in an event loop tied to the request thread or may reuse a shared loop.
- **Assumption ASM-001:** Async views execute under `asyncio.run`-style single-shot loops per request unless the clean-room implementation provides an integration hook to reuse an existing loop. This matches the observable behavior that async views behave like regular coroutine functions awaiting background tasks.
- **Impact/Risk:** Divergent scheduling could affect resource usage or concurrency semantics for advanced users relying on loop identity.

## AMB-002 – Template Auto-Reload Granularity
- **Ambiguity:** The frequency and mechanism for detecting template file changes when `TEMPLATES_AUTO_RELOAD=True` is not rigorously specified.
- **Missing Detail:** Should the implementation watch file mtimes on every render or cache timestamps per template load?
- **Assumption ASM-002:** Follow Werkzeug/Jinja practice—check template loader mtimes when `DEBUG` or `TEMPLATES_AUTO_RELOAD` is enabled, caching compiled templates otherwise. Deviations affect performance but not correctness.
- **Impact/Risk:** Overly aggressive checks may hurt performance; too few checks delay template refresh.

## AMB-003 – JSON Provider Error Messages
- **Ambiguity:** Exact wording/content type of JSON parsing errors (e.g., `BadRequest` description) varies between releases.
- **Missing Detail:** Canonical error text is not specified.
- **Assumption ASM-003:** Use human-readable messages (e.g., "Failed to decode JSON object") consistent with HTTP 400 semantics. Acceptance relies on status code and exception type rather than exact string.
- **Impact/Risk:** Tests that assert message substrings may fail unless updated to accept the new text.

## AMB-004 – CLI Dotenv Search Paths
- **Ambiguity:** When multiple `.env` files exist (project root, instance folder), ordering rules are implicit.
- **Missing Detail:** Should `.flaskenv` override `.env`, and are nested directories traversed?
- **Assumption ASM-004:** Mimic standard behavior—load `.env` first, then `.flaskenv`, both located at the project root (directory containing `FLASK_APP`). Later files override earlier values. No recursive directory search.
- **Impact/Risk:** Users storing env files elsewhere must set `FLASK_RUN_FROM_CLI=0` or configure manually; otherwise they might observe different override orders.

## AMB-005 – Signal Emission Without Blinker
- **Ambiguity:** When Blinker is absent, should accessing signals raise, warn, or silently no-op?
- **Missing Detail:** Official docs mention optional behavior but not the exact fallback semantics.
- **Assumption ASM-005:** Export signal objects that behave like dummy dispatchers returning `None` when `connect` is called. They should log a debug message but not raise. This matches user expectation that lack of Blinker disables signals gracefully.
- **Impact/Risk:** Extensions expecting Blinker may silently fail to receive signals until they opt-in to dependency.

## AMB-006 – Session Cookie SameSite Default
- **Ambiguity:** Default `SameSite` changed across browsers; spec requires `Lax`, but upstream releases sometimes used `None` for certain versions.
- **Missing Detail:** Whether to auto-upgrade to `Lax` when config unspecified.
- **Assumption ASM-006:** Default to `Lax` unless `SESSION_COOKIE_SAMESITE` explicitly set, aligning with modern recommendations. Documented in security section.
- **Impact/Risk:** Applications relying on cross-site POSTs without explicit configuration must opt-in to `None`.

These ambiguities should be revisited once additional authoritative guidance is available. Until then, the matching assumptions drive implementation and testing.
