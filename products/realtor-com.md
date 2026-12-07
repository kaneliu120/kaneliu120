# Realtor.com US Listings | Sale & Rent Prices, Beds & MLS

**Realtor.com 美国房源｜租售价格、卧室与 MLS**

Real estate / 房产 · Source: realtor.com · Full web page: [https://kaneliu120.github.io/datasets/realtor-com/](https://kaneliu120.github.io/datasets/realtor-com/)

This page sells Realtor.com listings, for sale or for rent, in a spreadsheet: one row per US residential listing in the city or ZIP code you enter.

| | |
|---|---|
| Coverage | US Realtor.com homes for sale, rent and recently sold properties by city, ZIP or listing URLs, one row per entity. |
| Collection modes | Search a location, Collect specific listings |
| Row contract | 1 row = 1 entity. Enter a US city and state, neighborhood or ZIP code and choose For sale, For rent or both. |
| Output fields | 86 documented; free sample has 73 columns, collected 2026-11-26 |
| Order size | 1–70,000 rows per shop order (default 200) |

## Where to get it

| Channel | Link |
|---|---|
| OpenData Shop | [Order as CSV or Excel (English product page)](https://shop.opendata.best/products/realtor-listings) |
| OpenData Shop | [中文商品页](https://shop.opendata.best/products/realtor-listings?lang=zh) |
| Free sample | [Online sample preview](https://shop.opendata.best/samples/realtor-listings) |
| Free sample | [Download the sample CSV (no login)](https://shop.opendata.best/samples/realtor-listings.csv) |
| Claude | [Connect Claude to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-claude) |
| Gemini | [Connect Gemini CLI to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-gemini) |
| MCP gateway | [OpenAPI description of this source's MCP tool](https://ai.opendata.best/s/realtor-com/openapi.json) |
| Apify Store | [Apify Actor realtor-com-scraper](https://apify.com/lentic_clockss/realtor-com-scraper) |
| x402 (USDC on Base) | [OpenAPI description, pay per row without an account](https://x402.opendata.best/s/realtor-com/openapi.json) |
| RapidAPI | [RapidAPI listing (Global Real Estate Data team)](https://rapidapi.com/opendata-best-global-real-estate-data/api/realtor-com-us-homes-sale-and-rent) |
| APIHub.io gateway | [OpenAPI 3.0 description of the APIHub.io gateway](https://ah-realtor-com.opendata.best/s/realtor-com/openapi.json) |
| n8n | [n8n-nodes-opendata-actors (OpenData Catalog node, source realtor-com)](https://www.npmjs.com/package/n8n-nodes-opendata-actors) |
| Wiki | [Encyclopedia article for this Actor / Worker](https://kaneliu120.github.io/wiki/actors/realtor-com/) |
| Wiki | [Directory of all public Apify Actors and Workers](https://kaneliu120.github.io/wiki/apify-actors/) |
| Hugging Face | [Sample CSV on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/samples/realtor-listings.csv) |
| Hugging Face | [Product documentation on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/products/realtor-com.md) |
| Web page | [https://kaneliu120.github.io/datasets/realtor-com/](https://kaneliu120.github.io/datasets/realtor-com/) |

MCP endpoint for this source: `https://ai.opendata.best/s/realtor-com/mcp` · all sources: `https://ai.opendata.best/mcp` (MCP clients only).

x402 pay-per-call endpoint: `https://x402.opendata.best/s/realtor-com/v1/search` (402 quote, USDC on Base).

## Overview

You get a file with one row per residential listing, read from public Realtor.com search and listing pages for your chosen US location.

You can compare asking prices, room counts, floor and lot sizes and the year built. Addresses, map positions, photos and links help you review homes. Listing dates and price history add context. Price ranges and days listed appear when the site shows them and can be empty. Sale listings may add association fees and open-house details; rentals may add pet rules, floor plans and fees. Published agent and office contacts may also be included.

The file covers United States residential properties for sale or rent.

### What the file contains

- **Home and neighborhood.** You can compare home types, addresses, map positions and room counts to find properties in your chosen area.
- **Prices and home size.** You get asking prices, floor and lot sizes and the year built, while price ranges and days listed can be empty.
- **Photos and listing history.** You can review photos, descriptions, listing dates and price history, with links back to the properties.
- **Sale and rental details.** Sale listings may add association fees and open-house details, while rentals may add pet rules, floor plans and required fees.
- **Agent and office contacts.** You get agent and office names, phones and emails when published.

### What does Realtor.com Scraper do?

Realtor.com Scraper collects residential property listings from Realtor.com in the United States. Each dataset row represents a listing, not an individual photo or contact. Use the rows to compare prices, review rentals and recent sales, or update a property spreadsheet.

- **Location search:** enter `location` as a US city and state or ZIP.
- **Listing selection:** choose `sale`, `rent`, `sold`, or `both` with `listingType`.
- **Specific properties:** fill `detailUrls` to collect known listings instead of searching a location.
- **Details:** `enrichDetails` is on by default for search results. It adds available detail-page information to the same row; it does not create separately billed add-on rows.

### What data can you extract from Realtor.com?

Sale, rental, and sold rows share one structure. Available fields vary by listing; a field being supported does not mean every property supplies it.

| Field | Description | Example |
| --- | --- | --- |
| `propertyId` | Property identifier | `1234567890` |
| `listingId` | Listing identifier | `1234567891` |
| `name` | Community name or street line; otherwise empty | `Example Apartments` |
| `listingType` | Sale, rental, or sold row | `sale` |
| `status` | Source listing status | `for_sale` |
| `propertyType` | Source property category; also returned as `type` | `single_family` |
| `street` | Plain street line | `123 Example St` |
| `address` | Structured street, unit, city, state, ZIP, and country | `{"locality":"Austin","region":"TX"}` |
| `city` | Property city | `Austin` |
| `state` | State code | `TX` |
| `zipCode` | ZIP code | `78701` |
| `listPrice` | Asking price in USD, when supplied | `450000` |
| `listPriceMin` | Lower rental price in USD, when supplied | `1500` |
| `listPriceMax` | Upper rental price in USD, when supplied | `2200` |
| `lastSoldPrice` | Most recent sale price in USD, when supplied | `415000` |
| `lastSoldDate` | Date of the most recent sale, when supplied | `2026-09-30` |
| `beds` | Bedroom count | `3` |
| `baths` | Bathroom count, including fractions | `2.5` |
| `sqft` | Interior floor area in square feet | `1800` |
| `geo` | Latitude and longitude; empty if either is missing | `{"lat":30.27,"lng":-97.74}` |
| `listingUrl` | Link to the listing | `https://www.realtor.com/realestateandhomes-detail/...` |
| `photos` | Available photo objects, capped at 50 | `[{"href":"https://example.com/photo.jpg"}]` |
| `authority` | MLS or listing source name | `Example MLS` |
| `daysOnMls` | Days listed, when supplied | `12` |
| `phones` | Available advertiser or office phone numbers | `[{"value":"+1 555 0100","type":null}]` |
| `emails` | Available contact emails; may be a platform mailbox | `[{"value":"name@example.com","type":null}]` |
| `person` | Agent, advertiser, or platform name and role | `{"name":"Jane Doe","role":"listing_agent"}` |
| `org` | Property agency or broker information | `{"name":"Example Realty","id":null}` |
| `hoa` | Available homeowners association information | `null` |
| `petPolicy` | Available rental pet policy | `null` |
| `floorplans` | Available rental floorplan information, capped at 50 | `null` |
| `details` | Feature groups with `category` and `text` | `[{"category":"Interior Features","text":["Fireplace"]}]` |
| `specials` | Current offers with `description` and dates | `[{"description":"One month free"}]` |
| `scrapedAt` | Collection timestamp | `2026-10-24T08:00:00Z` |

Other supported fields include `monthlyFees`, `oneTimeFees`, `propertyHistory`, and `taxHistory`. Check `detailAttempted`, `detailSucceeded`, and `detailErrorCode` to distinguish a successful detail lookup from a search-only row. `leadSource` is `detail` after successful detail collection and `search` for search-only or fallback rows.

`address.unit` means an apartment or suite, not the house number. Rental rows can contain ranges such as `bedsMin` and `bedsMax`; they should not be read as a single available apartment. Photos and floorplans are attributes of the listing row.

### How to scrape Realtor.com

1. Open Realtor.com Scraper in Apify Console.
2. Enter a `location`, such as `Austin, TX`, or paste listing links into `detailUrls`.
3. Set `maxResults` to a small number such as `3` for the first run.
4. Click **Start** and wait for the run to finish.
5. Open the dataset and download the rows, or read them through the API.

Empty input starts an example `sale` search for `Austin, TX` with 3 rows at normal event prices. Supplying a target selects the collection path automatically; there is no `mode` field.

#### Search a location

Use one US city and state, or one ZIP, in `location`. Choose `sale`, `rent`, `sold` (recently sold homes), or `both` for sale and rent in one allowance. The limit is not doubled for `both`, which excludes `sold`.

#### Collect specific listings

Put one or more listing-page URLs in `detailUrls`. These take precedence over `location`; the Actor skips location search. Each URL must contain a property identifier ending like `_M12345-67890`. Copy actual listing links from Realtor.com: a search-page URL is not a detail URL. Detail URLs fetch the property directly even when `enrichDetails` is `false`.

### What you can do with it

- Sort by asking price to compare homes in your chosen area.
- Filter by property type to compare similar homes.
- Compare room counts and floor area alongside asking prices.

### Why use this Realtor.com scraper?

- **Pay for delivered rows.** Row charges apply to dataset rows, not unsuccessful listing attempts; there is also a start fee.
- **Keep delivered results.** A run that reaches its timeout delivers the rows collected so far and gives you a cursor to continue.
- **Inspect missing detail data.** Per-row detail status helps separate missing source information from a failed lookup.
- **Use several known URLs.** Collect multiple supplied properties in one run without searching their cities separately.
- **No proxy setup.** You do not need to set up proxies.

## 中文说明

填写美国城市和州、街区或邮编，选择“出售”“出租”或两者。每条是 Realtor.com 的一套住宅房源，含挂牌价、房间数和建筑面积，方便比较住房。

你会得到一份文件，每条是一套住宅房源，来自所选美国地点的 Realtor.com 公开搜索和房源页面。

你可以比较挂牌价、房间数、建筑及地块面积和建造年份。地址、地图位置、照片和链接方便查看住房，挂牌日期和价格历史提供更多参考。价格区间和挂牌天数仅在网站显示时出现，可能留空。出售房源可能附有业主协会费和开放看房信息，出租房源可能附有宠物规定、户型图和费用。也可能包含公开的经纪人及门店联系方式。

文件覆盖美国出售或出租的住宅房产。

- **住房与街区**：可比较住房类型、地址、地图位置和房间数，查找所选区域的房产。
- **价格与住房大小**：包含挂牌价、建筑及地块面积和建造年份；价格区间和挂牌天数可能留空。
- **照片与挂牌历史**：可查看照片、介绍、挂牌日期和价格历史，并通过链接返回房源页面。
- **出售与出租详情**：出售房源可能附有业主协会费和开放看房信息，出租房源可能附有宠物规定、户型图和必付费用。
- **经纪人与门店联系方式**：包含已公开的经纪人及门店名称、电话和邮箱。

**用法**

- 按挂牌价排序，比较所选区域的住房。
- 按房产类型筛选，比较相似住房。
- 结合挂牌价比较房间数和建筑面积。

**限制**

- 仅覆盖美国住宅房源，不含商业写字楼、零售或工业地产，也不支持已售住房搜索。
- 必须提供地点；不含全国名单、独立经纪人主页或私有 MLS 访问。
- 可订购 1 到 70,000 条，匹配较少则交付较少；同时选择出售和出租时，条数在两者之间分配。
- 价格区间和挂牌天数可能留空；出售和出租附加信息以房源公布的内容为准。

## Input parameters

All 14 parameters of the Apify Actor `lentic_clockss/realtor-com-scraper` (from its input schema).

| Parameter | Title | Type | Default / allowed | What it does |
|---|---|---|---|---|
| `location` | Location | string | — | US city and state or ZIP, e.g. 'Austin, TX' or '78701'. Leave empty when you fill in Detail URLs. |
| `detailUrls` | Detail URLs (optional) | array | — | Realtor.com listing URLs ending with a property identifier such as _M12345-67890; use real listing links, not search pages. Each URL is an input with its own maxResults allowance and takes precedence over location search. |
| `maxResults` | Maximum listings per input | integer | default `70`; 1–200 | Maximum listings for each location or supplied detail URL (1–200; split across sale and rent when listingType is both). The default is 70. The whole run still stops at the free-plan quota or your maximum charge limit. |
| `listingType` | Listing type | string | default `"sale"`; one of `sale`, `rent`, `sold`, `both` | Scrape for-sale listings, rentals, recently sold homes, or both sale and rent. Sold is a separate choice and is not part of both. |
| `propertyTypes` | Property types | array | default `[]` | Optional residential property-type filters (multi-select). Leave empty for all types. Full set: house, condo, townhouse, multi_family, mobile, farm, land, apartment. |
| `propertyType` | Property type (legacy single) | string | default `""`; one of ``, `house`, `condo`, `townhouse`, `multi_family`, `mobile`, `farm`, `land`, `apartment` | Legacy single property-type filter. Prefer propertyTypes. Merged with propertyTypes when both are set. |
| `minPrice` | Min price ($) | integer | 0–… | Optional minimum list price or rent in USD. |
| `maxPrice` | Max price ($) | integer | 0–… | Optional maximum list price or rent in USD. |
| `minBeds` | Min bedrooms | integer | 0–… | Optional minimum number of bedrooms. |
| `minSqft` | Min floor area (sqft) | integer | 0–… | Optional minimum interior floor area in square feet. |
| `enrichDetails` | Enrich details | boolean | default `true` | Add available detail-page information, such as fees, history, photos, and contacts, to search results. Enabled by default; specific listing URLs always fetch details. |
| `includeRaw` | Include raw payload | boolean | default `false` | Attach source property data under raw when enabled; this increases row size. Off by default, with embedded unit data capped at 5. |
| `workerBaseUrl` | Developer testing setting | string | default `""` | Leave empty. Used only by the developer for testing. |
| `cursor` | Continue from cursor | string | — | Continue a run that stopped at its time limit or was aborted gracefully: paste RUN_SUMMARY.nextCursor from that run and keep the rest of the input the same. A cursor works once and is valid for 6 hours. Usually leave empty. |

### Example input

**Example input**

```json
{
  "location": "Austin, TX",
  "listingType": "sale",
  "propertyTypes": [
    "house",
    "condo"
  ],
  "maxPrice": 600000,
  "maxResults": 3
}
```

**Example input**

```json
{
  "location": "78701",
  "listingType": "rent",
  "maxPrice": 2500,
  "maxResults": 3
}
```

**Example input**

```json
{
  "location": "Austin, TX",
  "listingType": "sold",
  "minBeds": 3,
  "minSqft": 1500,
  "maxResults": 3
}
```

## Output fields

| Field | Type | Title | Description |
|---|---|---|---|
| `name` | string \| null |  |  |
| `type` | string \| null |  |  |
| `propertyType` | string \| null |  |  |
| `status` | string \| null |  |  |
| `country` | string |  |  |
| `authority` | string \| null |  |  |
| `listingId` | string |  |  |
| `propertyId` | string |  |  |
| `listingType` | string \| null |  |  |
| `street` | string \| null |  | Plain street line, for example "123 Example St", separate from the structured address object. Used as name when the community name is absent; name is null when both are absent. |
| `address` | object \| null |  | Structured property address with street, unit, locality, region, postalCode, country, and full. The unit is an apartment or suite; the house number stays in street. |
| `city` | string |  |  |
| `state` | string |  |  |
| `zipCode` | string |  |  |
| `listPrice` | integer \| null |  |  |
| `listPriceMin` | integer \| null |  |  |
| `listPriceMax` | integer \| null |  |  |
| `beds` | number \| null |  |  |
| `bedsMin` | number \| null |  |  |
| `bedsMax` | number \| null |  |  |
| `baths` | number \| null |  |  |
| `bathsMin` | number \| null |  |  |
| `bathsMax` | number \| null |  |  |
| `sqft` | integer \| null |  |  |
| `sqftMin` | integer \| null |  |  |
| `sqftMax` | integer \| null |  |  |
| `unitCount` | integer \| null |  |  |
| `lotSqft` | integer \| null |  |  |
| `yearBuilt` | integer \| null |  |  |
| `latitude` | number \| null |  |  |
| `longitude` | number \| null |  |  |
| `listingUrl` | string |  |  |
| `imageUrl` | string \| null |  |  |
| `listDate` | string \| null |  |  |
| `lastUpdateDate` | string \| null |  |  |
| `lastSoldPrice` | integer \| null |  | Most recent sale price in USD as reported by Realtor.com; null when the source gives none. |
| `lastSoldDate` | string \| null |  | Date of the most recent sale as reported by Realtor.com; null when the source gives none. |
| `daysOnMls` | integer \| null |  |  |
| `pricePerSqft` | number \| null |  |  |
| `photoCount` | integer \| null |  |  |
| `photos` | array \| null |  | Photo objects with href and optional title, capped at 50 per row. photosTruncated and photosTotal indicate when the list was shortened. |
| `photosTruncated` | boolean \| null |  |  |
| `photosTotal` | integer \| null |  |  |
| `descriptionText` | string \| null |  |  |
| `flags` | object \| null |  |  |
| `sourceMeta` | object \| null |  |  |
| `advertisers` | array \| null |  |  |
| `hoa` | object \| null |  |  |
| `openHouses` | array \| null |  |  |
| `petPolicy` | object \| null |  |  |
| `floorplans` | array \| null |  |  |
| `units` | array \| null |  |  |
| `details` | array \| null |  | Detail-page feature groups, each with a category (for example Interior Features, Exterior and Lot Features, Utilities) and its text lines. Filled when detail enrichment runs; null when the listing page has none. Capped at 50 per row; detailsTruncated and detailsTotal flag truncation. |
| `detailsTruncated` | boolean \| null |  |  |
| `detailsTotal` | integer \| null |  |  |
| `specials` | array \| null |  | Current special offers from the listing page, each with description, start_date and end_date (mostly rental move-in deals). Filled when detail enrichment runs; null when the listing has no offer. Capped at 50 per row; specialsTruncated and specialsTotal flag truncation. |
| `specialsTruncated` | boolean \| null |  |  |
| `specialsTotal` | integer \| null |  |  |
| `estimates` | object \| null |  |  |
| `propertyHistory` | array \| null |  | Listing events, capped at 50 per row; propertyHistoryTruncated and propertyHistoryTotal flag truncation. |
| `propertyHistoryTruncated` | boolean \| null |  |  |
| `propertyHistoryTotal` | integer \| null |  |  |
| `taxHistory` | array \| null |  | Tax records, capped at 50 per row; taxHistoryTruncated and taxHistoryTotal flag truncation. |
| `taxHistoryTruncated` | boolean \| null |  |  |
| `taxHistoryTotal` | integer \| null |  |  |
| `monthlyFees` | array \| null |  |  |
| `oneTimeFees` | array \| null |  |  |
| `terms` | array \| null |  |  |
| `tags` | array \| null |  |  |
| `neighborhoods` | array \| null |  |  |
| `county` | object \| null |  |  |
| `phones` | array \| null |  | Available advertiser or office contact numbers. Search-card tracking numbers are not included. |
| `emails` | array \| null |  |  |
| `geo` | object \| null |  | Latitude and longitude. Null when either coordinate is missing, with an absence reason in leadAbsences.geo. |
| `person` | object \| null |  |  |
| `org` | object \| null |  |  |
| `web` | object \| null |  |  |
| `leadSource` | string \| null |  | detail means the row includes a successful detail lookup. search means it uses search results only, either by choice or after detail collection failed. |
| `leadReveal` | string \| null |  |  |
| `leadAbsences` | object \| null |  | Per-subfield absence reason, indicating whether the site does not provide the field, access is gated behind a form or login, the field was not confirmed, or this run did not request the field. |
| `detailAttempted` | boolean \| null |  | Whether a detail lookup was attempted for this listing. |
| `detailSucceeded` | boolean \| null |  | Whether the detail lookup returned usable listing information. |
| `detailErrorCode` | string \| null |  | Reason for a failed detail lookup when detailAttempted is true and detailSucceeded is false. Empty after success or when no lookup was attempted. |
| `source` | string |  |  |
| `scrapedAt` | string |  |  |
| `raw` | object \| null |  |  |

## Sample preview

All 3 rows of the free sample, one column per line; personal contact columns removed and emails masked. [Full sample CSV](https://shop.opendata.best/samples/realtor-listings.csv)

| Column | Row 1 | Row 2 | Row 3 |
|---|---|---|---|
| `name` | 407 E Honda Bow Rd | 6000 E Camelback Rd Unit 7707 | 3830 W Michigan Ave |
| `type` | single_family | townhomes | single_family |
| `status` | for_sale | for_sale | for_sale |
| `country` | USA | USA | USA |
| `authority` | ArizonaRegionalMLS | ArizonaRegionalMLS | ArizonaRegionalMLS |
| `listingId` | 2997861229 | 2990966781 | 3003237547 |
| `propertyId` | 1365850953 | 9659872253 | 2850423934 |
| `listingType` | sale | sale | sale |
| `street` | 407 E Honda Bow Rd | 6000 E Camelback Rd Unit 7707 | 3830 W Michigan Ave |
| `city` | Phoenix | Scottsdale | Glendale |
| `state` | AZ | AZ | AZ |
| `zipCode` | 85086 | 85251 | 85308 |
| `listPrice` | 454900 | 50000 | 275000 |
| `listPriceMin` |  |  |  |
| `listPriceMax` |  |  |  |
| `beds` | 3 | 3 | 3 |
| `bedsMin` |  |  |  |
| `bedsMax` |  |  |  |
| `baths` | 2 | 3.5 | 2 |
| `bathsMin` |  |  |  |
| `bathsMax` |  |  |  |
| `sqft` | 1871 | 2432 | 1525 |
| `sqftMin` |  |  |  |
| `sqftMax` |  |  |  |
| `unitCount` |  |  |  |
| `lotSqft` | 72745 | 2432 | 9626 |
| `yearBuilt` | 2000 | 2008 | 1980 |
| `propertyType` | single_family | townhomes | single_family |
| `latitude` | 33.870985 | 33.502686 | 33.651197 |
| `longitude` | -112.068283 | -111.951859 | -112.142316 |
| `listingUrl` | https://www.realtor.com/realestateandhomes-detail/407-E-Honda-Bow-Rd_Phoenix_AZ… | https://www.realtor.com/realestateandhomes-detail/6000-E-Camelback-Rd-7707_Scot… | https://www.realtor.com/realestateandhomes-detail/3830-W-Michigan-Ave_Glendale_… |
| `imageUrl` | https://ap.rdcpix.com/ab3bd0d368cbfa2c6626411efcbccef6l-m848402387s.jpg | https://ap.rdcpix.com/c899f582a996c6c8f42e8115eb87fd48l-m612608673s.jpg | https://ap.rdcpix.com/711195701590a9464d258f14f2213ff9l-m1238498896s.jpg |
| `listDate` | 2026-06-29T21:48:43Z | 2026-02-02T16:49:15Z | 2026-11-03T18:25:26Z |
| `lastUpdateDate` | 2026-11-13T20:25:56Z | 2026-11-24T22:57:54Z | 2026-11-17T22:55:20Z |
| `lastSoldPrice` | 406000 |  | 94000 |
| `lastSoldDate` | 2007-04-24 |  | 2012-07-25 |
| `daysOnMls` |  |  |  |
| `pricePerSqft` | 243 | 21 | 180 |
| `photoCount` | 32 | 42 | 22 |
| `descriptionText` | 3 bedroom, 2 full bath home located on approximately 1.67 acres with desert lan… | FRACTIONAL OWNERSHIP - 3 WEEKS PER YEAR. Own a piece of The Phoenician resort w… | Welcome to this inviting North Glendale home offering 1,525 sq ft with 3 bedroo… |
| `flags` | {"is_contingent":null,"is_pending":null,"is_new_construction":null} | {"is_contingent":null,"is_pending":null,"is_new_construction":null} | {"is_contingent":null,"is_pending":true,"is_new_construction":null} |
| `sourceMeta` | {"id":"PHAZ","name":"ArizonaRegionalMLS","type":"mls","listingId":"7048097","co… | {"id":"PHAZ","name":"ArizonaRegionalMLS","type":"mls","listingId":"6978222","co… | {"id":"PHAZ","name":"ArizonaRegionalMLS","type":"mls","listingId":"7101890","co… |
| `advertisers` | [{"email":"(hidden in sample)","type":"seller","name":"(hidden in sample)","pho… | [{"email":"(hidden in sample)","type":"seller","name":"(hidden in sample)","pho… | [{"email":"(hidden in sample)","type":"seller","name":"(hidden in sample)","pho… |
| `photos` | [{"href":"https://ap.rdcpix.com/ab3bd0d368cbfa2c6626411efcbccef6l-m848402387s.j… | [{"href":"https://ap.rdcpix.com/c899f582a996c6c8f42e8115eb87fd48l-m612608673s.j… | [{"href":"https://ap.rdcpix.com/711195701590a9464d258f14f2213ff9l-m1238498896s.… |
| `hoa` | {"fee":0} | {"fee":0} | {"fee":0} |
| `openHouses` |  |  |  |
| `petPolicy` |  |  |  |
| `specials` |  |  |  |
| `oneTimeFees` |  |  |  |
| `monthlyFees` |  |  |  |
| `terms` |  |  |  |
| `floorplans` |  |  |  |
| `units` |  |  |  |
| `details` | [{"category":"Appliances","text":["Refrigerator","Dishwasher","Disposal","Laund… | [{"category":"Bedrooms","text":["Bedrooms: 3","Bedrooms Possible: 4"]},{"catego… | [{"category":"Appliances","text":["Electric Range","Laundry Features: Wshr/Dry … |
| `estimates` | {"currentValues":[{"estimate":468394,"estimateHigh":501181,"estimateLow":435606… | {"currentValues":[]} | {"currentValues":[{"estimate":278900,"estimateHigh":296800,"estimateLow":260900… |
| `propertyHistory` | [{"date":"2026-11-13","event_name":"Price Changed","price":454900},{"date":"202… | [{"date":"2026-11-24","event_name":"Price Changed","price":50000},{"date":"2026… | [{"date":"2026-11-03","event_name":"Listed","price":275000},{"date":"2024-10-20… |
| `taxHistory` | [{"tax":3967,"year":2025,"assessment":{"building":null,"land":null,"total":4935… |  | [{"tax":1659,"year":2025,"assessment":{"building":null,"land":null,"total":3348… |
| `tags` | ["central_air","city_view","community_outdoor_space","dishwasher","hill_or_moun… | ["carport","central_air","community_golf","community_outdoor_space","community_… | ["central_air","single_story","garage_1_or_more","floor_plan","park","shopping"] |
| `neighborhoods` |  | [{"name":"Camelback East"}] | [{"name":"Willow Creek"},{"name":"Deer Valley"},{"name":"North Phoenix"}] |
| `county` | {"name":"Maricopa","fips_code":"04013"} | {"name":"Maricopa","fips_code":"04013"} | {"name":"Maricopa","fips_code":"04013"} |
| `scrapedAt` | 2026-11-26T00:06:24.282641+00:00 | 2026-11-26T00:06:24.282641+00:00 | 2026-11-26T00:06:24.282641+00:00 |
| `source` | realtor.com | realtor.com | realtor.com |
| `address` | {"street":"407 Honda Bow Rd","unit":null,"locality":"Phoenix","region":"AZ","po… | {"street":"6000 Camelback Rd","unit":"Unit 7707","locality":"Scottsdale","regio… | {"street":"3830 Michigan Ave","unit":null,"locality":"Glendale","region":"AZ","… |
| `geo` | {"lat":33.870985,"lng":-112.068283} | {"lat":33.502686,"lng":-111.951859} | {"lat":33.651197,"lng":-112.142316} |
| `org` | {"name":"(hidden in sample)","id":null} | {"name":"(hidden in sample)","id":null} | {"name":"(hidden in sample)","id":null} |
| `web` | {"website":null,"socials":[]} | {"website":null,"socials":[]} | {"website":null,"socials":[]} |
| `leadSource` | detail | detail | detail |
| `leadReveal` | visible | visible | visible |
| `leadAbsences` | {"web":"not_verified (the worker does not read a website or social links)"} | {"web":"not_verified (the worker does not read a website or social links)"} | {"web":"not_verified (the worker does not read a website or social links)"} |
| `detailAttempted` | true | true | true |
| `detailSucceeded` | true | true | true |
| `detailErrorCode` |  |  |  |
| `addressCheck` | {"status":"ok","precision":"address","countryCode":"US","distanceKm":0.01,"refe… | {"status":"conflict","precision":"address","countryCode":"US","distanceKm":0.63… | {"status":"ok","precision":"address","countryCode":"US","distanceKm":0,"referen… |

US residential only, with no office, retail or industrial rows. The sample hides personal contact details included when public.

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
Use the OpenData MCP server to collect Realtor.com US Listings data. Request: Phoenix, AZ under US city, neighborhood or ZIP code, For sale, Property types: Single-family house. Return up to 20 rows (one row per entity) as a table with these columns: name, type, status, country, authority, listingId, propertyId, listingType, street, city. Tell me how many rows were delivered and what they cost before showing them.
```

**Prompt to analyse the CSV**

```text
I attached a CSV export of Realtor.com US Listings (73 columns, one row per entity). Sort by asking price to compare homes in your chosen area. Filter by property type to compare similar homes. Compare room counts and floor area alongside asking prices. Use only the values in the file and point out empty columns instead of guessing. Note: US residential only, with no office, retail or industrial rows. The sample hides personal contact details included when public.
```

## n8n, Clay and Make

All three run `lentic_clockss/realtor-com-scraper` with your Apify token; cap spending with `maxTotalChargeUsd`.

**Apify API**

```bash
curl -X POST "https://api.apify.com/v2/acts/lentic_clockss~realtor-com-scraper/run-sync-get-dataset-items?maxTotalChargeUsd=1" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"location": "Austin, TX", "listingType": "sale", "propertyTypes": ["house", "condo"], "maxPrice": 600000, "maxResults": 3}'
```

**n8n**: Apify node ([integration docs](https://docs.apify.com/platform/integrations/n8n)) → *Run an Actor and get dataset* → Actor `lentic_clockss/realtor-com-scraper` → paste the example input. Or the [n8n-nodes-opendata-actors](https://github.com/kaneliu120/n8n-nodes-opendata-actors) community node with *Max Total Charge (USD)* (`maxTotalChargeUsd`, default $1).

**Clay**: *Run Apify Actor* ([Clay × Apify](https://www.clay.com/integrations/data-provider/apify)); replace the `{{…}}` placeholder with a column reference.

```json
{
  "actorId": "lentic_clockss/realtor-com-scraper",
  "input": {
    "location": "{{Location}}",
    "listingType": "sale",
    "propertyTypes": [
      "house",
      "condo"
    ],
    "maxPrice": 600000,
    "maxResults": 3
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

### How much does it cost to scrape Realtor.com?

The Actor uses pay-per-event pricing. The start event costs $0.005 per allocated GB, with a minimum of one event. At the default 512 MB memory, the start charge is $0.005. Platform usage is included in these prices.

| Apify plan | Start charge at 512 MB | Price per row | Price per 1,000 rows |
| --- | --- | --- | --- |
| Free | $0.005 | $0.003 | $3.00 |
| Starter | $0.005 | $0.0027 | $2.70 |
| Scale | $0.005 | $0.0024 | $2.40 |
| Business | $0.005 | $0.0021 | $2.10 |
| Platinum | $0.005 | $0.0021 | $2.10 |
| Diamond | $0.005 | $0.0021 | $2.10 |

`maxResults` applies to each location or supplied detail URL. It defaults to 70; larger requests are collected in parts of up to 70, within the schema maximum of 200 per input. A specific property URL normally yields one listing, not repeated copies to fill its allowance.

Free Apify plan users are limited to 10 runs of this Actor and 200 rows per run. Paid plans remove this 10-run restriction, not the input limit. The whole run also stops at the **Maximum cost per run** you set (`maxTotalChargeUsd` in the API).

Example: one location delivering 100 rows on the Free plan at 512 MB costs `100 × $0.003 + $0.005 = $0.305`. Fewer delivered rows mean a lower row charge. A run returning no rows has no row charge, but still has its start charge.

- The Apify Free plan includes **$5.00** in monthly usage credit (about **1,666 rows** at `$0.003` per row across Free-plan runs capped at 200 rows per run).

### Limitations

- US residential listings only are covered, not commercial offices, retail or industrial properties, or sold-home searches.
- A location is required; nationwide lists, standalone agent profiles and private MLS access are excluded.
- You can order 1 to 70,000 rows, with fewer if fewer match; choosing both sale and rent splits the row count between them.
- Price ranges and days listed can be empty; sale and rental extras depend on what the listing publishes.

- US residential listings only; other countries and property portals are not covered.
- One location per search input; `location` is not an array of cities.
- Listing availability changes; neither a requested count nor full market coverage is guaranteed.
- `enrichDetails: false` skips extra detail collection for search results, not for supplied detail URLs.
- Photos, `propertyHistory`, `taxHistory`, `floorplans`, `details`, and `specials` are capped at 50 items per row with matching `...Truncated` and `...Total` flags; embedded `units` and `raw.units` are capped at 5.
- Organization IDs, agent websites, and social links are not collected.
- `details` and `specials` require `enrichDetails`; search-only rows leave them empty.
- Contact availability is not guaranteed; contact forms are never submitted.
- A plain (not graceful) abort stops the run immediately and delivers nothing.

## FAQ

**What information is in the Realtor.com listings file?**

Each row describes a home with its address, type, asking price, room counts, floor area and year built. Photos and links help you review properties. Price ranges and days listed appear when the site shows them and can be empty. Published agent and office contacts may be included. Sale listings may add association fees and open houses; rentals may add pet rules, floor plans and required fees. The sample on this page shows the exact column names.

**How do I filter a Realtor.com order by ZIP code, type and price?**

The form requires a US city, neighborhood or ZIP code, such as Phoenix, AZ or 78704. Choose For sale, For rent, or For sale and for rent, and narrow the range with a minimum and maximum price in whole US dollars. You can also pick property types: Single-family house, Condo, Townhouse, Multi-family home, Mobile home, Farm, Land or Apartment. Then set the number of rows you want.

**Does the Realtor.com file include commercial property or the whole US?**

No. Commercial office, retail and industrial properties are out of scope, and there is no nationwide list without a location filter; each order covers the city or ZIP you enter. When you ask for both for-sale and for-rent, the row budget is split between the two. You can order any whole number of rows from 1 to 70,000, and fewer arrive if fewer listings match.

**Can I find stale Realtor.com listings in a ZIP code?**

Yes. Enter the ZIP code, choose For sale and set the number of rows; 50 rows on one ZIP is a small start. Sort by days listed when available to find homes listed longest, but this detail can be empty. Compare asking prices across ZIP codes and follow listing links for details. Filter by home type to match your needs.

**When do I get my Realtor.com listings file after paying?**

Realtor.com search and listing pages for your city or ZIP are read after payment. Most orders arrive within 24–48 hours of payment and every order within 72 hours; download the file from the order page. If fewer US residential listings match your type and price range than the rows you paid for, the amount for the missing rows is credited to your account balance automatically.

**Is it legal to scrape Realtor.com?**

This Actor collects publicly available listing data. You are responsible for checking applicable website terms and data protection law. Personal data, including agent contact details, needs a lawful basis for your intended use; public visibility alone is not permission for every use.

**Why did my run end as ABORTED?**

A short timeout ends SUCCEEDED with partial results, as described above. ABORTED means the run was aborted; use Abort gracefully to keep collected rows and get a cursor.

**How many results can I get?**

Request 1–200 rows per input with maxResults , default 70. Available listings and your cost limit can reduce that number. Free-plan runs have a 200-row total cap and a 10-run allowance for this Actor.

**Why are some fields empty?**

The listing may not publish them, collection may not request them, or detail enrichment may fail. Search-only runs have fewer detail fields. Inspect detailSucceeded , detailErrorCode , and leadAbsences ; an empty value does not prove that the property lacks that feature.

**Why do `leadAbsences` reasons look different from earlier runs?**

Since November 2026 reasons are English codes. If you filter on the old labels, switch to the new values: Rows and fields Earlier (JSON-escaped) Now Empty phones , emails on rentals advertised by a rental platform ( person.role platform ) "\u95f8\u95e8\u9501" gated Other empty phones , emails ; empty address , person , org , geo "\u672a\u9a8c\u8bc1" not_verified Empty emails on detailUrls runs "\u672a\u67e5\u8be2" not_verified or gated web on every row "\u672c\u7ad9\u65e0\uff1aproperty advertisers carry no website or social links (realtor.com has only platform-level sameAs)" not_verified ( ) ; the note says websites and social links are not read web no longer appears in quality.missingFields .

**Can I collect sale and rental listings together?**

Yes. Set listingType to both for a location search. Both categories share the input's row allowance; the Actor does not promise equal counts when availability differs.

**Are rental contacts always individual agents?**

No. person.role can be platform , and an email can belong to an agency or platform rather than a specific agent. Review the role and contact fields before using them.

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
- [Rightmove UK Listings | UK Residential Sale & Rent](rightmove-com.md)
- [SeLoger France Property Listings | Prices, Rooms & DPE](seloger-com.md)
- [SUUMO Japan Property Listings | Rent & Sale Homes](suumo-com.md)
- [Zillow US Home Listings | Prices, Comps & Zestimates](zillow-com.md)
- [Zonaprop Argentina Listings | Prices, Expensas & Area](zonaprop-com-ar.md)
- [Zoopla UK Property Listings | Sale, Rent & Sold Prices](zoopla-co-uk.md)
- [Zumper US Rental Listings | Rent Ranges, Beds & Phones](zumper-com.md)

_Generated 2026-11-30 from the live shop catalog, the Actor schemas and README, and the channel configs. Every link returned HTTP 200 when generated._
