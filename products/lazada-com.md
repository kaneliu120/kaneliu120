# Lazada Search Results | Prices, Discounts & Sellers

**Lazada 搜索结果｜价格、折扣与卖家**

E-commerce / 电商 · Source: lazada.com.my · Full web page: [https://kaneliu120.github.io/datasets/lazada-com/](https://kaneliu120.github.io/datasets/lazada-com/)

This page sells a CSV of Lazada search results for up to 5 keywords in Singapore, Malaysia, the Philippines, Thailand, Vietnam or Indonesia, with price, discount, rank and seller per product.

| | |
|---|---|
| Coverage | Lazada products, prices, ratings, reviews and seller catalogs across Singapore, Malaysia, Philippines, Thailand, Vietnam and Indonesia, one row per entity. |
| Collection modes | Keyword search, Site inventory, Search and inventory, Seller profiles, Live commerce, Storefront catalog, Storefront products, Search engines and channel fallback, Incremental monitoring |
| Markets (6) | Philippines, Singapore, Malaysia, Thailand, Vietnam, Indonesia |
| Row contract | 1 row = 1 entity. Each row is one product shown in Lazada search results, with prices and reviews to compare. |
| Output fields | 110 documented; free sample has 10 columns |
| Order size | 1–100,000 rows per shop order (default 200) |

## Where to get it

| Channel | Link |
|---|---|
| OpenData Shop | [Order as CSV or Excel (English product page)](https://shop.opendata.best/products/lazada-search-list) |
| OpenData Shop | [中文商品页](https://shop.opendata.best/products/lazada-search-list?lang=zh) |
| Free sample | [Online sample preview](https://shop.opendata.best/samples/lazada-search-list) |
| Free sample | [Download the sample CSV (no login)](https://shop.opendata.best/samples/lazada-search-list.csv) |
| Claude | [Connect Claude to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-claude) |
| Gemini | [Connect Gemini CLI to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-gemini) |
| MCP gateway | [OpenAPI description of this source's MCP tool](https://ai.opendata.best/s/lazada-com/openapi.json) |
| Apify Store | [Apify Actor lazada-ph-search-results-collector](https://apify.com/lentic_clockss/lazada-ph-search-results-collector) |
| x402 (USDC on Base) | [OpenAPI description, pay per row without an account](https://x402.opendata.best/s/lazada-com/openapi.json) |
| RapidAPI | [RapidAPI listing (OpenData Best-Default team)](https://rapidapi.com/opendata-best-opendata-best-default/api/lazada-southeast-asia-products-and-shops) |
| API.market | [API.market listing](https://api.market/store/opendata-best/lazada-sea) |
| APIHub.io gateway | [OpenAPI 3.0 description of the APIHub.io gateway](https://ah-lazada-com.opendata.best/s/lazada-com/openapi.json) |
| n8n | [n8n-nodes-opendata-actors (OpenData Catalog node, source lazada-com)](https://www.npmjs.com/package/n8n-nodes-opendata-actors) |
| Wiki | [Encyclopedia article for this Actor / Worker](https://kaneliu120.github.io/wiki/actors/lazada-com/) |
| Wiki | [Directory of all public Apify Actors and Workers](https://kaneliu120.github.io/wiki/apify-actors/) |
| Hugging Face | [Sample CSV on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/samples/lazada-search-list.csv) |
| Hugging Face | [Product documentation on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/products/lazada-com.md) |
| Web page | [https://kaneliu120.github.io/datasets/lazada-com/](https://kaneliu120.github.io/datasets/lazada-com/) |

MCP endpoint for this source: `https://ai.opendata.best/s/lazada-com/mcp` · all sources: `https://ai.opendata.best/mcp` (MCP clients only).

API.market native MCP endpoint: `https://api.market/api/mcp/opendata-best/lazada-sea` (API.market key required).

x402 pay-per-call endpoint: `https://x402.opendata.best/s/lazada-com/v1/search` (402 quote, USDC on Base).

## Overview

You get a file with one row per product, read from public Lazada search results in the site’s match order.

You can see product titles and seller names, with images and links to the products. You can compare current and original prices, discounts and currencies to see how much prices are marked down. You can compare ratings and review counts, with the keyword, result page and position showing how each product was found.

Coverage includes Singapore, Malaysia, the Philippines, Thailand, Vietnam and Indonesia.

### What the file contains

- **Products and sellers.** You can see product titles and seller names, with images and links to the products.
- **Prices and discounts.** You can compare current and original prices, discounts and currencies to see how much prices are marked down.
- **Reviews and search positions.** You can compare ratings and review counts, with the keyword, result page and position showing how each product was found.

### What does Lazada Scraper do?

Lazada Scraper collects public listings across `SG`, `MY` (default), `PH`, `TH`, `VN` and `ID` (one via `market`, or several via `markets`).

- **Products:** search with `keywords`, discover inventory with `sitemap`, or collect shop products with `shopItems`.
- **Shops:** `sellers` returns seller profiles; `shopcatalog` returns stores and their categories.
- **Live commerce:** `live` returns live-room and presenter rows.
- **Buyer reviews:** with `includeReviews`, each available review is a separate row at the product price.
- **Extra fields:** details are on for up to three products; seller, shop-profile and promotion fields are optional.

### What data can you extract from Lazada?

Each row has a `rowType`, an `id` and a `capturedAt` time. Fields vary by mode and availability; examples show formats only.

#### Product rows (`rowType=product`)

| Field | Description | Example |
| --- | --- | --- |
| `itemId` | Product identifier | `1234567890` |
| `title` | Product title | `Wireless earbuds` |
| `productUrl` | Product page | `https://www.lazada.com.my/products/pdp-i1234567890.html` |
| `keyword` | Search words or inventory marker | `bluetooth earbuds` |
| `market` | Selected country site | `MY` |
| `price` | Price as displayed | `RM39.90` |
| `currency` | Currency symbol as displayed | `RM` |
| `currencyCode` | ISO currency code | `MYR` |
| `ratingScore` | Product rating | `4.7` |
| `reviewCount` | Source review count | `120` |
| `sellerName` | Seller display name | `Example Shop` |
| `location` | Listed shipping location | `Selangor` |
| `pageType` | Search, inventory or other result | `sitemap` |
| `org` | Seller name and identifier | `{"name":"Example Shop","id":"123"}` |
| `address` | Region or city, not a street | `{"region":"Selangor"}` |

Product rows may also include `originalPrice`, `absoluteRank`, `inStock`, `categories`, `skus`, `brandName` and `detailParsed`.

#### Review rows (`rowType=review`)

Each review carries its product context and up to 50 images.

| Field | Description | Example |
| --- | --- | --- |
| `reviewId` | Review identifier | `review-123` |
| `productId` | Reviewed product | `1234567890` |
| `rating` | Review rating | `5` |
| `text` | Review text | `Fits as described.` |

#### Seller rows (`rowType=seller`)

| Field | Description | Example |
| --- | --- | --- |
| `sellerKey` | Storefront key | `itel` |
| `shopUrl` | Storefront address | `https://www.lazada.com.ph/shop/itel/` |
| `sellerInfo` | Available shop name, rating and follower information | `{"shopName":"Example Shop"}` |

#### Live-room rows (`rowType=live`)

| Field | Description | Example |
| --- | --- | --- |
| `liveId` | Live-room identifier | `12345` |
| `roomStatus` | Source room status | `Live` |

#### Presenter rows (`rowType=presenter`)

| Field | Description | Example |
| --- | --- | --- |
| `presenterId` | Presenter identifier | `67890` |
| `fansNum` | Follower count | `1200` |

#### Store rows (`rowType=store`)

| Field | Description | Example |
| --- | --- | --- |
| `shopId` | Store identifier | `123` |
| `shopName` | Store name | `Example Shop` |

#### Shop-category rows (`rowType=shop_category`)

| Field | Description | Example |
| --- | --- | --- |
| `catId` | Category identifier | `456` |
| `catName` | Category name | `Accessories` |
| `childCount` | Number of child categories | `2` |

### How to scrape Lazada

1. Open Lazada Scraper in Apify Console.
2. Fill `keywords` or `sellerKeys`, then choose `market`.
3. Set `maxItems` to `3` for a small first run.
4. Click **Start**.
5. Download rows from the dataset, or read them through the API.

Empty input runs a billable three-row example search for `bluetooth earbuds` in `MY`. Seller keys without keywords select `shopcatalog`; other modes are chosen explicitly.

#### Keyword search

`search` takes up to 20 keywords and one to three `pages` each.

#### Site inventory

`sitemap` needs no keywords. Keep `enrichDetails=true` and `enrichMaxItems` above zero; only products with confirmed details are returned.

#### Search and inventory

`both` adds inventory rows to keyword search within row and detail limits.

#### Seller profiles

`sellers` takes optional `sellerKeys`; without keys, it lists sellers from the built-in catalog and seed pool. Keywords are ignored in this mode, as in every mode except `search` and `both`.

#### Live commerce

`live` returns rooms and recommended presenters without keywords.

#### Storefront catalog

`shopcatalog` returns store metadata and in-shop categories for `sellerKeys` or discovered shops.

#### Storefront products

`shopItems` returns products, not category rows, for optional `sellerKeys`.

#### Search engines and channel fallback

Keyword search uses the `mtop` channel by default (`searchEngine` `auto` or `mtop`). `searchEngine=browser` requests an opt-in browser channel; when it is disabled, the run falls back to `mtop`, sets `browserLaneOff: true` and `laneOff: true` in `RUN_SUMMARY`, marks the result `partial` and notes the fallback in the status message.

#### Incremental monitoring

`incrementalMode=true` delivers only new or changed rows across repeated runs. Runs sharing a `stateKey` share saved state; empty derives a key from market, mode and targets. `resumeFromRunId` seeds state, or a saved cursor, from an earlier run ID. Unchanged rows are skipped and not billed; when nothing changed, the run finishes cleanly with zero rows.

```json
{"keywords":["charger"],"market":"PH","maxItems":5,"incrementalMode":true,"stateKey":"ph-chargers"}
```

### What you can do with it

- Compare current and original prices to find discounted products.
- Sort by search position to see which products appeared first.
- Compare ratings alongside review counts for similar products.

### Why use this Lazada scraper?

- **Pay per delivered row.** Every row type has the same price.
- **Compare several inputs.** Submit multiple keywords or seller keys in one run.
- **Keep missing values honest.** Unavailable fields remain empty or absent.
- **Inspect failures.** Check the status message, `RUN_SUMMARY` and `ERROR_SUMMARY`.
- **Keep delivered data.** Rows written to the dataset stay available.
- **No proxy setup.** Nothing to configure.
- **Keep delivered results.** A run that reaches its timeout delivers the rows collected so far and gives you a cursor to continue.

## 中文说明

每条是 Lazada 搜索结果中的一件商品，提供价格和评价，方便比较。“搜索关键词”最多填 5 个，每行一个，再选“Lazada 国家站”，比较该市场的商品。

你会得到一份文件，每条记录对应一件商品，来自 Lazada 的公开搜索结果，按照网站的匹配顺序排列。

你可以查看商品标题、卖家名称、商品图片和商品链接。比较当前价格、原价、折扣和币种，了解商品的降价幅度。还可比较评分和评论数，关键词、结果页码和位置说明每件商品是如何被找到的。

覆盖新加坡、马来西亚、菲律宾、泰国、越南和印度尼西亚。

- **商品与卖家**：你可以查看商品标题和卖家名称，以及图片和商品链接。
- **价格与折扣**：你可以比较现价、原价、折扣和币种，了解商品降价幅度。
- **评价与搜索位置**：你可以比较评分和评论数，关键词、结果页码和位置说明每件商品是如何被找到的。

**用法**

- 比较现价和原价，查找降价商品。
- 按搜索位置排序，查看哪些商品出现在前面。
- 结合评论数，比较相似商品的评分。

**限制**

- 每个订单限 6 个国家站中的 1 个、最多 5 个关键词：新加坡、马来西亚、菲律宾、泰国、越南或印度尼西亚。
- 不提供类目链接和自定义排序；结果保留 Lazada 的匹配顺序，缺失信息保持为空。
- 不包含 LazMall 商家后台信息、卖家聊天、私人电话和邮箱，也不代为购买或发消息。
- 每个订单最多可要 100,000 条。

## Input parameters

All 44 parameters of the Apify Actor `lentic_clockss/lazada-ph-search-results-collector` (from its input schema).

| Parameter | Title | Type | Default / allowed | What it does |
|---|---|---|---|---|
| `keywords` | Keywords | array | — | Enter up to 20 Lazada search phrases. Only search and both modes use them; other modes ignore keywords. With no target input, the Actor runs a three-row example search. |
| `sellerKeys` | Seller keys | array | — | Enter storefront keys from shop URLs, such as itel. Keys without keywords select shopcatalog. Without keys, seller modes list shops from the built-in seller catalog and seed pool, not from keywords. |
| `market` | Market | string | default `"MY"`; one of `PH`, `SG`, `MY`, `TH`, `VN`, `ID` | Choose the default Lazada country site to collect from when markets is not set. |
| `markets` | Markets (multi-market) | array | — | Optional list of Lazada country codes to collect in one run (PH, SG, MY, TH, VN, ID). When set, overrides the single market field. |
| `pages` | Pages per keyword | integer | default `1`; 1–3 | Number of search pages to request per keyword, from 1 to 3. Fewer rows may be available than requested. |
| `maxItems` | Max rows per keyword or seller key | integer | default `70`; 1–200 | Maximum rows per keyword or explicit seller key, from 1 to 200; the default is 70. All row types share that input limit, and total delivery also respects the cost cap and Free-plan limit of 200 rows per run and 10 total runs. |
| `minItemsPerPage` | Minimum items per page | integer | default `1`; 1–40 | Minimum results required to accept a search page, from 1 to 40. Keep 1 for searches with few matches. |
| `headless` | Developer test setting | boolean | default `true` | Leave enabled. Used only by the developer for testing. |
| `includeRawPayload` | Developer response capture | boolean | default `false` | Leave disabled. Used only by the developer for testing. |
| `debug` | Developer diagnostics | boolean | default `false` | Leave disabled. Used only by the developer for testing. |
| `maxRetriesPerKeyword` | Max retries per keyword | integer | default `1`; 0–3 | Number of retries after a recoverable keyword failure, from 0 to 3. |
| `requestTimeoutSecs` | Request timeout (seconds) | integer | default `90`; 15–120 | Time allowance for collecting each keyword, from 15 to 120 seconds. |
| `scrollSteps` | Developer scroll setting | integer | default `3`; 0–8 | Leave at the default. Used only by the developer for testing. |
| `scrollDelayMs` | Developer scroll delay | integer | default `300`; 0–3000 | Leave at the default. Used only by the developer for testing. |
| `postLoadWaitMs` | Developer load delay | integer | default `1200`; 0–10000 | Leave at the default. Used only by the developer for testing. |
| `enrichDetails` | Add product details | boolean | default `true` | Add available product-page details to the first results, including seller identifiers and shipping location. Enabled by default; unavailable details do not replace existing search fields. |
| `enrichMaxItems` | Maximum products with details | integer | default `3`; 0–10 | Maximum products to supplement with product-page details, from 0 to 10. Sitemap mode requires a value above zero. |
| `searchEngine` | Search method | string | default `"auto"`; one of `auto`, `mtop`, `browser` | Choose automatic selection for normal searches. The other choices use a fixed search method without automatic selection. |
| `includeReviews` | Include buyer reviews | boolean | default `false` | Return available buyer reviews as separate rowType=review rows at the same price per row. Products and reviews share maxItems; sitemap-only products do not receive this add-on. |
| `maxReviewsPerItem` | Max reviews per item | integer | default `5`; 0–50 | Maximum separate review rows considered per product, from 0 to 50. The input maxItems limit also applies. |
| `includeSellerInfo` | Include seller info | boolean | default `false` | Add available shop name, seller rating, follower count and chat information to product rows. |
| `includeShopProfile` | Include shop profile | boolean | default `false` | Add available shop profile information. Requires shop and seller identifiers, so combine with includeSellerInfo for better coverage. |
| `includeSellerItemReviews` | Include seller item reviews | boolean | default `false` | Add available shop-wide product-review information to product rows. Coverage depends on the seller information returned. |
| `maxSellerItemReviews` | Max seller item reviews per row | integer | default `10`; 1–50 | Maximum shop product-review page size, from 1 to 50. |
| `includePcReviewList` | Include extended product reviews | boolean | default `false` | Add available extended product-review information, including review impressions. The field may be absent when unavailable. |
| `maxPcReviewList` | Maximum extended reviews per product | integer | default `5`; 1–50 | Maximum extended product-review page size, from 1 to 50. |
| `includeSellerReviews` | Include seller service reviews | boolean | default `false` | Add available seller-service review information. The field may be absent when unavailable. |
| `maxSellerReviews` | Max seller reviews per seller | integer | default `5`; 1–50 | Maximum seller-service review page size, from 1 to 50. |
| `includeShopNavBadges` | Include shop nav badges | boolean | default `false` | Add available storefront verification badges, such as Philippine business-registration badges. |
| `includeSeoInnerLink` | Include related product links | boolean | default `false` | Add related tag, category and review-page links shown with a product. |
| `includeItemQA` | Include item Q&A | boolean | default `false` | Add available product questions and answers, with product-variant context when shown. |
| `maxItemQA` | Max Q&A per item | integer | default `5`; 1–50 | Maximum product question-and-answer page size, from 1 to 50. |
| `includeDetailAsync` | Include voucher and gift offers | boolean | default `false` | Add available voucher and gift-offer fields. Fields are present only when the product has a matching offer. |
| `detailAsyncTypes` | Offer types | string | default `""` | Comma-separated offer types to request. Empty uses multiVoucherCollect, dnbRecommend, voucherFsMultCollect and voucherPackageCollect. |
| `includeMultiBuy` | Include multi-buy offers | boolean | default `false` | Add bundle-offer counts and promotion links when the product has a multi-buy offer. |
| `enrichEngine` | Product detail method | string | default `"auto"`; one of `auto`, `htmlDirect`, `zyte`, `none` | Choose automatic selection for product details, a fixed detail method, or no detail enrichment. Availability depends on the product. |
| `discoveryMode` | Discovery mode | string | default `"search"`; one of `search`, `sitemap`, `both`, `sellers`, `live`, `shopcatalog`, `shopItems` | Choose search, sitemap inventory, both, sellers, live rooms, shopcatalog categories or shopItems products. Sitemap requires enrichDetails=true and enrichMaxItems above zero; inventory is not keyword-matched. |
| `sitemapBuckets` | Maximum sitemap buckets | integer | default `3`; 1–8 | Maximum inventory groups to inspect, from 1 to 8. |
| `sitemapMaxUrls` | Maximum discovered URLs | integer | default `200`; 1–1000 | Maximum inventory URLs to consider, from 1 to 1000. Product output is also bounded by maxItems and enrichMaxItems. |
| `incrementalMode` | Incremental mode (new and changed rows only) | boolean | default `false` | When enabled, compares rows against prior state for stateKey and delivers only new or changed rows. |
| `stateKey` | Incremental state key | string | default `""` | Optional state identifier shared across repeated incremental runs. Leave empty to derive one from the market, mode, and targets. |
| `resumeFromRunId` | Resume from run ID | string | default `""` | Optional prior Apify run ID to seed incremental state or resume a saved pagination cursor. |
| `workerBaseUrl` | Developer test URL | string | — | Leave empty. Used only by the developer for testing. |
| `cursor` | Continue from cursor | string | — | Continue a run that stopped at its time limit or was aborted gracefully: paste RUN_SUMMARY.nextCursor from that run and keep the rest of the input the same. A cursor works once and is valid for 6 hours. Usually leave empty. |

### Example input

**Example input**

```json
{
  "keywords": [
    "bluetooth earbuds"
  ],
  "market": "MY",
  "maxItems": 3
}
```

**Example input**

```json
{
  "discoveryMode": "sitemap",
  "market": "MY",
  "maxItems": 3,
  "enrichDetails": true,
  "enrichMaxItems": 3
}
```

**Example input**

```json
{
  "discoveryMode": "both",
  "keywords": [
    "charger"
  ],
  "market": "PH",
  "maxItems": 5
}
```

## Output fields

| Field | Type | Title | Description |
|---|---|---|---|
| `rowType` | string |  | Entity type for billing: product, review, seller, live, presenter, store, or shop_category. |
| `id` | string |  | Stable identifier within rowType. |
| `reviewId` | string \| null |  |  |
| `reviewIndex` | integer \| null |  |  |
| `productId` | string \| null |  |  |
| `productName` | string \| null |  |  |
| `buyerId` | string \| integer \| null |  |  |
| `buyerName` | string \| null |  |  |
| `rating` | number \| null |  |  |
| `text` | string \| null |  |  |
| `boughtDate` | string \| null |  |  |
| `images` | array |  |  |
| `keyword` | string |  |  |
| `market` | string |  |  |
| `marketName` | string |  |  |
| `country` | string |  |  |
| `page` | integer |  |  |
| `rank` | integer |  |  |
| `absoluteRank` | integer |  |  |
| `itemId` | string |  |  |
| `skuId` | string \| null |  |  |
| `title` | string |  |  |
| `productUrl` | string |  |  |
| `sourceUrl` | string |  |  |
| `image` | string \| null |  |  |
| `price` | string \| null |  |  |
| `currency` | string |  | Currency symbol shown with prices on the country site, such as RM or ₱. |
| `currencyCode` | string |  | ISO 4217 currency code, such as MYR or PHP. |
| `capturedAt` | string |  |  |
| `source` | string |  |  |
| `sellerName` | string \| null |  |  |
| `sellerId` | string \| null |  |  |
| `originalPrice` | string \| null |  |  |
| `discount` | string \| null |  |  |
| `ratingScore` | number \| null |  |  |
| `reviewCount` | integer \| null |  |  |
| `soldText` | string \| null |  |  |
| `location` | string \| null |  |  |
| `marketHost` | string |  |  |
| `searchUrl` | string |  |  |
| `ajaxUrl` | string |  |  |
| `responseUrl` | string |  |  |
| `responseStatus` | integer \| null |  |  |
| `pageType` | string \| null |  |  |
| `detailUrl` | string \| null |  |  |
| `phones` | array |  | Phone entries, when supplied. A platform_hotline entry is Lazada customer support, not a seller contact. |
| `emails` | array |  | Email entries are empty in this Actor output; see leadAbsences for the recorded reason. |
| `address` | object \| null |  | Available province, city or district location. Street and unit values remain empty. |
| `geo` | object \| null |  |  |
| `person` | object \| null |  | No individual seller contact is supplied; this field remains null. |
| `org` | object \| null |  | Seller organization name and identifier, when shown. |
| `web` | object \| null |  | Available shop website link. Social links are not supplied by this Actor. |
| `leadSource` | string \| null |  |  |
| `leadReveal` | string \| null |  |  |
| `leadAbsences` | object \| null |  | Reasons why contact or location fields are empty, indicating whether a field is not present on the source or was not verified. |
| `detailParsed` | object \| null |  | Available product-page details, including variant, price, availability and shipping location fields. |
| `skus` | array |  | Product variants shown with the listing. |
| `categories` | array |  | Product categories shown with the listing. |
| `promotionId` | string \| integer \| null |  | Promotion identifier, when shown. |
| `inStock` | boolean \| null |  | Listing-level availability flag; not a count of stock for each variant. |
| `sku` | — |  | Product variant information as shown with the listing. |
| `cheapestSku` | — |  | Information about the lowest-priced variant, when shown. |
| `reviewStats` | object \| null |  | Review summary retained for older output formats. Current product rows use ratingScore and reviewCount instead. |
| `reviewPrimaryRet` | string \| null |  | Status value returned for the product review request. |
| `reviewSourceApi` | string \| null |  | Identifier of the review source that supplied the results. |
| `shopProfile` | object \| null |  | Available storefront profile, shipping, category and seller qualification information. |
| `sellerItemReviews` | object \| null |  | Available product-review information across a shop, requested with includeSellerItemReviews. |
| `sellerKey` | string \| null |  | Storefront key from the shop URL. |
| `shopId` | string \| null |  | Lazada shop identifier. |
| `shopUrl` | string \| null |  | Storefront URL. |
| `sellerInfo` | object \| null |  | Available shop name, rating, follower count, chat availability, logo and navigation tabs. |
| `multiBuy` | object \| null |  | Bundle-offer information, including offer count and promotion link, when an offer exists. |
| `engine` | string \| null |  | Collection method identifier. |
| `liveId` | integer \| null |  | Live room id (live discovery mode). |
| `liveUuid` | string \| null |  | Live room uuid. |
| `roomStatus` | string \| null |  | Live room status (Live/History). |
| `anchorId` | integer \| null |  | Live anchor id. |
| `anchorName` | string \| null |  | Live anchor display name. |
| `anchorPageUrl` | string \| null |  | Anchor profile page URL. |
| `coverImg` | string \| null |  | Live cover image URL. |
| `jumpUrl` | string \| null |  | Live room jump URL. |
| `presenterId` | integer \| null |  | Recommended presenter id. |
| `presenterName` | string \| null |  | Recommended presenter name. |
| `fansNum` | integer \| null |  | Presenter follower count. |
| `liveRoomCount` | integer \| null |  | Presenter live room count. |
| `actionUrl` | string \| null |  | Presenter action URL. |
| `shopName` | string \| null |  | Storefront display name on store and shop_category rows. |
| `themeColor` | string \| null |  | Store theme color. |
| `catId` | integer \| string \| null |  | In-shop category identifier in shopcatalog mode. |
| `catName` | string \| null |  | In-shop category name. |
| `childCount` | integer \| null |  | In-shop category child count. |
| `pcHeaderBGImage` | string \| null |  | Store PC header image. |
| `wirelessHeaderBGImage` | string \| null |  | Storefront mobile header image URL. |
| `reviewSummary` | object \| null |  | Product review summary, such as rating distribution, when available. |
| `changeStatus` | string \| null |  | Incremental runs only: new or changed compared with the prior state. |
| `detailCompleteness` | string \| null |  | How complete the product detail fields are for this row. |
| `isSponsored` | boolean \| null |  | Whether the search result is a sponsored placement. |
| `badges` | array \| null |  | Product or store badges shown by the source, up to 50. |
| `highlights` | array \| null |  | Product highlight lines from the product page, up to 50. |
| `parentCatId` | string \| null |  | Parent category identifier for in-shop category rows. |
| `depth` | integer \| null |  | Category depth in the in-shop category tree. |
| `categoryPath` | string \| null |  | Category path from the top-level category. |
| `sellerQualificationStatus` | object \| null |  | Seller qualification details published on regulated markets. |
| `reviewRateId` | string \| null |  | Review rating identifier for review rows. |
| `relatedItemId` | string \| null |  | Related product identifier for linked product rows. |
| `parentProductId` | string \| null |  | Product the review or child row belongs to. |
| `reviewVideos` | array \| null |  | Review video links, up to 50 per review. |
| `isLazMall` | boolean \| integer \| null |  | Whether the store is a LazMall store. |
| `bottomTipsInfo` | string \| null |  | Notice text shown below the product offer. |
| `bitRate` | integer \| string \| null |  | Live-room stream bit rate. |

## Sample preview

All 2 rows of the free sample, one column per line; personal contact columns removed and emails masked. [Full sample CSV](https://shop.opendata.best/samples/lazada-search-list.csv)

| Column | Row 1 | Row 2 |
|---|---|---|
| `market` | US | US |
| `keyword` | ceramic kettle | proofing basket |
| `page` | example | example |
| `rank` | example | example |
| `title` | Ceramic pour-over kettle 1.0L | Banneton proofing basket 9 inch |
| `price` | 29.99 | 18.50 |
| `originalPrice` | $29.99 | $18.50 |
| `discount` | 87 | 87 |
| `currencyCode` | USD | USD |
| `ratingScore` | 4.6 | 4.4 |

Seller names and other unpublished details stay empty; the file keeps Lazada’s match order.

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
Use the OpenData MCP server to collect Lazada Search Results data. Request: Search keywords: wireless earbuds; Lazada country site: Malaysia. Return up to 20 rows (one row per entity) as a table with these columns: market, title, price, originalPrice, discount, currencyCode, ratingScore. Tell me how many rows were delivered and what they cost before showing them.
```

**Prompt to analyse the CSV**

```text
I attached a CSV export of Lazada Search Results (10 columns, one row per entity). Compare current and original prices to find discounted products. Sort by search position to see which products appeared first. Compare ratings alongside review counts for similar products. Use only the values in the file and point out empty columns instead of guessing. Note: Seller names and other unpublished details stay empty; the file keeps Lazada’s match order.
```

## n8n, Clay and Make

All three run `lentic_clockss/lazada-ph-search-results-collector` with your Apify token; cap spending with `maxTotalChargeUsd`.

**Apify API**

```bash
curl -X POST "https://api.apify.com/v2/acts/lentic_clockss~lazada-ph-search-results-collector/run-sync-get-dataset-items?maxTotalChargeUsd=1" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"keywords": ["bluetooth earbuds"], "market": "MY", "maxItems": 3}'
```

**n8n**: Apify node ([integration docs](https://docs.apify.com/platform/integrations/n8n)) → *Run an Actor and get dataset* → Actor `lentic_clockss/lazada-ph-search-results-collector` → paste the example input. Or the [n8n-nodes-opendata-actors](https://github.com/kaneliu120/n8n-nodes-opendata-actors) community node with *Max Total Charge (USD)* (`maxTotalChargeUsd`, default $1).

**Clay**: *Run Apify Actor* ([Clay × Apify](https://www.clay.com/integrations/data-provider/apify)); replace the `{{…}}` placeholder with a column reference.

```json
{
  "actorId": "lentic_clockss/lazada-ph-search-results-collector",
  "input": {
    "keywords": [
      "{{Keywords}}"
    ],
    "market": "MY",
    "maxItems": 3
  }
}
```

**Make**: Apify *Run an Actor* ([integration docs](https://docs.apify.com/platform/integrations/make)) with *Run synchronously* → *Get Dataset Items* (`defaultDatasetId`) → Google Sheets / CRM.

## Pricing, billing and limits

- One delivered row = one billable unit on every channel. A confirmed empty result, an input error, a source failure or a timeout creates no billable rows.
- OpenData Shop: first 1,000 rows $5.00 per 1,000, additional rows $3.00 per 1,000, $1.00 minimum. Missing rows are credited to your account balance automatically ([refund policy](https://shop.opendata.best/pages/refund)).
- Apify: $0.0019 per delivered row (Free plan) plus a $0.005 start event per GB of memory.
- MCP gateway: $0.005 per delivered row (prepaid OpenData balance).
- x402: $0.003 per delivered row in USDC on Base.

### How much does it cost to scrape Lazada?

Pricing is pay-per-event with volume discounts by Apify plan. Each run start costs **$0.005** per GB of memory (**$0.005** at the default 1024 MB), and each delivered row is one `result-item` event. Platform usage is included.

| Apify plan | Start-event price | Price per row | Price per 1,000 rows |
| --- | --- | --- | --- |
| Free | $0.005 | $0.0019 | $1.90 |
| Starter | $0.005 | $0.00171 | $1.71 |
| Scale | $0.005 | $0.00152 | $1.52 |
| Business | $0.005 | $0.00133 | $1.33 |
| Platinum | $0.005 | $0.00133 | $1.33 |
| Diamond | $0.005 | $0.00133 | $1.33 |

`maxItems` applies per keyword or explicit seller key and covers every row type. Default 70, maximum 200. Larger requests are collected in parts, subject to availability and the run's remaining budget.

Free Apify plan runs are capped at 200 rows and 10 total runs of this Actor (developer-set limits). Every run also stops at **Maximum cost per run** (`maxTotalChargeUsd` in the API).

Example: at **1024 MB**, three rows on the Free plan cost **3 × $0.0019 + $0.005 = $0.0107**.

- The Apify Free plan's **$5.00** monthly credit covers about **2,631 rows** at `$0.0019` per row.

### Limitations

- Each order covers one of six country sites and up to five keywords: Singapore, Malaysia, Philippines, Thailand, Vietnam or Indonesia.
- Category links and custom sorting are not offered; results keep Lazada’s match order and missing values stay empty.
- LazMall back-office details, seller chat, private phones and emails, purchases and messages on your behalf are excluded.
- Each order can request up to 100,000 rows.

- Covers the six Southeast Asian Lazada sites: `PH`, `SG`, `MY`, `TH`, `VN` and `ID`.
- Prices, availability and rankings are snapshots.
- A plain (not graceful) abort stops the run immediately and delivers nothing.

## FAQ

**What information is in the Lazada search list?**

Each row describes a product shown in search results, with its title, seller, image and link. You can compare current and original prices, discounts and currencies. Ratings and review counts show feedback, while the keyword, result page and position show where each product appeared.

**Which Lazada country sites can I order, such as Lazada Indonesia?**

Six: Singapore, Malaysia, the Philippines, Thailand, Vietnam and Indonesia, picked under Lazada country site. You can enter up to 5 Search keywords, one per line, each searched on its own; rows keep Lazada's match order, and seller names appear if published in the results.

**Does the Lazada file include seller contacts or LazMall back-office data?**

No. Only public search results are used: no LazMall merchant back office, no seller chat, and no private phone numbers or emails. Seller names appear if published in the results; empty stays empty. Nothing is bought or sent for you. One order can ask for up to 100,000 rows.

**How do I track discounts for rice cookers on Lazada Philippines?**

Order the keyword rice cooker with Philippines as the Lazada country site. Each row gives current and original prices and discounts, alongside search position and review count, so you can see which models are discounted, by how much, and whether the discounted ones rank high. Ordering the same keyword again later shows how the discounts changed.

**How long does it take to get a Lazada search list?**

The search pages are read after you order, so ranks and discounts are those Lazada shows in the chosen market at that time. Most orders arrive within 24–48 hours of payment, and delivery happens within 72 hours at the latest; you download the CSV from your order page. If your keyword returns fewer products than you paid for, the missing rows are credited to your account balance automatically.

**Is it legal to scrape Lazada?**

This Actor collects public data. You must comply with applicable terms and data-protection law; processing personal data needs a lawful basis beyond public visibility.

**Why did my run end as ABORTED?**

Runs no longer pause as ABORTED when the timeout is too short; they end SUCCEEDED with partial results, as described above. ABORTED means the run was aborted. Use Abort gracefully to keep the rows collected so far and get a cursor.

**How many results can I get?**

Up to 200 per input via maxItems . Search has at most three pages per keyword, so the count is a ceiling.

**Why are some fields empty?**

Lazada may omit values or details; enabling a field does not guarantee the source has it.

**Why is the dataset empty?**

A keyword may have no usable results, collection may fail, or an incremental run found no changes. Check the market, set minItemsPerPage to 1 and read the status message and summary.

**Are inventory results keyword matches?**

No. Inventory rows use keyword=__sitemap__ ; exclude search fallback rows ( pageType=sitemap_fallback ) for strict matches.

**Can I get seller contact details?**

Only seller organization and regional location, not personal phones, emails, street addresses or coordinates.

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
