<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/FLAIRUK/good-till-system/master/art/logo-dark.svg">
    <img src="https://raw.githubusercontent.com/FLAIRUK/good-till-system/master/art/logo-light.svg" alt="Goodtill for Laravel" width="420">
  </picture>
</p>

<h2 align="center">
  <a href="https://www.php.net/" target="_blank"><img src="https://img.shields.io/badge/PHP-8.2%2B-777BB4?style=flat&logo=php&logoColor=white" alt="PHP 8.2+"></a>&nbsp;
  <a href="https://laravel.com/docs/" target="_blank"><img src="https://img.shields.io/badge/Laravel-12%20%7C%2013-FF2D20?style=flat&logo=laravel&logoColor=white" alt="Laravel 12 or 13"></a>&nbsp;
  <a href="https://github.com/FLAIRUK/good-till-system/actions/workflows/tests.yml" target="_blank"><img src="https://img.shields.io/badge/Lint-%E2%9C%93-2EA043?style=flat&logo=githubactions&logoColor=white" alt="Lint"></a>&nbsp;
  <a href="https://github.com/FLAIRUK/good-till-system/actions/workflows/tests.yml" target="_blank"><img src="https://img.shields.io/badge/Tests-%E2%9C%93-2EA043?style=flat&logo=githubactions&logoColor=white" alt="Tests"></a>&nbsp;
  <a href="https://packagist.org/packages/flairuk/good-till-system" target="_blank"><img src="https://img.shields.io/packagist/dt/flairuk/good-till-system?style=flat&logo=packagist&logoColor=white&label=Downloads&color=F28D1A" alt="Downloads on Packagist"></a>&nbsp;
  <a href="https://github.com/FLAIRUK/good-till-system/blob/master/LICENSE.md" target="_blank"><img src="https://img.shields.io/github/license/FLAIRUK/good-till-system?style=flat&label=License&color=3DA639" alt="MIT licence"></a>&nbsp;
  <a href="https://apidoc.thegoodtill.com" target="_blank"><img src="https://img.shields.io/badge/Client-Goodtill%20API-BE123C?style=flat" alt="Goodtill API"></a>&nbsp;
  <br>&nbsp;
</h2>

**Goodtill for Laravel is a Laravel 12 and 13 client for the [Goodtill EPOS API](https://apidoc.thegoodtill.com), with automatic token management.**

<p align="center">
  🚀&nbsp;<a href="Getting-started">Getting started</a> ·
  🔑&nbsp;<a href="Authentication-and-tokens">Authentication</a> ·
  📚&nbsp;<a href="Resources">Resources</a> ·
  🧾&nbsp;<a href="Sales-and-reports">Sales and reports</a> ·
  🛒&nbsp;<a href="Web-orders-and-stock">Web orders and stock</a> ·
  🏬&nbsp;<a href="Outlets">Outlets</a> ·
  🚨&nbsp;<a href="Errors-and-retries">Errors and retries</a> ·
  🔌&nbsp;<a href="Testing-your-integration">Testing</a> ·
  🔄&nbsp;<a href="Upgrading">Upgrading</a>
</p>

## 👋 What it does

```php
use FLAIRUK\GoodTillSystem\Facades\GoodTill;

GoodTill::products()->all();                                   // [['id' => '…', 'product_name' => 'Berliner Pilsner', …], …]
GoodTill::reports()->salesSummary(now()->startOfDay(), now());
GoodTill::forOutlet($outletId)->externalSales()->create($order);
```

- **Automatic authentication.** It logs in once and caches the JWT, refreshes it once it is 11 hours old, and logs in again if Goodtill refuses the refresh or revokes the token.
- **Resource classes.** 21 of them, from products and customers to sales, reports, external (web) orders and e-commerce stock, with Goodtill's endpoint quirks handled for you.
- **Real errors.** Failures throw `GoodTillException`, including the `200 {"status": false}` responses Goodtill sometimes returns.
- **Safe retries.** Reads are retried on connection errors and 5xx responses. Writes are not, so a sale is not recorded twice.
- **Multi-outlet.** `GoodTill::forOutlet($id)` scopes calls to any outlet through the `Outlet-Id` header.

<br>

## 📋 Requirements

| | |
| --- | --- |
| PHP | 8.2 or later |
| Laravel | 12 or 13 (`illuminate/cache`, `console`, `http` and `support`) |
| Goodtill | A **store owner** or **admin** user. Operator users are refused. |

<br>

## 🗺️ The guide

| Page | What it covers |
| --- | --- |
| 🚀 [[Getting started]] | Installing, `goodtill:install`, `goodtill:status`, environment variables and config |
| 🔑 [[Authentication and tokens]] | Login, the token cache, refreshing, re-login on a 401, `tokens()` |
| 📚 [[Resources]] | Every resource class and method, with its endpoint and what it returns, plus raw requests |
| 🧾 [[Sales and reports]] | Recording sales, date ranges, pagination and the `eachDetailBetween()` generator |
| 🛒 [[Web orders and stock]] | External sales (web shop → POS) and the e-commerce stock endpoints |
| 🏬 [[Outlets]] | The `Outlet-Id` header, `GOOD_TILL_OUTLET_ID` and `forOutlet()` |
| 🚨 [[Errors and retries]] | `GoodTillException`, `AuthenticationException`, and which requests are retried |
| 🔌 [[Testing your integration]] | Faking the Goodtill API with `Http::fake()` in your own tests |
| 🔄 [[Upgrading]] | Moving from `dev-master` to version 1 |

<br>

## 🙌 Credits

- [Phil Graham](https://github.com/ijeffro)
- [FLAIR](https://github.com/flairuk)
- [All Contributors](https://github.com/FLAIRUK/good-till-system/graphs/contributors)
