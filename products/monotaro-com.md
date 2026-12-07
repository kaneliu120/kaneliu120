# MonotaRO Catalog Products | Yen Prices, Brands & Specs

**MonotaRO 目录商品｜日元价格、品牌与规格**

B2B & suppliers / B2B 与供应商 · Source: monotaro.com · Full web page: [https://kaneliu120.github.io/datasets/monotaro-com/](https://kaneliu120.github.io/datasets/monotaro-com/)

This page offers a spreadsheet of MonotaRO Japan industrial supply listings, bolts, safety shoes, bearings and more, with yen prices, MonotaRO numbers and specs for the search you enter.

| | |
|---|---|
| Coverage | MonotaRO industrial MRO products, SKUs, public prices, categories, brands and reviews, one row per entity. |
| Collection modes | Auto (infer from the fields you fill) (`auto`), Keyword search (`search`), Category listing (`category`), Brand listing (`brand`), Product group (`group`), Single SKU (`sku`), Reviews and summary (`review`), Category index (`categories`), Catalog browse (`catalog`), Delivery companies (`delivery-companies`), Promotions (`promos`), Corporate leads (`corporate-leads`) |
| Row contract | 1 row = 1 entity. Each row is one public MonotaRO Japan catalog product, with prices and details to compare industrial supplies. |
| Output fields | 143 documented; free sample has 10 columns |
| Order size | 1–20,000 rows per shop order (default 200) |

## Where to get it

| Channel | Link |
|---|---|
| OpenData Shop | [Order as CSV or Excel (English product page)](https://shop.opendata.best/products/monotaro-mro) |
| OpenData Shop | [中文商品页](https://shop.opendata.best/products/monotaro-mro?lang=zh) |
| Free sample | [Online sample preview](https://shop.opendata.best/samples/monotaro-mro) |
| Free sample | [Download the sample CSV (no login)](https://shop.opendata.best/samples/monotaro-mro.csv) |
| Claude | [Connect Claude to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-claude) |
| Gemini | [Connect Gemini CLI to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-gemini) |
| MCP gateway | [OpenAPI description of this source's MCP tool](https://ai.opendata.best/s/monotaro-com/openapi.json) |
| Apify Store | [Apify Actor monotaro-scraper](https://apify.com/lentic_clockss/monotaro-scraper) |
| x402 (USDC on Base) | [OpenAPI description, pay per row without an account](https://x402.opendata.best/s/monotaro-com/openapi.json) |
| RapidAPI | [RapidAPI listing (kaneliu10 team)](https://rapidapi.com/kaneliu10/api/monotaro-japan-industrial-mro-catalog) |
| API.market | [API.market listing](https://api.market/store/opendata-best/monotaro-mro) |
| APIHub.io gateway | [OpenAPI 3.0 description of the APIHub.io gateway](https://ah-monotaro-com.opendata.best/s/monotaro-com/openapi.json) |
| n8n | [n8n-nodes-opendata-actors (OpenData Catalog node, source monotaro-com)](https://www.npmjs.com/package/n8n-nodes-opendata-actors) |
| Wiki | [Encyclopedia article for this Actor / Worker](https://kaneliu120.github.io/wiki/actors/monotaro-com/) |
| Wiki | [Directory of all public Apify Actors and Workers](https://kaneliu120.github.io/wiki/apify-actors/) |
| Hugging Face | [Sample CSV on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/samples/monotaro-mro.csv) |
| Hugging Face | [Product documentation on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/products/monotaro-com.md) |
| Web page | [https://kaneliu120.github.io/datasets/monotaro-com/](https://kaneliu120.github.io/datasets/monotaro-com/) |

MCP endpoint for this source: `https://ai.opendata.best/s/monotaro-com/mcp` · all sources: `https://ai.opendata.best/mcp` (MCP clients only).

API.market native MCP endpoint: `https://api.market/api/mcp/opendata-best/monotaro-mro` (API.market key required).

x402 pay-per-call endpoint: `https://x402.opendata.best/s/monotaro-com/v1/search` (402 quote, USDC on Base).

## Overview

You get a file with one row per catalog product, read from public MonotaRO Japan search results.

You can compare product names, brands and specifications, with product and MonotaRO reference numbers and links. You get public prices in yen before and including tax, plus whether the item can be ordered. You can compare average review ratings and review counts for products with similar specifications.

Coverage is public industrial supply listings on MonotaRO Japan.

### What the file contains

- **Products and specifications.** You can compare product names, brands and specifications, with product and MonotaRO reference numbers and links.
- **Prices and ordering.** You get public prices in yen before and including tax, plus whether the item can be ordered.
- **Customer feedback.** You can compare average review ratings and review counts for products with similar specifications.

### What does MonotaRO Scraper do?

MonotaRO Scraper collects public data from `www.monotaro.com` for procurement research, price comparisons and catalog enrichment. It covers Japan, not overseas MonotaRO catalogs.

- **Product modes:** `search`, `category`, `brand`, `group`, `sku` and `catalog` return product or SKU rows.
- **Reviews:** `review` returns a summary and individual reviews where available.
- **Directories:** `categories`, `delivery-companies`, `promos` and `corporate-leads` return the corresponding rows.
- **Optional details:** `enrichDetails` adds group details to listings; `expandVariants` adds separate SKU rows when available. Both are off by default; each extra SKU row is billed like any other row.

### What data can you extract from MonotaRO?

Each row has a string `id`, a `rowType` and `scrapedAt`. The examples below illustrate field formats, not current prices or offers.

#### Product rows (`product`)

| Field | Description | Example |
| --- | --- | --- |
| `productCode` | Product group identifier | `10127` |
| `productName` | Product name | `作業用手袋` |
| `brandName` | Displayed brand | `モノタロウ` |
| `salesPrice` | Guest price excluding tax, in yen | `399` |
| `taxPrice` | Guest price including tax, in yen | `438` |
| `itemCount` | Source SKU count for the group | `4` |
| `url` | Product page | `https://www.monotaro.com/g/00010127/` |

#### SKU rows (`item`)

| Field | Description | Example |
| --- | --- | --- |
| `monotaroNo` | Ordering code for one SKU | `02621418` |
| `parentProductId` | Parent identifier on expanded variants | `10127` |
| `specs` | Specifications when supplied | `{}` |

#### Review summary rows (`review-summary`)

| Field | Description | Example |
| --- | --- | --- |
| `avgReviewRank` | Average rating when shown | `4.5` |
| `reviewCount` | Published review count | `120` |

#### Review rows (`review`)

| Field | Description | Example |
| --- | --- | --- |
| `reviewId` | Individual review identifier | `1887877` |
| `rating` | Rating on a zero-to-five scale | `4` |
| `body` | Published review text | `使いやすいです。` |

#### Directories and company information

| Row type | Key fields | Content |
| --- | --- | --- |
| `taxonomy` | `categoryCount`, `brandCount` | Directory summary |
| `category` | `categoryId`, `name` | Category ID and label |
| `brand` | `brandId`, `name` | Brand ID and label |
| `brand-info` | `brandCode`, `manufacturerUrl` | Brand information and official website, when listed |
| `catalog-summary` | `poolCount` | Available category pools |
| `delivery-company` | `delivererCode`, `inquiryUrl` | Published delivery company details |
| `promo` | `campaign_code`, `discount_rate` | Published promotions |
| `corporate-leads` | `phones`, `emails`, `address`, `org` | MonotaRO's own corporate details |

MonotaRO operates as a first-party maintenance, repair and operations (MRO) retailer. Contact fields, including social links, reflect its own published corporate/support channels, not external vendor contact lists or third-party supplier directories.

#### Prices, specifications and optional detail

All prices are public guest prices in JPY. `salesPrice` excludes and `taxPrice` includes 10% consumption tax. `stdPriceWithoutTax` is the reference list price. Login-only member and contract prices are excluded.

`specs` uses normalized Japanese attribute keys for dimensions, material, thread size or rotational speed; keys vary by category. Set `enrichDetails: true` on search/category runs for full specification tables when available; group detail pages can include `pdfAttrs` datasheet links.

`enrichStatus` adds live tiered pricing, stock and order cutoff times; `includeRecommendations` adds published related-product rows. Both are off by default; neither enables account-specific pricing.

### How to scrape MonotaRO

1. Open MonotaRO Scraper in Apify Console.
2. Leave `mode` on `auto` and enter one target, such as `keyword`.
3. Set `maxResults` to `3` for a small first run.
4. Click **Start** and wait for completion.
5. Open the dataset and download it or read it through the API.

Empty input starts a billed three-row example search for `手袋`. One target selects its mode automatically. With several target types, URLs take priority, then SKU, group, brand, category and keyword. Use separate runs per page type: the first start URL selects the mode.

#### Choose the collection

| Mode | Target and behavior |
| --- | --- |
| `search` | `keyword` or `searchQueries`; a filled keyword comes first, with duplicates removed |
| `category` | `categoryId` or `/s/c-<id>/`; discover IDs with `categories` |
| `brand` | `brandId` or `/s/b-<id>/`; `brandId` emits a `brand-info` header, including `manufacturerUrl` when MonotaRO lists the brand's official website |
| `group` | `productCode` or `/g/<code>/`; `expandVariants` adds separate SKU rows |
| `sku` | `monotaroNo` or `/p/<4>/<4>/` for one ordering code |
| `review` | Explicit mode with `productCode`, or a review URL |
| `catalog` | Browse category pools; `poolPages` limits pages per pool |
| `delivery-companies` | Delivery directory, not shipment tracking |
| `promos` | Published campaigns or banners |
| `corporate-leads` | MonotaRO company overview; optional `corporateUrl` |

`categories` returns `taxonomy`, `category` and `brand` rows, with brands sourced from `/s/brand/index_a/`; directory URLs `/s/brand/index_a/`–`/s/brand/index_w/` also work in `startUrls`. Summaries and categories can consume a small allowance before brands appear.

Reviews paginate up to 50 pages of 20 reviews each: up to 1,000 reviews per `productCode`, subject to your allowance. Rows hold full single-block review text, ratings and usage tags when published. The summary uses one row.

Search/category/brand queries have a 50-page platform cap (up to 2,000 product groups). Split larger categories with `brandId` or price ranges; `maxResults` does not remove that cap.

### What you can do with it

- Compare tax-inclusive prices for products with the same specifications.
- Filter by brand to compare products from one maker.
- Compare average ratings alongside review counts.

### Why use this MonotaRO scraper?

- Join product groups and SKU variants by stable source identifiers.
- Compare JPY prices and monitor changes without processing unchanged items.
- Export delivered rows and inspect `RUN_SUMMARY` for counts and warnings.
- Batch related keywords or URLs with a per-input allowance. No proxy configuration is needed.
- **Keep delivered results.** A run that reaches its timeout delivers the rows collected so far and gives you a cursor to continue.

## 中文说明

每条是 MonotaRO 日本站的一件公开目录商品，含价格和详情，便于比较工业用品。填写“搜索词”，例如安全鞋用 安全靴，使用日语词语可获得更合适的结果。

你会得到一份文件，其中每条记录对应一件商品目录中的商品，内容来自 MonotaRO 日本站的公开搜索结果。

你可以比较商品名称、品牌和规格，同时查看商品编号、MonotaRO 编号以及商品链接。文件提供以日元计的公开税前价格和含税价格，并说明商品是否可以订购。对于规格相近的商品，你还可以比较买家评价的平均评分和评价数量。

覆盖范围为 MonotaRO 日本站公开列出的工业用品。

- **商品与规格**：你可以比较商品名称、品牌和规格，并查看商品编号、MonotaRO 编号和链接。
- **价格与订购**：你会得到以日元计的公开税前价和含税价，以及商品是否可订购的信息。
- **买家反馈**：你可以比较规格相近商品的平均评价评分和评价数量。

**用法**

- 比较相同规格商品的含税价格。
- 按品牌筛选，比较同一厂商的商品。
- 结合评价数量一起比较平均评分。

**限制**

- 每个订单使用一个搜索词；可在文件中按库存、品牌和分类筛选。
- 公开目录价可能与企业会员协商的折扣价不同。
- 不含账户账单、代为购买以及制造商或员工联系方式。
- 每个订单最多可选择 20,000 条。

## Input parameters

All 28 parameters of the Apify Actor `lentic_clockss/monotaro-scraper` (from its input schema).

| Parameter | Title | Type | Default / allowed | What it does |
|---|---|---|---|---|
| `mode` | Mode | string | default `"auto"`; one of `auto`, `search`, `category`, `brand`, `group`, `sku`, `review`, `categories`, `catalog`, `delivery-companies`, `promos`, `corporate-leads` | Leave on Auto to select a mode from your target fields. Choose categories, catalog, delivery-companies, promos or corporate-leads explicitly to run without a target. |
| `keyword` | Search keyword | string | — | Search term for search mode. When searchQueries is also filled, this keyword is added first and duplicates are removed. |
| `searchQueries` | Search queries | array | — | List of search terms. Each query returns up to maxResults rows; a filled keyword is added first and duplicate queries are removed. |
| `startUrls` | Start URLs | array | — | MonotaRO page URLs. In Auto, the first URL selects group (/g/), SKU (/p/), category (/s/c-), brand (/s/b-), directory (/s/brand/ or /s/category), review (/review/product/) or search mode. Use one page type per run. |
| `categoryId` | Category ID | string | — | Numeric category ID from a /s/c- / page. Use category index mode to find IDs. |
| `brandId` | Brand ID | string | — | Numeric brand ID from a /s/b- / page. Selects brand listings on Auto. |
| `productCode` | Product group code | string | — | Product group code, padded to eight digits. Selects group mode on Auto; choose review explicitly for reviews. |
| `monotaroNo` | MonotaRO SKU number | string | — | SKU ordering code from a /p/ / / page. Selects SKU mode on Auto. |
| `corporateUrl` | Corporate overview URL | string | — | MonotaRO's own published company overview page for corporate-leads mode, not a third-party supplier directory. If omitted in that mode, uses https://corp.monotaro.com/overview.html. |
| `maxResults` | Max results per input | integer | default `70`; 1–5000 | Maximum delivered and billed rows per query, URL or scalar target. Default 70; larger requests are collected in parts of up to 70, subject to the maximum run cost and the free-plan cap of 200 total rows. |
| `page` | Start page | integer | default `1`; 1–50 | Starting listing or review page, from 1 to 50. Up to 2,000 product groups per search/category/brand query or 1,000 reviews per product are available across these pages. |
| `priceMin` | Minimum price (JPY, excluding tax) | number | — | Minimum listing price in Japanese yen, excluding tax. |
| `priceMax` | Maximum price (JPY, excluding tax) | number | — | Maximum listing price in Japanese yen, excluding tax. |
| `reviewMin` | Min review rank | integer | 1–4 | Minimum listing review rank, from 1 to 4. |
| `sort` | Sort | string | — | Listing sort code from the target page. Leave empty for the default ordering. |
| `stockIndicator` | Stock indicator (si) | string | — | Stock filter code from the target listing page. Leave empty if you do not know which code applies. |
| `attrs` | Attribute facets | object | — | Attribute filters as an object, using attribute IDs from the target listing page. Keys can include the attr_f prefix or just the facet ID. |
| `enrichDetails` | Add group and SKU details | boolean | default `false` | Add available group and SKU details to search, category and brand listings. Off by default; only a limited number of listings are enriched. |
| `expandVariants` | Add separate SKU rows | boolean | default `false` | Add one separately billed row for each available SKU variant, within maxResults. Off by default; product rows retain counts and price ranges rather than an embedded SKU list. |
| `poolPages` | Pages per catalog category | integer | default `0`; 0–50 | Pages per category pool in catalog mode. Zero uses the default cap; maximum 50 pages per category pool. A small number spreads the search across categories. |
| `proxyCountry` | Catalog country | string | default `"JP"` | Leave as JP for the Japan catalog. This does not select an overseas MonotaRO catalog. |
| `workerBaseUrl` | Developer test setting | string | — | Leave empty. Used only by the developer for testing. |
| `enrichStatus` | Add current pricing and availability | boolean | default `false` | Include available live tiered pricing, stock status and order cutoff times. Public guest data only; no corporate contract prices. |
| `includeRecommendations` | Include product recommendations | boolean | default `false` | Include related product recommendations when published on the source. |
| `monitorMode` | Incremental monitoring | boolean | default `false` | Compare against the previous snapshot and emit only new or price/stock-changed items. The first run establishes the snapshot. |
| `stateKey` | Monitoring snapshot key | string | default `""` | Reuse the same key for repeat runs of one collection. Non-letter, non-digit characters other than underscores and hyphens become hyphens; limited to 64 characters. Empty derives a deterministic key from the mode and primary target. |
| `emitUnchanged` | Also emit unchanged items | boolean | default `false` | With monitorMode enabled, also deliver unchanged items. Off by default so repeat runs deliver only new or price/stock-changed items. |
| `cursor` | Continue from cursor | string | — | Continue a run that stopped at its time limit or was aborted gracefully: paste RUN_SUMMARY.nextCursor from that run and keep the rest of the input the same. A cursor works once and is valid for 6 hours. Usually leave empty. |

### Example input

**Search**

```json
{
  "keyword": "手袋",
  "maxResults": 3
}
```

**Category**

```json
{
  "categoryId": "27086",
  "priceMin": 100,
  "priceMax": 5000,
  "maxResults": 3
}
```

**Brand**

```json
{
  "brandId": "1184",
  "maxResults": 3
}
```

## Output fields

| Field | Type | Title | Description |
|---|---|---|---|
| `rowType` | string |  |  |
| `id` | string |  |  |
| `type` | string \| null |  |  |
| `source` | string \| null |  |  |
| `host` | string \| null |  |  |
| `country` | string \| null |  |  |
| `productCode` | string \| number \| null |  |  |
| `padProductCode` | string \| null |  |  |
| `monotaroNo` | string \| number \| null |  |  |
| `padMonotaroNo` | string \| null |  |  |
| `productName` | string \| null |  |  |
| `name` | string \| null |  |  |
| `title` | string \| null |  |  |
| `url` | string \| null |  |  |
| `productPageUrl` | string \| null |  |  |
| `salesPrice` | number \| null |  | Public guest unit price in JPY excluding consumption tax (for example, 349 JPY excl. tax). Login-only corporate contract prices are not included. |
| `taxPrice` | number \| null |  | Public guest unit price in JPY including 10% Japanese consumption tax (for example, 384 JPY incl. tax for a 349 JPY item). |
| `avgReviewRank` | number \| null |  |  |
| `reviewCount` | number \| integer \| null |  |  |
| `categoryId` | string \| number \| null |  |  |
| `brandId` | string \| number \| null |  |  |
| `scrapedAt` | string \| null |  |  |
| `phones` | array \| null |  | MonotaRO is a first-party industrial retailer. These are its official corporate/support phone and fax numbers when published on the source, not third-party supplier directory contacts. |
| `emails` | array \| null |  | MonotaRO is a first-party industrial retailer. These are its official corporate/support email addresses when published on the source, not third-party supplier directory contacts. |
| `address` | object \| null |  | Company postal address when available. The unit field holds a building or room number if parsed separately. |
| `geo` | object \| null |  | Coordinates are not supplied by this Actor. See leadAbsences for the explanation. |
| `person` | object \| null |  | Company representative and role when available; for example, a name value of Jane Doe. |
| `org` | object \| null |  | Operating company name and identifier when available. |
| `web` | object \| null |  | Official company website and published social profile links when available. |
| `leadSource` | string \| null |  | The value entity identifies company-level contact information rather than product seller contacts. |
| `leadReveal` | string \| null |  | The value visible identifies publicly displayed company contact information. |
| `leadAbsences` | object \| null |  | Reasons a contact field is missing. Returned reason text may distinguish unavailable, unverified and unparsed fields. |
| `brandCode` | string \| number \| null |  |  |
| `brandName` | string \| null |  |  |
| `brandInfo` | object \| null |  |  |
| `categoryCode` | string \| number \| null |  |  |
| `mainCategoryPath` | array \| null |  |  |
| `itemPageUrl` | string \| null |  |  |
| `itemCount` | number \| null |  |  |
| `monotaroNos` | array \| null |  |  |
| `salesPriceWithoutTax` | number \| null |  |  |
| `salesPriceWithTax` | number \| null |  |  |
| `stdPriceWithoutTax` | number \| null |  | Reference list price in JPY excluding consumption tax, when published; not necessarily the current selling price. |
| `taxType` | string \| number \| null |  |  |
| `hasMultiSalesPrice` | boolean \| null |  |  |
| `isSpecialPrice` | boolean \| null |  |  |
| `canDisplayPrice` | boolean \| null |  |  |
| `canOrder` | boolean \| null |  |  |
| `canAllocate` | boolean \| null |  |  |
| `shipStatus` | string \| number \| null |  |  |
| `shipType` | string \| null |  |  |
| `stdShipDays` | number \| null |  |  |
| `shipClosingDate` | string \| null |  |  |
| `remainingQuantity` | number \| null |  |  |
| `shipInfo` | object \| null |  |  |
| `typeInfo` | object \| null |  |  |
| `availability` | object \| null |  |  |
| `allPrices` | array \| null |  |  |
| `listPrices` | array \| null |  |  |
| `specs` | object \| null |  | Normalized Japanese technical attribute keys, such as dimensions, material, thread size or rotational speed (min^-1). Keys vary by industrial category; enrichDetails: true extracts full specification tables on search/category runs when available. |
| `groupAttrs` | array \| null |  |  |
| `feature` | string \| null |  |  |
| `usage` | string \| null |  |  |
| `commonQuantity` | string \| null |  |  |
| `subName` | string \| null |  |  |
| `quantity` | string \| number \| null |  |  |
| `makerProductCode` | string \| null |  |  |
| `purchaseLimit` | object \| null |  |  |
| `alternateItems` | array \| null |  |  |
| `freight` | object \| null |  |  |
| `imageFiles` | array \| null |  |  |
| `movieCnt` | number \| null |  |  |
| `filteredItemCount` | number \| null |  |  |
| `variantTotalCount` | number \| null |  |  |
| `delivererCode` | string \| number \| null |  |  |
| `alias` | string \| null |  |  |
| `inquiryUrl` | string \| null |  |  |
| `inquiryPhone` | string \| null |  |  |
| `inquiryCaption` | string \| null |  |  |
| `hasDeliveryStatus` | number \| null |  |  |
| `target` | number \| null |  |  |
| `catalogSource` | string \| null |  |  |
| `poolCount` | number \| null |  |  |
| `poolsVisited` | number \| null |  |  |
| `clampStops` | number \| null |  |  |
| `description` | string \| null |  |  |
| `corporateOverview` | object \| null |  |  |
| `categories` | array \| null |  |  |
| `brands` | array \| null |  |  |
| `categoryCount` | number \| null |  |  |
| `brandCount` | number \| null |  |  |
| `modes` | array \| null |  |  |
| `urlPatterns` | object \| null |  |  |
| `stockIndicators` | array \| null |  |  |
| `sortOptions` | array \| null |  |  |
| `attrFacets` | array \| null |  |  |
| `liveCategoryCount` | number \| null |  |  |
| `liveBrandCount` | number \| null |  |  |
| `coverageNote` | string \| null |  |  |
| `outOfScope` | array \| object \| null |  |  |
| `detailInfo` | object \| null |  |  |
| `parentProductId` | string \| null |  |  |
| `productUrl` | string \| null |  |  |
| `itemPriceMin` | number \| null |  |  |
| `itemPriceMax` | number \| null |  |  |
| `attributes` | array \| object \| null |  |  |
| `attributeCount` | integer \| null |  |  |
| `groupAttrsCount` | integer \| null |  |  |
| `mainCategoryPathCount` | integer \| null |  |  |
| `image` | string \| null |  |  |
| `variation` | string \| null |  |  |
| `order` | object \| null |  |  |
| `attention` | string \| null |  |  |
| `additionalInformation` | object \| null |  |  |
| `giftInfo` | object \| null |  |  |
| `isMachiningProduct` | boolean \| null |  |  |
| `isCustomizeProduct` | boolean \| null |  |  |
| `reviewId` | string \| null |  |  |
| `rating` | number \| null |  |  |
| `date` | string \| null |  |  |
| `body` | string \| null |  |  |
| `reviewerType` | string \| null |  |  |
| `helpfulVotes` | integer \| null |  |  |
| `position` | integer \| null |  |  |
| `pagesFetched` | integer \| null |  |  |
| `pageSizeDefault` | integer \| null |  |  |
| `brand_name` | string \| null |  |  |
| `brand_name_en` | string \| null |  |  |
| `phone_no` | string \| null |  |  |
| `founded_date` | string \| null |  |  |
| `capital` | string \| number \| null |  |  |
| `employee_count` | string \| number \| null |  |  |
| `brand_description` | string \| null |  |  |
| `brandInfoRaw` | object \| null |  |  |
| `campaign_code` | string \| null |  |  |
| `category_code` | integer \| string \| null |  |  |
| `category_name` | string \| null |  |  |
| `discount_rate` | number \| null |  |  |
| `sp_sales_type` | integer \| null |  |  |
| `addressCheck` | object \| null |  |  |
| `social` | array \| null |  | MonotaRO is a first-party industrial retailer. Social links reflect its official corporate/support channels when published on the source, not third-party supplier directories. |
| `manufacturerUrl` | string \| null |  | The brand's official manufacturer website URL when listed by MonotaRO, available on brand-info rows; not a supplier contact directory. |
| `changeStatus` | string \| null |  | Incremental monitoring classification: new, changed or unchanged relative to the saved snapshot. Unchanged items are delivered only when emitUnchanged is enabled. |

## Sample preview

All 2 rows of the free sample, one column per line; personal contact columns removed and emails masked. [Full sample CSV](https://shop.opendata.best/samples/monotaro-mro.csv)

| Column | Row 1 | Row 2 |
|---|---|---|
| `name` | Ceramic pour-over kettle 1.0L | Banneton proofing basket 9 inch |
| `url` | https://www.monotaro.com/ip/10481234 | https://www.monotaro.com/ip/20489901 |
| `reviewCount` | 128 | 76 |
| `salesPrice` | $29.99 | $18.50 |
| `taxPrice` | $29.99 | $18.50 |
| `avgReviewRank` | 128 | 76 |
| `brandName` | Northwind Home | Example Bakery Lab |
| `productName` | Ceramic pour-over kettle 1.0L | Banneton proofing basket 9 inch |
| `canOrder` | example | example |
| `monotaroNo` | example | example |

Prices are public catalog prices in yen, not negotiated corporate member prices; no orders are placed for you.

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
Use the OpenData MCP server to collect MonotaRO Catalog Products data. Request: Search words: 安全靴 (safety shoes). Return up to 20 rows (one row per entity) as a table with these columns: name, url, reviewCount, salesPrice, taxPrice, avgReviewRank, brandName, productName, canOrder, monotaroNo. Tell me how many rows were delivered and what they cost before showing them.
```

**Prompt to analyse the CSV**

```text
I attached a CSV export of MonotaRO Catalog Products (10 columns, one row per entity). Compare tax-inclusive prices for products with the same specifications. Filter by brand to compare products from one maker. Compare average ratings alongside review counts. Use only the values in the file and point out empty columns instead of guessing. Note: Prices are public catalog prices in yen, not negotiated corporate member prices; no orders are placed for you.
```

## n8n, Clay and Make

All three run `lentic_clockss/monotaro-scraper` with your Apify token; cap spending with `maxTotalChargeUsd`.

**Apify API**

```bash
curl -X POST "https://api.apify.com/v2/acts/lentic_clockss~monotaro-scraper/run-sync-get-dataset-items?maxTotalChargeUsd=1" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"keyword": "手袋", "maxResults": 3}'
```

**n8n**: Apify node ([integration docs](https://docs.apify.com/platform/integrations/n8n)) → *Run an Actor and get dataset* → Actor `lentic_clockss/monotaro-scraper` → paste the example input. Or the [n8n-nodes-opendata-actors](https://github.com/kaneliu120/n8n-nodes-opendata-actors) community node with *Max Total Charge (USD)* (`maxTotalChargeUsd`, default $1).

**Clay**: *Run Apify Actor* ([Clay × Apify](https://www.clay.com/integrations/data-provider/apify)); replace the `{{…}}` placeholder with a column reference.

```json
{
  "actorId": "lentic_clockss/monotaro-scraper",
  "input": {
    "keyword": "{{Search keyword}}",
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

### How much does it cost to scrape MonotaRO?

Pricing is pay-per-event. Each start event costs $0.005, with one event per GB of allocated memory and a minimum of one. At the default 512 MB, the start charge is $0.005. Platform usage is included in these prices.

| Apify plan | Start at 512 MB | Price per row | Price per 1,000 rows |
| --- | --- | --- | --- |
| Free | $0.005 | $0.003 | $3.00 |
| Starter | $0.005 | $0.003 | $3.00 |
| Scale | $0.005 | $0.0026 | $2.60 |
| Business | $0.005 | $0.0022 | $2.20 |
| Platinum | $0.005 | $0.002 | $2.00 |
| Diamond | $0.005 | $0.0016 | $1.60 |

- `maxResults` applies to each keyword, URL or scalar target, not the combined run. The default is 70; larger requests are collected in parts of up to 70.
- Every row type counts, including summaries, brand information and optional variants.
- Free Apify plan runs are capped at 200 total rows, with a developer-set allowance of 10 runs of this Actor.
- **Maximum cost per run** (`maxTotalChargeUsd` in the API) limits the whole run, including multiple inputs.
- The Apify Free plan includes **$5.00** in monthly usage credit (about **1,666 rows** at `$0.003` per row across Free-plan runs capped at 200 rows per run).

Example: three keywords delivering five rows each produce 15 rows. On the Free plan at 512 MB, the cost is 15 × $0.003 + $0.005 = **$0.050**, assuming the cost limit permits all rows.

### Limitations

- Each order takes one search term; stock, brand and category can be filtered in the file.
- Public catalog prices may differ from negotiated corporate member discounts.
- Account billing, purchases on your behalf and manufacturer or staff contacts are excluded.
- Each order can request up to 20,000 rows.

- Japan's public catalog only; no overseas sites, account pages, ordering or inquiry-form submission.
- Results depend on source availability. Prices and promotions can change between runs.
- Listing detail enrichment is optional and may be incomplete. Variant rows require available variant data.
- Search/category/brand queries stop at 50 pages (up to 2,000 product groups); reviews stop at 50 pages (up to 1,000 per product).
- Optional filters/sort (`priceMin`, `priceMax`, `reviewMin`, `sort`, `stockIndicator`, `attrs`) append query parameters, including `pf`, `pt`, `rv`, `sort` and `si`. MonotaRO lists these faceted URLs under `Disallow` in `robots.txt` for crawl-budget control. Default runs keep clean canonical paths unless the user explicitly requests filters or sorting.
- Some directory data can use previously collected category information. Counts do not prove complete current coverage.
- A low limit can be consumed by summary rows before products or individual reviews appear.
- No guarantee that all rows collected before an abrupt stop have reached the dataset.
- A plain (not graceful) abort stops the run immediately and delivers nothing.

## FAQ

**What information is in the MonotaRO product file?**

Each row describes one product, with its name, brand, specifications and page link. Product and MonotaRO reference numbers help you match items to your own list. You can compare public prices in Japanese yen before and including tax, see whether items can be ordered, and compare average ratings and review counts.

**Can I search MonotaRO in Japanese, for example ボルト M8 or 安全靴?**

Yes. Enter a Japanese industrial search term or product category in Search words, such as ボルト M8 for M8 bolts, 安全靴 for safety shoes, or bearing assemblies, and the number of rows. Each order takes one search term; stock, brand and category are columns you can filter in the file.

**Do MonotaRO prices in the file include member discounts?**

No. Prices are the public catalog prices in yen; negotiated corporate member discounts may differ. The file covers public MonotaRO Japan search results only: no account billing, no orders placed for you, and no manufacturer or staff contacts. One order can ask for up to 20,000 rows.

**How do I build a MonotaRO price list for M8 stainless hex bolts?**

Order the search term ボルト M8 or stainless hex bolt M8 with the number of rows you need. Each row gives product reference numbers, brands and specifications, with prices before and including tax, so you can sort the bolts by price per spec and keep the MonotaRO numbers ready for your own purchase list or a price check later.

**How long does a MonotaRO catalog file take to arrive?**

The catalog listings are read after you order, so yen prices and whether items can be ordered are as MonotaRO shows them at that moment. Most orders arrive within 24–48 hours of payment, and delivery happens within 72 hours at the latest; the file is downloaded from your order page. If the search returns fewer items than you paid for, the missing rows are credited to your account balance automatically.

**Is it legal to scrape MonotaRO?**

This Actor accesses public data. You are responsible for checking the site's terms and applicable data-protection law for your use. Personal data requires a lawful basis; public visibility alone does not establish one.

**Why did my run end as ABORTED?**

Runs no longer pause as ABORTED when the timeout is too short; they end SUCCEEDED with partial results, as described above. ABORTED means the run was aborted. Use Abort gracefully to keep the rows collected so far and get a cursor.

**How many results can I get?**

Request 1–5000 rows per input, subject to available results, page limits, your maximum cost and free-plan limits. Optional SKU rows and summaries share that allowance.

**Why are some fields empty?**

Some pages omit prices, specifications or contact details, and failed detail enrichment can leave fields empty. Missing values are not invented; company contact omissions may be explained in leadAbsences .

**Is this an official MonotaRO tool?**

No. This Actor is not affiliated with or endorsed by MonotaRO.

**Do I need to log in for prices?**

No. Only public guest prices are collected; member and contract prices are excluded.

**Why is a category empty or invalid?**

The ID may be invalid, or no products may match your filters. Try categories to find IDs, then remove restrictive filters and inspect the run message.

## Related b2b & suppliers sources

- [Europages Companies | European Suppliers & Categories](europages-com.md)
- [Faire Wholesale Products | Brands, Wholesale Prices & MOQs](faire-com.md)
- [Global Sources Supplier Products | Company & Country](globalsources-com.md)
- [IndiaMART Supplier Listings | Prices, Companies & Cities](indiamart-com.md)
- [iPROS | Japan B2B products and companies](ipros-com.md)
- [Kompass B2B Company Directory | Activities & Company Types](kompass-com.md)
- [Thomasnet US Supplier Profiles | Sales, Staff & Headings](thomasnet-com.md)
- [Xometry Capability Pages | Processes, Materials & Cases](xometry-com.md)

_Generated 2026-11-30 from the live shop catalog, the Actor schemas and README, and the channel configs. Every link returned HTTP 200 when generated._
