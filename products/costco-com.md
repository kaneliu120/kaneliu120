# Costco Retail Prices & Item Numbers | 8 Country Sites

**Costco 商品零售价与货号清单｜8 国站点**

E-commerce / 电商 · Source: costco.com · Full web page: [https://kaneliu120.github.io/datasets/costco-com/](https://kaneliu120.github.io/datasets/costco-com/)

This page sells a Costco price list as a CSV: products from the US, Canada, Mexico, UK, Australia, Japan, Korea or Taiwan Costco sites for your keyword, with item numbers and prices.

| | |
|---|---|
| Coverage | Costco products, prices, ratings, categories, reviews and warehouse locations across 8 markets, one row per entity. |
| Collection modes | Auto (infer from the fields you fill) (`auto`), Keyword search (`keywordSearch`), Category browse (`categoryBrowse`), Product detail (`productDetail`), Warehouse locations (`warehouseLocations`), Category tree (`categoryTree`), Specialty / topic browse (`specialtyBrowse`), Product reviews (`productReviews`) |
| Row contract | 1 row = 1 entity. Each row is one product from public Costco search results, with item numbers and prices to compare. |
| Output fields | 147 documented; free sample has 12 columns |
| Order size | 1–100,000 rows per shop order (default 200) |

## Where to get it

| Channel | Link |
|---|---|
| OpenData Shop | [Order as CSV or Excel (English product page)](https://shop.opendata.best/products/costco-price-list) |
| OpenData Shop | [中文商品页](https://shop.opendata.best/products/costco-price-list?lang=zh) |
| Free sample | [Online sample preview](https://shop.opendata.best/samples/costco-price-list) |
| Free sample | [Download the sample CSV (no login)](https://shop.opendata.best/samples/costco-price-list.csv) |
| Claude | [Connect Claude to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-claude) |
| Gemini | [Connect Gemini CLI to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-gemini) |
| MCP gateway | [OpenAPI description of this source's MCP tool](https://ai.opendata.best/s/costco-com/openapi.json) |
| Apify Store | [Apify Actor costco-scraper](https://apify.com/lentic_clockss/costco-scraper) |
| x402 (USDC on Base) | [OpenAPI description, pay per row without an account](https://x402.opendata.best/s/costco-com/openapi.json) |
| RapidAPI | [RapidAPI listing (kaneliu10 team)](https://rapidapi.com/kaneliu10/api/costco-products-prices-and-warehouses) |
| API.market | [API.market listing](https://api.market/store/opendata-best/costco-products) |
| APIHub.io gateway | [OpenAPI 3.0 description of the APIHub.io gateway](https://ah-costco-com.opendata.best/s/costco-com/openapi.json) |
| n8n | [n8n-nodes-opendata-actors (OpenData Catalog node, source costco-com)](https://www.npmjs.com/package/n8n-nodes-opendata-actors) |
| Wiki | [Encyclopedia article for this Actor / Worker](https://kaneliu120.github.io/wiki/actors/costco-com/) |
| Wiki | [Directory of all public Apify Actors and Workers](https://kaneliu120.github.io/wiki/apify-actors/) |
| Hugging Face | [Sample CSV on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/samples/costco-price-list.csv) |
| Hugging Face | [Product documentation on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/products/costco-com.md) |
| Web page | [https://kaneliu120.github.io/datasets/costco-com/](https://kaneliu120.github.io/datasets/costco-com/) |

MCP endpoint for this source: `https://ai.opendata.best/s/costco-com/mcp` · all sources: `https://ai.opendata.best/mcp` (MCP clients only).

API.market native MCP endpoint: `https://api.market/api/mcp/opendata-best/costco-products` (API.market key required).

x402 pay-per-call endpoint: `https://x402.opendata.best/s/costco-com/v1/search` (402 quote, USDC on Base).

## Overview

You get a file with one row per product, read from public Costco keyword search results on your chosen country site. You can compare the online products offered there.

You can see product names and brands, with prices, currencies and availability. Ratings and review counts help you compare customer feedback. Product links let you review items. Both the item number in the link and the product code on the page are kept because they often differ.

The 8 country sites cover United States, Canada, Mexico, United Kingdom, Australia, Japan, South Korea and Taiwan.

### What the file contains

- **Products and item numbers.** You get product names, brands and links, with both the item number from the link and the product code on the page because they often differ.
- **Prices and availability.** You can compare public online prices and currencies, with availability for the chosen country site.
- **Ratings and reviews.** You get customer ratings and review counts to compare feedback on products returned by your search.

### What does Costco Scraper do?

Costco Scraper collects publicly available shopping and warehouse data from `costco.com`, `costco.ca`, `costco.com.mx`, `costco.co.uk`, `costco.com.au`, `costco.co.jp`, `costco.co.kr`, `costco.com.tw`, `costco.is`, `costco.co.nz`, `costco.fr`, `costco.es`, and `costco.se`. Use one target per run for price tracking, assortment research, review analysis, or location lookup.

- **Product listings:** search with `keyword`, browse with `categoryUrl` or `categorySlug`, or choose a `topic`.
- **Product details:** use `productUrl` or `itemId`.
- **Reviews:** choose `productReviews`; each review is a separately billed row, not an automatic addition to a product row.
- **Locations and categories:** choose `warehouseLocations` or `categoryTree`.
- **Optional enrichment:** `enrichDetails` is off by default. It adds available product details to existing listing rows, rather than creating extra rows.

This is an unofficial tool, not affiliated with Costco. It does not place orders or access private member accounts.

### What data can you extract from Costco?

Fields depend on the selected mode and what Costco provides. Missing values may be absent or `null`. `rowType` distinguishes products, reviews, warehouses, and categories.

#### Product rows

| Field | Description | Example |
| --- | --- | --- |
| `rowType` | Entity type | `product` |
| `itemId` | Costco item number | `4000376434` |
| `sku` | Additional product identifier, when supplied | `null` |
| `title` | Product name | `Paper towels, 12 rolls` |
| `url` | Product link | `https://www.costco.com/p/-/ninja-crispi-portable-air-fryer/4000376434` |
| `upc` | Barcode number, when supplied | `null` |
| `price` | Displayed price, not a checkout quote | `119.99` |
| `warehousePrice` / `deliveryPrice` | Warehouse and delivery prices, when shown separately | `null` |
| `promotions` / `instantSavings` | Active offers and member instant savings, when shown | `null` |
| `priceEndsIn97` | `true` when the displayed price ends in `.97` (clearance signal) | `null` |
| `englishName` | Secondary English product title on non-English markets, when supplied | `null` |
| `changeType` / `previousValue` | Incremental diff status (`new`, `changed`, `unchanged`, `expired`) and prior values when `incrementalMode` is active | `null` |
| `currency` | Currency associated with the price | `USD` |
| `brand` | Brand shown for the product | `Ninja` |
| `rating` | Average product rating | `4.7` |
| `reviewCount` | Number of ratings or reviews shown | `125` |
| `availability` | Availability information when supplied | `InStock` |
| `images` | Product image links, when available | `[]` |
| `features` / `specs` | Feature bullets and specifications, mostly on product details | `null` |
| `pdp` | Additional details on enriched listing rows | `{"brand":"Ninja"}` |
| `browseCountry` | Selected market | `US` |
| `sourceSurface` | Type of page supplying the row | `keywordSearch` |
| `scrapedAt` | Collection timestamp | `2026-10-24T00:00:00Z` |

#### Review rows

| Field | Description | Example |
| --- | --- | --- |
| `rowType` | Entity type | `review` |
| `reviewId` | Review identifier | `example-review-1` |
| `itemId` | Reviewed item's number, when supplied | `10024438` |
| `title` | Review heading | `Useful size` |
| `text` | Review content when provided under this field | `Fits the shelf well.` |
| `rating` | Individual review score | `4` |
| `author` | Public reviewer display name | `Jane Doe` |
| `submissionTime` | Review publication timestamp | `2026-10-20T12:00:00Z` |
| `helpfulVotes` / `unhelpfulVotes` | Vote counts | `3` / `0` |
| `isRecommended` / `isVerifiedPurchaser` | Recommendation and verified-buyer flags | `true` / `false` |
| `photos` | Attached photo links | `[]` |
| `averageRating` / `totalReviewCount` | Product rating summary | `4.6` / `125` |
| `ratingDistribution` | Star counts | `{"5":90,"4":20}` |

#### Warehouse rows

| Field | Description | Example |
| --- | --- | --- |
| `rowType` | Entity type | `warehouse` |
| `warehouseNumber` | Warehouse number | `1` |
| `name` | Warehouse name | `Example warehouse` |
| `url` | Warehouse link | `https://www.costco.com/warehouse-locations` |
| `address` | Street address | `100 Example Ave` |
| `city` / `state` / `zip` | Locality, region, and postal code | `Seattle` / `WA` / `98101` |
| `phone` | Public phone number | `(555) 555-0100` |
| `geo` | Coordinates | `{"lat":47.6,"lng":-122.3}` |
| `hours` / `services` | Opening hours and available services | `["Gas Station","Pharmacy"]` |
| `distance` | Distance from searched postal code | `2.4` |
| `gasPrices` | Fuel prices on US gas-station warehouses | `{"regular":3.89}` |

#### Category rows

| Field | Description | Example |
| --- | --- | --- |
| `rowType` | Entity type | `category` |
| `name` | Category name | `Grocery & Household` |
| `slug` | Category path identifier | `grocery-household` |
| `url` | Category link | `https://www.costco.com/grocery-household.html` |
| `depth` | Category level, when available | `1` |
| `parentId` | Parent category identifier, when supplied | `null` |
| `path` | Category hierarchy, when supplied | `["grocery-household"]` |

### How to scrape Costco

1. Open Costco Scraper in Apify Console.
2. Choose `browseCountry` and fill one target, such as `keyword`.
3. Set `maxResults` to `3` for a small first run.
4. Click **Start** and wait for completion.
5. Open the dataset and download your rows or read them through the API.

Empty input starts the form's example: `paper towels` in `CA` (Canada), limited to 3 rows. This is a billed example, not a free preview. With `mode` set to `auto`, filling one target selects its matching mode. `warehouseLocations` and `categoryTree` runs need no target and do not become examples. A `productDetail`, `productReviews`, `categoryBrowse`, or `specialtyBrowse` run without its target, or an unknown `mode`, stops with `INVALID_INPUT:` before any row is collected.

#### Keyword search

Fill `keyword`, such as `paper towels`. Set `browseCountry` for the desired market; use words appropriate to that market.

#### Category browse

Fill `categoryUrl` or `categorySlug`. Full links must match `browseCountry`. A US example is `grocery-household`.

#### Specialty browse

Set `topic` to `hotBuys`, `whatsNew`, `warehouseOnly`, or `grocery`. Topic availability varies by market.

#### Product detail

Fill `productUrl` or `itemId`. This selects `productDetail` automatically and returns details for one product, not a list of unrelated products.

#### Product reviews

Select `mode: productReviews` explicitly, then fill `productUrl` or `itemId`. Without this mode, a product target selects product details instead.

#### Warehouse locations

Select `mode: warehouseLocations`. Add `zip` to request a postal-code search where supported. Results are warehouse entries, not product-level stock guarantees.

#### Category tree

Select `mode: categoryTree` to get category entries. The returned list is not a guarantee of an exhaustive or fully current catalog.

### What you can do with it

- Sort by the number of reviews to compare widely reviewed products.
- Match item numbers and product names to compare prices across country sites.
- Filter by availability to compare products listed as available.

### Why use this Costco scraper?

- **Pay for delivered rows.** Product, review, category, and warehouse rows use the same per-row price.
- **Keep delivered data.** A run that reaches its timeout delivers the rows collected so far and gives you a cursor to continue.
- **Understand failures.** Input errors explain what to fix; `RUN_SUMMARY` and, on failure, `ERROR_SUMMARY` provide run information.
- **Keep missing data honest.** Unavailable fields stay empty rather than becoming invented prices or contact details.
- **Compare markets deliberately.** Select a market per run and keep `browseCountry` with your exports.
- **No proxy setup.** You do not need to set up proxies.

## 中文说明

每条是 Costco 公开搜索结果中的一件商品，含货号和价格，便于比较。填写“搜索词”，选择“Costco 国家站”，也可设置“排序方式”或填写“邮编（用于当地价格和库存）”。

你会得到一份文件，每条对应一件商品，来自所选 Costco 国家站的公开关键词搜索结果。你可以比较该站提供的线上商品。

你可以查看商品名称和品牌，以及价格、币种和供货情况。评分和评价数便于比较买家反馈，商品链接让你进一步查看商品。链接中的货号和页面上的商品代码都会保留，因为两者经常不同。

8 个国家站覆盖美国、加拿大、墨西哥、英国、澳大利亚、日本、韩国和中国台湾。

- **商品与货号**：你会得到商品名称、品牌和链接，同时保留链接中的货号和页面上的商品代码，因为两者经常不同。
- **价格与供货情况**：你可以比较公开的线上价格和币种，以及所选国家站的供货情况。
- **评分与评价**：你会得到买家评分和评价数，便于比较搜索返回商品的买家反馈。

**用法**

- 按评价数排序，比较收到较多评价的商品。
- 对应货号和商品名称，比较不同国家站的价格。
- 按供货情况筛选，比较标为有货的商品。

**限制**

- 默认国家站为美国；邮编仅适用于美国站和加拿大站。
- 登录后才可见的会员专享价可能不显示，每个订单最多 100,000 条。
- 不含分类浏览、Hot Buys、仓储店名录、当日达、药房、旅游、照片中心、商业配送和 Costco 中国大陆站。

## Input parameters

All 30 parameters of the Apify Actor `lentic_clockss/costco-scraper` (from its input schema).

| Parameter | Title | Type | Default / allowed | What it does |
|---|---|---|---|---|
| `mode` | Mode | string | default `"auto"`; one of `auto`, `keywordSearch`, `categoryBrowse`, `productDetail`, `warehouseLocations`, `categoryTree`, `specialtyBrowse`, `productReviews` | Leave on Auto to select a mode from the target field you fill. Choose Product reviews, Warehouse locations, or Category tree explicitly when you want those rows. |
| `keyword` | Keyword | string | — | Search words, e.g. paper towels. Fill this (and nothing else) to search Costco. |
| `productUrl` | Product URL | string | — | Costco product link for the selected market, such as /p/-/product-name/100234271, /p/159858, or a .product.100234271.html link. Product paths without the domain are also accepted. |
| `itemId` | Item ID | string | — | Item number or product code from the Costco product link; it may differ from the sku in the output. |
| `categoryUrl` | Category URL | string | — | Category link for the selected Costco market. A category path without the domain is also accepted. |
| `categorySlug` | Category slug | string | — | Category path or code without the domain, such as grocery-household (US/CA) or Hot-Buys (UK). |
| `topic` | Specialty topic | string | one of `hotBuys`, `whatsNew`, `warehouseOnly`, `grocery` | Choose Hot Buys, What's New, Warehouse only, or Grocery to collect specialty listings. Availability varies by market. |
| `maxResults` | Max results per input | integer | default `70`; 1–500 | Most rows for this search, category, product, warehouse, topic, or review input. Default 70. Searches, category and topic listings, and reviews continue past 70; a category tree or warehouse list returns at most 70 rows. All returned row types count together. The run stops at your maximum total charge. Free Apify plan: up to 200 rows per run and 10 runs of this Actor. |
| `browseCountry` | Market | string | default `"US"`; one of `US`, `CA`, `MX`, `UK`, `AU`, `JP`, `KR`, `TW`, `IS`, `NZ`, `FR`, `ES`, `SE` | Choose the Costco storefront market (GB is accepted as an alias for UK). France, Spain, and Sweden publish physical warehouse locations only without an online product catalog. |
| `locale` | Language / locale | string | — | Optional market locale such as fr-CA on Canada, or secondary English catalog labels (en-MX, en-JP, en-KR, en-TW, en-IS). Defaults to the market's primary language. |
| `zip` | ZIP / postal code | string | — | Optional ZIP / postal code for warehouse and stock context. |
| `warehouse` | Warehouse | string | — | Optional warehouse identifier for location context. This does not guarantee product availability at that warehouse. |
| `dept` | Department filter | string | — | Optional department filter for supported keyword searches. Available departments vary by market. |
| `sort` | Sort | string | — | Requested order: relevance, priceAsc, priceDesc, newest, rating, oldest, highestRated, lowestRated, or mostHelpful. Availability varies by mode and market. |
| `currency` | Currency | string | — | Optional currency setting; otherwise the selected market determines it. This is not a currency-conversion feature. |
| `ratings` | Review star filter | array | — | Optional star ratings (1 to 5, e.g. [1, 2] or [5]) when collecting productReviews. |
| `dateFrom` | Review start date | string | — | Optional earliest review date (YYYY-MM-DD) when collecting productReviews. |
| `dateTo` | Review end date | string | — | Optional latest review date (YYYY-MM-DD) when collecting productReviews. |
| `incrementalMode` | Incremental mode | string | one of `off`, `emitChanged`, `newOnly` | Compare rows against a saved snapshot across scheduled runs: off returns all collected rows, emitChanged returns new and changed rows (such as price drops or stock flips), and newOnly returns unseen items only. |
| `stateKey` | Incremental state key | string | — | Optional name for the saved incremental snapshot so separate schedules keep independent state. Leave empty to derive one from your target input. |
| `emitUnchanged` | Include unchanged rows | boolean | — | When incrementalMode is active, also return rows whose tracked price, stock, and rating fields have not changed (marked with changeType unchanged). |
| `emitExpired` | Include disappeared rows | boolean | — | When incrementalMode is active on a completed run, add one expired row for each previously seen item that no longer appears. |
| `query` | Query (alias) | string | — | Same as Keyword (older name). |
| `slug` | Product slug | string | — | Optional product-name path used with itemId when forming a product link. |
| `page` | Start page | integer | default `1`; 1–… | Starting page for supported listing modes, from 1 to 200. The default is 1. |
| `maxPages` | Max pages | integer | 1–50 | Optional page cap for each batch of up to 70 rows; the total is set by maxResults. Leave empty to page until maxResults rows are collected or results run out. |
| `enrichDetails` | Enrich listings with product details | boolean | default `false` | Add available product details to the first enrichLimit listing rows in each part. Off by default; enrichment updates existing rows rather than adding rows. |
| `enrichLimit` | Listing enrichment limit | integer | default `5`; 0–50 | Maximum listing rows to enrich in each part when enrichDetails is true. Default 5; allowed range 0 to 50. |
| `workerBaseUrl` | Developer testing setting | string | — | Leave empty. Used only by the developer for testing. |
| `cursor` | Continue from cursor | string | — | Continue a run that stopped at its time limit or was aborted gracefully: paste RUN_SUMMARY.nextCursor from that run and keep the rest of the input the same. A cursor works once and is valid for 6 hours. Usually leave empty. |

### Example input

**Example input**

```json
{
  "keyword": "paper towels",
  "browseCountry": "US",
  "maxResults": 3
}
```

**Example input**

```json
{
  "categorySlug": "grocery-household",
  "maxResults": 3
}
```

**Example input**

```json
{
  "topic": "hotBuys",
  "maxResults": 3
}
```

## Output fields

| Field | Type | Title | Description |
|---|---|---|---|
| `rowType` | string \| null | Row type | Kind of row: product, review, warehouse, category, or another entity type. |
| `id` | string \| number \| null | Row ID | Stable identifier of the row's entity (item ID, review ID, warehouse number or category slug). |
| `entityId` | string \| number \| null | Entity ID | Entity identifier shared by the parent and child rows of the same entity. |
| `source` | string \| null | Source | Site the row was collected from (costco). |
| `mode` | string \| null | Mode | Actor mode that produced the row, e.g. keywordSearch or productReviews. |
| `market` | string \| null | Market | Costco market of the row (same value as browseCountry). |
| `browseCountry` | string \| null | Browse country | Costco market code: US, CA, MX, UK, AU, JP, KR, TW, IS, NZ, FR, ES or SE. |
| `sourceSurface` | string \| null | Source surface | Costco surface the data came from, e.g. catalog search, product page, review feed or warehouse locator. |
| `platform` | string \| null | Platform | Costco storefront platform of the market (for example GRS/ECOM or SAP OCC). |
| `enginePath` | string \| null | Engine path | Collection path used for the row (HTTP API, HTML page or browser fallback). |
| `position` | integer \| null | Position | 1-based position of the row in the result list. |
| `page` | integer \| null | Page | Result page the row was found on. |
| `scrapedAt` | string \| null | Scraped at | ISO 8601 time the row was collected. |
| `capturedAt` | string \| null | Captured at | ISO 8601 time the Actor stored the row. |
| `url` | string \| null | URL | Canonical Costco URL of the product, reviewed product, warehouse or category. |
| `itemId` | string \| null | Item ID | Costco item number of the product. |
| `sku` | string \| null | SKU | Costco SKU or product code. |
| `upc` | string \| null | UPC | Universal Product Code (barcode) when Costco publishes it. |
| `modelNumber` | string \| null | Model number | Manufacturer model number. |
| `title` | string \| null | Title | Product name, or the review headline on review rows. |
| `englishName` | string \| null | English name | Secondary English product title when published by non-English Costco markets. |
| `brand` | string \| null | Brand | Product brand. |
| `price` | number \| string \| null | Price | Current price shown to the shopper, in the row currency. |
| `warehousePrice` | number \| string \| null | Warehouse price | In-warehouse price when it differs from the online price. |
| `deliveryPrice` | number \| string \| null | Delivery price | Online or delivery price when Costco shows it separately. |
| `originalPrice` | number \| string \| null | Original price | Price before the current discount. |
| `listPrice` | number \| string \| null | List price | Regular list price. |
| `prices` | array \| object \| null | Prices | All price entries Costco returned for the product (per channel or per variant). |
| `discountValue` | number \| string \| null | Discount value | Amount of the current discount. |
| `instantSavings` | number \| string \| object \| null | Instant savings | Member instant-savings amount or offer. |
| `promotions` | array \| null | Promotions | Active promotions and coupons on the product. |
| `priceDisplay` | string \| null | Price display | Price text as displayed on the page. |
| `priceInCartOnly` | boolean \| null | Price in cart only | True when the price is only shown in the cart. |
| `priceEndsIn97` | boolean \| null | Price ends in .97 | True when the price ends in .97 (a Costco clearance signal). |
| `displayExVatPrice` | boolean \| null | Display ex-VAT price | True when Costco flags the item as displaying an ex-VAT price. |
| `warehouseOnly` | boolean \| null | Warehouse only | True when Costco marks the product as warehouse-only. |
| `stockLevel` | integer \| null | Stock level | Numeric stock count when published by the storefront. |
| `changeType` | string \| null | Change type | Incremental diff classification when incrementalMode is enabled: new, changed, unchanged, or expired. |
| `previousValue` | object \| null | Previous value | Previous tracked field values when changeType is changed or expired. |
| `currency` | string \| null | Currency | ISO 4217 currency code of the prices. |
| `membersOnly` | boolean \| null | Members only | True when the product is sold to members only. |
| `rating` | number \| string \| null | Rating | Average star rating of the product, or the star rating given on review rows. |
| `reviewCount` | integer \| number \| null | Review count | Number of reviews of the product. |
| `availability` | string \| null | Availability | Overall availability status of the product. |
| `warehouseAvailability` | string \| object \| null | Warehouse availability | Availability of the product in warehouses. |
| `deliveryAvailability` | string \| object \| null | Delivery availability | Availability of the product for online delivery. |
| `inStock` | boolean \| null | In stock | True when the product is in stock. |
| `inventory` | object \| array \| null | Inventory | Inventory details returned by the guest inventory lookup. |
| `imageUrl` | string \| null | Image URL | Main product image URL. |
| `images` | array \| null | Images | Product image URLs (capped list). |
| `description` | string \| null | Description | Product description text. |
| `summary` | string \| null | Summary | Short product summary or highlights text. |
| `features` | array \| string \| null | Features | Product feature bullet points. |
| `specs` | object \| array \| null | Specifications | Product specifications as name/value pairs. |
| `attributes` | object \| array \| null | Attributes | Additional product attributes. |
| `options` | array \| object \| null | Options | Selectable product options such as size or color. |
| `manuals` | array \| null | Manuals | Links to product manuals and documents. |
| `skus` | array \| null | Child SKUs | Variant SKUs of the product. |
| `categories` | array \| null | Categories | Category names the product belongs to. |
| `breadcrumbs` | array \| null | Breadcrumbs | Category breadcrumb trail of the product page. |
| `categoryCode` | string \| null | Category code | Costco category code. |
| `categorySlug` | string \| null | Category slug | Costco category slug. |
| `categoryPath` | string \| array \| null | Category path | Full category path of the product. |
| `pdp` | object \| null | Product page details | Extra product page details added by detail enrichment. |
| `enrichPath` | string \| null | Enrichment path | How detail enrichment was done (for example the Mobile PDP API). |
| `missingFields` | array \| null | Missing fields | Fields Costco did not publish for this row. |
| `resultTotal` | integer \| null | Result total | Total number of results Costco reported for the query. |
| `queryZip` | string \| null | Query ZIP | ZIP or postal code used for the request. |
| `zip` | string \| null | ZIP | ZIP or postal code of the row (warehouse address or delivery location). |
| `sellerName` | string \| null | Seller name | Seller of the product (Costco or a marketplace seller). |
| `sellerUrl` | string \| null | Seller URL | Seller page URL. |
| `sellerType` | string \| null | Seller type | Seller type, e.g. first party or marketplace. |
| `fulfillmentType` | string \| null | Fulfillment type | How the product is fulfilled (warehouse, delivery, 2-day or same-day). |
| `leadSource` | string \| null | Lead source | Where the row's entity data came from. |
| `reviewId` | string \| null | Review ID | Bazaarvoice review ID. |
| `productId` | string \| null | Product ID | Product ID the review belongs to. |
| `productUrl` | string \| null | Product URL | Costco URL of the reviewed product. |
| `author` | string \| null | Author | Reviewer display name. |
| `userNickname` | string \| null | User nickname | Reviewer nickname as published. |
| `authorId` | string \| null | Author ID | Reviewer ID. |
| `userLocation` | string \| null | User location | Reviewer location as published. |
| `submissionTime` | string \| null | Submission time | ISO 8601 time the review was submitted. |
| `lastModificationTime` | string \| null | Last modification time | ISO 8601 time the review was last changed. |
| `text` | string \| null | Text | Review text. |
| `reviewText` | string \| null | Review text | Review text (same as text, kept for compatibility). |
| `ratingRange` | integer \| number \| null | Rating range | Maximum possible star rating. |
| `recommended` | boolean \| null | Recommended | True when the reviewer recommends the product. |
| `isRecommended` | boolean \| null | Is recommended | True when the reviewer recommends the product (Bazaarvoice field). |
| `verifiedPurchaser` | boolean \| null | Verified purchaser | True when the reviewer is a verified buyer. |
| `isVerifiedPurchaser` | boolean \| null | Is verified purchaser | True when the reviewer is a verified buyer (Bazaarvoice field). |
| `isSyndicated` | boolean \| null | Is syndicated | True when the review was syndicated from another site. |
| `syndicationSource` | object \| string \| null | Syndication source | Site the syndicated review came from. |
| `sourceClient` | string \| null | Source client | Bazaarvoice client that published the review. |
| `contentLocale` | string \| null | Content locale | Locale of the review text. |
| `helpfulVotes` | integer \| null | Helpful votes | Number of shoppers who found the review helpful. |
| `unhelpfulVotes` | integer \| null | Unhelpful votes | Number of shoppers who found the review not helpful. |
| `totalFeedbackCount` | integer \| null | Total feedback count | Total helpfulness votes on the review. |
| `totalCommentCount` | integer \| null | Total comment count | Number of comments on the review. |
| `photos` | array \| null | Photos | Photos attached to the review. |
| `videos` | array \| null | Videos | Videos attached to the review. |
| `badges` | array \| object \| null | Badges | Reviewer badges such as verified buyer or staff. |
| `secondaryRatings` | object \| array \| null | Secondary ratings | Extra ratings such as value or quality. |
| `contextData` | object \| array \| null | Context data | Reviewer context answers such as age or usage. |
| `pros` | string \| array \| null | Pros | Pros listed by the reviewer. |
| `cons` | string \| array \| null | Cons | Cons listed by the reviewer. |
| `clientResponses` | array \| null | Client responses | Responses from Costco or the brand to the review. |
| `productName` | string \| null | Product name | Name of the reviewed product. |
| `productBrand` | string \| null | Product brand | Brand of the reviewed product. |
| `productImageUrl` | string \| null | Product image URL | Image URL of the reviewed product. |
| `productPageUrl` | string \| null | Product page URL | Costco page of the reviewed product. |
| `averageRating` | number \| null | Average rating | Average star rating of the reviewed product. |
| `totalReviewCount` | integer \| null | Total review count | Total number of reviews of the reviewed product. |
| `recommendedCount` | integer \| null | Recommended count | Number of reviewers who recommend the product. |
| `notRecommendedCount` | integer \| null | Not recommended count | Number of reviewers who do not recommend the product. |
| `ratingDistribution` | object \| array \| null | Rating distribution | Number of reviews per star rating. |
| `warehouseNumber` | string \| null | Warehouse number | Costco warehouse number. |
| `name` | string \| null | Name | Warehouse name, or the category name on category tree rows. |
| `address` | string \| object \| null | Address | Street address of the warehouse. |
| `city` | string \| null | City | Warehouse city. |
| `state` | string \| null | State | Warehouse state, province or region. |
| `country` | string \| null | Country | Country code of the warehouse. |
| `phone` | string \| null | Phone | Warehouse phone number. |
| `lat` | number \| null | Latitude | Warehouse latitude. |
| `lon` | number \| null | Longitude | Warehouse longitude. |
| `geo` | object \| null | Geo | Warehouse coordinates as an object with lat and lng. |
| `hours` | object \| array \| string \| null | Hours | Opening hours of the warehouse. |
| `services` | array \| null | Services | Services available at the warehouse (gas station, pharmacy, tire center and so on). |
| `gasPrices` | object \| array \| null | Gas prices | Fuel prices at the warehouse gas station (US warehouses with a gas station only). |
| `distance` | number \| null | Distance | Distance from the searched location. |
| `distanceUnit` | string \| null | Distance unit | Unit of the distance (miles or km). |
| `openNow` | boolean \| null | Open now | True when the warehouse was open at collection time. |
| `timeZone` | string \| null | Time zone | Time zone of the warehouse. |
| `openingDate` | string \| null | Opening date | Date the warehouse opened or will open. |
| `slug` | string \| null | Slug | Category slug, or the product slug on product rows. |
| `count` | integer \| null | Count | Number of products in the category when known. |
| `parentId` | string \| null | Parent ID | Slug or ID of the parent category. |
| `path` | string \| array \| null | Path | Category path from the root. |
| `depth` | integer \| null | Depth | Depth of the category in the tree (0 = top level). |
| `verified` | boolean \| null | Verified | On categoryTree rows: true when the category came from the live site in this run. On categoryBrowse product rows: true when the requested category slug is a known working filter value. |
| `filterable` | boolean \| null | Filterable | True when the category slug is known to work as a categoryBrowse filter value. |
| `phones` | array \| null | Phones | Phone contacts in the shared fleet contact format (value, type, e164). |
| `emails` | array \| null | Emails | Email contacts in the shared fleet contact format; Costco rows have none. |
| `person` | object \| null | Person | Person contact in the shared fleet contact format; Costco rows have none. |
| `org` | object \| null | Organization | Organization in the shared fleet contact format (name, id). |
| `web` | object \| null | Web | Website and social links in the shared fleet contact format. |
| `leadReveal` | string \| null | Lead reveal | How contact data was revealed, in the shared fleet contact format. |
| `leadAbsences` | object \| null | Lead absences | Contact fields the source does not publish, in the shared fleet contact format. |

## Sample preview

All 2 rows of the free sample, one column per line; personal contact columns removed and emails masked. [Full sample CSV](https://shop.opendata.best/samples/costco-price-list.csv)

| Column | Row 1 | Row 2 |
|---|---|---|
| `itemId` | 4000223214 | 4000198765 |
| `sku` | AFR-58 | PRB-20 |
| `title` | Air Fryer 5.8qt | Protein Bar 20ct |
| `price` | 79.99 | 24.99 |
| `currency` | USD | CAD |
| `rating` | 4.7 | 4.5 |
| `reviewCount` | 1842 | 612 |
| `brand` | Cosori | Kirkland Signature |
| `availability` | InStock | InStock |
| `browseCountry` | US | CA |
| `sourceSurface` | search | search |
| `url` | https://www.costco.com/air-fryer-5.8qt.product.4000223214.html | https://www.costco.ca/protein-bar-20ct.product.4000198765.html |

Member-only prices may be hidden; Same Day, Pharmacy, and Travel are out of scope.

## Use it from Claude and Gemini

Setup guides: [Claude](https://shop.opendata.best/pages/ai#ai-client-claude) · [Gemini](https://shop.opendata.best/pages/ai#ai-client-gemini). MCP price: $0.005 per delivered row.

**Claude (web and desktop)**

1. Open Customize > Connectors in Claude (web or desktop), choose + Add, then Add custom connector.
2. Name it OpenData and paste the server URL https://ai.opendata.best/mcp.
3. Sign in with OAuth, or set Authentication to No sign in and add the header Authorization with the value Bearer odk_YOUR_KEY.
4. In a chat, turn the connector on from the + menu under Connectors.

**Claude Code**

```bash
claude mcp add --transport http opendata https://ai.opendata.best/mcp
# then run /mcp in Claude Code and choose Authenticate

# or with an API key
claude mcp add --transport http opendata https://ai.opendata.best/mcp --header "Authorization: Bearer odk_YOUR_KEY"
```

**Gemini CLI**

```bash
gemini mcp add --transport http opendata https://ai.opendata.best/mcp
# then run /mcp auth opendata in Gemini CLI and approve access

# or with an API key
gemini mcp add --transport http --header "Authorization: Bearer odk_YOUR_KEY" opendata https://ai.opendata.best/mcp
```

`~/.gemini/settings.json`:

```json
{
  "mcpServers": {
    "opendata": {
      "httpUrl": "https://ai.opendata.best/mcp",
      "headers": {
        "Authorization": "Bearer odk_YOUR_KEY"
      }
    }
  }
}
```

**Prompt to collect data**

```text
Use the OpenData MCP server to collect Costco Retail Prices & Item Numbers data. Request: Search words: kirkland olive oil, Costco country site: Canada, Order of results: Lowest price first. Return up to 20 rows (one row per entity) as a table with these columns: itemId, sku, title, price, currency, rating, reviewCount, brand, availability, browseCountry. Tell me how many rows were delivered and what they cost before showing them.
```

**Prompt to analyse the CSV**

```text
I attached a CSV export of Costco Retail Prices & Item Numbers (12 columns, one row per entity). Sort by the number of reviews to compare widely reviewed products. Match item numbers and product names to compare prices across country sites. Filter by availability to compare products listed as available. Use only the values in the file and point out empty columns instead of guessing. Note: Member-only prices may be hidden; Same Day, Pharmacy, and Travel are out of scope.
```

## n8n, Clay and Make

All three run `lentic_clockss/costco-scraper` with your Apify token; cap spending with `maxTotalChargeUsd`.

**Apify API**

```bash
curl -X POST "https://api.apify.com/v2/acts/lentic_clockss~costco-scraper/run-sync-get-dataset-items?maxTotalChargeUsd=1" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"keyword": "paper towels", "browseCountry": "US", "maxResults": 3}'
```

**n8n**: Apify node ([integration docs](https://docs.apify.com/platform/integrations/n8n)) → *Run an Actor and get dataset* → Actor `lentic_clockss/costco-scraper` → paste the example input. Or the [n8n-nodes-opendata-actors](https://github.com/kaneliu120/n8n-nodes-opendata-actors) community node with *Max Total Charge (USD)* (`maxTotalChargeUsd`, default $1).

**Clay**: *Run Apify Actor* ([Clay × Apify](https://www.clay.com/integrations/data-provider/apify)); replace the `{{…}}` placeholder with a column reference.

```json
{
  "actorId": "lentic_clockss/costco-scraper",
  "input": {
    "keyword": "{{Keyword}}",
    "browseCountry": "US",
    "maxResults": 3
  }
}
```

**Make**: Apify *Run an Actor* ([integration docs](https://docs.apify.com/platform/integrations/make)) with *Run synchronously* → *Get Dataset Items* (`defaultDatasetId`) → Google Sheets / CRM.

## Pricing, billing and limits

- One delivered row = one billable unit on every channel. A confirmed empty result, an input error, a source failure or a timeout creates no billable rows.
- OpenData Shop: first 1,000 rows $5.00 per 1,000, additional rows $3.00 per 1,000, $1.00 minimum. Missing rows are credited to your account balance automatically ([refund policy](https://shop.opendata.best/pages/refund)).
- Apify: $0.003 per delivered row (Free plan) plus a $0.005 start event per GB of memory.
- MCP gateway: $0.005 per delivered row (prepaid OpenData balance).
- x402: $0.003 per delivered row in USDC on Base.

### How much does it cost to scrape Costco?

The Actor uses pay-per-event pricing. At the default 256 MB memory, the start fee is $0.005: one start event per GB, with a minimum of one event. Platform usage is included in these prices.

| Apify plan | Start fee at 256 MB | Price per row | Price per 1,000 rows |
| --- | --- | --- | --- |
| Free | $0.005 | $0.003 | $3.00 |
| Starter | $0.005 | $0.003 | $3.00 |
| Scale | $0.005 | $0.0026 | $2.60 |
| Business | $0.005 | $0.0022 | $2.20 |
| Platinum | $0.005 | $0.002 | $2.00 |
| Diamond | $0.005 | $0.0016 | $1.60 |

- `maxResults` applies to the single input in a run, defaults to 70, and accepts up to 500. Searches, category listings, specialty listings, and reviews can continue in parts of up to 70 rows.
- Category trees and warehouse lists return at most 70 rows. Availability and page limits may reduce the result count.
- Free Apify plan users are limited to 200 rows per run and 10 runs of this Actor.
- **Maximum cost per run** (`maxTotalChargeUsd` in the API) limits the whole run. A budget too small for one row can leave an empty dataset after the start fee.
- The Apify Free plan includes **$5.00** in monthly usage credit (about **1,666 rows** at `$0.003` per row).

Example: one search delivering 5 rows on the Free plan at 256 MB costs `5 × $0.003 + $0.005 = $0.020`. Requesting 5 rows does not guarantee 5 matches; row charges follow delivery.

### Limitations

- United States is the default country site; ZIP or postal codes apply only on the United States and Canada sites.
- Member-only prices behind login may not appear, and orders allow up to 100,000 rows.
- Category browsing, Hot Buys, warehouse directories, Same Day, Pharmacy, Travel, Photo Center, Business Delivery and Costco China are excluded.

- Market selection does not guarantee identical mode, topic, department, or sort coverage across countries (`FR`, `ES`, `SE` cover `warehouseLocations` only).
- Prices and availability reflect guest public data, not member-only deltas, checkout quotes, or guaranteed store stock.
- Reviews and detail enrichment are best-effort; enriched listing fields appear under `pdp`.
- Category trees reflect exposed navigation/facets, not a full-catalog export.
- One target is processed per run; plain aborts stop immediately without delivering rows.

## FAQ

**What information is in the Costco price list file?**

Each row describes a Costco product, with its name, brand and product link. You can compare public prices, currencies, availability and customer ratings and review counts. Both the item number from the link and the product code on the page are kept because they often differ. Results come from your search on the chosen country site.

**How do I look up Costco items by keyword?**

Enter a search keyword, for example kirkland paper towels, and pick the Costco country site: United States, Canada, Mexico, United Kingdom, Australia, Japan, South Korea or Taiwan. You can choose the Order of results: Best match, Lowest price first, Highest price first or Best rated. On the United States and Canada sites you can add a ZIP or postal code for local prices and stock.

**Which Costco sites and prices does the file cover?**

The 8 Costco online stores: US (costco.com), Canada, Mexico, UK, Australia, Japan, Korea and Taiwan; Mexico and the UK run their own regional catalogs. Prices are the public online prices, so member-only prices behind a login may not appear. Same Day delivery, Pharmacy, Travel, Photo Center, Business Delivery and Costco China are out of scope. Up to 100,000 rows per order.

**How can I compare Costco prices between the US and Canada?**

Order the same keyword, for example paper towels, once on the United States site and once on the Canada site. Match product names and item numbers to compare prices, keeping each currency in mind. Sort by the number of reviews to focus on products with more customer feedback.

**How soon do I get my Costco price list after paying?**

The Costco pages are read after you order, so prices and availability are those of that day on the site you chose. Most orders arrive within 24–48 hours of payment, and delivery happens within 72 hours at the latest; you download the CSV from your order page. If your keyword returns fewer Costco products than you paid for, the missing rows are credited to your account balance automatically.

**Is it legal to scrape Costco?**

Public availability does not remove your legal obligations. Check applicable terms and data-protection law; processing reviewer names or personal data requires a lawful basis.

**Why did my run end as ABORTED?**

Timeout runs end SUCCEEDED with partial rows. ABORTED means the run was manually aborted; use Abort gracefully to retain collected rows and a continuation cursor.

**How many results can I get?**

Set maxResults up to 500 per input (Free plan: 200 rows per run; warehouse and category-tree modes: up to 70). Source availability, page caps, and cost limits can reduce delivery.

**Why are some fields empty?**

Not every page or market exposes prices, ratings, images, phones, or stock counts. Empty fields are never replaced with invented values.

**Why do itemId and sku differ?**

itemId identifies the product link code; sku is a detail/variant identifier when supplied. Keep both when present.

**Can I send several keywords or links together?**

No. Each run processes one target; start separate runs for separate keywords, links, categories, or markets.

**Are Same Day, Pharmacy, and China covered?**

No. Same Day, Business Delivery, Pharmacy, Travel, Photo, and China are outside scope. France, Spain, and Sweden expose warehouse locations only without an online product catalog.

## Related e-commerce sources

- [1688 Global Wholesale Products | Sellers, Prices & Sales](alibaba-1688-com.md)
- [Allegro Listings | Offers, Prices & Sellers](allegro-pl.md)
- [Amazon Search Results | ASIN, Price & Rank](amazon-com.md)
- [ASOS Fashion Products | Prices, Markdowns & Colourways](asos-com.md)
- [Cdiscount Products | French Prices, Offers & GTINs](cdiscount-com.md)
- [Coupang Products | South Korea Rocket Prices & Badges](coupang-com.md)
- [DHgate Wholesale | Prices, MOQ & Units Sold](dhgate-com.md)
- [eBay listings | price and condition](ebay-com.md)
- [Etsy Listings | Handmade Prices, Shops & Reviews](etsy-com.md)
- [Instacart Grocery | US CA Store Prices & Stock](instacart-com.md)
- [Lazada Search Results | Prices, Discounts & Sellers](lazada-com.md)
- [Mercado Libre Listings | LatAm Multi-Site Prices & Links](mercadolibre-com.md)
- [Mercari Japan Listings | Secondhand & New Item Prices](mercari-com.md)
- [OLX Brazil Classified Ads | Prices, Cities & Categories](olx-com-br.md)
- [Rakuten Ichiba Listings | Japan Shop Prices & Reviews](rakuten-com.md)
- [SHEIN Products | Sale Prices, USD Prices & Reviews](shein-com.md)
- [Shopee Products | Prices, Sold Counts & Star Ratings](shopee-com.md)
- [Target Products | Prices, Ratings & Reviews](target-com.md)
- [Temu products | price and sold](temu-com.md)
- [TikTok Shop Products | Global Prices, Sales & Shops](tiktok-shop-com.md)
- [Walmart Product Cards | Price, Brand & Seller](walmart-com.md)
- [Watsons Products | PH HK TW TH Prices & Brands](watsons-com.md)

_Generated 2026-11-30 from the live shop catalog, the Actor schemas and README, and the channel configs. Every link returned HTTP 200 when generated._
