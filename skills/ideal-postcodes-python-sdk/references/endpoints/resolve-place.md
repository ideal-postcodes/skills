# `resolve_place`

Returns the full place for a place ID taken from a `/places` suggestion.

On top of the fields carried by the suggestion, the response adds coordinates, language and the underlying dataset record.

Each request decrements your lookup balance. An unknown ID returns `404`.

## Endpoint

`GET /places/{place}`

See the [API reference](https://docs.ideal-postcodes.co.uk/docs/api/resolve-place) for this endpoint.

## Import

```python
from ideal_postcodes import IdealPostcodes
```

Call `resolve_place` on the `IdealPostcodes` client. Path parameters are positional; query and body parameters are keyword-only.

## Path parameters

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| `place` | `str` | yes | ID of place suggestion |

## Query parameters

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| `tags` | `str` | no | A comma-separated list of tags to record against the lookups this request charges, such as the page or form it came from. They appear in key logs, and key usage can be filtered by them. |

## Response type

```python
from ideal_postcodes.types import ResolvePlaceResult
```

`ResolvePlaceResult` is an alias of `Place`, from the same module.

## Errors

Unsuccessful HTTP responses raise `APIError` or a subclass, with the HTTP `status` and the API error `code` and `message`. Connection failures and timeouts raise `TransportError`. Unexpected responses raise `ProtocolError`. All derive from `ClientError`. A result that does not match the spec is returned unvalidated with a `ResponseValidationWarning`. See [error handling](../errors.md).

## Example

```python title="resolve_place.py"
from ideal_postcodes import IdealPostcodes

with IdealPostcodes("ak_test") as client:
    place = client.resolve_place("geonames_2643743")
```
