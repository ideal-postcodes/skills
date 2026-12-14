# Setup

Add `ideal-postcodes` to your crate, then create a client with your API key. The SDK needs Rust 1.85 or later.

## Install
The default client is async, so it needs an async runtime such as tokio.

```bash
cargo add ideal-postcodes
cargo add tokio --features macros,rt-multi-thread
```

## Create a client
Pass your API key to `Client::new()`.

```rust title="src/main.rs"
use ideal_postcodes::Client;
use ideal_postcodes::requests::Postcodes;

#[tokio::main]
async fn main() -> Result<(), ideal_postcodes::Error> {
    let client = Client::new("ak_test");
    let response = client.postcodes(Postcodes::new("BR8 7RE")).await?;
    println!("{} addresses", response.result.unwrap_or_default().len());
    Ok(())
}
```

A `Client` is cheap to clone, and clones share one connection pool. Create one and share it.

## Management Key
Key details, usage and logs, licensees and configurations need your Management Key, which begins `uk_`. Set it with `Client::builder()`. It grants control of your account, so keep it on your server and out of version control.

```rust title="src/main.rs"
use ideal_postcodes::Client;
use ideal_postcodes::requests::KeyDetails;

#[tokio::main]
async fn main() -> Result<(), ideal_postcodes::Error> {
    let client = Client::builder()
        .api_key("ak_test")
        .management_key(std::env::var("IDPC_MANAGEMENT_KEY").unwrap_or_default())
        .build()?;
    let details = client.key_details(KeyDetails::new("ak_test")).await?;
    let result = details.result.unwrap_or_default();
    println!("{:?} lookups remaining", result.lookups_remaining);
    Ok(())
}
```

A client without a Management Key returns `Error::MissingManagementKey` from those methods, before it sends a request.

## Client options
`Client::builder()` sets everything `Client::new()` leaves at its default. `build()` returns the async client and `build_blocking()` the blocking one.

| Method | Purpose |
| --- | --- |
| `api_key(key)` | The API key for address, place, email and phone requests |
| `management_key(key)` | The Management Key for account operations |
| `timeout(duration)` | The limit on each request, from connecting to reading the body. Defaults to 30 seconds. `None` waits indefinitely |
| `user_agent(token)` | A product sent ahead of the SDK and Rust versions in `User-Agent`, for example `my-app/1.0 ideal-postcodes-rust-sdk/0.1.0 rust/1.91.0` |
| `http_client(client)` | Your own `reqwest::Client`, with its proxy, pool and TLS settings. The timeout above still applies |
| `base_url(url)` | Defaults to `https://api.ideal-postcodes.co.uk/v1` |

`Client::new()` panics if the TLS backend cannot start, as `reqwest::Client::new()` does. `build()` returns that as an error instead.

## Features
| Feature | Effect |
| --- | --- |
| `rustls` (default) | TLS through rustls, with its default crypto provider |
| `native-tls` | TLS through the platform's library: OpenSSL on Linux, Secure Transport on macOS, SChannel on Windows |
| `rustls-no-provider` | rustls without a crypto provider, for applications that install their own |
| `blocking` | `ideal_postcodes::blocking::Client`, with the same methods, for code without an async runtime |

To use the platform's TLS library, turn the default off:

```bash
cargo add ideal-postcodes --no-default-features --features native-tls
```

## Blocking client
Enable the `blocking` feature, then build the client with `build_blocking()`. Its methods match the async client's without `.await`. Build and use it outside an async runtime.

```bash
cargo add ideal-postcodes --features blocking
```

```rust title="src/main.rs"
use ideal_postcodes::Client;
use ideal_postcodes::requests::Postcodes;

fn main() -> Result<(), ideal_postcodes::Error> {
    let client = Client::builder().api_key("ak_test").build_blocking()?;
    let response = client.postcodes(Postcodes::new("BR8 7RE"))?;
    println!("{} addresses", response.result.unwrap_or_default().len());
    Ok(())
}
```

## Minimum Rust version
1.85. Raising it is a minor release, never a patch.

## Credentials
The API key goes in the `Authorization` header of every address, place, email and phone request. The Management Key goes in the same header of every key, licensee and configuration request, and nowhere else. `key_availability()` and `retrieve_config()` send no credentials.

To bill requests to a [licensee](https://docs.ideal-postcodes.co.uk/docs/sdks/rust/licensees), create a client with the licensee's key, which begins `sl_`, in place of your API key.
