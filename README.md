# Snaplog · Searchable Screenshots for Mac

Press **⌥⇧⌘4** and drag over your electric bill. Later,
press **⌥⌘4** and type `november electric`. Snaplog finds the screenshot
and highlights both words.

[Download Snaplog](https://kostas.net/snaplog/download) · [Watch the demo](https://kostas.net/snaplog/#how) · [Features](https://kostas.net/snaplog/features/)

<a href="https://kostas.net/snaplog/#how"><img src="search.png" width="720" alt="Snaplog finds an electric bill and highlights November and Electric in the screenshot."></a>

Snaplog recognizes text right on your Mac. Each screenshot comes with a
PNG and an HTML page in a folder you choose. Spotlight can search the page.
You can open it in any browser, even if you stop using Snaplog.

[Coming from Screenotate?](https://kostas.net/snaplog/from-screenotate/)
Choose your Screenotate folder and Snaplog searches your old screenshots
alongside new ones. There’s nothing to import.

## Install

Open the download and drag Snaplog to Applications, or install it with Homebrew.

```sh
brew install --cask kchristidis/tap/snaplog
```

Open Snaplog from Applications, allow Screen Recording and choose a save
folder. Snaplog lives in the menu bar.

Snaplog runs on macOS 14 or later. Try it free for 14 days or 10 screenshots,
whichever comes first. Then it’s **US$14 once for two Macs**. You can still
search your screenshots after the trial ends.

## Search from Terminal

Homebrew includes the `snaplog` command. If you downloaded the app, choose
**Install** in **Settings → Agents**. This also turns on **Let agents take
screenshots**. You can turn it off and still search. Keep Snaplog running.

```sh
snaplog search november electric
snaplog search --limit 5 --json
```

## Connect an agent

Snaplog includes a local MCP server. Run the command for your client.

**Codex**

```sh
codex mcp add snaplog -- /Applications/Snaplog.app/Contents/MacOS/Snaplog --mcp
```

**Claude Code**

```sh
claude mcp add --scope user snaplog -- /Applications/Snaplog.app/Contents/MacOS/Snaplog --mcp
```

Try asking, “Find my November electric bill in Snaplog. How much do I owe?”

Agents can search, read, copy and move saved screenshots to the Trash.
To let them take new ones, turn on **Let agents take screenshots** in
**Settings → Agents**. This also lets you capture a region from Terminal.
The four numbers are the left edge, top edge, width and height in screen points.

```sh
snaplog capture --region 60,80,600,160 --json
```

[Agent setup and tools](https://kostas.net/snaplog/agents/) · [Claude plugin](plugin/README.md)

## Releases and support

This repository hosts the [downloads](https://github.com/kchristidis/snaplog-releases/releases)
and signed update feed.

[What’s new](https://kostas.net/snaplog/changelog/) · [Privacy](PRIVACY.md) · [Support](SUPPORT.md)
