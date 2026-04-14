# Authentication

## Credentials

You need two credentials from the BML merchant portal:

- **API key** - private key starting with `sk_`. Sent as the `Authorization` header on every request. Keep this secret.
- **App ID** - your application identifier.
- **Public key** - starts with `pk_`. Only needed for PCI card tokenization. Safe to expose to clients.

---

## Basic setup

```python
from bml_connect import BMLConnect, Environment

client = BMLConnect(
    api_key="sk_your_api_key",
    app_id="your_app_id",
    environment=Environment.SANDBOX,
)
```

---

## Use environment variables

Never hardcode credentials. Use environment variables:

```python
import os
from bml_connect import BMLConnect, Environment

client = BMLConnect(
    api_key=os.environ["BML_API_KEY"],
    app_id=os.environ["BML_APP_ID"],
    environment=os.environ.get("BML_ENV", "production"),
)
```

`.env` file (local development only, never commit this):

```
BML_API_KEY=sk_your_api_key
BML_APP_ID=your_app_id
BML_ENV=sandbox
```

Load with `python-dotenv`:

```python
from dotenv import load_dotenv
load_dotenv()
```

---

## With public key (PCI tokenization)

```python
client = BMLConnect(
    api_key=os.environ["BML_API_KEY"],
    app_id=os.environ["BML_APP_ID"],
    environment=Environment.PRODUCTION,
    public_key=os.environ["BML_PUBLIC_KEY"],
)
```

---

## Request headers

The SDK sends these headers automatically on every request:

| Header | Value |
|---|---|
| `Authorization` | Your API key |
| `Content-Type` | `application/json` |
| `Accept` | `application/json` |
| `X-App-Id` | Your app ID |
| `User-Agent` | `BML-Connect-Python/<version>` |

---

## Session lifecycle

One HTTP session is created per client instance and reused across all requests.

```python
# Sync - close when done
client.close()

# Async - close when done
await client.aclose()
```

For web frameworks, close on application shutdown. For short scripts, omitting close is fine.
 
---
<div align="center">
 
[![← Quick Start](https://img.shields.io/badge/←-Quick%20Start-grey)](https://github.com/quillfires/bml-connect-python/wiki/Quick-Start) [![Environments →](https://img.shields.io/badge/Environments-→-blue)](https://github.com/quillfires/bml-connect-python/wiki/Environments)

</div>
