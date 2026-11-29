# TikTok Shop Products | Global Prices, Sales & Shops

**TikTok Shop 商品表｜全球电商售价与销量**

E-commerce / 电商 · Source: pages and data you supply · Full web page: [https://kaneliu120.github.io/datasets/tiktok-shop-com/](https://kaneliu120.github.io/datasets/tiktok-shop-com/)

A spreadsheet of TikTok Shop merchant listings for your search and market, with sale prices, ratings, review counts, shop names and product links, taken from public pages after you order.

| | |
|---|---|
| Coverage | Extract TikTok Shop products, prices, ratings, sold counts, seller details, and categories from regional storefronts including the Philippines, US, and UK. Export structured JSON, CSV, or Excel for social-commerce analytics, APIs, and MCP agents. |
| Collection modes | Auto (choose from your target) (`auto`), Home discovery (`homeDiscover`), Keyword search (`keywordSearch`), Category products (`categorySearch`), Category discovery (`categoryDiscover`), Product details (`productDetail`), Shop products (`shopSearch`), Region and category reference data (`regions`) |
| Row contract | 1 row = 1 entity. Each row is one public TikTok Shop product for the Search words and TikTok Shop country you choose. |
| Output fields | 101 documented; free sample has 41 columns, collected 2026-11-27 |
| Order size | 1–100,000 rows per shop order (default 200) |

## Where to get it

| Channel | Link |
|---|---|
| OpenData Shop | [Order as CSV or Excel (English product page)](https://shop.opendata.best/products/tiktok-shop-products) |
| OpenData Shop | [中文商品页](https://shop.opendata.best/products/tiktok-shop-products?lang=zh) |
| Free sample | [Online sample preview](https://shop.opendata.best/samples/tiktok-shop-products) |
| Free sample | [Download the sample CSV (no login)](https://shop.opendata.best/samples/tiktok-shop-products.csv) |
| Apify Store | [Apify Actor tiktok-shop-scraper](https://apify.com/lentic_clockss/tiktok-shop-scraper) |
| n8n | [n8n-nodes-opendata-actors (OpenData Catalog node, source tiktok-shop-com)](https://www.npmjs.com/package/n8n-nodes-opendata-actors) |
| Wiki | [Encyclopedia article for this Actor / Worker](https://kaneliu120.github.io/wiki/actors/tiktok-shop-com/) |
| Wiki | [Directory of all public Apify Actors and Workers](https://kaneliu120.github.io/wiki/apify-actors/) |
| Hugging Face | [Sample CSV on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/samples/tiktok-shop-products.csv) |
| Hugging Face | [Product documentation on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/products/tiktok-shop-com.md) |
| Web page | [https://kaneliu120.github.io/datasets/tiktok-shop-com/](https://kaneliu120.github.io/datasets/tiktok-shop-com/) |

## Overview

You get a file with one row per product shown in public TikTok Shop keyword search results for your chosen country.

Product names, pictures and links help you compare items. Sale and original prices and discounts help you compare offers in the market’s local currency. Ratings, review counts and sold counts describe customer response. Shop names and seller references identify the merchant. Original prices, discounts and ratings can be empty.

Coverage includes United States, United Kingdom, Philippines, Indonesia, Malaysia, Thailand, Vietnam, Singapore and Mexico.

### What the file contains

- **Products and shops.** You can see product names and pictures, with shop names, seller references and links to review each item.
- **Prices and discounts.** You can compare sale and original prices in the local currency, with discounts and original prices empty for some products.
- **Customer response.** You get sold counts and review counts, with star ratings when available to compare buyer feedback.
- **Available product choices.** You can compare the number of product choices and their lowest and highest listed prices.

### What does TikTok Shop Scraper do?

TikTok Shop Scraper collects public data from `shop.tiktok.com`. Use it for price comparisons, catalog research and assortment tracking. Region codes include `ph`, `us`, `gb`, `id`, `my`, `th`, `vn` and `sg`; accepting a code does not guarantee that its storefront is accessible.

- **`keywordSearch`**: product search using `query` or `keywords`. Only `ph`, `us`, `my`, `th`, `vn` and `sg` support it; other regions, including `gb`, fail with an input error before any request.
- **`categorySearch`**: products from a category link, ID or slug.
- **`homeDiscover`**: products and categories shown on a storefront home page.
- **`productDetail`**: one product's details using a link or ID.
- **`shopSearch`**: the product catalog of one storefront using `shopUrl` or `shopId`.
- **`categoryDiscover`**: categories from the current storefront.
- **`regions`**: region reference rows followed by saved category reference rows, not a live availability check.

`enrichDetails` adds detail-page information to selected listing rows. `includeSkus` adds separate variant rows, each billed like any other row and sharing the input's row allowance.

Optional extras, all off by default and all sharing the same `maxResults` allowance:

- **`includeReviews`** adds one `review` row per customer review, up to `maxReviews` per product. Aggregate `rating` and `reviewCount` are always included on product rows, with or without this option.
- **`includeFilters`** adds one `filters` row with the related categories, related searches, sort options and price range shown on search pages. The same data is saved free of charge as `SEARCH_FILTERS` in the default key-value store.
- **`includeShops`** adds one `shop` row per seller found in the results, with `parentProductIds` listing the products that led to it.

On search results, `sortBy` (`relevance`, `best_sellers`, `price_asc`, `price_desc`, `rating_desc`), `minPrice` and `maxPrice` order and filter the delivered rows. Prices are in the region's currency.

### What data can you extract from TikTok Shop?

`rowType` distinguishes `product`, `feed`, `category`, `region`, `sku`, `review`, `shop` and `filters`. The tables highlight useful fields; availability varies by page and mode.

Every row can carry `sourceSurface` (the page section it came from), `exitCountry` (the country the storefront was reached from) and `exitSource` (how that country was chosen).

#### Product rows

| Field | Description | Example |
| --- | --- | --- |
| `productId` | Product identifier | `1734757061426971851` |
| `title` | Product name | `Lip tint` |
| `url` | Product link | `https://shop.tiktok.com/ph/pdp/lip-tint/1734757061426971851` |
| `salePrice` | Current sale price | `199.00` |
| `price` | Original/list price; aliases `originPrice` on product rows | `299.00` |
| `currency` | Currency code | `PHP` |
| `rating` | Product rating | `4.7` |
| `reviewCount` | Number of reviews | `120` |
| `soldCount` | Reported units sold | `1500` |
| `shopName` | Seller's display name | `Example Shop` |
| `image` | Main image link | `https://example.com/product.jpg` |
| `images` | Detail-page image gallery | `[]` |
| `description` | Detail-page description | `Lightweight lip tint` |
| `skuCount` | Number of known variants | `3` |
| `productProperties` | Detail-page attributes | `[]` |

Feed rows (`rowType: "feed"`) come from `homeDiscover`. They have the same fields as product rows plus `feedGroup`, the home-page section that showed the product (or your own label from the `feedGroup` input).

#### Other row types

- **Category rows (`rowType: "category"`)**: `categoryId`, `categorySlug`, `name`, `parentId`, `level`, `categories` (breadcrumb) and `childCategories`. Saved category rows use `slug` and may omit `url` or `parentId`.
- **Region rows (`rowType: "region"`)**: `code`, `name`, `locale`, `currency` and `status` (recorded assessment, not a live check).
- **SKU rows (`rowType: "sku"`)**: `id`, `skuId`, `productId`, `productTitle` (`title` stays empty), `price` (variant sale price), `stock` and `sourceSurface`.
- **Review rows (`rowType: "review"`)**: `reviewId`, `productId`, `rating`, `text`, `skuSpecification`, `reviewTime`, `verifiedPurchase` and `hasMore` (`null` when missing).
- **Shop rows (`rowType: "shop"`)**: `sellerId`, `shopName`, `shopUrl`, `shopRating`, `followerCount`, `verified`, `parentProductIds` and `sourceSurface`.
- **Filters rows (`rowType: "filters"`)**: `relatedCategories`, `relatedSearchWords`, `sortOptions` and `priceRange` from the search page.

### How to scrape TikTok Shop

1. Open TikTok Shop Scraper in Apify Console.
2. Leave `mode` on `auto` and enter one target (`query`/`keywords`, `categoryUrl`/`categoryId`, `productUrl`/`productId`, or `shopUrl`/`shopId`).
3. Set `region` when not using a full regional link and start with `maxResults: 3`.
4. Click **Start** and export the dataset when finished.

Empty input runs the Philippines beauty category example (`categoryId: "601450"`, `categorySlug: "beauty-personal-care"`, capped at 10 rows and billed normally). Product links must include a region path; arbitrary video or profile links are not supported.

#### Storefront, discovery and reference modes

- **`shopSearch`**: pass `shopUrl` (`https://www.tiktok.com/shop/store/<name>/<id>`) or `shopId`; links without a region default to US. Raise `maxResults` for more rows.
- **`homeDiscover`**: set `mode: "homeDiscover"` and `region`. Products are emitted as `feed` rows with `feedGroup` set to the home section or your `feedGroup` filter.
- **`categoryDiscover`**: set `mode: "categoryDiscover"` to retrieve live storefront categories.
- **`regions`**: set `mode: "regions"` for saved region and category reference rows (not a live availability check). These three target-free modes keep your chosen `maxResults` instead of running the example.

### What you can do with it

- Sort by sale price to compare products within one currency.
- Filter by shop name to compare a merchant’s products.
- Compare sold counts with review counts for similar products.

### Why use this TikTok Shop scraper?

- **Row-based pricing.** Charges follow delivered rows plus a start fee, with no proxy setup required.
- **Partial delivery.** a run that reaches its timeout delivers the rows collected so far and gives you a cursor to continue.
- **Explainable input & honest nulls.** Corrections go to `INPUT_REPORT`; unavailable fields stay `null`.
- **Batch keywords.** Supply multiple search phrases via `keywords`.

## 中文说明

每条是符合你所填“搜索词”和所选“TikTok Shop 国家”的一件公开商品。你可以在支持的 9 个国家商城中，比较各商家的当地价格和顾客反响。

你会得到一份文件，每条是你所选国家 TikTok Shop 公开关键词搜索结果中的一件商品。

商品名称、图片和链接方便比较商品。售价、原价和折扣便于按市场当地币种比较报价。评分、评论数和已售数量说明顾客反响，店铺名称和卖家参考信息用于识别商家。原价、折扣和评分可能为空。

覆盖美国、英国、菲律宾、印度尼西亚、马来西亚、泰国、越南、新加坡和墨西哥。

- **商品与店铺**：你可以查看商品名称和图片、店铺名称、卖家参考信息，以及用于逐件查看的链接。
- **价格与折扣**：你可以比较以当地币种标示的售价和原价，部分商品的折扣和原价为空。
- **顾客反响**：你会得到已售数量和评论数，以及可获得时提供的星级评分，方便比较买家反馈。
- **商品的可选项**：你可以比较商品可选项的数量，以及这些选项的最低和最高标价。

**用法**

- 按售价排序，在同一币种下比较商品。
- 按店铺名称筛选，比较某个商家的商品。
- 结合评论数，比较相似商品的已售数量。

**限制**

- 覆盖 9 个国家商城的关键词搜索，不含类目浏览或表单中的仅看折扣筛选。
- 不包含非推广视频或话题标签的反响、达人佣金、卖家中心信息和卖家私人电话或邮箱。
- 可订购 1 至 100,000 条，但匹配条数可能较少，也不代为购买商品。
- 价格反映采集时所选市场的情况，部分商品没有原价、折扣或评分。

## Input parameters

All 33 parameters of the Apify Actor `lentic_clockss/tiktok-shop-scraper` (from its input schema).

| Parameter | Title | Type | Default / allowed | What it does |
|---|---|---|---|---|
| `mode` | Collection mode | string | default `"auto"`; one of `auto`, `homeDiscover`, `keywordSearch`, `categorySearch`, `categoryDiscover`, `productDetail`, `shopSearch`, `regions` | Leave on Auto to select the mode from your product, shop, category or keyword target. Choose home discovery, category discovery or region reference data explicitly when you do not have a target. |
| `query` | Search query | string | — | Search phrase for keywordSearch. Use keywords for a list of search inputs. Product search is available only for the ph, us, my, th, vn and sg storefronts. |
| `keywords` | Keywords (batch) | array | — | List of search phrases. Each keyword has its own maxResults allowance, subject to the whole run cost and Free-plan limits. |
| `keyword` | Keyword (alias) | string | — | Alternative field name for query. |
| `categoryUrl` | Category URL | string | — | Full regional category link, such as https://shop.tiktok.com/ph/c/beauty-personal-care/601450. The region in the link takes priority over region and browseCountry. |
| `productUrl` | Product URL | string | — | Full regional product link containing /pdp/. The region in the link takes priority over region and browseCountry. |
| `shopUrl` | Shop URL | string | — | Full TikTok Shop storefront link containing /store/, such as https://shop.tiktok.com/ph/store/shop-name/7495000000000000000. Links without a region, such as https://www.tiktok.com/shop/store/shop-name/7495000000000000000, use the us storefront. |
| `categoryId` | Category ID | string | — | Numeric category ID from its link, such as 601450. Supply the matching categorySlug when known. |
| `categorySlug` | Category slug | string | — | Category name as written in its URL, such as beauty-personal-care. |
| `productId` | Product ID | string | — | Numeric TikTok Shop product ID for productDetail. Set region for the target storefront. |
| `shopId` | Shop ID | string | — | Numeric TikTok Shop seller ID for shopSearch. Set region for the target storefront. |
| `region` | Storefront region | string | — | Accepted storefront code, such as ph, us, gb, id, my, th, vn or sg; defaults to ph when omitted. A product or category link takes priority, and accepted codes do not guarantee live availability. keywordSearch works only for ph, us, my, th, vn and sg. |
| `bucket` | Category group | string | — | Saved category group, such as beauty, fashion or electronics. Used to select a category or filter category reference data. |
| `catId` | Category ID alias | string | — | Alternative field name for categoryId. |
| `goodsId` | Product ID alias | string | — | Alternative field name for productId. |
| `browseCountry` | Alternative region | string | — | Alternative region setting; takes priority over region but not a product or category link. Accepted codes are normalized to lowercase. |
| `currency` | Currency compatibility setting | string | — | Compatibility field. The Actor uses the selected region currency and does not apply this value as a price conversion or override. |
| `feedGroup` | Home feed group | string | — | Optional homeDiscover filter, such as top_selling, recommended_for_you, component_10, component_11, component_7 or all. Leave empty for the default home feed. |
| `sortBy` | Sort order | string | one of `relevance`, `best_sellers`, `price_asc`, `price_desc`, `rating_desc` | Optional order applied to collected product rows after collection; it does not change what the storefront returns. |
| `minPrice` | Minimum sale price | number | 0–… | Optional filter applied to collected product rows by salePrice, in the storefront currency. Must not exceed maxPrice. |
| `maxPrice` | Maximum sale price | number | 0–… | Optional filter applied to collected product rows by salePrice, in the storefront currency. |
| `maxResults` | Maximum rows per input | integer | default `70`; 1–500 | Maximum rows per keyword; other modes count as one input. Default 70, with larger requests collected in parts of 70; products and optional SKU rows share the allowance, and the run also stops at its maximum cost or Free-plan cap of 200 rows. |
| `maxPages` | Pagination limit | integer | default `1`; 1–20 | Pagination setting from 1 to 20 for homeDiscover and categoryDiscover. keywordSearch, categorySearch and shopSearch do not apply it: they fetch pages until the maxResults row budget is filled, at most 20 pages. More pages do not guarantee more matching rows. |
| `enrichDetails` | Add product details | boolean | default `false` | Add product-page details to selected listing rows. Off by default; unavailable fields remain empty. |
| `enrichLimit` | Detail enrichment limit | integer | default `3`; 0–50 | Number of listing rows selected for detail enrichment per collection part when enrichDetails is true. |
| `includeSkus` | Emit SKU rows | boolean | default `false` | Add a separately billed row for each available SKU after its parent product. These rows share the same input allowance; off by default. |
| `includeReviews` | Emit review rows | boolean | default `false` | Add a separately billed row for each review available on product detail pages. These rows share the same input allowance; off by default. |
| `maxReviews` | Reviews per product | integer | default `20`; 1–100 | Maximum review rows per product when includeReviews is true, from 1 to 100. |
| `includeFilters` | Emit search filter row | boolean | default `false` | Add one separately billed row with related categories, related searches, sort options and the price range of a keyword search; off by default. |
| `includeShops` | Emit shop rows | boolean | default `false` | Add a separately billed row for each shop shown with search results. These rows share the same input allowance and emit after product rows; when products fill the allowance, shop rows are skipped and the job result notes how many (searchMeta.shopsTruncated). Off by default. |
| `pageRetry` | Page retry | integer | default `2`; 1–5 | Page retry setting for temporary collection failures, from 1 to 5. |
| `workerBaseUrl` | Developer testing URL | string | — | Leave empty. Used only by the developer for testing. |
| `cursor` | Continue from cursor | string | — | Continue a run that stopped at its time limit or was aborted gracefully: paste RUN_SUMMARY.nextCursor from that run and keep the rest of the input the same. A cursor works once and is valid for 6 hours. Usually leave empty. |

### Example input

**Example input**

```json
{
  "query": "lipstick",
  "region": "ph",
  "maxResults": 3
}
```

**Example input**

```json
{
  "shopId": "7495000000000000000",
  "region": "us",
  "maxResults": 3
}
```

**Example input**

```json
{
  "query": "lipstick",
  "region": "ph",
  "sortBy": "price_asc",
  "maxPrice": 500,
  "includeReviews": true,
  "maxReviews": 5,
  "maxResults": 10
}
```

## Output fields

| Field | Type | Title | Description |
|---|---|---|---|
| `goodsId` | string \| null |  | Compatibility alias for productId. On SKU rows this identifies the parent product, not the SKU. |
| `rowType` | string |  | Row entity: product, category, region, sku, feed, shop, review or filters. SKU, review, shop and filters rows are added only when includeSkus, includeReviews, includeShops or includeFilters is enabled. |
| `id` | string |  | Entity identifier: product ID, category ID, region code, or SKU ID. A SKU without its own ID uses the product ID followed by its variant index. |
| `type` | string |  | Source row type: product, category, region, feed, shop, review or filters. Use rowType to distinguish separately delivered SKU rows. |
| `title` | string \| null |  |  |
| `price` | number \| string \| null |  | Original/list price on product list and detail rows, also available as originPrice; detail pages use a decimal string without a currency symbol. SKU rows use the variant sale price, and missing prices stay empty. |
| `salePrice` | number \| string \| null |  | Current sale price |
| `originPrice` | number \| string \| null |  | Original price before discount |
| `currency` | string \| null |  |  |
| `currencySymbol` | string \| null |  | Currency symbol e.g. ₱, $, £ |
| `discount` | string \| null |  | Discount label e.g. -33% |
| `region` | string \| null |  |  |
| `url` | string \| null |  | Product or category link, when available. |
| `image` | string \| null |  | Primary image URL |
| `images` | array \| null |  | Image gallery from the product detail page, capped at 50 links. |
| `imageCount` | integer \| null |  | Number of images before the 50-link limit. |
| `mode` | string \| null |  | Collection mode that produced this row |
| `sourceSurface` | string \| null |  | Provenance on every entity row (product, category, region, sku, feed, shop, review, filters): identifier of the source page or section that supplied the row. |
| `scrapedAt` | string \| null |  |  |
| `host` | string \| null |  | Origin host e.g. shop.tiktok.com |
| `source` | string \| null |  | Source identifier, always tiktok_shop |
| `productId` | string \| null |  | TikTok Shop product ID |
| `sellerId` | string \| number \| null |  | Seller ID |
| `shopName` | string \| null |  | Shop name |
| `brandName` | string \| null |  | Brand name |
| `rating` | number \| string \| null |  | Product rating score |
| `reviewCount` | integer \| null |  | Review count |
| `soldCount` | integer \| string \| null |  | Units sold |
| `seoUrl` | object \| null |  | SEO URL metadata including canonical_url and slug |
| `skuInfo` | array \| null |  | Variant summaries from product listings, capped at 50 entries. |
| `skuInfoCount` | integer \| null |  | Number of variant summaries before the 50-entry limit. |
| `skuCount` | integer \| null |  | Number of known variants before list limits. |
| `minSkuPrice` | number \| null |  | Minimum SKU price |
| `maxSkuPrice` | number \| null |  | Maximum SKU price |
| `skus` | array \| null |  | Variant details retained on productDetail rows, capped at 5 entries (skuCount has the total); empty on listing rows. includeSkus delivers every variant as its own SKU row. |
| `stock` | integer \| null |  | Available stock count (sku rows / PDP sku entries). |
| `saleProperties` | array \| null |  | Variant options such as color or size from the product detail page, capped at 50 entries. |
| `salePropertyCount` | integer \| null |  | Total sale property count before cap |
| `productProperties` | array \| null |  | Product attributes from the detail page, capped at 50 entries. |
| `productPropertyCount` | integer \| null |  | Total product property count before cap |
| `videos` | array \| null |  | Product video information from the detail page, capped at 50 entries. |
| `videoCount` | integer \| null |  | Total video count before cap |
| `promotion` | object \| null |  | Promotion information from the product detail page. |
| `shopUrl` | string \| null |  | Seller shop link from the product detail page. |
| `shopInfo` | object \| null |  | Seller information shown on the product detail page. |
| `reviewInfo` | object \| null |  | Review summary from the product detail page, not individual review rows. |
| `featuredReviews` | array \| null |  | First-screen featured reviews from the product detail page, capped at 5 entries; includeReviews delivers reviews as their own rows. |
| `featuredReviewCount` | integer \| null |  | Number of featured reviews included on the row (at most 50). |
| `relatedProducts` | array \| null |  | Related product ID and link references from the detail page, capped at 5 entries. |
| `relatedProductCount` | integer \| null |  | Total related product count before dedup/cap |
| `categories` | array \| null |  | Breadcrumb category path on product detail, listing and category rows, capped at 50 entries. |
| `categoryCount` | integer \| null |  | Total category count before cap |
| `description` | string \| null |  | Product description from the detail page. |
| `subtitle` | string \| null |  | Product subtitle from the detail page. |
| `categoryId` | string \| null |  | Category ID (category rows) |
| `categorySlug` | string \| null |  | Category slug (category rows) |
| `name` | string \| null |  | Category or region name |
| `isLeaf` | boolean \| null |  | Whether category is a leaf node |
| `level` | integer \| null |  | Category depth level |
| `parentId` | string \| null |  | Parent category ID |
| `parentSlug` | string \| null |  | Parent category slug |
| `imageUrl` | string \| null |  | Category image URL |
| `code` | string \| null |  | Region code e.g. ph, id, th (region rows) |
| `locale` | string \| null |  | Region locale e.g. en-PH, id-ID (region rows) |
| `timezone` | string \| null |  | Region timezone (region rows) |
| `proxyCountry` | string \| null |  | Country code associated with the region reference row. |
| `status` | string \| null |  | Recorded region availability assessment: working, unverified or unreachable. This is reference information, not a live availability check. |
| `skuId` | string \| null |  | SKU ID (sku rows only) |
| `productTitle` | string \| null |  | Parent product title (sku rows only) |
| `productUrl` | string \| null |  | Product link; on SKU rows this is the parent product link. |
| `phones` | array \| null |  |  |
| `emails` | array \| null |  |  |
| `address` | object \| null |  |  |
| `geo` | object \| null |  |  |
| `person` | object \| null |  |  |
| `org` | object \| null |  |  |
| `web` | object \| null |  | Website information is present only on product-detail rows; listing rows leave this empty. |
| `leadSource` | string \| null |  | Source context for optional contact-related fields. Search and detail identify product listings and detail pages; other values are reserved. |
| `leadReveal` | string \| null |  | Availability context for optional contact-related fields. It does not guarantee that contact information is present. |
| `leadAbsences` | object \| null |  | Reasons why contact-related fields are empty, including phone, email, address, person and location fields. |
| `enriched` | boolean \| null |  | Whether product-page details were added to this listing row. |
| `pdp` | object \| null |  | Additional product-page fields when enrichDetails is enabled. |
| `feedGroup` | string \| null |  | Home feed group that supplied the row, such as top_selling or component_10 (homeDiscover rows). |
| `exitCountry` | string \| null |  | Country code of the regional route applied to the request. |
| `exitSource` | string \| null |  | Route source: managed_exit or none. |
| `childCategories` | array \| null |  | Child categories of a category row, capped at 50 entries. |
| `parentProductIds` | array \| null |  | Product IDs that referenced this shop (shop rows). |
| `reviewId` | string \| null |  | Review ID (review rows only) |
| `text` | string \| null |  | Review text (review rows only) |
| `skuSpecification` | string \| null |  | Variant the reviewer bought (review rows only) |
| `reviewTime` | string \| null |  | Review time (review rows only) |
| `verifiedPurchase` | boolean \| null |  | Whether the review is marked as a verified purchase (review rows only). |
| `hasMore` | boolean \| null |  | Whether the source reported more items beyond this row's page (review and filters rows). |
| `relatedCategories` | array \| null |  | Related category links from a search page, capped at 50 entries (filters rows). |
| `relatedSearchWords` | array \| null |  | Related search phrases from a search page, capped at 50 entries (filters rows). |
| `sortOptions` | array \| null |  | Sort orders available through sortBy (filters rows). |
| `priceRange` | object \| null |  | Sale price range of the collected product rows (filters rows). |
| `shopRating` | number \| string \| null |  | Shop rating (shop rows) |
| `followerCount` | integer \| string \| null |  | Shop follower count (shop rows) |
| `onSellProductCount` | integer \| null |  | Number of products the shop has on sale (shop rows) |
| `verified` | boolean \| null |  | Whether the shop shows a verified or brand label (shop rows). |

## Sample preview

All 3 rows of the free sample, one column per line; personal contact columns removed and emails masked. [Full sample CSV](https://shop.opendata.best/samples/tiktok-shop-products.csv)

| Column | Row 1 | Row 2 | Row 3 |
|---|---|---|---|
| `type` | product | product | product |
| `source` | tiktok_shop | tiktok_shop | tiktok_shop |
| `mode` | keywordSearch | keywordSearch | keywordSearch |
| `region` | us | us | us |
| `currency` | USD | USD | USD |
| `productId` | 1729457220348514854 | 1732136034531905776 | 1732192358065082555 |
| `title` | carrot hair clip! | le croissant hair clip | VKOFUN Female Glueless Human Hair Lace Front Wig - 13x4 Black Body Wave/13x4 Bu… |
| `url` | https://shop.tiktok.com/us/pdp/carrot-hair-clip-by-springstyle-durable-whimsica… | https://shop.tiktok.com/us/pdp/le-croissant-hair-clip-french-patisserie-inspire… | https://shop.tiktok.com/us/pdp/pink-hair-clip-perfect-holiday-gift-for-friends-… |
| `image` | https://p16-oec-general-useast5.ttcdn-us.com/tos-useast5-i-omjb5zjo8w-tx/5fe664… | https://p16-oec-general-useast5.ttcdn-us.com/tos-useast5-i-omjb5zjo8w-tx/bfa022… | https://p16-oec-general-useast5.ttcdn-us.com/tos-useast5-i-omjb5zjo8w-tx/9175e7… |
| `salePrice` | 5 | 20 | 122.33 |
| `price` |  |  | 230.82 |
| `originPrice` |  |  | 230.82 |
| `discount` |  |  | 47% |
| `currencySymbol` | $ | $ | $ |
| `rating` |  |  | 5 |
| `reviewCount` | 0 | 0 | 10 |
| `soldCount` | 1 | 2 | 2601 |
| `sellerId` | 7495242665620507174 | 7495681043828082928 | 7494336423995671739 |
| `shopName` | cyndir the brat | mamannyc | YCNG Hair Shop |
| `brandName` |  |  | VKOFUN |
| `seoUrl` | {"updated_at":"1767483181146","canonical_url":"https://shop.tiktok.com/us/pdp/c… | {"updated_at":"1768331943217","canonical_url":"https://shop.tiktok.com/us/pdp/l… | {"updated_at":"1768368598315","canonical_url":"https://shop.tiktok.com/us/pdp/p… |
| `skuInfo` | [{"SkuId":"1729457219882750502","PriceInfo":{"sku_id":"1729457219882750502","sy… | [{"SkuId":"1732136042677571824","PriceInfo":{"sku_id":"1732136042677571824","sy… | [{"SkuId":"1732735407312769211","PriceInfo":{"sku_id":"1732735407312769211","sy… |
| `skuInfoCount` | 1 | 1 | 35 |
| `sourceSurface` | search_cookie | search_cookie | search_cookie |
| `scrapedAt` | 2026-11-27T01:13:43.343839+00:00 | 2026-11-27T01:13:43.343839+00:00 | 2026-11-27T01:13:43.343839+00:00 |
| `host` | shop.tiktok.com | shop.tiktok.com | shop.tiktok.com |
| `address` | {"street":null,"unit":null,"locality":null,"region":null,"postalCode":null,"cou… | {"street":null,"unit":null,"locality":null,"region":null,"postalCode":null,"cou… | {"street":null,"unit":null,"locality":null,"region":null,"postalCode":null,"cou… |
| `geo` |  |  |  |
| `org` | {"name":"cyndir the brat","id":"7495242665620507174","type":"shop"} | {"name":"mamannyc","id":"7495681043828082928","type":"shop"} | {"name":"YCNG Hair Shop","id":"7494336423995671739","type":"shop"} |
| `web` |  |  |  |
| `leadSource` | search | search | search |
| `leadReveal` | xhr | xhr | xhr |
| `leadAbsences` | {"phones":"gated","emails":"gated","address":"gated","person":"gated","geo":"ga… | {"phones":"gated","emails":"gated","address":"gated","person":"gated","geo":"ga… | {"phones":"gated","emails":"gated","address":"gated","person":"gated","geo":"ga… |
| `rowType` | product | product | product |
| `id` | 1729457220348514854 | 1732136034531905776 | 1732192358065082555 |
| `skuCount` | 1 | 1 | 35 |
| `minSkuPrice` | 5 | 20 | 122.33 |
| `maxSkuPrice` | 5 | 20 | 190.2 |
| `skus` | [] | [] | [] |
| `exitCountry` | US | US | US |
| `exitSource` | managed_exit | managed_exit | managed_exit |

Prices use the chosen country’s currency; original prices, discounts and ratings can be empty.

## Use it from Claude and Gemini

Not on the OpenData MCP server yet; Claude and Gemini can run `lentic_clockss/tiktok-shop-scraper` through the [Apify MCP server](https://docs.apify.com/platform/integrations/mcp).

**Prompt to collect data**

```text
Use the OpenData MCP server to collect TikTok Shop Products data. Request: Search words: hair clip; TikTok Shop country: United States. Return up to 20 rows (one row per entity) as a table with these columns: type, source, mode, region, currency, productId, title, url, image, salePrice. Tell me how many rows were delivered and what they cost before showing them.
```

**Prompt to analyse the CSV**

```text
I attached a CSV export of TikTok Shop Products (41 columns, one row per entity). Sort by sale price to compare products within one currency. Filter by shop name to compare a merchant’s products. Compare sold counts with review counts for similar products. Use only the values in the file and point out empty columns instead of guessing. Note: Prices use the chosen country’s currency; original prices, discounts and ratings can be empty.
```

## n8n, Clay and Make

All three run `lentic_clockss/tiktok-shop-scraper` with your Apify token; cap spending with `maxTotalChargeUsd`.

**Apify API**

```bash
curl -X POST "https://api.apify.com/v2/acts/lentic_clockss~tiktok-shop-scraper/run-sync-get-dataset-items?maxTotalChargeUsd=1" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"query": "lipstick", "region": "ph", "maxResults": 3}'
```

**n8n**: Apify node ([integration docs](https://docs.apify.com/platform/integrations/n8n)) → *Run an Actor and get dataset* → Actor `lentic_clockss/tiktok-shop-scraper` → paste the example input. Or the [n8n-nodes-opendata-actors](https://github.com/kaneliu120/n8n-nodes-opendata-actors) community node with *Max Total Charge (USD)* (`maxTotalChargeUsd`, default $1).

**Clay**: *Run Apify Actor* ([Clay × Apify](https://www.clay.com/integrations/data-provider/apify)); replace the `{{…}}` placeholder with a column reference.

```json
{
  "actorId": "lentic_clockss/tiktok-shop-scraper",
  "input": {
    "query": "{{Search query}}",
    "region": "ph",
    "maxResults": 3
  }
}
```

**Make**: Apify *Run an Actor* ([integration docs](https://docs.apify.com/platform/integrations/make)) with *Run synchronously* → *Get Dataset Items* (`defaultDatasetId`) → Google Sheets / CRM.

## Pricing, billing and limits

- One delivered row = one billable unit on every channel. A confirmed empty result, an input error, a source failure or a timeout creates no billable rows.
- OpenData Shop: first 1,000 rows $5.00 per 1,000, additional rows $3.00 per 1,000, $1.00 minimum. Missing rows are credited to your account balance automatically ([refund policy](https://shop.opendata.best/pages/refund)).

### How much does it cost to scrape TikTok Shop?

The Actor uses pay-per-event pricing. The start charge is `max(1, ceil(memoryGB)) × $0.005`, so it is $0.005 at the default 512 MB and $0.01 at 2 GB. Platform usage is paid by the developer, so you pay nothing extra for compute: the start charge and the per-row prices below are the full price.

| Apify plan | Start at 512 MB | Price per row | Price per 1,000 rows |
| --- | --- | --- | --- |
| Free | $0.005 | $0.003 | $3.00 |
| Starter | $0.005 | $0.003 | $3.00 |
| Scale | $0.005 | $0.0026 | $2.60 |
| Business | $0.005 | $0.0022 | $2.20 |
| Platinum | $0.005 | $0.002 | $2.00 |
| Diamond | $0.005 | $0.0016 | $1.60 |

`maxResults` applies to each keyword; a category, product or discovery target counts as one input. The default is 70, with larger requests collected in parts of 70. All row types share the allowance, including optional SKU, review, shop and filters rows. The Free plan is limited to 200 rows per run and 10 runs of this Actor. The whole run stops at your **Maximum cost per run** (`maxTotalChargeUsd` in the API).

Example: three keywords delivering 50 rows each produce 150 rows. On the Free plan at 512 MB, one start plus those rows costs $0.005 + 150 × $0.003 = **$0.455**. Fewer delivered rows mean a lower row charge.

- The Apify Free plan includes **$5.00** in monthly usage credit (about **1,666 rows** at `$0.003` per row across Free-plan runs capped at 200 rows per run).

### Limitations

- Coverage is keyword searches in nine country shops, not category browsing or discount-only form filters.
- Organic video or hashtag response, creator commissions, Seller Center details and private seller phones or emails are excluded.
- You can order 1 to 100,000 rows, but fewer may match, and no purchases are placed for you.
- Prices reflect the chosen market at collection time, and some products have no original price, discount or rating.

- No complete-market coverage guarantee; region reference data is not live availability evidence.
- No creator analytics, affiliate revenue estimates, login or purchasing.
- Contact fields such as phone numbers and emails are not a supported contact-discovery service.
- Product images, attributes and other reference lists are capped at 50 entries.
- Reviews depend on the market and product; `includeReviews` can return no review rows.
- Pagination and detail enrichment depend on what the source exposes. Raising a limit does not guarantee more rows.
- The Actor does not expose date-window searches or automatic search-word translation.
- A plain (not graceful) abort stops the run immediately and delivers nothing.

## FAQ

**What information is in the TikTok Shop products file?**

Each row describes a product with its title, picture and page link. You can compare sale and original prices and discounts in the local currency, alongside ratings, review counts and sold counts. Shop names and seller references identify merchants. Original prices, discounts and ratings can be empty. The sample on this page shows the exact column names.

**How do I choose the market and keyword for TikTok Shop data?**

Enter your product term in Search words, for example hair clip, and choose one of the nine options under TikTok Shop country: United States, United Kingdom, Philippines, Indonesia, Malaysia, Thailand, Vietnam, Singapore or Mexico. Prices come in that country's currency; category links and price filters are not offered on the form.

**Is TikTok Shop product data the same as TikTok video trends?**

No. This file covers merchant listings on TikTok Shop in supported regional markets, not video views or hashtag engagement. Seller center data, creator commission records, and private seller phone numbers or emails are not included. Prices reflect the public page at collection time. You can order from 1 to 100,000 rows.

**How do I compare TikTok Shop prices for one product type?**

Order one keyword for one market, then sort by sale price and compare ratings and review counts to see which offers buyers rate well. The shop name groups the offers by merchant, so you can see which shops carry the product and at what price. To focus on items with active promotions, filter the discount column in the file.

**How long does a TikTok Shop products file take?**

Listings are collected from TikTok Shop after you pay. Most orders arrive within 24–48 hours of payment, and delivery is guaranteed within 72 hours. Prices are those shown in the chosen market at that time. If fewer listings match than you paid for, the amount for the missing rows is credited to your account balance automatically.

**Is it legal to scrape TikTok Shop?**

This Actor collects public data. You are responsible for complying with the site's terms and applicable data protection law. Processing personal data requires a lawful basis; public availability alone does not supply one.

**Why did my run end as ABORTED?**

Runs no longer pause as ABORTED when the timeout is too short; they end SUCCEEDED with partial results, as described above. ABORTED means the run was aborted. Use Abort gracefully to keep the rows collected so far and get a cursor.

**How many results can I get?**

Set maxResults from 1 to 500 per input. Available matches, the run's cost cap and Free-plan limits can reduce the total. A product-detail input normally returns one product, with extra SKU rows only when requested.

**Why are some fields empty?**

Listing cards contain less detail than product pages. The source may omit a price, rating or seller field. Enrichment can add detail but does not guarantee every field.

**Can I get seller phone numbers or emails?**

No. The Actor cannot get seller contact details from any TikTok Shop page: phones , emails , address , geo and person are always empty, and leadAbsences marks them gated ; enrichDetails does not change this. Rows built from product links alone have no leadAbsences . To identify the seller, use shopName and sellerId where the row has them.

**Why do `leadAbsences` reasons look different from earlier runs?**

Since 2026-11-13 09:04 UTC, leadAbsences and address.leadAbsences give the reason gated on all row types. Older rows gave "\u95f8\u95e8\u9501" (JSON-escaped), which means the same; treat it as gated when comparing.

**Which regions work?**

Use an accepted region code or a regional product/category link. regions lists reference codes, not live coverage; start small in your target market. Since 2026-11-20, keywordSearch outside ph , us , my , th , vn and sg (for example gb ) ends at once as FAILED with INVALID_INPUT ; use homeDiscover , productDetail or category links. With enrichDetails on, enriched listing rows take rating , reviewCount and soldCount from the product page.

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
- [Walmart Product Cards | Price, Brand & Seller](walmart-com.md)
- [Watsons Products | PH HK TW TH Prices & Brands](watsons-com.md)

_Generated 2026-11-30 from the live shop catalog, the Actor schemas and README, and the channel configs. Every link returned HTTP 200 when generated._
