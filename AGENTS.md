# Agent Guide

Follow the central rules in [Action Worker AGENTS.md](https://github.com/fongap-labs/action-worker/blob/main/AGENTS.md); central rules and machine-executable policy win on conflict. Protected branches require PRs; interfaces, comments and logs use English; maintenance documents use Simplified Chinese. Report verification honestly and never leak credentials.

## Branches

`dev` is retired and does not exist; never reinitialize or target it. Follow the central branch contract with `main` as the PR target.

## External Vault

- `tools/` holds public catalogs and distribution metadata; `skills/` holds public specifications and prompts; `output/` holds non-program assets; GitHub Releases hold versioned executables.
- Program source, tests, build/packaging implementation and private configuration stay in the source repository; never commit versioned binaries, installers or packages to Git.
- The source repository builds and verifies artifacts, then dispatches `run-release` to Action Worker; target repository write credentials live in Action Worker.
- Follow `docs/ARCHITECTURE.md` and `docs/DISTRIBUTION_GOVERNANCE.md` before changing distribution behavior.

## Architecture and Languages

- Target stack is **Rust + TypeScript** (strict): TypeScript / Node.js for UI, orchestration, API/gateway, MCP, plugins and cross-platform engineering/CI scripts; Rust for performance-sensitive paths, low-level system capabilities, security cores and zero-runtime-dependency cross-platform single-file tools.
- Additions are strictly controlled; legacy code migrates incrementally with zero breakage and no performance regression. Do not add a third language without clear benefit or rewrite simple glue in Rust. Public scripts use Node built-ins and Web standards; OS-specific implementations are confined to thin adapters; legacy JS/TS and OS-specific scripts migrate incrementally.

## Collaboration Rules

- Work to the task's requirements without adding extra gates or processes.
- When explaining design intent, inspect git commit / PR history; state clearly when the history does not say.
- Keep PR descriptions at most 40 lines using Why / What changed / Scope / Tradeoffs / Blast Radius / Verification; put logs and long tables behind links.
