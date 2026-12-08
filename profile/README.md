# CronAI Labs

**Intelligence, scheduled.** For humans who think ahead. For agents that work ahead.

Open-source tools from [CronAI](https://www.cronai.de), a founder-led software company in Munich. Each one keeps the person who designed a system able to see what it actually did.

## Projects

| Project | What it does | Release |
|---|---|---|
| [VaultOre](https://github.com/cronai-labs/vaultore) | A Markdown-native workflow engine for Obsidian. Workflows are notes; they declare their permissions, run in containers, and write results back into the vault. | [![release](https://img.shields.io/github/v/release/cronai-labs/vaultore?sort=semver&label=)](https://github.com/cronai-labs/vaultore/releases/latest) · in Obsidian's community plugins |
| [Ore](https://github.com/cronai-labs/ore-spec) | A format for executable notes: Markdown files whose cells run, in order, and write their results back into the note. VaultOre implements it. Specification, CC BY 4.0. | [![release](https://img.shields.io/github/v/release/cronai-labs/ore-spec?sort=semver&label=)](https://github.com/cronai-labs/ore-spec/releases/latest) |
| [OKF Vault Kit](https://github.com/cronai-labs/okf-vault-kit) | An Obsidian vault that is also an Open Knowledge Format bundle, with on-device search and a local model that reads and edits the vault over MCP. | [![release](https://img.shields.io/github/v/release/cronai-labs/okf-vault-kit?sort=semver&label=)](https://github.com/cronai-labs/okf-vault-kit/releases/latest) |
| [schriftsatz](https://github.com/cronai-labs/schriftsatz) | Markdown to print-ready PDF, tagged PDF/A or PDF/UA. | [![release](https://img.shields.io/github/v/release/cronai-labs/schriftsatz?sort=semver&label=)](https://github.com/cronai-labs/schriftsatz/releases/latest) · `brew install cronai-labs/tap/schriftsatz` |

## What they have in common

- **Plain text is the source.** Workflows, knowledge and documents are Markdown files you can read, diff and keep.
- **Declared before it runs.** An Ore workflow states what its cells may do (reach the network, read the vault, write to it) before anything runs, and the runner holds it to that.
- **What ran stays visible.** Results come back into the note they came from, with a record of every run beside them.
- **Your machine by default.** OKF Vault Kit's search and its model run locally unless you choose otherwise.

## Install

Command-line tools install from our [Homebrew tap](https://github.com/cronai-labs/homebrew-tap) by their full name, for example `brew install cronai-labs/tap/schriftsatz`.

## Security

Please report vulnerabilities privately: see [SECURITY.md](https://github.com/cronai-labs/.github/blob/main/SECURITY.md).
