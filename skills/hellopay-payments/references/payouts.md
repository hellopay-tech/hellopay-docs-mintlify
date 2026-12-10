# Payouts (sending money)

A **payout** sends funds from the organization's HelloPay balance to a receiver.
Documented rails: `BRE_B` (to a Bre-B key), `A2A` and `SMART` (to a bank
account). Nequi is payin-only: to pay a Nequi account use `SMART` (routes via
Bre-B). The API also accepts `TRANSFIYA`;
those must be enabled by HelloPay support, so only use them if the user confirms
they are enabled. Payouts are **asynchronous**: confirm the outcome via webhooks
or polling.

## Endpoints

| Method & path | Purpose |
| --- | --- |
| `GET /breb/keys/{keyString}` | Resolve and validate a Bre-B destination key |
| `POST /payouts` | Create a payout |
| `GET /payouts` | List payouts (cursor pagination; filters `reference`, `customerIdNumber`) |
| `GET /payouts/{id}` | Fetch a single payout |

## Request fields

| Field | Type | Required | Notes |
| --- | --- | --- | --- |
| `amountInCents` | integer | Yes | Minor units, ≥ 1. `100000` = 1,000 COP |
| `currency` | string | Yes | `COP` |
| `rail` | string | Yes | `BRE_B`, `A2A`, `SMART` (or `TRANSFIYA` when enabled) |
| `reference` | string | Yes | Your payout id; echoed in responses and webhooks; **not unique** |
| `inlineCustomer` | object | Yes | **Receiver** `{ name, idType, idNumber, email, phone }`, all required |
| `breb` | object | When `rail=BRE_B` | `{ keyString }` |
| `transfiya` | object | When `rail=TRANSFIYA` | Exactly one of `keyString` or `account: { bank, bankAccountNumber, customerDocumentNumber }` |
| `a2a` | object | When `rail=A2A` | `{ bankCode, accountType, accountNumber }` |
| `smart` | object | When `rail=SMART` | `{ bankCode, accountType, accountNumber }` |

The available balance **of the payout's rail** (not the total) must cover the
amount plus fees, or the request fails with `400`. Check `balanceByMethod` in
`GET /ledger/balance`; funds on other rails need a swap (see below).

## Bre-B payout flow

1. **Validate the destination key** with `GET /breb/keys/{keyString}`. Confirm the
   name and document match the intended receiver. `404` → do not pay.
2. `POST /payouts` with `rail: "BRE_B"` and the same `breb.keyString`.
3. The payout is `PENDING`, then `PROCESSING`. **No webhook** is sent for either.
4. Final result via `payout.confirmed` / `payout.declined` / `payout.canceled`, or
   by polling `GET /payouts/{id}`.

### 1. Validate the key

```bash
curl 'https://api-stg.hellopay.com.co/breb/keys/@alphamunKey01' \
  --header 'X-API-Key: YOUR_API_KEY'
```

```json
{
  "details": {
    "name": "John Doe",
    "documentType": "CC",
    "documentNumber": "1234567890",
    "bankAccountNumber": "1234567890",
    "keyString": "@alphamunKey01",
    "keyType": "ALPHANUM",
    "bankName": "BANK TEST"
  }
}
```

### 2. Create the payout

```bash
curl --request POST 'https://api-stg.hellopay.com.co/payouts' \
  --header 'Content-Type: application/json' \
  --header 'X-API-Key: YOUR_API_KEY' \
  --data '{
    "amountInCents": 100000,
    "currency": "COP",
    "rail": "BRE_B",
    "reference": "OUT-2026-001",
    "inlineCustomer": {
      "name": "John Doe", "idType": "CO_CC", "idNumber": "1000000001",
      "email": "john.doe@example.com", "phone": "+573001234567"
    },
    "breb": { "keyString": "@alphamunKey01" }
  }'
```

```json
{
  "id": "123e4567-e89b-12d3-a456-426614174000",
  "amount": 1000,
  "amountInCents": 100000,
  "currency": "COP",
  "status": "PENDING",
  "rail": "BRE_B",
  "reference": "OUT-2026-001",
  "inlineCustomer": { "name": "John Doe", "idType": "CO_CC", "idNumber": "1000000001",
    "email": "john.doe@example.com", "phone": "+573001234567" },
  "errorCode": null,
  "createdAt": "2026-01-01T00:00:00.000Z",
  "updatedAt": "2026-01-01T00:00:00.000Z",
  "resultAt": null,
  "organizationId": "123e4567-e89b-12d3-a456-426614174000",
  "targetData": { "keyString": "@alphamunKey01" }
}
```

- `status: "PENDING"` = accepted, **not** final.
- `targetData` = the destination, without a wrapper object (`{ keyString }` for
  Bre-B, gaining `bank` once processing starts; `{ bankCode, accountType,
  accountNumber }` for A2A and Smart).
- Payouts use `targetData`, never `sourceData`.

## A2A payouts (bank account)

`rail: "A2A"`, `a2a: { bankCode, accountType, accountNumber }`. Real time.
`accountType` ∈ `SAVINGS`, `CHECKING`, `LOW_AMOUNT_DEPOSIT`.

Limitations:
- Banks: `CO_BANCOLOMBIA`, `CO_BBVA`, `CO_OCCIDENTE`, `CO_DAVIVIENDA`,
  `CO_MOVII`, `CO_POWWI`, `CO_COINK`, `CO_ALIANZA_FIDUCIARIA` only.
- 1,000 to 12,000,000 COP per payout (`amountInCents` 100000 to 1200000000).
- No account lookup endpoint: confirm the details with the receiver. Wrong
  details end as `DECLINED` (`VENDOR_SUBMISSION_REJECTED`).

## Smart payouts (HelloPay picks the rail)

`rail: "SMART"`, `smart: { bankCode, accountType, accountNumber }`. HelloPay
uses the first strategy that applies:

1. **Bre-B account key** (Nequi, Daviplata): a Bre-B key equal to the account
   number (`3001234567` or `@3001234567`).
2. **Bre-B holder key** (A2A banks): a Bre-B key from the account number or the
   receiver's `inlineCustomer.email` / `idNumber`.
3. **A2A** (A2A banks).

A key is used only if it is active and points to the same bank and account.
The response keeps `rail: "SMART"` and adds `assignedRail`: always `null` in
the `POST /payouts` response, then `BRE_B` or `A2A` in webhooks and later
`GET /payouts/{id}` responses.

Limitations: only Nequi, Daviplata, and the A2A banks; Nequi/Daviplata without
a matching key are declined (no A2A fallback); A2A amount limits apply when it
falls back to A2A. Use `BRE_B` or `A2A` directly to force a rail.

Balance: checked asynchronously after the rail is chosen, against that rail's
balance. Insufficient balance does not return `400`; the payout ends as
`DECLINED`.

## Balances per rail, swaps, settlement

The balance is split by rail (`balanceByMethod` in `GET /ledger/balance`). A
payout spends only its own rail's available balance. Moving funds between rails
is a **swap**, arranged with support on request or as standing automatic
instructions; funds confirmed before 12:00 PM Colombia time are swapped the
same day (T+0), later ones T+1. Settlement (business days):

- Bre-B payin: real time; Bre-B payouts need no swap; A2A needs a swap (T+0/T+1).
- PSE payin: T+0 or T+1 to PSE; no PSE payouts, so it needs a swap; final T+0 or T+1.
- Nequi payin: T+1 to Nequi; final T+2 to a payout rail with a swap.

## Never pay twice

Send `X-Idempotency-Key` (a UUID stored with the payout) and resend the same key
if `POST /payouts` times out or returns `5xx`: HelloPay returns the original
payout (`200`, `Idempotent-Replayed: true`) instead of creating a second one.
`reference` is not unique. See `errors.md` → Retries.

## Common payout error codes

`BRE_B_KEY_NOT_FOUND`, `TRANSFIYA_KEY_NOT_FOUND`, `TRANSFIYA_DECLINED`,
`PAYOUT_DECLINED`, `SANDBOX_DECLINED`. See
[errors.md](errors.md).
