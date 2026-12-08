# Errors

Two kinds of failure:

- **Request errors**: the HTTP call fails (4xx/5xx).
- **Transaction errors**: the call succeeded, but the payin or payout later became
  `DECLINED` or `CANCELED`. For `DECLINED` the reason is in `errorCode` (response
  and webhook); `CANCELED` usually has `errorCode: null`. Branch on `status`.

## Request error format

```json
{ "statusCode": 400, "message": ["inlineCustomer.phone must start with +573 and be followed by 9 digits"], "error": "Bad Request" }
```

`message` is an **array** for validation errors and a **string** otherwise
(`"The breb object is required when rail is BRE_B"`). Handle both. `error` may be
absent (`401` with a missing key, `403`, `"Insufficient balance"`).

| Status | Cause | Action |
| --- | --- | --- |
| `400` | Invalid body/params, unknown field, rail not enabled, insufficient balance on the payout's rail | Fix the request; do not retry unchanged |
| `401` | `"Unauthorized"` = missing `X-API-Key`; `"Invalid API key"` = wrong or revoked key | Check key and environment |
| `403` | IP not in the organization's allowlist | Call from an allowed IP |
| `404` | Resource not found or not owned by the organization | Check the id |
| `422` | `errorCode: IDEMPOTENCY_KEY_REUSED`: the idempotency key was used with another body | Use a new key for a new transaction |
| `500` | Unexpected server error | Retry with the same `X-Idempotency-Key` |

## Validation rules that commonly fail

- `amountInCents`: integer ≥ 1 (payment links ≥ 100).
- `currency`: `COP`.
- `inlineCustomer`: required on payins and payouts, every field required.
- `inlineCustomer.name` (payins): letters only, no digits or URLs, ≤ 120 chars.
- Payment links: `pse` only allowed when `rail` is `PSE`.
- `inlineCustomer.phone`: `^\+573\d{9}$`.
- `pse` required for `PSE` (`bank`, `personType`); `breb` required for `BRE_B`.
- `callbackUrl`: valid URL when present.
- Unknown properties are rejected (`property X should not exist`).

## `errorCode` values

Treat the list as open; map unknown codes to a generic failure.

**Payins**: `PSE_PAYIN_EXPIRED`, `BRE_B_PAYIN_EXPIRED`, `NEQUI_PAYIN_EXPIRED`,
`PSE_PAYMENT_CANCELLED`, `PSE_PAYIN_VENDOR_REJECTED`, `PSE_LIMIT_EXCEEDED`,
`VENDOR_REJECTED`, `VENDOR_ABORTED`, `PAYIN_DECLINED`, `SANDBOX_DECLINED`,
`SANDBOX_PAYIN_EXPIRED`.

**Payouts**: `BRE_B_KEY_NOT_FOUND`, `BRE_B_DECLINED`, `TRANSFIYA_KEY_NOT_FOUND`,
`TRANSFIYA_DECLINED`, `VENDOR_REJECTED`,
`PAYOUT_DECLINED`, `PAYOUT_REJECTED` (Smart), `VENDOR_SUBMISSION_REJECTED`
(A2A), `SANDBOX_DECLINED`.

## Retries

Send `X-Idempotency-Key` on `POST /payins` and `POST /payouts`: 1–255
printable ASCII characters, unique per transaction (use a UUID stored with the
order before the first attempt). After a timeout or `5xx`, resend the same
request with the same key.

| Response | Meaning |
| --- | --- |
| `201` | Created by this request |
| `200` + `Idempotent-Replayed: true` | Created earlier with this key and the same body; the body is its current state |
| `400` `INVALID_IDEMPOTENCY_KEY` | Malformed key |
| `422` `IDEMPOTENCY_KEY_REUSED` | Key already used with a different body; nothing created |

Keys are per organization and never expire. Failed requests store nothing, so a
retry after a `4xx` runs again. Without a key, `reference` is not unique: search
`GET /payins?reference=...` or `GET /payouts?reference=...` before creating again.
