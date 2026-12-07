# Faire Wholesale Products | Brands, Wholesale Prices & MOQs

**Faire 批发商品｜品牌、批发价与起订量**

B2B & suppliers / B2B 与供应商 · Source: faire.com · Full web page: [https://kaneliu120.github.io/datasets/faire-com/](https://kaneliu120.github.io/datasets/faire-com/)

A table of Faire wholesale listings for your category, with one product per row. Compare brands and order minimums; tester prices can be empty if they are not public.

| | |
|---|---|
| Coverage | Guest-visible Faire wholesale products, brands, variants and categories across supported markets, one row per entity. |
| Collection modes | Auto (infer from the fields you fill) (`auto`), Category tree (all categories) (`categories`), Category (products in one category) (`category`), Discover search (keyword) (`discover`), Brand (one brand's products) (`brand`), Product (one product) (`product`), Suppliers directory (brands) (`suppliers`) |
| Markets (46) | United States, United Kingdom, Canada, Australia, Germany, France, Italy, Spain, Netherlands, Belgium, Ireland, New Zealand, Japan, South Korea, Singapore, Philippines, Mexico, Brazil, India, United Arab Emirates, Saudi Arabia, Switzerland, Austria, Denmark, Sweden, Norway, Finland, Poland, Portugal, Hong Kong, Taiwan, Luxembourg, Greece, Czechia, Hungary, Romania, Bulgaria, Croatia, Slovakia, Slovenia, Estonia, Latvia, Lithuania, Cyprus, Malta, Iceland |
| Row contract | 1 row = 1 entity. Each row is one public Faire wholesale product for the Product keyword or category you enter. |
| Output fields | 133 documented; free sample has 46 columns, collected 2026-11-26 |
| Order size | 1–100,000 rows per shop order (default 200) |

## Where to get it

| Channel | Link |
|---|---|
| OpenData Shop | [Order as CSV or Excel (English product page)](https://shop.opendata.best/products/faire-wholesale) |
| OpenData Shop | [中文商品页](https://shop.opendata.best/products/faire-wholesale?lang=zh) |
| Free sample | [Online sample preview](https://shop.opendata.best/samples/faire-wholesale) |
| Free sample | [Download the sample CSV (no login)](https://shop.opendata.best/samples/faire-wholesale.csv) |
| Claude | [Connect Claude to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-claude) |
| Gemini | [Connect Gemini CLI to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-gemini) |
| MCP gateway | [OpenAPI description of this source's MCP tool](https://ai.opendata.best/s/faire-com/openapi.json) |
| Apify Store | [Apify Actor faire-scraper](https://apify.com/lentic_clockss/faire-scraper) |
| x402 (USDC on Base) | [OpenAPI description, pay per row without an account](https://x402.opendata.best/s/faire-com/openapi.json) |
| RapidAPI | [RapidAPI listing (kaneliu10 team)](https://rapidapi.com/kaneliu10/api/faire-wholesale-brands-and-products) |
| API.market | [API.market listing](https://api.market/store/opendata-best/faire-wholesale) |
| APIHub.io gateway | [OpenAPI 3.0 description of the APIHub.io gateway](https://ah-faire-com.opendata.best/s/faire-com/openapi.json) |
| n8n | [n8n-nodes-opendata-actors (OpenData Catalog node, source faire-com)](https://www.npmjs.com/package/n8n-nodes-opendata-actors) |
| Wiki | [Encyclopedia article for this Actor / Worker](https://kaneliu120.github.io/wiki/actors/faire-com/) |
| Wiki | [Directory of all public Apify Actors and Workers](https://kaneliu120.github.io/wiki/apify-actors/) |
| Hugging Face | [Sample CSV on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/samples/faire-wholesale.csv) |
| Hugging Face | [Product documentation on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/products/faire-com.md) |
| Web page | [https://kaneliu120.github.io/datasets/faire-com/](https://kaneliu120.github.io/datasets/faire-com/) |

MCP endpoint for this source: `https://ai.opendata.best/s/faire-com/mcp` · all sources: `https://ai.opendata.best/mcp` (MCP clients only).

API.market native MCP endpoint: `https://api.market/api/mcp/opendata-best/faire-wholesale` (API.market key required).

x402 pay-per-call endpoint: `https://x402.opendata.best/s/faire-com/v1/search` (402 quote, USDC on Base).

## Overview

You get a file with one row per wholesale product, read from public Faire product and brand pages.

You can read product names and descriptions, see photos and follow links to the products. You get brand names and locations, plus an owner’s first name if published; founder phones and emails are excluded. You can compare minimum quantities and prices across product options; tester prices are included when the site shows it and can be empty. You can see product status, whether preorders are allowed and any published import shipping note.

The file covers Faire markets in the United States, Canada, United Kingdom and Australia, with brands mainly in the US, Canada, the UK and Europe.

### What the file contains

- **Products and photos.** You can read product names and descriptions, see photos and follow links to the products.
- **Brands and owners.** You get brand names and locations, plus an owner’s first name if published; founder phones and emails are excluded.
- **Prices and order minimums.** You can compare minimum quantities and prices across product options; tester prices are included when the site shows it and can be empty.
- **Availability and shipping.** You can see product status, whether preorders are allowed and any published import shipping note.

### What does Faire Scraper do?

Faire Scraper collects public catalog information from Faire.com for assortment research, brand discovery and price comparisons. It does not sign in as a retailer or return retailer-only wholesale prices, and is not affiliated with Faire.

- **Category:** products under `categoryPath`.
- **Discover:** products for `discoverSlug` or `keyword`.
- **Brand:** a brand's catalog using `brandToken`.
- **Product:** details for `productToken`.
- **Categories:** category-tree rows with `mode: "categories"`.
- **Suppliers:** brand-directory rows with `mode: "suppliers"`.
- **Optional rows:** `expandVariants`, `includeReviews` and `includeRelated` are off by default; each added row is billed and counts toward the row limit.

`country` selects the market (default `USA`). The form lists 46 markets: the United States, the United Kingdom, Canada, Australia, Japan, South Korea and other regions, plus the EU and EEA countries (`DEU`, `FRA`, `ITA`, `ESP`, `NLD`, `LUX`, `GRC`, `ISL`, ...). Two-letter shorthand such as `FR`, `DE`, `JP` or `UK` is accepted. A code does not guarantee every product is available there. `locale` defaults to `en`; use English search terms.

Regional Faire links also select the market. A link with a `/en-gb/`, `/de-de/` or `/fr-fr/` path prefix, a `/de/` language prefix, a regional address such as `fr.faire.com`, or a `?country=` parameter sets `country` (and `locale` when it is still `en`) for the run.

Prices follow the market currency: `USD`, `GBP`, `EUR`, `CAD` or `AUD`. Each row carries `marketCurrency`, the currency requested for the run.

### What data can you extract from Faire?

#### Core fields

Each row is one entity. Fields depend on `rowType` and what Faire exposes; missing values are never invented.

| Field | Description |
| --- | --- |
| `id` | Entity ID |
| `rowType` | Entity type |
| `recordType` | Source record type |
| `productToken` | Faire product ID |
| `brandToken` | Faire brand ID |
| `name` | Display name |
| `title` | Same as name |
| `url` | Faire page link |
| `page` | Source listing page |
| `country` | Market code |
| `marketCurrency` | Market currency requested |
| `source` | Source site |
| `contentDepth` | Coverage label |
| `enriched` | Details added |
| `enrichedBrand` | Brand details added |
| `brandApi` | Brand source marker |
| `navigationPath` | Discovery path |
| `discoverSlug` | Search slug |

#### Product and variant fields

| Field | Description |
| --- | --- |
| `description` | Product text |
| `images` | Product image objects |
| `imageUrl` | Main image |
| `badges` | Product badges |
| `isNew` | Marked new |
| `preorderable` | Pre-order allowed |
| `isPreorderable` | Pre-order flag |
| `avgBrandReviewRating` | Brand average rating |
| `brandReviewCount` | Brand review count |
| `brand` | Brand summary |
| `relatedTo` | Parent product |
| `optionToken` | Purchase-option ID |
| `displayName` | Option name |
| `sku` | Option SKU |
| `variations` | Option attributes |
| `variantCount` | Total options |
| `optionCount` | Options fetched |
| `optionPriceMin` | Lowest option price |
| `optionPriceMax` | Highest option price |
| `optionPriceCurrency` | Option currency |
| `minOptionRetailPrice` | Lowest retail price |
| `retailPrice` | Retail price |
| `retailPriceCents` | Retail price, minor units |
| `prices` | Price objects |
| `wholesalePriceByQuantityList` | Quantity price tiers |
| `unitMultiplier` | Units per pack |
| `minOrderQuantity` | Minimum order units |
| `perStyleMinOrderQuantity` | Per-style minimum |
| `variationMap` | Option map |
| `testerPrice` | Tester price |
| `hasTesters` | Testers offered |
| `soldInPrePacks` | Pre-pack sale |
| `importShipmentInfo` | Import shipping |
| `taxonomyType` | Product type |
| `isFoodAndBeverage` | Food and Beverage flag |
| `weightKg` | Weight in kilograms |
| `active` | Product is active |
| `lifecycleState` | Lifecycle state |
| `brandAvailability` | Availability state |
| `orderabilityType` | Ordering type |
| `measurements` | Item measurements |
| `caseMeasurements` | Case size |
| `productName` | Parent product name |
| `productUrl` | Parent product link |
| `options` | Embedded options |
| `reviews` | Embedded reviews |

#### Brand and supplier fields

| Field | Description |
| --- | --- |
| `basedIn` | Brand home location |
| `basedInCountry` | Home country |
| `shipsFromCountry` | Shipping country |
| `state` | State or region |
| `city` | City |
| `rawLocation` | Location as shown |
| `madeIn` | Production country |
| `primaryCategory` | Main category |
| `categories` | All brand categories |
| `minimumOrderAmount` | Order minimum |
| `firstOrderMinimum` | First-order minimum |
| `reorderMinimum` | Reorder minimum |
| `leadTimeDays` | Lead time days |
| `ownerFirstName` | Owner first name |
| `creationYear` | Year founded |
| `websiteUrl` | Brand website |
| `instagramHandle` | Instagram handle |
| `averageRating` | Average review rating |
| `numberOfReviews` | Review count |
| `qualityRating` | Product-quality sub-rating |
| `communicationRating` | Communication sub-rating |
| `fulfillmentRating` | Fulfillment sub-rating |
| `ratingDistribution` | Reviews per star |
| `reviewsSummary` | Review summary |
| `activeProductsCount` | Active product count |
| `hasNewProducts` | New products flag |
| `newProductsCount` | New products count |
| `makerValues` | Maker values |
| `womenOwned` | Women-owned flag |
| `handMade` | Handmade flag |
| `soldOnAmazon` | Sold on Amazon |
| `isTopShop` | Top shop badge |
| `tags` | Brand tags |
| `tokenAlias` | Alternate brand ID |
| `businessIdentifiers` | Business identifiers |
| `certifications` | Certifications |
| `memberships` | Memberships |
| `activePromoCollections` | Promo collections |
| `insiderBenefits` | Insider benefits |
| `profileImage` | Brand profile image |
| `productTokens` | Brand product IDs |

#### Contact and absence fields

| Field | Description |
| --- | --- |
| `org` | Organization object |
| `person` | Person object |
| `web` | Website and socials |
| `address` | Address object |
| `phones` | Phone numbers |
| `emails` | Email addresses |
| `geo` | Coordinates |
| `leadSource` | Record source |
| `leadReveal` | Revealed parts |
| `leadAbsences` | Empty-field reasons |

#### Review and category fields

| Field | Description |
| --- | --- |
| `reviewToken` | Review ID |
| `rating` | Review rating |
| `comment` | Review text |
| `translatedComment` | Translated text |
| `reviewer` | Reviewer details |
| `brandInfo` | Brand context |
| `reply` | Brand reply |
| `createdAt` | Review date |
| `productReviewsCount` | Product reviews |
| `categoryPath` | Category path |
| `pathSegments` | Path parts |
| `pathIdentifier` | Path ID |
| `urlId` | URL ID |
| `treeLevel` | Category tree depth |
| `token` | Category token |
| `slug` | Category slug |
| `englishName` | English name |
| `locale` | Category language |

#### Content depth values

- `guest_preview`: public listing or product summary; retailer-gated price tiers stay empty.
- `guest_full`: complete public entity record (full brand profile, category node).
- `retailer_or_partial`: partial option price arrays in Faire's public payload.

### How to scrape Faire

1. Open Faire Scraper in Apify Console.
2. Fill one target field, such as `keyword` or `startUrls`.
3. Leave `mode` on `auto` and set `maxResults` to `3` for a small first run.
4. Click **Start** and wait for completion.
5. Open the dataset and download the rows, or read them through the API.

Empty input starts the Home Decor example (3 rows, billed normally). Filling one target field selects the mode; the untouched example URL is ignored when you supply another target or choose a mode.

#### Category

Fill `categoryPath`, for example `Pets`; a plain phrase is matched to a category, or searched when none matches.

#### Discover

Fill `keyword` or `discoverSlug`, for example `candles`. Phrases are lowercased and spaces become hyphens; unrelated suggestions are not guaranteed to produce usable rows.

#### Brand

Fill `brandToken` from a Faire brand URL; results can contain brand information and products from that brand.

#### Product

Fill `productToken` from a Faire product URL; enable optional rows only if needed, as they share the product's row allowance.

#### Categories

Choose `mode: "categories"` without a target; use `topLevelOnly` for top-level categories or `crawlSubcategories` to prefer deeper paths.

#### Suppliers

Choose `mode: "suppliers"`; without a URL the Actor uses Faire's All Brands directory, or supply a suppliers-page URL.

### What you can do with it

- Sort by minimum order quantity to compare the smallest orders you can place.
- Compare prices across product options for products in the same category.
- Filter by the import shipping note to compare where products ship from.

### Why use this Faire scraper?

- **Row-based billing.** The row charge applies to delivered rows, not attempted pages; a start fee applies.
- **Partial delivery.** A run that reaches its timeout delivers the rows collected so far and gives you a cursor to continue.
- **No proxy setup.** You do not need to set up proxies or provide a Faire retailer login.

## 中文说明

每条是一件与你填写的“产品关键词或类目”匹配的 Faire 公开批发商品。选择“Faire 市场”，即可比较品牌、最低起订量和公开页面可见的商品价格。

你会得到一份文件，每条对应一件批发商品，内容来自 Faire 公开商品页和品牌页。

你可以阅读商品名称和描述、查看照片并打开商品链接。文件提供品牌名称和所在地，以及公开发布的所有者名字（不含姓氏）；不含创始人的电话和邮箱。你可以比较不同商品选项的最低数量和价格；试用装价格仅在网站展示时提供，也可能为空。还可查看商品状态、是否允许预订，以及公开的进口运输说明。

文件覆盖美国、加拿大、英国和澳大利亚的 Faire 市场，品牌主要来自美国、加拿大、英国和欧洲。

- **商品与照片**：你可以阅读商品名称和描述，查看照片，并通过链接打开商品页面。
- **品牌与所有者**：你会得到品牌名称和所在地，以及公开发布的所有者名字（不含姓氏）；不含创始人的电话和邮箱。
- **价格与起订量**：你可以比较不同商品选项的最低数量和价格；试用装价格仅在网站展示时提供，也可能为空。
- **供货与运输**：你可以查看商品状态、是否允许预订，以及任何公开的进口运输说明。

**用法**

- 按最低起订量排序，比较可下单的最小数量。
- 比较同一类目商品不同选项的价格。
- 按进口运输说明筛选，比较商品发货地。

**限制**

- 仅获批零售商可见的价格可能在公开页面上隐藏，这些内容会留空，不会补填。
- 不含批发下单、零售商账户申请和品牌私人通信。
- 每个订单最多 100,000 条；没有州、地区、单一品牌、预订或价格筛选。

## Input parameters

All 36 parameters of the Apify Actor `lentic_clockss/faire-scraper` (from its input schema).

| Parameter | Title | Type | Default / allowed | What it does |
|---|---|---|---|---|
| `mode` | Mode | string | default `"auto"`; one of `auto`, `categories`, `category`, `discover`, `brand`, `product`, `suppliers` | Leave on Auto to select a mode from your target field, or choose one explicitly. Category tree and Suppliers need no target. |
| `startUrls` | Start URLs | array | — | Faire links: a category, discover search, brand, product or suppliers page. Each link sets its own mode and target; several links are collected one by one in the same run. |
| `categoryPath` | Category path | string | — | A Faire category, e.g. Pets or Home Decor/Kitchen & Tabletop. A plain phrase like ceramic planters is matched to a category, or searched when no category matches. |
| `discoverSlug` | Keyword | string | — | A search keyword, e.g. candles. |
| `keyword` | Keyword (alias) | string | — | Search phrase used when discoverSlug is empty. |
| `brandToken` | Brand token | string | — | A brand ID from a Faire brand link, e.g. b_8yruuuqrma. |
| `productToken` | Product token | string | — | A product ID from a Faire product link, e.g. p_vafjzd5w6a. |
| `maxResults` | Max results per URL or target | integer | default `70`; 1–5000 | Most rows for each start URL or selected category, search, brand, product, or supplier target. Default 70; larger numbers are collected in parts of 70. Product, variant, review, related-product, brand, and category rows all count together. The whole run stops at your maximum total charge. Free Apify plan: up to 200 rows per run and 10 runs of this Actor (limits set by the Actor developer). |
| `country` | Market | string | default `"USA"`; one of `USA`, `GBR`, `CAN`, `AUS`, `DEU`, `FRA`, `ITA`, `ESP`, `NLD`, `BEL`, `IRL`, `NZL`, `JPN`, `KOR`, `SGP`, `PHL`, `MEX`, `BRA`, `IND`, `ARE`, `SAU`, `CHE`, `AUT`, `DNK`, `SWE` … | Faire market to read prices and availability for. |
| `includeReviews` | Include product reviews | boolean | default `false` | Add each available product review as a separately billed row within maxResults. Outside product mode, enrichDetails must be enabled; supplier brand rows have no product reviews. |
| `expandVariants` | Expand purchase options | boolean | default `false` | Add each available purchase option as a separately billed variant row within maxResults. |
| `includeRelated` | Include related products | boolean | default `false` | In product mode, add available related products as separately billed rows within maxResults. Related products may be unavailable. |
| `sortBy` | Sort | string | — | Requested category sort, such as featured, new, price_asc or price_desc. The source may not apply every sort option. |
| `filterKeys` | Filter keys | array | — | Category filter keys copied from Faire's filter panel. The source determines which filters apply. |
| `brandFilters` | Brand filters | string | — | Filter value from a Faire brand-page URL, for example category:home_living\|kitchen_tabletop. |
| `page` | Start page | integer | default `1`; 1–2500 | Listing page to start from, between 1 and 2500. |
| `pageSize` | Page size | integer | default `60`; 1–120 | Requested number of products per listing page, between 1 and 120. This is not the limit on delivered rows. |
| `maxPages` | Max pages | integer | default `10`; 1–50 | Requested listing-page limit. Row-based collection may use additional pages; use maxResults to limit delivered rows. |
| `autoPaginate` | Auto paginate | boolean | default `true` | Request additional listing pages. Row-based collection may continue paging to fill maxResults even when this is disabled. |
| `enrichDetails` | Enrich details | boolean | default `true` | Add available product or brand details to listing rows, such as names, prices and images. Enabled by default. |
| `enrichLimit` | Enrich limit | integer | default `0`; 0–… | Maximum number of listing rows to enrich with details. Zero uses the smaller of the row allowance and 80. |
| `crawlSubcategories` | Prefer deeper categories | boolean | default `false` | In categories mode, prefer deeper category paths. |
| `topLevelOnly` | Top-level categories only | boolean | default `false` | In categories mode, return only top-level categories. |
| `locale` | Locale | string | default `"en"` | Language hint for category names and pages, for example en. This does not translate search terms. |
| `brandValues` | Brand values | array | default `[]` | Filter results by Faire maker values and shop badges : eco_friendly, organic, women_owned, black_owned, asian_owned, lgbtq_owned, gives_back, handmade, not_on_amazon, top_shop, low_moq. Leave empty to include all brands. |
| `maxOrderMinimum` | Maximum order minimum | integer | 0–100000 | Keep only brands or products whose brand minimum order amount is at or below this threshold in the selected market currency (such as USD, GBP, EUR, CAD or AUD). Leave empty for no ceiling. |
| `minRating` | Minimum brand rating | integer | 0–5 | Keep only brands or products with an average rating at or above this score (0 to 5, decimals supported via JSON input). Leave empty for no rating floor. |
| `minProducts` | Minimum active products | integer | 0–100000 | Keep only brands with at least this many active published products. Leave empty for no product-count floor. |
| `monitorMode` | Monitor new arrivals only | boolean | default `false` | Heuristic incremental mode: keep only brands flagged with new products (hasNewProducts) or product listings marked as new (isNew). |
| `madeIn` | Made in (country codes) | array | default `[]` | Filter by manufacturing country using 3-letter or 2-letter ISO codes, for example USA, ITA, FRA, JPN or GBR. |
| `shipsFrom` | Ships from (country codes) | array | default `[]` | Filter by origin shipping country using 3-letter or 2-letter ISO codes, for example USA, GBR, DEU or FRA. |
| `onSale` | On sale only | boolean | default `false` | Keep only products currently marked on promotion or sale in category and search listings. |
| `bestsellers` | Bestsellers only | boolean | default `false` | Keep only bestseller products in category and search listings. |
| `leadTimeMaxDays` | Maximum lead time (days) | integer | 1–365 | Keep only brands or products that ship within this many days, for example 3, 7 or 14. |
| `workerBaseUrl` | Developer testing | string | — | Leave empty. Used only by the developer for testing. |
| `cursor` | Continue from cursor | string | — | Continue a run that stopped at its time limit or was aborted gracefully: paste RUN_SUMMARY.nextCursor from that run and keep the rest of the input the same. A cursor works once and is valid for 6 hours. Usually leave empty. |

### Example input

**Example input**

```json
{
  "categoryPath": "Pets",
  "maxResults": 3
}
```

**Example input**

```json
{
  "keyword": "candles",
  "country": "GBR",
  "maxResults": 3
}
```

**Example input**

```json
{
  "brandToken": "b_8yruuuqrma",
  "maxResults": 3
}
```

## Output fields

| Field | Type | Title | Description |
|---|---|---|---|
| `id` | string \| null |  | Entity identifier within its rowType. |
| `rowType` | string \| null |  | Entity represented by the row: product, variant, review, brand or category. |
| `recordType` | string \| null |  | Source record type, such as product_tile for a listing or product for a detail row. |
| `productToken` | string \| null |  | Faire product identifier beginning with p_. Also identifies the parent product on variant and review rows. |
| `brandToken` | string \| null |  | Faire brand identifier beginning with b_, when available. |
| `name` | string \| null |  | Display name. The title field is also filled from the available name or title. |
| `title` | string \| null |  | Display title, filled from the name when no separate title is supplied. |
| `url` | string \| null |  | Canonical faire.com URL for the entity. |
| `page` | integer \| null |  | Source listing page number where this row was collected (1-based). |
| `marketCurrency` | string \| null |  | Active market currency requested for the run (USD, GBP, EUR, CAD or AUD). |
| `country` | string \| null |  | ISO3 market country used for the run (e.g. USA). |
| `source` | string \| null |  | Constant `faire.com` (or `faire.com/v3/categories` for category rows). |
| `contentDepth` | string \| null |  | Coverage label: guest_preview for listings, guest_full for fuller guest details, or retailer_or_partial for limited fields. None guarantees retailer-only access. |
| `optionCount` | integer \| null |  | Number of purchase options when option data was fetched. A missing value means unknown, not zero. |
| `productReviewsCount` | integer \| null |  | Reported total product-review count when includeReviews is enabled and reviews are fetched. |
| `optionPriceMin` | number \| null |  | Lowest available option retail price in major currency units, not wholesale. The currency is in optionPriceCurrency. |
| `optionPriceMax` | number \| null |  | Highest available option retail price in major currency units, not wholesale. |
| `optionPriceCurrency` | string \| null |  | ISO currency code for optionPriceMin/optionPriceMax; omitted when source currencies are missing or mixed. |
| `minOptionRetailPrice` | object \| null |  | Lowest option retail price from a listing tile, in minor units (cents). Present on product_tile rows. |
| `enriched` | boolean \| null |  | Whether the listing row has been supplemented with product details. |
| `enrichedBrand` | boolean \| null |  | Whether the brand row has been supplemented with brand details. |
| `brandApi` | boolean \| null |  | Whether the brand row came from structured brand details rather than a directory listing. |
| `relatedTo` | string \| null |  | Parent product identifier for an available related product. Related products are optional and may be absent. |
| `navigationPath` | string \| null |  | Pipe-separated category path associated with the row. |
| `discoverSlug` | string \| null |  | Discover search phrase or slug associated with the row. |
| `productTokens` | array \| null |  | Product identifiers exposed on the brand listing card. |
| `categoryPath` | string \| null |  | Slash-separated display path for the category (e.g. `Home Decor/Kitchen & Tabletop`). |
| `pathSegments` | array \| null |  | Individual taxonomy segments along the path. |
| `pathIdentifier` | string \| null |  | Category path identifier used by Faire. |
| `urlId` | string \| null |  | Category identifier used in the Faire page URL. |
| `treeLevel` | integer \| null |  | Category-tree depth reported by Faire. |
| `token` | string \| null |  | Category identifier. Product and brand identifiers use productToken and brandToken instead. |
| `slug` | string \| null |  | URL slug for the category node. |
| `englishName` | string \| null |  | English display name when `name` is the localized translation. |
| `locale` | string \| null |  | Locale used to fetch the taxonomy (e.g. `en`). |
| `state` | string \| null |  | Product or variant lifecycle state, such as FOR_SALE. On brand rows, this is the geographic state or region, not an activation status. |
| `isNew` | boolean \| null |  | Whether Faire marks the product listing as new. |
| `preorderable` | boolean \| null |  | Whether the product listing indicates that preorders are available. |
| `isPreorderable` | boolean \| null |  | Whether product details indicate that preorders are available. |
| `avgBrandReviewRating` | number \| null |  | Brand average rating carried on the product tile. |
| `brandReviewCount` | integer \| null |  | Brand review count carried on the product tile. |
| `images` | array \| null |  | Available product image objects, with the preferred image first when supplied. At most 50 are retained per row. |
| `badges` | array \| null |  | Badge names on the tile (e.g. `bestseller`). |
| `brand` | object \| null |  | Nested brand summary attached to product/variant/review rows. |
| `unitMultiplier` | integer \| null |  | Required purchase quantity increment. |
| `minOrderQuantity` | integer \| null |  | Minimum number of product units per order. |
| `perStyleMinOrderQuantity` | integer \| null |  | Minimum number of units per style, when specified. |
| `variationMap` | array \| null |  | Available option dimensions, such as size or color. |
| `testerPrice` | object \| null |  | Available tester price, with amountCents in minor currency units and its currency code. |
| `importShipmentInfo` | object \| string \| null |  | Import shipment information as supplied by Faire. It may be a text label or an object. |
| `taxonomyType` | object \| null |  | Product classification reported by Faire. |
| `description` | string \| null |  | Available product or brand description. |
| `options` | array \| null |  | Purchase-option data is not embedded in this Actor's product rows. Enable expandVariants to receive available options as separate rows. |
| `reviews` | array \| null |  | Review data is not embedded in this Actor's product rows. Enable includeReviews to receive available product reviews as separate rows. |
| `optionToken` | string \| null |  | Purchase option token (po_*). Identifier for rowType=variant rows. |
| `displayName` | string \| null |  | Display name of an option/variant row. |
| `sku` | string \| null |  | Brand-assigned stock-keeping unit for the purchase option. |
| `variations` | array \| null |  | Dimension combination on a variant row (e.g. size=XL, color=red). |
| `retailPrice` | object \| null |  | Retail price for the variant (money object). |
| `retailPriceCents` | integer \| null |  | Retail price in cents for the variant. |
| `prices` | array \| null |  | Available price entries for the variant. Retailer-only wholesale tiers are not provided by this guest-data Actor. |
| `wholesalePriceByQuantityList` | array \| null |  | Wholesale quantity-price tiers. Retailer-only pricing is unavailable in guest data; do not rely on this field for wholesale prices. |
| `hasTesters` | boolean \| null |  | Whether the variant has a tester SKU. |
| `soldInPrePacks` | boolean \| null |  | Whether the variant is sold only as pre-packs. |
| `active` | boolean \| null |  | Variant active flag. |
| `lifecycleState` | string \| null |  | Lifecycle state on variant rows (mirrors `state` on options). |
| `brandAvailability` | string \| null |  | Brand availability status inherited on the variant. |
| `orderabilityType` | string \| null |  | Orderability classification on the variant. |
| `measurements` | object \| null |  | Product-level measurements object. |
| `caseMeasurements` | object \| null |  | Case/pre-pack measurements object. |
| `imageUrl` | string \| null |  | Primary variant image URL (first entry of the option's images). |
| `reviewToken` | string \| null |  | Source review identifier beginning with pr_, when Faire supplies one. |
| `rating` | number \| null |  | Numeric review rating. |
| `comment` | string \| null |  | Product-review body text. |
| `translatedComment` | string \| null |  | Translated review text when the source provides one. |
| `reviewer` | object \| null |  | Reviewer information supplied with the review, when available. |
| `brandInfo` | object \| null |  | Brand information supplied with the review. |
| `reply` | object \| null |  | Brand reply to the review, when supplied. |
| `createdAt` | string \| integer \| null |  | Creation timestamp. String ISO for reviews; epoch milliseconds on brand rows. |
| `productName` | string \| null |  | Parent product display name copied onto variant/review rows. |
| `productUrl` | string \| null |  | Parent product URL copied onto variant/review rows. |
| `basedIn` | string \| null |  | Brand country as reported by Faire, usually a three-letter code. |
| `city` | string \| null |  | Brand city when supplied. rawLocation preserves any original location text. |
| `rawLocation` | string \| null |  | Unprocessed `raw_location` string (e.g. `Vernon, California`). |
| `madeIn` | string \| null |  | Country or region where the brand manufactures its products. |
| `primaryCategory` | string \| null |  | Brand's main category. |
| `minimumOrderAmount` | object \| null |  | Brand minimum order amount (money). |
| `leadTimeDays` | integer \| object \| null |  | Reported lead time in days, either a single number or a lower and upper range. |
| `ownerFirstName` | string \| null |  | Brand owner's first name when supplied. This is not a full contact name. |
| `creationYear` | integer \| null |  | Brand founding year. |
| `websiteUrl` | string \| null |  | Brand's official website when supplied. |
| `instagramHandle` | string \| null |  | Brand's Instagram handle when supplied. |
| `averageRating` | number \| null |  | Average brand rating reported by Faire. |
| `numberOfReviews` | integer \| null |  | Brand review count. |
| `activeProductsCount` | integer \| null |  | Number of active or published products reported for the brand. |
| `womenOwned` | boolean \| null |  | Whether Faire marks the brand as women-owned. |
| `handMade` | boolean \| null |  | Whether Faire marks the brand as handmade. |
| `soldOnAmazon` | boolean \| null |  | Whether Faire indicates that the brand sells on Amazon. |
| `isTopShop` | boolean \| null |  | Whether Faire marks the brand as a Top Shop. |
| `tags` | array \| null |  | Available brand tags as a list of strings. |
| `tokenAlias` | string \| null |  | Alternative brand name used in URLs, when supplied. |
| `reviewsSummary` | object \| null |  | Available aggregate brand-review information. |
| `businessIdentifiers` | object \| null |  | Business identifiers (EIN, tax ids, etc.). |
| `certifications` | array \| null |  | Brand certifications list. |
| `memberships` | array \| null |  | Brand memberships list. |
| `activePromoCollections` | array \| null |  | Available promotional collections associated with the brand. |
| `firstOrderMinimum` | object \| null |  | First-order minimum (money). |
| `reorderMinimum` | object \| null |  | Reorder minimum (money). |
| `shipsFromCountry` | string \| null |  | ISO country the brand ships from. |
| `makerValues` | array \| null |  | Values or attributes attached to the brand listing. |
| `basedInCountry` | string \| null |  | Country shown on the brand listing. |
| `categories` | array \| null |  | Categories associated with the brand. |
| `insiderBenefits` | object \| array \| null |  | Available information about brand benefits. |
| `profileImage` | string \| object \| null |  | Brand profile image as supplied, either a URL or an image object. |
| `phones` | array \| null |  | Phone numbers are not supplied by the guest pages handled here. Missing values have an explanation in leadAbsences. |
| `emails` | array \| null |  | Email addresses are not supplied by the guest pages handled here. Missing values have an explanation in leadAbsences. |
| `address` | object \| null |  | Available brand location fields. Guest data does not supply street, unit or postal-code details. |
| `geo` | object \| null |  | Coordinates are unavailable from the guest pages handled here. |
| `person` | object \| null |  | Owner name and role when a first name is available. This is not a complete personal contact record. |
| `org` | object \| null |  | Brand name and identifier when available. Missing names are explained in leadAbsences. |
| `web` | object \| null |  | Brand website and available Instagram information. |
| `leadSource` | string \| null |  | Source context for brand information: entity for a brand page, detail for a product page, or search for a listing. |
| `leadReveal` | string \| null |  | Whether contact details can be revealed; absent for the guest pages handled here. |
| `leadAbsences` | object \| null |  | Reasons for missing contact fields, indicating whether a field is not exposed on this source, requires retailer login, or is absent on this row. |
| `weightKg` | number \| null |  | Item or option weight converted to kilograms when Faire provides mass measurements; null when unavailable. |
| `isFoodAndBeverage` | boolean \| null |  | Whether Faire classifies the product under Food and Beverage. |
| `variantCount` | integer \| null |  | Total number of purchase options (variants) on an enriched product row. |
| `qualityRating` | number \| null |  | Brand product-quality sub-rating (0 to 5) from aggregate brand review metrics. |
| `communicationRating` | number \| null |  | Brand communication sub-rating (0 to 5) from aggregate brand review metrics. |
| `fulfillmentRating` | number \| null |  | Brand shipping and fulfillment sub-rating (0 to 5) from aggregate brand review metrics. |
| `ratingDistribution` | object \| null |  | Star-rating review counts keyed by rating string ('1' through '5') when aggregate brand review metrics are available. |
| `hasNewProducts` | boolean \| null |  | Whether the brand listing indicates newly added products. |
| `newProductsCount` | integer \| null |  | Reported count of newly added products on the brand listing, when available. |

## Sample preview

All 3 rows of the free sample, one column per line; personal contact columns removed and emails masked. [Full sample CSV](https://shop.opendata.best/samples/faire-wholesale.csv)

| Column | Row 1 | Row 2 | Row 3 |
|---|---|---|---|
| `recordType` | product | product | product |
| `productToken` | p_ckdwskq6tp | p_fmey5s2ha2 | p_vt785jberz |
| `brandToken` | b_dnbs7j2hdx | b_4j849b8nd5 | b_yfymgc4q22 |
| `name` | Sofia Antikljus 4 Packs Wine red | Candle glass with cloche - Véra 160g | Candle Card - Twisted candle - Just Because I Love You |
| `title` | Sofia Antikljus 4 Packs Wine red | Candle glass with cloche - Véra 160g | Candle Card - Twisted candle - Just Because I Love You |
| `state` | FOR_SALE | FOR_SALE | FOR_SALE |
| `isNew` |  |  |  |
| `preorderable` |  |  |  |
| `avgBrandReviewRating` |  |  |  |
| `brandReviewCount` |  |  |  |
| `minOptionRetailPrice` |  |  |  |
| `images` | [{"token":"i_6zv4y385xe","url":"https://cdn.faire.com/fastly/c0d73d363e79c57de0… | [{"token":"i_7yx4wyvz3k","url":"https://cdn.faire.com/fastly/2876ec78a76efc2599… | [{"token":"i_nak7nhsuzx","url":"https://cdn.faire.com/fastly/d286ff3ef5b70a6c55… |
| `badges` | ["NEW_BADGE"] | ["NEW_BADGE"] | ["NEW_BADGE"] |
| `brand` | {"token":"b_dnbs7j2hdx","name":"Liljeholmens Stearinfabrik","minimumOrderAmount… | {"token":"b_4j849b8nd5","name":"Labogie","minimumOrderAmount":{"amountCents":11… | {"token":"b_yfymgc4q22","name":"Palette Amsterdam","minimumOrderAmount":{"amoun… |
| `navigationPath` | Home decor/Candles & holders/Candles | Home decor/Candles & holders/Candles | Home decor/Candles & holders/Candles |
| `page` | 1 | 1 | 1 |
| `url` | https://www.faire.com/product/p_ckdwskq6tp | https://www.faire.com/product/p_fmey5s2ha2 | https://www.faire.com/product/p_vt785jberz |
| `contentDepth` | guest_preview | guest_preview | guest_preview |
| `source` | www.faire.com | www.faire.com | www.faire.com |
| `address` | {"street":null,"unit":null,"locality":"Sweden","region":null,"postalCode":null,… | {"street":null,"unit":null,"locality":"Bordeaux","region":"France","postalCode"… | {"street":null,"unit":null,"locality":"Amsterdam","region":"Netherlands","posta… |
| `geo` |  |  |  |
| `org` | {"name":"Liljeholmens Stearinfabrik","id":"b_dnbs7j2hdx"} | {"name":"Labogie","id":"b_4j849b8nd5"} | {"name":"Palette Amsterdam","id":"b_yfymgc4q22"} |
| `web` | {"website":null,"socials":[]} | {"website":null,"socials":[]} | {"website":null,"socials":[]} |
| `leadSource` | detail | detail | detail |
| `leadReveal` | absent | absent | absent |
| `leadAbsences` | {"phones":"not_verified (recon: Faire brand page, /api/brand and product brand … | {"phones":"not_verified (recon: Faire brand page, /api/brand and product brand … | {"phones":"not_verified (recon: Faire brand page, /api/brand and product brand … |
| `unitMultiplier` | 10 | 1 | 8 |
| `minOrderQuantity` | 10 | 1 | 8 |
| `perStyleMinOrderQuantity` | 0 | 0 | 0 |
| `importShipmentInfo` | Ships from Sweden | Ships from France | Ships from Belgium |
| `isPreorderable` | false | false | false |
| `taxonomyType` | {"token":"tt_avatmr9z5t","name":"Tapered Candle/Candlestick"} | {"token":"tt_50six9uapb","name":"Jar/Filled Candle"} | {"token":"tt_avatmr9z5t","name":"Tapered Candle/Candlestick"} |
| `description` | Liljeholmen’s Sofia Antique Candles, 36 cm, are extra-long, elegant stearin can… | Make your own scented candle in our brand-new Véra container, a clear candle gl… | We are proud to introduce our Candle Cards Collection! The card you light. A li… |
| `weightKg` | 0.402 | 0.7 | 0.1 |
| `isFoodAndBeverage` | false | false | false |
| `variantCount` | 1 | 1 | 1 |
| `enriched` | true | true | true |
| `rowType` | product | product | product |
| `id` | p_ckdwskq6tp | p_fmey5s2ha2 | p_vt785jberz |
| `country` | USA | USA | USA |
| `marketCurrency` | USD | USD | USD |
| `optionCount` | 1 | 1 | 1 |
| `optionPriceMin` | 10.76 | 12.08 | 9.83 |
| `optionPriceMax` | 10.76 | 12.08 | 9.83 |
| `optionPriceCurrency` | USD | USD | USD |
| `addressCheck` | {"status":"ok","precision":"country","countryCode":"US","notes":["locality_not_… | {"status":"ok","precision":"country","countryCode":"US","notes":["locality_not_… | {"status":"ok","precision":"city","countryCode":"US","reference":{"city":"Amste… |

Restricted wholesale prices and unpublished tester prices can be empty; the sample hides the brand owner’s first name.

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
Use the OpenData MCP server to collect Faire Wholesale Products data. Request: Product keyword or category: candles. Return up to 20 rows (one row per entity) as a table with these columns: productToken, brandToken, name, title, state, isNew, preorderable, avgBrandReviewRating, brandReviewCount, minOptionRetailPrice. Tell me how many rows were delivered and what they cost before showing them.
```

**Prompt to analyse the CSV**

```text
I attached a CSV export of Faire Wholesale Products (46 columns, one row per entity). Sort by minimum order quantity to compare the smallest orders you can place. Compare prices across product options for products in the same category. Filter by the import shipping note to compare where products ship from. Use only the values in the file and point out empty columns instead of guessing. Note: Restricted wholesale prices and unpublished tester prices can be empty; the sample hides the brand owner’s first name.
```

## n8n, Clay and Make

All three run `lentic_clockss/faire-scraper` with your Apify token; cap spending with `maxTotalChargeUsd`.

**Apify API**

```bash
curl -X POST "https://api.apify.com/v2/acts/lentic_clockss~faire-scraper/run-sync-get-dataset-items?maxTotalChargeUsd=1" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"categoryPath": "Pets", "maxResults": 3}'
```

**n8n**: Apify node ([integration docs](https://docs.apify.com/platform/integrations/n8n)) → *Run an Actor and get dataset* → Actor `lentic_clockss/faire-scraper` → paste the example input. Or the [n8n-nodes-opendata-actors](https://github.com/kaneliu120/n8n-nodes-opendata-actors) community node with *Max Total Charge (USD)* (`maxTotalChargeUsd`, default $1).

**Clay**: *Run Apify Actor* ([Clay × Apify](https://www.clay.com/integrations/data-provider/apify)); replace the `{{…}}` placeholder with a column reference.

```json
{
  "actorId": "lentic_clockss/faire-scraper",
  "input": {
    "categoryPath": "Pets",
    "maxResults": 3,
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
- Apify: $0.003 per delivered row (Free plan) plus a $0.005 start event per GB of memory.
- MCP gateway: $0.005 per delivered row (prepaid OpenData balance).
- x402: $0.003 per delivered row in USDC on Base.

### How much does it cost to scrape Faire?

The Actor uses pay-per-event pricing: **$0.005 per start event** plus a charge per delivered row. Start events scale with memory at one per GB (minimum one); at the default **512 MB**, one start costs **$0.005**. Platform usage is included.

| Apify plan | Price per row | Price per 1,000 rows |
| --- | --- | --- |
| Free | $0.003 | $3.00 |
| Starter | $0.0027 | $2.70 |
| Scale | $0.0024 | $2.40 |
| Business | $0.0021 | $2.10 |
| Platinum | $0.0021 | $2.10 |
| Diamond | $0.0021 | $2.10 |

- `maxResults` applies to each URL or selected target. The default is 70; larger requests are collected in parts of 70.
- All row types count toward the allowance.
- Free Apify accounts are limited to 200 rows per run and 10 runs of this Actor. These are developer-set limits.
- **Maximum cost per run** (`maxTotalChargeUsd` in the API) limits the whole run's spend, including the start fee, and can reduce the rows delivered.
- The Apify Free plan includes **$5.00** in monthly usage credit, about **1,666 rows** at `$0.003` per row.

Example: two URLs delivering 3 rows each is 6 billable rows; on the Free plan with one 512 MB start, `6 × $0.003 + $0.005 = $0.023`.

### Limitations

- Prices visible only to approved retailers may be hidden on public pages and stay empty rather than being filled in.
- Wholesale ordering, retailer account applications and private brand correspondence are excluded.
- You can request up to 100,000 rows per order; there are no state, region, single-brand, preorder or price filters.

- Guest-visible catalog data only; no private accounts, retailer-only prices or guaranteed contacts.
- Market selection does not guarantee stock, shipping eligibility or full coverage.
- `maxPages`/`autoPaginate` are not strict limits: collection may keep paging to fill `maxResults`.
- Sort/filter effects depend on the source; pagination can end early.
- Search terms are not translated.
- Collection failures can produce no rows. A plain (not graceful) abort stops the run immediately and delivers nothing.

#### Error codes

| Code | Meaning |
| --- | --- |
| `INVALID_INPUT` | An input field is wrong; the message names the fix. |
| `TARGET_BLOCKED` | Faire refused the request. Retry later. |
| `RATE_LIMITED` | Faire asked for fewer requests. Retry later. |
| `UPSTREAM_5XX` | Faire returned a server error. |
| `TARGET_UNREACHABLE` | Faire could not be reached. |
| `EMPTY_RESULT` | Nothing matched the target or filters. |
| `QUOTA_EXCEEDED` | Free-plan or spending limit reached. |

## FAQ

**What information is in the Faire wholesale file?**

Each row describes one wholesale product, with its name, description, photos and link. You can compare brands, order minimums and prices across product options, plus availability and shipping notes. Tester prices can be empty if not public. A brand owner’s first name may appear if published. Founder phone numbers and emails are excluded. The sample on this page shows the exact column names.

**How do I order Faire brands for one product category?**

Enter a product category or keyword in Product keyword or category, for example home fragrance, artisan bath and body, gourmet food or specialty stationery. There is no state or region filter; under Faire market you can pick United States, Canada, United Kingdom or Australia, and the United States is used when it is left empty. There is no filter for a single brand, preorder status or price, but preorder availability and the price columns let you narrow the list in a spreadsheet.

**Are wholesale prices that need a Faire retailer login included?**

No. Prices that only an approved retailer can see may be hidden on the open pages, and those cells stay empty rather than filled in. Coverage is public Faire shop pages and product listings, with brands mainly in the US, Canada, the UK and Europe. Placing wholesale orders is not part of it; rows can include the brand owner's first name where Faire shows it. Up to 100,000 rows per order.

**How can a boutique compare candle brands on Faire by tester price and MOQ?**

Order a category, for example scented candles or home fragrance, and the number of products you want. Compare brands by minimum order quantity and any public tester prices before opening their shop pages. You can also compare product status and whether preorders are allowed. Use a narrower keyword, such as soy candles, for a tighter list.

**How long does a Faire wholesale list take to be delivered?**

Brand and product pages are read after you order, so any public tester prices and preorder availability reflect what Faire shows then. Most orders arrive within 24–48 hours of payment, and delivery happens within 72 hours at the latest; you download the file from your order page. If the category has fewer products than you paid for, the missing rows are credited to your account balance automatically.

**Is it legal to scrape Faire?**

Public availability is not permission for every use. Check Faire's terms and data-protection law; personal data needs a lawful basis.

**Why did my run end as ABORTED?**

A short timeout ends SUCCEEDED with partial results. ABORTED means the run was aborted; use Abort gracefully to keep the rows and get a cursor.

**Which markets and currencies are supported?**

46 markets, with prices in USD , GBP , EUR , CAD or AUD ; each row shows marketCurrency .

**How many results can I get?**

Request 1–5,000 rows per input with maxResults ; availability, free-plan limits and the cost cap can reduce delivery.

**Why are some fields empty?**

Faire does not expose every field to guests. Listing rows can be sparse when details are unavailable or enrichDetails is off; missing option counts mean unknown, not zero.

**Do I get wholesale login prices?**

No. Available retail or tester prices are not retailer-only wholesale price tiers. A guest_full label means fuller guest detail, not authenticated access.

**Can I use URLs instead of tokens?**

Yes. Put Faire category, discover, brand, product or suppliers links in startUrls . Faire subdomain links such as fr.faire.com are normalized to www.faire.com , and the subdomain's market is kept as country .

## Related b2b & suppliers sources

- [Europages Companies | European Suppliers & Categories](europages-com.md)
- [Global Sources Supplier Products | Company & Country](globalsources-com.md)
- [IndiaMART Supplier Listings | Prices, Companies & Cities](indiamart-com.md)
- [iPROS | Japan B2B products and companies](ipros-com.md)
- [Kompass B2B Company Directory | Activities & Company Types](kompass-com.md)
- [MonotaRO Catalog Products | Yen Prices, Brands & Specs](monotaro-com.md)
- [Thomasnet US Supplier Profiles | Sales, Staff & Headings](thomasnet-com.md)
- [Xometry Capability Pages | Processes, Materials & Cases](xometry-com.md)

_Generated 2026-11-30 from the live shop catalog, the Actor schemas and README, and the channel configs. Every link returned HTTP 200 when generated._
