# Task 03 Proofs - Hermes Agent installed and configured

## Task Summary

This task proves that Hermes Agent is installed, configured to use Anthropic directly and Honcho for memory, and that all four core capabilities — chat, code execution, web search, and cross-session memory — work correctly from the CLI.

## What This Task Proves

- `hermes --version` confirms Hermes is installed at v0.11.0.
- `hermes memory status` shows provider `honcho` as active and available.
- A basic chat query returns a coherent response via direct Anthropic API.
- Local code execution (`echo hello`) works through the terminal tool.
- Web search (Tavily) returns a current result with a cited source URL.
- A fact stated in one session is correctly recalled in a subsequent new session — demonstrating Honcho cross-session memory.

## Evidence Summary

- Hermes v0.11.0 installed and accessible via `~/.hermes/hermes-agent/venv/bin/hermes`.
- Config merged: `provider: anthropic`, `memory.provider: honcho`, Honcho URL in `.env`.
- All 4 capability tests pass with `hermes chat -q` (single-query non-interactive mode).

## Artifact: hermes --version

**What it proves:** Hermes is installed and reports a version string.

**Why it matters:** Required for all downstream tasks.

**Command:**

```bash
~/.hermes/hermes-agent/venv/bin/hermes --version
```

**Result summary:** Returns `Hermes Agent v0.11.0 (2026.4.23)`.

```
Hermes Agent v0.11.0 (2026.4.23)
Project: /Users/ben/.hermes/hermes-agent
Python: 3.11.15
OpenAI SDK: 2.32.0
Up to date
```

## Artifact: hermes memory status

**What it proves:** Honcho provider is active and reachable.

**Why it matters:** If memory status is not `available`, cross-session memory and Discord memory will silently fail.

**Command:**

```bash
~/.hermes/hermes-agent/venv/bin/hermes memory status
```

**Result summary:** Shows `Provider: honcho`, `Status: available ✓`, plugin installed.

```
Memory status
────────────────────────────────────────
  Built-in:  always active
  Provider:  honcho

  Plugin:    installed ✓
  Status:    available ✓
```

## Artifact: Basic chat response

**What it proves:** Hermes connects to Anthropic directly and returns a coherent response.

**Command:**

```bash
hermes chat -q "what is 2+2?" -Q
```

**Result summary:** Returns `4`. No OpenRouter routing — direct Anthropic API confirmed.

```
4
```

## Artifact: Local code execution

**What it proves:** The terminal tool executes local commands and returns output.

**Why it matters:** Code execution is a core capability verified before enabling the Discord gateway.

**Command:**

```bash
hermes chat -q "run the command: echo hello" -Q
```

**Result summary:** Returns `hello`, confirming local shell execution via the terminal tool.

```
hello
```

## Artifact: Web search with source citation

**What it proves:** Tavily web search is wired and returns results with source URLs.

**Command:**

```bash
hermes chat -q "search the web and tell me the current stable release version of Python. Cite the source." -Q
```

**Result summary:** Returns a current Python version with source URL `https://www.python.org/downloads/source/`, confirming live Tavily integration.

```
The current stable release of Python is Python 3.14.4, released on April 7, 2026.
Source: https://www.python.org/downloads/source/
```

## Artifact: Cross-session memory recall

**What it proves:** A fact stored in one session is recalled in a new independent session via Honcho.

**Why it matters:** This is the core value proposition of the Honcho integration — persistent user memory across conversations.

**Session 1 command:**

```bash
hermes chat -q "My project folder is called hermes-agent. Remember this fact." -Q
```

**Session 1 result:** `Got it. Saved that your project folder is called hermes-agent.`

**Session 2 command (new session — no shared context):**

```bash
hermes chat -q "What is my project folder called?" -Q
```

**Session 2 result:**

```
Based on your user profile, your project folder is called hermes-agent.
```

**Result summary:** The agent recalled `hermes-agent` from Honcho memory without being told again in session 2.

## Reviewer Conclusion

Hermes v0.11.0 is installed and configured with direct Anthropic as the LLM provider and Honcho as the memory backend. All four required capabilities — chat, code execution, web search, and cross-session memory — pass their verification tests.
