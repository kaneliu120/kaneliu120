# Foodpanda Restaurants | Cuisines, Ratings & Vendor Codes

**Foodpanda 餐厅｜菜系、评分与商户代码**

Food delivery / 外卖 · Source: foodpanda.sg · Full web page: [https://kaneliu120.github.io/datasets/foodpanda-com/](https://kaneliu120.github.io/datasets/foodpanda-com/)

A spreadsheet of Foodpanda restaurants in Asian cities such as Hong Kong, Taipei, Singapore or Manila. Compare cuisines and customer feedback, with restaurant references to spot the same place across files.

| | |
|---|---|
| Coverage | Foodpanda restaurants, menus, shops and reviews across 10 Asia-Pacific markets including Singapore, Hong Kong, Malaysia and Taiwan, one row per entity. |
| Collection modes | Auto (infer from the fields you fill) (`auto`), Cuisine in a city (`cuisine`), One restaurant (menu) (`restaurant`), All restaurants in a city (`city`), Shops / pandamart in a city (`shops`), Discover cities (`discoverCities`), Discover cuisines in a city (`discoverCuisines`), Chain (name filter) (`chain`), Start URLs (`startUrls`), Restaurant reviews (`reviews`) |
| Markets (10) | Singapore, Hong Kong, Malaysia, Taiwan, Philippines, Pakistan, Bangladesh, Cambodia, Myanmar, Laos |
| Row contract | 1 row = 1 entity. Each row is one public Foodpanda restaurant in your chosen city. |
| Output fields | 147 documented; free sample has 66 columns, collected 2026-11-26 |
| Order size | 1–100,000 rows per shop order (default 200) |

## Where to get it

| Channel | Link |
|---|---|
| OpenData Shop | [Order as CSV or Excel (English product page)](https://shop.opendata.best/products/foodpanda-menus) |
| OpenData Shop | [中文商品页](https://shop.opendata.best/products/foodpanda-menus?lang=zh) |
| Free sample | [Online sample preview](https://shop.opendata.best/samples/foodpanda-menus) |
| Free sample | [Download the sample CSV (no login)](https://shop.opendata.best/samples/foodpanda-menus.csv) |
| Claude | [Connect Claude to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-claude) |
| Gemini | [Connect Gemini CLI to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-gemini) |
| MCP gateway | [OpenAPI description of this source's MCP tool](https://ai.opendata.best/s/foodpanda-com/openapi.json) |
| Apify Store | [Apify Actor foodpanda-scraper](https://apify.com/lentic_clockss/foodpanda-scraper) |
| x402 (USDC on Base) | [OpenAPI description, pay per row without an account](https://x402.opendata.best/s/foodpanda-com/openapi.json) |
| RapidAPI | [RapidAPI listing (Food Delivery Data team)](https://rapidapi.com/opendata-best-food-delivery-data/api/foodpanda-asia-restaurants-and-menus) |
| API.market | [API.market listing](https://api.market/store/opendata-best/foodpanda-restaurants) |
| APIHub.io gateway | [OpenAPI 3.0 description of the APIHub.io gateway](https://ah-foodpanda-com.opendata.best/s/foodpanda-com/openapi.json) |
| n8n | [n8n-nodes-opendata-actors (OpenData Catalog node, source foodpanda-com)](https://www.npmjs.com/package/n8n-nodes-opendata-actors) |
| Wiki | [Encyclopedia article for this Actor / Worker](https://kaneliu120.github.io/wiki/actors/foodpanda-com/) |
| Wiki | [Directory of all public Apify Actors and Workers](https://kaneliu120.github.io/wiki/apify-actors/) |
| Hugging Face | [Sample CSV on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/samples/foodpanda-menus.csv) |
| Hugging Face | [Product documentation on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/products/foodpanda-com.md) |
| Web page | [https://kaneliu120.github.io/datasets/foodpanda-com/](https://kaneliu120.github.io/datasets/foodpanda-com/) |

MCP endpoint for this source: `https://ai.opendata.best/s/foodpanda-com/mcp` · all sources: `https://ai.opendata.best/mcp` (MCP clients only).

API.market native MCP endpoint: `https://api.market/api/mcp/opendata-best/foodpanda-restaurants` (API.market key required).

x402 pay-per-call endpoint: `https://x402.opendata.best/s/foodpanda-com/v1/search` (402 quote, USDC on Base).

## Overview

You get a file with one row per restaurant, read from public Foodpanda restaurant listings.

You can compare restaurant names, chains and cuisines, with photos, restaurant reference numbers and links. You can compare ratings and review counts, order minimums and delivery fees, plus delivery and pickup availability. You get addresses, map positions and public business details such as legal names and registration numbers.

The 10 country sites are Singapore, Hong Kong, Malaysia, Taiwan, Philippines, Pakistan, Bangladesh, Cambodia, Myanmar and Laos.

### What the file contains

- **Restaurants and food.** You can compare restaurant names, chains and cuisines, with photos, restaurant reference numbers and links.
- **Reviews and delivery.** You can compare ratings and review counts, order minimums and delivery fees, plus delivery and pickup availability.
- **Locations and businesses.** You get addresses, map positions and public business details such as legal names and registration numbers.

### What does Foodpanda Scraper do?

Foodpanda Scraper collects public listing, restaurant and review data from Foodpanda country sites. Supported market codes are `sg` (Singapore), `hk` (Hong Kong), `my` (Malaysia), `tw` (Taiwan), `ph` (Philippines), `pk` (Pakistan), `bd` (Bangladesh), `kh` (Cambodia), `mm` (Myanmar) and `la` (Laos). Availability varies by market and page.

- **Listings:** `cuisine`, `city`, `chain` and `shops` select restaurants or shops.
- **Restaurant details:** `restaurant` selects one restaurant; menu-item rows require `includeMenuItems: true`.
- **Reviews:** `reviews` returns written reviews, or one rating-summary row when only star ratings are available.
- **Discovery:** `discoverCities` and `discoverCuisines` return reusable slugs.
- **Several URLs:** `startUrls` accepts several Foodpanda page links.
- **Optional menus:** `includeMenuItems` and `enrichMenus` are off by default. Each menu-item row is billed like a restaurant row and shares its input's row limit.

### What data can you extract from Foodpanda?

Fields depend on the row type and what Foodpanda exposes. Rows include `rowType`, `id`, `market` and `scrapedAt`. Identifiers should be interpreted with their market and row type. Examples below illustrate the format, not a current restaurant offer.

#### Restaurant rows (`restaurant`)

| Field | Description | Example |
| --- | --- | --- |
| `vendorCode` | Restaurant identifier | `fqow` |
| `title` | Restaurant name | `Example Pizza` |
| `url` | Restaurant page | `https://www.foodpanda.sg/restaurant/fqow/example` |
| `rating` | Published rating, when present | `4.5` |
| `ratingCount` | Number of ratings | `120` |
| `restaurantCity` | City name or slug | `singapore` |
| `chainName` | Chain name, when available | `Example Pizza` |
| `minimumOrderAmount` | Published minimum order amount | `10` |
| `minimumDeliveryFee` | Published minimum delivery fee | `2.5` |
| `restaurantAddress` | Public restaurant address when available | `Example restaurant address` |
| `openingHours` | Published opening hours | `[{"day": "Monday", ...}]` |
| `currency` | Market currency code | `SGD` |
| `discountsInfo` | Active discounts shown on the page | `[]` |
| `priceRange` | Published price level | `$$` |
| `foodCharacteristics` | Dietary and food labels | `[]` |
| `menuItemCount` | Menu items found on the page | `48` |
| `menuPriceMin` / `menuPriceMax` | Lowest and highest menu price | `3.5` / `24.9` |

`paymentTypes` and `website` are left empty when Foodpanda does not provide them.

#### Menu-item rows (`menuItem`)

| Field | Description | Example |
| --- | --- | --- |
| `productId` | Menu product identifier | `product-123` |
| `name` | Product name | `Margherita Pizza` |
| `categoryName` | Menu category | `Pizza` |
| `price` | Listed price; interpret in the market's currency | `12.9` |
| `discountedPrice` | Discounted product price when shown | `10.9` |
| `productVariations` | Available product options | `[]` |
| `toppings` | Available topping details | `[]` |
| `restaurantId` | Parent restaurant identifier | `fqow` |
| `restaurantName` | Parent restaurant name | `Example Pizza` |

#### Review rows (`review`)

| Field | Description | Example |
| --- | --- | --- |
| `reviewId` | Review identifier | `review-123` |
| `text` | Written review | `The order arrived warm.` |
| `rating` | Overall review rating | `5` |
| `createdAt` | Published date when supplied | `2026-10-01T12:00:00Z` |
| `vendorCode` | Reviewed restaurant | `fqow` |

#### Rating-summary rows (`reviewSummary`)

| Field | Description | Example |
| --- | --- | --- |
| `rating` | Restaurant rating | `4.5` |
| `ratingCount` | Total star ratings | `120` |
| `writtenReviewCount` | Written reviews in this fallback | `0` |
| `ratingsDistribution` | Counts by star rating | `{"5": 80, "4": 40}` |

#### City rows (`city`)

| Field | Description | Example |
| --- | --- | --- |
| `citySlug` | Value for a city input | `singapore` |
| `name` | Displayed city name | `Singapore` |
| `url` | City page | `https://www.foodpanda.sg/city/singapore/` |

#### Cuisine rows (`cuisine`)

| Field | Description | Example |
| --- | --- | --- |
| `cuisineSlug` | Value for a cuisine input | `pizza` |
| `citySlug` | Associated city | `singapore` |
| `name` | Displayed cuisine name | `Pizza` |

#### Shop listings

Shop listings can use `rowType: "restaurant"`; do not identify shops from the row type alone.

| Field | Description | Example |
| --- | --- | --- |
| `verticalKind` | Shop classification | `shops` |
| `shopVertical` | Available shop category | `grocery` |
| `vendorCode` | Shop identifier | `abcd` |
| `sku` | Product SKU on `/shop/` pages | `SKU-123` |
| `originalPrice` | Price before discount | `5.9` |
| `isAvailable` | Whether the product can be ordered now | `true` |

### How to scrape Foodpanda

1. Open Foodpanda Scraper in Apify Console.
2. Choose `market` and fill your target fields.
3. Set `maxResults` to 3 for a first run.
4. Click **Start** and wait for the run to finish.
5. Open the dataset and download rows or read them through the API.

An empty input uses the form's Singapore pizza example, capped at 3 rows. This is a billed example run, not a promise of free data. With `mode: "auto"`, filled fields select the mode: `startUrls`, restaurant URL or vendor code, chain name, city plus cuisine, then city alone.

#### Cuisine

Fill `citySlug` and `cuisineSlug`. Copy slugs from Foodpanda links rather than translating them yourself.

#### Restaurant

Fill `restaurantUrl` or `vendorCode`, with `vendorSlug` when known. Enable `includeMenuItems` for separate product rows; the restaurant row also uses one row of the limit.

#### City

Fill only `citySlug` to select city listings automatically. Remove an unwanted cuisine value left in the form.

#### Shops

Choose `mode: "shops"` and fill `citySlug` for shops or pandamart listings. Coverage depends on the selected market.

#### Discover cities

Choose `mode: "discoverCities"`. No target field is required; returned `citySlug` values can be reused.

#### Discover cuisines

Choose `mode: "discoverCuisines"` and optionally a city. Otherwise the Actor uses the market's sample city.

#### Chain

Fill `chainName`. A partial name is accepted. Set city and cuisine explicitly to control the search; omitted values use the market's sample city and `pizza`.

#### Start URLs

Fill `startUrls` with Foodpanda restaurant, city or cuisine links. Each link is a separate input. Other modes do not use this list.

#### Reviews

Choose `mode: "reviews"` explicitly with a restaurant URL or vendor code. A restaurant target alone does not select reviews.

### What you can do with it

- Filter by cuisine to compare similar restaurants.
- Compare ratings alongside the number of reviews.
- Count restaurant reference numbers to spot restaurants appearing in several cuisine files.

### Why use this Foodpanda scraper?

- **Row-based billing:** apart from the start fee, pay for delivered rows, not pages attempted.
- **Partial delivery:** a run that reaches its timeout delivers the rows collected so far and gives you a cursor to continue.
- **Useful relationships:** menu-item rows carry parent restaurant identifiers and details when available.
- **No invented source values:** unavailable ratings, prices and addresses remain missing or empty.
- **Several inputs:** collect multiple page links through `startUrls`.
- **No proxy setup:** you do not need to set up proxies.

## 中文说明

每条是所选城市的一家 Foodpanda 公开餐厅。选择“Foodpanda 国家”，填写“城市（按 Foodpanda 网址写法）”，还可添加“菜系”来缩小范围。

你会得到一份文件，每条对应一家餐厅，内容来自 Foodpanda 公开餐厅列表。

你可以比较餐厅名称、连锁品牌和菜系，并查看照片、餐厅编号和链接。还可比较评分、评价数、最低下单要求和配送费，以及是否提供配送和自取。文件包含地址、地图位置，以及法定名称和登记编号等公开商家详情。

10 个国家站为新加坡、中国香港、马来西亚、中国台湾、菲律宾、巴基斯坦、孟加拉国、柬埔寨、缅甸和老挝。

- **餐厅与菜系**：你可以比较餐厅名称、连锁品牌和菜系，并查看照片、餐厅编号和链接。
- **评价与配送**：你可以比较评分、评价数、最低下单要求和配送费，以及是否提供配送和自取。
- **地点与商家**：你会得到地址、地图位置，以及法定名称和登记编号等公开商家详情。

**用法**

- 按菜系筛选，比较相似餐厅。
- 结合评价数量一起比较评分。
- 统计餐厅编号，找出在多个菜系文件中出现的同一家餐厅。

**限制**

- 城市必须属于所选国家站；Foodpanda 泰国站已关闭，Foodora 是另一个平台。
- 不含逐道菜的菜单、菜品价格和 pandamart 商店，也不支持从餐厅链接开始查询。
- 不含骑手个人详情和后台销售数字，也不代你订餐。
- 可选择 1 至 100,000 条；匹配餐厅较少时，收到的条数也较少。

## Input parameters

All 21 parameters of the Apify Actor `lentic_clockss/foodpanda-scraper` (from its input schema).

| Parameter | Title | Type | Default / allowed | What it does |
|---|---|---|---|---|
| `mode` | Mode | string | default `"auto"`; one of `auto`, `cuisine`, `restaurant`, `city`, `shops`, `discoverCities`, `discoverCuisines`, `chain`, `startUrls`, `reviews` | Leave on Auto: the Actor picks the mode from the fields you fill (start URLs, restaurant URL or vendor code, chain name, city + cuisine, or city). Discover cities / Discover cuisines run only when chosen here. |
| `market` | Market | string | default `"sg"`; one of `sg`, `hk`, `my`, `tw`, `ph`, `pk`, `bd`, `kh`, `mm`, `la` | Foodpanda country market |
| `startUrls` | Start URLs | array | — | Foodpanda page links (restaurant, city or cuisine pages). Each link is its own input with its own row limit. Used only in Start URLs mode (Auto picks it when you fill this). |
| `restaurantUrl` | Restaurant URL | string | — | Full Foodpanda restaurant or shop page link. Select Restaurant reviews for reviews, or enable Include menu items for separate menu-item rows in restaurant mode. |
| `vendorCode` | Vendor code | string | — | Restaurant code: the short id after /restaurant/ in a Foodpanda link, e.g. fqow. Use instead of a restaurant URL. |
| `vendorSlug` | Vendor slug | string | — | Optional restaurant name part of the link (after the code). Only used with a vendor code. |
| `chainName` | Chain name filter | string | — | Chain name or part of a name, such as Pizza Hut. Uses the selected city and cuisine; omitted values use the market's sample city and pizza. |
| `citySlug` | City slug | string | — | City slug as in the Foodpanda city page link, e.g. singapore, hong-kong, kuala-lumpur, taichung-city, manila. With a cuisine slug: that cuisine in the city; alone: all restaurants in the city. |
| `cuisineSlug` | Cuisine slug | string | — | Cuisine slug, e.g. pizza, sushi, burger. Needs a city slug. |
| `maxResults` | Max results per input | integer | default `70`; 1–500 | Most rows for each cuisine, city, restaurant, review profile, chain, or start URL. Default 70; larger numbers are collected in parts of 70. Restaurants, menu items, reviews, and discovery rows count together. The whole run stops at your maximum total charge. Free Apify plan: up to 200 rows per run and 10 runs of this Actor. |
| `includeMenuItems` | Include menu items | boolean | default `false` | Deliver each menu item as a separate rowType=menuItem row. Restaurant and menu-item rows share maxResults and are billed at the same per-row price. |
| `maxMenuItemsPerRestaurant` | Max menu items per restaurant | integer | default `20`; 0–200 | Maximum menu-item rows from each restaurant. Set 0 to omit menu items; these rows still share the maxResults limit. |
| `includeToppings` | Include topping identifiers | boolean | default `true` | Retain available topping identifiers on menu variations when menu items are included. |
| `enrichMenus` | Include menus from listings | boolean | default `false` | Request menus for listing restaurants when Include menu items is also enabled. Max restaurants to enrich limits how many listing restaurants can supply menu items. |
| `maxEnrich` | Max restaurants to enrich | integer | default `5`; 0–50 | Maximum listing restaurants to enrich when menu collection is enabled. |
| `loadMoreRounds` | Additional listing rounds | integer | default `0`; 0–20 | Additional listing expansion rounds for cuisine, chain or shop searches. More rounds can find additional rows but do not raise maxResults. |
| `lang` | Language path prefix | string | default `""` | Optional page-language path prefix. Leave empty unless needed; forcing /en/ can fail in Hong Kong. |
| `locale` | Locale (alias of market) | string | — | Compatibility alias for the market code. Prefer Market for new inputs. |
| `cursor` | Continue from cursor | string | — | Paste RUN_SUMMARY.nextCursor from an earlier run that stopped at its time limit to continue with the same target and settings. The site's own continuation object is pasted as JSON text. Leave empty for a new request. |
| `proxyCountry` | Advanced country setting | string | — | Leave empty unless support asks you to set a country code. The Actor selects a country for the chosen market. |
| `workerBaseUrl` | Developer test setting | string | — | Leave empty. Used only by the developer for testing. |

### Example input

**Example input**

```json
{
  "citySlug": "singapore",
  "cuisineSlug": "pizza",
  "maxResults": 3
}
```

**Example input**

```json
{
  "mode": "cuisine",
  "market": "sg",
  "citySlug": "singapore",
  "cuisineSlug": "pizza",
  "maxResults": 3
}
```

**Example input**

```json
{
  "mode": "restaurant",
  "market": "sg",
  "vendorCode": "fqow",
  "includeMenuItems": true,
  "maxResults": 5
}
```

## Output fields

| Field | Type | Title | Description |
|---|---|---|---|
| `rowType` | string \| null |  |  |
| `itemType` | string \| null |  |  |
| `source` | string \| null |  |  |
| `market` | string \| null |  |  |
| `vendorCode` | string \| null |  |  |
| `code` | string \| null |  |  |
| `id` | string \| number \| integer \| null |  |  |
| `title` | string \| null |  |  |
| `name` | string \| null |  |  |
| `url` | string \| null |  |  |
| `slug` | string \| null |  |  |
| `rating` | string \| number \| null |  |  |
| `categoryName` | string \| null |  |  |
| `productId` | string \| number \| integer \| null |  |  |
| `price` | string \| number \| integer \| null |  |  |
| `restaurantId` | string \| number \| integer \| null |  |  |
| `restaurantName` | string \| null |  |  |
| `restaurantUrl` | string \| null |  |  |
| `restaurantCity` | string \| null |  |  |
| `restaurantAddress` | string \| object \| null |  |  |
| `streetAddress` | string \| null |  |  |
| `addressLocality` | string \| null |  |  |
| `postalCode` | string \| null |  |  |
| `chain` | string \| object \| null |  |  |
| `chainName` | string \| null |  |  |
| `chainCode` | string \| null |  |  |
| `chainUrlKey` | string \| null |  |  |
| `chainMainVendorCode` | string \| null |  |  |
| `customerPhone` | string \| null |  |  |
| `phone` | string \| null |  |  |
| `vendorLegalInformation` | object \| null |  |  |
| `legalName` | string \| null |  |  |
| `tradeRegisterNumber` | string \| null |  |  |
| `ncrToken` | string \| null |  |  |
| `distance` | number \| null |  |  |
| `budget` | number \| integer \| null |  |  |
| `sponsored` | boolean \| string \| number \| null |  |  |
| `tags` | array \| null |  |  |
| `ratingFlags` | object \| array \| null |  |  |
| `deliveryFeeType` | string \| null |  |  |
| `serviceFeeType` | string \| null |  |  |
| `vendorVertical` | string \| null |  |  |
| `verticalSegment` | string \| null |  |  |
| `verticalParent` | string \| null |  |  |
| `verticalKind` | string \| null |  |  |
| `shopVertical` | string \| null |  |  |
| `webPath` | string \| null |  |  |
| `timeZone` | string \| null |  |  |
| `isSuperVendor` | boolean \| string \| null |  |  |
| `productVariations` | array \| null |  |  |
| `priceAttributes` | object \| null |  |  |
| `discountedPrice` | string \| number \| null |  |  |
| `variationId` | string \| number \| integer \| null |  |  |
| `isDefault` | boolean \| null |  |  |
| `isLowest` | boolean \| null |  |  |
| `hasToppings` | boolean \| null |  |  |
| `hasChoiceGroups` | boolean \| null |  |  |
| `toppingIds` | array \| null |  |  |
| `toppings` | array \| null |  |  |
| `choiceGroups` | array \| null |  |  |
| `graphqlWarnings` | array \| null |  |  |
| `cuisineMatch` | string \| null |  |  |
| `scrapedAt` | string \| null |  |  |
| `ratingCount` | number \| null |  |  |
| `minimumOrderAmount` | string \| number \| null |  |  |
| `minimumDeliveryFee` | string \| number \| null |  |  |
| `cuisines` | array \| null |  |  |
| `latitude` | number \| null |  |  |
| `longitude` | number \| null |  |  |
| `heroImage` | string \| null |  |  |
| `logo` | string \| null |  |  |
| `imageUrl` | string \| null |  |  |
| `citySlug` | string \| null |  |  |
| `cuisineSlug` | string \| null |  |  |
| `reviewId` | string \| number \| integer \| null |  |  |
| `text` | string \| null |  |  |
| `createdAt` | string \| null |  |  |
| `ratingsDistribution` | object \| array \| null |  |  |
| `writtenReviewCount` | number \| null |  |  |
| `uuid` | string \| null |  |  |
| `dynamicPricing` | object \| null |  |  |
| `characteristics` | object \| array \| null |  |  |
| `timeEstimations` | object \| null |  |  |
| `address` | string \| object \| null |  |  |
| `discountsInfo` | object \| array \| null |  |  |
| `deals` | object \| array \| null |  |  |
| `hasDiscounts` | boolean \| null |  |  |
| `openingHours` | object \| array \| null |  |  |
| `currency` | string \| null |  |  |
| `country` | string \| null |  |  |
| `addressLine2` | string \| null |  |  |
| `description` | string \| null |  |  |
| `foodCharacteristics` | object \| array \| null |  |  |
| `reviewWithCommentCount` | number \| null |  |  |
| `priceRange` | string \| number \| null |  |  |
| `menuItemCount` | number \| null |  |  |
| `menuPriceMin` | string \| number \| null |  |  |
| `menuPriceMax` | string \| number \| null |  |  |
| `minimumDeliveryTime` | string \| number \| null |  |  |
| `minimumPickupTime` | string \| number \| null |  |  |
| `isPromoted` | boolean \| null |  |  |
| `isNew` | boolean \| null |  |  |
| `isPremium` | boolean \| null |  |  |
| `isPreorderEnabled` | boolean \| null |  |  |
| `paymentTypes` | array \| null |  |  |
| `website` | string \| null |  |  |
| `sku` | string \| null |  |  |
| `globalCatalogID` | string \| null |  |  |
| `originalPrice` | string \| number \| null |  |  |
| `isAvailable` | boolean \| null |  |  |
| `containerPrice` | string \| number \| null |  |  |
| `attributes` | object \| array \| null |  |  |
| `stockAmount` | string \| number \| null |  |  |
| `city` | string \| object \| null |  |  |
| `cuisineKeys` | array \| null |  |  |
| `deliveryDurationRange` | object \| array \| null |  |  |
| `deliveryFee` | object \| string \| number \| null |  |  |
| `enrichedFrom` | string \| null |  |  |
| `etaMinutes` | object \| string \| number \| null |  |  |
| `isDeliveryEnabled` | boolean \| null |  |  |
| `isPickupEnabled` | boolean \| null |  |  |
| `matchedChain` | string \| object \| boolean \| null |  |  |
| `position` | number \| null |  |  |
| `reviewNumber` | number \| null |  |  |
| `review_number` | number \| null |  |  |
| `serviceFee` | object \| string \| number \| null |  |  |
| `dietaryAttributes` | object \| array \| null |  |  |
| `filePath` | string \| null |  |  |
| `isBundle` | boolean \| null |  |  |
| `isCustomizable` | boolean \| null |  |  |
| `isSoldOut` | boolean \| null |  |  |
| `productCode` | string \| number \| integer \| null |  |  |
| `vendorId` | string \| number \| integer \| null |  |  |
| `vendorName` | string \| null |  |  |
| `vendorUrl` | string \| null |  |  |
| `commentPrettyDate` | object \| string \| null |  |  |
| `isAnonymous` | boolean \| null |  |  |
| `likeCount` | number \| null |  |  |
| `ratings` | object \| array \| null |  |  |
| `ratingsUpdatedAt` | string \| null |  |  |
| `replies` | array \| null |  |  |
| `reviewerId` | string \| number \| integer \| null |  |  |
| `reviewerName` | string \| null |  |  |
| `topicRatings` | object \| array \| null |  |  |
| `type` | string \| null |  |  |
| `updatedAt` | string \| null |  |  |
| `vendorSlug` | string \| null |  |  |

## Sample preview

All 3 rows of the free sample, one column per line; personal contact columns removed and emails masked. [Full sample CSV](https://shop.opendata.best/samples/foodpanda-menus.csv)

| Column | Row 1 | Row 2 | Row 3 |
|---|---|---|---|
| `itemType` | restaurant | restaurant | restaurant |
| `code` | t8mn | m26w | bp6u |
| `vendorCode` | t8mn | m26w | bp6u |
| `id` | t8mn | m26w | bp6u |
| `slug` | pizza-dfrance-upper-serangoon-shopping-centre-islandwide | yeast-side-sourdough-pizza-and-sandwich-kap-mall-islandwide | da-paolo-pizza-bar-holland-v-islandwide |
| `name` | Pizza D'France (Upper Serangoon Shopping Centre) - Islandwide | Yeast Side - Sourdough Pizza & Sandwich (KAP Mall) - Islandwide | Da Paolo Pizza Bar (Holland V) - Islandwide |
| `title` | Pizza D'France (Upper Serangoon Shopping Centre) - Islandwide | Yeast Side - Sourdough Pizza & Sandwich (KAP Mall) - Islandwide | Da Paolo Pizza Bar (Holland V) - Islandwide |
| `url` | https://www.foodpanda.sg/restaurant/t8mn/pizza-dfrance-upper-serangoon-shopping… | https://www.foodpanda.sg/restaurant/m26w/yeast-side-sourdough-pizza-and-sandwic… | https://www.foodpanda.sg/restaurant/bp6u/da-paolo-pizza-bar-holland-v-islandwide |
| `market` | sg | sg | sg |
| `city` | Singapore | Singapore | Singapore |
| `chain` | {"code":"cw7qw","name":"Pizza De France","main_vendor_code":"v1yg","url_key":"p… | {"code":"ck9tj","name":"Yeast Side - Sourdough Pizza & Sandwich","main_vendor_c… | {"code":"cb9by","name":" Da Paolo Pizza Bar","main_vendor_code":"v5bb","url_key… |
| `chainName` | Pizza De France | Yeast Side - Sourdough Pizza & Sandwich | Da Paolo Pizza Bar |
| `chainCode` | cw7qw | ck9tj | cb9by |
| `chainUrlKey` | pizza-de-france | yeast-side-sourdough-pizza-and-sandwich | da-paolo-pizza-bar |
| `chainMainVendorCode` | v1yg | u5zk | v5bb |
| `latitude` | 1.3539662 | 1.3370574 | 1.3106006 |
| `longitude` | 103.878818 | 103.7790657 | 103.79589386 |
| `rating` | 4.9 | 5 | 5 |
| `review_number` | 33 | 47 | 52 |
| `ratingCount` | 33 | 47 | 52 |
| `cuisines` | [{"id":37,"name":"Pizza","url_key":"pizza","main":true},{"id":115,"name":"Weste… | [{"id":33,"name":"Italian","url_key":"italian","main":false},{"id":69,"name":"M… | [{"id":33,"name":"Italian","url_key":"italian","main":false},{"id":69,"name":"M… |
| `minimumOrderAmount` | 16 | 16 | 16 |
| `minimumDeliveryFee` | 4.3 | 4.3 | 4.3 |
| `isDeliveryEnabled` | true | true | true |
| `isPickupEnabled` | false | false | false |
| `heroImage` | https://images.deliveryhero.io/image/fd-sg/LH/t8mn-listing.jpg | https://foodpanda.dhmedia.io/image/fd-sg/LH/m26w-listing.jpg | https://images.deliveryhero.io/image/fd-sg/LH/bp6u-listing.jpg |
| `logo` |  | https://images.deliveryhero.io/image/fd-sg/sg-logos/m26w-logo.jpg |  |
| `vendorLegalInformation` | {"legal_name":"De Classic World Pte Ltd","trade_register_number":"201633971Z"} | {"legal_name":"KAPKIA PTE. LTD.","trade_register_number":"202022597C"} | {"legal_name":"DA PAOLO PIZZA BAR PTE. LTD.","trade_register_number":"200402569… |
| `legalName` | De Classic World Pte Ltd | KAPKIA PTE. LTD. | DA PAOLO PIZZA BAR PTE. LTD. |
| `tradeRegisterNumber` | 201633971Z | 202022597C | 200402569M |
| `distance` | 6.564 | 4.827 | 5.325 |
| `budget` | 3 | 3 | 3 |
| `tags` | [{"code":"VOUCHER","text":"50% off: newpanda","label_metadata":{"voucher":{"cod… | [{"code":"VOUCHER","text":"50% off: newpanda","label_metadata":{"voucher":{"cod… | [{"code":"VOUCHER","text":"50% off: newpanda","label_metadata":{"voucher":{"cod… |
| `deliveryFeeType` | amount | amount | amount |
| `vendorVertical` | restaurants | restaurants | restaurants |
| `verticalSegment` | restaurants | restaurants | restaurants |
| `verticalParent` | Restaurant | Restaurant | Restaurant |
| `webPath` | https://foodpanda.sg/restaurant/t8mn/pizza-dfrance-upper-serangoon-shopping-cen… | https://foodpanda.sg/restaurant/m26w/yeast-side-sourdough-pizza-and-sandwich-ka… | https://foodpanda.sg/restaurant/bp6u/da-paolo-pizza-bar-holland-v-islandwide |
| `cuisineMatch` | exact | exact | exact |
| `currency` | SGD | SGD | SGD |
| `country` | SG | SG | SG |
| `timeZone` | Asia/Singapore | Asia/Singapore | Asia/Singapore |
| `foodCharacteristics` | [{"id":338,"name":"Islandwide","is_halal":false,"is_vegetarian":false}] |  | [{"id":338,"name":"Islandwide","is_halal":false,"is_vegetarian":false}] |
| `reviewWithCommentCount` | 0 | 0 | 0 |
| `priceRange` | $$$ | $$$ | $$$ |
| `discountsInfo` | [{"id":"8061450589981001_179275735300","value":50}] | [{"id":"8061450589981001_179275735300","value":50}] | [{"id":"8061450589981001_179275735300","value":50}] |
| `hasDiscounts` | true | true | true |
| `minimumDeliveryTime` | 30 | 30 | 30 |
| `minimumPickupTime` | 15 | 15 | 15 |
| `isPromoted` | false | false | false |
| `isNew` | false | false | false |
| `isPremium` | false | false | false |
| `isPreorderEnabled` | true | true | true |
| `source` | fdapi_vendors | fdapi_vendors | fdapi_vendors |
| `streetAddress` | 01-08, Blk 756 Upper Serangoon Road, Upper Serangoon Shopping Centre, Kovan, Ho… | 9 King Albert Park #01-09, KAP Mall, Singapore 598332 | 118 Holland Ave, #01-06, Raffles Holland V |
| `addressLocality` | Singapore | Singapore | Singapore |
| `address` | 01-08, Blk 756 Upper Serangoon Road, Upper Serangoon Shopping Centre, Kovan, Ho… | 9 King Albert Park #01-09, KAP Mall, Singapore 598332 | 118 Holland Ave, #01-06, Raffles Holland V |
| `postalCode` | 534626 | 598332 | 278997 |
| `scrapedAt` | 2026-11-26T00:06:11Z | 2026-11-26T00:06:11Z | 2026-11-26T00:06:11Z |
| `rowType` | restaurant | restaurant | restaurant |
| `restaurantId` | t8mn | m26w | bp6u |
| `restaurantName` | Pizza D'France (Upper Serangoon Shopping Centre) - Islandwide | Yeast Side - Sourdough Pizza & Sandwich (KAP Mall) - Islandwide | Da Paolo Pizza Bar (Holland V) - Islandwide |
| `restaurantUrl` | https://www.foodpanda.sg/restaurant/t8mn/pizza-dfrance-upper-serangoon-shopping… | https://www.foodpanda.sg/restaurant/m26w/yeast-side-sourdough-pizza-and-sandwic… | https://www.foodpanda.sg/restaurant/bp6u/da-paolo-pizza-bar-holland-v-islandwide |
| `restaurantCity` | Singapore | Singapore | Singapore |
| `restaurantAddress` | 01-08, Blk 756 Upper Serangoon Road, Upper Serangoon Shopping Centre, Kovan, Ho… | 9 King Albert Park #01-09, KAP Mall, Singapore 598332 | 118 Holland Ave, #01-06, Raffles Holland V |
| `addressCheck` | {"status":"ok","precision":"postal","countryCode":"SG","distanceKm":0.05,"refer… | {"status":"ok","precision":"address","countryCode":"SG","distanceKm":0.04,"refe… | {"status":"ok","precision":"postal","countryCode":"SG","distanceKm":0.02,"refer… |

Public restaurant phone numbers are hidden in the sample but can appear in your file if Foodpanda publishes them.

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
Use the OpenData MCP server to collect Foodpanda Restaurants data. Request: Foodpanda country: Singapore; City as written in the Foodpanda address: singapore; Cuisine: pizza. Return up to 20 rows (one row per entity) as a table with these columns: itemType, code, vendorCode, id, slug, name, title, url, market, city. Tell me how many rows were delivered and what they cost before showing them.
```

**Prompt to analyse the CSV**

```text
I attached a CSV export of Foodpanda Restaurants (66 columns, one row per entity). Filter by cuisine to compare similar restaurants. Compare ratings alongside the number of reviews. Count restaurant reference numbers to spot restaurants appearing in several cuisine files. Use only the values in the file and point out empty columns instead of guessing. Note: Public restaurant phone numbers are hidden in the sample but can appear in your file if Foodpanda publishes them.
```

## n8n, Clay and Make

All three run `lentic_clockss/foodpanda-scraper` with your Apify token; cap spending with `maxTotalChargeUsd`.

**Apify API**

```bash
curl -X POST "https://api.apify.com/v2/acts/lentic_clockss~foodpanda-scraper/run-sync-get-dataset-items?maxTotalChargeUsd=1" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"citySlug": "singapore", "cuisineSlug": "pizza", "maxResults": 3}'
```

**n8n**: Apify node ([integration docs](https://docs.apify.com/platform/integrations/n8n)) → *Run an Actor and get dataset* → Actor `lentic_clockss/foodpanda-scraper` → paste the example input. Or the [n8n-nodes-opendata-actors](https://github.com/kaneliu120/n8n-nodes-opendata-actors) community node with *Max Total Charge (USD)* (`maxTotalChargeUsd`, default $1).

**Clay**: *Run Apify Actor* ([Clay × Apify](https://www.clay.com/integrations/data-provider/apify)); replace the `{{…}}` placeholder with a column reference.

```json
{
  "actorId": "lentic_clockss/foodpanda-scraper",
  "input": {
    "citySlug": "singapore",
    "cuisineSlug": "pizza",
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
- MCP gateway: $0.005 per delivered row (prepaid OpenData balance).
- x402: $0.003 per delivered row in USDC on Base.

### How much does it cost to scrape Foodpanda?

The Actor uses pay-per-event pricing. At the default 512 MB memory, one start costs $0.005 on every plan. Start events are counted per GB of allocated memory, with a minimum of one event. Platform usage is included in these prices.

| Apify plan | Start at 512 MB | Price per row | Price per 1,000 rows |
| --- | --- | --- | --- |
| Free | $0.005 | $0.003 | $3.00 |
| Starter | $0.005 | $0.003 | $3.00 |
| Scale | $0.005 | $0.0026 | $2.60 |
| Business | $0.005 | $0.0022 | $2.20 |
| Platinum | $0.005 | $0.002 | $2.00 |
| Diamond | $0.005 | $0.0016 | $1.60 |

`maxResults` applies per input, defaults to 70 and accepts up to 500. Larger requests are collected in parts of 70. Restaurant, menu-item, review and discovery rows share the limit, rather than receiving separate allowances.

Free-plan runs are capped at 200 rows, with 10 runs of this Actor. The whole run is bounded by **Maximum cost per run** (`maxTotalChargeUsd` in the API). A reached free quota is reported as `RUN_SUMMARY.status: "FREE_TIER_LIMIT"`, even if the run ends successfully.

Example: one input delivering 3 rows at 512 MB costs `3 × $0.003 + $0.005 = $0.014` on the Free plan. Three menu-item rows cost the same as three restaurant rows; the restaurant row itself also counts if delivered.

- The Apify Free plan includes **$5.00** in monthly usage credit (about **1,666 rows** at `$0.003` per row across Free-plan runs capped at 200 rows per run).

### Limitations

- The city must belong to the chosen country site; Thailand is closed on Foodpanda, and Foodora is a separate platform.
- Dish-by-dish menus, dish prices, pandamart stores and starting from restaurant links are not included.
- Rider personal details, back-office sales figures and food orders on your behalf are excluded.
- You can request 1 to 100,000 rows; fewer arrive if fewer restaurants match.

- No orders, checkout, payments or private account data.
- No guarantee of every restaurant, historical review or menu item in a market.
- Shops and pandamart availability varies; a listed mode does not guarantee rows for every city.
- Keep `lang` empty unless needed; a forced `/en/` path can fail in Hong Kong. Taiwan city and cuisine slugs may use local spellings.
- A plain (not graceful) abort stops the run immediately and delivers nothing.
- Prices and availability are snapshots, not checkout quotes. Optional menu collection can fail while restaurant rows remain available.

## FAQ

**What information is in the Foodpanda restaurants file?**

Each row describes one restaurant, with its name, cuisines, photos and links. You can compare ratings, review counts, order minimums and delivery fees. Restaurant reference numbers help you spot the same restaurant across files. Addresses and public business details can include a phone number, legal name and registration number. Dish menus and dish prices are not included. The sample on this page shows the exact column names.

**How do I pick the country, city and cuisine for a Foodpanda order?**

Choose the Foodpanda country, for example Hong Kong or Singapore, and type the City as written in the Foodpanda address, such as hong-kong from foodpanda.hk/city/hong-kong; both are required. Add a Cuisine such as pizza if you want one kind of restaurant, or leave it empty for all cuisines. Each row is one restaurant; restaurant links and full menus are not part of this form.

**Which Foodpanda countries are covered, and is pandamart included?**

The file covers public Foodpanda restaurant pages in Asia, including Hong Kong, Taiwan, Singapore, the Philippines and Malaysia. Only restaurants are included; pandamart grocery stores are not part of this product. Rider data and back-office sales figures are never collected; rows can include the restaurant's public phone number, legal name and trade register number where Foodpanda shows them. You can order 1 to 100,000 rows.

**How do I compare Taipei restaurants by cuisine on Foodpanda?**

Choose Taiwan, enter the city as written in Taipei's Foodpanda address and add one Cuisine per order, then compare ratings and the number of restaurants across the files. The restaurant reference number lets you count restaurants per file and spot the same restaurant in several cuisines. A Hong Kong order without a cuisine gives restaurants of all cuisines in one file.

**When will my Foodpanda restaurants file be ready?**

Foodpanda restaurants are collected after you pay and show what the site lists at that time. Most files come within 24–48 hours of payment; delivery is guaranteed within 72 hours. If fewer restaurants match than you paid for, the amount for the missing rows is credited to your account balance automatically.

**Is it legal to scrape Foodpanda?**

Public availability is not blanket permission. You are responsible for Foodpanda's terms and applicable data-protection law. Processing personal data requires a lawful basis.

**Why did my run end as ABORTED?**

Runs no longer pause as ABORTED when the timeout is too short; they end SUCCEEDED with partial results, as described above. ABORTED means the run was aborted. Use Abort gracefully to keep the rows collected so far and get a cursor.

**How many results can I get?**

Request 1–500 rows per input, subject to availability and your charge limit. The Free plan allows up to 200 rows per run and 10 runs of this Actor.

**Why are some fields empty?**

Foodpanda does not expose every field on every page. Listing rows may have less detail than restaurant rows. Missing fields do not prove that a restaurant lacks that information.

**Is this an official Foodpanda API?**

No. This scraper is not affiliated with Foodpanda or Delivery Hero.

**Can I collect menus and toppings?**

Yes. Enable includeMenuItems ; for listing modes also enable enrichMenus . Keep includeToppings enabled to retain available topping identifiers. Menu items consume the same limit as restaurant rows.

**What if a restaurant has no written reviews?**

If star ratings exist, review mode can return one reviewSummary row instead. No ratings can produce vendorHasNoRatings ; verify the vendor code.

## Related food delivery sources

- [Deliveroo Restaurants & Menus | Dishes, Prices & Markets](deliveroo-com.md)
- [DoorDash Restaurants | Ratings, Price Ranges & Delivery Fees](doordash-com.md)
- [Foodora Restaurants | Cuisines, Ratings & Delivery Fees](foodora-com.md)
- [GrabFood Restaurants & GrabMart Shops | Ratings & Fees](grab-com.md)
- [iFood Brazil Restaurants | Names, Merchant IDs & Links](ifood-com-br.md)
- [PedidosYa Restaurants | Ratings, Delivery Prices & Markets](pedidosya-com.md)
- [Rappi Stores | Ratings, Delivery Costs & Delivery Times](rappi-com.md)
- [Talabat Restaurants & Menus | Dishes, Prices & Area IDs](talabat-com.md)
- [Uber Eats Stores | Ratings, Price Levels & Delivery Times](ubereats-com.md)
- [Wolt Restaurants & Venues | Ratings, Price Range & Fees](wolt-com.md)

_Generated 2026-11-30 from the live shop catalog, the Actor schemas and README, and the channel configs. Every link returned HTTP 200 when generated._
