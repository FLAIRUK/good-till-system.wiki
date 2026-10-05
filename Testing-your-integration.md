<p align="right"><sub><a href="Home">Goodtill for Laravel</a> · <a href="https://github.com/FLAIRUK/good-till-system">Repository</a> · <a href="https://packagist.org/packages/flairuk/good-till-system">Packagist</a></sub></p>

# Testing your integration

## 🔌 Faking the API

The client uses Laravel's HTTP client, so `Http::fake()` works in your own tests:

```php
Http::fake([
    'api.thegoodtill.com/api/login' => Http::response(['token' => 'test']),
    'api.thegoodtill.com/api/products' => Http::response(['status' => true, 'data' => []]),
]);
```

Fake the login as well as the endpoint you're testing: the first request logs in, and the token is cached after that.

<br>

## 🧪 A test the way the package does it

The package's own tests ([`tests/`](https://github.com/FLAIRUK/good-till-system/blob/master/tests)) set up credentials, an array cache and a single attempt with no retry delay, block any request that isn't faked, and fake the login on every test. You can do the same in your app:

```php
namespace Tests\Feature;

use FLAIRUK\GoodTillSystem\Facades\GoodTill;
use Illuminate\Http\Client\Request;
use Illuminate\Support\Facades\Http;
use Tests\TestCase;

class GoodtillSyncTest extends TestCase
{
    protected const BASE = 'https://api.thegoodtill.com/api';

    protected function setUp(): void
    {
        parent::setUp();

        config([
            'goodtill.cache_store' => 'array',
            'goodtill.subdomain' => 'teststore',
            'goodtill.username' => 'api-user',
            'goodtill.password' => 'secret',
            'goodtill.retry' => [1, 0],
        ]);
    }

    /**
     * Fake a successful login plus the given endpoint responses.
     */
    protected function fakeGoodtill(array $responses = []): void
    {
        Http::preventStrayRequests();

        Http::fake($responses + [
            self::BASE.'/login' => Http::response(['token' => 'token-1', 'user_level' => 'store_owner']),
        ]);
    }

    public function test_it_imports_products(): void
    {
        $this->fakeGoodtill([
            self::BASE.'/products' => Http::response(['status' => true, 'data' => [
                ['id' => 'p1', 'product_name' => 'Berliner Pilsner'],
            ]]),
        ]);

        $this->artisan('app:import-products')->assertSuccessful();   // your own code

        Http::assertSent(fn (Request $request) => $request->url() === self::BASE.'/products'
            && $request->hasHeader('Authorization', 'Bearer token-1'));
    }
}
```

> [!IMPORTANT]
> Set the three credentials in your test config. With any of them empty, the client throws `AuthenticationException` (`Goodtill password is not configured. …`) before any request, so your fakes are never reached.

<br>

## 📝 Things to know

| | |
| --- | --- |
| **Config is read once** | `GoodTill` and `TokenManager` are singletons that copy the config when they are first resolved. If you change `goodtill.*` config after that, forget them so the change is picked up (see below). Setting config in `setUp()`, before anything resolves the client, avoids this. |
| **The token is cached** | A token cached by an earlier test is reused, so the login fake isn't hit. Set `goodtill.cache_store` to `array` in tests (it overrides `GOOD_TILL_CACHE_STORE` from your `.env`), or call `GoodTill::tokens()->forget()`. |
| **Query strings** | GETs with a query have it in the URL, so end the pattern with `*`: `self::BASE.'/external/get_sales_details*'`. |
| **First match wins** | Patterns are checked in the order they were faked, and a later `Http::fake()` call in the same test adds to the list rather than replacing it. Put specific URLs before wildcards: `get_sales*` also matches `get_sales_details`. |
| **Retries** | GETs that get a 5xx are retried with a 250 ms sleep by default. `'goodtill.retry' => [1, 0]` makes one attempt with no sleep; set it higher to test the retry. |
| **Writes and reads** | `$request['field']` reads the JSON body of a write and the query of a GET, so the same assertion style works for both. |

To change config inside a test:

```php
config(['goodtill.outlet_id' => 'default-outlet']);
$this->app->forgetInstance(\FLAIRUK\GoodTillSystem\GoodTill::class);
$this->app->forgetInstance(\FLAIRUK\GoodTillSystem\TokenManager::class);   // only for credential or cache changes
GoodTill::clearResolvedInstances();
```

<br>

## 🧩 Recipes

**A `{"status": false}` response:**

```php
use FLAIRUK\GoodTillSystem\Exceptions\GoodTillException;

$this->fakeGoodtill([
    self::BASE.'/sale' => Http::response(['status' => false, 'message' => 'The selected payments.1.method is invalid.']),
]);

$this->expectException(GoodTillException::class);
$this->expectExceptionMessage('The selected payments.1.method is invalid.');

GoodTill::sales()->create(['sales_items' => []]);
```

**Paging through sale details** with `Http::sequence()`:

```php
$page = fn (int $n) => array_map(fn ($i) => ['sales_id' => "s{$i}"], range(1, $n));

$this->fakeGoodtill([
    self::BASE.'/external/get_sales_details*' => Http::sequence()
        ->push(['status' => true, 'data' => $page(50)])
        ->push(['status' => true, 'data' => $page(7)]),
]);

$sales = iterator_to_array(GoodTill::sales()->eachDetailBetween(now()->subDay(), now()), false);

count($sales);   // 57
```

**The outlet header:**

```php
GoodTill::forOutlet('other-outlet')->products()->all();

Http::assertSent(fn (Request $request) => $request->url() === self::BASE.'/products'
    && $request->hasHeader('Outlet-Id', 'other-outlet'));
```

**A revoked token** (a `401`, then success after a fresh login):

```php
Http::fake([
    self::BASE.'/login' => Http::sequence()
        ->push(['token' => 'revoked'])
        ->push(['token' => 'token-2']),
    self::BASE.'/outlets' => Http::sequence()
        ->push(['message' => 'Unauthorised'], 401)
        ->push(['status' => true, 'data' => [['id' => 'o1']]]),
]);

GoodTill::outlets()->all();   // [['id' => 'o1']]
Http::assertSentCount(4);     // login, outlets (401), login, outlets
```

**The status command:**

```php
$this->fakeGoodtill([
    self::BASE.'/outlets' => Http::response(['status' => true, 'data' => [
        ['id' => 'o1', 'outlet_name' => 'Main Outlet'],
    ]]),
]);

$this->artisan('goodtill:status')
    ->expectsTable(['Outlet ID', 'Name'], [['o1', 'Main Outlet']])
    ->assertSuccessful();
```

<br>

## 🧑‍🔬 Against a real account

Goodtill can give you a test account: request one from dev@thegoodtill.com. Use a dedicated store owner or admin user for it, and check the connection with `php artisan goodtill:status`.

<br>

## 🛠️ The package's own tests

```bash
composer test
```
