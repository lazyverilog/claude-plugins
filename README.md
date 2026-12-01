# LazyVerilog plugins for Claude Code

A Claude Code plugin marketplace for [LazyVerilog](https://github.com/lazyverilog/LazyVerilog).

| Plugin | What it does |
|--------|--------------|
| [`lazyverilog-lsp`](plugins/lazyverilog-lsp) | Connects Claude Code to the `lazyverilog-lsp` language server for `.sv`, `.svh`, `.v` and `.vh` files |

## Install

1. Put `lazyverilog-lsp` on your `PATH`; see [Install the server](plugins/lazyverilog-lsp/README.md#install-the-server).
2. In Claude Code:

   ```
   /plugin marketplace add lazyverilog/claude-plugins
   /plugin install lazyverilog-lsp@lazyverilog
   ```

   Or from a shell:

   ```bash
   claude plugin marketplace add lazyverilog/claude-plugins
   claude plugin install lazyverilog-lsp@lazyverilog
   ```

For LazyVerilog features beyond standard LSP requests (lint all files, AutoInst, RTL tree, …), see
[lazyverilog-mcp](https://github.com/lazyverilog/lazyverilog-mcp).

## License

MIT
