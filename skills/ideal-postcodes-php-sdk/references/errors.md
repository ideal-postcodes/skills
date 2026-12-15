# Error handling

An HTTP error throws `ApiException`. A failed connection throws `TransporterException`. Every exception the SDK throws implements `IdealPostcodesException`.

## ApiException
`ApiException` carries the HTTP status, the API error code and the decoded body.

| Member | Contents |
| --- | --- |
| `getStatusCode()` | HTTP status, such as `404` |
| `getCode()` | API error code, such as `4040`. `0` when the body carries none |
| `getMessage()` | API error message, or the HTTP reason phrase |
| `getBody()` | Decoded JSON body as an array, or the raw text when it is not JSON |
| `getResponse()` | The PSR-7 response |

```php title="errors.php"
use IdealPostcodes\Exceptions\ApiException;
use IdealPostcodes\IdealPostcodes;

$client = IdealPostcodes::client('ak_test');

try {
    $response = $client->postcodes('BR8 7RV');
    print_r($response->result);
} catch (ApiException $e) {
    if ($e->getCode() === 4040) {
        echo 'Postcode not found. Try: ', implode(', ', $e->getBody()['suggestions']), PHP_EOL;
    } else {
        echo $e->getStatusCode(), ' ', $e->getCode(), ' ', $e->getMessage(), PHP_EOL;
    }
}
```

The message and body can echo the address or postcode you sent, so treat them as personal data when you log them. The [error codes guide](https://docs.ideal-postcodes.co.uk/docs/guides/error-codes) lists each code and how to fix it. For postcode lookups, `lookup()` handles the `4040` case for you and returns the suggestions instead of throwing. See [postcode lookup](./postcode-lookup.md).

## Other exceptions
| Exception | When |
| --- | --- |
| `TransporterException` | The PSR-18 client could not complete the request: DNS, connection, TLS or timeout failure. The client's own exception is `getPrevious()` |
| `UnserializableResponse` | A success response whose body is not a JSON object |
| `MissingApiKey` | `IdealPostcodes::client('')` or a factory with no API key. It also extends `InvalidArgumentException` |
| `MissingManagementKey` | A key, licensee or configuration operation on a client with no Management Key. Thrown before any request is sent |
| `MissingHttpClient` | Creating a client found no PSR-18 client or PSR-17 factory. Install one, such as `guzzlehttp/guzzle`, or pass it with `withHttpClient()`. The discovery exception is `getPrevious()` |

## Catch every SDK error
Catch `IdealPostcodesException`. It is an interface every SDK exception implements, so one catch covers API errors, transport failures and configuration mistakes.

```php title="catch-all.php"
use IdealPostcodes\Exceptions\IdealPostcodesException;

try {
    $response = $client->findAddress(['query' => '9 Malyons Road']);
} catch (IdealPostcodesException $e) {
    error_log($e->getMessage());
}
```

## Retries

The SDK never retries. A timed-out request may still have been processed and charged, so retries are left to you. Decide from the `ApiException`'s status and code:

| Status | `getCode()` | Cause | Retry |
| --- | --- | --- | --- |
| `429` | `4292` | Too many requests from your IP address | Yes, after its `Retry-After` delay (1 second) |
| `429` | `4290` | Address cleanse or phone validation ran past its time limit | Once, after a short pause |
| `429` | `4291` | A key under two days old was flagged as high risk | Never. See [4291](https://docs.ideal-postcodes.co.uk/docs/guides/error-codes#4291) |
| `5xx` | any | Server or gateway error | Yes, a bounded number of times |

Retry a `TransporterException` like a `5xx`. `getResponse()` holds the `Retry-After` header. The [error codes guide](https://docs.ideal-postcodes.co.uk/docs/guides/error-codes#4292) explains each code.

## Timeouts and connection failures
Both throw `TransporterException`. The cause is the HTTP client's own exception in `getPrevious()`. With Guzzle, a timeout and a refused connection both arrive as `GuzzleHttp\Exception\ConnectException`, with the detail in its message.
