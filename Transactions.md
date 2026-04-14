# Transactions

## Integration methods

BML Connect supports four integration flows. All use the same `create` method - the payload determines the flow.

---

### Redirect method

The simplest integration. Customer is redirected to a BML-hosted payment page.

```python
txn = client.transactions.create({
    "redirectUrl": "https://yourstore.com/thanks",
    "localId": "INV-001",
    "customerReference": "Order #42",
    "order": {
        "shopId": "<shop-id>",
        "products": [{"id": "<product-id>", "quantity": 2}],
    },
    # Optional - customise the hosted page
    "paymentPortalExperience": {
        "skipProviderSelection": True,
        "skipCustomerForm": True,
        "externalWebsiteTermsAccepted": True,
        "externalWebsiteTermsUrl": "https://yourstore.com/terms",
    },
    # Optional - control failure behaviour
    "allowRetry": False,
    "paymentAttemptFailureUrl": "https://yourstore.com/checkout/123",
})

redirect_to(txn.url)       # full page
# or
redirect_to(txn.short_url) # shortened link
```

---

### Direct method - QR providers

For in-store QR payments (Alipay, UnionPay, WechatPay, BML MobilePay). Response contains `vendor_qr_code` - encode it as a QR image.

```python
txn = client.transactions.create({
    "amount": 1000,       # in cents / smallest unit
    "currency": "MVR",
    "provider": "alipay", # alipay | unionpay | wechatpay | bml_mobilepay
    "webhook": "https://yourstore.com/bml-webhook",
    "locale": "en",
})

qr_data = txn.vendor_qr_code  # encode this into a QR image to display
```

---

### Direct method - card and online providers

For card payments (MPGS, international cards) and Alipay online. Response contains `url` - redirect the customer there.

```python
txn = client.transactions.create({
    "amount": 1000,
    "currency": "USD",
    "provider": "mpgs",   # mpgs | debit_credit_card | alipay_online
    "webhook": "https://yourstore.com/bml-webhook",
})

redirect_to(txn.url)
```

---

### Card-on-file (tokenization)

Store a card for future recurring charges.

```python
# New customer inline
txn = client.transactions.create({
    "amount": 100,
    "currency": "USD",
    "tokenizationDetails": {
        "tokenize": True,
        "paymentType": "UNSCHEDULED",
        "recurringFrequency": "UNSCHEDULED",
    },
    "customer": {
        "name": "Alice Smith",
        "email": "alice@example.com",
        "currency": "USD",
    },
    "customerAsPayer": True,
    "webhook": "https://yourstore.com/bml-webhook",
})

# Existing customer
txn = client.transactions.create({
    "amount": 100,
    "currency": "USD",
    "tokenizationDetails": {
        "tokenize": True,
        "paymentType": "UNSCHEDULED",
        "recurringFrequency": "UNSCHEDULED",
    },
    "customerId": "<existing-customer-id>",
    "customerAsPayer": True,
    "webhook": "https://yourstore.com/bml-webhook",
})
```

BML sends `NOTIFY_TOKENISATION_STATUS` and `NOTIFY_TRANSACTION_CHANGE` webhooks after the customer completes payment.

---

## Fetch a transaction

```python
txn = client.transactions.get("transaction-id")
print(txn.state)   # TransactionState.CONFIRMED
print(txn.amount)  # int, smallest currency unit
```

---

## Update a transaction

Only three fields are mutable after creation.

```python
txn = client.transactions.update(
    "transaction-id",
    customer_reference="Updated ref",
    local_data='{"orderId": 99}',
    pnr="PNR123",
)
```

---

## Send payment link via SMS

Rate-limited to once per minute per transaction.

```python
txn = client.transactions.send_sms("transaction-id", "9609601234")
```

---

## Send payment link via email

```python
txn = client.transactions.send_email("transaction-id", "customer@example.com")

# Multiple addresses
txn = client.transactions.send_email("transaction-id", ["a@example.com", "b@example.com"])
```

---

## List transactions

```python
page = client.transactions.list(
    page=1,
    per_page=20,
    state="CONFIRMED",
    provider="mpgs",
    start_date="2024-01-01",
    end_date="2024-12-31",
)

print(page.count)
print(page.total_pages)

for txn in page.items:
    print(txn.id, txn.state, txn.amount)
```

---

## Transaction states

| State | Meaning |
|---|---|
| `INITIATED` | Created, QR not yet ready |
| `CREATED` | Legacy alias for INITIATED |
| `QR_CODE_GENERATED` | Pending, awaiting customer action |
| `CONFIRMED` | Payment completed |
| `CANCELLED` | Customer cancelled or timed out |
| `FAILED` | Permanently failed |
| `EXPIRED` | Link expired |
| `VOIDED` | Payment reversed |
| `REFUND_REQUESTED` | Refund under review |
| `REFUNDED` | Refund completed |
| `AUTHORIZED` | Pre-auth approved, not yet captured |

---

## Transaction object fields

Key fields on the `Transaction` dataclass:

| Field | Type | Description |
|---|---|---|
| `id` | `str` | Transaction ID |
| `local_id` | `str` | Your internal reference |
| `customer_reference` | `str` | Shown to customer on receipts |
| `amount` | `int` | Amount in smallest currency unit |
| `amount_fractional` | `float` | Human-readable e.g. `10.00` |
| `currency` | `str` | Currency code e.g. `MVR` |
| `provider` | `str` | Payment provider used |
| `state` | `TransactionState` | Current state |
| `url` | `str` | Hosted payment page URL |
| `short_url` | `str` | Shortened URL |
| `vendor_qr_code` | `str` | QR data for direct QR providers |
| `next_action` | `str` | 3DS redirect URL when applicable |
| `created` | `str` | ISO timestamp |
| `expires` | `str` | Expiry ISO timestamp |

---

## Legacy V1 API

The V1 endpoint and its SHA-1/MD5 signature scheme are deprecated. Use `create` (V2) for all new integrations. The `create_v1` method is available for compatibility only.

```python
txn = client.transactions.create_v1({
    "amount": 1000,
    "currency": "MVR",
    "redirectUrl": "https://yourstore.com/thanks",
})
```
 
---

<div align="center">
 
[![← Environments](https://img.shields.io/badge/←-Environments-grey)](https://github.com/quillfires/bml-connect-python/wiki/Environments) [![Webhooks →](https://img.shields.io/badge/Webhooks-→-blue)](https://github.com/quillfires/bml-connect-python/wiki/Webhooks)

</div>
