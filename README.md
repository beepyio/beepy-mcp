<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/beepy-mcp-banner-dark.svg">
    <img alt="beepy. with the label mcp, then the server address https://mcp.beepy.io/mcp" src="assets/beepy-mcp-banner-light.svg" width="560">
  </picture>
</p>

<p align="center">
  <strong>Your AI agent tells you when work is done, asks you before a risky step and reads your answer.</strong>
</p>

<p align="center">
  <a href="https://registry.modelcontextprotocol.io/?q=io.beepy%2Fbeepy"><img alt="MCP Registry: io.beepy/beepy" src="https://img.shields.io/badge/MCP_Registry-io.beepy%2Fbeepy-264D83?style=flat-square&labelColor=13253D"></a>
  <a href="https://glama.ai/mcp/connectors/io.beepy/beepy"><img alt="Listed on Glama" src="https://img.shields.io/badge/Glama-listed-264D83?style=flat-square&labelColor=13253D"></a>
  <a href="https://mcpservers.org/servers/docs-beepy-io-mcp"><img alt="Listed on mcpservers.org" src="https://img.shields.io/badge/mcpservers.org-listed-264D83?style=flat-square&labelColor=13253D"></a>
  <a href="https://docs.beepy.io/mcp"><img alt="Docs: docs.beepy.io/mcp" src="https://img.shields.io/badge/docs-docs.beepy.io%2Fmcp-264D83?style=flat-square&labelColor=13253D"></a>
  <a href="LICENSE"><img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-545B65?style=flat-square&labelColor=13253D"></a>
</p>

<p align="center">
  <a href="#quick-start">Quick start</a> ·
  <a href="#tools">Tools</a> ·
  <a href="#what-the-agent-sees-and-cannot-do">What the agent sees</a> ·
  <a href="#security">Security</a> ·
  <a href="#remove">Remove</a> ·
  <a href="#help">Help</a>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/ask-dark.webp">
    <img alt="Drawing: your agent needs a decision and asks &quot;Which database should the tests use?&quot; on your phone. When you choose, it goes on with your answer. When the question expires, it stops and tells you." src="assets/ask-light.webp" width="358">
  </picture>
</p>

Beepy is a remote MCP server at `https://mcp.beepy.io/mcp`. Your agent sends posts and asks to its own Beepy channel, and you answer in the Beepy mobile app or the [web dashboard](https://app.beepy.io).

This repository holds the settings that connect an AI client to that server. It holds no program and no key.

## Quick start

### 1. Get a workspace on a paid plan

[Create a Beepy account](https://app.beepy.io/sign-up). AI agents and asks start with the Pro plan: see [plans](https://beepy.io/pricing). On Free, your scripts, servers and the API can send you posts.

### 2. Add Beepy to your client

We have tested Antigravity CLI and Cursor from sign-in to answer.

#### Antigravity CLI

```sh
agy plugin install https://github.com/beepyio/beepy-mcp
```

Start Antigravity CLI and type `/plugin`. Open **beepy** under Installed and choose **Sign in...** there.

#### Cursor

Add the server to `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "beepy": { "url": "https://mcp.beepy.io/mcp" }
  }
}
```

Open **Customize** in the sidebar, find `beepy` under **MCPs** and choose **Sign In**.

#### Another client

If your client can add a remote MCP server with OAuth sign-in, add this address:

```text
https://mcp.beepy.io/mcp
```

The [MCP guide](https://docs.beepy.io/mcp) has more, also for clients that can only start a local server.

### 3. Allow it in your browser

Beepy opens in your browser. An Owner or Admin of the workspace does this once:

1. Check that you started the sign-in yourself just now.
2. Choose the workspace and keep **New agent channel** selected.
3. Choose **Allow**.

### 4. Try it

Type this to your agent:

```text
Ask me with Beepy before you deploy to production: approve or deny.
This is a test, deploy nothing.
```

Open the Beepy mobile app or the [web dashboard](https://app.beepy.io) and choose **Answer** on the ask. The agent then tells you what you chose.

Antigravity asks you before each Beepy tool, also when the agent checks for your answer. Allow it, or the agent never sees the answer. You can allow a tool for the whole conversation.

More to try:

- When the tests finish, send me the result with Beepy.
- Ask me with Beepy for the headline of the release notes. I will type it.
- The build works again. Resolve the Beepy notification you sent about it.

### 5. Tell it when to ask

Put a rule where your client reads its instructions in every session:

```text
When you need a decision from me, ask it with the Beepy tool "ask".
Give 2 to 4 short options and say which one you recommend.
Then call "get_answer" after the number of seconds it returns, until I have answered.
If the question expires, stop and tell me. Do not guess.
```

A question stays open for one hour unless the agent sets another time.

## Tools

| Tool | What it does |
|---|---|
| `notify` | Sends a post to the agent's channel. The same `collapse_key` updates the earlier post. |
| `ask` | Sends 1 to 4 questions, each with 2 to 4 options or a free-text answer. At most 5 asks can wait at once. |
| `get_answer` | Returns the status of one of the agent's own asks, and the answer with the name of who gave it. |
| `resolve` | Closes one of the agent's own posts. An ask still waiting on it is canceled. |
| `set_status` | Shows one line under the agent's name, such as "Running the test suite". Up to 120 characters; nobody is notified. |
| `list_channels` | Returns the one channel the agent can use. |

The [MCP guide](https://docs.beepy.io/mcp#tools-prompts-and-resources) says more about each tool.

## What the agent sees and cannot do

**It sees**

- its own posts and the answers to its asks, with the name of who answered. If you choose so, it sees every post in its channel.
- the name of the workspace, its plan, and how many posts and asks are left this month.
- your name and e-mail address: the agent's app receives them when you allow it.

**It cannot**

- read or write in any other channel.
- list the people in your workspace.
- go on after you revoke it. After 90 days without use, it has to be allowed again.

**The agent decides when to ask** and what it does with the answer. If a step must not run without your yes, put the check in the script itself, for example with [`beepy ask --confirm`](https://docs.beepy.io/cli/ask).

## Security

- You sign in with OAuth in your browser. There is no API key to copy into a settings file.
- Beepy stores access tokens only as hashes. The [Privacy Policy](https://beepy.io/privacy) says what is kept, where and for how long.
- Found a security problem? Write to [security@beepy.io](mailto:security@beepy.io), not in a public issue.

## Remove

1. Revoke the agent in the [web dashboard](https://app.beepy.io) under **Agents**. This ends its access.
2. Take Beepy out of your client:

| Client | How |
|---|---|
| Antigravity CLI | `agy plugin uninstall beepy` |
| Cursor | Delete the `beepy` entry from `~/.cursor/mcp.json` |

## Help

[MCP guide](https://docs.beepy.io/mcp) · [Support](https://beepy.io/support) · [Status](https://status.beepy.io) · [Beepy CLI](https://github.com/beepyio/beepy-cli) · [Terms](https://beepy.io/terms)

Model Context Protocol® and MCP™ are trademarks of LF Projects, LLC. Product names belong to their owners. Beepy is not affiliated with or endorsed by them.

## License

[MIT](LICENSE)
