<p align="center">
  <a href="https://www.piloterr.com"><img src="images/banner.png" alt="Skruvat Scraper API by Piloterr – scrape Skruvat data as JSON" width="100%"></a>
</p>

# Skruvat Scraper API

[![Discord](https://img.shields.io/badge/Discord-Join%20the%20community-5865F2?logo=discord&logoColor=white)](https://discord.gg/CFj3ph8aHU) [![Get API key](https://img.shields.io/badge/Piloterr-Get%20a%20free%20API%20key-111827)](https://app.piloterr.com) [![API docs](https://img.shields.io/badge/Docs-OpenAPI-0EA5E9)](https://app.piloterr.com/openapi) [![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

The **Piloterr Skruvat Scraper API** lets you extract public data from Skruvat as **clean, structured JSON** — no proxies, headless browsers or HTML parsing to maintain. Endpoints available in production:

- **Skruvat Product API** — One Skruvat product.
- **Skruvat Search API** — Car parts search on Skruvat.

Use it for price monitoring, assortment tracking, competitor analysis, product research or catalog enrichment.

| Endpoint | Path | Credits | What you get |
|---|---|---|---|
| [Skruvat Product API](#skruvat-product-api) | `/v2/skruvat/product` | 200 | One Skruvat product. query is the product URL, or a path when region is se, no, dk, or fi. The object is flat and uses the same fields as a search result. Prices stay in the shop currency. |
| [Skruvat Search API](#skruvat-search-api) | `/v2/skruvat/search` | 200 | Car parts search on Skruvat. query is a keyword such as oljefilter, or a search URL. region is se, no, dk, or fi. page starts at 1. Prices stay in the shop currency. |

## Table of contents

- [How it works](#how-it-works)
- [Skruvat Product API](#skruvat-product-api)
- [Skruvat Search API](#skruvat-search-api)
- [Code examples in other languages](#code-examples-in-other-languages)
- [Practical use cases](#practical-use-cases)
- [Why Piloterr?](#why-piloterr)
- [FAQ](#faq)
- [Official SDKs](#official-sdks)
- [Related scrapers](#related-scrapers)
- [Support](#support)

## How it works

1. **Create a free Piloterr account** and copy your API key from the [dashboard](https://app.piloterr.com).
2. **Send a `GET` (or `POST`) request** to `https://api.piloterr.com/v2/...` with the header `x-api-key: YOUR_API_KEY`.
3. **Receive structured JSON** — Piloterr handles rendering, proxies, retries and parsing.

```bash
export PILOTERR_API_KEY="your-api-key"
pip install requests        # Python
# TypeScript: Node.js 18+ (native fetch), run with `npx tsx file.ts`
```

> Every endpoint accepts both `GET` (query string) and `POST` (JSON body with the same fields).

## Skruvat Product API

One Skruvat product. query is the product URL, or a path when region is se, no, dk, or fi. The object is flat and uses the same fields as a search result. Prices stay in the shop currency.

`GET | POST https://api.piloterr.com/v2/skruvat/product` · **200 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | Product URL, or a path on the shop selected by region. Example: https://www.skruvat.se/reservdelar/filter-service/oljefilter/oljefilter-p1183559 |
| `region` | string | — | Shop country when query is a path: se, no, dk, or fi. Default se. Example: se |
| `return_page_source` | boolean | — | Return the page HTML instead of the parsed product. Example: false |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/skruvat/product",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "https://www.skruvat.se/reservdelar/filter-service/oljefilter/oljefilter-p1183559",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type SkruvatProduct = {
  sku?: string;
  url?: string;
  name?: string;
  brand?: string;
  image?: string;
  price?: number;
  region?: string;
  currency?: string;
  availability?: string;
  price_display?: string;
};

const params = new URLSearchParams({
  "query": "https://www.skruvat.se/reservdelar/filter-service/oljefilter/oljefilter-p1183559",
});

const response = await fetch(`https://api.piloterr.com/v2/skruvat/product?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as SkruvatProduct;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/skruvat/product
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "https://www.skruvat.se/reservdelar/filter-service/oljefilter/oljefilter-p1183559"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "sku": "4-HU 716-2 x",
  "url": "https://www.skruvat.se/reservdelar/filter-service/oljefilter/oljefilter-p1183559",
  "name": "Oljefilter MANN-FILTER",
  "brand": "MANN-FILTER",
  "image": "https://www.skruvat.se/assets/blobs/images/products/541/4-hu%20716-2%20x_638760229935829053/4-hu%20716-2%20x_large_0.jpg",
  "price": 105,
  "region": "se",
  "currency": "SEK",
  "availability": "inStock",
  "price_display": "105 kr"
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `sku` | string |  |
| `url` | string |  |
| `name` | string |  |
| `brand` | string |  |
| `image` | string |  |
| `price` | integer |  |
| `region` | string |  |
| `currency` | string |  |
| `availability` | string |  |
| `price_display` | string |  |

## Skruvat Search API

Car parts search on Skruvat. query is a keyword such as oljefilter, or a search URL. region is se, no, dk, or fi. page starts at 1. Prices stay in the shop currency.

`GET | POST https://api.piloterr.com/v2/skruvat/search` · **200 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | Part keyword or a Skruvat search URL. Example: oljefilter |
| `region` | string | — | Shop country: se, no, dk, or fi. Default se. Example: se |
| `page` | number | — | Page number, starting at 1. Example: 2 |
| `return_page_source` | boolean | — | Return the page HTML instead of the parsed listing. Example: false |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/skruvat/search",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "oljefilter",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type SkruvatSearch = {
  results?: {
    sku?: string;
    url?: string;
    name?: string;
    brand?: string;
    image?: string;
    price?: number;
    region?: string;
    currency?: string;
    availability?: string;
    price_display?: string;
  }[];
  pagination?: {
    next?: string;
    page?: number;
    per_page?: number;
    total_pages?: number;
    total_results?: number;
  };
};

const params = new URLSearchParams({
  "query": "oljefilter",
});

const response = await fetch(`https://api.piloterr.com/v2/skruvat/search?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as SkruvatSearch;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/skruvat/search
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "oljefilter"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "results": [
    {
      "sku": "4-HU 716-2 x",
      "url": "https://www.skruvat.se/reservdelar/filter-service/oljefilter/oljefilter-p1183559",
      "name": "Oljefilter MANN-FILTER",
      "brand": "MANN-FILTER",
      "image": "https://www.skruvat.se/assets/blobs/images/products/541/4-hu%20716-2%20x_638760229935829053/4-hu%20716-2%20x_large_0.jpg",
      "price": 105,
      "region": "se",
      "currency": "SEK",
      "availability": "inStock",
      "price_display": "105 kr"
    }
  ],
  "pagination": {
    "next": "https://www.skruvat.se/search?q=oljefilter&p=2",
    "page": 1,
    "per_page": 30,
    "total_pages": 294,
    "total_results": 8807
  }
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `results[]` | object[] |  |
| `results[].sku` | string |  |
| `results[].url` | string |  |
| `results[].name` | string |  |
| `results[].brand` | string |  |
| `results[].image` | string |  |
| `results[].price` | integer |  |
| `results[].region` | string |  |
| `results[].currency` | string |  |
| `results[].availability` | string |  |
| `results[].price_display` | string |  |
| `pagination` | object |  |
| `pagination.next` | string |  |
| `pagination.page` | integer |  |
| `pagination.per_page` | integer |  |
| `pagination.total_pages` | integer |  |
| `pagination.total_results` | integer |  |

## Code examples in other languages

Ready-to-run examples live in the [`examples/`](examples) folder. Each one reads your key from the `PILOTERR_API_KEY` environment variable.

| Language | Product | Search |
|---|---|---|
| cURL (Bash) | [`product`](examples/curl/product.sh) | [`search`](examples/curl/search.sh) |
| PHP | [`product`](examples/php/product.php) | [`search`](examples/php/search.php) |
| C# | [`product`](examples/csharp/Product.cs) | [`search`](examples/csharp/Search.cs) |
| Go | [`product`](examples/go/product.go) | [`search`](examples/go/search.go) |
| Java | [`product`](examples/java/ProductExample.java) | [`search`](examples/java/SearchExample.java) |
| Ruby | [`product`](examples/ruby/product.rb) | [`search`](examples/ruby/search.rb) |
| Node.js | [`product`](examples/nodejs/product.mjs) | [`search`](examples/nodejs/search.mjs) |

## Practical use cases

- **Price monitoring** — Track prices, promotions and availability over time to react to competitors.
- **Assortment & catalog tracking** — Follow new products, delisted items and category changes.
- **Competitor analysis** — Benchmark ranges, brands and positioning across retailers.
- **Product research** — Spot best-sellers and trends from search results.
- **Catalog enrichment** — Pull titles, images and attributes into your PIM or marketplace listings.

## Why Piloterr?

- **No infrastructure** — no proxies, headless browsers or CAPTCHA solving to run yourself.
- **Structured JSON** — stable, documented fields instead of brittle HTML selectors.
- **Pay per request** — transparent credit cost per endpoint, failed requests are retried for you.
- **One API key, hundreds of sources** — Skruvat plus many other e-commerce, search and company data endpoints in the [Piloterr library](https://www.piloterr.com/library).
- **Any language** — plain HTTPS + JSON, with examples for Python, TypeScript, cURL, PHP, C#, Go, Java, Ruby and Node.js.
- **Run it over a list** — [Piloterr Dataflow](https://github.com/piloterr/dataflow) calls this API for every row of a CSV or a list, once or on a schedule, and returns the results as a file, an alert or a webhook.

## FAQ

### Is it legal to scrape Skruvat?

Collecting publicly available data is generally allowed in many jurisdictions, but rules depend on your country, the data you collect and how you use it. Avoid personal data unless you have a lawful basis, respect the website's terms where they apply, and get legal advice for your specific use case. This is not legal advice.

### Do I need proxies or a headless browser?

No. Piloterr handles rendering, proxy rotation and retries on its side. You only send an HTTPS request with your `x-api-key` header and receive JSON.

### How much does a request cost?

Credits per call: `/v2/skruvat/product` **200**, `/v2/skruvat/search` **200**. See the [Piloterr website](https://www.piloterr.com) for plans.

### What data does the Skruvat API return?

Each endpoint returns structured JSON: **Skruvat Product** — `sku`, `url`, `name`, `brand`, `image`, `price`; **Skruvat Search** — `results[]`, `results[].sku`, `results[].url`, `results[].name`, `results[].brand`, `results[].image`.

### How do I paginate Skruvat results?

Use the `page` parameter and keep requesting while the response indicates more results.

### Can I target a specific country or language?

Yes, use `region` — see the parameter tables above for accepted values.

### Can I get the raw HTML instead of JSON?

Yes. Set `return_page_source=true` and the response becomes `{"result": "..."}` with the page source.

### Which languages are supported?

Any language that can make an HTTP request. This README shows Python and TypeScript; the [`examples/`](examples) folder contains cURL, PHP, C#, Go, Java, Ruby and Node.js.

## Official SDKs

Use Piloterr from your own language with a typed client:

| SDK | Package | Install |
| --- | --- | --- |
| Node.js | [`@piloterr/sdk`](https://www.npmjs.com/package/@piloterr/sdk) | `npm install @piloterr/sdk` |
| Python | [`piloterr`](https://pypi.org/project/piloterr/) | `pip install piloterr` |
| Go | [`piloterr-go`](https://pkg.go.dev/github.com/piloterr/piloterr-go) | `go get github.com/piloterr/piloterr-go` |
| .NET | [`Piloterr`](https://www.nuget.org/packages/Piloterr) | `dotnet add package Piloterr` |
| Ruby | [`piloterr`](https://rubygems.org/gems/piloterr) | `gem install piloterr` |
| PHP | [`piloterr/sdk`](https://packagist.org/packages/piloterr/sdk) | `composer require piloterr/sdk` |
| Java | [`piloterr-java`](https://github.com/piloterr/piloterr-java) | build from source, see its README |
| CLI | [`@piloterr/cli`](https://www.npmjs.com/package/@piloterr/cli) | `npm install -g @piloterr/cli` |
| MCP server | [`@piloterr/mcp`](https://www.npmjs.com/package/@piloterr/mcp) | `npx -y @piloterr/mcp` |

## Related scrapers

- [About You Scraper API](https://github.com/piloterr/aboutyou-scraper)
- [Action Scraper API](https://github.com/piloterr/action-scraper)
- [Adidas Scraper API](https://github.com/piloterr/adidas-scraper)
- [Aeromotors Scraper API](https://github.com/piloterr/aeromotors-scraper)
- [Aldi Scraper API](https://github.com/piloterr/aldi-scraper)
- [Alibaba Scraper API](https://github.com/piloterr/alibaba-scraper)
- [All Piloterr scrapers on GitHub](https://github.com/piloterr)

## Support

- 💬 Join the [Piloterr Discord](https://discord.gg/CFj3ph8aHU) to ask questions and share what you build.
- 📚 Browse the [API reference (OpenAPI)](https://app.piloterr.com/openapi) and the [Piloterr library](https://www.piloterr.com/library).
- 🔑 [Get your API key](https://app.piloterr.com).

---

<p align="center">
  <a href="https://www.piloterr.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="images/logo-dark.svg">
      <img src="images/logo.svg" alt="Piloterr" height="32">
    </picture>
  </a>
  <br>
  <sub>Built by <a href="https://www.piloterr.com">Piloterr</a> — web scraping APIs for e-commerce, search, real estate and more, one API key.</sub>
</p>

<sub>Skruvat is a trademark of its respective owner. This repository is not affiliated with or endorsed by Skruvat. Examples are released under the MIT license.</sub>
