# Spreo MCP Server

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-spreo-app-mcp-a465f017/badge.svg)](https://www.tensorblock.co/mcp/servers/github-spreo-app-mcp-a465f017)

Connect AI tools to [Spreo](https://spreo.io), the collaborative whiteboard and meeting platform for agile teams. Once connected, your AI tool can find your workspaces and boards, read what's on them, and create or edit boards for you.

This is a hosted server, so there's nothing to install or run. In Claude and ChatGPT, you add Spreo from the app's own directory. Other clients connect to the server URL:

```
https://mcp.spreo.io/mcp
```

## Setup

The server uses OAuth, so you sign in with Spreo and choose which account to connect. If you don't have a Spreo account yet, you can create one when you sign in. You don't need an API key.

### Claude

1. Open the [Spreo listing in Claude's directory](https://claude.ai/directory/spreo), or go to Plugins in Claude and search for Spreo.
2. Choose **Add**.
3. When asked, sign in to Spreo and choose **Authorize**.

To use it, select **+** in a chat, then **Connectors**, and check Spreo is on. On Claude Team and Enterprise, an Owner may need to enable Spreo for your organisation first.

### ChatGPT

1. Open the [Spreo plugin](https://chatgpt.com/plugins/plugin_asdk_app_6b0efc175b8c8191bc0a72abf65a1da0), or go to Plugins in ChatGPT and search for Spreo.
2. Choose **Install plugin**.
3. When asked, choose **Connect**, sign in to Spreo and choose **Authorize**.

To use it, type `@` in a chat and choose Spreo. On ChatGPT Business, Enterprise and Edu, your workspace admin may need to make Spreo available first.

### Claude Code

```bash
claude mcp add --transport http spreo https://mcp.spreo.io/mcp
```

Then run `/mcp` inside Claude Code to sign in.

### Codex

```bash
codex mcp add spreo --url https://mcp.spreo.io/mcp
codex mcp login spreo
```

Sign in to Spreo when prompted and choose **Authorize**. The Codex CLI, IDE extension and ChatGPT desktop app share this setup, so you only do it once.

### Kiro

[![Add to Kiro](https://kiro.dev/images/add-to-kiro.svg)](https://kiro.dev/launch/mcp/add?name=spreo&config=%7B%22url%22%3A%22https%3A%2F%2Fmcp.spreo.io%2Fmcp%22%7D)

Select **Add to Kiro**, then sign in to Spreo when prompted and choose **Authorize**.

### Other MCP clients

Add `https://mcp.spreo.io/mcp` as a remote MCP server using the Streamable HTTP transport, and sign in when prompted.

See the [setup guide](https://docs.spreo.io/boards/mcp) for more detail.

## Tools

| Tool | What it does | Access |
| --- | --- | --- |
| `list_workspaces` | Lists your workspaces and folders | Read |
| `list_boards` | Finds boards by search, filter and sort | Read |
| `read_boards` | Reads the content of up to 5 boards | Read |
| `search_people` | Finds people by name or email | Read |
| `edit_board_help` | Returns the guide to editing boards | Read |
| `create_board` | Creates a new blank board | Write |
| `clone_board` | Creates a copy of an existing board | Write |
| `edit_board` | Adds, changes or removes content on a board | Write |

## Permissions

The connection acts as you, in the account you choose when you connect. Your AI tool can only see and change what you can in Spreo.

Account admins can turn off MCP access for their members. You can read more in [permissions and security](https://docs.spreo.io/boards/mcp/mcp-permissions-and-security).

## Support

- **Bugs and feature requests:** [open an issue](https://github.com/spreo-app/mcp/issues)
- **Help:** [Spreo support](https://spreo.io/support)
- **Docs:** [docs.spreo.io/boards/mcp](https://docs.spreo.io/boards/mcp)

## Legal

- [Privacy policy](https://spreo.io/privacy)
- [Terms of service](https://spreo.io/terms)
