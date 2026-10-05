<p align="right"><sub><a href="Home">Goodtill for Laravel</a> · <a href="https://github.com/FLAIRUK/good-till-system">Repository</a> · <a href="https://packagist.org/packages/flairuk/good-till-system">Packagist</a></sub></p>

# Errors and retries

## 🚨 Exceptions

| Exception | Thrown when | `getCode()` |
| --- | --- | --- |
| `FLAIRUK\GoodTillSystem\Exceptions\GoodTillException` | Goodtill answers with a 4xx or 5xx status, or with `{"status": false}` | the HTTP status (`200` for a `{"status": false}` response) |
| `FLAIRUK\GoodTillSystem\Exceptions\AuthenticationException` | logging in fails: bad credentials, an operator account, or missing config. Extends `GoodTillException` | the HTTP status, or `0` when no request was made |
| `Illuminate\Http\Client\ConnectionException` | Goodtill can't be reached at all (DNS, refused connection, timeout), after any retries | |

`GoodTillException` extends `RuntimeException` and has a public, read-only `response` property: the `Illuminate\Http\Client\Response`, or `null` when there was none.

```php
use FLAIRUK\GoodTillSystem\Exceptions\AuthenticationException;
use FLAIRUK\GoodTillSystem\Exceptions\GoodTillException;

try {
    GoodTill::sales()->create($data);
} catch (AuthenticationException $e) {
    // bad credentials, operator account, or missing config
} catch (GoodTillException $e) {
    $e->getMessage();          // "Goodtill API request failed (200): The selected payments.1.method is invalid."
    $e->getCode();             // 200
    $e->response?->json();     // the full response
}
```

> [!WARNING]
> A connection failure is **not** wrapped in `GoodTillException`. Catch `Illuminate\Http\Client\ConnectionException` as well if your code must handle Goodtill being unreachable. `php artisan goodtill:status` catches both, and reports an unreachable host as "Could not reach Goodtill: …" (since 1.0.1).

<br>

## 💬 The message

The message is `Goodtill API request failed (<status>): ` followed by the first of these that is present: Goodtill's `message`, its `error`, or the HTTP reason phrase.

| Response | Message |
| --- | --- |
| `404 {"message": "Not found"}` | `Goodtill API request failed (404): Not found` |
| `503` with no body | `Goodtill API request failed (503): Service Unavailable` |
| `200 {"status": false, "message": "The selected payments.1.method is invalid."}` | `Goodtill API request failed (200): The selected payments.1.method is invalid.` |

Login failures have their own messages. See [[Authentication and tokens]].

<br>

## 🟡 `200 {"status": false}`

Goodtill signals some failures, validation errors in particular, with a `200` response whose body has `"status": false` and a `message`. The client treats any response whose JSON body has `status` set to the boolean `false` as a failure and throws `GoodTillException`, just as for an error status.

Successful responses have their `data` returned; see [[Resources]].

<br>

## 🔁 Which requests are retried

| Request | Retried? | When |
| --- | --- | --- |
| `GET` | Yes | on a connection error or a 5xx response, using `goodtill.retry` |
| `POST`, `PUT`, `PATCH`, `DELETE` | No | never after a connection error or a 5xx |
| Any method | Once | after a `401`, with a fresh login (see below) |

`goodtill.retry` is `[times, sleep milliseconds]`, `[2, 250]` by default. `times` is the total number of attempts, so by default a GET is tried twice, 250 ms apart. 4xx responses other than `401` are not retried.

Writes are never retried on a timeout or a 5xx because the first attempt may have reached Goodtill: retrying a write could, for example, record a sale twice. If a write throws, check in Goodtill whether it happened before sending it again.

> [!NOTE]
> Some reads are `POST`s in Goodtill's API, and are not retried either: `reports()->salesSummary()`, `reports()->productsSummary()` and `staffClockRecords()->find()`.

<br>

## 🔑 Re-login on a 401

Any request that gets a `401`, read or write, makes the client forget the cached token, log in again and send the request once more. A `401` means Goodtill rejected the token and did not process the request, so this cannot duplicate a write. If the second attempt also fails, it throws as usual. See [[Authentication and tokens]].

<br>

## ⚙️ Changing the retries

Publish the config (`php artisan goodtill:install` does this) and edit `retry`:

```php
// config/goodtill.php
'retry' => [3, 500],   // up to three attempts, 500 ms apart, for GET requests
```

`timeout` (`GOOD_TILL_TIMEOUT`, 30 seconds by default) is the time each attempt may take.

> [!TIP]
> `GoodTill::request()` returns a plain Laravel request builder, so calls made with it have none of the handling on this page. See [[Resources]].
