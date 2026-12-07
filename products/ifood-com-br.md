# iFood Brazil Restaurants | Names, Merchant IDs & Links

**iFood 巴西餐厅｜餐厅名称、商户 ID 与链接**

Food delivery / 外卖 · Source: ifood.com.br · Full web page: [https://kaneliu120.github.io/datasets/ifood-com-br/](https://kaneliu120.github.io/datasets/ifood-com-br/)

A spreadsheet of iFood restaurants in Brazilian cities, with names, restaurant reference numbers, cities and available links, collected from public pages after you order.

| | |
|---|---|
| Coverage | Public iFood (Brazil) restaurants, grocery stores, menu items and reviews, one row per entity. |
| Collection modes | Auto (infer from the fields you fill) (`auto`), City: restaurants in a city (`city`), Category / search term in a city (`category`), Mercado (grocery) stores (`mercado`), Merchant details (`merchant`), Merchant menu (`menu`), Single dish (`dish`), Merchant reviews (`reviews`), Discover cities (`discoverCities`), Discover categories (`discoverCategories`), Discover verticals (`discoverVerticals`), Near an address / CEP / coordinates (`nearMe`), Chain / brand (`chain`), Home feed (`home`), Browse page (pageId) (`browse`), Start URLs (`startUrls`) |
| Row contract | 1 row = 1 entity. Each row is one public iFood restaurant, with a name and reference number to compare places. |
| Output fields | 120 documented; free sample has 41 columns, collected 2026-11-26 |
| Order size | 1–100,000 rows per shop order (default 200) |

## Where to get it

| Channel | Link |
|---|---|
| OpenData Shop | [Order as CSV or Excel (English product page)](https://shop.opendata.best/products/ifood-menus) |
| OpenData Shop | [中文商品页](https://shop.opendata.best/products/ifood-menus?lang=zh) |
| Free sample | [Online sample preview](https://shop.opendata.best/samples/ifood-menus) |
| Free sample | [Download the sample CSV (no login)](https://shop.opendata.best/samples/ifood-menus.csv) |
| Claude | [Connect Claude to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-claude) |
| Gemini | [Connect Gemini CLI to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-gemini) |
| MCP gateway | [OpenAPI description of this source's MCP tool](https://ai.opendata.best/s/ifood-com-br/openapi.json) |
| Apify Store | [Apify Actor ifood-scraper](https://apify.com/lentic_clockss/ifood-scraper) |
| x402 (USDC on Base) | [OpenAPI description, pay per row without an account](https://x402.opendata.best/s/ifood-com-br/openapi.json) |
| RapidAPI | [RapidAPI listing (kaneliu10 team)](https://rapidapi.com/kaneliu10/api/ifood-brazil-restaurants-and-menus) |
| API.market | [API.market listing](https://api.market/store/opendata-best/ifood-brazil) |
| APIHub.io gateway | [OpenAPI 3.0 description of the APIHub.io gateway](https://ah-ifood-com-br.opendata.best/s/ifood-com-br/openapi.json) |
| n8n | [n8n-nodes-opendata-actors (OpenData Catalog node, source ifood-com-br)](https://www.npmjs.com/package/n8n-nodes-opendata-actors) |
| Wiki | [Encyclopedia article for this Actor / Worker](https://kaneliu120.github.io/wiki/actors/ifood-com-br/) |
| Wiki | [Directory of all public Apify Actors and Workers](https://kaneliu120.github.io/wiki/apify-actors/) |
| Hugging Face | [Sample CSV on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/samples/ifood-menus.csv) |
| Hugging Face | [Product documentation on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/products/ifood-com-br.md) |
| Web page | [https://kaneliu120.github.io/datasets/ifood-com-br/](https://kaneliu120.github.io/datasets/ifood-com-br/) |

MCP endpoint for this source: `https://ai.opendata.best/s/ifood-com-br/mcp` · all sources: `https://ai.opendata.best/mcp` (MCP clients only).

API.market native MCP endpoint: `https://api.market/api/mcp/opendata-best/ifood-brazil` (API.market key required).

x402 pay-per-call endpoint: `https://x402.opendata.best/s/ifood-com-br/v1/search` (402 quote, USDC on Base).

## Overview

You get a file with one row per restaurant, read from public iFood restaurant pages in the Brazilian city you choose.

You can see restaurant names and reference numbers, with photos and page links if available. You can see the Brazilian city for each restaurant and its main food category if listed. You can compare available ratings, price levels, order minimums and pickup times; some of these details can be empty.

Coverage spans the 67 Brazilian cities listed in City in Brazil.

### What the file contains

- **Restaurants and links.** You can see restaurant names and reference numbers, with photos and page links if available.
- **Cities and food types.** You can see the Brazilian city for each restaurant and its main food category if listed.
- **Ratings and order details.** You can compare available ratings, price levels, order minimums and pickup times; some of these details can be empty.

### What does iFood Scraper do?

iFood Scraper collects public marketplace data from `ifood.com.br`. Use it for menu-price comparisons, merchant research or review analysis. It is unofficial and is not affiliated with iFood.

- **Listings:** `city`, `category`, `mercado`, `chain`, `nearMe`, `home` and `browse` select merchants by location or interest.
- **Merchant data:** `merchant`, `menu`, `dish` and `reviews` target a merchant or item.
- **Discovery:** `discoverCities`, `discoverCategories` and `discoverVerticals` provide input values.
- **Multiple links:** `startUrls` accepts several iFood URLs.
- **Optional rows:** `includeMenuItems`, `includeReviews`, `includeDishes` and `enrichMenus` default to `false`. Each additional row is billed at the same rate and uses the same input's row allowance. Explicit `menu`, `dish` and `reviews` modes request those rows directly.

### What data can you extract from iFood?

Each row has `rowType`, a stable `id` and `scrapedAt`. Child rows carry `restaurantId`; parent names, URLs and city are copied when available. Fields vary by source and mode.

#### Restaurant rows: `restaurant`

| Field | Description | Example |
| --- | --- | --- |
| `merchantUuid` | Merchant identifier | `d468b0b0-a18f-4ecc-9631-6faf2aa8eeb0` |
| `name` | Merchant name | `Example Restaurant` |
| `citySlug` | City and state slug | `sao-paulo-sp` |
| `mainCategory` | Main cuisine or category | `Pizza` |
| `evaluationAverage` | Average rating | `4.6` |
| `deliveryFee` | Displayed delivery fee | `5.99` |
| `deliveryTimeMin` | Minimum delivery minutes | `30` |
| `url` | Merchant page | `https://www.ifood.com.br/delivery/...` |
| `phoneIf` | Contact number, when available | `+1 555 0100` |
| `cnpj` | Business registration, when available | `XX.XXX.XXX/XXXX-XX` |

#### Menu rows: `menuItem`

| Field | Description | Example |
| --- | --- | --- |
| `productId` | Menu or catalog item ID | `example-item-id` |
| `restaurantId` | Parent merchant ID | `example-merchant-id` |
| `name` | Item name | `Margherita pizza` |
| `price` | Listed price | `39.90` |
| `category` | Menu category | `Pizzas` |
| `needChoices` | Whether the item has option groups | `true` |
| `choices` | Add-on groups (`garnishItens[].unitPrice`) when `includeChoices` is on | `[...]` |
| `optionGroupReason`, `choicesRef` | Explains omitted options (`catalog-has-no-garnish`) and points to `dish` lookup | `{"mode":"dish","itemId":"..."}` |

#### Dish rows: `product`

| Field | Description | Example |
| --- | --- | --- |
| `productId` | Dish identifier | `example-dish-id` |
| `restaurantId` | Parent merchant ID | `example-merchant-id` |
| `name` | Dish name | `Vegetarian burger` |
| `price` | Listed price | `29.90` |

#### Review rows: `review`

| Field | Description | Example |
| --- | --- | --- |
| `restaurantId` | Reviewed merchant | `example-merchant-id` |
| `surveyId` | Upstream evaluation identifier | `example-survey-id` |
| `rating` | Review score | `5` |
| `comment` | Review text | `Example review text` |
| `reply`, `replyDate` | Merchant reply and reply timestamp | `Obrigado!` |
| `orderDeliveryDate`, `orderNumber` | Delivery time and order reference | `2026-10-01T11:30:00Z` |
| `moderated`, `visible`, `status` | Review visibility metadata | `true` |
| `createdAt`, `commentDate` | ISO timestamp and epoch milliseconds | `2026-10-01T12:00:00Z` |

#### City rows: `city`

| Field | Description | Example |
| --- | --- | --- |
| `citySlug` | City input value | `sao-paulo-sp` |
| `uf` | Brazilian state code | `SP` |

#### Category rows: `category`

| Field | Description | Example |
| --- | --- | --- |
| `categorySlug` | Category input value | `pizza` |
| `name` | Category label | `Pizza` |

#### Vertical rows: `vertical`

| Field | Description | Example |
| --- | --- | --- |
| `categorySlug` | Vertical input value | `mercado` |
| `name` | Vertical label | `mercado` |

### How to scrape iFood

1. Open iFood Scraper in Apify Console.
2. Fill a target field such as `citySlug` or `merchantUrl`.
3. Set `maxResults` to `3` for a small first run.
4. Click **Start** and wait for completion.
5. Download the dataset or read it through the API.

Empty input starts an example run for pizza in São Paulo, limited to 3 rows. Normal pricing applies; this is not a free sample. With `mode: "auto"`, filling a target selects its mode. Priority is `startUrls`, merchant URL or UUID, `pageId`, `chainName`, category or search term, then location. Select an explicit mode for menus, dishes or reviews.

#### City
Use `citySlug`, such as `sao-paulo-sp`, for merchant listings.

#### Category
Use `categorySlug` or `searchTerm`. Add a location; otherwise São Paulo is used.

#### Mercado
Select `mercado` for grocery-store listings, optionally with a city.

#### Chain
Use `chainName` and a location to search for a brand.

#### Near me
Use `nearMe` with `cep`, `address`, or both `latitude` and `longitude`.

#### Home
Select `home` for a location's home feed; the fallback is São Paulo.

#### Browse
Use `browse` with a known iFood `pageId` and optional location.

#### Merchant
Provide `merchantUrl` or `merchantUuid`. A URL supplies its city; a bare UUID falls back to São Paulo unless you supply `citySlug`.

#### Menu
Select `menu` with a merchant URL or UUID to receive menu rows, not a nested menu inside one restaurant row.

#### Dish
Select `dish` with a merchant and its `itemId` or `dishUuid`.

#### Reviews
Select `reviews` with a merchant. Use `reviewPage` and `reviewPageSize` for paging.

#### Discover cities
Select `discoverCities` for city slugs, including predefined city entries.

#### Discover categories
Select `discoverCategories`. Categories may fall back to a predefined list.

#### Discover verticals
Select `discoverVerticals` for predefined vertical values; these are not live merchant counts.

#### Start URLs
Fill `startUrls` with iFood links. Each URL has its own `maxResults` allowance.

### What you can do with it

- Count distinct restaurant reference numbers to compare cities.
- Filter by restaurant name to find the same business across files.
- Compare available ratings for restaurants in the same city.

### Why use this iFood scraper?

- **Row-based billing:** the result charge applies to delivered rows, not attempted pages.
- **Useful partial output:** rows already written remain available after a stop. Available partial results can be delivered when collection ends early; abrupt cancellation does not guarantee undelivered data.
- **Traceable input:** `INPUT_REPORT` explains mode selection and corrections; `RUN_SUMMARY` records the outcome.
- **No invented source values:** unavailable prices, contact details and ratings stay absent or empty.
- **Several inputs:** collect multiple merchant links with `startUrls`.
- **No proxy setup:** you do not need to set up proxies.

## 中文说明

每条是一家公开的 iFood 餐厅，附名称和识别编号，方便比较。选择“巴西城市”，还可填写“要搜索的菜系或菜品”，例如 pizza，缩小餐厅范围。

你会得到一份文件，每条是一家餐厅，内容来自你所选巴西城市的 iFood 公开餐厅页面。

你可以查看餐厅名称和识别编号，以及有提供的照片和页面链接。你可以查看各餐厅所在的巴西城市，以及页面列出的主要餐饮类别。你可以比较有提供的评分、价格档次、最低起订要求和取餐时间；这些详情中的部分内容可能为空。

覆盖“巴西城市”列表中的 67 座巴西城市。

- **餐厅与链接**：你可以查看餐厅名称和识别编号，以及有提供的照片和页面链接。
- **城市与餐饮类型**：你可以查看各餐厅所在的巴西城市，以及页面列出的主要餐饮类别。
- **评分与订单详情**：你可以比较有提供的评分、价格档次、最低起订要求和取餐时间；部分详情可能为空。

**用法**

- 统计不重复的餐厅识别编号数量，比较各个城市。
- 按餐厅名称筛选，在不同文件中找到同一家商户。
- 比较同一城市餐厅有提供的评分。

**限制**

- 覆盖“巴西城市”中的 67 座巴西城市；葡萄牙语搜索词效果较好。
- 不含菜品名称、以 BRL 计的菜品价格、单店菜单或 iFood Mercado 超市商品。
- 不含配送员追踪、司机详情、店主私人联系方式、内部销售数据，也不代你订餐。
- 可要 1 至 100,000 条；匹配餐厅少时，交付也会较少。

## Input parameters

All 42 parameters of the Apify Actor `lentic_clockss/ifood-scraper` (from its input schema).

| Parameter | Title | Type | Default / allowed | What it does |
|---|---|---|---|---|
| `mode` | Mode | string | default `"auto"`; one of `auto`, `city`, `category`, `mercado`, `merchant`, `menu`, `dish`, `reviews`, `discoverCities`, `discoverCategories`, `discoverVerticals`, `nearMe`, `chain`, `home`, `browse`, `startUrls` | Leave on Auto to select a mode from the target fields. Empty input starts a pizza search in Sao Paulo with at most 3 rows; select a mode explicitly for menus, dishes, reviews or discovery. |
| `startUrls` | Start URLs | array | — | List of iFood merchant, city or category URLs. Each URL has its own maxResults allowance. |
| `merchantUrl` | Merchant URL | string | — | An iFood merchant URL in the form https://www.ifood.com.br/delivery/{city}/{slug}/{uuid}. Use this instead of merchantUuid. |
| `citySlug` | City slug | string | — | City and state slug, such as sao-paulo-sp or rio-de-janeiro-rj. Supported place-based modes use Sao Paulo when no other location is supplied. |
| `searchTerm` | Search term | string | — | Words to search for, such as pizza or hamburguer. Use Portuguese terms for local searches. |
| `categorySlug` | Category / search vertical | string | — | Cuisine or vertical to search, such as pizza, japonesa or mercado. Used by category mode. |
| `chainName` | Chain name | string | — | Chain or brand name to search for, such as Burger King. Used by chain mode. |
| `cep` | CEP | string | — | Eight-digit Brazilian postal code, with or without a hyphen. Used to choose the search location. |
| `address` | Address | string | — | Brazilian location or address text used to locate the search area. |
| `latitude` | Latitude | number | — | Delivery latitude. Provide longitude as well when specifying coordinates. |
| `longitude` | Longitude | number | — | Delivery longitude. Provide latitude as well when specifying coordinates. |
| `maxResults` | Max results per URL or target | integer | default `70`; 1–500 | Maximum rows per start URL, or for the single target in other modes; all row types share that allowance, with requests above 70 collected in parts of at most 70 rows. The default is 70, subject to the run cost limit and Free-plan limits of 200 rows per run and 10 runs. |
| `merchantUuid` | Merchant UUID | string | — | Merchant identifier from an iFood merchant URL. Use this instead of merchantUrl. |
| `merchantSlug` | Merchant slug | string | — | Optional merchant-name segment from an iFood merchant URL. |
| `itemId` | Item / dish id | string | — | Item identifier for dish mode. Supply merchantUrl or merchantUuid as well. |
| `dishUuid` | Alternative dish ID | string | — | Alternative item identifier for dish mode. Supply merchantUrl or merchantUuid as well. |
| `pageId` | Browse pageId | string | — | Known iFood browse-page identifier. Required for browse mode. |
| `includeMenuItems` | Include menu items | boolean | default `false` | Include separate menu item rows with merchant data. Off by default; each delivered row is billed and counts toward maxResults. |
| `includeReviews` | Include reviews | boolean | default `false` | Include separate review rows with merchant data. Off by default; each delivered review is billed and counts toward maxResults. |
| `includeDishes` | Include dish cards from search | boolean | default `false` | Include separate dish rows from search. Off by default; each delivered dish is billed and counts toward maxResults. |
| `enrichMenus` | Enrich menus from list | boolean | default `false` | Request menu item rows for merchants found in listings. Off by default; each delivered item is billed and counts toward maxResults. |
| `enrichDetails` | Enrich merchant details | boolean | default `false` | Request additional merchant details, such as delivery fees, address, contact number and business registration. Fields may be absent when not available. |
| `includeChoices` | Fetch menu choice groups | boolean | default `false` | For menu items marked needChoices=true, also request the item's option groups from iFood's /items/{id} page (choices[], with add-on prices in garnishItens[].unitPrice) while the row allowance has room. Off by default; menu rows still carry needChoices, optionGroupReason and choicesRef without it. |
| `maxEnrich` | Max merchants to enrich | integer | default `5`; 0–50 | Maximum number of listed merchants for which to request additional details or menu rows. |
| `loadMoreRounds` | Additional search pages | integer | default `0`; 0–20 | Additional search pages after the first page, subject to the row limit. |
| `reviewPage` | Reviews start page | integer | default `1`; 1–50 | First review page to request. Page numbering starts at 1. |
| `reviewPageSize` | Reviews page size | integer | default `30`; 1–50 | Number of reviews requested per page, subject to the remaining row allowance. |
| `sortBy` | Sort | string | — | Optional sorting value supported by iFood for the selected search. |
| `mainCategoryFilter` | Main category filter | string | — | Keep merchants whose main category contains this text. |
| `includeVerticals` | Include verticals | array | — | Keep merchants matching these vertical keywords, such as mercado or farmacia. |
| `updatedSince` | Updated since (client-side for reviews) | string | — | ISO-8601 date or date-time, such as 2026-11-01 or 2026-11-01T00:00:00Z. iFood's listing and review pages have no server-side date filter, so reviews older than this are dropped after they are read; other modes ignore it and add a noTimeFilter warning to RUN_SUMMARY. |
| `cnpj` | CNPJ filter (14 digits) | string | — | Brazilian business registration number (14 digits, punctuation optional). Keeps merchants whose iFood merchant details list this CNPJ; merchants are looked up through their iFood merchant metadata, which can add one request per merchant. |
| `onlyWithCnpj` | Only return merchants with CNPJ | boolean | default `false` | Keep only merchant rows whose iFood merchant details list a CNPJ. |
| `cursor` | Continue from cursor | string | — | Continue a run that stopped at its time limit or was aborted gracefully: paste RUN_SUMMARY.nextCursor from that run and keep the rest of the input the same. A cursor works once and is valid for 6 hours. Usually leave empty. To receive only new or changed rows across separate scheduled runs, use stateKey and incrementalMode instead. |
| `stateKey` | Incremental state key | string | — | Name for the fingerprints of delivered rows, saved in a named key-value store in your Apify account. A later run with the same stateKey compares its rows with them so that incrementalMode and emitUnchanged can deliver only new or changed rows. Use one key per scheduled input. |
| `incrementalMode` | Incremental diff mode | string | default `"none"`; one of `none`, `new_only`, `new_or_changed` | How rows are compared with the previous run that used the same stateKey. Without a stateKey, a key is derived from the mode and target fields. |
| `emitUnchanged` | Emit unchanged records in incremental runs | boolean | default `true` | With incrementalMode none and a stateKey, set false to skip rows identical to the previous run. When nothing changed the run delivers 0 rows and still finishes as SUCCEEDED, with emptyReason NO_MATCH in RUN_SUMMARY; no rows are charged. |
| `emitDiagnostics` | Include run/row diagnostics | boolean | default `false` | Add execution metrics to RUN_SUMMARY and the diagnostics record in the default key-value store: the collection engine (engineUsed), the network route label, queue wait, pages read and timings. Credentials, cookies and connection secrets are never included. |
| `webhookUrl` | Run completion webhook URL | string | — | Optional HTTPS address that receives a short JSON run summary (outcome, rows delivered, emptyReason, incremental counts) when the run finishes. A failed or slow webhook never fails the run. |
| `notifyOnlyChanges` | Webhook only on new or changed items | boolean | default `false` | Call webhookUrl only when the run delivered at least one row. |
| `proxyCountry` | Country setting | string | default `"br"` | Keep br for Brazil. This setting does not select a different marketplace. |
| `workerBaseUrl` | Developer test setting | string | — | Leave empty. Used only by the developer for testing. |

### Example input

**Example input**

```json
{
  "searchTerm": "pizza",
  "maxResults": 3
}
```

**Example input**

```json
{
  "mode": "city",
  "citySlug": "sao-paulo-sp",
  "maxResults": 3
}
```

**Example input**

```json
{
  "mode": "category",
  "citySlug": "curitiba-pr",
  "categorySlug": "japonesa",
  "maxResults": 3
}
```

## Output fields

| Field | Type | Title | Description |
|---|---|---|---|
| `rowType` | string \| null | Row type |  |
| `id` | string \| null | Stable row ID |  |
| `itemType` | string \| null | Item type |  |
| `source` | string \| null | Source |  |
| `country` | string \| null | Country (fixed br) |  |
| `citySlug` | string \| null | City slug |  |
| `city` | string \| null | City |  |
| `uf` | string \| null | State (UF) |  |
| `stateCode` | string \| null | State code |  |
| `latitude` | number \| null | Latitude |  |
| `longitude` | number \| null | Longitude |  |
| `merchantUuid` | string \| null | Merchant UUID |  |
| `merchantSlug` | string \| null | Merchant slug |  |
| `slug` | string \| null | URL slug |  |
| `restaurantId` | string \| null | Restaurant ID |  |
| `restaurantName` | string \| null | Restaurant name |  |
| `restaurantUrl` | string \| null | Restaurant URL |  |
| `merchantName` | string \| null | Merchant name |  |
| `merchantUrl` | string \| null | Merchant URL |  |
| `productId` | string \| null | Product / item ID |  |
| `itemId` | string \| null | Item ID |  |
| `title` | string \| null | Title |  |
| `name` | string \| null | Name |  |
| `description` | string \| null | Description / legal name |  |
| `url` | string \| null | URL |  |
| `shortId` | string \| null | Short ID |  |
| `mainCategory` | string \| null | Main category |  |
| `mainCategoryCode` | string \| null | Main category code |  |
| `mainCategoryName` | string \| null | Main category name |  |
| `category` | string \| null | Menu category |  |
| `categorySlug` | string \| null | Category slug |  |
| `searchTerm` | string \| null | Search term |  |
| `code` | string \| null | Category code |  |
| `filterTab` | string \| null | Filter tab |  |
| `evaluationAverage` | number \| null | Rating |  |
| `userRating` | number \| string \| null | User rating (alias) |  |
| `userRatingCount` | integer \| string \| null | Rating count |  |
| `price` | number \| string \| null | Price |  |
| `minPrice` | number \| null | Min price |  |
| `unitPrice` | number \| null | Unit price |  |
| `originalPrice` | number \| null | Original price |  |
| `priceRange` | string \| number \| null | Price range |  |
| `currency` | string \| null | Currency |  |
| `minimumOrderValue` | number \| null | Minimum order value |  |
| `ean` | string \| null | EAN barcode |  |
| `deliveryFee` | number \| string \| null | Delivery fee |  |
| `deliveryTime` | string \| number \| null | Delivery time |  |
| `deliveryTimeMin` | number \| null | Minimum delivery time (minutes) |  |
| `deliveryTimeMax` | number \| null | Maximum delivery time (minutes) |  |
| `deliveredBy` | string \| null | Delivered by |  |
| `deliveryMethods` | array \| null | Delivery methods |  |
| `distance` | number \| null | Distance (km) |  |
| `distances` | object \| array \| null | Distance detail |  |
| `preparationTime` | number \| null | Preparation time (min) |  |
| `takeoutTime` | string \| number \| null | Takeout time |  |
| `available` | boolean \| string \| null | Available |  |
| `availableForOrder` | boolean \| null | Available for order |  |
| `enabled` | boolean \| null | Enabled |  |
| `closed` | boolean \| null | Closed |  |
| `needChoices` | boolean \| null | Requires choices |  |
| `choices` | array \| null | Choice groups |  |
| `optionGroupReason` | string \| null | Why choice groups are absent |  |
| `choicesRef` | object \| null | Input that fetches the choice groups |  |
| `availabilityRaw` | string \| object \| boolean \| null | Availability (as listed) |  |
| `sectionCode` | string \| null | Menu section code |  |
| `phoneIf` | string \| null | Merchant contact number |  |
| `cnpj` | string \| null | CNPJ |  |
| `mcc` | string \| null | MCC |  |
| `shifts` | array \| null | Shift schedule |  |
| `openingHours` | array \| null | Opening hours |  |
| `address` | object \| null | Merchant address |  |
| `addressCheck` | object \| boolean \| string \| null | Delivery address check |  |
| `addressStreet` | string \| null | Address street (joined) |  |
| `chainName` | string \| null | Chain name |  |
| `chainId` | string \| null | Chain ID |  |
| `catalogGroup` | string \| null | Catalog group |  |
| `regionGroup` | string \| null | Region group |  |
| `context` | string \| object \| null | Context |  |
| `features` | array \| null | Features |  |
| `paymentCodes` | array \| null | Payment codes |  |
| `resources` | array \| null | Resources |  |
| `tags` | array \| null | Tags |  |
| `productTags` | array \| null | Product tags |  |
| `logoUrl` | string \| null | Logo URL |  |
| `headerUrl` | string \| null | Header URL |  |
| `imageUrl` | string \| null | Image URL |  |
| `intentionLabel` | string \| null | Intention label |  |
| `intentionType` | string \| null | Intention type |  |
| `displayLabel` | string \| null | Display label |  |
| `rating` | number \| null | Review score |  |
| `comment` | string \| null | Review comment |  |
| `createdAt` | string \| null | Review created at |  |
| `userName` | string \| null | Reviewer name |  |
| `reviewId` | string \| null | Review ID |  |
| `evaluationId` | string \| null | Evaluation ID |  |
| `reviewPage` | integer \| null | Review page |  |
| `surveyId` | string \| null | Survey ID |  |
| `customerName` | string \| null | Customer display name |  |
| `commentDate` | integer \| number \| string \| null | Comment date (as listed) |  |
| `questionsValueAvg` | number \| null | Average question score |  |
| `evaluationItens` | array \| null | Rated order items |  |
| `reply` | string \| null | Merchant reply |  |
| `replyDate` | string \| null | Merchant reply date |  |
| `orderDeliveryDate` | integer \| number \| string \| null | Order delivery date |  |
| `orderNumber` | integer \| string \| null | Order number |  |
| `moderated` | boolean \| null | Moderated |  |
| `visible` | boolean \| null | Visible |  |
| `status` | string \| null | Review status |  |
| `restaurant` | object \| string \| null | Reviewed restaurant |  |
| `enrichedFrom` | string \| null | Additional detail source |  |
| `page` | integer \| null | Page |  |
| `discoveredMerchantHrefs` | array \| null | Discovered merchant links |  |
| `extraVersionId` | string \| null | Additional detail version |  |
| `extraSnapshotExpiresAt` | string \| null | Additional detail expiry |  |
| `extraS3RequestId` | string \| null | Additional detail request reference |  |
| `extraS3HostId` | string \| null | Additional detail host reference |  |
| `extraSourceLayer` | string \| null | Additional detail source label |  |
| `engineUsed` | string \| null | Collection engine |  |
| `egressRoute` | string \| null | Network route label |  |
| `scrapedAt` | string \| null | Scraped at |  |

## Sample preview

All 3 rows of the free sample, one column per line; personal contact columns removed and emails masked. [Full sample CSV](https://shop.opendata.best/samples/ifood-menus.csv)

| Column | Row 1 | Row 2 | Row 3 |
|---|---|---|---|
| `itemType` | merchant | merchant | merchant |
| `merchantUuid` | 03f8ad92-81b4-471f-8c15-86ac76d773a9 | 42e0069f-7cb6-4058-b703-2aa395465233 | 7629487a-3119-4b8d-95fc-21918b0794b7 |
| `name` | Pizzaria Bella Pizza | Pizzaria Piciocchi Pizza Mooca | Pizzaria Camelo - Jardins |
| `title` | Pizzaria Bella Pizza | Pizzaria Piciocchi Pizza Mooca | Pizzaria Camelo - Jardins |
| `citySlug` | sao-paulo-sp | sao-paulo-sp | sao-paulo-sp |
| `country` | br | br | br |
| `source` | isp:cw-marketplace.merchant | isp:marketplace.autocomplete | isp:cw-marketplace.merchant |
| `scrapedAt` | 2026-11-26T00:06:21.433782Z | 2026-11-26T00:06:19.589077Z | 2026-11-26T00:06:25.038806Z |
| `imageUrl` | https://static-images.ifood.com.br/logosgde/03f8ad92-81b4-471f-8c15-86ac76d773a… | https://static-images.ifood.com.br/logosgde/42e0069f-7cb6-4058-b703-2aa39546523… | https://static-images.ifood.com.br/logosgde/201708202135_7629487a-3119-4b8d-95f… |
| `intentionLabel` | Lojas | Lojas | Lojas |
| `intentionType` | MERCHANT | MERCHANT | MERCHANT |
| `displayLabel` | Pizzaria Bella Pizza | Pizzaria Piciocchi Pizza Mooca | Pizzaria Camelo |
| `url` | https://www.ifood.com.br/delivery/sao-paulo-sp/pizzaria-bella-pizza-bela-vista/… |  | https://www.ifood.com.br/delivery/sao-paulo-sp/pizzaria-camelo---jardins-jardim… |
| `slug` | sao-paulo-sp/pizzaria-bella-pizza-bela-vista |  | sao-paulo-sp/pizzaria-camelo---jardins-jardim-paulista |
| `userRating` | 4.800000190734863 |  | 4.900000095367432 |
| `priceRange` | CHEAPEST |  | MOST_EXPENSIVE |
| `currency` | BRL |  | BRL |
| `minimumOrderValue` | 25 |  | 50 |
| `takeoutTime` | 20 |  | 40 |
| `features` | ["DELIVERY","IMMEDIATE_ORDER"] |  | ["DELIVERY","TAKEOUT","SCHEDULING","IMMEDIATE_ORDER"] |
| `paymentCodes` | ["MPAY","MC","ISPP","GPY_ELO","ELOD","GPY_MCMA","AM","MCMA","APL_ELOD","NUPAY",… |  | ["MPAY","RAM","MC","ISPP","GPY_ELO","REC","RDREST","ELOD","GPY_MCMA","AM","MCMA… |
| `tags` | ["QTAL","JETSKI_PIZZA_20AGO","RESTAURANTES_BRASIL","COCA_COMBO_NAMORADOS_V1","J… |  | ["DEVLOG_FICHA_CURVA_ABC","PARCEIROCRITICOSTR-AGO","RESTAURANTES_BRASIL","DEVLO… |
| `mainCategoryCode` | PIZ |  | PIZ |
| `mainCategoryName` | Pizza |  | Pizza |
| `catalogGroup` | ffca0022-eb43-4205-9a1b-73a72f8e3f95 |  | ffca0022-eb43-4205-9a1b-73a72f8e3f95 |
| `regionGroup` | e1dbd9d8-45d6-4b33-aafc-417b8d69b06d |  | e1dbd9d8-45d6-4b33-aafc-417b8d69b06d |
| `context` | DEFAULT |  | DEFAULT |
| `resources` | [{"fileName":"03f8ad92-81b4-471f-8c15-86ac76d773a9/202605071415_JOjC_.jpeg","ty… |  | [{"fileName":"201708202135_7629487a-3119-4b8d-95fc-21918b0794b7.png","type":"LO… |
| `logoUrl` | https://static-images.ifood.com.br/logosgde/03f8ad92-81b4-471f-8c15-86ac76d773a… |  | https://static-images.ifood.com.br/logosgde/7629487a-3119-4b8d-95fc-21918b0794b… |
| `headerUrl` | https://static-images.ifood.com.br/capa/03f8ad92-81b4-471f-8c15-86ac76d773a9/20… |  |  |
| `rowType` | restaurant | restaurant | restaurant |
| `id` | 03f8ad92-81b4-471f-8c15-86ac76d773a9 | 42e0069f-7cb6-4058-b703-2aa395465233 | 7629487a-3119-4b8d-95fc-21918b0794b7 |
| `restaurantId` | 03f8ad92-81b4-471f-8c15-86ac76d773a9 | 42e0069f-7cb6-4058-b703-2aa395465233 | 7629487a-3119-4b8d-95fc-21918b0794b7 |
| `restaurantName` | Pizzaria Bella Pizza | Pizzaria Piciocchi Pizza Mooca | Pizzaria Camelo - Jardins |
| `restaurantUrl` | https://www.ifood.com.br/delivery/sao-paulo-sp/pizzaria-bella-pizza-bela-vista/… |  | https://www.ifood.com.br/delivery/sao-paulo-sp/pizzaria-camelo---jardins-jardim… |
| `city` | sao-paulo-sp | sao-paulo-sp | sao-paulo-sp |
| `evaluationAverage` | 4.800000190734863 |  | 4.900000095367432 |
| `mainCategory` | Pizza |  | Pizza |
| `merchantSlug` | pizzaria-bella-pizza-bela-vista |  | pizzaria-camelo---jardins-jardim-paulista |
| `addressCheck` | {"status":"ok","precision":"country","countryCode":"BR","notes":["locality_not_… | {"status":"ok","precision":"country","countryCode":"BR","notes":["locality_not_… | {"status":"ok","precision":"country","countryCode":"BR","notes":["locality_not_… |
| `quality` |  | {"missingFields":{"url":"not_collected"}} |  |

Links, ratings and order details may be empty; each row is a restaurant, not a dish or menu item.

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
Use the OpenData MCP server to collect iFood Brazil Restaurants data. Request: City in Brazil: São Paulo, SP; Cuisine or dish to search: pizza. Return up to 20 rows (one row per entity) as a table with these columns: itemType, merchantUuid, name, title, citySlug, country, source, imageUrl, intentionLabel, intentionType. Tell me how many rows were delivered and what they cost before showing them.
```

**Prompt to analyse the CSV**

```text
I attached a CSV export of iFood Brazil Restaurants (41 columns, one row per entity). Count distinct restaurant reference numbers to compare cities. Filter by restaurant name to find the same business across files. Compare available ratings for restaurants in the same city. Use only the values in the file and point out empty columns instead of guessing. Note: Links, ratings and order details may be empty; each row is a restaurant, not a dish or menu item.
```

## n8n, Clay and Make

All three run `lentic_clockss/ifood-scraper` with your Apify token; cap spending with `maxTotalChargeUsd`.

**Apify API**

```bash
curl -X POST "https://api.apify.com/v2/acts/lentic_clockss~ifood-scraper/run-sync-get-dataset-items?maxTotalChargeUsd=1" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"searchTerm": "pizza", "maxResults": 3}'
```

**n8n**: Apify node ([integration docs](https://docs.apify.com/platform/integrations/n8n)) → *Run an Actor and get dataset* → Actor `lentic_clockss/ifood-scraper` → paste the example input. Or the [n8n-nodes-opendata-actors](https://github.com/kaneliu120/n8n-nodes-opendata-actors) community node with *Max Total Charge (USD)* (`maxTotalChargeUsd`, default $1).

**Clay**: *Run Apify Actor* ([Clay × Apify](https://www.clay.com/integrations/data-provider/apify)); replace the `{{…}}` placeholder with a column reference.

```json
{
  "actorId": "lentic_clockss/ifood-scraper",
  "input": {
    "searchTerm": "pizza",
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

### How much does it cost to scrape iFood?

Pay-per-event pricing includes platform usage. The start event costs $0.005 per GB of memory, with a minimum of one event. At the default **512 MB**, one start costs **$0.005**.

| Apify plan | Start at 512 MB | Price per row | Price per 1,000 rows |
| --- | --- | --- | --- |
| Free | $0.005 | $0.003 | $3.00 |
| Starter | $0.005 | $0.003 | $3.00 |
| Scale | $0.005 | $0.0026 | $2.60 |
| Business | $0.005 | $0.0022 | $2.20 |
| Platinum | $0.005 | $0.002 | $2.00 |
| Diamond | $0.005 | $0.0016 | $1.60 |

`maxResults` applies to each start URL, or the single target in other modes. The default is 70; larger requests are collected in parts of at most 70 rows. All row types share that input's allowance. The schema permits up to 500 rows per input; availability may produce fewer.

Free-plan users are limited to 10 runs of this Actor and 200 rows per run. The whole run is also bounded by **Maximum cost per run** (`maxTotalChargeUsd` in the API).

Example: one input delivering 3 rows on the Free plan at 512 MB costs `3 × $0.003 + $0.005 = $0.014` for one start. Optional menu or review rows count within those 3 rows, not as free additions.

- The Apify Free plan includes **$5.00** in monthly usage credit (about **1,666 rows** at `$0.003` per row across Free-plan runs capped at 200 rows per run).

### Limitations

- Coverage is the 67 Brazilian cities in City in Brazil; Portuguese search words work best.
- Dish names, dish prices in BRL, single-store menus and iFood Mercado supermarket items are not included.
- Courier tracking, driver details, private owner contacts, internal sales figures and meal orders on your behalf are excluded.
- You can request 1 to 100,000 rows; fewer arrive if fewer restaurants match.

- Brazil only; coverage depends on location and current iFood availability.
- No guarantee of complete menus, all reviews, every city or every contact field.
- Dish and browse modes need valid identifiers; example placeholders must be replaced.
- Delivery fees, availability and prices can change with location and time.
- Discovery lists are not a live census; some entries are predefined.
- Attribute arrays, such as choices and tags, are limited to 50 entries.
- No automatic translation of search words is configured; use Portuguese terms when possible.

## FAQ

**What information is in the iFood restaurants file?**

Each row describes one restaurant, with its name, city and reference number. You can see photos and links if available. Some restaurants also show ratings, food categories, price levels, order minimums and pickup times; these details can be empty. Individual dish names and dish prices are not included. The sample on this page shows the exact column names.

**How do I choose the Brazilian city for an iFood export?**

Pick the city from the City in Brazil list, for example São Paulo, SP; Rio de Janeiro, RJ; Belo Horizonte, MG; Curitiba, PR or Salvador, BA, and add a cuisine or dish to search, such as pizza, if you want one cuisine; Portuguese words work best. Left empty, all restaurants are searched. Each row is one restaurant.

**Does the iFood file include supermarket items from iFood Mercado?**

No: the file covers restaurants, and iFood Mercado supermarket items are not part of this product. Coverage is public iFood restaurant pages across the 67 Brazilian cities in the City in Brazil list, such as São Paulo, SP, Rio de Janeiro, RJ and Curitiba, PR. Courier tracking, driver details, owner contacts and merchant sales data are not included. You can order 1 to 100,000 rows.

**How can I compare restaurants across Brazilian state capitals on iFood?**

Order the same cuisine in several capitals, for example pizza in São Paulo, SP and in Curitiba, PR. Then group by city and count distinct restaurant reference numbers to see how many restaurants each city has for that search. Dish prices are not in this file, so the comparison is by number of restaurants, not by price.

**How long will my iFood restaurants file take?**

iFood pages are read after you pay, so the restaurants listed are those of that day. Most orders arrive within 24–48 hours of payment, and delivery is guaranteed within 72 hours. If a city yields fewer rows than you paid for, the amount for the missing rows is credited to your account balance automatically.

**Is it legal to scrape iFood?**

This Actor collects public data. You are responsible for complying with applicable terms and data-protection law. Public availability is not unrestricted permission; personal data needs a lawful basis for your intended use.

**Why did my run end as ABORTED?**

Runs no longer pause as ABORTED when the timeout is too short; they end SUCCEEDED with partial results, as described above. ABORTED means the run was aborted. Use Abort gracefully to keep the rows collected so far and get a cursor.

**How many results can I get?**

Up to maxResults per input, subject to available rows, the run's cost limit and Free-plan caps. A requested limit is not a guaranteed count.

**Why are some fields empty?**

iFood may omit them for that merchant or location. enrichDetails can request more merchant information but cannot guarantee every field.

**Can I collect grocery products?**

Use mercado for stores and menu for a selected store's catalog. Grocery catalog items are separate menuItem rows.

**Does discovery prove a city or vertical has active merchants?**

No. Discovery can include predefined entries. Run a small merchant search to check the location and category you need.

**Is an empty-input example free?**

No. It requests up to 3 rows and uses the same start and row prices as other runs.

## Related food delivery sources

- [Deliveroo Restaurants & Menus | Dishes, Prices & Markets](deliveroo-com.md)
- [DoorDash Restaurants | Ratings, Price Ranges & Delivery Fees](doordash-com.md)
- [Foodora Restaurants | Cuisines, Ratings & Delivery Fees](foodora-com.md)
- [Foodpanda Restaurants | Cuisines, Ratings & Vendor Codes](foodpanda-com.md)
- [GrabFood Restaurants & GrabMart Shops | Ratings & Fees](grab-com.md)
- [PedidosYa Restaurants | Ratings, Delivery Prices & Markets](pedidosya-com.md)
- [Rappi Stores | Ratings, Delivery Costs & Delivery Times](rappi-com.md)
- [Talabat Restaurants & Menus | Dishes, Prices & Area IDs](talabat-com.md)
- [Uber Eats Stores | Ratings, Price Levels & Delivery Times](ubereats-com.md)
- [Wolt Restaurants & Venues | Ratings, Price Range & Fees](wolt-com.md)

_Generated 2026-11-30 from the live shop catalog, the Actor schemas and README, and the channel configs. Every link returned HTTP 200 when generated._
