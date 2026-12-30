# SirYehuda

I build small, fast, local-first Mac tools and AI agents — in Rust, Swift and TypeScript.

## What I'm building

### [Atomic](https://github.com/SirYehuda/atomic) — 75 Mac tools in one window
A native macOS utility panel: macro recorder, AI assistant, screenshot and text/dev tools.
3 MB, no account, no telemetry, no subscription. Intel and Apple Silicon builds.

```sh
brew tap SirYehuda/atomic && brew trust siryehuda/atomic && brew install --cask atomic
```

### [pine](https://github.com/SirYehuda/pine) — a coding agent in your terminal
Full-screen TUI, 66 providers, sessions, MCP tools and approval prompts. Built in Rust,
with matching JavaScript and Python builds. Bring your own OpenAI-compatible key.

```sh
cargo install --path .        # or: cd js && npm link
```

### [web-dev-mcp](https://github.com/SirYehuda/web-dev-mcp) — MCP server for HTML, CSS & JS
Format, minify and validate markup, find and fix bugs, generate icons, logos and playable HTML5 games — one MCP server for your agent.

### [pine-mcp](https://github.com/SirYehuda/pine-mcp) — MCP server for coding tools
Gives any MCP client pine's file, search and shell tools, plus `pine_ask` to hand a task to the local pine agent.

```sh
claude mcp add pine -- npx -y pine-mcp
```

### [BUA Dive](https://github.com/SirYehuda/BUA-Dive-MAC-INTEL) — computer-use agent
An ultra-fast computer-use agent in Rust. Speak while it works, change your mind mid-task. Uses your existing subscriptions.

## Get in touch

- Email: **yehuda770@proton.me**
- Issues and feature requests: open an issue on any repo above
