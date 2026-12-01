# lazyverilog-lsp

[LazyVerilog](https://lazyverilog.github.io) language server for Claude Code: go to definition,
find references, hover, document and workspace symbols, and diagnostics after each edit for
SystemVerilog and Verilog.

## Supported extensions

`.sv`, `.svh` (SystemVerilog), `.v`, `.vh` (Verilog)

## Install the server

The plugin starts `lazyverilog-lsp` from your `PATH`; it does not download it. Get the binary for
your platform from the [latest release](https://github.com/lazyverilog/LazyVerilog/releases/latest)
and save it as `lazyverilog-lsp` (`lazyverilog-lsp.exe` on Windows) in a folder on `PATH`.

| Platform | Asset |
|----------|-------|
| Linux x64 | `lazyverilog-lsp-<version>-linux-x64-static` |
| Linux arm64 | `lazyverilog-lsp-<version>-linux-arm64-static` |
| macOS Apple silicon | `lazyverilog-lsp-<version>-darwin-arm64` |
| macOS Intel | `lazyverilog-lsp-<version>-darwin-x64` |
| Windows x64 | `lazyverilog-lsp-<version>-windows-x64.exe` |

Linux and macOS, for example:

```bash
V=v2.3.1   # the latest release tag
curl -fLo ~/.local/bin/lazyverilog-lsp \
  "https://github.com/lazyverilog/LazyVerilog/releases/download/$V/lazyverilog-lsp-$V-linux-x64-static"
chmod +x ~/.local/bin/lazyverilog-lsp
lazyverilog-lsp --version
```

GitHub shows each asset's SHA-256 on the release page; compare it with `sha256sum` (Linux) or
`shasum -a 256` (macOS). On macOS, if Gatekeeper blocks the binary, run
`xattr -d com.apple.quarantine ~/.local/bin/lazyverilog-lsp`.

Start `claude` from a shell where `lazyverilog-lsp --version` works.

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

`Executable not found in $PATH: "lazyverilog-lsp"` in the `/plugin` Errors tab means the binary is
not on the `PATH` of the shell that started Claude Code.
