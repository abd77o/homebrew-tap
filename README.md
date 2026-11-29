# Homebrew Tap for DevAnvil

Official Homebrew tap for **[DevAnvil](https://github.com/abd77o/devanvil)** — the sovereign zero-dependency offline developer platform (18 Studios, 16 AI Agent MCP Tools, CLI).

## Install

```bash
brew install abd77o/tap/devanvil
```

Or tap first, then install:

```bash
brew tap abd77o/tap
brew install devanvil
```

## Quick Start

```bash
devanvil --version
devanvil serve          # Launch local 18-studio web UI at http://127.0.0.1:4321
devanvil mcp            # Start 16-tool offline MCP server for Claude Code / Cursor
devanvil scan .         # Offline secret scanner (SARIF 2.1.0)
```

## Upgrade

```bash
brew update && brew upgrade devanvil
```

## License

MIT — see [abd77o/devanvil](https://github.com/abd77o/devanvil/blob/main/LICENSE).
