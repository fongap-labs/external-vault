# Agent Guide

Follow the central rules in [Action Worker AGENTS.md](https://github.com/fongap-labs/action-worker/blob/main/AGENTS.md); central rules and machine-executable policy win on conflict. Protected branches require PRs; interfaces, comments and logs use English; maintenance documents use Simplified Chinese. Report verification honestly and never leak credentials.

## Branches

`dev` is retired and does not exist; never reinitialize or target it. Follow the central branch contract with `main` as the PR target.

## External Vault

- `tools/` holds public catalogs and distribution metadata; `skills/` holds public specifications and prompts; `output/` holds non-program assets; GitHub Releases hold versioned executables.
- Program source, tests, build/packaging implementation and private configuration stay in the source repository; never commit versioned binaries, installers or packages to Git.
- The source repository builds and verifies artifacts, then dispatches `run-release` to Action Worker; target repository write credentials live in Action Worker.
- Follow `docs/ARCHITECTURE.md` and `docs/DISTRIBUTION_GOVERNANCE.md` before changing distribution behavior.
