# go-lcsc

[![Go Reference](https://pkg.go.dev/badge/github.com/PatrickWalther/go-lcsc.svg)](https://pkg.go.dev/github.com/PatrickWalther/go-lcsc)
[![Go Report Card](https://goreportcard.com/badge/github.com/PatrickWalther/go-lcsc)](https://goreportcard.com/report/github.com/PatrickWalther/go-lcsc)
[![Tests](https://github.com/PatrickWalther/go-lcsc/actions/workflows/test.yml/badge.svg)](https://github.com/PatrickWalther/go-lcsc/actions)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

Unofficial, zero-dependency Go client for [LCSC](https://www.lcsc.com) (Go 1.23+): keyword and parametric search, category tree, product details, cross-reference alternates, marketplace offers, and media/datasheet helpers.

> **Note:** LCSC does not publish an official public API for these endpoints; they are undocumented and may change without notice. Review LCSC's terms before bulk collection or redistribution.

## Installation

```bash
go get github.com/PatrickWalther/go-lcsc
```

## Quick Start

```go
package main

import (
	"context"
	"fmt"
	"log"
	"time"

	"github.com/PatrickWalther/go-lcsc"
)

func main() {
	client := lcsc.NewClient(
		lcsc.WithCurrency("USD"),
		lcsc.WithRateLimit(5),
	)
	defer client.Close()

	ctx, cancel := context.WithTimeout(context.Background(), 15*time.Second)
	defer cancel()

	search, err := client.Search.Keyword(ctx, &lcsc.SearchRequest{Keyword: "STM32F103"})
	if err != nil {
		log.Fatal(err)
	}
	if len(search.Products) == 0 {
		log.Fatal("no products found")
	}

	product, err := client.Product.Details(ctx, search.Products[0].ProductCode)
	if err != nil {
		log.Fatal(err)
	}
	amount, currency := product.PriceBreakAmount(0)
	fmt.Printf("%s - %s | stock=%d | %.4f %s\n",
		product.ProductCode, product.ProductModel, product.StockNumber, amount, currency)
}
```

## Services & Key Methods

| Service | Methods |
|---|---|
| `client.Search` | `Keyword(ctx, req)`, `Route(ctx, keyword)`, `Parametric(ctx, query, opts)`, `List(ctx, req)`, `Facets(ctx, filter)`, `Similar(ctx, code, opts)` |
| `client.Product` | `Details(ctx, code)`, `ResolveDatasheetURL(ctx, rawURL)` (resolves HTML viewer/legacy URLs to direct PDF) |
| `client.Catalog` | `Tree(ctx)`, `Path(ctx, id)`, `Leaves(ctx, id)`, `ChildCounts(ctx, id)` |
| `client.Alternates` | `List(ctx, req)` (cross-reference alternates + `Match().Label()` / `Match().IsDropIn()`) |
| `client.ThirdParty` | `Offers(ctx, req)` (marketplace offers like Waldom/Rochester), `HasStock(ctx, code)` |

Useful helpers:
- **Pricing**: `Product.PriceBreakAmount(i)`, `Offer.PriceBreakAmount(i)`, `PriceBreak.PriceIn(currency)`, `FlashSale.Amount()` — returns price + actual currency (since missing `CurrencyPrice` falls back to USD).
- **Lifecycle & Specs**: `Product.Lifecycle()`, `Product.AllowsBackorder()`, `Product.CatalogPath()`, `Product.SimilarFilter(relax...)`, `lcsc.DiffParameters(orig, alt)`.
- **Media & Facets**: `Product.ImageURL(size)`, `lcsc.ImageURLAtSize(url, size)` (`ImageSizeSmall`/`Medium`/`Large`), `Facets.ExpandParams(params)`.

## Options & Defaults

Pass options to `lcsc.NewClient(opts...)`:

- `WithCurrency(code)` — `USD`, `CNY`, `EUR`, or `HKD` (via `currencyCode` cookie).
- `WithHTTPClient(*http.Client)`, `WithBaseURL(url)` — custom transport/endpoint.
- `WithRateLimit(rps)` — token bucket rate limit (default 5 req/s; use 1–2 req/s for interactive/bulk jobs).
- `WithRetryConfig(RetryConfig)`, `WithoutRetry()` — retries network/429/5xx and respects `Retry-After` (up to `MaxBackoff`).
- `WithCache(Cache)`, `WithCacheConfig(CacheConfig)`, `WithoutCache()` — in-memory cache enabled by default; call `client.ClearCache()` to flush. Always `defer client.Close()`.

## Errors & Caveats

- Sentinel errors (`errors.Is`): `ErrInvalidRequest` (also envelope 405), `ErrNotFound`, `ErrRateLimited`, `ErrServer`. Full details are in `*lcsc.APIError` (`StatusCode`, `Code`, `Message`, `RetryAfter`).
- `Search.List` caps pagination at 5,000 rows (`Page * PageSize <= 5000`, `PageSize <= 100`) and requires leaf category IDs in `Filter.CatalogIDs` (use `Catalog.Leaves`). Unknown parameter names in `Filter.Params` silently return 0 rows.

## Testing

```bash
go test ./...
go test -tags=integration -run Integration ./...
```

## License

MIT — see [LICENSE](LICENSE).
