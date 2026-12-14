# API keys

The key methods report whether a key can take requests, read or change its limits and export its usage. All of them except `key_availability()` need a [Management Key](https://docs.ideal-postcodes.co.uk/docs/sdks/rust/setup#management-key), set with `Client::builder()`.

## Key status
Call `key_availability()`. It needs no credentials and costs nothing, so it suits a health check.

```rust title="src/main.rs"
use ideal_postcodes::Client;
use ideal_postcodes::requests::KeyAvailability;

#[tokio::main]
async fn main() -> Result<(), ideal_postcodes::Error> {
    let client = Client::new("ak_test");
    let response = client.key_availability(KeyAvailability::new("ak_test")).await?;
    let key = response.result.unwrap_or_default();
    println!("Available: {:?}", key.available);
    Ok(())
}
```

`available` is `Some(false)` when the key has no lookups left, has hit a daily limit or is called from a URL it does not allow. `contexts` lists the countries the key can search.

## Remaining lookups
`key_details()` returns `lookups_remaining`, the daily, monthly and per-IP limits, allowed URLs, notification settings and datasets. A limit that is not set is `None`.

```rust title="src/main.rs"
use ideal_postcodes::Client;
use ideal_postcodes::requests::KeyDetails;

#[tokio::main]
async fn main() -> Result<(), ideal_postcodes::Error> {
    let client = Client::builder()
        .management_key(std::env::var("IDPC_MANAGEMENT_KEY").unwrap_or_default())
        .build()?;
    let response = client.key_details(KeyDetails::new("ak_test")).await?;
    let key = response.result.unwrap_or_default();
    println!("{:?} lookups remaining", key.lookups_remaining);
    match key.daily_limit.and_then(|daily| daily.limit) {
        Some(limit) => println!("Daily limit: {limit}"),
        None => println!("No daily limit"),
    }
    Ok(())
}
```

## Limits
Call `update_key_details()` with only the settings to change. Setters you do not call send nothing, and those settings stay as they are.

```rust title="src/main.rs"
use ideal_postcodes::Client;
use ideal_postcodes::requests::{UpdateKeyDetails, UpdateKeyDetailsDailyLimit};

#[tokio::main]
async fn main() -> Result<(), ideal_postcodes::Error> {
    let client = Client::builder()
        .management_key(std::env::var("IDPC_MANAGEMENT_KEY").unwrap_or_default())
        .build()?;
    let request = UpdateKeyDetails::new("ak_test")
        .daily_limit(UpdateKeyDetailsDailyLimit::new().limit(Some(1000)))
        .allowed_urls(["https://www.example.com"]);
    client.update_key_details(request).await?;
    Ok(())
}
```

Each nested setting (`daily_limit()`, `monthly_limit()`, `individual_limit()`, `notifications()`, `datasets()`) takes its own request type, named after the request and the field: `UpdateKeyDetailsDailyLimit`, `UpdateKeyDetailsNotifications` and so on. Fields left unset are not sent. A limit takes an `Option`, so `limit(None)` removes it. `allowed_urls(Vec::<String>::new())` removes the URL restriction and `UpdateKeyDetailsNotifications::new().enabled(false)` turns off notification emails. See [`update_key_details()`](https://docs.ideal-postcodes.co.uk/docs/sdks/rust/endpoints/update-key-details) for every field.

## Usage export
`key_usage()` returns totals and a daily breakdown. `key_logs()` returns each billable lookup as CSV text, in a `String`. Both take `start()` and `end()` in milliseconds since the Unix epoch.

```rust title="src/main.rs"
use std::time::{SystemTime, UNIX_EPOCH};

use ideal_postcodes::Client;
use ideal_postcodes::requests::{KeyLogs, KeyUsage};

#[tokio::main]
async fn main() -> Result<(), ideal_postcodes::Error> {
    let client = Client::builder()
        .management_key(std::env::var("IDPC_MANAGEMENT_KEY").unwrap_or_default())
        .build()?;
    let now = SystemTime::now().duration_since(UNIX_EPOCH).unwrap().as_millis() as i64;
    let week_ago = now - 7 * 86_400_000;

    let usage = client
        .key_usage(KeyUsage::new("ak_test").start(week_ago).end(now))
        .await?;
    println!("{:?} lookups", usage.result.unwrap_or_default().total);

    let csv = client
        .key_logs(KeyLogs::new("ak_test").start(week_ago).end(now))
        .await?;
    println!("{csv}");
    Ok(())
}
```

Set `licensee()` on either request to report one [licensee's](https://docs.ideal-postcodes.co.uk/docs/sdks/rust/licensees) usage.

## Saved configs
A config is a named JSON string stored against your key, such as the settings for a WooCommerce or Magento plugin. `list_configs()`, `create_config()`, `update_config()` and `delete_config()` need the Management Key. `retrieve_config()` needs no credentials, so an integration can read its own config at runtime. See [`create_config()`](https://docs.ideal-postcodes.co.uk/docs/sdks/rust/endpoints/create-config) for the body.
