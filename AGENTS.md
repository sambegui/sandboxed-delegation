# AGENTS.md

## Project overview

Reference implementation of delegated coding: a chat agent gets eleven MCP
tools (no shell) and submits tasks to a policy-enforced worker sandbox; the
bridge runs git worktrees and checks, records evidence, and leaves merge
decisions to a human. Built and tested on Hermes Agent + OpenShell v0.1.2
(rootless Podman) + omp 18.9.2. The bridge is Python standard library only.
Status: working reference implementation, not a product; read
`docs/trust-model.md` before pointing it at anything real.

## Commands

Quickstart (real bridge against a fake sandbox CLI and fake omp; needs Python
3.13+ and git):

```bash
python3 examples/quickstart.py
cd tests && python3 -m unittest discover .
```

CI (`.github/workflows/test.yml`) runs the same two commands on Python 3.13 and
3.14.

Build the worker image (rootless Podman; script checks free disk and defaults to
tag `localhost/omp-worker:18.9.2-1`):

```bash
cd worker-image && bash build.sh [context-dir] [tag]
```

## Project structure

- `bridge/` — MCP server and task engine: `mcp_http.py`, `engine.py`, `runner_rpc.py`, `runner_batch.py`, `identity.py`, `store.py`, `config.py`, `shell.py`, `models.py`, `assets/rpcd.sh`.
- `tests/` — unit/security suite against fake sandbox/omp (`test_*.py`, fakes).
- `examples/` — `quickstart.py`, `bridge.toml.example`, `omp-bridge.service`, `wait-task.sh`, skill example, and `workspace-AGENTS.md` (template for delegated workspaces, not this repo's agent instructions).
- `worker-image/` — `Dockerfile`, `build.sh`, pinned npm/requirements, example policy and provider profile.
- `docs/` — `architecture.md`, `trust-model.md`, `identity.md`, `why-not-ssh.md`.

## Conventions

- One locked git worktree and branch per task; the bridge never merges. Submitting agents supply `done_criteria` as literal command arrays and the bridge runs them after each round.
- Per-agent tokens; an agent sees only its own tasks; model selection is limited to operator-defined aliases (never model ids, URLs, or credentials).
- Git identity is decided and verified by the bridge per task (`docs/identity.md`).
- Every round leaves evidence for the human reviewer: spec, round log, check results, identity record.
- Bridge code stays stdlib-only; tests use fakes and must run offline without a real sandbox or model.

## Guardrails

- Never let the bridge merge, push to a default branch, or bypass check execution; worker claims of completion are advisory.
- Do not relax the model allowlist or pass provider credentials/model ids through agent input.
- Do not commit live tokens, hostnames, credentials, or private deployment details; `docs/` and `examples/` are sanitized references.
- Keep stack claims honest: only Hermes + OpenShell + omp has been exercised; do not state other stacks are supported without evidence.
- Read `docs/trust-model.md` before security-relevant changes.
