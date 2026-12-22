# Weilliptic Claude Code Plugin for Linux

Claude Code plugin that audits AI-assisted code changes on Weilchain. Automatically records every file edit, prompt and commit as a receipt, giving tamper-proof provenance for AI-generated code. This is the Linux build, for Linux machines and **WSL on Windows**, on x86_64 and arm64; on macOS use [`claude-code-hooks`](https://github.com/weilliptic-public/claude-code-hooks), on Windows [`claude-code-hooks-windows`](https://github.com/weilliptic-public/claude-code-hooks-windows).

## Setup

### Prerequisites

- Linux on x86_64 or arm64 (any distribution: the hooks are static binaries), or WSL 2 on Windows
- [Claude Code](https://claude.ai/code) installed on that machine (in WSL, inside WSL)
- `git`
- Your Weilliptic wallet, exported from the browser extension as `wallet.wc`

**Where the wallet goes:** the plugin looks for `wallet.wc` in your Downloads folder (`~/Downloads`, or the one your desktop names, such as `~/Téléchargements`). **In WSL** it also finds it in your **Windows** Downloads folder, where the browser on Windows saves it, so there is nothing to copy. To keep the wallet somewhere else, either link it into Downloads (`ln -s /path/to/wallet.wc ~/Downloads/wallet.wc`) or set `WEILLIPTIC_ACCOUNT_FILE` in `~/.bashrc` or `~/.profile`. The link works everywhere; the variable doesn't reach Claude Code in VS Code on WSL.

### Install

The plugin is listed in the Weilliptic marketplace for Claude Code ([`claude-plugins-marketplace`](https://github.com/weilliptic-public/claude-plugins-marketplace)), next to the macOS and Windows ones:

```bash
claude plugin marketplace add weilliptic-public/claude-plugins-marketplace
claude plugin install weilliptic-receipts-linux@weilliptic-marketplace
```

Or in Claude Code: `/plugin`, then the `weilliptic-marketplace` marketplace, then **weilliptic-receipts-linux**.

Restart Claude Code. The first session in a repository installs the git hooks (`post-commit` and `reference-transaction`). The hooks keep their local ledger in `.weilliptic/` in the project; add `.weilliptic/` to the project's `.gitignore`.

**VS Code Remote (WSL, SSH):** VS Code runs Claude Code on the remote side, so install the plugin there (in the WSL or SSH terminal).

### Update

```bash
claude plugin marketplace update weilliptic-marketplace
claude plugin update weilliptic-receipts-linux@weilliptic-marketplace
```

### Remove

```bash
claude plugin uninstall weilliptic-receipts-linux@weilliptic-marketplace
```

## What it does

| Hook | Trigger | Purpose |
|---|---|---|
| `pretooluse-hook` | Every Write/Edit/Update/MultiEdit/Bash/MCP tool use (pre) | Checks token balance / audit quota before allowing the tool |
| `audit-hook` | Every Write/Edit/Update/MultiEdit/Bash/MCP tool use (post) | Records each file edit as a blockchain receipt and debits tokens |
| `user-prompt-submit-hook` | Prompt submitted | Records the prompt for the turn's receipts |
| `stop-hook` | End of turn | Debits the turn's LLM calls and links the prompt to its receipts |
| `session-start-hook` | Session start | Installs the git hooks in the project |
| `session-end-hook` | Session end | Session cleanup |
| `git-commit-hook` | Git post-commit | Persists the receipt ledger on commit |

The hooks are in `bin/x86_64/` and `bin/aarch64/`; each machine runs the ones for its processor. `bin/<arch>/SHA256SUMS.txt` lists their SHA-256. Hook logs: `/tmp/audit-hook.log`, `/tmp/stop-hook.log`.

## View Receipts

[Codensics](https://codensics.weilliptic.ai) lets you load any GitHub repository and view the audit receipts for each commit: who changed what, when, and with which AI session.

## License

MIT
