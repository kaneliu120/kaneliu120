# Deliveroo Restaurants & Menus | Dishes, Prices & Markets

**Deliveroo 餐厅与菜单｜菜品、价格与市场**

Food delivery / 外卖 · Source: deliveroo.co.uk · Full web page: [https://kaneliu120.github.io/datasets/deliveroo-com/](https://kaneliu120.github.io/datasets/deliveroo-com/)

A spreadsheet of Deliveroo restaurants or menu items from the Deliveroo links you paste, in the UK, Europe or the UAE, with dish prices on menu items, market and links, collected after you order.

| | |
|---|---|
| Coverage | Deliveroo restaurant listings, menu items, prices, delivery times and reviews across 11 markets, one row per entity. |
| Collection modes | Auto (infer from the fields you fill) (`auto`), Restaurants near a delivery location (`restaurants`), One restaurant menu (`menu`), City page (`cities`), Cuisine page (`cuisines`), Brand page (`brands`), Zone page (`zones`), Start URLs (`startUrls`), Market contact info (country_info) (`countryInfo`) |
| Markets (11) | United Kingdom, Ireland, France, Belgium, Italy, Spain, Netherlands, United Arab Emirates, Kuwait, Singapore, Hong Kong |
| Row contract | 1 row = 1 entity. Each row describes a Deliveroo restaurant or menu dish, with dish prices to compare. |
| Output fields | 144 documented; free sample has 76 columns, collected 2026-11-26 |
| Order size | 1–100,000 rows per shop order (default 200) |

## Where to get it

| Channel | Link |
|---|---|
| OpenData Shop | [Order as CSV or Excel (English product page)](https://shop.opendata.best/products/deliveroo-menus) |
| OpenData Shop | [中文商品页](https://shop.opendata.best/products/deliveroo-menus?lang=zh) |
| Free sample | [Online sample preview](https://shop.opendata.best/samples/deliveroo-menus) |
| Free sample | [Download the sample CSV (no login)](https://shop.opendata.best/samples/deliveroo-menus.csv) |
| Claude | [Connect Claude to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-claude) |
| Gemini | [Connect Gemini CLI to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-gemini) |
| MCP gateway | [OpenAPI description of this source's MCP tool](https://ai.opendata.best/s/deliveroo-com/openapi.json) |
| Apify Store | [Apify Actor deliveroo-scraper](https://apify.com/lentic_clockss/deliveroo-scraper) |
| x402 (USDC on Base) | [OpenAPI description, pay per row without an account](https://x402.opendata.best/s/deliveroo-com/openapi.json) |
| RapidAPI | [RapidAPI listing (Food Delivery Data team)](https://rapidapi.com/opendata-best-food-delivery-data/api/deliveroo-restaurants-and-menu-prices) |
| API.market | [API.market listing](https://api.market/store/opendata-best/deliveroo-restaurants) |
| APIHub.io gateway | [OpenAPI 3.0 description of the APIHub.io gateway](https://ah-deliveroo-com.opendata.best/s/deliveroo-com/openapi.json) |
| n8n | [n8n-nodes-opendata-actors (OpenData Catalog node, source deliveroo-com)](https://www.npmjs.com/package/n8n-nodes-opendata-actors) |
| Wiki | [Encyclopedia article for this Actor / Worker](https://kaneliu120.github.io/wiki/actors/deliveroo-com/) |
| Wiki | [Directory of all public Apify Actors and Workers](https://kaneliu120.github.io/wiki/apify-actors/) |
| Hugging Face | [Sample CSV on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/samples/deliveroo-menus.csv) |
| Hugging Face | [Product documentation on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/products/deliveroo-com.md) |
| Web page | [https://kaneliu120.github.io/datasets/deliveroo-com/](https://kaneliu120.github.io/datasets/deliveroo-com/) |

MCP endpoint for this source: `https://ai.opendata.best/s/deliveroo-com/mcp` · all sources: `https://ai.opendata.best/mcp` (MCP clients only).

API.market native MCP endpoint: `https://api.market/api/mcp/opendata-best/deliveroo-restaurants` (API.market key required).

x402 pay-per-call endpoint: `https://x402.opendata.best/s/deliveroo-com/v1/restaurants` (402 quote, USDC on Base).

## Overview

You get a file read from public Deliveroo menu or area pages. A menu link returns one restaurant row followed by one row per dish. An area link returns one row per restaurant.

You can see restaurant and dish names, with identifying numbers and links to match entries. Dish rows include the displayed price, description and menu category when listed. Restaurant details show the city and country site, and menu rows link dishes to their restaurant. Prices and available restaurants follow the delivery address in your links.

Coverage includes public Deliveroo pages in markets such as the UK, France, Italy, Belgium and the UAE.

### What the file contains

- **Restaurants and locations.** You get restaurant names and links, with the city and country site, and each menu dish is linked to its restaurant.
- **Dishes and prices.** Menu dish rows include names and displayed prices, with descriptions and menu categories when listed.
- **Links and matching entries.** You get identifying numbers and page links to match restaurants and dishes across the menu or area pages you provide.

### What does Deliveroo Scraper do?

Deliveroo Scraper collects publicly reachable restaurant and menu information. Use it for menu comparisons, restaurant discovery, or repeated price checks. It is unofficial and is not affiliated with Deliveroo. It does not place orders or access private customer accounts.

- **Location search:** `restaurants` uses a city, neighborhood, and delivery geohash.
- **Menu:** `menu` returns a restaurant row. `includeMenuItems` adds individual menu-item rows; it is off by default and each added row costs the same as a restaurant row.
- **Page discovery:** `cities`, `cuisines`, `brands`, and `zones` find restaurant links associated with the supplied page or slug.
- **Multiple URLs:** `startUrls` accepts a list of Deliveroo links.
- **Reviews:** `includeReviews` adds public restaurant reviews as separate rows; it is off by default and each review row costs the same as a restaurant row.
- **Market contact info:** `countryInfo` returns one public support-contact row for each of the 15 Deliveroo markets.

The input accepts market codes `uk`, `ie`, `fr`, `be`, `it`, `es`, `nl`, `ae`, `kw`, `sg`, and `hk`. These are selectable country sites, not a guarantee that every market or page currently returns data. Check a small input before relying on a market. An unknown `market` value stops the run at once with `INVALID_INPUT` and the list of supported codes.

### What data can you extract from Deliveroo?

Each row represents one entity. Restaurant listings, menu headers, and restaurant links found on discovery pages use `rowType: "restaurant"`. Optional menu items use `rowType: "menuItem"`, optional reviews use `rowType: "review"`, and `countryInfo` rows use `rowType: "market_contact"`. Available fields depend on the page.

#### Restaurant rows

| Field | Description | Example |
| --- | --- | --- |
| `rowType` | Entity type. | `restaurant` |
| `id` | Row identifier; combine with the row type for deduplication. | `445581` |
| `name` | Restaurant display name. | `Example Restaurant` |
| `url` | Deliveroo restaurant link. | `https://deliveroo.co.uk/menu/london/islington/cay-tre` |
| `market` | Country-site code. | `uk` |
| `drnId` | Deliveroo resource identifier, when supplied. | `445581` |
| `eta` | Displayed delivery-time text. | `20–35 min` |
| `distance` | Displayed distance text. | `0.8 miles` |
| `searchGeohash` | Delivery query location, not restaurant coordinates. | `gcpvjmebpbm2` |
| `address` | Merchant address, when a detail page supplies it. | `null` |
| `geo` | Merchant latitude and longitude, when supplied. | `null` |
| `detailEnriched` | Whether additional restaurant details were obtained. | `true` |
| `leadAbsences` | Reasons contact or address fields are empty. | `{}` |
| `scrapedAt` | Row timestamp. | `2026-10-24T10:00:00+00:00` |

#### Menu-item rows

| Field | Description | Example |
| --- | --- | --- |
| `rowType` | Entity type. | `menuItem` |
| `id` | Item identity including restaurant context when available. | `445581:item-1` |
| `name` | Menu-item name. | `Vegetable noodles` |
| `description` | Item description, when supplied. | `Noodles with vegetables` |
| `categoryName` | Menu section. | `Main dishes` |
| `priceFormatted` | Display price, including currency formatting. | `£8.50` |
| `priceFractional` | Price in fractional currency units. | `850` |
| `available` | Availability flag supplied by the menu. | `true` |
| `restaurantId` | Parent restaurant identifier. | `445581` |
| `restaurantName` | Parent restaurant name. | `Example Restaurant` |
| `restaurantUrl` | Parent restaurant link; not a product-specific link. | `https://deliveroo.co.uk/menu/london/islington/cay-tre` |
| `restaurantMarket` | Parent restaurant's country site. | `uk` |

Menu-item rows also carry available parent address and location context, plus nutritional, dietary, stock, discount, bundle, and unit-of-measurement pricing fields when the menu supplies them. With `includeFees`, UK menu rows add available `deliveryFee`, `serviceFee`, and `smallOrderFee` labels. Merchant contact fields are not guaranteed. A delivery search point is never evidence of a restaurant's own coordinates.

#### Review rows

Review rows appear only when `includeReviews` is on. They are billed like any other row and share `maxResults` with restaurant and menu-item rows; `maxReviewsPerRestaurant` caps them per restaurant and `reviewSort` sets the order.

| Field | Description | Example |
| --- | --- | --- |
| `rowType` | Entity type. | `review` |
| `id` | Review identifier. | `rev-123` |
| `restaurantName` | Reviewed restaurant. | `Example Restaurant` |
| `starRating` | Stars given in the review. | `5` |
| `totalStars` | Size of the rating scale. | `5` |
| `textComment` | Review text, when written. | `Hot and on time` |
| `reviewDate` | Review date as supplied. | `2026-11-01` |
| `reviewTags` | Tags attached to the review. | `["Tasty"]` |
| `reviewerDisplayName` | Public reviewer name, when shown. | `Sam` |

### How to scrape Deliveroo

1. Open Deliveroo Scraper in Apify Console.
2. Enter a target URL or location fields and set `maxResults` to `3` for a small first run.
3. Click **Start**, check the run messages, and download the dataset or read it through the API.

Empty input runs the London, Islington form example (3 rows, billed normally). In `auto` mode, filled targets pick the mode in priority order: `startUrls`, `menuUrl`, `restaurantSlug`, `brandSlug`, `zoneSlug`, `cuisineSlug`, then location fields. Clear unrelated prefilled fields when switching modes.

#### Modes at a glance

- **Restaurants:** Fill `citySlug`, `neighborhoodSlug`, and `geohash` from a Deliveroo restaurant-list URL.
- **Menu:** Fill `menuUrl`, or `restaurantSlug` with city and neighborhood. Turn on `includeMenuItems` for prices; restaurant and item rows share `maxResults`.
- **Cities:** Fill `citySlug` alone to discover restaurant links from the city page and available zones (not a full city census).
- **Cuisines:** Fill `cuisineSlug` and `citySlug`. Short slugs such as `burger` resolve to `burgers-takeaway`. UK defaults to `london`; every other market requires `citySlug` and stops with an input error without it.
- **Brands / Zones:** Fill `brandSlug` or `zoneSlug` from Deliveroo to list associated restaurant links (not complete directories).
- **Market contact info:** Set `mode` to `countryInfo`; returns all 15 Deliveroo markets by default unless limited by `maxResults`.
- **Start URLs:** Fill `startUrls` with restaurant-list, menu, city, cuisine, brand, or zone links; each URL has its own row limit, with deduplication across URLs.

### What you can do with it

- Filter for dish rows to compare menu prices.
- Count restaurants by city to compare the areas you selected.
- Group dishes by restaurant to compare menu sizes.

### Why use this Deliveroo scraper?

- **Row-based billing:** the result charge applies to rows written to the dataset, not pages attempted. The start fee is separate.
- **Inspect partial results:** a run that reaches its timeout delivers the rows collected so far and gives you a cursor to continue.
- **Traceable input:** `INPUT_REPORT` explains how the request was understood, and failure summaries provide a reason.
- **Explicit missing values:** unavailable contact details stay empty, with reasons where supplied.
- **Several inputs:** submit multiple URLs instead of starting a separate run for each.
- **No proxy setup:** you do not need to set up proxies.

## 中文说明

每条介绍一家 Deliveroo 餐厅或一道菜单菜品，含菜品价格，便于比较。在 Deliveroo 设置配送地址后复制链接，再粘贴到“Deliveroo 菜单页或区域页（每行一个）”。

你会得到一份文件，内容来自 Deliveroo 公开菜单页或区域页。菜单链接会先返回一条餐厅记录，再为每道菜返回一条记录；区域链接则每家餐厅返回一条记录。

你可以查看餐厅和菜品名称，并用编号和链接对应条目。菜品记录包含显示的价格，以及列出的描述和菜单分类。餐厅详情显示城市和国家站，菜单记录将菜品与所属餐厅关联。价格和可选餐厅以链接中的配送地址为准。

覆盖英国、法国、意大利、比利时和阿联酋等市场的 Deliveroo 公开页面。

- **餐厅与地点**：你会得到餐厅名称、链接、城市和国家站，每道菜单菜品都关联到所属餐厅。
- **菜品与价格**：菜单菜品记录包含名称和显示的价格，以及页面列出的描述和菜单分类。
- **链接与条目对应**：你会得到编号和页面链接，用来对应所提供菜单页或区域页中的餐厅和菜品。

**用法**

- 筛选菜品记录，比较菜单价格。
- 按城市统计餐厅数量，比较所选地区。
- 按餐厅给菜品分组，比较菜单的菜品数量。

**限制**

- 每个订单可粘贴最多 20 个菜单或区域链接，并选择 1 至 100,000 条。
- 请保留每个链接中的 geohash= 部分以保留配送区域；缺少它的菜单链接会按伦敦地址读取。
- 不含 Deliveroo Hop 生鲜杂货、骑手详情、经理私人联系方式和内部佣金数字，也不代你订餐。

## Input parameters

All 23 parameters of the Apify Actor `lentic_clockss/deliveroo-scraper` (from its input schema).

| Parameter | Title | Type | Default / allowed | What it does |
|---|---|---|---|---|
| `mode` | Mode | string | default `"auto"`; one of `auto`, `restaurants`, `menu`, `cities`, `cuisines`, `brands`, `zones`, `startUrls`, `countryInfo` | Use Auto to select a mode from the target fields you fill. Choose an explicit mode only when you want to override that selection. Market contact info (countryInfo) needs no other fields: it returns one support-contact row per Deliveroo market, all 15 markets by default unless capped by maxResults. |
| `startUrls` | Start URLs | array | — | Deliveroo links: restaurant lists, menus, city, cuisine, brand or zone pages. Each link is one input with its own maxResults. |
| `menuUrl` | Menu URL | string | — | Full Deliveroo restaurant menu URL. Use this instead of supplying citySlug, neighborhoodSlug, and restaurantSlug separately. |
| `restaurantSlug` | Restaurant slug | string | — | Restaurant identifier from its Deliveroo menu URL, such as cay-tre. For menu mode, also supply the correct city and neighborhood. |
| `brandSlug` | Brand slug | string | — | Brand identifier from a Deliveroo brand URL, such as pizza-express. Selects brand-page restaurant discovery in Auto mode. |
| `zoneSlug` | Zone slug | string | — | Delivery-zone identifier from a Deliveroo zone URL, such as soho. Selects zone-page restaurant discovery in Auto mode. |
| `cuisineSlug` | Cuisine slug | string | — | Cuisine identifier from Deliveroo, such as burgers-takeaway. Short forms such as burger and pizza can resolve to matching cuisine identifiers. |
| `citySlug` | City slug | string | — | City as it appears in Deliveroo links, e.g. london, paris, dubai. With neighborhood and geohash it lists the restaurants delivering there; alone it lists the city page. |
| `neighborhoodSlug` | Neighborhood slug | string | — | Neighborhood as it appears in Deliveroo links, e.g. islington. Needed with city and geohash for restaurants, and with city and restaurant name for a menu. |
| `geohash` | Geohash | string | — | Delivery location geohash, e.g. gcpvjmebpbm2 (London, Islington). Needed with city and neighborhood for restaurants. |
| `market` | Market | string | default `"uk"`; one of `uk`, `ie`, `fr`, `be`, `it`, `es`, `nl`, `ae`, `kw`, `sg`, `hk` | Deliveroo country-site code. The locale field is an alias; gb maps to uk. A selectable market does not guarantee live page availability. |
| `maxResults` | Max results per location or URL | integer | default `70`; 1–500 | Most rows for each location search or start URL. Default 70; larger numbers are collected in parts of 70. Restaurant and menu-item rows count together. The whole run stops at your maximum total charge. Free Apify plan: up to 200 rows per run and 10 runs of this Actor (limits set by the Actor developer). |
| `includeMenuItems` | Include menu items | boolean | default `false` | Add each menu item as a separately billed row when reading a menu page. Off by default; restaurant and item rows share maxResults. |
| `maxMenuItemsPerRestaurant` | Menu items per restaurant | integer | default `25`; 0–200 | Maximum menu-item rows for one restaurant. Restaurant and item rows still share maxResults; this setting does not increase that limit. |
| `enrichDetails` | Enrich restaurant details | boolean | default `true` | Add available merchant address and organization information from restaurant menu pages. Enabled by default; turn off to skip this additional detail collection. |
| `includeReviews` | Include reviews | boolean | default `false` | Add public restaurant reviews as separately billed rows when reading a menu or restaurant page. Off by default; restaurant, menu-item, and review rows share maxResults. |
| `maxReviewsPerRestaurant` | Reviews per restaurant | integer | default `20`; 0–200 | Maximum review rows for one restaurant. Shares maxResults with restaurant and menu-item rows. |
| `reviewSort` | Review sort order | string | default `"newest"`; one of `newest`, `oldest`, `highest_rated`, `lowest_rated` | Sort order for collected restaurant reviews when Include reviews is enabled. |
| `includeFees` | Include fees | boolean | default `false` | Include available delivery, service, and small-order fee labels on UK menu rows. Off by default. |
| `locale` | Locale (alias of market) | string | — | Alternative name for market. Use a country-site code such as fr; gb is accepted as uk. |
| `proxyCountry` | Country override | string | — | Optional two-letter country override. Normally leave unset to use the country selected by market; uk uses gb. |
| `workerBaseUrl` | Developer test setting | string | — | Leave empty. Used only by the developer for testing. |
| `cursor` | Continue from cursor | string | — | Continue a run that stopped at its time limit or was aborted gracefully: paste RUN_SUMMARY.nextCursor from that run and keep the rest of the input the same. A cursor works once and is valid for 6 hours. Usually leave empty. |

### Example input

**Example input**

```json
{
  "mode": "restaurants",
  "citySlug": "london",
  "neighborhoodSlug": "islington",
  "geohash": "gcpvjmebpbm2",
  "maxResults": 3
}
```

**Example input**

```json
{
  "menuUrl": "https://deliveroo.co.uk/menu/london/islington/cay-tre",
  "includeMenuItems": true,
  "maxResults": 5
}
```

**Example input**

```json
{
  "mode": "cities",
  "citySlug": "london",
  "maxResults": 3
}
```

## Output fields

| Field | Type | Title | Description |
|---|---|---|---|
| `rowType` | string \| null |  | Entity type. Restaurant listings, menu headers, and restaurant links use restaurant; individual menu items use menuItem; restaurant reviews use review; countryInfo rows use market_contact. |
| `id` | string \| null |  | Entity identifier used with rowType for deduplication. |
| `itemType` | string \| null |  | Original row shape, such as restaurant, restaurant_menu, restaurant_seed, menu_item, review, or market_contact. |
| `source` | string \| null |  | Deliveroo country-site hostname associated with the row. |
| `market` | string \| null |  | Deliveroo country-site code. |
| `domain` | string \| null |  | Deliveroo country-site hostname. |
| `uuid` | string \| null |  | Deliveroo identifier, when supplied. |
| `drnId` | string \| null |  | Deliveroo resource identifier, when supplied. |
| `title` | string \| null |  | Display title of the restaurant or menu item. |
| `name` | string \| null |  | Display name of the restaurant or menu item. |
| `uname` | string \| null |  | Restaurant identifier used in its Deliveroo URL. |
| `url` | string \| null |  | Deliveroo restaurant URL. Menu-item rows use the parent restaurant URL. |
| `pageUrl` | string \| null |  | Deliveroo page associated with collection of this row. |
| `imageUrl` | string \| null |  | Image URL, when supplied by the page. |
| `distance` | string \| null |  | Displayed distance text, when available. |
| `eta` | string \| null |  | Displayed delivery-time text, when available. |
| `citySlug` | string \| null |  | Restaurant city identifier, when known. |
| `neighborhoodSlug` | string \| null |  | Restaurant neighborhood identifier, when known. |
| `geohash` | string \| null |  | Restaurant location code, when supplied. Use searchGeohash for the delivery query point instead. |
| `lat` | number \| null |  | Restaurant latitude, when supplied. The delivery query latitude is stored separately in searchLat. |
| `lon` | number \| null |  | Restaurant longitude, when supplied. The delivery query longitude is stored separately in searchLon. |
| `searchCity` | string \| null |  | City of the query location that produced this row (not the restaurant's location). |
| `searchNeighborhood` | string \| null |  | Neighborhood of the query location that produced this row (not the restaurant's location). |
| `searchGeohash` | string \| null |  | Geohash of the query location that produced this row (not the restaurant's location). |
| `searchLat` | number \| null |  | Latitude of the query location that produced this row (not the restaurant's location). |
| `searchLon` | number \| null |  | Longitude of the query location that produced this row (not the restaurant's location). |
| `rooTemplateId` | string \| null |  | Deliveroo identifier for the listing display template, when supplied. |
| `trackingId` | string \| null |  | Deliveroo identifier attached to the listing card, when supplied. |
| `menuId` | string \| null |  | Restaurant menu identifier, when available on a menu page. |
| `brandDrnId` | string \| null |  | Deliveroo brand identifier, when available on a menu page. |
| `currencyCode` | string \| null |  | Currency code supplied with the restaurant menu. |
| `currencySymbol` | string \| null |  | Display currency symbol supplied with the restaurant menu. |
| `menuDisabled` | boolean \| null |  | Whether the restaurant menu is marked unavailable. |
| `deliversToCustomerLocation` | boolean \| null |  | Whether the restaurant is marked as delivering to the query location. |
| `fulfillmentType` | string \| null |  | Fulfillment option, such as delivery or collection, when supplied. |
| `branchType` | string \| null |  | Business type, such as restaurant or grocery, when supplied. |
| `location` | object \| null |  | Restaurant location details supplied by a menu page; may include address or coordinates. |
| `categoryCount` | integer \| null |  | Number of menu categories reported by the restaurant menu. |
| `itemCount` | integer \| null |  | Number of menu items reported by the restaurant menu, not the number of delivered rows. |
| `modifierGroupCount` | integer \| null |  | Number of menu option groups reported by the restaurant menu. |
| `seedFrom` | string \| null |  | Discovery-page URL associated with a restaurant link. |
| `cuisineSlug` | string \| null |  | Resolved cuisine identifier, such as burgers-takeaway. |
| `cuisineSlugInput` | string \| null |  | Cuisine identifier originally supplied, before normalization. |
| `acquisition` | string \| null |  | Provenance label associated with a restaurant row. This does not establish field completeness. |
| `offer` | string \| null |  | Displayed offer text, when available. May be empty. |
| `priceCategory` | string \| null |  | Displayed price category, such as a currency symbol. May be empty. |
| `ratingText` | string \| null |  | Displayed rating text, when available. May be empty. |
| `ratingPercent` | number \| null |  | Numeric rating percentage, when supplied. May be empty. |
| `categories` | array \| null |  | Restaurant category names, when available. |
| `deliveryStatus` | string \| null |  | Delivery availability status, when supplied. |
| `detailEnriched` | boolean \| null |  | Whether additional restaurant details were obtained. Unsuccessful detail collection can leave this false and an explanation in leadAbsences. |
| `detailUrl` | string \| null |  | Restaurant detail URL used for successful detail enrichment. |
| `description` | string \| null |  | Menu-item description, when available. |
| `categoryId` | string \| null |  | Menu category identifier for an item. |
| `categoryName` | string \| null |  | Menu category display name for an item. |
| `priceCode` | string \| null |  | Price code supplied for the menu item. |
| `priceFractional` | number \| integer \| null |  | Menu-item price in fractional currency units. |
| `priceFormatted` | string \| null |  | Formatted menu-item price, including the displayed currency symbol. |
| `available` | boolean \| null |  | Menu-item availability flag, when supplied. |
| `modifierGroupIds` | array \| null |  | Menu option-group identifiers associated with an item. |
| `restaurantId` | string \| null |  | Parent restaurant entity identifier on menu-item rows; the restaurant identity on restaurant rows. |
| `restaurantDrnId` | string \| null |  | Parent restaurant Deliveroo resource identifier, when available. |
| `restaurantName` | string \| null |  | Parent restaurant display name. |
| `restaurantUrl` | string \| null |  | Parent restaurant Deliveroo URL. |
| `restaurantCity` | string \| null |  | Parent restaurant city identifier, when known. |
| `restaurantNeighborhood` | string \| null |  | Parent restaurant neighborhood identifier, when known. |
| `restaurantMarket` | string \| null |  | Parent restaurant country-site code. |
| `restaurantAddress` | object \| null |  | Parent restaurant address, when supplied. |
| `restaurantGeo` | object \| null |  | Parent restaurant coordinates, when supplied. |
| `etaUnit` | string \| null |  | Unit of the displayed delivery time, when supplied. |
| `rating` | string \| null |  | Displayed restaurant rating value, when available. |
| `ratingCount` | string \| null |  | Displayed number of ratings, when available. |
| `promotionalTag` | string \| null |  | Promotional label shown on the listing card, when available. |
| `dishCount` | integer \| null |  | Number of dishes reported by the restaurant menu. |
| `optionRecordCount` | integer \| null |  | Number of menu option records reported by the restaurant menu. |
| `menuPaginationAlarm` | boolean \| null |  | Whether the menu appeared to be cut short by paging; delivered menu items may be incomplete. |
| `menuStateKey` | string \| null |  | Deliveroo identifier of the menu state that was read, when supplied. |
| `deliveryFee` | string \| null |  | Displayed delivery fee label, when Include fees is on and the fee is available. |
| `serviceFee` | string \| null |  | Displayed service fee label, when Include fees is on and the fee is available. |
| `smallOrderFee` | string \| null |  | Displayed small-order fee label, when Include fees is on and the fee is available. |
| `basketTotal` | string \| null |  | Displayed basket total used for the fee labels, when available. |
| `uid` | integer \| string \| null |  | Numeric menu-item identifier, when supplied. |
| `drnUid` | string \| null |  | Deliveroo resource identifier of the menu item, when supplied. |
| `popular` | boolean \| null |  | Whether the menu item is marked popular. |
| `stockCount` | integer \| null |  | Remaining stock count for the menu item, when supplied. |
| `dietaryInformation` | object \| array \| string \| null |  | Dietary information supplied for the menu item. |
| `dietaryTags` | array \| null |  | Dietary labels for the menu item, such as vegan or vegetarian. |
| `isSponsored` | boolean \| null |  | Whether the menu item is shown as sponsored. |
| `inStorePrice` | boolean \| null |  | Whether the menu-item price is marked as the in-store price. |
| `productMeta` | string \| null |  | Product details text supplied for the menu item, such as size or weight. |
| `productMetaShort` | string \| null |  | Short product details text supplied for the menu item. |
| `offerText` | string \| null |  | Offer text shown on the menu item, when available. |
| `offerTag` | string \| null |  | Offer label shown on the menu item, when available. |
| `priceDiscountedFractional` | number \| integer \| null |  | Discounted menu-item price in fractional currency units, when discounted. |
| `priceDiscountedFormatted` | string \| null |  | Formatted discounted menu-item price, when discounted. |
| `priceDiscountedCode` | string \| null |  | Currency code of the discounted menu-item price, when discounted. |
| `allergyNotice` | string \| null |  | Allergy notice supplied with the menu item, when available. |
| `bundleInfo` | object \| null |  | Bundle or meal-deal details for the menu item, when supplied. |
| `nutritionalEnergyFormatted` | string \| null |  | Displayed energy value of the menu item, such as kcal, when available. |
| `itemRating` | string \| null |  | Displayed rating of the menu item, when available. |
| `unitOfMeasurementPricing` | string \| object \| null |  | Price per unit of measurement, such as per kg, when supplied. |
| `unitOfMeasurementPricingContentDescription` | string \| null |  | Description of the unit-of-measurement price, when supplied. |
| `marketCode` | string \| null |  | Deliveroo market code on market contact rows. |
| `isoAlpha2` | string \| null |  | Two-letter country code of the market. |
| `localizedName` | string \| null |  | Market name in the local language. |
| `isServiced` | boolean \| null |  | Whether Deliveroo marks the market as serviced. |
| `hidden` | boolean \| null |  | Whether Deliveroo marks the market as hidden. |
| `host` | string \| null |  | Deliveroo country-site hostname of the market. |
| `tld` | string \| null |  | Top-level domain of the market country site. |
| `universalLink` | string \| null |  | App link host for the market, when supplied. |
| `supportsPostcodes` | boolean \| null |  | Whether the market uses postcodes for delivery locations. |
| `cookieConsentScript` | string \| null |  | Cookie-consent script identifier for the market, when supplied. |
| `variant` | string \| null |  | Configuration variant reported for the market, when supplied. |
| `supportEmail` | string \| null |  | Public customer support email for the market. |
| `supportCorporateEmail` | string \| null |  | Public corporate support email for the market. |
| `supportPhone` | string \| null |  | Public customer support phone for the market. |
| `supportCorporatePhone` | string \| null |  | Public corporate support phone for the market. |
| `feedbackAndroidEmail` | string \| null |  | Public Android app feedback email for the market. |
| `feedbackIosEmail` | string \| null |  | Public iOS app feedback email for the market. |
| `careersLink` | string \| null |  | Careers page link for the market. |
| `newsroomLink` | string \| null |  | Newsroom link for the market. |
| `blog` | boolean \| string \| null |  | Whether the market exposes a public blog (or its link). |
| `instagram` | string \| null |  | Instagram link for the market. |
| `starRating` | number \| integer \| null |  | Star rating given in the review. |
| `totalStars` | integer \| null |  | Maximum number of stars on the rating scale. |
| `textComment` | string \| null |  | Review text, when the reviewer wrote one. |
| `reviewDate` | string \| null |  | Review date as supplied by Deliveroo. |
| `reviewTags` | array \| null |  | Tags attached to the review. |
| `reviewerDisplayName` | string \| null |  | Public display name of the reviewer, when shown. |
| `reviewerUsername` | string \| null |  | Public username of the reviewer, when shown. |
| `reviewerAvatarUrl` | string \| null |  | Reviewer avatar image URL, when shown. |
| `averageRating` | string \| number \| null |  | Restaurant average rating shown with the reviews. |
| `reviewCount` | string \| integer \| null |  | Restaurant review count shown with the reviews. |
| `scrapedAt` | string \| null |  | ISO-formatted timestamp when the row was emitted. |
| `phones` | array \| null |  | Merchant phone numbers, when available. The examined UK public pages did not expose them. |
| `emails` | array \| null |  | Merchant email addresses, when available. The examined UK public pages did not expose them. |
| `address` | object \| null |  | Structured merchant address, when supplied by a restaurant detail page. |
| `geo` | object \| null |  | Merchant coordinates, when supplied. Delivery query coordinates remain in the search location fields. |
| `person` | object \| null |  | Named merchant contact, when available. The examined UK public pages did not expose one. |
| `org` | object \| null |  | Merchant organization name and identity, when supplied. |
| `web` | object \| null |  | Merchant-owned website and social links, when available. Deliveroo platform links are excluded. |
| `leadSource` | string \| null |  | Page context that supplied merchant information; search denotes listings and detail denotes restaurant details. |
| `leadReveal` | string \| null |  | How merchant information was made available. A value of absent means no contact-reveal control was observed. |
| `leadAbsences` | object \| null |  | Reasons individual merchant fields are empty, including unavailable information, inaccessible details, or unverified coverage. Reason text can vary by market. |

## Sample preview

All 3 rows of the free sample, one column per line; personal contact columns removed and emails masked. [Full sample CSV](https://shop.opendata.best/samples/deliveroo-menus.csv)

| Column | Row 1 | Row 2 | Row 3 |
|---|---|---|---|
| `itemType` | restaurant_menu | menu_item | menu_item |
| `drnId` | e831672c-bc8e-4270-bcd3-1a810a8a11ab | c569838e-2b2c-4f15-b58f-05d5fc8dfcf0 | 055f2d1c-5635-4e7b-be7a-5d88c274867c |
| `uuid` | e831672c-bc8e-4270-bcd3-1a810a8a11ab | c569838e-2b2c-4f15-b58f-05d5fc8dfcf0 | 055f2d1c-5635-4e7b-be7a-5d88c274867c |
| `title` | McDonald's - ISLINGTON | The Home Alone Big Mac® Large Meal | The Home Alone Big Mac® Medium Meal |
| `name` | McDonald's - ISLINGTON | The Home Alone Big Mac® Large Meal | The Home Alone Big Mac® Medium Meal |
| `uname` | mcdonalds-0329-islington |  |  |
| `menuId` | 2014410 |  |  |
| `brandDrnId` | a063c466-d195-475a-8050-703efcd7d8d1 |  |  |
| `url` | https://deliveroo.co.uk/menu/london/angel/mcdonalds-0329-islington | https://deliveroo.co.uk/menu/london/angel/mcdonalds-0329-islington | https://deliveroo.co.uk/menu/london/angel/mcdonalds-0329-islington |
| `currencyCode` | GBP |  |  |
| `currencySymbol` | £ |  |  |
| `menuDisabled` | false |  |  |
| `deliversToCustomerLocation` | true |  |  |
| `fulfillmentType` | DELIVEROO |  |  |
| `branchType` | RESTAURANT |  |  |
| `location` | {"cityId":1,"zoneId":6,"address":{"address1":"67 CHAPEL MARKET, London, N19ER",… |  |  |
| `categoryCount` | 13 |  |  |
| `dishCount` | 171 |  |  |
| `optionRecordCount` | 722 |  |  |
| `modifierGroupCount` | 167 |  |  |
| `menuPaginationAlarm` | false |  |  |
| `menuStateKey` | bf8883727a456d34b30e5d91 |  |  |
| `citySlug` | london | london | london |
| `neighborhoodSlug` | angel | angel | angel |
| `market` | uk | uk | uk |
| `domain` | deliveroo.co.uk | deliveroo.co.uk | deliveroo.co.uk |
| `source` | deliveroo.co.uk | deliveroo.co.uk | deliveroo.co.uk |
| `address` | {"street":"67 CHAPEL MARKET","unit":null,"locality":"London","region":null,"pos… | {"street":"67 CHAPEL MARKET","unit":null,"locality":"London","region":null,"pos… | {"street":"67 CHAPEL MARKET","unit":null,"locality":"London","region":null,"pos… |
| `geo` |  |  |  |
| `org` | {"name":"McDonald's - ISLINGTON","id":"445581"} | {"name":"McDonald's - ISLINGTON","id":"445581"} | {"name":"McDonald's - ISLINGTON","id":"445581"} |
| `web` | {"website":null,"socials":[]} | {"website":null,"socials":[]} | {"website":null,"socials":[]} |
| `leadSource` | detail | detail | detail |
| `leadReveal` | visible | visible | visible |
| `leadAbsences` | {"phones":"not_verified (detail surface opened)","emails":"not_verified (detail… | {"phones":"not_verified (detail surface opened)","emails":"not_verified (detail… | {"phones":"not_verified (detail surface opened)","emails":"not_verified (detail… |
| `scrapedAt` | 2026-11-26T00:07:06Z | 2026-11-26T00:07:06Z | 2026-11-26T00:07:06Z |
| `pageUrl` | https://deliveroo.co.uk/menu/London/angel/mcdonalds-0329-islington?day=today&ge… | https://deliveroo.co.uk/menu/London/angel/mcdonalds-0329-islington?day=today&ge… | https://deliveroo.co.uk/menu/London/angel/mcdonalds-0329-islington?day=today&ge… |
| `rowType` | restaurant | menuItem | menuItem |
| `id` | e831672c-bc8e-4270-bcd3-1a810a8a11ab | e831672c-bc8e-4270-bcd3-1a810a8a11ab:c569838e-2b2c-4f15-b58f-05d5fc8dfcf0 | e831672c-bc8e-4270-bcd3-1a810a8a11ab:055f2d1c-5635-4e7b-be7a-5d88c274867c |
| `restaurantId` | e831672c-bc8e-4270-bcd3-1a810a8a11ab | e831672c-bc8e-4270-bcd3-1a810a8a11ab | e831672c-bc8e-4270-bcd3-1a810a8a11ab |
| `restaurantDrnId` | e831672c-bc8e-4270-bcd3-1a810a8a11ab | e831672c-bc8e-4270-bcd3-1a810a8a11ab | e831672c-bc8e-4270-bcd3-1a810a8a11ab |
| `restaurantName` | McDonald's - ISLINGTON | McDonald's - ISLINGTON | McDonald's - ISLINGTON |
| `restaurantUrl` | https://deliveroo.co.uk/menu/london/angel/mcdonalds-0329-islington | https://deliveroo.co.uk/menu/london/angel/mcdonalds-0329-islington | https://deliveroo.co.uk/menu/london/angel/mcdonalds-0329-islington |
| `restaurantCity` | london | london | london |
| `restaurantNeighborhood` | angel | angel | angel |
| `restaurantMarket` | uk | uk | uk |
| `restaurantAddress` | {"street":"67 CHAPEL MARKET","unit":null,"locality":"London","region":null,"pos… | {"street":"67 CHAPEL MARKET","unit":null,"locality":"London","region":null,"pos… | {"street":"67 CHAPEL MARKET","unit":null,"locality":"London","region":null,"pos… |
| `uid` |  | 2788110554 | 2788110500 |
| `drnUid` |  | b46e5519-4fd5-4e40-bf55-a5b97dab07f6 | 88c58d6f-dc83-4014-9f27-8eb56117e68f |
| `popular` |  | false | false |
| `stockCount` |  |  |  |
| `dietaryInformation` |  |  |  |
| `dietaryTags` |  |  |  |
| `isSponsored` |  | false | false |
| `inStorePrice` |  | false | false |
| `productMeta` |  | 965 kcal | 859 kcal |
| `productMetaShort` |  | 965 kcal | 859 kcal |
| `offerText` |  |  |  |
| `offerTag` |  |  |  |
| `unitOfMeasurementPricing` |  |  |  |
| `unitOfMeasurementPricingContentDescription` |  |  |  |
| `priceDiscountedFractional` |  |  |  |
| `priceDiscountedFormatted` |  |  |  |
| `priceDiscountedCode` |  |  |  |
| `allergyNotice` |  | Questions about allergens, ingredients or cooking methods? Please contact the r… | Questions about allergens, ingredients or cooking methods? Please contact the r… |
| `bundleInfo` |  |  |  |
| `nutritionalEnergyFormatted` |  | 965 kcal | 859 kcal |
| `itemRating` |  |  |  |
| `description` |  | Big Mac® served with Fries or Pizza McShaker® Fries plus your choice of drink, … | Big Mac® served with Fries or Pizza McShaker® Fries plus your choice of drink, … |
| `categoryId` |  | 145908170 | 145908170 |
| `categoryName` |  | Home Alone | Home Alone |
| `priceCode` |  | GBP | GBP |
| `priceFractional` |  | 1169 | 1099 |
| `priceFormatted` |  | £11.69 | £10.99 |
| `available` |  | true | true |
| `modifierGroupIds` |  | ["2968854818","2962246854","2962246943","2962246871","2962246916","2962246940"] | ["2968854816","2962246912","2962246836","2962246899","2962246916","2962246940"] |
| `imageUrl` |  | https://rs-menus-api.roocdn.com/images/02d6a401-499e-4414-b322-f8e81ca76c4e/ima… | https://rs-menus-api.roocdn.com/images/cc8dfc48-76a0-4304-9f77-0608dc680ed0/ima… |

Restaurants and dish prices follow the delivery address in your links at collection time; private manager contacts are excluded.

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
Use the OpenData MCP server to collect Deliveroo Restaurants & Menus data. Request: Deliveroo menu or area pages, one per line: https://deliveroo.co.uk/restaurants/london/islington?geohash=gcpvjmebpbm2. Return up to 20 rows (one row per entity) as a table with these columns: itemType, drnId, uuid, title, name, uname, menuId, brandDrnId, url, currencyCode. Tell me how many rows were delivered and what they cost before showing them.
```

**Prompt to analyse the CSV**

```text
I attached a CSV export of Deliveroo Restaurants & Menus (76 columns, one row per entity). Filter for dish rows to compare menu prices. Count restaurants by city to compare the areas you selected. Group dishes by restaurant to compare menu sizes. Use only the values in the file and point out empty columns instead of guessing. Note: Restaurants and dish prices follow the delivery address in your links at collection time; private manager contacts are excluded.
```

## n8n, Clay and Make

All three run `lentic_clockss/deliveroo-scraper` with your Apify token; cap spending with `maxTotalChargeUsd`.

**Apify API**

```bash
curl -X POST "https://api.apify.com/v2/acts/lentic_clockss~deliveroo-scraper/run-sync-get-dataset-items?maxTotalChargeUsd=1" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"mode": "restaurants", "citySlug": "london", "neighborhoodSlug": "islington", "geohash": "gcpvjmebpbm2", "maxResults": 3}'
```

**n8n**: Apify node ([integration docs](https://docs.apify.com/platform/integrations/n8n)) → *Run an Actor and get dataset* → Actor `lentic_clockss/deliveroo-scraper` → paste the example input. Or the [n8n-nodes-opendata-actors](https://github.com/kaneliu120/n8n-nodes-opendata-actors) community node with *Max Total Charge (USD)* (`maxTotalChargeUsd`, default $1).

**Clay**: *Run Apify Actor* ([Clay × Apify](https://www.clay.com/integrations/data-provider/apify)); replace the `{{…}}` placeholder with a column reference.

```json
{
  "actorId": "lentic_clockss/deliveroo-scraper",
  "input": {
    "mode": "restaurants",
    "citySlug": "london",
    "neighborhoodSlug": "islington",
    "geohash": "gcpvjmebpbm2",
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

### How much does it cost to scrape Deliveroo?

The Actor uses pay-per-event pricing. Platform usage is included in these prices.

| Apify plan | Start event per GB, minimum one | Price per row | Price per 1,000 rows |
| --- | --- | --- | --- |
| Free | $0.005 | $0.003 | $3.00 |
| Starter | $0.005 | $0.0027 | $2.70 |
| Scale | $0.005 | $0.0024 | $2.40 |
| Business | $0.005 | $0.0021 | $2.10 |
| Platinum | $0.005 | $0.0021 | $2.10 |
| Diamond | $0.005 | $0.0021 | $2.10 |

The default memory is 1024 MB, so the start fee is $0.005. Menu-item and restaurant rows have the same price. Detail enrichment does not have a separate event charge.

- `maxResults` applies to each location or URL. It defaults to 70; larger requests are collected in parts of 70, up to the input maximum of 500.
- Parent restaurant and menu-item rows share that limit. With `maxResults: 5`, a menu can deliver one restaurant row and at most four item rows.
- The Free Apify plan is limited to 200 rows per run and 10 runs of this Actor. These limits are set by the publisher.
- The whole run is also capped by **Maximum cost per run**, set with `maxTotalChargeUsd` in the API run options, not inside the Actor input.
- The Apify Free plan includes **$5.00** in monthly usage credit (about **1,666 rows** at `$0.003` per row across Free-plan runs capped at 200 rows per run).

Example: 3 delivered rows on the Free plan at 1024 MB cost `3 × $0.003 + $0.005 = $0.014`. Five delivered rows, including menu items, cost `$0.020`. The row limit is a maximum, not a promise that enough matching restaurants exist.

### Limitations

- You can paste up to 20 menu or area links per order and request 1 to 100,000 rows.
- Keep the geohash= part of each link to preserve its delivery area; a menu link without it is read as a London address.
- Deliveroo Hop grocery, rider details, private manager contacts, internal commission figures and meal orders on your behalf are excluded.

- Market selection does not guarantee live coverage; non-UK merchant contact coverage is not guaranteed.
- Use current Deliveroo URLs rather than swapping domains between countries.
- Menus are point-in-time snapshots; menu-item links point to the restaurant page.
- Phone numbers, emails, named contacts, and merchant websites are absent from most public pages and are not promised.
- Discovery pages (cities, brands, zones) are not complete directories.
- A plain (not graceful) abort stops the run immediately and delivers nothing.

## FAQ

**What information is in the Deliveroo menu file?**

Each row describes a restaurant or menu dish, with its name, identifying number and page link. Dish rows include the displayed price, with descriptions and menu categories when listed. City and country details show where the results came from, and dishes link back to their restaurant. Area pages return restaurants rather than dishes. The sample on this page shows the exact column names.

**How do I choose the area or restaurant for Deliveroo menus?**

Paste the link of a Deliveroo menu or area page, copied from your browser after you enter a delivery address on Deliveroo; up to 20 links per order, one per line. A menu page (with /menu/ in the link) gives one row for the restaurant followed by one row per dish with its price; an area page (with /restaurants/ in the link) gives one row per restaurant. Keep the geohash= part of the link: a menu link without it is read as a London address.

**Which Deliveroo countries are covered, and is Hop grocery included?**

The file covers public Deliveroo country sites in its markets, such as the UK, France, Italy, Belgium and the UAE. Restaurant menus and area lists are covered; Deliveroo Hop grocery is not part of this file. Restaurants and delivery fees follow the delivery address behind the links you paste. Rider data and manager contacts are never collected. You can order 1 to 100,000 rows.

**Can I get a full Paris restaurant menu with dish prices from Deliveroo?**

Yes. Paste the link of a Paris restaurant's menu page. Each dish comes as its own row with a name, displayed price and identifying number. To compare areas, paste area links from several cities and group the rows by country and city.

**How long does a Deliveroo menu file take?**

Menus are collected after you pay, so dishes and prices are those listed for the address in your links at that time. Most orders arrive within 24–48 hours of payment and all within 72 hours. If fewer restaurants or dishes match than you paid for, the amount for the missing rows is credited to your account balance automatically.

**Is it legal to scrape Deliveroo?**

This Actor targets publicly reachable data. You are responsible for complying with Deliveroo's terms and applicable data-protection law.

**Why did my run end as ABORTED?**

Runs no longer pause as ABORTED when the timeout is too short; they end SUCCEEDED with partial results, as described above. ABORTED means the run was aborted. Use Abort gracefully to keep the rows collected so far and get a cursor.

**How many results can I get?**

Set maxResults from 1 to 500 per location or URL. The charge cap, Free-plan limits, available matches, and deduplication can reduce the final count. Restaurant, menu-item, and review rows share this limit.

**Why are some fields empty?**

Fields vary by market and page. Inspect leadAbsences and detailEnriched ; empty contact fields do not mean a business has no phone or email.

**Why do I need a geohash?**

restaurants requires a delivery query point ( citySlug , neighborhoodSlug , geohash ). Use cities for broader discovery without a geohash.

**What records explain the run?**

The default key-value store writes INPUT_REPORT , INPUT_ECHO , RUN_SUMMARY , and ERROR_SUMMARY on failure.

## Related food delivery sources

- [DoorDash Restaurants | Ratings, Price Ranges & Delivery Fees](doordash-com.md)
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
