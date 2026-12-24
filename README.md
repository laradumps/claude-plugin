# LaraDumps for Claude Code

Lets Claude read what [LaraDumps](https://laradumps.dev) recorded from your Laravel app: dumps, logs, queries, exceptions and slow requests. Claude debugs from what really ran instead of guessing from the code.

The plugin has two parts:

- **The LaraDumps MCP server**, which runs inside the desktop app. Claude uses it to read dumps, logs, profiler entries and the requests recorded by LaraDumps Lens. It can also clear dumps and logs, and turn the log and profiler watchers on or off.
- **The `debug-using-lens` skill**, which teaches Claude to find and fix N+1 queries, slow pages and regressions with the `php artisan lens:*` commands.

## Requirements

- The LaraDumps desktop app, `5.0.0-beta.24` or later, open on the same machine. Its MCP server is on by default.
- `laradumps/laradumps` 6.x in your Laravel project, with `APP_DEBUG=true` for Lens. See [Installation](https://v5.laradumps.dev/get-started/installation).

## Install

```bash
claude plugin marketplace add laradumps/claude-plugin
claude plugin install laradumps@laradumps
```

Open LaraDumps, start a new Claude Code session and ask, for example, "What did my app dump last?" or "Is there an N+1 on the orders page?".

## Change the port

The plugin connects to `http://127.0.0.1:3002/mcp`, so with the default port there is nothing to set. If you chose another port in **Settings → MCP Server**, run this in Claude Code and change the port in the URL:

```text
/plugin configure laradumps@laradumps
```

You can also set it when you install:

```bash
claude plugin install laradumps@laradumps --config mcp_url=http://127.0.0.1:3010/mcp
```

## Troubleshooting

- **The server shows as failed**: LaraDumps was closed when the session started. Open it, then run `/mcp` and reconnect `laradumps`, or start a new session. The skill works without the app.
- **You already ran `claude mcp add laradumps`**: nothing breaks. When both use the same address, Claude Code connects once, with the server you added. To keep only the plugin, run `claude mcp remove laradumps`.
- **You use another port and still have the old server**: Claude Code sees two servers. Remove the one you added by hand.

## Privacy

The server listens on `127.0.0.1` only. What its tools return becomes part of your conversation with Claude, so it leaves your machine like any other text you send to Claude. Values under keys such as `password`, `token`, `secret`, `cookie` and `authorization` are hidden first; other values are not. See the [LaraDumps privacy policy](https://v5.laradumps.dev/privacy).

## License

MIT
