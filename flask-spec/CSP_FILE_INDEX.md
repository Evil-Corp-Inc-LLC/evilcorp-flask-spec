# CSP File Index

| File | Summary | Key Sections |
| --- | --- | --- |
| `README.md` | Orientation guide explaining CSP purpose, directory layout, usage, principles, and verification checklist. | Directory Overview · Usage Guidance · Key Principles · Testing Expectations · Verification Checklist |
| `SPECIFICATION.md` | Formal behavioral specification defining scope, interfaces, contracts, data model, performance, interoperability, security, testing, and prohibited content overview. | Problem Statement · External Interfaces · Behavioral Contracts · Data Model · Performance & Security · Test Suite · Prohibited Content |
| `API_REFERENCE.md` | Detailed description of every public class, function, proxy, and signal, including parameters, return types, behaviors, errors, and examples. | Application Core · Request/Response · Context Helpers · Routing · JSON · Templates · Sessions · CLI · Testing · Signals |
| `ARCHITECTURE.md` | High-level architecture describing layers, context stacks, module organization, export strategy, performance considerations, and extension points. | Overview · High-Level Architecture · Core Components · Module Organization · Security · Testing Architecture |
| `REQUIREMENTS_REGISTER.md` | Numbered requirements with acceptance criteria grouped by category for traceability. | Module Export · Core API · Chaining · Callbacks · Templates · JSON · Sessions · Performance · Security · Testing |
| `IMPLEMENTATION_PLAN.md` | Phase-based roadmap covering infrastructure, runtime, tooling, tests, and release tasks tied to requirements. | Phase 1 Core · Phase 2 Runtime · Phase 3 CLI · Phase 4 Utilities · Phase 5 Testing · Phase 6 Build |
| `AMBIGUITIES_ASSUMPTIONS.md` | Catalog of unresolved questions with documented assumptions and risks. | AMB-001 Async Views · AMB-002 Template Reload · AMB-003 JSON Errors · AMB-004 Dotenv Paths · AMB-005 Signals · AMB-006 SameSite |
| `PROHIBITED_CONTENT.md` | Compliance checklist enumerating forbidden artifacts (code, docs, tests, constants, etc.) and allowed content boundaries. | Code Prohibition · Documentation · Tests · Implementation Details · Constants · Regex · Error Messages · Configuration · Naming · Style · Architecture · Verification · Allowed Content |
| `USER_INTERACTION_GUIDE.md` | Conceptual guide for developers showing app setup, contexts, templating, CLI usage, testing, and best practices. | Quick Start · Context Patterns · Routing · Templates · JSON & Sessions · CLI & Testing · Best Practices |
