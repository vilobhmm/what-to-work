# CLAUDE.md — AI Assistant Guide for `what-to-work`

## Repository Overview

**Repository:** `vilobhmm/what-to-work`
**Status:** Newly initialized — no source code or project structure yet.

This file provides guidance for AI assistants (Claude Code, etc.) working in this repository. Update it as the project evolves.

## Current State

- Empty repository with no commits, no source files, and no build configuration.
- Remote origin configured at the repository host.

## Getting Started (for AI assistants)

When this repository gains source code, update this file with:

1. **Project purpose** — What the project does and who it's for.
2. **Tech stack** — Languages, frameworks, and key libraries.
3. **Directory structure** — Layout of `src/`, `tests/`, config files, etc.
4. **Build and run commands** — How to install dependencies, build, and start the project.
5. **Testing** — How to run the full test suite and individual tests.
6. **Linting and formatting** — Tools used and how to run them.
7. **Key conventions** — Naming patterns, import styles, code organization rules.
8. **CI/CD** — Pipeline configuration and deployment process.

## Development Workflow

### Git Conventions

- Work on feature branches (e.g., `claude/...` branches for AI-assisted work).
- Write clear, descriptive commit messages.
- Push with `git push -u origin <branch-name>`.

### Before Committing

- Ensure all tests pass (once tests exist).
- Run linters/formatters (once configured).
- Review changes with `git diff` before staging.

## Guidelines for AI Assistants

- **Read before editing.** Always read a file before modifying it.
- **Minimal changes.** Only change what is necessary to complete the task. Avoid over-engineering.
- **No guessing.** If the project structure or conventions are unclear, explore the codebase first.
- **Security.** Do not introduce vulnerabilities (injection, XSS, exposed secrets, etc.).
- **No secrets in code.** Never commit `.env` files, API keys, or credentials.
- **Update this file.** When the project structure changes significantly, update CLAUDE.md to reflect it.
