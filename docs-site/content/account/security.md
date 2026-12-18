---
title: Security
summary: Keys are stored as hashes, the documents never leave the origin unencrypted, and a request carries one reference that joins the answer to the row.
updatedAt: 2026-12-11
order: 4
---

## The key

The store keeps a **hash** of the key, never the key. That is why a key is
shown once: there is no plaintext to show a second time. A rotation writes a
new hash and the old one stops matching.

A key is accepted in a header only. The proxy does not read a key from a
query string, a cookie or a request body, so a key cannot be leaked by a URL
that ends up in a log or a referrer.

## The transport

- HTTPS on every public name, with a certificate that covers the apex, the
  API host and the console.
- The API host serves JSON only; it never serves a page, so a request to
  `api.plixt.ai/docs` is a `404` JSON answer and not a document.
- A page served to a browser carries no-store caching, a content security
  policy, a frame-ancestors policy of `self` and a form-action restriction.
- A model host credential is the operator's, held in a secrets file that the
  service refuses to boot with if it is readable by a group or the world.
  It never reaches a customer and never appears in a response.

## The reference

Every response carries `x-plixt-request-id`, and every failure body carries
the same value. The reference is what joins an answer, a ledger row and a
journal line, so a support message is a query instead of a reconstruction.
See [request ids](/errors/request-ids/).

## The failure row

A failure that names a key records the class, the status, the model, the
route, the client and one internal detail line. A refusal before a key is
read writes no row and stays in the journal. The detail is written to the
journal and the row — never to a customer's answer. That is the rule that
keeps an internal error from becoming an information disclosure.

## The two credentials

| Credential | What it can do | Where it lives |
|---|---|---|
| a `plixt-` key | inference, usage, this key's transactions | your client |
| an operator token | provision keys, move balances, reconciliation | the operator |

A customer key cannot reach an operator route, because the operator routes
sit behind their own middleware with their own credential.

:::callout{tone=warning}
A key in a browser bundle is a key in a public repository. A frontend that
calls the API directly is a frontend that hands every visitor a credential:
the call belongs on a server, with the key in its environment.
:::

## Reporting a problem

Send the reference with the status, the time and the model, to
[the contact page](https://console.plixt.ai/console/contact). Do not send the key:
the reference is enough to find the request, and a key in a message is a key
that has to be rotated.
