# Rappi Stores | Ratings, Delivery Costs & Delivery Times

**Rappi 门店｜评分、配送费与配送时间**

Food delivery / 外卖 · Source: rappi.com.mx · Full web page: [https://kaneliu120.github.io/datasets/rappi-com/](https://kaneliu120.github.io/datasets/rappi-com/)

This page sells a file of public Rappi merchant pages for a Latin American city you name, one row per store, collected after you order.

| | |
|---|---|
| Coverage | Rappi restaurants, menu items, grocery stores, products and brand locations across nine Latin American markets, one row per entity. |
| Collection modes | Auto (infer from the fields you fill) (`auto`), Restaurant list (city) (`restaurants`), Restaurants near coordinates (`nearMe`), Category / cuisine list (`category`), One restaurant (store ID or URL) (`restaurant`), Tiendas (market) stores (`stores`), Search by keyword (`search`), Home feed (`home`), Brand (`brand`), Discover: countries (`discoverCountries`), Discover: cities (`discoverCities`), Discover: categories (`discoverCategories`), Discover: tiendas verticals (`discoverVerticals`), Start URLs (`startUrls`) |
| Markets (9) | Mexico, Colombia, Argentina, Brazil, Chile, Peru, Ecuador, Uruguay, Costa Rica |
| Row contract | 1 row = 1 entity. Each row is one Rappi store matching your Search words, Rappi country site and City choices. |
| Output fields | 98 documented; free sample has 36 columns, collected 2026-11-27 |
| Order size | 1–100,000 rows per shop order (default 200) |

## Where to get it

| Channel | Link |
|---|---|
| OpenData Shop | [Order as CSV or Excel (English product page)](https://shop.opendata.best/products/rappi-menus) |
| OpenData Shop | [中文商品页](https://shop.opendata.best/products/rappi-menus?lang=zh) |
| Free sample | [Online sample preview](https://shop.opendata.best/samples/rappi-menus) |
| Free sample | [Download the sample CSV (no login)](https://shop.opendata.best/samples/rappi-menus.csv) |
| Claude | [Connect Claude to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-claude) |
| Gemini | [Connect Gemini CLI to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-gemini) |
| MCP gateway | [OpenAPI description of this source's MCP tool](https://ai.opendata.best/s/rappi-com/openapi.json) |
| Apify Store | [Apify Actor rappi-scraper](https://apify.com/lentic_clockss/rappi-scraper) |
| RapidAPI | [RapidAPI listing (Food Delivery Data team)](https://rapidapi.com/opendata-best-food-delivery-data/api/rappi-latin-america-restaurants-and-stores) |
| API.market | [API.market listing](https://api.market/store/opendata-best/rappi-latam) |
| APIHub.io gateway | [OpenAPI 3.0 description of the APIHub.io gateway](https://ah-rappi-com.opendata.best/s/rappi-com/openapi.json) |
| n8n | [n8n-nodes-opendata-actors (OpenData Catalog node, source rappi-com)](https://www.npmjs.com/package/n8n-nodes-opendata-actors) |
| Wiki | [Encyclopedia article for this Actor / Worker](https://kaneliu120.github.io/wiki/actors/rappi-com/) |
| Wiki | [Directory of all public Apify Actors and Workers](https://kaneliu120.github.io/wiki/apify-actors/) |
| Hugging Face | [Sample CSV on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/samples/rappi-menus.csv) |
| Hugging Face | [Product documentation on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/products/rappi-com.md) |
| Web page | [https://kaneliu120.github.io/datasets/rappi-com/](https://kaneliu120.github.io/datasets/rappi-com/) |

MCP endpoint for this source: `https://ai.opendata.best/s/rappi-com/mcp` · all sources: `https://ai.opendata.best/mcp` (MCP clients only).

API.market native MCP endpoint: `https://api.market/api/mcp/opendata-best/rappi-latam` (API.market key required).

## Overview

You get a file with one row per store, read from public Rappi search results and store pages for your chosen city.

You can compare store ratings, review counts, delivery estimates and delivery costs. Store images and links help you review each business. Matching product references show which items matched your search. Logos, categories, addresses and map positions appear when the site shows them and can be empty.

Coverage includes Mexico, Colombia, Argentina, Chile and Peru, across the 20 cities in the form.

### What the file contains

- **Stores and matching products.** You get store names, countries, images and links, plus references to products matching your search words.
- **Ratings and delivery.** You can compare star ratings and review counts alongside delivery time estimates and delivery costs.
- **Categories and store locations.** Logos, categories, addresses and map positions appear when the site shows them and can be empty.

### What does Rappi Scraper do?

Rappi Scraper collects public marketplace data from Rappi country sites. It accepts Mexico (`mx`), Colombia (`co`), Argentina (`ar`), Brazil (`br`), Chile (`cl`), Peru (`pe`), Ecuador (`ec`), Uruguay (`uy`) and Costa Rica (`cr`). Availability varies by market and location. This Actor is unofficial and is not affiliated with Rappi.

- **Lists:** `restaurants`, `nearMe`, `category`, `search` and `home` find restaurants.
- **Details:** `restaurant` reads one restaurant; `brand` lists chain locations.
- **Stores:** `stores` collects shops in a `vertical`, such as `market`.
- **Discovery:** `discoverCountries`, `discoverCities`, `discoverCategories` and `discoverVerticals` return reference rows.
- **URLs:** `startUrls` accepts several supported Rappi links.
- **Optional rows:** `includeMenuItems`, `includeToppings` and `includeProducts` are off by default. Every added row is billed at the same rate as a restaurant row.

### What data can you extract from Rappi?

Each row represents one entity. Fields vary by page; missing values can be empty or omitted. Child rows carry their parent store identity and available location fields, rather than hiding products inside a restaurant row.

#### Restaurant rows: `restaurant`

| Field | Description | Example |
| --- | --- | --- |
| `rowType` | Entity type | `restaurant` |
| `id` | Entity identifier | `1923804381` |
| `storeId` | Rappi restaurant identifier | `1923804381` |
| `name` | Restaurant name | `Example Restaurant` |
| `url` | Rappi listing link | `https://www.rappi.com.mx/restaurantes/1923804381` |
| `country` | Market code | `mx` |
| `currency` | Local market currency code | `MXN` |
| `brandId` | Chain identifier, when present | `706` |
| `rating` | Published rating | `4.5` |
| `eta` | Estimated delivery time | `25–35 min` |
| `deliveryCost` | Published delivery fee | `25` |
| `hasFreeShipping` | Free-delivery indication | `true` |
| `menuItemCount` | Available menu count | `12` |
| `address` | Merchant address object | `{"locality":"Ciudad de México"}` |
| `geo` | Merchant coordinates | `{"lat":19.426,"lng":-99.164}` |
| `org` | Merchant organization | `{"name":"Example Restaurant"}` |
| `phones` | Published merchant phones (optional; typically empty `[]` on public browsing pages) | `[]` |
| `emails` | Published merchant emails (optional; typically empty `[]` on public browsing pages) | `[]` |
| `leadAbsences` | Reasons contact fields are missing | `{"phones":"not_verified (current surface provides no merchant phone)"}` |

Contact fields (`phones`, `emails`, `person`, `web`) are optional and usually empty on public Rappi pages; `leadAbsences` explains whether each missing field is unpublished on the inspected page or unverified. Neither proves that the merchant has no contact details, and Rappi's own contact details are never treated as merchant contacts.

#### Store rows: `store`

| Field | Description | Example |
| --- | --- | --- |
| `rowType` | Shop entity | `store` |
| `storeId` | Shop identifier | `12345` |
| `name` | Shop name | `Example Market` |
| `url` | Shop listing link | `https://www.rappi.com.mx/tiendas/tipo/market` |

#### Menu rows: `menuItem`

| Field | Description | Example |
| --- | --- | --- |
| `rowType` | Menu entity | `menuItem` |
| `productId` | Menu product identifier | `123` |
| `name` | Dish name | `Pizza Margarita` |
| `price` | Published item price | `129` |
| `storeName` | Parent restaurant | `Example Restaurant` |

#### Product rows: `product`

| Field | Description | Example |
| --- | --- | --- |
| `rowType` | Shop product entity | `product` |
| `productId` | Product identifier | `456` |
| `name` | Product name | `Mineral water` |
| `priceText` | Price as displayed | `$25.00` |

#### Topping rows: `topping`

| Field | Description | Example |
| --- | --- | --- |
| `rowType` | Topping option entity | `topping` |
| `optionId` | Option identifier | `789` |
| `productId` | Associated menu product | `123` |
| `name` | Option name | `Extra cheese` |

#### Country rows: `country`

| Field | Description | Example |
| --- | --- | --- |
| `rowType` | Country reference | `country` |
| `country` | Supported market code | `mx` |
| `url` | Market website | `https://www.rappi.com.mx/` |

#### City rows: `city`

| Field | Description | Example |
| --- | --- | --- |
| `rowType` | City reference | `city` |
| `citySlug` | Supported city value | `guadalajara` |
| `name` | City label | `Guadalajara` |

#### Category rows: `category`

| Field | Description | Example |
| --- | --- | --- |
| `rowType` | Category reference | `category` |
| `slug` | Category value | `pizza` |
| `name` | Category label | `Pizza` |

#### Store-type rows: `vertical`

| Field | Description | Example |
| --- | --- | --- |
| `rowType` | Store-type reference | `vertical` |
| `vertical` | Value for `vertical` | `market` |
| `name` | Store-type label | `Market` |

### How to scrape Rappi

1. Open Rappi Scraper in Apify Console.
2. Leave `mode` on `auto`; fill one target, such as `query`.
3. Choose `country` and set `maxResults` to `3`.
4. Click **Start** and wait for completion.
5. Open the dataset and download rows or read them through the API.

Empty input starts a Mexico `pizza` search capped at three rows. This example uses normal pricing. Filling one target selects its mode automatically. If targets conflict, precedence is `startUrls`, `storeUrl`, `brandUrl`, `storeId`, `brandId`, `categorySlug`, `query`, then `citySlug`.

#### Restaurant list: `restaurants`
Fill `citySlug`, or explicitly select `restaurants` for the market's default location.

#### Nearby restaurants: `nearMe`
Select `nearMe` and provide delivery `lat` and `lng`.

#### Category: `category`
Fill `categorySlug`, such as `pizza`, and optionally `citySlug`.

#### Restaurant detail: `restaurant`
Fill `storeId` or `storeUrl`. Enable `includeMenuItems` for menu rows. For menu rows from lists or search, use `enrichMenus`.

#### Stores: `stores`
Select `stores` and a `vertical`. Enable `includeProducts` for product rows.

#### Search: `search`
Fill `query` (Spanish for Spanish-speaking markets, Portuguese for Brazil). On Brazil (`br`), where web pages are blocked, search matches restaurants from the delivery catalog API.

#### Home feed: `home`
Select `home` for restaurant and category entries; restaurant listings may be used when the feed is unavailable.

#### Brand locations: `brand`
Fill `brandId` or `brandUrl`; a chain's delivery page is not an individual restaurant menu.

#### Countries: `discoverCountries`
Select this mode for supported market references, not live availability guarantees.

#### Cities: `discoverCities`
Select this mode and `country` for the supported city list.

#### Categories: `discoverCategories`
Select this mode and `country` for available cuisine categories.

#### Store types: `discoverVerticals`
Select this mode and `country` for store types. Reference values may be returned when none are listed.

#### Multiple links: `startUrls`
Paste restaurant, category, search, brand or store-list URLs into `startUrls`.

### What you can do with it

- Sort by rating to compare stores in your chosen city.
- Compare review counts alongside ratings for similar stores.
- Sort by delivery cost to compare matching stores.

### Why use this Rappi scraper?

- **Comparable rows:** join menu products to their restaurant using `storeId`.
- **Pay per delivered row:** unavailable pages do not become billable result rows.
- **Saved results:** rows already written remain available after a stop; unfinished collection is not guaranteed to be delivered.
- **Visible gaps:** missing merchant details remain empty rather than invented.
- **Several inputs:** submit multiple links with `startUrls`.
- **No proxy setup:** you do not need to set up proxies.

## 中文说明

每条是一家符合你所填“搜索词”、所选“Rappi 国家站”和“城市”的 Rappi 门店。你可以比较评分、评价数量、预计配送时间和配送费，并查看门店链接。

你会得到一份文件，每条是一家门店，来自所选城市的 Rappi 公开搜索结果和门店页面。

你可以比较门店评分、评价数量、预计配送时间和配送费。门店图片和链接方便你了解各家商户。匹配商品的识别信息说明哪些商品符合搜索词。标志、类别、地址和地图位置仅在网站显示时提供，可能为空。

覆盖墨西哥、哥伦比亚、阿根廷、智利和秘鲁，共计表单中的 20 座城市。

- **门店与匹配商品**：你会得到门店名称、国家、图片和链接，以及符合搜索词的商品识别信息。
- **评分与配送**：你可以结合预计配送时间和配送费，比较星级评分及评价数量。
- **类别与门店位置**：标志、类别、地址和地图位置仅在网站显示时提供，可能为空。

**用法**

- 按评分排序，比较所选城市的门店。
- 比较同类门店的评分及评价数量。
- 按配送费排序，比较匹配的门店。

**限制**

- 从墨西哥、哥伦比亚、阿根廷、智利或秘鲁的 20 座城市中选一座；“城市”留空或与国家不符时，使用该国首都。
- 地址和地图位置只限前几家门店，且仍可能为空；没有单独的餐厅选择项或逐道菜品菜单。
- 不含巴西、厄瓜多尔、乌拉圭和哥斯达黎加，也不含配送员追踪、司机详情、店主私人联系方式、商户分析数据或代购。
- 可要 1 至 100,000 条，匹配门店少时交付也会较少。

## Input parameters

All 36 parameters of the Apify Actor `lentic_clockss/rappi-scraper` (from its input schema).

| Parameter | Title | Type | Default / allowed | What it does |
|---|---|---|---|---|
| `mode` | Mode | string | default `"auto"`; one of `auto`, `restaurants`, `nearMe`, `category`, `restaurant`, `stores`, `search`, `home`, `brand`, `discoverCountries`, `discoverCities`, `discoverCategories`, `discoverVerticals`, `startUrls` | Leave on Auto to select a mode from the target you fill. Select nearby restaurants, the home feed, stores or a discovery mode explicitly when you have no target. Note: Brazil (br) web pages are blocked, so restaurant lists, search, category, brand, home and restaurant detail use API-backed delivery catalogs, while stores web pages remain unavailable on br. |
| `startUrls` | Start URLs | array | — | Paste Rappi restaurant, category, search, brand or store-list URLs. Each URL is an input with its own maxResults allowance. |
| `storeUrl` | Store URL | string | — | Paste the full Rappi restaurant page URL to collect that restaurant. Enable includeMenuItems if you also need menu rows. |
| `storeId` | Store ID | string | — | Enter the numeric restaurant ID from its Rappi URL, such as 1923804381. You can use storeUrl instead. |
| `query` | Search query | string | — | Enter one search phrase, such as pizza or sushi. Filling this field selects search mode when no higher-priority target is supplied. On Brazil (br), search matches restaurants in the delivery catalog when web search pages are unavailable. |
| `citySlug` | City slug | string | — | Enter a supported city slug, such as guadalajara, medellin or sao-paulo. Use discoverCities to see the supported values; unknown cities can fall back to the market default. |
| `categorySlug` | Category slug | string | — | Enter a cuisine or category slug, such as pizza or sushi. Use discoverCategories to find available categories. |
| `brandUrl` | Brand URL | string | — | Paste a Rappi brand delivery URL to list chain locations. For an individual restaurant menu, use storeUrl instead. |
| `brandId` | Brand ID | string | — | Enter the numeric chain ID from its Rappi brand delivery URL. This selects brand locations, not one restaurant menu. |
| `brandSlug` | Brand slug | string | — | Optional brand-name part of the Rappi URL. Leave empty if you only know brandId. |
| `storeSlug` | Store slug | string | — | Optional restaurant-name part of the Rappi URL. Leave empty if you only know storeId. |
| `country` | Country | string | default `"mx"`; one of `mx`, `co`, `ar`, `br`, `cl`, `pe`, `ec`, `uy`, `cr` | Choose Mexico, Colombia, Argentina, Brazil, Chile, Peru, Ecuador, Uruguay or Costa Rica. Availability varies by market and delivery location. |
| `maxResults` | Max results per input | integer | default `70`; 1–5000 | Maximum rows per input: default 70, with larger requests collected in parts of 70; all row types count together. The run stops at your maximum total charge, and Free-plan users are limited to 200 rows per run and 10 total runs. |
| `includeMenuItems` | Include menu items | boolean | default `false` | Add menu items as separate menuItem rows for a restaurant input. They share maxResults with the restaurant row, with at most 25 child rows per store. |
| `includeToppings` | Include toppings | boolean | default `false` | Add topping options as separate topping rows in restaurant mode; requires includeMenuItems. Toppings share the row limit and the 25-child-row cap with menu items. |
| `includeProducts` | Include tiendas products | boolean | default `false` | Add separate product rows for up to three stores, subject to maxEnrich and the remaining row allowance. Each product row is billed like a store row. |
| `enrichDetails` | Enrich restaurant details | boolean | default `true` | Look up available merchant address, coordinates and organization details for retained restaurant listings. This can take longer and does not guarantee contact fields. |
| `enrichMenus` | Enrich menus on list | boolean | default `false` | Add menu rows to restaurant listings, including search and home results, for up to maxEnrich stores. These rows share maxResults and are billed at the same rate. |
| `maxEnrich` | Maximum stores to enrich | integer | default `5`; 0–50 | Limit how many stores receive detail or menu enrichment across continued collection. Product collection uses at most three stores. |
| `cleanMenu` | Remove promotional menu entries | boolean | default `true` | Remove promotional and fee-only entries from menus and product lists. |
| `freeDelivery` | Free delivery filter | boolean | — | Keep listings with evidence of free delivery when this filter is supported. Missing free-delivery information does not count as free delivery. |
| `minRating` | Minimum rating | number | — | Exclude known ratings below this value. Restaurants without a rating can remain in the results. |
| `openNow` | Open now | boolean | — | Exclude restaurants marked closed when an opening status is available. Listings with no status can remain. |
| `turbo` | Fast-delivery preference | boolean | — | Accepted for compatibility, but it does not enforce fast-delivery filtering. Leave unset unless reusing an existing input. |
| `filters` | Filter keys | array | — | Optional listing filter keys, such as free_delivery, discounts or new. Not every filter is supported on every page. |
| `vertical` | Store type | string | default `"market"` | Choose a store-type slug, such as market, farmatodo or express. Use discoverVerticals for reference values. |
| `lat` | Latitude | number | — | Latitude of the delivery location. When omitted, the Actor uses the selected market location; Brazil defaults to Sao Paulo, not Brasilia. |
| `lng` | Longitude | number | — | Longitude of the delivery location. Provide it together with lat to use your own coordinates. |
| `maxPages` | Page limit | integer | default `1`; 1–50 | Legacy page-count setting, from 1 to 50. Current row-based collection follows maxResults and can continue beyond this value. |
| `cursor` | Continue from cursor | string | — | Paste RUN_SUMMARY.nextCursor from an earlier run that stopped at its time limit to continue the same collection. The site's own continuation object is pasted as JSON text (for example {"version":1,...}). Usually leave empty. |
| `incrementalMode` | Incremental monitoring | string | default `"off"`; one of `off`, `emitChanged`, `newOnly` | Compare rows across scheduled runs that share the same stateKey: off (standard run), emitChanged (deliver only new or changed rows with previousValue), or newOnly (deliver only newly seen rows). |
| `stateKey` | Monitoring state key | string | default `""` | Name for the saved snapshot used by incremental monitoring, for example mx-pizza-daily. Reuse the same key on each scheduled run; up to 100 characters. Ignored unless incrementalMode is enabled. |
| `emitUnchanged` | Include unchanged rows | boolean | default `false` | With incremental monitoring, also deliver rows that have not changed since the previous run. Each delivered row is billed. |
| `emitExpired` | Include expired rows | boolean | default `false` | With incremental monitoring, also deliver rows from the previous snapshot that are no longer listed on a complete scan. Each delivered row is billed. |
| `proxyCountry` | Advanced location override | string | — | Optional two-letter country override for advanced use. Leave empty for normal runs; Brazil always uses its own country setting. |
| `workerBaseUrl` | Developer test endpoint | string | — | Leave empty. Used only by the developer for testing. |

### Example input

**Example input**

```json
{
  "mode": "restaurants",
  "country": "mx",
  "citySlug": "guadalajara",
  "maxResults": 3
}
```

**Example input**

```json
{
  "mode": "nearMe",
  "country": "mx",
  "lat": 19.425877,
  "lng": -99.164086,
  "maxResults": 3
}
```

**Example input**

```json
{
  "categorySlug": "pizza",
  "country": "mx",
  "maxResults": 3
}
```

## Output fields

| Field | Type | Title | Description |
|---|---|---|---|
| `rowType` | string | Row type | Billable entity type: restaurant, store, menuItem, product, topping, category, country, city, or vertical |
| `type` | string | Entity type | Raw entity type before layout mapping (restaurant, store, brandStore, menuItem, product, topping, category, country, city, vertical) |
| `recordType` | string | Record type | restaurant \| store \| brandStore \| category \| country \| city \| vertical \| search \| home |
| `id` | string | Entity ID | Stable entity id used for continuation and deduplication |
| `storeId` | string | Store ID | Rappi numeric store id |
| `name` | string | Name | Restaurant, store, product, or reference item name |
| `title` | string \| null | Title | Display title alias populated on preview rows |
| `slug` | string \| null | Slug | URL slug for the restaurant, category, city, or vertical |
| `storeName` | string | Parent store name | Copied onto menu-item, topping, and product rows |
| `storeUrl` | string | Parent store URL |  |
| `storeCountry` | string | Parent store country |  |
| `storeCity` | string \| null | Parent store city | City or locality extracted from SSR detail, address locality, or verified citySlug |
| `city` | string \| null | City | City or district name when exposed by the page or verified city seed |
| `cityId` | integer \| string \| null | City ID | Rappi numeric city / city_address_id when exposed |
| `citySlug` | string \| null | City slug | Normalized city slug in discoverCities or city-targeted runs |
| `cityLabel` | string \| null | City label | Capital or city label in discoverCountries rows |
| `storeType` | string \| null | Store type | Rappi store_type / storeType value such as restaurant or market |
| `vertical` | string \| null | Vertical | Store vertical slug (e.g. market, farmatodo, express) |
| `storeAddress` | object \| string \| null | Parent store address |  |
| `storeGeo` | object \| null | Parent store coordinates |  |
| `productId` | string | Product ID | Present on menuItem, product, and topping rows when menu/product extraction is enabled |
| `price` | number \| null | Price | Present on menuItem, product, and topping rows; null when source omits a numeric price |
| `realPrice` | number \| null | Original price | Undiscounted list price on menuItem/product rows when present |
| `priceText` | string \| null | Price text | Formatted display price on DOM/SSG product rows when present |
| `discountPercentage` | number \| null | Discount percentage |  |
| `isAvailable` | boolean \| null | Product availability | Menu product is_available flag; can be null across AR/CL/PE/UY/CR markets |
| `inSchedule` | boolean \| null | In schedule |  |
| `hasToppings` | boolean \| null | Has toppings |  |
| `needTopping` | boolean \| null | Requires topping selection |  |
| `toppingList` | array \| null | Inline topping summary |  |
| `section` | string \| null | Menu section | Corridor/category name on menuItem rows |
| `menuSource` | string \| null | Menu source | api \| ssr-html \| ssg-json \| none |
| `lastUpdated` | string \| integer \| null | Menu item last updated |  |
| `optionId` | string \| null | Topping option ID | Present on topping rows when includeToppings is enabled |
| `maxLimit` | integer \| null | Topping max limit |  |
| `groupId` | string \| null | Topping group ID |  |
| `groupName` | string \| null | Topping group name |  |
| `groupMin` | integer \| null | Topping group minimum |  |
| `groupMax` | integer \| null | Topping group maximum |  |
| `groupType` | string \| null | Topping group type |  |
| `country` | string | Country | ISO2 country code (mx, co, ar, br, cl, pe, ec, uy, cr) |
| `currency` | string \| null | Currency | ISO 4217 local market currency code (MXN, COP, ARS, BRL, CLP, PEN, USD, UYU, CRC) |
| `language` | string \| null | Language | Primary market language code (es or pt) on discoverCountries rows |
| `proxyCountry` | string \| null | Proxy country | ISO2 proxy country code in discoverCountries rows |
| `host` | string \| null | Host | Market web hostname in discoverCountries rows |
| `url` | string | URL | Rappi page URL |
| `rating` | number \| null | Rating |  |
| `reviewAmount` | integer \| null | Review count |  |
| `brandRating` | number \| null | Brand average rating |  |
| `eta` | string \| null | ETA |  |
| `deliveryCost` | number \| string \| null | Delivery cost |  |
| `hasFreeShipping` | boolean \| null | Free shipping flag |  |
| `promotionText` | string \| null | Promotion text |  |
| `status` | string \| null | Store status | Store status such as OPEN or CLOSED |
| `isNew` | boolean \| null | New listing flag |  |
| `isPrimeExclusive` | boolean \| null | Prime exclusive flag |  |
| `categories` | array \| null | Categories |  |
| `categorySlug` | string \| null | Category slug |  |
| `categoryId` | string \| integer \| null | Category ID |  |
| `servesCuisine` | array \| string \| null | Cuisine types |  |
| `openingHoursSpecification` | array \| object \| null | Opening hours |  |
| `logo` | string \| null | Logo URL |  |
| `image` | string \| null | Cover image URL |  |
| `icon` | string \| null | Category icon |  |
| `brandId` | string \| null | Brand ID | Rappi chain brand id when present |
| `brandName` | string \| null | Brand name |  |
| `query` | string \| null | Search query | Present on search-derived rows in mode=search |
| `productHits` | array \| null | Search product ID hits |  |
| `menuItemCount` | integer \| null | Menu item count |  |
| `enriched` | boolean \| null | Detail enriched flag |  |
| `childTruncated` | boolean \| null | Child rows capped flag |  |
| `childTotal` | integer \| null | Total child rows before cap |  |
| `ratingUnknown` | boolean \| null | Rating unknown flag |  |
| `source` | string \| null | Extraction source | Surface or endpoint identifier (e.g. catalog-paged, restaurants-bus.store, next_data.catalog, rappi) |
| `scrapedAt` | string \| null | Scraped at |  |
| `lat` | number \| null | Latitude |  |
| `lng` | number \| null | Longitude |  |
| `defaultLat` | number \| null | Default market latitude |  |
| `defaultLng` | number \| null | Default market longitude |  |
| `verticalGroup` | string \| null | Home category vertical group |  |
| `groupTitle` | string \| null | Store shelf group title |  |
| `phones` | array \| null | Merchant phones (optional, typically empty on public surfaces) | Rappi public browsing surfaces do not publish merchant phone numbers; usually [] with reason in leadAbsences |
| `emails` | array \| null | Merchant emails (optional, typically empty on public surfaces) | Rappi public browsing surfaces do not publish merchant email addresses; usually [] with reason in leadAbsences |
| `address` | object \| null | Merchant address |  |
| `addressCheck` | object \| null | Structured address quality check |  |
| `geo` | object \| null | Merchant coordinates |  |
| `person` | object \| null | Named merchant contact (nullable) | Optional named merchant contact; null/omitted on public Rappi pages (see leadAbsences.person) |
| `org` | object \| null | Merchant organization |  |
| `web` | object \| null | Merchant website and socials |  |
| `leadSource` | string \| null | Lead source surface |  |
| `leadReveal` | string \| null | Lead reveal mechanism |  |
| `leadAbsences` | object \| null | Evidence-based missing lead reasons |  |
| `jsonLd` | object \| null | Raw JSON-LD block | Raw Schema.org JSON-LD Restaurant object extracted from SSR detail HTML when available |
| `raw` | object \| null | Raw source metadata | Raw auxiliary fields preserved from the source payload |
| `error` | object \| string \| null | Row error | Diagnostic error payload when a row or target reports an upstream error |
| `changeType` | string \| null | Change type | Incremental monitoring diff state when incrementalMode is active: new, changed, unchanged, or expired |
| `changeStatus` | string \| null | Change status | Alias of changeType when incrementalMode is active |
| `previousValue` | object \| null | Previous values | Previous field values recorded when changeType is changed |

## Sample preview

All 3 rows of the free sample, one column per line; personal contact columns removed and emails masked. [Full sample CSV](https://shop.opendata.best/samples/rappi-menus.csv)

| Column | Row 1 | Row 2 | Row 3 |
|---|---|---|---|
| `type` | restaurant | restaurant | restaurant |
| `country` | mx | mx | mx |
| `storeId` | 1306709261 | 990007597 | 1930108416 |
| `brandId` |  |  |  |
| `name` | Little Caesars | Pizza Hut | Little Caesars Turbo |
| `slug` | little-caesars | pizza-hut | little-caesars-turbo |
| `url` | https://www.rappi.com.mx/restaurantes/1306709261-little-caesars | https://www.rappi.com.mx/restaurantes/990007597-pizza-hut | https://www.rappi.com.mx/restaurantes/1930108416-little-caesars-turbo |
| `logo` |  |  |  |
| `image` | https://images.rappi.com.mx/restaurants_background/supercheesepepperoni169centr… | https://images.rappi.com.mx/restaurants_background/phhutcheesedoritosv2-1793053… | https://images.rappi.com.mx/restaurants_background/pepperoni99desdeturbocentrad… |
| `rating` | 4.3 | 3.5 | 4.4 |
| `reviewAmount` | 118 | 134 | 152 |
| `eta` | 19 min | 14 min | 14 min |
| `deliveryCost` | 0 | 0 | 0 |
| `hasFreeShipping` | true | true | true |
| `promotionText` | Envío Gratis: mín $100 | Envío Gratis: mín $100 | Envío Gratis: mín $100 |
| `status` | OPEN | OPEN | OPEN |
| `isNew` | false | false | false |
| `isPrimeExclusive` |  |  |  |
| `categories` |  |  |  |
| `categorySlug` |  |  |  |
| `source` | search.astro | search.astro | search.astro |
| `scrapedAt` | 2026-11-27T01:13:23.293366+00:00 | 2026-11-27T01:13:23.293366+00:00 | 2026-11-27T01:13:23.293366+00:00 |
| `raw` | {"isNew":false,"status":"OPEN"} | {"isNew":false,"status":"OPEN"} | {"isNew":false,"status":"OPEN"} |
| `address` | {"street":null,"unit":null,"locality":null,"region":null,"postalCode":null,"cou… | {"street":null,"unit":null,"locality":null,"region":null,"postalCode":null,"cou… | {"street":null,"unit":null,"locality":null,"region":null,"postalCode":null,"cou… |
| `geo` |  |  |  |
| `org` | {"name":"Little Caesars","id":null} | {"name":"Pizza Hut","id":null} | {"name":"Little Caesars Turbo","id":null} |
| `web` | {"website":null,"socials":[]} | {"website":null,"socials":[]} | {"website":null,"socials":[]} |
| `leadSource` | search | search | search |
| `leadReveal` | visible | visible | visible |
| `leadAbsences` | {"phones":"not_verified (current surface provides no merchant phone)","emails":… | {"phones":"not_verified (current surface provides no merchant phone)","emails":… | {"phones":"not_verified (current surface provides no merchant phone)","emails":… |
| `query` | pizza | pizza | pizza |
| `productHits` | ["8496977","8496981","8496976","8496971","8496979","8496972","8496973","8496934… | ["26140078","23660048","23660109","23660094","23660247","23659999","23920396","… | ["32111641","9342778","9342773","32111605","9342768","9342766","9342805","93428… |
| `openingHoursSpecification` |  |  |  |
| `servesCuisine` |  |  |  |
| `enriched` | true | true | true |
| `addressCheck` | {"status":"ok","precision":"country","countryCode":"MX"} | {"status":"ok","precision":"country","countryCode":"MX"} | {"status":"ok","precision":"country","countryCode":"MX"} |

Logos, categories, addresses and map positions can be empty; addresses are limited to the first few stores.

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
Use the OpenData MCP server to collect Rappi Stores data. Request: Search words: pizza; Rappi country site: Mexico; City: Mexico City, Mexico. Return up to 20 rows (one row per entity) as a table with these columns: type, country, storeId, brandId, name, slug, url, logo, image, rating. Tell me how many rows were delivered and what they cost before showing them.
```

**Prompt to analyse the CSV**

```text
I attached a CSV export of Rappi Stores (36 columns, one row per entity). Sort by rating to compare stores in your chosen city. Compare review counts alongside ratings for similar stores. Sort by delivery cost to compare matching stores. Use only the values in the file and point out empty columns instead of guessing. Note: Logos, categories, addresses and map positions can be empty; addresses are limited to the first few stores.
```

## n8n, Clay and Make

All three run `lentic_clockss/rappi-scraper` with your Apify token; cap spending with `maxTotalChargeUsd`.

**Apify API**

```bash
curl -X POST "https://api.apify.com/v2/acts/lentic_clockss~rappi-scraper/run-sync-get-dataset-items?maxTotalChargeUsd=1" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"mode": "restaurants", "country": "mx", "citySlug": "guadalajara", "maxResults": 3}'
```

**n8n**: Apify node ([integration docs](https://docs.apify.com/platform/integrations/n8n)) → *Run an Actor and get dataset* → Actor `lentic_clockss/rappi-scraper` → paste the example input. Or the [n8n-nodes-opendata-actors](https://github.com/kaneliu120/n8n-nodes-opendata-actors) community node with *Max Total Charge (USD)* (`maxTotalChargeUsd`, default $1).

**Clay**: *Run Apify Actor* ([Clay × Apify](https://www.clay.com/integrations/data-provider/apify)); replace the `{{…}}` placeholder with a column reference.

```json
{
  "actorId": "lentic_clockss/rappi-scraper",
  "input": {
    "mode": "restaurants",
    "country": "mx",
    "citySlug": "guadalajara",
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

### How much does it cost to scrape Rappi?

The Actor uses pay-per-event pricing. The start event costs $0.005 per GB of allocated memory, with a minimum of one event. Default memory is 1024 MB, so one start event costs $0.005. Platform usage is included in these prices.

| Apify plan | Start at 1024 MB | Price per row | Price per 1,000 rows |
| --- | --- | --- | --- |
| Free | $0.005 | $0.003 | $3.00 |
| Starter | $0.005 | $0.0027 | $2.70 |
| Scale | $0.005 | $0.0024 | $2.40 |
| Business | $0.005 | $0.0021 | $2.10 |
| Platinum | $0.005 | $0.0021 | $2.10 |
| Diamond | $0.005 | $0.0021 | $2.10 |

`maxResults` applies to each input, defaults to `70`, and larger requests are collected in parts of 70. All row types share that input's allowance. Menu items, toppings and products are not free extras. Free-plan users have a limit of 200 rows per run and 10 total runs of this Actor.

The whole run stops at **Maximum cost per run**, named `maxTotalChargeUsd` in the API. Example: three URLs delivering 50 rows each produce 150 rows. On the Free plan, one start at 1024 MB plus 150 × $0.003 costs **$0.455**.

- The Apify Free plan includes **$5.00** in monthly usage credit (about **1,666 rows** at `$0.003` per row across Free-plan runs capped at 200 rows per run).

### Limitations

- Choose one of the 20 cities in Mexico, Colombia, Argentina, Chile or Peru; an empty or mismatched City uses the selected country’s capital.
- Addresses and map positions are limited to the first few stores and may still be empty; there is no separate restaurant selector or dish-by-dish menu.
- Brazil, Ecuador, Uruguay and Costa Rica, courier tracking, driver details, private owner contacts, merchant analytics and purchases are excluded.
- You can order 1 to 100,000 rows, with fewer delivered if fewer stores match.

- Nine markets are configured; not every mode or merchant is available in every market. Brazil (`br`) web HTML is blocked, so `restaurants`, `nearMe`, `category`, `search`, `home`, `brand`, `restaurant` and `discover*` use API or reference fallbacks, while `stores` web pages remain unavailable on `br`.
- City discovery is a supported-location list, not a complete directory of every served address. Unknown city slugs can fall back to the market default.
- Unrated restaurants can remain under `minRating`; missing opening status can remain under `openNow`. Other filters depend on available source flags.
- No guarantee of merchant phones, emails, named contacts or websites; inspect missing-field reasons.
- No login-only RappiPrime prices, checkout actions, travel bookings or RappiCard data.
- Optional menu and product collection can take longer and return fewer rows than requested.

## FAQ

**What information is in the Rappi store file?**

Each row describes a store, with its name, country, image and page link. You can compare ratings, review counts, delivery estimates and costs. References identify products matching your search. Logos and categories appear when the site shows them and can be empty. Addresses and map positions are limited to the first few stores and can be empty. The sample on this page shows the exact column names.

**How do I choose the city and type of store for a Rappi order?**

Pick the Rappi country site, Mexico, Colombia, Argentina, Chile or Peru, and a city from the list, for example Bogotá, Colombia or Mexico City, Mexico, and enter search words such as pizza or hamburguesas. Then set a whole-number maximum of rows.

**Which countries does the Rappi data cover, and what is left out?**

It covers public Rappi stores found by a search in Mexico, Colombia, Argentina, Chile and Peru; Brazil, Ecuador, Uruguay and Costa Rica are not offered. Rappi Favor package tracking, courier data and private phone numbers or emails of owners are not collected. An order can ask for 1 up to 100,000 rows.

**Can I map restaurant density in Bogotá with Rappi store data?**

Only in part. Order Bogotá, Colombia with search words such as hamburguesas or pizza and a row maximum that fits the area. Every row has the store name, rating, delivery cost and link, but addresses and map positions can be filled only for the first few stores and can be empty, so most rows cannot be plotted on a map without looking the address up yourself. Repeat the order for Mexico City, Mexico or another city to compare markets.

**How long does a Rappi store file take to arrive?**

Most Rappi orders arrive within 24–48 hours of payment and at the latest within 72 hours. The store pages are read after you order, so the file shows the merchants Rappi lists for your city at that time. If the city has fewer matching stores than the rows you paid for, the amount for the missing rows is credited to your account balance automatically. The file is downloaded from the order page.

**Is it legal to scrape Rappi?**

This Actor is intended for public data. You are responsible for Rappi's terms and applicable data-protection law. Processing personal data requires a lawful basis; public availability alone does not establish one.

**Why did my run end as ABORTED?**

Check the status message. A queued automatic-resume message means a temporary pause; a manual abort is different and does not promise automatic completion.

**How many results can I get?**

Request up to 5000 rows per input. Actual delivery depends on availability, optional rows and your spending limit. Free-plan caps still apply.

**Why are some fields empty?**

Pages expose different details. Missing ratings, unavailable menus and failed detail enrichment can leave gaps. Contact fields are not guaranteed.

**Why do `leadAbsences` reasons look different from earlier runs?**

From November 2026 each reason is an English code instead of Chinese text: Field Earlier value New value phones , emails , address , geo , web.* "\u672a\u9a8c\u8bc1\uff08..." not_verified (current surface provides no merchant ) person , org "\u672a\u9a8c\u8bc1\uff08..." not_verified (page names no ... / not a verified merchant entity) address , geo (enrichment failed) "\u672a\u9a8c\u8bc1\uff08..." not_verified (detail enrichment failed) detail / entity MX page checks "\u672c\u7ad9\u65e0\uff08..." not_verified (...) / not_on_list_page (...) names the missing attribute; neither code proves the merchant lacks contact details.

**Can I collect an entire restaurant menu?**

Enable includeMenuItems , but no more than 25 child rows per store are emitted. Menu items and toppings share that cap and the input's maxResults .

**What is the difference between a brand and a restaurant?**

A delivery-brand link lists chain locations. A restaurant link identifies one store and its menu. Use brandId for the former and storeId for the latter.

## Related food delivery sources

- [Deliveroo Restaurants & Menus | Dishes, Prices & Markets](deliveroo-com.md)
- [DoorDash Restaurants | Ratings, Price Ranges & Delivery Fees](doordash-com.md)
- [Foodora Restaurants | Cuisines, Ratings & Delivery Fees](foodora-com.md)
- [Foodpanda Restaurants | Cuisines, Ratings & Vendor Codes](foodpanda-com.md)
- [GrabFood Restaurants & GrabMart Shops | Ratings & Fees](grab-com.md)
- [iFood Brazil Restaurants | Names, Merchant IDs & Links](ifood-com-br.md)
- [PedidosYa Restaurants | Ratings, Delivery Prices & Markets](pedidosya-com.md)
- [Talabat Restaurants & Menus | Dishes, Prices & Area IDs](talabat-com.md)
- [Uber Eats Stores | Ratings, Price Levels & Delivery Times](ubereats-com.md)
- [Wolt Restaurants & Venues | Ratings, Price Range & Fees](wolt-com.md)

_Generated 2026-11-30 from the live shop catalog, the Actor schemas and README, and the channel configs. Every link returned HTTP 200 when generated._
