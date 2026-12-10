---
title: What is stored
summary: The account, the key's hash, the usage rows, the answers a repeat is served from — and the export and deletion that answer a right of access.
updatedAt: 2026-12-10
order: 3
---

A request is not stored as a prompt. The answer is, because a repeat is
served from it; the numbers are, because the bill is computed from them. This
page is the complete list, so "what do you keep" has one answer instead of a
guess.

## The rows

| What | Holds | Kept until |
|---|---|---|
| the account | the email and a password hash | you delete the account |
| the key | a hash of the key, never the key | you rotate or delete |
| usage rows | model, provider, three token counts, cost, time | you delete the account |
| transactions | the ledger: charge, top-up, adjustment, balance after | you delete the account |
| orders and receipts | a payment, its VAT, and its state | you delete the account |
| the answer cache | the answer body of a completed request, keyed by a hash of the request | its TTL, or a version bump |
| failures | the request id, the class, the status, the model, the route, the client, a detail line | the account's life |
| idempotency rows | the `Idempotency-Key` and the hash of the request it named | the retry window |

**The prompt is not stored.** The answer cache is keyed by a *hash* of the
whole request — key, model, injected system prompt, body — so a cache hit can
be recognised without keeping the text that produced it.

**The answer is stored.** A cache entry is the answer body, which is the
thing you were served. It is the reason a repeat answers in a millisecond,
and it is the one row that contains model output.

## The export

`GET /dashboard/export` answers the account's own data as one file, generated
from the rows on the request: the profile, the key's non-secret fields, the
usage, the transactions and the receipts. It is the answer to a right of
access, and it needs the session — not the API key.

## Deleting the account

The settings page deletes the account in one transaction: the user, the key,
the usage, the receipts, the orders, the pending bills, the cached answers,
the audit rows and the idempotency records go together, and the session ends.

That is deliberate. A partial delete leaves a session for a user that no
longer exists and a cache that answers a deleted account, which is how a
"deleted" account keeps being one.

:::callout{tone=info}
A deleted account's keys stop working at the same moment: the key row is part
of the same transaction, so there is no window where a deleted account still
has a live credential.
:::

## What is never kept

- No request body, so no prompt text.
- No response headers from the upstream, and no upstream credential.
- No payment card: the card is Stripe's, and the account holds the payment's
  state, not the number.
- No analytics pixel, no third-party script on the docs or the site, and no
  session recording.
