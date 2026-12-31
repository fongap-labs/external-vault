# External Vault Project Policy

> **<span style="color:red">CONFLICT: No rule here may conflict with root AGENTS.md; any conflict requires manual confirmation and must be annotated here in bold red before resolution.</span>**

This file supplements the shared root AGENTS.md with External Vault-specific rules. It is machine-read and English-only; it never weakens or overrides AGENTS.md.

- dev is retired and does not exist; never reinitialize or target it. Follow the central branch contract with main as the PR target.
- tools/ holds public catalogs and distribution metadata; skills/ holds public specifications and prompts; output/ holds non-program assets; GitHub Releases hold versioned executables.
- Program source, tests, build/packaging implementation and private configuration stay in the source repository; never commit versioned binaries, installers or packages to Git.
- The source repository builds and verifies artifacts, then dispatches run-release to Action Worker; target repository write credentials live in Action Worker.
- Follow docs/ARCHITECTURE.md and docs/DISTRIBUTION_GOVERNANCE.md before changing distribution behavior.