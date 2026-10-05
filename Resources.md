<p align="right"><sub><a href="Home">Goodtill for Laravel</a> · <a href="https://github.com/FLAIRUK/good-till-system">Repository</a> · <a href="https://packagist.org/packages/flairuk/good-till-system">Packagist</a></sub></p>

# Resources

Each resource is reached through a method on the client, for example `GoodTill::products()`. This page lists every method with its signature, the request it sends and what it returns. Endpoints are relative to the base URL, `https://api.thegoodtill.com/api`.

## 📐 Conventions

- **Return values.** Methods return the `data` from Goodtill's response, or the whole decoded body when there is no `data` key. `all()` returns `[]` when Goodtill returns no data. `delete()` returns `true`.
- **IDs** are URL-encoded into the path, so `find('a/b')` requests `tags/a%2Fb`.
- **Errors** throw `GoodTillException`. See [[Errors and retries]].
- **Outlet.** Every request carries the `Outlet-Id` header when an outlet is set. See [[Outlets]].
- **Query parameters.** Where a method takes `array $query`, it is sent as the query string and passed straight to Goodtill.

> [!NOTE]
> The package sends what you pass. Which fields an endpoint accepts or requires, and what it does with them, is defined by the [Goodtill API documentation](https://apidoc.thegoodtill.com). The package's docblock describes Goodtill's `PUT` updates as full replacements, where omitted fields are cleared; check the endpoint's documentation before sending partial data to `update()`.

| Accessor | Class | Endpoint prefix | Methods |
| --- | --- | --- | --- |
| `brands()` | `Brands` | `brands` | all, find, create, update, delete |
| `categories()` | `Categories` | `categories` | all, find, create, update, delete |
| `customerGroups()` | `CustomerGroups` | `customerGroups` | all, find, create, update, delete |
| `customers()` | `Customers` | `customers` | all, find, create, update, sales, adjustLoyaltyPoints, addPrepayment |
| `ecommerce()` | `Ecommerce` | `ecommerce` | products, vatRates, inventory, adjustInventory |
| `externalSales()` | `ExternalSales` | `external_sale` | all, find, create, updateStatus, void, products |
| `ingredients()` | `Ingredients` | `ingredients` | all, find, inventory |
| `outlets()` | `Outlets` | `outlets` | all |
| `paymentTypes()` | `PaymentTypes` | `ajax` | all, create, update, activate, deactivate |
| `products()` | `Products` | `products` | all, find, create, update, delete, inventory, duplicate, createVariant, updateVariant |
| `promotions()` | `Promotions` | `external/promotions` | all |
| `registers()` | `Registers` | `registers` | all |
| `reports()` | `Reports` | `report` | salesSummary, productsSummary |
| `sales()` | `Sales` | `sales` | find, create, between, detailsBetween, eachDetailBetween |
| `staff()` | `Staff` | `staffs` | all, find, create, update |
| `staffClockRecords()` | `StaffClockRecords` | `staff_clock_records` | all, find, create, update |
| `suppliers()` | `Suppliers` | `suppliers` | all, find, create, update, delete |
| `tags()` | `Tags` | `tags` | all, find, create, update, delete |
| `users()` | `Users` | `users` | all, find, create, update, permissions |
| `vatRates()` | `VatRates` | `ajax` | all, create, update, activate, deactivate |
| `vouchers()` | `Vouchers` | `vouchers` | create |

All classes are in `FLAIRUK\GoodTillSystem\Resources`, in [`src/Resources`](https://github.com/FLAIRUK/good-till-system/blob/master/src/Resources).

<br>

## 📦 Products

`GoodTill::products()` · [Goodtill: Product](https://apidoc.thegoodtill.com/#api-Product)

<details>
<summary>9 methods</summary>

| Method | Request | Returns |
| --- | --- | --- |
| `all(array $query = []): array` | `GET products` | list of products |
| `find(string $id, array $query = []): array` | `GET products/{id}` | the product |
| `create(array $data): array` | `POST products` | the new product |
| `update(string $id, array $data): array` | `PUT products/{id}` | the product |
| `delete(string $id): bool` | `DELETE products/delete/{id}` | `true` |
| `inventory(): array` | `GET products/inventory` | stock levels of tracked products |
| `duplicate(string $id): array` | `POST products/{id}/duplicate` | the copy |
| `createVariant(string $parentId, array $data): array` | `POST products/variants` with `parent_product_id` = `$parentId` added to `$data` | the new variant |
| `updateVariant(string $id, array $data): array` | `PUT products/variants/{id}` | the variant |

</details>

```php
GoodTill::products()->create([
    'outlet_id' => $outletId,
    'vat_code_id' => $vatRateId,
    'product_name' => 'Berliner Pilsner',
    'selling_price' => 4.75,
]);

GoodTill::products()->createVariant($parentId, ['product_name' => 'Pint']);
GoodTill::products()->delete($id);   // true
```

<br>

## 🏷️ Brands, categories, customer groups, suppliers and tags

These five share the same five methods. Replace `{path}` with the endpoint prefix.

| Accessor | `{path}` | Goodtill docs |
| --- | --- | --- |
| `brands()` | `brands` | [Brand](https://apidoc.thegoodtill.com/#api-Brand) |
| `categories()` | `categories` | [Category](https://apidoc.thegoodtill.com/#api-Category) |
| `customerGroups()` | `customerGroups` | [CustomerGroup](https://apidoc.thegoodtill.com/#api-CustomerGroup) |
| `suppliers()` | `suppliers` | [Supplier](https://apidoc.thegoodtill.com/#api-Supplier) |
| `tags()` | `tags` | [Tag](https://apidoc.thegoodtill.com/#api-Tag) |

<details>
<summary>5 methods</summary>

| Method | Request | Returns |
| --- | --- | --- |
| `all(array $query = []): array` | `GET {path}` | list of records |
| `find(string $id, array $query = []): array` | `GET {path}/{id}` | the record |
| `create(array $data): array` | `POST {path}` | the new record |
| `update(string $id, array $data): array` | `PUT {path}/{id}` | the record |
| `delete(string $id): bool` | `DELETE {path}/delete/{id}` | `true` |

</details>

```php
GoodTill::categories()->all();
GoodTill::tags()->find($id);
GoodTill::suppliers()->delete($id);   // true
```

<br>

## 👤 Customers

`GoodTill::customers()` · [Goodtill: Customer](https://apidoc.thegoodtill.com/#api-Customer)

<details>
<summary>7 methods</summary>

| Method | Request | Returns |
| --- | --- | --- |
| `all(array $query = []): array` | `GET customers` | list of customers |
| `find(string $id): array` | `GET customers/details/{id}` | the customer |
| `create(array $data): array` | `POST customers` | the new customer |
| `update(string $id, array $data): array` | `PUT customers/{id}` | the customer |
| `sales(string $id): array` | `GET customers/{id}/sales` | sales assigned to the customer |
| `adjustLoyaltyPoints(string $id, int $points, ?string $description = null): mixed` | `POST loyalty/assign_points/{id}` with `points` and, when given, `description` | Goodtill's response |
| `addPrepayment(string $id, array $data): mixed` | `POST customers/add_prepayment/{id}` | Goodtill's response |

</details>

```php
GoodTill::customers()->create(['name' => 'Jane Doe', 'email' => 'jane@example.com']);
GoodTill::customers()->adjustLoyaltyPoints($id, 50, 'Online order bonus');
GoodTill::customers()->adjustLoyaltyPoints($id, -20);   // a negative amount removes points
GoodTill::customers()->addPrepayment($id, ['payment_amount' => '20.00']);
```

`addPrepayment()`'s `$data` is documented in the code as `payment_amount` (required), and optionally `payment_date`, `payment_ref` and `payment_type`.

<br>

## 🧑‍🍳 Staff

`GoodTill::staff()` · [Goodtill: Staff](https://apidoc.thegoodtill.com/#api-Staff)

| Method | Request | Returns |
| --- | --- | --- |
| `all(array $query = []): array` | `GET staffs` | list of staff |
| `find(string $id, array $query = []): array` | `GET staffs/{id}` | the staff member |
| `create(array $data): array` | `POST staffs` | the new staff member |
| `update(string $id, array $data): array` | `PUT staffs/{id}` | the staff member |

<br>

## ⏱️ Staff clock records

`GoodTill::staffClockRecords()` · [Goodtill: StaffClockRecord](https://apidoc.thegoodtill.com/#api-StaffClockRecord)

| Method | Request | Returns |
| --- | --- | --- |
| `all(array $query = []): array` | `GET staff_clock_records` | list of records |
| `find(string $id): array` | `POST staff_clock_records/{id}` | the record |
| `create(array $data): array` | `POST staff_clock_records` | the new record |
| `update(string $id, array $data): array` | `PUT staff_clock_records/{id}` | the record |

> [!NOTE]
> `find()` here sends a `POST`, not a `GET`, because that is how Goodtill's API fetches a single clock record. As a POST it is not retried on failure (see [[Errors and retries]]).

```php
GoodTill::staffClockRecords()->create(['staff_id' => $id, 'clock_in' => now()->toDateTimeString()]);
```

<br>

## 🔐 Users

`GoodTill::users()` · [Goodtill: Users](https://apidoc.thegoodtill.com/#api-Users)

<details>
<summary>5 methods</summary>

| Method | Request | Returns |
| --- | --- | --- |
| `all(array $query = []): array` | `GET users` | list of users |
| `find(string $id, array $query = []): array` | `GET users/{id}` | the user |
| `create(array $data): array` | `POST users` | the new user |
| `update(string $id, array $data): array` | `PUT users/{id}` | the user |
| `permissions(): array` | `GET users/permissions` | permissions that admin users can be restricted to |

</details>

<br>

## 🧂 Ingredients

`GoodTill::ingredients()` · [Goodtill: Ingredient](https://apidoc.thegoodtill.com/#api-Ingredient)

| Method | Request | Returns |
| --- | --- | --- |
| `all(array $query = []): array` | `GET ingredients` | list of ingredients |
| `find(string $id, array $query = []): array` | `GET ingredients/{id}` | the ingredient |
| `inventory(): array` | `GET ingredients/inventory` | ingredient stock |

<br>

## 🏬 Outlets, registers and promotions

These three are read-only lists.

| Method | Request | Returns | Goodtill docs |
| --- | --- | --- | --- |
| `outlets()->all(array $query = []): array` | `GET outlets` | list of outlets | [Outlet](https://apidoc.thegoodtill.com/#api-Outlet) |
| `registers()->all(array $query = []): array` | `GET registers` | list of registers | [Register](https://apidoc.thegoodtill.com/#api-Register) |
| `promotions()->all(array $query = []): array` | `GET external/promotions` | list of promotions | [Promotion](https://apidoc.thegoodtill.com/#api-Promotion) |

<br>

## 🧾 VAT rates and payment types

`GoodTill::vatRates()` · [Goodtill: VatRate](https://apidoc.thegoodtill.com/#api-VatRate) and `GoodTill::paymentTypes()` · [Goodtill: PaymentType](https://apidoc.thegoodtill.com/#api-PaymentType)

Both use Goodtill's `ajax/…` endpoints, where create and update are the same `POST`, and an update is told apart by the `id` the method adds to `$data`. Neither class has a `delete()` method; use `deactivate()`.

<details>
<summary>VAT rates: 5 methods</summary>

| Method | Request | Returns |
| --- | --- | --- |
| `all(): array` | `GET ajax/vat_rates` | list of VAT rates |
| `create(array $data): mixed` | `POST ajax/adjust_vat_rates` | Goodtill's response |
| `update(string $id, array $data): mixed` | `POST ajax/adjust_vat_rates` with `id` | Goodtill's response |
| `activate(string $id, bool $active = true): mixed` | `update($id, ['active' => '1'])` (or `'0'` when `$active` is false) | Goodtill's response |
| `deactivate(string $id): mixed` | `update($id, ['active' => '0'])` | Goodtill's response |

</details>

<details>
<summary>Payment types: 5 methods</summary>

| Method | Request | Returns |
| --- | --- | --- |
| `all(): array` | `GET ajax/payment_types` | list of payment types |
| `create(array $data): mixed` | `POST ajax/adjust_payment_types` | Goodtill's response |
| `update(string $id, array $data): mixed` | `POST ajax/adjust_payment_types` with `id` | Goodtill's response |
| `activate(string $id, bool $active = true): mixed` | `update($id, ['active' => '1'])` (or `'0'`) | Goodtill's response |
| `deactivate(string $id): mixed` | `update($id, ['active' => '0'])` | Goodtill's response |

</details>

```php
GoodTill::vatRates()->create(['vat_name' => 'Standard', 'vat_rate' => 20]);
GoodTill::vatRates()->deactivate($id);          // POST ajax/adjust_vat_rates {"id": "…", "active": "0"}
GoodTill::paymentTypes()->create(['name' => 'Gift card']);
```

The code documents `vatRates()->create()`'s `$data` as `vat_name`, `vat_rate` and optionally `vat_symbol`, and `paymentTypes()->create()`'s as `name` and optionally `description`.

<br>

## 🎟️ Vouchers

`GoodTill::vouchers()` · [Goodtill: Voucher](https://apidoc.thegoodtill.com/#api-Voucher)

| Method | Request | Returns |
| --- | --- | --- |
| `create(array $data): array` | `POST vouchers` | the new voucher |

```php
GoodTill::vouchers()->create(['code' => 'GIFT50', 'amount' => '50.00']);
```

<br>

## 💷 Sales, reports, external sales and e-commerce

These have their own pages:

- `sales()` and `reports()`: [[Sales and reports]]
- `externalSales()` and `ecommerce()`: [[Web orders and stock]]

<br>

## 🔧 The client and raw requests

`GoodTill` itself has these methods besides the resource accessors:

<details>
<summary>11 methods</summary>

| Method | Returns | What it does |
| --- | --- | --- |
| `forOutlet(?string $outletId): static` | a copy of the client | Scopes requests to an outlet. See [[Outlets]] |
| `outletId(): ?string` | the outlet ID, or `null` | The outlet this client sends in `Outlet-Id` |
| `tokens(): TokenManager` | the token manager | See [[Authentication and tokens]] |
| `config(): mixed` | the account and store details | `GET config` |
| `get(string $path, array $query = []): mixed` | the response's `data` | `GET` with `$query` as the query string |
| `post(string $path, array $data = []): mixed` | the response's `data` | `POST` with `$data` as a JSON body |
| `put(string $path, array $data = []): mixed` | the response's `data` | `PUT` with a JSON body |
| `patch(string $path, array $data = []): mixed` | the response's `data` | `PATCH` with a JSON body |
| `delete(string $path, array $data = []): mixed` | the response's `data` | `DELETE` with a JSON body |
| `send(string $method, string $path, array $options = []): mixed` | the response's `data` | What the five methods above call. `$options` are Laravel HTTP client options such as `query` or `json` |
| `request(): PendingRequest` | a configured `Illuminate\Http\Client\PendingRequest` | Base URL, JSON headers, timeout, bearer token and `Outlet-Id` already set |

</details>

For an endpoint without a wrapper, call it directly. Authentication and the outlet header are still handled:

```php
GoodTill::get('some/endpoint', ['query' => 'value']);
GoodTill::post('some/endpoint', $data);
GoodTill::send('GET', 'some/endpoint', ['query' => ['page' => 2]]);
```

> [!WARNING]
> `request()` gives you a plain Laravel request builder. Calls you make with it skip the client's error handling: no `GoodTillException`, no `{"status": false}` check, no re-login on a `401` and no retries. `request()` also fetches a token as soon as you call it, logging in if needed.

```php
$response = GoodTill::request()->get('products');
$response->json('data');
```
