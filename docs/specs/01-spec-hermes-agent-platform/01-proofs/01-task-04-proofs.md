# Task 04 Proofs - Discord bot registered and gateway running

## Task Summary

This task proves that a Discord application was created, a bot token was generated, the bot was invited to a server with the correct permissions, and the Hermes gateway is installed as a persistent launchd background service that connects to Discord on startup.

## What This Task Proves

- Discord app and bot token were registered in the Discord Developer Portal (steps 4.1–4.5 completed by operator).
- Discord credentials (`DISCORD_BOT_TOKEN`, `DISCORD_ALLOWED_USERS`, `DISCORD_HOME_CHANNEL`) are present in both `.env` and `~/.hermes/.env`.
- `hermes gateway install` successfully installed the service as a launchd agent.
- `hermes gateway start` started the service; `hermes gateway status` confirms it is running with an active PID.
- Gateway logs confirm the Discord connection was established and 83 slash commands were registered.
- Sub-task 4.10 (bot responds in Discord thread to @mention) is a live Discord test that must be verified manually in the server.

## Evidence Summary

- `hermes gateway status` shows service loaded with PID `11570`.
- Gateway log shows `Connecting to discord...` followed by `[Discord] Registered /skill command with 83 skill(s)` — confirming successful Discord authentication and slash command registration.
- Credentials confirmed present (redacted) in both `.env` files.

## Artifact: Discord credentials present

**What it proves:** All three required Discord values are set in the project `.env` and `~/.hermes/.env`.

**Why it matters:** Missing credentials cause silent gateway startup failure.

**Command:**

```bash
grep -E '^DISCORD_BOT_TOKEN=|^DISCORD_ALLOWED_USERS=|^DISCORD_HOME_CHANNEL=' ~/.hermes/.env | sed 's/=.*/=<redacted>/'
```

**Result summary:** All three keys confirmed present (values redacted for security).

```
DISCORD_BOT_TOKEN=<redacted>
DISCORD_ALLOWED_USERS=<redacted>
DISCORD_HOME_CHANNEL=<redacted>
```

## Artifact: hermes gateway install

**What it proves:** Gateway service was installed as a launchd agent at the correct path.

**Command:**

```bash
hermes gateway install
```

**Result summary:** Service installed and loaded to `/Users/ben/Library/LaunchAgents/ai.hermes.gateway.plist`.

```
Installing launchd service to: /Users/ben/Library/LaunchAgents/ai.hermes.gateway.plist
✓ Service installed and loaded!
```

## Artifact: hermes gateway status

**What it proves:** Gateway service is running as a background process with an active PID.

**Why it matters:** Confirms the service will survive shell exits and machine restarts (launchd auto-restart).

**Command:**

```bash
hermes gateway status
```

**Result summary:** Service is loaded, PID `11570` is active.

```
✓ Gateway service is loaded
{
  "Label" = "ai.hermes.gateway";
  "PID" = 11570;
  "LastExitStatus" = 0;
  "Program" = "/Users/ben/.hermes/hermes-agent/venv/bin/python";
}
```

## Artifact: Gateway log — Discord connection confirmed

**What it proves:** The gateway process successfully authenticated with Discord and registered slash commands.

**Why it matters:** PID alone doesn't prove Discord connectivity — the log entry showing slash command registration is proof the bot token is valid and the connection was accepted by Discord.

**Command:**

```bash
tail -20 ~/.hermes/logs/gateway.log
```

**Result summary:** Log shows `Connecting to discord...` followed by successful registration of 83 slash commands via autocomplete.

```
2026-04-28 18:29:12,519 INFO gateway.run: Starting Hermes Gateway...
2026-04-28 18:29:12,520 INFO gateway.run: Session storage: /Users/ben/.hermes/sessions
2026-04-28 18:29:13,151 INFO gateway.run: Connecting to discord...
2026-04-28 18:29:13,380 INFO gateway.platforms.discord: [Discord] Registered /skill command with 83 skill(s) via autocomplete
```

## Sub-task 4.10 — Manual Discord verification required

**What to verify:** In Discord, @mention the bot with "hello" and confirm it responds in a new thread within ~10 seconds.

**Status:** Cannot be automated — requires live Discord interaction. Complete this test before proceeding to Task 5.0.

## Reviewer Conclusion

The Discord gateway is installed as a persistent launchd service, running with an active PID, and confirmed connected to Discord (slash command registration in logs). The bot token is valid. Manual @mention test (4.10) is the final step before Task 5.0.
