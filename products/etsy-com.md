# Etsy Listings | Handmade Prices, Shops & Reviews

**Etsy 商品表｜手作复古商品标价、店铺与评分**

E-commerce / 电商 · Source: etsy.com · Full web page: [https://kaneliu120.github.io/datasets/etsy-com/](https://kaneliu120.github.io/datasets/etsy-com/)

This page offers a CSV of Etsy handmade listings for your keyword or for one shop: each listing with its price and discount, the shop behind it and its ratings, collected after you order.

| | |
|---|---|
| Coverage | Etsy product listings, shops, categories, featured hubs and public reviews across ship-to markets, one row per entity. |
| Collection modes | Auto (infer from the fields you fill) (`auto`), Search listings by keyword (`search`), Keyword niche intelligence (demand/competition/opportunity) (`keyword`), Search shops by keyword (`search_shops`), Category listings (`category`), One listing (`listing`), One shop (`shop`), Category tree (`categories`), Featured / curated page (`featured`), Reference dataset (`reference`) |
| Row contract | 1 row = 1 entity. Each row is one public Etsy listing, with prices, shop details and ratings to compare. |
| Output fields | 181 documented; free sample has 10 columns |
| Order size | 1–100,000 rows per shop order (default 200) |

## Where to get it

| Channel | Link |
|---|---|
| OpenData Shop | [Order as CSV or Excel (English product page)](https://shop.opendata.best/products/etsy-listings) |
| OpenData Shop | [中文商品页](https://shop.opendata.best/products/etsy-listings?lang=zh) |
| Free sample | [Online sample preview](https://shop.opendata.best/samples/etsy-listings) |
| Free sample | [Download the sample CSV (no login)](https://shop.opendata.best/samples/etsy-listings.csv) |
| Claude | [Connect Claude to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-claude) |
| Gemini | [Connect Gemini CLI to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-gemini) |
| MCP gateway | [OpenAPI description of this source's MCP tool](https://ai.opendata.best/s/etsy-com/openapi.json) |
| Apify Store | [Apify Actor etsy-scraper](https://apify.com/lentic_clockss/etsy-scraper) |
| x402 (USDC on Base) | [OpenAPI description, pay per row without an account](https://x402.opendata.best/s/etsy-com/openapi.json) |
| RapidAPI | [RapidAPI listing (OpenData Best-Default team)](https://rapidapi.com/opendata-best-opendata-best-default/api/etsy-listings-shops-and-reviews) |
| API.market | [API.market listing](https://api.market/store/opendata-best/etsy-listings) |
| APIHub.io gateway | [OpenAPI 3.0 description of the APIHub.io gateway](https://ah-etsy-com.opendata.best/s/etsy-com/openapi.json) |
| n8n | [n8n-nodes-opendata-actors (OpenData Catalog node, source etsy-com)](https://www.npmjs.com/package/n8n-nodes-opendata-actors) |
| Wiki | [Encyclopedia article for this Actor / Worker](https://kaneliu120.github.io/wiki/actors/etsy-com/) |
| Wiki | [Directory of all public Apify Actors and Workers](https://kaneliu120.github.io/wiki/apify-actors/) |
| Hugging Face | [Sample CSV on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/samples/etsy-listings.csv) |
| Hugging Face | [Product documentation on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/products/etsy-com.md) |
| Web page | [https://kaneliu120.github.io/datasets/etsy-com/](https://kaneliu120.github.io/datasets/etsy-com/) |

MCP endpoint for this source: `https://ai.opendata.best/s/etsy-com/mcp` · all sources: `https://ai.opendata.best/mcp` (MCP clients only).

API.market native MCP endpoint: `https://api.market/api/mcp/opendata-best/etsy-listings` (API.market key required).

x402 pay-per-call endpoint: `https://x402.opendata.best/s/etsy-com/v1/search` (402 quote, USDC on Base).

## Overview

You get a file with one row per listing, read from public Etsy search results or one shop's active listings. An order for one shop also includes a shop row.

You can see product names, photos and listing links, with shop names and links to review the sellers. Prices and currencies let you compare costs. Original prices, sale prices and discount percentages show markdowns, and custom handmade items may have a price range. Ratings and review counts give you customer feedback. A shop row can include the owner's public name and shop location if Etsy shows them.

Prices follow one of 30 ship-to countries, with United States used by default.

### What the file contains

- **Listings and pictures.** You get product names, listing numbers, photos and links to review items and match them across searches.
- **Prices and discounts.** You can compare prices and currencies, with original and sale prices and discount percentages for markdowns, including price ranges for some custom items.
- **Shops and customer feedback.** You get shop names and links, with ratings and review counts; a single-shop order adds a shop row with the owner's public name and location if shown.

### What does Etsy Scraper do?

Etsy Scraper collects public marketplace data from Etsy.com to compare prices, research sellers, or organize categories. It is unofficial, not affiliated with Etsy, and does not access private accounts or place orders.

- **Product search:** `search` accepts a keyword or keyword list.
- **Keyword intelligence:** `keyword` scores niche demand, competition, margin, and opportunity (1 row per keyword).
- **Shop search:** `search_shops` finds shops by keyword.
- **Categories:** `category` collects listings; `categories` returns category rows.
- **Listing details:** `listing` accepts a numeric listing ID.
- **Shops:** `shop` accepts a shop name or numeric shop ID.
- **Featured pages:** `featured` accepts a featured or curated path.
- **Optional review rows:** `includeShopReviews` is off by default; each review is billed like any row.

`enrichDetails` (on by default) adds detail fields to listing rows without extra billed rows.

### What data can you extract from Etsy?

Fields depend on the mode and what Etsy supplies. `recordType` identifies listings, shops, categories, and reference records. Numeric shop runs also use `rowType` to distinguish shop, listing, and review rows.

#### Listing rows

| Field | Description | Example |
| --- | --- | --- |
| `listingId` | Listing identifier | `1150212096` |
| `title` | Product title | `Handmade ceramic spoon rest` |
| `url` | Listing link | `https://www.etsy.com/listing/1150212096` |
| `price` | Current displayed price | `18.8` |
| `salePrice` | Sale price, when supplied | `18.8` |
| `originalPrice` | Price before discount | `47` |
| `discountPercent` | Percentage discount | `60` |
| `currency` | Price currency shown by Etsy; null when the page shows none | `USD` |
| `ratingValue` | Available rating; see `ratingScope` | `4.8` |
| `reviewCount` | Available review count; see `ratingScope` | `120` |
| `ratingScope` | What `ratingValue`/`reviewCount` describe: `shop`, `listing`, or null | `shop` |
| `shopRatingValue` | Shop rating from search cards | `4.8` |
| `shopReviewCount` | Shop review count from search cards | `120` |
| `listingRatingValue` | Item rating on enriched rows | `4.9` |
| `listingReviewCount` | Item review count on enriched rows | `35` |
| `inCartCount` | Carts holding the item | `12` |
| `lastSaleDate` | Latest sale date | `2026-10-20` |
| `sellerSales` | Seller's total sales | `250` |
| `isBestseller` | Bestseller badge | `false` |
| `isStarSeller` | Star Seller badge | `true` |
| `resultPosition` | Position in search results | `4` |
| `shippingRates` | Shipping options | `[]` |
| `availabilityText` | Stock text | `Only 2 left` |
| `shopId` | Parent shop identifier | `65675236` |
| `shopName` | Shop name | `ExamplePottery` |
| `shopYearsOnEtsy` | Whole years the shop has been on Etsy, when supplied | `6` |
| `notActiveReason` | Why a listing page is no longer active; `title` stays null when the page has no title | `This item is unavailable` |
| `sourceChannel` | Collection channel: `etsy-app`, or the browser engine for web rows | `etsy-app` |
| `imageUrl` | Main image link | `https://example.com/product.jpg` |
| `images` | Additional image links | `[]` |
| `shippingText` | Available processing or shipping text | `Ready to ship` |
| `variations` | Available product options | `[]` |
| `description` | Listing description, when returned | `Handmade ceramic kitchenware` |
| `isAd` | Advertising indicator | `false` |
| `adSlot` | Sponsored slot rank on search results, or null for organic | `1` |
| `runningAds` | Whether the shop has sponsored cards on the page | `true` |
| `shipTo` | Requested destination market (250 ISO countries + `ROW`) | `US` |
| `scrapedAt` | Collection timestamp | `2026-10-24T08:00:00Z` |

#### Shop rows

| Field | Description | Example |
| --- | --- | --- |
| `recordType` | Entity type | `shop` |
| `rowType` | Type on numeric shop rows | `shop` |
| `shopId` | Numeric shop identifier | `65675236` |
| `shopName` | Shop name | `ExamplePottery` |
| `url` | Shop link | `https://www.etsy.com/shop/ExamplePottery` |
| `shopHeadline` | Public shop headline | `Handmade pottery` |
| `shopSales` | Sales count, when supplied | `250` |
| `ratingValue` | Shop rating | `4.8` |
| `reviewCount` | Shop review count | `120` |
| `isStarSeller` | Available Star Seller indicator | `true` |
| `openDate` | Shop opening date | `1514764800` |
| `activeListingCount` | Active listings | `42` |
| `slogan` | Shop slogan | `Made by hand` |
| `logo` | Logo link | `https://example.com/logo.jpg` |
| `employeeCount` | Listed staff | `2` |
| `shopYearsOnEtsy` | Whole years on Etsy, when supplied | `6` |

#### Review rows

| Field | Description | Example |
| --- | --- | --- |
| `rowType` | Review entity type | `review` |
| `id` | Generated review identifier | `0123456789abcdef01234567` |
| `shopId` | Parent shop identifier | `65675236` |
| `shopName` | Parent shop name | `ExamplePottery` |
| `listingId` | Associated listing, when supplied | `1150212096` |
| `rating` | Review rating | `5` |
| `review` | Public review text | `Well made and carefully packed.` |
| `createDate` | Date value supplied by Etsy | `1767225600` |
| `updateDate` | Last edit date | `1767312000` |
| `language` | Review language | `en` |
| `upvotesCount` | Helpful votes | `3` |
| `hasText` | Has written text | `true` |
| `url` | Parent shop link | `https://www.etsy.com/shop/ExamplePottery` |
| `scrapedAt` | Collection timestamp | `2026-10-24T08:00:00Z` |

Reviews exclude buyer identity and transaction fields and share the shop's row allowance.

#### Category rows

| Field | Description | Example |
| --- | --- | --- |
| `recordType` | Category entity type | `category` |
| `categorySlug` | Category path | `jewelry/necklaces` |
| `title` | Category title | `Necklaces` |
| `url` | Category link | `https://www.etsy.com/c/jewelry/necklaces` |
| `shipTo` | Requested destination | `US` |
| `scrapedAt` | Collection timestamp | `2026-10-24T08:00:00Z` |

#### Reference rows

Set `mode` to `reference` with `dataset` `countries`, `currencies`, or `languages`. Rows have `recordType` and `rowType` `reference`, plus `dataset`, `id`, `isoCountryCode`, `currencyCode`, and `data`.

#### Keyword intelligence rows

Set `mode` to `keyword` with `query` or `searchQueries`. Each keyword returns one `keyword` row containing `resultsSampled`, `demandScore`, `competitionScore`, `marginScore`, `opportunityScore`, `grade`, `verdict`, `avgPrice`, `medianPrice`, `avgCarts`, `withCartsPct`, `recentSalesPct`, `bestsellerPct`, `starSellerPct`, `adDensityPct`, and `freeShippingPct`.

### How to scrape Etsy

1. Open Etsy Scraper in Apify Console.
2. Fill one target field, such as `query`. Clear any sample keyword when using another target.
3. Set `maxResults` to `5` and choose your `shipTo` market.
4. Click **Start** and wait for the run to finish.
5. Open the dataset and download your rows or read them through the API.

Empty input starts an example search for `ceramic planter`, capped at 3 rows, at normal prices. With `mode` set to `auto`, filling one target selects its mode, and Etsy URLs set the page type from their path.

#### Search listings

Fill `query` for one keyword, or `searchQueries` for several with `query` empty.

#### Search shops

Set `mode` to `search_shops` and enter `query`. Results describe shops rather than individual products.

#### Category listings

Fill `categorySlug`, such as `jewelry/necklaces`.

#### Listing details

Fill `listingId` with the digits from an Etsy listing link, or supply the link in `startUrls`.

#### Shop collection

Fill `shopName` or `shopId`. A numeric shop returns shop information plus first-page listings; with reviews enabled, rows come shop, reviews, then listings.

#### Featured pages

Fill `featuredPath` with an existing featured or curated path.

#### Category tree

Choose `mode: "categories"`; no target is required. This returns categories, not listings.

### What you can do with it

- Compare prices and discounts for similar items.
- Sort by number of reviews to compare well-reviewed listings.
- Group listings by shop to compare each shop's range.

### Why use this Etsy scraper?

- **Row-based pricing:** apart from the start fee, you pay for delivered rows.
- **Partial results:** a run that reaches its timeout delivers the rows collected so far and gives you a cursor to continue.
- **Multiple inputs:** keyword and URL lists reduce repeated setup.
- **Visible errors:** invalid fields are named; failed collection is not shown as a no-match search.
- **No proxy configuration:** you do not need to set up proxies.

## 中文说明

每条是一件公开的 Etsy 商品，附价格、店铺信息和评分，方便比较。填写“搜索词”或“Etsy 店铺网址（一家店的全部商品）”，再选择“收货国家（决定币种和价格）”。

你会得到一份文件，每条是一件商品，来自 Etsy 公开搜索结果或一家店铺的在售商品。单店订单还会包含一条店铺记录。

你可以查看商品名称、照片和商品链接，通过店铺名称和链接了解卖家。价格和币种方便比较成本。原价、促销价和折扣比例显示降价情况，定制手作商品可能有价格区间。评分和评价数量反映买家反馈。Etsy 显示时，店铺记录可包含店主公开姓名和店铺所在地。

价格对应 30 个收货国家中的一个，默认为美国。

- **商品与图片**：你会得到商品名称、商品编号、照片和链接，便于查看商品并对应不同搜索中的同件商品。
- **价格与折扣**：你可以比较价格和币种，通过原价、促销价和折扣比例查看降价情况，部分定制商品提供价格区间。
- **店铺与买家反馈**：你会得到店铺名称和链接、评分及评价数量；单店订单另附店铺记录，包含页面显示的店主公开姓名和所在地。

**用法**

- 比较相似商品的价格和折扣。
- 按评价数量排序，比较评价丰富的商品。
- 按店铺将商品分组，比较各店的商品范围。

**限制**

- 每笔订单覆盖一次关键词搜索或一家 Etsy 店铺，最多 100,000 条，价格对应 30 个收货国家中的一个。
- 填写店铺网址时，搜索词和排序方式将被忽略。
- 不包含卖家邮箱、电话、Etsy Messages、店铺财务数据和定制订单消息，也不代你发送定制请求。

## Input parameters

All 29 parameters of the Apify Actor `lentic_clockss/etsy-scraper` (from its input schema).

| Parameter | Title | Type | Default / allowed | What it does |
|---|---|---|---|---|
| `mode` | Mode | string | default `"auto"`; one of `auto`, `search`, `keyword`, `search_shops`, `category`, `listing`, `shop`, `categories`, `featured`, `reference` | Auto picks the mode from the fields you fill: a URL, listing ID, shop, category, featured path or keyword. Choose a mode only to force it, or to fetch a reference dataset. |
| `query` | Search query | string | — | Keyword to search for, e.g. ceramic planter. Used by the search modes. |
| `searchQueries` | Search queries | array | — | Optional list of search inputs. Each query gets its own maxResults row allowance; leave query empty to use the list. |
| `startUrls` | Start URLs | array | — | Etsy links: search (/search?q=...), category (/c/...), listing (/listing/ ), shop (/shop/ ), featured (/featured/... or /r/curated/...). The page type sets the mode. |
| `listingId` | Listing ID | string | — | Number from the listing link (etsy.com/listing/ ). |
| `shopName` | Shop name | string | — | Shop name from the link etsy.com/shop/ . |
| `shopId` | Shop ID | string | — | Numeric shop ID for shop information and first-page listings across any destination market. |
| `dataset` | Reference dataset | string | one of `countries`, `currencies`, `languages` | Reference dataset for the reference mode. Comes only from Etsy's App API: during its rate limits the run can return no rows, which are not charged. |
| `categorySlug` | Category slug | string | — | Category path after /c/, e.g. jewelry or jewelry/necklaces. |
| `featuredPath` | Featured path | string | — | Path of a featured page, e.g. /featured/hub or /r/curated/... |
| `maxResults` | Max results per input | integer | default `70`; 1–500 | Most rows for each query, URL, listing, shop, category, or featured path. Default 70; larger numbers are collected in parts of 70. Listings, shops, and reviews count together. The whole run stops at your maximum total charge. Free Apify plan: up to 200 rows per run and 10 runs of this Actor (limits set by the Actor developer). |
| `shipTo` | Ship to market | string | default `"US"`; one of `US`, `GB`, `CA`, `AU`, `DE`, `FR`, `IT`, `ES`, `NL`, `IE`, `NZ`, `JP`, `IN`, `PH`, `MX`, `BR`, `SE`, `DK`, `NO`, `CH`, `AT`, `BE`, `PL`, `KR`, `SG` … | Destination market ISO-3166 country code (250 countries supported) for regional currency, language, and shipping preferences. ROW uses USD as a fallback. |
| `includeShopReviews` | Include shop review sample | boolean | default `false` | Include first-page public reviews for numeric shop inputs as separate billed rows, without buyer identity fields. Off by default; reviews share the row limit with the shop and its listings. Reviews come from Etsy's App API; during its rate limits the run returns the shop and listings without reviews, or no rows. |
| `enrichDetails` | Enrich listing details | boolean | default `true` | Add available listing descriptions, shipping information, images, and variations. On by default; extra details are not guaranteed for every row. |
| `order` | Sort order | string | default `"most_relevant"`; one of `most_relevant`, `price_asc`, `price_desc`, `date_desc` | Sort listings by relevance, lowest price, highest price, or newest first. |
| `p` | Start page | integer | default `1`; 1–500 | Starting search page, from 1 to 500. Available pages depend on the search; some searches stop at page 99. |
| `priceMin` | Min price | number | — | Minimum listing price in the selected currency. Leave empty for no minimum. |
| `priceMax` | Max price | number | — | Maximum listing price in the selected currency. Leave empty for no maximum. |
| `instantDownload` | Digital downloads | boolean | — | Filter listings by digital-download availability. Leave unset to include all listings. |
| `shipsFrom` | Ships from | string | — | Seller location to use as a search filter. Leave empty for any origin. |
| `readyToShip` | Ready to ship | boolean | — | Request listings with a short delivery window. Availability depends on the destination and Etsy results. |
| `starSeller` | Star Seller only | boolean | — | Request listings from Star Sellers. Leave unset for no Star Seller filter. |
| `freeShipping` | Free shipping | boolean | — | Request listings with free shipping. Availability depends on the selected market. |
| `language` | Language | string | — | Optional language preference, such as en. Leave empty to use the market preference; this does not translate search words. |
| `currency` | Currency | string | — | Optional price currency preference, such as USD or GBP. Leave empty to use the market preference. |
| `provider` | Collection option | string | default `"auto"`; one of `auto`, `etsy-app`, `camoufox`, `geonode-extract`, `camoufox-base` | Leave at auto for normal runs. Other choices are intended for advanced compatibility checks. |
| `enrichCap` | Detail enrichment cap | integer | 0–500 | Optional maximum number of listing rows to enrich with detail fields per input (0 to 500). Leave empty to use the default allowance (up to 70 rows). |
| `workerBaseUrl` | Developer test setting | string | — | Leave empty. Used only by the developer for testing. |
| `cursor` | Continue from cursor | string | — | Continue a run that stopped at its time limit or was aborted gracefully: paste RUN_SUMMARY.nextCursor from that run and keep the rest of the input the same. A cursor works once and is valid for 6 hours. Usually leave empty. |

### Example input

**Example input**

```json
{
  "query": "ceramic planter",
  "maxResults": 5
}
```

**Example input**

```json
{
  "mode": "search_shops",
  "query": "pottery",
  "maxResults": 3
}
```

**Example input**

```json
{
  "categorySlug": "jewelry/necklaces",
  "shipTo": "GB",
  "maxResults": 3
}
```

## Output fields

| Field | Type | Title | Description |
|---|---|---|---|
| `rowType` | string \| null |  |  |
| `id` | string \| null |  |  |
| `source` | string \| null |  |  |
| `recordType` | string \| null |  |  |
| `listingId` | string \| null |  |  |
| `sku` | string \| null |  |  |
| `shopId` | string \| null |  |  |
| `sellerId` | string \| null |  |  |
| `sellerName` | string \| null |  |  |
| `shopHeadline` | string \| null |  |  |
| `shopSales` | integer \| number \| string \| null |  |  |
| `shopReviewCount` | integer \| number \| string \| null |  |  |
| `shipsFromCountry` | string \| null |  |  |
| `shopYearsOnEtsy` | integer \| null |  |  |
| `quantity` | integer \| number \| null |  |  |
| `description` | string \| null |  |  |
| `taxonomy` | object \| array \| string \| null |  |  |
| `category` | string \| array \| null |  |  |
| `shipping` | object \| string \| null |  |  |
| `reviews` | array \| null |  |  |
| `people` | array \| null |  |  |
| `isDigital` | boolean \| null |  |  |
| `isSoldOut` | boolean \| null |  |  |
| `isStarSeller` | boolean \| null |  |  |
| `title` | string \| null |  |  |
| `name` | string \| null |  |  |
| `price` | number \| string \| null |  |  |
| `salePrice` | number \| string \| null |  |  |
| `originalPrice` | number \| string \| null |  |  |
| `discountPercent` | number \| string \| null |  |  |
| `lowPrice` | number \| null |  |  |
| `highPrice` | number \| null |  |  |
| `currency` | string \| null |  |  |
| `url` | string \| null |  |  |
| `imageUrl` | string \| null |  |  |
| `shopName` | string \| null |  |  |
| `shopUrl` | string \| null |  |  |
| `shopRatingValue` | number \| string \| null |  |  |
| `shopSalesText` | string \| null |  |  |
| `shipTo` | string \| null |  |  |
| `isAd` | boolean \| null |  |  |
| `badges` | array \| null |  |  |
| `ratingValue` | number \| string \| null |  |  |
| `reviewCount` | integer \| number \| string \| null |  |  |
| `review` | string \| null |  |  |
| `rating` | number \| string \| null |  |  |
| `createDate` | integer \| number \| string \| null |  |  |
| `reviewsFetched` | integer \| number \| null |  |  |
| `reviewsTotalCount` | integer \| number \| null |  |  |
| `shippingText` | string \| null |  |  |
| `availabilityText` | string \| null |  |  |
| `sourceChannel` | string \| null |  |  |
| `categorySlug` | string \| null |  |  |
| `categoryPath` | array \| null |  |  |
| `material` | array \| string \| null |  |  |
| `availability` | string \| null |  |  |
| `images` | array \| null |  |  |
| `variations` | array \| null |  |  |
| `enriched` | boolean \| null |  |  |
| `scrapedAt` | string \| null |  |  |
| `phones` | array \| null |  |  |
| `emails` | array \| null |  |  |
| `address` | object \| null |  |  |
| `geo` | object \| null |  |  |
| `person` | object \| null |  |  |
| `org` | object \| null |  |  |
| `web` | object \| null |  |  |
| `inCartCount` | integer \| number \| null |  |  |
| `lastSaleDate` | string \| null |  |  |
| `lastSaleDateEpoch` | integer \| number \| null |  |  |
| `sellerSales` | integer \| number \| null |  |  |
| `isBestseller` | boolean \| null |  |  |
| `isTopRated` | boolean \| null |  |  |
| `isInMerchLibrary` | boolean \| null |  |  |
| `hasVariations` | boolean \| null |  |  |
| `state` | string \| integer \| null |  |  |
| `listingRatingValue` | number \| string \| null |  |  |
| `listingReviewCount` | integer \| number \| string \| null |  |  |
| `listingRatingHistogram` | object \| null |  |  |
| `listingReviewPhotoCount` | integer \| number \| null |  |  |
| `listingReviewVideoCount` | integer \| number \| null |  |  |
| `shopSubratings` | object \| array \| null |  |  |
| `ratingScope` | string \| null |  |  |
| `displayAsLargeAd` | boolean \| null |  |  |
| `impression` | object \| null |  |  |
| `promotions` | array \| null |  |  |
| `freeShipping` | boolean \| null |  |  |
| `freeShippingCountries` | array \| null |  |  |
| `resultPosition` | integer \| number \| null |  |  |
| `shippingRates` | array \| null |  |  |
| `shippingStandardOption` | object \| null |  |  |
| `shippingUpgrades` | array \| null |  |  |
| `shipsFromRegion` | string \| null |  |  |
| `favorersCount` | integer \| number \| null |  |  |
| `isCustomizable` | boolean \| null |  |  |
| `personalization` | object \| string \| boolean \| null |  |  |
| `categoryTags` | array \| null |  |  |
| `offerings` | object \| array \| null |  |  |
| `videoUrl` | string \| null |  |  |
| `videoDuration` | number \| string \| null |  |  |
| `videoThumbnail` | string \| null |  |  |
| `videoUploadDate` | string \| null |  |  |
| `structuredPolicies` | object \| null |  |  |
| `returnPolicies` | object \| null |  |  |
| `color` | string \| array \| null |  |  |
| `breadcrumbs` | array \| null |  |  |
| `isActive` | boolean \| null |  |  |
| `notActiveReason` | string \| null |  |  |
| `similarListingsDataset` | string \| array \| object \| null |  |  |
| `visuallySimilarApiPath` | string \| null |  |  |
| `imagesByVariation` | object \| array \| null |  |  |
| `openDate` | integer \| number \| string \| null |  |  |
| `activeListingCount` | integer \| number \| null |  |  |
| `slogan` | string \| null |  |  |
| `logo` | string \| null |  |  |
| `location` | string \| object \| null |  |  |
| `employeeCount` | integer \| number \| null |  |  |
| `personAbsenceKind` | string \| null |  |  |
| `sellerLoginName` | string \| null |  |  |
| `sellerAvatar` | string \| null |  |  |
| `sellerHasAvatar` | boolean \| null |  |  |
| `updateDate` | integer \| number \| string \| null |  |  |
| `language` | string \| null |  |  |
| `reviewTranslated` | string \| null |  |  |
| `sellerResponse` | string \| object \| null |  |  |
| `upvotesCount` | integer \| number \| null |  |  |
| `hasText` | boolean \| null |  |  |
| `dataset` | string \| null |  |  |
| `data` | object \| array \| string \| number \| boolean \| null |  |  |
| `countryId` | integer \| number \| null |  |  |
| `isoCountryCode` | string \| null |  |  |
| `countrySlug` | string \| null |  |  |
| `currencyCode` | string \| null |  |  |
| `worldBankRegionCode` | string \| null |  |  |
| `adSlot` | integer \| number \| null |  |  |
| `adSlotSource` | string \| null |  |  |
| `runningAds` | boolean \| null |  |  |
| `keyword` | string \| null |  |  |
| `country` | string \| null |  |  |
| `resultsSampled` | integer \| number \| null |  |  |
| `totalListingsEstimate` | integer \| number \| null |  |  |
| `demandScore` | number \| null |  |  |
| `competitionScore` | number \| null |  |  |
| `marginScore` | number \| null |  |  |
| `opportunityScore` | number \| null |  |  |
| `grade` | string \| null |  |  |
| `verdict` | string \| null |  |  |
| `avgPrice` | number \| null |  |  |
| `medianPrice` | number \| null |  |  |
| `minPrice` | number \| null |  |  |
| `maxPrice` | number \| null |  |  |
| `avgCarts` | number \| null |  |  |
| `withCartsPct` | number \| null |  |  |
| `recentSalesPct` | number \| null |  |  |
| `bestsellerPct` | number \| null |  |  |
| `starSellerPct` | number \| null |  |  |
| `adDensityPct` | number \| null |  |  |
| `freeShippingPct` | number \| null |  |  |
| `avgRating` | number \| null |  |  |
| `avgSellerSales` | number \| null |  |  |
| `canonicalUrl` | string \| null |  |  |
| `inStock` | boolean \| null |  |  |
| `isPersonalizable` | boolean \| null |  |  |
| `materials` | array \| null |  |  |
| `tags` | array \| null |  |  |
| `taxonomyId` | integer \| number \| null |  |  |
| `hasVideo` | boolean \| null |  |  |
| `reviewId` | string \| null |  |  |
| `reviewText` | string \| null |  |  |
| `reviewCreatedAt` | integer \| number \| string \| null |  |  |
| `topShops` | array \| null |  |  |
| `nodeType` | string \| null |  |  |
| `depth` | integer \| number \| null |  |  |
| `parentSlug` | string \| null |  |  |
| `sourceHost` | string \| null |  |  |
| `parserSource` | string \| null |  |  |
| `requestedMarket` | string \| null |  |  |
| `effectiveMarket` | string \| null |  |  |
| `leadSource` | string \| null |  |  |
| `leadReveal` | string \| null |  |  |
| `leadAbsences` | object \| null |  |  |

## Sample preview

All 2 rows of the free sample, one column per line; personal contact columns removed and emails masked. [Full sample CSV](https://shop.opendata.best/samples/etsy-listings.csv)

| Column | Row 1 | Row 2 |
|---|---|---|
| `title` | Ceramic pour-over kettle 1.0L | Banneton proofing basket 9 inch |
| `name` | Ceramic pour-over kettle 1.0L | Banneton proofing basket 9 inch |
| `listingId` | 10481234 | 20489901 |
| `url` | https://www.etsy.com/ip/10481234 | https://www.etsy.com/ip/20489901 |
| `price` | 29.99 | 18.50 |
| `salePrice` | $29.99 | $18.50 |
| `currency` | USD | USD |
| `reviewCount` | 128 | 76 |
| `imageUrl` | https://cdn.example.com/kettle-10481234.jpg | https://cdn.example.com/banneton-20489901.jpg |
| `shopUrl` | https://www.etsy.com/ip/10481234 | https://www.etsy.com/ip/20489901 |

Seller emails, phone numbers, messages and shop financial figures are not included; missing details stay empty.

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
Use the OpenData MCP server to collect Etsy Listings data. Request: Search words: wedding sign. Return up to 20 rows (one row per entity) as a table with these columns: title, name, listingId, url, price, salePrice, currency, reviewCount, imageUrl, shopUrl. Tell me how many rows were delivered and what they cost before showing them.
```

**Prompt to analyse the CSV**

```text
I attached a CSV export of Etsy Listings (10 columns, one row per entity). Compare prices and discounts for similar items. Sort by number of reviews to compare well-reviewed listings. Group listings by shop to compare each shop's range. Use only the values in the file and point out empty columns instead of guessing. Note: Seller emails, phone numbers, messages and shop financial figures are not included; missing details stay empty.
```

## n8n, Clay and Make

All three run `lentic_clockss/etsy-scraper` with your Apify token; cap spending with `maxTotalChargeUsd`.

**Apify API**

```bash
curl -X POST "https://api.apify.com/v2/acts/lentic_clockss~etsy-scraper/run-sync-get-dataset-items?maxTotalChargeUsd=1" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"query": "ceramic planter", "maxResults": 5}'
```

**n8n**: Apify node ([integration docs](https://docs.apify.com/platform/integrations/n8n)) → *Run an Actor and get dataset* → Actor `lentic_clockss/etsy-scraper` → paste the example input. Or the [n8n-nodes-opendata-actors](https://github.com/kaneliu120/n8n-nodes-opendata-actors) community node with *Max Total Charge (USD)* (`maxTotalChargeUsd`, default $1).

**Clay**: *Run Apify Actor* ([Clay × Apify](https://www.clay.com/integrations/data-provider/apify)); replace the `{{…}}` placeholder with a column reference.

```json
{
  "actorId": "lentic_clockss/etsy-scraper",
  "input": {
    "query": "{{Search query}}",
    "maxResults": 5
  }
}
```

**Make**: Apify *Run an Actor* ([integration docs](https://docs.apify.com/platform/integrations/make)) with *Run synchronously* → *Get Dataset Items* (`defaultDatasetId`) → Google Sheets / CRM.

## Pricing, billing and limits

- One delivered row = one billable unit on every channel. A confirmed empty result, an input error, a source failure or a timeout creates no billable rows.
- OpenData Shop: first 1,000 rows $5.00 per 1,000, additional rows $3.00 per 1,000, $1.00 minimum. Missing rows are credited to your account balance automatically ([refund policy](https://shop.opendata.best/pages/refund)).
- MCP gateway: $0.005 per delivered row (prepaid OpenData balance).
- x402: $0.003 per delivered row in USDC on Base.

### How much does it cost to scrape Etsy?

The Actor uses pay-per-event pricing. Platform usage is included in these prices.

| Apify plan | Start event | Price per row | Price per 1,000 rows |
| --- | --- | --- | --- |
| Free | $0.005 | $0.003 | $3.00 |
| Starter | $0.005 | $0.003 | $3.00 |
| Scale | $0.005 | $0.0026 | $2.60 |
| Business | $0.005 | $0.0022 | $2.20 |
| Platinum | $0.005 | $0.002 | $2.00 |
| Diamond | $0.005 | $0.0016 | $1.60 |

Start billing is one event per GB of allocated memory, minimum one. At the default **512 MB**, one start costs **$0.005**.

`maxResults` applies to each input (default 70, up to 500); larger requests are collected in parts of 70, and all row types count together. Free-plan runs are capped at 200 rows, with a limit of 10 runs of this Actor.

The run stops at your **Maximum cost per run** (`maxTotalChargeUsd`), which can reduce delivery.

Example: two keywords returning 5 rows each deliver 10 rows; on the Free plan at 512 MB the cost is `10 × $0.003 + $0.005 = $0.035`. A run with no rows can still incur the start fee.

- The Apify Free plan includes **$5.00** in monthly usage credit, about **1,666 rows** at `$0.003` per row.

### Limitations

- One order covers one keyword search or one Etsy shop, with up to 100,000 rows and prices for one of 30 ship-to countries.
- When a shop address is given, search words and sort order are ignored.
- Seller emails, phones, Etsy Messages, shop financial figures and custom order messages are excluded, and no custom requests are sent for you.

- No login-only pricing, private account data, or order actions.
- Numeric shop collection uses US/USD English settings and covers first-page listings only.
- Search can stop at page 99 for supported US/USD English searches.
- Featured pages can disappear, and category coverage can be incomplete.
- Ratings on listing rows may describe the shop; check `ratingScope` before analysis.
- A plain (not graceful) abort stops the run immediately and delivers nothing.

## FAQ

**What information is in the Etsy listings file?**

Each row describes a listing, with its name, photo and link, plus the shop name and shop link. You can compare prices and currencies, with original prices, sale prices and discount percentages showing markdowns. Some custom handmade items have price ranges. Ratings and review counts help you compare customer feedback.

**Can I order all listings of one Etsy shop?**

Yes. Paste the shop's web address under Etsy shop address (all listings of one shop), or enter Search words such as wedding sign. Order (keyword searches only) offers Most relevant; Price, lowest first; Price, highest first; or Newest first. For either search, Ship-to country (sets currency and prices) sets the prices you see.

**Does the Etsy file include seller emails or messages?**

No. Rows carry the public shop name and shop link, and an order for one shop also gets a shop row that can include the owner's name and the shop location as Etsy shows them; seller emails, phone numbers, Etsy Messages and shop financial figures are not collected, and no custom order requests are sent for you. Blank values stay empty. Coverage is public Etsy listings, and one order can ask for up to 100,000 rows.

**How do I research prices for wedding signs on Etsy?**

Order the keyword wedding sign, for example 50 rows. Compare prices and discounts across shops to see the usual price range. Ratings and review counts help you compare customer feedback. Count discounted listings to see how often items are on sale before setting your own price.

**How long does an Etsy listings file take to arrive?**

The listings are collected after you order, so prices and discounts are those shown on Etsy that day. Most orders arrive within 24–48 hours of payment, and delivery happens within 72 hours at the latest; you download the file from your order page. If the keyword or shop has fewer listings than you paid for, the amount for the missing rows is credited to your account balance automatically.

**Is it legal to scrape Etsy?**

This Actor targets public data. You are responsible for checking applicable terms and data-protection law; personal data requires a lawful basis.

**Why did my run end as ABORTED?**

Runs no longer pause as ABORTED when the timeout is too short; they end SUCCEEDED with partial results, as described above. ABORTED means the run was aborted. Use Abort gracefully to keep the rows collected so far and get a cursor.

**How many results can I get?**

Request 1–500 rows per input. Matches, page limits, your cost cap, and Free-plan limits may reduce that number.

**Why are some fields empty?**

Etsy does not expose every field on every page, and detail enrichment may be skipped or incomplete. Missing values can be null, empty, or absent; that is not proof of zero.

**Why do `leadAbsences` reasons look different from earlier runs?**

Each reason uses an English code with a short explanation, such as gated (contacting the seller requires signing in to Etsy) .

**Can I scrape by category or shop?**

Yes. Use categorySlug for category listings, shopName or shopId for a shop, and mode: "categories" for category rows.

**Does ship-to selection change currency?**

shipTo accepts any of 250 ISO-3166 country codes plus ROW ( US / USD fallback) and applies regional currency, language, and destination preferences across collection channels. Rows show shipTo , currency , and shipping fields.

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
