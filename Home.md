# BML Connect Python SDK

Python SDK for the Bank of Maldives Connect API. Supports synchronous and asynchronous usage, all payment flows, webhooks, shops, customers, and PCI card tokenization.

## Pages

- [[Installation]]
- [[Quick Start]]
- [[Authentication]]
- [[Transactions]]
- [[Webhooks]]
- [[Shops]]
- [[Customers and Tokenization]]
- [[PCI Card Tokenization]]
- [[Error Handling]]
- [[Async Usage]]
- [[Environments]]
- [Changelog](https://github.com/quillfires/bml-connect-python/blob/main/CHANGELOG.md)

## At a glance

```python
from bml_connect import BMLConnect, Environment

client = BMLConnect("your-api-key", "your-app-id", Environment.SANDBOX)

txn = client.transactions.create({
    "redirectUrl": "https://yourstore.com/thanks",
    "localId": "INV-001",
    "order": {"shopId": "<shop-id>", "products": [...]},
})

print(txn.url)  # redirect customer here
```

## Requirements

- Python 3.10+
- `requests`
- `aiohttp` (for async usage)
- `cryptography`
 
---
<div align="center">

[![Installation →](https://img.shields.io/badge/Installation-→-blue)](https://github.com/quillfires/bml-connect-python/wiki/Installation)

</div>