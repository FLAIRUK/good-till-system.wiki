<p align="right"><sub><a href="Home">Goodtill for Laravel</a> · <a href="https://github.com/FLAIRUK/good-till-system">Repository</a> · <a href="https://packagist.org/packages/flairuk/good-till-system">Packagist</a></sub></p>

# Web orders and stock

Two resources connect a web shop to Goodtill: **external sales** send orders to the POS for staff to fulfil, and **e-commerce** keeps the shop's stock in step with the till.

## 🛒 External sales (web shop → POS)

`GoodTill::externalSales()` · [Goodtill: ExternalSale](https://apidoc.thegoodtill.com/#api-ExternalSale)

<details>
<summary>6 methods</summary>

| Method | Request | Returns |
| --- | --- | --- |
| `all(?int $completedHours = null): array` | `GET external_sale/sales`, with `completed_hours` when given | outstanding and recently completed external sales |
| `find(string $id): array` | `GET external_sale/sale/{id}` | the order |
| `create(array $data): array` | `POST external_sale/sale` | the new order |
| `updateStatus(string $id, string $status, array $extra = []): mixed` | `PATCH external_sale/sale/{id}/status` with `status` plus `$extra` | the response's `data` |
| `void(string $id): mixed` | `POST external_sale/sale/{id}/void` | the response's `data` |
| `products(): array` | `GET external_sale/products` | products available to external sales |

</details>

```php
use FLAIRUK\GoodTillSystem\Resources\ExternalSales;

$order = GoodTill::externalSales()->create($data);   // appears on the POS for fulfilment
GoodTill::externalSales()->all();                    // outstanding and recently completed orders
GoodTill::externalSales()->all(completedHours: 48);  // GET external_sale/sales?completed_hours=48
GoodTill::externalSales()->find($id);
GoodTill::externalSales()->updateStatus($id, ExternalSales::READY);
GoodTill::externalSales()->updateStatus($id, ExternalSales::REJECTED, ['rejection_reason' => 'Out of stock']);
GoodTill::externalSales()->void($id);
GoodTill::externalSales()->products();
```

<br>

## 🚦 Order statuses

`ExternalSales` has a constant for each status:

| Constant | Value |
| --- | --- |
| `ExternalSales::ACCEPTED` | `'ACCEPTED'` |
| `ExternalSales::READY` | `'READY'` |
| `ExternalSales::DISPATCHED` | `'DISPATCHED'` |
| `ExternalSales::COMPLETED` | `'COMPLETED'` |
| `ExternalSales::REJECTED` | `'REJECTED'` |
| `ExternalSales::CANCELLED` | `'CANCELLED'` |

`updateStatus()`'s `$extra` is merged into the body after `status`. The code documents three keys for it:

| Key |
| --- |
| `rejection_reason` |
| `cancellation_reason` |
| `expected_time` |

> [!NOTE]
> Goodtill expects statuses to be set in sequence, and decides which transitions are allowed; the package doesn't check them. If Goodtill refuses a change, with an error status or a `{"status": false}` body, it is thrown as a `GoodTillException` carrying Goodtill's message. See [ExternalSale](https://apidoc.thegoodtill.com/#api-ExternalSale).

> [!IMPORTANT]
> `create()`, `updateStatus()` and `void()` are writes, so they are not retried after a timeout or a 5xx response. That keeps a web order from reaching the POS twice. See [[Errors and retries]].

To record a sale that has **already** been fulfilled elsewhere, use `sales()->create()` instead. See [[Sales and reports]].

<br>

## 📦 E-commerce stock sync

`GoodTill::ecommerce()` · [Goodtill: Ecommerce](https://apidoc.thegoodtill.com/#api-Ecommerce)

| Method | Request | Returns |
| --- | --- | --- |
| `products(array $query = []): array` | `GET ecommerce/products` | products for the shop |
| `vatRates(): array` | `GET ecommerce/vat_rates` | VAT rates |
| `inventory(array $ids = [], array $skus = []): array` | `GET ecommerce/get_inventory`, with `id` and `sku` as comma-separated lists | stock levels |
| `adjustInventory(array $products): mixed` | `POST ecommerce/adjust_inventory` with `{"products": $products}` | the response's `data` |

<br>

## 📈 Reading stock

`inventory()` takes product IDs, SKUs or both. Each list is joined with commas, and an empty list is left out of the query. With both empty, nothing is filtered:

```php
GoodTill::ecommerce()->inventory();                                    // GET ecommerce/get_inventory
GoodTill::ecommerce()->inventory(skus: ['tshirt-med-green']);          // …?sku=tshirt-med-green
GoodTill::ecommerce()->inventory(ids: [$id1, $id2], skus: ['a', 'b']); // …?id=…,…&sku=a,b
```

> [!NOTE]
> With both lists empty, Goodtill returns inventory for all products (as the package's docblock describes it; see [Ecommerce](https://apidoc.thegoodtill.com/#api-Ecommerce)).

<br>

## ✏️ Adjusting stock

`adjustInventory()` sends your list as `products`. Each entry has an `id` or a `sku`, and a `quantity`:

```php
GoodTill::ecommerce()->adjustInventory([
    ['sku' => 'tshirt-med-green', 'quantity' => 1],
    ['id' => $productId, 'quantity' => 2],
]);
// POST ecommerce/adjust_inventory {"products": [{"sku": "tshirt-med-green", "quantity": 1}, {"id": "…", "quantity": 2}]}
```

> [!WARNING]
> The sign of `quantity` is Goodtill's to interpret, and per the package's docblock it is the reverse of what you might expect: a **positive** quantity **decrements** stock, and a negative one increments it. Check [Ecommerce](https://apidoc.thegoodtill.com/#api-Ecommerce) and try it on a test account first.

`adjustInventory()` is a write and is not retried automatically. If it throws on a timeout, read the stock with `inventory()` before adjusting again, or you may count the change twice.
