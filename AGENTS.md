# bexecutor agent guide

Status: normative. Blood 0.0.25. Linux and macOS only.

> **Before starting any development work in this repository, invoke and read the
> project Blood skill at `.agents/skills/blood/SKILL.md` (or `skill://blood` when
> the harness exposes it) and follow its references.**

bexecutor is a pure-Blood local MCP gateway. Keep this file under 8 KiB; avoid
line refs.

## Read first

- Project Blood skill: `.agents/skills/blood/SKILL.md`, with `references/` and
  `examples/`.
- Overview, config, CLI, security: `README.md`.
- Upstream docs: `https://github.com/anomalyco/blood` (`docs/blood-style.md`,
  `docs/blood-defaults.md`, `docs/guide/testing.md`).
- Live lookup: `blood guide <topic>`, `blood map --sig '<pattern>'`,
  `blood show --docs <symbol>`.

## Toolchain and workflow

Blood 0.0.25 is pinned in `workspace.blood`. Check `blood --version`; invoke
`$HOME/.blood/bin/blood` if needed.

Inner loop: `blood test --release pkg/<name>` or
`blood test --release <file_tests.blood>`. Add `-k '<text>'` to filter; verify
with `--list`. Exit code `2` means zero tests matched. `blood test --release`
runs everything.

Finish gate after final edit:

- `blood check`
- `blood lint`
- `blood test --release`
- `blood build bexecutor.main --release -o ./bexecutor`

Do not commit `./bexecutor` or `.blood/`.

## Writing Blood

Visibility and structure:

- Put `.blood` files under `pkg/<name>/` with `package.blood`; tests use
  `*_tests.blood` beside the source. Namespaces use dots: `bexec_proto` is
  `namespace bexec.proto`.
- Mark exported items and fields `pub`; hidden ones `priv`. Never leave new
  helpers bare.
- Comments use `//` or `///` only; one statement per line; no trailing
  semicolons; `{}` for empty blocks.
- Use `@derive(Copy)` and `linear struct` where required; never `copy struct`.
- Names: types and variants `UpperCamel`, functions and fields `snake_case`,
  constants `SCREAMING_SNAKE_CASE`. Avoid package stutter.

Syntax and values:

- `let x: T = value`; locals are mutable until borrowed. Never write `let mut`.
- Use `x += 1`, `for i in 0..n` or `1..=n`, and
  `loop (i: u64 = 0) { ... continue(i + 1) }`.
- Prefer `if x is .Some(v) { ... }` and `let .Some(v) = x else { return }` over
  two-arm boolean matches. Match guards are allowed.
- Closures use `xs.filter { x => x.ok }` or zero-arg `retry() { ... }`, never
  `|x|`.
- Omit numeric suffixes when the type is fixed (`0`, `1_000`). Prelude names
  resolve bare: `Vec`, `Option`, `Result`, `Map`, `Set`, `Ordering`, `Shared`,
  `Mutex`, `Atomic`.
- Methods take parentheses: `s.len()`. `v[i]` traps; `v.get(i)` fails
  `NotFound`; `get_view` and `get_cloned` return `Option` for borrows and
  copies.
- New code uses `.Some(v)`, `.None`, `.Ok(v)`, `.Err(e)`; matches use those
  forms. Existing braced variants stay when editing nearby code.
- `?` propagates failures. `??` works only on an Option-shaped enum with one
  empty and one single-field variant. Multi-failure calls need
  `try { ... } catch { ... }` or `let x: Option<T> = try ...`.
- Effects follow the return type:
  `fn f(x: T) -> U needs { S } fails { E }`. Use `provide { S } { ... }`,
  `defer` or `errdefer`, and explicit `mut` or `move` at call sites. Dot `mut`
  is automatic.
- `std.sys.Host` supplies `Stdio`, `Fs`, `Env`, and `Process`. Use granular
  `std.sys.*` services instead of widening `std.os.Libc` or `Host`. Use
  `std.sys.Stdio` for output, never `std.os.print`.

Strings, JSON, and ownership:

- String interpolation uses `$name` or `${u.age + 1}`. Write a literal `$` as
  `$$` inside a string, such as `"$$SECRET"`.
- `s[a..b]` yields `view str` when annotated; `.clone()` detaches an owned
  string stored past its source. Use `.to_owned()` only on views.
- Use `std.bytes.Bytes` for buffers, `std.json.Value` for JSON DOM,
  `std.json.Doc` for scans, and `std.text` for strings.
- `std.url.push_query` appends `key=value` only. Use `std.url.push_with_query`
  when `?` or `&` separators are required.
- `moved_read_param`: clone before moving out of a read parameter.
- `view_escapes` and `live_view`: clone slices or views kept past their lender
  or while mutating the source. A loop-local slice stored in a `Vec` needs
  `.clone()`.
- `Map`, `Set`, and `OrderedMap` are unseeded. Use `std.SecureMap` for
  untrusted keys. `std.crypto` and `pkg/tls` are pre-alpha per upstream Blood.

## Project map

- `pkg/bexec_proto` (`bexec.proto`, `caps: []`): pure MCP types, bridge, JSON
  spans, URI and namespace rewriting, MRTR subscriptions. No I/O.
- `pkg/bexec_config` (`bexec.config`): paths, strict `mcp.json` schema,
  duplicate-key checks, deduplication, environment sanitizer, importers.
- `pkg/bexec_vault` (`bexec.vault`): BXVT vault, encryption and KDF helpers,
  keyring fallback, OAuth grants, `Secret<T>` wiping.
- `pkg/bexec_ipc` (`bexec.ipc`): AF_UNIX framing, singleton lock, peer UID
  checks, detached auto-spawn.
- `pkg/bexec_http` (`bexec.http`): dual-era Streamable HTTP and SSE transport,
  OAuth 2.1, pure-Blood TLS 1.3 client.
- `pkg/bexec_daemon` (`bexec.daemon`): slot actors, circuit breaker, hot reload
  with last-known-good config, router and control RPC, stdio and HTTP actors.
- `pkg/bexec_cli` (`bexec.cli`): metadata-driven CLI. Commands and flags belong
  in `meta.blood`, handlers in `commands.blood`; help, `--help --json`, search,
  and completions come from that metadata.
- `apps/bexecutor`: single entrypoint. Root services are `std.os.Libc`,
  `std.sys.ProcSys`, and `std.tasks.Tasks = std.tasks.PoolTasks`.

## Project invariants

- Pure Blood only. Do not add C, Python, or shell runtime dependencies. Existing
  `allow_ffi` entries belong to Blood's HTTP, TLS, and watch dependencies; do
  not widen them.
- The only config file is global `mcp.json`: Linux
  `~/.config/bexecutor/mcp.json`, macOS
  `~/Library/Application Support/bexecutor/mcp.json`. Resolve paths in
  `pkg/bexec_config/paths.blood`.
- MCP 2026-07-28 is stateless. Every request needs `_meta` with
  `io.modelcontextprotocol/protocolVersion`, `clientInfo`, and
  `clientCapabilities`; modern notifications must carry gateway identity.
  Centralize metadata injection in `pkg/bexec_proto/bridge.blood`; do not
  hand-build alternate JSON. Transports send `MCP-Protocol-Version`,
  `Mcp-Method`, and `Mcp-Name`.
- OAuth login uses PKCE S256 and a loopback callback. Build authorization URLs
  with `std.url.push_with_query` so `?` and `&` separators are correct. Tokens
  live in the vault; secrets come only from stdin and never appear in argv,
  stdout, logs, or error details.
- Vault files are `0600` and private dirs `0700`. The daemon uses one `0600`
  AF_UNIX socket in a `0700` runtime dir with same-UID peer checks. Hot reload
  keeps the last known-good config when `mcp.json` is malformed.
- The daemon uses only a local AF_UNIX socket. Do not add daemon network
  listeners or an authentication layer. Each upstream has an isolated slot; a
  crashing server quarantines without blocking healthy servers.
- Public tool names use `<server>__<tool>` with a default 44-character cap.
  Resource URIs rewrite as `bexec+<server>+<uri>`; MCP Apps use
  `ui://<server>/...`; Skills use `skill://<server>/...`. Catalog order is
  UTF-8 byte order for stable prompt caches.
- CLI streams are strict: stdout carries results or JSON; stderr carries errors
  and diagnostics. `--json` must be valid JSON. Non-interactive destructive
  commands need `--yes` and exit `2` with `confirmation_required`. Exit codes:
  `0` ok, `1` error, `2` usage, `3` auth, `4` upstream, `5` MCP, `130` cancel.
- Blood is pre-alpha: delete obsolete paths instead of adding compatibility
  layers, and update callers and tests.

## Testing

- Add tests in `*_tests.blood` beside the code and run
  `blood test --release <package>` for the inner loop.
- Networked tests use `provide { std.sys.Host, ... }`. `fork` must sit inside
  `scope { ... }`. Bind loopback mocks to `std.sys.SocketAddr.localhost(0)` and
  read the port with `std.sys.Net.local_port`; do not use fixed ports.
- Run `blood check`, `blood lint`, full `blood test --release`, and the release
  build once after the final edit.
