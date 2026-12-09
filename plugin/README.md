# Snaplog for Claude

Connects Claude to [Snaplog](https://kostas.net/snaplog/), a Mac menu bar app
that saves searchable screenshots. Claude can capture a screen region, search
your screenshots, read their text, copy one to the clipboard, move one to the
Trash, and check or activate your Snaplog license.

This plugin only sets up Snaplog's local MCP server. Install the app first:
download it from https://kostas.net/snaplog/download, drag it to
Applications, and open it. Capturing also needs Settings → Agents → Let agents
take screenshots.

Install it in Claude Code:

```sh
claude plugin marketplace add kchristidis/snaplog-releases
claude plugin install snaplog@snaplog
```

Works in Claude Code and in Cowork on your Mac. Tool details:
https://kostas.net/snaplog/agents/
