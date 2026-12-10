---
title: Signing in
summary: Email and password, Google, GitHub, and the browser hand-off a terminal client uses. One account, one key, and the two credentials are separate.
updatedAt: 2026-12-10
order: 1
---

The dashboard is a session; the API is a key. They are two credentials for
one account, and neither one is the other.

## The three ways in

| Way | What it needs | Where |
|---|---|---|
| email and password | a password of your own | `/signup`, `/login` |
| Google | a Google account | `/auth/google` |
| GitHub | a GitHub account | `/auth/github` |

All three land on the same account: an address signed up with Google is the
same account as the address signed up with a password, and the key is the
same key.

## A password on an account that has none

An account created through Google or GitHub has no password until one is set
at [the settings page](https://dashboard.plixt.ai/dashboard/settings). That is what
lets an account that was created with one provider sign in with a password
later, and it is the recovery path when a provider account is lost.

A password is changed from the settings page by a signed-in account, and
reset by mail when the session is gone — see
[resetting a password](#resetting-a-password).

## Resetting a password

:::steps
:::step{title="Ask for a link"}
`/forgot` takes an address. The answer is the same whether the address has an
account or not, so the page cannot be used to find out who has one.
:::

:::step{title="Open the mailed link"}
The link is `/reset?token=…`. The token is good for 30 minutes and it works
once: a second use is refused, and a password the form rejects does not burn
it, because the token is consumed only after the password passes the check.
:::

:::step{title="Choose the new password"}
The form sets it and ends every session of the account, because a session
opened with the old password is no longer the owner's. You are signed in on
the browser you set it from.
:::

- Five asks per address per window, then the page asks you to wait.
- The token is stored as a hash, so the row is not a link without the mail.
- A box with no mail sender says so on the page instead of pretending to
  send: write to support and the operator resets it by hand.

## The terminal client's hand-off

A terminal client signs in through the browser, and the browser hands the
session back to it:

1. the client opens a local port and listens;
2. it opens `/cli/auth?port=…&state=…&challenge=…` in your browser;
3. you sign in there, and the browser redirects to `127.0.0.1` on the port the
   client opened, with a one-time code;
4. the client exchanges that code for the session, verified against the
   challenge it generated.

The port has to be one the client could listen on — a port under 1024 is
refused, because a browser cannot be told to hand a session to a privileged
port. The code is single-use and short-lived. The exchange is
`POST /cli/exchange`.

That flow never asks for the API key: the key is shown in the dashboard, and
the client reads it from where you put it.

:::callout{tone=info}
The hand-off is a redirect to `127.0.0.1`, the one address a browser will send
a session to without a certificate warning. A browser that refuses the
redirect is one where a local network device is trying the same flow:
nothing to click.
:::

## What is not a feature

- No social sign-in beyond the two providers.
- No team, no seat, no organisation: one account owns one key.
- No session sharing: signing in on a second browser is a second session for
  the same account.
