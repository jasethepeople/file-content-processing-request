# Project Hermes

A security-focused, local-first agent platform: a FastAPI service with end-to-end-encrypted sessions, a strict plugin contract (capability-scoped, human-approval by default), and routing to local models via Ollama. The API binds to loopback and is designed to be reached through host-managed ingress.

## What's inside

- `main.py` (repo root export) / `app/` package layout per the Dockerfile — the FastAPI entrypoint.
- `base.py` — the strict plugin contract: manifest-first registration, declared capabilities must be a subset of server policy, no general shell executor.
- `e2ee.py`, `config.py`, `browser_assistant.py` — encryption session handling, configuration, and browser assistance modules.
- `Project Hermes.md`, `Project Hermes Architecture Blueprint.md`, `database-schema.md` — design documents.
- `Verification Record.md` — recorded verification results.
- `Dockerfile`, `docker-compose.yml` — container setup (Postgres + Redis, hardened: read-only FS, dropped capabilities).
- `config.example.yaml`, `.env.example` — example configuration.

## Tech

Python, FastAPI, Celery, Redis, SQLAlchemy, Playwright, cryptography (Argon2id), Pydantic, Docker.

## Run

```sh
docker compose up   # builds and starts the API on 127.0.0.1:8000
```

## Status

Working implementation with design documents and a verification record. Secrets are injected at boot; the example config contains placeholders only.
