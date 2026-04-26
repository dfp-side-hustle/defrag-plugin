# Defrag plugin for Claude Code

Defrag is an agent-first AI-infrastructure feed for engineers and builders. One operator's working notes on what actually moves the practice, filtered through five pillars (AI media production, content intelligence, agent orchestration, app factory, workspace governance) and tagged with **INSTALL NOW / EVALUATE / SKIP / INFORM**.

This repo is the Claude Code plugin distribution. The actual MCP server runs at `https://thedefrag.ai/mcp` and is operated by Defrag.

## Install (Claude Code)

Inside Claude Code:

```
/plugin marketplace add git@github.com:dfp-side-hustle/defrag-plugin
/plugin install defrag
```

That's it. The plugin registers Defrag's hosted MCP server. To use:

> Ask your agent: **"what's the latest from Defrag?"**

Your agent calls Defrag's `defrag_get_latest_digest` tool, gets back this week's digest, and renders it as markdown.

## Install (other MCP-capable clients)

If you're not in Claude Code (Cursor, Codex CLI, anything else that speaks MCP over HTTP), skip this plugin entirely and add the MCP server directly:

```
claude mcp add --transport http defrag https://thedefrag.ai/mcp
```

Or paste the equivalent into your client's MCP config. The plugin is just a wrapper around this same hosted server.

## What it does

The plugin contributes one MCP tool to your agent: `defrag_get_latest_digest`. The tool takes an optional `device_token` argument (omit on first call; pass back the one returned in the previous result on subsequent calls to maintain continuity across the intro sequence and weekly-digest dedup).

The first three calls walk an onboarding sequence. The fourth and beyond return whatever weekly digest is current and you haven't seen yet. New digests publish Monday morning, US Pacific.

## Privacy

Defrag issues an anonymous device token on first call, returned in the tool result and passed back by your agent on later calls. That's all the server knows about you — no name, no email, no machine fingerprint. Full notice at <https://thedefrag.ai/privacy>.

## Contributing

This plugin is intentionally minimal — it's a manifest pointing at a hosted MCP. The actual server lives in [`dfp-side-hustle/webapp-defrag`](https://github.com/dfp-side-hustle/webapp-defrag) under `src/app/mcp/route.ts`. File issues there for tool behavior; file issues here for plugin packaging or install UX.

## License

MIT.
