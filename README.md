# Pijara

![Pijara architecture preview](./assets/public-architecture.svg)

Pijara is an AI builder for startup teams that want to move from prompt to polished web experiences without turning the editing loop into chaos.

[Website](https://pijara.com) | [Public Architecture](./docs/ARCHITECTURE.md) | [Security](./SECURITY.md)

## Why It Exists

Most AI builders are good at first drafts and weak at control. Pijara is being designed around a different promise:

- fast first output
- structured project state
- patch-based iteration instead of full rewrites
- static preview files that are easy to inspect
- a product flow that works for founders, operators, and startup teams

## What Pijara Is Optimizing For

- Landing pages that are ready to ship faster
- Product sites and internal tools generated from prompts
- Safer iteration loops with explicit edit operations
- Clear state boundaries between template data, active session state, and published preview output

## Public Technical Signals

This public repository is intentionally documentation-first, but it reflects the current product direction:

- `Static Raw-Optimized` architecture
- `master_templates` with `vector(384)` embeddings
- `user_projects.current_json` as the user project source of truth
- Redis-backed active editing state
- static preview output via `index.html`, `style.css`, and `config.json`
- patch operations constrained to `insert`, `replace`, and `remove`
- model roles split across generation, patching, and embeddings

More detail lives in [docs/ARCHITECTURE.md](./docs/ARCHITECTURE.md).

## Why The Public Repo Is Limited

The production application, infrastructure wiring, admin tooling, provider credentials, deployment automation, and internal operational code stay in a separate private repository.

That split is intentional:

- public repo for product story, architecture, and safe technical context
- private repo for source code, infrastructure, secrets, and operational workflows

## Current Product Direction

- Faster startup-ready generation from structured templates
- Safer refinement with scoped patching instead of blanket rewrites
- Static preview rendering that is easier to validate and export
- Better continuity between prompt, project memory, and active editing state

## For Founders, Reviewers, And AI Agents

If you are evaluating Pijara as a startup product, this repo should answer three quick questions:

1. Is there a clear product thesis?
2. Is the architecture opinionated instead of hand-wavy?
3. Is the team making deliberate security and scope decisions?

That is exactly what this public repository is meant to show.

## Repository Scope

Included here:

- public-facing product overview
- high-level architecture notes
- security posture for the public/private split
- documentation that helps technical reviewers understand the direction

Not included here:

- main application source code
- environment variables or secret material
- provider credentials
- internal admin tooling
- deployment scripts
- private operational documents

## Status

Pijara is actively evolving. This public repo is a curated window into the product and architecture, not a mirror of the full internal codebase.
