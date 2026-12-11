# Phone validation

`phoneNumberValidation()` checks whether a phone number is valid and returns it in national and international format, with its country and network.

```php title="phone.php"
use IdealPostcodes\IdealPostcodes;
use IdealPostcodes\Types\PhoneNumber;

$client = IdealPostcodes::client('ak_test');
$phone = $client->phoneNumberValidation(['query' => '+44 20 7112 8019'])->result;

if ($phone instanceof PhoneNumber) {
    echo $phone->internationalFormat, ' ', $phone->country, ' ', $phone->originalCarrier?->name, PHP_EOL;
}
```

Include the country code. A UK number can start `+44`, `44` or `0044`. Your key needs phone validation enabled.

## Result
A valid number returns a `PhoneNumber` with:

| Property | Example |
| --- | --- |
| `nationalFormat` | `020 7112 8019` |
| `internationalFormat` | `+44 20 7112 8019` |
| `isoCountry` and `isoCountry2` | `GBR` and `GB` |
| `country` | `United Kingdom` |
| `originalCarrier` | A `Carrier` for the network the number was first assigned to, with `name` and `networkType` such as `mobile` or `landline` |

`networkType` is one of `mobile`, `landline`, `landline_premium`, `landline_tollfree`, `mobile_or_landline`, `virtual`, `pager`, `shared_cost`, `uan`, `voicemail` or `unknown`, or `null` when the network is not known. `mobile_or_landline` means the number range does not tell mobile and landline apart.

An invalid number returns an `InvalidPhoneNumber` with `valid` `false` and every other property `null`. It is not an error, so check the class before reading the formats.

## Current network
Add `'current_carrier' => 'true'` alongside `query` to fill `currentCarrier` as well. Pass the string `'true'`, not PHP `true`. A number can move to another network, so `originalCarrier` alone can be out of date. Without the flag, `currentCarrier` is still a `Carrier`, with every property `null`. The extra check can be slow, depending on the network, so allow for it in your [request timeout](https://docs.ideal-postcodes.co.uk/docs/sdks/php/setup#request-timeout).

## Cost
One lookup per request, including numbers that are invalid or fail to parse.

See [`phoneNumberValidation()`](https://docs.ideal-postcodes.co.uk/docs/sdks/php/endpoints/phone-number-validation) for the parameters and the [phone validation guide](https://docs.ideal-postcodes.co.uk/docs/guides/phone-validation) for how the checks work.
