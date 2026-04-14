# Webhooks

BML POSTs a JSON payload to your registered webhook URL when a transaction state changes or a tokenisation completes.

## Register a webhook

```python
webhook = client.webhooks.create("https://yourstore.com/bml-webhook")
print(webhook.id)
print(webhook.hook_url)
```

## Delete a webhook

```python
client.webhooks.delete("https://yourstore.com/bml-webhook")
```

---

## Verify a webhook signature (V2)

BML attaches three headers to every webhook POST:

| Header | Description |
|---|---|
| `X-Signature-Nonce` | Unique identifier for the request |
| `X-Signature-Timestamp` | Unix timestamp of the request |
| `X-Signature` | SHA-256 hex digest of `"{nonce}{timestamp}{api_key}"` |

Always verify these headers before processing the payload.

### Using the convenience wrapper

```python
from bml_connect import SignatureUtils

# Flask example
@app.route("/bml-webhook", methods=["POST"])
def webhook():
    if not SignatureUtils.verify_webhook_headers(request.headers, API_KEY):
        abort(403)

    payload = request.get_json()
    handle_event(payload)
    return "", 200
```

### Using the low-level method

```python
from bml_connect import SignatureUtils

@app.route("/bml-webhook", methods=["POST"])
def webhook():
    nonce     = request.headers.get("X-Signature-Nonce", "")
    timestamp = request.headers.get("X-Signature-Timestamp", "")
    signature = request.headers.get("X-Signature", "")

    if not SignatureUtils.verify_webhook_signature(nonce, timestamp, signature, API_KEY):
        abort(403)

    payload = request.get_json()
    handle_event(payload)
    return "", 200
```

### FastAPI example

```python
from fastapi import FastAPI, Header, HTTPException, Request
from bml_connect import SignatureUtils

app = FastAPI()

@app.post("/bml-webhook")
async def webhook(
    request: Request,
    x_signature_nonce: str = Header(default=""),
    x_signature_timestamp: str = Header(default=""),
    x_signature: str = Header(default=""),
):
    if not SignatureUtils.verify_webhook_signature(
        x_signature_nonce, x_signature_timestamp, x_signature, API_KEY
    ):
        raise HTTPException(status_code=403)

    payload = await request.json()
    handle_event(payload)
    return {}
```

---

## Event types

### NOTIFY_TRANSACTION_CHANGE

Sent when a transaction changes state (CONFIRMED, CANCELLED, FAILED, etc.).

Key fields in the payload:

| Field | Description |
|---|---|
| `eventType` | `NOTIFY_TRANSACTION_CHANGE` |
| `transactionId` | BML transaction ID |
| `state` | New transaction state |
| `amount` | Amount in smallest currency unit |
| `currency` | Currency code |
| `localId` | Your internal reference |
| `customerReference` | Customer-facing reference |
| `provider` | Payment provider |

### NOTIFY_TOKENISATION_STATUS

Sent after a card tokenisation attempt completes.

| Field | Description |
|---|---|
| `eventType` | `NOTIFY_TOKENISATION_STATUS` |
| `tokenisationStatus` | `TOKENISATION_SUCCESS` or `TOKENISATION_FAILURE` |
| `customerId` | Customer the token belongs to |
| `transactionId` | Transaction that triggered tokenisation |

---

## Full example handler

```python
from bml_connect import SignatureUtils

@app.route("/bml-webhook", methods=["POST"])
def webhook():
    if not SignatureUtils.verify_webhook_headers(request.headers, API_KEY):
        return "Forbidden", 403

    payload = request.get_json()
    event_type = payload.get("eventType")

    if event_type == "NOTIFY_TRANSACTION_CHANGE":
        state    = payload.get("state")
        local_id = payload.get("localId")

        if state == "CONFIRMED":
            mark_order_paid(local_id)
        elif state in ("CANCELLED", "FAILED", "EXPIRED"):
            mark_order_failed(local_id)

    elif event_type == "NOTIFY_TOKENISATION_STATUS":
        status      = payload.get("tokenisationStatus")
        customer_id = payload.get("customerId")

        if status == "TOKENISATION_SUCCESS":
            enable_recurring_billing(customer_id)

    return "", 200
```

---

## Legacy V1 signature (deprecated)

Older webhook payloads included an `originalSignature` field in the JSON body. This is deprecated - BML no longer recommends relying on it. Use the header-based verification above for all new integrations.

If you need to verify a legacy payload during migration:

```python
from bml_connect import SignatureUtils

is_valid = SignatureUtils.verify_legacy_signature(
    payload,
    payload.get("originalSignature", ""),
    API_KEY,
)
```

---

## Notes

- Respond with `200` quickly. BML may retry on timeout or non-2xx responses.
- Always verify the headers first. Reject anything that fails.
- Never rely solely on the webhook payload state - query `client.transactions.get(id)` for the authoritative state on critical flows.

---

<div align="center">
 
[![← Transactions](https://img.shields.io/badge/←-Transactions-grey)](https://github.com/quillfires/bml-connect-python/wiki/Transactions) [![Shops →](https://img.shields.io/badge/Shops-→-blue)](https://github.com/quillfires/bml-connect-python/wiki/Shops)

</div>
