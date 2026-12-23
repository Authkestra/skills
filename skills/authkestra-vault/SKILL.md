---
name: authkestra-vault
description: Use when auditing a repository or AI agent config (.env, .mcp.json, claude_desktop_config.json, .claude/settings.json) for exposed secrets, migrating plaintext credentials into the OS keyring, or launching apps and MCP servers with akv run so raw secrets stay off disk and out of LLM context.
---

# Local Secret Scanning & Keyring Runner (`akv` / Authkestra Vault)

Targets `akv` (**Authkestra Vault**) **`v0.1.2`** (<https://github.com/Authkestra/vault>).

`akv` scans local repositories and AI agent configs for exposed credentials, stores secrets in the OS keyring (Secret Service on Linux, Keychain on macOS, Credential Manager on Windows), and resolves keyring references in memory when launching child processes.

**Security invariant:** Raw secret values never enter SQLite (`<data_local_dir>/authkestra-vault/vault.db`), logs, error messages, or keyring migration diffs. Metadata tables (`findings_state` and `vault_secrets`) store fingerprints and metadata only. The desktop app makes no outbound network requests and has no telemetry or cloud sync.

## 1. Installation

Download prebuilt CLI archives or desktop bundles (`.deb`, `.rpm`, `.AppImage`, `.dmg`, `.msi`, `.exe`) from <https://github.com/Authkestra/vault/releases> and verify against `SHA256SUMS.txt`:

```sh
# Linux (replace filename with downloaded archive)
grep -E "  akv_0\.1\.2_amd64\.deb$" SHA256SUMS.txt | sha256sum -c -
# macOS
grep -E "  akv-v0\.1\.2-aarch64-apple-darwin\.tar\.gz$" SHA256SUMS.txt | shasum -a 256 -c -
```

Or build the CLI from source (Rust `1.89+`):

```sh
cargo install --path crates/akv-cli --locked
```

## 2. Core CLI Workflows

```sh
# Scan directories (defaults to `.`) and print severity, location, rule ID, Git status, and masked preview
akv scan ~/projects/my-app

# Store a secret in the OS keyring from a hidden prompt or piped stdin
akv set OPENAI_API_KEY
akv set STRIPE_KEY --service custom

# Delete an OS keyring entry (default service: `akv`)
akv delete OPENAI_API_KEY
akv delete STRIPE_KEY --service custom

# Load ./.env (or --env-file), resolve keyring references in memory, and spawn child process
akv run -- npm run dev
akv run --env-file .env.local -- python app.py
```

## 3. Keyring URI Contract

Replace plaintext assignments in `.env` files with URI references:

```dotenv
OPENAI_API_KEY=keyring://akv/OPENAI_API_KEY
STRIPE_KEY=akv://custom/STRIPE_KEY
```

- Supported schemes: `keyring://<service>/<account>` and `akv://<service>/<account>`.
- Default service name: `akv`.
- Precedence: `akv run` loads `./.env` (or `--env-file`) over the current process environment and resolves references in memory for the child process only.
- Fail-fast without leaking values: missing entries exit before launch with variable name, service, and account; malformed URIs report variable name and expected format. Neither error prints resolved secret values.

## 4. Common Traps & Operational Rules

- **`.mcp.json` vs `.env`:** `akv scan` detects plaintext secrets in both `.env` and agent configs (`.mcp.json`, `claude_desktop_config.json`, `.claude/settings.json`), while `akv run` resolves `keyring://` / `akv://` references from `.env` (or `--env-file`) into child process environment variables rather than rewriting `.mcp.json` directly.
- **`.bak` backups retain plaintext:** Desktop migration ("Move to OS keyring") writes a `.bak` backup of the original file before replacing the assignment with `keyring://akv/<account>`. Delete the `.bak` file or move it outside the repository after verifying the migration, especially before committing.
- **`akv delete` only removes the keyring entry:** It does not delete the matching row in the desktop app's SQLite `vault_secrets` metadata table. Delete from the desktop **Vault** tab to remove both.
- **Private key files are scan-only:** `akv scan` flags SSH/private key files, but keyring migration excludes them intentionally.
- **Scan scope and severity:** Unignored or Git-tracked `.env` files are elevated to High severity. Scans cover `.env`, `.mcp.json`, `claude_desktop_config.json`, `.claude/settings.json`, AWS credentials, SSH private keys, and structured configs while skipping binary files, files over 1 MiB, and build/cache/dependency directories (`.git`, `node_modules`, `target`, `.next`, `dist`, `build`, `__pycache__`, `.venv`, etc.).
