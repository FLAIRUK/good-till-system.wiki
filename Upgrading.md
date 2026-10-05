<p align="right"><sub><a href="Home">Goodtill for Laravel</a> · <a href="https://github.com/FLAIRUK/good-till-system">Repository</a> · <a href="https://packagist.org/packages/flairuk/good-till-system">Packagist</a></sub></p>

# Upgrading

## 🔄 From dev-master to 1.0

Version 1 is a rewrite. The previous version could not make most API calls (it logged in on every request and several classes were missing), so the API has changed. Version 1 needs PHP 8.2+ and Laravel 12 or 13.

| Before | Now |
| --- | --- |
| `GoodTillSystem::products()->get()` | `GoodTill::products()->all()` |
| `GoodTillSystem::product($id)->get()` | `GoodTill::products()->find($id)` |
| `GoodTillSystem::products()->create($data)` | `GoodTill::products()->create($data)` |
| `GoodTillSystem::product($id)->update($data)` | `GoodTill::products()->update($id, $data)` |
| `GoodTillSystem::product($id)->delete()` | `GoodTill::products()->delete($id)` |
| Facade alias `GoodTillSystem` | `GoodTill` (`FLAIRUK\GoodTillSystem\Facades\GoodTill`) |
| Config `goodtill.authorize.*`, `goodtill.routes.*` | `goodtill.subdomain`, `.username`, `.password`, `.base_url` |
| `GOOD_TILL_DOAMIN` | `GOOD_TILL_SUBDOMAIN` (the old name is still read as a fallback) |
| `goodtill:setup` | `goodtill:install`, `goodtill:status` |

<br>

## ✅ Steps

1. Require the new version:

   ```bash
   composer require flairuk/good-till-system:^1.0
   ```

2. Replace your old `config/goodtill.php` with the new one. `goodtill:install` won't overwrite an existing file, so move the old one aside first:

   ```bash
   mv config/goodtill.php config/goodtill.php.old
   php artisan goodtill:install
   ```

   `goodtill:install` also adds any missing `GOOD_TILL_*` keys to `.env` and `.env.example`, empty. See [[Getting started]].

3. Rename `GOOD_TILL_DOAMIN` to `GOOD_TILL_SUBDOMAIN` in `.env`. The old name still works as a fallback whenever `GOOD_TILL_SUBDOMAIN` is missing or empty (including the empty `GOOD_TILL_SUBDOMAIN=` that `goodtill:install` adds), but it will not be kept forever.

4. Update your calls using the table above, and replace any `GoodTillSystem` imports or aliases with `FLAIRUK\GoodTillSystem\Facades\GoodTill`.

5. Check the connection:

   ```bash
   php artisan goodtill:status
   ```

> [!NOTE]
> In 1.0.0, an empty `GOOD_TILL_SUBDOMAIN=` hid `GOOD_TILL_DOAMIN`, and login failed with "Goodtill subdomain is not configured". 1.0.1 fixed that, so an empty value now falls back to the old name.

<br>

## 🆕 New in 1.0

Things the old version didn't have, each with its page:

| Feature | Page |
| --- | --- |
| One login, a cached token, refresh after 11 hours, re-login on a revoked token | [[Authentication and tokens]] |
| 21 resource classes, including variants, loyalty points, prepayments, VAT rates and payment types | [[Resources]] |
| Sale details paged lazily with `eachDetailBetween()` | [[Sales and reports]] |
| External sales and e-commerce stock | [[Web orders and stock]] |
| `forOutlet()` and `GOOD_TILL_OUTLET_ID` | [[Outlets]] |
| `GoodTillException` for HTTP errors and `{"status": false}`, safe retries for reads | [[Errors and retries]] |

The full list is in the [changelog](https://github.com/FLAIRUK/good-till-system/blob/master/CHANGELOG.md).
