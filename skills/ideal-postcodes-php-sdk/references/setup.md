# Setup

Install `ideal-postcodes/sdk`, then create a client with your API key. The SDK needs PHP 8.3 or later and a PSR-18 HTTP client.

## Install
```bash
composer require ideal-postcodes/sdk
```

The SDK sends requests through whichever PSR-18 client and PSR-17 factories your project already has, found by `php-http/discovery`. With none installed, creating a client throws `MissingHttpClient`, an `IdealPostcodesException` whose message names a client to install. Add one:

```bash
composer require guzzlehttp/guzzle
```

Or Symfony HttpClient:

```bash
composer require symfony/http-client nyholm/psr7
```

## Create a client
Pass your API key to `IdealPostcodes::client()`.

```php title="client.php"
use IdealPostcodes\IdealPostcodes;

$client = IdealPostcodes::client('ak_test');
```

`IdealPostcodes::client()` and `IdealPostcodes::factory()->make()` return `IdealPostcodes\Client`, a final class that implements `IdealPostcodes\Contracts\ClientContract`. Type-hint the contract, so a test can pass its own implementation:

```php title="AddressService.php"
use IdealPostcodes\Contracts\ClientContract;
use IdealPostcodes\Types\AddressListItem;

final class AddressService
{
    public function __construct(private readonly ClientContract $client) {}

    /** @return list<AddressListItem> */
    public function addresses(string $postcode): array
    {
        return $this->client->lookup($postcode)->addresses;
    }
}
```

## Management Key
Key details, usage and logs, licensees and configurations need your Management Key, which begins `uk_`. Copy it from **User Token** on the Organisation page of [your Ideal Postcodes account](https://account.ideal-postcodes.co.uk/); account admins and developers can see it. Pass it as the second argument. It grants control of your account, so keep it on your server and out of version control.

```php title="management.php"
$client = IdealPostcodes::client('ak_test', getenv('IDPC_MANAGEMENT_KEY'));

$details = $client->keyDetails('ak_test');
echo $details->result->lookupsRemaining, PHP_EOL;
```

`getenv()` returns `false` when the variable is unset. The SDK treats `false`, `null` and an empty string as no key, so a client without a Management Key throws `MissingManagementKey` before sending a request that needs one.

## Client options
For anything beyond a key, build the client with the factory.

```php title="factory.php"
use GuzzleHttp\Client as Guzzle;
use IdealPostcodes\IdealPostcodes;

$client = IdealPostcodes::factory()
    ->withApiKey('ak_test')
    ->withManagementKey(getenv('IDPC_MANAGEMENT_KEY'))
    ->withHttpClient(new Guzzle(['timeout' => 5]))
    ->withHttpHeader('User-Agent', 'my-app/1.0')
    ->make();
```

| Method | Purpose |
| --- | --- |
| `withApiKey(string)` | Required. The API key, or a licensee key beginning `sl_` |
| `withManagementKey(string\|false\|null)` | The Management Key for account operations |
| `withBaseUri(string)` | Defaults to `https://api.ideal-postcodes.co.uk/v1` |
| `withHttpClient(ClientInterface)` | A PSR-18 client. Found by discovery when not set |
| `withRequestFactory(RequestFactoryInterface)` | A PSR-17 request factory. Found by discovery when not set |
| `withStreamFactory(StreamFactoryInterface)` | A PSR-17 stream factory for JSON bodies. Found by discovery when not set |
| `withHttpHeader(string, string)` | A header sent with every request. A `User-Agent` you set is sent ahead of the SDK and PHP versions, for example `my-app/1.0 ideal-postcodes-php-sdk/0.1.0 php/8.4.1` |

## Request timeout
Set it on the HTTP client. The SDK has no timeout of its own, so the client's rules apply. A request that runs past the limit throws `TransporterException`, as described in [error handling](https://docs.ideal-postcodes.co.uk/docs/sdks/php/errors).

```php title="timeout.php"
$client = IdealPostcodes::factory()
    ->withApiKey('ak_test')
    ->withHttpClient(new GuzzleHttp\Client(['timeout' => 5, 'connect_timeout' => 2]))
    ->make();
```

With Symfony HttpClient, wrap it in `Psr18Client`. Its `max_duration` caps the whole request; its `timeout` caps idle time between bytes.

```php title="timeout-symfony.php"
use Symfony\Component\HttpClient\HttpClient;
use Symfony\Component\HttpClient\Psr18Client;

$client = IdealPostcodes::factory()
    ->withApiKey('ak_test')
    ->withHttpClient(new Psr18Client(HttpClient::create(['max_duration' => 5, 'timeout' => 2])))
    ->make();
```

## Credentials
The API key goes in the `Authorization` header of every address, place, email and phone request. The Management Key goes in the same header of every key, licensee and configuration request, and nowhere else. `keyAvailability()` and `retrieveConfig()` send no credentials.

To bill a single request to a licensee, pass its key as the `api_key` query parameter. It takes the place of the header for that request.

```php title="licensee.php"
$licenseeKey = getenv('LICENSEE_KEY') ?: throw new RuntimeException('LICENSEE_KEY is not set');

$response = $client->postcodes('BR8 7RE', ['api_key' => $licenseeKey]);
```

## User-Agent

Every request carries `User-Agent: ideal-postcodes-php-sdk/<version> php/<PHP version>`, such as `ideal-postcodes-php-sdk/0.1.3 php/8.4.1`. The header holds no credentials or address data.
