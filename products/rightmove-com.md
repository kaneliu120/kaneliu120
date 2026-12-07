# Rightmove UK Listings | UK Residential Sale & Rent

**Rightmove 英国房源表｜全英住宅买卖与租赁**

Real estate / 房产 · Source: rightmove.co.uk · Full web page: [https://kaneliu120.github.io/datasets/rightmove-com/](https://kaneliu120.github.io/datasets/rightmove-com/)

A CSV of public Rightmove residential listings from England, Scotland and Wales, collected for the postcode or town and the for sale or to rent category you choose.

| | |
|---|---|
| Coverage | UK residential and commercial properties for sale and rent on Rightmove with floorplans, tenure and agent metadata, one row per entity. |
| Row contract | 1 row = 1 entity. Each row is one public Rightmove residential listing for your UK town, area or postcode district. |
| Output fields | 66 documented; free sample has 84 columns, collected 2026-11-27 |
| Order size | 1–100,000 rows per shop order (default 200) |

## Where to get it

| Channel | Link |
|---|---|
| OpenData Shop | [Order as CSV or Excel (English product page)](https://shop.opendata.best/products/rightmove-listings) |
| OpenData Shop | [中文商品页](https://shop.opendata.best/products/rightmove-listings?lang=zh) |
| Free sample | [Online sample preview](https://shop.opendata.best/samples/rightmove-listings) |
| Free sample | [Download the sample CSV (no login)](https://shop.opendata.best/samples/rightmove-listings.csv) |
| Claude | [Connect Claude to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-claude) |
| Gemini | [Connect Gemini CLI to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-gemini) |
| MCP gateway | [OpenAPI description of this source's MCP tool](https://ai.opendata.best/s/rightmove-com/openapi.json) |
| Apify Store | [Apify Actor rightmove-property-scraper](https://apify.com/lentic_clockss/rightmove-property-scraper) |
| x402 (USDC on Base) | [OpenAPI description, pay per row without an account](https://x402.opendata.best/s/rightmove-com/openapi.json) |
| RapidAPI | [RapidAPI listing (Global Real Estate Data team)](https://rapidapi.com/opendata-best-global-real-estate-data/api/rightmove-uk-property-sale-and-rent) |
| APIHub.io gateway | [OpenAPI 3.0 description of the APIHub.io gateway](https://ah-rightmove-com.opendata.best/s/rightmove-com/openapi.json) |
| n8n | [n8n-nodes-opendata-actors (OpenData Catalog node, source rightmove-com)](https://www.npmjs.com/package/n8n-nodes-opendata-actors) |
| Wiki | [Encyclopedia article for this Actor / Worker](https://kaneliu120.github.io/wiki/actors/rightmove-com/) |
| Wiki | [Directory of all public Apify Actors and Workers](https://kaneliu120.github.io/wiki/apify-actors/) |
| Hugging Face | [Sample CSV on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/samples/rightmove-listings.csv) |
| Hugging Face | [Product documentation on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/products/rightmove-com.md) |
| Web page | [https://kaneliu120.github.io/datasets/rightmove-com/](https://kaneliu120.github.io/datasets/rightmove-com/) |

MCP endpoint for this source: `https://ai.opendata.best/s/rightmove-com/mcp` · all sources: `https://ai.opendata.best/mcp` (MCP clients only).

x402 pay-per-call endpoint: `https://x402.opendata.best/s/rightmove-com/v1/search` (402 quote, USDC on Base).

## Overview

You get a file with one row per residential listing, read from public Rightmove pages for your chosen UK town, area or postcode district.

You can compare displayed prices, bedroom and bathroom counts and home types. Addresses and map positions help you place each home. Photos, floor plans and property descriptions help you review the listing, with ownership and local tax details when available. Listing links let you return to Rightmove. Any published agency phone is a public branch office number.

Coverage includes England, Scotland and Wales.

### What the file contains

- **Home and location.** You can compare home types, bedroom and bathroom counts, addresses and map positions.
- **Prices and property details.** You get the main displayed price and sale or rental status, with available floor sizes, ownership and local tax details.
- **Photos and listing links.** You can review photos, floor plans, descriptions and nearby stations, then open the original listings.
- **Public agency contacts.** You get published agency branch office phone numbers when available.

### What does Rightmove Scraper do?

Rightmove Scraper collects data from `rightmove.co.uk`. Each row represents one entity (`rowType`): `listing` (property for sale or to rent), `sold_listing` (sold property), or `agent` (estate agent branch).

- **Location & URL search:** enter a UK place in `location` with `channel` (`BUY` or `RENT`), or pass search/property URLs in `startUrls`.
- **Sold prices:** pass postcodes, outcodes, places or `/house-prices/` URLs in `soldSearches` with optional filters (`soldPropertyType`, `soldTenure`, `soldSortBy`, `soldSortOrder`) and `includeSoldDetails`.
- **Estate agents:** pass branch URLs or numeric branch IDs in `agentUrls`.
- **Incremental mode:** with `incremental: true`, unchanged rows from earlier runs are skipped and not billed.

Only `searchCategory: "residential"` is supported for listing searches.

### What data can you extract from Rightmove?

#### Property listing rows

Available fields depend on the source listing; detail fields require `scrapeDetails: true`.

| Field | Description | Example |
| --- | --- | --- |
| `rowType` | Entity type (`listing`, `sold_listing`, `agent`). | `listing` |
| `id` | Rightmove listing ID. | `123456789` |
| `url` | Property page URL. | `https://www.rightmove.co.uk/properties/123456789` |
| `channel` | `BUY` or `RENT`. | `BUY` |
| `searchCategory` | Search category (`residential`). | `residential` |
| `displayAddress` | Display address. | `Example Street, Example Town` |
| `primaryPrice` | Formatted display price. | `£1,500 pcm` |
| `priceAmount` | Numeric price amount. | `1500` |
| `priceFrequency` | Rental interval (`monthly`, `weekly`). | `monthly` |
| `bedrooms` | Bedroom count. | `2` |
| `bathrooms` | Bathroom count. | `1` |
| `propertySubType` | Property sub-type. | `Flat` |
| `tenure` | Sale tenure. | `Freehold` |
| `summary` | Short search description. | `Two-bedroom flat` |
| `description` | Full property description. | `Example listing description` |
| `keyFeatures` | Feature list (up to 50). | `["Garden"]` |
| `mainImage` | Main photo URL. | `https://example.com/photo.jpg` |
| `images` | Photo URLs (up to 50). | `["https://example.com/photo.jpg"]` |
| `floorplans` | Floorplan entries when supplied. | Source entries |
| `stations` | Nearby stations when supplied. | Source entries |
| `lettingsInfo` | Rental terms object. | Source object |
| `salesInfo` | Sale details object. | Source object |
| `org` | Agency details. | `{"name": "Example Estate Agents"}` |
| `phones` | Published agency phone numbers. | `[{"value": "+44 20 7946 0001", "type": "landline"}]` |
| `emails` | Published emails (empty when gated). | `[]` |
| `address` | Structured address object. | `{"full": "Example Street, Example Town"}` |
| `geo` | Latitude and longitude. | `{"lat": 55.95, "lng": -3.19}` |
| `web` | Profile URL and socials list. | `{"website": null, "socials": []}` |
| `leadAbsences` | Explanations for gated/missing contacts. | `["emails:gated"]` |
| `scrapedAt` | Collection timestamp (UTC). | `2026-10-24T09:00:00+00:00` |

#### Sold-price rows

Rows with `rowType: "sold_listing"` come from `soldSearches` and share `id`, `url`, `displayAddress`, `bedrooms`, `tenure`, `phones`, `org` and `scrapedAt`.

| Field | Description | Example |
| --- | --- | --- |
| `soldPrice` | Latest sale price. | `£450,000` |
| `soldDate` | Latest deed date. | `14 Mar 2025` |
| `propertyType` | Property type. | `Terraced` |
| `postcode` | Postal code. | `SW11 1AA` |
| `transactions` | Past deed history (up to 50) when `includeSoldDetails` is true. | Source entries |
| `transactionCount` | Total recorded sales. | `3` |
| `encryptedUprn` | Source property reference. | `example-reference` |

#### Estate agent rows

Rows with `rowType: "agent"` come from `agentUrls`, one row per branch.

| Field | Description | Example |
| --- | --- | --- |
| `branchId` | Numeric branch ID. | `12345` |
| `branchName` | Branch location name. | `Example Town` |
| `branchDisplayName` | Display branch name. | `Example Estates, Example Town` |
| `brandTradingName` | Agency brand. | `Example Estates` |
| `telephones` | Sales, lettings and switchboard phones. | `{"sales": "+44 20 7946 0001"}` |
| `salesPropertiesCount` | Active sale listings count. | `24` |
| `lettingsPropertiesCount` | Active rental listings count. | `11` |

### How to scrape Rightmove

1. Open Rightmove Scraper in Apify Console.
2. Fill any target (`location`, `startUrls`, `soldSearches`, or `agentUrls`) and set `maxItems` (`3` for a small test). Empty JSON `{}` runs a billed Edinburgh example with up to 3 rows.
3. Click **Start** and download rows or inspect `RUN_SUMMARY` / `INPUT_REPORT` in the default key-value store.

- **Search URLs (`startUrls`):** supply plain URL strings containing `locationIdentifier` (or `/properties/<id>` for direct listings). `startUrls` take precedence over `location`; set `channel` explicitly for rentals.
- **Sold prices (`soldSearches`):** supply postcodes, outcodes (`SW11`), place names, `REGION^...` identifiers or `/house-prices/` URLs.
- **Agents (`agentUrls`):** supply branch profile URLs or numeric branch IDs.
- **Incremental runs:** set `incremental: true` to store content hashes in `incrementalStoreName` (`rightmove-incremental-state` by default). Unchanged rows are skipped without charge; when zero rows changed, the run finishes **SUCCEEDED** with `RUN_SUMMARY.emptyReason: "NO_CHANGES"`.

### What you can do with it

- Filter by bedroom count to compare similarly sized homes.
- Compare displayed prices within the same town.
- Sort by bathroom count to review homes with more bathrooms.

### Why use this Rightmove scraper?

- **Pay for delivered rows.** Detail enrichment is merged into the listing row.
- **Keep delivered results.** Short-timeout runs deliver collected rows and write a resume cursor.
- **No fabricated contacts.** Unavailable fields remain empty rather than guessed.
- **Incremental change monitoring.** Re-runs with `incremental: true` skip unchanged rows without charge.
- **Three entity types, one output.** Listings, sold prices and estate agent branches share one dataset.

## 中文说明

每条是按“英国城镇、区域或邮编片区”查询的一套 Rightmove 公开住宅房源。选择“出售或出租”和“排序方式”，按页面显示的价格、大小和位置比较住房。

你会得到一份文件，每条是一套住宅房源，来自所选英国城镇、区域或邮编片区的 Rightmove 公开页面。

你可以比较页面显示的价格、卧室数、卫生间数和住房类型，通过地址和地图位置定位住房。照片、户型图和房产介绍方便了解房源，可获取时还会包含产权及地方税信息。房源链接方便你返回 Rightmove。任何已公布的中介电话都是分店的公开办公号码。

覆盖范围包括英格兰、苏格兰和威尔士。

- **住房与位置**：可比较住房类型、卧室数、卫生间数、地址和地图位置。
- **价格与房产详情**：包含主要显示价格、出售或出租状态，以及可获取的建筑面积、产权和地方税信息。
- **照片与房源链接**：可查看照片、户型图、介绍和附近车站，再打开原始房源页面。
- **中介公开联系方式**：可获取时会包含已公布的中介分店办公电话号码。

**用法**

- 按卧室数筛选，比较大小相近的住房。
- 比较同一城镇房源的页面显示价格。
- 按卫生间数排序，查看卫生间更多的住房。

**限制**

- 覆盖英格兰、苏格兰和威尔士的住宅房源，不含商业地产或 Zoopla 等其他网站。
- 搜索 Rightmove 对输入地点给出的第一个匹配结果；“排序方式”留空则使用“最新上架”。
- 下载后可筛选卫生间数和住房类型；不含业主和房东私人联系方式，不代发消息，也无需账户。
- 可订购 1 到 100,000 条，预设为 200、1,000 和 5,000 条，但只交付匹配的房源。

## Input parameters

All 21 parameters of the Apify Actor `lentic_clockss/rightmove-property-scraper` (from its input schema).

| Parameter | Title | Type | Default / allowed | What it does |
|---|---|---|---|---|
| `startUrls` | Start URLs | array | — | Rightmove search or property URLs as plain strings in the JSON input editor, not objects with a url key. Search URLs need locationIdentifier; set channel separately, and leave this empty to use location. |
| `location` | Location | string | — | UK place name, such as Edinburgh or Manchester, used when startUrls is empty. Empty JSON input starts a billed example for Edinburgh with up to 3 rows. |
| `soldSearches` | Sold price searches | array | — | Rightmove /house-prices/ URLs or UK postcode/outcode/place strings (e.g. SW11 or REGION^87490) for UK Land Registry sold-price history. |
| `agentUrls` | Estate agent branch URLs | array | — | Rightmove /estate-agents/agent/... URLs or numeric branch IDs to extract agency branch profiles, phone numbers, addresses, and inventory counts. |
| `channel` | Channel | string | default `"BUY"`; one of `BUY`, `RENT` | Use BUY for properties for sale or RENT for rentals. Set this for search URLs as well as location searches; a rental URL does not select RENT automatically. |
| `searchCategory` | Search category | string | default `"residential"`; one of `residential` | Only residential listings are supported; homes is accepted as an alias. Commercial, overseas, student, new-home and retirement searches are not supported. |
| `maxItems` | Max listings per URL or location | integer | default `70`; 1–1050 | Maximum rows for each start URL, or for the location search when URLs are empty; default 70, with larger requests collected in parts of at most 70 rows. The whole run is bounded by your maximum charge; Free-plan users have at most 200 rows per run and 10 total runs. |
| `maxPages` | Max search pages | integer | default `1`; 1–42 | Retained for legacy compatibility: maxItems controls pagination in the current entity-v1 output, and maxPages does not limit pages. Use maxItems to set your per-input row limit. |
| `scrapeDetails` | Scrape detail pages | boolean | default `true` | Add available property details, such as descriptions, photos and tenure, to search rows. Direct property URLs request details regardless of this setting. |
| `sortType` | Sort type | string | default `"6"`; one of `6`, `2`, `1`, `10` | Sort search results by newest listing, highest price, lowest price or oldest listing. Uses the selected sort even when a search URL contains a different sort value. |
| `soldPropertyType` | Sold property type | string | default `""`; one of ``, `DETACHED`, `SEMI_DETACHED`, `TERRACED`, `FLAT` | Optional filter for sold-price searches. |
| `soldTenure` | Sold tenure | string | default `""`; one of ``, `FREEHOLD`, `LEASEHOLD` | Optional tenure filter for sold-price searches. |
| `soldSortBy` | Sold sort field | string | default `""`; one of ``, `DEED_DATE`, `PRICE`, `ADDRESS` | Sort field for sold-price searches. |
| `soldSortOrder` | Sold sort order | string | default `""`; one of ``, `DESC`, `ASC` | Sort direction for sold-price searches. |
| `includeSoldDetails` | Include sold transaction details | boolean | default `true` | Fetch full deed history and delivery-point identifiers from the sold-property detail endpoint for sold results. |
| `includeRawPayloads` | Include raw payloads | boolean | default `false` | Include source records in rawSrp and rawLdp alongside each listing. Lists within raw records are capped at 50 entries, and raw records may be omitted to reduce row size. |
| `requestDelayMillis` | Delay between requests (ms) | integer | default `500`; 0–10000 | Pause between enriched search listings in milliseconds, from 0 to 10000. This is not a limit on how long the run can take. |
| `incremental` | Incremental mode | boolean | default `false` | Skip rows whose business fields match a previous run stored in Key-Value Store so only new or changed rows are delivered and billed. |
| `incrementalStoreName` | Incremental state store name | string | default `""` | Optional named Apify Key-Value Store for incremental state persistence. Leave empty to use the default 'rightmove-incremental-state' store. |
| `workerBaseUrl` | Developer testing URL | string | default `""` | Leave empty. Used only by the developer for testing. |
| `cursor` | Continue from cursor | string | — | Continue a run that stopped at its time limit or was aborted gracefully: paste RUN_SUMMARY.nextCursor from that run and keep the rest of the input the same. A cursor works once and is valid for 6 hours. Usually leave empty. |

### Example input

**Example input**

```json
{
  "location": "Edinburgh",
  "channel": "BUY",
  "maxItems": 3,
  "scrapeDetails": true
}
```

**Example input**

```json
{
  "startUrls": [
    "https://www.rightmove.co.uk/property-to-rent/find.html?locationIdentifier=REGION%5E87490"
  ],
  "channel": "RENT",
  "maxItems": 3
}
```

**Example input**

```json
{
  "startUrls": [
    "https://www.rightmove.co.uk/properties/123456789"
  ],
  "maxItems": 1
}
```

## Output fields

| Field | Type | Title | Description |
|---|---|---|---|
| `rowType` | string |  | listing, sold_listing or agent |
| `id` | string \| number |  |  |
| `url` | string |  |  |
| `source` | string |  |  |
| `sourceLayer` | string |  |  |
| `channel` | string |  |  |
| `searchCategory` | string \| null |  |  |
| `transactionType` | string |  |  |
| `displayAddress` | string \| null |  |  |
| `primaryPrice` | string \| null |  |  |
| `priceAmount` | number \| null |  |  |
| `bedrooms` | number \| null |  |  |
| `bathrooms` | number \| null |  |  |
| `propertySubType` | string \| null |  |  |
| `scrapedAt` | string |  |  |
| `phones` | array \| null |  |  |
| `emails` | array \| null |  |  |
| `address` | object \| null |  |  |
| `geo` | object \| null |  |  |
| `person` | object \| null |  |  |
| `org` | object \| null |  |  |
| `web` | object \| null |  |  |
| `leadSource` | string \| null |  |  |
| `leadReveal` | string \| null |  |  |
| `leadAbsences` | array \| null |  |  |
| `tenure` | string \| null |  |  |
| `misInfo` | object \| null |  |  |
| `listingUpdateReason` | string \| null |  |  |
| `contactMethod` | string \| null |  |  |
| `monthlyRent` | number \| string \| null |  |  |
| `priceQualifier` | string \| null |  |  |
| `photoCount` | number \| null |  |  |
| `floorplanCount` | number \| null |  |  |
| `development` | boolean \| null |  |  |
| `distance` | number \| null |  |  |
| `sortDate` | number \| string \| null |  |  |
| `onlineViewing` | boolean \| null |  |  |
| `buildToRent` | boolean \| null |  |  |
| `photoLargeThumbnailUrl` | string \| null |  |  |
| `description` | string \| null |  |  |
| `floorplans` | array \| object \| null |  |  |
| `stations` | array \| object \| null |  |  |
| `epcs` | array \| object \| null |  |  |
| `listingHistory` | object \| array \| null |  |  |
| `photoThumbnails` | array \| null |  |  |
| `listingUpdate` | object \| string \| null |  |  |
| `status` | string \| null |  |  |
| `soldPrice` | number \| string \| null |  |  |
| `soldDate` | string \| null |  |  |
| `propertyType` | string \| null |  |  |
| `postcode` | string \| null |  |  |
| `encryptedUprn` | string \| null |  |  |
| `transactions` | array \| null |  |  |
| `transactionCount` | number \| null |  |  |
| `addressDetails` | object \| null |  |  |
| `branchId` | string \| null |  |  |
| `branchName` | string \| null |  |  |
| `branchDisplayName` | string \| null |  |  |
| `brandTradingName` | string \| null |  |  |
| `branchPostcode` | string \| null |  |  |
| `branchSummary` | string \| null |  |  |
| `telephones` | object \| array \| null |  |  |
| `salesPropertiesCount` | number \| null |  |  |
| `lettingsPropertiesCount` | number \| null |  |  |
| `latitude` | number \| null |  |  |
| `longitude` | number \| null |  |  |

## Sample preview

All 3 rows of the free sample, one column per line; personal contact columns removed and emails masked. [Full sample CSV](https://shop.opendata.best/samples/rightmove-listings.csv)

| Column | Row 1 | Row 2 | Row 3 |
|---|---|---|---|
| `rowType` | listing | listing | listing |
| `id` | 89365266 | 170058401 | 170058353 |
| `listingId` | 89365266 | 170058401 | 170058353 |
| `url` | https://www.rightmove.co.uk/properties/89365266 | https://www.rightmove.co.uk/properties/170058401 | https://www.rightmove.co.uk/properties/170058353 |
| `listingUrl` | https://www.rightmove.co.uk/properties/89365266 | https://www.rightmove.co.uk/properties/170058401 | https://www.rightmove.co.uk/properties/170058353 |
| `source` | rightmove | rightmove | rightmove |
| `sourceLayer` | ldp | ldp | ldp |
| `authority` | rightmove.co.uk | rightmove.co.uk | rightmove.co.uk |
| `country` | United Kingdom | United Kingdom | United Kingdom |
| `name` | Wood Street, Manchester, Greater Manchester, M3 | Lapwing Lane, West Didsbury, M20 | Lapwing Lane, West Didsbury, M20 |
| `type` | House | Terraced | Terraced |
| `status` | for_sale | for_sale | for_sale |
| `searchCategory` | residential | residential | residential |
| `channel` | BUY | BUY | BUY |
| `transactionType` | BUY | BUY | BUY |
| `displayAddress` | Wood Street, Manchester, Greater Manchester, M3 | Lapwing Lane, West Didsbury, M20 | Lapwing Lane, West Didsbury, M20 |
| `summary` | Freehold, five storey, three bedroom, modern townhouse in the heart of Manchest… | A STRIKING VICTORIAN MANSION TERRACE with a STYLISH INTERIOR, LOCATED WITHIN TH… | POSITIONED ON THE CORNER OF TWO OF WEST DIDSBURY’S MOST SOUGHT-AFTER ROADS, LAP… |
| `propertySubType` | House | Terraced | Terraced |
| `bedrooms` | 3 | 5 | 4 |
| `bathrooms` | 3 | 4 | 5 |
| `priceAmount` | 1187500 | 1150000 | 950000 |
| `priceFrequency` |  |  |  |
| `primaryPrice` | £1,187,500 | £1,150,000 | £950,000 |
| `latitude` | 53.480682 | 53.42665 | 53.42665 |
| `longitude` | -2.249475 | -2.23929 | -2.23929 |
| `mainImage` | https://media.rightmove.co.uk/dir/property-photo/535698c6e/89365266/535698c6ee2… | https://media.rightmove.co.uk/dir/property-photo/653c357e5/170058401/653c357e59… | https://media.rightmove.co.uk/dir/property-photo/2e917303b/170058353/2e917303b8… |
| `keyFeatures` | ["Unique freehold home in the city","Exceptional townhouse","Central Spinningfi… | [] | [] |
| `monthlyRent` |  |  |  |
| `priceQualifier` | Guide Price |  |  |
| `photoCount` | 28 | 25 | 22 |
| `floorplanCount` | 1 | 1 | 1 |
| `development` | false | false | false |
| `distance` |  |  |  |
| `listingUpdateReason` | Reduced on 06/08/2026 | Reduced on 19/08/2026 | Reduced on 18/08/2026 |
| `sortDate` | 1786018941000 | 1787103766000 | 1787064397000 |
| `onlineViewing` | false | false | false |
| `buildToRent` | false | false | false |
| `photoLargeThumbnailUrl` | https://media.rightmove.co.uk/dir/property-photo/535698c6e/89365266/535698c6ee2… | https://media.rightmove.co.uk/dir/property-photo/653c357e5/170058401/653c357e59… | https://media.rightmove.co.uk/dir/property-photo/2e917303b/170058353/2e917303b8… |
| `customer` | {"branchId":201614,"brandTradingName":"Savills","branchDisplayName":"Manchester… | {"branchId":7572,"brandTradingName":"Philip James Kennedy","branchDisplayName":… | {"branchId":7572,"brandTradingName":"Philip James Kennedy","branchDisplayName":… |
| `sourceSearchUrl` | https://api.rightmove.co.uk/api/property-listing?locationIdentifier=REGION%5E90… | https://api.rightmove.co.uk/api/property-listing?locationIdentifier=REGION%5E90… | https://api.rightmove.co.uk/api/property-listing?locationIdentifier=REGION%5E90… |
| `scrapedAt` | 2026-11-27T01:13:37.382420+00:00 | 2026-11-27T01:13:38.580252+00:00 | 2026-11-27T01:13:39.794956+00:00 |
| `updateDate` | 1791593205000 | 1794053116000 | 1794357765000 |
| `transactionTypeId` | 1 | 1 | 1 |
| `hasVideoContent` | false | false | true |
| `featuredProperty` | false | false | false |
| `premiumDisplay` | false | true | true |
| `keywords` | [] | [] | [] |
| `photoThumbnailUrl` | https://media.rightmove.co.uk/dir/property-photo/535698c6e/89365266/535698c6ee2… | https://media.rightmove.co.uk/dir/property-photo/653c357e5/170058401/653c357e59… | https://media.rightmove.co.uk/dir/property-photo/2e917303b/170058353/2e917303b8… |
| `photoThumbnails` | ["https://media.rightmove.co.uk/dir/property-photo/535698c6e/89365266/535698c6e… | ["https://media.rightmove.co.uk/dir/property-photo/653c357e5/170058401/653c357e… | ["https://media.rightmove.co.uk/dir/property-photo/2e917303b/170058353/2e917303… |
| `address` | {"street":"Wood Street","unit":null,"locality":null,"region":null,"postalCode":… | {"street":"Lapwing Lane","unit":null,"locality":null,"region":null,"postalCode"… | {"street":"Lapwing Lane","unit":null,"locality":null,"region":null,"postalCode"… |
| `geo` | {"lat":53.480682,"lng":-2.249475} | {"lat":53.42665,"lng":-2.23929} | {"lat":53.42665,"lng":-2.23929} |
| `org` | {"name":"Savills","id":201614,"displayName":"Savills, Manchester","brandName":"… | {"name":"Philip James Kennedy","id":7572,"displayName":"Philip James Kennedy, D… | {"name":"Philip James Kennedy","id":7572,"displayName":"Philip James Kennedy, D… |
| `web` | {"website":null,"socials":[]} | {"website":null,"socials":[]} | {"website":null,"socials":[]} |
| `leadSource` | detail | detail | detail |
| `leadReveal` | visible | visible | visible |
| `leadAbsences` | ["emails:gated","person:not_verified","social:not_verified"] | ["emails:gated","person:not_verified","social:not_verified"] | ["emails:gated","person:not_verified","social:not_verified"] |
| `description` | Freehold, five storey, three bedroom, modern townhouse in the heart of Manchest… | A STRIKING VICTORIAN MANSION TERRACE with a STYLISH INTERIOR, LOCATED WITHIN TH… | POSITIONED ON THE CORNER OF TWO OF WEST DIDSBURY’S MOST SOUGHT-AFTER ROADS, LAP… |
| `images` | ["https://media.rightmove.co.uk/dir/property-photo/535698c6e/89365266/535698c6e… | ["https://media.rightmove.co.uk/dir/property-photo/653c357e5/170058401/653c357e… | ["https://media.rightmove.co.uk/dir/property-photo/2e917303b/170058353/2e917303… |
| `tenure` | FREEHOLD | FREEHOLD | FREEHOLD |
| `salesInfo` | {"tenureType":"FREEHOLD","tenureDisplayType":"Freehold","groundRent":null,"annu… | {"tenureType":"FREEHOLD","tenureDisplayType":"Freehold","groundRent":null,"annu… | {"tenureType":"FREEHOLD","tenureDisplayType":"Freehold","groundRent":null,"annu… |
| `epcs` | [{"url":"https://media.rightmove.co.uk/property-epc/80472a7e8/89365266/80472a7e… | [{"url":"https://media.rightmove.co.uk/property-epc/988163e39/170058401/988163e… | [{"url":"https://media.rightmove.co.uk/property-epc/b205bea6c/170058353/b205bea… |
| `floorplans` | [{"url":"https://media.rightmove.co.uk/property-floorplan/102f71cfc/89365266/10… | [{"url":"https://media.rightmove.co.uk/property-floorplan/7661484df/170058401/7… | [{"url":"https://media.rightmove.co.uk/property-floorplan/cc8431113/170058353/c… |
| `stations` | [{"station":"Manchester Deansgate-Castlefield Tram Stop","distance":0.2,"type":… | [{"station":"West Didsbury Tram Stop","distance":0.2,"type":"3"},{"station":"Bu… | [{"station":"West Didsbury Tram Stop","distance":0.2,"type":"3"},{"station":"Bu… |
| `misInfo` | {"propertyId":89365266,"branchId":201614,"offerAdvertStampTypeId":null,"brandPl… | {"propertyId":170058401,"branchId":7572,"offerAdvertStampTypeId":null,"brandPlu… | {"propertyId":170058353,"branchId":7572,"offerAdvertStampTypeId":null,"brandPlu… |
| `contactMethod` | EMAIL | EMAIL | EMAIL |
| `secondaryPrice` | Guide price |  |  |
| `size` | {"primary":"1,442 sq ft","secondary":"134 sq m"} | {"primary":"2,918 sq ft","secondary":"271 sq m"} | {"primary":"2,262 sq ft","secondary":"210 sq m"} |
| `localPropertyTax` | {"type":"COUNCIL_TAX","status":null,"value":"E"} | {"type":"COUNCIL_TAX","status":null,"value":"TBC"} | {"type":"COUNCIL_TAX","status":null,"value":"TBC"} |
| `features` | {"electricity":[{"alias":"ask","displayText":"Ask agent"}],"broadband":[{"alias… | {"electricity":[{"alias":"ask","displayText":"Ask agent"}],"broadband":[{"alias… | {"electricity":[{"alias":"ask","displayText":"Ask agent"}],"broadband":[{"alias… |
| `brochure` | {"title":"Manchester","showBrochureLead":false,"brochures":[{"url":"https://sea… | {"title":"Didsbury","showBrochureLead":false,"brochures":[]} | {"title":"Didsbury","showBrochureLead":false,"brochures":[]} |
| `soldPricesUrl` | https://www.rightmove.co.uk/house-prices/m3-3ef.html | https://www.rightmove.co.uk/house-prices/m20-2ns.html | https://www.rightmove.co.uk/house-prices/m20-2ns.html |
| `marketInfoUrl` | https://www.rightmove.co.uk/house-prices/m3-3ef.html | https://www.rightmove.co.uk/house-prices/m20-2ns.html | https://www.rightmove.co.uk/house-prices/m20-2ns.html |
| `schoolCheckerUrl` | https://www.rightmove.co.uk/properties/apps/89365266/schools | https://www.rightmove.co.uk/properties/apps/170058401/schools | https://www.rightmove.co.uk/properties/apps/170058353/schools |
| `showBroadband` | true | true | true |
| `propertyDisclaimer` | <b>Disclaimer</b> - Property reference MNS240234. The information displayed abo… | <b>Disclaimer</b> - Property reference DIS250591. The information displayed abo… | <b>Disclaimer</b> - Property reference DIS250590. The information displayed abo… |
| `propertyPhrase` | 3 bedroom house | 5 bedroom terraced house | 4 bedroom terraced house |
| `postcode` | M3 3EF | M20 2NS | M20 2NS |
| `locationPinType` | ACCURATE_POINT | ACCURATE_POINT | ACCURATE_POINT |
| `mapPreviewUrl` | https://media.rightmove.co.uk/map/_generate?width=768&height=347&zoomLevel=15&l… | https://media.rightmove.co.uk/map/_generate?width=768&height=347&zoomLevel=15&l… | https://media.rightmove.co.uk/map/_generate?width=768&height=347&zoomLevel=15&l… |
| `streetView` | {"latitude":53.480682,"longitude":-2.249475,"heading":null,"pitch":null,"zoom":… | {"latitude":53.42665,"longitude":-2.23929,"heading":null,"pitch":null,"zoom":nu… | {"latitude":53.42665,"longitude":-2.23929,"heading":null,"pitch":null,"zoom":nu… |
| `tenureDisplayType` | Freehold | Freehold | Freehold |
| `addressCheck` | {"status":"ok","precision":"street","countryCode":"GB","distanceKm":0,"referenc… | {"status":"ok","precision":"street","countryCode":"GB","distanceKm":0.04,"refer… | {"status":"ok","precision":"street","countryCode":"GB","distanceKm":0.04,"refer… |
| `premiumDisplayStickerName` |  | High Specification | High Specification |
| `virtualTours` |  |  | [{"uri":"NINUChG1i6U","type":"youtube"},{"uri":"TzwvfVZW7qk","type":"youtube"}] |

Agency phones are public branch numbers, hidden in the sample; homeowner and landlord contacts are excluded.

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
Use the OpenData MCP server to collect Rightmove UK Listings data. Request: UK town, area or postcode district: Manchester; For sale or to rent: For sale. Return up to 20 rows (one row per entity) as a table with these columns: id, listingId, url, listingUrl, source, sourceLayer, authority, country, name, type. Tell me how many rows were delivered and what they cost before showing them.
```

**Prompt to analyse the CSV**

```text
I attached a CSV export of Rightmove UK Listings (84 columns, one row per entity). Filter by bedroom count to compare similarly sized homes. Compare displayed prices within the same town. Sort by bathroom count to review homes with more bathrooms. Use only the values in the file and point out empty columns instead of guessing. Note: Agency phones are public branch numbers, hidden in the sample; homeowner and landlord contacts are excluded.
```

## n8n, Clay and Make

All three run `lentic_clockss/rightmove-property-scraper` with your Apify token; cap spending with `maxTotalChargeUsd`.

**Apify API**

```bash
curl -X POST "https://api.apify.com/v2/acts/lentic_clockss~rightmove-property-scraper/run-sync-get-dataset-items?maxTotalChargeUsd=1" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"location": "Edinburgh", "channel": "BUY", "maxItems": 3, "scrapeDetails": true}'
```

**n8n**: Apify node ([integration docs](https://docs.apify.com/platform/integrations/n8n)) → *Run an Actor and get dataset* → Actor `lentic_clockss/rightmove-property-scraper` → paste the example input. Or the [n8n-nodes-opendata-actors](https://github.com/kaneliu120/n8n-nodes-opendata-actors) community node with *Max Total Charge (USD)* (`maxTotalChargeUsd`, default $1).

**Clay**: *Run Apify Actor* ([Clay × Apify](https://www.clay.com/integrations/data-provider/apify)); replace the `{{…}}` placeholder with a column reference.

```json
{
  "actorId": "lentic_clockss/rightmove-property-scraper",
  "input": {
    "location": "Edinburgh",
    "channel": "BUY",
    "maxItems": 3,
    "scrapeDetails": true,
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

### How much does it cost to scrape Rightmove?

Pay-per-event pricing charges $0.005 per GB of memory at start (minimum one event; $0.005 at 512 MB), plus per-row charges including platform usage:

| Apify plan | Start (512 MB) | Per row | Per 1,000 rows |
| --- | --- | --- | --- |
| Free | $0.005 | $0.0030 | $3.00 |
| Starter | $0.005 | $0.0030 | $3.00 |
| Scale | $0.005 | $0.0026 | $2.60 |
| Business | $0.005 | $0.0022 | $2.20 |
| Platinum | $0.005 | $0.0020 | $2.00 |
| Diamond | $0.005 | $0.0016 | $1.60 |

- `maxItems` caps each URL, sold search or branch (default 70; requests above 70 run in chunks). Free-plan runs cap at 200 rows per run and 10 runs total (with **$5.00** monthly credit, about **1,666 rows** at $0.003/row); paid plans remove the run cap.
- Set `maxTotalChargeUsd` in run options to cap total spend. Empty results and skipped incremental rows incur zero row charges (start charge still applies). Example: 15 rows at 512 MB on Free cost `15 × $0.003 + $0.005 = $0.050`.

### Limitations

- Coverage is residential listings in England, Scotland and Wales, not commercial property or other portals such as Zoopla.
- The first Rightmove place matching your entry is searched; an empty Order of results uses Newest listed.
- Filter bathrooms and home types after download; private homeowner and landlord contacts are excluded, no messages are sent and no account is needed.
- You can order 1 to 100,000 rows, with 200, 1,000 and 5,000 as presets, but only matching listings are delivered.

- Only residential sale/rent searches, `soldSearches` (UK Land Registry sold prices, which can lag recent completions) and `agentUrls` branch profiles are supported.
- Search URLs require `locationIdentifier`; pass plain URL strings in string arrays.
- Photos and features are capped at 50 entries; no full-market completeness guarantee or un-graceful abort recovery.

#### Unsupported / Out of scope

The following are not supported by this Actor:

- `student` listings are not supported.
- `commercial` listings are not supported.
- `new_homes` searches are not supported.
- `overseas` listings are not supported.
- `retirement` listings are not supported.
- Listing price-history and valuation endpoints are not supported.
- Personal agent email addresses that are not published, and contact form submission, are not supported.

## FAQ

**What information is in the Rightmove listings file?**

Each row describes a home, with its address, property type, sale or rental status and main displayed price. You can compare bedroom and bathroom counts, then review photos and listing links. Homeowner and landlord contacts are not collected. Any agency phone is the public branch office number. The sample on this page shows the exact column names.

**How do I order Rightmove listings for a postcode like SW1A?**

Enter a UK postcode or town name, for example SW1A or Manchester, and the category: for sale or to rent. The form also lets you pick an order of results, such as Newest listed or Lowest price. Bathrooms and property sub-type are columns in the file, so you can filter them after download.

**Does the Rightmove file cover Scotland and Wales?**

Yes. Any town or postcode searchable on the Rightmove UK website can be ordered, across England, Scotland and Wales. Listings from other UK portals are not included. You can order any whole number of rows from 1 to 100,000, with 200, 1,000 and 5,000 as presets; if fewer listings match your postcode, only those are delivered.

**Can I compare Manchester rentals by bedrooms from Rightmove?**

Yes. Order Manchester with To rent and the number of rows you need. You can compare displayed rents for homes with the same bedroom count, check their bathroom counts and home types, and open listing links for details. A for-sale list for the SW1A postcode, say 50 rows, is ordered the same way.

**When will my Rightmove CSV be ready to download?**

Rightmove listings for your postcode or town are collected after you pay. Most orders arrive within 24–48 hours of payment and all within 72 hours; the CSV is downloaded from the order page. If the postcode has fewer for-sale or to-rent homes than the rows you paid for, the amount for the missing rows is credited to your account balance automatically.

**Is it legal to scrape Rightmove?**

Public availability does not remove legal obligations; ensure compliance with Rightmove's terms and data-protection rules for any personal data.

**Why did my run end as ABORTED?**

Timeout stops now finish as SUCCEEDED with partial results and nextCursor . ABORTED means the run was stopped externally; use Abort gracefully to retain collected rows and receive a cursor.

**Can I collect sale, rental, sold-price and agent data?**

Yes. Use channel ( BUY or RENT ) for listings, soldSearches for UK Land Registry sold prices (up to 200 rows per run), and agentUrls for branch profiles.

**How does incremental mode decide what changed?**

Each delivered row is hashed over stable content fields without timestamps or raw source payloads into incrementalStoreName . Unchanged rows are skipped without charge.

**Why are some fields empty?**

Unavailable source fields and gated agent emails remain empty rather than guessed. Enable scrapeDetails (listings) or includeSoldDetails (sold rows) for detail fields.

**Why did Free-plan access stop or cap at 200 rows?**

Free-plan runs cap at 200 rows per run and 10 runs total. Paid Apify plans remove the run cap. maxItems controls pagination; maxPages stays only for compatibility.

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
- [SeLoger France Property Listings | Prices, Rooms & DPE](seloger-com.md)
- [SUUMO Japan Property Listings | Rent & Sale Homes](suumo-com.md)
- [Zillow US Home Listings | Prices, Comps & Zestimates](zillow-com.md)
- [Zonaprop Argentina Listings | Prices, Expensas & Area](zonaprop-com-ar.md)
- [Zoopla UK Property Listings | Sale, Rent & Sold Prices](zoopla-co-uk.md)
- [Zumper US Rental Listings | Rent Ranges, Beds & Phones](zumper-com.md)

_Generated 2026-11-30 from the live shop catalog, the Actor schemas and README, and the channel configs. Every link returned HTTP 200 when generated._
