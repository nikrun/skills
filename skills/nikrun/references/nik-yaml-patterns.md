# `nik.yaml` Patterns & Manifest Reference

## 1. Document Roots (`program`, `library`, `package`)

Every `nik.yaml` (or `nik.yml`) defines **exactly one** top-level artifact root (`schemaVersion: 1` optional):

```yaml
program:
  name: my-app
  version: 0.1.0
  entry: src/main.pas
  toolchain:
    fpc: "3.2.4"          # Required on program & library (exact MAJOR.MINOR.PATCH)
  build:
    mode: objfpc
    longStrings: true
    unitPaths: [src]
```

- **`program`**: Executable binary (default output `.nik/bin/<name>`). Requires `entry` and `toolchain.fpc`.
- **`library`**: Shared library (`.dll` / `lib*.so` / `lib*.dylib`). Requires `entry` and `toolchain.fpc`. `pic: auto` enables `-Cg` on Unix.
- **`package`**: Reusable source unit collection. **Disallows** `entry`, `output`, and `windows`. `toolchain.fpc` is optional (consuming projects supply the compiler; `nik test` and `nik lsp` fall back when omitted).

---

## 2. Dependency Formats (`dependencies` / `test.dependencies`)

`nik` determines source kind from prefix and suffix — never invent registry names without a path or URL:

```yaml
dependencies:
  # 1. Local directory (compiled directly from disk; NOT written to nik.lock)
  my-utils: ../my-utils

  # 2. Local archive (.zip / .tar.gz / .tgz; hashed into nik.lock)
  local-bundle: ./vendor/bundle-1.0.0.zip

  # 3. Git repository (@<semver>, @<commit>, or @<branch>; pinned in nik.lock)
  lsp-protocol: https://github.com/nikrun/lsp-protocol@^0.2.0
  pinned-lib: https://codeberg.org/example/fpc-lib@4f025e77
  tracked-lib: https://github.com/nikrun/pascaline@main

  # 4. Remote archive (.zip / .tar.gz / .tgz; SHA-256 recorded in nik.lock)
  vendor-sdk: https://packages.example.com/pascal/vendor-sdk-2.1.0.zip

  # 5. Expanded mapping (monorepo subpath, legacy repo without nik.yaml, local override)
  monorepo-pkg:
    url: https://github.com/nikrun/cli
    version: ^0.1.0
    subpath: lsp-protocol

  legacy-lib:
    url: https://github.com/example/legacy-pascal
    version: ~1.4.0
    unitPaths: [Source, Source/Common]
    includePaths: [Source/Inc]

  # Transitive local override: replace remote URL across entire graph with local dir
  dev-override:
    url: https://github.com/nikrun/lsp-protocol
    path: ../lsp-protocol
```

Mapping keys: `url`, `path`, `version` / `rev` / `branch` (mutually exclusive), `subpath`, `sha256`, `unitPaths`, `includePaths`.

---

## 3. `targets`, `profiles` & `$reset`

Overlays merge over base settings in order: base -> matching `targets` -> active `profiles.<name>`.

- **`targets` selectors**: `windows` (`win64`), `unix` (`linux` + `darwin`), `linux`, `macos` (`darwin`), `x86_64`, `aarch64`, or `<cpu>-<os>` (e.g. `aarch64-win64`, `x86_64-linux`, `aarch64-darwin`).
- **`profiles` baselines**:
  - `debug` (default): `defines: [DEBUG]`, `debugInfo: dwarf2`, `assertions: true`, `checks: [range, overflow, io]`.
  - `release`: `defines: [RELEASE]`, `debugInfo: none`, `assertions: false`, `optimization: 2`, `smartLink: true`, `stripSymbols: true`.
  - Custom profiles (e.g. `ci`, `trunk`) inherit no built-in optimization/debug defaults and can override `toolchain.fpc` (e.g. `"3.3.1"`).
- **List merging & `$reset`**: List keys (`unitPaths`, `includePaths`, `defines`, `checks`, `fpcArgs`, etc.) **append** by default. Put `"$reset"` as the first item to replace the inherited list instead of appending:

```yaml
profiles:
  release:
    build:
      defines: ["$reset", RELEASE, NOLOG]
      optimization: 3
      warnings:
        asErrors: true
```

---

## 4. Common `build` Keys

| Key | Values / Example | Effect on `ppc*` |
| :--- | :--- | :--- |
| `mode` | `objfpc` (default), `delphi`, `delphiunicode`, `fpc` | `-M<mode>` |
| `modeSwitches` | `[advancedRecords, typeHelpers]` | `-M<switch>` |
| `longStrings` | `true` (default) / `false` | `-Sh` / `-Sh-` |
| `cOperators` | `true` / `false` | `-Sc` / `-Sc-` |
| `subsystem` | `console` (default) / `gui` (Win64 executables) | `-WG-` / `-WG` |
| `unitPaths` / `includePaths` | `[src, src/inc]` (`includePathsFromUnitPaths: true` by default) | `-Fu` / `-Fi` |
| `defines` / `undefines` | `[MY_FLAG]` | `-d` / `-u` |
| `debugInfo` | `none`, `lineinfo`, `dwarf2`, `dwarf3`, `external` | `-g-`, `-gl`, `-gw2`, `-gw3`, `-Xg` |
| `heaptrc` | `boolean` (`false` in builds, `true` in `test`) | `-gh -gl` |
| `checks` | `[range, overflow, io, stack, object]` / `[all]` / `[none]` | `-Cr`, `-Co`, `-Ci`, `-Ct`, `-CR` |
| `warnings` | `asErrors: true`, `hints: bool`, `notes: bool`, `suppress: [5024]` | `-Sew`, `-vh`, `-vn-`, `-vm...` |
| `optimization` | `0..4`, `none`, `default` (`2`) | `-O-`, `-O1`..`-O4` |
| `linkLibraries` / `linkerArgs` | `[pthread]` / `[-rpath, ...]` | `-k-l<lib>` / `-k<arg>` |
| `fpcArgs` | `[-vewnhi]` | Passed verbatim before entry |

---

## 5. `test` Overlay

`test:` configures how the generated test runner is built — **never** `test.entry` or `test.output` (both are rejected/non-existent).

```yaml
test:
  toolchain:
    fpc: "3.3.1"          # Optional compiler override for tests only
  build:
    unitPaths: [tests]
    defines: [UNIT_TESTING]
    heaptrc: true         # Default is already true; set false only if intentionally disabled
  dependencies:
    test-kit:
      path: ../test-kit
```

---

## 6. `windows` & Generated `nikmanifest` Unit

- For `program` and `library`, `nik` generates an in-cache unit `nikmanifest` exposing `ProjectKind`, `ProjectName`, `ProjectVersion`, `ProjectVersionMajor`/`Minor`/`Patch`/`Build`, `ProjectDescription`, `ProjectLicense`, `ProjectRepository`, `ProjectAuthors`, `BuildProfile`, `BuildTarget`, and `BuildFpcVersion`.
- Add `uses nikmanifest;` in your program to read version constants (overridable per build with `--build-version`) and to link Windows icons/resources (`windows:` is ignored on Linux/macOS):

```yaml
  windows:
    icon: assets/app.ico
    info:
      company: Example GmbH
      copyright: "Copyright (c) 2026 Example GmbH"
    manifest:
      dpiAwareness: perMonitorV2
      utf8: true
```
