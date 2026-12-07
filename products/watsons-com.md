# Watsons Products | PH HK TW TH Prices & Brands

**屈臣氏商品表｜港台菲泰多站点售价与品牌**

E-commerce / 电商 · Source: watsons.com.ph · Full web page: [https://kaneliu120.github.io/datasets/watsons-com/](https://kaneliu120.github.io/datasets/watsons-com/)

A spreadsheet of products from the Watsons online shops in Hong Kong, Taiwan, the Philippines and Thailand, with current and old prices, brands, ratings and links, collected after you order.

| | |
|---|---|
| Coverage | Watsons products, guest prices, reviews, categories, brands and physical store directories across 9 APAC and Turkey markets, one row per entity. |
| Collection modes | Auto (infer from the fields you fill) (`auto`), Keyword search (`search`), Category products (/c/) (`category`), Product details (`product`), Product reviews (`reviews`), Category and brand discovery (`taxonomies`), Brand listing (`brand`), Store listings (`stores`), Market store settings (one row per market) (`basestores`), Products from known starting points (`enumerate`), Trending search keywords (`hot_keywords`) |
| Markets (11) | Philippines (watsons.com.ph), Hong Kong (watsons.com.hk), Taiwan (watsons.com.tw), Thailand (watsons.co.th), Singapore (watsons.com.sg), Malaysia (watsons.com.my), Vietnam (watsons.vn), Indonesia (watsons.co.id), Turkey (watsons.com.tr — stores only), United Arab Emirates (watsons.ae), Saudi Arabia (watsons.sa) |
| Row contract | 1 row = 1 entity. Each row is one product shown in public Watsons search results for your Search words. |
| Output fields | 117 documented; free sample has 10 columns |
| Order size | 1–100,000 rows per shop order (default 200) |

## Where to get it

| Channel | Link |
|---|---|
| OpenData Shop | [Order as CSV or Excel (English product page)](https://shop.opendata.best/products/watsons-price-list) |
| OpenData Shop | [中文商品页](https://shop.opendata.best/products/watsons-price-list?lang=zh) |
| Free sample | [Online sample preview](https://shop.opendata.best/samples/watsons-price-list) |
| Free sample | [Download the sample CSV (no login)](https://shop.opendata.best/samples/watsons-price-list.csv) |
| Claude | [Connect Claude to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-claude) |
| Gemini | [Connect Gemini CLI to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-gemini) |
| MCP gateway | [OpenAPI description of this source's MCP tool](https://ai.opendata.best/s/watsons-com/openapi.json) |
| Apify Store | [Apify Actor watsons-scraper](https://apify.com/lentic_clockss/watsons-scraper) |
| x402 (USDC on Base) | [OpenAPI description, pay per row without an account](https://x402.opendata.best/s/watsons-com/openapi.json) |
| RapidAPI | [RapidAPI listing (OpenData Best-Default team)](https://rapidapi.com/opendata-best-opendata-best-default/api/watsons-asia-pacific-products-and-reviews) |
| API.market | [API.market listing](https://api.market/store/opendata-best/watsons-apac) |
| APIHub.io gateway | [OpenAPI 3.0 description of the APIHub.io gateway](https://ah-watsons-com.opendata.best/s/watsons-com/openapi.json) |
| n8n | [n8n-nodes-opendata-actors (OpenData Catalog node, source watsons-com)](https://www.npmjs.com/package/n8n-nodes-opendata-actors) |
| Wiki | [Encyclopedia article for this Actor / Worker](https://kaneliu120.github.io/wiki/actors/watsons-com/) |
| Wiki | [Directory of all public Apify Actors and Workers](https://kaneliu120.github.io/wiki/apify-actors/) |
| Hugging Face | [Sample CSV on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/samples/watsons-price-list.csv) |
| Hugging Face | [Product documentation on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/products/watsons-com.md) |
| Web page | [https://kaneliu120.github.io/datasets/watsons-com/](https://kaneliu120.github.io/datasets/watsons-com/) |

MCP endpoint for this source: `https://ai.opendata.best/s/watsons-com/mcp` · all sources: `https://ai.opendata.best/mcp` (MCP clients only).

API.market native MCP endpoint: `https://api.market/api/mcp/opendata-best/watsons-apac` (API.market key required).

x402 pay-per-call endpoint: `https://x402.opendata.best/s/watsons-com/v1/search` (402 quote, USDC on Base).

## Overview

You get a file with one row per product shown in public Watsons online-shop search results for your keyword or brand.

Product names and brands help you compare items, with product and brand-page links for review. Current and previous prices show markdowns in the country site’s local currency. Average ratings and review counts help you compare customer feedback. Country site details let you keep markets apart when combining files.

Coverage includes the Philippines, Hong Kong, Taiwan and Thailand, with Traditional Chinese titles in Taiwan and Thai titles in Thailand.

### What the file contains

- **Products and brands.** You can see product names and brands, with links to product and brand pages to review the range.
- **Prices and markdowns.** You get current and previous prices in the local currency to compare advertised markdowns.
- **Ratings and country sites.** You can compare average ratings and review counts and see which country site each product came from.

### What does Watsons Scraper do?

Watsons Scraper collects public, guest-accessible data for product research, assortment comparisons and price monitoring. It does not log into a Watsons account; member and flash-sale prices appear only where the storefront shows them publicly. Unofficial, not affiliated with Watsons or A.S. Watson Group.

- **Product modes:** `search`, `category`, `product` and `brand` return product rows.
- **Reviews:** `reviews` returns reviews for one product, or for several products in `productCodes` (each code gets its own row allowance). `enrichReviews` adds review rows to product modes (off by default); reviews are billed like other rows.
- **Discovery:** `taxonomies` returns categories and brands; `enumerate` collects products from known starting points.
- **Trending keywords:** `hot_keywords` returns popular search terms where a storefront exposes them; availability varies by market.
- **Stores:** `stores` returns available physical store listings in Asia-Pacific and Turkey, not complete directories. `basestores` returns one row of store settings.
- **Markets:** `ph`, `hk`, `tw`, `th`, `sg`, `my`, `vn`, `id`, `tr`, `ae` and `sa`. Product and catalog modes cover Asia-Pacific, UAE and Saudi Arabia; reviews and trending keywords cover Asia-Pacific; Turkey supports store listings only.

### What data can you extract from Watsons?

Each row represents one entity. Use `rowType` to distinguish products, reviews, categories, brands, stores, market store settings (`basestore`) and trending keywords. Fields vary by row type and by what Watsons exposes.

#### Product rows

| Field | Description | Example |
| --- | --- | --- |
| `rowType` | Entity type | `product` |
| `id` | Product identity including market | `ph:BP_10098771` |
| `productCode` | Watsons product code | `BP_10098771` |
| `title` | Product name | `Example Sunscreen SPF50` |
| `brand` | Displayed brand | `Example Brand` |
| `ean` | Barcode, if supplied | `null` |
| `price` | Guest price | `599` |
| `priceFormatted` | Displayed price | `PHP 599.00` |
| `oldPrice` | Previous price, if supplied | `null` |
| `currency` | Storefront currency | `PHP` |
| `memberPrice` | Publicly displayed member price, if any | `549` |
| `eliteMemberPrice` | Publicly displayed elite-member price, if any | `null` |
| `flashSalePrice` | Flash-sale price, if a flash sale is running | `null` |
| `discountAmount` / `discountPercent` | Saving against the previous price | `50` / `8.3` |
| `onSale` | Whether a reduced price is shown | `true` |
| `promotionTitle` | Displayed promotion text | `Buy 2 Save 10%` |
| `promotionStart` / `promotionEnd` | Promotion window, when supplied | `2026-11-01` |
| `multiBuy` | Multi-buy offer details, when supplied | `null` |
| `size` | Pack size or volume | `50ml` |
| `sellQuantity` | Reported quantity sold, when supplied | `120` |
| `countryOfOrigin` | Country of origin, when supplied | `Korea` |
| `stockStatus` | Reported stock status | `inStock` |
| `stockLevel` | Reported stock level, when supplied | `null` |
| `averageRating` | Average product rating | `4.5` |
| `reviewCount` | Reported review count | `12` |
| `imageUrl` | Main product image | `https://...` |
| `url` | Product link | `https://www.watsons.com.ph/p/BP_10098771` |

#### Review rows

Review rows have `rowType: "review"` and retain their product association.

| Field | Description | Example |
| --- | --- | --- |
| `reviewId` | Source review identifier | `example-review-1` |
| `productId` | Parent product identity | `ph:BP_10098771` |
| `productName` | Parent product name | `Example Sunscreen SPF50` |
| `headline` | Review heading, `null` if empty | `Easy to apply` |
| `reviewToken` | Site placeholder of an empty heading | `review-10098771` |
| `comment` | Review text | `Example review text` |
| `rating` | Review score | `5` |

#### Category rows

| Field | Description | Example |
| --- | --- | --- |
| `categoryCode` | Code for a category in this market | `031130` |
| `title` | Category name | `Example category` |
| `parentCode` | Parent category code, if any | `030000` |

#### Brand rows

| Field | Description | Example |
| --- | --- | --- |
| `brandCode` | Brand token for a later brand input | `ANUA` |
| `title` | Brand name | `ANUA` |

#### Store rows

| Field | Description | Example |
| --- | --- | --- |
| `storeCode` | Store identifier | `example-store` |
| `storeName` | Displayed store name | `Example branch` |
| `address1` | First address line, when present | `Example shopping centre` |
| `phone` | Public store telephone, when present | `+1 555 0100` |
| `district` | District or area, when present | `Example district` |
| `pickupAvailable` | Whether store pickup is offered, when present | `true` |
| `url` | Store page link (Turkey only) | `https://www.watsons.com.tr/store/example-store` |

#### Market store settings rows (`basestores`)

| Field | Description | Example |
| --- | --- | --- |
| `baseStoreId` | Storefront site identifier | `wtcph` |
| `currencies` | Currency codes the storefront uses | `["PHP"]` |
| `languages` | Language codes the storefront offers | `["en"]` |
| `deliveryCountries` | Countries the storefront delivers to | `["PH"]` |
| `deliveryModes` | Delivery options | `[{"code": "HomeDelivery-wtcph"}]` |

#### Trending keyword rows

| Field | Description | Example |
| --- | --- | --- |
| `keyword` | Popular search term | `sunscreen` |
| `rank` | Position in the storefront's list | `1` |
| `trend` | Reported trend, when supplied | `up` |

### How to scrape Watsons

1. Open Watsons Scraper in Apify Console.
2. Fill one target (such as `keyword`), choose `market`, leave `mode` as `auto`, and set `maxResults` to `3`.
3. Click **Start**, then export the dataset or read it via API.

An empty input (`{}`) starts a billed sample `vitamin` search in the Philippines (`maxResults: 3`). One target selects the mode automatically (precedence: `startUrls`, `productCode`, `productCodes`, `categoryCode`, `brandCode`, `keyword`, `searchQueries`).

- **Search:** `keyword` for one phrase or `searchQueries` for several (each query gets its own `maxResults` allowance).
- **Category:** market-specific `/c/` `categoryCode` (`/lc/` shelf URLs are rejected).
- **Product:** `productCode` such as `BP_10098771` (numeric codes normalize to `BP_`).
- **Reviews:** `mode: "reviews"` with `productCode` or batch `productCodes` (each code its own allowance), optional `reviewPageSize` (1–200); or `enrichReviews: true` on product modes.
- **Brand:** token from `/all-brands/b/{token}/...` (e.g. `ANUA`), not a numeric product-brand ID.
- **Taxonomies & Trending:** `mode: "taxonomies"` lists categories/brands; `mode: "hot_keywords"` returns trending terms. Neither needs a target field.
- **Stores & Base stores:** `mode: "stores"` (the only mode for Turkey `tr`) lists physical stores; `mode: "basestores"` returns market store settings.
- **Enumerate:** `mode: "enumerate"` expands known starting points (`kind`, `maxSeeds`); not a full-catalog guarantee.
- **Change monitoring:** `emitUnchanged: false` with optional `snapshotKey` (default `PRICE_SNAPSHOT`) skips unchanged rows and their charges; `RUN_SUMMARY` reports `changedRows` and `unchangedRowsSkipped`.

### What you can do with it

- Compare current and previous prices to find markdowns.
- Filter by brand to compare products from the same maker.
- Sort by review count to compare the amount of customer feedback.

### Why use this Watsons scraper?

- **Pay per delivered row:** pages attempted are not billed as rows; a start fee applies separately.
- **Keep delivered data:**A run that reaches its timeout delivers the rows collected so far and gives you a cursor to continue.
- **Trace input choices:** inspect `INPUT_REPORT` rather than guessing which mode was selected.
- **Compare several inputs:** submit multiple queries or URLs with a row allowance for each.
- **No proxy setup:** you do not need to configure proxies, provide cookies or supply a Watsons login.

## 中文说明

每条是按你所填“搜索词”找到的屈臣氏公开搜索商品。选择“Watsons 国家站”和“排序方式”，比较匹配商品的当地价格、品牌和顾客反馈。

你会得到一份文件，每条是按你的关键词或品牌在屈臣氏公开网店搜索结果中显示的一件商品。

商品名称和品牌方便比较商品，商品与品牌页面链接供你进一步查看。现价和原价以该国家站的当地币种标示，说明降价幅度。平均评分和评价数方便比较顾客反馈。国家站信息让你合并文件时仍能区分各个市场。

覆盖菲律宾、中国香港、中国台湾和泰国，中国台湾的商品标题为繁体中文，泰国的商品标题为泰文。

- **商品与品牌**：你可以查看商品名称和品牌，通过商品及品牌页面链接了解商品范围。
- **价格与降价**：你会得到以当地币种标示的现价和原价，方便比较公布的降价幅度。
- **评分与国家站**：你可以比较平均评分和评价数，并查看每件商品来自哪个国家站。

**用法**

- 比较现价与原价，查找降价商品。
- 按品牌筛选，比较同一厂商的商品。
- 按评价数排序，比较顾客反馈的数量。

**限制**

- 每个订单限菲律宾、中国香港、中国台湾或泰国的一个站点，不覆盖中国大陆门店和其他屈臣氏市场。
- 不提供按类目代码浏览或单独的品牌筛选；请改在“搜索词”中填品牌。
- 不包含会员积分、私人优惠券、门店电话和经理邮箱，也不代为购买。
- 可订购 1 至 100,000 条，价格使用当地币种；“排序方式”留空时，最相关的商品排在前面。

## Input parameters

All 22 parameters of the Apify Actor `lentic_clockss/watsons-scraper` (from its input schema).

| Parameter | Title | Type | Default / allowed | What it does |
|---|---|---|---|---|
| `mode` | Mode | string | default `"auto"`; one of `auto`, `search`, `category`, `product`, `reviews`, `taxonomies`, `brand`, `stores`, `basestores`, `enumerate`, `hot_keywords` | Auto selects the mode from your URL, product code, category code, brand token or search phrase. Taxonomies, stores, base stores and enumerate need only a market. |
| `keyword` | Keyword | string | — | One search phrase, such as vitamin. Auto selects search when this field supplies the target. |
| `searchQueries` | Search queries | array | — | A list of search phrases instead of a single keyword. Each query has its own maxResults row allowance. |
| `startUrls` | Start URLs | array | — | Watsons search, /c/ or /collections/ category, /p/ or /products/ product, or /all-brands/b/ URLs from the supported storefronts. Each URL determines its market and mode and has its own maxResults allowance; /lc/ shelves are rejected. |
| `categoryCode` | Category code | string | — | Use a category code from a /c/ URL (such as PH 031130 or TW 10450703) or a /collections/ handle on UAE/Saudi storefronts. Codes are not interchangeable across markets; put full URLs in Start URLs instead. |
| `productCode` | Product code | string | — | Product code for product details or reviews, such as BP_10098771 (or a product handle on UAE/Saudi storefronts). Numeric codes are normalized to the BP_ form. |
| `productCodes` | Product codes (batch) | array | — | Multiple Watsons product codes for batch product or reviews collection (e.g. BP_10098771). Each product code has its own maxResults row allowance. |
| `brandCode` | Brand code | string | — | Use the brand token from /all-brands/b/{token}/..., such as ANUA. Do not use a numeric brand identifier from a product row. |
| `maxResults` | Max results per input | integer | default `70`; 1–20000 | Maximum rows per input: default 70, with larger requests collected in parts of up to 70; all row types share the allowance and the run stops at your maximum charge. Free-plan users are limited to 200 rows per run and 10 runs of this Actor. |
| `market` | Market | string | default `"ph"`; one of `ph`, `hk`, `tw`, `th`, `sg`, `my`, `vn`, `id`, `tr`, `ae`, `sa` | Select the Watsons storefront for codes and search phrases; a start URL selects its own market. Product availability and category codes vary by market. |
| `locale` | Locale | string | — | Optional storefront language: Hong Kong accepts en, zh-hk or zh-cn; Thailand accepts th or en. Leave empty for the market default, such as en for the Philippines or zh-tw for Taiwan. |
| `enrichReviews` | Include review rows | boolean | default `false` | Add guest review rows for the first few products when available; off by default. Each review is billed separately and shares the input's maxResults allowance. |
| `sort` | Sort | string | default `""`; one of ``, `mostRelevant`, `bestSeller`, `brand`, `new`, `topRated`, `price-asc`, `price-desc`, `flashSaleQuota` | Choose the product ordering. Empty uses mostRelevant for search and bestSeller for categories. |
| `currentPage` | Start page (0-based) | integer | default `0`; 0–2000 | Starting page for collection, counted from zero. Use 0 to begin with the first page. |
| `maxPages` | Max pages | integer | default `1`; 1–500 | Legacy page setting retained for compatibility; values above 200 are treated as 200. Current product collection continues across pages until the row allowance is reached or results end; use maxResults to limit rows. |
| `kind` | Starting-point type (enumerate only) | string | default `""`; one of ``, `category`, `brand`, `product` | Restrict enumerate to known category, brand or product starting points. Leave empty to consider all three types. |
| `maxSeeds` | Starting-point limit (enumerate only) | integer | default `10`; 1–50 | Maximum known starting points to consider in enumerate, from 1 to 50. Collection stops when the shared maxResults row allowance is reached. |
| `reviewPageSize` | Reviews per page | integer | 1–200 | Optional page size for review requests (1 to 200). Leave empty for the default. |
| `emitUnchanged` | Emit unchanged rows | boolean | default `true` | When disabled, rows whose price, stock status and promotion match the previous run snapshot in the key-value store are skipped. |
| `snapshotKey` | Snapshot key (change monitoring) | string | default `""` | Optional key-value store record name used when emitUnchanged is disabled. Defaults to PRICE_SNAPSHOT. |
| `proxyCountry` | Test country setting | string | default `""` | Leave empty. Used only by the developer for testing. |
| `cursor` | Continue from cursor | string | — | Continue a run that stopped at its time limit or was aborted gracefully: paste RUN_SUMMARY.nextCursor from that run and keep the rest of the input the same. A cursor works once and is valid for 6 hours. Usually leave empty. |

### Example input

**Example input**

```json
{
  "startUrls": [
    {
      "url": "https://www.watsons.com.ph/search?text=vitamin"
    }
  ],
  "maxResults": 3
}
```

**Example input**

```json
{
  "mode": "search",
  "market": "ph",
  "searchQueries": [
    "sunscreen",
    "serum"
  ],
  "maxResults": 3
}
```

**Example input**

```json
{
  "mode": "category",
  "market": "tw",
  "categoryCode": "10450703",
  "maxResults": 3
}
```

## Output fields

| Field | Type | Title | Description |
|---|---|---|---|
| `rowType` | string |  | Entity type: product, review, category, brand, store, basestore (market store settings) or hot_keyword. Each delivered row is billed separately. |
| `id` | string |  | Entity identifier used with rowType to distinguish rows. |
| `recordType` | string \| null |  |  |
| `uid` | string \| null |  |  |
| `productCode` | string \| null |  |  |
| `productId` | string \| null |  |  |
| `productName` | string \| null |  |  |
| `productUrl` | string \| null |  |  |
| `reviewId` | string \| null |  |  |
| `headline` | string \| null |  |  |
| `comment` | string \| null |  |  |
| `text` | string \| null |  |  |
| `rating` | number \| string \| null |  |  |
| `date` | string \| null |  |  |
| `alias` | string \| null |  |  |
| `title` | string \| null |  |  |
| `name` | string \| null |  |  |
| `elabTitle` | string \| null |  |  |
| `description` | string \| null |  |  |
| `brand` | string \| null |  |  |
| `brandCode` | string \| null |  |  |
| `categoryCode` | string \| null |  |  |
| `categories` | array \| null |  |  |
| `storeCode` | string \| null |  |  |
| `storeName` | string \| null |  |  |
| `address1` | string \| null |  |  |
| `address2` | string \| null |  |  |
| `town` | string \| null |  |  |
| `postalCode` | string \| null |  |  |
| `country` | string \| null |  |  |
| `latitude` | number \| null |  |  |
| `longitude` | number \| null |  |  |
| `phone` | string \| null |  |  |
| `locale` | string \| null |  |  |
| `lang` | string \| null |  |  |
| `price` | number \| string \| null |  |  |
| `priceFormatted` | string \| null |  |  |
| `oldPrice` | number \| string \| null |  |  |
| `currency` | string \| null |  |  |
| `stockStatus` | string \| null |  |  |
| `averageRating` | number \| string \| null |  |  |
| `reviewCount` | number \| string \| null |  |  |
| `variantCount` | number \| null |  |  |
| `variantCodes` | array \| null |  |  |
| `elabIngredients` | string \| null |  |  |
| `elabHalal` | boolean \| null |  |  |
| `elabFeatures` | string \| null |  |  |
| `pagination` | object \| null |  |  |
| `market` | string \| null |  |  |
| `url` | string \| null |  |  |
| `contentDepth` | string \| null |  |  |
| `scrapedAt` | string \| null |  |  |
| `source` | string \| null |  |  |
| `ean` | string \| null |  |  |
| `imageUrl` | string \| null |  |  |
| `memberPrice` | number \| string \| null |  |  |
| `memberPriceFormatted` | string \| null |  |  |
| `memberDiscountAmount` | number \| string \| null |  |  |
| `memberDiscountPercent` | number \| string \| null |  |  |
| `eliteMemberPrice` | number \| string \| null |  |  |
| `eliteMemberPriceFormatted` | string \| null |  |  |
| `flashSalePrice` | number \| string \| null |  |  |
| `flashSalePriceFormatted` | string \| null |  |  |
| `flashSale` | object \| boolean \| null |  |  |
| `discountAmount` | number \| string \| null |  |  |
| `discountPercent` | number \| string \| null |  |  |
| `onSale` | boolean \| null |  |  |
| `promotionFirstTag` | string \| null |  |  |
| `promotionFirstTagStartDate` | string \| number \| null |  |  |
| `promotionFirstTagEndDate` | string \| number \| null |  |  |
| `promotionTitle` | string \| null |  |  |
| `promotionStart` | string \| number \| null |  |  |
| `promotionEnd` | string \| number \| null |  |  |
| `promotion` | object \| array \| string \| null |  |  |
| `multiBuy` | object \| array \| string \| boolean \| null |  |  |
| `countryOfOrigin` | string \| null |  |  |
| `size` | string \| number \| null |  |  |
| `sellQuantity` | number \| string \| null |  |  |
| `sellQuantityMsg` | string \| null |  |  |
| `keyword` | string \| null |  | Search words of the run; empty on category and brand pages, and the popular term on hot_keyword rows. |
| `sourceQuery` | string \| null |  | Watsons internal query string of the page that listed the product. |
| `parentCode` | string \| null |  |  |
| `baseStoreId` | string \| null |  |  |
| `timezone` | string \| null |  |  |
| `defaultCurrency` | string \| null |  |  |
| `currencies` | array \| null |  |  |
| `defaultLanguage` | string \| null |  |  |
| `languages` | array \| null |  |  |
| `deliveryCountries` | array \| null |  |  |
| `deliveryModes` | array \| null |  |  |
| `maxRadiusForPosSearch` | number \| null |  |  |
| `stockLevel` | number \| string \| null |  |  |
| `inStock` | boolean \| null |  |  |
| `manufacturer` | string \| null |  |  |
| `reviewToken` | string \| null |  |  |
| `customerHashId` | string \| null |  |  |
| `approvalStatus` | string \| null |  |  |
| `replyCount` | number \| string \| null |  |  |
| `taggedComment` | string \| array \| object \| null |  |  |
| `vpCode` | string \| null |  |  |
| `isShowMyName` | boolean \| null |  |  |
| `displayTime` | object \| string \| number \| null |  |  |
| `reportable` | boolean \| null |  |  |
| `pickupAvailable` | boolean \| null |  |  |
| `pickup24Available` | boolean \| null |  |  |
| `pickupExpressEligible` | boolean \| null |  |  |
| `terminalPaymentEnabled` | boolean \| null |  |  |
| `posType` | string \| null |  |  |
| `extendedFeatures` | object \| array \| null |  |  |
| `externalId` | string \| number \| null |  |  |
| `businessName` | string \| null |  |  |
| `district` | string \| null |  |  |
| `formattedAddress` | string \| null |  |  |
| `rank` | number \| null |  |  |
| `trend` | string \| number \| null |  |  |
| `count` | number \| string \| null |  |  |
| `recommendationId` | string \| null |  |  |

## Sample preview

All 2 rows of the free sample, one column per line; personal contact columns removed and emails masked. [Full sample CSV](https://shop.opendata.best/samples/watsons-price-list.csv)

| Column | Row 1 | Row 2 |
|---|---|---|
| `title` | Ceramic pour-over kettle 1.0L | Banneton proofing basket 9 inch |
| `name` | Ceramic pour-over kettle 1.0L | Banneton proofing basket 9 inch |
| `url` | https://www.watsons.com.hk/ip/10481234 | https://www.watsons.com.hk/ip/20489901 |
| `price` | 29.99 | 18.50 |
| `currency` | USD | USD |
| `brand` | Northwind Home | Example Bakery Lab |
| `averageRating` | 4.6 | 4.4 |
| `reviewCount` | 128 | 76 |
| `siteId` | 10481234 | 20489901 |
| `uid` | 10481234 | 20489901 |

Prices use each site’s local currency; Taiwan and Thailand product titles appear in Traditional Chinese and Thai.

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
Use the OpenData MCP server to collect Watsons Products data. Request: Search words: sunscreen; Watsons country site: Philippines. Return up to 20 rows (one row per entity) as a table with these columns: title, name, url, price, currency, brand, averageRating, reviewCount, siteId, uid. Tell me how many rows were delivered and what they cost before showing them.
```

**Prompt to analyse the CSV**

```text
I attached a CSV export of Watsons Products (10 columns, one row per entity). Compare current and previous prices to find markdowns. Filter by brand to compare products from the same maker. Sort by review count to compare the amount of customer feedback. Use only the values in the file and point out empty columns instead of guessing. Note: Prices use each site’s local currency; Taiwan and Thailand product titles appear in Traditional Chinese and Thai.
```

## n8n, Clay and Make

All three run `lentic_clockss/watsons-scraper` with your Apify token; cap spending with `maxTotalChargeUsd`.

**Apify API**

```bash
curl -X POST "https://api.apify.com/v2/acts/lentic_clockss~watsons-scraper/run-sync-get-dataset-items?maxTotalChargeUsd=1" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"startUrls": [{"url": "https://www.watsons.com.ph/search?text=vitamin"}], "maxResults": 3}'
```

**n8n**: Apify node ([integration docs](https://docs.apify.com/platform/integrations/n8n)) → *Run an Actor and get dataset* → Actor `lentic_clockss/watsons-scraper` → paste the example input. Or the [n8n-nodes-opendata-actors](https://github.com/kaneliu120/n8n-nodes-opendata-actors) community node with *Max Total Charge (USD)* (`maxTotalChargeUsd`, default $1).

**Clay**: *Run Apify Actor* ([Clay × Apify](https://www.clay.com/integrations/data-provider/apify)); replace the `{{…}}` placeholder with a column reference.

```json
{
  "actorId": "lentic_clockss/watsons-scraper",
  "input": {
    "startUrls": [
      {
        "url": "https://www.watsons.com.ph/search?text=vitamin"
      }
    ],
    "maxResults": 3,
    "keyword": "{{Keyword}}"
  }
}
```

**Make**: Apify *Run an Actor* ([integration docs](https://docs.apify.com/platform/integrations/make)) with *Run synchronously* → *Get Dataset Items* (`defaultDatasetId`) → Google Sheets / CRM.

## Pricing, billing and limits

- One delivered row = one billable unit on every channel. A confirmed empty result, an input error, a source failure or a timeout creates no billable rows.
- OpenData Shop: first 1,000 rows $5.00 per 1,000, additional rows $3.00 per 1,000, $1.00 minimum. Missing rows are credited to your account balance automatically ([refund policy](https://shop.opendata.best/pages/refund)).
- MCP gateway: $0.005 per delivered row (prepaid OpenData balance).
- x402: $0.003 per delivered row in USDC on Base.

### How much does it cost to scrape Watsons?

The Actor uses pay-per-event pricing: $0.005 per start event plus the delivered-row price below. Start events are charged per GB of allocated memory, with a minimum of one event. At the default 512 MB, one start costs $0.005. Platform usage is included in these prices.

| Apify plan | Price per row | Price per 1,000 rows |
| --- | --- | --- |
| Free | $0.003 | $3.00 |
| Starter | $0.003 | $3.00 |
| Scale | $0.0026 | $2.60 |
| Business | $0.0022 | $2.20 |
| Platinum | $0.002 | $2.00 |
| Diamond | $0.0016 | $1.60 |

`maxResults` applies to each input, not to the whole run. It defaults to 70; larger requests are collected in parts of up to 70. Product and optional review rows share that input's allowance. Free-plan users are limited to 10 runs and 200 rows per run.

The run also stops at **Maximum cost per run** (`maxTotalChargeUsd` in the API).

Example: two keywords with 3 delivered rows each give 6 rows; on the Free plan at 512 MB, the cost is `6 × $0.003 + $0.005 = $0.023`.

### Limitations

- Each order covers one of the Philippines, Hong Kong, Taiwan or Thailand sites, not Mainland China stores or other Watsons markets.
- Category-code browsing and separate brand filters are not offered; enter a brand in Search words instead.
- Loyalty points, private coupons, store phones, manager emails and purchases on your behalf are excluded.
- You can order 1 to 100,000 rows; prices use local currencies, and an empty Order of results puts the most relevant products first.

- Only the eleven listed markets are configured: Turkey supports store listings only; UAE and Saudi Arabia cover product and catalog modes only. Not every mode returns data everywhere.
- No login, checkout or private loyalty prices are provided. Change monitoring compares against your own snapshot, not a price archive.
- Reviews use the same row allowance as products when added through `enrichReviews`; a low allowance can leave no space for reviews.
- Category and brand discovery, store listings and `enumerate` are not guarantees of complete catalog coverage.
- Attribute arrays are capped at 50 entries. Prices and availability reflect collection time and can change.
- A plain (not graceful) abort stops the run immediately and delivers nothing.

## FAQ

**What information is in the Watsons price list file?**

Each row describes a product with its name, brand and links to the product and brand pages. You can compare current and previous prices in the country site’s local currency to see advertised markdowns. Average ratings and review counts show customer feedback, and country site details identify the market.

**How do I pick the Watsons country site and keyword?**

Enter a keyword or brand, for example sunscreen, and choose the site: Hong Kong, Taiwan, the Philippines or Thailand. You can also set Order of results, for example Price: low to high or Best sellers first; left empty, the most relevant products come first.

**Does the Watsons file cover Mainland China stores?**

No. The file covers the public Watsons online shops in the Philippines, Hong Kong, Taiwan and Thailand only, priced in each site's currency; Mainland China stores and other Watsons markets are not offered. Loyalty points, private coupons and store phone numbers are not included. You can order 1 to 100,000 rows.

**Can I compare one brand's Watsons prices across countries?**

Yes. Order the same brand or keyword for each site, for example on the Philippines and Hong Kong sites, and compare current and previous prices per product; Thai and Taiwan titles come in the local language. Each site uses its own currency, shown in the file, so convert before comparing. The brand link leads to the brand page on each site for checking the range.

**How long does a Watsons price file take to arrive?**

Most Watsons orders arrive within 24–48 hours of payment and all within 72 hours. Products are collected from the Watsons site you chose after you pay, so prices and markdowns are those shown then. If fewer products match than you paid for, the amount for the missing rows is credited to your account balance automatically.

**Is it legal to scrape Watsons?**

The Actor collects public guest data. You are responsible for complying with Watsons terms and applicable data-protection law; processing personal data, including review aliases, requires a lawful basis.

**Why did my run end as ABORTED?**

Runs no longer pause as ABORTED when the timeout is too short; they end SUCCEEDED with partial results, as described above. ABORTED means the run was aborted. Use Abort gracefully to keep the rows collected so far and get a cursor.

**How many results can I get?**

Set maxResults from 1 to 20,000 per input. The count may be lower because of availability, spending limits or free-plan limits.

**Why are some fields empty?**

Watsons does not expose every field for every product or market. An empty price or rating does not mean zero.

**Why did my category return no products?**

Check the market and use its own /c/ category code ( /lc/ URLs are curated shelves, not supported inputs). Try taxonomies to discover codes.

**Why did a brand search return unrelated products?**

Use the token from the brand page URL, such as ANUA , rather than a numeric product-brand identifier.

**Can I collect member prices or change the language?**

Member, elite-member and flash-sale prices are collected only where shown to guests; nothing behind a login is collected. Use locale for the storefront language ( en , zh-hk , zh-cn for Hong Kong; th , en for Thailand). Language selection does not unlock member offers.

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
- [SHEIN Products | Sale Prices, USD Prices & Reviews](shein-com.md)
- [Shopee Products | Prices, Sold Counts & Star Ratings](shopee-com.md)
- [Target Products | Prices, Ratings & Reviews](target-com.md)
- [Temu products | price and sold](temu-com.md)
- [TikTok Shop Products | Global Prices, Sales & Shops](tiktok-shop-com.md)
- [Walmart Product Cards | Price, Brand & Seller](walmart-com.md)

_Generated 2026-11-30 from the live shop catalog, the Actor schemas and README, and the channel configs. Every link returned HTTP 200 when generated._
