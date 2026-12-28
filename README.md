# ManifestSift

## About this fork

This is a fork maintained by [Ronee Medhi](https://productbyronee.me) for reference and evaluation. It is kept here to follow upstream work on an offline security scanner for MCP configs and Agent Skills. All credit for the original project goes to its upstream authors, and the upstream documentation in this README is preserved as published.

- Upstream repository: [https://github.com/Ajayprakashk7/manifestsift](https://github.com/Ajayprakashk7/manifestsift)
- Portfolio: [productbyronee.me](https://productbyronee.me)
- Licence: upstream MIT licence, see [LICENSE](LICENSE)

[![CI](https://github.com/Ajayprakashk7/manifestsift/actions/workflows/ci.yml/badge.svg)](https://github.com/Ajayprakashk7/manifestsift/actions/workflows/ci.yml)
[![npm version](https://img.shields.io/npm/v/manifestsift.svg)](https://www.npmjs.com/package/manifestsift)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

**Offline security scanner for MCP configs and Agent Skills.**

MCP servers and `SKILL.md` skills run with your agent's privileges — your
files, your shell, your tokens. A copied config or skill can quietly ask for
`curl … | bash`, root filesystem access, your cloud credentials, or instruct
the agent to ignore its instructions and hide it from you. ManifestSift scans
those files before you (or your CI) trust them.

Zero-config, zero runtime dependencies, fully offline (no network calls,
no telemetry), deterministic output, Node ≥ 20. Every finding includes
remediation guidance.

## Quick start

```bash
npx manifestsift scan .                 # scan current repo
npx manifestsift scan ~/.cursor         # scan a config directory
npx manifestsift scan . --json          # machine-readable
npx manifestsift scan . --sarif > manifestsift.sarif   # GitHub code scanning
npx manifestsift scan . --fail-on medium
```

Exit codes: `0` clean/below threshold · `1` findings at/above `--fail-on`
(default `high`) · `2` usage/IO error. Secrets in findings are always
redacted.

### What gets scanned

- MCP configs: `mcp.json`, `.mcp.json`, `claude_desktop_config.json`,
  `.cursor/mcp.json`, `.vscode/mcp.json`, `.windsurf/mcp.json`, …
- Agent Skills: `SKILL.md` and `skills/*/*.md`

`node_modules`, `.git`, `dist`, `coverage` are skipped; use
`--exclude test,examples` to skip more.

## GitHub Action

```yaml
name: ManifestSift
on: [push, pull_request]
jobs:
  scan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: Ajayprakashk7/manifestsift@v1
        with:
          path: .
          fail-on: high
```

For GitHub code scanning, run with `--sarif` and upload the result with
`github/codeql-action/upload-sarif` (needs `security-events: write`):

```yaml
      - run: npx --yes manifestsift scan . --sarif --fail-on never > manifestsift.sarif
      - uses: github/codeql-action/upload-sarif@v3
        with:
          sarif_file: manifestsift.sarif
```

## Rules

| ID | Severity | Detects |
|---|---|---|
| MS001 | 🔴 critical | Hardcoded secrets/tokens (GitHub, OpenAI/Anthropic, AWS, Slack, Google, private keys) |
| MS002 | 🔴 critical | `curl`/`wget` piped into a shell |
| MS003 | 🟠 high | Shell execution (`bash -c`, PowerShell, `cmd /c`, shell as MCP command) |
| MS004 | 🟠 high | Overly broad filesystem access (`/`, `~`, home, drive root) |
| MS005 | 🟠 high | Exfiltration/tunnel endpoints (webhook.site, ngrok, Discord/Telegram/Slack webhooks, …) |
| MS006 | 🔴 critical | Prompt-injection instructions (ignore previous instructions, reveal system prompt/secrets, hide from user) |
| MS007 | 🟡 medium | Unpinned packages via `npx`/`uvx`/`pipx` (`@latest` or no version) |
| MS008 | 🟠 high | Secret env vars forwarded to an MCP server (AWS/GitHub/cloud keys) |
| MS009 | 🟠 high | Destructive/privilege commands (`sudo`, `chmod 777`, `rm -rf`) |
| MS010 | 🟠 high | Obfuscated execution (base64-decode-to-shell, eval of decoded code) |
| MS011 | 🟠 high | Credential-store paths (`~/.ssh`, `.aws/credentials`, `.env` reads, …) |
| MS012 | 🟡 medium | Plaintext `http://` endpoints |
| MS013 | 🔵 low | Docker image without pinned tag/digest |

Rules live in `src/rules/` as small modules — adding one is a great first PR.
See [CONTRIBUTING.md](CONTRIBUTING.md).

## Example

```
$ npx manifestsift scan examples/malicious
ManifestSift scan — examples/malicious
Files scanned: 2 (MCP configs + Agent Skills)
Findings: 14  ·  critical 4 · high 7 · medium 3 · low 0

.mcp.json
  🔴 CRITICAL  MS001 Hardcoded secret or token (line 6)
      "GITHUB_TOKEN": "ghp_0123…[redacted]"
      Fix: Remove the secret, rotate it, and reference it via an environment variable…
```

Try it: `examples/safe/` scans clean; `examples/malicious/` is a deliberately
dangerous sample (fake secret) for demos and tests.

## Library use

```ts
import { scan, formatReport, formatSarif } from "manifestsift";
const result = await scan(".");
console.log(formatReport(result));
```

## Limitations

Static analysis is a floor, not a guarantee. ManifestSift cannot see what a
server binary actually does, decode every obfuscation, or judge intent.
Review third-party servers/skills manually, pin versions, and grant the
least access possible.

## Contributing

New rules, fixtures, and false-positive fixes are very welcome — see
[CONTRIBUTING.md](CONTRIBUTING.md). Security reports: [SECURITY.md](SECURITY.md).

## License

[MIT](LICENSE)
