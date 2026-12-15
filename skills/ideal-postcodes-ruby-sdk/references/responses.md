# Responses

Every method returns an object built from the API's JSON, with one reader per field under the API's own name. `[]` reads any field by name, and `to_h` returns the decoded body.

```ruby title="fields.rb"
response = client.resolve_address("paf_2670849")
address = response.result

puts address.line_1    # reader
puts address["line_1"] # the API's field name, same value
```

## Field names

Readers use the API's field names verbatim: `line_1`, `post_town`, `udprn`. A few fields are camelCase in the API, such as `dailyCount` and `hasMore`; each also has a snake_case alias, `daily_count` and `has_more`. Native records keep their source dataset's names, so a Korean address has readers such as `법정동코드` and a Danish one `wgs84koordinat_længde`.

## Missing and unknown fields

A field the API leaves out reads as `nil` and a list as `[]`, so a filtered request or an optional field never raises. A value of an unexpected shape comes back as decoded rather than raising: a string where a record is expected stays a string. A field the API adds after your SDK version has no reader yet, but `[]` and `to_h` return it, so you can read it before you upgrade.

## Raw hash

Call `to_h` on any response or nested object. It returns the decoded body with the API's field names, unknown fields included, so it round-trips through `JSON.generate`. The hash is frozen; `dup` it to change it.

```ruby title="hash.rb"
data = response.to_h
puts JSON.pretty_generate(data)
```

Two objects are `==` when they are the same class and hold the same body.

## Types

| Module | Holds |
| --- | --- |
| `IdealPostcodes::Responses` | One class per operation response, such as `PostcodeResponse` and `AutocompleteResponse`. Each has `code`, `message` and `result` |
| `IdealPostcodes::Types` | Everything inside a result: `Address`, `AddressListItem`, `UkAddressSuggestion`, `Licensee`, `Config` and the native records |

The gem's `sig/` directory has an RBS signature for every class, reader and method, so Steep, Ruby LSP and other RBS tools check the keywords you pass and the readers you call.

To check your code with Steep, add `steep` to your Gemfile's development group and name the gem as a `library` in a `Steepfile`:

```ruby title="Steepfile"
target :app do
  check "app"
  library "ideal_postcodes"
end
```

Run `bundle exec steep check`. A misspelt keyword, a missing argument or a reader the result does not have fails the check.

## Union results

Some results come in one of several forms, and the SDK picks the class that matches. Check with `is_a?` or `case`.

| Field | Classes |
| --- | --- |
| `find_address` hits | `UkAddressSuggestion` with a `udprn`, or `AddressSuggestion` for addresses outside the UK |
| `address_cleanse` result | `GbrCleanseMatch` with a `match` address, or `GbrCleanseNoMatch` |
| `email_validation` result | `Email`, or `UnknownEmail` when deliverability cannot be checked |
| `phone_number_validation` result | `PhoneNumber`, or `InvalidPhoneNumber` |

```ruby title="union.rb"
case (result = client.address_cleanse(query: "9 Malyons Rd, Swanley, BR8").result)
when IdealPostcodes::Types::GbrCleanseMatch
  puts "#{result.match.postcode} with confidence #{result.confidence}"
when IdealPostcodes::Types::GbrCleanseNoMatch
  puts "No match"
end
```

A `GbrCleanseMatch` comes back for weak or nonsense input too, so check its scores before you use it. See [match or no match](./address-cleanse.md#match-or-no-match).

## New values

The SDK never checks values against the spec, so a fixed set such as `premise_match` on a cleanse result can gain a value without breaking anything: compare against the values you handle and fall through for the rest. The RBS signatures list the known values in a comment.

## Native records

`native` on an `Address` is the raw record from the address's source dataset, as a class named for the dataset: `PafAddress` for Royal Mail PAF, `AbpAddress` for AddressBase Premium, `UspsAddress` for the United States and so on. The `dataset` field on the address says which. A dataset the SDK does not know yet comes back as a plain hash, so a new dataset never breaks your integration. `native` is `nil` when the API sends no record.

```ruby title="native.rb"
address = client.resolve_address("paf_2670849").result

puts address.native.delivery_point_suffix if address.native.is_a?(IdealPostcodes::Types::PafAddress)
```

The [data sources](https://docs.ideal-postcodes.co.uk/docs/data) pages document every dataset's fields.
