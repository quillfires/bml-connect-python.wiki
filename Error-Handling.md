# Error Handling

All SDK errors inherit from `BMLConnectError`. Import the specific exceptions you need.

```python
from bml_connect import (
    BMLConnectError,
    AuthenticationError,
    ValidationError,
    NotFoundError,
    ServerError,
    RateLimitError,
)
```

---

## Exception hierarchy

| Exception | HTTP status | Cause |
|---|---|---|
| `BMLConnectError` | any | Base class for all SDK errors |
| `AuthenticationError` | 401 | Invalid or missing API key |
| `ValidationError` | 400 | Invalid request payload |
| `NotFoundError` | 404 | Resource not found |
| `RateLimitError` | 429 | Too many requests |
| `ServerError` | 5xx | BML server error |

---

## Handling errors

```python
from bml_connect import BMLConnect, ValidationError, AuthenticationError, BMLConnectError

client = BMLConnect("sk_your_api_key", "your_app_id")

try:
    txn = client.transactions.create({
        "redirectUrl": "https://yourstore.com/thanks",
        "localId": "INV-001",
    })
except AuthenticationError as e:
    print(f"Auth failed: {e.message}")
    print(f"Status code: {e.status_code}")
except ValidationError as e:
    print(f"Bad request: {e.message}")
    print(f"Error code: {e.code}")
except RateLimitError:
    # back off and retry
    time.sleep(60)
except ServerError as e:
    # BML-side issue, log and alert
    logger.error("BML server error: %s", e.message)
except BMLConnectError as e:
    # catch-all for any other SDK error
    print(f"SDK error: {e}")
```

---

## Error attributes

Every exception has three attributes:

| Attribute | Type | Description |
|---|---|---|
| `message` | `str` | Human-readable error description |
| `code` | `str \| None` | BML error code from the response body |
| `status_code` | `int \| None` | HTTP status code |

```python
except ValidationError as e:
    print(e.message)     # "Amount is required"
    print(e.code)        # "VALIDATION_ERROR" or similar
    print(e.status_code) # 400
```

---

## Network errors

Network failures (connection timeout, DNS failure) raise `BMLConnectError` directly with the underlying error message:

```python
except BMLConnectError as e:
    if "Network error" in str(e):
        # connection issue
        pass
```

---

## Async error handling

Same exceptions, same attributes. Just use `try/except` inside your `async` function.

```python
async def pay():
    try:
        txn = await client.transactions.create({...})
    except ValidationError as e:
        print(e.message)
```
 
---

<div align="center">
 
[![← PCI Card Tokenization](https://img.shields.io/badge/←-PCI%20Card%20Tokenization-grey)](https://github.com/quillfires/bml-connect-python/wiki/PCI-Card-Tokenization) [![Async Usage →](https://img.shields.io/badge/Async%20Usage-→-blue)](https://github.com/quillfires/bml-connect-python/wiki/Async-Usage)

</div>