<p align="right"><sub><a href="Home">Goodtill for Laravel</a> · <a href="https://github.com/FLAIRUK/good-till-system">Repository</a> · <a href="https://packagist.org/packages/flairuk/good-till-system">Packagist</a></sub></p>

# Getting started

## 📦 Installation

```bash
composer require flairuk/good-till-system
php artisan goodtill:install
```

The service provider and the `GoodTill` facade alias are registered by Laravel's package discovery.

<br>

## 🛠️ `goodtill:install`

`goodtill:install` does two things:

1. Publishes `config/goodtill.php` (the `goodtill-config` tag). An existing `config/goodtill.php` is left alone.
2. Adds any of these keys that are missing to `.env` and `.env.example`, **with empty values**. A file that doesn't exist is skipped, and a key that is already there (at the start of a line) is not touched, so the command is safe to run again.

```dotenv
GOOD_TILL_SUBDOMAIN=
GOOD_TILL_USERNAME=
GOOD_TILL_PASSWORD=
GOOD_TILL_OUTLET_ID=
```

```bash
php artisan goodtill:install

#   INFO  Publishing [goodtill-config] assets.
#
#   Copying file [vendor/flairuk/good-till-system/config/goodtill.php] to [config/goodtill.php]  DONE
#
#   INFO  Added GOOD_TILL_SUBDOMAIN, GOOD_TILL_USERNAME, GOOD_TILL_PASSWORD, GOOD_TILL_OUTLET_ID to .env.
#
#   INFO  Fill in your Goodtill credentials, then run `php artisan goodtill:status` to check the connection.
```

Then fill them in:

```dotenv
GOOD_TILL_SUBDOMAIN=yourstore
GOOD_TILL_USERNAME=api-user
GOOD_TILL_PASSWORD=secret
GOOD_TILL_OUTLET_ID=        # optional default outlet
```

> [!IMPORTANT]
> Goodtill only allows **store owner** or **admin** users to use the API, and the client refuses to log in as an operator. Create a dedicated user for the integration, so that "log out of all sessions" in the back office doesn't break it. You can request a test account from dev@thegoodtill.com.

<br>

## ✅ `goodtill:status`

`goodtill:status` checks the credentials by listing the outlets they can access.

```bash
php artisan goodtill:status

#   INFO  Connected to Goodtill.
#
# +-----------+-------------+
# | Outlet ID | Name        |
# +-----------+-------------+
# | o1        | Main Outlet |
# +-----------+-------------+
```

If the request throws a `GoodTillException` (which includes a failed login), it prints the message and exits with a failure code:

```bash
php artisan goodtill:status

#   ERROR  Goodtill login failed (401): Invalid credentials.
```

| Option | What it does |
| --- | --- |
| `--fresh` | Discards the cached token first, so the command logs in again |

> [!TIP]
> Use `php artisan goodtill:status --fresh` after changing the credentials in `.env`. Tokens are cached per subdomain and username, so a new user logs in anyway, but a new password with the same user would otherwise keep using the old cached token.

<br>

## 🌱 Environment variables

| Variable | Config key | Default | Written by `goodtill:install` |
| --- | --- | --- | --- |
| `GOOD_TILL_SUBDOMAIN` | `goodtill.subdomain` | falls back to `GOOD_TILL_DOAMIN` | Yes, empty |
| `GOOD_TILL_USERNAME` | `goodtill.username` | none | Yes, empty |
| `GOOD_TILL_PASSWORD` | `goodtill.password` | none | Yes, empty |
| `GOOD_TILL_OUTLET_ID` | `goodtill.outlet_id` | none (the user's current outlet) | Yes, empty |
| `GOOD_TILL_BASE_URL` | `goodtill.base_url` | `https://api.thegoodtill.com/api` | No |
| `GOOD_TILL_TIMEOUT` | `goodtill.timeout` | `30` (seconds) | No |
| `GOOD_TILL_CACHE_STORE` | `goodtill.cache_store` | your default cache store | No |

> [!TIP]
> If you run several servers or queue workers, set `GOOD_TILL_CACHE_STORE` to a shared cache such as `redis` or `database` so they all share one token.

<br>

## ⚙️ Configuration

Two keys in [`config/goodtill.php`](https://github.com/FLAIRUK/good-till-system/blob/master/config/goodtill.php) have no environment variable:

| Key | Default | Meaning |
| --- | --- | --- |
| `retry` | `[2, 250]` | For GET requests: `[times, sleep milliseconds]`. See [[Errors and retries]]. |
| `refresh_after_minutes` | `660` (11 hours) | How old a cached token can get before it is refreshed. See [[Authentication and tokens]]. |

<br>

## 🚀 First calls

```php
use FLAIRUK\GoodTillSystem\Facades\GoodTill;

GoodTill::outlets()->all();     // [['id' => 'o1', 'outlet_name' => 'Main Outlet', …]]
GoodTill::config();             // the account and store details for the configured credentials
```

You can also type-hint `FLAIRUK\GoodTillSystem\GoodTill` to have it injected. It is a singleton, and so is its `TokenManager`.

```php
use FLAIRUK\GoodTillSystem\GoodTill;

public function __invoke(GoodTill $goodTill)
{
    return $goodTill->products()->all();
}
```

Each method returns the `data` from Goodtill's response (or the whole decoded body if there is no `data` key). Next: the [[Resources]] reference.
