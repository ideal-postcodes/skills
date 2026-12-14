# Phone validation

`phone_number_validation()` checks whether a phone number is valid and returns it in national and international format, with its country and network.

```rust title="src/main.rs"
use ideal_postcodes::Client;
use ideal_postcodes::models::PhoneNumberResponseResult;
use ideal_postcodes::requests::PhoneNumberValidation;

#[tokio::main]
async fn main() -> Result<(), ideal_postcodes::Error> {
    let client = Client::new("ak_test");
    let response = client
        .phone_number_validation(PhoneNumberValidation::new("+442071128019"))
        .await?;
    match response.result {
        Some(PhoneNumberResponseResult::PhoneNumber(phone)) => {
            println!("{}", phone.international_format.unwrap_or_default());
            let carrier = phone.original_carrier.unwrap_or_default();
            println!("{:?} {:?}", carrier.name, carrier.network_type);
        }
        _ => println!("Not a valid phone number"),
    }
    Ok(())
}
```

Include the country code. A UK number can start `+44`, `44` or `0044`. Your key needs phone validation enabled.

## Result
A valid number returns `PhoneNumberResponseResult::PhoneNumber` with:

| Field | Example |
| --- | --- |
| `national_format` | `020 7112 8019` |
| `international_format` | `+44 20 7112 8019` |
| `iso_country` and `iso_country_2` | `GBR` and `GB` |
| `country` | `United Kingdom` |
| `original_carrier` | A `Carrier` for the network the number was first assigned to, with `name` and `network_type` |

`network_type` is a `NetworkType`, such as `NetworkType::Mobile` or `NetworkType::Landline`, or `None` when the network is not known. `MobileOrLandline` means the number range does not tell mobile and landline apart. A type added to the API later arrives as `NetworkType::Other`.

An invalid number returns `InvalidPhoneNumber` with `valid` `Some(false)` and no other fields. It is not an error, so match on the variant before reading the formats.

## Current network
Set `current_carrier(true)` on the request to fill `current_carrier` on the result as well. A number can move to another network, so `original_carrier` alone can be out of date. The extra check can be slow, depending on the network, so allow for it in your [request timeout](https://docs.ideal-postcodes.co.uk/docs/sdks/rust/setup#client-options).

## Cost
One lookup per request, including numbers that are invalid or fail to parse.

See [`phone_number_validation()`](https://docs.ideal-postcodes.co.uk/docs/sdks/rust/endpoints/phone-number-validation) for the parameters and the [phone validation guide](https://docs.ideal-postcodes.co.uk/docs/guides/phone-validation) for how the checks work.
