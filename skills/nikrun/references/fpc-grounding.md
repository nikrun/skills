# Free Pascal Grounding & Anti-Hallucination Guide

Use this reference whenever writing or debugging Object Pascal code in a Nikrun project.

---

## 1. Always Verify Real Compiler & Package Sources

Do not rely on memory of Delphi or arbitrary Free Pascal versions. Every Nikrun Compiler component (`~/.nikrun/sdk/compilers/<id>/`) ships full source code for its RTL and standard packages (`fcl-*`, etc.).

1. **Prefer `nik mcp` or `nik inspect` for token-light API lookup:**
   - If the `nik` MCP server (`nik mcp`) is connected, use `inspect_unit`, `lookup_symbol`, and `inspect_outline` to get exact declarations, `uses` lists, and PasDoc comments without reading entire source files.
   - Via CLI (stateless, no build or download):
     ```bash
     nik inspect outline src/app.pas --interface-only --json
     nik inspect unit fpjson --no-source --outline --json
     nik inspect symbol FormatDateTime --scope sdk --exact --json
     ```
2. **Find the project's pinned Free Pascal version:**
   ```bash
   nik inspect manifest --json
   ```
3. **Locate the Compiler root on disk (direct-file fallback):**
   ```bash
   nik sdk info <fpcVersion> --json
   ```
   Read `installPath` (also returned as `toolchain.installPath` by `nik build --json`).
   - RTL sources: `<installPath>/source/rtl/` (common units in `objpas/`, `inc/`, OS-specific in `win/`, `linux/`, `darwin/`, `unix/`)
   - Standard packages: `<installPath>/source/packages/` (e.g. `fcl-json/`, `fcl-web/`, `fcl-process/`, `fcl-fpcunit/`, `regexpr/`)
4. **Locate resolved project dependencies:**
   ```bash
   nik pkg list --json            # or add --test for test.dependencies
   ```
   Inspect each dependency's local/cached directory directly to verify exported unit names and signatures.

---

## 2. Respect the Pinned Compiler Version (`toolchain.fpc`)

| Feature | FPC `3.2.2` / `3.2.4` | FPC `3.3.1` (trunk) |
| :--- | :--- | :--- |
| Anonymous functions & closures | **Not supported** | Supported (`{$modeswitch functionreferences}`, `{$modeswitch anonymousfunctions}`) |
| Inline `var` inside `begin..end` (Delphi 10.3+) | **Not supported** | **Not supported** (declare locals in `var` section) |
| Type inference on inline `for var X in ...` | **Not supported** | **Not supported** |
| `advancedRecords` / `typeHelpers` | Supported (`modeSwitches`) | Supported |
| Generic routines & classes | Supported (`generic`/`specialize` in `objfpc`) | Supported |

Always check `toolchain.fpc` in `nik.yaml` (or `nik inspect manifest --json`) before using `3.3.1`-only syntax.

---

## 3. `{$mode objfpc}` (Default) vs. `{$mode delphi}`

Nikrun defaults to `build.mode: objfpc` and `build.longStrings: true` (`{$H+}`). Key differences if your prior examples use Delphi style:

- **Procedural / method pointers require `@`:**
  - `objfpc`: `Handler := @MyCallback;`
  - `delphi`: `Handler := MyCallback;`
- **Generics require explicit keywords:**
  - `objfpc`: `type TIntList = specialize TFPGList<Integer>;`
  - `delphi`: `type TIntList = TList<Integer>;`
- **Function `Result` and `Exit(Value)`:** Both work in `{$mode objfpc}{$H+}`.
- **UTF-8 strings:** `{$H+}` makes `string` = `AnsiString` (not UTF-16 `UnicodeString`).

---

## 4. Common Delphi-to-FPC Unit Substitutions

Standalone Free Pascal Compilers do **not** contain Delphi-only units:

| Hallucinated Delphi Unit | Use in Free Pascal (`source/packages/`) |
| :--- | :--- |
| `System.JSON` | `fpjson`, `jsonparser` (`fcl-json`) |
| `System.Net.HttpClient` | `fphttpclient`, `opensslsockets` (`fcl-web`) |
| `System.IOUtils` | `SysUtils`, `Classes`, `FileUtil` / standard `FindFirst` |
| `System.Threading` | `Classes` (`TThread`) — note Unix multithreading requires `{$IFDEF UNIX}cthreads,{$ENDIF}` first in `program` `uses` |
| `System.Generics.Collections` | `Generics.Collections` (`rtl-generics` in `source/packages/rtl-generics`) or `fgl` |
| `System.RegularExpressions` | `RegExpr` (`regexpr`) |
| `System.Hash` | `sha1`, `md5`, `hmac` (`hash`) |

Verify exact unit names and method signatures in `<installPath>/source/packages/` before using them.

---

## 5. Auto-Discovered `fpcunit` Tests & `heaptrc` Memory Leaks

- **File naming:** Name test units `*.test.pas`, `*_test.pas`, `*.test.pp`, or `*_test.pp` inside `entry`'s directory or resolved `unitPaths` / `test.build.unitPaths`. The `unit` header name must match the filename.
- **Registration:** Inherit from `TTestCase` (`fpcunit`, `testregistry`) and call `RegisterTest(TMyTests);` in `initialization`.
- **Discover before running:** `nik test --list --json` reports discovered IDs and emits `warnings[]` if a test unit lacks `RegisterTest`.
- **Memory leaks fail `nik test`:** `test.build.heaptrc` is `true` by default. Any unfreed heap block sets `exitCode: 1` and `leaks.unfreedBlocks > 0` even if all assertions pass.
  - Always free `TJSONData`, `TStringList`, `TStream`, and custom objects with `try ... finally Obj.Free; end;`.
  - When a test only fails due to leaks, narrow down with `nik test "<Unit>.<Class>.<Method>" --json` (or run temporarily with `-v` to inspect raw `heaptrc` block counts/output).
