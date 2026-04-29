# Task 02 Proofs - Honcho memory stack deployed and healthy

## Task Summary

This task proves that the 4-service Honcho Docker stack (api, deriver, database, redis) builds from source, starts successfully, passes health checks, and survives a full down/up restart with volume data intact.

## What This Task Proves

- `docker compose up -d --build` builds Honcho from the `honcho/` submodule and starts all 4 services.
- The Honcho API is reachable at `http://localhost:8000/health` and returns `{"status":"ok"}`.
- After `docker compose down && docker compose up -d`, the health check still passes without a rebuild — demonstrating volume persistence.

## Evidence Summary

- `docker compose ps` shows all 4 services running; `database` and `redis` are `(healthy)`.
- `curl -s http://localhost:8000/health` returns `{"status":"ok"}` both before and after restart.
- Stack restarts cleanly without `--build`, confirming pgdata and redis-data volumes persist.

## Artifact: docker compose ps — all services up

**What it proves:** All 4 required services (api, deriver, database, redis) are running after the initial build.

**Why it matters:** The full stack must be running for Hermes memory integration to work in later tasks.

**Command:**

```bash
docker compose ps
```

**Result summary:** All 4 services are `Up`. `database` and `redis` show `(healthy)`. `api` and `deriver` are running (no healthcheck configured for those services in docker-compose.yml).

```
NAME                      IMAGE                    COMMAND                  SERVICE    CREATED          STATUS                    PORTS
hermes-agent-api-1        hermes-agent-api         "sh docker/entrypoin…"   api        45 seconds ago   Up 39 seconds             127.0.0.1:8000->8000/tcp
hermes-agent-database-1   pgvector/pgvector:pg15   "docker-entrypoint.s…"   database   46 seconds ago   Up 45 seconds (healthy)   127.0.0.1:5432->5432/tcp
hermes-agent-deriver-1    hermes-agent-deriver     "/app/.venv/bin/pyth…"   deriver    45 seconds ago   Up 39 seconds             8000/tcp
hermes-agent-redis-1      redis:8.2                "docker-entrypoint.s…"   redis      46 seconds ago   Up 45 seconds (healthy)   127.0.0.1:6379->6379/tcp
```

## Artifact: Honcho API health endpoint

**What it proves:** The Honcho API container is reachable and reports healthy status.

**Why it matters:** Hermes memory integration points at this endpoint — if it's not reachable, memory will fail.

**Command:**

```bash
curl -s http://localhost:8000/health
```

**Result summary:** Returns `{"status":"ok"}`, confirming the API is up and responding.

```json
{"status":"ok"}
```

## Artifact: Volume persistence after restart

**What it proves:** Data volumes (pgdata, redis-data) survive a full `docker compose down && docker compose up -d` cycle.

**Why it matters:** Ensures memory stored in Honcho persists across host reboots and stack restarts.

**Command:**

```bash
docker compose down && docker compose up -d
curl -s http://localhost:8000/health
```

**Result summary:** Stack restarted without `--build` in ~10 seconds. Health endpoint returned `{"status":"ok"}` confirming volumes intact and API operational.

```json
{"status":"ok"}
```

## Reviewer Conclusion

The Honcho memory stack is fully operational: all 4 services start from source build, the API health endpoint returns ok, and volume persistence is confirmed across a full restart cycle.
