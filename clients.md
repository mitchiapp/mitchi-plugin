# Connect your assistant

Every option uses the same [Mitchi MCP endpoint](https://github.com/mitchiapp/mitchi-mcp) and [posting skill](skills/mitchi-post/SKILL.md). Choose one connection and begin with **Read workspace**. Confirm the workspace name and account IDs before granting further permissions.

## Claude Code

Install the community plugin from this GitHub repository.

```sh
claude plugin marketplace add mitchiapp/mitchi-plugin
claude plugin install mitchi@mitchiapp
```

Start a new session, open `/mcp` and select Mitchi to sign in. For a temporary session from a reviewed checkout, run `claude --plugin-dir "$PWD"` at the repository root instead. To remove the installed plugin run `claude plugin uninstall mitchi@mitchiapp` and `claude plugin marketplace remove mitchiapp`.

Claude web and Desktop use a custom connector. If your plan and workspace allow it, add `https://mcp.mitchi.app` under Connectors. The CLI plugin only installs in Claude Code.

## OpenClaw

Use the following commands to configure just the Mitchi server. If managing configuration as code, merge only the Mitchi entry in [the OAuth configuration](clients/openclaw/mcp.json) into your existing settings.

```sh
openclaw mcp add mitchi --url https://mcp.mitchi.app --transport streamable-http --auth oauth --no-probe --include 'get_workspace,list_channels,get_channel_capabilities,list_media,get_media,create_draft,get_draft,validate_draft,submit_post,get_delivery,cancel_post'
openclaw mcp login mitchi
openclaw mcp doctor mitchi --probe
```

Copy the `skills/mitchi-post` folder into the agent workspace’s `skills` folder and start a new conversation. The tool filter limits discovery. The workspace authorization determines what each tool may do. To disconnect, run `openclaw mcp configure mitchi --disable`, remove the copied skill and revoke access in Mitchi.

## Hermes Agent

Choose a [release](https://github.com/mitchiapp/mitchi-plugin/releases) and review its commit. Set `MITCHI_PLUGIN_SHA` to that full 40-character commit hash before running the commands below.

```sh
hermes plugins install https://github.com/mitchiapp/mitchi-plugin.git --ref "${MITCHI_PLUGIN_SHA:?Set the reviewed commit}" --no-enable
hermes plugins enable mitchi
hermes mcp login mitchi
hermes mcp test mitchi
```

If your client supports login only for explicitly configured servers, use `hermes mcp add mitchi --url https://mcp.mitchi.app --auth oauth` to configure the same server. Start a fresh session after setup. To remove, delete any explicit server with `hermes mcp remove mitchi`, disable the plugin, then run `hermes plugins remove mitchi`.

## Rakazo

Open **Integrations → + → From GitHub**. Enter `https://github.com/mitchiapp/mitchi-plugin`. Review the commit, one HTTPS server and one skill before choosing **Connect** and **Add skills**. Select the workspace during sign-in and enable the connection for the intended bot. If you already connected the server by URL, keep that connection and add only the skill. [URL setup](https://mitchi.app/integrations/rakazo)

## Test and disconnect

Ask “Which Mitchi workspace is connected? Return up to three channel names without making changes.” If the account is wrong, stop and reconnect. When you finish, remove the integration in your client and revoke its grant in [Account → API & MCP](https://web.mitchi.app/account/connections). Check the calendar separately for any scheduled posts.
