<p align="left">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://nikrun.dev/brand/nikrun-lockup-dark-mono.svg">
    <img alt="Nikrun" src="https://nikrun.dev/brand/nikrun-lockup-light.svg" height="52">
  </picture>
</p>

# Nikrun Agent Skills

[![License: GPL-3.0-or-later](https://img.shields.io/badge/license-GPL--3.0--or--later-blue.svg)](./LICENSE)
[![Website: nikrun.dev](https://img.shields.io/badge/website-nikrun.dev-0b0e14)](https://nikrun.dev)

> **Official Agent Skills for the Nikrun toolchain — teaching AI coding agents how to use the `nik` CLI, `nik mcp`, `nik inspect`, the portable Free Pascal SDK, `nik.yaml`, packages, and tests.**

[nikrun.dev](https://nikrun.dev) · [CLI](https://github.com/nikrun/cli) · [SDKs](https://github.com/nikrun/sdk) · [VS Code Extension](https://github.com/nikrun/vscode) · [GitHub Action](https://github.com/nikrun/github-setup) · [Website](https://github.com/nikrun/web) · [Examples](https://github.com/nikrun/examples)

---

## Available Skills

| Skill | Path | Purpose |
| :--- | :--- | :--- |
| **`nikrun`** | [`skills/nikrun/SKILL.md`](./skills/nikrun/SKILL.md) | Workflows, `nik mcp` / `nik inspect` usage, `--json` conventions, `nik.yaml` / `nik.lock` patterns, and Free Pascal API grounding for the `nik` CLI ecosystem. |

---

## Installation

Install via the open Agent Skills CLI:

```bash
npx skills add nikrun/skills
```

Or install manually by copying [`skills/nikrun/`](./skills/nikrun) into your agent or repository skills directory (for example `.agents/skills/nikrun/` or `.claude/skills/nikrun/`).

---

## Companion Documentation

`nikrun/skills` and [`nikrun.dev/llms.txt`](https://nikrun.dev/llms.txt) serve complementary roles:

- **`nikrun/skills` (this repository):** Compact, offline-ready operational instructions, CLI and `nik mcp` rules (`--json`, `nik inspect`, declarative dependencies, no raw `fpc`), and Free Pascal API-grounding workflows kept intentionally token-light.
- **[`nikrun.dev/llms.txt`](https://nikrun.dev/llms.txt) & [`llms-full.txt`](https://nikrun.dev/llms-full.txt):** Auto-generated, complete reference documentation for every `nik` command, `nik.yaml` field, and environment variable when fetching online docs.

---

## License

Copyright (c) 2026 The Nikrun Contributors.

Licensed under the **GNU General Public License v3.0 or later** (`GPL-3.0-or-later`) — see [LICENSE](./LICENSE).
