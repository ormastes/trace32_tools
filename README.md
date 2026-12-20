<p align="center"><img src="https://raw.githubusercontent.com/ormastes/simple/release/1.0.0/assets/brand/simple-iceman.svg" width="72" alt="Simple"></p>

# trace32_tools

MCP servers, a CMM language server and an interactive CLI for [Lauterbach TRACE32](https://www.lauterbach.com/en/) debuggers, written in [Simple](https://github.com/ormastes/simple). They let AI assistants control debug sessions and analyze PRACTICE (`.cmm`) scripts over MCP (JSON-RPC 2.0, stdio).

Part of the Simple ecosystem: language and toolchain at [ormastes/simple](https://github.com/ormastes/simple), project catalog at [ormastes/simply](https://github.com/ormastes/simply).

## Components

| Directory | Purpose | Needs TRACE32 |
|-----------|---------|:---:|
| `t32_mcp/` | MCP server for live debug sessions (session, core, command, window, action and history tools) | Yes |
| `t32_lsp_mcp/` | MCP server for CMM script analysis (`cmm_parse`, `cmm_diagnostics`, `cmm_complete`, `cmm_hover`, `cmm_symbols`, `cmm_validate_cli`) | No |
| `cmm_lsp/` | Language server for `.cmm` files: completion, hover, go to definition, symbols, diagnostics (see [`cmm_lsp/README.md`](cmm_lsp/README.md)) | No |
| `t32_cli/` | Interactive shell for session management with SDN catalogs | Yes |
| `claude-plugin/cmm-lsp/` | Claude Code plugin wrapper for the CMM language server | No |
| `config/` | Window/action catalogs and sample start scripts | - |
| `test_fixtures/` | Sample CMM scripts (RISC-V, STM32, web/SoC) and expected CLI conversions | - |

## Requirements

- The [Simple](https://github.com/ormastes/simple) toolchain (`simple` on your `PATH`).
- For `t32_mcp` and `t32_cli`: a running TRACE32 PowerView with the Remote API enabled, for example `RCL.Port 20000` or `RCL=NETASSIST` in `config.t32`.

## Quick start

Run the servers from a checkout of this repository:

```bash
simple run t32_mcp/main.spl        # live debug session server
simple run t32_lsp_mcp/main.spl    # CMM analysis server (no hardware)
simple run cmm_lsp/mod.spl --lsp   # CMM language server over stdio
```

Register them with Claude Code (use absolute paths):

```bash
claude mcp add t32-mcp -- simple run /path/to/trace32_tools/t32_mcp/main.spl
claude mcp add t32-lsp-mcp -- simple run /path/to/trace32_tools/t32_lsp_mcp/main.spl
```

Or in a project `.mcp.json`:

```json
{
  "mcpServers": {
    "t32-mcp": { "command": "simple", "args": ["run", "/path/to/trace32_tools/t32_mcp/main.spl"] },
    "t32-lsp-mcp": { "command": "simple", "args": ["run", "/path/to/trace32_tools/t32_lsp_mcp/main.spl"] }
  }
}
```

`install.sh` downloads prebuilt binaries from GitHub Releases of `ormastes/simple` (`t32-v*` tags); check that a release exists before relying on it.

Connection defaults come from `config/t32/t32_mcp.sdn` (looked up relative to the working directory) and can be overridden with `T32_DEFAULT_HOST`, `T32_DEFAULT_PORT`, `T32_RCL_HOST`, `T32_RCL_PORT` and `T32_BACKEND_PREFERENCE`.

## Example workflow (`t32_mcp`)

```
t32_session_open(host: "localhost", port: "20000")
t32_cmd_run(command: "SYStem.Up")
t32_window_capture(window: "register_view")
t32_cmd_run(command: "Break.Set main")
t32_cmd_run(command: "Go")
```

`t32_cmd_run` and `t32_cmm_run` detect commands that would block a headless session (`DIALOG.*`, `ENTER`, `INKEY`, `PAUSE`, `SCREEN.WAIT`) and return a blocked result unless `force: "true"` is passed.

## Layout

```
t32_mcp/          live-session MCP server
t32_lsp_mcp/      CMM analysis MCP server
cmm_lsp/          CMM lexer, parser, analyzer and LSP handlers
t32_cli/          interactive CLI
claude-plugin/    Claude Code plugin
config/           catalogs and start scripts
test_fixtures/    sample CMM scripts
```

## License

No license file is included in this repository; it is distributed with the [Simple](https://github.com/ormastes/simple) project. Check with the maintainers before reuse.
