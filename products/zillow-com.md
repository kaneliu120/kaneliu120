# Zillow US Home Listings | Prices, Comps & Zestimates

**Zillow 美国住宅房源｜房价、成交对标与 Zestimate**

Real estate / 房产 · Source: zillow.com · Full web page: [https://kaneliu120.github.io/datasets/zillow-com/](https://kaneliu120.github.io/datasets/zillow-com/)

This product is a spreadsheet of a US city's Zillow housing market, read after you order: active for-sale homes by default, with rentals when you choose them.

| | |
|---|---|
| Coverage | US property listings from Zillow, Trulia and HotPads for sale, rent and sold homes with pricing and Zestimate metrics, one row per entity. |
| Collection modes | Location search, Property details |
| Row contract | 1 row = 1 entity. Each row is one public Zillow home listing, with details to compare homes and asking prices. |
| Output fields | 50 documented; free sample has 45 columns, collected 2026-11-26 |
| Order size | 1–100,000 rows per shop order (default 200) |

## Where to get it

| Channel | Link |
|---|---|
| OpenData Shop | [Order as CSV or Excel (English product page)](https://shop.opendata.best/products/zillow-listings) |
| OpenData Shop | [中文商品页](https://shop.opendata.best/products/zillow-listings?lang=zh) |
| Free sample | [Online sample preview](https://shop.opendata.best/samples/zillow-listings) |
| Free sample | [Download the sample CSV (no login)](https://shop.opendata.best/samples/zillow-listings.csv) |
| Claude | [Connect Claude to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-claude) |
| Gemini | [Connect Gemini CLI to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-gemini) |
| MCP gateway | [OpenAPI description of this source's MCP tool](https://ai.opendata.best/s/zillow-com/openapi.json) |
| Apify Store | [Apify Actor zillow-group-scraper](https://apify.com/lentic_clockss/zillow-group-scraper) |
| x402 (USDC on Base) | [OpenAPI description, pay per row without an account](https://x402.opendata.best/s/zillow-com/openapi.json) |
| RapidAPI | [RapidAPI listing (Global Real Estate Data team)](https://rapidapi.com/opendata-best-global-real-estate-data/api/zillow-trulia-and-hotpads-real-estate) |
| APIHub.io gateway | [OpenAPI 3.0 description of the APIHub.io gateway](https://ah-zillow-com.opendata.best/s/zillow-com/openapi.json) |
| n8n | [n8n-nodes-opendata-actors (OpenData Catalog node, source zillow-com)](https://www.npmjs.com/package/n8n-nodes-opendata-actors) |
| Wiki | [Encyclopedia article for this Actor / Worker](https://kaneliu120.github.io/wiki/actors/zillow-com/) |
| Wiki | [Directory of all public Apify Actors and Workers](https://kaneliu120.github.io/wiki/apify-actors/) |
| Hugging Face | [Sample CSV on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/samples/zillow-listings.csv) |
| Hugging Face | [Product documentation on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/products/zillow-com.md) |
| Web page | [https://kaneliu120.github.io/datasets/zillow-com/](https://kaneliu120.github.io/datasets/zillow-com/) |

MCP endpoint for this source: `https://ai.opendata.best/s/zillow-com/mcp` · all sources: `https://ai.opendata.best/mcp` (MCP clients only).

x402 pay-per-call endpoint: `https://x402.opendata.best/s/zillow-com/v1/search` (402 quote, USDC on Base).

## Overview

You get a file with one row per home listing, read from public Zillow search listings. You can compare homes in the US city and state you choose.

You can see where each home is and what kind of property it is. You can compare bedroom and bathroom counts, floor area and the year built where shown. Asking prices, days on the market and Zillow's home-value and rent estimates add context. Photo links and listing links let you review the homes. Agent names, phone numbers, emails, license numbers and brokerages appear where shown.

The file covers United States residential listings for sale, for rent or recently sold.

### What the file contains

- **Location and listing status.** You can see the street address, city, state, ZIP and map location, along with whether the home is for sale, for rent or recently sold.
- **Size and type of home.** You can compare home types, room counts, floor and lot sizes, and the year built where shown.
- **Prices and time on market.** You can compare asking prices and days on the market alongside Zillow's home-value and rent estimates.
- **Photos and listing links.** You get photo links and links to the Zillow listings so you can review the homes you want to compare.
- **Agents and brokerages.** You get public agent and brokerage details, including names, contact details and license numbers where shown; agent contact details can be empty.

### What does Zillow Group Scraper do?

Zillow Group Scraper collects property data from `zillow.com`, `trulia.com`, and `hotpads.com`. Each dataset row represents one listing or apartment building, identified by `rowType="listing"` and a brand-specific `id`.

- **Location search:** Zillow supports `sale`, `rent`, and `sold`; Trulia supports sale and rental searches; HotPads is rental-only.
- **Property links:** `detailUrls` reads specific listing or building pages, including mixed brands.
- **Detail enrichment:** `enrichDetails` is on by default and adds available property and contact fields to the same row.
- **Additional source data:** `includeRaw` is on by default. Zillow details can include Zestimate, price history, tax history, schools, and photos inside `raw` when present.

Separate `new_homes`, `building`, `zestimate`, and `mortgage` search channels are not available. These options remain in the input form for compatibility; do not select them. Building pages can still be supplied through `detailUrls`. `expandUnits` does not create individual apartment-unit rows.

### What data can you extract from Zillow Group?

#### Listing rows

| Field | Description | Example |
| --- | --- | --- |
| `rowType` | Row category, including building pages. | `listing` |
| `id` | Identity including the source brand. | `zillow:12345678` |
| `listingId` | Property identifier from the source. | `12345678` |
| `brand` | Zillow Group brand. | `zillow` |
| `name` | Display address or property name. | `123 Example St` |
| `listingType` | Listing category. | `sale` |
| `status` | Available listing status. | `FOR_SALE` |
| `propertyType` | Source property classification. | `SINGLE_FAMILY` |
| `price` | Numeric price in USD. | `450000` |
| `priceDisplay` | Formatted price; rentals can show monthly rent. | `$2,400/mo` |
| `beds` | Bedroom count. | `3` |
| `baths` | Bathroom count. | `2.5` |
| `sqft` | Living area in square feet. | `1850` |
| `yearBuilt` | Construction year, if shown. | `2005` |
| `daysOnMarket` | Available days-on-market value. | `12` |
| `address` | Structured postal address. | `{"street":"123 Example St","unit":null}` |
| `city` | City name. | `Austin` |
| `state` | US state abbreviation. | `TX` |
| `zipCode` | ZIP code. | `78701` |
| `geo` | Coordinates, when available. | `{"lat":30.27,"lng":-97.74}` |
| `listingUrl` | Original property-page URL. | `https://www.zillow.com/homedetails/123-Example-St/12345678_zpid/` |
| `imageUrl` | Available main image link. | `null` |
| `phones` | Agent, brokerage, or building phone entries. | `[{"value":"+1 555 0100","type":"agent"}]` |
| `emails` | Public attribution email entries, if present. | `[{"value":"name@example.com","type":"attribution"}]` |
| `person` | Available contact name and role. | `{"name":"Jane Doe","role":"agent"}` |
| `org` | Brokerage or building organization. | `{"name":"Example Realty"}` |
| `leadAbsences` | Reasons for missing contact fields. | `{"emails":"gated (lead form; no plain-text email)"}` |
| `leadSource` | Whether contact data came from search or detail. | `detail` |
| `raw` | Additional source fields when enabled and available. | `{"zestimate":448000}` |
| `scrapedAt` | Collection timestamp. | `2026-10-24T00:00:00+00:00` |

These are illustrative values, not a collected property. Attribute arrays are limited to 50 entries. The same property on different brands can have different IDs; cross-brand matching is not guaranteed.

### How to scrape Zillow Group

1. Open Zillow Group Scraper in Apify Console.
2. Fill `location`, `locations`, or `detailUrls`.
3. Choose a supported brand and channel, and set `maxResults` to `3` for a small first run.
4. Click **Start** and wait for completion.
5. Open the dataset and download your rows or read them through the API.

An empty input uses the form's example: `Austin, TX`, Zillow sale listings, and at most 3 rows. Normal start and row charges apply. A location selects search automatically; nonempty `detailUrls` selects property details and takes priority over locations.

#### Location search

Enter a US city and state, such as `Austin, TX`. Zillow also accepts ZIP, county, and neighborhood searches where recognized. Use city and state for Trulia and HotPads. `locations` accepts several areas; if you also fill `location`, that area is included too. Set `channel` explicitly, or leave it empty to use `listingType`.

#### Property details

Paste property links into `detailUrls`. The brand is detected separately from each URL, regardless of the `brand` setting. Use actual listing or building pages, not homepages or search-result links. A direct URL usually represents one row; a larger `maxResults` does not produce multiple copies of that property.

### What you can do with it

- Sort by days on the market to spot long-listed homes in your target city.
- Filter by bedroom count, bathroom count and floor area to find homes of a similar size.
- Compare asking prices with Zillow's home-value and rent estimates.

### Why use this Zillow Group scraper?

- **Pay per delivered row.** In addition to the start fee, row charges apply to dataset rows, not unsuccessful page attempts.
- **Keep delivered data.** A run that reaches its timeout delivers the rows collected so far and gives you a cursor to continue.
- **Compare areas.** Several locations or property links can share one run.
- **Control output size.** Turn off `includeRaw` for compact rows, or retain it for available history and property facts.
- **Inspect missing fields.** Missing property values can be null or empty; `leadAbsences` explains unavailable contacts.
- **No proxy configuration.** You do not need to set up proxies.

## 中文说明

每条是一处 Zillow 公开住房房源，附详情，方便比较住房和挂牌价。填写“美国城市和州”，还可选择“挂牌状态”、“房产类型”和价格范围。

你会得到一份文件，每条是一处住房房源，来自 Zillow 公开搜索结果。你可以比较所选美国城市和州的住房。

你可以查看各套住房的位置和房产类型，比较页面显示的卧室数、浴室数、建筑面积和建成年份。挂牌价、挂牌天数及 Zillow 房屋估值和租金估值可供参考。照片链接和房源链接方便了解住房。中介姓名、电话、邮箱、执照编号和经纪公司仅在页面显示时提供。

覆盖美国在售、出租或近期成交的住宅房源。

- **位置与挂牌状态**：你可以查看街道地址、城市、州、邮编和地图位置，以及住房是出售、出租还是近期成交。
- **住房大小与类型**：你可以比较住房类型、房间数量、建筑及土地面积，以及页面显示的建成年份。
- **价格与挂牌时间**：你可以结合 Zillow 房屋估值和租金估值，比较挂牌价和挂牌天数。
- **照片与房源链接**：你会得到照片链接和 Zillow 房源链接，便于查看想要比较的住房。
- **中介与经纪公司**：你会得到页面显示的中介和经纪公司公开信息，包括姓名、联系方式和执照编号；中介联系方式可能为空。

**用法**

- 按挂牌天数排序，找出目标城市长期挂牌的住房。
- 按卧室数、浴室数和建筑面积筛选，找到大小相近的住房。
- 将挂牌价与 Zillow 房屋估值和租金估值比较。

**限制**

- 每笔订单覆盖美国一个城市和州；Zillow 找不到的地点返回空文件，“挂牌状态”留空时选择当前在售住房。
- 不含海外、商业和未公开挂牌房产，也不提供仅查询 Zillow 房屋估值。
- 房源可能显示中介、经纪公司或租赁办公室联系方式，但在售住房很少显示私人卖家电话。
- 可要 1 至 100,000 条，预设有 200、1,000 和 5,000 条；匹配住房少时交付也会较少。

## Input parameters

All 35 parameters of the Apify Actor `lentic_clockss/zillow-group-scraper` (from its input schema).

| Parameter | Title | Type | Default / allowed | What it does |
|---|---|---|---|---|
| `location` | Location | string | — | US area to search, such as Austin, TX; Zillow also accepts recognized ZIP, county, and neighborhood locations. Use city and state for Trulia and HotPads. |
| `locations` | Extra locations | array | — | Additional US areas to search in the same run; location is included too when filled. maxResults applies separately to each area. |
| `detailUrls` | Property page URLs | array | — | Property or building page URLs from zillow.com, trulia.com, or hotpads.com, with mixed brands allowed. When set, location search is skipped and brand is detected from each URL; maxResults applies separately to each URL. |
| `maxResults` | Maximum rows per input | integer | default `70`; 1–500 | Maximum rows per location or property URL, shared across its brands and listing types; default 70, with larger requests collected in parts of 70. The run also stops at your maximum cost or applicable free-plan limits. |
| `maxPages` | Legacy page preference | integer | default `1`; 1–50 | Legacy page preference, not a page limit for current collection. Use maxResults to limit delivered rows. |
| `brand` | Brand | string | default `"zillow"`; one of `zillow`, `trulia`, `hotpads`, `all` | Brand for location searches; all includes the supported paths for each brand and does not guarantee equal coverage. Ignored when detailUrls is filled. |
| `channel` | Channel | string | default `""`; one of ``, `sale`, `rent`, `sold`, `new_homes`, `building`, `zestimate`, `mortgage` | Overrides listingType when filled: Zillow supports sale, rent, and sold; Trulia supports sale and rent; HotPads returns rentals only. The specialty options marked not available must not be selected. |
| `listingType` | Listing type | string | default `"sale"`; one of `sale`, `rent`, `sold`, `both`, `all`, `new_homes`, `building`, `zestimate`, `mortgage` | Used when channel is empty: both requests sale and rent, while all also requests sold listings. Coverage depends on brand; the specialty options marked not available must not be selected. |
| `geoType` | Location hint (not applied) | string | default `"auto"`; one of `auto`, `city`, `zip`, `county`, `neighborhood`, `state` | This hint is not applied to current searches. Leave auto selected. |
| `propertyTypes` | Property types | array | default `[]` | Zillow search only: house, condo, townhouse, apartment, land, or multi_family. Not applied to Trulia, HotPads, or direct property URLs. |
| `saleStatuses` | Sale status filter (not available) | array | default `[]` | Not applied to current searches. Leave empty. |
| `minBeds` | Min bedrooms | integer | 0–10 | Minimum bedroom count for Zillow searches only. Leave empty for no limit; not applied to Trulia, HotPads, or direct property URLs. |
| `maxBeds` | Max bedrooms | integer | 0–10 | Maximum bedroom count for Zillow searches only. Leave empty for no limit; not applied to Trulia, HotPads, or direct property URLs. |
| `minBaths` | Min bathrooms | number | 0–20 | This filter is not applied to current searches. Leave empty and filter the exported rows when the corresponding value is available. |
| `maxBaths` | Max bathrooms | number | 0–20 | This filter is not applied to current searches. Leave empty and filter the exported rows when the corresponding value is available. |
| `minPrice` | Min price (USD) | integer | 0–… | Minimum price in USD for Zillow searches only. Leave empty for no limit; not applied to Trulia, HotPads, or direct property URLs. |
| `maxPrice` | Max price (USD) | integer | 0–… | Maximum price in USD for Zillow searches only. Leave empty for no limit; not applied to Trulia, HotPads, or direct property URLs. |
| `minSqft` | Min sqft | integer | 0–… | This filter is not applied to current searches. Leave empty and filter the exported rows when the corresponding value is available. |
| `maxSqft` | Max sqft | integer | 0–… | This filter is not applied to current searches. Leave empty and filter the exported rows when the corresponding value is available. |
| `minLotSqft` | Min lot sqft | integer | 0–… | This filter is not applied to current searches. Leave empty and filter the exported rows when the corresponding value is available. |
| `maxLotSqft` | Max lot sqft | integer | 0–… | This filter is not applied to current searches. Leave empty and filter the exported rows when the corresponding value is available. |
| `minYearBuilt` | Min year built | integer | 1800–2100 | This filter is not applied to current searches. Leave empty and filter the exported rows when the corresponding value is available. |
| `maxYearBuilt` | Max year built | integer | 1800–2100 | This filter is not applied to current searches. Leave empty and filter the exported rows when the corresponding value is available. |
| `maxHoa` | Max HOA | integer | 0–… | This filter is not applied to current searches. Leave empty and filter the exported rows when the corresponding value is available. |
| `maxDaysOnMarket` | Max days on market | integer | 0–… | This filter is not applied to current searches. Leave empty and filter the exported rows when the corresponding value is available. |
| `loanAmount` | Loan amount (mortgage) | integer | 0–… | Mortgage lookups are not available. Leave empty. |
| `creditBand` | Credit band (mortgage) | string | — | Mortgage lookups are not available. Leave empty. |
| `ltv` | LTV % (mortgage) | number | 0–100 | Mortgage lookups are not available. Leave empty. |
| `loanType` | Loan type (mortgage) | string | — | Mortgage lookups are not available. Leave empty. |
| `includeRaw` | Include additional source data | boolean | default `true` | Include available additional source fields in raw, such as Zillow property facts, photos, estimates, and history. Set false for compact rows. |
| `enrichDetails` | Add property details | boolean | default `true` | Add available property and contact details to search rows. Enabled by default; it can take longer but does not create a separate billed row. |
| `expandUnits` | Expand building units (not available) | boolean | default `false` | Individual building-unit expansion is not available. Leave false; apartment buildings are returned as listing rows. |
| `failover` | Retry collection | boolean | default `true` | Allow another collection attempt when the first attempt fails or returns no rows. Leave enabled for normal use. |
| `workerBaseUrl` | Developer test setting | string | default `""` | Leave empty. Used only by the developer for testing. |
| `cursor` | Continue from cursor | string | — | Continue a run that stopped at its time limit or was aborted gracefully: paste RUN_SUMMARY.nextCursor from that run and keep the rest of the input the same. A cursor works once and is valid for 6 hours. Usually leave empty. |

### Example input

**Example input**

```json
{
  "location": "Austin, TX",
  "brand": "zillow",
  "channel": "sale",
  "maxResults": 3,
  "includeRaw": false
}
```

**Example input**

```json
{
  "detailUrls": [
    "https://www.zillow.com/homedetails/123-Example-St/12345678_zpid/"
  ],
  "maxResults": 1,
  "includeRaw": false
}
```

## Output fields

| Field | Type | Title | Description |
|---|---|---|---|
| `rowType` | string |  |  |
| `id` | string |  |  |
| `recordType` | string \| null |  |  |
| `name` | string \| null |  |  |
| `type` | string \| null |  |  |
| `status` | string \| null |  |  |
| `country` | string \| null |  |  |
| `authority` | string \| null |  |  |
| `channel` | string \| null |  |  |
| `brand` | string \| null |  |  |
| `listingId` | string \| null |  |  |
| `listingType` | string \| null |  |  |
| `listingUrl` | string \| null |  |  |
| `city` | string \| null |  |  |
| `state` | string \| null |  |  |
| `zipCode` | string \| null |  |  |
| `price` | integer \| null |  |  |
| `currency` | string \| null |  |  |
| `soldPrice` | string \| number \| null |  |  |
| `dateSold` | string \| integer \| null |  |  |
| `zestimate` | number \| null |  |  |
| `rentZestimate` | number \| null |  |  |
| `priceDisplay` | string \| null |  |  |
| `beds` | integer \| null |  |  |
| `baths` | number \| null |  |  |
| `sqft` | integer \| null |  |  |
| `propertyType` | string \| null |  |  |
| `latitude` | number \| null |  |  |
| `longitude` | number \| null |  |  |
| `imageUrl` | string \| null |  |  |
| `lotId` | string \| integer \| null |  |  |
| `isBuilding` | boolean \| null |  |  |
| `buildingName` | string \| null |  |  |
| `availabilityCount` | integer \| null |  |  |
| `units` | array \| null |  |  |
| `phones` | array \| null |  |  |
| `emails` | array \| null |  |  |
| `address` | object \| string \| null |  |  |
| `geo` | object \| null |  |  |
| `person` | object \| null |  |  |
| `org` | object \| null |  |  |
| `web` | object \| null |  |  |
| `leadSource` | string \| null |  |  |
| `leadReveal` | string \| null |  |  |
| `leadAbsences` | object \| null |  |  |
| `daysOnMarket` | integer \| null |  |  |
| `yearBuilt` | integer \| null |  |  |
| `suburb` | string \| null |  |  |
| `source` | string \| null |  |  |
| `scrapedAt` | string \| null |  |  |

## Sample preview

All 3 rows of the free sample, one column per line; personal contact columns removed and emails masked. [Full sample CSV](https://shop.opendata.best/samples/zillow-listings.csv)

| Column | Row 1 | Row 2 | Row 3 |
|---|---|---|---|
| `listingId` | 28077667 | 28154908 | 80527614 |
| `listingType` | sale | sale | sale |
| `name` | 1923 Spillers Ln | 3922 Highpines Dr | 15822 Maple Shores Dr |
| `type` | SINGLE_FAMILY | SINGLE_FAMILY | SINGLE_FAMILY |
| `status` | House for sale | House for sale | House for sale |
| `country` | United States | United States | United States |
| `authority` | zillow.com | zillow.com | zillow.com |
| `source` | zillow.com | zillow.com | zillow.com |
| `address` | {"street":"1923 Spillers Ln","unit":null,"locality":"Houston","region":"TX","po… | {"street":"3922 Highpines Dr","unit":null,"locality":"Houston","region":"TX","p… | {"street":"15822 Maple Shores Dr","unit":null,"locality":"Houston","region":"TX… |
| `suburb` | Houston | Houston | Houston |
| `city` | Houston | Houston | Houston |
| `state` | TX | TX | TX |
| `zipCode` | 77043 | 77068 | 77044 |
| `price` | 540000 | 280000 | 430000 |
| `priceDisplay` | $540,000 | $280,000 | $430,000 |
| `currency` | USD | USD | USD |
| `beds` | 4 | 5 | 5 |
| `baths` | 3 | 3 | 4 |
| `sqft` | 2063 | 2300 | 3735 |
| `propertyType` | SINGLE_FAMILY | SINGLE_FAMILY | SINGLE_FAMILY |
| `yearBuilt` |  |  |  |
| `latitude` | 29.806953 | 29.994343 | 29.955353 |
| `longitude` | -95.560814 | -95.49127 | -95.16549 |
| `listingUrl` | https://www.zillow.com/homedetails/1923-Spillers-Ln-Houston-TX-77043/28077667_z… | https://www.zillow.com/homedetails/3922-Highpines-Dr-Houston-TX-77068/28154908_… | https://www.zillow.com/homedetails/15822-Maple-Shores-Dr-Houston-TX-77044/80527… |
| `imageUrl` | https://photos.zillowstatic.com/fp/873d7be7f8e37c0d671c428595335f1c-p_f.jpg | https://photos.zillowstatic.com/fp/7f241577d5da0e55d0721cf3947bff31-p_f.jpg | https://photos.zillowstatic.com/fp/ed708b8722778027fbe9022ba2eff35a-p_f.jpg |
| `daysOnMarket` | 6 | 150 | 158 |
| `scrapedAt` | 2026-11-26T00:06:47.206756+00:00 | 2026-11-26T00:06:47.206756+00:00 | 2026-11-26T00:06:47.206756+00:00 |
| `id` | zillow:28077667 | zillow:28154908 | zillow:80527614 |
| `zestimate` | 518700 | 279400 | 429500 |
| `rentZestimate` | 2629 | 3267 | 4213 |
| `palsId` | 63002_50743583 | 63002_67552047 | 63002_17628836 |
| `statusType` | FOR_SALE | FOR_SALE | FOR_SALE |
| `statusText` | House for sale | House for sale | House for sale |
| `raw` | {"zpid":"28077667","palsId":"63002_50743583","id":"28077667","rawHomeStatusCd":… | {"zpid":"28154908","palsId":"63002_67552047","id":"28154908","rawHomeStatusCd":… | {"zpid":"80527614","palsId":"63002_17628836","id":"80527614","rawHomeStatusCd":… |
| `geo` | {"lat":29.806953,"lng":-95.560814} | {"lat":29.994343,"lng":-95.49127} | {"lat":29.955353,"lng":-95.16549} |
| `org` | {"name":"Orchard Brokerage"} | {"name":"Real Properties"} | {"name":"Opendoor Brokerage, LLC"} |
| `web` | {"website":null,"socials":[]} | {"website":null,"socials":[]} | {"website":null,"socials":[]} |
| `leadSource` | detail | detail | detail |
| `leadReveal` | visible | visible | visible |
| `leadAbsences` | {"phones":"not_verified (no phone parsed from the listing page agent section)",… | {"phones":"not_verified (no phone parsed from the listing page agent section)",… | {"phones":"not_verified (no phone parsed from the listing page agent section)",… |
| `channel` | ssr_html | ssr_html | ssr_html |
| `brand` | zillow | zillow | zillow |
| `lotSize` | 8141.364 | 10079.784 | 8398.368 |
| `engine` | zillow-app-apq | zillow-app-apq | zillow-app-apq |
| `addressCheck` | {"status":"ok","precision":"address","countryCode":"US","distanceKm":0,"referen… | {"status":"ok","precision":"address","countryCode":"US","distanceKm":0,"referen… | {"status":"ok","precision":"address","countryCode":"US","distanceKm":0,"referen… |

International, commercial and off-market properties are excluded; agent and brokerage contacts appear only when the public listing shows them.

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
Use the OpenData MCP server to collect Zillow US Home Listings data. Request: US city and state: Austin, TX, Listing status: For sale, Property types: House (single-family). Return up to 20 rows (one row per entity) as a table with these columns: listingId, listingType, name, type, status, country, authority, source, address, suburb. Tell me how many rows were delivered and what they cost before showing them.
```

**Prompt to analyse the CSV**

```text
I attached a CSV export of Zillow US Home Listings (45 columns, one row per entity). Sort by days on the market to spot long-listed homes in your target city. Filter by bedroom count, bathroom count and floor area to find homes of a similar size. Compare asking prices with Zillow's home-value and rent estimates. Use only the values in the file and point out empty columns instead of guessing. Note: International, commercial and off-market properties are excluded; agent and brokerage contacts appear only when the public listing shows them.
```

## n8n, Clay and Make

All three run `lentic_clockss/zillow-group-scraper` with your Apify token; cap spending with `maxTotalChargeUsd`.

**Apify API**

```bash
curl -X POST "https://api.apify.com/v2/acts/lentic_clockss~zillow-group-scraper/run-sync-get-dataset-items?maxTotalChargeUsd=1" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"location": "Austin, TX", "brand": "zillow", "channel": "sale", "maxResults": 3, "includeRaw": false}'
```

**n8n**: Apify node ([integration docs](https://docs.apify.com/platform/integrations/n8n)) → *Run an Actor and get dataset* → Actor `lentic_clockss/zillow-group-scraper` → paste the example input. Or the [n8n-nodes-opendata-actors](https://github.com/kaneliu120/n8n-nodes-opendata-actors) community node with *Max Total Charge (USD)* (`maxTotalChargeUsd`, default $1).

**Clay**: *Run Apify Actor* ([Clay × Apify](https://www.clay.com/integrations/data-provider/apify)); replace the `{{…}}` placeholder with a column reference.

```json
{
  "actorId": "lentic_clockss/zillow-group-scraper",
  "input": {
    "location": "{{Location}}",
    "brand": "zillow",
    "channel": "sale",
    "maxResults": 3,
    "includeRaw": false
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

### How much does it cost to scrape Zillow Group?

The Actor uses pay-per-event pricing. The start event costs $0.005 per GB of selected memory, with a minimum of one event. At the default **256 MB**, the start charge is **$0.005**. Platform usage is included in these prices.

| Apify plan | Start charge at 256 MB | Price per row | Price per 1,000 rows |
| --- | --- | --- | --- |
| Free | $0.005 | $0.003 | $3.00 |
| Starter | $0.005 | $0.0027 | $2.70 |
| Scale | $0.005 | $0.0024 | $2.40 |
| Business | $0.005 | $0.0021 | $2.10 |
| Platinum | $0.005 | $0.0021 | $2.10 |
| Diamond | $0.005 | $0.0021 | $2.10 |

`maxResults` applies to each input, not separately to every brand or channel. It defaults to 70; larger requests are collected in parts of 70. Available listings may be fewer than requested. All rows for one input share its limit.

Free Apify plan runs are capped at 200 total rows, and free-plan users have 10 runs of this Actor. Paid plans do not have that 10-run cap. The whole run also stops at your **Maximum cost per run**, set as `maxTotalChargeUsd` in the API.

Example: two locations delivering 5 rows each produce 10 billed rows. On the Free plan at 256 MB, that is `10 × $0.003 + $0.005 = $0.035`.

- The Apify Free plan includes **$5.00** in monthly usage credit (about **1,666 rows** at `$0.003` per row across Free-plan runs capped at 200 rows per run).

### Limitations

- Each order covers one US city and state; a place Zillow cannot find returns an empty file, and leaving Listing status empty selects active homes for sale.
- International, commercial and off-market properties and searches for Zillow home-value estimates alone are excluded.
- Listings may show agent, brokerage or leasing office contacts, but private seller phones rarely appear on for-sale homes.
- You can request 1 to 100,000 rows, with 200, 1,000 and 5,000 as presets, but fewer arrive if fewer homes match.

- Property type, bedroom, and price filters apply to Zillow searches, not Trulia or HotPads searches or direct property links.
- The other inactive filters listed above do not narrow results. Filter downloaded rows where the needed values exist.
- Trulia and HotPads searches read the available first results page; raising the limit does not ensure more inventory.
- Dedicated mortgage, Zestimate, new-home, and building-search channels are unavailable, even though related information may appear on ordinary property pages.
- Complete contact coverage, unit-by-unit building expansion, and a full historical property database are not provided.
- Source changes, removed listings, and unavailable pages can cause missing rows or failed runs.
- A plain (not graceful) abort stops the run immediately and delivers nothing.

## FAQ

**What information is in the Zillow listings file?**

Each row describes one home listing, with its location, property type and sale or rental status. You can compare asking prices, days on the market and Zillow's home-value and rent estimates. You can compare room counts, floor area and the year built where shown. You get map locations, photo links and listing links. Agent names, phones, emails, license numbers and brokerages appear where the public listing shows them. The sample on this page shows the exact column names.

**How do I filter a Zillow order by city, type and price?**

Enter a US city and state, for example Austin, TX. A smaller town or ZIP code may return an empty file if Zillow cannot find it. Listing status offers For sale, For rent, Recently sold, or For sale and for rent. Minimum price (US dollars) and Maximum price (US dollars) set a range. Property types include House (single-family), Condo and Townhouse. If you leave Listing status empty, you get active homes for sale. Then set the number of rows.

**Does the Zillow file include sold homes, commercial or international property?**

Coverage is United States residential listings from Zillow search only; international, commercial and off-market properties are not included. Recently sold homes can be chosen as the listing status; searches for Zillow home-value estimates alone are not offered. You can order any whole number of rows from 1 to 100,000, with 200, 1,000 and 5,000 as presets, and fewer arrive if fewer homes match.

**Can I use Zillow data to find stale listings or compare rent and sale?**

Yes. Order one US city and state, such as Austin, TX. Sort by days on the market from highest to lowest to put long-listed homes first. Compare prices per square foot across neighborhoods. Choose For sale and for rent to compare the supply of both in the same city. Zillow's rent estimate next to the asking price helps you assess potential rental returns.

**How long does a Zillow listings order take to deliver?**

Each order runs a live Zillow search after payment, not a saved list, so prices and days on market are as of collection. Most orders arrive within 24–48 hours of payment and all within 72 hours; download the file from your order page. If fewer homes match your city, type and price range than the rows you paid for, the missing rows are credited to your account balance automatically.

**Is it legal to scrape Zillow Group sites?**

Use public data responsibly. You are responsible for the site's terms and applicable data-protection law. Public availability alone does not give permission for every use; personal data requires a lawful basis.

**Why did my run end as ABORTED?**

Runs no longer pause as ABORTED when the timeout is too short; they end SUCCEEDED with partial results, as described above. ABORTED means the run was aborted. Use Abort gracefully to keep the rows collected so far and get a cursor.

**How many results can I get?**

maxResults accepts 1–500 rows per input. Source availability, brand coverage, the free-plan cap, and your maximum cost can reduce delivery. A limit is not a guarantee that enough matching properties exist.

**Why are some fields empty?**

Search cards contain fewer details than property pages. Even with enrichDetails: true , a source may omit a phone, year, or coordinate. HotPads coordinates can be missing. Check leadAbsences for contact-specific explanations.

**Why do `leadAbsences` reasons look different from earlier runs?**

From November 2026 the reasons are English codes. Earlier runs returned Chinese-language labels; the table shows which new code each one became. If you filter on the old labels, switch to the new codes. Rows and fields Earlier label starts with (JSON-escaped) New value HotPads rows built only from a phone link on a search page ( name is Unknown building ) "\u672c\u7ad9\u65e0" not_verified ( ) Other rows with leadSource search "\u672c\u7ad9\u65e0" or "\u672a\u9a8c\u8bc1" not_on_list_page ( ) emails on rows with leadSource detail "\u95f8\u95e8\u9501" gated ( ) Other fields on detail rows "\u672c\u7ad9\u65e0" or "\u672a\u9a8c\u8bc1" not_verified ( ) example: not_verified (no phone parsed from the listing page agent section) . A field that has a value no longer carries a reason, and Zillow property pages without an agent name now explain person .

**Can I get email addresses and social links?**

Some Zillow detail pages contain public attribution emails, which can appear in emails . Emails hidden behind contact forms are not obtained by submitting those forms. Agent social links are not a supported contact source.

**Can I mix brands or collect properties outside the US?**

Mixed-brand detailUrls are supported. For location searches, brand: "all" uses the supported brand paths, but does not guarantee equal coverage. This Actor covers the United States, not international portals.

## Related real estate sources

- [99.co Singapore Property Listings | Prices, Area & Type](ninetynine-co-sg.md)
- [Apartments.com Rentals | US & Canada Apartments & Houses](apartments-com.md)
- [Bayut Listings | UAE, Saudi Arabia, Egypt & Gulf Property](bayut-com.md)
- [Booli Sweden Homes | List Prices, Sold Prices & Agencies](booli-se.md)
- [Craigslist Housing | City Site Rentals & For-Sale Posts](craigslist-com.md)
- [Daft.ie Irish Listings | Ireland Residential Sale & Rent](daft-ie.md)
- [Dot Property Listings | Price, Beds & Indoor Area](dotproperty-com.md)
- [FINN.no Norway Property Listings | Sale & Rent](finn-no.md)
- [Funda Netherlands Listings | Koop & Huur Home Prices](funda-nl.md)
- [Hepsiemlak Turkey Property Listings | Sale & Rent](hepsiemlak-com.md)
- [Idealista Listings | Spain, Italy & Portugal Real Estate](idealista-com.md)
- [Immobiliare.it Listings | Italy Real Estate & Energy Class](immobiliare-it.md)
- [ImmoScout24 & Fotocasa Listings | Prices, Rooms & Area](immobilienscout24-com.md)
- [Metrocuadrado Colombia Listings | Prices, Area & Estrato](metrocuadrado-com.md)
- [Naver Land Listings | South Korea Real Estate & Jeonse](naver-com.md)
- [OpenSooq Listings | 20 MENA Markets Real Estate Classifieds](opensooq-com.md)
- [Otodom Poland Property Listings | Sale & Rent](otodom-pl.md)
- [Properati Colombia Sale & Rent Listings | Prices & Area](properati-com-co.md)
- [Property Finder Listings | Gulf Real Estate & Agent Contacts](propertyfinder-ae.md)
- [PropertyGuru Listings | Singapore & Malaysia Real Estate](propertyguru-com.md)
- [realestate.com.au Listings | AU Sale, Rent & Sold Properties](ealestate-com-au.md)
- [Realtor.ca Canadian Listings | MLS Residential Sale & Rent](realtor-ca.md)
- [Realtor.com Agents | Directory Profiles & Office Phone](realtor-com-agents.md)
- [Realtor.com US Listings | Sale & Rent Prices, Beds & MLS](realtor-com.md)
- [Rightmove UK Listings | UK Residential Sale & Rent](rightmove-com.md)
- [SeLoger France Property Listings | Prices, Rooms & DPE](seloger-com.md)
- [SUUMO Japan Property Listings | Rent & Sale Homes](suumo-com.md)
- [Zonaprop Argentina Listings | Prices, Expensas & Area](zonaprop-com-ar.md)
- [Zoopla UK Property Listings | Sale, Rent & Sold Prices](zoopla-co-uk.md)
- [Zumper US Rental Listings | Rent Ranges, Beds & Phones](zumper-com.md)

_Generated 2026-11-30 from the live shop catalog, the Actor schemas and README, and the channel configs. Every link returned HTTP 200 when generated._
