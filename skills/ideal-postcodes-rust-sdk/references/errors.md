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

`Error` and `Error::Api` are `#[non_exhaustive]`, so patterns end in `..` and a match needs a catch-all arm. [`lookup_postcode()`](https://docs.ideal-postcodes.co.uk/docs/sdks/rust/postcode-lookup) turns code `4040` into a result with the closest postcodes.

The message and body can echo the address or postcode you sent, so treat them as personal data when you log them. The [error codes guide](https://docs.ideal-postcodes.co.uk/docs/guides/error-codes) lists each code and how to fix it.

## Other errors
| Variant | When |
| --- | --- |
| `Transport` | The request never completed: DNS, connection, TLS, timeout or reading the body. Holds the `reqwest::Error` |
| `MissingApiKey` | An address, place, email or phone operation on a client with no API key. Returned before any request is sent |
| `MissingManagementKey` | A key, licensee or configuration operation on a client with no Management Key. Returned before any request is sent |
| `Decode` | A success response whose body is not JSON, or not a JSON object. Holds the body |
| `Config` | The builder got a base URL or User-Agent that cannot be sent |

A response whose JSON has an unexpected shape is not an error. See [responses](https://docs.ideal-postcodes.co.uk/docs/sdks/rust/responses).

## Timeouts
A request that runs past the client's [timeout](https://docs.ideal-postcodes.co.uk/docs/sdks/rust/setup#client-options), 30 seconds by default, returns `Error::Transport`. Check `is_timeout()` on the inner error.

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
The SDK never retries. A timed-out request may still have been processed and charged, so retries are left to you. Retry `Error::Api` with status `429` or `5xx`, and `Error::Transport`, with a bounded number of attempts.
