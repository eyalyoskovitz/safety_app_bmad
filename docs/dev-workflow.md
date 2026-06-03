# Development Workflow

## Overview

This project uses a skill-based development pipeline. Each skill has a defined input and output, keeping Claude consistent across sessions.

## Prerequisite Artifacts

Before any story development begins, the following must exist:

- Product Requirements Document (PRD) — defines MVP, epics, and stories
- Architecture Document — technical decisions and system design
- Design System — UI patterns, tokens, and components

## Development Pipeline (per story)

```
PRD + Architecture + Design System
        ↓
  create-tech-story  →  tech spec doc
        ↓
    dev-story        →  code committed
        ↓
    test-story       →  tests passing
        ↓
    code-review      →  approved / fixed
        ↓
       push
```

## Skills

### `create-tech-story`
Translates a user story from the epics/stories doc into a technical implementation spec.
- **Input:** user story + PRD + architecture + design system
- **Output:** tech spec doc (files to touch, patterns to follow, decisions made)

### `dev-story`
Implements the tech spec. Does not make architectural decisions — those are resolved in the tech spec.
- **Input:** tech spec doc
- **Output:** working code committed to branch

### `test-story`
Writes and runs tests against the implementation. Kept separate to enforce testing standards consistently.
- **Input:** implemented code + tech spec (for acceptance criteria)
- **Output:** passing tests committed

### `code-review`
Reviews the diff before the story is considered done.
- **Input:** git diff / committed changes
- **Output:** approval or list of required fixes

## Plan Mode

With this pipeline, plan mode is rarely needed. Use it only for:
- One-off tasks outside the story pipeline (debugging, refactors, infra changes)
- When a tech spec is ambiguous and you want Claude to reason through file-level approach before touching anything

## Starting from Zero (No Code Yet)

`dev-story` expects some codebase to exist. For the very first story:

1. Use `create-tech-story` to define the scaffold/project setup story
2. Use plan mode (or direct instruction) to scaffold the initial project structure
3. Commit the scaffold
4. From story 2 onward, use the full pipeline above
