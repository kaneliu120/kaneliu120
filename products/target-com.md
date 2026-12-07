# Target Products | Prices, Ratings & Reviews

**Target 商品｜价格、评分与评论**

E-commerce / 电商 · Source: target.com · Full web page: [https://kaneliu120.github.io/datasets/target-com/](https://kaneliu120.github.io/datasets/target-com/)

A spreadsheet of Target catalog products for your keyword, with current and regular prices, ratings, review counts and brand, collected from public Target pages after you order.

| | |
|---|---|
| Coverage | Target.com US product search, prices, availability, reviews, questions, store locations and weekly ad promotions, one row per entity. |
| Collection modes | Auto (infer from the fields you fill) (`auto`), Keyword search (`keywordSearch`), Category browse (`categoryBrowse`), Brand browse (`brandBrowse`), Product detail (`productDetail`), Store locations (`storeLocations`), Taxonomy children (`taxonomyBrowse`), Category tree (`categoryTree`), Aisles search (`aislesSearch`), Product reviews (`productReviews`), Product summaries (`productSummaries`), Autocomplete suggestions (`autocomplete`), TargetStyle posts (`findsPosts`), Circle membership pricing (`circleMembership`), Compact item detail (`itemDetail`), 3D product model (`threeDimensional`), Product questions and answers (`productQuestions`), Weekly ad promotions (`weeklyAds`) |
| Row contract | 1 row = 1 entity. Each row is one product shown in public Target search results for the Product to search for you enter. |
| Output fields | 158 documented; free sample has 10 columns |
| Order size | 1–70,000 rows per shop order (default 200) |

## Where to get it

| Channel | Link |
|---|---|
| OpenData Shop | [Order as CSV or Excel (English product page)](https://shop.opendata.best/products/target-price-list) |
| OpenData Shop | [中文商品页](https://shop.opendata.best/products/target-price-list?lang=zh) |
| Free sample | [Online sample preview](https://shop.opendata.best/samples/target-price-list) |
| Free sample | [Download the sample CSV (no login)](https://shop.opendata.best/samples/target-price-list.csv) |
| Claude | [Connect Claude to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-claude) |
| Gemini | [Connect Gemini CLI to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-gemini) |
| MCP gateway | [OpenAPI description of this source's MCP tool](https://ai.opendata.best/s/target-com/openapi.json) |
| Apify Store | [Apify Actor target-scraper](https://apify.com/lentic_clockss/target-scraper) |
| n8n | [n8n-nodes-opendata-actors (OpenData Catalog node, source target-com)](https://www.npmjs.com/package/n8n-nodes-opendata-actors) |
| Wiki | [Encyclopedia article for this Actor / Worker](https://kaneliu120.github.io/wiki/actors/target-com/) |
| Wiki | [Directory of all public Apify Actors and Workers](https://kaneliu120.github.io/wiki/apify-actors/) |
| Hugging Face | [Sample CSV on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/samples/target-price-list.csv) |
| Hugging Face | [Product documentation on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/products/target-com.md) |
| Web page | [https://kaneliu120.github.io/datasets/target-com/](https://kaneliu120.github.io/datasets/target-com/) |

MCP endpoint for this source: `https://ai.opendata.best/s/target-com/mcp` · all sources: `https://ai.opendata.best/mcp` (MCP clients only).

## Overview

You get a file with one row per product shown in public Target.com catalog search results for your keyword.

You can compare product names, brands and pictures, then open product links to review items. Current and regular prices help you compare markdowns. Ratings and review counts show customer feedback. Target’s item numbers help you match the same product across files, and the store reference identifies the store used for local pricing.

The file covers public Target catalog searches in the United States.

### What the file contains

- **Products and brands.** You can see product names, brands and pictures, with Target item numbers and links to match and review products.
- **Prices and store location.** You can compare current and regular prices in the stated currency, with the store reference used for local pricing.
- **Ratings and reviews.** You can compare star ratings and review counts to see how buyers responded to each product.

### What does Target Scraper do?

Target Scraper collects public shopping data from Target.com for US retail research. Use it to compare prices, track assortments, follow promotions or build product catalogs. It is unofficial and not affiliated with Target. It offers 17 modes.

- **Product modes:** search, category browse, brand browse, details and summaries.
- **Catalog modes:** stores, category children, category trees and aisle searches.
- **Reviews and questions:** full review text with media links and verified purchase flags, plus customer questions with brand expert answers.
- **Promotions:** weekly ad promotion schedules for one store.
- **Additional modes:** suggestions, TargetStyle posts, public Circle pricing, compact details and 3D model links.
- **Optional variant rows:** `includeVariantRows` is off by default. Each variant is a billed product row within the input's allowance.

### What data can you extract from Target?

Every row has `rowType` and `id`. Fields vary by mode and source availability; missing values are not invented.

#### Product rows: `product`

| Field | Description | Example |
| --- | --- | --- |
| `rowType` | Entity type | `product` |
| `id` | Entity identifier | `89110863` |
| `tcin` | Target item number | `89110863` |
| `title` | Product name | `Digital air fryer` |
| `brand` | Brand name | `Gourmia` |
| `price` | Current price | `49.99` |
| `regPrice` | Regular price | `69.99` |
| `priceType` | Target price type, such as regular or sale | `sale` |
| `comparisonPrice` | Reference price Target compares against | `69.99` |
| `saveDollar` | Savings in USD | `20.00` |
| `savePercent` | Savings in percent | `29` |
| `priceLocationId` | Store that priced the item | `1771` |
| `dpci` | Target department/class/item code | `072-04-0231` |
| `rating` | Average rating | `4.6` |
| `reviewCount` | Review count | `1200` |
| `productUrl` | Product page | `https://www.target.com/p/-/A-89110863` |
| `fulfillment` | Pickup, shipping and delivery status, including `scheduledDeliveryAvailability` | `{}` |
| `storeId` | Pricing store | `1771` |
| `member_price` | Explicit Circle member price, when supplied | `null` |

#### Store rows: `store`

| Field | Description | Example |
| --- | --- | --- |
| `name` | Store name | `Cedar Rapids South` |
| `address` | Store street address | `123 Example Street` |
| `operatingHours` | Available opening hours | `null` |

#### Category rows: `category`

| Field | Description | Example |
| --- | --- | --- |
| `categoryId` | Category identifier | `5xtg6` |
| `parentCategoryId` | Parent category identifier | `5xtg6` |
| `depth` | Level in the category tree | `2` |

#### Review rows: `review`

| Field | Description | Example |
| --- | --- | --- |
| `reviewId` | Review identifier | `a1b2c3` |
| `text` | Review body | `Easy to use.` |
| `rating` | Individual rating or summary average | `5` |
| `isVerified` | Verified purchase | `true` |
| `photos` | Photo links | `[]` |
| `statisticsRatingCount` | All ratings, including ratings without text | `1500` |
| `statisticsReviewCount` | Written reviews | `1200` |
| `reviewsTotalResults` | Reviews matching your filters | `340` |
| `summaryOnly` | True for a ratings summary rather than a review body | `false` |

#### Question rows: `question`

| Field | Description | Example |
| --- | --- | --- |
| `questionId` | Question identifier | `q123` |
| `text` | Question text | `Is it dishwasher safe?` |
| `answerCount` | Number of answers | `2` |
| `hasBrandExpertAnswer` | An official brand expert answered | `true` |
| `answers` | Answers with text, author, date and votes | `[]` |

#### Promotion rows: `promotion`

| Field | Description | Example |
| --- | --- | --- |
| `promotionId` | Weekly ad promotion identifier | `wa-1234` |
| `storeId` | Store the weekly ad applies to | `1771` |
| `title` | Promotion title | `Weekly Ad` |
| `saleStartDate` | First day of the sale prices | `2026-11-16` |
| `saleEndDate` | Last day of the sale prices | `2026-11-22` |

#### Suggestion rows: `suggestion`

| Field | Description | Example |
| --- | --- | --- |
| `term` | Suggested search phrase | `paper towels` |
| `kind` | Related search or completion | `related_search` |

#### Post rows: `post`

| Field | Description | Example |
| --- | --- | --- |
| `caption` | Public TargetStyle post caption | `Living room ideas` |
| `image_url` | Post image link | `https://example.com/image.jpg` |

#### Asset rows: `asset`

| Field | Description | Example |
| --- | --- | --- |
| `tcin` | Product associated with the model | `92813389` |
| `modelUrl` | Available 3D model link | `https://example.com/model.glb` |
| `title` | Product name | `Futon Sofa` |
| `url` | Product page | `https://www.target.com/p/-/A-92813389` |

### How to scrape Target

1. Open Target Scraper in Apify Console.
2. Enter one target, such as `keyword`, and leave `mode` as `auto`.
3. Set `maxResults` to `3` for a small first run.
4. Click **Start** and wait for completion.
5. Open the dataset and download your rows.

Empty input starts a paid example search for `paper towels`, limited to 3 rows. One target field selects its matching mode; for other modes, choose `mode` explicitly.

#### Keyword search

Use `keywordSearch` with `keyword` to find matching products.

#### Category browse

Use `categoryBrowse` with `categoryId`, `categoryUrl` or `categorySlug` for category products.

#### Brand browse

Use `brandBrowse` with `brandId`, `brandSlug` or a brand page in `categoryUrl`.

#### Product detail

Use `productDetail` with `tcin` or `productUrl`. Product links need an `/A-<item number>` segment.

#### Store locations

Choose `storeLocations` and optionally enter `zip` to find stores.

#### Taxonomy children

Choose `taxonomyBrowse` with `categoryId` to get its child categories.

#### Category tree

Choose `categoryTree`, optionally set `categoryId`, and use `taxonomyDepth` to limit depth.

#### Aisles search

Choose `aislesSearch` with `keyword` or `categoryId` for product rows.

#### Product reviews

Choose `productReviews` with `tcin` or `productUrl`. Rows carry full review text, photo and video links, verified purchase flags and helpful votes. `statisticsRatingCount` counts every rating, `statisticsReviewCount` written reviews and `reviewsTotalResults` reviews matching your filters. Sort with `reviewSortBy` and narrow with `reviewRatingFilter`, `verifiedOnly` and `hasOnlyPhotos`.

#### Product questions

Choose `productQuestions` with `tcin` or `productUrl`. Each `question` row holds one customer question with its answers; `hasBrandExpertAnswer` marks official brand expert answers.

#### Weekly ad promotions

Choose `weeklyAds` and optionally set `storeId`. Each `promotion` row is one weekly ad for that store with its sale dates.

#### Product summaries

Use `productSummaries` with `tcins` for several products. Each TCIN is a separate input.

#### Autocomplete suggestions

Choose `autocomplete` with `keyword` for related searches or completions.

#### TargetStyle posts

Choose `findsPosts` for the public feed; optionally filter with `tcin`.

#### Circle membership pricing

Choose `circleMembership` with `tcins`. Only an explicit member price fills `member_price`.

#### Compact item detail

Choose `itemDetail` with `tcin` or `productUrl`. Available store positions appear in `storePositions`.

#### 3D product model

Choose `threeDimensional` with `tcin` or `productUrl` for available model links. A product without a 3D model returns no rows and no charge.

### What you can do with it

- Compare current and regular prices to find markdowns.
- Sort by review count to compare the amount of buyer feedback.
- Filter by brand to compare products from the same maker.

### Why use this Target scraper?

- **Pay per delivered row.** No row, no row charge.
- **Keep delivered data.** a run that reaches its timeout delivers the rows collected so far and gives you a cursor to continue.
- **Clear errors.** Run summaries explain empty results and failures.
- **Keep missing values honest.** Unavailable prices or review bodies remain empty.
- **Batch product IDs.** Summaries and Circle pricing accept several TCINs.
- **No proxy setup.** You do not need to set up proxies.

## 中文说明

每条是与你填写的“要搜索的商品”匹配的 Target 公开搜索结果中的一件商品。选择“排序方式”，可选填“美国邮编”，比较附近门店的价格和买家反馈。

你会得到一份文件，每条对应 Target.com 公开商品目录搜索结果中与你的关键词匹配的一件商品。

你可以比较商品名称、品牌和图片，再打开商品链接查看。现价和常规价格便于比较降价情况，评分和评价数反映买家反馈。Target 商品编号便于对应不同文件中的同一商品，门店编号则标明用于获取当地价格的门店。

文件覆盖美国 Target 的公开商品目录搜索。

- **商品与品牌**：你可以查看商品名称、品牌和图片，用 Target 商品编号及链接对应和查看商品。
- **价格与门店位置**：你可以比较以所列币种计的现价和常规价格，并查看用于获取当地价格的门店编号。
- **评分与评价**：你可以比较星级评分和评价数，了解买家对每件商品的反馈。

**用法**

- 比较现价和常规价格，找出降价商品。
- 按评价数排序，比较买家反馈的数量。
- 按品牌筛选，比较同一厂商的商品。

**限制**

- 每个订单覆盖 Target.com 的一次关键词搜索，不支持类目或品牌页面浏览。
- “美国邮编”用于选择最近门店的价格；留空则使用 Iowa 的 Cedar Rapids 的 52404。
- 不含 RedCard 价格、私人会员优惠、内部业务记录、员工联系方式和代为购买。
- 每个订单可选 1 至 70,000 条，价格反映采集时的情况。

## Input parameters

All 35 parameters of the Apify Actor `lentic_clockss/target-scraper` (from its input schema).

| Parameter | Title | Type | Default / allowed | What it does |
|---|---|---|---|---|
| `keyword` | Keyword | string | — | Search keyword, e.g. paper towels. Used by Keyword search, Aisles search and Autocomplete. |
| `productUrl` | Product URL | string | — | A target.com product page link, e.g. https://www.target.com/p/-/A-12345678. |
| `categoryUrl` | Category/Brand URL | string | — | A target.com category or brand page link. For a brand page, explicitly choose Brand browse. |
| `tcin` | TCIN | string | — | One Target item number, such as 89110863. With automatic mode, this selects product detail. |
| `tcins` | TCINs | array | — | Several TCINs (Target item numbers). Used by Product summaries and Circle membership; each TCIN is one input. |
| `categoryId` | Category ID | string | — | Target category identifier, such as 5xtg6. You may omit the N- prefix. |
| `brandId` | Brand ID | string | — | Target brand identifier for brand browse. Use the identifier from the brand page. |
| `categorySlug` | Category slug | string | — | Category path text, such as electronics. A category ID or URL is usually more precise. |
| `brandSlug` | Brand slug | string | — | Brand path slug (e.g. apple). |
| `mode` | Mode | string | default `"auto"`; one of `auto`, `keywordSearch`, `categoryBrowse`, `brandBrowse`, `productDetail`, `storeLocations`, `taxonomyBrowse`, `categoryTree`, `aislesSearch`, `productReviews`, `productSummaries`, `autocomplete`, `findsPosts`, `circleMembership`, `itemDetail`, `threeDimensional`, `productQuestions`, `weeklyAds` | Choose what to collect, or use Auto to select a mode from the target you fill. Product URLs and TCINs select details, TCIN lists select summaries, and category, brand or keyword fields select their matching listings. Choose Product questions and answers or Weekly ad promotions explicitly. |
| `maxResults` | Max results per input | integer | default `70`; 1–200 | Maximum rows for each user input (for example, each TCIN in tcins; scalar modes have one input). The default is 70. Larger values are collected in parts of 70. All row types share each input's allowance, and the run stops at your maximum total charge. Free Apify plan: 200 rows per run and 10 runs. |
| `zip` | ZIP | string | — | US ZIP for location-sensitive price and stock, defaulting to 52404. In priced product modes, a changed ZIP with the default store attempts a nearby-store lookup; if it fails, the default store can remain. |
| `storeId` | Store ID | string | — | Physical Target store identifier for price and stock, defaulting to 1771. Use a real store number, not the online-only store 3991. If you change ZIP while retaining this default, priced product modes attempt to select a nearby store. |
| `storeIds` | Store IDs | array | — | Additional Target store identifiers for availability context. Enter identifiers as strings. |
| `fulfillmentType` | Fulfillment filter | string | default `"any"`; one of `any`, `pickup`, `same_day`, `shipping`, `shop_in_store` | Filter eligible listings by pickup, same-day delivery, shipping or in-store shopping. Any leaves this filter unset. |
| `sortBy` | Sort | string | default `"relevance"`; one of `relevance`, `Featured`, `PriceLow`, `PriceHigh`, `RatingHigh`, `bestselling`, `newest` | Choose relevance, featured products, price, rating, best sellers or newest products for listing modes. |
| `facets` | Facets | array | — | Target filter option IDs from listing filters, such as d_deals:sale. Leave empty when no extra filter is needed. |
| `preselectTcin` | Preselect child TCIN | string | — | Child variant item number to select when reading product details. |
| `expandFacets` | Expand facets | boolean | default `false` | Also search available delivery-channel and deal filters. All delivered rows share the same per-input allowance. |
| `expandVariants` | Expand variants | boolean | default `true` | Include available child variant details and prices. Use Emit variants as rows to request separately billed variant rows. |
| `includeVariantRows` | Emit variants as rows | boolean | default `false` | Opt in to one separately billed row per child variant. Variant rows share the same ZIP and resolved pricing-store context as their parent. |
| `maxPages` | Max pages | integer | default `3`; 1–25 | Legacy page setting retained for compatibility. Collection may continue beyond this value to fill the per-input row allowance; use Max results per input to limit delivery. |
| `taxonomyDepth` | Taxonomy depth | integer | default `2`; 1–4 | How many category levels to explore in Category tree mode, from 1 to 4. |
| `enrichDetails` | Add product details | boolean | default `true` | Add available product-page fields to listing rows, up to Enrich limit. Enabled by default. |
| `enrichLimit` | Enrich limit | integer | default `1`; 0–20 | Maximum listing rows to enrich with product-page details, from 0 to 20. Zero disables this enrichment. |
| `includeFulfillment` | Include fulfillment | boolean | default `true` | Include available pickup, delivery and shipping details on supported product rows. Enabled by default. |
| `maxReviews` | Max reviews | integer | default `20`; 0–200 | Maximum review rows requested in Product reviews mode, also limited by Max results per input. Zero uses the default of 20; up to 200. |
| `reviewSortBy` | Review sort | string | default `"most_recent"`; one of `most_recent`, `highest_rating`, `lowest_rating`, `helpfulness_desc` | Order of review rows in Product reviews mode. |
| `reviewRatingFilter` | Review star filter | string | — | Only return reviews with these star ratings in Product reviews mode, such as rating_5 or rating_1,rating_2. Leave empty for all ratings. |
| `verifiedOnly` | Verified purchases only | boolean | default `false` | Only return reviews marked as verified purchases in Product reviews mode. |
| `hasOnlyPhotos` | Reviews with photos only | boolean | default `false` | Only return reviews that include photos in Product reviews mode. |
| `fiatsLimit` | Nearby stores to check | integer | default `20`; 1–20 | Maximum nearby stores checked for pickup and in-store availability on product rows, from 1 to 20. |
| `fiatsRadius` | Nearby store radius (miles) | integer | default `50`; 1–50 | Search radius in miles around the ZIP for nearby store availability, from 1 to 50. |
| `workerBaseUrl` | Developer testing override | string | — | Leave empty. Used only by the developer for testing. |
| `cursor` | Continue from cursor | string | — | Continue a run that stopped at its time limit or was aborted gracefully: paste RUN_SUMMARY.nextCursor from that run and keep the rest of the input the same. A cursor works once and is valid for 6 hours. Usually leave empty. |

### Example input

**Example input**

```json
{
  "keyword": "paper towels",
  "maxResults": 3
}
```

**Example input**

```json
{
  "mode": "categoryBrowse",
  "categoryId": "5xtg6",
  "maxResults": 3
}
```

**Example input**

```json
{
  "mode": "brandBrowse",
  "brandSlug": "apple",
  "maxResults": 3
}
```

## Output fields

| Field | Type | Title | Description |
|---|---|---|---|
| `rowType` | string |  | Row type: product, store, category, review, question, promotion, suggestion, post or asset. |
| `id` | string |  | Identifier of the entity in this row, such as a TCIN, store ID, category ID or review ID. |
| `source` | string \| null |  | Source site of the row, usually target. |
| `acquisitionEndpoint` | string \| null |  | Target endpoint the row was read from, such as list_item_detail_v1 for item details. |
| `mode` | string \| null |  | Mode that produced the row, such as keywordSearch or productReviews. |
| `capturedAt` | string \| null |  | Time the row was collected, as an ISO 8601 timestamp. |
| `scrapedAt` | string \| null |  | Collection time copied from the source response, as an ISO 8601 timestamp. |
| `url` | string \| null |  | Target.com page for the entity in this row. |
| `productUrl` | string \| null |  | Target.com product page link. |
| `title` | string \| null |  | Product, post or promotion title. |
| `name` | string \| null |  | Store, category or brand name. |
| `warnings` | array \| null |  | Notes about missing or partial data for this row. |
| `tcin` | string \| null |  | Target item number (TCIN) of the product. |
| `requestedTcin` | string \| null |  | TCIN you entered, when it differs from the returned item. |
| `selectedTcin` | string \| null |  | Child variant TCIN that was selected for price and stock. |
| `parentTcin` | string \| null |  | Parent item TCIN when the row is a variant. |
| `brand` | string \| null |  | Brand name. |
| `brandId` | string \| null |  | Target brand identifier. |
| `dpci` | string \| null |  | Target department, class and item code (DPCI). |
| `primaryBarcode` | string \| null |  | Primary product barcode, such as a UPC. |
| `itemType` | string \| null |  | Target item type name. |
| `relationshipType` | string \| null |  | Item relationship, such as a variation parent or child. |
| `bulletDescriptions` | array \| null |  | Product highlight bullets, at most 50 values. |
| `image` | string \| null |  | Main product image link. |
| `images` | array \| null |  | Additional image links, at most 50 values. |
| `breadcrumbs` | array \| null |  | Category path shown on the product page. |
| `children` | array \| null |  | Available child variants with their TCINs, attributes and prices, at most 50 values. |
| `childrenTotal` | integer \| null |  | Number of child variants before the 50-value cap. |
| `sponsored` | boolean \| null |  | True when the listing is a sponsored placement. |
| `isVariant` | boolean \| null |  | True when the row is a separately billed child variant row. |
| `identityNote` | string \| null |  | Explains how the returned item relates to the requested TCIN. |
| `appliedFacets` | array \| null |  | Target filter values applied to the listing request. |
| `storePositions` | array \| null |  | Aisle and shelf positions in the pricing store, when available. |
| `storeId` | string \| null |  | Target store used for price and stock, or the store in a store row. |
| `zip` | string \| null |  | US ZIP code used for location context. |
| `price` | number \| string \| null |  | Current price in USD. |
| `regPrice` | number \| string \| null |  | Regular price in USD. |
| `msrp` | number \| string \| null |  | Manufacturer suggested retail price in USD, when shown. |
| `formattedPrice` | string \| null |  | Price text as shown on Target.com, such as $4.99 or See price in cart. |
| `priceType` | string \| null |  | Target price type, such as reg, sale or clearance. |
| `comparisonPrice` | number \| string \| null |  | Reference price Target shows for comparison. |
| `comparisonPriceType` | string \| null |  | Label of the comparison price, such as reg or msrp. |
| `saveDollar` | number \| string \| null |  | Savings amount in USD compared with the reference price. |
| `savePercent` | number \| string \| null |  | Savings percentage compared with the reference price. |
| `isPriceRange` | boolean \| null |  | True when the price is a range across variants. |
| `priceMin` | number \| string \| null |  | Lowest price of a price range. |
| `priceMax` | number \| string \| null |  | Highest price of a price range. |
| `priceLocationId` | string \| null |  | Store ID that Target used to price the item. |
| `priceVisible` | boolean \| null |  | True when the price is shown publicly. |
| `priceHidden` | boolean \| null |  | True when Target hides the price until checkout. |
| `currency` | string \| null |  | Price currency, USD. |
| `fulfillment` | object \| null |  | Pickup, same-day delivery and shipping availability, including scheduledDeliveryAvailability when shown. |
| `inventory` | object \| array \| null |  | Stock status and available quantity for the pricing store, when shown. |
| `storeOptions` | array \| null |  | Pickup and in-store availability for nearby stores. |
| `rating` | number \| string \| null |  | Average rating, or the individual rating in a review row. |
| `ratingCount` | integer \| string \| null |  | Number of ratings. |
| `reviewCount` | integer \| string \| null |  | Number of reviews. |
| `textReviewCount` | integer \| null |  | Number of reviews that include written text. |
| `questionCount` | integer \| null |  | Number of customer questions. |
| `reviewId` | string \| null |  | Review identifier. |
| `reviewedTcin` | string \| null |  | TCIN of the item the review was written for. |
| `externalId` | string \| null |  | Review identifier from the original review source. |
| `channel` | string \| null |  | Channel where the review was submitted. |
| `text` | string \| null |  | Review or question text. |
| `author` | string \| null |  | Display name of the author. |
| `authorExternalId` | string \| null |  | Public author identifier from the review source. |
| `isVerified` | boolean \| null |  | True for a verified purchase review. |
| `isRecommended` | boolean \| null |  | True when the reviewer recommends the product. |
| `isSyndicated` | boolean \| null |  | True when the review was shared from another site. |
| `isIncentivized` | boolean \| null |  | True when the reviewer received an incentive. |
| `isRatingsOnly` | boolean \| null |  | True when the review has a rating but no text. |
| `status` | string \| null |  | Publication status of the review or question. |
| `sourceClient` | string \| null |  | Client name reported by the review source. |
| `badges` | object \| array \| null |  | Review badges, such as verified purchaser. |
| `badgesOrder` | array \| null |  | Display order of the review badges. |
| `secondaryRatings` | object \| array \| null |  | Extra ratings such as quality or value. |
| `secondaryRatingsOrder` | array \| null |  | Display order of the secondary ratings. |
| `photos` | array \| null |  | Photo links attached to the review, at most 50 values. |
| `videos` | array \| null |  | Video links attached to the review, at most 50 values. |
| `feedbackHelpful` | integer \| null |  | Number of helpful votes. |
| `feedbackUnhelpful` | integer \| null |  | Number of unhelpful votes. |
| `feedbackInappropriate` | integer \| null |  | Number of inappropriate reports. |
| `clientResponseCount` | integer \| null |  | Number of brand or retailer responses. |
| `clientResponses` | array \| null |  | Brand or retailer responses to the review. |
| `tags` | array \| null |  | Review tags, such as pros and cons. |
| `submittedAt` | string \| null |  | Time the review or question was submitted. |
| `modifiedAt` | string \| null |  | Time the review or question was last changed. |
| `summaryOnly` | boolean \| null |  | True for a ratings summary row rather than a single review. |
| `statisticsRatingAverage` | number \| null |  | Average star rating across all ratings. |
| `statisticsRatingCount` | integer \| null |  | Total number of ratings, including ratings without text. |
| `statisticsReviewCount` | integer \| null |  | Total number of written reviews. |
| `reviewsTotalResults` | integer \| null |  | Number of reviews matching your review filters. |
| `statisticsQuestionCount` | integer \| null |  | Total number of customer questions. |
| `statisticsRecommendedCount` | integer \| null |  | Number of reviewers who recommend the product. |
| `statisticsNotRecommendedCount` | integer \| null |  | Number of reviewers who do not recommend the product. |
| `statisticsRecommendedPercentage` | number \| null |  | Share of reviewers who recommend the product, in percent. |
| `statisticsPositivePercentage` | number \| null |  | Share of positive ratings, in percent. |
| `statisticsReviewsWithImagesCount` | integer \| null |  | Number of reviews with photos. |
| `statisticsReviewsWithVideosCount` | integer \| null |  | Number of reviews with videos. |
| `statisticsIncentivizedCount` | integer \| null |  | Number of incentivized reviews. |
| `statisticsRatingDistribution` | object \| array \| null |  | Number of ratings for each star value from 1 to 5. |
| `statisticsSecondaryAverages` | object \| array \| null |  | Average secondary ratings, such as quality or value. |
| `questionId` | string \| null |  | Customer question identifier. |
| `tcins` | array \| null |  | TCINs the question applies to. |
| `answerCount` | integer \| null |  | Number of answers to the question. |
| `hasBrandExpertAnswer` | boolean \| null |  | True when an official brand expert answered. |
| `answers` | array \| null |  | Answers with text, author, date, votes and brand expert flag, at most 50 values. |
| `totalResults` | integer \| null |  | Total number of questions available for the product. |
| `promotionId` | string \| null |  | Weekly ad promotion identifier. |
| `code` | string \| null |  | Weekly ad code. |
| `promotionType` | string \| null |  | Promotion type, such as weekly ad or catalog. |
| `catalog` | boolean \| string \| object \| null |  | Whether the promotion is a catalog, or catalog metadata when shown. |
| `promotionStartDate` | string \| null |  | First day the promotion is published. |
| `promotionEndDate` | string \| null |  | Last day the promotion is published. |
| `saleStartDate` | string \| null |  | First day of the sale prices. |
| `saleEndDate` | string \| null |  | Last day of the sale prices. |
| `daysToSave` | integer \| string \| null |  | Days left in the sale, when shown. |
| `coverImage` | string \| null |  | Cover image link of the weekly ad. |
| `scrubbedCoverImage` | string \| null |  | Cover image link without overlay text. |
| `imageAltText` | string \| null |  | Alternative text of the cover image. |
| `sneakPeek` | boolean \| null |  | True for an upcoming weekly ad preview. |
| `displayOrder` | integer \| null |  | Display order of the promotion. |
| `phone` | string \| null |  | Main store phone number. |
| `mainVoicePhoneNumber` | string \| null |  | Main voice phone number of the store. |
| `phones` | array \| null |  | All store phone numbers with their types. |
| `operatingHours` | array \| object \| null |  | Store opening hours by day. |
| `timezone` | string \| null |  | Store time zone. |
| `address` | string \| object \| null |  | Store street address. |
| `city` | string \| null |  | Store city. |
| `state` | string \| null |  | Store state code. |
| `latitude` | number \| null |  | Store latitude. |
| `longitude` | number \| null |  | Store longitude. |
| `queryZip` | string \| null |  | ZIP code used to find the store. |
| `requestedStoreId` | string \| null |  | Store ID you entered, when it differs from the returned store. |
| `seedPool` | boolean \| string \| null |  | Marks a store row added from the built-in list of reference stores. |
| `categoryId` | string \| null |  | Target category identifier, without the N- prefix. |
| `parentCategoryId` | string \| null |  | Parent category identifier. |
| `depth` | integer \| null |  | Level of the category in the tree, starting at 1. |
| `parentName` | string \| null |  | Parent category name. |
| `slug` | string \| null |  | Category path text used in the page link. |
| `deepLink` | string \| null |  | Category page link. |
| `visibility` | array \| string \| boolean \| null |  | Surfaces where the category is shown to shoppers, for example WEB and APP. |
| `sourceKind` | string \| null |  | Which category listing the row came from. |
| `rank` | integer \| null |  | Position of the suggestion or post in the list. |
| `term` | string \| null |  | Suggested search phrase. |
| `kind` | string \| null |  | Suggestion kind, such as related_search or completion. |
| `keyword` | string \| null |  | Keyword you entered. |
| `caption` | string \| null |  | TargetStyle post caption. |
| `image_url` | string \| null |  | TargetStyle post image link. |
| `total_results` | integer \| null |  | Total number of results reported for the request. |
| `reg_retail` | number \| string \| null |  | Regular price used for Circle pricing, in USD. |
| `current_retail` | number \| string \| null |  | Current public price used for Circle pricing, in USD. |
| `member_price` | number \| string \| null |  | Explicit Target Circle member price, when Target shows one publicly. |
| `member_discount` | number \| string \| null |  | Difference between the current price and the Circle member price. |
| `promotions` | array \| null |  | Public promotions on the item. |
| `has_circle_offer` | boolean \| null |  | True when a public Circle offer applies to the item. |
| `anonymousMemberPricingUnavailable` | boolean \| null |  | True when member-only prices are not shown without signing in. |
| `modelUrl` | string \| null |  | 3D model file link. |

## Sample preview

All 2 rows of the free sample, one column per line; personal contact columns removed and emails masked. [Full sample CSV](https://shop.opendata.best/samples/target-price-list.csv)

| Column | Row 1 | Row 2 |
|---|---|---|
| `title` | Ceramic pour-over kettle 1.0L | Banneton proofing basket 9 inch |
| `storeId` | 10481234 | 20489901 |
| `tcin` | 93597901 | 90539802 |
| `dpci` | example | example |
| `url` | https://www.target.com/ip/10481234 | https://www.target.com/ip/20489901 |
| `productUrl` | https://www.target.com/ip/10481234 | https://www.target.com/ip/20489901 |
| `price` | 29.99 | 18.50 |
| `currency` | USD | USD |
| `brand` | Northwind Home | Example Bakery Lab |
| `rating` | 4.6 | 4.4 |

Prices reflect the store matched to the ZIP code at collection time; stock levels are not included.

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
Use the OpenData MCP server to collect Target Products data. Request: Product to search for: air fryer. Return up to 20 rows (one row per entity) as a table with these columns: title, storeId, tcin, dpci, url, productUrl, price, currency, brand, rating. Tell me how many rows were delivered and what they cost before showing them.
```

**Prompt to analyse the CSV**

```text
I attached a CSV export of Target Products (10 columns, one row per entity). Compare current and regular prices to find markdowns. Sort by review count to compare the amount of buyer feedback. Filter by brand to compare products from the same maker. Use only the values in the file and point out empty columns instead of guessing. Note: Prices reflect the store matched to the ZIP code at collection time; stock levels are not included.
```

## n8n, Clay and Make

All three run `lentic_clockss/target-scraper` with your Apify token; cap spending with `maxTotalChargeUsd`.

**Apify API**

```bash
curl -X POST "https://api.apify.com/v2/acts/lentic_clockss~target-scraper/run-sync-get-dataset-items?maxTotalChargeUsd=1" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"keyword": "paper towels", "maxResults": 3}'
```

**n8n**: Apify node ([integration docs](https://docs.apify.com/platform/integrations/n8n)) → *Run an Actor and get dataset* → Actor `lentic_clockss/target-scraper` → paste the example input. Or the [n8n-nodes-opendata-actors](https://github.com/kaneliu120/n8n-nodes-opendata-actors) community node with *Max Total Charge (USD)* (`maxTotalChargeUsd`, default $1).

**Clay**: *Run Apify Actor* ([Clay × Apify](https://www.clay.com/integrations/data-provider/apify)); replace the `{{…}}` placeholder with a column reference.

```json
{
  "actorId": "lentic_clockss/target-scraper",
  "input": {
    "keyword": "{{Keyword}}",
    "maxResults": 3
  }
}
```

**Make**: Apify *Run an Actor* ([integration docs](https://docs.apify.com/platform/integrations/make)) with *Run synchronously* → *Get Dataset Items* (`defaultDatasetId`) → Google Sheets / CRM.

## Pricing, billing and limits

- One delivered row = one billable unit on every channel. A confirmed empty result, an input error, a source failure or a timeout creates no billable rows.
- OpenData Shop: first 1,000 rows $5.00 per 1,000, additional rows $3.00 per 1,000, $1.00 minimum. Missing rows are credited to your account balance automatically ([refund policy](https://shop.opendata.best/pages/refund)).
- MCP gateway: $0.005 per delivered row (prepaid OpenData balance).

### How much does it cost to scrape Target?

The Actor uses pay-per-event pricing. At the default **512 MB**, one start event costs **$0.005**. Start-event quantity scales with allocated memory: one event per GB, minimum one. Platform usage is included in these prices.

| Apify plan | Start event | Price per row | Price per 1,000 rows |
| --- | --- | --- | --- |
| Free | $0.005 | $0.003 | $3.00 |
| Starter | $0.005 | $0.003 | $3.00 |
| Scale | $0.005 | $0.0026 | $2.60 |
| Business | $0.005 | $0.0022 | $2.20 |
| Platinum | $0.005 | $0.002 | $2.00 |
| Diamond | $0.005 | $0.0016 | $1.60 |

Each run charges one start event plus one event per delivered row. Collection stops at the row allowance (`maxResults`) or the cost cap (`maxTotalChargeUsd`).

`maxResults` applies to each input, defaults to 70 and accepts up to 200; larger allowances are collected in parts of 70, and all row types share that allowance.

Free Apify plan runs are capped at 200 rows, with a limit of 10 runs of this Actor.

Example: one keyword delivering 50 rows on the Free plan at 512 MB costs `50 × $0.003 + $0.005 = $0.155`.

### Limitations

- Each order covers one keyword search on Target.com, not category or brand-page browsing.
- A US ZIP code selects the nearest store for pricing; leaving it empty uses 52404 in Cedar Rapids, Iowa.
- RedCard rates, private loyalty offers, internal business records, staff contacts and purchases are excluded.
- You can order 1 to 70,000 rows, with prices reflecting collection time.

- No checkout, purchases, private registries or private account data.
- Target does not expose a public historical price feed; track changes by scheduling periodic runs and comparing snapshots.
- Public runs do not show signed-in Circle 360 member-only discount prices.
- `storeId` must be a physical store; the online-only store `3991` is not accepted for store pricing.
- `weeklyAds` returns promotion schedules and covers, not the individual deal items inside each ad.
- Seller comparisons are outside this Actor's documented scope.
- Not every product has reviews, fulfillment details, explicit Circle prices or a 3D model.
- Attribute lists are capped at 50 values; companion fields such as `childrenTotal` report their pre-cap length.
- `maxPages` is not a strict delivery ceiling; use `maxResults` and the cost cap.
- Source changes, unavailable products and access failures can reduce or prevent delivery.
- A plain (not graceful) abort stops the run immediately and delivers nothing.

## FAQ

**What information is in the Target price list file?**

Each row describes a product with its name, brand, picture and product links. You can compare current and regular prices to find markdowns and use ratings and review counts to assess feedback. Target’s item numbers help match products across files, while the store reference identifies the location used for pricing.

**Can I search Target by keyword and US ZIP code?**

Yes. A search keyword is required, for example air fryer, and a US ZIP code is optional: prices are read for the Target store nearest to it. On the form you can also choose the Order of results: Best match, Featured, Price: low to high, Price: high to low, Highest rated, Best selling or Newest. If you leave the ZIP code empty, 52404 (Cedar Rapids, Iowa) is used.

**Does the Target file include RedCard prices?**

No. It covers public Target catalog products only, without RedCard cardholder rates, private loyalty promotions or back-office data. Prices are those shown at collection time for the store matched to the ZIP code, and store stock levels are not in the file. Private phone numbers and manager emails are never collected. You can order from 1 to 70,000 rows.

**How do I compare ratings and reviews for one product type on Target?**

Order one keyword, for example air fryer, then sort by rating and review count to see which models are rated highest and by how many buyers. The brand lets you group the models by maker, and current price next to regular price shows which ones were marked down at collection time.

**How long does a Target price file take?**

Target products shown in search results are collected after payment; most orders arrive within 24–48 hours and every order within 72 hours. Prices reflect that moment and, where you gave one, that ZIP code. If fewer products match than you paid for, the amount for the missing rows is credited to your account balance automatically, and the file is downloaded from the order page.

**Is it legal to scrape Target?**

This Actor collects public data. You are responsible for complying with Target's terms and applicable data-protection laws. Processing personal data requires a lawful basis; public availability alone is not permission for every use.

**Why did my run end as ABORTED?**

Runs no longer pause as ABORTED when the timeout is too short; they end SUCCEEDED with partial results, as described above. ABORTED means the run was aborted. Use Abort gracefully to keep the rows collected so far and get a cursor.

**How many results can I get?**

Request 1–200 rows per input with maxResults ; several TCINs can produce a larger total on paid plans, subject to available data and your cost cap.

**Why are some fields empty?**

Target does not show every field for every product or store. A parent item can show a price range; try a child TCIN or preselectTcin .

**Can I get every review?**

productReviews returns up to 200 review rows per product ( maxReviews ); the statistics fields report the full totals even when fewer rows are delivered.

**Can I track price changes over time?**

Target does not publish a historical price feed; schedule periodic runs and compare snapshots by tcin and price .

**Does this cover other countries?**

No. Coverage is Target.com US retail data in USD; ZIP and store fields only adjust US location context.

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
- [Temu products | price and sold](temu-com.md)
- [TikTok Shop Products | Global Prices, Sales & Shops](tiktok-shop-com.md)
- [Walmart Product Cards | Price, Brand & Seller](walmart-com.md)
- [Watsons Products | PH HK TW TH Prices & Brands](watsons-com.md)

_Generated 2026-11-30 from the live shop catalog, the Actor schemas and README, and the channel configs. Every link returned HTTP 200 when generated._
