# ASOS Fashion Products | Prices, Markdowns & Colourways

**ASOS 时尚商品｜价格、降价与色系**

E-commerce / 电商 · Source: asos.com · Full web page: [https://kaneliu120.github.io/datasets/asos-com/](https://kaneliu120.github.io/datasets/asos-com/)

This page sells a CSV price list of ASOS fashion products for your keyword and country site. Compare brands and colors, with prices and reduced prices when ASOS shows them; reduced prices can be empty.

| | |
|---|---|
| Coverage | ASOS fashion products, prices, size stock availability, categories and reviews across regional storefronts, one row per entity. |
| Collection modes | Auto (choose from your input) (`auto`), Category search (`categorySearch`), Keyword search (`keywordSearch`), Product detail (`productDetail`), Product reviews (`productReviews`), Categories & navigation (`categories`), Product sitemap (`sitemap`), Facet sitemap (`facetSitemap`), Selling fast (`sellingFast`), Markets & storefronts (`markets`) |
| Row contract | 1 row = 1 entity. Each row is one product from public ASOS search results, with brands, colors and prices to compare. |
| Output fields | 134 documented; free sample has 45 columns, collected 2026-11-26 |
| Order size | 1–7,000 rows per shop order (default 200) |

## Where to get it

| Channel | Link |
|---|---|
| OpenData Shop | [Order as CSV or Excel (English product page)](https://shop.opendata.best/products/asos-price-list) |
| OpenData Shop | [中文商品页](https://shop.opendata.best/products/asos-price-list?lang=zh) |
| Free sample | [Online sample preview](https://shop.opendata.best/samples/asos-price-list) |
| Free sample | [Download the sample CSV (no login)](https://shop.opendata.best/samples/asos-price-list.csv) |
| Claude | [Connect Claude to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-claude) |
| Gemini | [Connect Gemini CLI to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-gemini) |
| MCP gateway | [OpenAPI description of this source's MCP tool](https://ai.opendata.best/s/asos-com/openapi.json) |
| Apify Store | [Apify Actor asos-scraper](https://apify.com/lentic_clockss/asos-scraper) |
| x402 (USDC on Base) | [OpenAPI description, pay per row without an account](https://x402.opendata.best/s/asos-com/openapi.json) |
| RapidAPI | [RapidAPI listing (OpenData Best-Default team)](https://rapidapi.com/opendata-best-opendata-best-default/api/asos-fashion-products-prices-and-stock) |
| API.market | [API.market listing](https://api.market/store/opendata-best/asos-fashion) |
| APIHub.io gateway | [OpenAPI 3.0 description of the APIHub.io gateway](https://ah-asos-com.opendata.best/s/asos-com/openapi.json) |
| n8n | [n8n-nodes-opendata-actors (OpenData Catalog node, source asos-com)](https://www.npmjs.com/package/n8n-nodes-opendata-actors) |
| Wiki | [Encyclopedia article for this Actor / Worker](https://kaneliu120.github.io/wiki/actors/asos-com/) |
| Wiki | [Directory of all public Apify Actors and Workers](https://kaneliu120.github.io/wiki/apify-actors/) |
| Hugging Face | [Sample CSV on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/samples/asos-price-list.csv) |
| Hugging Face | [Product documentation on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/products/asos-com.md) |
| Web page | [https://kaneliu120.github.io/datasets/asos-com/](https://kaneliu120.github.io/datasets/asos-com/) |

MCP endpoint for this source: `https://ai.opendata.best/s/asos-com/mcp` · all sources: `https://ai.opendata.best/mcp` (MCP clients only).

API.market native MCP endpoint: `https://api.market/api/mcp/opendata-best/asos-fashion` (API.market key required).

x402 pay-per-call endpoint: `https://x402.opendata.best/s/asos-com/v1/search` (402 quote, USDC on Base).

## Overview

You get a file with one row per product, read from public ASOS search results for your search words and country site. You can compare fashion products across brands.

You can see product names, brands and colors, with product and color-version numbers to match items. Prices use the chosen site's currency. Reduced prices appear only when ASOS shows a markdown and can be empty. Photos and product links let you review styles, while color details show whether other versions are offered.

Coverage spans 14 country sites: United Kingdom, United States, Australia, Canada, Ireland, New Zealand, France, Germany, Italy, Spain, Netherlands, Sweden, Denmark and Hong Kong.

### What the file contains

- **Products and brands.** You get product names and brands, with identifying numbers to match the same items across searches.
- **Prices and markdowns.** You get prices in the chosen country site's currency, with reduced prices only when ASOS shows a markdown, so they can be empty.
- **Colors and pictures.** You can compare colors and color versions, with photo links, product links and whether more colors are offered.

### What does ASOS Scraper do?

ASOS Scraper collects public fashion, footwear, accessories and beauty catalog data from asos.com for retail price intelligence, variant size stock monitoring, assortment benchmarking and customer review analysis (one input per run; unofficial tool, not affiliated with ASOS).

- **Keyword search (`keywordSearch`):** search ASOS products by `query` with optional `sort`, `refine` and `currentPriceRange`.
- **Category search (`categorySearch`):** browse category listings by numeric `cid`, `bucket` or `categoryUrl`.
- **Product detail (`productDetail`):** inspect one product (or `productUrls`) with complete variant sizes, SKU/EAN identifiers, marketplace sellers, care instructions and stock status.
- **Product reviews (`productReviews`):** paginate verified customer reviews for a `productId` or `productUrl` with `reviewSort` and `reviewFilter`.
- **Categories (`categories`):** export the built-in category hierarchy or fetch the live per-country navigation tree (`liveNavigation: true`).
- **Product & facet sitemaps (`sitemap`, `facetSitemap`):** enumerate canonical product URLs or category+filter URLs with `<lastmod>` cutoff filtering (`updatedSince`).
- **Selling fast (`sellingFast`):** collect items flagged selling fast with `sellingFastExpiry` timestamps and full product detail stock.
- **Markets (`markets`):** list all 237 served countries with `countryCode`, `storeCode`, `siteUrl`, `primaryLang`, `currencies`, `sizeSchema` and optional `deliveryMethods`.

ASOS serves 237 countries through 13 storefronts: `COM`, `US`, `AU`, `DE`, `FR`, `ES`, `IT`, `NL`, `SE`, `DK`, `PL`, `ROE` and `ROW`. When `browseCountry` is omitted, the Actor infers the market from the store path (`/us/`, `/de/`, `/fr/`...), then `locale`, then an unambiguous `currency`, and defaults to `GB` (`UK` normalizes to `GB`).

Every output item carries `rowType` (`product`, `review`, `category`, `sitemap`, `facet` or `market`). Optional sub-item switches (`enrichDetails`, `expandColours`, `includeRelated`, `includeReviews`, `includeSaveCount`, `includeUgc`, `includeDelivery`, `includeFacetSwatches`, `liveNavigation`, `strictMarket`) are off by default so standard runs remain fast and predictable.

### What data can you extract from ASOS?

Every dataset item includes `rowType`, `entityId`, `browseCountry`, `mode` and `scrapedAt`, alongside mode-specific catalog, review or market attributes.

| Field | Description | Example |
| --- | --- | --- |
| `id` | ASOS product ID, review ID, category ID or country code | `"204402083"` |
| `colourWayId` | Variant colourway ID for multi-colour products | `"204402138"` |
| `title` | Product name, category label or review headline | `"Linen mix shirt in white"` |
| `brandName` | Brand name as listed on ASOS | `"ONLY & SONS"` |
| `price` | Current selling price in the selected currency | `32` |
| `reducedPrice` | Previous or RRP price before markdown | `40` |
| `currency` | Three-letter ISO currency code | `"GBP"` |
| `sizes` | Variant SKU, EAN and stock array (`productDetail` or `pdp`) | `[{"label":"M","sku":"1234567","isInStock":true}]` |
| `categoryIds` | Numeric `cid` array mapped from `plpIds` | `[8799, 27108]` |
| `rating` | Aggregate star rating and review count | `{"averageOverallRating":4.5,"totalReviewCount":120}` |
| `ratingDistribution` | 1–5 star count breakdown | `{"5":80,"4":25,"3":8,"2":4,"1":3}` |
| `reviewsSummary` | Recommendation percentage and Fit/Quality averages | `{"percentageRecommended":92}` |
| `reviewId` | Unique review identifier on `review` rows | `"319842110"` |
| `reviewText` | Customer review body text on `review` rows | `"True to size and breathable."` |
| `related` | Up to 24 Buy-the-Look outfit items (`includeRelated`) | `[{"id":"205612345","title":"Trousers","price":28}]` |
| `saveCount` | Public 30-day (`720`h) wishlist save count (`includeSaveCount`) | `{"value":1520,"duration":720}` |
| `ugcMedia` | Up to 5 deduplicated customer gallery items (`includeUgc`) | `[{"id":"u1","imageUrl":"https://..."}]` |
| `deliveryOptions` | Country shipping methods and thresholds (`includeDelivery`) | `[{"name":"Standard Delivery","price":4.5}]` |
| `facetSwatches` | Facet colour hex swatch map (`includeFacetSwatches`) | `{"base_colour":{"4":"#000000"}}` |
| `changeType` | Incremental diff status (`new`, `changed`, `unchanged`, `expired`) | `"changed"` |
| `previousValue` | Prior tracked price/stock snapshot (`incrementalMode`) | `{"price":36}` |

### How to scrape ASOS

1. Open ASOS Scraper in Apify Console.
2. Enter a target (`query`, `cid`, `bucket`, `categoryUrl`, `productId` or `productUrl`) with `mode: "auto"`, or select `productReviews`, `categories`, `sitemap`, `facetSitemap`, `sellingFast` or `markets`.
3. Pick your target market in `browseCountry` (for example `GB`, `US`, `DE`, `AU` or `ROW`) and set `maxResults` (`1–500`).
4. Enable optional enrichments such as `enrichDetails`, `includeReviews` or `incrementalMode` when needed.
5. Click **Start** and download your dataset in JSON, CSV, Excel, XML or Parquet.

Running with an empty input executes a 3-row `black dress` (`GB`) sample so you can inspect the output structure immediately.

### What you can do with it

- Sort by price to compare products within the same country site.
- Filter by brand to compare similar products.
- Count products by color to compare the range offered.

### Why use ASOS Scraper?

- **237 countries & 13 storefronts:** compare localized pricing, currency conversions, size schemas (`UK`, `US`, `EU`, `AU`) and regional stock availability across every country ASOS serves.
- **Full variant SKU & EAN visibility:** go beyond listing cards with `productDetail` or `enrichDetails: true` to track per-size stock status, EAN barcodes, marketplace sellers and markdown history.
- **Dedicated review & social proof signals:** paginate verified customer reviews up to `500` rows per product (`productReviews`), inspect 1–5 star `ratingDistribution` histograms, and capture 30-day `saveCount` plus `ugcMedia` gallery posts.
- **Stateful incremental monitoring:** schedule recurring price-drop or restock checks with `incrementalMode: "emitChanged"` so unchanged catalog items are filtered out before dataset delivery and billing.
- **Category & sitemap intelligence:** map the live per-country navigation tree (`liveNavigation: true`) with `categoryIds` aligned directly to `categorySearch` `cid` filters, or filter product/facet sitemaps by `updatedSince`.

## 中文说明

每条是 ASOS 公开搜索结果中的一件商品，可比较品牌、颜色和价格。填写“搜索词”，并选择“ASOS 国家站”，例如“英国”或“美国”。

你会得到一份文件，每条是一件商品，来自按你的搜索词和国家站查询的 ASOS 公开搜索结果。你可以比较不同品牌的时尚商品。

你可以查看商品名称、品牌和颜色，并用商品编号及颜色版本编号对应商品。价格使用所选站点的币种。降价后价格仅在 ASOS 显示降价时出现，也可能留空。图片和商品链接方便查看款式，颜色信息会说明是否提供其他版本。

覆盖 14 个国家站：英国、美国、澳大利亚、加拿大、爱尔兰、新西兰、法国、德国、意大利、西班牙、荷兰、瑞典、丹麦和中国香港。

- **商品与品牌**：你会得到商品名称和品牌，以及用于对应不同搜索中同一商品的识别编号。
- **价格与降价**：价格使用所选国家站的币种；降价后价格仅在 ASOS 显示降价时出现，可能留空。
- **颜色与图片**：你可以比较颜色和颜色版本，查看图片链接、商品链接，以及是否提供更多颜色。

**用法**

- 按价格排序，比较同一国家站内的商品。
- 按品牌筛选，比较相似商品。
- 按颜色统计商品数量，比较可选范围。

**限制**

- 每单最多可订购 7,000 条，从 14 个国家站中选择一个，默认使用“英国”。
- 表单不提供分类浏览、排序或只搜索促销商品的筛选。
- 不含预留尺码库存、尺码级商品编号、个人会员优惠券、电话和品牌邮箱，也不会代购。

## Input parameters

All 42 parameters of the Apify Actor `lentic_clockss/asos-scraper` (from its input schema).

| Parameter | Title | Type | Default / allowed | What it does |
|---|---|---|---|---|
| `mode` | Mode | string | default `"auto"`; one of `auto`, `categorySearch`, `keywordSearch`, `productDetail`, `productReviews`, `categories`, `sitemap`, `facetSitemap`, `sellingFast`, `markets` | Auto picks the mode from what you fill in: a product link or ID gives product detail, a category ID, bucket or category link gives the category listing, a search query gives keyword search. Pick a mode yourself for standalone customer reviews (productReviews), category taxonomy/navigation, sitemap inventory, products selling fast, or the list of ASOS markets. |
| `query` | Search query | string | — | Words to search for on ASOS, e.g. black dress. |
| `productUrl` | Product URL | string | — | Link to one ASOS product page (any ASOS country site), e.g. https://www.asos.com/ / /prd/123456789. |
| `productUrls` | Product URLs | array | — | ASOS product page links (/prd/ ); the first one is collected. Same rules as Product URL. The store in the link picks the market when you set none. |
| `productId` | Product ID | string | — | ASOS product number, e.g. 123456789 (the digits after /prd/ in a product link). |
| `colourWayId` | Colour way ID | string | — | Optional colour identifier for a product-detail request. Leave empty to use the product selection returned by ASOS. |
| `cid` | Category ID (cid) | string | — | ASOS category number (the cid= value in a category page link), e.g. 8799. |
| `categoryUrl` | Category or search URL | string | — | Link to an ASOS category page (…/cat/?cid=8799) or search page (…/search/?q=black+dress). The category number, query, refine, sort and price range are read from it when you do not set them. The store in the link picks the market when you set none. |
| `bucket` | Category bucket | string | one of `sale`, `new_in`, `face_body`, `clothing`, `shoes`, `accessories`, `activewear`, `brands`, `outlet`, `other` | Choose a category group, such as sale or clothing. Used for category searches and to filter the category list. |
| `categorySlug` | Category slug | string | — | Category URL slug, such as dresses. Use with a category ID; a slug alone does not select a category search. |
| `categoryPath` | Category path | string | — | Category URL path, such as women/sale. Use with a category ID or bucket; a path alone does not select a category search. |
| `gender` | Gender | string | default `"women"`; one of `women`, `men` | Choose women or men for category searches and category lists. |
| `sitemapKind` | Sitemap kind | string | default `"product"`; one of `product`, `facet` | Choose product for product links, or facet for category links with filter values. Used in sitemap mode. |
| `browseCountry` | Browse country | string | — | ASOS market code, such as GB, US, AU or DE (UK is read as GB), or ROW for rest of world. 237 markets are served. Leave empty to infer it from the store in your link, then from locale, then from an unambiguous currency, else GB. Product availability and fields vary by market. |
| `locale` | Locale | string | — | Optional language tag such as de-DE, fr-FR, en-AU. Sets the content language and, when you set no market, the market (de→DE, fr→FR, es→ES, it→IT, nl→NL, sv→SE, da→DK, pl→PL, en-US→US, en-AU→AU). |
| `currency` | Currency | string | — | Optional currency code, such as GBP or USD. Leave empty to use the selected market currency. When you set no market, an unambiguous currency (for example PLN, SEK, AUD) picks it. |
| `refine` | Refine filter | string | — | ASOS filter expression copied from a category link, such as attribute_10992:61379. Available filters depend on the category. |
| `sort` | Sort | string | one of `freshness`, `pricedasc`, `priceddesc`, `favourite`, `trending` | Choose the listing order: newest, price low to high, price high to low, most saved or trending. |
| `currentPriceRange` | Price range | string | — | Price-range value copied from the currentpricerange parameter of an ASOS listing URL. |
| `maxResults` | Max results per search, category, or product input | integer | default `70`; 1–500 | Maximum rows for the one input in this run, from 1 to 500; default 70. Extra colour rows share this limit, and the maximum run cost also applies. Free plan: up to 200 rows per run and 10 runs of this Actor. |
| `maxPages` | Maximum pages | integer | default `1`; 1–50 | Maximum listing pages or sitemap pages to read, from 1 to 50. The row limit may stop collection earlier. |
| `enrichDetails` | Add product details | boolean | default `false` | Fetch full product detail (sizes, variants, SKU/EAN, stock status, categoryIds, care/material info) for every returned listing row up to maxResults (1–500). In sitemap mode, merges live batch stockprice for collected product URLs. |
| `expandColours` | Include alternate colour rows | boolean | default `false` | On keywordSearch or categorySearch, inspect up to the first 5 returned products and emit separate rows for up to 6 alternate colourways per product (bounded by maxResults). |
| `includeRelated` | Include related products | boolean | default `false` | On productDetail (or listing rows with enrichDetails=true), resolve associated outfit looks via ASOS productlooks and attach up to 24 constituent outfit products (with product ID, title, brand, live price, image, and product URL) in the related array. |
| `includeReviews` | Include customer reviews & rating breakdown | boolean | default `false` | Fetch verified customer reviews as separate review rows (billed like any row, inside maxResults, after the product rows), plus the AI review summary, 1–5 star ratingDistribution histogram, recommendation rate, and Fit/Quality slider averages on the product row (productDetail, or listing rows when enrichDetails is enabled). Reviews and these summary fields are only fetched while maxResults has room left after the product rows; if the product rows use the whole budget, no reviews are fetched and the summary fields stay empty. Raise maxResults above the number of products to get them. |
| `maxReviews` | Max reviews per product | integer | default `5`; 1–50 | Maximum review rows per product when includeReviews is enabled (1–50, default 5; review rows share the maxResults budget; for up to 500 reviews on one product use mode=productReviews). |
| `reviewSort` | Review sort | string | — | Optional review order for productReviews or includeReviews: newest, oldest, highest, lowest, helpful, or a Bazaarvoice token such as SubmissionTime:desc or Rating:desc. |
| `reviewFilter` | Review filter | string | — | Optional review filter for productReviews or includeReviews: 5, 4, 3, 2, 1, 4plus, verified, recommended, or a Bazaarvoice expression such as Rating:eq:5. |
| `liveNavigation` | Live country navigation tree | boolean | default `false` | In categories mode, fetch the live per-country ASOS navigation tree (/fashion/navigation/v2/tree) instead of the static taxonomy. |
| `includeSaveCount` | Include save counts | boolean | default `false` | Fetch public 30-day (720-hour) product save count metrics and PDP saveCount metadata on productDetail or enrichDetails runs. |
| `includeUgc` | Include customer media gallery | boolean | default `false` | Fetch public social/customer media gallery items (ugcMedia, up to 5 items per product, deduplicated by mediaId) on productDetail, enrichDetails, or categorySearch runs. |
| `includeDelivery` | Include delivery options | boolean | default `false` | Attach the country's delivery methods (deliveryOptions) on productDetail, enrichDetails or markets runs. |
| `includeFacetSwatches` | Include colour swatches | boolean | default `false` | Attach the colour filter swatches (facetSwatches) to listing rows. |
| `strictMarket` | Strict market match | boolean | default `false` | Require an exact store/language/currency market match without falling back to ROW/GBP or COM/GBP. |
| `apiPlane` | API plane | string | default `"auto"`; one of `auto`, `web`, `app` | Select upstream API plane: auto (Web primary with App fallback on 10 supported markets), web (www.asos.com, deep pagination >1,000), or app (api.asos.com, 10 dedicated markets, 1,000-offset window). |
| `updatedSince` | Updated since (ISO date) | string | — | Optional ISO-8601 date (YYYY-MM-DD) or timestamp filter. In sitemap and facetSitemap modes, skips sitemap leaves and URLs whose XML is older than this cutoff. In keywordSearch and categorySearch, defaults sort to freshness when sort is unset. |
| `incrementalMode` | Incremental monitoring mode | string | default `"off"`; one of `off`, `emitChanged`, `newOnly` | Compare collected rows against a saved state snapshot in Apify Key-Value Store: off emits every row; emitChanged emits only new or price/stock-changed rows; newOnly emits only newly seen items. Each emitted row includes changeType and previousValue. |
| `stateKey` | Incremental state key | string | — | Optional name for the saved monitoring snapshot (e.g. uk-linen-shirts). Leave empty to derive a deterministic key from mode, market, and query/category/product target. |
| `emitUnchanged` | Also emit unchanged rows | boolean | default `false` | When incremental monitoring is active, keep unchanged rows in the dataset tagged with changeType='unchanged' instead of filtering them out. |
| `emitExpired` | Emit disappeared items as expired | boolean | default `false` | When incremental monitoring is active, emit items present in the previous snapshot that disappeared from the current run with changeType='expired' and previousValue. |
| `workerBaseUrl` | Developer testing | string | — | Leave empty. Used only by the developer for testing. |
| `cursor` | Continue from cursor | string | — | Continue a run that stopped at its time limit or was aborted gracefully: paste RUN_SUMMARY.nextCursor from that run and keep the rest of the input the same. A cursor works once and is valid for 6 hours. Usually leave empty. |

### Example input

**Example input**

```json
{
  "mode": "productReviews",
  "productId": "209342097",
  "browseCountry": "GB",
  "reviewSort": "newest",
  "maxResults": 20
}
```

**Example input**

```json
{
  "mode": "keywordSearch",
  "query": "linen shirt",
  "browseCountry": "GB",
  "enrichDetails": true,
  "incrementalMode": "emitChanged",
  "stateKey": "uk-linen-shirts",
  "maxResults": 50
}
```

## Output fields

| Field | Type | Title | Description |
|---|---|---|---|
| `id` | string \| null |  |  |
| `colourWayId` | integer \| null \| string |  |  |
| `productCode` | integer \| null \| string |  |  |
| `title` | string \| null |  |  |
| `brandName` | string \| null |  |  |
| `price` | integer \| null \| number |  |  |
| `reducedPrice` | number \| string \| null |  |  |
| `currency` | string \| null |  |  |
| `colour` | string \| null |  |  |
| `url` | string \| null |  |  |
| `image` | string \| null |  |  |
| `browseCountry` | string \| null |  |  |
| `mode` | string \| null |  |  |
| `sourceSurface` | string \| null |  |  |
| `scrapedAt` | string \| null |  |  |
| `additionalImageUrls` | array \| null |  |  |
| `advertisement` | object \| string \| boolean \| null |  | Sponsored placement metadata on search or category tiles when applicable. |
| `apiStore` | null \| string |  |  |
| `associatedGroups` | null \| object |  |  |
| `badges` | array \| null |  |  |
| `brand` | null \| object |  |  |
| `careInfo` | null \| string |  |  |
| `colourWays` | array \| null |  |  |
| `countryOfManufacture` | null \| string |  |  |
| `description` | null \| string |  |  |
| `detailsText` | null \| string |  |  |
| `earlyAccess` | object \| boolean \| string \| null |  | Early-access campaign metadata when active on the product. |
| `enginePath` | null \| string |  |  |
| `facetGroupings` | array \| null |  |  |
| `gender` | null \| string |  |  |
| `groupId` | integer \| null \| string |  |  |
| `hasMoreColours` | boolean \| null |  |  |
| `hasMultiplePrices` | boolean \| null |  |  |
| `hasVariantColours` | boolean \| null |  |  |
| `imageUrl` | null \| string |  |  |
| `info` | null \| object |  |  |
| `isDiscontinued` | boolean \| null |  |  |
| `isInStock` | boolean \| null |  |  |
| `isNew` | boolean \| null |  |  |
| `isNoSize` | boolean \| null |  |  |
| `isOneSize` | boolean \| null |  |  |
| `isPromotion` | boolean \| null |  |  |
| `isRestockingSoon` | boolean \| null |  |  |
| `isSellingFast` | boolean \| null |  |  |
| `isSponsored` | boolean \| null |  |  |
| `leafIndex` | integer \| string \| null |  | Index of the sitemap leaf the row came from. |
| `leafUrl` | string \| null |  | Sitemap leaf file the row came from. |
| `localisedData` | array \| null |  |  |
| `media` | null \| object |  |  |
| `name` | null \| string |  |  |
| `page` | integer \| null |  |  |
| `plpIds` | array \| null |  | Raw ASOS category linkage objects ({id, type} such as SEO, Brand, Range); each id maps to categorySearch cid. |
| `categoryIds` | array \| null |  | Normalized ASOS category IDs (cid integers extracted from plpIds) that can be passed directly to categorySearch cid. |
| `position` | integer \| null |  |  |
| `priceDetail` | null \| object |  |  |
| `priceText` | null \| string |  |  |
| `productId` | string \| integer \| null |  | Product identifier. |
| `productType` | null \| object \| string |  |  |
| `rating` | object \| number \| null |  | Product rating (averageOverallRating, averageOverallStarRating, totalReviewCount). |
| `ratingDistribution` | object \| array \| null |  | 1-to-5 star review count breakdown (keys '5'..'1') when includeReviews is enabled and maxResults had room left after the product rows; null otherwise. |
| `reviewsSummary` | object \| null |  | Aggregated review summary including AI summary text, percentageRecommended, totalReviewCount, and Fit/Quality slider averages; filled like ratingDistribution (includeReviews with maxResults room left after the product rows). |
| `reviews` | array \| null |  | Legacy: reviews now arrive as separate rowType review rows. |
| `reviewId` | string \| null |  | Customer review ID on rowType review rows (includeReviews). |
| `reviewText` | string \| null |  | Customer review body on rowType review rows. |
| `productTitle` | string \| null |  | Title of the reviewed product on rowType review rows. |
| `submissionTime` | string \| null |  | Review submission time on rowType review rows. |
| `isVerifiedPurchaser` | boolean \| null |  | Reviewer has a verified purchase badge (review rows). |
| `pdp` | object \| null |  | Enriched product detail sub-object attached to listing rows when enrichDetails is enabled. |
| `related` | array \| null |  | Associated Buy-the-Look outfit products resolved via ASOS productlooks when includeRelated is enabled (up to 24 items with id, title, brandName, url, image, price). |
| `sellingTags` | array \| null |  |  |
| `shippingRestriction` | object \| string \| array \| null |  | Market shipping restriction rules when restricted. |
| `showVideo` | boolean \| null |  |  |
| `sizeAndFit` | null \| string |  |  |
| `sizeGuide` | null \| string |  |  |
| `sizes` | array \| null |  |  |
| `sponsoredCampaignId` | string \| integer \| null |  | Sponsored campaign identifier when the listing tile is promoted. |
| `variants` | array \| null |  |  |
| `videoAssetId` | string \| integer \| null |  | Catwalk or product video asset identifier when available. |
| `videoUrl` | null \| string |  |  |
| `endUse` | object \| string \| null |  | Product occasion or end-use descriptor from ASOS catalogue. |
| `fitType` | object \| string \| null |  | Garment fit classification (e.g. Slim, Regular, Oversized) from ASOS catalogue. |
| `primarySupplierId` | string \| integer \| null |  | Primary supplier identifier from ASOS catalogue. |
| `priceStartDate` | string \| null |  | ISO-8601 timestamp when the current price version took effect. |
| `stockLastUpdated` | string \| null |  | Latest ISO-8601 stock update timestamp across product variants. |
| `stockLastUpdatedDate` | string \| null |  | Variant-level ISO-8601 stock update timestamp. |
| `isLowInStock` | boolean \| null |  | Whether the product or variant is flagged low in stock. |
| `restockingLeadTime` | integer \| string \| null |  | Restocking lead time in days from stockprice. |
| `lastModified` | string \| null |  | ISO-8601 timestamp from ASOS product or facet XML sitemaps. |
| `rowType` | string \| null |  | Canonical entity row type (product, review, category, sitemap, facet). |
| `entityId` | string \| null |  | Deterministic entity identifier within rowType. |
| `cid` | string \| integer \| null |  | ASOS category identifier. |
| `path` | string \| null |  | Category page path. |
| `text` | string \| null |  | Category display name. |
| `categorySlug` | string \| null |  | Category URL slug. |
| `refine` | array \| string \| null |  | ASOS filter expressions found in the link. |
| `refineParams` | array \| object \| null |  | Parsed filter names and values from a facet link. |
| `facetKeys` | array \| null |  | Filter keys found in a facet link. |
| `facetValues` | array \| null |  | Filter values found in a facet link. |
| `hasMultipleColoursInStock` | boolean \| null |  | Whether multiple colourways are currently in stock. |
| `saveCount` | object \| null |  | Public 30-day (720h) product save count metric ({value, duration, lastChanged, canShowSaveCount, store, source}). |
| `ugcMedia` | array \| null |  | Public customer/social gallery media items (up to 5 per product, deduplicated by mediaId). |
| `ugcSummary` | object \| null |  | UGC gallery metadata ({count, totalFetched, sparse, cursor, source}). |
| `sellers` | array \| null |  | Partner sellers fulfilling variants of this product ([{id, description}]). |
| `variantPriceRange` | object \| null |  | Min/max variant price summary ({min, max, currency, hasMultiplePrices}) when variants carry distinct prices. |
| `hasMultiplePricesInStock` | boolean \| null |  | Whether in-stock variants have multiple price points. |
| `pdpLayout` | string \| null |  | ASOS PDP layout template identifier. |
| `hasVariantsWithProp65Risk` | boolean \| null |  | Whether any variant carries a Proposition 65 notice. |
| `brandType` | string \| object \| null |  | Brand classification metadata. |
| `hairType` | string \| object \| null |  | Beauty hair-type attribute when applicable. |
| `skinType` | string \| object \| null |  | Beauty skin-type attribute when applicable. |
| `verifySource` | string \| object \| null |  | Source used to verify price or stock. |
| `inStockVariants` | integer \| array \| null |  | Number of in-stock variants. |
| `quality` | object \| string \| number \| null |  | Row quality or completeness indicator. |
| `leadAbsences` | array \| object \| integer \| null |  | Fields absent from the source lead record. |
| `deliveryOptions` | array \| null |  |  |
| `sellingFastExpiry` | string \| null |  |  |
| `localisedTitle` | string \| null |  |  |
| `facetSwatches` | object \| array \| null |  | Colour filter hex swatch lookup ({facetId: {facetValueId: hexColour}}) when includeFacetSwatches is enabled. |
| `changeType` | string \| null |  | Incremental diff classification ('new', 'changed', 'unchanged', or 'expired') when incrementalMode or stateKey is active. |
| `previousValue` | object \| null |  | Tracked price/stock snapshot from the prior run when changeType is 'changed' or 'expired'. |
| `userNickname` | string \| null |  | Public reviewer display nickname on rowType review rows. |
| `isRecommended` | boolean \| null |  | Whether the reviewer recommended the product. |
| `secondaryRatings` | object \| null |  | Fit, quality, and comfort sub-ratings on review rows. |
| `photos` | array \| null |  | Customer review photo objects attached to a review row. |
| `deliveryMethods` | array \| null |  | Available shipping methods per country on market rows when includeDelivery is enabled. |
| `channelExclusions` | array \| null |  | ASOS channel exclusions on liveNavigation category rows. |
| `countryCode` | string \| null |  |  |
| `storeCode` | string \| null |  |  |
| `siteUrl` | string \| null |  |  |
| `primaryLang` | string \| null |  |  |
| `languages` | array \| null |  |  |
| `currencies` | array \| null |  |  |
| `sizeSchema` | string \| null |  |  |
| `isShippingSupported` | boolean \| null |  |  |

## Sample preview

All 3 rows of the free sample, one column per line; personal contact columns removed and emails masked. [Full sample CSV](https://shop.opendata.best/samples/asos-price-list.csv)

| Column | Row 1 | Row 2 | Row 3 |
|---|---|---|---|
| `id` | 210577826 | 210577367 | 204650988 |
| `name` | ASOS DESIGN short hooded rain coat with borg liner in black | ASOS DESIGN short hooded rain coat with borg liner in neutral | Rains 12010 unisex waterproof short jacket in navy |
| `price` | 60 | 60 | 79 |
| `colour` | Black | Neutral | Navy |
| `colourWayId` | 210577832 | 210577388 | 204650989 |
| `brandName` | ASOS DESIGN | ASOS DESIGN | Rains |
| `hasVariantColours` | false | false | false |
| `hasMultiplePrices` | false | false | false |
| `groupId` |  |  |  |
| `productCode` | 156035671 | 156035430 | 128807551 |
| `productType` | Product | Product | Product |
| `url` | https://www.asos.com/asos-design/asos-design-short-hooded-rain-coat-with-borg-l… | https://www.asos.com/asos-design/asos-design-short-hooded-rain-coat-with-borg-l… | https://www.asos.com/rains/rains-12010-unisex-waterproof-short-jacket-in-navy/p… |
| `imageUrl` | https://images.asos-media.com/products/asos-design-short-hooded-rain-coat-with-… | https://images.asos-media.com/products/asos-design-short-hooded-rain-coat-with-… | https://images.asos-media.com/products/rains-12010-unisex-waterproof-short-jack… |
| `additionalImageUrls` | ["https://images.asos-media.com/products/asos-design-short-hooded-rain-coat-wit… | ["https://images.asos-media.com/products/asos-design-short-hooded-rain-coat-wit… | ["https://images.asos-media.com/products/rains-12010-unisex-waterproof-short-ja… |
| `videoUrl` | https://www.asos-video.com/video/upload/q_auto/t_legacy_product_video/210577826… | https://www.asos-video.com/video/upload/q_auto/t_legacy_product_video/210577367… |  |
| `videoAssetId` |  |  |  |
| `showVideo` | false | false | false |
| `isSellingFast` | true | true | false |
| `isRestockingSoon` | false | false | false |
| `isPromotion` | false | false | false |
| `isNew` | false | false | false |
| `sponsoredCampaignId` |  |  |  |
| `facetGroupings` | [{"products":[{"productId":210577367},{"productId":210577542},{"productId":2105… | [{"products":[{"productId":210577367},{"productId":210577542},{"productId":2105… | [{"products":[{"productId":204173129},{"productId":204650988},{"productId":2047… |
| `advertisement` |  |  |  |
| `earlyAccess` |  |  |  |
| `title` | ASOS DESIGN short hooded rain coat with borg liner in black | ASOS DESIGN short hooded rain coat with borg liner in neutral | Rains 12010 unisex waterproof short jacket in navy |
| `reducedPrice` |  |  |  |
| `priceText` | £60.00 | £60.00 | £79.00 |
| `priceDetail` | {"current":{"value":60,"text":"£60.00"},"previous":{"value":null,"text":""},"rr… | {"current":{"value":60,"text":"£60.00"},"previous":{"value":null,"text":""},"rr… | {"current":{"value":79,"text":"£79.00"},"previous":{"value":null,"text":""},"rr… |
| `image` | https://images.asos-media.com/products/asos-design-short-hooded-rain-coat-with-… | https://images.asos-media.com/products/asos-design-short-hooded-rain-coat-with-… | https://images.asos-media.com/products/rains-12010-unisex-waterproof-short-jack… |
| `currency` | GBP | GBP | GBP |
| `browseCountry` | GB | GB | GB |
| `apiStore` | COM | COM | COM |
| `sourceSurface` | search | search | search |
| `page` | 1 | 1 | 1 |
| `position` | 1 | 2 | 3 |
| `scrapedAt` | 2026-11-26T00:06:03.771747+00:00 | 2026-11-26T00:06:03.771747+00:00 | 2026-11-26T00:06:03.771747+00:00 |
| `enginePath` | direct_http | direct_http | direct_http |
| `hasMoreColours` | false | false | false |
| `isSponsored` | false | false | false |
| `rowType` | product | product | product |
| `entityId` | c4ade0f8da1bdbedd2b19bb482cf2afd34c1879025a00f546760adae0dcd2f7e | a23cdfdfc29495f1677b63a14bb9b91f980f51f0272462a1c00bd0e216a4ed3f | ec563d4f0c6cc6a5127029ad400d221674f4b919e62d6570515559214bdab231 |
| `quality` | {"missingFields":{"advertisement":"not_present","associatedGroups":"not_present… | {"missingFields":{"advertisement":"not_present","associatedGroups":"not_present… | {"missingFields":{"advertisement":"not_present","associatedGroups":"not_present… |
| `mode` | keywordSearch | keywordSearch | keywordSearch |
| `leadAbsences` | {"advertisement":"本站无：'advertisement' absent/empty on search row keys (42): add… | {"advertisement":"本站无：'advertisement' absent/empty on search row keys (42): add… | {"advertisement":"本站无：'advertisement' absent/empty on search row keys (42): add… |

Reduced prices can be empty when ASOS shows no markdown; reserved size stock and personal member vouchers are excluded.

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
Use the OpenData MCP server to collect ASOS Fashion Products data. Request: Search words: rain jacket; ASOS country site: United Kingdom. Return up to 20 rows (one row per entity) as a table with these columns: id, name, price, colour, colourWayId, brandName, hasVariantColours, hasMultiplePrices, groupId, productCode. Tell me how many rows were delivered and what they cost before showing them.
```

**Prompt to analyse the CSV**

```text
I attached a CSV export of ASOS Fashion Products (45 columns, one row per entity). Sort by price to compare products within the same country site. Filter by brand to compare similar products. Count products by color to compare the range offered. Use only the values in the file and point out empty columns instead of guessing. Note: Reduced prices can be empty when ASOS shows no markdown; reserved size stock and personal member vouchers are excluded.
```

## n8n, Clay and Make

All three run `lentic_clockss/asos-scraper` with your Apify token; cap spending with `maxTotalChargeUsd`.

**Apify API**

```bash
curl -X POST "https://api.apify.com/v2/acts/lentic_clockss~asos-scraper/run-sync-get-dataset-items?maxTotalChargeUsd=1" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"mode": "productReviews", "productId": "209342097", "browseCountry": "GB", "reviewSort": "newest", "maxResults": 20}'
```

**n8n**: Apify node ([integration docs](https://docs.apify.com/platform/integrations/n8n)) → *Run an Actor and get dataset* → Actor `lentic_clockss/asos-scraper` → paste the example input. Or the [n8n-nodes-opendata-actors](https://github.com/kaneliu120/n8n-nodes-opendata-actors) community node with *Max Total Charge (USD)* (`maxTotalChargeUsd`, default $1).

**Clay**: *Run Apify Actor* ([Clay × Apify](https://www.clay.com/integrations/data-provider/apify)); replace the `{{…}}` placeholder with a column reference.

```json
{
  "actorId": "lentic_clockss/asos-scraper",
  "input": {
    "mode": "productReviews",
    "productId": "209342097",
    "browseCountry": "GB",
    "reviewSort": "newest",
    "maxResults": 20,
    "query": "{{Search query}}"
  }
}
```

**Make**: Apify *Run an Actor* ([integration docs](https://docs.apify.com/platform/integrations/make)) with *Run synchronously* → *Get Dataset Items* (`defaultDatasetId`) → Google Sheets / CRM.

## Pricing, billing and limits

- One delivered row = one billable unit on every channel. A confirmed empty result, an input error, a source failure or a timeout creates no billable rows.
- OpenData Shop: first 1,000 rows $5.00 per 1,000, additional rows $3.00 per 1,000, $1.00 minimum. Missing rows are credited to your account balance automatically ([refund policy](https://shop.opendata.best/pages/refund)).
- MCP gateway: $0.005 per delivered row (prepaid OpenData balance).
- x402: $0.003 per delivered row in USDC on Base.

### How much does it cost to scrape ASOS?

ASOS Scraper uses differentiated pay-per-event (PPE) pricing where **1 delivered dataset row = 1 row event** (platform compute and storage are included). At the default memory configuration, `apify-actor-start` is **$0.005** once per run:

| Apify plan | Start | Base row (`result`) | Detail row (`product-detail`) | Review row (`review`) |
| --- | --- | --- | --- | --- |
| Free | $0.005 | $0.002 ($2.00/1k) | $0.0035 ($3.50/1k) | $0.001 ($1.00/1k) |
| Starter | $0.005 | $0.002 ($2.00/1k) | $0.0035 ($3.50/1k) | $0.001 ($1.00/1k) |
| Scale | $0.005 | $0.0017 ($1.70/1k) | $0.0030 ($3.00/1k) | $0.0009 ($0.90/1k) |
| Business | $0.005 | $0.0015 ($1.50/1k) | $0.0026 ($2.60/1k) | $0.0008 ($0.80/1k) |
| Platinum | $0.005 | $0.0013 ($1.30/1k) | $0.0023 ($2.30/1k) | $0.0007 ($0.70/1k) |
| Diamond | $0.005 | $0.0011 ($1.10/1k) | $0.0020 ($2.00/1k) | $0.0006 ($0.60/1k) |

- **Base row (`result`):** standard `keywordSearch` and `categorySearch` listing rows, `categories`, `sitemap`, `facetSitemap` and `markets`.
- **Detail row (`product-detail`):** `productDetail`, `sellingFast`, `expandColours` alternate-colourway rows and listing rows enriched via `enrichDetails: true`.
- **Review row (`review`):** customer review rows from `productReviews` or `includeReviews: true`.
- Set **Maximum cost per run** (`maxTotalChargeUsd`) in Apify Console or API calls to enforce a strict spending ceiling; the Actor automatically caps `maxResults` to stay within your budget. Unchanged rows filtered by `incrementalMode: "emitChanged"` are neither emitted nor charged. Free-plan accounts can collect up to **200 rows** per run across **10 runs**.

### Limitations

- One order can request up to 7,000 rows from the country site you choose among 14 options, with United Kingdom used by default.
- Category browsing, sorting and sale-only search filters are not offered in the form.
- Reserved size stock, size-level product codes, personal member vouchers, phones, brand emails and purchases on your behalf are excluded.

- **Public catalog scope only:** shopping bag actions, account login, private wishlists and checkout endpoints are not supported.
- **Explicit per-run bounds:** `maxResults` is `1–500` per input (`200` on the Free plan); `enrichDetails` enriches all returned listing rows up to `maxResults` (`stockprice` batches of `100`); `expandColours` inspects the first `5` listing products × up to `6` extra colourways; `includeRelated` resolves up to `10` look groups / `24` unique outfit items (`16` fallback refs); `maxReviews` is `1–50` per product (or `500` in `productReviews`).
- **Upstream pagination windows:** Web listings paginate up to `5,000` items (`RUN_SUMMARY.nonExhaustive: true` and `fissionHints` when truncated early), while `apiPlane: "app"` caps at `offset + limit <= 1,000`.
- **Unserved territories:** 13 ISO territories without an ASOS storefront (`storeCode: null`, such as `CU`, `KP`, `RU`) fall back to `ROW` unless `strictMarket: true` is enabled.

## FAQ

**What information is in the ASOS price list?**

Each row describes an ASOS product, with its name, brand and color. Product and color-version numbers help you match items. You get prices in the chosen site's currency. Reduced prices appear only when ASOS shows a markdown and can be empty. Photos, product links and details about other colors help you compare styles. The sample on this page shows the exact column names.

**How do I order ASOS products for one keyword and country site?**

Enter the search words, for example linen shirt or sneakers, and pick the ASOS country site, such as United Kingdom or United States; left empty, the United Kingdom site is used, and prices come in that site's currency. To see markdowns only, keep rows with a reduced price.

**Does the ASOS file show sizes in stock or member discount codes?**

No. Reserved size stock and personal member voucher codes are not included; size stock moves fast and rows hold the catalog listing data. Coverage is the public product listings of the ASOS country sites listed in the form. Phone numbers and brand emails are not collected. An order can ask for up to 7,000 rows.

**How can I track ASOS sale markdowns for a category?**

Order a keyword, for example sneakers on the United States site. Reduced prices appear only when ASOS shows a markdown and can be empty. For rows with a reduced price, compare it with the regular price to work out the markdown and compare brands. Repeat the order later to see how reductions change.

**How long does an ASOS price list take to arrive?**

The product listings are collected after you order, so prices and markdowns are as ASOS shows them at that time. Most orders arrive within 24–48 hours of payment, and delivery happens within 72 hours at the latest; you download the CSV from your order page. If the search has fewer products than the rows you paid for, the missing rows are credited to your account balance automatically.

**Is it legal to scrape ASOS product data?**

ASOS Scraper extracts only publicly accessible catalog, pricing, category and review information that ASOS publishes on public web pages without logging into an account. It does not collect private customer profiles or checkout data. Always review applicable laws (such as GDPR when handling public review nicknames) and the website's terms for your jurisdiction and use case.

**Why did my run finish with ABORTED or fewer rows than maxResults?**

A hard Abort stops the container immediately and marks the run ABORTED . Using Abort gracefully or hitting a short run timeout delivers all rows collected up to that point, marks the run SUCCEEDED , and saves RUN_SUMMARY.nextCursor so you can resume. Fewer rows can also occur when the search query has fewer matching products, when maxTotalChargeUsd caps the run budget, or when incrementalMode: "emitChanged" filters out unchanged items.

**How do I get full size stock and EAN barcodes for search results?**

Enable enrichDetails: true on keywordSearch or categorySearch to attach full pdp variant sizes, SKUs, EANs and stock status to every returned listing row up to maxResults ( 1–500 ), or run mode: "productDetail" for specific product URLs or IDs.

**What is the difference between productReviews mode and includeReviews?**

mode: "productReviews" dedicates the entire maxResults budget ( 1–500 ) to paginating customer reviews for a single productId or productUrl ( 100 per batch) with reviewSort and reviewFilter . Setting includeReviews: true on productDetail or listing searches emits the product row first and then up to maxReviews ( 1–50 ) review rows inside the remaining maxResults .

**How does incrementalMode track price and stock changes?**

When incrementalMode is set to "emitChanged" or "newOnly" , the Actor stores a compact fingerprint snapshot in your Apify Key-Value Store ( STATE_ ). Subsequent runs emit only new or price/stock-changed rows with changeType and previousValue ; if zero items changed, the run finishes SUCCEEDED with zero row charges.

**How do I scrape a specific ASOS country store and currency?**

Pass an ISO-2 country code in browseCountry (such as GB , US , DE , FR , AU , PL , SE or JP ) and optionally currency or locale . You can also paste a regional URL like https://www.asos.com/de/... and leave browseCountry blank for automatic detection, or run mode: "markets" to list all 237 supported countries.

**How can I collect more than 5,000 products from a large category?**

Narrow large categories into smaller slices using refine (for example colour, brand or size facets), currentPriceRange or sort: "freshness" with updatedSince , or enumerate pre-filtered URLs via mode: "facetSitemap" .

## Related e-commerce sources

- [1688 Global Wholesale Products | Sellers, Prices & Sales](alibaba-1688-com.md)
- [Allegro Listings | Offers, Prices & Sellers](allegro-pl.md)
- [Amazon Search Results | ASIN, Price & Rank](amazon-com.md)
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
