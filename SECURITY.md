# Plixt secrets management

## Where secrets live

Upstream provider API keys (ZAI_API_KEY, CROF_API_KEY, OLLAMA_API_KEY,
NOVITA_API_KEY, FEATHERLESS_API_KEY, DEEPSEEK_API_KEY, BASETEN_API_KEY) live
in a dedicated secrets file, separate from the general `.env`:

- Default path: `/opt/plixt/secrets.env`
- Override: `PLIXT_SECRETS_FILE=/path/to/secrets.env`

The general `.env` carries non-secret config (PORT, DATABASE_URL, OAuth
client IDs, Stripe webhook secrets). Upstream provider keys live ONLY in the
secrets file in production.

## File permissions (enforced, fail-closed)

The secrets file MUST be mode `0600`, owned by the `plixt` user. On boot,
`load_secrets_file()` checks the mode; if group or other has ANY access
(mode & 0o077 != 0), Plixt refuses to boot and prints:

```
FATAL: secrets file /opt/plixt/secrets.env is mode 0644 — must be 0600 (owner-only).
       Refusing to boot to avoid leaking upstream API keys.
       Fix with: chmod 600 /opt/plixt/secrets.env && chown plixt:plixt /opt/plixt/secrets.env
```

This catches the common accidents: `chmod 644` during a support session, a
container image layer baking the file in, a backup job that reads it. A single
filesystem read of this file leaks every upstream key at once — the perms
gate is the floor under that.

Set up on a fresh deploy:

```bash
sudo install -m 600 -o plixt -g plixt /dev/null /opt/plixt/secrets.env
sudo nano /opt/plixt/secrets.env   # paste keys
sudo systemctl restart plixt
```

## Rotation

Per-provider, independent (rotating one key does not affect others):

1. Generate a new key at the provider's dashboard.
2. Append the new `PROVIDER_API_KEY=...` to `/opt/plixt/secrets.env`
   (replacing the old line).
3. `sudo systemctl restart plixt` — the startup live-probe verifies the new
   key serves each (model, provider) pair and marks any still-broken pair
   unhealthy for 60s, re-probing until it recovers.

There is no hot-reload: a restart is required. The graceful-shutdown drain
(20s) bounds the user-visible disruption.

## Per-key isolation (application level)

Each provider's key is read via its own `api_key_env` indirection
(`ProviderConfig.api_key_env` → `std::env::var(...)`). The keys are never
logged, never returned in error responses (punch-list A sanitizes upstream
errors), and never included in the `/v1/models` or `/v1/pricing` responses.
The `request_audit` table stores provider IDs and error strings — if an
upstream error body echoes a key fragment, it lands in the audit's
`attempts[].error` field (admin-only, no public endpoint exposes it); punch-
list A ensures the user never sees it.

## What is NOT covered here (infrastructure, not application)

- **Encryption at rest** (LUKS, file-system encryption): deploy on an
  encrypted volume. The 0600 perms gate protects against accidental
  read; encryption-at-rest protects against physical disk theft.
- **Secrets manager** (Vault, sops, AWS Secrets Manager): for multi-host
  HA, a real secrets manager replaces the file. For one binary on Hemma,
  the 0600 file is the pragmatic floor.
- **Per-user-key upstream keys**: each Plixt user does not get their own
  upstream key — Plixt is a shared-key proxy by design (the arbitrage).
  Per-user isolation is at the Plixt API-key level (rate limiting, model
  scoping, balance), not the upstream-key level.
