# Phone validation

`phone_number_validation` checks whether a phone number is valid and returns it in national and international format, with its country and network.

```ruby title="phone.rb"
require "ideal_postcodes"

client = IdealPostcodes::Client.new(api_key: "ak_test")
phone = client.phone_number_validation(query: "+44 20 7112 8019").result

if phone.is_a?(IdealPostcodes::Types::PhoneNumber)
  puts "#{phone.international_format} #{phone.country} #{phone.original_carrier&.name}"
end
```

Include the country code. A UK number can start `+44`, `44` or `0044`. Your key needs phone validation enabled.

## Results

A valid number returns a `PhoneNumber` with:

| Reader | Example |
| --- | --- |
| `national_format` | `020 7112 8019` |
| `international_format` | `+44 20 7112 8019` |
| `iso_country` and `iso_country_2` | `GBR` and `GB` |
| `country` | `United Kingdom` |
| `original_carrier` | A `Carrier` for the network the number was first assigned to, with `name` and `network_type` such as `mobile` or `landline` |

`network_type` is one of `mobile`, `landline`, `landline_premium`, `landline_tollfree`, `mobile_or_landline`, `virtual`, `pager`, `shared_cost`, `uan`, `voicemail` or `unknown`, or `nil` when the network is not known. `mobile_or_landline` means the number range does not tell mobile and landline apart.

An invalid number returns an `InvalidPhoneNumber` with `valid` `false` and every other reader `nil`. It is not an error, so check the class before reading the formats.

## Current network

Add `current_carrier: true` alongside `query:` to fill `current_carrier` as well. A number can move to another network, so `original_carrier` alone can be out of date. Without the flag, `current_carrier` is still a `Carrier`, with every reader `nil`. The extra check can be slow, depending on the network, so allow for it in your [request timeout](https://docs.ideal-postcodes.co.uk/docs/sdks/ruby/setup#request-timeout).

## Cost

One lookup per request, including numbers that are invalid or fail to parse.

See [`phone_number_validation`](https://docs.ideal-postcodes.co.uk/docs/sdks/ruby/endpoints/phone-number-validation) for the keywords and the [phone validation guide](https://docs.ideal-postcodes.co.uk/docs/guides/phone-validation) for how the checks work.
