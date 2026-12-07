# PedidosYa Restaurants | Ratings, Delivery Prices & Markets

**PedidosYa 餐厅｜评分、配送费与市场**

Food delivery / 外卖 · Source: pedidosya.com.pe · Full web page: [https://kaneliu120.github.io/datasets/pedidosya-com/](https://kaneliu120.github.io/datasets/pedidosya-com/)

A spreadsheet of PedidosYa restaurants in 15 Latin American countries, with ratings, delivery details and page links for your chosen city.

| | |
|---|---|
| Coverage | PedidosYa restaurant listings, ratings, delivery fees, categories and menu prices across 15 Latin American markets, one row per entity. |
| Collection modes | Auto (infer from the fields you fill) (`auto`), City restaurant list (`city`), Restaurant menu (`restaurant`), Category in a city (`category`), Chain in a city (`chain`), Discover cities (`discoverCities`), Discover countries (`discoverCountries`), Discover categories (`discoverCategories`), Discover sitemap (`discoverSitemap`), Start URLs (`startUrls`) |
| Markets (15) | Argentina, Bolivia, Chile, Costa Rica, Dominican Republic, Ecuador, El Salvador, Guatemala, Honduras, Nicaragua, Panama, Paraguay, Peru, Uruguay, Venezuela |
| Row contract | 1 row = 1 entity. Each row is one public PedidosYa restaurant, with ratings and delivery details to compare. |
| Output fields | 88 documented; free sample has 40 columns, collected 2026-11-27 |
| Order size | 1–100,000 rows per shop order (default 200) |

## Where to get it

| Channel | Link |
|---|---|
| OpenData Shop | [Order as CSV or Excel (English product page)](https://shop.opendata.best/products/pedidosya-menus) |
| OpenData Shop | [中文商品页](https://shop.opendata.best/products/pedidosya-menus?lang=zh) |
| Free sample | [Online sample preview](https://shop.opendata.best/samples/pedidosya-menus) |
| Free sample | [Download the sample CSV (no login)](https://shop.opendata.best/samples/pedidosya-menus.csv) |
| Claude | [Connect Claude to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-claude) |
| Gemini | [Connect Gemini CLI to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-gemini) |
| MCP gateway | [OpenAPI description of this source's MCP tool](https://ai.opendata.best/s/pedidosya-com/openapi.json) |
| Apify Store | [Apify Actor pedidosya-scraper](https://apify.com/lentic_clockss/pedidosya-scraper) |
| RapidAPI | [RapidAPI listing (Food Delivery Data team)](https://rapidapi.com/opendata-best-food-delivery-data/api/pedidosya-latin-america-restaurants-and-menus) |
| n8n | [n8n-nodes-opendata-actors (OpenData Catalog node, source pedidosya-com)](https://www.npmjs.com/package/n8n-nodes-opendata-actors) |
| Wiki | [Encyclopedia article for this Actor / Worker](https://kaneliu120.github.io/wiki/actors/pedidosya-com/) |
| Wiki | [Directory of all public Apify Actors and Workers](https://kaneliu120.github.io/wiki/apify-actors/) |
| Hugging Face | [Sample CSV on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/samples/pedidosya-menus.csv) |
| Hugging Face | [Product documentation on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/products/pedidosya-com.md) |
| Web page | [https://kaneliu120.github.io/datasets/pedidosya-com/](https://kaneliu120.github.io/datasets/pedidosya-com/) |

MCP endpoint for this source: `https://ai.opendata.best/s/pedidosya-com/mcp` · all sources: `https://ai.opendata.best/mcp` (MCP clients only).

## Overview

You get a file with one row per restaurant, read from public PedidosYa restaurant lists for your chosen city.

You can see restaurant names, food categories and photos, with reference numbers and links to their pages. You can compare ratings and review counts, delivery fee details and estimated delivery times. You can see the city, country site and map position, with opening status, price level and public offers.

The 15 country sites are Argentina, Bolivia, Chile, Costa Rica, Dominican Republic, Ecuador, El Salvador, Guatemala, Honduras, Nicaragua, Panama, Paraguay, Peru, Uruguay and Venezuela.

### What the file contains

- **Restaurants and cuisines.** You can see restaurant names, food categories and photos, with reference numbers and links to their pages.
- **Ratings and delivery.** You can compare ratings and review counts, delivery fee details and estimated delivery times.
- **Places and availability.** You can see the city, country site and map position, with opening status, price level and public offers.

### What does PedidosYa Scraper do?

PedidosYa Scraper collects public listings and menus from country sites such as `pedidosya.cl`, `pedidosya.com.ar` and `pedidosya.com.pe`. It is unofficial and not affiliated with PedidosYa or Delivery Hero.

- **Listings:** `city`, `category` and `chain` return restaurant rows.
- **Restaurant details:** `restaurant` accepts a restaurant URL, ID or slug.
- **Several URLs:** `startUrls` accepts city-list and restaurant addresses.
- **Discovery:** `discoverCities`, `discoverCountries`, `discoverCategories` and `discoverSitemap` return navigation rows.
- **Menu rows:** `includeMenuItems` and `enrichMenus` are off by default. Each added menu row is billed like any other row.

Markets: 15 active country sites.

| Market | Code | Country site |
| --- | --- | --- |
| Argentina | `ar` | `pedidosya.com.ar` |
| Bolivia | `bo` | `pedidosya.com.bo` |
| Chile | `cl` | `pedidosya.cl` |
| Costa Rica | `cr` | `pedidosya.cr` |
| Dominican Republic | `do` | `pedidosya.com.do` |
| Ecuador | `ec` | `pedidosya.com.ec` |
| El Salvador | `sv` | `pedidosyasv.com.sv` |
| Guatemala | `gt` | `pedidosya.com.gt` |
| Honduras | `hn` | `pedidosya.com.hn` |
| Nicaragua | `ni` | `pedidosyani.com.ni` |
| Panama | `pa` | `pedidosya.com.pa` |
| Paraguay | `py` | `pedidosya.com.py` |
| Peru | `pe` | `pedidosya.com.pe` |
| Uruguay | `uy` | `pedidosya.com.uy` |
| Venezuela | `ve` | `pedidosya.com.ve` |

Colombia (`co`) and Mexico (`mx`) are retired on PedidosYa: their addresses redirect to the global country picker, so they are not offered and their URLs are rejected. Availability varies by market; this list does not guarantee complete coverage. `RUN_SUMMARY.marketCoverage` records the active and retired markets for each run.

### What data can you extract from PedidosYa?

Fields vary by row type and page. Missing values can be empty or absent; examples illustrate the format, not a current offer.

#### Restaurant rows: `rowType=restaurant`

| Field | Description | Example |
| --- | --- | --- |
| `id` | Restaurant row identifier | `51946` |
| `partnerId` | PedidosYa restaurant identifier | `51946` |
| `name` | Restaurant name | `Example Restaurant` |
| `url` | Restaurant page | `https://www.pedidosya.cl/restaurantes/santiago/subway-51946-menu` |
| `market` | Country code | `cl` |
| `citySlug` | City used in the address | `santiago` |
| `rating` | Listed rating | `4.5` |
| `ratingCount` | Number of ratings | `120` |
| `deliveryPrice` | Delivery-price object, when available | `null` |
| `categories` | Listed food categories | `["Pizza"]` |
| `businessStatus` | Restaurant opening state, not billing status | `OPEN` |
| `streetAddress` | Street from the restaurant detail page, when present | `Av. Example 123` |
| `addressLocality` | Locality from the restaurant detail page, when present | `Santiago` |
| `openingHoursSpecification` | Opening hours from the restaurant detail page, when present | `[{"dayOfWeek": "Monday", "opens": "11:00", "closes": "23:00"}]` |
| `changeType` | `new` or `changed`; only when `monitor=true` | `new` |

`leadPhone` is not available on public PedidosYa pages; it is omitted when absent, never guessed.

#### Menu rows: `rowType=menuItem`

| Field | Description | Example |
| --- | --- | --- |
| `productId` | Menu product identifier | `example-product` |
| `name` | Product name | `Example sandwich` |
| `section` | Menu section | `Sandwiches` |
| `finalPrice` | Listed final price | `5990` |
| `originalPrice` | Original price, if shown | `6990` |
| `currency` | Price currency | `CLP` |
| `restaurantId` | Parent restaurant identifier | `51946` |
| `restaurantName` | Parent restaurant name | `Example Restaurant` |
| `restaurantUrl` | Parent page address | `https://www.pedidosya.cl/restaurantes/santiago/subway-51946-menu` |

Menu rows also copy the parent city, address (`restaurantAddress`) and location.

#### City rows: `rowType=city`

| Field | Description | Example |
| --- | --- | --- |
| `citySlug` | City address segment | `lima` |
| `name` | City label | `Lima` |
| `source` | Indicates page-derived or seeded discovery | `discover_cities_seed` |

#### Country rows: `rowType=country`

| Field | Description | Example |
| --- | --- | --- |
| `market` | Country code | `pe` |
| `name` | Country label | `Peru` |
| `url` | Country homepage | `https://www.pedidosya.com.pe/` |

#### Category rows: `rowType=category`

| Field | Description | Example |
| --- | --- | --- |
| `categorySlug` | Category filter value | `pizza` |
| `name` | Category label | `Pizza` |

#### Restaurant-URL rows: `rowType=sitemap_url`

| Field | Description | Example |
| --- | --- | --- |
| `url` | Discovered restaurant address | `https://www.pedidosya.cl/restaurantes/santiago/subway-51946-menu` |
| `vendorSlug` | Restaurant address segment | `subway-51946-menu` |

### How to scrape PedidosYa

1. Open PedidosYa Scraper in Apify Console (a free account is enough).
2. Choose `market` and fill one target, such as `citySlug`. Leave `mode` on `auto`.
3. Set `maxResults` to `5`.
4. Click **Start** and wait for the run to finish.
5. Open the dataset and download JSON, CSV or Excel, or read the rows through the API.

Empty input starts a Lima, Peru example run of at most 3 rows. Changing only the market uses that market's sample city. Normal row and start charges apply.

#### City listings

Fill `citySlug`, such as `lima`. Use `page` and `maxPages` to control the listing pages considered.

`maxPages` defaults to `1` and accepts `1`–`50`. Each listing page holds about 20 restaurants, so pages and rows grow together:

| `maxPages` | Listing rows considered (about) |
| --- | --- |
| `1` | 20 |
| `5` | 100 |
| `25` | 500 |
| `50` | 1,000 |

`maxResults` still caps the rows delivered and billed, so raise both for a broader listing.

#### Monitor changes between runs

Set `monitor` to `true` and keep the same target settings on each run. The first run delivers every row with `changeType=new`. Later runs compare each row with the previous snapshot: new restaurants get `changeType=new`, changed rows get `changeType=changed`, and unchanged rows are skipped and not billed. A run with no changes finishes as `SUCCEEDED` with 0 rows.

`RUN_SUMMARY.monitorSummary` reports `baselineCount`, `newCount`, `changedCount`, `unchangedCount`, `removedCount` and up to 50 `removedIds`. The collection time `scrapedAt` is ignored when comparing rows.

#### Restaurant details

Fill `restaurantUrl`, or `partnerId` with the matching market, or `vendorSlug` with `citySlug`. Enable `includeMenuItems` for separate products; otherwise you get restaurant rows.

#### Category listings

Fill `categorySlug`, such as `pizza`, and optionally `citySlug`. Without a city, the market's sample city is used.

#### Chain listings

Fill `chainName` and optionally `citySlug`. Matching uses restaurant names or addresses, not a complete chain registry.

#### Start URLs

Fill `startUrls` with country-site listing or restaurant addresses. Each URL has its own `maxResults` limit.

#### Discover cities

Choose `discoverCities` and a market to get city slugs.

#### Discover countries

Choose `discoverCountries` to list country sites. No target is needed.

#### Discover categories

Choose `discoverCategories`, a market and optionally a city to get category labels and slugs.

#### Discover restaurant URLs

Choose `discoverSitemap` and a market. Rows contain addresses, not complete restaurant details.

### What you can do with it

- Count distinct restaurant reference numbers to compare cities.
- Compare ratings alongside review counts for similar cuisines.
- Filter by food category to compare restaurants serving similar meals.

### Why use this PedidosYa scraper?

- **Pay per row.** Only rows written to the dataset incur row charges.
- **Keep delivered rows.** A run that reaches its timeout delivers the rows collected so far and gives you a cursor to continue.
- **Clear input errors.** Messages name the field and expected format.
- **Linked products.** Menu rows carry their parent restaurant identifiers.
- **Several inputs.** Collect multiple URLs in one run.
- **No proxy setup.** You do not need to set up proxies.

## 中文说明

每条是一家公开的 PedidosYa 餐厅，提供评分和配送信息，方便比较。选择“国家站”，并按餐厅列表网址中的写法填写“城市”，例如 santiago 或 lima。

你会得到一份文件，每条是一家餐厅，来自你所选城市的 PedidosYa 公开餐厅列表。

你可以查看餐厅名称、餐饮类别、照片、参考编号和页面链接。还可比较评分、评价数、配送费信息和预计配送时间，查看城市、国家站和地图位置，以及营业状态、价格档次和公开优惠。

15 个国家站为阿根廷、玻利维亚、智利、哥斯达黎加、多米尼加、厄瓜多尔、萨尔瓦多、危地马拉、洪都拉斯、尼加拉瓜、巴拿马、巴拉圭、秘鲁、乌拉圭和委内瑞拉。

- **餐厅与菜系**：你可以查看餐厅名称、餐饮类别、照片、参考编号和页面链接。
- **评分与配送**：你可以比较评分、评价数、配送费信息和预计配送时间。
- **地点与营业情况**：你可以查看城市、国家站和地图位置，以及营业状态、价格档次和公开优惠。

**用法**

- 统计不重复的餐厅参考编号，比较各城市。
- 结合评价数，比较相似菜系餐厅的评分。
- 按餐饮类别筛选，比较提供相似餐食的餐厅。

**限制**

- 每个订单限一个国家站和一个城市，城市使用小写字母和连字符。
- 不包含单道菜品、菜单价格、菜系筛选、粘贴链接查询和 PedidosYa Market 生鲜杂货。
- 不包含配送员位置、骑手个人信息、餐厅员工联系方式和后台销售数字。
- 配送费以本国币种标示；可订购 1 至 100,000 条，但匹配条数可能较少。

## Input parameters

All 20 parameters of the Apify Actor `lentic_clockss/pedidosya-scraper` (from its input schema).

| Parameter | Title | Type | Default / allowed | What it does |
|---|---|---|---|---|
| `mode` | Mode | string | default `"auto"`; one of `auto`, `city`, `restaurant`, `category`, `chain`, `discoverCities`, `discoverCountries`, `discoverCategories`, `discoverSitemap`, `startUrls` | Leave on Auto: the mode follows the field you fill (start URLs > restaurant URL / partner id / vendor slug > chain name > category slug > city slug). Pick a Discover mode to list cities, countries, categories or sitemap entries without any target. |
| `market` | Market | string | default `"pe"`; one of `ar`, `bo`, `cl`, `cr`, `do`, `ec`, `sv`, `gt`, `hn`, `ni`, `pa`, `py`, `pe`, `uy`, `ve` | Country site to collect from. Choose the country matching your city or restaurant address. PedidosYa has 15 active Latin American markets; Colombia (co) and Mexico (mx) are retired on PedidosYa and are not offered. |
| `startUrls` | Start URLs | array | — | PedidosYa city-list or restaurant addresses from a country site (pedidosya.com.ar, pedidosya.cl, ...). Each address is one target with its own maxResults. |
| `restaurantUrl` | Restaurant URL | string | — | Full restaurant address, e.g. https://www.pedidosya.cl/restaurantes/santiago/subway-51946-menu |
| `partnerId` | Partner / vendor id | string | — | Restaurant ID, such as 51946. Set the matching market; vendorCode is also accepted as an alias. |
| `vendorSlug` | Vendor slug | string | — | Restaurant address segment, e.g. subway-51946-menu; use together with City slug. |
| `chainName` | Chain name filter | string | — | Chain name, e.g. mcdonalds. Lists that chain's restaurants in the city above (or the market's main city). |
| `categorySlug` | Category slug | string | — | Food category, e.g. pizza, sushi, hamburguesas. Lists restaurants of that category in the city above (or the market's main city). |
| `citySlug` | City slug | string | — | City as it appears in PedidosYa URLs, e.g. lima, santiago, buenos-aires, montevideo. Filled alone, the run lists that city's restaurants. |
| `maxResults` | Max results per URL or target | integer | default `70`; 1–500 | Maximum rows for each startUrls URL; other modes have one target. Default 70, with larger requests collected in parts of at most 70 rows. Restaurant and menu rows share this limit. Maximum cost per run also applies; Free-plan users are limited to 200 rows per run and 10 runs. |
| `includeMenuItems` | Include menu items | boolean | default `false` | Include menu products as separate menuItem rows. Off by default; each added row is billed and shares maxResults with its restaurant target. |
| `enrichMenus` | Enrich listing with full menus | boolean | default `false` | Fetch menu rows after a city, category or chain listing for up to maxEnrich restaurants. Also enable includeMenuItems; added rows are billed and count toward the same maxResults limit. |
| `maxEnrich` | Maximum restaurants whose menus are fetched when enrichMenus and includeMenuItems are enabled. Use 0 to skip this extra collection. | integer | default `5`; 0–50 | Maximum restaurants whose menus are fetched when enrichMenus and includeMenuItems are enabled. Use 0 to skip this extra collection. |
| `maxMenuItemsPerRestaurant` | Max menu items per restaurant | integer | default `20`; 0–200 | Per-parent cap for menuItem rows. The current input target's maxResults budget still applies. |
| `maxPages` | Max city list pages | integer | default `1`; 1–50 | Maximum listing pages to consider, starting at page. Allowed 1–50, default 1. Each page holds about 20 restaurants, so 1–50 pages cover up to about 1,000 listing rows; maxResults still caps the rows delivered. |
| `page` | First listing page to collect. Page numbering starts at 1. | integer | default `1`; 1–200 | First listing page to collect. Page numbering starts at 1. |
| `monitor` | Incremental monitor mode | boolean | default `false` | Compare collected rows against the previous snapshot for the same target (same mode, market and target fields). Each delivered row gets changeType new or changed; rows identical to the previous snapshot are skipped and not billed. The first run delivers every row as new. RUN_SUMMARY.monitorSummary reports new, changed, unchanged and removed counts. |
| `cursor` | Continue from cursor | string | — | Paste RUN_SUMMARY.nextCursor from an earlier run that stopped at its time limit to continue with the same target settings. The site's own continuation object is pasted as JSON text (for example {"version":1,...}). Usually leave empty. |
| `proxyCountry` | Access country override | string | — | Optional two-letter country code for regional access. Leave empty to follow market. |
| `workerBaseUrl` | Developer testing URL | string | — | Leave empty. Used only by the developer for testing. |

### Example input

**Example input**

```json
{
  "market": "pe",
  "citySlug": "lima",
  "maxResults": 5
}
```

**Example input**

```json
{
  "market": "cl",
  "partnerId": "51946",
  "includeMenuItems": true,
  "maxResults": 5
}
```

**Example input**

```json
{
  "market": "pe",
  "citySlug": "lima",
  "categorySlug": "pizza",
  "includeMenuItems": true,
  "enrichMenus": true,
  "maxEnrich": 1,
  "maxResults": 5
}
```

## Output fields

| Field | Type | Title | Description |
|---|---|---|---|
| `rowType` | string \| null | Billed entity type | restaurant \| menuItem \| city \| country \| category \| sitemap_url |
| `itemType` | string \| null | Item type | Detailed row category: restaurant, chain_restaurant, menu_product, city, country, category or sitemap_url. |
| `id` | string \| number \| integer \| null | Stable entity ID | Row identifier used to distinguish entities. Menu rows combine restaurant and product identifiers; discovery identifiers include the market and relevant city or category. |
| `source` | string \| null | Data source |  |
| `market` | string \| null | PedidosYa market |  |
| `partnerId` | string \| null | Partner ID |  |
| `vendorCode` | string \| null | Vendor code |  |
| `title` | string \| null | Title |  |
| `name` | string \| null | Name |  |
| `url` | string \| null | URL |  |
| `pageUrl` | string \| null | Source page URL |  |
| `citySlug` | string \| null | City slug |  |
| `categorySlug` | string \| null | Category slug | Emitted on category rows only; restaurant rows leave this unset. |
| `rating` | string \| number \| null | Rating |  |
| `ratingCount` | number \| integer \| null | Rating count |  |
| `priceClassification` | string \| null | Price classification |  |
| `deliveryType` | string \| null | Delivery type |  |
| `deliveryPrice` | object \| null | Delivery price |  |
| `deliveryBucket` | object \| null | Delivery bucket |  |
| `distance` | object \| null | Distance detail |  |
| `deliveryPerformance` | object \| null | Delivery performance | Delivery-speed and distance details, when PedidosYa provides them. |
| `categories` | array \| null | Categories |  |
| `mainFoodCategories` | array \| null | Main food categories |  |
| `discounts` | array \| null | Discounts |  |
| `discountSummary` | object \| null | Discount summary | Discount details, when PedidosYa provides them. |
| `isDestacado` | boolean \| null | Featured listing |  |
| `isExclusive` | boolean \| null | Is exclusive |  |
| `isNew` | boolean \| null | Is new |  |
| `paymentMethods` | array \| null | Payment methods |  |
| `status` | string \| null | Business status | Restaurant opening state, such as OPEN or CLOSED. This is not a billing status; businessStatus carries the same value. |
| `businessStatus` | string \| null | Business status (alias) | Restaurant opening state, also provided as status. |
| `logo` | string \| null | Logo |  |
| `foodImage` | object \| null | Food image |  |
| `location` | object \| null | Restaurant location |  |
| `restaurantId` | string \| number \| integer \| null | Parent restaurant ID |  |
| `restaurantName` | string \| null | Parent restaurant name |  |
| `restaurantUrl` | string \| null | Parent restaurant URL |  |
| `restaurantCity` | string \| null | Parent restaurant city |  |
| `restaurantAddress` | object \| string \| null | Parent restaurant address | Parent restaurant address when provided by the source page. Listing rows often have no address. |
| `restaurantLocation` | object \| null | Parent restaurant location |  |
| `enrichedFrom` | string \| null | Enriched from vendor | Restaurant reference for a row obtained through menu enrichment, when present. |
| `matchedChain` | string \| null | Matched chain filter | Matched chain filter when present. Do not expect this field on every chain restaurant row. |
| `productId` | string \| number \| integer \| null | Product id | menu_product rows only. |
| `price` | string \| number \| integer \| null | Price | menu_product rows only. |
| `section` | string \| null | Menu section |  |
| `sectionId` | string \| null | Menu section id |  |
| `description` | string \| null | Menu item description |  |
| `finalPrice` | number \| null | Final price |  |
| `originalPrice` | number \| null | Original price |  |
| `currency` | string \| null | Currency |  |
| `enabled` | boolean \| null | Menu item enabled |  |
| `images` | object \| null | Menu item images |  |
| `tags` | object \| null | Menu item tags |  |
| `globalDiscounts` | array \| null | Global discounts |  |
| `cheapMealId` | string \| number \| integer \| null | Cheap meal id |  |
| `vendorSlug` | string \| null | Vendor slug | sitemap_url rows only. |
| `leadPhone` | string \| null | Lead phone | Not available on public anonymous PedidosYa pages (omitted when absent). |
| `leadCompanyName` | string \| null | Lead company name |  |
| `leadStreet` | string \| null | Lead street |  |
| `leadCity` | string \| null | Lead city |  |
| `leadLat` | number \| null | Lead latitude |  |
| `leadLng` | number \| null | Lead longitude |  |
| `leadSchedules` | array \| null | Lead opening hours |  |
| `leadState` | string \| null | Lead state |  |
| `leadGeneralScore` | number \| null | Lead general score |  |
| `leadValidReviewCount` | number \| integer \| null | Lead valid review count |  |
| `leadTopCategories` | array \| null | Lead top categories |  |
| `leadPaymentMethods` | array \| null | Lead payment methods |  |
| `leadSource` | string \| null | Lead source |  |
| `code` | string \| null | Code alias | Input alias only; not emitted on restaurant rows. |
| `slug` | string \| null | Slug | Input alias only; not emitted on restaurant rows. |
| `cuisineSlug` | string \| null | Cuisine slug | Input alias only; not emitted on restaurant rows. |
| `chain` | string \| null | Chain label | Not normally included in rows; chain listings are identified by itemType equal to chain_restaurant. |
| `categoryName` | string \| null | Menu category | Not currently emitted on restaurant rows. |
| `streetAddress` | string \| null | Street | Emitted on restaurant rows (and copied to restaurantAddress on child rows) from restaurant detail pages. |
| `addressLocality` | string \| null | Locality | Emitted on restaurant rows (and copied to restaurantAddress on child rows) from restaurant detail pages. |
| `postalCode` | string \| null | Postal code | Postal code from the restaurant detail page, when present. |
| `openingHoursSpecification` | array \| object \| null | Opening hours | Opening hours from the restaurant detail page, when present. |
| `priceDetail` | object \| null | Price detail |  |
| `currencyMask` | string \| null | Currency format |  |
| `discount` | object \| null | Discount |  |
| `legacyId` | string \| number \| integer \| null | Legacy ID |  |
| `feedback` | object \| null | Feedback summary |  |
| `nutritionInfo` | object \| null | Nutrition info |  |
| `kviType` | string \| null | Price tag type |  |
| `productRating` | number \| null | Product rating |  |
| `changeType` | string \| null | Change type | Set to new or changed when monitor=true. |
| `scrapedAt` | string \| null | Scraped at |  |

## Sample preview

All 3 rows of the free sample, one column per line; personal contact columns removed and emails masked. [Full sample CSV](https://shop.opendata.best/samples/pedidosya-menus.csv)

| Column | Row 1 | Row 2 | Row 3 |
|---|---|---|---|
| `itemType` | restaurant | restaurant | restaurant |
| `market` | cl | cl | cl |
| `partnerId` | 360153 | 563873 | 584755 |
| `vendorCode` | 360153 | 563873 | 584755 |
| `id` | 360153 | 563873 | 584755 |
| `name` | Under Pizza - República | McDonald's República Chicken | Oh My Pizza Republica |
| `title` | Under Pizza - República | McDonald's República Chicken | Oh My Pizza Republica |
| `url` | https://www.pedidosya.cl/restaurantes/santiago/under-pizza-republica-89828132-3… | https://www.pedidosya.cl/restaurantes/santiago/mcdonalds-republica-chicken-2cbb… | https://www.pedidosya.cl/restaurantes/santiago/oh-my-pizza-republica-de0af586-7… |
| `logo` | hwj9fd-logo.jpg | 1e898d0c-60da-42e5-8c0f-094ea92bc4d6.jpg | af40bf54-cb5a-41f1-a81a-34d00282ce14.png |
| `foodImage` | {"url":"https://pedidosya.dhmedia.io/image/pedidosya/profile-headers/9aa959aa-1… | {"url":"https://pedidosya.dhmedia.io/image/pedidosya/profile-headers/9e63704a-b… | {"url":"https://pedidosya.dhmedia.io/image/pedidosya/profile-headers/a008911e-7… |
| `citySlug` | santiago | santiago | santiago |
| `rating` | 4.72 | 4.14 | 4.59 |
| `ratingCount` | 553 | 49 | 98 |
| `deliveryPrice` | {"deliveryFeeTotal":700,"deliveryFeeTotalMiddleEnd":700,"deliveryFeeTotalWithDi… | {"deliveryFeeTotal":700,"deliveryFeeTotalMiddleEnd":700,"deliveryFeeTotalWithDi… | {"deliveryFeeTotal":700,"deliveryFeeTotalMiddleEnd":700,"deliveryFeeTotalWithDi… |
| `deliveryType` | OWN_DELIVERY | OWN_DELIVERY | OWN_DELIVERY |
| `deliveryBucket` | {"id":null,"label":"20 min","lower":20,"upper":40} | {"id":null,"label":"15 min","lower":15,"upper":35} | {"id":null,"label":"15 min","lower":15,"upper":35} |
| `distance` | {"delivery":{"bucketLower":20,"bucketUpper":40,"icon":"NORMAL","label":"","valu… | {"delivery":{"bucketLower":15,"bucketUpper":35,"icon":"NORMAL","label":"","valu… | {"delivery":{"bucketLower":15,"bucketUpper":35,"icon":"NORMAL","label":"","valu… |
| `priceClassification` | EXPENSIVE | CHEAP | VERY_EXPENSIVE |
| `categories` | ["Pizzas"] | ["Pollo Frito","Sándwiches"] | ["Pizzas"] |
| `mainFoodCategories` | ["Pizzas"] | ["Pollo Frito","Sándwiches"] | ["Pizzas"] |
| `location` | {"latitude":-33.44822867336421,"longitude":-70.6684913} | {"latitude":-33.44887,"longitude":-70.66818585} | {"latitude":-33.4491563,"longitude":-70.6682783} |
| `discounts` | [{"amount":100,"calculationType":"PERCENTAGE","conditions":{"SUBSCRIPTION":[{"a… | [{"amount":100,"calculationType":"PERCENTAGE","conditions":{"SUBSCRIPTION":[{"a… | [{"amount":100,"calculationType":"PERCENTAGE","conditions":{"SUBSCRIPTION":[{"a… |
| `deliveryPerformance` | {"deliverySpeed":"DEFAULT","distance":"137 m","label":null,"proximity":"DEFAULT… | {"deliverySpeed":"DEFAULT","distance":"133 m","label":null,"proximity":"DEFAULT… | {"deliverySpeed":"DEFAULT","distance":"128 m","label":null,"proximity":"DEFAULT… |
| `discountSummary` | {"isJokerOfferExtended":null,"isSponsoredDeal":false,"jokerOfferCode":null,"sce… | {"isJokerOfferExtended":null,"isSponsoredDeal":false,"jokerOfferCode":null,"sce… | {"isJokerOfferExtended":null,"isSponsoredDeal":false,"jokerOfferCode":null,"sce… |
| `isDestacado` | false | false | false |
| `isExclusive` | false | false | false |
| `isNew` | false | false | false |
| `paymentMethods` | [{"id":117,"image":"payments/online-payment.png","name":"Spreedly CL","online":… | [{"id":117,"image":"payments/online-payment.png","name":"Spreedly CL","online":… | [{"id":117,"image":"payments/online-payment.png","name":"Spreedly CL","online":… |
| `status` | OPEN | OPEN | OPEN |
| `businessStatus` | OPEN | OPEN | OPEN |
| `source` | initial_data_vendors | initial_data_vendors | initial_data_vendors |
| `pageUrl` | https://www.pedidosya.cl/restaurantes/santiago | https://www.pedidosya.cl/restaurantes/santiago | https://www.pedidosya.cl/restaurantes/santiago |
| `scrapedAt` | 2026-11-27T01:13:22Z | 2026-11-27T01:13:22Z | 2026-11-27T01:13:22Z |
| `rowType` | restaurant | restaurant | restaurant |
| `restaurantId` | 360153 | 563873 | 584755 |
| `restaurantName` | Under Pizza - República | McDonald's República Chicken | Oh My Pizza Republica |
| `restaurantUrl` | https://www.pedidosya.cl/restaurantes/santiago/under-pizza-republica-89828132-3… | https://www.pedidosya.cl/restaurantes/santiago/mcdonalds-republica-chicken-2cbb… | https://www.pedidosya.cl/restaurantes/santiago/oh-my-pizza-republica-de0af586-7… |
| `restaurantCity` | santiago | santiago | santiago |
| `restaurantLocation` | {"latitude":-33.44822867336421,"longitude":-70.6684913} | {"latitude":-33.44887,"longitude":-70.66818585} | {"latitude":-33.4491563,"longitude":-70.6682783} |
| `addressCheck` | {"status":"ok","precision":"city","countryCode":"CL","reference":{"city":"Santi… | {"status":"ok","precision":"city","countryCode":"CL","reference":{"city":"Santi… | {"status":"ok","precision":"city","countryCode":"CL","reference":{"city":"Santi… |

Each row is a restaurant, not a dish; delivery fee details reflect the chosen country’s currency, and staff contacts are excluded.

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
Use the OpenData MCP server to collect PedidosYa Restaurants data. Request: Country site: Chile; City: santiago. Return up to 20 rows (one row per entity) as a table with these columns: itemType, market, partnerId, vendorCode, id, name, title, url, logo, foodImage. Tell me how many rows were delivered and what they cost before showing them.
```

**Prompt to analyse the CSV**

```text
I attached a CSV export of PedidosYa Restaurants (40 columns, one row per entity). Count distinct restaurant reference numbers to compare cities. Compare ratings alongside review counts for similar cuisines. Filter by food category to compare restaurants serving similar meals. Use only the values in the file and point out empty columns instead of guessing. Note: Each row is a restaurant, not a dish; delivery fee details reflect the chosen country’s currency, and staff contacts are excluded.
```

## n8n, Clay and Make

All three run `lentic_clockss/pedidosya-scraper` with your Apify token; cap spending with `maxTotalChargeUsd`.

**Apify API**

```bash
curl -X POST "https://api.apify.com/v2/acts/lentic_clockss~pedidosya-scraper/run-sync-get-dataset-items?maxTotalChargeUsd=1" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"market": "pe", "citySlug": "lima", "maxResults": 5}'
```

**n8n**: Apify node ([integration docs](https://docs.apify.com/platform/integrations/n8n)) → *Run an Actor and get dataset* → Actor `lentic_clockss/pedidosya-scraper` → paste the example input. Or the [n8n-nodes-opendata-actors](https://github.com/kaneliu120/n8n-nodes-opendata-actors) community node with *Max Total Charge (USD)* (`maxTotalChargeUsd`, default $1).

**Clay**: *Run Apify Actor* ([Clay × Apify](https://www.clay.com/integrations/data-provider/apify)); replace the `{{…}}` placeholder with a column reference.

```json
{
  "actorId": "lentic_clockss/pedidosya-scraper",
  "input": {
    "market": "pe",
    "citySlug": "lima",
    "maxResults": 5,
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

### How much does it cost to scrape PedidosYa?

The Actor uses pay-per-event pricing. The start event costs **$0.005 per GB of memory, minimum one event**; at the default **512 MB**, one start costs **$0.005**. Platform usage is included.

| Apify plan | Price per row | Price per 1,000 rows |
| --- | --- | --- |
| Free | $0.003 | $3.00 |
| Starter | $0.003 | $3.00 |
| Scale | $0.0026 | $2.60 |
| Business | $0.0022 | $2.20 |
| Platinum | $0.002 | $2.00 |
| Diamond | $0.0016 | $1.60 |

- `maxResults` applies to each URL; other modes have one target. Default `70`; larger requests are collected in parts of at most 70 rows.
- Restaurants, menu products and discovery rows all count. Menu rows share their target's limit.
- Free-plan users are limited to **10 runs** of this Actor and **200 rows per run**.
- The whole run is capped by **Maximum cost per run** (`maxTotalChargeUsd`).
- The Apify Free plan includes **$5.00** monthly credit (~**1,666 rows** at `$0.003` per row, up to 200 rows per run).

Example: three URLs delivering 5 rows each produce 15 rows. On the Free plan at 512 MB, one start plus those rows costs **15 × $0.003 + $0.005 = $0.050**.

### Limitations

- Each order covers one country site and one city, written in lowercase with dashes.
- Individual dishes, menu prices, cuisine filters, pasted links and PedidosYa Market grocery are not included.
- Courier locations, rider personal details, restaurant staff contacts and back-office sales figures are excluded.
- Delivery fees are in the national currency; you can request 1 to 100,000 rows, but fewer may match.

- No checkout, payment, ordering or login-only Plus pricing.
- Supported market codes do not guarantee every city or restaurant is accessible.
- Default `maxPages=1` is a limited listing sample, not a city census. The maximum is 50 pages (about 1,000 listing rows).
- Colombia (`co`) and Mexico (`mx`) are retired on PedidosYa and not supported.
- Public PedidosYa country sites publish `robots.txt` rules, including `Disallow: /v2*` (covers `/v2/niles/*` menu data). Review those rules and the site terms for your use case.
- `monitor` compares against the last snapshot for the same settings; changing any target field starts a new baseline.
- Discovery rows and URL lists are not guaranteed complete or current.
- Menu products require explicit opt-in and sufficient row budget.
- A plain (not graceful) abort stops the run immediately and delivers nothing.
- Prices and availability can change after collection.

## FAQ

**What information is in the PedidosYa restaurants file?**

Each row describes one restaurant, with its name, food categories, photos and page link. You can compare ratings and review counts, delivery fee details and estimated delivery times. Restaurant reference numbers help count places across files, while city and country-site details identify the market and its national currency. The sample on this page shows the exact column names.

**How do I pick the city and country for PedidosYa restaurants?**

Pick the Country site and type the City as it appears in a PedidosYa restaurant list address, lower case with dashes, for example montevideo, buenos-aires, santiago or lima. Cuisine filters and pasted links are not available.

**Which PedidosYa countries are covered, and is grocery included?**

Public PedidosYa restaurant pages in 15 Latin American countries, each priced in its national currency. Restaurants only; PedidosYa Market grocery is not covered. Courier GPS, rider data, staff contacts and back-office sales figures are not included. You can order 1 to 100,000 rows; fewer may match.

**Can I compare restaurant numbers between two cities on PedidosYa?**

Yes. Order each city in the same national market and count distinct restaurant reference numbers in each file to compare how many places appear. A Santiago order, for example, lists restaurants with their reference numbers and page links so you can review them.

**When does a PedidosYa restaurants file arrive?**

PedidosYa restaurant pages are collected after you pay, as listed for your city at that time. Expect most orders within 24–48 hours of payment and all within 72 hours. If fewer rows match than you paid for, the missing rows are credited to your account balance; a guest order keeps the credit until you sign in in the same browser.

**Is it legal to scrape PedidosYa?**

This Actor targets public data. You are responsible for applicable site terms and data-protection law. Personal data needs a lawful basis; public visibility is not permission for every use.

**Why did my run end as ABORTED?**

Runs no longer pause as ABORTED when the timeout is too short; they end SUCCEEDED with partial results, as described above. ABORTED means the run was aborted. Use Abort gracefully to keep the rows collected so far and get a cursor.

**How many results can I get?**

Set 1–500 rows per target. Available listings, page limits, menu limits and your maximum cost may reduce the output. Free-plan runs stop at 200 rows.

**Why are some fields empty?**

Pages expose different details. Listings often lack full addresses or menu prices; those come from restaurant detail pages. Phone numbers are not shown publicly, so leadPhone is absent. Optional fields may be empty or absent.

**Are discovered cities and countries live availability checks?**

No. City, country and category discovery can include predefined entries ( source ending in _seed ); those rows are billed too and do not prove current availability.

**Why did enabling menus return fewer restaurants?**

Restaurant and menu rows share one limit. At maxResults=5 , one restaurant plus four products uses all five rows. Enrichment also needs both menu switches enabled.

**Can I use the global pedidosya.com address?**

Use country-site addresses for restaurants. The global pedidosya.com selector is for country discovery, not restaurant listings.

## Related food delivery sources

- [Deliveroo Restaurants & Menus | Dishes, Prices & Markets](deliveroo-com.md)
- [DoorDash Restaurants | Ratings, Price Ranges & Delivery Fees](doordash-com.md)
- [Foodora Restaurants | Cuisines, Ratings & Delivery Fees](foodora-com.md)
- [Foodpanda Restaurants | Cuisines, Ratings & Vendor Codes](foodpanda-com.md)
- [GrabFood Restaurants & GrabMart Shops | Ratings & Fees](grab-com.md)
- [iFood Brazil Restaurants | Names, Merchant IDs & Links](ifood-com-br.md)
- [Rappi Stores | Ratings, Delivery Costs & Delivery Times](rappi-com.md)
- [Talabat Restaurants & Menus | Dishes, Prices & Area IDs](talabat-com.md)
- [Uber Eats Stores | Ratings, Price Levels & Delivery Times](ubereats-com.md)
- [Wolt Restaurants & Venues | Ratings, Price Range & Fees](wolt-com.md)

_Generated 2026-11-30 from the live shop catalog, the Actor schemas and README, and the channel configs. Every link returned HTTP 200 when generated._
