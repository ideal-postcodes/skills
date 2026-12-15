# `client.phone_number_validation()`

Validates a phone number and returns its country, its national and international formats and the network it was originally assigned to.

Requires an API key licensed for phone validation.

Every query other than the test numbers below decrements your lookup balance, including a number that fails to parse and a number reported as invalid.

Use a test number to test your integration. Each always returns the same response, costs no lookup and works on a key without phone validation.

| Test number | Response |
| --- | --- |
| `+447700900000` | A valid UK mobile number |
| `+12025550100` | A valid US mobile number |

Any format of a test number is accepted, such as `447700900000`, `00447700900000` or `+1 (202) 555-0100`. In a URL, encode the `+` as `%2B`.

## Endpoint

`GET /phone_numbers`

See the [API reference](https://docs.ideal-postcodes.co.uk/docs/api/phone-number-validation) for this endpoint.

## Signature

```rust
pub async fn phone_number_validation(&self, request: requests::PhoneNumberValidation) -> Result<models::PhoneNumberResponse, Error>
```

## Arguments

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| `request` | `requests::PhoneNumberValidation` | yes | Path parameters and required values are arguments of `PhoneNumberValidation::new`; set the others with the setter of the same name. |

## Query parameters

Required parameters are arguments of the request's `new`; set the others with the setter of the same name.

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| `query` | `String` | yes | Specifies the phone number to validate. Phone number must include a country code in an acceptable format. For instance, UK phone numbers should be prefixed with `+44`, `44` or `0044`. |
| `current_carrier` | `bool` | no | When set to `true`, the API retrieves and populates the current network of the phone number. |
| `tags` | `String` | no | A comma-separated list of tags to record against the lookups this request charges, such as the page or form it came from. |

## Response

`models::PhoneNumberResponse`. Every field is an `Option`, and a value of an unexpected type is kept in the type's `extra` map, so a change in the API never fails a call. See [responses](../responses.md).

## Result fields

`result` holds these fields, named as the API sends them.

| Name | Description |
| ---- | ----------- |
| `valid` | `true`: the number is a valid phone number, described by the other fields. One of `true`, `false`. |
| `national_format` | Phone number formatted to local standard. |
| `international_format` | Phone number formatted to international standard. |
| `iso_country` | Country code in 3-letter ISO format. |
| `iso_country_2` | Country code in 2-letter ISO format. |
| `country` | Full country name. |
| `current_carrier` | Representation of current phone carrier information like network code, name, country, network type. |
| `original_carrier` | Representation of original phone carrier information like network code, name, country, network type. |

## Errors

An HTTP error returns `Error::Api` with the status, the API's error code, its message and the raw body. A connection or timeout failure returns `Error::Transport`. An operation that needs a credential the client lacks returns `Error::MissingApiKey` or `Error::MissingManagementKey` before any request. See [error handling](../errors.md).

## Example

```rust title="phone-number-validation.rs"
//! Validate a phone number.

use ideal_postcodes::Client;
use ideal_postcodes::models::PhoneNumberResponseResult;
use ideal_postcodes::requests::PhoneNumberValidation;

#[tokio::main]
async fn main() -> Result<(), ideal_postcodes::Error> {
    let client = Client::new("ak_test");
    let request = PhoneNumberValidation::new("+44 20 7112 8019");
    let response = client.phone_number_validation(request).await?;
    match response.result {
        Some(PhoneNumberResponseResult::PhoneNumber(phone)) => println!(
            "{} ({})",
            phone.international_format.unwrap_or_default(),
            phone.country.unwrap_or_default()
        ),
        _ => println!("Invalid phone number"),
    }
    Ok(())
}
```
