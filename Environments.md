# Environments

## Available environments

| Environment | Base URL |
|---|---|
| `Environment.SANDBOX` | `https://api.uat.merchants.bankofmaldives.com.mv` |
| `Environment.PRODUCTION` | `https://api.merchants.bankofmaldives.com.mv` |

## Specifying the environment

```python
from bml_connect import BMLConnect, Environment

# Enum
client = BMLConnect("sk_key", "app_id", Environment.SANDBOX)
client = BMLConnect("sk_key", "app_id", Environment.PRODUCTION)

# String shorthand
client = BMLConnect("sk_key", "app_id", "sandbox")
client = BMLConnect("sk_key", "app_id", "production")
```

An invalid string raises `ValueError`:

```python
BMLConnect("sk_key", "app_id", "staging")
# ValueError: Invalid environment: staging. Use 'production' or 'sandbox'
```

---

# Authentication

## API key

Your private API key (`sk_...`) is sent as the `Authorization` header on every request. Get it from the BML merchant portal.

```python
client = BMLConnect("sk_your_private_key", "your_app_id")
```

Keep your API key secret. Never commit it to source control. Use environment variables:

```python
import os
from bml_connect import BMLConnect

client = BMLConnect(
    api_key=os.environ["BML_API_KEY"],
    app_id=os.environ["BML_APP_ID"],
)
```

## Public key

The public key (`pk_...`) is used only for PCI Merchant Tokenization to fetch the RSA encryption key. It is safe to expose to clients.

```python
client = BMLConnect(
    api_key=os.environ["BML_API_KEY"],
    app_id=os.environ["BML_APP_ID"],
    public_key=os.environ["BML_PUBLIC_KEY"],  # only needed for PCI tokenization
)
```

---

## Session management

The SDK creates one HTTP session per client instance and reuses it across requests for connection pooling.

Close the session when you are done:

```python
# Sync
client.close()

# Async
await client.aclose()
```

For short scripts, you can omit this. For long-running services, close properly on shutdown.
 
---

<div align="center">
 
[![← Authentication](https://img.shields.io/badge/←-Authentication-grey)](https://github.com/quillfires/bml-connect-python/wiki/Authentication) [![Transactions →](https://img.shields.io/badge/Transactions-→-blue)](https://github.com/quillfires/bml-connect-python/wiki/Transactions)

</div>
