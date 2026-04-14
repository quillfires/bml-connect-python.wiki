# Quick Start

## 1. Get your credentials

Log in to the BML merchant portal and note your:

- **API key** - private key, starts with `sk_`
- **App ID** - your application identifier
- **Public key** - starts with `pk_`, used only for PCI card tokenization

## 2. Create a client

```python
from bml_connect import BMLConnect, Environment

# Sandbox (for testing)
client = BMLConnect("sk_your_api_key", "your_app_id", Environment.SANDBOX)

# Production
client = BMLConnect("sk_your_api_key", "your_app_id", Environment.PRODUCTION)

# String shorthand also works
client = BMLConnect("sk_your_api_key", "your_app_id", "sandbox")
```

## 3. Create a transaction

```python
txn = client.transactions.create({
    "redirectUrl": "https://yourstore.com/payment/complete",
    "localId": "INV-001",
    "customerReference": "Order #42",
    "order": {
        "shopId": "your-shop-id",
        "products": [
            {"id": "product-id", "quantity": 1}
        ],
    },
})

# Redirect your customer to this URL
print(txn.url)
```

## 4. Handle the webhook

BML will POST to your `webhook` URL when the transaction state changes.

```python
from bml_connect import BMLConnect

client = BMLConnect("sk_your_api_key", "your_app_id")

# In your webhook handler (Flask example)
@app.route("/bml-webhook", methods=["POST"])
def webhook():
    payload = request.get_json()

    # Verify the signature
    signature = payload.get("signature", "")
    if not client.verify_webhook_signature(payload, signature):
        abort(403)

    state = payload.get("state")
    local_id = payload.get("localId")

    if state == "CONFIRMED":
        # mark order as paid
        pass

    return "", 200
```
 
---
<div align="center">
 
[![← Installation](https://img.shields.io/badge/←-Installation-grey)](https://github.com/quillfires/bml-connect-python/wiki/Installation) [![Authentication →](https://img.shields.io/badge/Authentication-→-blue)](https://github.com/quillfires/bml-connect-python/wiki/Authentication)

</div>