<p align="center">
  <a href="https://www.piloterr.com"><img src="images/banner.png" alt="Autovit Scraper API by Piloterr – scrape Autovit data as JSON" width="100%"></a>
</p>

# Autovit Scraper API

[![Discord](https://img.shields.io/badge/Discord-Join%20the%20community-5865F2?logo=discord&logoColor=white)](https://discord.gg/CFj3ph8aHU) [![Get API key](https://img.shields.io/badge/Piloterr-Get%20a%20free%20API%20key-111827)](https://app.piloterr.com) [![API docs](https://img.shields.io/badge/Docs-OpenAPI-0EA5E9)](https://app.piloterr.com/openapi) [![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

The **Piloterr Autovit Scraper API** lets you extract public data from Autovit as **clean, structured JSON** — no proxies, headless browsers or HTML parsing to maintain. Endpoints available in production:

- **Autovit Ad API** — Read one Autovit car in Romania, including price, year, mileage, description, photos, and seller.
- **Autovit Search API** — Search Autovit cars in Romania by make or listing URL, with price, year, mileage, and location.

Use it for listing monitoring, price benchmarks, stock sourcing or market analytics on second-hand and vehicle marketplaces.

| Endpoint | Path | Credits | What you get |
|---|---|---|---|
| [Autovit Ad API](#autovit-ad-api) | `/v2/autovit/ad` | 200 | Read one Autovit car in Romania, including price, year, mileage, description, photos, and seller. |
| [Autovit Search API](#autovit-search-api) | `/v2/autovit/search` | 200 | Search Autovit cars in Romania by make or listing URL, with price, year, mileage, and location. |

## Table of contents

- [How it works](#how-it-works)
- [Autovit Ad API](#autovit-ad-api)
- [Autovit Search API](#autovit-search-api)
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

## Autovit Ad API

Read one Autovit car in Romania, including price, year, mileage, description, photos, and seller.

`GET | POST https://api.piloterr.com/v2/autovit/ad` · **200 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | Autovit ad URL. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/autovit/ad",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "https://www.autovit.ro/autoturisme/anunt/ford-fiesta-ver-1-4-tdci-comfort-ID7HyuN0.html",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type AutovitAd = {
  id?: string;
  url?: string;
  fuel?: string;
  make?: string;
  name?: string;
  year?: number;
  image?: string;
  model?: string;
  price?: number;
  images?: string[];
  street?: string;
  currency?: string;
  latitude?: number;
  location?: string;
  longitude?: number;
  posted_at?: string;
  attributes?: {
    name?: string;
    value?: string;
  }[];
  mileage_km?: number;
  updated_at?: string;
  description?: string;
  seller_name?: string;
  seller_type?: string;
  price_display?: string;
};

const params = new URLSearchParams({
  "query": "https://www.autovit.ro/autoturisme/anunt/ford-fiesta-ver-1-4-tdci-comfort-ID7HyuN0.html",
});

const response = await fetch(`https://api.piloterr.com/v2/autovit/ad?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as AutovitAd;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/autovit/ad
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "https://www.autovit.ro/autoturisme/anunt/ford-fiesta-ver-1-4-tdci-comfort-ID7HyuN0.html"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "id": "7056533782",
  "url": "https://www.autovit.ro/autoturisme/anunt/ford-fiesta-ver-1-4-tdci-comfort-ID7HyuN0.html",
  "fuel": "Diesel",
  "make": "Ford",
  "name": "Ford Fiesta 1.4 TDCI Comfort",
  "year": 2008,
  "image": "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6IjFxYWxhZGQ0OTFlaDMtQVVUT1ZJVFJPIiwidyI6W3siZm4iO…",
  "model": "Fiesta",
  "price": 1490,
  "images": [
    "https://ireland.apollo.olxcdn.com/v1/files/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmbiI6IjFxYWxhZGQ0OTFlaDMtQVVUT1ZJVFJPIiwidyI6W3siZm4iO…"
  ],
  "street": "Splaiul Unirii 697 ( Starleasing pe waze )",
  "currency": "EUR",
  "latitude": 44.39793597,
  "location": "Bucuresti",
  "longitude": 26.16603684,
  "posted_at": "2026-12-18",
  "attributes": [
    {
      "name": "Marca",
      "value": "Ford"
    },
    {
      "name": "Model",
      "value": "Fiesta"
    }
  ],
  "mileage_km": 100000,
  "updated_at": "2026-11-23",
  "description": "*** 2008 Ford Fiesta Comfort 1.4 Diesel 68 Cai Euro 4 IMPECABILA !!!\n\n** Prima inmatriculare Mai 2008",
  "seller_name": "example",
  "seller_type": "dealer",
  "price_display": "1.490 €"
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `id` | string |  |
| `url` | string |  |
| `fuel` | string |  |
| `make` | string |  |
| `name` | string |  |
| `year` | integer |  |
| `image` | string |  |
| `model` | string |  |
| `price` | integer |  |
| `images` | string[] |  |
| `street` | string |  |
| `currency` | string |  |
| `latitude` | number |  |
| `location` | string |  |
| `longitude` | number |  |
| `posted_at` | string |  |
| `attributes[]` | object[] |  |
| `attributes[].name` | string |  |
| `attributes[].value` | string |  |
| `mileage_km` | integer |  |
| `updated_at` | string |  |
| `description` | string |  |
| `seller_name` | string |  |
| `seller_type` | string |  |
| `price_display` | string |  |

## Autovit Search API

Search Autovit cars in Romania by make or listing URL, with price, year, mileage, and location.

`GET | POST https://api.piloterr.com/v2/autovit/search` · **200 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | Make keyword or an Autovit listing URL. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/autovit/search",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "ford",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type AutovitSearch = {
  results?: {
    id?: string;
    url?: string;
    fuel?: string;
    make?: string;
    name?: string;
    year?: number;
    image?: string;
    model?: string;
    price?: number;
    currency?: string;
    location?: string;
    posted_at?: string;
    mileage_km?: number;
    seller_name?: string;
    seller_type?: string;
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
  "query": "ford",
});

const response = await fetch(`https://api.piloterr.com/v2/autovit/search?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as AutovitSearch;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/autovit/search
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "ford"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "results": [
    {
      "id": "7056533782",
      "url": "https://www.autovit.ro/autoturisme/anunt/ford-fiesta-ver-1-4-tdci-comfort-ID7HyuN0.html",
      "fuel": "Diesel",
      "make": "Ford",
      "name": "Ford Fiesta 1.4 TDCI Comfort",
      "year": 2008,
      "image": "https://ireland.apollo.olxcdn.com/v1/files/1qaladd491eh3-AUTOVITRO/image;s=640x480",
      "model": "Fiesta",
      "price": 1490,
      "currency": "EUR",
      "location": "Bucuresti",
      "posted_at": "2026-12-18",
      "mileage_km": 100000,
      "seller_name": "example",
      "seller_type": "dealer",
      "price_display": "1.490 €"
    }
  ],
  "pagination": {
    "next": "https://www.autovit.ro/autoturisme?page=2",
    "page": 1,
    "per_page": 32,
    "total_pages": 1495,
    "total_results": 47821
  }
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `results[]` | object[] |  |
| `results[].id` | string |  |
| `results[].url` | string |  |
| `results[].fuel` | string |  |
| `results[].make` | string |  |
| `results[].name` | string |  |
| `results[].year` | integer |  |
| `results[].image` | string |  |
| `results[].model` | string |  |
| `results[].price` | integer |  |
| `results[].currency` | string |  |
| `results[].location` | string |  |
| `results[].posted_at` | string |  |
| `results[].mileage_km` | integer |  |
| `results[].seller_name` | string |  |
| `results[].seller_type` | string |  |
| `results[].price_display` | string |  |
| `pagination` | object |  |
| `pagination.next` | string |  |
| `pagination.page` | integer |  |
| `pagination.per_page` | integer |  |
| `pagination.total_pages` | integer |  |
| `pagination.total_results` | integer |  |

## Code examples in other languages

Ready-to-run examples live in the [`examples/`](examples) folder. Each one reads your key from the `PILOTERR_API_KEY` environment variable.

| Language | Ad | Search |
|---|---|---|
| cURL (Bash) | [`ad`](examples/curl/ad.sh) | [`search`](examples/curl/search.sh) |
| PHP | [`ad`](examples/php/ad.php) | [`search`](examples/php/search.php) |
| C# | [`ad`](examples/csharp/Ad.cs) | [`search`](examples/csharp/Search.cs) |
| Go | [`ad`](examples/go/ad.go) | [`search`](examples/go/search.go) |
| Java | [`ad`](examples/java/AdExample.java) | [`search`](examples/java/SearchExample.java) |
| Ruby | [`ad`](examples/ruby/ad.rb) | [`search`](examples/ruby/search.rb) |
| Node.js | [`ad`](examples/nodejs/ad.mjs) | [`search`](examples/nodejs/search.mjs) |

## Practical use cases

- **Listing monitoring** — Get alerted when new ads matching your criteria are published.
- **Price benchmarks** — Compute market prices per model, category or location.
- **Sourcing** — Find stock, vehicles, parts or equipment faster than manual browsing.
- **Market analytics** — Measure supply, turnover and pricing trends over time.
- **Data products** — Feed valuation models and dashboards with structured listings.

## Why Piloterr?

- **No infrastructure** — no proxies, headless browsers or CAPTCHA solving to run yourself.
- **Structured JSON** — stable, documented fields instead of brittle HTML selectors.
- **Pay per request** — transparent credit cost per endpoint, failed requests are retried for you.
- **One API key, hundreds of sources** — Autovit plus many other e-commerce, search and company data endpoints in the [Piloterr library](https://www.piloterr.com/library).
- **Any language** — plain HTTPS + JSON, with examples for Python, TypeScript, cURL, PHP, C#, Go, Java, Ruby and Node.js.
- **Run it over a list** — [Piloterr Dataflow](https://github.com/piloterr/dataflow) calls this API for every row of a CSV or a list, once or on a schedule, and returns the results as a file, an alert or a webhook.

## FAQ

### Is it legal to scrape Autovit?

Collecting publicly available data is generally allowed in many jurisdictions, but rules depend on your country, the data you collect and how you use it. Avoid personal data unless you have a lawful basis, respect the website's terms where they apply, and get legal advice for your specific use case. This is not legal advice.

### Do I need proxies or a headless browser?

No. Piloterr handles rendering, proxy rotation and retries on its side. You only send an HTTPS request with your `x-api-key` header and receive JSON.

### How much does a request cost?

Credits per call: `/v2/autovit/ad` **200**, `/v2/autovit/search` **200**. See the [Piloterr website](https://www.piloterr.com) for plans.

### What data does the Autovit API return?

Each endpoint returns structured JSON: **Autovit Ad** — `id`, `url`, `fuel`, `make`, `name`, `year`; **Autovit Search** — `results[]`, `results[].id`, `results[].url`, `results[].fuel`, `results[].make`, `results[].name`.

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

- [Aqar Scraper API](https://github.com/piloterr/aqar-scraper)
- [Automobile.tn Scraper API](https://github.com/piloterr/automobiletn-scraper)
- [Autoplius Scraper API](https://github.com/piloterr/autoplius-scraper)
- [AutoScout24 Scraper API](https://github.com/piloterr/autoscout24-scraper)
- [Autotalli Scraper API](https://github.com/piloterr/autotalli-scraper)
- [Autotrader Scraper API](https://github.com/piloterr/autotrader-scraper)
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

<sub>Autovit is a trademark of its respective owner. This repository is not affiliated with or endorsed by Autovit. Examples are released under the MIT license.</sub>
