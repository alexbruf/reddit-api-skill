# reddit-api-skill

A Claude Code skill for the [reddit-api](https://reddit.viewengine.ai) service — listings, threads, comments, search for Reddit behind one Bearer token.

The skill bundles a Node-runnable CLI in `scripts/reddit-cli.mjs`. Once installed, Claude Code automatically uses it whenever you ask about Reddit.

## Install

```bash
npx skills add alexbruf/reddit-api-skill -a claude-code
```

That drops `SKILL.md` + `scripts/reddit-cli.mjs` into `~/.claude/skills/reddit-api/`.

Other agent targets (Cursor, OpenCode, etc.) work too — pass `-a <agent>` or leave it off to auto-detect installed agents.

## First-time setup

After install, Claude will ask you to authenticate. You've got two options:

### Option 1 — Clerk OAuth (recommended)

```bash
node ~/.claude/skills/reddit-api/scripts/reddit-cli.mjs login
```

Opens a browser, PKCE flow, stores tokens locally. Auto-refreshes.

### Option 2 — Paste an API key

Sign up at [reddit.viewengine.ai](https://reddit.viewengine.ai), create an API key, then:

```bash
node ~/.claude/skills/reddit-api/scripts/reddit-cli.mjs config set-token ak_...
```

## What Claude can do with it

Ask naturally:

- *"What's r/LocalLLaMA saying about Qwen 3 this week?"*
- *"Find mentions of my product on Reddit in the last 30 days."*
- *"Summarize the top 20 comments on this post: https://reddit.com/r/python/comments/1sq73fk"*
- *"Compare r/bikecommuting and r/bicycling sentiment on e-bikes."*

Claude picks the right operation (hot/top/search/post/about_sub/etc.), runs it via the CLI, and summarizes or analyzes the raw data.

## Pricing

- 100 free credits to get started
- $10 per 1,000 credits after that
- 1 credit per successful call, failures are free
- Credits never expire

See [reddit.viewengine.ai/pricing](https://reddit.viewengine.ai/pricing).

## Source of the bundled CLI

The Node CLI is built from [alexbruf/reddit-api's](https://github.com/alexbruf/reddit-api) `cli/` folder via `bun build cli/cli.ts --target=node --outfile=scripts/reddit-cli.mjs`. Each release of this repo ships a fresh bundle synced with the service's REST API.

## License

MIT
