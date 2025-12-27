# Prohibited Content Checklist

This checklist ensures the clean-room effort remains independent of pallets/flask source code, documentation, and tests.

## 1. Code Prohibition
- No source files, snippets, or functions copied from the upstream repository, including generated code.
- No reuse of original variable names or internal helper identifiers unless they appear in the public API surface (e.g., `Flask`, `Blueprint`).
- No references to upstream comments or docstrings.

## 2. Documentation Prohibition
- Do not copy README/tutorial prose, changelog entries, or docstrings verbatim.
- Examples must be freshly written and materially different from upstream tutorials.

## 3. Test Prohibition
- Unit tests, fixtures, golden files, or datasets from upstream MUST NOT be reused.
- Behavior-driven scenario descriptions must be rewritten even if covering the same logic.

## 4. Implementation Details Prohibition
- Internal algorithms, optimizations, or data structures observed in the original source cannot be duplicated unless they arise independently from public behavior.
- Avoid duplicating unique control-flow comments or helper abstractions (e.g., no copy of upstream `_split_blueprint_path`).

## 5. Constants & Magic Numbers
- Do not replicate hard-coded constants from upstream (e.g., buffer sizes, default chunk sizes) unless they are part of public behavior (such as HTTP status codes). When required, justify them via standards.

## 6. Regular Expressions
- Any regex derived from upstream code is prohibited. New regexes must be authored independently and justified by specs.

## 7. Error Messages
- Exact wording from upstream exceptions must not be copied. Craft new, clear error text aligned with the specification.

## 8. Configuration
- Example configuration files (`.flaskenv`, `config.py`, etc.) must be original or generic, not lifted from upstream docs.

## 9. Naming Conventions
- Internal module or helper names unique to upstream code are barred. Public API names remain because they define compatibility.

## 10. Code Style
- Do not mirror upstream formatting, comment style, or organizational quirks (e.g., section banners). Adopt a neutral, team-approved style.

## 11. Architecture
- High-level design notes may reference behavior but must not restate upstream architectural commentary verbatim.

## 12. Verification Checklist
- Prior to commit, verify that no file contains upstream snippets by running plagiarism checks or manual reviews.
- Confirm that contributors attest to not referencing upstream source while coding.

## 13. Allowed Content
- Behavioral descriptions, interface contracts, and examples derived independently from runtime observations or public documentation are allowed.
- Code implementing public APIs is allowed as long as it is independently written.
- References to third-party standards (WSGI, HTTP, Jinja, Click) are permitted when citing their official docs.

Adhering to this checklist is mandatory for every commit in the clean-room implementation.
