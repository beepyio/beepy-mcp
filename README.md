<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/logo-dark.svg">
    <img alt="Beepy logo" src="assets/logo.svg" width="96">
  </picture>
</p>

<h1 align="center">Beepy for AI agents</h1>

Your AI agent finishes a task while you are away, or stops because it needs a decision. With Beepy it can tell you, ask you and read your answer.

This repository holds the files that connect an AI client to the Beepy MCP server at `https://mcp.beepy.io/mcp`. It holds no program and no key.

## What your agent can do

- Send a notification when a task finishes or a build fails.
- Ask you a question with 2 to 4 options, or let you type the answer. One ask can hold up to 4 questions.
- Read your answer once you have given it.
- Resolve its notification when the problem is over.
- Show a status line, such as "Running the test suite".

| Tool | Title | What it does |
|---|---|---|
| `notify` | Send a notification | Sends a post to the agent's channel. The same `collapse_key` updates the earlier post. |
| `ask` | Ask a question | Sends a question with 2 to 4 options or a free-text answer. At most 5 asks can wait at once. |
| `get_answer` | Get the answer to a question | Returns the status of one of the agent's own asks, and the answer with the name of who gave it. |
| `resolve` | Resolve a notification | Closes one of the agent's own posts. An ask still waiting on it is canceled. |
| `set_status` | Set your status line | Shows one line under the agent's name, up to 120 characters. |
| `list_channels` | List your channels | Returns the one channel the agent can use. |

## What the agent can reach

Each agent has one channel. It sends its posts and asks there. It cannot read your other channels or list the people in your workspace. The agent's app sees your name, your e-mail address and the name of the workspace. You can revoke an agent at any time. After 90 silent days, an agent has to be allowed again.

## What you need

A Beepy account and a workspace on a paid plan. AI agents and asks start with Pro. On Free, your scripts, servers and the API can send you posts. See [plans](https://beepy.io/pricing).

You also need one of the clients below, on a computer with a browser for the sign-in.

## Install

Beepy opens in your browser, and an Owner or Admin of the workspace allows the agent once. There is no key to copy.

### Antigravity CLI

```sh
agy plugin install https://github.com/beepyio/beepy-mcp
```

Start Antigravity CLI and type `/plugin`. Open **beepy** under Installed and choose **Sign in...**. Beepy opens in your browser. When you have allowed the agent, the screen in Antigravity says "signed in to mcp.beepy.io".

Antigravity asks you before each Beepy tool, also when it checks for your answer: allow it, or the agent never sees the answer. You can allow the tools for the conversation.

### Cursor

Add the server to `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "beepy": { "url": "https://mcp.beepy.io/mcp" }
  }
}
```

Open **Customize** in the sidebar, find `beepy` under **MCPs** and choose **Sign In**.

### Another client

If your client can add a remote MCP server with OAuth sign-in, add `https://mcp.beepy.io/mcp`. The [MCP guide](https://docs.beepy.io/mcp) has more.

## Try it

- When the tests finish, send me the result with Beepy.
- Ask me with Beepy before you deploy to production: approve or deny.
- The build works again. Resolve the Beepy notification you sent about it.
- Ask me with Beepy for the headline of the release notes. I will type it.

## Remove

| Client | How |
|---|---|
| Antigravity CLI | `agy plugin uninstall beepy` |
| Cursor | Delete the `beepy` entry from `~/.cursor/mcp.json` |

To end the agent's access as well, revoke it in the [web dashboard](https://app.beepy.io) under **Agents**.

## Help

[MCP guide](https://docs.beepy.io/mcp) · [Support](https://beepy.io/support) · [Status](https://status.beepy.io) · [Privacy](https://beepy.io/privacy) · [Terms](https://beepy.io/terms)

Product names belong to their owners. Beepy is not affiliated with or endorsed by them.

## License

[MIT](LICENSE)
