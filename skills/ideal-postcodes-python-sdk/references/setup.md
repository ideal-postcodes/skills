# Setup

Install `ideal-postcodes` from PyPI, create one `IdealPostcodes` client with your API key and reuse it for every request.

Requires Python 3.12 or later. Releases are tested on Python 3.12 to 3.15.

```bash
pip install ideal-postcodes
poetry add ideal-postcodes
uv add ideal-postcodes
```

```python title="client.py"
import os

from ideal_postcodes import IdealPostcodes

with IdealPostcodes(os.environ["IDEAL_POSTCODES_API_KEY"]) as client:
    addresses = client.postcodes("BR8 7RE")
```

The client keeps a pool of HTTP connections open. Use it as a context manager, or call `close()` when your process finishes.

## Client options

| Argument | Default | Purpose |
| --- | --- | --- |
| `api_key` | required | Your API key, beginning `ak_` |
| `timeout` | `10.0` | Seconds to wait for each request |
| `base_url` | `https://api.ideal-postcodes.co.uk/v1` | API root. Change it only to point at a test server |
| `transport` | `None` | An HTTPX transport, such as `httpx.MockTransport` in tests |

Every argument after `api_key` is keyword-only. The SDK sends the API key as `Authorization: Bearer ak_...` on each lookup, never in the URL.

## Management Key

To read or change your account: key details, usage, logs, licensees and configs. A Management Key begins `uk_`. Copy it from **User Token** on the Organisation page of [your Ideal Postcodes account](https://account.ideal-postcodes.co.uk/); account admins and developers can see it. Pass it to each of those methods as `user_token`. The SDK sends it as `Authorization: Bearer uk_...` in place of the API key, never in the URL.

A Management Key controls your account. Load it from a secret store and never ship it to a browser or a mobile app.

## Async code

The client is synchronous. From an async application, run each call in a worker thread with `asyncio.to_thread`, which passes positional and keyword arguments through to the method. One client is safe to share across threads, so concurrent calls can share it.

```python title="async_lookup.py"
import asyncio
import os

from ideal_postcodes import IdealPostcodes

async def main() -> None:
    with IdealPostcodes(os.environ["IDEAL_POSTCODES_API_KEY"]) as client:
        addresses, suggestions = await asyncio.gather(
            asyncio.to_thread(client.postcodes, "BR8 7RE"),
            asyncio.to_thread(client.find_address, query="9 Malyons Road"),
        )
    print(addresses[0].line_1, suggestions.hits[0].suggestion)

asyncio.run(main())
```

## Web apps

Create one client when the app starts, share it across requests and close it on shutdown. One client is safe to share across threads: it keeps no state between requests, and its `httpx.Client` connection pool is thread-safe.

This FastAPI app returns an empty list for an unknown postcode and a `502` for any other API error. FastAPI runs a plain `def` route in a worker thread, so the shared client serves requests in parallel.

```python title="app.py"
import os
from collections.abc import AsyncIterator
from contextlib import asynccontextmanager

from fastapi import FastAPI, HTTPException
from ideal_postcodes import APIError, IdealPostcodes, NotFoundError

client = IdealPostcodes(os.environ["IDEAL_POSTCODES_API_KEY"])

@asynccontextmanager
async def lifespan(app: FastAPI) -> AsyncIterator[None]:
    yield
    client.close()

app = FastAPI(lifespan=lifespan)

@app.get("/addresses")
def addresses(postcode: str):
    try:
        return client.postcodes(postcode)
    except NotFoundError:
        return []
    except APIError:
        raise HTTPException(status_code=502, detail="Upstream lookup failed")
```

## User-Agent

Every request carries `User-Agent: ideal-postcodes-python-sdk/<version> python/<python version>`, such as `ideal-postcodes-python-sdk/0.2.1 python/3.12.3`. The header holds no credentials or address data.
