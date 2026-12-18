---
title: VAT and receipts
summary: Swedish VAT at 25%, reverse charge at 0% for a VIES-confirmed EU business, export at 0% outside the EU, and the profile a receipt prints.
updatedAt: 2026-12-14
order: 4
---

A payment is a Swedish service, so VAT is added to the amount you pay — and
the profile decides which rate applies.

## The three rates

| Who you are | Rate | What it means |
|---|---|---|
| a buyer in Sweden or another EU country without a confirmed business VAT number | **25%** | Swedish standard rate, added to the top-up |
| an EU business with a VAT number VIES confirms | **0%**, reverse charge | you account for the VAT in your own country |
| a buyer outside the EU | **0%**, export | the service is supplied outside the EU |

A $10 top-up from Sweden costs $12.50 and credits $10. A $10 top-up under
reverse charge costs $10 and credits $10.

## The number is checked against VIES

Reverse charge is not a checkbox. Plixt checks the VAT number against VIES
when the profile is saved, and only a number VIES **confirms** takes the 0%
rate:

- a number that VIES confirms is reverse charge, 0%;
- a number that VIES does not recognise is **not** reverse charge: the
  payment is 25%;
- a number that VIES cannot be reached for is **not** reverse charge either.

Only a number VIES confirms takes 0%: an unconfirmed number is charged at
25%, and the rate is decided when the profile is saved, before the payment.

:::callout{tone=warning}
A number that looks valid and is not registered is the most common failure
here. If a top-up charged 25% when you expected 0%, the cause is the VIES
answer — not the card. Re-check the number with VIES, then save the profile
again.
:::

## The billing profile

The profile is what a receipt prints, and it is kept for the next top-up:

| Field | Used for |
|---|---|
| company name | the receipt |
| VAT number | the rate, checked against VIES; its country decides the reverse charge |
| country | which of the three rates applies |
| email for the receipt | where it is sent |
| address, postal code and city | the receipt |

The profile is set in the console, and it is a snapshot per payment: a
profile changed after a payment does not change that payment's VAT.

## The receipt

Stripe emails a receipt for each card payment to the address saved in the
billing profile, and the account export carries the same payment as one
record:

`GET /console/export` writes every credited payment as one record, and the
record carries the credit the payment bought (`amount_cents`, the net of VAT),
the VAT (`vat_cents`), the total the card was charged (`gross_cents`), the
reason the rate applied (`vat_status`) and the VAT number it was checked
against (`vat_number`). That is what an accountant needs: the ratio is in the
export, not only in a console.

For a company whose reverse charge applied, the record says
`vat_status: "reverse_charge"`, the VAT is zero and the total equals the
credit — the same line an EU invoice carries.

## What is not offered

- No monthly invoice: a top-up is a payment, and the receipt is per payment.
- No credit terms: the balance is prepaid, so there is nothing to invoice
  later.
- No VAT refunds through Plixt: a reverse-charge payment carries no VAT to
  refund.
