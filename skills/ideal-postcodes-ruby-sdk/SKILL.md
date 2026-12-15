---
name: ideal-postcodes-ruby-sdk
description: Use when integrating the Ideal Postcodes Ruby SDK (the ideal_postcodes gem, version 3 or later). Covers postcode and UPRN lookup, autocomplete, address cleanse, email and phone validation, API keys, licensees and error handling, plus a reference for every API operation.
license: SEE LICENSE IN LICENSE
metadata:
  author: ideal-postcodes
  homepage: https://ideal-postcodes.co.uk
references:
  - setup.md
  - postcode-lookup.md
  - uprn-lookup.md
  - autocomplete.md
  - filter-and-bias.md
  - address-cleanse.md
  - email-validation.md
  - phone-validation.md
  - keys.md
  - licensees.md
  - responses.md
  - errors.md
  - endpoints/
---

# Ideal Postcodes Ruby SDK

Call the Ideal Postcodes API from Ruby 3.3 or later with one method per API operation and response objects with a reader per field. No runtime dependencies: requests go through Net::HTTP unless you pass a `transport:`.

```bash
gem install ideal_postcodes
```

```ruby
require "ideal_postcodes"

client = IdealPostcodes::Client.new(api_key: "ak_test")

lookup = client.lookup("BR8 7RE")
lookup.addresses.each do |address|
  puts "#{address.line_1}, #{address.post_town}, #{address.postcode}"
end
```

Create one client and reuse it. Each API operation is one method on it, named from its operation ID in snake_case: `postcodes`, `addresses`, `address_cleanse`, `find_address`, `resolve_address`, `find_place`, `resolve_place`, `email_validation`, `phone_number_validation`, `key_availability`, `key_details`, `update_key_details`, `key_usage`, `key_logs`, the licensee methods (`list_licensees`, `create_licensee`, `retrieve_licensee`, `update_licensee`, `delete_licensee`, `regenerate_licensee_key`) and the config methods (`list_configs`, `create_config`, `retrieve_config`, `update_config`, `delete_config`). Path parameters are positional; query parameters and body fields are keyword arguments under the API's own names, as in `client.find_address(query: "9 Malyons Road", limit: 5)`. A keyword left out or `nil` is not sent; an unknown keyword raises `ArgumentError`. Array values are sent comma-joined.

Responses have `code`, `message` and `result`. Readers use the API's field names verbatim (`line_1`, `post_town`, `udprn`), with a snake_case alias for the few camelCase ones (`daily_count`, `has_more`, `created_at`). A missing field reads `nil`. `[]` reads any field by its API name and `to_h` returns the decoded body, unknown fields included.

## Gotchas

- `end:` on `key_usage` and `key_logs` is a valid keyword argument even though `end` is a Ruby keyword. `start:` and `end:` are UNIX timestamps in milliseconds.
- Several results are one of two classes; check with `is_a?` or `case`: `GbrCleanseMatch` or `GbrCleanseNoMatch` (cleanse), `Email` or `UnknownEmail`, `PhoneNumber` or `InvalidPhoneNumber`, and `UkAddressSuggestion` or `AddressSuggestion` (autocomplete hits). Classes live in `IdealPostcodes::Types` and `IdealPostcodes::Responses`.
- `native` on an address is a class per dataset (`PafAddress`, `AbpAddress`, `UspsAddress` and so on), a plain hash for a dataset the SDK does not know yet, or `nil`.
- The SDK never validates values or enums, so a new API value never raises.
- `lookup` is the one convenience: it turns the 4040 postcode-not-found error into `found?` `false` with `suggestions`. `postcodes` raises instead.

## Authentication and errors

Pass `api_key:` to `IdealPostcodes::Client.new`. Key management (except `key_availability`), licensee and config methods also need `management_key:` (`uk_...`). The SDK sends credentials in the `Authorization` header; load the Management Key from a secret store and never ship it to a browser. To bill a licensee, build a client with its `sl_` key as `api_key:`.

An HTTP error raises `IdealPostcodes::ApiError` with `status`, the API error `code`, `message` and the parsed `body`. Network failures raise `TransportError` (the original exception is `cause`), a non-JSON success raises `UnserializableResponseError`, and a Management Key operation without a key raises `MissingManagementKeyError` before any request. All inherit from `IdealPostcodes::Error`. The SDK adds no retries of its own and a timed-out lookup may already be charged. See [error handling](./references/errors.md).

## Testing

Pass `transport:` any object with `call(request)` returning `IdealPostcodes::Response.new(status:, headers:, body:)` to stub the API without a network. `IdealPostcodes::Request` has `http_method`, `url`, `headers` and `body`. See [setup](./references/setup.md).

## References

- [Setup](./references/setup.md): client options, timeouts, User-Agent and custom transports
- [Postcode lookup](./references/postcode-lookup.md)
- [UPRN lookup](./references/uprn-lookup.md)
- [Autocomplete](./references/autocomplete.md)
- [Filter and bias](./references/filter-and-bias.md)
- [Address cleanse](./references/address-cleanse.md)
- [Email validation](./references/email-validation.md)
- [Phone validation](./references/phone-validation.md)
- [API keys](./references/keys.md)
- [Licensees](./references/licensees.md)
- [Responses](./references/responses.md): readers, `[]`, `to_h`, unions and native records
- [Error handling](./references/errors.md)
- [Operations](./references/endpoints/index.md)
