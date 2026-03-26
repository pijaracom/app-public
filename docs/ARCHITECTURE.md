# Public Architecture

This document describes the current public-facing architecture direction for Pijara without exposing internal code or operational secrets.

## Core Principle

Pijara has moved to a `Static Raw-Optimized` architecture.

The goal is simple: keep generation fast, keep editing structured, and keep preview output easy to reason about.

## High-Level Flow

```mermaid
flowchart LR
    A["User prompt"] --> B["Intent + generation routing"]
    B --> C["Master templates<br/>vector(384)"]
    C --> D["Project source of truth<br/>current_json"]
    D --> E["Active edit session<br/>Redis"]
    E --> F["Patch engine<br/>insert | replace | remove"]
    F --> G["Static preview files<br/>index.html + style.css + config.json"]
    G --> H["Review, export, publish"]
```

## Public Data Boundaries

### 1. Template Layer

- master templates are stored centrally
- template retrieval uses `vector(384)` embeddings
- this layer is designed to be reusable and retrieval-friendly

### 2. User Project Layer

- `user_projects.current_json` is treated as the canonical user project state
- user-facing edits resolve back to structured JSON rather than ad hoc file drift

### 3. Active Session Layer

- active editing state is held in Redis
- session state is scoped per user and project
- session cleanup is part of the runtime contract

### 4. Preview Layer

- previews are static by design
- output is constrained to `index.html`, `style.css`, and `config.json`
- this avoids the heavier and less predictable preview path of sandboxed React/Vite/JSX rendering

## Runtime Editing Rules

- patching should be explicit and scoped
- full rewrites are discouraged in favor of `insert`, `replace`, and `remove`
- the preview runner is expected to stay HTML/CSS-first

## Model Roles

The current public model split is:

- `DeepSeek R1` for genesis
- `GPT-5 Nano` for diff patching
- `all-mini-lm-l6-v2` for embeddings

This split exists to separate first-pass generation, iterative refinement, and retrieval concerns.

## Legacy Note

Older `lego` paths still exist in some internal areas as compatibility leftovers, but they are not the target architecture for new work.

## Why This Matters

For startup teams, the main benefit of this architecture is operational clarity:

- easier to inspect
- easier to patch safely
- easier to reason about state
- easier to export and publish

That clarity is a large part of the product thesis behind Pijara.
