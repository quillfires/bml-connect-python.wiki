# Customers and Tokenization

Customers represent payers. Card-on-file tokens are linked to customers and enable recurring charges without the customer re-entering card details.

Only `mpgs` and `debit_credit_card` providers support tokenization.

---

## Customer operations

```python
# List customers
customers = client.customers.list()

# Create a customer
customer = client.customers.create({
    "name": "Alice Smith",
    "email": "alice@example.com",
    "currency": "USD",
    "companyId": "your-company-id",
    # Optional billing details
    "billingAddress1": "123 Main St",
    "billingCity": "Male",
    "billingCountry": "MV",
})

# Get a customer
customer = client.customers.get("customer-id")

# Update a customer
customer = client.customers.update("customer-id", {"email": "new@example.com"})

# Delete (archive) a customer
client.customers.delete("customer-id")
```

---

## Stored card tokens

```python
# List tokens for a customer
tokens = client.customers.list_tokens("customer-id")

for token in tokens:
    print(token.id, token.brand, token.padded_card_number)

# Get a specific token
token = client.customers.get_token("customer-id", "token-id")

# Delete a token
client.customers.delete_token("customer-id", "token-id")
```

---

## Store a card (tokenize)

To store a card, create a transaction with `tokenizationDetails`. The customer completes the payment which also stores the card.

```python
txn = client.transactions.create({
    "amount": 100,
    "currency": "USD",
    "provider": "mpgs",
    "tokenizationDetails": {
        "tokenize": True,
        "paymentType": "UNSCHEDULED",
        "recurringFrequency": "UNSCHEDULED",
    },
    "customerId": "existing-customer-id",
    "customerAsPayer": True,
    "webhook": "https://yourstore.com/bml-webhook",
})

redirect_to(txn.url)
```

After the customer completes payment, BML sends a `NOTIFY_TOKENISATION_STATUS` webhook with `tokenisationStatus: TOKENISATION_SUCCESS`.

---

## Charge a stored card

Once a customer has a stored token, charge them without redirecting.

```python
# Charge by token ID (recommended)
txn = client.customers.charge({
    "customerId": "customer-id",
    "transactionId": "original-transaction-id",
    "tokenId": "token-id",
})

# Charge by raw token string
txn = client.customers.charge({
    "customerId": "customer-id",
    "transactionId": "original-transaction-id",
    "token": "raw-token-string",
})

# Charge the customer's default token
txn = client.customers.charge({
    "customerId": "customer-id",
    "transactionId": "original-transaction-id",
})
```

Always confirm the result by querying the transaction or listening to `NOTIFY_TRANSACTION_CHANGE` webhooks. Do not rely solely on the charge response.

---

## CustomerToken fields

| Field | Description |
|---|---|
| `id` | Token ID - use this for `tokenId` in charge |
| `brand` | Card brand e.g. `Visa`, `Mastercard` |
| `provider` | `mpgs` or `debit_credit_card` |
| `padded_card_number` | Masked card number e.g. `****1234` |
| `token_expiry_month` | Card expiry month |
| `token_expiry_year` | Card expiry year |
| `default_token` | Whether this is the customer's default card |
| `customer_id` | Owning customer ID |
| `created` | ISO timestamp |
 
---

<div align="center">
 
[![← Shops](https://img.shields.io/badge/←-Shops-grey)](https://github.com/quillfires/bml-connect-python/wiki/Shops) [![PCI Card Tokenization →](https://img.shields.io/badge/PCI%20Card%20Tokenization-→-blue)](https://github.com/quillfires/bml-connect-python/wiki/PCI-Card-Tokenization)

</div>