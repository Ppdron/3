# CLAUDE.md

This file provides guidance to Claude and other AI assistants working in this repository.

## Repository Status

This is a newly initialized repository with no source files yet. This document will be updated as the project is built out.

---

## Project Overview

> **TODO:** Describe the project purpose, goals, and high-level architecture once the project is established.

---

## Repository Structure

> **TODO:** Document the directory layout once source files are added. Example template:
>
> ```
> /
> ├── src/           # Application source code
> ├── tests/         # Test files
> ├── docs/          # Documentation
> ├── scripts/       # Build and utility scripts
> └── CLAUDE.md      # This file
> ```

---

## Technology Stack

> **TODO:** List languages, frameworks, and runtime versions once established.

---

## Development Setup

> **TODO:** Document environment setup steps (dependencies, environment variables, initial build, etc.) once the project is initialized.

---

## Common Commands

> **TODO:** List the commands used day-to-day. Example template:
>
> ```bash
> # Install dependencies
> <install command>
>
> # Run development server / main entry point
> <run command>
>
> # Run tests
> <test command>
>
> # Lint and format code
> <lint command>
>
> # Build for production
> <build command>
> ```

---

## Testing

> **TODO:** Document the test framework, how to run tests, and how to add new tests once testing infrastructure is established.

---

## Code Style and Conventions

> **TODO:** Document language-specific style guides, linter configuration, and formatting rules once they are configured.

General principles to follow regardless of stack:

- Keep functions and modules small and single-purpose.
- Prefer explicit over implicit behavior.
- Write self-documenting code; only add comments where intent is not obvious.
- Avoid over-engineering: do the simplest thing that satisfies the requirement.
- Delete unused code rather than commenting it out.

---

## Git Workflow

### Branching

- Feature branches follow the pattern: `<username>/<short-description>` or `claude/<task-id>`.
- Never push directly to `main`/`master` without a pull request.
- Keep commits focused and atomic (one logical change per commit).

### Commit Messages

Use the imperative mood in the subject line:

```
Add user authentication endpoint
Fix null pointer in payment processor
Refactor database connection pooling
```

- Subject line: 50 characters or fewer.
- Body (optional): wrap at 72 characters, explain *why* not *what*.

### Pull Requests

- Keep PRs small and focused.
- Include a description of what changed and why.
- Ensure all tests pass before requesting review.

---

## AI Assistant Guidelines

When working in this repository, Claude and other AI assistants should:

1. **Read before editing.** Always read a file before modifying it to understand context.
2. **Prefer editing existing files** over creating new ones.
3. **Avoid over-engineering.** Only make changes that are directly requested or clearly necessary.
4. **Do not add unsolicited refactors** — bug fixes should not silently clean up surrounding code.
5. **Do not add comments, docstrings, or type annotations** to code that was not changed.
6. **Delete, do not comment out,** unused code.
7. **Do not add backwards-compatibility shims** unless explicitly asked.
8. **Follow existing conventions** for naming, structure, and style already present in the codebase.
9. **Security:** Never introduce command injection, XSS, SQL injection, or other OWASP Top 10 vulnerabilities. Validate input only at system boundaries.
10. **Update this file** whenever significant architectural decisions are made or new workflows are established.

---

## Architecture Decision Log

> Record significant decisions here so future contributors understand the rationale.

| Date | Decision | Rationale |
|------|----------|-----------|
| 2026-02-19 | Repository initialized | Project kickoff |

---

## Known Issues / TODOs

> Track outstanding work that doesn't fit in the issue tracker.

- [ ] Define project purpose and goals.
- [ ] Choose and configure technology stack.
- [ ] Set up CI/CD pipeline.
- [ ] Configure linting and code formatting.
- [ ] Write initial tests.
