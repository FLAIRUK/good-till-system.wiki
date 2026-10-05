<p align="right"><sub><a href="Home">Goodtill for Laravel</a> · <a href="https://github.com/FLAIRUK/good-till-system">Repository</a> · <a href="https://packagist.org/packages/flairuk/good-till-system">Packagist</a></sub></p>

# Authentication and tokens

You never log in yourself. Every request asks the `TokenManager` for a token, and the token manager logs in, caches, refreshes and replaces the JWT as needed. The token is sent as `Authorization: Bearer …`.

## 🔑 How a token is obtained

On each request, [`TokenManager::token()`](https://github.com/FLAIRUK/good-till-system/blob/master/src/TokenManager.php) does one of three things:

| Cached token | What happens |
| --- | --- |
| None | Logs in with `POST login` (`subdomain`, `username`, `password`) and caches the new token |
| Younger than `refresh_after_minutes` (11 hours) | Uses it |
| 11 hours old or more | Exchanges it with `GET refresh_token`. If Goodtill refuses, it forgets the token and logs in again |

So with the defaults, the first request after a token turns 11 hours old refreshes it. Refreshing happens on demand, not in the background.

> [!NOTE]
> According to Goodtill, tokens expire 12 hours after creation and can be refreshed for up to two weeks ([Authentication](https://apidoc.thegoodtill.com/#api-Authentication-CreateToken)). That is why the default refresh point is 11 hours.

<br>

## 🗄️ The token cache

| | |
| --- | --- |
| Store | `GOOD_TILL_CACHE_STORE`, or your default cache store when empty |
| Key | `goodtill:token:` followed by a SHA-1 of the lower-cased subdomain and the username |
| Value | `['token' => '…', 'issued_at' => <unix timestamp>]` |
| Lifetime | 14 days from when the token was stored (a refresh stores it again) |

Because the key includes the subdomain and username, two Goodtill accounts in one app don't overwrite each other's tokens.

> [!TIP]
> Each server or worker with its own cache logs in separately. Point `GOOD_TILL_CACHE_STORE` at `redis` or `database` to share one token between them.

<br>

## 🔁 Re-login on a 401

If Goodtill answers any request with `401`, the client assumes the cached token was revoked (for example by "log out of all sessions" in the back office). It forgets the token, logs in again and sends the same request once more. A second `401` is thrown as a `GoodTillException`.

This applies to writes too: a request that was refused with `401` was not processed, so sending it again cannot duplicate it. See [[Errors and retries]].

<br>

## 🚫 Login failures

A failed login throws `AuthenticationException` (a subclass of `GoodTillException`):

| Cause | Message |
| --- | --- |
| Subdomain, username or password empty | `Goodtill subdomain is not configured. Set GOOD_TILL_SUBDOMAIN in your .env file.` (and the same for the others). No request is made. |
| Goodtill refuses the login, or returns no token | `Goodtill login failed (401): Invalid credentials` (the status, then Goodtill's `message`, `error` or the HTTP reason) |
| The user is an operator (`user_level` is `operator`) | `Goodtill operator users cannot use the API; use a store owner or admin account.` |

```php
use FLAIRUK\GoodTillSystem\Exceptions\AuthenticationException;

try {
    GoodTill::outlets()->all();
} catch (AuthenticationException $e) {
    $e->getMessage();   // "Goodtill login failed (401): Invalid credentials"
    $e->getCode();      // 401 (0 when the config was missing and no request was made)
}
```

<br>

## 🧰 Managing the token yourself

`GoodTill::tokens()` returns the `TokenManager`:

| Method | Returns | What it does |
| --- | --- | --- |
| `token(): string` | the token | The cached token, refreshed or replaced as described above |
| `login(): string` | the new token | Logs in now and caches the token |
| `refresh(string $token): ?string` | the new token, or `null` | Exchanges `$token` with `GET refresh_token`. On refusal it forgets the cached token and returns `null` |
| `logout(): void` | | Sends `POST logout` with the cached token (if there is one), then forgets it locally |
| `forget(): void` | | Drops the cached token locally. The next request logs in again |

```php
GoodTill::tokens()->logout();   // invalidate the token with Goodtill, e.g. when disconnecting an account
GoodTill::tokens()->forget();   // drop the cached token locally
```

> [!NOTE]
> `logout()` doesn't check Goodtill's answer: the local token is forgotten either way.

`php artisan goodtill:status --fresh` calls `forget()` before checking the connection. See [[Getting started]].
