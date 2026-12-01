# lazyverilog-lsp

[LazyVerilog](https://lazyverilog.github.io) language server for Claude Code: go to definition,
find references, hover, document and workspace symbols, and diagnostics after each edit for
SystemVerilog and Verilog.

## Supported extensions

`.sv`, `.svh` (SystemVerilog), `.v`, `.vh` (Verilog)

## Requirements

Node.js 20 or newer (`npx` on `PATH`). Nothing else: the plugin starts the server with
`npx -y lazyverilog-lsp`, which downloads the latest
[LazyVerilog release](https://github.com/lazyverilog/LazyVerilog/releases/latest) for your platform on
first use, checks its SHA-256 against the digest GitHub records, and caches it. Each start checks for
a newer release; offline, the newest cached server runs. See
[lazyverilog-npm](https://github.com/lazyverilog/lazyverilog-npm) for details.

Platforms: Linux x64/arm64, macOS x64/arm64, Windows x64.

## Install the plugin

```
/plugin marketplace add lazyverilog/claude-plugins
/plugin install lazyverilog-lsp@lazyverilog
```

On Claude Code 2.1.275 or later, one step: `/plugin install lazyverilog-lsp --marketplace lazyverilog/claude-plugins`.

## Project setup

Put a `lazyverilog.toml` at the project root to list sources, defines and include directories.
Without one the server indexes the workspace folder. See
[Configuration](https://lazyverilog.github.io/configuration).

## Troubleshooting

- `Executable not found in $PATH: "npx"` in the `/plugin` Errors tab: install Node.js 20 or newer and
  start Claude Code from a shell where `npx --version` works.
- The first start downloads the server (about 10 MB), so it can take a few seconds.
- No access to github.com: the download fails and the server does not start. Run
  `npx -y lazyverilog-lsp --version` in a terminal to see the error.
