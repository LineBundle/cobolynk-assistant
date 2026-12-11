# Cobolynk for AI assistants

Ask about your [Cobolynk](https://cobolynk.com) shop from Claude, ChatGPT, VS Code, Cursor or any assistant that speaks MCP: today's orders, what is running low, where your deliveries are and what was paid to you.

Your assistant reads your shop. Where changes are turned on for it, every change — accepting an order, a new price, new stock — comes to you as a card, and nothing changes until you press **Confirm** on it. Nothing that moves money (refunds, payouts, payment links) can be done from an assistant.

## Connect

The server is at:

```
https://mcp.cobolynk.com/mcp
```

Add it as a connector in your assistant, sign in with your Cobolynk account, and pick the shop it may act on.

### Claude Code

```
/plugin marketplace add LineBundle/cobolynk-assistant
/plugin install cobolynk@cobolynk
```

### VS Code, Copilot CLI, Codex, Cursor

This repository is an [Agent Plugin](https://agent-plugins.org): `plugin.json`, `mcp.json` and `skills/` at its root. Install it from the repository URL in your client's plugin manager.

## What is here

- `skills/` — how to work through the day's orders, restock, reprice, follow deliveries and look after automations, in the [Agent Skills](https://agentskills.io) format. The server serves the same skills itself, over MCP.
- `plugin.json`, `mcp.json` — the Agent Plugins manifest.
- `.claude-plugin/` — the Claude plugin and its marketplace.
- `server.json` — the entry in the [MCP Registry](https://registry.modelcontextprotocol.io), as `com.cobolynk/shop`.

There is no code here and nothing secret. Help: [cobolynk.com/help](https://cobolynk.com/help/).
