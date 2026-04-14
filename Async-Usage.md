# Async Usage

Pass `async_mode=True` to get an async client. Every method becomes a coroutine - call it with `await`.

```python
from bml_connect import BMLConnect, Environment

client = BMLConnect(
    "sk_your_api_key",
    "your_app_id",
    Environment.SANDBOX,
    async_mode=True,
)
```

---

## Async transactions

```python
import asyncio
from bml_connect import BMLConnect, Environment

async def main():
    client = BMLConnect("sk_your_api_key", "your_app_id", Environment.SANDBOX, async_mode=True)

    try:
        # Create
        txn = await client.transactions.create({
            "redirectUrl": "https://yourstore.com/thanks",
            "localId": "INV-001",
            "order": {"shopId": "shop-id", "products": [...]},
        })
        print(txn.url)

        # Get
        txn = await client.transactions.get(txn.id)
        print(txn.state)

        # Update
        txn = await client.transactions.update(txn.id, customer_reference="Updated")

        # Send SMS
        await client.transactions.send_sms(txn.id, "9609601234")

        # List
        page = await client.transactions.list(page=1, per_page=20)
        for t in page.items:
            print(t.id, t.state)

    finally:
        await client.aclose()

asyncio.run(main())
```

---

## Async webhooks

```python
webhook = await client.webhooks.create("https://yourstore.com/bml-webhook")
await client.webhooks.delete("https://yourstore.com/bml-webhook")
```

---

## Async shops

```python
shops = await client.shops.list()
shop = await client.shops.create({"name": "My Shop"})
products = await client.shops.list_products(shop.id)
product = await client.shops.create_product(shop.id, {"name": "Item", "price": 500, "currency": "MVR"})
```

---

## Async customers

```python
customers = await client.customers.list()
customer = await client.customers.create({
    "name": "Alice",
    "email": "alice@example.com",
    "currency": "USD",
    "companyId": "company-id",
})
tokens = await client.customers.list_tokens(customer.id)
txn = await client.customers.charge({
    "customerId": customer.id,
    "transactionId": "txn-id",
    "tokenId": "token-id",
})
```

---

## Cleanup

Always close the async client when done to release the `aiohttp` session:

```python
await client.aclose()
```

Or use it as a context manager if you wrap it:

```python
try:
    # ... your code
finally:
    await client.aclose()
```

---

## FastAPI example

```python
from contextlib import asynccontextmanager
from fastapi import FastAPI
from bml_connect import BMLConnect, Environment

bml_client: BMLConnect = None

@asynccontextmanager
async def lifespan(app: FastAPI):
    global bml_client
    bml_client = BMLConnect("sk_key", "app_id", Environment.PRODUCTION, async_mode=True)
    yield
    await bml_client.aclose()

app = FastAPI(lifespan=lifespan)

@app.post("/checkout")
async def checkout():
    txn = await bml_client.transactions.create({
        "redirectUrl": "https://yourstore.com/thanks",
        "localId": "INV-001",
    })
    return {"url": txn.url}
```
 
---

<div align="center">
 
[![← Error Handling](https://img.shields.io/badge/←-Error%20Handling-grey)](https://github.com/quillfires/bml-connect-python/wiki/Error-Handling) [![Changelog →](https://img.shields.io/badge/Changelog-→-blue)](https://github.com/quillfires/bml-connect-python/blob/main/CHANGELOG.md)

</div>