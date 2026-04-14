# PCI Card Tokenization

PCI Merchant Tokenization lets you collect card details directly (without a BML-hosted page) and store them as tokens. This requires your **public key** (`pk_...`) and involves RSA encryption of the raw card data.

This flow is more complex than redirect tokenization. Only use it if you need to control the card collection UI yourself.

---

## Overview

1. Fetch the RSA public key from BML (it rotates - always fetch fresh)
2. Encrypt the card data on the client side using the public key
3. Submit the encrypted data to BML via the SDK
4. Redirect the customer to the 3DS authentication URL
5. BML redirects back to your callback URL with `tokenId` on success

---

## Setup

Pass your public key when initializing the client:

```python
client = BMLConnect(
    api_key="sk_your_private_key",
    app_id="your_app_id",
    environment=Environment.SANDBOX,
    public_key="pk_your_public_key",
)
```

---

## Step 1: Fetch the encryption key

```python
enc_key = client.public_client.get_tokens_public_key()

print(enc_key.key_id)   # reference ID for the key
print(enc_key.pem)      # PEM-formatted RSA public key
```

Always fetch this immediately before encrypting. Never cache it long-term - BML rotates it.

---

## Step 2: Encrypt card data

Use the `CardEncryption` utility:

```python
from bml_connect import CardEncryption

encrypted = CardEncryption.encrypt(enc_key.pem, {
    "cardNumberRaw": "4111111111111111",
    "cardVDRaw": "123",
    "cardExpiryMonth": 12,
    "cardExpiryYear": 29,
})
```

The encryption uses RSA-OAEP with SHA-256. The result is a Base64 string.

---

## Step 3: Submit encrypted card data

```python
result = client.public_client.add_card(
    card_data=encrypted,
    key_id=enc_key.key_id,
    customer_id="customer-id",
    redirect="https://yourstore.com/tokenisation-callback",
    webhook="https://yourstore.com/bml-webhook",   # optional
)

# Redirect customer to 3DS
redirect_to(result.next_action.url)
```

`result.next_action.client_side_token_id` is **not** a payment token. Do not use it to charge.

---

## Step 4: Handle the callback

After 3DS, BML redirects to your `redirect` URL with query parameters:

**Success:**
```
https://yourstore.com/tokenisation-callback?tokenId=<id>&status=TOKENISATION_SUCCESS
```

**Failure:**
```
https://yourstore.com/tokenisation-callback?clientSideTokenId=<id>&status=TOKENISATION_FAILURE
```

The `tokenId` on success is the Customer Token ID. Use it to charge the card.

```python
# Flask example
@app.route("/tokenisation-callback")
def tokenisation_callback():
    status = request.args.get("status")
    token_id = request.args.get("tokenId")

    if status == "TOKENISATION_SUCCESS":
        save_token_for_customer(token_id)
        return redirect("/dashboard")
    else:
        return "Card storage failed", 400
```

---

## Step 5: Charge the stored card

```python
txn = client.customers.charge({
    "customerId": "customer-id",
    "transactionId": "original-transaction-id",
    "tokenId": token_id,
})
```

See [[Customers and Tokenization]] for full charge options.
 
---

<div align="center">
 
[![← Customers and Tokenization](https://img.shields.io/badge/←-Customers%20and%20Tokenization-grey)](https://github.com/quillfires/bml-connect-python/wiki/Customers-and-Tokenization) [![Error Handling →](https://img.shields.io/badge/Error%20Handling-→-blue)](https://github.com/quillfires/bml-connect-python/wiki/Error-Handling)

</div>