# DoorDash Restaurants | Ratings, Price Ranges & Delivery Fees

**DoorDash 餐厅｜评分、价格区间与配送费**

Food delivery / 外卖 · Source: doordash.com · Full web page: [https://kaneliu120.github.io/datasets/doordash-com/](https://kaneliu120.github.io/datasets/doordash-com/)

A spreadsheet of DoorDash restaurants for a US or Canadian city, with address, price range, rating, cuisines and delivery fee.

| | |
|---|---|
| Coverage | DoorDash restaurant listings, store details, menus, reviews and retail products across the US, Canada, Australia and New Zealand, one row per entity. |
| Collection modes | Auto (infer from the fields you fill) (`auto`), City restaurants (citySlug) (`city`), Cuisine in a city (citySlug + cuisineSlug) (`cuisine`), Category in a city (citySlug + categorySlug) (`category`), Catering in a city (citySlug) (`catering`), One store and its menu (storeUrl or storeId) (`store`), Convenience / grocery store (storeUrl or storeId) (`convenience`), Stores near an address (address or citySlug) (`nearMe`), Store search (query) (`search`), Sitemap discovery (`sitemap`), Discover city pages (`discoverCities`), Discover cuisine pages (`discoverCuisines`), Discover dish pages (`discoverDishes`), Discover product pages (`discoverProducts`), DoorDash URLs (startUrls) (`startUrls`), Store reviews (storeUrl, storeId or startUrls) (`reviews`) |
| Markets (4) | United States, Canada, Australia, New Zealand |
| Row contract | 1 row = 1 entity. Each row is one public DoorDash restaurant, with ratings and delivery details to compare. |
| Output fields | 172 documented; free sample has 10 columns |
| Order size | 1–100,000 rows per shop order (default 200) |

## Where to get it

| Channel | Link |
|---|---|
| OpenData Shop | [Order as CSV or Excel (English product page)](https://shop.opendata.best/products/doordash-menus) |
| OpenData Shop | [中文商品页](https://shop.opendata.best/products/doordash-menus?lang=zh) |
| Free sample | [Online sample preview](https://shop.opendata.best/samples/doordash-menus) |
| Free sample | [Download the sample CSV (no login)](https://shop.opendata.best/samples/doordash-menus.csv) |
| Claude | [Connect Claude to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-claude) |
| Gemini | [Connect Gemini CLI to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-gemini) |
| MCP gateway | [OpenAPI description of this source's MCP tool](https://ai.opendata.best/s/doordash-com/openapi.json) |
| Apify Store | [Apify Actor doordash-scraper](https://apify.com/lentic_clockss/doordash-scraper) |
| x402 (USDC on Base) | [OpenAPI description, pay per row without an account](https://x402.opendata.best/s/doordash-com/openapi.json) |
| RapidAPI | [RapidAPI listing (Food Delivery Data team)](https://rapidapi.com/opendata-best-food-delivery-data/api/doordash-restaurants-menus-and-stores) |
| API.market | [API.market listing](https://api.market/store/opendata-best/doordash-restaurants) |
| APIHub.io gateway | [OpenAPI 3.0 description of the APIHub.io gateway](https://ah-doordash-com.opendata.best/s/doordash-com/openapi.json) |
| n8n | [n8n-nodes-opendata-actors (OpenData Catalog node, source doordash-com)](https://www.npmjs.com/package/n8n-nodes-opendata-actors) |
| Wiki | [Encyclopedia article for this Actor / Worker](https://kaneliu120.github.io/wiki/actors/doordash-com/) |
| Wiki | [Directory of all public Apify Actors and Workers](https://kaneliu120.github.io/wiki/apify-actors/) |
| Hugging Face | [Sample CSV on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/samples/doordash-menus.csv) |
| Hugging Face | [Product documentation on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/products/doordash-com.md) |
| Web page | [https://kaneliu120.github.io/datasets/doordash-com/](https://kaneliu120.github.io/datasets/doordash-com/) |

MCP endpoint for this source: `https://ai.opendata.best/s/doordash-com/mcp` · all sources: `https://ai.opendata.best/mcp` (MCP clients only).

API.market native MCP endpoint: `https://api.market/api/mcp/opendata-best/doordash-restaurants` (API.market key required).

x402 pay-per-call endpoint: `https://x402.opendata.best/s/doordash-com/v1/search` (402 quote, USDC on Base).

## Overview

You get a file with one row per restaurant, read from public DoorDash pages for your chosen city. You can compare the restaurants serving the delivery point used for your search.

You can see restaurant names, cuisines and locations, with images and store links. Star ratings and the number of ratings help you compare feedback. Price ranges show how expensive a restaurant is. Delivery fees and estimated delivery times reflect the address or postal code you entered, or a point in the city if you left it empty.

The file covers public restaurants in the United States and Canada.

### What the file contains

- **Restaurants and locations.** You get restaurant names, cuisines, addresses and map positions, with images and store links.
- **Ratings and prices.** You can compare star ratings, the number of ratings and restaurant price ranges.
- **Delivery costs and times.** You get delivery fees and estimated delivery times for the address or point in the city used for the search.

### What does DoorDash Scraper do?

DoorDash Scraper collects public restaurant and retail information from DoorDash. It is unofficial and not affiliated with DoorDash.

- **Listings:** choose a city, cuisine, category, keyword or delivery location. `enrichDetails` adds full store details to listing results.
- **Store details:** supply a store URL or ID; convenience stores use a separate mode.
- **Store reviews:** `reviews` mode returns written reviews; `includeReviews` adds them to other store runs.
- **Menus:** `includeMenuItems` adds item rows, `includeAllMenus` reads every menu (such as breakfast and dinner) and `includeItemOptions` adds option groups.
- **Retail catalogs:** in `convenience` mode, `includeRetailProducts` returns products from the store's categories.
- **Discovery:** list cities across the United States, Canada, Australia and New Zealand, or collect cuisine, dish and product rows.

Every optional row type is off by default. Store, menu-item, review and retail-product rows cost the same and share each input's row limit.

### What data can you extract from DoorDash?

Fields depend on the mode and what DoorDash shows. Empty contact fields do not mean a store has no phone or email.

#### Store rows

| Field | Description | Example |
| --- | --- | --- |
| `rowType` | Entity represented. | `store` |
| `id` | Stable row identifier. | `1234567` |
| `name` | Store name. | `Example Restaurant` |
| `url` | Store link. | `https://www.doordash.com/store/1234567/` |
| `cuisines` | Cuisine labels. | `["American"]` |
| `aggregateRating.ratingValue` | Store rating. | `4.7` |
| `aggregateRating.ratingCount` | Rating count; rounded counts stay text. | `"1k+"` |
| `starsDistribution` | Ratings per star level. | `{"5":820}` |
| `deliveryFee` | Displayed delivery fee. | `$1.99` |
| `deliveryFeeIsSurging` | Fee raised due to demand. | `false` |
| `pickupFeeDisplay` | Displayed pickup fee. | `$0` |
| `asapMinutes` | Delivery estimate in minutes. | `25` |
| `asapStatus` | Immediate-delivery status. | `available` |
| `distanceFromConsumer` | Distance from the searched address. | `2.4 mi` |
| `storeHours` | Opening hours. | `{"display":"10:00 AM–9:00 PM"}` |
| `featuredItems` | Featured or popular items. | `[{"name":"Club"}]` |
| `photoCountText` | Displayed photo count. | `120+ photos` |
| `additionalImages` | Extra store image links. | `["…/s.jpg"]` |
| `menus` | Menus offered by the store. | `[{"name":"Lunch"}]` |
| `recentReviews` | Recent reviews shown on the page. | `[{"numStars":5}]` |
| `address.addressLocality` | Store city. | `Houston` |
| `phones` / `emails` | Public contact entries. | `[]` |
| `leadAbsences` | Reasons contact fields are empty. | `{}` |
| `scrapedAt` | Collection timestamp. | `2026-10-24T00:00:00+00:00` |

Fees and estimates depend on location. Listing rows carry fewer fields unless `enrichDetails` is on.

#### Menu-item rows

| Field | Description | Example |
| --- | --- | --- |
| `rowType` | Separately billed menu item. | `menuItem` |
| `name` | Item name. | `Grilled Chicken Sandwich` |
| `price` | Price text. | `$12.50` |
| `priceValue` | Numeric price, when available. | `12.5` |
| `section` | Menu section. | `Sandwiches` |
| `menuName` | Menu name, with `includeAllMenus`. | `Lunch` |
| `optionGroups` | Option groups, with `includeItemOptions`. | `[{"name":"Side"}]` |
| `storeId` | Parent store identifier. | `1234567` |

`priceValue` may be absent even when `price` is present; do not infer currency from a dollar sign alone.

#### Review rows

| Field | Description | Example |
| --- | --- | --- |
| `rowType` | Separately billed review. | `review` |
| `reviewUuid` | Review identifier. | `a1b2c3d4` |
| `numStars` | Stars given. | `5` |
| `reviewText` | Review text. | `Fast and hot.` |
| `reviewedAt` | Review date. | `2026-11-02` |
| `reviewerDisplayName` | Public reviewer name. | `Sam K.` |
| `experience` | Order type reviewed. | `delivery` |
| `storeId` | Parent store identifier. | `1234567` |

#### Retail product rows

| Field | Description | Example |
| --- | --- | --- |
| `rowType` | Separately billed product. | `retailProduct` |
| `productId` | Product identifier. | `987654321` |
| `name` | Product name. | `Sparkling Water` |
| `categoryName` | Store category. | `Beverages` |
| `priceAmount` | Numeric price. | `6.49` |
| `isOutOfStock` | Out of stock. | `false` |
| `storeId` | Parent store identifier. | `1234567` |

#### City, cuisine, dish and product rows

Discovery rows carry `rowType` (`city`, `cuisine`, `dish` or `product`), `id`, `url` and `country`. Dish and product discovery return item rows linked to their store; check `rowType` before combining exports.

### How to scrape DoorDash

1. Open DoorDash Scraper in Apify Console.
2. Fill a target, such as `citySlug`, and select its `country`.
3. Set `maxResults` to 3 for a small first run.
4. Click **Start** and download the dataset when it finishes.

Empty input runs the 3-row Houston example, charged per row. With `mode: "auto"`, one filled target selects the mode; an explicit mode missing its target runs the 3-row example and notes why in `INPUT_REPORT`.

#### City, cuisine and category

Set `citySlug`, such as `houston-tx`, and match `country`. Add `cuisineSlug` or `categorySlug`, such as `pizza`, or choose `catering`.

#### Store

Pass `storeUrl` or numeric `storeId`. `includeMenuItems`, `includeAllMenus`, `includeItemOptions` and `includeReviews` add depth within `maxResults`.

#### Reviews

Select `reviews` with `storeUrl`, `storeId` or `startUrls`. `maxReviewsPerStore` caps reviews per store (`0` uses `maxResults`), and `itemId` filters by menu item.

#### Convenience

Select `convenience` with a store ID or URL. `includeRetailProducts` adds category products, `retailSortBy` sorts by price, and `productId` reads one product.

#### Nearby stores and search

Use `nearMe` with an `address` or postal code. Use `search` with `query` and a city for free-text store search.

#### Discovery

`discoverCities` lists major cities in `us`, `ca`, `au` and `nz`. `discoverDishes` and `discoverProducts` return dish or product rows for `query`; `sitemap` and `discoverCuisines` return store or cuisine links.

#### Start URLs

List store URLs with numeric store IDs. In `auto` mode, a list of only store or convenience-store URLs goes straight to store collection; city page URLs, or a city, cuisine or search field alongside, keep the city route.

### What you can do with it

- Filter by cuisine to compare restaurants serving similar food.
- Sort by star rating and number of ratings to compare customer feedback.
- Compare delivery fees and times for the same delivery point.

### Why use this DoorDash scraper?

- **Pay for delivered rows.** Failed attempts are not charged as rows.
- **Keep partial results.** A run that reaches its timeout delivers the rows collected so far and gives you a cursor to continue.
- **Keep missing values honest.** Unavailable fields stay empty rather than being invented.
- **Use several inputs.** Supply several store URLs through `startUrls`.
- **Skip proxy setup.** You do not need to set up proxies.

## 中文说明

每条是 DoorDash 的一家公开餐厅，可比较评分和配送信息。填写“DoorDash 城市”，例如 houston-tx，选择“国家”，还可选填“配送地址或邮编”。

你会得到一份文件，每条是一家餐厅，来自所选城市的 DoorDash 公开页面。你可以比较向本次搜索所用配送地点提供服务的餐厅。

你可以查看餐厅名称、菜系、位置、图片和店铺链接，并通过星级评分和评分数比较顾客反馈。价格区间说明餐厅的价位。配送费和预计送达时间对应你填写的地址或邮编；若未填写，则对应城市内的某个地点。

文件覆盖美国和加拿大的公开餐厅。

- **餐厅与位置**：包含餐厅名称、菜系、地址和地图位置，以及图片和店铺链接。
- **评分与价位**：你可以比较星级评分、评分数和餐厅的价格区间。
- **配送费用与时间**：包含向搜索所用地址或城市内地点配送的费用和预计送达时间。

**用法**

- 按菜系筛选，比较提供相似餐食的餐厅。
- 按星级评分和评分数排序，比较顾客反馈。
- 比较同一配送地点的配送费和送达时间。

**限制**

- 每单覆盖美国或加拿大的一个城市，可订购 1 到 100,000 条。
- 使用 DoorDash 页面地址中的城市写法，如 austin-tx 或 toronto-on；未填地址时使用城市内的某个地点。
- 每条介绍餐厅而非菜品；不含 DashMart、杂货店、配送员联系方式和商家收入报表。
- 无需 DoorDash 账户，也不会代你下单。

## Input parameters

All 37 parameters of the Apify Actor `lentic_clockss/doordash-scraper` (from its input schema).

| Parameter | Title | Type | Default / allowed | What it does |
|---|---|---|---|---|
| `mode` | Mode | string | default `"auto"`; one of `auto`, `city`, `cuisine`, `category`, `catering`, `store`, `convenience`, `nearMe`, `search`, `sitemap`, `discoverCities`, `discoverCuisines`, `discoverDishes`, `discoverProducts`, `startUrls`, `reviews` | Keep Auto to select a compatible mode from your target fields. If a chosen mode lacks its target, the Actor may infer another mode and explain the choice in INPUT_REPORT. |
| `startUrls` | Start URLs | array | — | List DoorDash store URLs containing numeric store IDs and select Start URLs mode. Other DoorDash page types are not guaranteed to work with the default settings. |
| `storeUrl` | Store URL | string | — | Paste a full DoorDash store or convenience-store URL. The URL should contain the numeric store ID. |
| `storeId` | Store ID | string | — | Enter the numeric store ID from a DoorDash store URL. |
| `query` | Search query | string | — | Enter store search words, such as pizza. Add a city to choose the area; cuisineSlug can supply the search term when query is empty. |
| `cuisineSlug` | Cuisine slug | string | — | Enter the cuisine name or path segment, such as pizza. Combine it with citySlug for a cuisine search in that city. |
| `categorySlug` | Category slug (alias) | string | — | Alternative name for cuisineSlug. Use one of these fields with citySlug for category search. |
| `citySlug` | City slug | string | — | Enter the city segment from a DoorDash city URL, such as houston-tx or toronto-on. Match country to the selected city. |
| `address` | Address (nearMe) | string | — | Enter a delivery address or postal code for nearby-store results. Availability depends on the resolved location. |
| `country` | Country | string | default `"us"`; one of `us`, `ca`, `au`, `nz` | Choose the DoorDash market: us, ca, au or nz. All collection and discovery modes support all four countries. |
| `maxResults` | Maximum rows per input | integer | default `70`; 1–500 | Maximum delivered rows per input, shared by store, menu-item, review and retail-product rows; default 70, collected in parts of 70 for larger requests. If you choose an explicit mode without its required target, the Actor runs the example plan capped at 3 rows and explains this in INPUT_REPORT. The run also respects your maximum total charge; free-plan users are limited to 200 rows per run and 10 runs of this Actor. |
| `includeMenuItems` | Include menu items as rows | boolean | default `false` | Add separate menuItem rows when menu items are available. Each costs the same as a store row and shares the input row limit; store rows do not embed the full menu list. |
| `includeAllMenus` | Include all menus | boolean | default `false` | Fetch all available menus (such as breakfast, lunch and dinner) for targeted stores instead of only the active menu. |
| `includeItemOptions` | Include item options | boolean | default `false` | Fetch option groups and modifier choices for menu items on targeted stores. Bounded per store to keep runs fast. |
| `includeReviews` | Include reviews as rows | boolean | default `false` | Add separate review rows for targeted stores. Each review row costs the same as a store row and shares the per-input row limit. |
| `maxReviewsPerStore` | Maximum reviews per store | integer | default `0`; 0–500 | Cap review rows per store when reviews mode or includeReviews is used. 0 uses the remaining maxResults budget. |
| `includeRetailProducts` | Include retail products as rows | boolean | default `false` | In convenience mode, add separate retail-product rows across store categories. Each row costs the same as a store row and shares maxResults. |
| `retailSortBy` | Retail product sort order | string | default `""`; one of ``, `price_lh`, `price_hl` | Optional sort order for convenience store category products. |
| `locale` | Locale / language | string | default `"us"`; one of `us`, `ca`, `au`, `nz`, `en-us`, `es-us`, `en-ca`, `fr-ca`, `en-au`, `en-nz` | Market or bilingual storefront locale tag (such as fr-ca for French Canada or es-us for Spanish US). Prefer country when choosing a market. |
| `itemId` | Menu item ID (review filter) | string | — | Optional numeric menu item ID used to filter store reviews to a single dish. |
| `productId` | Retail product ID | string | — | Optional retail product ID in convenience mode to inspect a specific convenience item. |
| `regionId` | Region ID | string | — | Optional region segment used when forming a store URL from its ID. |
| `storeSlug` | Store slug | string | — | Optional store-name segment used when forming a URL from storeId. |
| `provider` | Advanced compatibility option | string | default `"appApi"`; one of `cloakbrowser`, `appApi` | Leave unchanged for normal runs. Standard runs use the default data channel; the browser option is an internal fallback only. |
| `enrichDetails` | Enrich store details | boolean | default `false` | Fetch full store details (ratings breakdown, opening hours, availability status, featured items) for listing results, up to enrichLimit stores. Store mode already returns full details. |
| `enrichLimit` | Enrich limit | integer | default `0`; 0–25 | Maximum listing stores to enrich when enrichDetails is on. 0 uses the default of 10 stores. |
| `loadMore` | Request more listings | boolean | default `false` | Deprecated compatibility option with no effect. Use maxShards and maxResults to control listing depth. |
| `useEnPrefix` | Use /en/ prefix | boolean | default `false` | Use an /en/ prefix when forming a cuisine page URL. Leave off unless that URL form is needed. |
| `sitemapKind` | Sitemap kind | string | default `"store"`; one of `store`, `city`, `cuisine`, `dish`, `products`, `business` | Legacy catalogue selection. The current sitemap mode returns store links rather than separate product or dish inventories. |
| `sitemapLocale` | Sitemap locale | string | — | Legacy catalogue language and market tag, such as en-US or fr-CA. Use country to select the market for standard collection. |
| `sitemapShardUrl` | Sitemap shard URL | string | — | Legacy catalogue-part URL. Leave empty for standard discovery runs. |
| `maxShards` | Listing page depth | integer | default `1`; 1–20 | Listing and search page depth limit. The Actor reads up to min(5, maxShards + 1) pages per run, so 5 pages at most. |
| `cursor` | Continue from cursor | string | — | Continue a run that stopped at its time limit or was aborted gracefully: paste RUN_SUMMARY.nextCursor from that run and keep the rest of the input the same. A cursor works once and is valid for 6 hours. Usually leave empty. |
| `incrementalMode` | Incremental monitoring mode | string | default `"off"`; one of `off`, `emitChanged`, `newOnly` | Compare rows against the previous snapshot stored in the named Key-Value Store (incremental-state) so recurring runs only deliver and charge for new or changed rows. |
| `stateKey` | Incremental state key | string | — | Optional custom snapshot key for incremental runs. Leave empty to derive automatically from the mode and target fields. |
| `emitUnchanged` | Emit unchanged rows | boolean | default `false` | Include unchanged rows (stamped with changeType = unchanged) alongside new and changed rows when incremental tracking is active. |
| `emitExpired` | Emit expired rows | boolean | default `false` | Emit synthetic expired rows (changeType = expired) for previously tracked items missing from the current result set. |

### Example input

**Example input**

```json
{
  "citySlug": "houston-tx",
  "maxResults": 3
}
```

**Example input**

```json
{
  "mode": "city",
  "citySlug": "houston-tx",
  "enrichDetails": true,
  "enrichLimit": 3,
  "maxResults": 3
}
```

**Example input**

```json
{
  "mode": "cuisine",
  "citySlug": "houston-tx",
  "cuisineSlug": "pizza",
  "maxResults": 3
}
```

## Output fields

| Field | Type | Title | Description |
|---|---|---|---|
| `rowType` | string \| null |  | Kind of row: store, menuItem, review, retailProduct, city, cuisine, dish, product, feedCard or searchCard. |
| `id` | string \| integer \| null |  | Stable row identifier, usually the DoorDash store, item, review or page ID. |
| `itemType` | string \| null |  | Structured-data type of the row, such as Restaurant, Store or MenuItem. |
| `vertical` | string \| null |  | Store category when explicitly supplied by the source. May be null in feed and search rows; use store detail mode when the category is needed. |
| `storeId` | string \| integer \| null |  | Numeric DoorDash store ID. |
| `regionId` | string \| integer \| null |  | Region path segment used in some store URLs. |
| `name` | string \| null |  | Display name of the store, item or page. |
| `title` | string \| null |  | Page or card title as shown on DoorDash. |
| `description` | string \| null |  | Short description of the store or item. |
| `url` | string \| null |  | Public DoorDash URL of the row. |
| `image` | string \| object \| array \| null |  | Main image URL (or image object) for the store or item. |
| `country` | string \| null |  | DoorDash market code: us, ca, au or nz. |
| `priceRange` | string \| integer \| null |  | Price range indicator such as $ or $$. |
| `cuisines` | array \| string \| null |  | Cuisine names supplied for the store. |
| `cuisinesTotal` | integer \| number \| null |  | Number of cuisine names before any list cap. |
| `businessTags` | array \| null |  | Business or cuisine tags supplied for the store, with names and identifiers when available. |
| `business` | object \| null |  | Merchant business information when supplied, including its ID and name. It can differ from the individual store name. |
| `businessId` | string \| integer \| null |  | Merchant business ID. |
| `businessName` | string \| null |  | Merchant business name. |
| `currency` | string \| null |  | ISO currency code used for prices and fees. |
| `address` | object \| string \| null |  | Store postal address. |
| `geo` | object \| null |  | Store coordinates. |
| `aggregateRating` | object \| number \| null |  | Average rating and rating count. |
| `deliveryFee` | string \| number \| object \| null |  | Delivery fee as displayed or as an amount. |
| `deliveryFeeIsSurging` | boolean \| null |  | True when the delivery fee is raised due to demand. |
| `pickupFeeDisplay` | string \| null |  | Pickup fee as displayed. |
| `etaText` | string \| null |  | Delivery time estimate as displayed. |
| `pickupEta` | string \| integer \| number \| null |  | Pickup time estimate. |
| `asapMinutes` | integer \| number \| null |  | Estimated delivery time in minutes. |
| `asapPickupMinutes` | integer \| number \| null |  | Estimated pickup time in minutes. |
| `asapStatus` | object \| string \| null |  | Availability status object (isAvailable, displayReason, operatingSummary) or status label for immediate delivery. |
| `asapPickupStatus` | object \| string \| null |  | Availability status object (isAvailable, operatingSummary, unavailableReasonKeys) or status label for immediate pickup. |
| `distanceFromConsumer` | number \| integer \| string \| null |  | Distance from the searched address. |
| `distanceText` | string \| null |  | Distance as displayed. |
| `isCurrentlyAvailable` | boolean \| null |  | True when the store accepts orders now. |
| `offersDelivery` | boolean \| null |  | True when the store offers delivery. |
| `offersPickup` | boolean \| null |  | True when the store offers pickup. |
| `offersGroupOrder` | boolean \| null |  | True when group orders are supported. |
| `offersScheduling` | boolean \| null |  | True when orders can be scheduled ahead. |
| `offersCatering` | boolean \| null |  | True when catering orders are offered. |
| `offersCannabis` | boolean \| null |  | True when the store sells cannabis products. |
| `offersDroneDelivery` | boolean \| null |  | True when drone delivery is offered. |
| `isSsCatering` | boolean \| null |  | True for self-serve catering stores. |
| `fulfillsOwnDeliveries` | boolean \| null |  | True when the merchant delivers with its own couriers. |
| `isNewlyAdded` | boolean \| null |  | True when the store is marked as new. |
| `isConvenience` | boolean \| null |  | True for convenience or retail stores. |
| `isShippingOnly` | boolean \| null |  | True when the store only ships orders. |
| `isDashPassPartner` | boolean \| null |  | True when the store is a DashPass partner. |
| `menuId` | string \| integer \| null |  | ID of the active menu. |
| `activeMenuName` | string \| null |  | Name of the active menu. |
| `menus` | array \| null |  | Menus available at the store. |
| `menuBooks` | array \| null |  | Menu books with their opening times. |
| `menuSections` | array \| null |  | Menu section names or section objects. |
| `menuSectionsTotal` | integer \| number \| null |  | Number of menu sections before any list cap. |
| `menuItems` | array \| null |  | Inline menu items when included in the store row. |
| `menuItemCount` | integer \| number \| null |  | Number of menu items found for the store. |
| `featuredItems` | array \| null |  | Featured or popular items shown for the store. |
| `photoCountText` | string \| null |  | Photo count as displayed. |
| `additionalImages` | array \| null |  | Extra image URLs for the store. |
| `starsDistribution` | object \| array \| null |  | Count of ratings per star level. |
| `ratingsDisplay` | string \| null |  | Rating count as displayed. |
| `reviewsDisplay` | string \| null |  | Review count as displayed. |
| `recentReviews` | array \| null |  | Recent reviews shown on the store page. |
| `storeTags` | array \| null |  | Tags shown on the store page. |
| `timezone` | string \| null |  | Store time zone. |
| `storeHours` | object \| array \| string \| null |  | Store opening hours as displayed, with structured times when available. |
| `faq` | array \| null |  | Frequently asked questions shown for the store. |
| `similarStores` | array \| null |  | Similar stores suggested on the store page. |
| `policies` | array \| null |  | Store policies, legal notices, disclaimers and pickup instructions when available. |
| `scrapedAt` | string \| null |  | Time the row was collected (ISO 8601). |
| `source` | string \| null |  | Page or data source the row was built from. |
| `phones` | array \| null |  | Phone numbers published for the store. |
| `phonesTotal` | integer \| number \| null |  | Number of phone numbers before any list cap. |
| `emails` | array \| null |  | Email addresses published for the store. |
| `emailsTotal` | integer \| number \| null |  | Number of email addresses before any list cap. |
| `person` | object \| null |  | Contact person when published. |
| `org` | object \| null |  | Organization behind the store. |
| `web` | object \| null |  | Website and social profiles. |
| `leadSource` | string \| null |  | Page type the contact details came from. |
| `leadReveal` | string \| null |  | How the contact details were shown on the page. |
| `leadAbsences` | object \| null |  | Reason each missing contact field is empty. |
| `addressCheck` | object \| string \| null |  | Result of checking the address against the searched location. |
| `quality` | object \| null |  | Row completeness indicators. |
| `hours` | object \| array \| string \| null |  | Opening hours shown on the card. |
| `placeId` | string \| null |  | Place ID of the store location. |
| `submarketId` | string \| integer \| null |  | DoorDash submarket ID. |
| `districtId` | string \| integer \| null |  | DoorDash district ID. |
| `pickupAvailable` | boolean \| null |  | True when pickup is available now. |
| `asapAvailable` | boolean \| null |  | True when immediate delivery is available now. |
| `deliveryAvailable` | boolean \| null |  | True when delivery is available now. |
| `isSponsored` | boolean \| null |  | True when the card is a paid placement. |
| `minimumSubtotal` | string \| number \| integer \| object \| null |  | Minimum order subtotal. |
| `promotionTitle` | string \| null |  | Promotion text shown on the card. |
| `verticalIds` | array \| string \| null |  | Category vertical IDs the store belongs to (array or comma-separated string). |
| `headerImageUrl` | string \| null |  | Header image URL. |
| `storeStatus` | string \| object \| null |  | Open or closed status shown for the store. |
| `menuPreview` | array \| object \| null |  | Short preview of menu items shown on the card. |
| `price` | string \| number \| object \| null |  | Item price as displayed. |
| `priceValue` | number \| integer \| null |  | Item price as a number. |
| `priceCurrency` | string \| null |  | Currency of the item price. |
| `section` | string \| null |  | Menu section the item belongs to. |
| `sections` | array \| null |  | All menu sections the item appears in. |
| `rating` | object \| number \| string \| null |  | Item rating or like percentage. |
| `badges` | array \| null |  | Badges shown on the item, such as Popular. |
| `optionGroups` | array \| null |  | Option groups and choices for the item. |
| `menuName` | string \| null |  | Name of the menu the item belongs to. |
| `storeName` | string \| null |  | Name of the store the row belongs to. |
| `storeUrl` | string \| null |  | URL of the store the row belongs to. |
| `storeAddress` | object \| string \| null |  | Address of the store the row belongs to. |
| `reviewUuid` | string \| null |  | Review ID. |
| `ratingValue` | number \| integer \| null |  | Rating given in the review. |
| `numStars` | number \| integer \| null |  | Number of stars given in the review. |
| `reviewText` | string \| null |  | Review text. |
| `markedUpReviewText` | string \| null |  | Review text with formatting markup. |
| `reviewedAt` | string \| null |  | Review date. |
| `isVerified` | boolean \| null |  | True when the review is from a verified order. |
| `helpfulCount` | integer \| number \| null |  | Number of helpful votes. |
| `markedHelpful` | boolean \| null |  | True when the review is marked helpful. |
| `moderationStatus` | string \| null |  | Review moderation status. |
| `reviewSource` | string \| null |  | Platform the review came from. |
| `consumerReviewSource` | string \| null |  | Customer channel the review came from. |
| `experience` | string \| null |  | Order type reviewed, such as delivery or pickup. |
| `reviewerDisplayName` | string \| null |  | Public display name of the reviewer. |
| `reviewerData` | object \| null |  | Public reviewer details. |
| `orderUuid` | string \| null |  | Order ID linked to the review. |
| `deliveryUuid` | string \| null |  | Delivery ID linked to the review. |
| `items` | array \| null |  | Items ordered in the reviewed order. |
| `taggedItems` | array \| null |  | Menu items tagged in the review. |
| `reviewPhotoDetails` | array \| null |  | Photos attached to the review. |
| `qualityRating` | object \| number \| string \| null |  | Food quality rating in the review. |
| `qualityRatingV2` | object \| number \| string \| null |  | Newer-format food quality rating in the review. |
| `reviews` | array \| null |  | Reviews included in the row. |
| `reviewsTotal` | integer \| number \| null |  | Number of reviews before any list cap. |
| `productId` | string \| integer \| null |  | Retail product ID. |
| `itemMsid` | string \| null |  | Merchant-supplied item ID. |
| `ddSic` | string \| null |  | DoorDash standard item code. |
| `brandName` | string \| null |  | Product brand. |
| `businessVerticalId` | string \| integer \| null |  | Business category ID of the retail store. |
| `categoryId` | string \| integer \| null |  | Retail category ID. |
| `categoryName` | string \| null |  | Retail category name. |
| `details` | object \| string \| array \| null |  | Product details such as size and ingredients. |
| `priceAmount` | number \| integer \| null |  | Product price amount. |
| `priceList` | array \| null |  | All price entries for the product, including member or sale prices. |
| `displayUnit` | string \| null |  | Unit shown with the price. |
| `unit` | string \| null |  | Selling unit. |
| `variation` | string \| object \| null |  | Product variation such as size or flavor. |
| `quantityIncrement` | object \| number \| integer \| null |  | Quantity increment specification (decimal_places, unit_amount) or numeric step. |
| `outOfStockStatus` | object \| string \| boolean \| null |  | Stock availability status object, flag, or label. |
| `isOutOfStock` | boolean \| null |  | True when the product is out of stock. |
| `ratings` | object \| array \| null |  | Product rating details. |
| `imageUrls` | array \| null |  | Product image URLs. |
| `soldAsInfo` | string \| object \| null |  | How the product is sold, such as by weight. |
| `metadata` | object \| null |  | Extra product attributes. |
| `purchaseType` | string \| null |  | Purchase type, such as by unit or by weight. |
| `isDashPassLocked` | boolean \| null |  | True when the price requires DashPass. |
| `hasConditionalLoyaltyPricing` | boolean \| null |  | True when a loyalty price applies under conditions. |
| `hasStrikeThroughPrice` | boolean \| null |  | True when a crossed-out original price is shown. |
| `retailCategories` | array \| null |  | Retail categories of the store. |
| `navigationL1s` | array \| null |  | Top-level navigation categories of the retail store. |
| `retailCategoryCount` | integer \| number \| null |  | Number of retail categories. |
| `retailItems` | array \| null |  | Inline retail products when included in the store row. |
| `retailItemCount` | integer \| number \| null |  | Number of retail products found. |
| `citySlug` | string \| null |  | DoorDash city slug, such as houston-tx. |
| `cuisineSlug` | string \| null |  | DoorDash cuisine slug, such as indian. |
| `sitemapLocale` | string \| null |  | Locale of the page list the row came from, such as en-US. |
| `addressString` | string \| null |  | Address as a single text line. |
| `distance` | string \| number \| integer \| null |  | Distance shown on the page. |
| `domSnippet` | string \| null |  | Short text excerpt from the page the row was read from. |
| `domRatingText` | string \| null |  | Rating text read from the page. |
| `detailsEnriched` | boolean \| null |  | Whether this listing row was enriched with full store detail data. |
| `changeType` | string \| null |  | Incremental state classification when incrementalMode is enabled: new, changed, unchanged or expired. |
| `previousValue` | object \| null |  | Prior snapshot values of tracked fields when changeType is changed or expired. |

## Sample preview

All 2 rows of the free sample, one column per line; personal contact columns removed and emails masked. [Full sample CSV](https://shop.opendata.best/samples/doordash-menus.csv)

| Column | Row 1 | Row 2 |
|---|---|---|
| `name` | Northwind Noodles | Sample Tacos |
| `storeId` | 10481234 | 20489901 |
| `url` | https://www.doordash.com/store/10481234 | https://www.doordash.com/store/20489901 |
| `address` | 12 Example Street, Austin, TX | 12 Example Street, Austin, TX |
| `regionId` | 10481234 | 20489901 |
| `priceRange` | $29.99 | $29.99 |
| `aggregateRating` | 4.7 | 4.5 |
| `image` | https://cdn.example.com/kettle-10481234.jpg | https://cdn.example.com/banneton-20489901.jpg |
| `cuisines` | example | example |
| `geo` | example | example |

Fees and times follow your delivery point at collection time; rows describe restaurants, not individual dishes.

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
Use the OpenData MCP server to collect DoorDash Restaurants data. Request: DoorDash city: houston-tx; Country: United States. Return up to 20 rows (one row per entity) as a table with these columns: name, storeId, url, address, regionId, priceRange, aggregateRating, image, cuisines, geo. Tell me how many rows were delivered and what they cost before showing them.
```

**Prompt to analyse the CSV**

```text
I attached a CSV export of DoorDash Restaurants (10 columns, one row per entity). Filter by cuisine to compare restaurants serving similar food. Sort by star rating and number of ratings to compare customer feedback. Compare delivery fees and times for the same delivery point. Use only the values in the file and point out empty columns instead of guessing. Note: Fees and times follow your delivery point at collection time; rows describe restaurants, not individual dishes.
```

## n8n, Clay and Make

All three run `lentic_clockss/doordash-scraper` with your Apify token; cap spending with `maxTotalChargeUsd`.

**Apify API**

```bash
curl -X POST "https://api.apify.com/v2/acts/lentic_clockss~doordash-scraper/run-sync-get-dataset-items?maxTotalChargeUsd=1" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"citySlug": "houston-tx", "maxResults": 3}'
```

**n8n**: Apify node ([integration docs](https://docs.apify.com/platform/integrations/n8n)) → *Run an Actor and get dataset* → Actor `lentic_clockss/doordash-scraper` → paste the example input. Or the [n8n-nodes-opendata-actors](https://github.com/kaneliu120/n8n-nodes-opendata-actors) community node with *Max Total Charge (USD)* (`maxTotalChargeUsd`, default $1).

**Clay**: *Run Apify Actor* ([Clay × Apify](https://www.clay.com/integrations/data-provider/apify)); replace the `{{…}}` placeholder with a column reference.

```json
{
  "actorId": "lentic_clockss/doordash-scraper",
  "input": {
    "citySlug": "houston-tx",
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
- Apify: $0.003 per delivered row (Free plan) plus a $0.005 start event per GB of memory.
- MCP gateway: $0.005 per delivered row (prepaid OpenData balance).
- x402: $0.003 per delivered row in USDC on Base.

### How much does it cost to scrape DoorDash?

Pricing is per delivered row plus an Actor start event. The start event is $0.005 per GB of Actor memory, with at least one event. At the configured 1,024 MB default, the start fee is $0.005. Platform usage is included in these prices.

| Apify plan | Start event | Price per row | Price per 1,000 rows |
| --- | --- | --- | --- |
| Free | $0.005 | $0.003 | $3.00 |
| Starter | $0.005 | $0.0027 | $2.70 |
| Scale | $0.005 | $0.0024 | $2.40 |
| Business | $0.005 | $0.0021 | $2.10 |
| Platinum | $0.005 | $0.0021 | $2.10 |
| Diamond | $0.005 | $0.0021 | $2.10 |

- `maxResults` applies to each input. The default is 70; larger requests are collected in parts of 70, up to the schema limit of 500 per input.
- Store, menu-item, review and retail-product rows share that limit. A limit of 5 can mean one store and four menu items, not five stores plus menus.
- Free-plan users are limited to 200 rows per run and 10 runs of this Actor. These are publisher limits.
- **Maximum cost per run** (`maxTotalChargeUsd` in the API) caps the whole run's charges and may stop delivery before the requested row count.
- The Apify Free plan includes **$5.00** in monthly usage credit (about **1,666 rows** at `$0.003` per row across Free-plan runs capped at 200 rows per run).

Example: a Free-plan run delivering 5 rows costs `5 × $0.003 + $0.005 = $0.020` at the default memory setting. The empty-input example can deliver 3 rows and cost $0.014; it is not a free preview.

### Limitations

- One order covers one city in the United States or Canada, with 1 to 100,000 rows.
- Use the city wording in a DoorDash page address, such as austin-tx or toronto-on; without an address, a point in the city is used.
- Rows describe restaurants, not dishes; DashMart, grocery stores, Dasher contacts and merchant revenue reports are excluded.
- No DoorDash account is needed, and nothing is ordered on your behalf.

- `discoverCities` covers major metropolitan areas in `us`, `ca`, `au` and `nz`; unsupported country codes return `unsupported_market`.
- `sitemap` provides store links, and cuisine, dish or product discovery can include store rows when item cards are unavailable.
- Store URL lists need identifiable store IDs; other page URLs are not guaranteed to work.
- Unresolvable delivery locations can fail instead of returning another city's stores.
- Full review histories, complete menus and complete retail inventories are not guaranteed.
- A plain (not graceful) abort stops the run immediately and delivers nothing.

## FAQ

**What information is in the DoorDash restaurants file?**

Each row describes a restaurant, with its name, cuisines, location, image and store link. You can compare star ratings, the number of ratings and price ranges. Delivery fees and estimated times are those DoorDash shows for the delivery point used.

**How do I set the city or address for a DoorDash export?**

Enter the DoorDash city, such as austin-tx or toronto-on, as it appears in a DoorDash city page address, and pick the country, United States or Canada. Optionally add a delivery address or postal code inside that city, such as 77002 or M5V 3L9, to get the stores that deliver there; left empty, a point in the city is used.

**Does the DoorDash file include DashMart or grocery stores?**

The file lists restaurants; DashMart and grocery stores are not part of it. The file covers public DoorDash restaurants in the United States and Canada, and delivery fees and times follow the delivery location you give. Dasher contacts and merchant revenue reports are never included. You can order 1 to 100,000 rows.

**How can I compare taco restaurants in Austin on DoorDash?**

Order austin-tx and filter for restaurants serving tacos. Sort by star rating and compare price ranges and delivery fees. Addresses and map positions help you locate them. Add a delivery address or postal code in Austin to see restaurants delivering to that spot.

**How soon is a DoorDash restaurants file delivered?**

DoorDash restaurants are collected after you pay, with prices for the location you entered at that time. Most orders arrive within 24–48 hours of payment, and delivery is guaranteed within 72 hours. When fewer stores match than you paid for, the amount for the missing rows is credited to your account balance automatically.

**Is it legal to scrape DoorDash?**

This Actor collects public data. You are responsible for checking DoorDash's terms and applicable data-protection law. Personal data requires a lawful basis; public availability alone does not settle that question.

**Why did my run end as ABORTED?**

Runs no longer pause as ABORTED when the timeout is too short; they end SUCCEEDED with partial results, as described above. ABORTED means the run was aborted. Use Abort gracefully to keep the rows collected so far and get a cursor.

**My run stopped on input validation or a timeout. What should I check?**

Check INPUT_REPORT for the selected mode and corrected fields, and ERROR_SUMMARY for the failing step. Fix any field named in INVALID_INPUT , or lower maxResults on timeouts.

**Why are there fewer review rows than the store's rating count?**

The rating count includes star-only ratings without text; review rows are written reviews DoorDash makes available. maxReviewsPerStore and maxResults also cap them.

**How many results can I get?**

Up to 500 rows per input, reduced by availability, your cost cap and free-plan caps.

**Why are some fields empty?**

DoorDash does not expose every field for every store or location. Listing rows have less detail than store rows unless enrichDetails is on.

**Why do `leadAbsences` reasons look different from earlier runs?**

From 13 November 2026 the reasons are English codes: Earlier label (JSON-escaped) Fields New value "\u672c\u7ad9\u65e0\uff1a " , before 11 November "\u672c\u7ad9\u65e0" phones , emails , person , web.website , web.socials not_verified ( not read from DoorDash pages) ; per field: merchant phone is , merchant email is , owner or contact person is , merchant website is , merchant social accounts are "\u672a\u9a8c\u8bc1" address.street , address.unit , address.full , geo , org not_verified The merchant fields drop their quality.missingFields not_present and quality.evidence entries. None of these codes means DoorDash lacks the value.

## Related food delivery sources

- [Deliveroo Restaurants & Menus | Dishes, Prices & Markets](deliveroo-com.md)
- [Foodora Restaurants | Cuisines, Ratings & Delivery Fees](foodora-com.md)
- [Foodpanda Restaurants | Cuisines, Ratings & Vendor Codes](foodpanda-com.md)
- [GrabFood Restaurants & GrabMart Shops | Ratings & Fees](grab-com.md)
- [iFood Brazil Restaurants | Names, Merchant IDs & Links](ifood-com-br.md)
- [PedidosYa Restaurants | Ratings, Delivery Prices & Markets](pedidosya-com.md)
- [Rappi Stores | Ratings, Delivery Costs & Delivery Times](rappi-com.md)
- [Talabat Restaurants & Menus | Dishes, Prices & Area IDs](talabat-com.md)
- [Uber Eats Stores | Ratings, Price Levels & Delivery Times](ubereats-com.md)
- [Wolt Restaurants & Venues | Ratings, Price Range & Fees](wolt-com.md)

_Generated 2026-11-30 from the live shop catalog, the Actor schemas and README, and the channel configs. Every link returned HTTP 200 when generated._
