# AGENTS.md

## Cursor Cloud specific instructions

This repository (`seprepo/test`) is currently a **placeholder**: it contains only `README.md` and has no application source, package manifests, Docker setup, or CI configuration.

### Services

There are **no services** to start for local development until application code is added (no API, frontend, database, or `docker-compose`).

### Tooling available on the VM

The cloud VM includes common development runtimes (verified during environment setup):

- **Node.js** — use when JavaScript/TypeScript code is added
- **Python 3** — use when Python code is added
- **Git** — repository is on `main`, remote `origin` → `github.com/seprepo/test`

### Lint / test / build / run

Not applicable until a stack is chosen and manifests are committed (e.g. `package.json`, `pyproject.toml`, `Makefile`).

When you add an app, document the exact commands here and extend the VM **update script** (via SetupVmEnvironment) with only dependency-refresh steps (e.g. `npm install`, `uv sync`) — not dev-server or compose startup.

### Hello-world / E2E verification (current repo)

Until a product exists, “working environment” means: clone is present, `git status` is clean, and `git fetch origin` succeeds. No end-to-end product flow is available yet.
