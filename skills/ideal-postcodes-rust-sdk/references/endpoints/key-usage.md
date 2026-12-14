# `client.key_usage()`

Reports the number of lookups a key consumed over a date range, as a total and a daily breakdown.

The range defaults to the last 21 days. `start` and `end` take UNIX timestamps in milliseconds, and `end` defaults to the current time. The maximum range is 90 days.

Query at most three tags at once.

## Endpoint

`GET /keys/{key}/usage`

See the [API reference](https://docs.ideal-postcodes.co.uk/docs/api/key-usage) for this endpoint.

This operation needs a Management Key. Set it with `Client::builder().management_key(...)`, which sends it in the `Authorization` header. See [setup](https://docs.ideal-postcodes.co.uk/docs/sdks/rust/setup).

## Signature

```rust
pub async fn key_usage(&self, request: requests::KeyUsage) -> Result<models::ApiKeyUsageResponse, Error>
```

## Arguments

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| `request` | `requests::KeyUsage` | yes | Path parameters and required values are arguments of `KeyUsage::new`; set the others with the setter of the same name. |
| `key` | `String` | yes | Argument of `KeyUsage::new`. The API Key. Begins `ak_`. |

## Query parameters

Required parameters are arguments of the request's `new`; set the others with the setter of the same name.

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| `start` | `i64` | no | A start date/time in the form of a UNIX Timestamp in milliseconds. E.g. `1418556452651` |
| `end` | `i64` | no | An end date/time in the form of a UNIX Timestamp in milliseconds. E.g.  `1418556477882` |
| `tags` | `String` | no | A comma separated list of tags to query over. |
| `licensee` | `String` | no | Uniquely identifies a licensee. |

## Response

`models::ApiKeyUsageResponse`. Every field is an `Option`, and a value of an unexpected type is kept in the type's `extra` map, so a change in the API never fails a call. See [responses](https://docs.ideal-postcodes.co.uk/docs/sdks/rust/responses).

## Errors

An HTTP error returns `Error::Api` with the status, the API's error code, its message and the raw body. A connection or timeout failure returns `Error::Transport`. An operation that needs a credential the client lacks returns `Error::MissingApiKey` or `Error::MissingManagementKey` before any request. See [error handling](https://docs.ideal-postcodes.co.uk/docs/sdks/rust/errors).

## Example

```rust title="key-usage.rs"
//! Read a key's lookups per day for the last week.

use ideal_postcodes::Client;
use ideal_postcodes::requests::KeyUsage;
use std::time::{SystemTime, UNIX_EPOCH};

#[tokio::main]
async fn main() -> Result<(), ideal_postcodes::Error> {
    let client = Client::builder().management_key("uk_test").build()?;
    let now = SystemTime::now()
        .duration_since(UNIX_EPOCH)
        .unwrap_or_default();
    let end = i64::try_from(now.as_millis()).unwrap_or(i64::MAX);
    let start = end - 7 * 24 * 60 * 60 * 1000;
    let request = KeyUsage::new("ak_test").start(start).end(end);
    let usage = client.key_usage(request).await?.result.unwrap_or_default();
    for day in usage.daily_count.unwrap_or_default() {
        println!(
            "{}: {}",
            day.date.unwrap_or_default(),
            day.count.unwrap_or_default()
        );
    }
    println!("Total: {}", usage.total.unwrap_or_default());
    Ok(())
}
```
