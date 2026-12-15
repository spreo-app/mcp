---
name: spreo
description: Work with Spreo collaborative whiteboards through the Spreo MCP server. Use when the user wants to find, read, summarise, create, copy or edit Spreo boards, such as retrospectives, sprint planning, estimation, brainstorming or roadmaps.
---

# Spreo

Spreo is a collaborative whiteboard and meeting platform for agile teams. The hosted Spreo MCP server lets an agent find, read, create and edit boards as the signed-in user.

## Connect

Add the remote server, then sign in with a Spreo account when prompted (OAuth, no API key):

```
https://mcp.spreo.io/mcp
```

- Claude: add Spreo from [Claude's directory](https://claude.ai/directory/spreo), or go to Plugins and search for Spreo.
- Claude Code: `claude mcp add --transport http spreo https://mcp.spreo.io/mcp`, then run `/mcp` to sign in.
- Other clients: add the URL as a remote MCP server using Streamable HTTP.

## Tools

| Tool | Use it to |
| --- | --- |
| `list_workspaces` | See the user's workspaces and folders |
| `list_boards` | Find boards by search, filter and sort |
| `read_boards` | Read the content of up to 5 boards at once |
| `search_people` | Find people by name or email |
| `edit_board_help` | Get the guide to editing boards |
| `create_board` | Create a new blank board |
| `clone_board` | Copy an existing board, for example a retro template |
| `edit_board` | Add, change or remove content on a board |

## How to work

1. Start with `list_workspaces` or `list_boards` to find the right board. Don't guess board IDs.
2. Read before you write: call `read_boards` so edits fit what is already there.
3. Call `edit_board_help` once before your first `edit_board` call in a session, and follow its format.
4. To reuse a layout (a retro or planning template), prefer `clone_board` over rebuilding it.
5. Confirm with the user before removing content or making large changes to a shared board.

The connection acts as the user: it can only see and change what they can in Spreo. Account admins can turn MCP access off.

## Examples

- "Summarise the action items from our last retro board."
- "Create a board called Sprint 42 planning and add a sticky note for each open goal."
- "Copy the retrospective template into the Platform team folder."

Docs: https://docs.spreo.io/boards/mcp
