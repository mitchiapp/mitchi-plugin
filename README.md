<img src="assets/mitchi.png" width="64" height="64" alt="Mitchi">

# Mitchi for AI assistants

Connect your [Mitchi workspace](https://web.mitchi.app) to an assistant to draft social posts, schedule a reviewed caption and check delivery for each channel.

This package contains one [remote MCP connection](mcp.json) and one [posting skill](skills/mitchi-post/SKILL.md). It contains no local commands, install scripts or credentials. The [Grok plugin manifest](.cursor-plugin/plugin.json), [Agent Plugins package](https://agent-plugins.org/) and [Claude-compatible manifest](.claude-plugin/plugin.json) describe the same connection and skill. Choose one installation method.

## Choose a client

- [Claude Code](clients.md#claude-code) · [OpenClaw](clients.md#openclaw) · [Hermes Agent](clients.md#hermes-agent) · [Rakazo](clients.md#rakazo)
- [Other MCP clients](https://github.com/mitchiapp/mitchi-mcp) can use the hosted server directly.

## Grok Bot

1. Open [Mitchi in the Grok Bot Directory](https://grok-bot.directory/apps/mitchi) and select **Add to Grok Bot**. Review the server address `https://mcp.mitchi.app` and the `mitchi-post` skill.
2. Sign in through the Mitchi consent page and choose your workspace. Start with **Read workspace**. An eligible Grok Bot account is required to use Grok Bot.
3. Open a new conversation with the connection enabled. Ask “Which Mitchi workspace is connected? List its channels.” Check the account names before proceeding.

For a manual connection in Grok Bot desktop, open **Connect apps → Add a custom connector**. Choose **Remote HTTPS**, name the server **Mitchi** and enter `https://mcp.mitchi.app`. Select **Add plugin**. You can add the [posting skill](skills/mitchi-post/SKILL.md) separately. Avoid adding a second server if the installed plugin already provides one.

## Permissions

| Goal | Mitchi permissions |
| --- | --- |
| View connected accounts or check delivery | Read workspace |
| Save or validate a private draft | Read workspace and Manage drafts |
| Schedule or publish an approved post | Read workspace, Manage drafts and Publish posts |

For example, ask “Save a private draft for our company page announcing the new opening hours. Show me its ID and leave it unpublished.” For scheduling, specify an exact destination, date and time zone. Review the outgoing content and confirm it before submission. Scheduling queues a real post. Channel capabilities and workspace limits apply.

## Data and access

The assistant sends tool inputs to Mitchi's hosted service and receives results within the permissions you grant. These can include channel details, post content, media references and delivery status. Keep secrets out of prompts. Remove the plugin in the client and revoke its grant under [Account → API & MCP](https://web.mitchi.app/account/connections) to disconnect.

[Mitchi integrations](https://mitchi.app/integrations) · [Privacy](https://mitchi.app/privacy) · [Grok Bot connector help](https://docs.grok.com/grok-bot/computer-and-apps)
