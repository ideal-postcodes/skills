# Error handling

Every failure the SDK raises derives from `ClientError`. An unsuccessful HTTP response raises `APIError` or one of its subclasses. A network failure raises `TransportError`, and an unexpected response raises `ProtocolError`.

## Exceptions

| Exception | Raised when |
| --- | --- |
| `AuthenticationError` | HTTP `401` or `403`: the key or Management Key is wrong, or lacks permission |
| `PaymentRequiredError` | HTTP `402`: the balance is empty, or a lookup limit is reached |
| `NotFoundError` | HTTP `404`, such as an unknown postcode. `suggestions` holds any postcode suggestions |
| `RateLimitError` | HTTP `429`, or `503` with no API code. Code `4292` is the per-IP [rate limit](https://docs.ideal-postcodes.co.uk/docs/guides/error-codes#4292), `4290` a server-side timeout and `4291` a flagged key that a retry will not clear |
| `ServerError` | Any other HTTP `5xx` |
| `APIError` | Any other unsuccessful HTTP response. Base class of the five above |
| `TransportError` | The request failed before a response arrived, such as a connection error or timeout. `__cause__` holds the HTTPX exception; a timeout is an `httpx.TimeoutException` |
| `ProtocolError` | The response was not a valid success envelope, had an unexpected success status or its result was the wrong JSON type, such as a list instead of an object |

The SDK checks arguments against the API's schema before it sends a request. A wrong type or a missing settings key raises `TypeError`; a value out of range, too long or not matching its pattern raises `ValueError`. It does not check option values, so the API can add new ones.

## Responses that do not match the spec

If the API returns a result that breaks the response schema, such as a missing required field or a field of the wrong type, the SDK returns it rather than raising and emits a `ResponseValidationWarning`. The warning names the method and the field paths, never the values. Fields that match are typed as usual; a field that does not keeps the raw value, and a missing field raises `AttributeError` when read. Calling `model_dump()` on such a result can print Pydantic serializer warnings that include values, so pass `warnings=False` if you log it.

To fail instead, turn the warning into an error:

```python
import warnings

from ideal_postcodes import ResponseValidationWarning

warnings.simplefilter("error", ResponseValidationWarning)
```

## APIError attributes

| Attribute | Contents |
| --- | --- |
| `status` | HTTP status, such as `404` |
| `code` | API error code, such as `4040`. `0` when the body has none |
| `message` | API error message |
| `body` | Parsed JSON body as a dictionary |
| `retry_after` | Raw `Retry-After` header, or `None` |

```python title="errors.py"
from ideal_postcodes import APIError, IdealPostcodes, NotFoundError

with IdealPostcodes("ak_test") as client:
    try:
        addresses = client.postcodes("BR8 7RV")
    except NotFoundError as error:
        print("Postcode not found", error.suggestions)
    except APIError as error:
        print(error.status, error.code, error.message)
```

The exception's string holds the status, code and API message. The message and `body` can echo the address or postcode you sent, so treat them as personal data when you log them. The [error codes guide](https://docs.ideal-postcodes.co.uk/docs/guides/error-codes) lists each code and how to fix it.

## Retries

The SDK does not retry. A timed-out request may still have been processed and charged, so the SDK leaves retries to you. `RateLimitError` covers every `429`, so check its `code` before retrying:

| Status | `code` | Cause | Retry |
| --- | --- | --- | --- |
| `429` | `4292` | Too many requests from your IP address | Yes, after its `Retry-After` delay (1 second) |
| `429` | `4290` | Address cleanse or phone validation ran past its time limit | Once, after a short pause |
| `429` | `4291` | A key under two days old was flagged as high risk | Never. See [4291](https://docs.ideal-postcodes.co.uk/docs/guides/error-codes#4291) |
| `5xx` | any | Server or gateway error | Yes, a bounded number of times |

Retry `ServerError` and `TransportError` with a bounded number of attempts. `retry_after` is either a number of seconds or an HTTP date. The [error codes guide](https://docs.ideal-postcodes.co.uk/docs/guides/error-codes#4292) explains each code.
