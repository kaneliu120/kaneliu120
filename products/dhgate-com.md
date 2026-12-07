# DHgate Wholesale | Prices, MOQ & Units Sold

**DHgate 批发商品表｜售价、起订量与已售数量**

E-commerce / 电商 · Source: dhgate.com · Full web page: [https://kaneliu120.github.io/datasets/dhgate-com/](https://kaneliu120.github.io/datasets/dhgate-com/)

A spreadsheet of DHgate wholesale search listings for your keyword: each product with its displayed price, rating, supplier account number and link, one listing per row, collected after you order.

| | |
|---|---|
| Coverage | DHgate wholesale products, MOQs, prices, categories and seller store profiles, one row per entity. |
| Collection modes | Auto (infer from the fields you fill) (`auto`), Keyword search (`search`), Category listing (`category`), Product page (`product`), Seller store (`store`), Category tree (`categories`), Discovery feed (`discover`), Hot keywords (`hotkeywords`), Supported markets and currencies (`markets`) |
| Markets (16) | Automatic (from market or link), English, Spanish, French, German, Portuguese, Russian, Italian, Turkish, Korean, Japanese, Swedish, Arabic, Dutch, Polish, Chinese (English catalog fallback) |
| Row contract | 1 row = 1 entity. Each row is one public DHgate wholesale listing, with prices and minimum orders to compare suppliers. |
| Output fields | 144 documented; free sample has 39 columns, collected 2026-11-27 |
| Order size | 1–70,000 rows per shop order (default 200) |

## Where to get it

| Channel | Link |
|---|---|
| OpenData Shop | [Order as CSV or Excel (English product page)](https://shop.opendata.best/products/dhgate-wholesale-list) |
| OpenData Shop | [中文商品页](https://shop.opendata.best/products/dhgate-wholesale-list?lang=zh) |
| Free sample | [Online sample preview](https://shop.opendata.best/samples/dhgate-wholesale-list) |
| Free sample | [Download the sample CSV (no login)](https://shop.opendata.best/samples/dhgate-wholesale-list.csv) |
| Claude | [Connect Claude to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-claude) |
| Gemini | [Connect Gemini CLI to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-gemini) |
| MCP gateway | [OpenAPI description of this source's MCP tool](https://ai.opendata.best/s/dhgate-com/openapi.json) |
| Apify Store | [Apify Actor dhgate-scraper](https://apify.com/lentic_clockss/dhgate-scraper) |
| x402 (USDC on Base) | [OpenAPI description, pay per row without an account](https://x402.opendata.best/s/dhgate-com/openapi.json) |
| RapidAPI | [RapidAPI listing (kaneliu10 team)](https://rapidapi.com/kaneliu10/api/dhgate-wholesale-products-and-sellers) |
| API.market | [API.market listing](https://api.market/store/opendata-best/dhgate-wholesale) |
| APIHub.io gateway | [OpenAPI 3.0 description of the APIHub.io gateway](https://ah-dhgate-com.opendata.best/s/dhgate-com/openapi.json) |
| n8n | [n8n-nodes-opendata-actors (OpenData Catalog node, source dhgate-com)](https://www.npmjs.com/package/n8n-nodes-opendata-actors) |
| Wiki | [Encyclopedia article for this Actor / Worker](https://kaneliu120.github.io/wiki/actors/dhgate-com/) |
| Wiki | [Directory of all public Apify Actors and Workers](https://kaneliu120.github.io/wiki/apify-actors/) |
| Hugging Face | [Sample CSV on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/samples/dhgate-wholesale-list.csv) |
| Hugging Face | [Product documentation on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/products/dhgate-com.md) |
| Web page | [https://kaneliu120.github.io/datasets/dhgate-com/](https://kaneliu120.github.io/datasets/dhgate-com/) |

MCP endpoint for this source: `https://ai.opendata.best/s/dhgate-com/mcp` · all sources: `https://ai.opendata.best/mcp` (MCP clients only).

API.market native MCP endpoint: `https://api.market/api/mcp/opendata-best/dhgate-wholesale` (API.market key required).

x402 pay-per-call endpoint: `https://x402.opendata.best/s/dhgate-com/v1/search` (402 quote, USDC on Base).

## Overview

You get a file with one row per wholesale listing, read from guest-visible DHgate search results. Prices reflect the Ship-to country you select.

You can see product descriptions, photos and links, with seller names and account numbers to group offers. Displayed prices and price ranges let you compare costs in the stated currency. Minimum order quantities show how much you need to buy. Review scores, positive feedback percentages and units sold help you compare products and suppliers.

### What the file contains

- **Products and pictures.** You get product names, identifying numbers, photos and listing links to review wholesale offers.
- **Prices and minimum orders.** You get displayed wholesale prices and price ranges, currencies and minimum order quantities for the chosen delivery country.
- **Reviews and sales.** You can compare review scores, positive feedback percentages and units sold to assess products and suppliers.
- **Suppliers and offers.** You get seller names and account numbers to group listings from the same supplier and compare their offers.

### What does DHgate Scraper do?

DHgate Scraper collects public DHgate information for supplier shortlists, price comparisons and assortment research. It is an independent tool, not an official DHgate service.

- **Search:** use `keyword` or batch keywords in `searchQueries`.
- **Category:** use `catalogId`, `catalogIds` or `categoryUrl`.
- **Product:** use `itemcode` or `productUrl` for one product's details.
- **Store:** use `supplierSeq` or `storeUrl` for seller products.
- **Category tree:** choose `mode: "categories"` for category rows rather than products.
- **Discovery feeds:** choose `mode: "discover"` for DHgate's recommendation feeds. `feed` accepts `channel`, `youviewed`, `referlist`, `aiad`, `premiumselect`, `index2024`, `jfyviewed`, `lines` or `jfy2024`; leave it empty or use `all` for all 9 feeds. `lines` optionally takes `itemcode` as its seed, else a default seed.
- **Hot keywords:** choose `mode: "hotkeywords"` for trending search phrases.
- **Markets directory:** choose `mode: "markets"` to list DHgate's 192 destination countries, native currencies and default languages.
- **Markets and languages:** set `market` (such as `US`, `GB`, `DE`, `FR`, `ES`, `BR`, `JP` or `KR`), `language` (`en`, `es`, `fr`, `de`, `pt`, `ru`, `it`, `tr`, `ko`, `ja`, `sv`, `ar`, `nl`, `pl` or `zh`) and `currency`, or pass a regional DHgate subdomain link.
- **Optional rows:** `expandSkus`, `includeReviews`, `includeFacets` and `enrichDetails` are off by default. These rows count toward the row limit and are billed like product rows.

### What data can you extract from DHgate?

The `recordType` field identifies each row. Fields appear when available; examples show the format only.

#### Product rows: `product`

| Field | Description | Example |
| --- | --- | --- |
| `itemcode` | DHgate product identifier | `1013253981` |
| `title` | Product name | `USB charging cable` |
| `price` | Listed price; may be the low end of a range | `2.49` |
| `currency` | Price currency | `USD` |
| `minOrder` | Minimum order quantity as supplied | `1 Piece` |
| `freeShipping` | Available free-shipping flag | `true` |
| `supplierSeq` | Seller identifier | `21290366` |
| `sellerStoreUrl` | Seller's store link | `https://www.dhgate.com/store/21290366` |
| `imageUrl` | Main product image link | `https://example.com/product.jpg` |
| `reviewsScore` | Product review score | `4.8` |
| `priceRanges` | Quantity-based price tiers, when listed | `[{"minQty": 2, "price": 2.39}]` |
| `priceSource` | Where the price came from | `list` |
| `catePubId` | Category identifier of the listing | `014030001` |
| `catelist` | Category path of the listing | `[]` |
| `lastModifyDate` | Last listing modification time, when supplied | `2026-10-20` |
| `descriptionUrl` | Long-description HTML link on DHgate's CDN, when supplied | `https://image.dhgate.com/example.html` |
| `reviewSummary` | Review totals and star counts; present with `includeReviews` or in product mode | `{}` |
| `aiSummary` | DHgate's AI review summary, only when DHgate provides one | `Buyers praise...` |
| `reviewTags` | Review tags; present with `includeReviews` or in product mode | `[]` |
| `highlightedReviews` | Featured product reviews when returned by the review summary | `[]` |
| `transactions` | Order transaction count when supplied on product lookups | `42` |
| `shipCountry` | Requested destination | `us` |
| `changeType` | `new`, `changed`, `unchanged` or `expired` when `incrementalMode` is active | `changed` |
| `scrapedAt` | Collection timestamp | `2026-10-24T00:00:00+00:00` |

#### SKU rows: `sku`

| Field | Description | Example |
| --- | --- | --- |
| `skuId` | Variant identifier | `1234567890` |
| `parentItemcode` | Parent product identifier | `1013253981` |
| `attributes` | Available variant choices | `{"Color": "White"}` |
| `inventoryNum` | Reported variant stock | `25` |
| `price` | Variant price when supplied | `2.79` |
| `priceRanges` | Quantity-based variant price tiers, when listed | `[]` |
| `priceSource` | Where the variant price came from | `pcskuprice` |
| `inventoryLocation` | Reported stock location | `CN` |
| `minInventoryNumFlag` | Flag set when DHgate reports only a minimum stock figure | `false` |

#### Review rows: `review`

| Field | Description | Example |
| --- | --- | --- |
| `reviewid` | Review identifier | `123456` |
| `score` | Buyer's rating | `5` |
| `content` | Review text | `Item matched the description.` |

#### Search or category facets: `facets`

| Field | Description | Example |
| --- | --- | --- |
| `brands` | Available brand information | `[]` |
| `attrResult` | Available filter groups | `{"resultList": []}` |

#### Seller details: `storeAbout`

| Field | Description | Example |
| --- | --- | --- |
| `companyName` | Public company name, not a guessed legal name | `Example Trading Ltd` |
| `yearEstablished` | Reported establishment year | `2018` |
| `mainProducts` | Seller's stated product range | `Phone accessories` |
| `sellerMetrics` | 60-, 90- and 365-day sales volume, dispute, refund and on-time delivery rates, and seller tier; with `enrichDetails` | `{}` |
| `serviceRatings` | Seller service ratings, with `enrichDetails` | `{}` |
| `sellerReviewCount` | Total seller review count, not capped | `1280` |

`companyName` is filled only when the seller discloses it on its DHgate About page; otherwise it is omitted.

#### Seller category lists: `storeCategories`

| Field | Description | Example |
| --- | --- | --- |
| `categories` | Available category entries for the seller | `[]` |

#### Category tree rows: `category`

| Field | Description | Example |
| --- | --- | --- |
| `catalogId` | Category identifier | `105` |
| `name` | Category name | `Cell Phones` |
| `parentCatalogId` | Parent category, if present | `null` |
| `level` | Depth in the category tree | `1` |

#### Market directory rows: `market`

| Field | Description | Example |
| --- | --- | --- |
| `marketCode` | Normalized ISO two-letter country code | `DE` |
| `dhgateCountryCode` | DHgate country code (`GB` maps to `UK`) | `DE` |
| `name` | Country or territory name | `Germany` |
| `nativeCurrency` | Default display currency for that destination | `EUR` |
| `language` | Default storefront language | `de` |

### How to scrape DHgate

1. Open DHgate Scraper in Apify Console.
2. Leave `mode` on `auto` and fill one target field.
3. Set `maxResults` to `3` for a small first run.
4. Click **Start** and wait for completion.
5. Open the dataset and download the rows or read them through the API.

An empty input searches `usb cable`, limited to 3 rows. Filling one target field selects the matching mode.

#### Keyword search

Enter `keyword`, or `searchQueries` for several. Add `catalogId` to search inside one category.

#### Category listing

Enter `catalogId`, `catalogIds` or a DHgate category link (levels 1 to 3; leading zeros kept). `pageNum` starts at `0`; do not invent `page-N.html` links.

#### Product details

Enter `itemcode` or `/product/<slug>/<itemcode>.html`. Enable `expandSkus` for variant rows (in search or category mode, also enable `enrichDetails` with `enrichLimit` above `0`).

#### Seller store

Enter `supplierSeq` or `/store/<supplierSeq>`. Enable `enrichDetails` for seller metrics and a `storeAbout` row, or `includeReviews` for seller reviews.

#### Category tree

Choose `mode: "categories"`; `taxonomyDepth` (`1` to `3`) selects depth within `maxResults`.

#### Discovery feeds, hot keywords and markets

Choose `mode: "discover"` (`all` or any of the 9 feed names), `mode: "hotkeywords"`, or `mode: "markets"` (192 countries, currencies and languages). No target field is required.

### What you can do with it

- Group by supplier account number to compare each seller's offers.
- Sort by minimum order quantity to compare smaller orders.
- Compare listed prices and review scores for similar products.

### Why use this DHgate scraper?

- **Row-based pricing:** pay for rows delivered, not pages attempted, plus the start fee.
- **Partial results:** a run that reaches its timeout delivers the rows collected so far and gives you a cursor to continue.
- **Several inputs:** batch keywords, categories or same-kind URLs.
- **Explicit missing values:** unavailable details stay absent or empty, never invented.
- **No proxy setup.**

## 中文说明

每条是一件公开的 DHgate 批发商品，附价格和最低起订量，方便比较供应商。填写“搜索词”，还可选择“排序方式”和“收货国家”。

你会得到一份批发商品文件，每条对应一件商品，内容来自 DHgate 访客可见的搜索结果。价格反映你所选的“收货国家”对应的报价。

你可以查看各件商品的描述、照片和商品链接，通过卖家名称和账户编号将各家的商品分组。页面显示的价格和价格区间方便你按所列币种比较成本。最低起订量说明至少需要购买多少件商品。评价得分、好评比例和已售数量可帮助你比较不同商品和供应商。

- **商品与图片**：你会得到商品名称、识别编号、照片和商品链接，便于查看批发商品。
- **价格与最低起订量**：你会得到所选收货国家对应的公开批发价格和价格区间、币种及最低起订量。
- **评价与销量**：你可以比较评价得分、好评比例和已售数量，评估商品和供应商。
- **供应商与商品**：你会得到卖家名称和账户编号，便于将同一供应商的商品分组比较。

**用法**

- 按供应商账户编号分组，比较各卖家的商品。
- 按最低起订量排序，比较小批量订单。
- 比较相似商品所列的价格和评价得分。

**限制**

- 只使用访客可见的搜索商品，“收货国家”默认为“美国”，每笔订单最多 70,000 条。
- 表单不提供分类链接，也不提供最低起订量或价格区间筛选。
- 不包含供应商私人联系方式、买卖双方聊天、未公开的定制报价、运费承诺，也不代你采购或议价。

## Input parameters

All 46 parameters of the Apify Actor `lentic_clockss/dhgate-scraper` (from its input schema).

| Parameter | Title | Type | Default / allowed | What it does |
|---|---|---|---|---|
| `mode` | Mode | string | default `"auto"`; one of `auto`, `search`, `category`, `product`, `store`, `categories`, `discover`, `hotkeywords`, `markets` | Choose what to collect, or leave auto to select a mode from the target field you fill. Category tree, discovery feed, hot keywords and markets modes need no target. |
| `feed` | Feed | string | — | Discovery feed mode only: channel, youviewed, referlist, aiad, premiumselect, index2024, jfyviewed, lines or jfy2024 (comma list allowed). Leave empty or all to read every feed. |
| `keyword` | Search keyword | string | — | Product terms for keyword search. The input form uses usb cable as an example; other modes ignore the keyword. |
| `searchQueries` | Search queries (batch) | array | — | A list of keywords to search in one run, replacing keyword. maxResults applies to each keyword within the whole-run cost and row limits. |
| `catalogId` | Catalog / category ID | string | — | DHgate category ID, for example 105. Use it alone for category products, or with a keyword to narrow a search. |
| `catalogIds` | Catalog IDs (batch) | array | — | A list of DHgate category IDs. maxResults applies to each category within the whole-run cost and row limits. |
| `categoryUrl` | Category URL | string | — | A DHgate category link, such as https://www.dhgate.com/wholesale/electronics/c103.html. The Actor reads the category ID from the link. |
| `itemcode` | Item code | string | — | DHgate product identifier for product details. Enter the numeric item code from the product link. |
| `skuId` | SKU ID | string | — | Optional variant ID for product details. It does not guarantee a single-variant response or make the parent price the variant price. |
| `productUrl` | Product URL | string | — | A DHgate product link shaped like https://www.dhgate.com/product/ / .html. |
| `supplierSeq` | Seller ID | string | — | Seller identifier for store products, found in a DHgate store link after /store/. |
| `storeUrl` | Store URL | string | — | A DHgate store link, such as https://www.dhgate.com/store/21290366 or https://www.dhgate.com/store/products/21290366.html. |
| `startUrls` | Start URLs | array | — | DHgate search, category, product or store links, replacing other targets. The first link selects the mode; links of another kind are skipped, and maxResults applies per accepted link within the run limits. |
| `seenItemcodes` | Seen item codes (incremental stop) | array | — | Search and category runs with sort newest: stop at the first product whose item code is in this list, so only newer products are returned. |
| `minItemcode` | Minimum item code (watermark) | string | — | Search and category runs with sort newest: stop at the first product whose item code is not above this watermark, so only newer products are returned. |
| `pageNum` | Start page number | integer | default `0`; 0–… | Starting page for listings, counting from 0. Use this field rather than inventing category page URLs. |
| `sort` | Sort order | string | default `"bestmatch"` | Listing order: bestmatch, price, reviews, orders or newest. Support depends on the selected listing. |
| `market` | Market / country | string | — | Two-letter destination market code such as US, GB, DE, FR, ES, BR, JP or KR across 192 DHgate countries. Sets the matching ship-to country, storefront language and default currency unless you override them. |
| `language` | Storefront language | string | default `"auto"`; one of `auto`, `en`, `es`, `fr`, `de`, `pt`, `ru`, `it`, `tr`, `ko`, `ja`, `sv`, `ar`, `nl`, `pl`, `zh` | Catalog language for titles and descriptions, or auto to match the chosen market or DHgate subdomain link. |
| `shipCountry` | Ship-to country | string | default `"us"` | Ship-to destination code across 192 DHgate countries, such as us, uk, au, de, fr or br (ISO gb is normalized to uk). Shipping availability still depends on the product and seller. |
| `shipFromCountry` | Ship-from warehouse country | string | — | Optional warehouse origin code such as US, UK, DE, FR, ES, PL, BR, AU or CN to narrow search and category listings. |
| `currency` | Currency | string | default `"USD"` | Requested currency for product price and shipping details across 53 DHgate display currencies (such as USD, EUR, GBP, BRL, CAD, AUD, JPY, KRW, PLN, SEK or TRY), or auto to use the market currency. |
| `freeShipping` | Free shipping filter | boolean | — | Request listings marked as offering free shipping. Verify the returned flag for the chosen destination. |
| `minOrder` | Minimum order filter | string | — | Optional DHgate minimum-order filter value. Support depends on the listing. |
| `wholesaleOnly` | Wholesale only | boolean | — | Request wholesale listings where the selected listing supports this filter. |
| `brandId` | Brand ID | string | — | Optional DHgate brand identifier to narrow supported listings. |
| `reviewScore` | Review score filter | string | — | Optional DHgate review-score filter value; it is not applied in every collection case. Use productFilters.minReviewsScore when you need a minimum search-row score, and verify the returned rows. |
| `maxResults` | Max results per input | integer | default `70`; 1–500 | Most rows per keyword, category or URL: default 70, maximum 500, with larger requests collected in parts of 70. All row types count together; the run also respects your maximum cost and the Free plan limits of 200 rows per run and 10 runs of this Actor. |
| `enrichDetails` | Enrich product details | boolean | default `false` | Add available product and seller details to list rows, using enrichLimit for product details. In store mode, this can also add a billed storeAbout row within maxResults. |
| `enrichLimit` | Enrich limit | integer | default `0`; 0–50 | Maximum list products to enrich, from 0 to 50. Set above 0 with enrichDetails to add product details to search or category rows. |
| `enrichAjax` | Extra variant, price and shipping details | boolean | default `false` | Request available variant, price and shipping details for product lookups or enriched list products. Missing details remain absent. |
| `expandSkus` | One row per SKU | boolean | default `false` | Add one billed row per available SKU, sharing maxResults with products; this also enables enrichAjax. For search or category listings, enable enrichDetails and set enrichLimit above 0; half the row allowance is then reserved for SKU rows. |
| `includeFacets` | Include facets | boolean | default `false` | Add available search/category filter information or a seller category list as a separate billed row. These rows share maxResults with products. |
| `includeReviews` | Include reviews | boolean | default `false` | Add available buyer reviews as separate billed rows in product or store mode. Reviews share maxResults with other rows and may be unavailable for some products or sellers. |
| `productFilters` | Product filters | object | — | Search-row conditions: freeShipping, localWarehouse, minReviewsScore, minSold, brand text or catalogId; unknown keys are ignored. Matching rows must satisfy every supplied condition, but these filters are not applied in every collection case. |
| `incrementalMode` | Incremental mode | string | default `"off"`; one of `off`, `emitChanged`, `newOnly` | Compare rows against a saved snapshot across scheduled runs: off returns all collected rows, emitChanged returns new and changed rows, and newOnly returns unseen items only. |
| `stateKey` | Incremental state key | string | — | Optional name for the saved incremental snapshot so separate schedules keep independent state. Leave empty to derive one from your target input. |
| `emitUnchanged` | Include unchanged rows | boolean | default `false` | When incrementalMode is active, also return rows whose tracked price, stock and rating fields have not changed (marked with changeType unchanged). |
| `emitExpired` | Include disappeared rows | boolean | default `false` | When incrementalMode is active on a completed run, add one expired row for each previously seen item that no longer appears. |
| `scrapeBackend` | Collection preference | string | default `"auto"`; one of `auto`, `api`, `web` | Selects the collection path: auto uses the API where it is wired and falls back to web pages; api uses the API only; web uses web pages only. |
| `searchChannel` | Search channel | string | default `"index"`; one of `index`, `seo` | Selects the search list source: index is the standard search; seo is the denser search channel with 48 products per page. |
| `includeLegalName` | Include legal name | boolean | default `false` | Requests the seller's legal company name from the store page when it is available. The legal name is not guaranteed for every seller. |
| `seedFamily` | Developer test setting | string | default `"all"` | Advanced developer setting: controls which discovery families the run may record (all, none, or a comma list of catalog, brand, supplier, keyword). Leave at the default all. |
| `taxonomyDepth` | Taxonomy depth | integer | default `1`; 1–3 | Category tree depth: 1 for top-level categories, 2 to include children, or 3 to include grandchildren. Collection stops at maxResults. |
| `workerBaseUrl` | Developer test URL | string | — | Leave empty. Used only by the developer for testing. |
| `cursor` | Continue from cursor | string | — | Continue a run that stopped at its time limit or was aborted gracefully: paste RUN_SUMMARY.nextCursor from that run and keep the rest of the input the same. A cursor works once and is valid for 6 hours. Usually leave empty. |

### Example input

**Example input**

```json
{
  "keyword": "tasche",
  "market": "DE",
  "maxResults": 3
}
```

**Example input**

```json
{
  "catalogId": "105",
  "maxResults": 3
}
```

**Example input**

```json
{
  "itemcode": "1013253981",
  "expandSkus": true,
  "maxResults": 5
}
```

## Output fields

| Field | Type | Title | Description |
|---|---|---|---|
| `source` | string \| null |  |  |
| `recordType` | string |  |  |
| `itemcode` | string \| null |  |  |
| `itemCode` | string \| null |  |  |
| `sku` | string \| null |  |  |
| `skuId` | string \| null |  |  |
| `productId` | string \| number \| null |  |  |
| `parentItemcode` | string \| null |  |  |
| `variantName` | string \| null |  |  |
| `attributes` | object \| array \| null |  |  |
| `skuMd5` | string \| null |  |  |
| `skuAttrVals` | string \| array \| object \| null |  |  |
| `inventoryNum` | number \| null |  |  |
| `inStock` | boolean \| null |  |  |
| `inventoryLocation` | string \| null |  |  |
| `skuSaleStatus` | string \| number \| boolean \| null |  |  |
| `parentPrice` | number \| string \| null |  |  |
| `originalPrice` | number \| string \| null |  |  |
| `discountRate` | number \| string \| null |  |  |
| `promoId` | string \| number \| null |  |  |
| `promoEndDate` | string \| number \| null |  |  |
| `promoMobileOnly` | boolean \| string \| null |  |  |
| `skuCount` | number \| null |  |  |
| `title` | string \| null |  |  |
| `name` | string \| null |  |  |
| `price` | number \| string \| null |  |  |
| `priceText` | string \| null |  |  |
| `lowPrice` | number \| string \| null |  |  |
| `highPrice` | number \| string \| null |  |  |
| `internationPrice` | number \| string \| null |  |  |
| `internationPriceText` | string \| null |  |  |
| `currency` | string \| null |  |  |
| `currencySign` | string \| null |  |  |
| `minOrder` | number \| string \| null |  |  |
| `minOrderNum` | number \| string \| null |  |  |
| `measure` | string \| null |  |  |
| `freeShipping` | boolean \| string \| null |  |  |
| `localWarehouse` | boolean \| string \| null |  |  |
| `feedbackPercent` | number \| string \| null |  |  |
| `reviewsScore` | number \| string \| null |  |  |
| `reviewCount` | number \| string \| null |  |  |
| `quantitySold` | number \| string \| null |  |  |
| `supplierSeq` | string \| null |  |  |
| `supplierId` | string \| number \| null |  |  |
| `sellerName` | string \| null |  |  |
| `domainName` | string \| null |  |  |
| `domainname` | string \| null |  |  |
| `sellerStoreUrl` | string \| null |  |  |
| `productLabels` | array \| object \| null |  |  |
| `sellingLabels` | array \| object \| null |  |  |
| `coupons` | array \| object \| null |  |  |
| `shipCountry` | string \| null |  |  |
| `searchKeyword` | string \| null |  |  |
| `keyword` | string \| null |  |  |
| `catalogId` | string \| null |  |  |
| `catalogName` | string \| null |  |  |
| `adFlag` | boolean \| string \| number \| null |  |  |
| `adId` | string \| number \| null |  |  |
| `isAd` | boolean \| string \| number \| null |  |  |
| `rank` | number \| string \| null |  |  |
| `shortVideo` | string \| object \| null |  |  |
| `url` | string \| null |  |  |
| `imageUrl` | string \| null |  |  |
| `images` | array \| null |  |  |
| `description` | string \| object \| null |  |  |
| `specification` | string \| array \| object \| null |  |  |
| `specifications` | string \| array \| object \| null |  |  |
| `enriched` | boolean \| null |  |  |
| `scrapedAt` | string \| null |  |  |
| `reviewid` | string \| number \| null |  |  |
| `buyerNickname` | string \| null |  |  |
| `country` | string \| null |  |  |
| `score` | number \| string \| null |  |  |
| `content` | string \| null |  |  |
| `imgList` | array \| null |  |  |
| `responseDTO` | object \| array \| string \| null |  |  |
| `brands` | array \| object \| null |  |  |
| `attrResult` | object \| array \| null |  |  |
| `availableFlagFilters` | array \| object \| null |  |  |
| `extractionSource` | string \| null |  |  |
| `priceList` | array \| object \| null |  |  |
| `categoryList` | array \| object \| null |  |  |
| `nickname` | string \| null |  |  |
| `yearEstablished` | string \| number \| null |  |  |
| `mainProducts` | string \| array \| null |  |  |
| `businessInformationUrl` | string \| null |  |  |
| `reputation` | object \| array \| null |  |  |
| `reviewStats` | object \| array \| null |  |  |
| `catalogid` | string \| number \| null |  |  |
| `catalogname` | string \| null |  |  |
| `count` | number \| string \| null |  |  |
| `level` | number \| string \| null |  |  |
| `parentCatalogId` | string \| number \| null |  |  |
| `slug` | string \| null |  |  |
| `companyName` | string \| null |  |  |
| `storeAboutUrl` | string \| null |  |  |
| `phones` | array \| null |  |  |
| `emails` | array \| null |  |  |
| `address` | object \| null |  |  |
| `geo` | object \| null |  |  |
| `person` | object \| null |  |  |
| `org` | object \| null |  |  |
| `web` | object \| null |  |  |
| `leadSource` | string \| null |  |  |
| `leadReveal` | string \| null |  |  |
| `leadAbsences` | object \| null |  |  |
| `priceRanges` | array \| null |  |  |
| `minInventoryNumFlag` | number \| string \| boolean \| null |  |  |
| `priceSource` | string \| null |  |  |
| `catePubId` | string \| null |  |  |
| `catelist` | array \| null |  |  |
| `lastModifyDate` | string \| null |  |  |
| `aiSummary` | string \| null |  |  |
| `reviewSummary` | object \| null |  |  |
| `reviewTags` | array \| null |  |  |
| `feedSource` | string \| null |  |  |
| `sellerMetrics` | object \| null |  |  |
| `serviceRatings` | object \| null |  |  |
| `sellerReviewCount` | number \| string \| null |  |  |
| `sellerReviewSummary` | object \| null |  |  |
| `sellerReviewTags` | array \| null |  |  |
| `positiveFeedbackCount` | number \| null |  |  |
| `neutralFeedbackCount` | number \| null |  |  |
| `negativeFeedbackCount` | number \| null |  |  |
| `fulfilmentRate` | number \| string \| null |  |  |
| `disputeRate` | number \| string \| null |  |  |
| `descriptionUrl` | string \| null |  |  |
| `highlightedReviews` | array \| null |  |  |
| `transactions` | number \| string \| null |  |  |
| `saleNumStr` | string \| null |  |  |
| `euDsaMinorsData` | object \| boolean \| string \| null |  |  |
| `marketCode` | string \| null |  |  |
| `dhgateCountryCode` | string \| null |  |  |
| `nativeCurrency` | string \| null |  |  |
| `currencySymbol` | string \| null |  |  |
| `language` | string \| null |  |  |
| `mrdLanguage` | string \| null |  |  |
| `callingCode` | string \| null |  |  |
| `numericCode` | string \| null |  |  |
| `regionArea` | string \| null |  |  |
| `supportedCurrenciesCount` | number \| null |  |  |
| `changeType` | string \| null |  |  |
| `previousValue` | object \| null |  |  |
| `changedFields` | array \| null |  |  |

## Sample preview

All 3 rows of the free sample, one column per line; personal contact columns removed and emails masked. [Full sample CSV](https://shop.opendata.best/samples/dhgate-wholesale-list.csv)

| Column | Row 1 | Row 2 | Row 3 |
|---|---|---|---|
| `recordType` | product | product | product |
| `itemcode` | 1126835063 | 1114117180 | 1128921182 |
| `itemCode` | 1126835063 | 1114117180 | 1128921182 |
| `productId` | 8aaa9137a090bcb601a0ba85da8c181e | 8aaa08499f279842019f40d3e44069be | 8aaa03d1a0f0318601a10fda312c182f |
| `title` | iphone 18 Pro Max Case Designer CrossBody Phone Case For iPhone 17 16 15 14 Pro… | GY phone Cases designer Fashion Creative Case With Card Holder MagSafe For iPho… | 3D Wavy Stripe Designer Phone Case for iPhone 18 Pro Max, 18 Pro and 17 Premium… |
| `name` | iphone 18 Pro Max Case Designer CrossBody Phone Case For iPhone 17 16 15 14 Pro… | GY phone Cases designer Fashion Creative Case With Card Holder MagSafe For iPho… | 3D Wavy Stripe Designer Phone Case for iPhone 18 Pro Max, 18 Pro and 17 Premium… |
| `url` | https://www.dhgate.com/product/iphone-case-designer-18-pro-max-leather-crossbod… | https://www.dhgate.com/product/aa-phone-cases-designer-for-iphone-17-pro/111411… | https://www.dhgate.com/product/multifunctional-smart-ring-6-8mm-featuring/11289… |
| `imageUrl` | https://img4.dhresource.com/webp/m/600x600/f3/albu/bw/z/30/51673c47-41f6-41e3-8… | https://img4.dhresource.com/webp/m/600x600/f3/albu/bw/s/03/a9458d44-c312-4129-9… | https://img4.dhresource.com/webp/m/600x600/f3/albu/bw/g/29/fbc6138f-5407-4348-a… |
| `price` | 13.93 | 9.64 | 22.92 |
| `originalPrice` | 29.03 | 10.26 | 76.39 |
| `currency` | USD | USD | USD |
| `currencySign` | $ | $ | $ |
| `minOrder` | 1 Piece | 1 Piece | 1 Piece |
| `minOrderNum` | 1 | 1 | 1 |
| `measure` | Piece | Piece | Piece |
| `freeShipping` | false | true | true |
| `feedbackPercent` | 98.7 | 92.4 | 99.6 |
| `reviewsScore` | 4.7 | 4.3 | 5 |
| `quantitySold` | 1112 | 81 | 966 |
| `supplierSeq` | 21953996 | 22321895 | 22343322 |
| `supplierId` | 8aaac3878cf85bac018d26b865ef2283 | 8aaa89fb9e20289e019e5e243da27681 | 8aaa188aa09f435301a0ad79512229ac |
| `sellerName` | headphone_shop | xingxingmax88 | hc999 |
| `productLabels` | [{"baseLabel":null,"activityLabel":{"labelList":[{"id":55,"labelText":null,"lab… | [{"baseLabel":null,"activityLabel":{"labelList":[{"id":55,"labelText":null,"lab… | [{"baseLabel":null,"activityLabel":null,"serviceLabel":{"labelList":[{"id":null… |
| `shipCountry` | us | us | us |
| `searchKeyword` | phone case | phone case | phone case |
| `isAd` | true | true | true |
| `source` | mrd_api | mrd_api | mrd_api |
| `priceText` | US $13.93 - 26.84 | US $9.64 - 22.52 | US $22.92 - 27.31 |
| `adFlag` | 2 | 2 | 2 |
| `adId` | a13772130e924ef89290a79f92925d23 | a534258d7d514bc685aa3c15c82ff0b1 | 1eecdcced5db42e493db40717a99e0cb |
| `address` | {"street":null,"unit":null,"locality":null,"region":null,"postalCode":null,"cou… | {"street":null,"unit":null,"locality":null,"region":null,"postalCode":null,"cou… | {"street":null,"unit":null,"locality":null,"region":null,"postalCode":null,"cou… |
| `geo` |  |  |  |
| `org` | {"name":"headphone_shop","id":"21953996"} | {"name":"xingxingmax88","id":"22321895"} | {"name":"hc999","id":"22343322"} |
| `web` | {"website":null,"socials":[]} | {"website":null,"socials":[]} | {"website":null,"socials":[]} |
| `leadSource` | search | search | search |
| `leadReveal` | absent | absent | absent |
| `leadAbsences` | {"phones":"not_on_list_page (list card shows only the store nickname)","emails"… | {"phones":"not_on_list_page (list card shows only the store nickname)","emails"… | {"phones":"not_on_list_page (list card shows only the store nickname)","emails"… |
| `rank` | 1 | 2 | 3 |
| `entityId` | 1126835063 | 1114117180 | 1128921182 |

Prices are public wholesale offers for the chosen delivery country; private contacts, unquoted rates and freight promises are excluded.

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
Use the OpenData MCP server to collect DHgate Wholesale data. Request: Search words: phone case. Return up to 20 rows (one row per entity) as a table with these columns: itemcode, itemCode, productId, title, name, url, imageUrl, price, originalPrice, currency. Tell me how many rows were delivered and what they cost before showing them.
```

**Prompt to analyse the CSV**

```text
I attached a CSV export of DHgate Wholesale (39 columns, one row per entity). Group by supplier account number to compare each seller's offers. Sort by minimum order quantity to compare smaller orders. Compare listed prices and review scores for similar products. Use only the values in the file and point out empty columns instead of guessing. Note: Prices are public wholesale offers for the chosen delivery country; private contacts, unquoted rates and freight promises are excluded.
```

## n8n, Clay and Make

All three run `lentic_clockss/dhgate-scraper` with your Apify token; cap spending with `maxTotalChargeUsd`.

**Apify API**

```bash
curl -X POST "https://api.apify.com/v2/acts/lentic_clockss~dhgate-scraper/run-sync-get-dataset-items?maxTotalChargeUsd=1" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"keyword": "tasche", "market": "DE", "maxResults": 3}'
```

**n8n**: Apify node ([integration docs](https://docs.apify.com/platform/integrations/n8n)) → *Run an Actor and get dataset* → Actor `lentic_clockss/dhgate-scraper` → paste the example input. Or the [n8n-nodes-opendata-actors](https://github.com/kaneliu120/n8n-nodes-opendata-actors) community node with *Max Total Charge (USD)* (`maxTotalChargeUsd`, default $1).

**Clay**: *Run Apify Actor* ([Clay × Apify](https://www.clay.com/integrations/data-provider/apify)); replace the `{{…}}` placeholder with a column reference.

```json
{
  "actorId": "lentic_clockss/dhgate-scraper",
  "input": {
    "keyword": "tasche",
    "market": "DE",
    "maxResults": 3,
    "feed": "{{Feed}}"
  }
}
```

**Make**: Apify *Run an Actor* ([integration docs](https://docs.apify.com/platform/integrations/make)) with *Run synchronously* → *Get Dataset Items* (`defaultDatasetId`) → Google Sheets / CRM.

## Pricing, billing and limits

- One delivered row = one billable unit on every channel. A confirmed empty result, an input error, a source failure or a timeout creates no billable rows.
- OpenData Shop: first 1,000 rows $5.00 per 1,000, additional rows $3.00 per 1,000, $1.00 minimum. Missing rows are credited to your account balance automatically ([refund policy](https://shop.opendata.best/pages/refund)).
- MCP gateway: $0.005 per delivered row (prepaid OpenData balance).
- x402: $0.003 per delivered row in USDC on Base.

### How much does it cost to scrape DHgate?

Pricing is pay-per-event: **$0.005 per start event**, plus each delivered row. The default **512 MB** allocation incurs one start event; billing is one event per GB, minimum one. Platform usage is included.

| Apify plan | Price per row | Price per 1,000 rows |
| --- | --- | --- |
| Free | $0.003 | $3.00 |
| Starter | $0.003 | $3.00 |
| Scale | $0.0026 | $2.60 |
| Business | $0.0022 | $2.20 |
| Platinum | $0.002 | $2.00 |
| Diamond | $0.0016 | $1.60 |

`maxResults` applies to each input, defaults to `70` and accepts up to `500`. Larger requests are collected in parts of 70. Every row type shares this allowance: a product plus four SKU rows is five billed rows.

Free-plan runs stop at 200 rows, with a limit of 10 runs. The run also stops at your **Maximum cost per run** (`maxTotalChargeUsd`), which can reduce delivery.

Example: two keywords returning 3 rows each give 6 rows. On the Free plan at 512 MB, one start plus those rows costs `6 × $0.003 + $0.005 = $0.023`.

- The Free plan includes **$5.00** monthly usage credit (about **1,666 rows** at `$0.003` per row, with runs capped at 200 rows).

### Limitations

- Only guest-visible search listings are used, with United States as the default Ship-to country and up to 70,000 rows per order.
- Category links and minimum-order or price-range filters are not offered in the form.
- Private supplier contacts, buyer-seller chats, custom unquoted rates, freight promises and purchasing or negotiation on your behalf are excluded.

- Prices, stock and shipping change; verify offers on DHgate before buying.
- `market` and `shipCountry` set destination context, not a guarantee that every product ships there.
- Filters, reviews and enrichment depend on what DHgate supplies; verify `productFilters` matches in returned rows.
- `skuId` does not guarantee a single returned variant, or that parent price equals variant price.
- Category depth is capped at `3`, and plain aborts deliver no rows.

## FAQ

**What information is in the DHgate wholesale list?**

Each row describes a wholesale product, with a name, photo and listing link. You can compare displayed prices and price ranges, currencies and minimum order quantities. Review scores, positive feedback percentages and units sold give context. Seller names and account numbers let you group offers from the same supplier. The sample on this page shows the exact column names.

**How do I order DHgate listings for one product keyword?**

Enter Search words, such as phone case, and the number of rows. Order of results offers Best match, Lowest price first, Most orders, Newest first or Best reviewed. Choose a Ship-to country to set the prices and shipping shown.

**Does the DHgate file include supplier contacts or negotiated rates?**

No. Only guest-visible listings are used: no private supplier phone numbers or emails, no buyer-seller chats and no custom rates that were not quoted publicly. Nothing is ordered or negotiated for you, and there is no freight promise. Prices are the public amounts or ranges shown in the listings. One order can ask for up to 70,000 rows.

**How can I compare DHgate phone case suppliers by price and reviews?**

Order the keyword phone case and compare each listing's minimum order quantity. Group by supplier account number to count offers from each seller. Compare prices, review scores and positive feedback percentages to find lower-priced offers with good reviews.

**When is a DHgate wholesale list delivered?**

The wholesale listings are collected after you order, so displayed prices and availability are as DHgate shows them at that time. Most orders arrive within 24–48 hours of payment, and delivery happens within 72 hours at the latest; you download the file from your order page. If your keyword matches fewer listings than you paid for, the missing rows are credited to your account balance automatically.

**Is it legal to scrape DHgate?**

This Actor collects public data. You must comply with DHgate's terms and applicable data-protection laws. Processing personal data requires a lawful basis; public availability does not remove that duty.

**Why did my run end as ABORTED?**

Runs no longer pause as ABORTED when the timeout is too short; they end SUCCEEDED with partial results, as described above. ABORTED means the run was aborted. Use Abort gracefully to keep the rows collected so far and get a cursor.

**How many results can I get?**

Request 1 to 500 rows per input. Availability, optional row types, the free-plan cap and your maximum cost can reduce that number.

**Why are some fields empty?**

DHgate does not provide every field for every product or seller. Variant prices, shipping options and company details can be missing. A missing price is not zero.

**Why do `leadAbsences` reasons look different from earlier runs?**

Each leadAbsences value is an English code ( not_on_list_page , not_verified or gated when sign-in is required), replacing earlier Chinese labels. not_verified and not_on_list_page mean only that this run did not confirm the value on that page.

**Why did a search return no rows?**

A confirmed empty search finishes as SUCCEEDED with RUN_SUMMARY.emptyReason: "NO_MATCH" ; only the start fee applies.

**Can I collect variants and buyer reviews?**

Yes, when available. Enable expandSkus or includeReviews ; optional rows share maxResults with product rows, and missing reviews are never fabricated.

## Related e-commerce sources

- [1688 Global Wholesale Products | Sellers, Prices & Sales](alibaba-1688-com.md)
- [Allegro Listings | Offers, Prices & Sellers](allegro-pl.md)
- [Amazon Search Results | ASIN, Price & Rank](amazon-com.md)
- [ASOS Fashion Products | Prices, Markdowns & Colourways](asos-com.md)
- [Cdiscount Products | French Prices, Offers & GTINs](cdiscount-com.md)
- [Costco Retail Prices & Item Numbers | 8 Country Sites](costco-com.md)
- [Coupang Products | South Korea Rocket Prices & Badges](coupang-com.md)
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
