# LazyVerilog plugins for Claude Code

A Claude Code plugin marketplace for [LazyVerilog](https://github.com/lazyverilog/LazyVerilog).

| Plugin | What it does |
|--------|--------------|
| [`lazyverilog-lsp`](plugins/lazyverilog-lsp) | Connects Claude Code to the LazyVerilog language server for `.sv`, `.svh`, `.v` and `.vh` files; downloads the server on first use |

## Install

Needs Node.js 20 or newer. In Claude Code:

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
