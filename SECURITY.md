# Security

Plixt holds account credentials, API keys, balances and usage. The rules below
are the ones the code and the deploy enforce.

## Secrets

- Secrets live in `/opt/plixt/.env`, owned by root and mode `0600`. They are
  never in the repository, a page, a log line or an error response.
- Required secrets are the admin token, the session secret, the database path
  and the payment credentials. The service refuses to boot when a required
  value is missing or still a placeholder.
- Model-host credentials are read from the environment at boot. Their names
  and values are operator detail and are never returned to a caller.
- A model-host error body is never relayed. The caller gets a Plixt error
  class and a request id; the internal detail goes to the journal and the
  failure row.

## Customer keys and passwords

- An API key is shown once and stored as a SHA-256 hash. A lost key is rotated,
  not recovered.
- A password is sent over HTTPS and stored as a salted Argon2id hash. It is
  never written to the database in readable form.
- A session is a random 32-character token in an `HttpOnly`, `Lax` cookie. The
  database stores its SHA-256, and it expires after seven days.
- A password change signs out every other session. A cross-site POST that
  relies on the cookie is refused by the same-origin check.
- Sign-in is rate-limited per address. A successful sign-in clears the count.

## Data

- Prompt text is not stored. A request is stored as a SHA-256 hash.
- A completed answer is kept for up to 7 days. Usage rows live 24 months,
  request audit and failure rows 30 days, and backups up to 14 days.
- The privacy policy is the retention contract. A change to a janitor changes
  the policy in the same commit.
- A data export contains the account's own rows and no model-host credential,
  no internal route and no other customer's data.

## The application boundary

- `api.plixt.ai` serves the API only. The marketing host and the console host
  are separate surfaces.
- The API origin serves no HTML, so a page cannot be cached as an API answer.
- Admin routes need the admin token. Customer routes need a Plixt key or a
  session, and a key's model list is enforced on every request.
- The public catalog carries no prices. The live price sheet needs a key.
- The Content Security Policy allows scripts from this origin only. No inline
  script runs on a marketing page.

## Operations

- A deploy takes a consistent SQLite backup before it swaps the binary, then
  probes health. A failed probe restores the previous binary.
- Nightly backups are kept for 14 days and checked with
  `PRAGMA integrity_check`.
- The service runs as an unprivileged user with `LimitNOFILE=65536`.
- The release gate is the only path to a binary. It runs the copy checks, the
  route map, formatting, clippy, tests, the docs build and the end-to-end
  suites.

## Reporting

Email `hello@plixt.ai` with the request id, the status and the time. Do not
include a key, a password or another customer's data.