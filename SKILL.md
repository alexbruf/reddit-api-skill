---
name: reddit-api
description: Query Reddit (listings, threads, search, subreddit/user metadata, subreddit discovery) via the reddit-api service. Use when the user asks for Reddit posts, comments, search results, or wants to pull data from a subreddit or thread.
allowed-tools: Bash(node *)
---

# reddit-api

A bundled Node CLI that calls the [reddit-api](https://reddit.viewengine.ai) service. Runs on plain Node ≥18 — no install required. The bundle is at `${CLAUDE_SKILL_DIR}/scripts/reddit-cli.mjs`.

## Check auth first

If the user asks for Reddit data and credentials aren't configured yet, show them what's set and ask them to log in:

```!
node "${CLAUDE_SKILL_DIR}/scripts/reddit-cli.mjs" config show
```

If neither `oauth` nor `token` is present, ask the user to run **one** of:

- `node "${CLAUDE_SKILL_DIR}/scripts/reddit-cli.mjs" login` — OAuth (opens browser, PKCE)
- `node "${CLAUDE_SKILL_DIR}/scripts/reddit-cli.mjs" config set-token ak_...` — paste an API key

Default API host is `https://reddit.viewengine.ai`. Override with `config set-host` if needed (e.g. to hit staging).

## Commands

All commands accept `--json` or `--ndjson` for machine-readable output; the default is a human table. Each successful call costs 1 credit; failures are free.

- `hot <sub>` / `new <sub>` / `rising <sub>` — listing; flags `-l <limit>` `-p <pages>` `--after <cursor>`
- `top <sub>` / `controversial <sub>` — same, plus `-t hour|day|week|month|year|all`
- `frontpage [sort]` — logged-out frontpage (default `hot`; also `new|rising|top|controversial`)
- `post <id>` — post + comments; `-s confidence|top|new|…`, `--expand-more` resolves `more` stubs (auto-polls the async job)
- `search <query>` — `--sub`, `-s relevance|new|hot|top|comments`, `--type link|sr|user`, `-t`
- `about sub <name>` / `about user <name>`
- `user submitted <name>` / `user comments <name>` — `-s new|hot|top|controversial`
- `subs popular` / `subs new` / `subs default` / `subs premium` / `subs search <q>`
- `bulk -f <file>` — batch up to 25 ops in one call (JSON array; stdin also accepted). Auto-polls async jobs.
- `job <id>` — poll a bulk/expand-more job manually by id
- `me` — credit balance

Run any command with `--help` for its flags.

## How to use

Prefer `--json` when you need to parse output, the default table for quick summaries. Example:

```!
# hot listing from r/python, 10 posts, JSON
node "${CLAUDE_SKILL_DIR}/scripts/reddit-cli.mjs" hot python -l 10 --json
```

Use `post <id> --expand-more` only if the user wants the full comment tree — the CLI auto-polls the async job until complete.

## Remote MCP

The same service exposes a remote MCP server at `https://reddit.viewengine.ai/mcp` (Streamable HTTP) using the same Bearer token. Claude Desktop users can add it as a custom connector directly; other MCP clients (Cursor, Cline, mcp-cli) connect natively or via `mcp-remote`.

Service docs: https://reddit.viewengine.ai/docs/
