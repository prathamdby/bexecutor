# bexecutor

bexecutor is a local Model Context Protocol gateway for Linux and macOS, written in the Blood programming language. It compiles to one standalone binary linked only to libc.

You configure your MCP servers once in a single global `mcp.json` file. Every coding agent on your machine connects to `bexecutor serve`, and all agents share one background daemon, one encrypted credential vault, and one live pool of upstream MCP servers.

## What bexecutor solves

Running MCP servers directly inside each coding agent creates several recurring problems:

- Every agent editor maintains its own copy of server definitions, environment variables, and API tokens.
- Opening three agents launches three duplicate copies of every STDIO MCP server process.
- Plaintext API keys accumulate across multiple JSON and TOML files on disk.
- A single crashing server or slow network endpoint can block an agent session.
- Older agents and newer MCP servers speak incompatible protocol revisions.

bexecutor replaces per-agent MCP management with one persistent local gateway daemon.

## How bexecutor works

```text
Claude Code ──┐                              ┌── STDIO MCP servers (isolated process groups)
Codex       ──┼──> bexecutor serve (shim) ───┤
Cursor      ──┤        │ AF_UNIX (0600)      └── Streamable HTTP and SSE MCP servers
Other CLI   ──┘        ▼                         (pure-Blood TLS 1.3 and OAuth 2.1)
               Persistent daemon (one per user)
                       │
          ┌────────────┼────────────┐
          ▼            ▼            ▼
      mcp.json     vault.bxv    pkg/watch
   (global config) (0600 AES)  (hot reload)
```

Each agent launches `bexecutor serve` as a lightweight STDIO shim. The shim opens a private Unix domain socket in a user-owned `0700` runtime directory, verifies that the daemon runs under the same user ID, and auto-starts the daemon if it is not already running.

The daemon holds persistent connections to every configured upstream server, exposes a static MCP tool surface (`search`, `describe`, `execute`) for progressive tool discovery and direct invocation, and hot-reloads server configuration changes without requiring connected agents to reconnect or re-fetch `tools/list`.

## Installation

### Prerequisites

- Blood `0.0.25` from `https://github.com/anomalyco/blood`
- Clang 16 or newer
- Linux or macOS

### Build from source

```sh
git clone https://github.com/prathamdby/bexecutor.git
cd bexecutor
blood build bexecutor.main --release -o ./bexecutor
```

Install the binary onto your `PATH`:

```sh
mkdir -p ~/.local/bin
cp ./bexecutor ~/.local/bin/bexecutor
bexecutor --version
```

If your shell cannot find `bexecutor`, add `~/.local/bin` to `PATH` in `~/.bashrc` or `~/.zshrc` and start a new terminal:

```sh
export PATH="$HOME/.local/bin:$PATH"
```

## Quick start

### Import existing agent setups automatically

Preview what `bexecutor` detects on your machine without writing any files:

```sh
bexecutor setup --dry-run
```

Apply the import and connect detected agents:

```sh
bexecutor setup
```

`bexecutor setup` scans global MCP configurations for nine agents: `claude-code`, `codex`, `cursor`, `vscode`, `windsurf`, `zed`, `opencode`, `claude-desktop`, and `cline`. It merges and deduplicates discovered servers into your global `mcp.json`, writes `0600` backups before changing any file, and registers `bexecutor serve` in each chosen agent.

To connect specific agents only, pass their names as arguments:

```sh
bexecutor setup claude-code cursor
```

### Add servers manually

Add a remote Streamable HTTP server:

```sh
bexecutor servers add exa --url https://mcp.exa.ai/mcp
```

Add a local STDIO server by placing server arguments after `--`:

```sh
bexecutor servers add fs --command npx -- -y @modelcontextprotocol/server-filesystem /tmp
```

Add a server that references a secret from the encrypted vault:

```sh
bexecutor servers add github \
  --command npx \
  --env 'GITHUB_PERSONAL_ACCESS_TOKEN=${secret:GITHUB_TOKEN}' \
  -- -y @modelcontextprotocol/server-github
```

Store the secret over standard input so it never enters shell argv or process lists:

```sh
printf '%s' "$GITHUB_TOKEN" | bexecutor secrets set GITHUB_TOKEN --stdin
```

### Verify the gateway

```sh
bexecutor daemon start
bexecutor servers list
bexecutor tools list
bexecutor doctor
```

Once an agent is configured to run `bexecutor serve`, you do not need to start the daemon manually. The first shim starts it automatically.

## Connecting coding agents

Any MCP host that supports STDIO servers can connect to `bexecutor` with one entry:

```json
{
  "mcpServers": {
    "bexecutor": {
      "command": "/absolute/path/to/bexecutor",
      "args": ["serve"]
    }
  }
}
```

For Codex, add this section to `~/.codex/config.toml`:

```toml
[mcp_servers.bexecutor]
command = "/absolute/path/to/bexecutor"
args = ["serve"]
```

You can inspect or generate configurations with `bexecutor setup --dry-run --json`.

## Global configuration

bexecutor loads one global configuration file and never reads repository-local `.mcp.json` files. This prevents untrusted git repositories from executing arbitrary commands on open.

Default file locations:

| Platform | Configuration file | Vault and state directory | Cache directory |
| --- | --- | --- | --- |
| Linux | `~/.config/bexecutor/mcp.json` | `~/.local/state/bexecutor` | `~/.cache/bexecutor` |
| macOS | `~/Library/Application Support/bexecutor/mcp.json` | `~/Library/Application Support/bexecutor/state` | `~/Library/Caches/bexecutor` |

On Linux, bexecutor respects `XDG_CONFIG_HOME`, `XDG_STATE_HOME`, and `XDG_CACHE_HOME`. You can also override the file path per command with `--config <FILE>` or `BEXECUTOR_CONFIG`.

### Example `mcp.json`

```json
{
  "version": 1,
  "defaults": {
    "startup_timeout_ms": 30000,
    "tool_timeout_ms": 60000,
    "initial_settle_ms": 500,
    "max_public_name_len": 44
  },
  "mcpServers": {
    "exa": {
      "type": "http",
      "url": "https://mcp.exa.ai/mcp"
    },
    "github": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": {
        "GITHUB_PERSONAL_ACCESS_TOKEN": "${secret:GITHUB_TOKEN}"
      }
    },
    "docs": {
      "type": "http",
      "url": "https://docs.example.com/mcp",
      "headers": {
        "Authorization": "Bearer ${secret:DOCS_TOKEN}"
      },
      "enabled_tools": ["search_docs"],
      "pin_schemas": true
    }
  }
}
```

### Server options

| Field | Default | Meaning |
| --- | --- | --- |
| `type` | Inferred | Transport type, either `stdio`, `http`, or `sse`. |
| `command`, `args`, `cwd`, `env` | Empty | Executable, argument array, working directory, and environment variables for `stdio` servers. |
| `url`, `headers` | Empty | Endpoint URL and HTTP headers for `http` and `sse` servers. |
| `oauth` | None | Optional OAuth 2.1 client settings including `client_id`, `client_secret`, `scopes`, `redirect_host`, `callback_port`, and `auth_server_metadata_url`. |
| `disabled` | `false` | Keeps the server in `mcp.json` without starting it. |
| `startup_timeout_ms` | `30000` | Maximum startup and handshake time in milliseconds. |
| `timeout_ms` | `60000` | Maximum per-call timeout in milliseconds. |
| `protocol` | `auto` | Protocol preference, either `auto`, `2026-07-28`, or `legacy`. |
| `allow_http` | `false` | Permits unencrypted `http://` URLs for local remote servers. |
| `allow_private_ips` | `false` | Permits connections to private or loopback IP addresses. |
| `pin_schemas` | `false` | Quarantines a server if its tool schema hash changes until you run `bexecutor servers approve <slug>`. |
| `enabled_tools`, `disabled_tools` | Empty | Allowlist or denylist of raw upstream tool names. |

The parser enforces a 2 MiB file size limit, rejects duplicate JSON keys, and reports exact `file:line:col` code frames on validation errors. It also deduplicates identical servers across launcher variants such as `npx` and `bunx`, trailing slashes, and default ports.

## Secrets and OAuth 2.1

bexecutor stores API secrets and OAuth tokens in an encrypted `0600` file named `vault.bxv` inside the state directory.

- Each vault record uses AES-256-GCM authenticated encryption with per-record HKDF-SHA-256 subkeys.
- Passphrase mode derives master keys with Argon2id.
- Keyring mode stores the master key in the Linux Secret Service or macOS Keychain. When no desktop keyring is available, it falls back to a `0600` local keyfile.
- Reference stored values in `mcp.json` `env`, `headers`, or `args` using `${secret:NAME}`.
- `bexecutor secrets set` and `bexecutor secrets rotate` read values only from standard input and never accept secret values on the command line.

For remote OAuth 2.1 MCP servers, run:

```sh
bexecutor servers login <slug>
```

The OAuth client supports Protected Resource Metadata discovery per RFC 9728, Authorization Server Metadata discovery per RFC 8414 and OpenID Connect, PKCE S256, dynamic client registration, RFC 8707 `resource` indicators, RFC 9207 issuer validation, and loopback callback handling. Tokens stay bound to their issuer and resource URL and refresh before expiry.

## Protocol support

bexecutor bridges agents and upstream servers across five MCP protocol revisions: `2026-07-28`, `2025-11-25`, `2025-06-18`, `2025-03-26`, and `2024-11-05`.

- Modern `2026-07-28` agents can call legacy `2025-11-25` or `2024-11-05` servers, and legacy agents can call modern `2026-07-28` servers.
- Tool and prompt names prefix as `<server>__<name>`, sanitized to `[A-Za-z0-9_-]` and capped at 44 characters by default with a deterministic SHA-256 suffix on truncation or collision.
- Catalog responses sort entries in UTF-8 byte order so agent prompt caches stay stable across runs.
- Resource URIs rewrite reversibly as `bexec+<server>+<uri>`, while MCP Apps use `ui://<server>/...` and MCP Skills use `skill://<server>/...`.
- The router translates `server/discover`, `resultType`, SEP-2243 protocol headers, SEP-2549 `ttlMs` and `cacheScope` hints, SEP-2164 `-32002` to `-32602` error codes, HMAC-signed multi-round tool calls with `input_required`, `subscriptions/listen`, SEP-2640 Skills, and SEP-2663 Tasks.

## Reliability and hot reload

- Every STDIO server runs in its own process group. On shutdown or reload, the daemon sends `SIGTERM` to the entire process group and follows with `SIGKILL` after a grace window so child processes never leak as orphans.
- Each server has a 64 KiB drop-oldest stderr ring buffer drained continuously so noisy servers cannot deadlock on a full pipe.
- A per-server circuit breaker tracks crashes over a 60-second sliding window. Five crashes in 60 seconds or three consecutive startup failures quarantine that server and remove its tools from the active catalog without affecting healthy servers.
- Tool calls that return `isError: true` do not trip the circuit breaker.
- Editing `mcp.json` triggers live hot reload through parent-directory filesystem watching with a 2-second SHA-256 fallback poll. Atomic editor renames work without dropping connections to unchanged servers.
- If a saved `mcp.json` contains invalid JSON or schema errors, the daemon retains its last valid configuration snapshot and records a diagnostic error.

## Command reference

Run `bexecutor --help` or `bexecutor <command> --help` for full details. Every command works offline for `--help`, `--help --json`, and `help search <query>`.

### Gateway and daemon

| Command | Action |
| --- | --- |
| `bexecutor serve` | Run the agent-facing STDIO MCP shim and auto-start the daemon. |
| `bexecutor daemon start [--foreground]` | Start the single-instance background daemon. |
| `bexecutor daemon stop [--force]` | Drain active calls and stop the daemon cleanly. |
| `bexecutor daemon restart` | Stop and start the daemon. |
| `bexecutor daemon status` | Print daemon process ID, uptime, socket path, and server counts without starting a stopped daemon. |
| `bexecutor daemon reload` | Reload `mcp.json` immediately without restarting healthy servers. |

### Setup and diagnostics

| Command | Action |
| --- | --- |
| `bexecutor setup [agent...] [--dry-run] [--yes]` | Detect installed agents, import global MCP configurations, and register `bexecutor serve`. |
| `bexecutor doctor [--list-checks]` | Check configuration syntax, executables on `PATH`, daemon socket health, and vault status. |
| `bexecutor logs [server] [-f] [-n <N>]` | Show or follow redacted daemon and upstream server logs. |

### Servers

| Command | Action |
| --- | --- |
| `bexecutor servers list` | Show all configured servers and their live health state. |
| `bexecutor servers add <slug> [options] [-- <args>...]` | Add a `stdio`, `http`, or `sse` server to global `mcp.json`. |
| `bexecutor servers inspect <slug>` | Show effective configuration, health state, stderr tail, and tools for one server. |
| `bexecutor servers remove <slug> [--dry-run] [--yes]` | Delete a server entry from `mcp.json`. |
| `bexecutor servers enable <slug>` | Enable a disabled or quarantined server. |
| `bexecutor servers disable <slug>` | Disable a server without deleting its configuration. |
| `bexecutor servers restart <slug>` | Restart a server and clear crash-loop quarantine. |
| `bexecutor servers approve <slug>` | Approve updated tool schemas for a schema-pinned server. |
| `bexecutor servers login <slug> [--no-open] [--port <N>]` | Run OAuth 2.1 authentication for a remote server. |
| `bexecutor servers logout <slug> [--yes]` | Delete stored OAuth tokens for a server. |

### Direct MCP calls

| Command | Action |
| --- | --- |
| `bexecutor tools search [query] [--server <slug>] [--limit <N>] [--offset <N>]` | Search connected servers and tools with BM25 ranking and compact input signatures. |
| `bexecutor tools describe <name...>` | Show full descriptions and JSON schemas for one or more tools. |
| `bexecutor tools list [--server <slug>]` | List active prefixed tools across healthy servers. |
| `bexecutor tools inspect <name>` | Print full JSON schema and routing metadata for one tool. |
| `bexecutor tools call <name> [--args <JSON>] [--file <PATH>]` | Invoke a tool directly through the daemon. |
| `bexecutor resources list [--server <slug>]` | List active resources and URI templates. |
| `bexecutor resources read <uri>` | Read a resource by its gateway URI. |
| `bexecutor prompts list [--server <slug>]` | List active prefixed prompts. |
| `bexecutor prompts get <name> [--args <JSON>]` | Fetch a prompt with optional JSON arguments. |
| `bexecutor skills list [--server <slug>]` | List available MCP Skills exposed by upstream servers. |
| `bexecutor skills read <uri>` | Read a skill document by its `skill://<server>/...` URI. |
| `bexecutor rpc <method> [--params <JSON>] [--file <PATH>]` | Send a raw MCP JSON-RPC request through the daemon. |

### Secrets, configuration, and shell integration

| Command | Action |
| --- | --- |
| `bexecutor secrets list` | List secret names stored in the vault without printing values. |
| `bexecutor secrets set <name> --stdin` | Store or update a secret read from standard input. |
| `bexecutor secrets rotate <name> --stdin` | Replace an existing secret value from standard input. |
| `bexecutor secrets remove <name> [--yes]` | Delete a secret from the vault. |
| `bexecutor auth unlock --password-stdin` | Unlock a passphrase-protected vault from standard input. |
| `bexecutor config path` | Print the resolved global `mcp.json` path. |
| `bexecutor config inspect` | Print effective defaults, servers, and deduplication warnings with secrets redacted. |
| `bexecutor config validate` | Validate `mcp.json` syntax and schema without contacting the daemon. |
| `bexecutor help search <query>` | Search all commands and options offline. |
| `bexecutor completions <bash\|zsh\|fish>` | Print shell tab-completion scripts. |

### Global options for scripts and coding agents

Every command accepts `--json`, `--fields <a,b>`, `--non-interactive`, `--agent <auto|yes|no>`, `--no-color`, `--accessible`, `--quiet`, `--debug`, `--config <FILE>`, and `--runtime-dir <DIR>`.

When `--json` is set, standard output contains only valid JSON, and errors write single-line JSON envelopes to standard error. In non-interactive mode, `setup`, `servers remove`, `servers logout`, and `secrets remove` exit with code `2` and a `confirmation_required` error unless `--yes` is passed.

## Environment variables

| Variable | Effect |
| --- | --- |
| `BEXECUTOR_CONFIG` | Absolute path to an alternate `mcp.json` file. |
| `BEXECUTOR_CONFIG_HOME` | Override the configuration directory. |
| `BEXECUTOR_STATE_HOME` | Override the state, vault, backup, and log directory. |
| `BEXECUTOR_CACHE_HOME` | Override the cache directory. |
| `BEXECUTOR_RUNTIME_DIR` | Override the Unix socket runtime directory. |
| `BEXECUTOR_DAEMON_WAIT_MS` | Override how long a client waits for daemon startup in milliseconds. |
| `BEXECUTOR_VAULT_KEY_FILE` | Override the fallback `0600` vault key file path. |
| `BEXECUTOR_ACCESSIBLE` | Enable ASCII-safe layouts and prompts when set to `1`. |
| `BEXECUTOR_GUIDANCE_DISABLED` | Suppress follow-up command hints when set to `1`. |
| `NO_COLOR` | Disable ANSI colors on all output streams. |

## Exit codes

| Code | Meaning |
| --- | --- |
| `0` | Success. |
| `1` | General operational or file input and output error. |
| `2` | Invalid arguments, unknown command, or missing `--yes` confirmation. |
| `3` | Vault locked, missing secret, or OAuth authentication required. |
| `4` | Upstream server unreachable, quarantined, or timed out. |
| `5` | Upstream MCP tool returned `isError: true`. |
| `130` | Canceled by user or signal. |

## Security model

- Local IPC uses a `0600` `AF_UNIX` socket inside a `0700` runtime directory. Both the daemon and every connecting shim verify matching peer user IDs through `SO_PEERCRED` on Linux and `getpeereid` on macOS.
- Global-only `mcp.json` loading eliminates automatic execution of repository-local server definitions.
- Child STDIO server processes receive a sanitized environment that blocks loader injection variables including `LD_PRELOAD`, `LD_LIBRARY_PATH`, `DYLD_INSERT_LIBRARIES`, `NODE_OPTIONS`, `PYTHONPATH`, `BASH_ENV`, and `ENV`.
- Upstream log lines and error messages are stripped of ANSI escapes, C1 control codes, and Unicode bidirectional override characters before display, and known secret values are redacted.
- Remote HTTP servers require `https://` unless `allow_http` is set, block private and loopback IP addresses unless `allow_private_ips` is set, reject cross-origin redirects on authenticated requests, and verify `Host` and `Origin` constraints on OAuth callbacks.

## Workspace layout

```text
workspace.blood
├── apps/
│   └── bexecutor/      # Executable entrypoint
└── pkg/
    ├── bexec_proto/    # Zero-capability MCP protocol bridge, JSON splicer, and namespace router
    ├── bexec_config/   # Global mcp.json parser, deduplication, environment sanitizer, and agent importers
    ├── bexec_vault/    # AES-256-GCM, HKDF, and Argon2id vault with OS keyring integration
    ├── bexec_ipc/      # AF_UNIX singleton locking, peer-UID verification, and framing
    ├── bexec_http/     # Pure-Blood Streamable HTTP, legacy SSE, and OAuth 2.1 client
    ├── bexec_daemon/   # 24-slot server supervisor, circuit breaker, hot reload, router, and shim
    └── bexec_cli/      # Command registry, argument parser, setup wizard, and doctor checks
```

`pkg/bexec_proto` declares zero runtime capabilities by setting `caps: []`. Every other package requests only the capabilities its boundary requires.

## Building and testing

```sh
# Type-check all eight workspace packages
blood check

# Run static lint checks
blood lint

# Run the full unit and integration test suite in release mode
blood test --release

# Build the standalone release binary
blood build bexecutor.main --release -o ./bexecutor
```

## Platform notes

- Supported platforms are Linux and macOS. Windows is not supported.
- Remote HTTPS uses Blood's pure-Blood `pkg/http` and `pkg/tls` stack with zero C TLS libraries. `pkg/tls` supports TLS 1.3 only and is marked pre-alpha by Blood upstream.

## License

This project uses the MIT License, 2026, Pratham Dubey. See `LICENSE` for the full text.
