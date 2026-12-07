# Walmart Product Cards | Price, Brand & Seller

**Walmart 商品卡片表｜价格、品牌与卖家**

E-commerce / 电商 · Source: walmart.com · Full web page: [https://kaneliu120.github.io/datasets/walmart-com/](https://kaneliu120.github.io/datasets/walmart-com/)

A spreadsheet of Walmart products for your search in the United States, Canada or Mexico, with prices, brands, sellers, ratings and review counts, collected from public pages after you order.

| | |
|---|---|
| Coverage | Walmart products, prices, offers, variants, categories and reviews for the US, Canada and Mexico, one row per entity. |
| Collection modes | Auto (infer from the fields you fill) (`auto`), Keyword search (`search`), Category browse (`browse`), All departments (`departments`), Product detail (`product`), Product catalog (`catalog`), Category hub (`categoryHub`), US seller leads (`sellers`), US product reviews (`reviews`), US home layout shelves (App) (`home`) |
| Markets (3) | United States, Canada, Mexico |
| Row contract | 1 row = 1 entity. Each row is one product shown in public Walmart search results for your Search words. |
| Output fields | 130 documented; free sample has 10 columns |
| Order size | 1–100,000 rows per shop order (default 200) |

## Where to get it

| Channel | Link |
|---|---|
| OpenData Shop | [Order as CSV or Excel (English product page)](https://shop.opendata.best/products/walmart-price-list) |
| OpenData Shop | [中文商品页](https://shop.opendata.best/products/walmart-price-list?lang=zh) |
| Free sample | [Online sample preview](https://shop.opendata.best/samples/walmart-price-list) |
| Free sample | [Download the sample CSV (no login)](https://shop.opendata.best/samples/walmart-price-list.csv) |
| Claude | [Connect Claude to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-claude) |
| Gemini | [Connect Gemini CLI to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-gemini) |
| MCP gateway | [OpenAPI description of this source's MCP tool](https://ai.opendata.best/s/walmart-com/openapi.json) |
| Apify Store | [Apify Actor walmart-scraper](https://apify.com/lentic_clockss/walmart-scraper) |
| x402 (USDC on Base) | [OpenAPI description, pay per row without an account](https://x402.opendata.best/s/walmart-com/openapi.json) |
| RapidAPI | [RapidAPI listing (kaneliu10 team)](https://rapidapi.com/kaneliu10/api/walmart-products-and-reviews) |
| API.market | [API.market listing](https://api.market/store/opendata-best/walmart-products) |
| APIHub.io gateway | [OpenAPI 3.0 description of the APIHub.io gateway](https://ah-walmart-com.opendata.best/s/walmart-com/openapi.json) |
| n8n | [n8n-nodes-opendata-actors (OpenData Catalog node, source walmart-com)](https://www.npmjs.com/package/n8n-nodes-opendata-actors) |
| Wiki | [Encyclopedia article for this Actor / Worker](https://kaneliu120.github.io/wiki/actors/walmart-com/) |
| Wiki | [Directory of all public Apify Actors and Workers](https://kaneliu120.github.io/wiki/apify-actors/) |
| Hugging Face | [Sample CSV on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/samples/walmart-price-list.csv) |
| Hugging Face | [Product documentation on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/products/walmart-com.md) |
| Web page | [https://kaneliu120.github.io/datasets/walmart-com/](https://kaneliu120.github.io/datasets/walmart-com/) |

MCP endpoint for this source: `https://ai.opendata.best/s/walmart-com/mcp` · all sources: `https://ai.opendata.best/mcp` (MCP clients only).

API.market native MCP endpoint: `https://api.market/api/mcp/opendata-best/walmart-products` (API.market key required).

x402 pay-per-call endpoint: `https://x402.opendata.best/s/walmart-com/v1/search` (402 quote, USDC on Base).

## Overview

You get a file with one row per product shown in public Walmart search results for your keyword and chosen country site.

Product names, brands and pictures help you identify items. You can compare prices and currencies alongside the price wording displayed by Walmart. Seller names and references identify merchants and offers. Average ratings and review counts help you compare customer feedback, and product links let you review the original pages.

Coverage includes the United States, Canada and Mexico country sites.

### What the file contains

- **Products and sellers.** You get product names, brands and pictures, with seller names and references to identify merchants and offers.
- **Prices and country sites.** You can compare numeric prices and the displayed price wording in each country site’s currency.
- **Reviews and product links.** You get average ratings, review counts and product links to compare feedback and review items.

### What does Walmart Scraper do?

Walmart Scraper collects publicly visible data from `walmart.com`, `walmart.ca` and `walmart.com.mx`. Use it for price monitoring, assortment comparisons and review analysis. Each run uses one market and one mode.

- `search`, `browse` and `catalog` return product listings.
- `product` returns details for product URLs or item IDs.
- `departments` and `categoryHub` return categories.
- `sellers` and `reviews` return US seller and review rows.
- `enrichDetails` adds product details to search or browse rows; it is off by default.
- `expandVariants` and `includeOffers` are off by default. Product-page review previews are off with `maxReviews: 0`. With `includeOffers` on, other sellers' offers become separate rows: every seller on US products, only the offers the product page shows on CA and MX, so a product can have 0 offer rows (not billed). With it off the product row still shows `additionalOfferCount`. Products, offers, variants and reviews share the input's row limit; each delivered row has the same price.

### What data can you extract from Walmart?

Fields depend on the mode and what Walmart publishes. `rowType` identifies the entity; `entityKey` identifies its row. Where present, `parentUsItemId` links a child row to its product; paginated review rows use `itemId`.

#### Product rows

| Field | Description | Example |
| --- | --- | --- |
| `rowType` | Entity type | `product` |
| `entityKey` | Row identity | `product:14628565544` |
| `usItemId` | Walmart item ID | `14628565544` |
| `name` | Product name | `Paper towels` |
| `productUrl` | Walmart product link | `https://www.walmart.com/ip/14628565544` |
| `price` | Current displayed price | `27.66` |
| `currency` | Price currency | `USD` |
| `averageRating` | Average customer rating | `4.7` |
| `availabilityStatus` | Published stock status | `IN_STOCK` |
| `sellerName` | Seller name | `Walmart.com` |
| `pricedForPostalCode` | Postal code used for the displayed price, when confirmed | `72712` |
| `locationStatus` | `applied` when the page agreed on the requested location, else `walmartDefaultStore:<storeId>` | `applied` |

#### Variant rows

| Field | Description | Example |
| --- | --- | --- |
| `parentUsItemId` | Parent product ID | `604342441` |
| `variantId` | Variant ID | `123456789` |
| `variantOptions` | Size, color or other options | `{"color":"White"}` |

#### Offer rows

Delivered only with `includeOffers: true`.

| Field | Description | Example |
| --- | --- | --- |
| `offerId` | Seller's offer ID | `example-offer-id` |
| `sellerName` | Seller making this offer | `Example Store` |
| `price` | Offer price, when shown | `29.99` |

#### Review rows

| Field | Description | Example |
| --- | --- | --- |
| `reviewId` | Review ID | `example-review-id` |
| `itemId` | Product ID in paginated reviews | `604342441` |
| `rating` | Customer's score | `5` |
| `reviewText` | Review text | `Fits as expected.` |
| `verifiedPurchase` | Purchase verification, when shown; empty when the review shows no badges | `true` |
| `helpfulVotes` / `unhelpfulVotes` | Shopper votes on the review | `12` / `1` |
| `reviewSource` | Which surface produced the row (see below) | `ssr_reviews_paginator` |

`reviewSource` distinguishes `ssr_reviews_paginator` (`reviews` mode pagination) from `app_pdp_first_page` (first-page preview bundled with a product, sized by `maxReviews`). Review rows exclude reviewer personal identifiers (`authorId`, `userNickname`, reviewer locations) and provide ratings, text, dates, vote counts and review metadata instead.

#### Category rows

| Field | Description | Example |
| --- | --- | --- |
| `categoryId` | Category ID | `3944` |
| `categorySlug` | Category URL name | `electronics` |
| `name` | Category name | `Electronics` |

#### Seller rows

| Field | Description | Example |
| --- | --- | --- |
| `catalogSellerId` | Numeric storefront ID | `101174524` |
| `sellerDisplayName` | Storefront name | `Example Store` |
| `phones` | Published seller phone entries | `[{"value":"+1 555 0100","type":"seller"}]` |
| `emails` | Published seller email entries | `[{"value":"name@example.com","type":"seller"}]` |
| `leadAbsences` | Reasons contact fields are empty | `{"person":"Not on this site (no contact person)"}` |

#### Full field surface and App-only fields

Product and search rows include two extra objects when available:

- `appOnly` — values returned only on the App surface.
- `appSurface` — more structured fields keyed by entity and JSON path; it respects `maxReviews` and `expandVariants` and summarizes oversized arrays. `appSurfaceDiag` reports present, absent and trimmed counts.

### How to scrape Walmart

1. Open Walmart Scraper in Apify Console.
2. Enter one target, such as `keyword`, and choose `market`.
3. Set `maxResults` to `3` for a small first run.
4. Click **Start** and wait for completion.
5. Download the dataset or read it through the API.

Empty input starts the form's example search for `wireless earbuds`, limited to 3 rows. Normal start and row charges apply. With `mode: "auto"`, filling one target selects its mode. If you mix target types, product URLs take priority over item IDs, seller URLs, seller IDs, keywords, categories and seller shards. Check `INPUT_REPORT` for ignored fields.

#### Search

Fill `keyword` or `keywords`. Use separate runs for different markets. Choose `sort`, price bounds or `excludeSponsored` to narrow listing rows.

#### Browse

Fill `categoryId`; `categorySlug` is optional. This returns products, not category rows.

#### Catalog

Choose `mode: "catalog"` and supply `categoryId`. `facetCrawl` adds category filter slices; it does not guarantee every product in a category.

#### Departments

Choose `mode: "departments"`. No target is needed, and this does not become the example search.

#### Category hub

Choose `mode: "categoryHub"` with `categoryId` or `categorySlug` to collect category links. A slug alone also selects this mode automatically.

#### Product

Fill `productUrls` or `usItemIds`. `productUrls` takes product page links (`/ip/.../<item id>`) from all three markets and `{"url": "<link>"}` objects; `walmrt.us` short links and `requestsFromUrl` lists are not fetched, so paste the full product link. Separate links in one entry with whitespace or a comma before the next `http(s)://` link. Optional variants, secondary offers and review previews consume the same row allowance as the product.

#### Sellers

Use `catalogSellerIds`, `sellerUrls`, or `slpShard` with `mode: "sellers"`. This mode is US-only. `slpOffset` skips entries within a chosen seller sitemap shard. Each seller returns its profile and first storefront page; its full catalog is not paginated, so search or browse for its products.

#### Reviews

Choose `mode: "reviews"` with product URLs or item IDs and `market: "US"`. It reads review pages rather than just the product-page preview. Here, `maxReviews: 0` uses the remaining `maxResults` allowance; it does not disable reviews.

#### Home

Choose `mode: "home"` with `market: "US"` and no target field. It reads the App home layout: the merchandised shelves and their items. Each row names its shelf (`shelfModuleId`, `shelfModuleType`, `shelfZone`) and carries `shelfScope: "home_layout_not_catalogue"`. `modulesRead`, `modulesWithItems` and `emptyZones` separate an empty shelf from an unread one. The layout does not paginate.

### What you can do with it

- Sort by price within one currency to compare products.
- Filter by seller to compare its offers.
- Compare average ratings alongside review counts.

### Why use this Walmart scraper?

- **Pay per delivered row.** Pages tried are not result charges; the start fee is separate.
- **Keep delivered results.** A run that reaches its timeout delivers the rows collected so far and gives you a cursor to continue.
- **Understand failures.** Input errors identify the field to fix.
- **See missing data.** Unavailable fields remain empty; contact fields include absence reasons.
- **Use several inputs.** Collect multiple keywords, product URLs or seller IDs in one run.
- **No setup.** No proxies or Walmart login needed.

## 中文说明

每条是与你填写的“搜索词”匹配的 Walmart 公开搜索结果中的一件商品。选择“Walmart 国家站”，可选填“邮编”，比较区域价格、品牌、卖家和买家反馈。

你会得到一份文件，每条对应一件商品，来自与你的关键词和所选国家站匹配的 Walmart 公开搜索结果。

商品名称、品牌和图片便于识别商品。你可以结合 Walmart 显示的价格文字，比较价格和币种。卖家名称和编号用于识别商家及报价，平均评分和评价数便于比较买家反馈，商品链接则可打开原始页面。

覆盖美国、加拿大和墨西哥国家站。

- **商品与卖家**：你会得到商品名称、品牌和图片，并可用卖家名称和编号识别商家及报价。
- **价格与国家站**：你可以比较以各国家站币种计的数字价格和页面显示的价格文字。
- **评价与商品链接**：你会得到平均评分、评价数和商品链接，便于比较反馈和查看商品。

**用法**

- 在同一币种内按价格排序，比较商品。
- 按卖家筛选，比较该卖家的报价。
- 结合评价数量一起比较平均评分。

**限制**

- 每个订单对应美国、加拿大或墨西哥的一个关键词，国家站留空时使用美国。
- 邮编必须符合该国格式，否则结果为空；美国价格为区域价格，不对应某家指定门店。
- 不提供类目浏览、排序方式，以及单独的商品选项记录或评价记录。
- 不含 Walmart+ 折扣、药房内部记录、私人联系方式和代为购买；每个订单可选 1 至 100,000 条。

## Input parameters

All 29 parameters of the Apify Actor `lentic_clockss/walmart-scraper` (from its input schema).

| Parameter | Title | Type | Default / allowed | What it does |
|---|---|---|---|---|
| `mode` | Mode | string | default `"auto"`; one of `auto`, `search`, `browse`, `departments`, `product`, `catalog`, `categoryHub`, `sellers`, `reviews`, `home` | Auto selects a mode from your target fields; choose a mode explicitly for catalogs, departments, category hubs or paginated reviews. Sellers and reviews modes support only the US market. `home` reads the App home layout: the merchandised shelves and their items, US only. It is a selection, not the full catalogue. |
| `keywords` | Keywords | array | — | Up to 10 search terms, each with its own maxResults allowance. Use this instead of keyword for several searches. |
| `keyword` | Keyword | string | — | One search term; use keywords instead for several terms. With no target, the Actor runs the small form example. |
| `productUrls` | Product URLs | array | — | Walmart product page links for product or reviews mode: walmart.com, walmart.ca or walmart.com.mx with /ip/.../ . Apify {"url": " "} request objects are accepted; remote lists such as requestsFromUrl and walmrt.us short links are not fetched — open them and paste the full product link. One entry may hold several links separated by whitespace or by a comma directly before the next http(s):// link. Each input shares its maxResults allowance across its product, offers and requested variant or review rows. |
| `usItemIds` | US Item IDs | array | — | Walmart numeric item IDs for product or reviews mode. Each ID has its own maxResults allowance. |
| `sellerUrls` | Seller storefront URLs | array | — | US Walmart storefront links, such as https://www.walmart.com/seller/101174524, for sellers mode. Each URL counts as one input. |
| `catalogSellerIds` | Catalog seller IDs | array | — | Numeric Walmart seller IDs, such as 101174524, for sellers mode. Each ID counts as one input. |
| `categoryId` | Category ID | string | — | Category number for browse or catalog mode, such as 3944 for electronics. Also accepted by categoryHub mode. |
| `categorySlug` | Category URL name | string | — | Category name from a Walmart URL, such as electronics. Optional with a category ID, or usable alone to select categoryHub mode. |
| `maxResults` | Max results per input | integer | default `70`; 1–500 | Maximum rows per keyword, product URL/item ID or seller URL/ID; other modes count as one input, and product, offer, variant and review rows share its allowance. Default 70, larger values are collected in parts of 70, and total delivery also follows your cost limit and the Free-plan limits of 200 rows per run and 10 runs. |
| `market` | Market | string | default `"US"`; one of `US`, `CA`, `MX` | Choose US (walmart.com), CA (walmart.ca) or MX (walmart.com.mx). Sellers and reviews modes require US. |
| `postalCode` | Postal / ZIP code | string | — | Request local pricing with a Canadian postal code or US ZIP code; Mexico does not apply this setting. Check pricedForPostalCode and RUN_SUMMARY for the actual pricing location, because the requested code is not always applied. When it is not applied, rows still deliver and carry `locationStatus: walmartDefaultStore: ` plus the store Walmart priced for. |
| `storeId` | Store ID | string | — | Optional Walmart store number, such as 5260, for location-dependent listings. Check the returned location before treating prices as store-specific. |
| `sort` | Sort | string | default `"best_match"`; one of `best_match`, `price_low`, `price_high`, `best_seller`, `highest_rated`, `new` | Listing sort order: best match, price ascending or descending, best seller, highest rated, or new. Default best_match. |
| `facet` | Facet | string | — | Optional listing filter expression copied from Walmart, such as brand:Apple. |
| `minPrice` | Minimum price | number | 0–… | Optional minimum listing price, in the selected market currency. |
| `maxPrice` | Maximum price | number | 0–… | Optional maximum listing price, in the selected market currency. Must be at least minPrice. |
| `excludeSponsored` | Exclude sponsored products | boolean | default `false` | Exclude sponsored product rows from listings when Walmart marks them as sponsored. |
| `reviewSort` | Review sort | string | default `"relevancy"` | Review order in reviews mode, such as relevancy or newest. Default relevancy. |
| `slpShard` | Seller sitemap shard | integer | 1–4 | Choose seller sitemap shard 1–4 for sellers mode. Use slpOffset to skip entries and maxResults to limit delivered rows. |
| `slpOffset` | Seller sitemap offset | integer | default `0`; 0–… | Number of seller entries to skip in the selected slpShard. Default 0. |
| `enrichDetails` | Add product details | boolean | default `false` | Add product-page details to search or browse rows, including available US seller contacts. Off by default; enrichLimit controls how many products receive details. |
| `enrichLimit` | Product detail limit | integer | default `5`; 1–50 | Maximum search or browse products to enrich when enrichDetails is true. Default 5, from 1 to 50. |
| `facetCrawl` | Crawl facets | boolean | default `false` | Include category filter slices in catalog mode. Off by default; this does not guarantee complete category coverage. |
| `facetCrawlMaxFacets` | Maximum facets to crawl | integer | default `15`; 1–100 | Maximum category filter slices to try when facetCrawl is true. Default 15, from 1 to 100. |
| `expandVariants` | Expand variants | boolean | default `false` | Return available product variants as separately billed rows within the input row limit. Off by default. |
| `includeOffers` | Include seller offers | boolean | default `false` | Return other sellers' offers as separately billed rows within the input row limit. US products list every seller. On CA and MX, or when Walmart returns no seller list, a product can have 0 offer rows, and 0 rows are not billed. Off by default; the product row still shows additionalOfferCount. |
| `maxReviews` | Maximum reviews | integer | default `0`; 0–500 | Maximum review rows: product pages and enriched listings provide only their available review preview, disabled at 0. In reviews mode, 0 uses the remaining maxResults allowance; a positive value adds a review cap. |
| `cursor` | Continue from cursor | string | — | Continue a run that stopped at its time limit or was aborted gracefully: paste RUN_SUMMARY.nextCursor from that run and keep the rest of the input the same. A cursor works once and is valid for 6 hours. Usually leave empty. |

### Example input

**Search input**

```json
{
  "keyword": "wireless earbuds",
  "maxResults": 3
}
```

**Browse input**

```json
{
  "categoryId": "3944",
  "maxResults": 3
}
```

**Catalog input**

```json
{
  "mode": "catalog",
  "categoryId": "3944",
  "facetCrawl": true,
  "facetCrawlMaxFacets": 2,
  "maxResults": 5
}
```

## Output fields

| Field | Type | Title | Description |
|---|---|---|---|
| `additionalOfferCount` | integer \| number \| null |  |  |
| `address` | object |  | Published seller address with street, unit, locality, region, postalCode, country and full text where available. |
| `address1` | string \| null |  | First line of the seller address. |
| `address2` | string \| null |  | Additional seller address line, such as building or unit information. |
| `appOnly` | object \| null |  | App-channel-only fields: values the named GraphQL App surface returns that the older SSR lane (__NEXT_DATA__) never populated. Absent on rows collected through the web lane. |
| `appSurface` | object \| null |  | The research manual's full field catalogue projected onto this row, keyed by entity (item, offer, listing, search, review, seller, shelf, brand, carousel) and then by the manual's own JSON path, e.g. appSurface.item["data.contentLayout.pageMetadata.location.city"]. Covers four frames that share the GetProduct / SearchService bodies: data.product (and its item entry), data.contentLayout, data.idml, data.reviews; __NEXT_DATA__ paths are excluded because the App lane never returns them. Array-valued paths appear as {count, sample?, truncated?, sampleDropped?, oversized?} digests; container paths appear as {oversized, keys\|entries} because their leaves are projected separately. |
| `availabilityStatus` | string \| null |  | Availability status reported by Walmart, when present. |
| `averageRating` | number \| string \| null |  |  |
| `badges` | array \| null |  | Badges shown on the listing, e.g. Best seller, Rollback, Popular pick. |
| `brand` | string \| null |  |  |
| `brandUrl` | string \| null |  | Brand link shown on the product page. |
| `browseUrl` | string \| null |  | Walmart browse page link (/browse/...) for a category row. |
| `canonicalUrl` | string \| null |  |  |
| `capturedAt` | string \| null |  | UTC time (ISO 8601) the row was collected. |
| `catalogSellerId` | string \| null |  | Numeric seller identifier from the Walmart storefront link. |
| `categoryId` | string \| null |  |  |
| `categoryPath` | array \| null |  | Category names and links leading to the product listing. |
| `categorySlug` | string \| null |  |  |
| `city` | string \| null |  | City in the seller address. |
| `classType` | string \| null |  |  |
| `conditionType` | string \| null |  | Item condition, e.g. New, Restored, Pre-owned. |
| `country` | string \| null |  | Country in the seller address. |
| `countryCode` | string \| null |  | Seller phone country prefix, when available. |
| `cpUrl` | string \| null |  | Walmart category landing page link (/cp/...) for a category row. |
| `currency` | string \| null |  | Price currency for the market: USD, CAD or MXN. |
| `deactivationStatus` | string \| null |  | Seller account status reported by Walmart, when available. |
| `depth` | integer \| null |  | Depth of a category row in the department tree (0 = top-level department). |
| `discountPercent` | integer \| number \| null |  | Discount against the was/list price, in percent. |
| `emails` | array |  | Published seller email entries with value and type. Empty when unavailable, including Canada and Mexico. |
| `entityKey` | string \| null |  | Row identity used to avoid duplicate entities. |
| `finalCostByWeight` | boolean \| number \| string \| null |  |  |
| `fulfillment` | object \| null |  | Available shipping and pickup information from the product page. |
| `fulfillmentType` | string \| null |  | How the offer is fulfilled, e.g. shipping, pickup, delivery, or Walmart Fulfillment Services. |
| `geo` | object |  | Latitude and longitude fields; these pages do not provide seller coordinates. |
| `hasSellerBadge` | boolean \| null |  | Whether Walmart shows a seller badge. |
| `helpfulVotes` | integer \| null |  | Number of shoppers who marked the review helpful. |
| `idml` | object \| null |  | Product description, highlights, specifications, warranty, ingredients and warnings, when shown. |
| `imageUrl` | string \| null |  |  |
| `images` | array \| null |  | Product image links (strings), main image first. |
| `isAddressVisibilityExempted` | boolean \| null |  | Whether the seller is exempt from showing an address; unavailable address fields have absence reasons. |
| `isAlcoholSeller` | boolean \| null |  | Whether Walmart identifies the seller as an alcohol seller. |
| `isContactVisibilityExempted` | boolean \| null |  | Whether the seller is exempt from showing contact details; unavailable contacts have absence reasons. |
| `itemId` | string \| null |  | Parent product item ID on paginated review rows. |
| `keyword` | string \| null |  |  |
| `leadAbsences` | object |  | Reasons individual contact fields are empty, beginning with Not on this site, Gated or Not verified. |
| `leadReveal` | string |  | Availability of seller contact data, such as visible or absent. |
| `leadSource` | string |  | Source of contact data, such as a listing, product page or seller storefront. |
| `location` | object \| null |  | Product-page location information, including postal code, city and state where available. |
| `locationStatus` | string \| null |  | How Walmart priced this row relative to the requested location. `applied` when every collected page agreed on the requested postal code (or requested store); `near: ` when Walmart priced the row for a nearby store (given by storeId) serving the requested location instead of the exact one asked; `walmartDefaultStore: ` when the asked postal code did not take and Walmart priced the row for its own default store, so the price is not the requested location's price; null when no location was asked or the page said nothing about one. |
| `market` | string \| null |  | Walmart market: US, CA or MX. Sellers and reviews modes are US-only. |
| `mode` | string \| null |  | Collection mode: search, browse, departments, product, catalog, categoryHub, sellers, reviews or home. |
| `model` | string \| null |  | Manufacturer model number, when published. |
| `name` | string \| null |  |  |
| `numberOfReviews` | integer \| number \| null |  |  |
| `offerId` | string \| null |  |  |
| `org` | object |  | Seller organization name and identifier. The identifier differs between product and seller rows; use sellerId and catalogSellerId when matching them. |
| `page` | integer \| number \| null |  | Review page number for reviews mode. |
| `parentCategoryId` | string \| null |  | Category id of the parent category, when the row is a subcategory. |
| `parentName` | string \| null |  |  |
| `parentUsItemId` | string \| null |  | Parent product ID on variant, offer and product-preview review rows. |
| `person` | object \| null |  | Contact person information; not supplied by the supported pages. |
| `phones` | array |  | Published seller phone entries with value and type. Empty when unavailable, including Canada and Mexico. |
| `postalCode` | string \| null |  | Requested postal code, included only when the pricing location is confirmed; otherwise check location warnings. |
| `price` | number \| string \| null |  |  |
| `priceLines` | array \| null |  | Product price details, such as unit prices and prices by weight. |
| `priceString` | string \| null |  |  |
| `pricedForPostalCode` | string \| null |  | Postal code used for displayed prices when all collected pages agree. |
| `pricedForStoreId` | string \| null |  | Walmart store id the page actually priced this row for; compare with storeId and locationStatus. |
| `primaryProductId` | string \| null |  | Walmart product-page identifier; use usItemId or productUrl to identify a product across exports. |
| `productUrl` | string \| null |  |  |
| `rating` | integer \| number \| null |  | Customer review rating from 1 to 5. |
| `requestedUrl` | string \| null |  | The input link this row was collected for, as sent by the caller. |
| `returnPolicy` | object \| string \| null |  | Return policy shown on the product page (return window and terms), when published. |
| `reviewId` | string \| null |  | Identifier of the customer review. |
| `reviewSource` | string \| null |  | Which surface produced this review. `app_pdp_first_page` is the first review page bundled inside the product response (a sample, capped by maxReviews); `ssr_reviews_paginator` enumerates the review pages and is the complete lane. Same field names on both, different coverage. |
| `reviewSubmissionTime` | string \| null |  | Review submission time, when published. |
| `reviewText` | string \| null |  | Customer review text. |
| `reviewTitle` | string \| null |  | Customer review heading. |
| `reviews` | object \| null |  | Product-page review summary and preview status. Individual reviews are delivered as separate review rows. |
| `rowType` | string \| null |  | Entity type for grouping product, variant, offer, review, category and seller rows. |
| `savings` | integer \| number \| null |  | Amount saved against the was/list price, in the market currency. |
| `scopeLevel` | string \| null |  | Category level of a departments / categoryHub row, e.g. department, category or subcategory. |
| `scrapedAt` | string \| null |  |  |
| `searchRank` | integer \| null |  | 1-based position of the row on the search, category or seller results it came from. |
| `secondaryOffers` | array \| null |  | Not filled on product rows. With includeOffers on, each seller offer is a separate rowType=offer row; with it off, see additionalOfferCount. |
| `sellerAboutUs` | string \| null |  | Seller description shown on the storefront. |
| `sellerDisplayName` | string \| null |  | Seller storefront display name, falling back to sellerName when needed. |
| `sellerEmail` | string \| null |  | Seller email shown on the US storefront, when available. |
| `sellerId` | string \| null |  | Seller identifier shown by Walmart; may differ from the numeric catalogSellerId. |
| `sellerLogoUrl` | string \| null |  | Seller logo image link, when shown. |
| `sellerName` | string \| null |  |  |
| `sellerPageUrl` | string \| null |  | US Walmart storefront link for the seller. |
| `sellerPhone` | string \| null |  | Seller phone shown on the US storefront, when available. |
| `sellerReviews` | object \| null |  | Seller review totals and average overall rating, when shown. |
| `sellerStoreFrontURL` | string \| null |  | US seller storefront link from a product page; unavailable for Canada and Mexico. |
| `sellerType` | string \| null |  |  |
| `shelfModuleId` | string \| null |  | Home-layout module that placed this item. |
| `shelfModuleName` | string \| null |  | Home module display name as authored in the merchandising tool. |
| `shelfModuleType` | string \| null |  | Home module type, such as PrismScrollableItemGrid or PrismAdjustableBanner. |
| `shelfPageType` | string \| null |  | Page type the module targeted, such as MobileHomescreen. |
| `shelfPublishedDate` | string \| null |  |  |
| `shelfScope` | string \| null |  | Present on home rows. The home layout is a merchandised selection, not the full catalogue: two rows for one item on different shelves are both real, and a 20-row run has swept nothing. |
| `shelfStatus` | string \| null |  |  |
| `shelfVersion` | integer \| null |  |  |
| `shelfZone` | string \| null |  | Home page zone the module renders into, such as contentZone5. |
| `shortDescription` | string \| null |  |  |
| `snapEligible` | boolean \| null |  |  |
| `soldByWeight` | boolean \| null |  |  |
| `source` | string \| null |  | Source name: walmart. |
| `sponsored` | boolean \| null |  |  |
| `state` | string \| null |  | State or region in the seller address. |
| `storeId` | string \| null |  | Walmart store id the request asked prices for (from the storeId input), when one was given. |
| `syndicationSource` | object \| string \| null |  | Original site of a syndicated review (the brand or retailer it was collected from), when the review was not written on Walmart. |
| `title` | string \| null |  |  |
| `type` | string \| null |  | Entity type: product, variant, offer, review, category or seller. |
| `unhelpfulVotes` | integer \| null |  | Number of shoppers who marked the review not helpful. |
| `unitPrice` | string \| null |  | Price per unit as shown by Walmart, e.g. "$0.25/oz". |
| `upc` | string \| null |  | Product UPC, when shown on the product page. |
| `usItemId` | string \| null |  | Walmart item identifier as returned by the selected market. |
| `variant` | object \| null |  | Details for the variant represented by this row. |
| `variantCount` | integer \| number \| null |  |  |
| `variantId` | string \| null |  | Identifier of the variant represented by this row. |
| `variantOptions` | object \| null |  | Variant options, such as color and size. |
| `variantProducts` | array \| null |  | Available variants are delivered as separate rows when expandVariants is true, not as this nested list. |
| `variants` | object \| null |  | Variant details are delivered as separate variant rows rather than this nested summary. |
| `verifiedPurchase` | boolean \| null |  | True when the review carries a verified-purchaser badge. Null when the review shows no badges at all, because no badge seen is not the same claim as not verified. |
| `wasPrice` | number \| null |  | Previous (strike-through) price as a number. Null when the page shows none. |
| `wasPriceString` | string \| null |  | Previous price exactly as the page displays it, for example "$54.98". Null when the source gave a number or nothing. |
| `web` | object |  | Walmart storefront link and social links. A Walmart storefront is not a seller-owned website; external seller websites and social links are not supplied. |
| `weight` | number \| string \| null |  |  |

## Sample preview

All 2 rows of the free sample, one column per line; personal contact columns removed and emails masked. [Full sample CSV](https://shop.opendata.best/samples/walmart-price-list.csv)

| Column | Row 1 | Row 2 |
|---|---|---|
| `name` | Ceramic pour-over kettle 1.0L | Banneton proofing basket 9 inch |
| `usItemId` | 10481234 | 20489901 |
| `productUrl` | https://www.walmart.com/ip/10481234 | https://www.walmart.com/ip/20489901 |
| `canonicalUrl` | https://www.walmart.com/ip/10481234 | https://www.walmart.com/ip/20489901 |
| `price` | 29.99 | 18.50 |
| `priceString` | $29.99 | $18.50 |
| `currency` | USD | USD |
| `brand` | Northwind Home | Example Bakery Lab |
| `sellerName` | Northwind Store | Example Market |
| `averageRating` | 4.6 | 4.4 |

US ZIP codes approximate regional web pricing rather than one exact store, and prices reflect collection time.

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
Use the OpenData MCP server to collect Walmart Product Cards data. Request: Search words: paper towels; Walmart country site: United States. Return up to 20 rows (one row per entity) as a table with these columns: name, usItemId, productUrl, canonicalUrl, price, priceString, currency, brand, sellerName, averageRating. Tell me how many rows were delivered and what they cost before showing them.
```

**Prompt to analyse the CSV**

```text
I attached a CSV export of Walmart Product Cards (10 columns, one row per entity). Sort by price within one currency to compare products. Filter by seller to compare its offers. Compare average ratings alongside review counts. Use only the values in the file and point out empty columns instead of guessing. Note: US ZIP codes approximate regional web pricing rather than one exact store, and prices reflect collection time.
```

## n8n, Clay and Make

All three run `lentic_clockss/walmart-scraper` with your Apify token; cap spending with `maxTotalChargeUsd`.

**Apify API**

```bash
curl -X POST "https://api.apify.com/v2/acts/lentic_clockss~walmart-scraper/run-sync-get-dataset-items?maxTotalChargeUsd=1" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"keyword": "wireless earbuds", "maxResults": 3}'
```

**n8n**: Apify node ([integration docs](https://docs.apify.com/platform/integrations/n8n)) → *Run an Actor and get dataset* → Actor `lentic_clockss/walmart-scraper` → paste the example input. Or the [n8n-nodes-opendata-actors](https://github.com/kaneliu120/n8n-nodes-opendata-actors) community node with *Max Total Charge (USD)* (`maxTotalChargeUsd`, default $1).

**Clay**: *Run Apify Actor* ([Clay × Apify](https://www.clay.com/integrations/data-provider/apify)); replace the `{{…}}` placeholder with a column reference.

```json
{
  "actorId": "lentic_clockss/walmart-scraper",
  "input": {
    "keyword": "wireless earbuds",
    "maxResults": 3,
    "keywords": [
      "{{Keywords}}"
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

### How much does it cost to scrape Walmart?

Pay-per-event pricing includes a **$0.005 start event** plus delivered rows. Start billing is one event per allocated GB, with a minimum of one; the default memory uses one event. Platform usage is included.

| Apify plan | Price per row | Price per 1,000 rows |
| --- | --- | --- |
| Free | $0.003 | $3.00 |
| Starter | $0.003 | $3.00 |
| Scale | $0.0026 | $2.60 |
| Business | $0.0022 | $2.20 |
| Platinum | $0.002 | $2.00 |
| Diamond | $0.0016 | $1.60 |

`maxResults` applies to each keyword, product URL/item ID, seller URL/ID, browse, catalog, departments, category hub or seller-shard input (default 70, collected in parts of 70 up to 500; shared across row types).

Free Apify plan runs are capped at 200 rows per run and 10 runs of this Actor. The whole run is capped by **Maximum cost per run** (`maxTotalChargeUsd` in the API).

Example: 3 keywords × 50 rows = 150 rows → `150 × $0.003 + $0.005 = $0.455` on the Free plan.

- The Apify Free plan includes **$5.00** in monthly usage credit, about **1,666 rows** at `$0.003` per row.

### Limitations

- Each order covers one keyword in the United States, Canada or Mexico, with United States used if the country site is empty.
- A ZIP or postal code must match the country format or results are empty; US pricing is regional, not for one exact store.
- Category browsing, sort order and separate product-choice or review rows are not offered.
- Walmart+ discounts, internal pharmacy records, private contacts and purchases are excluded; you can order 1 to 100,000 rows.

- Only `US`, `CA` and `MX` markets are supported; `sellers` and `reviews` modes are US-only.
- Listings, stock, prices and fields vary by location and collection time.
- Category slices and pagination do not guarantee a complete catalog.
- Variant and offer availability depends on the product page; child rows reduce the number of parent products within a row limit.
- Seller contact people, coordinates and external websites are not supplied; a Walmart storefront link is not a seller-owned website.
- A plain (not graceful) abort stops the run immediately and delivers nothing.

## FAQ

**What information is in the Walmart price list file?**

Each row describes a product with its name, brand, picture and page links. You can compare numeric prices, the displayed price wording and currencies. Seller names and references identify merchants and offers. Average ratings and review counts show customer feedback, while product references help match items across files.

**Can I get Walmart prices for one ZIP code, or for Canada and Mexico?**

Yes. Enter a search keyword (required), choose the Walmart country site, United States, Canada or Mexico, and add a ZIP or postal code for prices near that area. Each row already names the seller, and you can sort the file by price or rating yourself.

**Are Walmart+ member prices included in the file?**

No. The file holds public Walmart products shown in search results in the US, Canada and Mexico, without Walmart+ membership discounts or pharmacy back-office data. Prices are the public web price at collection time, and stock and local prices vary with the ZIP code. Private phone numbers and emails are never collected. You can order 1 to 100,000 rows.

**How can I compare Walmart paper towel prices near one ZIP code?**

Order the keyword paper towels on the country site United States with your ZIP code, then sort by price and compare brands, sellers and review counts. In the US the ZIP code brings prices close to that area, but they may not match one exact store. Order the same keyword with another ZIP code to see how local prices differ.

**When will I receive my Walmart price file?**

Most Walmart files are ready within 24–48 hours of payment, and all within 72 hours; you download the CSV from the order page. The products shown in search results are collected after you pay, so prices are the web prices of that day. If fewer products match than you paid for, the amount for the missing rows is credited to your account balance automatically.

**Is it legal to scrape Walmart?**

Only collect data you have a lawful right to access. You are responsible for Walmart's terms and applicable data-protection law. Publicly visible personal data still needs a lawful basis for collection and use.

**Why did my run end as ABORTED?**

Runs no longer pause as ABORTED when the timeout is too short; they end SUCCEEDED with partial results, as described above. ABORTED means the run was aborted. Use Abort gracefully to keep the rows collected so far and get a cursor.

**How many results can I get?**

Request 1–500 rows per input. Availability, filters, the run's cost limit and Free-plan limits can reduce delivery. A row limit is not a promise of that many matches.

**Why are some fields empty?**

Walmart may omit a field, hide seller contacts or show different details by market. leadAbsences explains missing contact data. Missing business values are not invented.

**Can I get prices for my postal code?**

Canada supports nearest-store selection. US prices may reflect a nearby or default Walmart location rather than the exact ZIP code. Check pricedForPostalCode ; postalCode is included only when confirmed. Mexico does not apply postal-code selection. locationStatus tells you what happened: applied means the requested location was used; near: means a nearby store served it; walmartDefaultStore: means the code did not take and Walmart priced the row for its own default store. Rows still deliver in every case.

**Can I collect seller contacts outside the US?**

No. Seller collection is US-only. Published contacts can appear on US seller rows and enriched product rows; visibility exemptions can leave them empty. Ordinary listing rows do not provide full seller contacts.

**Does product mode collect every review?**

No. Product mode and search/browse enrichment provide only available product-page previews when maxReviews is positive. Use US reviews mode for pagination, within your row limits.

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
- [Watsons Products | PH HK TW TH Prices & Brands](watsons-com.md)

_Generated 2026-11-30 from the live shop catalog, the Actor schemas and README, and the channel configs. Every link returned HTTP 200 when generated._
