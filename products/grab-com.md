# GrabFood Restaurants & GrabMart Shops | Ratings & Fees

**GrabFood 餐厅与 GrabMart 商店｜评分与配送费**

Food delivery / 外卖 · Source: food.grab.com · Full web page: [https://kaneliu120.github.io/datasets/grab-com/](https://kaneliu120.github.io/datasets/grab-com/)

A spreadsheet of GrabFood restaurants and GrabMart shops in Southeast Asian cities. Compare customer ratings and delivery costs and times, with links to the places found after you order.

| | |
|---|---|
| Coverage | GrabFood restaurants, menus and GrabMart grocery products across eight Southeast Asian markets, one row per entity. |
| Collection modes | Auto (infer from the fields you fill) (`auto`), Search by keyword (`search`), Restaurant (one restaurant page) (`restaurant`), GrabMart feed (`mart`), GrabMart items (sitemap) (`mart_items`), GrabMart item (one product) (`mart_item`), GrabMart merchants (sitemap) (`mart_merchants`), Chain / brand (`chain`), Cuisine page (`cuisine`), Recommended (`recommended`), Start URLs (`startUrls`), Discover categories (`discoverCategories`) |
| Markets (8) | Singapore, Malaysia, Philippines, Thailand, Vietnam, Indonesia, Cambodia, Myanmar |
| Row contract | 1 row = 1 entity. Each row is one GrabFood restaurant or GrabMart shop, with delivery details to compare. |
| Output fields | 166 documented; free sample has 10 columns |
| Order size | 1–100,000 rows per shop order (default 200) |

## Where to get it

| Channel | Link |
|---|---|
| OpenData Shop | [Order as CSV or Excel (English product page)](https://shop.opendata.best/products/grab-menus) |
| OpenData Shop | [中文商品页](https://shop.opendata.best/products/grab-menus?lang=zh) |
| Free sample | [Online sample preview](https://shop.opendata.best/samples/grab-menus) |
| Free sample | [Download the sample CSV (no login)](https://shop.opendata.best/samples/grab-menus.csv) |
| Claude | [Connect Claude to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-claude) |
| Gemini | [Connect Gemini CLI to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-gemini) |
| MCP gateway | [OpenAPI description of this source's MCP tool](https://ai.opendata.best/s/grab-com/openapi.json) |
| Apify Store | [Apify Actor grab-scraper](https://apify.com/lentic_clockss/grab-scraper) |
| x402 (USDC on Base) | [OpenAPI description, pay per row without an account](https://x402.opendata.best/s/grab-com/openapi.json) |
| RapidAPI | [RapidAPI listing (Food Delivery Data team)](https://rapidapi.com/opendata-best-food-delivery-data/api/grabfood-menus-and-grabmart-catalog) |
| API.market | [API.market listing](https://api.market/store/opendata-best/grab-food-mart) |
| APIHub.io gateway | [OpenAPI 3.0 description of the APIHub.io gateway](https://ah-grab-com.opendata.best/s/grab-com/openapi.json) |
| n8n | [n8n-nodes-opendata-actors (OpenData Catalog node, source grab-com)](https://www.npmjs.com/package/n8n-nodes-opendata-actors) |
| Wiki | [Encyclopedia article for this Actor / Worker](https://kaneliu120.github.io/wiki/actors/grab-com/) |
| Wiki | [Directory of all public Apify Actors and Workers](https://kaneliu120.github.io/wiki/apify-actors/) |
| Hugging Face | [Sample CSV on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/samples/grab-menus.csv) |
| Hugging Face | [Product documentation on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/products/grab-com.md) |
| Web page | [https://kaneliu120.github.io/datasets/grab-com/](https://kaneliu120.github.io/datasets/grab-com/) |

MCP endpoint for this source: `https://ai.opendata.best/s/grab-com/mcp` · all sources: `https://ai.opendata.best/mcp` (MCP clients only).

API.market native MCP endpoint: `https://api.market/api/mcp/opendata-best/grab-food-mart` (API.market key required).

x402 pay-per-call endpoint: `https://x402.opendata.best/s/grab-com/v1/search` (402 quote, USDC on Base).

## Overview

You get a file with one row per restaurant or shop, read from public GrabFood and GrabMart pages around your chosen city.

You can see place names and cuisines, with restaurant or shop reference numbers and links to their pages. You can compare ratings, delivery fees in local currency and estimated delivery times. You can see which country each place belongs to and whether it is a GrabFood restaurant or GrabMart shop.

Coverage includes Singapore, Malaysia, the Philippines, Thailand, Vietnam, Indonesia, Cambodia and Myanmar.

### What the file contains

- **Restaurants and shops.** You can see place names and cuisines, with restaurant or shop reference numbers and links to their pages.
- **Reviews and delivery.** You can compare ratings, delivery fees in local currency and estimated delivery times.
- **Country and service.** You can see which country each place belongs to and whether it is a GrabFood restaurant or GrabMart shop.

### What does Grab Scraper do?

Grab Scraper collects public data from `food.grab.com` and `mart.grab.com` in Singapore (`sg`), Malaysia (`my`), Philippines (`ph`), Thailand (`th`), Vietnam (`vn`), Indonesia (`id`), Cambodia (`kh`), and Myanmar (`mm`). Availability varies by location and mode; see Market coverage. The GrabFood restaurant `directory` mode is unavailable because Grab no longer publishes its public restaurant sitemap.

Optional rows from `includeMenuItems`, `expandBranches`, `emitCuisines`, and `emitPromoLabels` are off by default, billed at the same price, and count toward the input's limit.

### What data can you extract from Grab?

Each row is one entity, identified by `rowType` (`itemType` remains for compatibility). Fields vary by mode and source.

#### Merchants: `restaurant`

GrabFood restaurants, branches, GrabMart merchants, and directory entries.

| Field | Description | Example |
| --- | --- | --- |
| `merchantId` | Grab merchant identifier | `2-C2EYTY3AJ6NZKA` |
| `name` | Merchant name | `Example Kitchen` |
| `url` | Public merchant link | See output example |
| `businessType` | Food or grocery merchant | `FOOD` |
| `countryCode` | Market code in output | `PH` |
| `rating` / `voteCount` | Published rating and votes | `4.6` / `1200` |
| `deliveryFee` / `eta` | Delivery fee and estimate, when supplied | `29` / `30` |
| `cuisine` | Cuisine tags | `Chicken,Pizza` |
| `addressFull` | Public merchant address, when available | `12 Example St, Makati` |
| `latitude` / `longitude` | Merchant coordinates, when supplied | `14.5547` / `121.0244` |
| `directoryOnly` / `nameSource` / `detailStatus` | Directory entry flags | `true` / `url_slug` / `route_shell` |
| `detailUnavailable` | `true` when Grab no longer serves the restaurant's detail or menu page (Thailand) | `true` |
| `chainName` | Chain or brand name, when supplied | `Example Pizza` |

#### Menu products: `menuItem`

| Field | Description | Example |
| --- | --- | --- |
| `itemId` | Menu product identifier, when supplied | `ITEM001` |
| `name` | Product name | `Chicken rice` |
| `section` | Menu section | `Rice meals` |
| `price` / `currency` | Published list price and currency | `120` / `PHP` |
| `restaurantName` / `restaurantCity` | Parent restaurant and its address city | `Example Kitchen` / `Makati` |

#### GrabMart directory products: `martItem`

| Field | Description | Example |
| --- | --- | --- |
| `itemId` | Product identifier | `SGITE2023041907043919153` |
| `slug` | Product URL text | `pokka-green-tea` |
| `url` | Public product link | `https://mart.grab.com/sg/en/item/pokka-green-tea/SGITE2023041907043919153` |
| `lastmod` | Sitemap publication date, not price-change time | `2026-10-01` |

#### GrabMart product details: `mart_item_detail`

| Field | Description | Example |
| --- | --- | --- |
| `name` / `description` | Product name and description | `Green tea` |
| `priceV2` / `discountedPriceV2` | Structured list and discounted price | `{"amountInMinor": 250}` |
| `available` | Availability supplied by Grab | `true` |
| `barcode` / `SKU` | Barcode and SKU, when supplied | `null` |

#### Categories, promotions, and labels

`category` rows carry `id`, `name`, and `url` (for example `https://food.grab.com/ph/en/cuisines/pizza`). `promo` and `label` rows carry the associated `merchantId` and the published text in `name`.

Merchant rows can also carry `sofEnabled` and `roofTopBannerMessage` (Grab's published flag and banner text). `menuTruncated` / `preloadTruncated` is `true` when a preloaded menu or storefront list was cut short.

Contact fields (`phones`, `emails`, `web`) can be empty; `leadAbsences` marks each `not_verified`, not proven absent. `city` is the requested delivery location, not necessarily the merchant's address.

### How to scrape Grab

1. Open Grab Scraper in Apify Console.
2. Choose `countryCode` and a target such as `keyword`.
3. Set `maxResults` to 3 for a first run.
4. Click **Start**.
5. Download the dataset or read it through the API.

Empty input starts a billed example search for `pizza` in `ph`, capped at 3 rows. With `mode: "auto"`, one target selects its mode; priority is `startUrls`, `restaurantUrl`, `merchantId`, `itemId`, `chainName`, `cuisineSlug`, then `keyword`.

#### Modes

- **`search`:** restaurants for `keyword` (default `pizza`).
- **`restaurant`:** `restaurantUrl` or `merchantId`; `includeMenuItems` adds menu rows.
- **`mart`:** GrabMart merchants, not a full product catalog.
- **`mart_items` / `mart_merchants`:** published product or shop entries, without prices or stock.
- **`mart_item`:** a full product link in `restaurantUrl`, or `itemId` plus `itemSlug`.
- **`chain`, `cuisine`, `recommended`:** by `chainName`, `cuisineSlug`, or delivery location.
- **`startUrls`:** supported restaurant, cuisine, or GrabMart links.
- **`discoverCategories`:** category shortcuts; no target needed.
- ~~**`directory`**~~: **unavailable.** GrabFood no longer publishes the public restaurant sitemap it read (its index and every shard now return HTTP 403). Use `search`, `cuisine`, `chain`, `restaurant`, `startUrls`, or `mart_items`/`mart_merchants` instead.

#### Market coverage

- **Singapore, Malaysia, Philippines, Indonesia (`sg`, `my`, `ph`, `id`):** every mode above except `directory`.
- **Thailand (`th`):** GrabFood listings from `search`, `recommended`, and `discoverCategories`, and all GrabMart modes (`mart`, `mart_merchants`, `mart_items`, `mart_item`). Grab no longer serves Thailand GrabFood restaurant detail or menu pages on the web, so Thailand listing rows carry `detailUnavailable: true` and no menus, and `restaurant` mode or Thailand restaurant links are rejected as an input error. GrabMart links such as `https://mart.grab.com/th/en/...` still work.
- **Vietnam, Cambodia, Myanmar (`vn`, `kh`, `mm`):** GrabFood modes and `mart` search. `mart_items` and `mart_merchants` are rejected as an input error because Grab publishes GrabMart sitemaps only for `sg`, `my`, `ph`, `th`, and `id`.

### What you can do with it

- Sort by delivery fee to compare delivery costs.
- Filter by restaurant or shop to compare the same kind of place.
- Compare ratings alongside estimated delivery times.

### Why use this Grab scraper?

- **Pay per delivered row.** Attempted pages are not charged.
- **Keep delivered data.** A run that reaches its timeout delivers the rows collected so far and gives you a cursor to continue.
- **Inspect problems.** `RUN_SUMMARY` lists notes, warnings, and `failuresByClass`; failures also write `ERROR_SUMMARY`.
- **No invented details.** Missing source fields stay empty; URL-derived names are marked.
- **Several inputs.** Submit many links in one run through `startUrls`.
- **No proxy setup** needed.

## 中文说明

每条是一家 GrabFood 餐厅或 GrabMart 商店，附配送详情，方便比较。填写“菜品、菜系或店名”，选择“Grab 国家”和“城市”，还可选择“餐厅或商店”。

你会得到一份文件，每条是一家餐厅或商店，内容来自你所选城市周边的 GrabFood 和 GrabMart 公开页面。

你可以查看店铺名称和菜系，以及餐厅或商店的识别编号和通向其页面的链接。你可以比较评分、以当地货币计的配送费和预计配送时间。你还可以查看各家店铺属于哪个国家，以及它是 GrabFood 餐厅还是 GrabMart 商店。

覆盖新加坡、马来西亚、菲律宾、泰国、越南、印度尼西亚、柬埔寨和缅甸。

- **餐厅与商店**：你可以查看店铺名称和菜系，以及餐厅或商店的识别编号和页面链接。
- **评价与配送**：你可以比较评分、以当地货币计的配送费和预计配送时间。
- **国家与服务**：你可以查看各家店铺属于哪个国家，以及它是 GrabFood 餐厅还是 GrabMart 商店。

**用法**

- 按配送费排序，比较配送成本。
- 筛选餐厅或商店，比较同类店铺。
- 结合预计配送时间比较评分。

**限制**

- 每笔订单覆盖一个城市周边；Grab 无法识别的城市不会返回任何条目。
- 不包含单道菜品、单品名称和单品价格。
- 不包含网约车行程、司机位置及个人信息、GrabPay 余额、商户私人联系方式，也不代你下单。
- 可要 1 至 100,000 之间任意整数条。

## Input parameters

All 40 parameters of the Apify Actor `lentic_clockss/grab-scraper` (from its input schema).

| Parameter | Title | Type | Default / allowed | What it does |
|---|---|---|---|---|
| `mode` | Mode | string | default `"auto"`; one of `auto`, `search`, `restaurant`, `mart`, `mart_items`, `mart_item`, `mart_merchants`, `chain`, `cuisine`, `recommended`, `startUrls`, `discoverCategories` | Leave on Auto: the mode is picked from the field you fill (Start URLs, Restaurant URL, Merchant ID, Mart item ID, Chain name, Cuisine slug or Keyword). Pick a mode to run feeds that need no target (recommended, discoverCategories, mart_items, mart_merchants). The GrabFood restaurant directory mode is unavailable because Grab no longer publishes its public restaurant sitemap; GrabMart sitemap modes still work. |
| `countryCode` | Country | string | default `"ph"`; one of `sg`, `my`, `ph`, `th`, `vn`, `id`, `kh`, `mm` | Grab market country code |
| `keyword` | Keyword | string | — | What to search for, for example pizza or milk tea. With mode Auto a keyword runs a restaurant search; mart mode uses it for groceries; cuisine mode uses it when Cuisine slug is empty. |
| `startUrls` | Start URLs | array | — | food.grab.com / mart.grab.com links (restaurants, cuisine pages, mart pages). One target per line. |
| `restaurantUrl` | Restaurant URL | string | — | Paste a full GrabFood restaurant link, or a complete GrabMart product link with mode mart_item. Keep the item and merchant identifiers and URL text in the link. |
| `merchantId` | Merchant ID | string | — | Grab merchant identifier. In Auto mode, this selects restaurant details. |
| `itemId` | Mart item ID | string | — | GrabMart product identifier for mart_item mode. Also supply itemSlug, or use a complete product link in restaurantUrl. |
| `chainName` | Chain name | string | — | For mode=chain — brand / chain keyword or slug |
| `cuisineSlug` | Cuisine slug | string | — | For mode=cuisine — e.g. pizza, chicken, mart-delivery |
| `maxResults` | Max results per keyword, URL, or target | integer | default `70`; 1–500 | Most rows for each keyword, start URL, restaurant, cuisine, chain, or directory target. Default 70; larger numbers are collected in parts of 70. Restaurants, menu items, branch merchants, categories, promos, and labels all count together. The whole run stops at your maximum total charge. Free Apify plan: up to 50 rows per run and 3 runs of this Actor (limits set by the Actor developer). |
| `city` | City slug | string | — | Optional delivery city slug (e.g. makati, cebu, chiang-mai, hanoi, bali). Leave empty to use the market's main city. Ignored when latlng is set; restaurant/startUrls URLs from another market use their own market's location. |
| `latlng` | Lat,Lng | string | — | Optional delivery pin as "latitude,longitude" (e.g. 14.5547,121.0244). Overrides city. |
| `businessType` | Business type | string | default `"ALL"`; one of `ALL`, `FOOD`, `MART` | Filter search/recommended results |
| `includeMenuItems` | Include menu items (restaurant pages) | boolean | default `false` | For restaurant mode and restaurant links in startUrls, add menu items as separate billed rows within maxResults. Listing modes return merchants without menu items. |
| `maxMenuItemsPerRestaurant` | Menu items per restaurant | integer | default `25`; 1–200 | Per-restaurant cap. Menu items still count within that input's maxResults budget. |
| `expandBranches` | Expand branch merchants | boolean | default `false` | Include additional branch merchants when available. Each branch is a separately billed row within maxResults. |
| `emitCuisines` | Emit cuisine categories | boolean | default `false` | Include available cuisine tags as separate category rows. Each category row is billed and counts toward maxResults. |
| `emitPromoLabels` | Emit promo / labels | boolean | default `false` | Include available promotions and labels as separate rows. Each row is billed and counts toward maxResults. |
| `merchantSlug` | Merchant slug | string | — | URL slug for restaurant or mart merchant detail |
| `itemSlug` | Mart item slug | string | — | For mode=mart_item — product slug in the item URL path |
| `cuisineId` | Cuisine ID | string | — | Optional cuisine numeric/string id for /cuisines/{slug}/{id} |
| `lang` | Language path | string | default `"en"` | Path locale (en/th/vi/id/ms/zh/km depending on market) |
| `pageSize` | Merchants per page | integer | default `32`; 1–32 | Number of merchants requested per page, from 1 to 32. Continuing with a cursor retains its saved page size. |
| `cursor` | Continue from cursor | string | — | Paste RUN_SUMMARY.nextCursor from an earlier run that stopped at its time limit to continue with the same mode, market, location, and query. The site's own continuation object is pasted as JSON text (for example {"version":1,...}). Usually leave empty. |
| `sitemapCity` | Directory / mart sitemap city | string | — | Published city slug for directory, mart_items, or mart_merchants, such as singapore. Directory mode without a city includes published cities; GrabMart directory modes can use the delivery city. |
| `sitemapShard` | Directory / mart shard index | integer | default `0`; 0–… | Zero-based sitemap file index for directory modes. Continue from the position in RUN_SUMMARY.nextCursor. |
| `sitemapOffset` | Directory / mart entry offset | integer | default `0`; 0–200000 | Zero-based entry position within a sitemap file for directory modes. Continue from the position in RUN_SUMMARY.nextCursor. |
| `sitemapMaxShards` | Directory / mart shard budget | integer | default `1`; 1–5 | Maximum sitemap shards read in this run. |
| `modifiedSince` | Directory modified since | string | — | Optional inclusive sitemap lastmod date (YYYY-MM-DD), not a menu or price-change timestamp. A filtered slice may return zero results. |
| `enrichDetails` | Enrich directory details | boolean | default `false` | In directory mode, check up to maxEnrich merchant pages for public details. Pages without confirmed merchant data remain directoryOnly=true. |
| `maxEnrich` | Max directory detail pages | integer | default `5`; 0–50 | Directory mode with enrichDetails: maximum public merchant pages to inspect. |
| `useSeedPool` | Use previously discovered URLs | boolean | default `false` | In restaurant or mart_item mode, select previously discovered URLs when no target identifier or URL is supplied. Empty or expired saved URLs cannot provide a detail target. |
| `seedCount` | Previously discovered URL count | integer | default `3`; 1–50 | Maximum number of previously discovered URLs to select when useSeedPool is enabled. |
| `seedFamily` | Saved URL group | string | — | Choose mart_items, mart_merchants, or food_merchants. Leave empty to use the group selected by the detail mode. |
| `seedPoolMaxAge` | Maximum saved URL age (seconds) | integer | default `86400`; 60–… | Saved URL collections older than this limit are treated as unavailable. Supply an explicit target if no recent URLs exist. |
| `persistSeen` | Remember delivered rows | boolean | default `false` | Remember delivered row identifiers so a later run of the same mode, market, city, and keyword can skip them. Leave off when you want to collect updated values for the same entities. |
| `rowShape` | Row shape | string | default `"flat"`; one of `flat`, `nested` | Flat writes every value as its own column (address, coordinates, prices, opening hours ...), which suits CSV and spreadsheets. Nested keeps the legacy sub-objects (address, geo, priceV2, phones ...). |
| `includeRaw` | Include raw sub-objects | boolean | default `false` | When rowShape is "flat", also attach the original nested sub-objects (address, geo, priceV2 ...) under a raw field on each row. Has no effect with nested rows. |
| `proxyCountry` | Chain request country | string | — | Optional country code for chain requests. Leave empty to use the selected market. |
| `workerBaseUrl` | Developer test option | string | — | Leave empty. Used only by the developer for testing. |

### Example input

**Search example**

```json
{
  "keyword": "pizza",
  "countryCode": "ph",
  "maxResults": 3
}
```

**Restaurant example**

```json
{
  "mode": "restaurant",
  "countryCode": "ph",
  "merchantId": "2-C2EYTY3AJ6NZKA",
  "includeMenuItems": true,
  "maxResults": 3
}
```

**GrabMart product detail example**

```json
{
  "mode": "mart_item",
  "countryCode": "sg",
  "itemId": "SGITE2023041907043919153",
  "itemSlug": "pokka-green-tea",
  "maxResults": 1
}
```

## Output fields

| Field | Type | Title | Description |
|---|---|---|---|
| `rowType` | string \| null |  | Entity type: restaurant, menuItem, martItem, mart_item_detail, category, promo, or label. Each row is billed separately. |
| `itemType` | string \| null |  | Legacy compatibility field |
| `businessType` | string \| null |  |  |
| `source` | string \| null |  |  |
| `countryCode` | string \| null |  |  |
| `country` | string \| null |  |  |
| `merchantId` | string \| null |  |  |
| `restaurantId` | string \| null |  |  |
| `restaurantName` | string \| null |  |  |
| `restaurantUrl` | string \| null |  |  |
| `restaurantCity` | string \| null |  | City from the restaurant's own address. Empty when the source supplies no city; the delivery city and district are not substitutes. |
| `merchantSlug` | string \| null |  |  |
| `itemId` | string \| null |  |  |
| `itemSlug` | string \| null |  |  |
| `slug` | string \| null |  |  |
| `merchantName` | string \| null |  |  |
| `description` | string \| null |  |  |
| `priceV2` | object \| null |  |  |
| `discountedPriceV2` | object \| null |  |  |
| `currency` | string \| null |  |  |
| `barcode` | string \| null |  |  |
| `itemClassID` | string \| null |  |  |
| `available` | boolean \| null |  |  |
| `weight` | string \| null |  |  |
| `soldByWeight` | boolean \| null |  |  |
| `images` | array \| null |  |  |
| `nameSource` | string \| null |  | url_slug or jsonld for directory mode |
| `sitemapUrl` | string \| null |  |  |
| `lastmod` | string \| null |  |  |
| `lang` | string \| null |  |  |
| `city` | string \| null |  | Requested delivery city, or the selected market's default city. This is not necessarily the restaurant's location; see restaurantCity. |
| `directoryOnly` | boolean \| null |  |  |
| `detailStatus` | string \| null |  |  |
| `id` | string \| number \| integer \| null |  |  |
| `title` | string \| null |  |  |
| `name` | string \| null |  |  |
| `url` | string \| null |  |  |
| `rating` | string \| number \| null |  |  |
| `section` | string \| null |  |  |
| `productId` | string \| number \| integer \| null |  |  |
| `price` | string \| number \| integer \| null |  |  |
| `deliveryFee` | string \| number \| null |  |  |
| `eta` | string \| number \| null |  |  |
| `cuisine` | string \| array \| null |  |  |
| `promoText` | string \| null |  |  |
| `scrapedAt` | string \| null |  |  |
| `phones` | array |  |  |
| `emails` | array |  |  |
| `address` | object \| null |  |  |
| `geo` | object \| null |  |  |
| `person` | object \| null |  |  |
| `org` | object \| null |  |  |
| `web` | object \| null |  |  |
| `leadSource` | string \| null |  |  |
| `leadReveal` | string \| null |  |  |
| `leadAbsences` | object |  |  |
| `addressCheck` | string \| object \| null |  | Check of the address against the requested market (nested rows). |
| `addressRaw` | string \| object \| null |  | Address text as the source wrote it (nested rows). |
| `branchName` | string \| null |  |  |
| `campaignName` | string \| null |  |  |
| `campaignID` | string \| number \| null |  |  |
| `campaigns` | string \| array \| null |  | Campaigns on the merchant (nested rows: array). |
| `chainID` | string \| null |  |  |
| `chainName` | string \| null |  | Chain or brand name, when the listing belongs to a chain. |
| `cuisines` | string \| array \| null |  | Cuisine list (nested rows). |
| `deliverOptions` | string \| object \| array \| null |  | Delivery options; flat rows join them into text. |
| `deliveryFeeCurrency` | string \| object \| null |  | Delivery fee currency (nested rows). |
| `deliveryFeePrice` | number \| string \| null |  |  |
| `discountAmountV2` | string \| object \| null |  | Discount amount (nested rows). |
| `discountPercentage` | number \| string \| null |  |  |
| `discountPrice` | integer \| number \| string \| null |  |  |
| `distanceInKm` | number \| string \| null |  |  |
| `estimatedDeliveryTime` | number \| string \| null |  |  |
| `estimatedDeliveryTimeRange` | string \| object \| array \| null |  | Delivery time range; flat rows hold it as text. |
| `etaColor` | string \| null |  |  |
| `etaIconName` | string \| null |  |  |
| `externalData` | string \| object \| null |  | Extra source data (nested rows). |
| `hasDiscountedFee` | boolean \| null |  |  |
| `iconUrl` | string \| null |  |  |
| `imageUrl` | string \| null |  |  |
| `isBranch` | boolean \| null |  |  |
| `labelID` | string \| number \| null |  |  |
| `labelType` | string \| null |  |  |
| `labels` | string \| array \| null |  | Labels (nested rows: array). |
| `menuTruncated` | boolean \| null |  | True when the menu was cut at maxMenuItemsPerRestaurant or the row budget. |
| `openHours` | string \| object \| null |  | Opening hours (nested rows). |
| `photoHref` | string \| null |  |  |
| `preloadTruncated` | boolean \| null |  |  |
| `preloadedItems` | string \| integer \| number \| array \| null |  | Preloaded menu items; flat rows hold a count or text. |
| `priceDisplay` | string \| null |  |  |
| `priceInMinorUnit` | integer \| number \| string \| null |  |  |
| `priceRange` | integer \| number \| string \| null |  |  |
| `priceTag` | integer \| number \| string \| null |  |  |
| `promo` | string \| object \| null |  | Promotion (nested rows). |
| `roofTopBanner` | string \| object \| null |  | Banner shown on top of the store (nested rows). |
| `servesCuisine` | string \| array \| null |  | Cuisines served; flat rows join them with commas. |
| `SKU` | string \| number \| null |  |  |
| `sofConfiguration` | string \| object \| null |  | Small-order fee settings (nested rows). |
| `takeawayPriceInMin` | integer \| number \| string \| null |  |  |
| `voteCount` | integer \| number \| string \| null |  |  |
| `cuisineId` | string \| number \| null |  |  |
| `cuisineSlug` | string \| null |  |  |
| `addressFull` | string \| null |  | Full address (flat rows; from address.full). |
| `addressStreet` | string \| null |  |  |
| `addressUnit` | string \| null |  |  |
| `addressLocality` | string \| null |  |  |
| `addressRegion` | string \| null |  |  |
| `addressPostalCode` | string \| null |  |  |
| `addressCountry` | string \| null |  |  |
| `addressCheckStatus` | string \| null |  |  |
| `addressCheckCountry` | string \| null |  |  |
| `latitude` | number \| string \| null |  | Latitude (flat rows; from geo.lat). |
| `longitude` | number \| string \| null |  | Longitude (flat rows; from geo.lng). |
| `deliveryFeeCurrencyCode` | string \| null |  |  |
| `deliveryFeeCurrencySymbol` | string \| null |  |  |
| `deliveryFeeCurrencyExponent` | integer \| number \| string \| null |  |  |
| `openHoursOpen` | boolean \| string \| null |  |  |
| `openHoursDisplayed` | string \| null |  |  |
| `openHoursMon` | string \| null |  |  |
| `openHoursTue` | string \| null |  |  |
| `openHoursWed` | string \| null |  |  |
| `openHoursThu` | string \| null |  |  |
| `openHoursFri` | string \| null |  |  |
| `openHoursSat` | string \| null |  |  |
| `openHoursSun` | string \| null |  |  |
| `hasPromo` | boolean \| null |  |  |
| `orgName` | string \| null |  |  |
| `orgId` | string \| number \| null |  |  |
| `personName` | string \| null |  |  |
| `personRole` | string \| null |  |  |
| `website` | string \| null |  |  |
| `socials` | string \| null |  |  |
| `leadAbsencesSummary` | string \| null |  |  |
| `priceMinor` | integer \| number \| string \| null |  |  |
| `discountedPriceMinor` | integer \| number \| string \| null |  |  |
| `discountedPriceDisplay` | string \| null |  |  |
| `discountAmountMinor` | integer \| number \| string \| null |  |  |
| `discountAmountDisplay` | string \| null |  |  |
| `sofEnabled` | boolean \| null |  |  |
| `sofThresholdInMin` | integer \| number \| string \| null |  |  |
| `sofThresholdDisplay` | string \| null |  |  |
| `sofFixFeeInMin` | integer \| number \| string \| null |  |  |
| `sofFixFeeDisplay` | string \| null |  |  |
| `sofCalculationMode` | string \| null |  |  |
| `sofTips` | string \| null |  |  |
| `roofTopBannerType` | string \| null |  |  |
| `roofTopBannerTitle` | string \| null |  |  |
| `roofTopBannerMessage` | string \| null |  |  |
| `roofTopBannerScheduledTime` | string \| number \| null |  |  |
| `externalDataJson` | string \| null |  |  |
| `labelTexts` | string \| null |  |  |
| `phone` | string \| null |  |  |
| `phonesCount` | integer \| null |  |  |
| `email` | string \| null |  |  |
| `emailsCount` | integer \| null |  |  |
| `primaryImageUrl` | string \| null |  |  |
| `imagesCount` | integer \| null |  |  |
| `campaignsSummary` | string \| null |  |  |
| `campaignsCount` | integer \| null |  |  |
| `raw` | object \| null |  | Only with rowShape=flat and includeRaw=true: the original nested sub-objects. |
| `detailUnavailable` | boolean \| null |  | True when Grab no longer serves this restaurant's detail or menu page (Thailand GrabFood listings). |
| `chainId` | string \| null |  | Grab chain identifier, when the listing belongs to a chain. |
| `lat` | number \| null |  | Merchant latitude as published in the listing. |
| `lng` | number \| null |  | Merchant longitude as published in the listing. |
| `deliverBy` | string \| null |  | Delivery provider or mode published in the listing. |
| `sideTags` | string \| array \| null |  | Short tags shown beside the merchant in the listing. |

## Sample preview

All 2 rows of the free sample, one column per line; personal contact columns removed and emails masked. [Full sample CSV](https://shop.opendata.best/samples/grab-menus.csv)

| Column | Row 1 | Row 2 |
|---|---|---|
| `title` | Northwind Noodles | Sample Tacos |
| `name` | Northwind Noodles | Sample Tacos |
| `productId` | 10481234 | 20489901 |
| `url` | https://www.grab.com/store/10481234 | https://www.grab.com/store/20489901 |
| `price` | $29.99 | $29.99 |
| `id` | 10481234 | 20489901 |
| `merchantId` | 10481234 | 20489901 |
| `businessType` | example | example |
| `countryCode` | US | US |
| `itemType` | store | store |

Each row is a restaurant or shop, not an individual dish; item prices and private merchant contacts are excluded.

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
Use the OpenData MCP server to collect GrabFood Restaurants & GrabMart Shops data. Request: Dish, cuisine or shop name: chicken rice; Grab country: Singapore; City: Singapore. Return up to 20 rows (one row per entity) as a table with these columns: title, name, productId, url, price, id, merchantId, businessType, countryCode, itemType. Tell me how many rows were delivered and what they cost before showing them.
```

**Prompt to analyse the CSV**

```text
I attached a CSV export of GrabFood Restaurants & GrabMart Shops (10 columns, one row per entity). Sort by delivery fee to compare delivery costs. Filter by restaurant or shop to compare the same kind of place. Compare ratings alongside estimated delivery times. Use only the values in the file and point out empty columns instead of guessing. Note: Each row is a restaurant or shop, not an individual dish; item prices and private merchant contacts are excluded.
```

## n8n, Clay and Make

All three run `lentic_clockss/grab-scraper` with your Apify token; cap spending with `maxTotalChargeUsd`.

**Apify API**

```bash
curl -X POST "https://api.apify.com/v2/acts/lentic_clockss~grab-scraper/run-sync-get-dataset-items?maxTotalChargeUsd=1" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"keyword": "pizza", "countryCode": "ph", "maxResults": 3}'
```

**n8n**: Apify node ([integration docs](https://docs.apify.com/platform/integrations/n8n)) → *Run an Actor and get dataset* → Actor `lentic_clockss/grab-scraper` → paste the example input. Or the [n8n-nodes-opendata-actors](https://github.com/kaneliu120/n8n-nodes-opendata-actors) community node with *Max Total Charge (USD)* (`maxTotalChargeUsd`, default $1).

**Clay**: *Run Apify Actor* ([Clay × Apify](https://www.clay.com/integrations/data-provider/apify)); replace the `{{…}}` placeholder with a column reference.

```json
{
  "actorId": "lentic_clockss/grab-scraper",
  "input": {
    "keyword": "{{Keyword}}",
    "countryCode": "ph",
    "maxResults": 3
  }
}
```

**Make**: Apify *Run an Actor* ([integration docs](https://docs.apify.com/platform/integrations/make)) with *Run synchronously* → *Get Dataset Items* (`defaultDatasetId`) → Google Sheets / CRM.

## Pricing, billing and limits

- One delivered row = one billable unit on every channel. A confirmed empty result, an input error, a source failure or a timeout creates no billable rows.
- OpenData Shop: first 1,000 rows $5.00 per 1,000, additional rows $3.00 per 1,000, $1.00 minimum. Missing rows are credited to your account balance automatically ([refund policy](https://shop.opendata.best/pages/refund)).
- MCP gateway: $0.005 per delivered row (prepaid OpenData balance).
- x402: $0.003 per delivered row in USDC on Base.

### How much does it cost to scrape Grab?

Pricing is pay-per-event. Platform usage is included in these prices. Start events cost $0.005 each, with one event per GB of allocated memory and a minimum of one. Default memory is 1024 MB, so one default-memory start costs $0.005.

| Apify plan | Start at 1024 MB | Price per row | Price per 1,000 rows |
| --- | --- | --- | --- |
| Free | $0.005 | $0.003 | $3.00 |
| Starter | $0.005 | $0.003 | $3.00 |
| Scale | $0.005 | $0.0026 | $2.60 |
| Business | $0.005 | $0.0022 | $2.20 |
| Platinum | $0.005 | $0.002 | $2.00 |
| Diamond | $0.005 | $0.0016 | $1.60 |

- `maxResults` applies per input, defaults to 70, and accepts up to 500. Larger requests are collected in parts of 70.
- All row types share the limit, including optional menu, branch, category, promotion, and label rows.
- Free Apify plan limits are 50 rows per run and 3 runs of this Actor, set by the publisher.
- The whole run stops at **Maximum cost per run** (`maxTotalChargeUsd` in the API).
- The Apify Free plan includes **$5.00** in monthly usage credit (about **1,666 rows** at `$0.003` per row across Free-plan runs capped at 200 rows per run).

Example: one default-memory run delivering 3 rows on the Free plan costs `3 × $0.003 + $0.005 = $0.014`.

### Limitations

- Coverage is around one city per order; a city Grab does not recognize returns no rows.
- Individual dishes, item titles and item prices are not included.
- Ride-hailing trips, driver locations and personal details, GrabPay balances, private merchant contacts and orders on your behalf are excluded.
- You can request any whole number of rows from 1 to 100,000.

- Not every mode, city, or language has data in every market.
- Directory membership does not confirm opening hours, stock, or deliverability.
- `directory` is unavailable: GrabFood withdrew the public restaurant sitemap it read (index and shards return HTTP 403). It is rejected as an input error.
- Delivery-pin coordinates are not merchant coordinates. Contact coverage is not guaranteed.
- Saved-URL selection needs recently discovered URLs; an empty or stale pool can fail.
- Source failures are not reported as empty results; read warnings when fewer rows arrive.
- Thailand (`th`) supports GrabFood listings (`search`, `recommended`, `discoverCategories`) with `detailUnavailable: true`, and all GrabMart modes (`mart`, `mart_merchants`, `mart_items`). Thailand GrabFood restaurant detail and menu pages are no longer served on the web, so `restaurant` mode and Thailand restaurant links fail as an input error.
- `mart_items` and `mart_merchants` cover `sg`, `my`, `ph`, `th`, and `id` only; `vn`, `kh`, and `mm` fail as an input error. Use `mart` there.
- Large menus or storefronts can return truncated preloaded lists (`menuTruncated` / `preloadTruncated`).
- A plain (not graceful) abort stops the run immediately and delivers nothing.

## FAQ

**What information is in the Grab restaurants and shops file?**

Each row describes one restaurant or shop, with its name, cuisine and page link. You can compare ratings, delivery fees and estimated delivery times. Place reference numbers help identify the business, and you can see whether it is GrabFood or GrabMart and which country it belongs to.

**How do I choose GrabFood or GrabMart and the city?**

Pick the Grab country and enter a City in it, for example Singapore, Jakarta, Bangkok, Manila or Kuala Lumpur, plus a dish, cuisine or shop name such as chicken rice. Under Restaurants or shops, choose Restaurants (GrabFood) or Shops (GrabMart) if you want only one kind; left empty, you get both.

**Does the Grab file include ride-hailing trips or driver data?**

No. It is limited to public GrabFood and GrabMart restaurant and shop pages across Southeast Asia, with delivery fees in the local currency. Ride-hailing trips, driver GPS and personal data, GrabPay balances and private merchant contacts are not included. You can order any whole number of rows from 1 to 100,000.

**Can I compare GrabMart shops in Jakarta?**

Yes. Choose Indonesia, enter Jakarta as the City, pick Shops (GrabMart) and a keyword such as 7-Eleven, then compare rating, delivery fee and delivery time across the shops. For food, order chicken rice in Singapore and compare the restaurants the same way. Item prices are not part of this file.

**How long does a Grab restaurants and shops file take to deliver?**

Grab restaurant and shop pages are collected after you pay, so restaurants, shops and delivery fees are those listed around your city at that time. Most orders arrive within 24–48 hours of payment, and none later than 72 hours. If fewer places match than you paid for, the amount for the missing rows is credited to your account balance automatically.

**Is it legal to scrape Grab?**

This Actor collects publicly accessible data. You are responsible for complying with Grab's terms and data-protection laws; processing personal data requires a lawful basis.

**Why did my run end as ABORTED?**

Runs no longer pause as ABORTED when the timeout is too short; they end SUCCEEDED with partial results, as described above. ABORTED means the run was aborted. Use Abort gracefully to keep the rows collected so far and get a cursor.

**How many results can I get?**

Request 1–500 rows per input. Source availability, the shared row limit, free-plan limits, and your maximum charge can reduce delivery.

**Why are some fields empty?**

Grab does not expose every field on every page; directory entries are sparse. URL-derived names are not verified display names.

**Why do `leadAbsences` reasons look different from earlier runs?**

Since November 2026 reasons are English codes; switch filters on the old label to the new value: Rows and fields Earlier (JSON-escaped) Now Every row type: each empty phones , emails , address , geo , person , org , web.website , web.socials "\u672a\u9a8c\u8bc1" not_verified No field is reported as confirmed absent.

**Can I scrape menus?**

Yes. Use restaurant or restaurant links in startUrls with includeMenuItems: true . Listing searches do not fetch menus.

**Can I continue a longer collection?**

Paste RUN_SUMMARY.nextCursor into cursor with the same mode, market, location, query, and directory filters. From 2026-11-23, cursor is a text field: paste nextCursor as it is; API callers that sent a JSON object must send it as a JSON string. Deduplicate IDs across runs.

## Related food delivery sources

- [Deliveroo Restaurants & Menus | Dishes, Prices & Markets](deliveroo-com.md)
- [DoorDash Restaurants | Ratings, Price Ranges & Delivery Fees](doordash-com.md)
- [Foodora Restaurants | Cuisines, Ratings & Delivery Fees](foodora-com.md)
- [Foodpanda Restaurants | Cuisines, Ratings & Vendor Codes](foodpanda-com.md)
- [iFood Brazil Restaurants | Names, Merchant IDs & Links](ifood-com-br.md)
- [PedidosYa Restaurants | Ratings, Delivery Prices & Markets](pedidosya-com.md)
- [Rappi Stores | Ratings, Delivery Costs & Delivery Times](rappi-com.md)
- [Talabat Restaurants & Menus | Dishes, Prices & Area IDs](talabat-com.md)
- [Uber Eats Stores | Ratings, Price Levels & Delivery Times](ubereats-com.md)
- [Wolt Restaurants & Venues | Ratings, Price Range & Fees](wolt-com.md)

_Generated 2026-11-30 from the live shop catalog, the Actor schemas and README, and the channel configs. Every link returned HTTP 200 when generated._
