---
title: What is stored
summary: The account, the key hash and the usage rows, with the retention window for each, plus the export and deletion that answer a right of access.
updatedAt: 2026-12-14
order: 3
---

Nothing that was asked or answered is stored. The usage numbers are stored
because the bill is computed from them, and the windows below are the windows
the privacy policy prints: one list, the same numbers in both.

## The rows

| What | Holds | Kept for |
|---|---|---|
| the account | the email and a password hash | until you delete the account |
| the key | a hash of the key, never the key | until you revoke or replace it, or delete the account |
| the processing agreement acceptance | the agreement version, per key, and when it was accepted | until the key is revoked or replaced, or the account is deleted |
| usage rows | the model, the model host that served it, three token counts, cost, time | up to 24 months |
| transactions | the ledger: charge, top-up, adjustment, balance after | until you delete the account |
| orders | a payment order, its VAT and its state | until you delete the account |
| a credited payment | the payment id, key id, amount and VAT charged | up to 7 years; the buyer's VAT number is erased when you delete the account |
| request audit rows | the request id, the outcome, the token counts, the attempts | 30 days |
| failure rows | the request id, the class, the status, the model, the route, the client, a detail line | 30 days |
| a page report and a JavaScript error | the page path, the loading metrics, a failed request, the link followed, the client family, the viewport band and the referrer class; an error message truncated to 300 characters and redacted | 90 days |
| the counts behind a page report | one bucket per request, hour and page | 400 days |
| session rows | a hash of the session token | 24 hours after sign-in, or 30 days when "keep me signed in" was chosen, or until you delete the account |
| password-reset rows | the account id and a hash of the reset token | 30 minutes, or until you delete the account |
| an email-verification link | the account id and a hash of the token | 24 hours, until the link is used, or until you delete the account |
| the terms acceptance | the terms version and when it was accepted | until you delete the account |
| administrator actions | the key id, action, amount and reference | until you delete the account, or up to 7 years for an account that remains |
| support tickets | the address, the subject, the message and the answer | until you delete the account |
| backups | a nightly copy of the database | up to 14 days |

**Nothing asked or answered is stored.** A request exists for the length of
its response and no longer: no text, no hash of the text, and no row that
names it. The usage row keeps the model and the token counts, and the audit
row keeps the outcome, the attempts and the cost.

## Zero retention

Zero retention is how every key works, so there is no setting for it and no
route that changes it. Nothing a key sends is written, and there is nothing to
delete on a schedule.

The usage row, the request audit row and the failure row are still written,
because the bill and the outcome are what the customer and the tax record
keep: they hold the model, the token counts, the rate, the outcome and the
attempts, never the prompt, never the text of an answer and never a hash of
either.

The model host keeps nothing of the request or the answer after the request
ends. A repeat of the same request reaches a model again, and a retry with
the same `Idempotency-Key` does too, because nothing is stored — the same on
every key.

## The export

`GET /console/export` answers the account data export as one file,
generated from the rows on the request: the account, the sign-in identities,
the key ids, the billing profile, the terms acceptance, each key's
processing agreement acceptance with its date and version, the
verification link's timestamps, the usage, the transactions, the payment
records, the orders and the support tickets. It is the answer to a right of
access for those rows, and it needs the session, not the API key. The
verification token itself is never in the file.

A request audit row, a failure row and a backup are not in the export: each
is deleted by the retention window above, and deleting the account removes it
sooner.

## Deleting the account

The settings page deletes the account in one transaction: the user, every key (with its processing
agreement acceptance), the usage, the ledger transactions, the orders, the
pending bills, the audit rows, the failure rows, the terms-acceptance rows,
the email-verification rows, the administrator actions and the
password-reset links go together, and the session ends. A credited payment row is not deleted: it remains as the
bookkeeping record, with the buyer's VAT number erased in the same transaction.

That is deliberate. A partial delete leaves a session for a user that no
longer exists, which is how a "deleted" account keeps being one. The kept payment id and amount answer a Stripe retry,
a refund or a chargeback without retaining the buyer's VAT number.

:::callout{tone=info}
A deleted account's keys stop working at the same moment: the key row is part
of the same transaction, so there is no window where a deleted account still
has a live credential.
:::

## What is never kept

- No request body, so no prompt text.
- No response headers from a model host, and no host credential.
- No payment card: the card is Stripe's, and the account holds the payment's
  state, not the number.
- No analytics pixel, no third-party script on the docs or the site, and no
  session recording.
