<p align="right"><sub><a href="Home">Goodtill for Laravel</a> · <a href="https://github.com/FLAIRUK/good-till-system">Repository</a> · <a href="https://packagist.org/packages/flairuk/good-till-system">Packagist</a></sub></p>

# Sales and reports

## 🧾 Sales

`GoodTill::sales()` · [Goodtill: Sale](https://apidoc.thegoodtill.com/#api-Sale)

| Method | Request | Returns |
| --- | --- | --- |
| `find(string $id): array` | `GET sales/{id}` | the sale |
| `create(array $data): array` | `POST sale` | the response's `data`, e.g. `['sale_id' => '…']` |
| `between(DateTimeInterface $from, DateTimeInterface $to, array $options = []): array` | `GET external/get_sales` | sales in the range |
| `detailsBetween(DateTimeInterface $from, DateTimeInterface $to, int $limit = 50, int $offset = 0, array $options = []): array` | `GET external/get_sales_details` | one page of full sale details |
| `eachDetailBetween(DateTimeInterface $from, DateTimeInterface $to, array $options = []): \Generator` | `GET external/get_sales_details`, page by page | each sale's details, lazily |

<br>

## ✍️ Recording a sale

`sales()->create()` records a sale that has already been fulfilled elsewhere:

```php
GoodTill::sales()->create([
    'sales_items' => [['product_id' => $id, 'price' => '4.75', 'quantity' => 2]],
    'payments' => [['method' => 'CARD', 'amount' => '9.50']],
]);
```

> [!IMPORTANT]
> To send an order to the POS **for fulfilment** (a web shop order, say), use `externalSales()->create()` instead. See [[Web orders and stock]].

`create()` is a write, so it is never retried after a timeout or a 5xx response: a retry could record the sale twice. If it throws, check in Goodtill before sending it again. See [[Errors and retries]].

<br>

## 📅 Date ranges

Every range method takes two `DateTimeInterface` values, so Carbon instances and `now()` work. The dates are formatted as they are, in their own timezone; the package doesn't convert them.

| Method | Sent as | Example |
| --- | --- | --- |
| `between()`, `detailsBetween()`, `eachDetailBetween()` | query `from` and `to`, `Y-m-d H:i:s` | `from=2026-10-05 09:30:00&to=2026-10-05 17:45:00` |
| `salesSummary()`, `productsSummary()` | JSON `daterange`, `d/m/Y h:i A - d/m/Y h:i A` | `"05/10/2026 09:30 AM - 05/10/2026 05:45 PM"` |

> [!NOTE]
> The report format has no seconds, so `23:59:59` is sent as `11:59 PM`.

`$options` is merged into the query string. The code documents these keys, which are passed straight to Goodtill:

| Option | Type |
| --- | --- |
| `timezone` | `'utc'` or `'local'` |
| `include_voided` | `int` |
| `outlet_ids` | list of outlet IDs |

What each one does is defined by Goodtill; see [Sale](https://apidoc.thegoodtill.com/#api-Sale).

```php
GoodTill::sales()->between(now()->startOfDay(), now(), ['timezone' => 'utc']);
```

<br>

## 📄 Pagination

`detailsBetween()` fetches one page. `$limit` is capped at 50 (asking for more sends `limit=50`), and `$offset` is the number of sales to skip.

```php
$from = now()->subWeek();
$to = now();

$first = GoodTill::sales()->detailsBetween($from, $to);                 // limit=50&offset=0
$second = GoodTill::sales()->detailsBetween($from, $to, 50, 50);        // limit=50&offset=50
$voided = GoodTill::sales()->detailsBetween($from, $to, 50, 0, ['include_voided' => 1]);
```

<br>

## 🔄 `eachDetailBetween()`

`eachDetailBetween()` is a generator that walks every page for you. It requests 50 at a time, yields each sale, and stops after the first page with fewer than 50 sales. Pages are fetched only as you iterate, so memory stays flat however long the range is.

```php
foreach (GoodTill::sales()->eachDetailBetween(now()->subWeek(), now()) as $sale) {
    // $sale is one sale's full details
}
```

The keys are not preserved across pages, so collect it with `iterator_to_array($generator, false)`:

```php
$sales = iterator_to_array(GoodTill::sales()->eachDetailBetween($from, $to), false);

count($sales);   // 57, from two requests: offset=0 (50 sales) and offset=50 (7 sales)
```

> [!TIP]
> When the total is an exact multiple of 50, the last request returns an empty page. That is how the generator knows it has finished.

The generator can be passed straight to `LazyCollection`:

```php
use Illuminate\Support\LazyCollection;

LazyCollection::make(fn () => GoodTill::sales()->eachDetailBetween($from, $to))
    ->chunk(100)
    ->each(fn ($chunk) => /* … */);
```

<br>

## 📊 Reports

`GoodTill::reports()` · [Goodtill: Report](https://apidoc.thegoodtill.com/#api-Report)

| Method | Request | Returns |
| --- | --- | --- |
| `salesSummary(DateTimeInterface $from, DateTimeInterface $to): array` | `POST report/sales/summary` with `daterange` | the summary |
| `productsSummary(DateTimeInterface $from, DateTimeInterface $to): array` | `POST report/products/summary` with `daterange` | the summary |

```php
GoodTill::reports()->salesSummary(now()->startOfDay(), now());
GoodTill::reports()->productsSummary(now()->startOfMonth(), now());
```

> [!NOTE]
> Report requests are `POST`s, so they are not retried on a 5xx. Goodtill scopes a report to one outlet, the one in the `Outlet-Id` header or the user's current outlet, and interprets the dates in the store's timezone (as the package's docblocks describe it; see [Report](https://apidoc.thegoodtill.com/#api-Report)). To report on another outlet:
>
> ```php
> GoodTill::forOutlet($outletId)->reports()->salesSummary($from, $to);
> ```
>
> See [[Outlets]].
