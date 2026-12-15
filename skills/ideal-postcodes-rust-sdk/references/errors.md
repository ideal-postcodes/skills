# Error handling

Every method returns `Result<T, ideal_postcodes::Error>`. `Error` is an enum: match on it to tell an API error from a failed connection. It implements `std::error::Error`, so `?` passes it to `anyhow`, `Box<dyn Error>` or your own error type.

## API errors
`Error::Api` is a 4xx or 5xx response.

| Field | Contents |
| --- | --- |
| `status` | HTTP status, such as `404` |
| `code` | API error code, such as `Some(4040)`. `None` when the body carries none |
| `message` | API error message, or the HTTP status text |
| `body` | The response body as received |

```rust title="src/main.rs"
use ideal_postcodes::requests::Postcodes;
use ideal_postcodes::{Client, Error};

#[tokio::main]
async fn main() {
    let client = Client::new("ak_test");
    match client.postcodes(Postcodes::new("BR8 7RV")).await {
        Ok(response) => println!("{} addresses", response.result.unwrap_or_default().len()),
        Err(Error::Api { code: Some(4040), .. }) => println!("Postcode not found"),
        Err(Error::Api { status, code, message, .. }) => println!("{status} {code:?} {message}"),
        Err(e) => eprintln!("{e}"),
    }
}
```

`Error` and `Error::Api` are `#[non_exhaustive]`, so patterns end in `..` and a match needs a catch-all arm. [`lookup_postcode()`](./postcode-lookup.md) turns code `4040` into a result with the closest postcodes.

The message and body can echo the address or postcode you sent, so treat them as personal data when you log them. The [error codes guide](https://docs.ideal-postcodes.co.uk/docs/guides/error-codes) lists each code and how to fix it.

## Other errors
| Variant | When |
| --- | --- |
| `Transport` | The request never completed: DNS, connection, TLS, timeout or reading the body. Holds the `reqwest::Error` |
| `MissingApiKey` | An address, place, email or phone operation on a client with no API key. Returned before any request is sent |
| `MissingManagementKey` | A key, licensee or configuration operation on a client with no Management Key. Returned before any request is sent |
| `Decode` | A success response whose body is not JSON, or not a JSON object. Holds the body |
| `Config` | The builder got a base URL or User-Agent that cannot be sent |

A response whose JSON has an unexpected shape is not an error. See [responses](./responses.md).

## Timeouts
A request that runs past the client's [timeout](./setup.md#client-options), 30 seconds by default, returns `Error::Transport`. Check `is_timeout()` on the inner error.

```rust title="src/main.rs"
use std::time::Duration;

use ideal_postcodes::requests::Postcodes;
use ideal_postcodes::{Client, Error};

#[tokio::main]
async fn main() -> Result<(), Error> {
    let client = Client::builder()
        .api_key("ak_test")
        .timeout(Duration::from_secs(2))
        .build()?;
    match client.postcodes(Postcodes::new("BR8 7RE")).await {
        Err(Error::Transport(e)) if e.is_timeout() => println!("Timed out"),
        other => println!("{:?}", other.map(|r| r.total)),
    }
    Ok(())
}
```

Dropping the future cancels the request, so `tokio::time::timeout` also works for a single call.

## Retries
The SDK never retries. A timed-out request may still have been processed and charged, so retries are left to you. Decide from `Error::Api`'s `status` and `code`:

| Status | `code` | Cause | Retry |
| --- | --- | --- | --- |
| `429` | `4292` | Too many requests from your IP address | Yes, after its `Retry-After` delay (1 second) |
| `429` | `4290` | Address cleanse or phone validation ran past its time limit | Once, after a short pause |
| `429` | `4291` | A key under two days old was flagged as high risk | Never. See [4291](https://docs.ideal-postcodes.co.uk/docs/guides/error-codes#4291) |
| `5xx` | any | Server or gateway error | Yes, a bounded number of times |

Retry `Error::Transport` like a `5xx`. The [error codes guide](https://docs.ideal-postcodes.co.uk/docs/guides/error-codes#4292) explains each code.
