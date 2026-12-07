# Coupang Products | South Korea Rocket Prices & Badges

**Coupang 商品表｜韩国 Rocket 标价与配送标识**

E-commerce / 电商 · Source: coupang.com · Full web page: [https://kaneliu120.github.io/datasets/coupang-com/](https://kaneliu120.github.io/datasets/coupang-com/)

This page offers a CSV of Coupang South Korea search results: each product with its won price, ratings, delivery promise and Rocket badges, for the Korean or English search you enter.

| | |
|---|---|
| Coverage | Coupang Korea product offers, KRW prices, ratings, delivery badges, seller profiles and reviews, one row per entity. |
| Collection modes | Auto (use the target field) (`auto`), Keyword search (`keywordSearch`), Category browse (`categoryBrowse`), Product detail (`productDetail`), Brand shop (`brandShop`), Rocket or WOW campaign (`campaignBrowse`), Coupang Global / Rocket Overseas imports (`coupangGlobal`), Seller deals (`sellerDeal`), Bestsellers (`best100`), New arrivals (`todayopen`), Goldbox offers (`goldbox`), Catalog offers (`catalogBrowse`), Seller information (`sellerInfo`), Seller reviews (`sellerReviews`), Product reviews (`productReviews`), Seller directory (`sellerDirectory`), Store buy-together offers (`storeBtc`), Category taxonomy tree (`categoryTree`) |
| Row contract | 1 row = 1 entity. Each row is one product shown in public Coupang South Korea search results, with prices and delivery details to compare. |
| Output fields | 126 documented; free sample has 10 columns |
| Order size | 1–100,000 rows per shop order (default 200) |

## Where to get it

| Channel | Link |
|---|---|
| OpenData Shop | [Order as CSV or Excel (English product page)](https://shop.opendata.best/products/coupang-price-list) |
| OpenData Shop | [中文商品页](https://shop.opendata.best/products/coupang-price-list?lang=zh) |
| Free sample | [Online sample preview](https://shop.opendata.best/samples/coupang-price-list) |
| Free sample | [Download the sample CSV (no login)](https://shop.opendata.best/samples/coupang-price-list.csv) |
| Claude | [Connect Claude to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-claude) |
| Gemini | [Connect Gemini CLI to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-gemini) |
| MCP gateway | [OpenAPI description of this source's MCP tool](https://ai.opendata.best/s/coupang-com/openapi.json) |
| Apify Store | [Apify Actor coupang-scraper](https://apify.com/lentic_clockss/coupang-scraper) |
| x402 (USDC on Base) | [OpenAPI description, pay per row without an account](https://x402.opendata.best/s/coupang-com/openapi.json) |
| RapidAPI | [RapidAPI listing (OpenData Best-Default team)](https://rapidapi.com/opendata-best-opendata-best-default/api/coupang-korea-products-and-sellers) |
| API.market | [API.market listing](https://api.market/store/opendata-best/coupang-korea) |
| APIHub.io gateway | [OpenAPI 3.0 description of the APIHub.io gateway](https://ah-coupang-com.opendata.best/s/coupang-com/openapi.json) |
| n8n | [n8n-nodes-opendata-actors (OpenData Catalog node, source coupang-com)](https://www.npmjs.com/package/n8n-nodes-opendata-actors) |
| Wiki | [Encyclopedia article for this Actor / Worker](https://kaneliu120.github.io/wiki/actors/coupang-com/) |
| Wiki | [Directory of all public Apify Actors and Workers](https://kaneliu120.github.io/wiki/apify-actors/) |
| Hugging Face | [Sample CSV on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/samples/coupang-price-list.csv) |
| Hugging Face | [Product documentation on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/products/coupang-com.md) |
| Web page | [https://kaneliu120.github.io/datasets/coupang-com/](https://kaneliu120.github.io/datasets/coupang-com/) |

MCP endpoint for this source: `https://ai.opendata.best/s/coupang-com/mcp` · all sources: `https://ai.opendata.best/mcp` (MCP clients only).

API.market native MCP endpoint: `https://api.market/api/mcp/opendata-best/coupang-korea` (API.market key required).

x402 pay-per-call endpoint: `https://x402.opendata.best/s/coupang-com/v1/search` (402 quote, USDC on Base).

## Overview

You get a file with one row per product, read from public Coupang search results in South Korea. You can compare the products returned for your Korean or English search words.

You can see product names and prices in South Korean won, with ratings and review counts for customer feedback. Delivery wording keeps the promise shown by Coupang, alongside Rocket badges. Advertised placements are marked so you can separate them from other results. Product photos and links let you review each item.

The file covers the South Korea country site, coupang.com.

### What the file contains

- **Products and pictures.** You get product names, identifying numbers, photo links and product links to review items in the search results.
- **Prices and customer ratings.** You can compare prices in KRW, customer ratings and review counts for the products returned by your search.
- **Delivery and advertisements.** You get delivery promises and Rocket badges as shown, with advertised placements marked for filtering.

### What does Coupang Scraper do?

Coupang Scraper collects publicly available shopping data from `coupang.com` (South Korea, `KRW`) and `tw.coupang.com` (Taiwan, `TWD`). Set `browseCountry` to `KR` or `TW`, or paste a `tw.coupang.com` link to select Taiwan automatically.

- **Product modes:** search by `keyword`, browse a category, campaign or shop, or collect a specific product offer (even from a bare `productId`).
- **Current lists:** select `best100`, `todayopen`, `goldbox`, `catalogBrowse`, `coupangGlobal` (including Taiwan Rocket Overseas / 火箭跨境) or `sellerDeal`.
- **Category taxonomy:** choose `categoryTree` (optionally scoped to `categoryId`) to collect category hierarchy nodes (`categoryId`, `parentCategoryId`, `depth`, `title`).
- **Seller modes:** choose `sellerInfo`, `sellerReviews`, `storeBtc` or `sellerDirectory` for separate seller, review or storefront rows. `mode` and `rowType` identify the row kind.
- **Product reviews:** choose `productReviews` with a `productUrl` or `productId` to collect public reviews of that product, one review per row.
- **Optional detail fields:** `enrichDetails` is off by default. It adds available product-detail fields to existing product rows, not extra review rows.
- **Option rows:** `includeVariants` (off by default) delivers each product option as its own row in `productDetail`, up to `maxResults`.
- **Incremental monitoring:** set `incrementalMode` (`emitChanged` or `newOnly`) to compare against a saved key-value store snapshot and emit only new or changed rows (`changeType`, `previousValue`).

### What data can you extract from Coupang?

Examples below illustrate the format, not current offers.

#### Product rows

| Field | Description | Example |
| --- | --- | --- |
| `productId` | Product identifier | `7006899364` |
| `itemId` | Item identifier | `22849384759` |
| `vendorItemId` | Specific seller offer identifier | `89884063702` |
| `title` | Product name and selected options | `Shampoo, 1.8 L, 3 bottles` |
| `url` | Product link retaining offer identifiers | `https://www.coupang.com/vp/products/7006899364` |
| `price` | Price shown for the offer | `49150` |
| `listPrice` | Original struck-through price when shown; empty when none | `59000` |
| `discountPercentage` | Source-displayed discount when an original price exists | `17` |
| `currency` | Price currency | `KRW` |
| `salePrice` | Sale price when available | `49150` |
| `finalPrice` | Final price shown in product details | `48150` |
| `couponPrice` | Coupon price when provided | `47150` |
| `rating` | Star rating; 0.5 steps on listings, exact average on product pages | `4.5` |
| `reviewCount` | Number of product reviews | `51892` |
| `badges` | Delivery or service labels | `["ROCKET", "TOMORROW"]` |
| `isRocket` | Rocket-delivery badge shown (Rocket, Rocket Fresh, Rocket Global or Jikgu, or the merchant variant) | `true` |
| `rocketMerchant` | Merchant-fulfilled rocket variant (판매자로켓) | `false` |
| `isTomorrow` | Next-day delivery badge shown | `true` |
| `isGlobal` | Coupang Global import flag | `false` |
| `deliveryPromise` | The offer's own arrival text, not a guarantee | `내일(토) 도착 보장` |
| `brand` | Brand name when provided | `Example brand` |
| `variants` | Available product options | `[]` |
| `unitPrice` | Unit-price information, not the offer price | `null` |
| `cashback` | Advertised maximum reward, not a discount | `null` |
| `rank` | The row's displayed position in the delivered list | `1` |
| `sourceRank` | Source's own rank tag carried on the product link | `2` |
| `isAd` | Whether the source marks an advertisement | `false` |

Fields stay empty rather than estimated: where Coupang writes `0` for a missing original price or discount, `listPrice` and `discountPercentage` stay empty. `deliveryPromise` reports only the offer's arrival block, not navigation badges.

#### Seller profile rows (`sellerInfo`)

| Field | Description | Example |
| --- | --- | --- |
| `sellerId` | Seller identifier | `12345` |
| `sellerName` | Published business name | `Example Store` |
| `businessNumber` | Published business registration number | `null` |
| `repEmail` | Published business contact email | `name@example.com` |

#### Seller review rows (`sellerReviews`)

| Field | Description | Example |
| --- | --- | --- |
| `sellerReviewId` | Review identifier | `12345` |
| `productName` | Product named in that review | `Example product` |
| `content` | Review text when visible | `As described.` |
| `sellerReviewAt` | Review date as provided | `2026-01-15` |

#### Product review rows (`productReviews`)

| Field | Description | Example |
| --- | --- | --- |
| `reviewId` | Product-review identifier | `1234567890` |
| `rating` | Star rating given by the reviewer | `5` |
| `content` | Review text when visible | `Fast delivery, works well.` |
| `reviewAt` | Publication time of the review | `2026-01-15T09:30:00Z` |
| `itemName` | Purchased option named in the review | `1.8 L, 3 bottles` |
| `isVine` | Whether the source marks it as a Vine experience review | `false` |

#### Seller directory rows (`sellerDirectory`)

| Field | Description | Example |
| --- | --- | --- |
| `storeKey` | Store identifier used in shop links | `example-store` |
| `url` | Storefront link | `https://shop.coupang.com/example-store` |

#### Category taxonomy rows (`categoryTree`)

| Field | Description | Example |
| --- | --- | --- |
| `categoryId` | Category identifier | `393760` |
| `parentCategoryId` | Parent category identifier (`null` at root) | `null` |
| `depth` | Hierarchy depth starting at `0` | `0` |
| `title` | Localized category name | `Beauty` |
| `url` | Category browse link | `https://www.coupang.com/np/categories/393760` |

### How to scrape Coupang

1. Open Coupang Scraper in Apify Console. A free account is enough to try it; event charges still apply.
2. Fill one target field, such as `keyword`.
3. Set `maxResults` to `5` for your first run.
4. Click **Start** and wait for completion.
5. Download the dataset or read it through the API.

An empty input reads the Bestsellers board for sample category `393760` (at most 3 rows, normal pricing). With `mode: "auto"`, the filled target selects the mode; product links win over other links, then IDs, then keywords.

#### Keyword search

Fill `keyword` or `query` (`query` wins if both are set).

#### Category browse

Fill `categoryUrl` or `categoryId`.

#### Product detail

Fill `productUrl` or `productId` (with optional `itemId` and `vendorItemId`). Travel links are not supported. Enable `includeVariants` to emit each option as a separate row up to `maxResults`.

#### Product reviews

Choose `productReviews` with `productUrl` or `productId`. Use `page` to start from a later review page.

#### Brand shop

Fill `brandShopUrl`, or `brandSlug` (with `brandId` on Korean shops when needed).

#### Campaign browse

Choose `campaignBrowse` with `campaignUrl`, `campaignId` or `campaignPreset` (`rocket` default, or `wow`).

#### Coupang Global

Choose `coupangGlobal` for imported cross-border offers (`KR` Jikgu or `TW` Rocket Overseas).

#### Seller deals

Choose `sellerDeal` for active promotional deal feeds.

#### Bestsellers, New arrivals and Goldbox

Choose `best100` (optional numeric `categoryId`), `todayopen` or `goldbox` for fixed promotional lists in source order.

#### Catalog browse

Choose `catalogBrowse` to page through public catalog offers.

#### Seller information, Seller reviews, Seller directory and Store buy-together

Choose `sellerInfo`, `sellerReviews` or `storeBtc` with `brandShopUrl` or `brandSlug`, or `sellerDirectory` to list storefronts.

#### Category taxonomy tree

Choose `categoryTree` (optionally with `categoryId`) to collect category nodes in `KR` or `TW`.

### What you can do with it

- Sort by the number of reviews to compare widely reviewed products.
- Filter out advertised placements to compare the other results.
- Compare prices and delivery promises for similar products.

### Why use this Coupang scraper?

- **Pay per row.** Row charges apply to delivered products, sellers or reviews, not pages attempted.
- **Keep delivered data.** A run that reaches its timeout delivers the rows collected so far and gives you a cursor to continue.
- **Inspect errors.** `RUN_SUMMARY` records the outcome; `ERROR_SUMMARY` explains a failed run.
- **Track exact offers.** Preserve product, item and seller-offer IDs instead of comparing titles alone.
- **No proxy setup.** You do not need to set up proxies.

## 中文说明

每条是 Coupang 韩国站公开搜索结果中的一件商品，提供价格和配送信息，方便比较。填写韩文或英文“搜索词”，还可选填“排序方式”和“配送筛选”。

你会得到一份文件，每条是一件商品，来自 Coupang 韩国站的公开搜索结果。你可以比较用韩文或英文搜索词找到的商品。

你可以查看商品名称和韩元价格，通过评分和评论数了解顾客反馈。配送说明保留 Coupang 显示的承诺，并附有 Rocket 标识。广告位会加上标记，便于你将广告与其他结果分开。商品照片和链接方便你逐件查看商品。

文件覆盖韩国国家站 coupang.com。

- **商品与图片**：你会得到商品名称、编号、照片链接和商品链接，方便查看搜索结果中的商品。
- **价格与顾客评分**：你可以比较搜索返回商品的 KRW 价格、顾客评分和评论数。
- **配送与广告**：你会得到页面显示的配送承诺和 Rocket 标识，广告位会加上标记以便筛选。

**用法**

- 按评论数排序，比较获得较多评论的商品。
- 去掉广告位，比较其余搜索结果。
- 比较相似商品的价格和配送承诺。

**限制**

- 每个订单读取韩国站 coupang.com 的第一页搜索结果；不覆盖 Coupang 台湾站。
- 表单没有最低评论数筛选，请在 Excel 中按评论数筛选。
- 不包含 Coupang WING 卖家信息、WOW 会员账户和卖家私人联系方式，也不代为购买商品。

## Input parameters

All 38 parameters of the Apify Actor `lentic_clockss/coupang-scraper` (from its input schema).

| Parameter | Title | Type | Default / allowed | What it does |
|---|---|---|---|---|
| `mode` | Mode | string | default `"auto"`; one of `auto`, `keywordSearch`, `categoryBrowse`, `productDetail`, `brandShop`, `campaignBrowse`, `coupangGlobal`, `sellerDeal`, `best100`, `todayopen`, `goldbox`, `catalogBrowse`, `sellerInfo`, `sellerReviews`, `productReviews`, `sellerDirectory`, `storeBtc`, `categoryTree` | Leave on Auto to select a mode from the target you fill. Choose an explicit mode for current lists, category taxonomy, seller information, seller reviews, product reviews or buy-together offers. |
| `keyword` | Keyword | string | — | One search phrase in Korean or English, passed without translation. With Auto selected, filling this field chooses keyword search. |
| `productUrl` | Product URL | string | — | Coupang product link containing /products/{id} or a productId parameter, used by productDetail and productReviews. Keep itemId and vendorItemId to select an exact offer; travel links are not supported. |
| `categoryUrl` | Category URL | string | — | Coupang category link, such as https://www.coupang.com/np/categories/393760. Links on other Coupang subdomains must contain the category ID. |
| `brandShopUrl` | Brand shop URL | string | — | Shop link such as https://shop.coupang.com/{slug}/{id}. Also selects the seller for sellerInfo, sellerReviews and storeBtc. |
| `campaignUrl` | Campaign URL | string | — | Campaign link such as https://www.coupang.com/np/campaigns/82. With Auto selected, filling this field chooses campaign browse. |
| `maxResults` | Maximum rows per input | integer | default `70`; 1–500 | Maximum rows for the selected input, from 1 to 500; default 70, with larger requests collected in parts of up to 70 where available. All row kinds count toward the limit; the run also respects your maximum charge and the Free plan limit of 200 rows per run and 10 runs. |
| `productId` | Product ID | string | — | Product ID for productDetail or productReviews; add itemId and vendorItemId for an exact offer. Optional request context for sellerReviews. |
| `itemId` | Item ID | string | — | Optional item identifier for a product-detail request. Copy it from the product link to retain the selected item. |
| `vendorItemId` | Vendor item ID | string | — | Optional seller-offer identifier for productDetail (enables direct offer lookup when provided) or optional context for sellerReviews. |
| `categoryId` | Category ID | string | — | Numeric category ID for categoryBrowse or the optional category in best100. Ignored by todayopen and goldbox. |
| `brandSlug` | Brand slug | string | — | Shop slug, used with brandId for brandShop. A slug alone also identifies the seller for sellerInfo, sellerReviews and storeBtc. |
| `brandId` | Brand ID | string | — | Shop ID used together with brandSlug in brandShop. You can supply brandShopUrl instead. |
| `campaignId` | Campaign ID | string | — | Numeric campaign ID. Use 82 for Rocket delivery or 83 for WOW member discounts shown publicly. |
| `campaignPreset` | Campaign preset | string | one of `rocket`, `wow` | Choose rocket or wow when no campaign link or ID is supplied. Campaign browse uses rocket if this is empty. |
| `query` | Query (alias) | string | — | Alternative to keyword for one search phrase. If both are filled, query takes priority. |
| `browseCountry` | Browse country | string | default `"KR"`; one of `KR`, `TW` | Select KR for South Korea (coupang.com, KRW) or TW for Taiwan (tw.coupang.com, TWD). Auto-inferred from tw.coupang.com links when omitted. |
| `currency` | Currency | string | default `"KRW"` | KRW for South Korea or TWD for Taiwan. Defaults to the selected market currency without exchange-rate conversion. |
| `page` | Start page | integer | default `1`; 1–50 | Starting page for sellerReviews or productReviews, from 1 to 50. Ordinary product listings ignore it; best100, todayopen and goldbox always use page 1, while catalog and supported shop listings continue automatically. |
| `maxPages` | Max pages | integer | default `1`; 1–20 | Compatibility setting; increasing it does not request extra pages. Use maxResults to limit delivered rows; supported sources continue automatically. |
| `enrichDetails` | Add product details | boolean | default `false` | Add available product-detail fields to existing listing rows. Off by default and ignored by best100, todayopen and goldbox; seller profiles, reviews and directory rows are not enriched. |
| `enrichLimit` | Rows to enrich | integer | default `3`; 1–20 | Maximum product rows to enrich when enrichDetails is enabled, from 1 to 20. Default 3; enrichment may be incomplete when details are unavailable. |
| `includeVariants` | Include option rows | boolean | default `false` | In productDetail mode, emit available product options as separate variant rows up to maxResults. Off by default; each delivered option row counts toward maxResults and run charges. |
| `sort` | Sort | string | default `"scoreDesc"`; one of `scoreDesc`, `salePriceAsc`, `salePriceDesc`, `saleCountDesc`, `latestAsc` | Listing order for search and browse modes. best100, todayopen and goldbox ignore this setting and keep source order. |
| `serviceKeys` | Service filters | array | default `[]` | Optional listing filters: rocket for Rocket delivery, coupang_global for imported products, and rocket_luxury for luxury offers. Unsupported values are ignored. |
| `minPrice` | Min price (KRW) | number | — | Minimum listing price in KRW for supported search and browse modes. |
| `maxPrice` | Max price (KRW) | number | — | Maximum listing price in KRW for supported search and browse modes. |
| `rating` | Min rating | number | 0–5 | Minimum average product rating, greater than 0 and up to 5. A value of 0 leaves this filter unused. |
| `brand` | Brand filter | string | — | Brand filter for supported search, category and campaign listings. Use the value recognized by Coupang. |
| `offerCondition` | Offer condition | string | — | Condition filter for supported listings, for example NEW. Availability depends on the selected source. |
| `filterType` | Filter type | string | — | Optional listing filter type recognized by Coupang. Leave empty unless you know the source value. |
| `filters` | Filters object | object | — | Advanced listing filters as an object, such as brand, offerCondition or filterType. Values here take priority over the matching individual filter fields. |
| `fields` | Output fields | array | default `[]` | Optional list of output field names to project onto delivered rows (core identity fields id, rowType, mode, url, title, country, source, scrapedAt are always retained). |
| `incrementalMode` | Incremental mode | string | default `"off"`; one of `off`, `emitChanged`, `newOnly` | Compare collected rows against a saved key-value store snapshot to emit only new or price/stock-changed offers across scheduled runs. |
| `stateKey` | Incremental state key | string | — | Optional snapshot identifier in the incremental-state key-value store. Leave empty to derive one automatically from the mode and target. |
| `emitUnchanged` | Emit unchanged rows | boolean | default `false` | When incremental tracking is active, include unchanged rows stamped with changeType='unchanged' instead of filtering them out. |
| `emitExpired` | Emit expired rows | boolean | default `false` | When incremental tracking is active, emit synthetic changeType='expired' marker rows for previously tracked items missing from the current run. |
| `cursor` | Continue from cursor | string | — | Continue a run that stopped at its time limit or was aborted gracefully: paste RUN_SUMMARY.nextCursor from that run and keep the rest of the input the same. A cursor works once and is valid for 6 hours. Usually leave empty. |

### Example input

**Example input**

```json
{
  "keyword": "샴푸",
  "maxResults": 5
}
```

**Example input**

```json
{
  "categoryId": "393760",
  "maxResults": 5
}
```

**Example input**

```json
{
  "productId": "7006899364",
  "itemId": "22849384759",
  "vendorItemId": "89884063702",
  "maxResults": 1
}
```

## Output fields

| Field | Type | Title | Description |
|---|---|---|---|
| `id` | string \| null |  | Stable row identifier: an offer identity for products, or a seller, directory or review identity for other modes. |
| `rowType` | string \| null |  | Entity kind of this row: product, variant, seller, seller_review, product_review, seller_candidate or category. |
| `productId` | string \| null |  | Coupang product identifier. |
| `itemId` | string \| null |  | Option or item identifier within the product. |
| `vendorItemId` | string \| null |  | Seller-offer identifier used to address an exact offer. |
| `title` | string \| null |  | Product or option title shown on Coupang; empty on seller, directory and review rows. |
| `url` | string \| null |  | Product or storefront link for the row. Product links retain available offer identifiers. |
| `price` | number \| string \| null |  | Offer price shown by the source, when available. Missing prices remain empty. |
| `listPrice` | number \| string \| null |  | Original struck-through price when the source supplies one; empty when Coupang shows no original price (the source's 0 placeholder never becomes a 0 price). |
| `salePrice` | number \| string \| null |  | Sale price provided by product details or optional detail enrichment. |
| `finalPrice` | number \| string \| null |  | Final price provided by product details or optional detail enrichment. |
| `couponPrice` | number \| string \| null |  | Coupon price provided by product details or optional detail enrichment; eligibility may vary. |
| `discountPercentage` | integer \| number \| null |  | Source-displayed discount percentage; empty when the offer has no original price to discount from. |
| `currency` | string \| null |  | Currency reported by the source (KRW for South Korea, TWD for Taiwan). |
| `rating` | number \| string \| null |  | Star rating as the source channel gives it: listing and product-API rows carry Coupang's 0.5-step value, product-page and embedded structured-data rows carry the exact average (for example 4.8). No extra request is made to refine it. |
| `reviewCount` | integer \| number \| null |  | Number of product reviews shown by the source. |
| `brand` | string \| null |  | Brand name when available. |
| `brandId` | string \| null |  | Brand identifier when available from the selected source. |
| `imageUrl` | string \| null |  | Primary product thumbnail URL when available. |
| `images` | array \| null |  | Product image URLs supplied by product details. |
| `detailImageUrls` | array \| null |  | Additional detail-image URLs when available. |
| `attributes` | array \| null |  | Product attributes provided by the selected source. |
| `variants` | array \| null |  | Up to five inline product options from details or enrichment; enable includeVariants for separate option rows. |
| `variantCount` | integer \| null |  | Total product options discovered on the product page before inline truncation. |
| `variantsTruncated` | boolean \| null |  | Whether the inline variants list was capped at five entries. |
| `sourceUrl` | string \| null |  | Source page for a bestseller, new-arrival or promotion row. |
| `cashback` | number \| null |  | Advertised maximum reward amount in KRW when shown; not a price discount. |
| `cashbackText` | string \| null |  | Reward badge text shown on the offer when available. |
| `unitPrice` | object \| number \| string \| null |  | Unit-price information as provided by the source; this is not the offer price and its structure can vary. |
| `rank` | integer \| null |  | The row's displayed position in the delivered listing or bestseller list; a bestArea.sequence from the source takes precedence where present. |
| `sourceRank` | integer \| string \| null |  | The source's own rank value carried on the product link (the rank= parameter); kept separately from the delivered position in rank. |
| `sponsored` | boolean \| null |  | Whether the source identifies the offer as sponsored, when provided. |
| `isFarfetch` | boolean \| null |  | Whether the offer is marked as a Farfetch luxury listing. |
| `isRlux` | boolean \| null |  | Whether the offer belongs to the R.LUX luxury section. |
| `showQuickView` | boolean \| null |  | Whether the listing card enables quick-view preview. |
| `badges` | array \| null |  | Delivery and service badge ids the source shows on the offer (for example ROCKET, TOMORROW, FREE_SHIPPING). |
| `rscBadges` | array \| null |  | Additional delivery and service badge labels supplied by the source. |
| `isRocket` | boolean \| null |  | Whether the source shows a rocket-delivery badge for this offer (ROCKET, Rocket Fresh / Global / Jikgu, or the ROCKET_MERCHANT variant); empty when no badge layer was read. |
| `isTomorrow` | boolean \| null |  | Whether the source shows a next-day delivery badge; empty when no badge layer was read. |
| `isGlobal` | boolean \| null |  | Whether the source identifies the offer as a Coupang Global import. |
| `isAd` | boolean \| null |  | Whether the source marks the offer as advertising or sponsored. |
| `isWowMember` | boolean \| null |  | WOW membership indicator when present in public product details. |
| `rocketMerchant` | boolean \| null |  | Whether the rocket delivery is the merchant-fulfilled (판매자로켓) variant; empty when no rocket signal was read. |
| `promotionClosingExpiryDateUtc` | string \| null |  | Promotion closing time in UTC, when the source provides a promotion-closing record. |
| `promotionClosingManageCode` | string \| null |  | Promotion closing code supplied by the source; absent when not provided. |
| `promotionClosingRate` | number \| null |  | Promotion closing rate supplied by the source; absent when not provided. |
| `rocketArea` | object \| null |  | Available Rocket delivery information from the source. |
| `rocketType` | string \| null |  | Rocket delivery type when supplied by the catalog. |
| `soldOut` | boolean \| null |  | Whether the source marks the offer as sold out. |
| `inStock` | boolean \| null |  | Whether the promotion feed reports the offer as currently in stock. |
| `salesPrice` | number \| null |  | Standard sales price reported alongside promotional pricing when available. |
| `salePriceLabel` | string \| null |  | Promotional price label shown by the source, such as a member-discount note. |
| `thumbnailUrl` | string \| null |  | Promotion-feed thumbnail URL alias matching imageUrl. |
| `productUrl` | string \| null |  | Promotion-feed product link alias matching url. |
| `discountRate` | integer \| number \| null |  | Promotion-feed discount percentage alias matching discountPercentage. |
| `originalPrice` | number \| null |  | Promotion-feed original price alias matching listPrice. |
| `deliveryPromise` | string \| null |  | The offer's own arrival text (for example 내일 도착 보장); page navigation badges are not product promises and the text is not a guarantee of arrival. |
| `mobileUrl` | string \| null |  | Mobile product link when supplied by the catalog. |
| `categoryId` | string \| null |  | Category identifier for categoryBrowse, best100 or categoryTree. |
| `parentCategoryId` | string \| null |  | Parent category identifier on categoryTree rows (null at root depth 0). |
| `depth` | integer \| null |  | Hierarchy depth of a categoryTree taxonomy node starting at 0. |
| `hasCoupon` | boolean \| null |  | Whether the offer exposes an active coupon flag on the source. |
| `option` | string \| null |  | Selected option label on variant rows emitted when includeVariants is enabled. |
| `sku` | string \| null |  | Composite product-item SKU string reported by structured product metadata. |
| `campaignId` | string \| null |  | Campaign identifier on campaignBrowse rows. |
| `channelPath` | string \| null |  | Channel path associated with coupangGlobal or sellerDeal fallback rows. |
| `query` | string \| null |  | Query string echoed from product card links when present. |
| `searchId` | string \| null |  | Source search session identifier carried on listing links when present. |
| `keyword` | string \| null |  | Search phrase used in keywordSearch. |
| `brandShopUrl` | string \| null |  | Requested shop link for brandShop or storeBtc. |
| `page` | integer \| null |  | Source page number when supplied; best100, todayopen and goldbox rows use 1. |
| `sourceType` | string \| null |  | Source-provided classification of the listing, such as a search result, category or campaign. |
| `sourceEndpoint` | string \| null |  | Source data URL associated with the row, when available. |
| `mode` | string \| null |  | Collection mode that produced this row. |
| `source` | string \| null |  | Source name: coupang. |
| `country` | string \| null |  | Market code: KR or TW. |
| `scrapedAt` | string \| null |  | ISO 8601 UTC timestamp when the row was collected. |
| `capturedAt` | string \| null |  | Collection time of the row (ISO 8601); same moment as scrapedAt. |
| `dataLayer` | string \| null |  | Source format associated with the row; values depend on the selected mode. |
| `collectionChannel` | string \| null |  | Source category used for this row, when available. |
| `sellerId` | string \| null |  | Seller identifier when available. |
| `sellerName` | string \| null |  | Published seller or store display name. |
| `sellerStoreId` | string \| null |  | Store identifier; this is separate from the seller identifier. |
| `sellerStoreUrl` | string \| null |  | Public Coupang storefront link for the seller when available. |
| `storeKey` | string \| null |  | Store slug used for seller profiles and directory rows. |
| `pdp` | object \| null |  | Additional product-detail fields collected during optional enrichment. |
| `availability` | string \| null |  | Availability text from product details, when supplied. |
| `sellerReviewId` | string \| integer \| null |  | Seller-review identifier supplied by the source. |
| `productName` | string \| null |  | Product name attached to the seller review. |
| `sellerReviewAt` | string \| null |  | Seller-review date as supplied by the source. |
| `reviewerMemberId` | string \| integer \| null |  | Public reviewer identifier when provided. |
| `reviewerBadges` | array \| null |  | Public badges attached to the reviewer. |
| `content` | string \| null |  | Visible seller-review text. |
| `feedback` | object \| array \| null |  | Feedback information attached to the seller review, when available. |
| `complaint` | object \| string \| null |  | Complaint information attached to the seller review, when available. |
| `blinded` | boolean \| null |  | Whether the source marks the seller review as hidden. |
| `attachments` | array \| null |  | Attachments provided with the seller review. |
| `reviewId` | string \| null |  | Product-review identifier in productReviews mode. |
| `reviewTitle` | string \| null |  | Optional headline attached to a product review. |
| `reviewAt` | string \| null |  | Publication timestamp of a product review. |
| `helpfulCount` | integer \| null |  | Helpful-vote count shown on a product review when available. |
| `isVine` | boolean \| null |  | Whether the source marks a product review as a Vine experience review. |
| `vine` | boolean \| null |  | Alias for isVine indicating a Coupang Experience Group / Vine review. |
| `reviewSurveyAnswers` | array \| null |  | Structured survey answers attached to a product review when provided. |
| `itemName` | string \| null |  | Purchased option or item name shown on a product review. |
| `repEmail` | string \| null |  | Published business contact email from sellerInfo. |
| `repPhoneNum` | string \| null |  | Published business contact phone number from sellerInfo. |
| `repPersonName` | string \| null |  | Published business representative name from sellerInfo. |
| `repAddr1` | string \| null |  | First address line in the public seller disclosure. |
| `repAddr2` | string \| null |  | Additional address line in the public seller disclosure. |
| `businessNumber` | string \| null |  | Published business registration number from sellerInfo. |
| `raw` | object \| null |  | Additional public seller disclosure fields, capped at 256 KiB. |
| `phones` | array \| null |  | Published contact phone numbers when available. |
| `emails` | array \| null |  | Published contact email addresses when available. |
| `address` | object \| null |  | Published address information when available. |
| `geo` | object \| null |  | Location information when supplied by the source. |
| `person` | object \| null |  | Published representative information when available. |
| `org` | object \| null |  | Business name and identifier when available. |
| `web` | object \| null |  | Published business links when available. |
| `leadSource` | string \| null |  | Context in which public contact information was found. |
| `leadReveal` | string \| null |  | How the source exposes contact information, or whether it is absent. |
| `leadAbsences` | object \| null |  | Reasons that particular contact fields are unavailable. |
| `changeType` | string \| null |  | Incremental diff status when incrementalMode or stateKey is active: new, changed, unchanged or expired. |
| `changedFields` | array \| null |  | Names of tracked value fields that changed since the previous incremental snapshot. |
| `expiredAt` | string \| null |  | ISO 8601 UTC timestamp when an unseen item was marked expired in incremental mode. |
| `previousValue` | object \| null |  | Previously recorded price, stock or rating snapshot for changed or expired rows in incremental mode. |

## Sample preview

All 2 rows of the free sample, one column per line; personal contact columns removed and emails masked. [Full sample CSV](https://shop.opendata.best/samples/coupang-price-list.csv)

| Column | Row 1 | Row 2 |
|---|---|---|
| `title` | Ceramic pour-over kettle 1.0L | Banneton proofing basket 9 inch |
| `productId` | 10481234 | 20489901 |
| `url` | https://www.coupang.com/ip/10481234 | https://www.coupang.com/ip/20489901 |
| `price` | 29.99 | 18.50 |
| `currency` | USD | USD |
| `rating` | 4.6 | 4.4 |
| `reviewCount` | 128 | 76 |
| `imageUrl` | https://cdn.example.com/kettle-10481234.jpg | https://cdn.example.com/banneton-20489901.jpg |
| `deliveryPromise` | example | example |
| `isAd` | example | example |

Prices and delivery promises reflect collection time; only the first results page in South Korea is covered.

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
Use the OpenData MCP server to collect Coupang Products data. Request: Search words: 에어프라이어. Return up to 20 rows (one row per entity) as a table with these columns: title, productId, url, price, currency, rating, reviewCount, imageUrl, deliveryPromise, isAd. Tell me how many rows were delivered and what they cost before showing them.
```

**Prompt to analyse the CSV**

```text
I attached a CSV export of Coupang Products (10 columns, one row per entity). Sort by the number of reviews to compare widely reviewed products. Filter out advertised placements to compare the other results. Compare prices and delivery promises for similar products. Use only the values in the file and point out empty columns instead of guessing. Note: Prices and delivery promises reflect collection time; only the first results page in South Korea is covered.
```

## n8n, Clay and Make

All three run `lentic_clockss/coupang-scraper` with your Apify token; cap spending with `maxTotalChargeUsd`.

**Apify API**

```bash
curl -X POST "https://api.apify.com/v2/acts/lentic_clockss~coupang-scraper/run-sync-get-dataset-items?maxTotalChargeUsd=1" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"keyword": "샴푸", "maxResults": 5}'
```

**n8n**: Apify node ([integration docs](https://docs.apify.com/platform/integrations/n8n)) → *Run an Actor and get dataset* → Actor `lentic_clockss/coupang-scraper` → paste the example input. Or the [n8n-nodes-opendata-actors](https://github.com/kaneliu120/n8n-nodes-opendata-actors) community node with *Max Total Charge (USD)* (`maxTotalChargeUsd`, default $1).

**Clay**: *Run Apify Actor* ([Clay × Apify](https://www.clay.com/integrations/data-provider/apify)); replace the `{{…}}` placeholder with a column reference.

```json
{
  "actorId": "lentic_clockss/coupang-scraper",
  "input": {
    "keyword": "{{Keyword}}",
    "maxResults": 5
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

### How much does it cost to scrape Coupang?

The Actor uses pay-per-event pricing. The start event costs $0.005 per allocated GB, with at least one event. At the default **256 MB**, the start charge is **$0.005**. Platform usage is included in these prices.

| Apify plan | Price per row | Price per 1,000 rows |
| --- | --- | --- |
| Free | $0.003 | $3.00 |
| Starter | $0.003 | $3.00 |
| Scale | $0.0026 | $2.60 |
| Business | $0.0022 | $2.20 |
| Platinum | $0.002 | $2.00 |
| Diamond | $0.0016 | $1.60 |

`maxResults` applies to the selected input, defaults to 70 and accepts up to 500. Larger requests are collected in parts of up to 70 where the source has more rows. All row kinds use the same price. Source exhaustion can produce fewer rows than requested.

Free Apify plan runs are capped at 200 rows, with a developer-set limit of 10 runs of this Actor. Event charges still apply. The run is also limited by **Maximum cost per run** (`maxTotalChargeUsd` in the API).

Example: one search delivering 5 rows on the Free plan at 256 MB costs `5 × $0.003 + $0.005 = $0.020`.

- The Apify Free plan includes **$5.00** in monthly usage credit, about **1,666 rows** at `$0.003` per row.

### Limitations

- Each order reads the first results page on coupang.com in South Korea; Coupang Taiwan is not covered.
- The form has no minimum review-count filter, so filter review counts in Excel.
- Coupang WING seller details, WOW membership accounts and private seller contacts are excluded, and no purchases are made for you.

- Access refusals or source changes can prevent collection. A supported mode is not a guarantee of availability.
- Bestseller, new-arrival, Goldbox and buy-together lists are finite; larger limits do not create pagination.
- Seller contact fields appear only where publicly provided. No completeness guarantee applies to profiles, reviews or directories.
- `includeVariants` covers options shown on the product page; very large option sets are delivered only up to `maxResults`.

## FAQ

**What information is in the Coupang price list?**

Each row describes a Coupang product, with its name, identifying number, photo and product link. You can compare prices in KRW with customer ratings and review counts. Delivery promises and Rocket badges keep the wording shown by Coupang, and advertised placements are marked.

**Can I search Coupang in English, or only in Korean?**

Both work: enter Korean or English Search words, for example 에어프라이어 for air fryer. Order of results offers Coupang ranking, Lowest price first, Highest price first, Best selling or Newest first. Under Delivery filter, you can choose Rocket Delivery only.

**Does the Coupang file include the Taiwan site?**

No. The file covers the South Korea country site, coupang.com, with prices in KRW. Seller console data, membership accounts and private seller contacts are not collected. Rocket badges and delivery tags are as shown when collected. Each search returns the products on Coupang's first results page.

**How do I find popular Rocket Delivery products on Coupang?**

Order your search, for example 에어프라이어, with the Rocket Delivery only filter, then sort the file by the number of reviews. The rows at the top then hold the Rocket Delivery products with the most reviews, with ratings, prices and delivery promises next to them, which shows the established items in that niche and their price range.

**How long does a Coupang price list take to be delivered?**

The search results are read after you order, so prices, badges and delivery tags are as Coupang shows them then. Most orders arrive within 24–48 hours of payment, and delivery happens within 72 hours at the latest; you download the file from your order page. If your search returns fewer products than the rows you paid for, the missing rows are credited to your account balance automatically.

**Is it legal to scrape Coupang?**

Public accessibility is not permission for every use. Check Coupang's terms and applicable data-protection law. You are responsible for your use of the data; processing personal data needs a lawful basis. This Actor is not affiliated with Coupang.

**Why did my run end as ABORTED?**

Runs no longer pause as ABORTED when the timeout is too short; they end SUCCEEDED with partial results, as described above. ABORTED means the run was aborted. Use Abort gracefully to keep the rows collected so far and get a cursor.

**How many results can I get?**

Request 1–500 rows with maxResults , subject to available data, the Free plan's 200-row cap and your charge limit.

**Why are some fields empty?**

Fields vary by mode and offer. Delivery badges, coupons and product options are not present on every page.

**Why do more rows show `badges` and `isRocket` than before?**

More modes fill badges , and isRocket counts Rocket Fresh, Global and Jikgu. Product-detail rows add unitPrice and deliveryPromise .

**Can I request a second search page?**

Korean web search exposes one source page per query, while Taiwan search, catalog offers, shop listings and review modes support multi-page continuation.

**Do English, Korean and Chinese keywords work?**

Yes. Keywords are passed without translation; match the market language ( KR Korean, TW Traditional Chinese) for best recall.

## Related e-commerce sources

- [1688 Global Wholesale Products | Sellers, Prices & Sales](alibaba-1688-com.md)
- [Allegro Listings | Offers, Prices & Sellers](allegro-pl.md)
- [Amazon Search Results | ASIN, Price & Rank](amazon-com.md)
- [ASOS Fashion Products | Prices, Markdowns & Colourways](asos-com.md)
- [Cdiscount Products | French Prices, Offers & GTINs](cdiscount-com.md)
- [Costco Retail Prices & Item Numbers | 8 Country Sites](costco-com.md)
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
