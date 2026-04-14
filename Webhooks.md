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

## Verify a webhook signature

Always verify the signature before processing a webhook payload.

```python
from bml_connect import BMLConnect

client = BMLConnect("sk_your_api_key", "your_app_id")

# Flask example
@app.route("/bml-webhook", methods=["POST"])
def webhook():
    payload = request.get_json()
    signature = payload.get("signature", "")

    if not client.verify_webhook_signature(payload, signature):
        abort(403)

    handle_event(payload)
    return "", 200
```

The `verify_webhook_signature` method removes the `signature` field from the payload before computing the expected value and uses constant-time comparison to prevent timing attacks.

You can also pass a JSON string directly:

```python
is_valid = client.verify_webhook_signature(request.data.decode(), signature)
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
| `signature` | Payload signature - verify this |

### NOTIFY_TOKENISATION_STATUS

Sent after a card tokenisation attempt completes.

Key fields:

| Field | Description |
|---|---|
| `eventType` | `NOTIFY_TOKENISATION_STATUS` |
| `tokenisationStatus` | `TOKENISATION_SUCCESS` or `TOKENISATION_FAILURE` |
| `customerId` | Customer the token belongs to |
| `transactionId` | Transaction that triggered tokenisation |

---

## Example handler

```python
@app.route("/bml-webhook", methods=["POST"])
def webhook():
    payload = request.get_json()
    signature = payload.get("signature", "")

    if not client.verify_webhook_signature(payload, signature):
        return "Forbidden", 403

    event_type = payload.get("eventType")

    if event_type == "NOTIFY_TRANSACTION_CHANGE":
        state = payload.get("state")
        local_id = payload.get("localId")

        if state == "CONFIRMED":
            mark_order_paid(local_id)
        elif state in ("CANCELLED", "FAILED", "EXPIRED"):
            mark_order_failed(local_id)

    elif event_type == "NOTIFY_TOKENISATION_STATUS":
        status = payload.get("tokenisationStatus")
        customer_id = payload.get("customerId")

        if status == "TOKENISATION_SUCCESS":
            enable_recurring_billing(customer_id)

    return "", 200
```

---

## Notes

- Respond with `200` quickly. BML may retry on timeout or non-2xx responses.
- Always verify the signature first. Reject anything that fails.
- The `signature` field is excluded from the verification calculation automatically by `verify_webhook_signature`.
 
---

<div align="center">
 
[![← Transactions](https://img.shields.io/badge/←-Transactions-grey)](https://github.com/quillfires/bml-connect-python/wiki/Transactions) [![Shops →](https://img.shields.io/badge/Shops-→-blue)](https://github.com/quillfires/bml-connect-python/wiki/Shops)

</div>
