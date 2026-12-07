# Instacart Grocery | US CA Store Prices & Stock

**Instacart 杂货表｜美加超市零售价与库存**

E-commerce / 电商 · Source: instacart.com · Full web page: [https://kaneliu120.github.io/datasets/instacart-com/](https://kaneliu120.github.io/datasets/instacart-com/)

A spreadsheet of grocery items shown on Instacart for a US ZIP code or Canadian postal code, with prices, brands and stock for one store or nearby stores.

| | |
|---|---|
| Coverage | Instacart grocery products, retailers, storefront collections, guest prices and delivery estimates in the US and Canada, one row per entity. |
| Collection modes | Auto (infer from the fields you fill) (`auto`), Stores near a location (`nearMe`), Discover retailers (`discoverRetailers`), Retailer storefront (`storefront`), Collection products (`collection`), Discover collections (`discoverCollections`), One product (`product`), Enrich product list (`enrich`), Search (`search`), Hub (deals, alcohol, pharmacy...) (`hub`), SEO category (`category`), Delivery ETA (`eta`), Start URLs (`startUrls`) |
| Markets (2) | United States (instacart.com), Canada (instacart.ca) |
| Row contract | 1 row = 1 entity. Each row is one grocery product shown on Instacart for your area. |
| Output fields | 77 documented; free sample has 51 columns, collected 2026-11-26 |
| Order size | 1–100,000 rows per shop order (default 200) |

## Where to get it

| Channel | Link |
|---|---|
| OpenData Shop | [Order as CSV or Excel (English product page)](https://shop.opendata.best/products/instacart-grocery-list) |
| OpenData Shop | [中文商品页](https://shop.opendata.best/products/instacart-grocery-list?lang=zh) |
| Free sample | [Online sample preview](https://shop.opendata.best/samples/instacart-grocery-list) |
| Free sample | [Download the sample CSV (no login)](https://shop.opendata.best/samples/instacart-grocery-list.csv) |
| Claude | [Connect Claude to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-claude) |
| Gemini | [Connect Gemini CLI to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-gemini) |
| MCP gateway | [OpenAPI description of this source's MCP tool](https://ai.opendata.best/s/instacart-com/openapi.json) |
| Apify Store | [Apify Actor instacart-scraper](https://apify.com/lentic_clockss/instacart-scraper) |
| x402 (USDC on Base) | [OpenAPI description, pay per row without an account](https://x402.opendata.best/s/instacart-com/openapi.json) |
| RapidAPI | [RapidAPI listing (Food Delivery Data team)](https://rapidapi.com/opendata-best-food-delivery-data/api/instacart-grocery-products-and-retailers) |
| API.market | [API.market listing](https://api.market/store/opendata-best/instacart-grocery) |
| APIHub.io gateway | [OpenAPI 3.0 description of the APIHub.io gateway](https://ah-instacart-com.opendata.best/s/instacart-com/openapi.json) |
| n8n | [n8n-nodes-opendata-actors (OpenData Catalog node, source instacart-com)](https://www.npmjs.com/package/n8n-nodes-opendata-actors) |
| Wiki | [Encyclopedia article for this Actor / Worker](https://kaneliu120.github.io/wiki/actors/instacart-com/) |
| Wiki | [Directory of all public Apify Actors and Workers](https://kaneliu120.github.io/wiki/apify-actors/) |
| Hugging Face | [Sample CSV on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/samples/instacart-grocery-list.csv) |
| Hugging Face | [Product documentation on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/products/instacart-com.md) |
| Web page | [https://kaneliu120.github.io/datasets/instacart-com/](https://kaneliu120.github.io/datasets/instacart-com/) |

MCP endpoint for this source: `https://ai.opendata.best/s/instacart-com/mcp` · all sources: `https://ai.opendata.best/mcp` (MCP clients only).

API.market native MCP endpoint: `https://api.market/api/mcp/opendata-best/instacart-grocery` (API.market key required).

x402 pay-per-call endpoint: `https://x402.opendata.best/s/instacart-com/v1/search` (402 quote, USDC on Base).

## Overview

You get a file with one row per grocery product, read from public Instacart product listings for your chosen postal area.

You can compare product names and brands, with photos, product reference numbers and links. You get prices as displayed and stock status, with unit prices and customer ratings if available. You can identify the store and postal area for each item; delivery-zone reference numbers are included when the site shows it and can be empty.

Coverage is supported areas of the United States and Canada.

### What the file contains

- **Products and brands.** You can compare product names and brands, with photos, product reference numbers and links.
- **Prices and stock.** You get prices as displayed and stock status, with unit prices and customer ratings if available.
- **Stores and areas.** You can identify the store and postal area for each item; delivery-zone reference numbers are included when the site shows it and can be empty.

### What does Instacart Scraper do?

Instacart Scraper collects public shopping data from `instacart.com` and `instacart.ca`. Use it for assortment research, price monitoring, or retailer discovery. It is independent of Instacart, not an official Instacart product or API.

- **Retailers:** `nearMe`, `discoverRetailers`, and `hub` return shop rows.
- **Products:** `storefront`, `collection`, `category`, `product`, and `enrich` return product rows.
- **Navigation:** `discoverCollections` returns collection rows; `startUrls` follows supported page links.
- **Search:** `search` returns products, or suggestion rows when no products are found.
- **Delivery:** `eta` requests delivery estimates; `includeEta` adds estimates to nearby-retailer searches. It is off by default. Separate ETA rows count and cost the same as other rows.
- **Enrichment:** `enrichDetails` is on by default. On list results it adds ratings to product rows that do not already carry one, up to `enrichLimit`. In `product` and `enrich` modes it also adds nutrition facts, reviews, the retailer's loyalty program name and, in the United States, the shop's price from Instacart's multi-store price list.

### What data can you extract from Instacart?

`itemType` identifies the row. Examples below illustrate the format, not current prices or guaranteed coverage. Shared fields include `country`, `source`, `scrapedAt`, and `capturedAt` (capture time, when supplied).

#### Product rows (`product`)

| Field | Description | Example |
| --- | --- | --- |
| `id` | Instacart item identifier (`items_{location}-{product}`) | `items_1234-123456` |
| `productId` | Product identifier | `123456` |
| `legacyId` | Older product identifier, when supplied | `987654` |
| `name` | Product name | `Bananas` |
| `size` | Package size | `1 lb` |
| `brandName` | Brand when supplied | `Example Brand` |
| `productCategoryName` | Product category, when supplied | `Bananas` |
| `priceString` | Displayed guest price | `$1.29` |
| `price` | Guest price as a number | `1.29` |
| `priceCents` | Guest price in cents | `129` |
| `priceSource` | Where `price` was read: `price_value_string`, `cents_string`, `price_string`, or `multishop_amount` | `price_value_string` |
| `regularPrice` | Price before a sale, when shown | `1.59` |
| `regularPriceCents` | Price before a sale, in cents | `159` |
| `fullPriceString` | Displayed price before a sale | `$1.59` |
| `unitPrice` | Price per unit, as a number | `0.32` |
| `unitPriceUnit` | Unit of `unitPrice` | `lb` |
| `pricingUnit` | How the item is priced | `each` |
| `isOnSale` | Sale price, sale badge, or promotion shown | `true` |
| `discountPercent` | Discount from the sale label | `19` |
| `promotions` | Sale badges and offers: `type`, `label`, `promotionId`, `saveAmount`, `disclaimer` where supplied | `[{"type":"sale","label":"19% off"}]` |
| `available` | Availability when supplied | `true` |
| `stockLevel` | Stock indicator when supplied | `highlyInStock` |
| `soldBy` | Quantity type | `each` |
| `maxPerOrder` | Order quantity limit, when supplied | `12` |
| `dietary` | Dietary and attribute labels | `["Organic"]` |
| `isStoreBrand` | Retailer's own brand | `false` |
| `nutritionalAttributes` | Nutrition highlights from the product card | `[{"nutrient":"calories","label":"Calories","value":"90"}]` |
| `nutrition` | Nutrition facts (`product` and `enrich` modes) | `{"calories":"90","protein":"1g"}` |
| `rating` | Rating on a five-point scale | `4.5` |
| `ratingsCount` | Number of ratings | `12` |
| `reviewsTotal` | Number of reviews (`product` and `enrich` modes) | `37` |
| `reviews` | Up to 5 reviews: `id`, `rating`, `title`, `content`, `ratingLabel` | `[{"rating":5,"title":"Fresh"}]` |
| `loyaltyProgram` | Retailer loyalty program name; member prices are not collected | `Costco Membership` |
| `retailerName` | Retailer name | `Costco` |
| `retailerSlug` | Retailer identifier used in links | `costco` |
| `retailerLocationId` | Retailer location identifier | `1234` |
| `postalCode` | Shopping location, not merchant address | `10001` |
| `url` | Product link | `https://www.instacart.com/products/123456-bananas` |

Fields Instacart does not supply stay empty (`null`, `false`, or `[]`); they are not filled with guesses.

#### Shop rows (`shop`)

| Field | Description | Example |
| --- | --- | --- |
| `shopId` | Shop identifier | `123` |
| `retailerId` | Retailer identifier | `456` |
| `name` | Retailer name | `Costco` |
| `retailerSlug` | Retailer link identifier | `costco` |
| `serviceType` | Available service | `delivery` |
| `categories` | Categories supplied for the shop | `["grocery"]` |

#### Collection rows (`collection`)

| Field | Description | Example |
| --- | --- | --- |
| `collectionSlug` | Collection identifier | `produce` |
| `name` | Collection name, when available | `Produce` |
| `retailerSlug` | Retailer owning the collection | `costco` |
| `url` | Collection link | `https://www.instacart.com/store/costco/collections/produce` |

#### Delivery rows (`eta`)

| Field | Description | Example |
| --- | --- | --- |
| `shopId` | Shop identifier, when supplied | `123` |
| `retailerLocationId` | Location associated with the estimate | `1234` |
| `etaMinutes` | Estimated delivery time in minutes | `45` |
| `etaDisplay` | Displayed delivery estimate | `45 min` |

#### Suggestion rows (`suggestion`)

| Field | Description | Example |
| --- | --- | --- |
| `searchTerm` | Suggested search phrase | `organic milk` |
| `query` | Original search phrase | `milk` |
| `isNatural` | Source's natural-suggestion flag | `true` |

Rows also contain merchant fields: `phones`, `emails`, `address`, `geo`, `person`, `org`, and `web`. These are not guaranteed contact leads. `leadSource`, `leadReveal`, and `leadAbsences` describe their origin and whether missing values are unverified or absent on the page. Delivery coordinates are not merchant coordinates, and marketplace links are not merchant websites. Instacart's platform support number is excluded from merchant phones.

### How to scrape Instacart

1. Open Instacart Scraper in Apify Console.
2. Fill a target, such as `query`, and a shopping location.
3. Set `maxResults` to `3` for a small first run.
4. Click **Start** and wait for completion.
5. Download the dataset or read it through the API.

Empty input runs a 3-row example near New York City (`10001`). The Console prefill runs a 3-row `search` for `milk` at ZIP `10001`. With `mode: "auto"`, the Actor picks the mode from filled targets. Explicit location-only modes keep your requested row limit.

Modes:
- `nearMe` / `discoverRetailers`: set `postalCode` or `city` (`nyc`, `sf`, `seattle`, `toronto`, `vancouver`, `montreal`) for nearby shops.
- `storefront`: set `retailerSlug` for storefront products.
- `collection` / `discoverCollections`: set `retailerSlug` and `collectionSlug` (or discover collections). `maxPages` caps collection pages.
- `product` / `enrich`: set `productId` or `productUrl` (or `productIds` for batch) with `retailerSlug` unless the link names it. Positive `enrichLimit` caps `enrich` rows; `0` uses `maxResults`.
- `search`: set `query`; add `retailerSlug` for a single store, or omit it for cross-retailer search.
- `hub` / `category`: set `hubSlug` (such as `alcohol`) or numeric `categoryId` (`categorySlug` optional).
- `eta`: location-based delivery estimates (shared row budget).
- `startUrls`: storefront, collection, product, hub, category, or search links on either domain.

### What you can do with it

- Compare prices for the same product and brand across stores.
- Filter by availability to review products listed as in stock.
- Count products by store to compare the range returned for your search.

### Why use this Instacart scraper?

- **Row-based costs:** pay only for delivered rows plus the start fee.
- **Keep delivered results:** a run that reaches its timeout delivers the rows collected so far and gives you a `nextCursor` to continue.
- **Explainable input:** corrections appear in `INPUT_REPORT`.
- **Honest blanks:** missing prices, ratings, and contacts are not invented.
- **Batch inputs:** supply `startUrls` or `productIds`, with zero proxy setup.

## 中文说明

每条是一件 Instacart 为你所在区域展示的杂货商品。填写“要搜索的杂货商品”和“邮编”，可选填“商店”；使用加拿大邮编时，在“国家”选择“加拿大”。

你会得到一份文件，每条是一件杂货商品，来自 Instacart 对你所选邮编区域展示的公开商品列表。

你可以比较商品名称和品牌，并查看照片、商品识别编号和链接。文件提供页面显示的价格和库存状态，有提供时还包含单价和顾客评分。你可以辨认各商品对应的商店和邮编区域；配送区域识别编号仅在网站显示时包含，可能为空。

覆盖美国和加拿大受支持的区域。

- **商品与品牌**：你可以比较商品名称和品牌，并查看照片、商品识别编号和链接。
- **价格与库存**：你会得到页面显示的价格和库存状态，有提供时还包含单价和顾客评分。
- **商店与区域**：你可以辨认各商品的商店和邮编区域；配送区域识别编号仅在网站显示时包含，可能为空。

**用法**

- 比较不同商店中同一商品和品牌的价格。
- 按有货状态筛选，查看列为有货的商品。
- 按商店统计商品数量，比较搜索返回的商品范围。

**限制**

- 覆盖美国和加拿大受支持的区域；城市名称不能代替邮编。
- 填写搜索词及美国邮编或不含空格的加拿大邮编；价格和库存取决于该区域。
- “商店”填写其 Instacart 网址中的小写名称；可填一家商店，或留空搜索附近商店。
- 不包含代购员和司机电话、调度详情，也不代你购买；每笔订单最多可要 100,000 条。

## Input parameters

All 28 parameters of the Apify Actor `lentic_clockss/instacart-scraper` (from its input schema).

| Parameter | Title | Type | Default / allowed | What it does |
|---|---|---|---|---|
| `mode` | Mode | string | default `"auto"`; one of `auto`, `nearMe`, `discoverRetailers`, `storefront`, `collection`, `discoverCollections`, `product`, `enrich`, `search`, `hub`, `category`, `eta`, `startUrls` | Leave on Auto: the mode follows the fields you fill (start URLs, a product, a category, a hub, a collection, a search query, a retailer or a location). Pick a mode only to force it. |
| `startUrls` | Start URLs | array | — | Instacart storefront, collection, hub, category, product, or search page links on instacart.com or instacart.ca. Each link is a separate input. |
| `query` | Search query | string | — | Search phrase for search mode. Add retailerSlug to search within one retailer. |
| `retailerSlug` | Retailer slug | string | — | Retailer identifier from a store link, such as costco or sprouts. Required for product and enrich modes unless the product link identifies the retailer. |
| `collectionSlug` | Collection slug | string | — | Collection identifier from a collection link, such as produce. Use with retailerSlug in collection mode. |
| `hubSlug` | Hub slug | string | — | Hub identifier, such as alcohol, convenience, pharmacy, pet, baby, or deals_tab. Required for hub mode. |
| `categoryId` | SEO category ID | string | — | Numeric category identifier from a link such as /categories/1234-snacks. Required for category mode. |
| `categorySlug` | SEO category slug | string | — | Optional category name after the numeric identifier in a category link. |
| `productUrl` | Product URL | string | — | Instacart product page link. Also set retailerSlug unless the link identifies its retailer. |
| `productId` | Product ID | string | — | Instacart product identifier for product or enrich mode. Also supply retailerSlug. |
| `productIds` | Product IDs (batch enrich) | array | — | Product identifiers for enrich mode. Supply retailerSlug; each identifier counts as a separate input. |
| `postalCode` | Postal / ZIP | string | — | Delivery ZIP or Canadian postal code used to select nearby stores. If omitted, the selected city or market supplies the location. |
| `city` | City preset | string | — | City preset (sf, nyc, la, chicago, seattle, austin, miami, denver, toronto, vancouver, montreal, calgary, ottawa) or US/Canadian city name such as Cleveland, OH. If the city cannot be found, provide postalCode. |
| `country` | Country | string | default `"us"`; one of `us`, `ca` | Shopping market: us for the United States or ca for Canada. |
| `maxResults` | Max rows per input | integer | default `70`; 1–500 | Most Dataset rows for each start URL or batch product ID; scalar modes such as one search, collection, storefront, or location count as one input. Default 70; larger values are collected in parts of 70. All row types count together for that input. The run stops at your maximum total charge. Free Apify plan: 200 rows per run. |
| `enrichDetails` | Enrich product details | boolean | default `true` | Add available ratings to existing product rows in listing modes, up to enrichLimit. Enabled by default; enrichment may increase run time. |
| `enrichLimit` | Enrich limit | integer | default `10`; 0–50 | Maximum product rows to enrich with ratings, from 0 to 50; 0 skips rating enrichment in listing modes. In enrich mode, a positive value caps the product list, while 0 uses maxResults. |
| `includeEta` | Include ETA | boolean | default `false` | Include available delivery estimates in nearby-retailer searches. Separate ETA rows share the row limit and are billed like other rows. |
| `maxPages` | Max collection pages | integer | default `10`; 1–50 | Maximum collection pages to read, from 1 to 50. The row limit can stop collection earlier. |
| `shopId` | Shop ID | string | — | Optional known shop identifier. Resolved from the selected retailer when needed and not provided. |
| `zoneId` | Zone ID | string | — | Optional delivery zone identifier for the selected location. |
| `latitude` | Latitude | number | — | Optional latitude for the shopping location. Use with longitude. |
| `longitude` | Longitude | number | — | Optional longitude for the shopping location. Use with latitude. |
| `language` | Language | string | — | Optional language value. Leave empty for normal use; translated output is not guaranteed. |
| `locale` | Locale (alias of country) | string | default `"us"`; one of `us`, `ca` | Alternative country selector: us or ca. Keep it consistent with country. |
| `proxyCountry` | Connection country | string | — | Leave empty to use the selected market. If supplied, use US or CA to match country. |
| `workerBaseUrl` | Developer testing only | string | — | Leave empty. Used only by the developer for testing. |
| `cursor` | Continue from cursor | string | — | Continue a run that stopped at its time limit or was aborted gracefully: paste RUN_SUMMARY.nextCursor from that run and keep the rest of the input the same. A cursor works once and is valid for 6 hours. Usually leave empty. |

### Example input

**Example input**

```json
{
  "query": "milk",
  "city": "nyc",
  "maxResults": 3,
  "enrichDetails": false,
  "enrichLimit": 0,
  "maxPages": 1
}
```

## Output fields

| Field | Type | Title | Description |
|---|---|---|---|
| `itemType` | string \| null |  | Row discriminator. One of: shop, product, suggestion, collection, eta. Hub mode returns shop rows; category mode returns product rows. |
| `shopId` | string \| null |  |  |
| `retailerId` | string \| null |  |  |
| `retailerLocationId` | string \| null |  |  |
| `retailerSlug` | string \| null |  |  |
| `productId` | string \| null |  |  |
| `retailerProductId` | string \| null |  | Combined retailer and product identifier returned by searches across retailers. |
| `name` | string \| null |  |  |
| `title` | string \| null |  |  |
| `size` | string \| null |  |  |
| `brandName` | string \| null |  |  |
| `brandId` | string \| null |  |  |
| `priceString` | string \| null |  |  |
| `priceAriaLabel` | string \| null |  |  |
| `available` | boolean \| null |  |  |
| `rating` | number \| null |  | Average product rating on a 0-5 scale. Omitted when no ratings are available. |
| `ratingsCount` | integer \| null |  | Number of ratings behind `rating`. Absent when the product has no ratings. |
| `imageUrl` | string \| null |  |  |
| `url` | string \| null |  |  |
| `country` | string \| null |  |  |
| `postalCode` | string \| null |  |  |
| `zoneId` | string \| null |  |  |
| `serviceType` | string \| null |  |  |
| `fulfillmentProviderId` | string \| null |  |  |
| `logo` | string \| null |  |  |
| `categories` | array |  |  |
| `homeCategories` | array |  |  |
| `searchTerm` | string \| null |  |  |
| `isNatural` | boolean \| null |  |  |
| `collectionSlug` | string \| null |  |  |
| `hubSlug` | string \| null |  |  |
| `categoryId` | string \| null |  |  |
| `categorySlug` | string \| null |  |  |
| `etaMinutes` | integer \| number \| null |  |  |
| `etaDisplay` | string \| null |  |  |
| `query` | string \| null |  |  |
| `acquisition` | string \| null |  | Source tag describing where the row was collected. |
| `source` | string \| null |  |  |
| `scrapedAt` | string \| null |  |  |
| `phones` | array |  |  |
| `emails` | array |  |  |
| `address` | object \| null |  |  |
| `geo` | object \| null |  |  |
| `person` | object \| null |  |  |
| `org` | object \| null |  |  |
| `web` | object \| null |  |  |
| `leadSource` | string \| null |  |  |
| `leadReveal` | string \| null |  |  |
| `leadAbsences` | object \| null |  |  |
| `id` | string \| null |  |  |
| `retailerName` | string \| null |  |  |
| `capturedAt` | string \| null |  |  |
| `legacyId` | string \| null |  |  |
| `productCategoryName` | string \| null |  |  |
| `stockLevel` | string \| null |  |  |
| `soldBy` | string \| null |  |  |
| `maxPerOrder` | integer \| number \| null |  |  |
| `dietary` | array |  |  |
| `isStoreBrand` | boolean \| null |  |  |
| `price` | number \| null |  | Numeric product price. |
| `priceCents` | integer \| null |  | Numeric product price in integer cents. |
| `priceSource` | string \| null |  |  |
| `fullPriceString` | string \| null |  |  |
| `regularPrice` | number \| null |  | Numeric regular price before discount when on sale. |
| `regularPriceCents` | integer \| null |  |  |
| `unitPrice` | number \| null |  |  |
| `unitPriceUnit` | string \| null |  |  |
| `pricingUnit` | string \| null |  |  |
| `isOnSale` | boolean \| null |  |  |
| `discountPercent` | number \| null |  |  |
| `promotions` | array |  |  |
| `nutritionalAttributes` | array |  |  |
| `nutrition` | object \| null |  |  |
| `reviews` | array |  |  |
| `reviewsTotal` | integer \| null |  |  |
| `loyaltyProgram` | string \| null |  |  |
| `loyaltyPrice` | number \| null |  |  |

## Sample preview

All 3 rows of the free sample, one column per line; personal contact columns removed and emails masked. [Full sample CSV](https://shop.opendata.best/samples/instacart-grocery-list.csv)

| Column | Row 1 | Row 2 | Row 3 |
|---|---|---|---|
| `itemType` | product | product | product |
| `id` | items_284-16902650 | items_284-16556411 | items_284-16408615 |
| `productId` | 16902650 | 16556411 | 16408615 |
| `name` | Kirkland Signature Whole Milk, 1 gal | Kirkland Signature 2% Reduced Fat Milk, 1 gal | Lactaid Reduced Fat 2% Milk, 2.8 L |
| `size` | each | each | each |
| `brandName` | kirkland signature | kirkland signature | lactaid |
| `brandId` | 7632 | 7632 | 36925 |
| `priceString` | $3.43 | $2.93 | $6.54 |
| `priceAriaLabel` | $3.43 | $2.93 | $6.54 |
| `available` | true | true | true |
| `imageUrl` | https://d2lnr5mha7bycj.cloudfront.net/product-image/file/large_82659b6f-4662-47… | https://d2lnr5mha7bycj.cloudfront.net/product-image/file/large_1e8e2a72-90f9-4a… | https://d2lnr5mha7bycj.cloudfront.net/product-image/file/large_ade11ef1-b64d-48… |
| `url` | https://www.instacart.com/products/16902650-kirkland-signature-homogenized-milk… | https://www.instacart.com/products/16556411-dairypure-2-reduced-fat-milk-1-gal?… | https://www.instacart.com/products/16408615-lactaid-2-reduced-fat-milk-96-fl-oz… |
| `shopId` | 968 | 968 | 968 |
| `retailerLocationId` | 284 | 284 | 284 |
| `retailerSlug` | costco | costco | costco |
| `retailerId` |  |  |  |
| `retailerName` |  |  |  |
| `zoneId` |  |  |  |
| `postalCode` | 94107 | 94107 | 94107 |
| `country` | us | us | us |
| `acquisition` | graphql:Items | graphql:Items | graphql:Items |
| `legacyId` | 66756364 | 779169418250 | 8266479 |
| `productCategoryName` |  |  |  |
| `stockLevel` | inStock | inStock | highlyInStock |
| `soldBy` | each | each | each |
| `maxPerOrder` | 999 | 9999 | 999 |
| `dietary` | [] | ["2%"] | ["2%"] |
| `isStoreBrand` | true | true | false |
| `price` | 3.43 | 2.93 | 6.54 |
| `priceCents` | 343 | 293 | 654 |
| `priceSource` | price_value_string | price_value_string | price_value_string |
| `fullPriceString` |  |  |  |
| `regularPrice` |  |  |  |
| `regularPriceCents` |  |  |  |
| `unitPrice` |  |  | 0.07 |
| `unitPriceUnit` |  |  | fl oz |
| `pricingUnit` |  |  |  |
| `isOnSale` | false | false | false |
| `discountPercent` |  |  |  |
| `promotions` | [] | [] | [] |
| `nutritionalAttributes` | [] | [] | [] |
| `query` | milk | milk | milk |
| `address` | {"street":null,"unit":null,"locality":null,"region":null,"postalCode":null,"cou… | {"street":null,"unit":null,"locality":null,"region":null,"postalCode":null,"cou… | {"street":null,"unit":null,"locality":null,"region":null,"postalCode":null,"cou… |
| `geo` |  |  |  |
| `org` |  |  |  |
| `web` | {"website":null,"socials":[]} | {"website":null,"socials":[]} | {"website":null,"socials":[]} |
| `leadSource` | detail | detail | detail |
| `leadReveal` | gated | gated | gated |
| `leadAbsences` | {"phones":"not_verified (the business payload carries no merchant phone)","emai… | {"phones":"not_verified (the business payload carries no merchant phone)","emai… | {"phones":"not_verified (the business payload carries no merchant phone)","emai… |
| `rating` |  | 4.8 | 4.8 |
| `ratingsCount` |  | 401 | 18 |

Prices and stock apply to the store and postal area searched; delivery-zone reference numbers can be empty.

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
Use the OpenData MCP server to collect Instacart Grocery data. Request: Grocery item to search for: milk; ZIP or postal code: 94107; Store: costco. Return up to 20 rows (one row per entity) as a table with these columns: itemType, id, productId, name, size, brandName, brandId, priceString, priceAriaLabel, available. Tell me how many rows were delivered and what they cost before showing them.
```

**Prompt to analyse the CSV**

```text
I attached a CSV export of Instacart Grocery (51 columns, one row per entity). Compare prices for the same product and brand across stores. Filter by availability to review products listed as in stock. Count products by store to compare the range returned for your search. Use only the values in the file and point out empty columns instead of guessing. Note: Prices and stock apply to the store and postal area searched; delivery-zone reference numbers can be empty.
```

## n8n, Clay and Make

All three run `lentic_clockss/instacart-scraper` with your Apify token; cap spending with `maxTotalChargeUsd`.

**Apify API**

```bash
curl -X POST "https://api.apify.com/v2/acts/lentic_clockss~instacart-scraper/run-sync-get-dataset-items?maxTotalChargeUsd=1" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"query": "milk", "city": "nyc", "maxResults": 3, "enrichDetails": false, "enrichLimit": 0, "maxPages": 1}'
```

**n8n**: Apify node ([integration docs](https://docs.apify.com/platform/integrations/n8n)) → *Run an Actor and get dataset* → Actor `lentic_clockss/instacart-scraper` → paste the example input. Or the [n8n-nodes-opendata-actors](https://github.com/kaneliu120/n8n-nodes-opendata-actors) community node with *Max Total Charge (USD)* (`maxTotalChargeUsd`, default $1).

**Clay**: *Run Apify Actor* ([Clay × Apify](https://www.clay.com/integrations/data-provider/apify)); replace the `{{…}}` placeholder with a column reference.

```json
{
  "actorId": "lentic_clockss/instacart-scraper",
  "input": {
    "query": "milk",
    "city": "nyc",
    "maxResults": 3,
    "enrichDetails": false,
    "enrichLimit": 0,
    "maxPages": 1,
    "startUrls": [
      "{{Start URLs}}"
    ]
  }
}
```

**Make**: Apify *Run an Actor* ([integration docs](https://docs.apify.com/platform/integrations/make)) with *Run synchronously* → *Get Dataset Items* (`defaultDatasetId`) → Google Sheets / CRM.

## Pricing, billing and limits

- One delivered row = one billable unit on every channel. A confirmed empty result, an input error, a source failure or a timeout creates no billable rows.
- OpenData Shop: first 1,000 rows $5.00 per 1,000, additional rows $3.00 per 1,000, $1.00 minimum. Missing rows are credited to your account balance automatically ([refund policy](https://shop.opendata.best/pages/refund)).
- MCP gateway: $0.005 per delivered row (prepaid OpenData balance).
- x402: $0.003 per delivered row in USDC on Base.

### How much does it cost to scrape Instacart?

Pay-per-event pricing charges $0.005 per allocated GB at start (minimum one event, $0.005 at 1024 MB), platform usage included.

| Apify plan | Start at 1024 MB | Price per row | Price per 1,000 rows |
| --- | --- | --- | --- |
| Free | $0.005 | $0.003 | $3.00 |
| Starter | $0.005 | $0.003 | $3.00 |
| Scale | $0.005 | $0.0026 | $2.60 |
| Business | $0.005 | $0.0022 | $2.20 |
| Platinum | $0.005 | $0.002 | $2.00 |
| Diamond | $0.005 | $0.0016 | $1.60 |

`maxResults` caps rows per `startUrls` entry or `productIds` item (scalar modes count as one input; default `70`, collected in parts of `70`). Free plan runs cap at 200 rows (10-run allowance, $5.00 monthly credit ≈ 1,666 rows at $0.003/row), and runs stop at `maxTotalChargeUsd`. Example: 1 start at 1024 MB + 10 rows costs **$0.035** on Free.

### Limitations

- Coverage is supported areas of the United States and Canada; city names cannot replace a ZIP or postal code.
- Enter a search term and a US ZIP code or a Canadian postal code without spaces; prices and stock depend on that area.
- Store takes a lowercase name from its Instacart address; enter one store or leave it empty for nearby stores.
- Shopper and driver phones, dispatch details and purchases on your behalf are excluded; orders can request up to 100,000 rows.

- US and Canadian shopping contexts only; storefronts, collections, prices, and ETAs vary by location.
- Merchant phones, emails, addresses, and named contacts are not guaranteed.
- `product` and `enrich` inputs require retailer context.
- Manual aborts before delivery may produce no rows; empty-catalog runs fail instead of succeeding silently.
- A plain (not graceful) abort stops the run immediately and delivers nothing.

## FAQ

**What information is in the Instacart grocery file?**

Each row describes one grocery product, with its name, brand, photo and link. You can compare displayed prices and availability. Store details and the postal code identify the place searched. A delivery-zone reference number can be empty. Unit prices and customer ratings can appear when available. The sample on this page shows the exact column names.

**What do I need to enter to order Instacart prices for a store?**

Two things: a US or Canadian ZIP or postal code and a search term such as milk or organic eggs. Add a store such as costco to search one retailer, or leave Store empty to search the stores that deliver to that ZIP code; for a Canadian postal code, pick Canada as the country. The ZIP or postal code cannot be left out, because prices and stock depend on the store location.

**Which areas does the Instacart grocery file cover?**

Public Instacart grocery pages in supported cities of the United States and Canada. Prices and availability depend on the retailer and the local ZIP code, so one row is valid for that store and area. Personal shopper and driver phone numbers are not collected and nothing is purchased for you. Up to 100,000 rows per order.

**How can I compare shelf prices of two grocers on Instacart in one ZIP?**

Order the same query term and ZIP code once per retailer, for example milk in 94107, or leave the store empty to get several stores in one file. Each row shows the product and brand, displayed price and stock status, with a store reference number, so you can match the items and see which store prices them lower and which has them in stock.

**When do I receive my Instacart grocery price file?**

The store pages are read after you order, for the retailer and ZIP code you gave, so prices and stock are those of that day. Most orders arrive within 24–48 hours of payment, and delivery happens within 72 hours at the latest; you download the file from your order page. If fewer items match than you paid for, the missing rows are credited to your account balance automatically.

**Is it legal to scrape Instacart?**

This Actor targets public shopping data. You are responsible for applicable terms and data-protection law; processing personal data requires a lawful basis.

**Why did my run end as ABORTED?**

A run no longer pauses as ABORTED when the timeout is too short; it ends SUCCEEDED with partial results and a nextCursor , as described above. ABORTED means the run was aborted. Use Abort gracefully to keep the rows collected so far and get a cursor; a plain abort stops the run without guaranteed delivery.

**How many results can I get?**

maxResults accepts 1–500 rows per input, subject to source data, pagination, free-plan limits, and cost caps.

**Why are some fields empty?**

Instacart may omit prices, ratings, nutrition facts, reviews, delivery times, or merchant contacts. Missing ratings are not zero-star ratings. nutrition , reviews , and loyaltyProgram are fetched in product and enrich modes. Inspect leadAbsences for missing contacts.

**Why do `leadAbsences` reasons look different from earlier runs?**

From November 2026 the reasons are English codes. Earlier runs returned Chinese-language labels; the table shows which new code each one became. Every earlier label began with "\u672a\u9a8c\u8bc1\uff1a" and a note, shown here as . The same reasons apply to every row type. Field Earlier label (JSON-escaped) New value phones "\u672a\u9a8c\u8bc1\uff1a " not_verified (the business payload carries no merchant phone) , or with ; the platform support number was removed before the closing parenthesis when Instacart's own support number was dropped emails "\u672a\u9a8c\u8bc1\uff1a " not_verified (the business payload carries no merchant email) address "\u672a\u9a8c\u8bc1\uff1a " not_verified (the business payload carries no merchant street address) geo "\u672a\u9a8c\u8bc1\uff1a " not_verified (the business payload carries no merchant coordinates) person "\u672a\u9a8c\u8bc1\uff1a " not_verified (the business payload carries no merchant contact person) org on rows with no retailer "\u672a\u9a8c\u8bc1\uff1a " not_verified (the business payload carries no retailer identity) org on rows with a retailer ID but no name "\u672a\u9a8c\u8bc1\uff1a " not_verified (the business payload carries no retailer name) web "\u672a\u9a8c\u8bc1\uff1a " not_verified (the business payload carries no merchant website or social accounts)

**Which countries are supported?**

The input supports us and ca . Availability depends on location and retailer. A city preset can select its country automatically. French output and search-phrase translation are not promised.

**Do you collect Instacart+ prices or place orders?**

No. Member-login prices, cart actions, and checkout are outside this Actor's scope.

## Related e-commerce sources

- [1688 Global Wholesale Products | Sellers, Prices & Sales](alibaba-1688-com.md)
- [Allegro Listings | Offers, Prices & Sellers](allegro-pl.md)
- [Amazon Search Results | ASIN, Price & Rank](amazon-com.md)
- [ASOS Fashion Products | Prices, Markdowns & Colourways](asos-com.md)
- [Cdiscount Products | French Prices, Offers & GTINs](cdiscount-com.md)
- [Costco Retail Prices & Item Numbers | 8 Country Sites](costco-com.md)
- [Coupang Products | South Korea Rocket Prices & Badges](coupang-com.md)
- [DHgate Wholesale | Prices, MOQ & Units Sold](dhgate-com.md)
- [eBay listings | price and condition](ebay-com.md)
- [Etsy Listings | Handmade Prices, Shops & Reviews](etsy-com.md)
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
