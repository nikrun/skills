---
name: nikrun
description: >
  Use when working in Free Pascal or Object Pascal projects managed with Nikrun
  (nik.yaml, nik.lock, nik CLI), managing the Free Pascal SDK (nik sdk) or
  decentralized packages (nik pkg), or scaffolding, building, running, testing,
  and troubleshooting Nikrun projects.
---

# Nikrun — Agent Guide for the `nik` CLI & Ecosystem

## Mental Model

- **`nik` CLI**: Single standalone native binary handling the SDK (`nik sdk`), project scaffolding (`nik init`), read-only manifest/schema/AST/SDK inspection (`nik inspect`), decentralized packages (`nik pkg`), compilation (`nik build`), execution (`nik run`), auto-discovered tests (`nik test`), cache cleanup (`nik clean`), Model Context Protocol server (`nik mcp`), Language Server (`nik lsp`), and Debug Adapter (`nik dap`).
- **User scope (`~/.nikrun`)** *(override via `NIKRUN_HOME` or `--nikrun-home`)*:
  - `sdk/`: Installed SDK components, each with a `component.json` (`kind: compiler | targetunits | crosstools | sysroot`):
    - `sdk/compilers/<id>/`: Prebuilt, SHA-256-verified Free Pascal Compilers (`bin/`, `units/`, `source/rtl/`, `source/packages/`). There is **no** global "active" Compiler; each project pins `toolchain.fpc` in `nik.yaml`.
    - `sdk/targetunits/<id>/`, `sdk/crosstools/<id>/`, `sdk/sysroots/<id>/`: Target Units, GNU Cross-Tools, and Linux Sysroots installed on demand for `--target` cross-compilation.
  - `cache/pkg/`: Immutable, SHA-256-verified source packages shared across projects.
  - Never requires admin/root privileges and never writes to `/etc/fpc.cfg` or system `PATH`.
- **Project scope**:
  - `nik.yaml` (`nik.yml`): Declarative manifest owned by the user/repo with one root (`program`, `library`, or `package`). `nik` never mutates `nik.yaml`.
  - `nik.lock`: Deterministic Minimal Version Selection (MVS) + cross-transport SHA-256 tree-hash lockfile.
  - `.nik/cache/<sdkId>/<profile>/<slot>/`: Checkout-local `.ppu`/`.o` build cache (`cli-build`, `cli-test`, `lsp-build`, `lsp-test`; safe for parallel Git worktrees and concurrent agents).
  - `.nik/bin/`: Default output directory for compiled binaries.

## Non-Negotiable Rules

1. **Always use `nik` — never invoke `fpc`, `ppc*`, or `lazbuild` directly.** `nik build` invokes the pinned Compiler's `ppc*` backend directly (`-n @<compiler>/fpc.cfg`) and isolates outputs in `.nik/cache/`.
2. **Always pass `--json`** when inspecting, building, testing, or querying SDK components or packages.
   - When `stdout` is redirected (pipes/agent subprocesses), `nik` automatically emits **compact single-line JSON** with no ANSI escapes or spinners.
   - Preflight and argument errors with `--json` are also emitted as JSON on `stdout` (`{"success":false,"exitCode":...,"error":"..."}`) with an empty `stderr`.
3. **Dependencies are declarative — there is NO `nik pkg add` or `nik pkg remove`.**
   Edit `dependencies:` (or `test.dependencies:`) in `nik.yaml`, then run `nik pkg fetch --json` or `nik build --json`.
4. **Inspect safely first with `nik` MCP tools or `nik inspect --json`.**
   When the `nik` MCP server is connected, call `project_overview`, `manifest_schema`, `inspect_outline`, `inspect_unit`, `lookup_symbol`, and `check_project`. Otherwise run stateless CLI equivalents (`nik inspect manifest --json`, `nik help manifest [<section>] --json`, `nik inspect outline|unit|symbol ... --json`) with zero compilation and zero network downloads.
5. **Never guess Free Pascal APIs from Delphi memory.**
   Use `inspect_unit` / `lookup_symbol` (via `nik mcp`) or `nik inspect unit <Unit> --json` / `nik inspect symbol <Query> --scope sdk --json` first to verify exact Free Pascal RTL/package signatures and PasDoc comments. When reading raw files on disk, get `installPath` from `nik inspect manifest --json`, `nik build --json`, or `nik sdk info <ver> --json` and inspect `<installPath>/source/rtl/` and `<installPath>/source/packages/`.
6. **Respect non-TTY, CI, and stdio constraints:**
   - Use `--locked` in CI / reproducible checks (fails if `nik.lock` is missing or out of sync) and `--offline` when network access is disabled.
   - `nik run <https://...>` fails closed without a TTY or under `CI` unless `--trust` is passed.
   - When launching stdio-protocol programs (such as MCP servers) via `nik run`, pass `--quiet` so `nik` diagnostics go to `stderr` and `stdout` stays clean.

## Core Workflows

### Inspect & Scaffold
```bash
nik inspect manifest --json                # Resolve nik.yaml without compiling or downloading
nik inspect manifest --json -p release     # Inspect release profile overlays
nik help manifest build --json             # Exact nik.yaml schema keys, defaults & enums
nik export manifest-schema                 # Export Draft-07 JSON Schema for nik.yaml
nik inspect outline src/app.pas --interface-only --json
nik inspect unit fpjson --no-source --outline --json
nik inspect symbol TJSONObject.FindPath --unit fpjson --json
nik init my-app --program --fpc 3.2.4 --json
nik init my-lib --library --json
nik init my-pkg --package --json
```

### MCP Server (`nik mcp`)
`nik mcp` runs Nikrun's Model Context Protocol server (server name `nik`) over NDJSON `stdio` (default) or loopback TCP (`--socket <port>`). Flags: `--manifest <path>`, `--profile <name>`, `--socket <port>`, `--log-file <path>`.

Register in Claude Code (`claude mcp add nik -- nik mcp`) or generic `mcp.json` (`{"mcpServers":{"nik":{"command":"nik","args":["mcp"]}}}`):

| Tool | Key Parameters | Purpose |
| :--- | :--- | :--- |
| `project_overview` | `manifest?`, `profile?` | Resolved `nik.yaml` metadata, profiles, entry, triplets, Compiler install status |
| `manifest_schema` | `section?` | `nik.yaml` keys, types, defaults, enums, and FPC flags |
| `inspect_outline` | `file`, `manifest?`, `profile?`, `test_context?`, `interface_only?` | Parsed module kind, `uses`, and symbols with 1-based ranges |
| `inspect_unit` | `unit`, `manifest?`, `profile?`, `test_context?`, `include_source?`, `include_outline?` | Resolve project/dep/SDK unit `uses`, interface bounds, source/outline |
| `lookup_symbol` | `query`, `unit?`, `scope?`, `exact?`, `all_sections?`, `limit?` | Search declarations (`project`, `deps`, `sdk`, `all`) + PasDoc |
| `check_project` | `file?`, `manifest?`, `profile?`, `test_context?`, `clean?` | Fast `-Cn` check (no linking) returning structured diagnostics |

All MCP tools are read-only / check-only (`readOnlyHint: true`): `nik mcp` never downloads SDK components or packages, mutates `nik.lock`, links binaries, or runs tests—use `nik build --json`, `nik pkg fetch --json`, and `nik test --json` for those.

### Build, Run & Clean
```bash
nik build --json                           # Provision SDK components/deps if needed & compile (debug)
nik build -p release --locked --json       # Reproducible release build with lockfile check
nik build --clean --json                   # Clear profile cache and rebuild (-B)
nik clean --stale --dry-run --json         # Preview orphaned/old cache slots under .nik/cache
nik clean --json                           # Remove all checkout-local .nik/cache entries
nik run -- --port 8080                     # Build and run project, forwarding args after `--`
nik run path/to/script.pas -- arg1         # Compile and run a single Pascal file
nik run --quiet --                         # Keep stdout strictly for the child program
```
`nik build --json` returns structured `diagnostics[]` (`file`, `line`, `column`, `severity`, `code`, `message`) and `toolchain.installPath`. Source-only `package` manifests are not compiled standalone by `nik build`; check them via a consuming `program`/`library` or `nik test`.

### Auto-Discovered Testing (`nik test`)
Test units named `*.test.pas`, `*_test.pas`, `*.test.pp`, or `*_test.pp` in `entry`'s directory and `unitPaths` are discovered automatically (`test.entry` / `test.output` do **not** exist; `heaptrc` leak checking is on by default):
```bash
nik test --list --json                     # Static scan: list IDs without compiling or installed Compiler
nik test --json                            # Build runner & run all tests
nik test "MyUnit.TMyTests.TestFoo" --json  # Case-insensitive filter; multiple filters OR-ed
nik test --json-stream                     # NDJSON events (`build`, `start`, `pass`, `fail`, `summary`)
```
Exit codes: `0` all passed · `1` test failure or memory leak (`leaks.unfreedBlocks > 0`) · compiler exit code on build error · `2` usage error.

### Packages (`nik pkg`) & SDK (`nik sdk`)
```bash
nik pkg list --json                        # Direct + transitive packages and cache paths
nik pkg list --test --json                 # Include test.dependencies
nik pkg fetch --json                       # Hydrate cache & update nik.lock
nik pkg update --json                      # Advance compatible SemVer tags / branches in nik.lock
nik pkg info https://github.com/org/repo --json
```
```bash
nik sdk list --json                        # Installed SDK components in ~/.nikrun/sdk/ (compilers, targetUnits, crossTools, sysroots)
nik sdk list --remote --json               # Available prebuilt SDK components in remote index.json
nik sdk info 3.2.4 --json                  # Verify Compiler paths (`installPath`) and health
nik sdk install 3.2.4                      # Explicit Compiler install (auto-runs on `nik build` too)
nik sdk install 3.3.1 --target x86_64-linux # Install Compiler + Target Units (+ Cross-Tools & Sysroot)
nik sdk update --json                      # Update installed Compilers to newer commits
```

## References & Deeper Docs

- Editing `nik.yaml` (`program` / `library` / `package`, dependency syntax, `targets`, `profiles`, `$reset`, `test`, `windows`, `nikmanifest`) → read `references/nik-yaml-patterns.md`
- Avoiding Delphi-vs.-FPC hallucinations, checking RTL sources, FPC `3.2.2`/`3.2.4`/`3.3.1` differences, and fixing `heaptrc` leaks → read `references/fpc-grounding.md`
- Exact flags for your locally installed binary → run `nik <command> --help`
- Complete online reference → `https://nikrun.dev/llms.txt` (`https://nikrun.dev/llms-full.txt`, `https://nikrun.dev/docs/reference/manifest.md`, `https://nikrun.dev/docs/reference/cli.md`)
