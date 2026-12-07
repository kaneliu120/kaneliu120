# Property Finder Listings | Gulf Real Estate & Agent Contacts

**Property Finder 房源表｜海湾多国租售与经纪人公开邮箱**

Real estate / 房产 · Source: propertyfinder.ae · Full web page: [https://kaneliu120.github.io/datasets/propertyfinder-ae/](https://kaneliu120.github.io/datasets/propertyfinder-ae/)

This product is a CSV of public Property Finder listings in the UAE, Saudi Arabia, Egypt, Bahrain and Qatar, with the names and contacts of agents, brokers and listing clients where the listing publishes them.

| | |
|---|---|
| Coverage | Property Finder residential and commercial listings across UAE, Saudi Arabia, Egypt, Bahrain and Qatar, one row per entity. |
| Collection modes | Search listings, Collect agencies, agents or projects, Monitor listings between runs, Collect known listing URLs |
| Markets (6) | United Arab Emirates (AE), Saudi Arabia (SA), Egypt (EG), Bahrain (BH), Qatar (QA), All active markets |
| Row contract | 1 row = 1 entity. Each row is one Property Finder listing for your Country site and City, community or tower. |
| Output fields | 153 documented; free sample has 112 columns, collected 2026-11-27 |
| Order size | 1–60,000 rows per shop order (default 200) |

## Where to get it

| Channel | Link |
|---|---|
| OpenData Shop | [Order as CSV or Excel (English product page)](https://shop.opendata.best/products/property-finder-listings) |
| OpenData Shop | [中文商品页](https://shop.opendata.best/products/property-finder-listings?lang=zh) |
| Free sample | [Online sample preview](https://shop.opendata.best/samples/property-finder-listings) |
| Free sample | [Download the sample CSV (no login)](https://shop.opendata.best/samples/property-finder-listings.csv) |
| Claude | [Connect Claude to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-claude) |
| Gemini | [Connect Gemini CLI to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-gemini) |
| MCP gateway | [OpenAPI description of this source's MCP tool](https://ai.opendata.best/s/propertyfinder-ae/openapi.json) |
| Apify Store | [Apify Actor property-finder-uae-scraper](https://apify.com/lentic_clockss/property-finder-uae-scraper) |
| x402 (USDC on Base) | [OpenAPI description, pay per row without an account](https://x402.opendata.best/s/propertyfinder-ae/openapi.json) |
| RapidAPI | [RapidAPI listing (Global Real Estate Data team)](https://rapidapi.com/opendata-best-global-real-estate-data/api/property-finder-mena-listings-and-insights) |
| APIHub.io gateway | [OpenAPI 3.0 description of the APIHub.io gateway](https://ah-propertyfinder-ae.opendata.best/s/propertyfinder-ae/openapi.json) |
| n8n | [n8n-nodes-opendata-actors (OpenData Catalog node, source propertyfinder-ae)](https://www.npmjs.com/package/n8n-nodes-opendata-actors) |
| Wiki | [Encyclopedia article for this Actor / Worker](https://kaneliu120.github.io/wiki/actors/propertyfinder-ae/) |
| Wiki | [Directory of all public Apify Actors and Workers](https://kaneliu120.github.io/wiki/apify-actors/) |
| Hugging Face | [Sample CSV on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/samples/property-finder-listings.csv) |
| Hugging Face | [Product documentation on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/products/propertyfinder-ae.md) |
| Web page | [https://kaneliu120.github.io/datasets/propertyfinder-ae/](https://kaneliu120.github.io/datasets/propertyfinder-ae/) |

MCP endpoint for this source: `https://ai.opendata.best/s/propertyfinder-ae/mcp` · all sources: `https://ai.opendata.best/mcp` (MCP clients only).

x402 pay-per-call endpoint: `https://x402.opendata.best/s/propertyfinder-ae/v1/search` (402 quote, USDC on Base).

## Overview

You get a file with one row per listing, read from public Property Finder pages for your chosen country, place and sale or rental option.

You can compare asking prices, property types, room counts and floor sizes. Addresses and map positions help you place each listing. Plot sizes appear when the site shows them and can be empty. Photos, listing dates and links help you review the properties. Published agent, broker and listing-client contacts can be empty.

Coverage includes the UAE, Saudi Arabia, Egypt, Bahrain and Qatar, separate from Bayut.

### What the file contains

- **Property and location.** You can see the property type, room counts, country site and sale or rental status alongside its address and map position.
- **Asking price and size.** You can compare asking prices and floor sizes; plot sizes are included when the site shows them and can be empty.
- **Photos and listing dates.** You get photos, listing dates and links so you can review properties on their original pages.
- **Published contacts.** Published agent, broker and listing-client contacts can be empty.

### What does Property Finder Scraper do?

Property Finder Scraper collects public property listings for market research and comparisons. Each row is one listing by default; `rowTypes` adds agent, agency and new-project rows. Coverage includes `propertyfinder.ae`, `propertyfinder.sa`, `propertyfinder.eg`, `propertyfinder.bh` and `propertyfinder.qa`; available fields vary by market and listing.

- **Residential:** `BUY` and `RENT` channels for apartments, villas and other supported property types.
- **Commercial:** `COMMERCIAL_BUY` and `COMMERCIAL_RENT` for offices, warehouses, shops and other commercial properties.
- **Listing search:** use `startUrls`, a location, keywords, agent or broker IDs, or a map area. There is no separate mode selector.
- **Optional details:** `scrapeDetails` adds available descriptions, amenities and contact information to search rows.
- **Optional context:** `enrichInsights` and `enrichTransactions` add location context inside listing rows, not separate dataset rows. Both default to `false`.
- **Entity rows:** `rowTypes` selects `listing`, `agent`, `agency` and `project` rows. All selected types share one row budget; each row is one billed unit.
- **Incremental monitoring:** `stateKey`, `changedSince`, `emitUnchanged` and `emitExpired` report only new, changed or removed listings on repeat runs.

### What data can you extract from Property Finder?

The main fields in a listing row; more columns carry details and flags when supplied.

| Field | Description | Example |
| --- | --- | --- |
| `id` | Listing identifier | `12345678` |
| `url` | Link to the individual listing | `https://www.propertyfinder.ae/en/plp/buy/apartment-for-sale-dubai-dubai-marina-12345678.html` |
| `title` | Listing headline | `Two-bedroom apartment with balcony` |
| `market` | Country code | `AE` |
| `channel` | Residential or commercial sale/rental channel | `BUY` |
| `propertyType` | Property type reported by the listing | `apartment` |
| `priceAmount` | Numeric asking price or rent | `1800000` |
| `currency` | Price currency | `AED` |
| `pricePeriod` | Sale or rental period | `yearly` |
| `priceHidden` | Whether the exact price is withheld | `true` |
| `numBedrooms` | Bedroom count; studios may use text | `2` |
| `size` | Property area | `1250` |
| `address` | Location object, usually building/community/city level | `{"full":"Dubai Marina, Dubai","locality":"Dubai","country":"AE"}` |
| `geo` | Latitude and longitude when available | `{"lat":25.08,"lng":55.14}` |
| `agent` | Agent identity and available contact fields | `{"name":"Jane Doe"}` |
| `broker` | Property agency details; its address is the office | `{"name":"Example Realty"}` |
| `phones` | Available phone and WhatsApp numbers | `[{"value":"+1 555 0100","type":"mobile"}]` |
| `emails` | Available email addresses; empty on listing and agent rows (see below) | `[]` |
| `rera` | Available permit and authority information | `{"number":"EXAMPLE-PERMIT"}` |
| `enrichment` | Optional location insights and transaction context | `{"insights":null,"transactions":null}` |
| `rowType` | Entity type of the row | `listing` |
| `contentHash` | Hash of the row content, used to detect changes | `9f2c41d0a7b3` |
| `firstSeenAt`, `lastSeenAt` | When the row was first and last seen under a `stateKey` | `2026-11-20T08:00:00+00:00` |
| `changeStatus` | `new`, `changed`, `unchanged` or `expired` against the previous run with the same `stateKey` | `new` |
| `scrapedAt` | Collection time in UTC | `2026-10-24T08:00:00+00:00` |

`address` prefers the listing location but falls back to the broker's office when no listing location is available. Do not treat it as a verified street address. `address.unit` is empty. For calculations, use `priceAmount` with `currency` and `pricePeriod`, not the formatted `price`.

#### Agent, agency and project rows

Set `rowTypes` to collect other entity types. Each row carries `rowType` and its own fields:

- **`agent`:** `name`, `position`, `languages`, `nationality`, `experienceSince`, `licenseNumber`, `averageRating`, `reviewCount`, `totalProperties`, `phones` and the agency in `broker`.
- **`agency`:** `name`, `email`, `phone`, `licenseNumber`, `licenseLabel`, `totalAgents`, `totalSuperAgents`, `totalBranches`, `totalProperties`, `transactionsCount` and `logoUrl`.
- **`project`:** `title`, `developerName`, `startingPrice`, `minResalePrice`, `deliveryDate`, `constructionPhase`, `constructionProgress`, `salesPhase`, `downPaymentPercentage`, `paymentPlans`, `bedrooms` and `propertyTypes`.

#### Email and contact availability by entity type

| Row type | Email | Phone |
| --- | --- | --- |
| `listing` | Not published by Property Finder; `emails` is empty | Agent and broker numbers when published |
| `agent` | Not published by Property Finder; `emails` is empty | Agent mobile and WhatsApp when published |
| `agency` | Public brokerage email in `email` and `emails` when published | Brokerage phone when published |
| `project` | Not published | Contact numbers when published |

Listing and agent rows mark the missing email in `leadAbsences` with the code `unavailable_structural`. To collect public brokerage emails and phone numbers, use `rowTypes: ["agency"]`.

### How to scrape Property Finder

1. Open Property Finder Scraper in Apify Console.
2. Fill a target field, such as `locationSlug` with `dubai`, or paste a search URL into `startUrls`.
3. Set `maxItems` to `3` for a small first run. Select a channel and property type if needed.
4. Click **Start** and wait for the run to finish.
5. Open the dataset and download the rows, or read them through the API.

An empty input runs the prefilled UAE sale search with at most 3 rows; it is billed. Market, channel and property type are filters, not targets.

#### Search listings

Use a location slug, location ID, `locationQuery` such as `dubai marina`, keywords or a search URL. For a national search, use a search URL without a location filter. URL searches keep the filters in the URL.

#### Collect agencies, agents or projects

Set `rowTypes` without a listing target, for example `{"market": "AE", "rowTypes": ["agency"], "maxItems": 5}`. This collects agency rows directly; it does not start the example listing search.

#### Monitor listings between runs

Give repeat runs the same `stateKey`. Each row gets `contentHash`, `firstSeenAt`, `lastSeenAt` and `changeStatus` compared with the previous run under that key. Set `emitUnchanged: false` to skip unchanged rows; skipped rows are not charged. Set `emitExpired: true` to also receive rows that disappeared since the previous snapshot, with `status: "expired"` (this needs a complete scan). `changedSince` keeps only listings whose `listedDate` is at or after the given UTC date or timestamp, reading results newest-first. Monitoring snapshots are kept separately for each Apify account.

#### Collect known listing URLs

Paste listing URLs into `startUrls`; each available listing produces one row. Keep detail URLs and search URLs in separate runs.

### What you can do with it

- Sort by asking price to compare properties in your chosen area.
- Filter by bedroom count to compare homes of a similar size.
- Compare floor size and asking price across listings.

### Why use this Property Finder scraper?

- **Pay for delivered rows:** listing charges apply to dataset rows, not attempted pages.
- **Keep delivered results:** a run reaching its timeout delivers the rows collected so far and gives a cursor to continue.
- **Check failures:** input errors identify the affected field; collection errors are recorded in `ERROR_SUMMARY`.
- **No proxy setup:** you do not need to set up proxies.

## 中文说明

每条是按你所选“国家站”和“城市、社区或楼宇”查询的一套 Property Finder 房源。选择“出售或出租”，可选“房产类型”，比较价格和面积，并查看可获取的公开联系方式。

你会得到一份文件，每条是一套房源，来自按所选国家、地点及出售或出租选项查询的 Property Finder 公开页面。

你可以比较挂牌价、房产类型、房间数和建筑面积。地址和地图位置方便定位房源；网站显示地块面积时也会包含，可能留空。照片、挂牌日期和链接方便进一步查看房产。公开的经纪人、经纪公司和挂牌客户联系方式可能留空。

覆盖阿联酋、沙特阿拉伯、埃及、巴林和卡塔尔，与 Bayut 分开。

- **房产与位置**：可查看房产类型、房间数、国家站、出售或出租状态，以及地址和地图位置。
- **挂牌价与面积**：可比较挂牌价和建筑面积；网站显示地块面积时会包含，也可能留空。
- **照片与挂牌日期**：包含照片、挂牌日期和链接，方便你在原页面查看房产。
- **公开联系方式**：公开的经纪人、经纪公司和挂牌客户联系方式可能留空。

**用法**

- 按挂牌价排序，比较所选区域的房产。
- 按卧室数筛选，比较大小相近的住房。
- 比较不同房源的建筑面积和挂牌价。

**限制**

- 地点须与国家站对应，“房产类型”须适用于所选住宅或商业地产的出售或出租选项。
- 沙特阿拉伯没有“联排”或“顶层公寓”选项；商业地产选项包括“写字楼”“零售铺面”“商铺”“展厅”和“仓库”。
- 公开的经纪人、经纪公司和挂牌客户信息可能留空；不会代发消息，也无需账户。
- 可订购 1 到 60,000 条，预设为 200、1,000 和 5,000 条；匹配房源较少时收到的条数也较少。

## Input parameters

All 81 parameters of the Apify Actor `lentic_clockss/property-finder-uae-scraper` (from its input schema).

| Parameter | Title | Type | Default / allowed | What it does |
|---|---|---|---|---|
| `startUrls` | Start URLs | array | — | Property Finder search or individual listing URLs from the UAE, Saudi Arabia, Egypt, Bahrain or Qatar; URL searches use the market, channel and property type in the URL. Without any target, the Actor uses the prefilled UAE sale search for an example run of up to 3 rows. |
| `rowTypes` | Row types to extract | array | default `["listing"]` | Entity types to collect (listing, agent, agency, project) on one shared row budget (1 row = 1 billed unit). Note: emails are unavailable on listing and agent surfaces; choose agency for public brokerage emails. |
| `market` | Market | string | default `"AE"`; one of `AE`, `SA`, `EG`, `BH`, `QA`, `all` | Choose the country to search, or all for all five supported markets. Ignored when markets is non-empty. |
| `markets` | Markets | array | default `[]` | Choose several countries for one configured search. A non-empty list overrides market; selected markets share the search row limit. |
| `channel` | Channel | string | default `"BUY"`; one of `BUY`, `RENT`, `COMMERCIAL_BUY`, `COMMERCIAL_RENT` | Choose residential sale, residential rent, commercial sale or commercial rent. |
| `propertyType` | Property type | string | default `"all"`; one of `all`, `properties`, `apartment`, `villa`, `townhouse`, `penthouse`, `compound`, `duplex`, `full-floor`, `half-floor`, `whole-building`, `land`, `bungalow`, `hotel-apartment`, `bulk-sale-unit`, `bulk-rent-unit`, `chalet`, `twin-house`, `farm`, `rest-house`, `office-space`, `retail`, `warehouse`, `shop`, `show-room` … | Choose a property type, or all/properties for all types in the selected channel. Availability varies by market. |
| `propertyTypes` | Property types | array | default `[]` | Choose several property types. A non-empty list overrides propertyType; selected types share the configured search row limit. |
| `locationId` | Location ID | integer | 0–1000000 | Property Finder location ID from the l parameter in a search URL. For a national search, use a search URL without a location filter in startUrls. |
| `locationSlug` | Location slug | string | — | Recognized city or area slug, such as dubai or abu-dhabi, used when locationId is empty. Leave empty when searching by URL, keywords or IDs instead. |
| `locationQuery` | Location search text | string | — | City or community name, such as dubai marina, used when locationId and locationSlug are empty. |
| `sort` | Sort order | string | default `"newest"`; one of `featured`, `newest`, `priceAsc`, `priceDesc`, `bedroomAsc`, `bedroomDesc`, `distanceAsc`, `deliveryDateAsc`, `deliveryDateDesc`, `caratRankingVariantA`, `caratRankingVariantB`, `freshnessVariantA`, `freshnessDate`, `superAgentVariantA`, `superAgentVariantB`, `superAgentVariantC`, `exclusiveBoost`, `doubleExclusiveBoost` | Choose the result order, such as newest or price from low to high. Options marked not available are not supported by this Actor input; unsupported choices are ignored. |
| `bedrooms` | Bedrooms | array | default `[]` | Optional bedroom counts to include (e.g. [1, 2]; 0 = studio). |
| `bathrooms` | Bathrooms | array | default `[]` | Optional bathroom counts to include (e.g. [2, 3]). |
| `minPrice` | Min price | integer | 0–… | Optional minimum price in the market currency. |
| `maxPrice` | Max price | integer | 0–… | Optional maximum price in the market currency. |
| `amenities` | Amenities | array | default `[]` | Amenity names accepted by Property Finder, such as pool or gym. |
| `isVerified` | Verified listings only | boolean | — | Set true for verified listings only, false for unverified listings only, or leave empty for either. |
| `furnished` | Furnishing | string | one of `all`, `yes`, `no`, `partly` | Filter by furnished, unfurnished or partly furnished properties. Choose all or leave empty to apply no furnishing filter. |
| `completionStatus` | Completion status | string | one of `completed`, `off_plan` | Filter for completed or off-plan properties. |
| `keywords` | Keywords | string | — | Text to search for in listings, such as sea view. |
| `listedWithin` | Listed within (days) | integer | 1–3650 | Only include listings added within this number of days. Applied as a listedDate cutoff on results sorted newest-first (the upstream date-window filter is inactive). |
| `agentId` | Agent ID | integer | — | Only include listings from this agent ID. |
| `agentIds` | Agent IDs | array | — | Include listings from any of these agent IDs. |
| `brokerId` | Broker ID | integer | — | Only include listings from this property broker or agency ID. |
| `clientIds` | Client IDs | array | — | Include listings from any of these Property Finder client IDs. |
| `minArea` | Min area | integer | — | Optional. Minimum property area (unit set by areaUnit). |
| `maxArea` | Max area | integer | — | Optional. Maximum property area (unit set by areaUnit). |
| `areaUnit` | Area unit | string | — | Optional. Area unit for minArea/maxArea, e.g. sqft or sqm. |
| `paymentMethod` | Payment method | string | — | Optional. Single payment method, e.g. cash or mortgage. |
| `paymentMethods` | Payment methods | array | — | Optional. Any of these payment methods. |
| `nearByLat` | Near-by latitude | number | — | Centre latitude for a radius filter; also provide nearByLon and a target such as locationId. |
| `nearByLon` | Near-by longitude | number | — | Centre longitude for a radius filter; also provide nearByLat and a target such as locationId. |
| `nearByRadius` | Near-by radius | number | — | Radius value around nearByLat and nearByLon, using the value from your Property Finder search. Leave empty to use the source default. |
| `minNumberOfCheques` | Min number of cheques | integer | — | Optional. Rentals: minimum number of cheques. |
| `maxNumberOfCheques` | Max number of cheques | integer | — | Optional. Rentals: maximum number of cheques. |
| `minDownPaymentPrice` | Min down payment | integer | — | Optional. Minimum down payment in market currency. |
| `maxDownPaymentPrice` | Max down payment | integer | — | Optional. Maximum down payment in market currency. |
| `minInstallmentYears` | Min installment years | integer | — | Optional. Minimum payment-plan length in years. |
| `maxInstallmentYears` | Max installment years | integer | — | Optional. Maximum payment-plan length in years. |
| `utilitiesPriceType` | Utilities price type | string | — | Optional. Utilities pricing type as used by Property Finder. |
| `hasPostHandoverPaymentPlan` | Post-handover payment plan | boolean | — | Optional. Only listings with a post-handover payment plan. |
| `virtualViewings` | Virtual viewings | string | — | Optional. Virtual viewing type, e.g. 360 or video. |
| `isDeveloperProperty` | Developer properties | boolean | — | Optional. Only listings marketed by developers. |
| `isSuperAgent` | SuperAgent listings | boolean | — | Optional. Only listings by SuperAgents. |
| `isExactLocation` | Exact location | boolean | — | Optional. Only listings with an exact map location. |
| `newProjects` | New projects | boolean | — | Optional. Only new-project listings. |
| `primaryMarket` | Primary market | boolean | — | Optional. Only primary-market (first sale) listings. |
| `travelTime` | Travel time (minutes) | integer | — | Travel-time bound in minutes. Set travelTimeOperator to gte for at least this duration or lte for at most; the default comparison is gte. |
| `travelTimeOperator` | Travel time operator | string | — | Comparison for travelTime: gte means at least, and lte means at most. |
| `dealBadges` | Deal badges | array | — | Optional. Any of these deal badge slugs. |
| `excludeSpotlight` | Exclude spotlight | boolean | — | Optional. Exclude spotlight (promoted) listings. |
| `fullTextSearchQuery` | Full-text search | string | — | Optional. Full-text query matched against listings. |
| `deliveryDateGte` | Delivery date from | string | — | Optional. Earliest delivery date, YYYY-MM-DD. |
| `deliveryDateLte` | Delivery date to | string | — | Optional. Latest delivery date, YYYY-MM-DD. |
| `boundingBox` | Bounding box | array | — | Search area as two geohashes: north-west and south-east. |
| `polygon` | Polygon | array | — | Search area as a flat list of coordinate pairs: latitude, longitude, latitude, longitude, and so on. |
| `encodedPolygons` | Encoded polygons | array | — | Encoded polygon strings describing the search area. |
| `hashBoxLevel` | Hash box level | integer | — | Geohash precision for map searches. Use the level from your Property Finder search. |
| `priceType` | Price type | string | — | Optional. Price period type, e.g. yearly or monthly. |
| `isRnpmEnabled` | RNPM enabled | boolean | — | Optional. Only listings with RNPM enabled. |
| `topSuperAgents` | Top SuperAgents | string | — | Optional. Top SuperAgents filter value as used by Property Finder. |
| `projectCarousel` | Project carousel | boolean | — | Optional. Project carousel listings filter. |
| `projectUnit` | Project unit | boolean | — | Optional. Only project-unit listings. |
| `locale` | Locale | string | default `""`; one of ``, `en`, `ar` | URL locale prefix. Leave empty for market default (en). |
| `maxItems` | Max listings per start URL or configured search | integer | default `70`; 1–2000 | Maximum listing rows per start URL, or per configured search without startUrls; defaults to 70, allows up to 2,000 and collects larger requests in parts of at most 70. Markets and property types in a configured search share this limit; the maximum run cost also applies, and Free-plan users are limited to 200 rows per run and 10 runs of this Actor. |
| `maxPages` | Max search pages | integer | default `100`; 1–100 | Maximum search pages to collect, from 1 to 100. The row limit and number of available matches can stop collection earlier. |
| `scrapeDetails` | Scrape detail pages | boolean | default `false` | Add available listing details, including descriptions, amenities and public agent or property broker contacts, to search rows. Off by default. |
| `enableBrowserFallback` | Legacy compatibility setting | boolean | default `false` | Legacy setting with no effect. Kept for compatibility with saved inputs. |
| `requestDelayMillis` | Delay between requests (ms) | integer | default `800`; 0–15000 | Delay between collection requests, in milliseconds. |
| `maxConcurrency` | Request concurrency | integer | default `2`; 1–8 | Maximum number of simultaneous listing-detail requests. |
| `enrichInsights` | Insights enrichment | boolean | default `false` | Add location-level price trends or other selected insights inside each listing row. Off by default; data may be unavailable for some locations. |
| `enrichTransactions` | Transactions enrichment | boolean | default `false` | Add available recent transaction context for the listing location inside each listing row. Off by default. |
| `enrichKinds` | Insights kinds | array | default `[]` | Choose insight types when Insights enrichment is on; empty = price trends only. Transactions are fetched only when Transactions enrichment is on. |
| `searchVersion` | Search version | string | default `"v1"`; one of `v1`, `v2` | Choose the search response version. Version v2 can report additional search warnings; both versions return listing rows. |
| `autocompleteBuckets` | Autocomplete buckets | array | default `[]` | Choose location suggestion categories for locationQuery; empty means projects and locations. Developer suggestions do not identify a location and are skipped. |
| `changedSince` | Changed since (ISO-8601) | string | — | Optional UTC ISO-8601 date or timestamp (e.g. 2026-11-20T00:00:00Z). Filters listing results by listedDate sorted newest-first. |
| `emitUnchanged` | Emit unchanged rows | boolean | default `true` | When false on repeat/incremental runs sharing a stateKey, unchanged rows are omitted without charging row events. |
| `emitExpired` | Emit expired rows | boolean | default `false` | When true alongside a complete scan, emits rows that disappeared since the previous stateKey snapshot with status='expired'. |
| `stateKey` | Monitoring state key | string | — | Optional snapshot identifier for incremental monitoring across runs. |
| `workerBaseUrl` | Developer test URL | string | default `""` | Leave empty. Used only by the developer for testing. |
| `cursor` | Continuation token | string | — | Leave empty for a new search. This continuation token is filled automatically when needed. |

### Example input

**Example input**

```json
{
  "locationSlug": "dubai",
  "market": "AE",
  "channel": "RENT",
  "propertyType": "apartment",
  "maxItems": 3
}
```

**Example input**

```json
{
  "startUrls": [
    {
      "url": "https://www.propertyfinder.ae/en/plp/buy/apartment-for-sale-dubai-dubai-marina-12345678.html"
    }
  ],
  "maxItems": 1
}
```

## Output fields

| Field | Type | Title | Description |
|---|---|---|---|
| `id` | string \| number |  | Row identifier (listing, agent, agency or project ID), supplied as a string or number. |
| `listingId` | string \| null |  | Alternative listing identifier when supplied; may be empty even when id is available. |
| `reference` | string \| null |  | Property Finder listing reference. |
| `url` | string |  | Link to the listing, agent, agency or project page. |
| `source` | string |  | Source name: propertyfinder. |
| `sourceLayer` | string |  | Label identifying the source of the listing fields, such as api, srp, ldp or api+detail. |
| `market` | string |  | Market code: AE, SA, EG, BH or QA. |
| `country` | string |  | Country code; matches market. |
| `channel` | string \| null |  | Listing channel: BUY, RENT, COMMERCIAL_BUY or COMMERCIAL_RENT. |
| `category` | string \| null |  | Selected property type for a single-type search; otherwise may be empty. |
| `categoryId` | string \| number \| null |  | Property Finder category identifier. |
| `offeringType` | string \| null |  | Offering type supplied by the listing. |
| `title` | string \| null |  | Listing or project title. Agent and agency rows use name. |
| `description` | string \| null |  |  |
| `propertyType` | string \| null |  | Property type supplied by the listing, such as apartment or villa. |
| `propertyTypeId` | string \| number \| null |  |  |
| `price` | string \| null |  | Formatted price text. Use priceAmount and currency for calculations. |
| `priceAmount` | number \| null |  | Numeric price value (use this for comparisons) |
| `currency` | string \| null |  | AED \| SAR \| EGP \| BHD \| QAR |
| `pricePeriod` | string \| null |  | Sale or rental price period, such as sell, sale, yearly or monthly. |
| `priceHidden` | boolean \| null |  | Whether Property Finder withholds the exact price. |
| `pricePerArea` | number \| null |  | Price per unit of property area when supplied. |
| `numBedrooms` | string \| number \| null |  | Bedroom count; may be 'studio' |
| `numBathrooms` | string \| number \| null |  |  |
| `size` | number \| null |  | Property area value |
| `sizeUnit` | string \| null |  | sqft (default) \| sqm |
| `plotSize` | number \| null |  |  |
| `plotSizeUnit` | string \| null |  |  |
| `furnished` | string \| null |  | yes \| no \| partly |
| `completionStatus` | string \| null |  | completed \| off_plan |
| `numberOfCheques` | number \| null |  | Rental payment instalments |
| `rentalAvailabilityDate` | string \| null |  |  |
| `serviceFeePerSqft` | number \| null |  |  |
| `utilitiesPriceType` | string \| null |  |  |
| `paymentMethods` | array \| null |  | e.g. cash, mortgage |
| `propertyDetails` | object \| null |  | Available property details keyed by the source detail identifiers. |
| `regulatoryDetails` | object \| null |  | Available permit and regulatory details keyed by their identifiers. |
| `floorPlans` | array \| null |  | Available floor-plan information. |
| `detailPropertyType` | string \| number \| null |  | Additional property type information when supplied by the listing. |
| `detailPropertySize` | string \| number \| null |  | Additional property size information when supplied by the listing. |
| `detailCategory` | string \| number \| null |  | Additional category information when supplied by the listing. |
| `detailPropertyAge` | string \| number \| null |  | Additional property age information when supplied by the listing. |
| `detailPlotLength` | string \| number \| null |  | Additional plot length information when supplied by the listing. |
| `detailPlotWidth` | string \| number \| null |  | Additional plot width information when supplied by the listing. |
| `detailStreetWidth` | string \| number \| null |  | Additional street width information when supplied by the listing. |
| `detailStreetDirection` | string \| number \| null |  | Additional street direction information when supplied by the listing. |
| `detailPlotNumber` | string \| number \| null |  | Additional plot number information when supplied by the listing. |
| `detailLandNumber` | string \| number \| null |  | Additional land number information when supplied by the listing. |
| `detailServiceFee` | string \| number \| null |  | Additional service fee information when supplied by the listing. |
| `regulatoryReference` | string \| number \| null |  | Regulatory reference when supplied. |
| `regulatoryBrokerLicense` | string \| number \| null |  | Property broker license when supplied. |
| `regulatoryZoneName` | string \| number \| null |  | Regulatory zone name when supplied. |
| `regulatoryPermitNumber` | string \| number \| null |  | Property permit number when supplied. |
| `address` | object \| null |  | Listing location as an address object, falling back to the property broker office if no listing location is available. Unit and region are empty; this is not a verified door-level address. |
| `locationId` | string \| null |  |  |
| `locationSlug` | string \| null |  |  |
| `locationPath` | string \| null |  |  |
| `locationTree` | array \| null |  | Ordered location hierarchy from the listing. |
| `latitude` | number \| null |  |  |
| `longitude` | number \| null |  |  |
| `geo` | object \| null |  | Coordinates as lat and lng; matches latitude and longitude. |
| `images` | array \| null |  | Available listing photo URLs. |
| `imagesCount` | number \| null |  |  |
| `amenities` | array \| null |  |  |
| `agent` | object \| null |  | Agent details, including name, ID and available contact information. |
| `broker` | object \| null |  | Property broker or agency details. Its address refers to the office, not the listing. |
| `client` | object \| null |  | Property Finder client identity and available contact information. |
| `contactOptions` | array \| null |  | Available contact methods with their type, value and link. |
| `agentEmail` | string \| null |  | Agent email address. Property Finder does not publish agent email addresses on listing or agent pages, so this is empty; use agency rows for public brokerage emails. |
| `agentPhone` | string \| null |  | Agent phone number when available; also included in phones. |
| `brokerEmail` | string \| null |  | Property broker email address. Not published on listing pages, so empty on listing rows; agency rows (rowTypes: ["agency"]) carry the public brokerage email in email and emails. |
| `brokerPhone` | string \| null |  | Property broker phone number when available; also included in phones. |
| `rera` | object \| null |  | Available permit number, authority name, license number and validation link. |
| `phones` | array \| null |  | Available contact numbers with value and type: mobile, landline or whatsapp. |
| `emails` | array \| null |  | Available email addresses with value and type. Property Finder does not publish email addresses on listing or agent pages, so this list is empty on listing and agent rows; agency rows (rowTypes: ["agency"]) include the public brokerage email when published. |
| `person` | object \| null |  | Agent name and role when supplied. |
| `org` | object \| null |  | Property brokerage name, ID and license when supplied. |
| `web` | object \| null |  | Listing website link and available agent social links. |
| `leadSource` | string \| null |  | Contact source category: search, detail or entity. |
| `leadReveal` | string \| null |  | Contact visibility label: visible. |
| `leadAbsences` | object \| null |  | Reasons for missing contact fields, keyed by field name. Each reason is not_verified, not_on_list_page or unavailable_structural, alone or followed by an English note in parentheses. unavailable_structural means Property Finder does not publish that field on this surface, such as emails on listing and agent rows; agency rows expose public brokerage emails and phone numbers when published. |
| `enrichment` | object \| null |  | Optional location insights and transaction context inside a listing row. Included when requested; lists are capped and are not complete historical records. |
| `listedDate` | string \| null |  |  |
| `lastRefreshedAt` | string \| null |  |  |
| `listingLevel` | string \| null |  | Listing promotion level when supplied. |
| `isVerified` | boolean \| null |  |  |
| `isFeatured` | boolean \| null |  |  |
| `isPremium` | boolean \| null |  |  |
| `isSpotlight` | boolean \| null |  |  |
| `isExclusive` | boolean \| null |  | Whether the listing is marked exclusive. |
| `isDirectFromDeveloper` | boolean \| null |  |  |
| `isNewConstruction` | boolean \| null |  |  |
| `isBrokerProjectProperty` | boolean \| null |  |  |
| `isGreatValue` | boolean \| null |  |  |
| `isHighDemand` | boolean \| null |  |  |
| `isLuxe` | boolean \| null |  |  |
| `isPriceDrop` | boolean \| null |  |  |
| `hasView360` | boolean \| null |  |  |
| `videoUrl` | string \| null |  |  |
| `scrapedAt` | string |  | Collection timestamp in UTC, formatted as ISO 8601. |
| `rowType` | string \| null |  | Entity type of the row: listing, agent, agency or project. Listing rows may omit it. |
| `pricePerAreaUnit` | string \| null |  | Area unit for pricePerArea, such as sqft or sqm. |
| `pricePerAreaPlot` | number \| null |  | Price per unit of plot area when supplied. |
| `licenses` | array \| null |  | Available licence records for the listing, agent or agency. |
| `agentLicenseNo` | string \| null |  | Agent licence number when supplied. |
| `zoneName` | string \| null |  | Regulatory zone name when supplied. |
| `verifiedByOwner` | boolean \| null |  | Whether the owner has verified the listing. |
| `similarPriceTransactions` | array \| object \| null |  | Recent transactions at a similar price, when supplied by the listing. |
| `deliveryDate` | string \| null |  | Expected handover date for off-plan listings or projects. |
| `bedroomId` | string \| number \| null |  | Property Finder bedroom identifier. |
| `agentAvgScore` | number \| string \| null |  | Average review score of the listing agent. |
| `agentReviewCount` | number \| string \| null |  | Number of reviews of the listing agent. |
| `contentHash` | string \| null |  | Hash of the row content, used by incremental monitoring to detect changes. |
| `firstSeenAt` | string \| null |  | UTC timestamp when this row was first seen under the stateKey. |
| `lastSeenAt` | string \| null |  | UTC timestamp when this row was last seen under the stateKey. |
| `changeStatus` | string \| null |  | Incremental monitoring status against the previous stateKey snapshot: new, changed, unchanged or expired. |
| `status` | string \| null |  | Row status; expired when the row disappeared since the previous stateKey snapshot. |
| `agentId` | string \| number \| null |  | Agent identifier (agent rows, or the listing agent). |
| `agencyId` | string \| number \| null |  | Agency or property broker identifier. |
| `projectId` | string \| number \| null |  | New-project identifier. |
| `name` | string \| null |  | Name of the agent, agency or project. |
| `slug` | string \| null |  | Property Finder slug of the entity. |
| `urlSlug` | string \| null |  | URL path slug of the entity page. |
| `position` | string \| null |  | Agent job title when supplied. |
| `bio` | string \| null |  | Agent or agency profile text when supplied. |
| `nationality` | string \| null |  | Agent nationality when supplied. |
| `languages` | array \| string \| null |  | Languages the agent speaks. |
| `experienceSince` | string \| number \| null |  | Year or date the agent started in real estate. |
| `licenseNumber` | string \| null |  | Agent or agency licence number when supplied. |
| `licenseLabel` | string \| null |  | Name of the licence or issuing authority. |
| `averageRating` | number \| string \| null |  | Average review rating of the agent or agency. |
| `reviewCount` | number \| string \| null |  | Number of reviews of the agent or agency. |
| `totalProperties` | number \| string \| null |  | Number of active listings of the agent or agency. |
| `totalAgents` | number \| string \| null |  | Number of agents in the agency. |
| `totalSuperAgents` | number \| string \| null |  | Number of SuperAgents in the agency. |
| `totalBranches` | number \| string \| null |  | Number of agency branches. |
| `transactionsCount` | number \| string \| null |  | Number of transactions reported for the agent or agency. |
| `developer` | object \| string \| null |  | Project developer details. |
| `developerName` | string \| null |  | Project developer name. |
| `startingPrice` | number \| null |  | Lowest starting price of a project, in the market currency. |
| `minResalePrice` | number \| null |  | Lowest resale price of a project, in the market currency. |
| `priceRange` | object \| array \| string \| null |  | Project price range. |
| `constructionPhase` | string \| null |  | Project construction phase. |
| `constructionProgress` | number \| null |  | Project construction progress, in percent. |
| `salesPhase` | string \| null |  | Project sales phase. |
| `downPaymentPercentage` | number \| null |  | Project down payment, in percent. |
| `paymentPlans` | array \| object \| null |  | Project payment plans. |
| `bedrooms` | array \| string \| null |  | Bedroom options available in a project. |
| `propertyTypes` | array \| string \| null |  | Property types available in a project. |
| `imageUrl` | string \| null |  | Main image or photo of the agent or project. |
| `logoUrl` | string \| null |  | Agency or developer logo. |
| `email` | string \| null |  | Public email address of an agency row when Property Finder publishes it. Empty on listing and agent rows. |
| `phone` | string \| null |  | Public phone number of the agent or agency when published. |

## Sample preview

All 3 rows of the free sample, one column per line; personal contact columns removed and emails masked. [Full sample CSV](https://shop.opendata.best/samples/property-finder-listings.csv)

| Column | Row 1 | Row 2 | Row 3 |
|---|---|---|---|
| `id` | 171505912 | 158263815 | 178280528 |
| `listingId` | V326Y1WPF884585KY794YKTRJM | 7XHE472GE84Y7NNBKPN09YVSA8 | NAKGJMKA93ACXJMYTG9FYW2SSG |
| `reference` | V326Y1WPF884585KY794YKTRJM | SC 205 - 8 Blvd Walk 3005 Sale | MPSP-91680 |
| `url` | https://www.propertyfinder.ae/en/plp/buy/apartment-for-sale-dubai-downtown-duba… | https://www.propertyfinder.ae/en/plp/buy/apartment-for-sale-dubai-downtown-duba… | https://www.propertyfinder.ae/en/plp/buy/apartment-for-sale-dubai-downtown-duba… |
| `source` | propertyfinder | propertyfinder | propertyfinder |
| `sourceLayer` | api | api | api |
| `market` | AE | AE | AE |
| `country` | AE | AE | AE |
| `channel` | BUY | BUY | BUY |
| `category` | apartment | apartment | apartment |
| `categoryId` | 1 | 1 | 1 |
| `offeringType` |  |  |  |
| `title` | Higher Floor \| Burj View \| Vacant \|Fully Furnished | Great investment \| Large Layout \| Fully Furnished | Motivated Seller \| Best Layout \| Burj Khalifa View |
| `description` |  |  |  |
| `propertyType` | Apartment | Apartment | Apartment |
| `propertyTypeId` |  |  |  |
| `priceAmount` | 2300000 | 1550000 | 4600000 |
| `currency` | AED | AED | AED |
| `pricePeriod` | sell | sell | sell |
| `priceHidden` |  |  |  |
| `pricePerArea` | 1706 | 1655 | 3412 |
| `pricePerAreaUnit` | sqft | sqft | sqft |
| `pricePerAreaPlot` |  |  |  |
| `numBedrooms` | 2 | 1 | 2 |
| `numBathrooms` | 3 | 1 | 3 |
| `size` | 1348 | 936 | 1348 |
| `sizeUnit` | sqft | sqft | sqft |
| `plotSize` |  |  |  |
| `plotSizeUnit` |  |  |  |
| `furnished` |  |  |  |
| `completionStatus` | completed | completed | off_plan |
| `numberOfCheques` |  |  |  |
| `rentalAvailabilityDate` |  |  |  |
| `serviceFeePerSqft` |  |  |  |
| `utilitiesPriceType` | notSelected | notSelected | notSelected |
| `paymentMethods` |  |  |  |
| `propertyDetails` |  |  |  |
| `regulatoryDetails` |  |  |  |
| `floorPlans` | [{"unit_number":"","dimension":"2d","image_url":"https://static.shared.property… | [] | [{"unit_number":"","dimension":"2d","image_url":"https://static.shared.property… |
| `detailPropertyType` |  |  |  |
| `detailPropertySize` |  |  |  |
| `detailCategory` |  |  |  |
| `detailPropertyAge` |  |  |  |
| `detailPlotLength` |  |  |  |
| `detailPlotWidth` |  |  |  |
| `detailStreetWidth` |  |  |  |
| `detailStreetDirection` |  |  |  |
| `detailPlotNumber` |  |  |  |
| `detailLandNumber` |  |  |  |
| `detailServiceFee` |  |  |  |
| `regulatoryReference` |  |  |  |
| `regulatoryBrokerLicense` |  |  |  |
| `regulatoryZoneName` |  |  |  |
| `regulatoryPermitNumber` |  |  |  |
| `address` | {"full":"Burj Views A, Burj Views, Downtown Dubai, Dubai","street":null,"unit":… | {"full":"8 Boulevard Walk, Downtown Dubai, Dubai","street":null,"unit":null,"lo… | {"full":"The St. Regis Residences - Tower 2, St Regis The Residences, Downtown … |
| `locationId` | 2725 | 2732 | 18079 |
| `locationSlug` |  |  |  |
| `locationPath` |  |  |  |
| `locationTree` | [{"id":"1","name":"Dubai","slug":null,"type":null,"level":"0"},{"id":"41","name… | [{"id":"1","name":"Dubai","slug":null,"type":null,"level":"0"},{"id":"41","name… | [{"id":"1","name":"Dubai","slug":null,"type":null,"level":"0"},{"id":"41","name… |
| `latitude` | 25.18984031677246 | 25.19110679626465 | 25.194412231445312 |
| `longitude` | 55.281005859375 | 55.2699089050293 | 55.270423889160156 |
| `geo` | {"lat":25.18984031677246,"lng":55.281005859375} | {"lat":25.19110679626465,"lng":55.2699089050293} | {"lat":25.194412231445312,"lng":55.270423889160156} |
| `images` | ["https://static.shared.propertyfinder.ae/media/images/listing/V326Y1WPF884585K… | ["https://static.shared.propertyfinder.ae/media/images/listing/7XHE472GE84Y7NNB… | ["https://static.shared.propertyfinder.ae/media/images/listing/NAKGJMKA93ACXJMY… |
| `imagesCount` | 20 | 10 | 10 |
| `amenities` | [] | [] | [] |
| `broker` | {"id":"5704","name":null,"slug":null,"email":null,"phone":null,"logo":"https://… | {"id":"7219","name":null,"slug":null,"email":null,"phone":null,"logo":"https://… | {"id":"817","name":null,"slug":null,"email":null,"phone":null,"logo":"https://s… |
| `client` | {"id":"5704","name":null,"email":null,"phone":null,"slug":null} | {"id":"7219","name":null,"email":null,"phone":null,"slug":null} | {"id":"817","name":null,"email":null,"phone":null,"slug":null} |
| `contactOptions` | [{"type":"email","value":null,"link":"mailto:","isDid":false},{"type":"phone","… | [{"type":"email","value":null,"link":"mailto:","isDid":false},{"type":"phone","… | [{"type":"email","value":null,"link":"mailto:","isDid":false},{"type":"phone","… |
| `agentAvgScore` |  | 4.4 | 4.5 |
| `agentReviewCount` |  | 8 | 2 |
| `agentLicenseNo` |  |  |  |
| `brokerEmail` |  |  |  |
| `brokerPhone` |  |  |  |
| `rera` |  |  |  |
| `org` | {"name":null,"id":"5704","license":null} | {"name":null,"id":"7219","license":null} | {"name":null,"id":"817","license":null} |
| `web` | {"website":"https://www.propertyfinder.ae/en/plp/buy/apartment-for-sale-dubai-d… | {"website":"https://www.propertyfinder.ae/en/plp/buy/apartment-for-sale-dubai-d… | {"website":"https://www.propertyfinder.ae/en/plp/buy/apartment-for-sale-dubai-d… |
| `leadSource` | search | search | search |
| `leadReveal` | visible | visible | visible |
| `leadAbsences` | {"address.unit":"not_verified","emails":"Not on source: contact_options[email] … | {"address.unit":"not_verified","emails":"Not on source: contact_options[email] … | {"address.unit":"not_verified","emails":"Not on source: contact_options[email] … |
| `listedDate` | 2026-11-10T11:40:47Z | 2026-10-12T13:31:21Z | 2026-11-25T12:58:42Z |
| `lastRefreshedAt` |  |  |  |
| `listingLevel` |  |  |  |
| `isVerified` | true | true | true |
| `isFeatured` | false | false | false |
| `isPremium` | true | false | true |
| `isSpotlight` | true | true | true |
| `isExclusive` | false | false | false |
| `isDirectFromDeveloper` | false | false | false |
| `isNewConstruction` | false | false | false |
| `isBrokerProjectProperty` |  |  |  |
| `isGreatValue` | false | false | false |
| `isHighDemand` | false | false | true |
| `isLuxe` | false | false | false |
| `isPriceDrop` | false | false | false |
| `hasView360` |  |  |  |
| `videoUrl` |  |  |  |
| `licenses` |  |  |  |
| `zoneName` |  |  |  |
| `verifiedByOwner` |  |  |  |
| `similarPriceTransactions` |  |  |  |
| `deliveryDate` |  |  |  |
| `bedroomId` |  |  |  |
| `scrapedAt` | 2026-11-27T01:13:13.531798+00:00 | 2026-11-27T01:13:13.531987+00:00 | 2026-11-27T01:13:13.532109+00:00 |
| `price` | AED 2,300,000 | AED 1,550,000 | AED 4,600,000 |
| `quality` | {"missingFields":{"emails":"not_present"},"evidence":{"emails":"contact_options… | {"missingFields":{"emails":"not_present"},"evidence":{"emails":"contact_options… | {"missingFields":{"emails":"not_present"},"evidence":{"emails":"contact_options… |
| `rowType` | listing | listing | listing |
| `status` | active | active | active |
| `firstSeenAt` | 2026-11-27T01:13:13.531798+00:00 | 2026-11-27T01:13:13.531987+00:00 | 2026-11-27T01:13:13.532109+00:00 |
| `lastSeenAt` | 2026-11-27T01:13:13.158131+00:00 | 2026-11-27T01:13:13.158131+00:00 | 2026-11-27T01:13:13.158131+00:00 |
| `contentHash` | 6a79023ed5bc5bf9 | 6635995eba8767a1 | 1209463393e46f58 |
| `changeStatus` | new | new | new |
| `addressCheck` | {"status":"ok","precision":"district","countryCode":"AE","distanceKm":12.84,"re… | {"status":"ok","precision":"district","countryCode":"AE","distanceKm":13.27,"re… | {"status":"ok","precision":"district","countryCode":"AE","distanceKm":13.6,"ref… |

Published contact details can be empty; the sample hides agent names and phone numbers.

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
Use the OpenData MCP server to collect Property Finder Listings data. Request: Country site: United Arab Emirates; City, community or tower: Dubai; For sale or for rent: Homes for sale. Return up to 20 rows (one row per entity) as a table with these columns: id, listingId, reference, url, source, sourceLayer, market, country, channel, category. Tell me how many rows were delivered and what they cost before showing them.
```

**Prompt to analyse the CSV**

```text
I attached a CSV export of Property Finder Listings (112 columns, one row per entity). Sort by asking price to compare properties in your chosen area. Filter by bedroom count to compare homes of a similar size. Compare floor size and asking price across listings. Use only the values in the file and point out empty columns instead of guessing. Note: Published contact details can be empty; the sample hides agent names and phone numbers.
```

## n8n, Clay and Make

All three run `lentic_clockss/property-finder-uae-scraper` with your Apify token; cap spending with `maxTotalChargeUsd`.

**Apify API**

```bash
curl -X POST "https://api.apify.com/v2/acts/lentic_clockss~property-finder-uae-scraper/run-sync-get-dataset-items?maxTotalChargeUsd=1" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"locationSlug": "dubai", "market": "AE", "channel": "RENT", "propertyType": "apartment", "maxItems": 3}'
```

**n8n**: Apify node ([integration docs](https://docs.apify.com/platform/integrations/n8n)) → *Run an Actor and get dataset* → Actor `lentic_clockss/property-finder-uae-scraper` → paste the example input. Or the [n8n-nodes-opendata-actors](https://github.com/kaneliu120/n8n-nodes-opendata-actors) community node with *Max Total Charge (USD)* (`maxTotalChargeUsd`, default $1).

**Clay**: *Run Apify Actor* ([Clay × Apify](https://www.clay.com/integrations/data-provider/apify)); replace the `{{…}}` placeholder with a column reference.

```json
{
  "actorId": "lentic_clockss/property-finder-uae-scraper",
  "input": {
    "locationSlug": "dubai",
    "market": "AE",
    "channel": "RENT",
    "propertyType": "apartment",
    "maxItems": 3,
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

### How much does it cost to scrape Property Finder?

The Actor uses pay-per-event pricing. The start event costs $0.005 per allocated GB, with a minimum of one. At the default **256 MB**, a run incurs one $0.005 start event. Platform usage is included.

| Apify plan | Start at 256 MB | Price per row | Price per 1,000 rows |
| --- | --- | --- | --- |
| Free | $0.005 | $0.003 | $3.00 |
| Starter | $0.005 | $0.0027 | $2.70 |
| Scale | $0.005 | $0.0024 | $2.40 |
| Business | $0.005 | $0.0021 | $2.10 |
| Platinum | $0.005 | $0.0021 | $2.10 |
| Diamond | $0.005 | $0.0021 | $2.10 |

- `maxItems` applies to each search URL, or the configured search when `startUrls` is empty. It defaults to 70; larger requests are collected in parts of at most 70.
- Markets and property types within one configured search share its allowance. `maxPages` also limits how far a search goes.
- Free-plan runs are capped at 200 rows. The developer also limits Free-plan users to 10 runs of this Actor.
- The whole run is bounded by **Maximum cost per run** (`maxTotalChargeUsd` in the API).
- The Free plan includes **$5.00** in monthly usage credit (about **1,666 rows** at `$0.003` per row across Free-plan runs capped at 200 rows).

Example: a run delivering 3 rows at 256 MB on the Free plan costs $0.005 + 3 × $0.003 = **$0.014**. A run with no delivered rows has no row charges, but the start event can still be charged.

### Limitations

- Your place must match the country site, and your Property type must fit the residential or commercial sale or rental option.
- Saudi Arabia has no Townhouse or Penthouse option, and commercial choices include Office space, Retail, Shop, Showroom and Warehouse.
- Published agent, broker and listing-client details can be empty; no messages are sent and no account is needed.
- You can order 1 to 60,000 rows, with 200, 1,000 and 5,000 as presets, but fewer arrive if fewer listings match.

- Coverage is limited to the five listed markets.
- Available fields and property categories differ by market and listing.
- Listing locations are not verified door-level addresses; broker office addresses can appear as fallbacks.
- Insight and transaction lists are capped, not complete histories.
- Listings change between runs; search order affects which rows are delivered.
- `deliveryDateGte` and `deliveryDateLte` filter project handover dates.

## FAQ

**What information is in the Property Finder listings file?**

Each row describes a property, its country site, sale or rental status, asking price and size. You get its address, photos and listing link. Plot size and published agent or broker contacts appear when the site shows them and can be empty. The sample on this page shows the exact column names.

**How do I order Property Finder listings for Downtown Dubai or Riyadh?**

Pick the Country site (United Arab Emirates, Saudi Arabia, Egypt, Bahrain or Qatar), type a City, community or tower such as Downtown Dubai, Riyadh or Doha, and choose Homes for sale, Homes for rent, Commercial property for sale or Commercial property for rent. If you like, also pick a Property type; to keep only listings with a published agent email address, filter that column in the file.

**Is an agent email included for every Property Finder listing?**

No. Only listings where the agent or broker published contact details include their email addresses or phone numbers; the rest stay blank. Coverage is public Property Finder listings in the UAE, Saudi Arabia, Egypt, Bahrain and Qatar. You can order any whole number of rows from 1 to 60,000, with 200, 1,000 and 5,000 as presets, and fewer arrive if fewer listings match.

**Can I build an agent contact list for Downtown Dubai sales from Property Finder?**

Yes. Order Downtown Dubai with United Arab Emirates as the Country site and Homes for sale, then keep rows with a published agent email address. You can compare property prices, types and sizes beside available agent and broker contact details. These details can be empty. You can contact agents yourself, but no messages or bookings are made on your behalf.

**How long does a Property Finder order take?**

Property Finder listings for your area and market are collected after payment. Most orders arrive within 24–48 hours of paying, and every order within 72 hours; you download the CSV from your order page. If fewer listings match than the rows you paid for, the amount for the missing rows is credited to your account balance automatically.

**Is it legal to scrape Property Finder?**

This Actor collects public listing data. You are responsible for Property Finder's terms and applicable data protection laws. Personal data needs a lawful basis; public visibility alone does not remove that.

**Why did my run end as ABORTED?**

A timeout ends SUCCEEDED with partial results, so ABORTED means someone aborted the run. Use Abort gracefully to keep collected rows and get a cursor.

**How many results can I get?**

Request 1–2,000 rows per input with maxItems , subject to matching listings, maxPages , your maximum cost and plan limits. The requested count is a ceiling, not a guarantee.

**Why are some fields empty?**

Listing and agent rows never include emails, because Property Finder does not publish them there; use agency rows for public brokerage emails. Coordinates, permits and descriptions also vary by listing, and optional details are off by default.

**Why do `leadAbsences` reasons look different from earlier runs?**

Since November 2026 each reason is an English code, sometimes followed by a note in parentheses, such as not_on_list_page (linkedinAddress is only on the agent page) . Filter on the code before the parenthesis. not_verified means the run did not find the value; it does not prove Property Finder lacks it. unavailable_structural means Property Finder does not publish that field on this kind of page, such as emails on listing and agent rows.

**Why did my Free-plan run stop after 10 runs?**

The Actor's developer sets a 10-run allowance for Free-plan users. A status message explains when it is exhausted. Paid plans are not subject to this developer-set run limit.

**Can I scrape Bahrain and Qatar together?**

Yes. Use markets: ["BH", "QA"] and a target such as keywords . Both markets share the configured search's maxItems allowance; they do not each receive the full limit.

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
- [PropertyGuru Listings | Singapore & Malaysia Real Estate](propertyguru-com.md)
- [realestate.com.au Listings | AU Sale, Rent & Sold Properties](ealestate-com-au.md)
- [Realtor.ca Canadian Listings | MLS Residential Sale & Rent](realtor-ca.md)
- [Realtor.com Agents | Directory Profiles & Office Phone](realtor-com-agents.md)
- [Realtor.com US Listings | Sale & Rent Prices, Beds & MLS](realtor-com.md)
- [Rightmove UK Listings | UK Residential Sale & Rent](rightmove-com.md)
- [SeLoger France Property Listings | Prices, Rooms & DPE](seloger-com.md)
- [SUUMO Japan Property Listings | Rent & Sale Homes](suumo-com.md)
- [Zillow US Home Listings | Prices, Comps & Zestimates](zillow-com.md)
- [Zonaprop Argentina Listings | Prices, Expensas & Area](zonaprop-com-ar.md)
- [Zoopla UK Property Listings | Sale, Rent & Sold Prices](zoopla-co-uk.md)
- [Zumper US Rental Listings | Rent Ranges, Beds & Phones](zumper-com.md)

_Generated 2026-11-30 from the live shop catalog, the Actor schemas and README, and the channel configs. Every link returned HTTP 200 when generated._
