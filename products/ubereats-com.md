# Uber Eats Stores | Ratings, Price Levels & Delivery Times

**Uber Eats 门店｜评分、价位档次与配送时间**

Food delivery / 外卖 · Source: ubereats.com · Full web page: [https://kaneliu120.github.io/datasets/ubereats-com/](https://kaneliu120.github.io/datasets/ubereats-com/)

Name a delivery address and a cuisine and get the public Uber Eats stores that deliver there as a CSV file, with ratings and delivery times as shown for that location.

| | |
|---|---|
| Coverage | Uber Eats restaurant listings, full menus, item prices, ratings and delivery search results across global markets, one row per entity. |
| Collection modes | Auto (infer from the fields you fill) (`auto`), City page (citySlug) (`city`), Cuisine in a city (citySlug + cuisineSlug) (`category`), Cuisines of a city (citySlug) (`cuisines`), All cities of a market (`location`), Delivery feed near a place (`feed`), Search near a place (query + place) (`search`), Store and menu (storeUrl or storeUuid) (`store`), One menu item (menuItemUuid + store) (`menu_item`), Brand (brandSlug) (`brand`), Resolve an address to a place (`resolve_place`), Start URLs (`startUrls`) |
| Markets (46) | us, ca, gb, au, nz, ie, fr, de, es, it, pt, nl, be, at, ch, pl, se, no, dk, fi, cz, ro, gr, mx, br, cl, co, ar, cr, ec, pa, do, gt, jp, tw, kr, in, sg, hk, za, ke, ng, gh, ae, sa, qa |
| Row contract | 1 row = 1 entity. Each row is one public Uber Eats store that delivers to your chosen location. |
| Output fields | 56 documented; free sample has 57 columns, collected 2026-11-26 |
| Order size | 1–70,000 rows per shop order (default 200) |

## Where to get it

| Channel | Link |
|---|---|
| OpenData Shop | [Order as CSV or Excel (English product page)](https://shop.opendata.best/products/ubereats-menus) |
| OpenData Shop | [中文商品页](https://shop.opendata.best/products/ubereats-menus?lang=zh) |
| Free sample | [Online sample preview](https://shop.opendata.best/samples/ubereats-menus) |
| Free sample | [Download the sample CSV (no login)](https://shop.opendata.best/samples/ubereats-menus.csv) |
| Claude | [Connect Claude to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-claude) |
| Gemini | [Connect Gemini CLI to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-gemini) |
| MCP gateway | [OpenAPI description of this source's MCP tool](https://ai.opendata.best/s/ubereats-com/openapi.json) |
| Apify Store | [Apify Actor ubereats-scraper](https://apify.com/lentic_clockss/ubereats-scraper) |
| x402 (USDC on Base) | [OpenAPI description, pay per row without an account](https://x402.opendata.best/s/ubereats-com/openapi.json) |
| RapidAPI | [RapidAPI listing (Food Delivery Data team)](https://rapidapi.com/opendata-best-food-delivery-data/api/uber-eats-restaurants-menus-and-search) |
| API.market | [API.market listing](https://api.market/store/opendata-best/ubereats-restaurants) |
| APIHub.io gateway | [OpenAPI 3.0 description of the APIHub.io gateway](https://ah-ubereats-com.opendata.best/s/ubereats-com/openapi.json) |
| n8n | [n8n-nodes-opendata-actors (OpenData Catalog node, source ubereats-com)](https://www.npmjs.com/package/n8n-nodes-opendata-actors) |
| Wiki | [Encyclopedia article for this Actor / Worker](https://kaneliu120.github.io/wiki/actors/ubereats-com/) |
| Wiki | [Directory of all public Apify Actors and Workers](https://kaneliu120.github.io/wiki/apify-actors/) |
| Hugging Face | [Sample CSV on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/samples/ubereats-menus.csv) |
| Hugging Face | [Product documentation on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/products/ubereats-com.md) |
| Web page | [https://kaneliu120.github.io/datasets/ubereats-com/](https://kaneliu120.github.io/datasets/ubereats-com/) |

MCP endpoint for this source: `https://ai.opendata.best/s/ubereats-com/mcp` · all sources: `https://ai.opendata.best/mcp` (MCP clients only).

API.market native MCP endpoint: `https://api.market/api/mcp/opendata-best/ubereats-restaurants` (API.market key required).

x402 pay-per-call endpoint: `https://x402.opendata.best/s/ubereats-com/v1/search` (402 quote, USDC on Base).

## Overview

You get a file with one row per store, read from public Uber Eats stores and search results for your delivery location. You can compare stores that match your chosen dish, cuisine or store name.

You can see what each store serves and where it is, with its name, address and store link. Star ratings and review counts help you compare reputation. Price levels show how expensive the store is on Uber Eats' scale. Estimated delivery times are those shown for the address you entered.

The file covers stores within your location's delivery area. The regional Uber Eats site follows the country of your address.

### What the file contains

- **Stores and cuisines.** You can see store names, cuisines and store links, with identifying codes that distinguish one store from another.
- **Location and pictures.** You get store addresses, map locations and photo links, along with the regional Uber Eats site used.
- **Ratings and price levels.** You can compare star ratings and review counts, with the store's price level on Uber Eats' scale where shown.
- **Delivery to your address.** You get estimated delivery times and availability messages for your location, with delivery or pickup options where shown.
- **Contact and privacy.** Published store phone numbers appear where shown, while private owner or courier contacts are not included.

### What does Uber Eats Scraper do?

Uber Eats Scraper collects public restaurant and menu information from `ubereats.com`. Use it to compare restaurant supply, track menu prices or find stores near a delivery address; it is unofficial and not affiliated with Uber Eats.

- **Discovery:** `city`, `category`, `cuisines`, `location` and `brand` list restaurants, cuisine links or cities.
- **Delivery:** `feed` lists nearby stores; `search` finds restaurants or dishes near a place.
- **Details:** `store` returns a store; `menu_item` returns one dish and available customizations.
- **Places and links:** `resolve_place` resolves an address; `startUrls` accepts several supported Uber Eats links.
- **Optional rows:** `includeMatchedItems`, `includeCuisines` and `enrichDetails` default to `false`; extra menu or category rows share the row limit and are billed at the same rate.

### What data can you extract from Uber Eats?

Fields depend on the row type and what Uber Eats publishes. The common fields apply across the following tables.

#### Common fields

| Field | Description | Example |
| --- | --- | --- |
| `itemType` | Entity: `store`, `store_detail`, `menu_item`, `city`, `category`, `brand_city`, `place` | `store` |
| `title` | Display name | `Example Restaurant` |
| `url` | Uber Eats link | `https://www.ubereats.com/city/denver-co` |
| `locale` | Market code | `us` |
| `scrapedAt` | Collection timestamp | `2026-10-24T00:00:00Z` |
| `leadSource` | Source classification, not the row type | `page` |

Source labels remain in `source`: `seoFeed`, `location` and `httpSsr` variants identify page data; `getStoreV1` and `getMenuItemV1` identify detail data; `appApi.*` and `brandSearch` identify search or place data. Unmapped sources give `leadSource: null`; enriched store details use `detail`.

#### Restaurant listings: `store`

| Field | Description | Example |
| --- | --- | --- |
| `uuid` | Store identifier | `00000000-0000-4000-8000-000000000001` |
| `ratingValue` | Published rating | `4.6` |
| `reviewCountText` | Rating count as displayed | `5000+` |
| `etaText` | Delivery estimate | `20–35 min` |
| `priceBucket` | Relative price level, not a menu price | `$$` |
| `matchedItemCount` | Matching dishes found in search | `2` |

#### Store details: `store_detail`

| Field | Description | Example |
| --- | --- | --- |
| `phoneNumber` | Public store phone, when published | `+1 555 0100` |
| `formattedAddress` | Display address | `123 Example Street, Example City` |
| `latitude` | Store latitude | `39.7392` |
| `longitude` | Store longitude | `-104.9903` |
| `addressCheck` | Address validation status and precision | `{"status":"unverifiable"}` |

#### Menu items: `menu_item`

| Field | Description | Example |
| --- | --- | --- |
| `menuItemUuid` | Dish identifier | `00000000-0000-4000-8000-000000000002` |
| `storeUuid` | Parent store identifier | `00000000-0000-4000-8000-000000000001` |
| `price` | Amount in major currency units | `12.5` |
| `priceMinorUnits` | Original amount in minor units | `1250` |
| `currencyCode` | Currency reported by the source | `USD` |
| `customizationsList` | Available choices for a detail lookup | `[]` |

#### Cities: `city`

| Field | Description | Example |
| --- | --- | --- |
| `citySlug` | City identifier for another input | `denver-co` |

#### Cuisine links: `category`

| Field | Description | Example |
| --- | --- | --- |
| `slug` | Cuisine identifier | `thai` |

#### Brand locations: `brand_city`

| Field | Description | Example |
| --- | --- | --- |
| `brandSlug` | Brand identifier | `mcdonalds` |
| `locationCount` | Published branch count | `12` |

#### Delivery places: `place`

| Field | Description | Example |
| --- | --- | --- |
| `pl` | Encoded place reusable in delivery inputs | `Encoded value from your result` |

### How to scrape Uber Eats

1. Open Uber Eats Scraper in Apify Console. A free account is enough to try it.
2. Fill a target such as `citySlug`. Clear unrelated sample target values in the form.
3. Set `maxResults` to `5` for the first run.
4. Click **Start** and wait for completion.
5. Download the dataset or read it through the API.

Empty input `{}` starts a billed sushi search in Denver with at most 3 rows. With `mode: "auto"`, the Actor chooses from the target fields you fill; a US query without a place uses `denver-co`, outside the US supply a place.

#### City

Set `citySlug` to list stores; `city` can add delivery listings from the city centre when the city page has fewer rows than requested.

#### Category

Set `citySlug` and `cuisineSlug` to list restaurants in that cuisine.

#### Cuisines

Choose `mode: "cuisines"` with `citySlug` for cuisine links, not restaurants.

#### Location

Choose `mode: "location"` and a `locale` to list that market's city links (this mode must be selected explicitly).

#### Feed

Use `address` to list nearby stores; coordinates must come as a pair, and set `locale` explicitly outside the US.

#### Search

Use `query` with `address`, coordinates or `citySlug`; enable `includeMatchedItems` for separate dish rows, otherwise stores retain only `matchedItemCount`.

#### Store

Use `storeUrl` or `storeUuid`; add `enrichDetails: true` for menu rows after the store row, subject to the remaining allowance.

#### Menu item

Use `menuItemUuid` with `storeUrl` or `storeUuid`; section identifiers are looked up when omitted.

#### Brand

Use `brandSlug` alone for brand-city links; add `citySlug` for branches in that city, or a delivery place for nearby stores matching the brand name.

#### Resolve place

Choose `mode: "resolve_place"` with `address` for a reusable `pl` value and available location fields.

#### Start URLs

Fill `startUrls` with store, city, category, brand, brand-city, location, feed or search links. Each link uses its market. Delivery links need a place. These URLs take precedence over other targets.

### What you can do with it

- Sort by star rating and number of reviews to compare stores.
- Filter by cuisine to compare stores serving similar food.
- Compare price levels and estimated delivery times for your location.

### Why use this Uber Eats scraper?

- **Pay per delivered row.** Unreturned rows are not billed.
- **Keep delivered results.** A run that reaches its timeout delivers the rows collected so far and gives you a cursor to continue.
- **Explainable empty results.** `NO_MATCH`, `LOCATION_UNRESOLVED` and `OUT_OF_SCOPE` distinguish no matches, an unresolved place and no delivery coverage.
- **Separate entities.** Restaurants and menu items are separate rows, not an unlimited menu inside one restaurant row.
- **No proxy setup.** No proxies are needed.

## 中文说明

每条是一家可配送至所选地点的 Uber Eats 公开门店。填写“菜品、菜系或店名”和“配送地址或街区”，比较该区域的门店。

你会得到一份文件，每条是一家门店，来自 Uber Eats 针对配送地点的公开门店页面和搜索结果。你可以比较符合所选菜品、菜系或店名的门店。

你可以查看各店供应什么、位于哪里，以及名称、地址和门店链接。星级评分和评价数量方便比较口碑。价位档次按 Uber Eats 的标准反映门店消费高低。预计配送时间为平台针对所填地址显示的时间。

文件覆盖该地点配送区域内的门店。Uber Eats 地区站点由地址所在国家决定。

- **门店与菜系**：你可以查看门店名称、菜系和链接，以及区分各家门店的识别编号。
- **位置与图片**：你会得到门店地址、地图位置和照片链接，以及所用的 Uber Eats 地区站点。
- **评分与价位档次**：你可以比较星级评分、评价数量，以及页面显示的按 Uber Eats 标准划分的门店价位档次。
- **向你的地址配送**：你会得到所填地点的预计配送时间和可用情况说明，以及页面显示的配送或自取选项。
- **联系与隐私**：页面显示时会提供公开的门店电话，不包含店主或配送员的私人联系方式。

**用法**

- 按星级评分和评价数量排序，比较门店。
- 按菜系筛选，比较供应相似食物的门店。
- 比较你所在地点对应的价位档次和预计配送时间。

**限制**

- 覆盖范围由地址所在国家和配送区域决定；Uber Eats 无法定位或配送的地址不会返回条目。
- 每笔订单可要 1 至 70,000 条，不含逐道菜品菜单、单品价格或按单店识别编号搜索。
- 不含配送员详情和 GPS 位置、店主或配送员私人联系方式、顾客订单记录，也不代你下单。
- 价格和配送费反映采集时该地点的情况，不代表之后下单时的情况。

## Input parameters

All 28 parameters of the Apify Actor `lentic_clockss/ubereats-scraper` (from its input schema).

| Parameter | Title | Type | Default / allowed | What it does |
|---|---|---|---|---|
| `mode` | Mode | string | default `"auto"`; one of `auto`, `city`, `category`, `cuisines`, `location`, `feed`, `search`, `store`, `menu_item`, `brand`, `resolve_place`, `startUrls` | Leave on Auto: the Actor picks the mode from the fields you fill (start URLs first, then a store or menu item, a brand, a cuisine, a search query, an address, and finally a city). Pick a mode only to force it. |
| `startUrls` | Start URLs | array | — | Uber Eats links, each run in its own market: store, city, category, brand, brand-city, location, feed?pl=… and search?q=… (with an address or pl). When filled they take precedence over every other target field. |
| `query` | Search query | string | — | Enter a dish, cuisine or restaurant name to search near your place. A US query without a place uses Denver; outside the US, supply an address, city or coordinates. |
| `citySlug` | City slug | string | — | SEO city slug, e.g. houston-tx or toronto-on. On its own it scrapes that city page; for search or feed without an address or coordinates the run is placed at this city's centre. |
| `cuisineSlug` | Cuisine slug | string | — | Required for category mode, e.g. mexican or thai. Alias: categorySlug. |
| `categorySlug` | Category slug (alias) | string | — | Alias of cuisineSlug for category mode |
| `brandSlug` | Brand slug | string | — | For mode=brand, e.g. mcdonalds. With citySlug: every branch in that city with address and map pin. With an address or coordinates: stores named after the brand nearby. Alone: the cities that have the brand. |
| `storeUrl` | Store URL | string | — | Full /store/{slug}/{token} URL |
| `storeUuid` | Store UUID | string | — | Store UUID (optional if storeUrl provided) |
| `storeSlug` | Store slug | string | — | Store URL slug segment |
| `menuItemUuid` | Menu item UUID | string | — | Menu item UUID for menu_item mode |
| `locale` | Locale | string | one of `us`, `ca`, `gb`, `au`, `nz`, `ie`, `fr`, `de`, `es`, `it`, `pt`, `nl`, `be`, `at`, `ch`, `pl`, `se`, `no`, `dk`, `fi`, `cz`, `ro`, `gr`, `mx`, `br` … | Uber Eats market (us = www.ubereats.com without a prefix). Leave empty to use the market of storeUrl, startUrls or the country of address; otherwise us. |
| `address` | Delivery address | string | — | Enter a delivery address or postal code for feed, search or resolve_place. The Actor uses it to find the delivery location. |
| `latitude` | Delivery latitude | string | — | Optional for feed/search, e.g. 40.7128. Use together with longitude instead of an address. |
| `longitude` | Delivery longitude | string | — | Optional for feed/search, e.g. -74.0060. Use together with latitude. |
| `pl` | Place encoding (pl) | string | — | Encoded delivery place; optional if address is set |
| `place` | Place (alias of pl) | string | — | Alias of pl |
| `maxPages` | Max pages | integer | default `0`; 0–100 | Maximum feed or search pages; 0 follows maxResults. City and category pages have one listing page; city mode can add delivery results from the city centre. |
| `maxResults` | Max results per input | integer | default `70`; 1–500 | Maximum rows for each start URL or the one scalar city, category, feed, search, store, menu-item, brand, location, cuisine, or place input. The default is 70; larger values are collected in parts of 70. Store, menu-item, city, category, and cuisine rows all count together. The run stops at your maximum total charge. Free Apify plan: 200 rows per run and 10 runs. |
| `enrichDetails` | Look up store details | boolean | default `false` | Add available public phone, address and coordinates to city, category and brand-city listings. In store mode, also add separately billed menu-item rows within the row limit. |
| `includeCuisines` | Include cuisine nodes on city scrape | boolean | default `false` | In city mode, add cuisine links as separate category rows if the row allowance has space. Each additional row is billed at the same rate. |
| `includeReviews` | Include store reviews | boolean | default `false` | In store mode, add store and featured reviews as separate review rows if the row allowance has space. Each review row is billed at the same rate. |
| `includeMatchedItems` | Include matched menu items | boolean | default `false` | Search mode only. Emit each matched dish as its own billed menu_item row after its store. Store rows keep matchedItemCount and never embed the dish list. |
| `sectionUuid` | Section UUID | string | — | Optional section identifier for menu_item mode. Looked up from the store menu when omitted. |
| `subsectionUuid` | Subsection UUID | string | — | Optional subsection identifier for menu_item mode. Looked up from the store menu when omitted. |
| `diningMode` | Dining mode | string | default `"DELIVERY"` | Usually DELIVERY |
| `workerBaseUrl` | Developer test setting | string | — | Leave empty. Used only by the developer for testing. |
| `cursor` | Continue from cursor | string | — | Continue a run that stopped at its time limit or was aborted gracefully: paste RUN_SUMMARY.nextCursor from that run and keep the rest of the input the same. A cursor works once and is valid for 6 hours. Usually leave empty. |

### Example input

**City input**

```json
{
  "citySlug": "denver-co",
  "maxResults": 5
}
```

**Category input**

```json
{
  "citySlug": "vancouver-bc",
  "cuisineSlug": "thai",
  "locale": "ca",
  "maxResults": 5
}
```

**Cuisines input**

```json
{
  "mode": "cuisines",
  "citySlug": "denver-co",
  "maxResults": 5
}
```

## Output fields

| Field | Type | Title | Description |
|---|---|---|---|
| `itemType` | string \| null |  | Row entity type: store, store_detail, menu_item, city, category, brand_city, or place. |
| `source` | string \| null |  |  |
| `locale` | string \| null |  |  |
| `domain` | string \| null |  |  |
| `uuid` | string \| null |  |  |
| `storeUuid` | string \| null |  |  |
| `menuItemUuid` | string \| null |  |  |
| `title` | string \| null |  |  |
| `name` | string \| null |  |  |
| `url` | string \| null |  |  |
| `slug` | string \| null |  |  |
| `citySlug` | string \| null |  |  |
| `brandSlug` | string \| null |  |  |
| `locationCount` | integer \| null |  |  |
| `price` | number \| null |  | Menu amount in major currency units, converted using ISO 4217 minor-unit exponents. Null when the source amount or currency exponent is unavailable; never inferred from locale. |
| `priceMinorUnits` | integer \| null |  | Original source integer in the minor units of currencyCode, before conversion. |
| `priceCurrency` | string \| null |  | Compatibility alias of the source currencyCode; null when unavailable. |
| `customizationsListTruncated` | integer \| null |  | Omitted customization entries at each visited boundary, plus clipped strings. Lists keep at most 50 entries, depth 8, 2000 nodes, strings 1024 characters, and 64 KiB total. Descendants of omitted entries are not counted. Decoration fields are removed; nested option prices remain source minor units. |
| `productDetailsItemsTruncated` | integer \| null |  | Omitted product-detail entries and clipped strings under the same 50-entry, depth-8, 2000-node, 1024-character and 64-KiB limits. Descendants of omitted entries are not counted. |
| `priceBucket` | string \| null |  |  |
| `etaText` | string \| null |  |  |
| `formattedAddress` | string \| null |  |  |
| `streetAddress` | string \| null |  |  |
| `city` | string \| null |  |  |
| `region` | string \| null |  |  |
| `postalCode` | string \| null |  |  |
| `country` | string \| null |  |  |
| `detailEnriched` | boolean \| null |  |  |
| `ratingValue` | number \| null |  |  |
| `rank` | integer \| null |  |  |
| `phoneNumber` | string \| null |  |  |
| `latitude` | number \| null |  |  |
| `longitude` | number \| null |  |  |
| `reviewCount` | integer \| null |  |  |
| `reviewCountText` | string \| null |  |  |
| `categories` | array \| null |  |  |
| `isOrderable` | boolean \| null |  |  |
| `currencyCode` | string \| null |  |  |
| `searchQuery` | string \| null |  |  |
| `matchedItemCount` | integer \| null |  |  |
| `storeName` | string \| null |  |  |
| `storeTitle` | string \| null |  |  |
| `storeUrl` | string \| null |  |  |
| `scrapedAt` | string \| null |  |  |
| `phones` | array |  |  |
| `emails` | array |  |  |
| `address` | object \| null |  |  |
| `geo` | object \| null |  |  |
| `person` | object \| null |  |  |
| `org` | object \| null |  |  |
| `web` | object \| null |  |  |
| `leadSource` | string \| null |  | Derived from source: seoFeed*/location/httpSsrCity/httpSsrCategory/httpSsrBrandCity/categoryLinks map to page; getStoreV1*/getMenuItemV1 map to detail; appApi.* (search/allstores/marketplaces/geocode)/brandSearch/menuItem.matched/coordinates/street_address/manual_auto_complete/locality map to search. Unmapped or missing sources are null; detailEnriched rows report detail. |
| `leadReveal` | string \| null |  |  |
| `leadAbsences` | object |  |  |
| `addressCorrections` | array |  |  |
| `addressCheck` | object \| null |  |  |

## Sample preview

All 3 rows of the free sample, one column per line; personal contact columns removed and emails masked. [Full sample CSV](https://shop.opendata.best/samples/ubereats-menus.csv)

| Column | Row 1 | Row 2 | Row 3 |
|---|---|---|---|
| `itemType` | store | store | store |
| `source` | appApi.search | appApi.search | appApi.search |
| `locale` | us | us | us |
| `domain` | www.ubereats.com | www.ubereats.com | www.ubereats.com |
| `rank` | 1 | 2 | 3 |
| `uuid` | 3f2a6043-f261-5775-af8c-02d49d07fb75 | c052b3c8-fe19-46fa-856f-143d4bb9f6de | 0dffd7a5-8fd0-4eda-9608-1f29bfaa31b6 |
| `storeUuid` | 3f2a6043-f261-5775-af8c-02d49d07fb75 | c052b3c8-fe19-46fa-856f-143d4bb9f6de | 0dffd7a5-8fd0-4eda-9608-1f29bfaa31b6 |
| `slug` | luna-pizza | joes-pizza-fulton-street-fidi | monty-qs-pizza |
| `title` | Luna Pizza | Joe's Pizza - Fulton Street - Fidi | Monty Q's Pizza |
| `name` | Luna Pizza | Joe's Pizza - Fulton Street - Fidi | Monty Q's Pizza |
| `url` | https://www.ubereats.com/store/luna-pizza/PypgQ_JhV3WvjALUnQf7dQ | https://www.ubereats.com/store/joes-pizza-fulton-street-fidi/wFKzyP4ZRvqFbxQ9S7… | https://www.ubereats.com/store/monty-qs-pizza/Df_XpY_QTtqWCB8pv6oxtg |
| `phoneNumber` | (hidden in sample) | (hidden in sample) | (hidden in sample) |
| `latitude` | 40.7133096 | 40.7101844 | 40.6942831 |
| `longitude` | -73.9987135 | -74.0075608 | -73.9929934 |
| `streetAddress` | 225 Park Row | 124 Fulton St | 158 Montague Street |
| `city` | New York | New York | New York |
| `region` | NY | NY | NY |
| `postalCode` | 10007 | 10038 | 11201 |
| `country` | US | US | US |
| `formattedAddress` | 225 Park Row, New York, NY 10007 | 124 Fulton St, New York, NY 10038 | 158 Montague Street, New York, NY 11201 |
| `address` | {"street":"225 Park Row","unit":null,"locality":"New York","region":"NY","posta… | {"street":"124 Fulton St","unit":null,"locality":"New York","region":"NY","post… | {"street":"158 Montague Street","unit":null,"locality":"New York","region":"NY"… |
| `ratingValue` | 4.77 | 4.76 | 4.78 |
| `reviewCount` | 35 | 8000 | 1000 |
| `reviewCountText` |  | 8,000+ | 1,000+ |
| `ratingText` |  |  |  |
| `ratingDescription` | A top rated restaurant with 4.8 out of 5 stars based on 35 reviews. | A top rated restaurant with 4.8 out of 5 stars based on more than 8,000 reviews. | A top rated restaurant with 4.8 out of 5 stars based on more than 1,000 reviews. |
| `priceBucket` |  | $$ |  |
| `categories` | ["Pizza","Italian","Pasta"] | ["Pizza","American","Italian","Group Friendly"] | ["Pizza","Salads"] |
| `heroImageUrl` | https://tb-static.uber.com/prod/image-proc/processed_images/fa2eb6037f709c276d6… | https://tb-static.uber.com/prod/image-proc/processed_images/e90eaf614196ac18821… | https://tb-static.uber.com/prod/image-proc/processed_images/93d9bd1c401bb6a36c2… |
| `heroImageUrls` | ["https://tb-static.uber.com/prod/image-proc/processed_images/fa2eb6037f709c276… | ["https://tb-static.uber.com/prod/image-proc/processed_images/e90eaf614196ac188… | ["https://tb-static.uber.com/prod/image-proc/processed_images/93d9bd1c401bb6a36… |
| `isOrderable` | true | true | true |
| `closedEtaMessage` | Closed | Closed | Closed |
| `notOrderableMessage` | Currently unavailable | Currently unavailable | Currently unavailable |
| `enabledFulfillmentTypes` | ["PICKUP","DELIVERY_THIRD_PARTY"] | ["PICKUP","DELIVERY_THIRD_PARTY"] | ["DELIVERY","PICKUP"] |
| `etaText` | 30 min | 20 min | 32 min |
| `etdInfo` | {"dropoffETASec":1800,"dropoffETARange":{"min":30,"max":30,"raw":30},"minRangeD… | {"dropoffETASec":1200,"dropoffETARange":{"min":20,"max":20,"raw":20},"minRangeD… | {"dropoffETASec":2695,"dropoffETARange":{"min":32,"max":60,"raw":45},"minRangeD… |
| `fareInfo` |  |  |  |
| `favorite` | false | false | false |
| `meta` | [{"text":"30 min","accessibilityText":"Delivered in 30 to 30 min","badgeType":"… | [{"text":"20 min","accessibilityText":"Delivered in 20 to 20 min","badgeType":"… | [{"text":"32 min","accessibilityText":"Delivered in 32 to 60 min","badgeType":"… |
| `signposts` |  |  |  |
| `regionId` | 5 | 5 | 5 |
| `currencyCode` | USD | USD | USD |
| `marketCity` | new_york | new_york | new_york |
| `dataCountry` | US | US | US |
| `scrapedAt` | 2026-11-26T00:06:41Z | 2026-11-26T00:06:41Z | 2026-11-26T00:06:41Z |
| `searchQuery` | pizza | pizza | pizza |
| `matchedItems` | [] | [{"uuid":"a97dabca-ffd8-48c0-9570-438b709b732a","title":"Plain Cheese Pizza","p… | [{"uuid":"2038e831-18ba-49c4-960f-68479b244bf7","title":"Classic Neapolitan Piz… |
| `geo` | {"lat":40.7133096,"lng":-73.9987135} | {"lat":40.7101844,"lng":-74.0075608} | {"lat":40.6942831,"lng":-73.9929934} |
| `org` | {"name":"Luna Pizza","id":"3f2a6043-f261-5775-af8c-02d49d07fb75"} | {"name":"Joe's Pizza - Fulton Street - Fidi","id":"c052b3c8-fe19-46fa-856f-143d… | {"name":"Monty Q's Pizza","id":"0dffd7a5-8fd0-4eda-9608-1f29bfaa31b6"} |
| `web` | {"website":null,"socials":[]} | {"website":null,"socials":[]} | {"website":null,"socials":[]} |
| `leadSource` | search | search | search |
| `leadReveal` | visible | visible | visible |
| `leadAbsences` | {"emails":"not_verified (store emails are not read from Uber Eats)","person":"n… | {"emails":"not_verified (store emails are not read from Uber Eats)","person":"n… | {"emails":"not_verified (store emails are not read from Uber Eats)","person":"n… |
| `id` | store:3f2a6043-f261-5775-af8c-02d49d07fb75 | store:c052b3c8-fe19-46fa-856f-143d4bb9f6de | store:0dffd7a5-8fd0-4eda-9608-1f29bfaa31b6 |
| `addressCorrected` | true |  |  |
| `addressCorrections` | [{"field":"postalCode","from":"10038","to":"10007","source":"street_address","r… |  |  |
| `addressCheck` | {"status":"ok","precision":"address","countryCode":"US","distanceKm":0.01,"refe… | {"status":"ok","precision":"address","countryCode":"US","distanceKm":0.01,"refe… | {"status":"ok","precision":"address","countryCode":"US","distanceKm":0,"referen… |

Each row is a store, not a dish; individual item prices, private owner contacts and courier details are not included. The sample hides store phones.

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
Use the OpenData MCP server to collect Uber Eats Stores data. Request: Dish, cuisine or store name: pizza; Delivery address or neighborhood: Brooklyn, NY. Return up to 20 rows (one row per entity) as a table with these columns: itemType, source, locale, domain, uuid, storeUuid, slug, title, name, url. Tell me how many rows were delivered and what they cost before showing them.
```

**Prompt to analyse the CSV**

```text
I attached a CSV export of Uber Eats Stores (57 columns, one row per entity). Sort by star rating and number of reviews to compare stores. Filter by cuisine to compare stores serving similar food. Compare price levels and estimated delivery times for your location. Use only the values in the file and point out empty columns instead of guessing. Note: Each row is a store, not a dish; individual item prices, private owner contacts and courier details are not included. The sample hides store phones.
```

## n8n, Clay and Make

All three run `lentic_clockss/ubereats-scraper` with your Apify token; cap spending with `maxTotalChargeUsd`.

**Apify API**

```bash
curl -X POST "https://api.apify.com/v2/acts/lentic_clockss~ubereats-scraper/run-sync-get-dataset-items?maxTotalChargeUsd=1" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"citySlug": "denver-co", "maxResults": 5}'
```

**n8n**: Apify node ([integration docs](https://docs.apify.com/platform/integrations/n8n)) → *Run an Actor and get dataset* → Actor `lentic_clockss/ubereats-scraper` → paste the example input. Or the [n8n-nodes-opendata-actors](https://github.com/kaneliu120/n8n-nodes-opendata-actors) community node with *Max Total Charge (USD)* (`maxTotalChargeUsd`, default $1).

**Clay**: *Run Apify Actor* ([Clay × Apify](https://www.clay.com/integrations/data-provider/apify)); replace the `{{…}}` placeholder with a column reference.

```json
{
  "actorId": "lentic_clockss/ubereats-scraper",
  "input": {
    "citySlug": "denver-co",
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
- Apify: $0.003 per delivered row (Free plan) plus a $0.005 start event per GB of memory.
- MCP gateway: $0.005 per delivered row (prepaid OpenData balance).
- x402: $0.003 per delivered row in USDC on Base.

### How much does it cost to scrape Uber Eats?

Pricing is pay-per-event: $0.005 per start event plus a price per delivered row. One start event is charged per GB of allocated memory, minimum one ($0.005 at 512 MB). Platform usage is included.

| Apify plan | Price per row | Price per 1,000 rows |
| --- | --- | --- |
| Free | $0.003 | $3.00 |
| Starter | $0.0027 | $2.70 |
| Scale | $0.0024 | $2.40 |
| Business | $0.0021 | $2.10 |
| Platinum | $0.0021 | $2.10 |
| Diamond | $0.0021 | $2.10 |

- `maxResults` applies to each start URL or the single scalar input (default 70; larger requests are collected in parts of 70, up to 500 per input).
- All row types share that allowance; optional dish and category rows are not free extras.
- Free Apify plan runs stop at 200 rows; this Actor also allows 10 runs on the free plan.
- The whole run stops at your **Maximum cost per run** (`maxTotalChargeUsd` in the API).
- The Apify Free plan includes **$5.00** in monthly usage credit (about **1,666 rows** at `$0.003` per row across Free-plan runs capped at 200 rows per run).

Example: three URLs returning 50 rows each deliver 150 rows; on the Free plan at 512 MB the cost is `150 × $0.003 + $0.005 = $0.455`. Fewer delivered rows cost less.

### Limitations

- Coverage follows your address's country and delivery area, and an address Uber Eats cannot locate or serve returns no rows.
- You can request 1 to 70,000 rows per order, but dish-by-dish menus, individual item prices and searches by a single store's identifying code are not included.
- Courier details and GPS locations, private owner or courier contacts, customer order histories and ordering on your behalf are excluded.
- Prices and delivery fees reflect your location at collection time, not a later order.

- A selectable `locale` is not a guarantee of current delivery coverage; availability varies by country, city, store and time.
- City and category pages do not provide unlimited pagination; city mode can add nearby delivery results and a category page can end below your requested limit.
- Ratings, delivery estimates, availability and menu prices may change between runs.
- Customizations and product details are bounded; truncation counters identify omitted content.
- Coordinates alone can trigger example-field filling; prefer an address, or provide an explicit mode and a target such as `query` alongside coordinates, and inspect `INPUT_REPORT`.
- A plain (not graceful) abort stops the run immediately and delivers nothing.

## FAQ

**What information is in the Uber Eats stores file?**

Each row describes one store, with its name, cuisine, address and store link. You can compare star ratings and review counts. Price levels show how expensive the store is on Uber Eats' own scale. Delivery times are those shown for the location you gave. The file also identifies each store and the regional site used. The sample on this page shows the exact column names.

**Do I have to give an address to order Uber Eats store data?**

Yes. Uber Eats shows stores and prices by delivery area. Enter a street address, a neighborhood with its city or a postal code under Delivery address or neighborhood, for example Brooklyn, NY or Soho, London. Under Dish, cuisine or store name, enter words such as pizza, coffee or sushi.

**What does the Uber Eats file cover and what does it leave out?**

It covers public Uber Eats stores inside the delivery radius of the location you give, and prices and delivery fees reflect that location at collection time. Courier details, customer order histories and private phone numbers or emails of owners are not included, and nothing is ordered on your behalf. You can request 1 to 70,000 rows per order.

**Can I list the coffee shops that deliver to one street address on Uber Eats?**

Yes. Enter the street address under Delivery address or neighborhood and coffee under Dish, cuisine or store name. The file lists coffee shops that deliver there, with ratings, price levels and delivery times. Sort by star rating and number of reviews to compare the shops.

**How soon is an Uber Eats stores order delivered?**

Most orders are ready within 24–48 hours of payment, and all within 72 hours. Stores are read for your address after you order, so they show what Uber Eats offered there on that day. If fewer stores match than the rows paid for, the amount for the missing rows is credited to your account balance automatically. Download the CSV from the order page.

**Is it legal to scrape Uber Eats?**

Use public data responsibly; you are responsible for complying with the site's terms and applicable data-protection law, and processing personal data requires a lawful basis.

**Why did my run end as ABORTED?**

Runs no longer pause as ABORTED when the timeout is too short; they end SUCCEEDED with partial results, as described above. ABORTED means the run was aborted. Use Abort gracefully to keep the rows collected so far and get a cursor.

**How many results can I get?**

Request 1–500 rows per input; source availability, optional rows, the free-plan cap and your spending limit can reduce delivery.

**Why are some fields empty?**

Uber Eats does not publish every field for every store or market; missing prices or currency stay empty rather than being guessed, and missing contact information is not evidence that no contact exists.

**Why do `leadAbsences` reasons look different from earlier runs?**

From November 2026 the reasons are English codes. Earlier runs returned two Chinese-language labels and one English phrase. If you filter on them, switch to the new values: Earlier label (JSON-escaped) Fields and rows New value "\u672c\u7ad9\u65e0\uff08\u6b64\u9762\uff09" phones on rows from city, category and brand-city pages ( source starting with httpSsr ) not_on_list_page (listing pages show no store phone) "\u672c\u7ad9\u65e0\uff08\u6b64\u9762\uff09" phones on those rows after enrichDetails read the store details not_verified "\u672c\u7ad9\u65e0\uff08\u6b64\u9762\uff09" on those page rows, "\u672a\u9a8c\u8bc1" on other rows emails , person , web.website , web.socials not_verified (store emails are not read from Uber Eats) , not_verified (store contact names are not read from Uber Eats) , not_verified (store websites are not read from Uber Eats) , not_verified (store social links are not read from Uber Eats) "\u672a\u9a8c\u8bc1" phones on other rows; address , geo and org on every row not_verified "placeholder number on the listing" phones when the listed number was a placeholder and was dropped not_verified (phone number on the listing is a placeholder) None of these codes means Uber Eats lacks the value, and no row says Not on source .

**Is this an official Uber Eats API?**

No. It is independent of Uber Eats and does not place orders or access private accounts.

**Can I scrape menus?**

Yes. Use store with enrichDetails: true for menu rows, or menu_item for one known dish; the default store lookup returns the store row only.

## Related food delivery sources

- [Deliveroo Restaurants & Menus | Dishes, Prices & Markets](deliveroo-com.md)
- [DoorDash Restaurants | Ratings, Price Ranges & Delivery Fees](doordash-com.md)
- [Foodora Restaurants | Cuisines, Ratings & Delivery Fees](foodora-com.md)
- [Foodpanda Restaurants | Cuisines, Ratings & Vendor Codes](foodpanda-com.md)
- [GrabFood Restaurants & GrabMart Shops | Ratings & Fees](grab-com.md)
- [iFood Brazil Restaurants | Names, Merchant IDs & Links](ifood-com-br.md)
- [PedidosYa Restaurants | Ratings, Delivery Prices & Markets](pedidosya-com.md)
- [Rappi Stores | Ratings, Delivery Costs & Delivery Times](rappi-com.md)
- [Talabat Restaurants & Menus | Dishes, Prices & Area IDs](talabat-com.md)
- [Wolt Restaurants & Venues | Ratings, Price Range & Fees](wolt-com.md)

_Generated 2026-11-30 from the live shop catalog, the Actor schemas and README, and the channel configs. Every link returned HTTP 200 when generated._
