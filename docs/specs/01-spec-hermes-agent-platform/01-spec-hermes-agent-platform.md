# 01-spec-hermes-agent-platform

## Introduction/Overview

This spec describes the end-to-end setup of a self-hosted agentic platform on a local macOS machine. The platform pairs **Hermes Agent** (Nous Research) — an autonomous AI with a 47-tool registry and multi-platform messaging gateways — with **Honcho** (Plastic Labs) as its persistent memory store. The primary access channel is Discord, giving the operator a conversational interface to a stateful, tool-capable AI agent that remembers context across sessions.

The scaffold (project directory, docker-compose.yml, config files, Honcho submodule) was created prior to this spec. This spec captures what a fully operational platform looks like and serves as the acceptance criteria for completing the setup and verifying each capability.

---

## Goals

- Run a self-hosted Honcho memory stack (PostgreSQL/pgvector + Redis + API + Deriver) that passes a health check and stores memory durably across restarts.
- Install and configure Hermes Agent to use Anthropic/Claude as its LLM backend and Honcho as its memory provider.
- Connect Hermes to a Discord server so the operator can chat with the agent via Discord mentions in a thread-per-conversation model.
- Verify web search (Tavily), local code execution, and natural-language task scheduling all function end-to-end through the Discord interface.
- Establish a reproducible, version-controlled configuration baseline so the platform can be rebuilt from the repo.

---

## User Stories

**As an operator**, I want to start the Honcho Docker stack with a single command so that the memory backend is running without manual database setup.

**As an operator**, I want to chat with the Hermes agent from the terminal so that I can verify memory and tool functionality before connecting Discord.

**As an operator**, I want to send a message in Discord and receive a response from the agent so that I have a persistent, always-available conversational interface without opening a terminal.

**As an operator**, I want the agent to remember facts from previous sessions so that I don't have to re-establish context every time I start a new conversation.

**As an operator**, I want the agent to search the web and execute code on my machine when asked so that I can delegate research and automation tasks through Discord.

---

## Demoable Units of Work

### Unit 1: Honcho Memory Stack Running and Healthy

**Purpose:** Establishes the durable memory backend. Nothing else in the platform works without it.

**Functional Requirements:**
- The system shall start four Docker services (`database`, `redis`, `api`, `deriver`) via `docker compose up -d --build` from the project root.
- The `database` service shall use `pgvector/pgvector:pg15` with the pgvector extension initialized via `honcho/database/init.sql`.
- The `api` service shall expose port 8000 bound to `127.0.0.1` only.
- The system shall report all four services as healthy via `docker compose ps`.
- The Honcho API shall return a successful health response at `http://localhost:8000/health`.
- The system shall persist memory data in a named Docker volume (`pgdata`) that survives `docker compose down` and `docker compose up`.

**Proof Artifacts:**
- Terminal output: `docker compose ps` shows all four services with status `Up` (healthy) — demonstrates the stack is running.
- Terminal output: `curl http://localhost:8000/health` returns `{"status":"ok"}` or equivalent — demonstrates the API is reachable.
- Restart test: stop and restart the stack; previously stored data is still present — demonstrates volume persistence.

---

### Unit 2: Hermes CLI Agent with Honcho Memory

**Purpose:** Confirms Hermes is installed, configured to use Claude, and wired to the local Honcho instance before any Discord dependency is introduced.

**Functional Requirements:**
- The system shall install Hermes Agent to `~/.hermes/` via the official install script.
- The operator shall configure Hermes with `hermes-config.yaml` settings (model: `claude-sonnet-4-6`, memory provider: honcho, terminal backend: local, web backend: tavily).
- The system shall connect to the local Honcho API at `http://localhost:8000` as confirmed by `hermes memory status`.
- The operator shall be able to start a CLI chat session with `hermes chat` and receive a response.
- The system shall write a memory fact during a session and retrieve it in a subsequent session without repeating it.
- The terminal tool shall execute a shell command (e.g., `echo hello`) when asked via chat.
- The web search tool shall return results for a web query when asked via chat.

**Proof Artifacts:**
- Terminal output: `hermes memory status` shows provider `honcho` connected to `http://localhost:8000` — demonstrates memory integration.
- CLI session: ask the agent "what's 2+2?" and receive a correct response — demonstrates basic LLM function.
- Memory test: tell the agent "my project name is hermes-agent", end session, start new session, ask "what is my project name?" — response includes "hermes-agent" without being told again — demonstrates cross-session memory.
- Tool test: ask the agent to run `echo hello` — demonstrates code execution.
- Tool test: ask the agent to search for current weather — demonstrates web search.

---

### Unit 3: Discord Gateway Active and Responding

**Purpose:** Brings the conversational interface online so the agent is accessible through Discord.

**Functional Requirements:**
- The operator shall create a Discord application and bot via the Discord Developer Portal, enabling Message Content Intent and Server Members Intent.
- The bot shall be invited to a Discord server with permissions: Send Messages, Read Message History, Attach Files, Use Slash Commands.
- The system shall start the Hermes Discord gateway as a background service via `hermes gateway install && hermes gateway start`.
- The bot shall respond when @mentioned in a Discord channel.
- The bot shall create a new thread per conversation when `auto_thread: true` is set.
- The bot shall only respond to users listed in `DISCORD_ALLOWED_USERS` or `DISCORD_ALLOWED_ROLES`.
- The bot shall not respond to @everyone or @role mentions.

**Proof Artifacts:**
- Terminal output: `hermes gateway status` shows the gateway running — demonstrates the service is active.
- Discord: @mention the bot with "hello" in a server channel; bot responds in a new thread — demonstrates basic Discord connectivity.
- Discord: send a message from a non-allowlisted user; bot does not respond — demonstrates access control.
- Discord: use the `/new` in-chat command to reset conversation — demonstrates slash command functionality.

---

### Unit 4: Feature Verification — Web Search, Code Execution, Scheduling

**Purpose:** Confirms the three additional features requested (web search, code execution, scheduling) are operational through the Discord interface in the same path a user will actually use them.

**Functional Requirements:**
- The system shall retrieve live web search results when the operator asks a question requiring current information via Discord.
- The system shall execute a local shell command or Python snippet on the host machine when asked via Discord and return the output.
- The system shall accept a natural-language scheduling request (e.g., "remind me to check logs in 10 minutes") and execute it at the specified time.
- The web search tool shall use the Tavily backend configured via `TAVILY_API_KEY`.
- The code execution tool shall use the `local` terminal backend with a 300-second timeout.

**Proof Artifacts:**
- Discord: ask "what is today's top news headline?" — agent returns a current result with a source — demonstrates live web search via Discord.
- Discord: ask "run `python3 -c 'print(2**10)'` and show me the output" — agent returns `1024` — demonstrates code execution via Discord.
- Discord: ask "remind me in 1 minute to check on the docker stack" — agent confirms the task; 1 minute later posts a reminder unprompted — demonstrates natural-language scheduling.

---

## Non-Goals (Out of Scope)

1. **Multi-user access**: This setup is configured for a single operator (`DISCORD_ALLOWED_USERS` is one user ID). Multi-user RBAC is not in scope.
2. **Public-facing deployment**: All services are bound to `127.0.0.1`. No reverse proxy, TLS, or cloud deployment is included.
3. **Docker sandboxed code execution**: Code runs in the local terminal backend. Sandboxed Docker execution is not configured in this spec.
4. **Additional messaging gateways**: Telegram, Slack, email, and other Hermes gateways are not configured. Only Discord.
5. **Honcho authentication**: `AUTH_USE_AUTH=false` — no JWT auth is enabled. This is a local-only deployment.
6. **Custom agent skills or tool development**: No new Hermes tools or skills are written. Only built-in tools are used.
7. **Monitoring / observability stack**: Prometheus and Grafana are available in the Honcho docker-compose but not enabled.

---

## Design Considerations

No specific UI/UX design requirements. The primary interface is Discord's existing chat UI, with Hermes threading behavior configured via `hermes-config.yaml`. The operator interacts with the agent using natural language; no custom frontend is built.

---

## Repository Standards

The project at `/Users/ben/code/hermes-agent` follows these conventions established during scaffolding:

- **Configuration over code**: the platform is configured entirely through `hermes-config.yaml`, `.env`, and `docker-compose.yml` — no application code is written.
- **Secrets hygiene**: `.env` is gitignored; `.env.example` is committed with placeholder values. No real credentials are ever committed.
- **Honcho as a git submodule**: `honcho/` is a submodule pointing to `https://github.com/plastic-labs/honcho.git`. Update with `git submodule update --remote honcho`.
- **No comments explaining what**: config files use comments only for non-obvious WHY (e.g., why OpenAI key is needed for embeddings alongside Anthropic key).
- **Minimal scope**: do not add features, abstractions, or tooling not required by this spec.

---

## Technical Considerations

**Honcho stack build:** Honcho has no pre-built Docker image on Docker Hub; it must be built from the `honcho/` submodule source via `docker compose up --build`. First build is slow (~3–5 min); subsequent starts are fast.

**Dual API key requirement:** Honcho's embedding pipeline defaults to `text-embedding-3-small` (OpenAI). An `LLM_OPENAI_API_KEY` is required even though Claude is used for all LLM text generation. This is a Honcho architectural constraint, not a design choice.

**Hermes config merge:** Hermes generates its own `~/.hermes/config.yaml` during `hermes setup`. The repo's `hermes-config.yaml` must be manually merged into the generated file (or symlinked). The two files must not conflict.

**Port binding:** Honcho API binds to `127.0.0.1:8000` only. If a port conflict exists with another local service, the `ports` entry in `docker-compose.yml` must be changed before first run.

**Discord gateway affinity:** Hermes Discord gateway maintains a persistent WebSocket connection. It must run as a background worker (via `hermes gateway install`), not a one-shot process. Restarting the host machine requires `hermes gateway start` again unless the service is set to launch at login.

**Tavily free tier:** 1,000 searches/month. Sufficient for personal use; monitor usage if delegating frequent research tasks.

**Scheduling implementation:** Hermes natural-language scheduling uses its built-in cron/task system. No external cron daemon is required.

---

## Security Considerations

- **API keys in `.env`**: `ANTHROPIC_API_KEY`, `LLM_ANTHROPIC_API_KEY`, `LLM_OPENAI_API_KEY`, `DISCORD_BOT_TOKEN`, and `TAVILY_API_KEY` must never be committed. `.gitignore` already excludes `.env`.
- **Discord allowlist**: `DISCORD_ALLOWED_USERS` must contain only the operator's user ID before the gateway is started. An empty or misconfigured allowlist could expose the agent to other server members.
- **Local-only binding**: All Docker services bind to `127.0.0.1`. Do not change port bindings to `0.0.0.0` without adding authentication (`AUTH_USE_AUTH=true` + `AUTH_JWT_SECRET`).
- **Code execution scope**: The `local` terminal backend runs commands directly on the host as the current user. Be aware that anything asked of the agent via Discord can execute arbitrary code on the machine.
- **Proof artifacts**: screenshots of terminal output may contain API key fragments or user IDs — review before sharing.

---

## Success Metrics

1. **Stack reliability**: `docker compose ps` shows all four Honcho services healthy after a cold start with no manual intervention.
2. **Memory persistence**: a fact told to the agent in session N is recalled correctly in session N+1 without repetition.
3. **Discord round-trip latency**: a simple @mention receives a response within 10 seconds under normal conditions.
4. **Tool coverage**: all three feature tools (web search, code execution, scheduling) produce correct output when invoked via Discord at least once.
5. **Reproducibility**: a complete teardown (`docker compose down -v`, `rm -rf ~/.hermes`) and rebuild from the repo restores full functionality.

---

## Open Questions

1. Should `hermes gateway start` be added to a macOS Login Item or launchd plist so the Discord bot survives reboots automatically?
2. Should the Postgres default credentials (`postgres/postgres`) be rotated to something non-default, even for a localhost-only deployment?
3. Is there a specific Discord server / channel structure in mind (e.g., dedicated `#hermes` channel, DM-only, multi-channel)?
4. Should additional Hermes gateways (e.g., Telegram for mobile access) be added in a follow-on spec?
5. Should the Honcho submodule be pinned to a specific tag/commit rather than tracking `main`, for stability?
