# `client.AddressCleanseAsync()`

Returns the closest match for a freeform address, with match levels for each element. The more impaired the input, the harder it is to cleanse.

## Match or no match

Cleanse returns the nearest address whenever its search finds any candidate at all. Weak or nonsense input therefore usually comes back as an address in `match` with a low `confidence` and `fit` and its match levels at `MISSING`, not as a no-match. Decide whether a result is usable from its scores, not from its shape.

A no-match has `match` set to null, `count`, `fit` and `confidence` at 0 and every match level at `NO_MATCH`. It is returned only when the input is too short to search or the search finds no candidate.

## Cost

A response with an address in `match` costs a lookup, whatever its `confidence`. A no-match is free.

## Countries

Cleanse defaults to the UK. Pass `context` with an ISO 3166-1 alpha-3 country code to cleanse an address elsewhere, e.g. `context=USA` or `context=FRA`. The address datasets your key is licensed for decide which countries it can cleanse.

In Canada (`context=CAN`), cleanse is SERP certified under Canada Post's Software Evaluation and Recognition Program: a key with `serp` enabled cleanses against Canada Post address data, and `match.native` carries the validation record. Without it, Canada cleanses against the National Address Register (NAR).

The response shape is the same for every country: a standardised address in `match`, the raw source record in `match.native` and the same confidence, fit and Match Level indicators. The Match Levels and confidence score are at their most discriminating for the UK, where cleanse runs against purpose-built indexes; elsewhere they are computed from the country's address dataset.

## Confidence score

Two scores, each from 0 to 1, describe a match from opposite sides:

- `confidence` is the share of the matched address that your input confirms. Each incorrect, missing or misspelt element lowers it, so an input without a postcode or post town scores lower even when the address is right. It is also lowered when another address matches the input nearly as well.
- `fit` is the share of your input found in the matched address. Words the address does not explain lower it, so a wrong address scores a low fit.

`count` is the number of candidate addresses the search considered, up to 10.

Each element of the matched address also gets a Match Level:

| Level | Meaning |
| --- | --- |
| `FULL` | The element appears in the input in full |
| `PARTIAL` | The element appears in the input with small differences, such as an abbreviation or a typo |
| `INCORRECT` | Only a trace of the element appears in the input. Words that happen to share a few letters with the element can produce this, even when the input has no such element |
| `MISSING` | The element does not appear in the input |
| `NA` | The matched address has no such element, such as an organisation on a residential address |
| `NO_MATCH` | Returned only on a no-match |

Typical UK results:

| Input | `confidence` | `fit` |
| --- | --- | --- |
| Full address with postcode (`9 Malyons Road, Hextable, BR8 7RE`) | 0.82 | 1 |
| Correct address without postcode or post town (`9 malyons rd hextable`) | 0.49 | 0.89 |
| Address that does not exist (`Flat 2, 1 Nowhere Lane, Atlantis AT1 1AA`) | 0.24 | 0.47 |
| Nonsense (`asdf qwerty`) | 0 | 0 |

### Choosing a confidence score threshold

Confidence alone does not separate a wrong address from a correct one given with little detail: both can score around 0.2 to 0.3. Read `fit` alongside it. A reasonable starting rule is to accept a match when `fit` is at least 0.8 and `confidence` is at least 0.2, then tune both against your own data.

Inputs differ widely between address cleanse projects. Within a project, though, they tend to repeat the same errors. Some datasets are keyed in by hand and prone to typos. Others have a persistently missing data point such as organisation name or postcode. There is no absolute threshold. Set it project by project, based on the systematic errors in the data and your business goals.

To set a threshold, load a subset of the dataset into a spreadsheet application like Excel and sort on the score. Scrolling from top to bottom shows matches from best to worst. As you reach the lower quality searches you can judge roughly:

- Which confidence scores indicate ambiguous matches (i.e. up to building level only)
- Which confidence scores indicate a poor or no match (i.e. the nearest matching address is too far from the input address)

Depending on your business goals, you can also use the Match Levels to determine an acceptable match. You may need to match only up to the thoroughfare or building name, or accurate organisation names may matter.

## Endpoint

`POST /cleanse/addresses`

See the [API reference](https://docs.ideal-postcodes.co.uk/docs/api/address-cleanse) for this endpoint.

## Signature

```csharp
Task<CleanseResponse> AddressCleanseAsync(AddressCleanseBody body, AddressCleanseParams? query = null, CancellationToken cancellationToken = default)
```

## Arguments

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| `body` | `AddressCleanseBody` | yes | The JSON request body. Fields under [Request body](#request-body). |
| `query` | `AddressCleanseParams` | no | Query parameters. Fields under [Query parameters](#query-parameters). |
| `cancellationToken` | `CancellationToken` | no | Cancels the request. |

## Query parameters

Set these on the `query` argument. Each property is the name in PascalCase, such as `PostTown` for `post_town`; required fields are constructor arguments.

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| `tags` | `string` | no | A comma-separated list of tags to record against the lookups this request charges, such as the page or form it came from. |
| `remove_organisation` | `string` | no | Removes organisation and department names from the address lines (`line_1`, `line_2`, ...). Remaining lines move up. Useful when delivering to people rather than businesses. |
| `context` | `string` | no | Identify the country of the address to cleanse. Defaults to UK (GBR) |

## Request body

Set these on the `body` argument. Each property is the name in PascalCase, such as `PostTown` for `post_town`; required fields are constructor arguments. A property left `null` is not sent.

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| `query` | `string` | yes | Freeform address input to cleanse |
| `postcode` | `string` | no | Optionally specify the postal code for the address. |
| `post_town` | `string` | no | Optionally specify the city or town of the address. |
| `county` | `string` | no | Optionally specify the county of the address. |

## Response

`CleanseResponse`. Fields are properties in PascalCase, such as `response.Result`; fields this SDK version does not know are kept in `AdditionalProperties`. See [responses](../responses.md).

## Result fields

`result` holds these fields, named as the API sends them.

| Name | Description |
| ---- | ----------- |
| `query` | The address searched, which is your query with any `postcode`, `post_town` or `county` from the request appended. |
| `match` | The nearest address. Weak or nonsense input still returns one, so check `confidence` and `fit` before using it. |
| `count` | The number of candidate addresses the search considered, up to 10. Cleanse returns the closest one. |
| `fit` | The share of your input found in the matched address, from 0 to 1. Words the address does not explain lower it, so a wrong address scores a low fit. Elements you leave out do not lower it. Read it alongside `confidence`: a correct address given with little detail and a wrong address can have similar confidence, but the wrong one has the lower fit. |
| `confidence` | The share of the matched address that your input confirms, from 0 to 1. Each incorrect, missing or misspelt element lowers it, so an input without a postcode or post town scores lower even when the address is right. It is also lowered when another address matches the input nearly as well. 0 means no element of the matched address appears in the input: the address is a guess, but it is still returned and still costs a lookup. |
| `organisation_match` | How closely the organisation of the matched address appears in the input. FULL: appears in the input in full. PARTIAL: appears with small differences, such as an abbreviation or a typo. INCORRECT: only a trace appears in the input. MISSING: does not appear in the input. NA: the matched address has no such element. One of `FULL`, `PARTIAL`, `INCORRECT`, `MISSING`, `NA`, `NO_MATCH`. |
| `premise_match` | How closely the premise of the matched address appears in the input. FULL: appears in the input in full. PARTIAL: appears with small differences, such as an abbreviation or a typo. INCORRECT: only a trace appears in the input. MISSING: does not appear in the input. NA: the matched address has no such element. One of `FULL`, `PARTIAL`, `INCORRECT`, `MISSING`, `NA`, `NO_MATCH`. |
| `postcode_match` | How closely the postcode of the matched address appears in the input. FULL: appears in the input in full. PARTIAL: appears with small differences, such as an abbreviation or a typo. INCORRECT: only a trace appears in the input. MISSING: does not appear in the input. NA: the matched address has no such element. One of `FULL`, `PARTIAL`, `INCORRECT`, `MISSING`, `NA`, `NO_MATCH`. |
| `thoroughfare_match` | How closely the street of the matched address appears in the input. FULL: appears in the input in full. PARTIAL: appears with small differences, such as an abbreviation or a typo. INCORRECT: only a trace appears in the input. MISSING: does not appear in the input. NA: the matched address has no such element. One of `FULL`, `PARTIAL`, `INCORRECT`, `MISSING`, `NA`, `NO_MATCH`. |
| `locality_match` | How closely the locality of the matched address appears in the input. FULL: appears in the input in full. PARTIAL: appears with small differences, such as an abbreviation or a typo. INCORRECT: only a trace appears in the input. MISSING: does not appear in the input. NA: the matched address has no such element. One of `FULL`, `PARTIAL`, `INCORRECT`, `MISSING`, `NA`, `NO_MATCH`. |
| `post_town_match` | How closely the post town of the matched address appears in the input. FULL: appears in the input in full. PARTIAL: appears with small differences, such as an abbreviation or a typo. INCORRECT: only a trace appears in the input. MISSING: does not appear in the input. NA: the matched address has no such element. One of `FULL`, `PARTIAL`, `INCORRECT`, `MISSING`, `NA`, `NO_MATCH`. |

## Errors

An HTTP error throws `ApiException` with the `StatusCode`, the API error `Code` and the raw `Body`. A success response whose body cannot be read throws `UnserializableResponseException`. Network failures and cancellation throw `HttpClient`'s own `HttpRequestException` and `OperationCanceledException`. See [error handling](../errors.md).

## Example

```csharp title="address-cleanse.cs"
using IdealPostcodes;

using var client = new IdealPostcodesClient("ak_test");

var response = await client.AddressCleanseAsync(new AddressCleanseBody("9 Malyons Rd, Swanley, BR8")
{
    Postcode = "BR8 7RE",
});

if (response.Result is GbrCleanseMatch result)
{
    Console.WriteLine($"{result.Match.Line1}, {result.Match.Postcode}");
    Console.WriteLine($"Confidence: {result.Confidence}");
    Console.WriteLine($"Postcode match: {result.PostcodeMatch}");
}
else if (response.Result is GbrCleanseNoMatch noMatch)
{
    Console.WriteLine($"No match for {noMatch.Query}");
}
```
