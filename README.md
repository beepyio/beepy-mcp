<p align="center">
  <img alt="Beepy logo" src="assets/logo.svg" width="72">
</p>

<h1 align="center">Beepy for Gemini CLI</h1>

<p align="center">
  Get a notification on your phone when your agent is done, and answer its questions from there.
</p>

This extension connects [Gemini CLI](https://github.com/google-gemini/gemini-cli) to the Beepy MCP server at `https://mcp.beepy.io/mcp`. It holds no program and no key.

## What you need

- A Beepy account on a paid plan. AI agents are not part of the Free plan. See [pricing](https://beepy.io/pricing).
- The Beepy mobile app, signed in to the same account.
- Gemini CLI on a computer with a browser, for the sign-in.

## Install

```sh
gemini extensions install https://github.com/beepyio/beepy-gemini
```

Start Gemini CLI and connect your account:

```
/mcp auth beepy
```

Your browser opens Beepy. Choose the workspace and the channel your agent can use, then allow it. An Owner or Admin of the workspace has to do this once.

## Try it

```
Send me a test post with Beepy.
```

```
Run the tests. Tell me on Beepy when they finish, and ask me there before you deploy.
```

## What the agent can do

| Tool | What it does |
|---|---|
| `notify` | Sends a post to its channel |
| `ask` | Asks you a question with 2 to 4 options, or for a short text |
| `get_answer` | Reads your answer |
| `resolve` | Marks its own post as resolved |
| `set_status` | Shows one status line in your Agents list |
| `list_channels` | Returns the one channel it can use |

The agent cannot send to another channel or see the members of your workspace.

## Remove

```sh
gemini extensions uninstall beepy
```

To end the agent's access as well, disconnect it in Beepy.

## Help

[MCP guide](https://docs.beepy.io/mcp) · [Support](https://beepy.io/support) · [Status](https://status.beepy.io)

Gemini is a trademark of Google LLC. Beepy is not affiliated with or endorsed by Google.

## License

[MIT](LICENSE)
