# Amazon Search Results | ASIN, Price & Rank

**Amazon 搜索结果｜ASIN、价格与排名**

E-commerce / 电商 · Source: amazon.com · Full web page: [https://kaneliu120.github.io/datasets/amazon-com/](https://kaneliu120.github.io/datasets/amazon-com/)

Compare products in Amazon search results for one regional country site, with ASIN product codes, prices and ratings. Your spreadsheet shows search positions and marks sponsored placements after you order.

| | |
|---|---|
| Coverage | Amazon product search, ASIN details, offers, Best Sellers, New Releases and Movers across 23 marketplaces, one row per entity. |
| Collection modes | Auto (infer from the fields you fill) (`auto`), Keyword search (`keyword`), Category browse / in-category search (`category`), Best Sellers (`bestsellers`), New Releases (`newreleases`), Movers & Shakers (`movers`), Detail / seller profile (`detail`), Search-term seed (`searchSeed`) |
| Markets (23) | United Arab Emirates, Australia, Belgium, Brazil, Canada, Germany, Egypt, Spain, France, United Kingdom, Ireland, India, Italy, Japan, Mexico, Netherlands, Poland, Saudi Arabia, Sweden, Singapore, Turkey, United States, South Africa |
| Row contract | 1 row = 1 entity. Each row is one product shown in public Amazon search results, with details to compare products and their search positions. |
| Output fields | 64 documented; free sample has 54 columns, collected 2026-11-27 |
| Order size | 1–100,000 rows per shop order (default 200) |

## Where to get it

| Channel | Link |
|---|---|
| OpenData Shop | [Order as CSV or Excel (English product page)](https://shop.opendata.best/products/amazon-search-list) |
| OpenData Shop | [中文商品页](https://shop.opendata.best/products/amazon-search-list?lang=zh) |
| Free sample | [Online sample preview](https://shop.opendata.best/samples/amazon-search-list) |
| Free sample | [Download the sample CSV (no login)](https://shop.opendata.best/samples/amazon-search-list.csv) |
| Claude | [Connect Claude to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-claude) |
| Gemini | [Connect Gemini CLI to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-gemini) |
| MCP gateway | [OpenAPI description of this source's MCP tool](https://ai.opendata.best/s/amazon-com/openapi.json) |
| Apify Store | [Apify Actor amazon-search-results-collector](https://apify.com/lentic_clockss/amazon-search-results-collector) |
| x402 (USDC on Base) | [OpenAPI description, pay per row without an account](https://x402.opendata.best/s/amazon-com/openapi.json) |
| RapidAPI | [RapidAPI listing (kaneliu10 team)](https://rapidapi.com/kaneliu10/api/amazon-products-search-and-best-sellers) |
| API.market | [API.market listing](https://api.market/store/opendata-best/amazon-products) |
| n8n | [n8n-nodes-opendata-actors (OpenData Catalog node, source amazon-com)](https://www.npmjs.com/package/n8n-nodes-opendata-actors) |
| Wiki | [Encyclopedia article for this Actor / Worker](https://kaneliu120.github.io/wiki/actors/amazon-com/) |
| Wiki | [Directory of all public Apify Actors and Workers](https://kaneliu120.github.io/wiki/apify-actors/) |
| Hugging Face | [Sample CSV on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/samples/amazon-search-list.csv) |
| Hugging Face | [Product documentation on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/products/amazon-com.md) |
| Web page | [https://kaneliu120.github.io/datasets/amazon-com/](https://kaneliu120.github.io/datasets/amazon-com/) |

MCP endpoint for this source: `https://ai.opendata.best/s/amazon-com/mcp` · all sources: `https://ai.opendata.best/mcp` (MCP clients only).

API.market native MCP endpoint: `https://api.market/api/mcp/opendata-best/amazon-products` (API.market key required).

x402 pay-per-call endpoint: `https://x402.opendata.best/s/amazon-com/v1/search` (402 quote, USDC on Base).

## Overview

You get a file with one row per product, read from public Amazon search results. You can see what shoppers find for your chosen search words on one regional Amazon site.

Product details include names, ASIN product codes and links to the product pages. You can compare prices and currencies alongside star ratings and review counts. Search positions show which page each product appeared on and where it sat on that page. Sponsored placements are marked so you can keep or exclude them.

The file covers public keyword search results across 23 regional Amazon country sites.

### What the file contains

- **Products and links.** You can identify products by their names and ASIN product codes, with product links, photo links and seller names where shown.
- **Prices and delivery.** You can compare listed prices and currencies, with original prices and delivery information where shown.
- **Ratings and popularity.** You can see star ratings and review counts, plus recent purchase counts and product badges where shown.
- **Search positions.** You get the country site and search words, each product's page and position, and a mark showing sponsored placements.
- **Private seller details.** Seller emails, phone numbers and Buy Box messages are not included, and unavailable information stays empty.

### What does Amazon Scraper do?

Amazon Scraper turns Amazon search, category, ranking, product, and seller pages into structured rows. Use it for price snapshots, assortment comparisons, ranking tracking, or collecting product identifiers for further research.

Seven modes are available:

- **`keyword`:** search results for each keyword.
- **`category`:** browse a department or browse node, optionally with keywords.
- **`bestsellers`:** Best Sellers ranking for a category.
- **`newreleases`:** New Releases ranking for a category.
- **`movers`:** Movers & Shakers ranking, optionally narrowed by a category.
- **`detail`:** product or seller-profile links. A seller-profile row represents a seller, not a product.
- **`searchSeed`:** autocomplete search-term suggestions across all 23 marketplaces, rather than products. These rows cost the same as product rows.

Seller enrichment: `scrapeDetails` and `enrichDetails` are on by default, with `enrichMaxItems` set to `1`. Available seller information is merged into product rows, not delivered as extra rows.

Select one `market` per run: `AE`, `AU`, `BE`, `BR`, `CA`, `DE`, `EG`, `ES`, `FR`, `GB`, `IE`, `IN`, `IT`, `JP`, `MX`, `NL`, `PL`, `SA`, `SE`, `SG`, `TR`, `US`, or `ZA`. Category availability and field coverage vary by storefront.

### What data can you extract from Amazon?

#### Product rows

| Field | Description | Example |
| --- | --- | --- |
| `asin` | Amazon product identifier | `B08N5WRWNW` |
| `title` | Product title | `USB Hub` |
| `productUrl` | Product link | `https://www.amazon.com/dp/B08N5WRWNW` |
| `market` | Selected storefront | `US` |
| `mode` | Collection mode | `keyword` |
| `keyword` | Search input | `usb hub` |
| `category` | Selected department key | `electronics` |
| `categoryNodeId` | Browse node | `172282` |
| `page` | Result page | `1` |
| `rank` | Position on the page or ranking list | `1` |
| `absoluteRank` | Position across collected results | `1` |
| `price` | Displayed price text | `$24.99` |
| `priceValue` | Parsed numeric price, when available | `24.99` |
| `currencyCode` | Storefront currency | `USD` |
| `ratingScore` | Displayed rating | `4.5` |
| `reviewCount` | Displayed review count | `1284` |
| `isSponsored` | Sponsored listing flag | `false` |
| `image` | Product image link | `null` |
| `prime` | Prime badge detected | `true` |
| `deliveryText` | Displayed delivery text | `Free delivery` |
| `searchUrl` | Search or ranking page link | `https://www.amazon.com/s?k=usb+hub` |
| `sellerName` | Seller name, when available | `Example Seller` |
| `offer` | Available price and merchant information | `null` |
| `aodOffers` | Available additional offers | `[]` |
| `buyingOptions` | Available delivery options | `[]` |
| `buyingOptionsFor` | Product identifier described by those options | `B08N5WRWNW` |
| `organicPosition` | Organic (non-sponsored) position in the results | `1` |
| `listPrice` | Strike-through list price text | `$29.99` |
| `listPriceValue` | Parsed numeric list price | `29.99` |
| `boughtInPastMonth` | Monthly sales badge text | `1K+ bought in past month` |
| `badge` | Listing badge text | `Best Seller` |
| `isBestSeller` | Best Seller badge flag | `true` |
| `isAmazonsChoice` | Amazon's Choice badge flag | `false` |
| `brand` | Product brand | `Example Brand` |
| `variants` | Product variations with available details | `[]` |
| `variantAsins` | ASINs of the variations | `["B08N5WRWNX"]` |
| `images` | Product image links | `[]` |
| `boughtPastMonthCount` | Monthly purchase badge as a number (`10K+` becomes `10000`) | `1000` |
| `totalOfferCount` | Number of active offers shown for the product | `12` |
| `offersFromPrice` | Lowest offer price text, when shown | `$22.49` |
| `shipsFrom` | Who ships the featured offer | `Amazon.com` |
| `soldBy` | Who sells the featured offer | `Example Seller` |
| `bestSellersRank` | Best Sellers Rank entries from the product page | `[]` |
| `breadcrumbs` | Category trail from the product page | `["Electronics", "Computer Accessories"]` |
| `description` | Product description text | `null` |
| `reviewSummary` | Review summary from the product page: up to 5 shown reviews, a 5-star `histogram`, and the AI-generated review summary when shown | `null` |
| `capturedAt` | Collection timestamp | `2026-10-24T00:00:00Z` |

Detail-page fields such as `shipsFrom`, `soldBy`, `bestSellersRank`, `breadcrumbs`, and `description` are filled on detail rows and on enriched listing rows; other listing rows leave them empty.

#### Seller-profile rows and enrichment fields

Direct seller rows use `mode: "detail"`, have `asin: null`, and put the profile link in `productUrl`. Enriched products keep their ASIN. The following fields describe available seller information; they do not guarantee contact details.

| Field | Description | Example |
| --- | --- | --- |
| `sellerId` | Seller identifier | `EXAMPLESELLER` |
| `org.name` | Displayed business name | `Example Seller` |
| `org.legalName` | Legal business name, if shown | `Example Company` |
| `address` | Available business address components | `null` |
| `address.full` | Original address text, if shown | `null` |
| `phones` | Phone list; normally empty | `[]` |
| `emails` | Email list; normally empty | `[]` |
| `leadSource` | Information came from a listing, product, or seller | `entity` |
| `leadReveal` | Whether seller information was visible | `visible` |
| `leadAbsences` | Reasons seller fields are missing | `{"phones":"gated"}` |

Address components can remain empty even when `address.full` contains text.

#### Search-term rows

These rows have `kind: "searchTerm"`. Suggestions can fall back to built-in department terms; they are not search-volume measurements.

| Field | Description | Example |
| --- | --- | --- |
| `kind` | Row identifier | `searchTerm` |
| `itemId` | Search-term identifier | `seed:US:usb hub` |
| `name` | Suggested term | `usb hub` |
| `term` | Term to use in a search | `usb hub` |
| `title` | Same term as the row title | `usb hub` |
| `productUrl` | Search link, not a product link | `https://www.amazon.com/s?k=usb+hub` |
| `url` | Search link | `https://www.amazon.com/s?k=usb+hub` |
| `seedKeyword` | Starting term, if supplied | `usb` |
| `market` | Selected storefront | `US` |
| `capturedAt` | Collection timestamp | `2026-10-24T00:00:00Z` |

### How to scrape Amazon

1. Open Amazon Scraper in Apify Console.
2. Fill one target field and choose the matching `market`. Clear unused sample targets.
3. Set `maxResults` to `3` for a small first run.
4. Click **Start** and wait for the run to finish.
5. Open the dataset and download rows, or read them through the API.

Empty input starts an example search for `usb hub` in `US`, capped at 10 rows from the form prefill. It is a normal billable run. With `mode: "auto"`, the target fields determine the mode: detail links take priority over keywords, then category fields, then search seeds.

#### Keyword search

Fill `keywords`, up to 20 per run. Use `sort`, `condition`, or price bounds to narrow results. Enter terms appropriate to the chosen storefront.

#### Category browse

Fill `category` or `categoryNodeId`. Without keywords, a department title can be used as the search term. Use the category selector for built-in departments or a browse node for a subcategory.

#### Best Sellers

Set `mode: "bestsellers"` and a category, node, or slug. A `categorySlug` alone also selects this mode automatically.

#### New Releases

Set `mode: "newreleases"` and a category, node, or slug. Search sort and price filters do not apply to ranking pages.

#### Movers & Shakers

Set `mode: "movers"`, optionally narrowed by category, node, or slug. An empty Amazon chart finishes cleanly with zero rows and no charges.

#### Detail and seller profiles

Fill `detailUrls` with up to 100 HTTPS product (`/dp/ASIN`, `/gp/product/ASIN`) or seller (`/sp?seller=ID`) links on the selected market, or `asins` with up to 100 10-character ASINs resolved to `/dp/ASIN`; invalid entries are skipped.

#### Search terms

Set `mode: "searchSeed"` and optionally `seedKeywords` (up to 20) for autocomplete suggestions across 23 marketplaces.

### What you can do with it

- Sort by search position to compare which products appear first.
- Filter out sponsored placements to compare the remaining products.
- Compare prices and ratings for the same ASIN product code across country sites.

### Why use this Amazon scraper?

- **Pay for delivered rows.** Duplicates and incomplete rows are removed before charging.
- **Keep partial results.**A run that reaches its timeout delivers the rows collected so far and gives you a cursor to continue.
- **Know what is missing.** Unavailable values stay empty, never invented.
- **Several inputs per run, no proxy setup.**

## 中文说明

每条是 Amazon 公开搜索结果中的一件商品，提供可用于比较商品及其搜索位置的信息。填写“搜索词”，选择“Amazon 国家站”，还可选填“排序方式”。

你会得到一份文件，每条是一件来自 Amazon 公开搜索结果的商品。你可以查看买家在某个地区 Amazon 站点用你选定的搜索词会找到哪些商品。

商品信息包括名称、ASIN 商品代码和商品页面链接。你可以比较价格和币种，以及星级评分和评论数。搜索位置说明每件商品出现在哪一页、在该页排第几。广告位会加上标记，方便你保留或去掉。

文件覆盖 23 个地区 Amazon 国家站的公开关键词搜索结果。

- **商品与链接**：你可以通过名称和 ASIN 商品代码识别商品，并查看页面显示时提供的商品链接、照片链接和卖家名称。
- **价格与配送**：你可以比较标价和币种，以及页面显示时提供的原价和配送信息。
- **评分与热度**：你可以查看星级评分和评论数，以及页面显示时提供的近期购买次数和商品标识。
- **搜索位置**：你会得到国家站和搜索词、每件商品所在的页码和位置，以及广告位标记。
- **卖家私人信息**：不包含卖家邮箱、电话号码和 Buy Box 消息，未能获得的信息保持为空。

**用法**

- 按搜索位置排序，比较哪些商品排在前面。
- 去掉广告位，比较其余商品。
- 按相同的 ASIN 商品代码比较不同国家站的价格和评分。

**限制**

- 一个订单最多可要 100,000 条，来自 23 个地区 Amazon 国家站的公开关键词搜索结果。
- 留空时，“Amazon 国家站”默认为“美国”，“排序方式”默认为“精选”。
- 本表单不提供类目、畅销榜或新品榜列表。
- 仅读取访客可见页面，因此不含需要登录 Prime 才能看到的价格，空缺信息保持为空。

## Input parameters

All 22 parameters of the Apify Actor `lentic_clockss/amazon-search-results-collector` (from its input schema).

| Parameter | Title | Type | Default / allowed | What it does |
|---|---|---|---|---|
| `keywords` | Keywords | array | — | Amazon search keywords, one per line (up to 20). Fill this for keyword search. Optional for category mode (search within a category). |
| `detailUrls` | Detail URLs (for detail mode) | array | — | Amazon product links (/dp/ASIN) or seller profile links (/sp?seller=ID) on the chosen market's site, e.g. https://www.amazon.com/dp/B0ABCD1234. Fill this to fetch those pages (detail mode). |
| `asins` | ASINs | array | — | Optional list of 10-character Amazon ASINs (for example B07684BPLB). Each ASIN is resolved to a product detail URL on the selected marketplace. |
| `mode` | Collection mode | string | default `"auto"`; one of `auto`, `keyword`, `category`, `bestsellers`, `newreleases`, `movers`, `detail`, `searchSeed` | Choose the collection mode, or leave auto to infer it from detail URLs, keywords, category targets, or search seeds. Search-term mode returns suggestions rather than products. |
| `market` | Market | string | default `"US"`; one of `AE`, `AU`, `BE`, `BR`, `CA`, `DE`, `EG`, `ES`, `FR`, `GB`, `IE`, `IN`, `IT`, `JP`, `MX`, `NL`, `PL`, `SA`, `SE`, `SG`, `TR`, `US`, `ZA` | Amazon storefront to query. |
| `postalCode` | Delivery postal / ZIP code | string | — | Optional marketplace delivery postal or ZIP code (for example 10001 for US or 100-0001 for JP) used to anchor local currency, BuyBox price, and domestic shipping text. |
| `maxResults` | Max results per input | integer | default `70`; 1–500 | Maximum product rows delivered and billed per input (a keyword, a detail URL, a category or ranking target is one input). Default 70; larger numbers are collected in parts of 70. All row types count together. The whole run stops at your maximum total charge. Free Apify plan runs are capped automatically at 200 rows. Alias: maxItems. |
| `category` | Category key | string | one of `all`, `amazon-devices`, `audible`, `automotive`, `baby`, `beauty`, `books`, `computers`, `electronics`, `fashion`, `garden`, `grocery`, `handmade`, `health`, `home`, `industrial`, `kindle-store`, `kitchen`, `luggage`, `movies-tv`, `music`, `office-products`, `pet-supplies`, `software`, `sports` … | Department key such as electronics, books, or kitchen. For category or ranking modes, provide this field or a compatible browse node or ranking slug. |
| `categoryNodeId` | Category browse node ID | string | — | Optional browse node from the selected Amazon storefront. Overrides the department's mapped node. |
| `categorySlug` | Best Sellers category slug | string | — | Optional ranking category path, such as electronics. Overrides the department's mapped ranking path. |
| `seedKeywords` | Seed keywords (for searchSeed mode) | array | — | Optional starting terms for searchSeed mode, up to 20. When left empty the Actor returns built-in department terms (marked source=builtin, verified=false); each returned row is billed like any other result. When seeds are given but suggestions cannot be fetched, the run fails instead of substituting built-ins. |
| `sort` | Search sort order | string | default `"featured"`; one of `featured`, `relevance`, `price-asc`, `price-desc`, `newest`, `avg-review`, `review-count` | Sort keyword or category search results. Ranking and detail modes ignore this setting. |
| `condition` | Condition filter | string | one of `new`, `used`, `collectible`, `refurbished`, `renewed` | Item condition facet for keyword/category search. Not supported for bestsellers/newreleases/detail. |
| `minPrice` | Minimum price | number | 0–… | Minimum price for keyword or category search in the selected storefront's currency. Ranking and detail modes ignore this setting. |
| `maxPrice` | Maximum price | number | 0–… | Maximum price for keyword or category search in the selected storefront's currency. Ranking and detail modes ignore this setting. |
| `pages` | Pages per keyword | integer | default `1`; 1–20 | Maximum result pages for each input, from 1 to 20. Collection may stop sooner at the row or cost limit. |
| `scrapeDetails` | Add product details | boolean | default `true` | Enable product-detail enrichment of listing rows. On by default; seller enrichment also requires enrichDetails and a positive enrichMaxItems value. |
| `enrichDetails` | Add seller business information | boolean | default `true` | Add available seller business information to product rows. On by default; enrichment does not create a separate seller row. |
| `enrichMaxItems` | Maximum listing rows to enrich | integer | default `1`; 0–100 | Maximum number of search/list rows to enrich with extra product detail and offer fetches when enrichDetails is enabled. Default keeps runs fast; raise for deeper variation/offer coverage. |
| `maxItemsPerKeyword` | Secondary row limit per keyword | integer | default `500`; 1–500 | Optional secondary cap for one keyword task. It defaults to the schema maximum so maxItems controls the per-input row limit. |
| `timeoutSecs` | Request timeout (seconds) | integer | default `30`; 5–180 | Per-request timeout in seconds (5–180). Legacy alias requestTimeoutSecs is also accepted via API. |
| `cursor` | Continue from cursor | string | — | Continue a run that stopped at its time limit or was aborted gracefully: paste RUN_SUMMARY.nextCursor from that run and keep the rest of the input the same. A cursor works once and is valid for 6 hours. Usually leave empty. |

### Example input

**Example input**

```json
{
  "keywords": [
    "usb hub"
  ],
  "market": "US",
  "maxResults": 3
}
```

**Example input**

```json
{
  "mode": "category",
  "category": "electronics",
  "keywords": [
    "usb hub"
  ],
  "maxResults": 3
}
```

**Example input**

```json
{
  "mode": "bestsellers",
  "category": "electronics",
  "maxResults": 3
}
```

## Output fields

| Field | Type | Title | Description |
|---|---|---|---|
| `keyword` | string \| null |  |  |
| `mode` | string |  |  |
| `kind` | string \| null |  | Row kind when present. product is a product listing/detail row; seller is a seller-profile row; searchTerm identifies a suggested search term. |
| `category` | string \| null |  |  |
| `categoryTitle` | string \| null |  |  |
| `categoryNodeId` | string \| null |  |  |
| `categorySlug` | string \| null |  |  |
| `market` | string |  |  |
| `marketName` | string |  |  |
| `country` | string |  |  |
| `page` | integer |  |  |
| `rank` | integer \| null |  |  |
| `absoluteRank` | integer \| null |  |  |
| `asin` | string \| null |  |  |
| `sellerId` | string \| null |  |  |
| `sellerName` | string \| null |  |  |
| `title` | string |  |  |
| `productUrl` | string |  |  |
| `image` | string \| null |  |  |
| `price` | string \| null |  |  |
| `currencyCode` | string \| null |  |  |
| `capturedAt` | string |  |  |
| `source` | string |  |  |
| `isSponsored` | boolean \| null |  |  |
| `ratingScore` | number \| null |  |  |
| `reviewCount` | integer \| null |  |  |
| `prime` | boolean \| null |  |  |
| `deliveryText` | string \| null |  |  |
| `searchUrl` | string \| null |  |  |
| `phones` | array \| null |  | Seller phone numbers, usually empty. An absence code in leadAbsences means contact requires login. |
| `emails` | array \| null |  | Seller email addresses, usually empty. An absence code in leadAbsences means contact requires login. |
| `address` | object \| null |  | Seller business address when a profile displays one. Missing components remain empty; full retains the original address text. |
| `geo` | object \| null |  |  |
| `person` | object \| null |  |  |
| `org` | object \| null |  | Seller display name, legal business name when shown, and seller identifier. |
| `web` | object \| null |  |  |
| `leadSource` | string \| null |  |  |
| `leadReveal` | string \| null |  |  |
| `leadAbsences` | object \| null |  |  |
| `offer` | object \| null |  | Available offer information, such as price, availability, and seller details. |
| `aodOffers` | array \| null |  | Available additional offers, including seller, price, condition, and delivery details when shown. |
| `buyingOptions` | array \| null |  | Available delivery options. Check buyingOptionsFor to identify the product these options describe. |
| `buyingOptionsFor` | string \| null |  | Product identifier described by buyingOptions. It can differ from the main row's asin. |
| `organicPosition` | integer \| null |  | Organic (non-sponsored) position of the listing in the search results. |
| `listPrice` | string \| null |  | Strike-through list price text, when shown. |
| `listPriceValue` | number \| null |  | Parsed numeric list price. |
| `boughtInPastMonth` | string \| null |  | Monthly sales badge text, such as 1K+ bought in past month. |
| `boughtPastMonthCount` | integer \| null |  | Parsed integer monthly purchase threshold from boughtInPastMonth (for example 10000 for '10K+'). |
| `totalOfferCount` | integer \| null |  | Total active offer count reported by Amazon on the product or all-offers panel. |
| `offersFromPrice` | string \| null |  | Lowest offer price summary string when displayed on the product page. |
| `shipsFrom` | string \| null |  | BuyBox fulfillment party text (for example 'Amazon.com'). |
| `soldBy` | string \| null |  | BuyBox merchant name text. |
| `bestSellersRank` | array \| null |  | Best Sellers Rank entries parsed from the product detail page. |
| `breadcrumbs` | array \| null |  | Category breadcrumb trail from the product detail page. |
| `description` | string \| null |  | Product description text from the detail page. |
| `badge` | string \| null |  | Listing badge text, when shown. |
| `isBestSeller` | boolean |  | Whether the listing carries a Best Seller badge. |
| `isAmazonsChoice` | boolean |  | Whether the listing carries an Amazon's Choice badge. |
| `brand` | string \| null |  | Product brand, when shown. |
| `variants` | array |  | Product variations with their available details, such as price. |
| `variantAsins` | array |  | ASINs of the product's variations. |
| `images` | array |  | Product image links. |
| `reviewSummary` | object \| null |  | Review summary shown on the product page. Standalone review pages are not collected. |
| `aapiContextMismatch` | string \| null |  | Diagnostic: the AAPI widget was bound to this other ASIN instead of the row's asin, so buyingOptions was intentionally not written for this row. |

## Sample preview

All 3 rows of the free sample, one column per line; personal contact columns removed and emails masked. [Full sample CSV](https://shop.opendata.best/samples/amazon-search-list.csv)

| Column | Row 1 | Row 2 | Row 3 |
|---|---|---|---|
| `market` | US | US | US |
| `marketName` | United States | United States | United States |
| `marketHost` | www.amazon.com | www.amazon.com | www.amazon.com |
| `country` | US | US | US |
| `mode` | keyword | keyword | keyword |
| `kind` | product | product | product |
| `category` |  |  |  |
| `categoryTitle` |  |  |  |
| `categoryNodeId` |  |  |  |
| `categorySlug` |  |  |  |
| `keyword` | water bottle | water bottle | water bottle |
| `page` | 1 | 1 | 1 |
| `rank` | 1 | 2 | 3 |
| `absoluteRank` | 1 | 2 | 3 |
| `itemId` | B085DV8T75 | B085DTZQNZ | B0BZYCJK89 |
| `asin` | B085DV8T75 | B085DTZQNZ | B0BZYCJK89 |
| `title` | Owala FreeSip Stainless Steel Water Bottle 24 oz Shy Marshmallow | Owala FreeSip Stainless Steel Water Bottle 24 oz Very, Very Dark | Owala FreeSip Stainless Steel Water Bottle 24 oz Denim |
| `price` | $22.79 | $22.49 | $24.00 |
| `priceValue` | 22.79 | 22.49 | 24 |
| `currency` | $ | $ | $ |
| `currencyCode` | USD | USD | USD |
| `rating` | 4.6 | 4.6 | 4.6 |
| `ratingScore` | 4.6 | 4.6 | 4.6 |
| `ratingCount` | 154313 | 154313 | 154313 |
| `reviewCount` | 154313 | 154313 | 154313 |
| `image` | https://m.media-amazon.com/images/I/71mL0rwKWNL._AC_UL320_.jpg | https://m.media-amazon.com/images/I/718RbhzhVbL._AC_UL320_.jpg | https://m.media-amazon.com/images/I/61Gvw0-b0eL._AC_UL320_.jpg |
| `imageUrl` | https://m.media-amazon.com/images/I/71mL0rwKWNL._AC_UL320_.jpg | https://m.media-amazon.com/images/I/718RbhzhVbL._AC_UL320_.jpg | https://m.media-amazon.com/images/I/61Gvw0-b0eL._AC_UL320_.jpg |
| `productUrl` | https://www.amazon.com/dp/B085DV8T75 | https://www.amazon.com/dp/B085DTZQNZ | https://www.amazon.com/dp/B0BZYCJK89 |
| `searchUrl` | https://www.amazon.com/s?k=water+bottle&page=1 | https://www.amazon.com/s?k=water+bottle&page=1 | https://www.amazon.com/s?k=water+bottle&page=1 |
| `sourceUrl` | https://www.amazon.com/dp/B085DV8T75 | https://www.amazon.com/dp/B085DTZQNZ | https://www.amazon.com/dp/B0BZYCJK89 |
| `sponsored` | false | false | false |
| `isSponsored` | false | false | false |
| `prime` | false | false | false |
| `deliveryText` | FREE delivery Tue, Dec 1 on $35 of items shipped by Amazon Or fastest delivery … | FREE delivery Dec 14 - 28 on $35 of items shipped by Amazon Or fastest delivery… | Join Prime to get FREE delivery Sat, Nov 28 Or Non-members get FREE delivery Tu… |
| `capturedAt` | 2026-11-27T01:14:04.708977+00:00 | 2026-11-27T01:14:04.708977+00:00 | 2026-11-27T01:14:04.708977+00:00 |
| `source` | amazonSearchHtml | amazonSearchHtml | amazonSearchHtml |
| `organicPosition` | 1 | 2 | 3 |
| `listPrice` | $29.99 | $29.99 | $29.99 |
| `listPriceValue` | 29.99 | 29.99 | 29.99 |
| `boughtInPastMonth` | 30K+ bought in past month | 20K+ bought in past month | 10K+ bought in past month |
| `boughtPastMonthCount` | 30000 | 20000 | 10000 |
| `brand` |  |  |  |
| `badge` | Overall Pick |  |  |
| `isBestSeller` | false | false | false |
| `isAmazonsChoice` | true | false | false |
| `address` |  |  |  |
| `geo` |  |  |  |
| `org` | {"name":"Amazon.com","id":"ATVPDKIKX0DER"} |  |  |
| `web` |  |  |  |
| `leadSource` | search | search | search |
| `leadReveal` | absent | absent | absent |
| `leadAbsences` | {"phones":"not_verified (sold by Amazon itself; no third-party seller profile p… | {"phones":"not_on_list_page (list cards show no seller details; the seller's /s… | {"phones":"not_on_list_page (list cards show no seller details; the seller's /s… |
| `sellerName` | Amazon.com |  |  |
| `sellerId` | ATVPDKIKX0DER |  |  |

Only guest-visible Amazon pages are read; prices that need a Prime login and seller contact details are not included.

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
Use the OpenData MCP server to collect Amazon Search Results data. Request: Search words: water bottle; Amazon country site: United States. Return up to 20 rows (one row per entity) as a table with these columns: market, marketName, marketHost, country, mode, kind, category, categoryTitle, categoryNodeId, categorySlug. Tell me how many rows were delivered and what they cost before showing them.
```

**Prompt to analyse the CSV**

```text
I attached a CSV export of Amazon Search Results (54 columns, one row per entity). Sort by search position to compare which products appear first. Filter out sponsored placements to compare the remaining products. Compare prices and ratings for the same ASIN product code across country sites. Use only the values in the file and point out empty columns instead of guessing. Note: Only guest-visible Amazon pages are read; prices that need a Prime login and seller contact details are not included.
```

## n8n, Clay and Make

All three run `lentic_clockss/amazon-search-results-collector` with your Apify token; cap spending with `maxTotalChargeUsd`.

**Apify API**

```bash
curl -X POST "https://api.apify.com/v2/acts/lentic_clockss~amazon-search-results-collector/run-sync-get-dataset-items?maxTotalChargeUsd=1" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"keywords": ["usb hub"], "market": "US", "maxResults": 3}'
```

**n8n**: Apify node ([integration docs](https://docs.apify.com/platform/integrations/n8n)) → *Run an Actor and get dataset* → Actor `lentic_clockss/amazon-search-results-collector` → paste the example input. Or the [n8n-nodes-opendata-actors](https://github.com/kaneliu120/n8n-nodes-opendata-actors) community node with *Max Total Charge (USD)* (`maxTotalChargeUsd`, default $1).

**Clay**: *Run Apify Actor* ([Clay × Apify](https://www.clay.com/integrations/data-provider/apify)); replace the `{{…}}` placeholder with a column reference.

```json
{
  "actorId": "lentic_clockss/amazon-search-results-collector",
  "input": {
    "keywords": [
      "{{Keywords}}"
    ],
    "market": "US",
    "maxResults": 3
  }
}
```

**Make**: Apify *Run an Actor* ([integration docs](https://docs.apify.com/platform/integrations/make)) with *Run synchronously* → *Get Dataset Items* (`defaultDatasetId`) → Google Sheets / CRM.

## Pricing, billing and limits

- One delivered row = one billable unit on every channel. A confirmed empty result, an input error, a source failure or a timeout creates no billable rows.
- OpenData Shop: first 1,000 rows $5.00 per 1,000, additional rows $3.00 per 1,000, $1.00 minimum. Missing rows are credited to your account balance automatically ([refund policy](https://shop.opendata.best/pages/refund)).
- Apify: $0.0019 per delivered row (Free plan).
- MCP gateway: $0.005 per delivered row (prepaid OpenData balance).
- x402: $0.003 per delivered row in USDC on Base.

### How much does it cost to scrape Amazon?

The Actor uses pay-per-event pricing with tiered volume discounts across Apify plans. Platform usage is included in these prices. Only delivered `result-item` rows are billed ($0 start fee).

| Apify plan | Start event | Price per row | Price per 1,000 rows |
| --- | --- | --- | --- |
| Free | $0 | $0.0019 | $1.90 |
| Starter | $0 | $0.00171 | $1.71 |
| Scale | $0 | $0.00152 | $1.52 |
| Business | $0 | $0.00133 | $1.33 |
| Platinum | $0 | $0.00114 | $1.14 |
| Diamond | $0 | $0.00095 | $0.95 |

- `maxResults` applies to each input (keyword, detail URL, category or ranking target). The default is 70; larger requests run in parts of 70, up to 500 per input.
- Free plan runs are capped at 200 rows and 10 total runs; paid plans remove the run limit.
- **Maximum cost per run** (`maxTotalChargeUsd` in the API) caps the whole run.

Example: three keywords delivering 50 distinct rows each produce 150 rows, costing **$0.285** on the Free plan.

### Limitations

- One order can ask for up to 100,000 rows from public keyword search results across 23 regional Amazon country sites.
- If left empty, Amazon country site defaults to United States and Order of results defaults to Featured.
- This form does not offer category, bestseller or new-release lists.
- Only guest-visible pages are read, so prices that need a Prime login are excluded and empty information stays empty.

- Storefront selection is broader than verified field coverage. Category mappings differ across markets.
- Ranking pages ignore keyword-search filters; unavailable pages can reduce results.
- Seller addresses and delivery options are not guaranteed. Login-only contact details are not collected.
- Search-term rows may contain built-in suggestions rather than current Amazon suggestions.
- Prices are snapshots, not checkout quotes. Check `buyingOptionsFor` before associating delivery options with an ASIN.
- The rating, `reviewCount`, and `reviewSummary` shown on the product page are included. Standalone multi-page `/product-reviews/` pagination is out of scope, so this is not a review-text scraper.
- This is not a complete catalog export.
- A plain (not graceful) abort stops the run immediately and delivers nothing.

## FAQ

**What information is in the Amazon search list file?**

Each row describes one product from public Amazon search results. You can identify products by their names, ASIN product codes and product links. You get prices and currencies alongside star ratings and review counts. The country site and search words give context. Page numbers and positions show where products appeared, and sponsored placements are marked so you can keep or exclude them. The sample on this page shows the exact column names.

**Which Amazon markets can I choose, and how do I narrow the search?**

Give the search words and pick the Amazon country site, such as United States, Japan, Germany or Singapore; it selects the regional country site. The form also takes an optional Order of results: Featured; Relevance; Price, low to high; Price, high to low; Best rated first; Most reviewed first; or Newest arrivals.

**Does the Amazon file include Prime prices or seller emails?**

No. Only guest-visible Amazon pages are used, so prices that need a Prime login are not included, and there are no seller emails, phone numbers or Buy Box messages. Missing information stays empty. Sponsored listings are kept and marked. One order can ask for up to 100,000 rows.

**How do I compare one Amazon search across the US, UK and German sites?**

Order the same keyword, for example wireless earbuds, once per Amazon country site: United States, United Kingdom and Germany. Compare matching ASIN product codes in the files to see which products appear in all three markets. You can compare their search positions, prices and ratings, keeping each country's currency in mind.

**When will I receive my Amazon search list?**

The search pages are read after you order, so rank and price reflect that moment in the chosen market. Most orders arrive within 24–48 hours of payment, and delivery happens within 72 hours at the latest; you download the file from your order page. If the keyword yields fewer products than you paid for, the missing rows are credited to your account balance automatically.

**Is it legal to scrape Amazon?**

Collect only data you are entitled to use. You are responsible for Amazon's terms and applicable data-protection law. Personal data needs a lawful basis.

**Why did my run end as ABORTED?**

Runs no longer end as ABORTED when the timeout is too short; they end SUCCEEDED with partial results, as described above. ABORTED means the run was aborted. Use Abort gracefully to keep the rows collected so far and get a cursor.

**How many results can I get?**

Set maxResults from 1 to 500 per input. Totals depend on available results, duplicate removal, the Free plan cap, and your maximum cost.

**Why are some fields empty?**

Amazon does not show every field on every page, and unavailable seller information stays empty.

**Why do `leadAbsences` reasons look different from earlier runs?**

Reasons are English codes: not_on_list_page (list cards omit seller details), not_verified (no seller profile or address/contact listed), gated (sign-in required). person and address are omitted from quality.missingFields .

**Can I search outside the United States?**

Yes. Choose one of the 23 market codes, and use detail links for that storefront ( GB for the United Kingdom, IE Ireland, ZA South Africa).

**Does category mode support a keyword?**

Yes. Set mode: "category" and fill both a category target and keywords . Automatic selection otherwise prioritizes keywords.

## Related e-commerce sources

- [1688 Global Wholesale Products | Sellers, Prices & Sales](alibaba-1688-com.md)
- [Allegro Listings | Offers, Prices & Sellers](allegro-pl.md)
- [ASOS Fashion Products | Prices, Markdowns & Colourways](asos-com.md)
- [Cdiscount Products | French Prices, Offers & GTINs](cdiscount-com.md)
- [Costco Retail Prices & Item Numbers | 8 Country Sites](costco-com.md)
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
