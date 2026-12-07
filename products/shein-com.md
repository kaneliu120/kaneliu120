# SHEIN Products | Sale Prices, USD Prices & Reviews

**SHEIN 商品｜售价、美元价与评价**

E-commerce / 电商 · Source: us.shein.com · Full web page: [https://kaneliu120.github.io/datasets/shein-com/](https://kaneliu120.github.io/datasets/shein-com/)

This page offers a spreadsheet of SHEIN products for a keyword, with sale and retail prices in local currency and in USD, review counts and product links, collected after you order.

| | |
|---|---|
| Coverage | SHEIN products, prices, images, sizes, colors, ratings and trending collections across regional storefronts, one row per entity. |
| Collection modes | Auto (infer from the fields you fill) (`auto`), Keyword search (`keywordSearch`), Category listing (`categorySearch`), Product detail (`productDetail`), Category tree (`categories`), Trending products (`trending`) |
| Row contract | 1 row = 1 entity. Each row is one product shown in public SHEIN search results for your Search words. |
| Output fields | 92 documented; free sample has 10 columns |
| Order size | 1–100,000 rows per shop order (default 200) |

## Where to get it

| Channel | Link |
|---|---|
| OpenData Shop | [Order as CSV or Excel (English product page)](https://shop.opendata.best/products/shein-price-list) |
| OpenData Shop | [中文商品页](https://shop.opendata.best/products/shein-price-list?lang=zh) |
| Free sample | [Online sample preview](https://shop.opendata.best/samples/shein-price-list) |
| Free sample | [Download the sample CSV (no login)](https://shop.opendata.best/samples/shein-price-list.csv) |
| Claude | [Connect Claude to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-claude) |
| Gemini | [Connect Gemini CLI to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-gemini) |
| MCP gateway | [OpenAPI description of this source's MCP tool](https://ai.opendata.best/s/shein-com/openapi.json) |
| Apify Store | [Apify Actor shein-scraper](https://apify.com/lentic_clockss/shein-scraper) |
| x402 (USDC on Base) | [OpenAPI description, pay per row without an account](https://x402.opendata.best/s/shein-com/openapi.json) |
| RapidAPI | [RapidAPI listing (OpenData Best-Default team)](https://rapidapi.com/opendata-best-opendata-best-default/api/shein-fashion-products-prices-and-categories) |
| API.market | [API.market listing](https://api.market/store/opendata-best/shein-fashion) |
| APIHub.io gateway | [OpenAPI 3.0 description of the APIHub.io gateway](https://ah-shein-com.opendata.best/s/shein-com/openapi.json) |
| n8n | [n8n-nodes-opendata-actors (OpenData Catalog node, source shein-com)](https://www.npmjs.com/package/n8n-nodes-opendata-actors) |
| Wiki | [Encyclopedia article for this Actor / Worker](https://kaneliu120.github.io/wiki/actors/shein-com/) |
| Wiki | [Directory of all public Apify Actors and Workers](https://kaneliu120.github.io/wiki/apify-actors/) |
| Hugging Face | [Sample CSV on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/samples/shein-price-list.csv) |
| Hugging Face | [Product documentation on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/products/shein-com.md) |
| Web page | [https://kaneliu120.github.io/datasets/shein-com/](https://kaneliu120.github.io/datasets/shein-com/) |

MCP endpoint for this source: `https://ai.opendata.best/s/shein-com/mcp` · all sources: `https://ai.opendata.best/mcp` (MCP clients only).

API.market native MCP endpoint: `https://api.market/api/mcp/opendata-best/shein-fashion` (API.market key required).

x402 pay-per-call endpoint: `https://x402.opendata.best/s/shein-com/v1/search` (402 quote, USDC on Base).

## Overview

You get a file with one row per product shown in public SHEIN keyword search results. You can compare matching styles on the country site you choose.

Product titles, categories and links help you identify and review each item. You can compare sale and retail prices in the site’s local currency and in USD to measure markdowns. Review counts show the amount of customer feedback. Details the search results do not show stay empty.

Coverage includes the 12 country sites in the form: United States, United Kingdom, Germany, France, Mexico, Brazil, Australia, United Arab Emirates, Japan, Singapore, India and Philippines.

### What the file contains

- **Products and links.** You can identify matching styles by product title and category and open their SHEIN product pages.
- **Prices and markdowns.** You get sale and retail prices in local currency and USD to compare markdowns across products and country sites.
- **Customer feedback.** You can compare review counts to see how much customer feedback each product has received.

### What does SHEIN Scraper do?

SHEIN Scraper collects public product listings and details across 52 verified storefronts (`us`, `uk`, `de`, `fr`, `es`, `it`, `nl`, `pl`, `se`, `eur`, `euqs`, `roe`, `ae`, `sa`, `mena`, `ar`, `mx`, `br`, `cl`, `co`, `ec`, `pe`, `jp`, `kr`, `au`, `nz`, `ph`, `sg`, `my`, `th`, `vn`, `id`, `tw`, `hk`, `in`, `tr`, `za`, `il`, `jo`, `ma`, `ca`, and more); one storefront per run.

- **Keyword search:** `query`, `keyword`, or `keywords`.
- **Category listing:** `categoryUrl`, `categoryUrls`, `catId`, `categorySlug`, or `bucket`.
- **Product detail:** `productUrl`, `productUrls`, `goodsId`, or `goodsIds` (single or batch).
- **Categories / Trending:** `mode: "categories"` (category tree) or `mode: "trending"`.
- **Filters:** server-side `color`, `size`, `refine`, `sort`, `minPrice`, and `maxPrice`.
- **Incremental monitoring:** `incrementalMode` (`emitChanged` or `newOnly`) saves snapshots in Key-Value Store and emits only new, changed, or expired rows (`changeType`, `previousValue`).
- **Detail enrichment & extras:** `enrichDetails` enriches up to 3 listings at no extra row charge. `expandColors` adds billed color rows sharing `maxResults`; `includeReviews` is kept for compatibility (currently 0 rows, $0).

### What data can you extract from SHEIN?

The dataset is a union of three row types, `product`, `category`, and `review`; there is no suggest row type (`forceSuggest` is only a query flag). Product rows may add conditional fields such as `sizeAttrs`, `modelsInfo`, `colorLabel`, and `expandedFrom`; category rows hold category-tree fields only; review rows are reserved for `includeReviews` and are currently not produced.

#### Product rows

Detail fields need an available product page; unenriched listings may have fewer.

| Field | Description | Example |
| --- | --- | --- |
| `rowType` | Row category for products | `product` |
| `type` | Listing or detail subtype | `productDetail` |
| `id` | Stable product identifier | `414286470` |
| `goodsId` | SHEIN goods identifier | `414286470` |
| `goodsSn` | Product series code | `sz25042590866423837` |
| `title` | Product name | `Linen blend dress` |
| `url` | Product page address | `https://us.shein.com/Dress-p-414286470.html` |
| `region` | Selected storefront | `us` |
| `currency` | Price currency | `USD` |
| `salePrice` | Current local-currency price | `12.49` |
| `retailPrice` | Local-currency list price | `18.99` |
| `discountPercent` | Discount off list price | `34` |
| `usdSalePrice` | USD amount when supplied | `12.49` |
| `usdRetailPrice` | USD list price when supplied | `18.99` |
| `image` | Main product image address | `https://img.ltwebstatic.com/example.jpg` |
| `images` | Available image gallery | `[]` |
| `skuList` | Size-level SKU options | `[{"skuCode":"EXAMPLE-M","size":"M"}]` |
| `skuCount` | Options found before truncation | `4` |
| `colors` | Related color IDs and labels | `[{"goodsId":"12345678","attrValue":"Blue"}]` |
| `stock` | Source availability value, not a verified inventory count | `null` |
| `availability` | Page availability label | `InStock` |
| `inStock` | Whether the page shows in stock | `true` |
| `soldOut` | Whether the listing shows sold out | `false` |
| `seller` | Seller name on the page | `SHEIN` |
| `sellerId` | Seller account identifier, when available | `123456` |
| `storeCode` | Store identifier | `1234567` |
| `storeProductsNum` | Active listing count reported for the store | `420` |
| `storeLogo` | Store logo URL, when available | `https://img.ltwebstatic.com/logo.png` |
| `mallCode` | Mall identifier | `1` |
| `ratingValue` | Average published rating | `4.8` |
| `ratingCount` | Published aggregate rating or review count | `120` |
| `reviewCount` | Review samples found on the product page, not the overall total | `null` |
| `enriched` | Whether details were added | `true` |
| `changeType` | Incremental monitoring status (`new`, `changed`, `unchanged`, `expired`) | `changed` |
| `previousValue` | Prior tracked field values when `changeType` is `changed` or `expired` | `{"salePrice":14.99}` |
| `scrapedAt` | Collection timestamp | `2026-10-24T08:00:00+00:00` |

`goodsId` identifies a product; `skuList[].skuCode` identifies a size option. `priceLocal` and `priceUsd` remain compatibility aliases; prefer `salePrice` and `usdSalePrice`.

#### Category rows

| Field | Description | Example |
| --- | --- | --- |
| `rowType` | Row category | `category` |
| `id` | Stable category identifier | `women` |
| `name` | Category display name | `Women` |
| `bucket` | Category grouping | `clothing` |
| `level` | Parent or child level | `1` |
| `parentId` | Parent identifier on child rows | `women` |
| `catId` | SHEIN category identifier | `2223` |
| `categorySlug` | Category address slug | `Women-Tops` |
| `categoryUrl` | Category address, when available | `null` |
| `childCount` | Children in the static storefront taxonomy, not live product totals | `5` |

Level-1 parent rows leave `catId` and `categorySlug` unset so they do not duplicate child rows.

#### Review rows

SHEIN product pages currently carry only a review total, not review texts, so `includeReviews` returns **0 review rows and nothing is charged for reviews**. The input stays so existing tasks and API calls keep working.

### How to scrape SHEIN

1. Open SHEIN Scraper in Apify Console.
2. Fill one target field and pick a `region` (default `us`).
3. Set `maxResults` to `3` for a small first run.
4. Click **Start**.
5. Download the dataset or read it via the API.

Empty input runs a billed three-row US sample search for `dress`. With `mode: "auto"`, the filled target picks the mode; on conflict, URLs beat IDs, then category shortcuts, then keywords. `INPUT_REPORT` records ignored fields.

#### Keyword search

Fill `query`, `keyword`, or `keywords`. `keyword` overrides `query` and runs before `keywords`. Each keyword has its own row limit; repeated products are deduplicated.

#### Category listing

Use a current `categoryUrl`, a known `catId`, or a shortcut such as `bucket: "sale"`. Category IDs and promotional destinations can differ by region.

#### Product detail

Use `goodsId`, `goodsIds`, `productUrl`, or `productUrls` (or relative paths containing `-p-<number>.html`) for single or batch product details. Each product returns one row, not one per size.

#### Categories

Set `mode: "categories"`; no target is needed. An optional `bucket` narrows the tree. Normal row limits apply.

#### Trending products

Set `mode: "trending"` for products currently trending on the storefront; `catId` or `bucket` can narrow it. If the trending window returns nothing, `RUN_SUMMARY` records `vendorEmpty: true` and a `vendorEmptyReason`; the start fee still applies and zero rows are billed.

### What you can do with it

- Compare sale and retail prices to calculate each product’s markdown.
- Sort by USD sale price to compare products in one currency.
- Sort by review count to find products with more customer feedback.

### Why use this SHEIN scraper?

- **Pay for delivered rows.** Failed page attempts are not dataset rows.
- **Keep available results.** A run that reaches its timeout delivers the rows collected so far and gives you a cursor to continue.
- **Understand failures.** Transient network drops are retried once automatically. `ERROR_SUMMARY` holds failure details and `retryable` (`true` for transient network or timeout errors, `false` for site blocks or invalid input); `RUN_SUMMARY` holds warnings and partial results.
- **Preserve missing values.** Unavailable titles or prices are not invented.
- **Batch searches.** Collect several keywords in one run and schedule repeat price checks.
- **No proxy setup.** There is no proxy input or proxy switch; network routing is managed automatically.

## 中文说明

每条是按“搜索词”查询的 SHEIN 公开搜索结果中的一件商品。选择“SHEIN 国家站”和“排序方式”，比较本币及 USD 的售价、原价和评价数。

你会得到一份文件，每条是 SHEIN 公开关键词搜索结果中的一件商品，可比较所选国家站内匹配的款式。

商品标题、类别和链接方便识别及查看商品。你可以比较以站点本币和 USD 显示的售价及原价，计算降幅。评价数显示顾客反馈的数量。搜索结果中未显示的信息会留空。

覆盖表单中的 12 个国家站：美国、英国、德国、法国、墨西哥、巴西、澳大利亚、阿联酋、日本、新加坡、印度和菲律宾。

- **商品与链接**：可按商品标题和类别识别匹配款式，并打开其 SHEIN 商品页面。
- **价格与降价**：包含本币及 USD 的售价和原价，方便比较不同商品及国家站的降幅。
- **顾客反馈**：可比较评价数，了解每件商品收到多少顾客反馈。

**用法**

- 比较售价和原价，计算各商品的降幅。
- 按 USD 售价排序，用同一币种比较商品。
- 按评价数排序，查找顾客反馈更多的商品。

**限制**

- 仅覆盖表单中 12 个国家站的关键词搜索；国家留空则选择“美国”。
- 不含分类页面订单、货号和尺码表、会员专享优惠券价格，以及私人电话或邮箱。
- 可订购 1 到 100,000 条，但匹配条数可能更少，也不会代购。
- 价格随国家站和促销活动变化，未显示的信息会留空。

## Input parameters

All 37 parameters of the Apify Actor `lentic_clockss/shein-scraper` (from its input schema).

| Parameter | Title | Type | Default / allowed | What it does |
|---|---|---|---|---|
| `mode` | Mode | string | default `"auto"`; one of `auto`, `keywordSearch`, `categorySearch`, `productDetail`, `categories`, `trending` | Choose keyword search, category listings, product details, the category tree, or trending products. Auto selects a mode from the target fields you fill. |
| `query` | Search query | string | — | Search phrase, such as linen dress. Ignored when keyword or keywords is filled. |
| `keywords` | Keywords (batch) | array | — | Search phrases to collect in one run; each has its own maxResults limit. If keyword is also set, it runs first. |
| `keyword` | Keyword (alias) | string | — | Alternative to query for one search phrase. Takes precedence over query when set. |
| `productUrl` | Product URL | string | — | SHEIN HTTPS product page containing -p- .html, or a relative product path. Use a current product URL for the chosen region. |
| `productUrls` | Product URLs (batch) | array | — | Batch list of SHEIN HTTPS product pages containing -p- .html. Each product URL is collected as one input up to maxResults. |
| `goodsId` | Goods ID | string | — | Numeric SHEIN product identifier, also found after -p- in a product URL. |
| `goodsIds` | Goods IDs (batch) | array | — | Batch list of numeric SHEIN goods IDs to collect in one productDetail run. |
| `categoryUrl` | Category URL | string | — | SHEIN HTTPS category or promotion URL, or a relative path. Use a current address from the selected storefront. |
| `categoryUrls` | Category URLs (batch) | array | — | Batch list of SHEIN HTTPS category URLs to collect in one run. |
| `catId` | Category ID | string | — | Numeric SHEIN category identifier, such as 2223. Category IDs can differ by region or change over time. |
| `categorySlug` | Category slug | string | — | Category address slug, such as Women-Tops. Pair it with catId or choose a known bucket. |
| `bucket` | Vertical bucket | string | — | Category shortcut such as women, men, kids, shoes, beauty, sale, new, or just-for-you. In categories mode, it narrows the category tree. |
| `region` | Region subdomain | string | — | SHEIN storefront code across 52 supported markets (e.g. us, uk, de, fr, eur, euqs, roe, ae, sa, mena, ar, jp, au, mx, br, ph, in). Defaults to the US storefront when omitted. |
| `browseCountry` | Browse country (alias) | string | — | Country alias that overrides region when set. For example, US selects us, GB selects uk, and PH selects ph. |
| `currency` | Currency hint | string | — | Optional currency hint, such as USD, PHP, or EUR. Availability depends on the selected storefront. |
| `maxResults` | Max results per input | integer | default `70`; 1–500 | Maximum delivered and billed rows per keyword; category, product, and category-tree requests each count as one input. Default 70; larger requests continue in parts of up to 70, within the run cost limit and the Free-plan cap of 200 rows per run. |
| `sort` | Sort | string | one of ``, `recommend`, `sales`, `price_asc`, `price_desc`, `newest`, `discount` | Listing order: recommended, sales, ascending price, descending price, or newest. An empty value uses the site order. |
| `minPrice` | Min price | number | 0–… | Minimum listing price in the selected local currency. Must not exceed maxPrice. |
| `maxPrice` | Max price | number | 0–… | Maximum listing price in the selected local currency. Must not be below minPrice. |
| `color` | Color filter | string | — | Optional server-side color filter (e.g. Black, White, Blue, Red, Pink, Green, Beige, Brown, Grey, Purple, Yellow, Orange, Multicolor) or SHEIN filter token (e.g. 27_112). |
| `size` | Size filter | string | — | Optional server-side size filter (e.g. XXS, XS, S, M, L, XL, XXL, One Size) or SHEIN filter token. |
| `refine` | Additional filters | string | — | Optional raw SHEIN filter expression (e.g. 27_112 for Black), appended to server-side color and size filters. |
| `enrichDetails` | Add product details | boolean | default `true` | Add available product details, such as sizes, images, and USD prices, to listing rows. Enabled by default; enrichment updates existing rows without a separate row charge. |
| `enrichLimit` | Detail enrichment limit | integer | default `3`; 0–50 | Maximum listing rows to enrich, from 0 to 50. Defaults to 3; unavailable details remain missing. |
| `includeReviews` | Include reviews | boolean | default `false` | SHEIN product pages currently carry no review texts, so this returns 0 review rows today and nothing is charged for them. If review texts come back, each review is its own billed row. Kept so existing tasks keep working. Off by default. |
| `expandColors` | Expand colors | boolean | default `false` | Add color-product rows from available variants when room remains within maxResults. Off by default; each added row is billed, and its details may be reused from the parent product. |
| `page` | Start page | integer | default `1`; 1–100 | Starting listing page, from 1 to 100. Later pages may be unavailable or return fewer products. |
| `maxPages` | Max pages | integer | default `1`; 1–50 | Legacy page-count setting. It is not a reliable stopping limit for Actor runs; use maxResults and Maximum cost per run to bound collection. |
| `pageRetry` | Page retry | integer | default `1`; 1–5 | Page retry setting, from 1 to 5, for unavailable or empty listing pages. A retry does not guarantee additional rows. |
| `forceSuggest` | Alternate search option | boolean | default `false` | Request an alternate SHEIN search option on listing pages after the first. Leave off unless needed for your search. |
| `incrementalMode` | Incremental monitoring mode | string | default `"off"`; one of `off`, `emitChanged`, `newOnly` | Compare collected rows against a saved snapshot in Apify Key-Value Store: off emits every row; emitChanged emits only new or price/stock-changed rows; newOnly emits only newly seen products. Emitted rows include changeType and previousValue. |
| `stateKey` | Incremental state key | string | — | Optional name for the saved monitoring snapshot (e.g. us-linen-dresses). Leave empty to derive a deterministic key from mode, region, and query/category/product target. |
| `emitUnchanged` | Also emit unchanged rows | boolean | default `false` | When incremental monitoring is active, keep unchanged rows in the dataset tagged with changeType='unchanged' instead of filtering them out. |
| `emitExpired` | Emit disappeared items as expired | boolean | default `false` | When incremental monitoring is active, emit items present in the previous snapshot that disappeared from the current run with changeType='expired' and previousValue. |
| `workerBaseUrl` | Developer testing | string | — | Leave empty. Used only by the developer for testing. |
| `cursor` | Continue from cursor | string | — | Continue a run that stopped at its time limit or was aborted gracefully: paste RUN_SUMMARY.nextCursor from that run and keep the rest of the input the same. A cursor works once and is valid for 6 hours. Usually leave empty. |

### Example input

**Example input**

```json
{
  "query": "linen dress",
  "region": "us",
  "maxResults": 3
}
```

**Example input**

```json
{
  "bucket": "sale",
  "region": "us",
  "maxResults": 3
}
```

**Example input**

```json
{
  "goodsId": "414286470",
  "region": "us",
  "maxResults": 1
}
```

## Output fields

| Field | Type | Title | Description |
|---|---|---|---|
| `rowType` | string |  | Row category: product for listing and detail rows, category for category-tree rows, or review for one review sample (includeReviews; currently not produced because SHEIN product pages carry no review texts). Each row is billed once; SKU options and colors are embedded lists. |
| `type` | string \| null |  | Product subtype: product for a listing, productDetail for details, or category for a category-tree entry. |
| `source` | string \| null |  | Source label, shein, for combining datasets from different sites. |
| `host` | string \| null |  | Regional storefront associated with the row, such as us.shein.com. |
| `productUrl` | string \| null |  | Compatibility alias of url on product rows. Use url in new integrations. |
| `priceText` | string \| null |  | Price text displayed by the source, such as $12.49. Its formatting can differ from the numeric price field. |
| `soldLabel` | string \| null |  | Sales badge text shown on a listing, such as 1k+ sold. |
| `colorCount` | integer \| null |  | Number of color options found before any color-list truncation. Listings may provide only a displayed count. |
| `ratingValue` | number \| string \| null |  | Published average product rating, when available. |
| `ratingCount` | integer \| string \| null |  | Published aggregate rating or review count, when available. This is distinct from the optional review sample count. |
| `brand` | string \| null |  | Product brand shown by SHEIN. It is separate from the platform legal entity in org. |
| `category` | string \| null |  | Category name on a product row. Category-tree rows use name, catId, and categorySlug instead. |
| `page` | integer \| null |  | Listing page on which the product was found. |
| `position` | integer \| null |  | Product position within the returned listing page, starting at 1. |
| `goodsSn` | string \| null |  | SHEIN product-series code. It differs from goodsId and from size-level skuList[].skuCode values. |
| `productRelationId` | string \| null |  | Style-group identifier that can link color variants. |
| `images` | array |  | Available product image addresses, limited to 40 entries. |
| `imageCount` | integer \| null |  | Number of product images found before the 40-entry gallery limit. |
| `catId` | string \| integer \| null |  | SHEIN category identifier. On product rows it identifies the product category; on category rows it identifies the category entry. |
| `cateName` | string \| null |  | Product category name supplied on a detail page. |
| `stock` | integer \| number \| string \| null |  | Source availability value; it is not a verified inventory count. Do not interpret 0 as confirmed out of stock. |
| `isOnSale` | boolean \| integer \| string \| null |  | Source sale-status value, when available. |
| `retailPrice` | number \| string \| null |  | Local-currency list price before discounts, when available. |
| `usdSalePrice` | number \| string \| null |  | USD sale-price amount supplied by SHEIN, when available. |
| `usdRetailPrice` | number \| string \| null |  | USD list-price amount supplied by SHEIN, when available. |
| `priceLocal` | number \| string \| null |  | Compatibility alias of salePrice on detail rows. Use salePrice in new integrations. |
| `priceUsd` | number \| string \| null |  | Compatibility alias of usdSalePrice on detail rows. Use usdSalePrice in new integrations. |
| `mallInfo` | object \| null |  | Additional source price and shop information. Its structure can vary by product. |
| `colors` | array |  | Color options with goodsId and attrValue, limited to 50 entries. Each identifier refers to a related color product. |
| `skuList` | array |  | Size-level options with skuCode, stock, price, usdPrice, size, and skuSaleAttr, limited to 50 entries. A size SKU is not the product goodsId. |
| `skuCount` | integer \| null |  | Number of SKU options found before the 50-entry limit. |
| `sizeAttrs` | array |  | Available size attributes, limited to 50 entries. |
| `sizeAttrsCount` | integer \| null |  | Number of size attributes found before the 50-entry limit. |
| `modelsInfo` | object \| array \| null |  | Available model or material information. Structure varies by product. |
| `productDescriptionInfo` | object \| array \| null |  | Available product description or material information. Structure varies by product. |
| `reviewCount` | integer \| null |  | Number of review samples found on the product page, not the overall review total; ratingCount holds the published aggregate when available. Null when the page has no review module. |
| `reviewId` | string \| null |  | Review rows: SHEIN review identifier, when supplied. |
| `content` | string \| null |  | Review rows: review text. |
| `rating` | number \| string \| null |  | Review rows: star rating given by the reviewer. |
| `user` | string \| null |  | Review rows: reviewer display name as shown on the page. |
| `sku` | string \| object \| null |  | Review rows: purchased option, when supplied. |
| `reviewIndex` | integer \| null |  | Review rows: position of the sample on the product page, from 1. |
| `platformProfile` | object \| null |  | Date and verification details for platform contact information. This does not establish product-seller contacts. |
| `enriched` | boolean \| null |  | True when available product details were added to a listing row. |
| `pdp` | object \| null |  | Additional product detail fields attached to an enriched listing row, such as prices, SKU options, images, and review samples. |
| `colorLabel` | string \| null |  | Color label on an additional row produced by expandColors. |
| `expandedFrom` | string \| null |  | Parent goodsId for an additional color-product row. Other details may be reused from that parent. |
| `pageDataBridge` | boolean \| null |  | Whether additional listing-page data was available for this row. |
| `name` | string \| null |  | Category display name. |
| `bucket` | string \| null |  | Category grouping, such as clothing, kids, shoes, home, or beauty. |
| `level` | integer \| null |  | Category-tree depth: 1 for a parent category, 2 for a child category. |
| `categorySlug` | string \| null |  | Category address slug. |
| `pathPattern` | string \| null |  | Category address pattern, such as Women-Dresses-c-12472.html. |
| `categoryUrl` | string \| null |  | Category address, either absolute or relative, when available. |
| `promoPaths` | array |  | Promotional addresses associated with a parent category. |
| `childCount` | integer \| null |  | Number of child categories under a parent category. |
| `parentId` | string \| null |  | Identifier of the parent category for a child row. |
| `availability` | string \| null |  | Product rows only: availability label derived from the upstream stock check, such as in_stock or sold_out. Null when the stock check is unavailable. |
| `inStock` | boolean \| null |  | Product rows only: true when at least one option is reported in stock. Null when the upstream stock check is unavailable, not false. |
| `soldOut` | boolean \| null |  | Product rows only: true when SHEIN reports the product as sold out. Null when the upstream stock check is unavailable. |
| `seller` | string \| null |  | Product rows only: store or seller name shown for the product, when available. It is not a seller contact. |
| `storeCode` | string \| null |  | Product rows only: SHEIN store code for the selling store, when available. |
| `sellerId` | string \| null |  | Product rows only: SHEIN seller account identifier, when available. |
| `storeProductsNum` | integer \| null |  | Product rows only: total active listings reported for the selling store, when available. |
| `storeLogo` | string \| null |  | Product rows only: selling store logo URL, when available. |
| `mallCode` | string \| null |  | Product rows only: SHEIN mall (fulfilment channel) code, when available. |
| `changeType` | string \| null |  | Incremental monitoring change classification when incrementalMode is enabled. |
| `previousValue` | object \| null |  | Previous tracked field values for changed or expired rows when incrementalMode is enabled. |
| `discountPercent` | number \| integer \| null |  | Product rows only: discount from list price to sale price in percent, as reported by SHEIN or derived from the two prices. Null when either price is missing. |
| `goodsId` | string \| null |  |  |
| `id` | string |  |  |
| `title` | string \| null |  |  |
| `price` | number \| string \| null |  |  |
| `salePrice` | number \| string \| null |  |  |
| `currency` | string \| null |  |  |
| `region` | string \| null |  |  |
| `url` | string \| null |  |  |
| `image` | string \| null |  |  |
| `mode` | string \| null |  |  |
| `sourceSurface` | string \| null |  |  |
| `scrapedAt` | string \| null |  |  |
| `phones` | array |  | Platform customer-service phone entries with value, type, context, and label. These are not product-seller phone numbers. |
| `emails` | array |  | Platform contact email entries with value, type, and context. These are not product-seller email addresses. |
| `address` | object \| null |  | Platform registered or legal address, when available. It does not identify an individual product seller. |
| `geo` | object |  | Geographic coordinates, when available. Product-location coordinates are not provided. |
| `person` | object \| null |  | Business contact person, when available. Product-seller contact names are not provided. |
| `org` | object \| null |  | Platform legal entity with name, role, and jurisdiction, when available. |
| `web` | object |  | Official platform website and social links, when available. |
| `leadSource` | string \| null |  | Source category for platform contact information, such as contact pages. |
| `leadReveal` | string \| null |  | Whether platform contact information was publicly visible. |
| `leadAbsences` | object |  | Reasons contact fields are missing. Each reason is a not_verified code with an English note from the 2026-08-30 research. |
| `productLeadNote` | string \| null |  | Explanation of why product-seller contact details are absent. |

## Sample preview

All 2 rows of the free sample, one column per line; personal contact columns removed and emails masked. [Full sample CSV](https://shop.opendata.best/samples/shein-price-list.csv)

| Column | Row 1 | Row 2 |
|---|---|---|
| `title` | Ceramic pour-over kettle 1.0L | Banneton proofing basket 9 inch |
| `goodsId` | 10481234 | 20489901 |
| `url` | https://www.shein.com/ip/10481234 | https://www.shein.com/ip/20489901 |
| `productUrl` | https://www.shein.com/ip/10481234 | https://www.shein.com/ip/20489901 |
| `salePrice` | $29.99 | $18.50 |
| `currency` | USD | USD |
| `reviewCount` | 128 | 76 |
| `catId` | 10481234 | 20489901 |
| `id` | 10481234 | 20489901 |
| `productRelationId` | 10481234 | 20489901 |

Details not displayed stay empty; prices reflect the country site and promotions at collection time.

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
Use the OpenData MCP server to collect SHEIN Products data. Request: Search words: linen dress. Return up to 20 rows (one row per entity) as a table with these columns: title, goodsId, url, productUrl, salePrice, currency, reviewCount, catId, id, productRelationId. Tell me how many rows were delivered and what they cost before showing them.
```

**Prompt to analyse the CSV**

```text
I attached a CSV export of SHEIN Products (10 columns, one row per entity). Compare sale and retail prices to calculate each product’s markdown. Sort by USD sale price to compare products in one currency. Sort by review count to find products with more customer feedback. Use only the values in the file and point out empty columns instead of guessing. Note: Details not displayed stay empty; prices reflect the country site and promotions at collection time.
```

## n8n, Clay and Make

All three run `lentic_clockss/shein-scraper` with your Apify token; cap spending with `maxTotalChargeUsd`.

**Apify API**

```bash
curl -X POST "https://api.apify.com/v2/acts/lentic_clockss~shein-scraper/run-sync-get-dataset-items?maxTotalChargeUsd=1" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"query": "linen dress", "region": "us", "maxResults": 3}'
```

**n8n**: Apify node ([integration docs](https://docs.apify.com/platform/integrations/n8n)) → *Run an Actor and get dataset* → Actor `lentic_clockss/shein-scraper` → paste the example input. Or the [n8n-nodes-opendata-actors](https://github.com/kaneliu120/n8n-nodes-opendata-actors) community node with *Max Total Charge (USD)* (`maxTotalChargeUsd`, default $1).

**Clay**: *Run Apify Actor* ([Clay × Apify](https://www.clay.com/integrations/data-provider/apify)); replace the `{{…}}` placeholder with a column reference.

```json
{
  "actorId": "lentic_clockss/shein-scraper",
  "input": {
    "query": "{{Search query}}",
    "region": "us",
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

### How much does it cost to scrape SHEIN?

Pricing is pay per event: $0.005 per start event plus delivered rows. Starts bill one event per GB of memory (minimum one), so the default **512 MB** is one event. Platform usage is included.

| Apify plan | Start event | Price per row | Price per 1,000 rows |
| --- | --- | --- | --- |
| Free | $0.005 | $0.003 | $3.00 |
| Starter | $0.005 | $0.0027 | $2.70 |
| Scale | $0.005 | $0.0024 | $2.40 |
| Business | $0.005 | $0.0021 | $2.10 |
| Platinum | $0.005 | $0.0021 | $2.10 |
| Diamond | $0.005 | $0.0021 | $2.10 |

`maxResults` applies to each keyword; a category, product, trending, or category-tree request counts as one input. The default is 70. Larger requests are collected in parts of up to 70, subject to available results. The Free plan is capped at 200 rows per run and 10 runs of this Actor. Paid plans remove that run-count restriction, not row charges.

The whole run stops at the **Maximum cost per run** you set (`maxTotalChargeUsd` in the API). Color-product rows share the row limit and price. Detail enrichment and `includeReviews` add no row charges.

Example: two keywords delivering three distinct rows each give six rows. On the Free plan, one start at 512 MB costs $0.005 + 6 × $0.003 = **$0.023**.

- The Apify Free plan includes **$5.00** in monthly usage credit (about **1,666 rows** at `$0.003` per row across Free-plan runs capped at 200 rows per run).

### Limitations

- Only keyword searches across the 12 country sites in the form are covered; leaving the country empty selects United States.
- Category-page orders, stock-code and size charts, member-only coupon prices and private phone numbers or emails are excluded.
- You can order 1 to 100,000 rows, but fewer may match, and no purchases are placed for you.
- Prices change with the country site and promotions, and details not displayed stay empty.

- No checkout, orders, private accounts, or review texts (SHEIN product pages currently omit them).
- Not every product or category exists in every region; unknown region codes are rejected.
- Category mappings and sample IDs can become stale; use current category URLs.
- Detail galleries contain up to 40 images; SKU, color, and size-attribute lists are capped at 50.
- Contact fields describe the platform, not individual product sellers.
- `www.shein.com` and `us.shein.com` publish `robots.txt` rules covering some search and parameter paths.
- A plain (not graceful) abort stops the run immediately and delivers nothing.

## FAQ

**What information is in the SHEIN price list file?**

Each row describes a product shown in search results, with its title, category and product links. You can compare sale and retail prices in both local currency and USD to assess markdowns. Review counts show how much feedback each product has. Details not shown in the search results stay empty.

**How do I pick the SHEIN country site and sort order for an export?**

A search keyword is required, for example linen dress. You can choose the SHEIN country site and an order of results: SHEIN's own order, Most popular, Newest first, Lowest price first, Highest price first or Biggest discount first; orders by category page are not offered. Left empty, the country site is United States, and only the 12 country sites in the list are offered.

**Does the SHEIN file include member prices or size charts?**

Member prices that need a coupon login are not included. Rows describe products in search results without stock codes or size details. Prices move with the regional site and with promotional campaigns. Private phone numbers and emails are never collected. You choose a whole number of rows from 1 to 100,000, and fewer may match.

**Can I compare SHEIN retail and sale prices in USD and local currency?**

Yes. Every row carries sale and retail prices in local currency and USD, so you can work out the markdown per item and compare markets in one currency. Order the same search for each market you follow, for example linen dress on the country site United States, and compare the files on title and price.

**How long until my SHEIN price file is delivered?**

Most SHEIN orders arrive within 24–48 hours of payment and all within 72 hours. Products shown in search results are collected after you pay, so prices and campaign discounts are those live on SHEIN at that time. If fewer products match than you paid for, the amount for the missing rows is credited to your account balance automatically.

**Is it legal to scrape SHEIN?**

This Actor collects public data and is not affiliated with SHEIN. You are responsible for complying with applicable terms and data-protection law.

**Why did my run end as ABORTED?**

Timeouts end SUCCEEDED with partial results and a cursor. ABORTED means a plain abort; use Abort gracefully to keep collected rows.

**How many results can I get?**

Set maxResults from 1 to 500 per input, subject to cost caps, Free-plan limits, deduplication, and available products.

**Why are some fields empty?**

Listings carry fewer details than product pages, and fields vary by region. Enrichment adds available fields without inventing missing ones.

**Why do `leadAbsences` use English codes?**

leadAbsences and productLeadNote use not_verified (...) codes reflecting 2026-08-30 storefront research; filter on the code before the parenthesis.

**Can I collect reviews?**

Not currently: SHEIN product pages omit review texts, so includeReviews returns 0 review rows ($0) and reviewCount stays null ; use ratingCount for the published total.

**Does stock mean exact inventory?**

No. stock preserves a raw source value; inStock and soldOut reflect the page label when present.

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
- [Instacart Grocery | US CA Store Prices & Stock](instacart-com.md)
- [Lazada Search Results | Prices, Discounts & Sellers](lazada-com.md)
- [Mercado Libre Listings | LatAm Multi-Site Prices & Links](mercadolibre-com.md)
- [Mercari Japan Listings | Secondhand & New Item Prices](mercari-com.md)
- [OLX Brazil Classified Ads | Prices, Cities & Categories](olx-com-br.md)
- [Rakuten Ichiba Listings | Japan Shop Prices & Reviews](rakuten-com.md)
- [Shopee Products | Prices, Sold Counts & Star Ratings](shopee-com.md)
- [Target Products | Prices, Ratings & Reviews](target-com.md)
- [Temu products | price and sold](temu-com.md)
- [TikTok Shop Products | Global Prices, Sales & Shops](tiktok-shop-com.md)
- [Walmart Product Cards | Price, Brand & Seller](walmart-com.md)
- [Watsons Products | PH HK TW TH Prices & Brands](watsons-com.md)

_Generated 2026-11-30 from the live shop catalog, the Actor schemas and README, and the channel configs. Every link returned HTTP 200 when generated._
