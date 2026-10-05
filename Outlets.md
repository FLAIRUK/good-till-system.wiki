<p align="right"><sub><a href="Home">Goodtill for Laravel</a> · <a href="https://github.com/FLAIRUK/good-till-system">Repository</a> · <a href="https://packagist.org/packages/flairuk/good-till-system">Packagist</a></sub></p>

# Outlets

A Goodtill account can have several outlets (shops, bars, sites). The client tells Goodtill which one a request is for with the `Outlet-Id` header.

## 🏬 Which outlet a request uses

| Situation | `Outlet-Id` header |
| --- | --- |
| `GOOD_TILL_OUTLET_ID` empty, no `forOutlet()` | not sent, so Goodtill uses the user's current outlet |
| `GOOD_TILL_OUTLET_ID` set | sent on every request with that ID |
| `GoodTill::forOutlet($id)` | sent with `$id` on that copy's requests |
| `GoodTill::forOutlet(null)` | not sent on that copy's requests, even if `GOOD_TILL_OUTLET_ID` is set |

The header goes on every request the client makes, including raw `get()`/`post()` calls and the builder from `request()`. It is not sent on the login, refresh or logout requests.

<br>

## 🔀 `forOutlet()`

`forOutlet(?string $outletId): static` returns a **copy** of the client scoped to that outlet. The shared client is unchanged, so other code keeps using the default outlet:

```php
GoodTill::products()->all();                          // Outlet-Id: the default outlet
GoodTill::forOutlet('other-outlet')->products()->all(); // Outlet-Id: other-outlet
GoodTill::products()->all();                          // Outlet-Id: the default outlet again
```

Keep the copy to make several calls for one outlet:

```php
$bar = GoodTill::forOutlet($barOutletId);

$bar->outletId();                                     // the value of $barOutletId
$bar->reports()->salesSummary($from, $to);
$bar->externalSales()->create($order);
```

Copies share the same token, so switching outlets doesn't log in again.

<br>

## 🔎 Finding outlet IDs

```php
GoodTill::outlets()->all();   // [['id' => 'o1', 'outlet_name' => 'Main Outlet', …], …]
```

Or from the command line, `php artisan goodtill:status` lists every outlet the credentials can access, with its ID. See [[Getting started]].

<br>

## 🔁 Every outlet in turn

```php
foreach (GoodTill::outlets()->all() as $outlet) {
    $summary = GoodTill::forOutlet($outlet['id'])->reports()->salesSummary(now()->startOfDay(), now());
    // …
}
```

> [!NOTE]
> How Goodtill applies the outlet differs between endpoints. Reports cover one outlet: the one in the header, or the user's current outlet. `sales()->between()` and the sale-details methods take an `outlet_ids` option of their own. See the [Goodtill API documentation](https://apidoc.thegoodtill.com) for each endpoint.
