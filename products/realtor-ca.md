# Realtor.ca Canadian Listings | MLS Residential Sale & Rent

**Realtor.ca 加拿大房源表｜住宅买卖与租赁**

Real estate / 房产 · Source: realtor.ca · Full web page: [https://kaneliu120.github.io/datasets/realtor-ca/](https://kaneliu120.github.io/datasets/realtor-ca/)

This product delivers public Realtor.ca residential MLS listings from across Canadian provinces as a CSV, collected for the city and sale or rent status you give.

| | |
|---|---|
| Coverage | Canadian MLS homes for sale and rent from Realtor.ca with property attributes, pricing and broker details, one row per entity. |
| Collection modes | For-sale listings, Rental listings, Sale and rent together |
| Row contract | 1 row = 1 entity. Each row is one public Realtor.ca residential listing for the Canadian city and province you enter. |
| Output fields | 92 documented; free sample has 88 columns, collected 2026-11-27 |
| Order size | 1–70,000 rows per shop order (default 200) |

## Where to get it

| Channel | Link |
|---|---|
| OpenData Shop | [Order as CSV or Excel (English product page)](https://shop.opendata.best/products/realtor-ca-listings) |
| OpenData Shop | [中文商品页](https://shop.opendata.best/products/realtor-ca-listings?lang=zh) |
| Free sample | [Online sample preview](https://shop.opendata.best/samples/realtor-ca-listings) |
| Free sample | [Download the sample CSV (no login)](https://shop.opendata.best/samples/realtor-ca-listings.csv) |
| Claude | [Connect Claude to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-claude) |
| Gemini | [Connect Gemini CLI to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-gemini) |
| MCP gateway | [OpenAPI description of this source's MCP tool](https://ai.opendata.best/s/realtor-ca/openapi.json) |
| Apify Store | [Apify Actor realtor-ca-scraper](https://apify.com/lentic_clockss/realtor-ca-scraper) |
| RapidAPI | [RapidAPI listing (Global Real Estate Data team)](https://rapidapi.com/opendata-best-global-real-estate-data/api/realtor-ca-canadian-mls-property-listings) |
| n8n | [n8n-nodes-opendata-actors (OpenData Catalog node, source realtor-ca)](https://www.npmjs.com/package/n8n-nodes-opendata-actors) |
| Wiki | [Encyclopedia article for this Actor / Worker](https://kaneliu120.github.io/wiki/actors/realtor-ca/) |
| Wiki | [Directory of all public Apify Actors and Workers](https://kaneliu120.github.io/wiki/apify-actors/) |
| Hugging Face | [Sample CSV on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/samples/realtor-ca-listings.csv) |
| Hugging Face | [Product documentation on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/products/realtor-ca.md) |
| Web page | [https://kaneliu120.github.io/datasets/realtor-ca/](https://kaneliu120.github.io/datasets/realtor-ca/) |

MCP endpoint for this source: `https://ai.opendata.best/s/realtor-ca/mcp` · all sources: `https://ai.opendata.best/mcp` (MCP clients only).

## Overview

You get a file with one row per residential listing, read from public Realtor.ca pages for your chosen Canadian city and province.

You can compare asking prices in CAD, bedroom and bathroom counts and floor area in square feet. Addresses, neighborhoods and map positions help you compare locations. Photos, property features and listing links help you review homes, and MLS numbers identify the listings. Published agent names and phone numbers may be included. Public emails appear only when available and can be empty.

Coverage includes public residential listings across Canadian provinces.

### What the file contains

- **Home and location.** You can see the home type, address and neighborhood, with map positions and nearby amenities to help you compare locations.
- **Asking prices and size.** You can compare asking prices in CAD with bedroom and bathroom counts, floor area and available land and parking details.
- **Photos and listing details.** You get photos, descriptions, property features, MLS numbers and listing links to review the homes that interest you.
- **Agents and offices.** Published agent and office contacts may be included; emails appear when available and can be empty.

### What does Realtor.ca Scraper do?

Realtor.ca Scraper collects current Canadian property listings for market research, rental comparisons, and property shortlists. Each dataset row represents one listing. Enter a `location`, choose filters, and download the rows or use them in an application.

- **For sale:** `listingType: "sale"` returns properties offered for sale.
- **For rent:** `listingType: "rent"` returns rental listings.
- **Both:** `listingType: "both"` includes sale and rental listings within the same row limit.
- **Property categories:** `propertyTypeGroup` selects residential, commercial, or both groups. `propertySearchType` narrows residential searches.
- **Detail enrichment:** `enrichDetails` is on by default. It adds available remarks, photos, and contact details to the same listing row, not separate paid rows.
- **Sort and new listings only:** `sort` orders results by newest, oldest, or CAD price. `sinceTimestamp` returns only listings inserted at or after a UTC time, which suits repeat runs that pick up new listings.

Public search returns active for-sale and rental listings. Historical sold listings are not exposed on the public web API, so the Actor does not return sold prices or sale dates.

### What data can you extract from Realtor.ca?

One row contains the property and its available contact information; values vary by listing. Listing records do not expose plaintext email addresses on the public API, so `emails` is typically `[]` and the reason is recorded in `leadAbsences`.

| Field | Description | Example |
| --- | --- | --- |
| `listingId` | Realtor.ca listing identifier | `12345678` |
| `mlsNumber` | MLS listing number | `EXAMPLE123` |
| `name` | Listing address used as its name | `123 Example Street` |
| `listingType` | Sale or rental classification | `sale` |
| `propertyTypeGroup` | Requested property category | `residential` |
| `propertySearchType` | Requested residential subtype | `condo` |
| `listPrice` | Numeric list price or rent | `499000` |
| `priceDisplay` | Original price text, including rental period when supplied | `$2,400/Monthly` |
| `currency` | Price currency | `CAD` |
| `beds` | Bedroom text, including additional rooms | `2 + 1` |
| `bedsNumeric` | Sum of the bedroom numbers | `3` |
| `baths` | Numeric bathroom count | `2` |
| `sqft` | Numeric interior size; read with its unit | `900` |
| `sqftUnit` | Unit attached to the interior size | `sqft` |
| `buildingType` | Building category | `Apartment` |
| `ownership` | Ownership description | `Condominium/Strata` |
| `address` | Structured street, unit, city, province, and postal code | `{"street":"123 Example Street","unit":"4"}` |
| `geo` | Latitude and longitude when supplied | `{"lat":43.65,"lng":-79.38}` |
| `agentName` | Listing agent name | `Jane Doe` |
| `person` | Agent name and role | `{"name":"Jane Doe","role":"Salesperson"}` |
| `org` | Property brokerage name and identifier | `{"name":"Example Realty","id":"123"}` |
| `phones` | Public contact numbers and their types | `[{"value":"+1 555 0100","type":"Telephone"}]` |
| `emails` | Public email addresses, if supplied | `[]` |
| `web` | Available contact website and social links | `{"website":"https://example.com","socials":[]}` |
| `leadAbsences` | Reasons for missing contact fields | `{"emails":"gated"}` |
| `descriptionText` | Public property remarks when available | `Example property description.` |
| `imageUrls` | Delivered property photo URLs | `[]` |
| `roomDimensions` | Room list with level, type, and dimensions when supplied | `[{"type":"Kitchen","level":"Main level","dimensions":"10 ft x 12 ft"}]` |
| `parking` | Parking entries when supplied | `[{"name":"Attached Garage"}]` |
| `zoningType` | Zoning category when supplied | `Residential` |
| `zoningDescription` | Zoning text when supplied | `R2` |
| `history` | Price or status history supplied with the listing, if any | `[]` |
| `transactionTypeId` | Source transaction type code | `2` |
| `historicalDataIsCleared` | Whether the source cleared the listing's history | `false` |
| `insertedAt` | Time the listing was added, UTC ISO-8601 | `2026-11-01T14:30:00Z` |
| `insertedAtTicks` | Source insertion time as a tick count | `638662590000000000` |
| `listingUrl` | Link back to the listing | `https://www.realtor.ca/real-estate/12345678/example-property` |
| `source` | Source website | `realtor.ca` |
| `scrapedAt` | Collection timestamp | `2026-10-24T08:00:00+00:00` |

Other fields include `buildingStyle`, `storeys`, `landSize`, `parkingType`, `photoCount`.

### How to scrape Realtor.ca

1. Open Realtor.ca Scraper in Apify Console.
2. Enter a Canadian city and province in `location`, such as `Saskatoon, SK`.
3. Set `maxResults` to `3` for a small first run and choose any filters you need.
4. Click **Start**. Read the run status and wait for the final result.
5. Open the dataset and download the rows, or retrieve them through the API.

Empty input starts an example run for `Saskatoon, SK`, limited to 3 rows using the form's sample values. This is a billed run under the prices below, not a separate free preview. There is one location-search mode: filling `location` selects it automatically, with no `mode` field to set.

#### For-sale listings

Use `listingType: "sale"`, the default. Add `minPrice` or `maxPrice` to narrow the asking-price range in CAD. For condo-only searches, keep `propertyTypeGroup: "residential"` and select `propertySearchType: "condo"`.

#### Rental listings

Use `listingType: "rent"`. Read `priceDisplay` as well as `listPrice`, since rental price text may include a payment period. A city URL supplies the location; select the listing type explicitly rather than relying on the URL to choose rentals.

#### Sale and rent together

Use `listingType: "both"`. Sale and rental rows share the location's `maxResults` allowance. Selecting `propertyTypeGroup: "all"` also includes residential and commercial categories within that same allowance; it does not multiply the number of rows requested.

### What you can do with it

- Sort by asking price to compare homes in your chosen city.
- Filter by bedroom count to compare homes of a similar size.
- Compare floor area and asking prices across neighborhoods.

### Why use this Realtor.ca scraper?

- **Pay for delivered rows.** The row charge applies to listings written to the dataset, plus the separate start charge.
- **Keep delivered results.** A run that reaches its timeout delivers the rows collected so far and gives you a cursor to continue.
- **Compare like-for-like listings.** Use one city, a property category, and a CAD price range for a focused sample.
- **Keep missing values visible.** Unavailable details stay empty instead of being invented. Missing contact fields have reason codes.
- **No proxy setup.** Network access is handled by the Actor's control plane; no proxy configuration is required.

## 中文说明

每条是你填写的加拿大城市和省内一条公开的 Realtor.ca 住宅房源。选择“出售或出租”，还可选“房产类型”和“排序方式”，比较住宅和挂牌价。

你会得到一份文件，每条是一条住宅房源，来自你所选加拿大城市和省的 Realtor.ca 公开页面。

你可以比较 CAD 挂牌价、卧室数、浴室数和以平方英尺计的面积。地址、社区和地图位置方便比较地点。照片、房产特色和房源链接帮助你查看住宅，MLS 编号用于识别房源。可能包含已公布的经纪人姓名和电话号码。公开邮箱仅在可获得时提供，可能为空。

覆盖加拿大各省的公开住宅房源。

- **住宅与位置**：你可以查看住宅类型、地址和社区，以及地图位置和附近设施，便于比较地点。
- **挂牌价与面积**：你可以比较 CAD 挂牌价、卧室数、浴室数、面积，以及可获得的土地和停车信息。
- **照片与房源详情**：你会得到照片、介绍、房产特色、MLS 编号和房源链接，方便查看感兴趣的住宅。
- **经纪人与事务所**：可能包含已公布的经纪人和事务所联系方式；邮箱在可获得时提供，可能为空。

**用法**

- 按挂牌价排序，比较你所选城市的住宅。
- 按卧室数筛选，比较大小相近的住宅。
- 比较不同社区的面积和挂牌价。

**限制**

- 每个订单限一个城市，需附 2 个字母的省代码；只填省名不会搜索全省，无法识别的地点不返回记录。
- 不包含商业地产、经纪人未公开房源和房主私人联系方式。
- 已公布的经纪人联系方式也可能为空，包括邮箱地址。
- 可订购 1 至 70,000 条，预设为 200、1,000 和 5,000 条，但仅交付匹配房源。

## Input parameters

All 15 parameters of the Apify Actor `lentic_clockss/realtor-ca-scraper` (from its input schema).

| Parameter | Title | Type | Default / allowed | What it does |
|---|---|---|---|---|
| `location` | Location | string | — | Enter one Canadian city and province, such as Saskatoon, SK or Toronto, ON, or a Realtor.ca city page URL. Leave empty to use the three-row Saskatoon example. |
| `maxResults` | Max results per location | integer | default `70`; 1–200 | Most listing rows for this location input. Sale/rent and residential/commercial choices share that location's budget. Default 70; larger values are collected in parts of 70. The whole run stops at your maximum total charge. Free Apify plan: up to 200 rows per run and 10 runs of this Actor. |
| `listingType` | Listing type | string | default `"sale"`; one of `sale`, `rent`, `both` | Scrape for-sale listings, rentals, or both. |
| `propertyTypeGroup` | Property type group | string | default `"residential"`; one of `residential`, `commercial`, `all` | Choose residential, commercial, or both property groups. All groups share the location's maxResults allowance. |
| `propertySearchType` | Property search type | string | default `"any"`; one of `any`, `residential`, `recreational`, `condo`, `agriculture`, `parking`, `vacant_land`, `multi_family` | Choose a residential subtype, such as condo or vacant land. This filter is ignored for commercial or combined property groups; use any with those groups. |
| `minPrice` | Min price ($ CAD) | integer | 0–… | Optional minimum list price or rent in CAD. |
| `maxPrice` | Max price ($ CAD) | integer | 0–… | Optional maximum list price or rent in CAD. |
| `sort` | Sort order | string | default `"newest"`; one of `newest`, `oldest`, `price_asc`, `price_desc` | Order search results by newest listings first, oldest listings first, or CAD price. |
| `sinceTimestamp` | Inserted since (UTC) | string | default `""` | Optional UTC ISO-8601 timestamp (for example 2026-11-01T00:00:00Z) or unix epoch to return only listings inserted at or after that time. |
| `enrichDetails` | Enrich details | boolean | default `true` | Include available public remarks, extra photos, and additional contact details in each listing row. This is enabled by default and may take longer. |
| `detailConcurrency` | Detail concurrency | integer | default `1`; 1–4 | Number of listings enriched at the same time, from 1 to 4. Keep the default of 1 unless you need to adjust it. |
| `maxDetailFailRatio` | Max detail fail ratio | number | default `0.5`; 0–1 | Fail the run if the fraction of unsuccessful detail attempts exceeds this value, after at least two attempts. A value of 0.5 allows up to half of the attempts to fail. |
| `applicationId` | Developer test setting | string | default `""` | Leave empty. Used only by the developer for testing. |
| `workerBaseUrl` | Developer test URL | string | default `""` | Leave empty. Used only by the developer for testing. |
| `cursor` | Continue from cursor | string | — | Continue a run that stopped at its time limit or was aborted gracefully: paste RUN_SUMMARY.nextCursor from that run and keep the rest of the input the same. A cursor works once and is valid for 6 hours. Usually leave empty. |

### Example input

**Example input**

```json
{
  "location": "Saskatoon, SK",
  "listingType": "sale",
  "maxResults": 3
}
```

**Example input**

```json
{
  "location": "Toronto, ON",
  "listingType": "rent",
  "maxResults": 3
}
```

**Example input**

```json
{
  "location": "Calgary, AB",
  "listingType": "both",
  "propertyTypeGroup": "all",
  "maxResults": 5
}
```

## Output fields

| Field | Type | Title | Description |
|---|---|---|---|
| `listingId` | string |  |  |
| `mlsNumber` | string \| null |  |  |
| `name` | string |  |  |
| `listingType` | string |  |  |
| `listingUrl` | string |  |  |
| `source` | string |  |  |
| `scrapedAt` | string |  |  |
| `country` | string |  |  |
| `buildingType` | string \| null |  |  |
| `buildingStyle` | string \| null |  |  |
| `storeys` | number \| null |  |  |
| `landSize` | string \| null |  |  |
| `baths` | number \| null |  |  |
| `bathsHalf` | number \| null |  |  |
| `sqft` | number \| null |  |  |
| `floorArea` | number \| null |  |  |
| `parkingType` | string \| null |  |  |
| `imageUrls` | array |  |  |
| `photoCount` | number \| null | Delivered image count |  |
| `listingAddress` | string \| null | Listing street address |  |
| `phones` | array | Phones |  |
| `emails` | array | Emails |  |
| `address` | object \| null | Address |  |
| `geo` | object \| null | Geo coordinates |  |
| `person` | object \| null | Contact person |  |
| `org` | object \| null | Organization |  |
| `web` | object \| null | Web presence |  |
| `leadSource` | string \| null | Lead source |  |
| `leadReveal` | string \| null | Contact visibility |  |
| `leadAbsences` | object \| null | Missing contact details |  |
| `sqftUnit` | string \| null |  |  |
| `sqftRaw` | string \| null |  |  |
| `bathsRaw` | string \| null |  |  |
| `bathsHalfRaw` | string \| null |  |  |
| `floorAreaUnit` | string \| null |  |  |
| `floorAreaRaw` | string \| null |  |  |
| `landSizeValue` | number \| null |  |  |
| `landSizeUnit` | string \| null |  |  |
| `land` | object \| null |  |  |
| `business` | object \| null |  |  |
| `tags` | object \| null |  |  |
| `media` | array \| null |  |  |
| `openHouses` | array \| null |  |  |
| `virtualTour` | string \| object \| null |  |  |
| `amenities` | array \| null |  |  |
| `features` | array \| null |  |  |
| `neighborhood` | string \| null |  |  |
| `statusId` | number \| null |  |  |
| `distanceKm` | number \| null |  |  |
| `insertedAt` | string \| null |  |  |
| `photoChangedAt` | string \| null |  |  |
| `dataPrepInsertedAt` | string \| null |  |  |
| `hashCode` | string \| null |  |  |
| `lastUpdated` | string \| null |  |  |
| `uploadedBy` | string \| null |  |  |
| `uploadedByWebsite` | string \| null |  |  |
| `isNewListing` | boolean \| null |  |  |
| `urls` | object \| null |  |  |
| `alternateUrl` | string \| null |  |  |
| `type` | string \| null |  |  |
| `status` | string \| null |  |  |
| `authority` | string \| null |  |  |
| `propertyTypeGroup` | string \| null |  |  |
| `propertySearchType` | string \| null |  |  |
| `city` | string \| null |  |  |
| `state` | string \| null |  |  |
| `zipCode` | string \| null |  |  |
| `listPrice` | number \| null |  |  |
| `priceDisplay` | string \| null |  |  |
| `currency` | string \| null |  |  |
| `beds` | string \| null |  |  |
| `bedsNumeric` | number \| null |  |  |
| `ownership` | string \| null |  |  |
| `parkingSpaces` | number \| null |  |  |
| `latitude` | number \| null |  |  |
| `longitude` | number \| null |  |  |
| `imageUrl` | string \| null |  |  |
| `descriptionText` | string \| null |  |  |
| `timeOnRealtor` | string \| null |  |  |
| `agentName` | string \| null |  |  |
| `agentId` | string \| null |  |  |
| `officeName` | string \| null |  |  |
| `searchLocation` | string \| null |  |  |
| `enriched` | boolean |  |  |
| `historicalDataIsCleared` | boolean \| null |  |  |
| `transactionTypeId` | string \| null |  |  |
| `parking` | array \| null |  |  |
| `roomDimensions` | array \| null |  |  |
| `history` | array \| object \| null |  |  |
| `zoningType` | string \| null |  |  |
| `zoningDescription` | string \| null |  |  |
| `insertedAtTicks` | string \| null |  |  |

## Sample preview

All 3 rows of the free sample, one column per line; personal contact columns removed and emails masked. [Full sample CSV](https://shop.opendata.best/samples/realtor-ca-listings.csv)

| Column | Row 1 | Row 2 | Row 3 |
|---|---|---|---|
| `listingId` | 30550888 | 30550866 | 30550865 |
| `mlsNumber` | W14215022 | N14214998 | E14214996 |
| `name` | 310 - 3351 CAWTHRA ROAD | 197 GARDEN AVENUE | 1609 - 1470 MIDLAND AVENUE |
| `type` | Single Family | Single Family | Single Family |
| `status` | For Sale | For Sale | For Sale |
| `country` | CA | CA | CA |
| `authority` | CREA / Realtor.ca | CREA / Realtor.ca | CREA / Realtor.ca |
| `listingType` | sale | sale | sale |
| `propertyTypeGroup` | residential | residential | residential |
| `propertySearchType` | any | any | any |
| `listingUrl` | https://www.realtor.ca/real-estate/30550888/310-3351-cawthra-road-mississauga-a… | https://www.realtor.ca/real-estate/30550866/197-garden-avenue-richmond-hill-sou… | https://www.realtor.ca/real-estate/30550865/1609-1470-midland-avenue-toronto-do… |
| `listingAddress` | 310 - 3351 CAWTHRA ROAD | 197 GARDEN AVENUE | 1609 - 1470 MIDLAND AVENUE |
| `city` | Mississauga | Richmond Hill | Toronto |
| `state` | ON | ON | ON |
| `zipCode` | L5A 4N5 | L4C 6L8 | M1P 4Z4 |
| `listPrice` | 579000 | 1499000 | 424999 |
| `priceDisplay` | $579,000 | $1,499,000 | $424,999 |
| `currency` | CAD | CAD | CAD |
| `beds` | 2 | 4 + 2 | 2 |
| `bedsNumeric` | 2 | 6 | 2 |
| `baths` | 2 | 4 | 2 |
| `bathsHalf` |  | 1 |  |
| `bathsRaw` | 2 | 4 | 2 |
| `bathsHalfRaw` |  | 1 |  |
| `sqft` | 1000 | 2500 | 800 |
| `sqftUnit` | sqft | sqft | sqft |
| `sqftRaw` | 92.9023 m2 | 232.2557 m2 | 74.3218 m2 |
| `floorArea` | 1000 | 2500 | 800 |
| `floorAreaUnit` | sqft | sqft | sqft |
| `floorAreaRaw` | 1000+ sqft | 2500+ sqft | 800+ sqft |
| `ownership` | Condominium/Strata | Freehold | Condominium/Strata |
| `buildingType` | Apartment | House | Apartment |
| `buildingStyle` |  |  |  |
| `storeys` |  | 2 |  |
| `landSize` |  | 132.6 x 137.9 FT ; IRREGULAR |  |
| `landSizeValue` |  | 132.6 |  |
| `landSizeUnit` |  |  |  |
| `land` |  | {"SizeTotal":"132.6 x 137.9 FT ; IRREGULAR","Sewer":"Sanitary sewer"} |  |
| `business` |  |  |  |
| `tags` |  |  |  |
| `media` | [{"MediaCategoryId":"2","MediaCategoryURL":"https://sites.genesisvue.com/3351ca… |  |  |
| `openHouses` |  |  |  |
| `virtualTour` |  |  |  |
| `amenities` | ["Public Transit, Park"] | ["Golf Nearby"] | ["Hospital, Place of Worship, Public Transit"] |
| `features` | ["Balcony"] | ["Cul-de-sac, Wooded area, Ravine, Carpet Free"] | ["Carpet Free, In suite Laundry"] |
| `neighborhood` | Applewood | South Richvale | Dorset Park |
| `statusId` | 1 | 1 | 1 |
| `distanceKm` |  |  |  |
| `insertedAt` | 2026-11-27T00:59:53.407000+00:00 | 2026-11-27T00:56:48.620000+00:00 | 2026-11-27T00:54:59.790000+00:00 |
| `insertedAtTicks` | 639313379934070000 | 639313378086200000 | 639313376997900000 |
| `photoChangedAt` | 2026-11-27 12:59:53 AM | 2026-11-27 12:56:48 AM | 2026-11-27 12:54:59 AM |
| `dataPrepInsertedAt` | 2026-11-27T01:00:30.638000+00:00 | 2026-11-27T01:00:19.404000+00:00 | 2026-11-27T00:55:30.772000+00:00 |
| `hashCode` | -1135327798 | -1138783858 | -1138068132 |
| `lastUpdated` | 2026-11-26 7:59:53 PM | 2026-11-26 7:56:48 PM | 2026-11-26 7:54:59 PM |
| `uploadedBy` | Toronto Regional Real Estate Board | Toronto Regional Real Estate Board | Toronto Regional Real Estate Board |
| `uploadedByWebsite` | http://www.trebhome.com/ | http://www.trebhome.com/ | http://www.trebhome.com/ |
| `isNewListing` | true | true | true |
| `urls` | {"en":"https://www.realtor.ca/real-estate/30550888/310-3351-cawthra-road-missis… | {"en":"https://www.realtor.ca/real-estate/30550866/197-garden-avenue-richmond-h… | {"en":"https://www.realtor.ca/real-estate/30550865/1609-1470-midland-avenue-tor… |
| `alternateUrl` | https://sites.genesisvue.com/3351cawthrardsuite310 |  |  |
| `parkingType` | Underground, Garage | Attached Garage, Garage | Underground, Garage |
| `parkingSpaces` | 2 | 6 | 1 |
| `latitude` | 43.6020625 | 43.8353239 | 43.752394 |
| `longitude` | -79.6092081 | -79.4471893 | -79.2659658 |
| `imageUrl` | https://cdn.realtor.ca/listings/TS639313199934100000/reb82/highres/2/w14215022_… | https://cdn.realtor.ca/listings/TS639313198086230000/reb82/highres/8/n14214998_… | https://cdn.realtor.ca/listings/TS639313196997970000/reb82/highres/6/e14214996_… |
| `imageUrls` | ["https://cdn.realtor.ca/listings/TS639313199934100000/reb82/highres/2/w1421502… | ["https://cdn.realtor.ca/listings/TS639313198086230000/reb82/highres/8/n1421499… | ["https://cdn.realtor.ca/listings/TS639313196997970000/reb82/highres/6/e1421499… |
| `photoCount` | 26 | 49 | 27 |
| `historicalDataIsCleared` | false | false | false |
| `transactionTypeId` | 2 | 2 | 2 |
| `parking` | [{"Name":"Underground"},{"Name":"Garage"}] | [{"Name":"Attached Garage"},{"Name":"Garage"}] | [{"Name":"Underground"},{"Name":"Garage"}] |
| `roomDimensions` | [{"Type":"Living room","Width":"4 m","Length":"4.3 m","Level":"Main level","Dim… | [{"Type":"Living room","Width":"3.84 m","Length":"5.45 m","Level":"Main level",… | [{"Type":"Living room","Width":"3.53 m","Length":"6.93 m","Level":"Flat","Dimen… |
| `history` |  |  |  |
| `zoningType` |  |  |  |
| `zoningDescription` |  |  |  |
| `descriptionText` | A corner suite with two owned parking spots and a locker - near Trillium Health… | Motivated Seller! Great Opportunity To Own A Detached Home In The Prestigious S… | ALL UTILITIES INCLUDED IN THE MAINTENANCE FEES! Live Above It All at Midland & … |
| `timeOnRealtor` | 13 minutes | 13 minutes | 18 minutes |
| `officeName` | CENTURY 21 PARKLAND LTD. | SMART SOLD REALTY | REMAX YOUR COMMUNITY REALTY |
| `searchLocation` | Toronto, ON | Toronto, ON | Toronto, ON |
| `enriched` | true | true | true |
| `source` | realtor.ca | realtor.ca | realtor.ca |
| `scrapedAt` | 2026-11-27T01:13:26.475332+00:00 | 2026-11-27T01:13:26.475332+00:00 | 2026-11-27T01:13:26.475332+00:00 |
| `address` | {"street":"3351 CAWTHRA ROAD","unit":"310","locality":"Mississauga","region":"O… | {"street":"197 GARDEN AVENUE","unit":null,"locality":"Richmond Hill","region":"… | {"street":"1470 MIDLAND AVENUE","unit":"1609","locality":"Toronto","region":"ON… |
| `geo` | {"lat":43.6020625,"lng":-79.6092081} | {"lat":43.8353239,"lng":-79.4471893} | {"lat":43.752394,"lng":-79.2659658} |
| `org` | {"name":"CENTURY 21 PARKLAND LTD.","id":"50637"} | {"name":"SMART SOLD REALTY","id":"291881"} | {"name":"REMAX YOUR COMMUNITY REALTY","id":"300938"} |
| `web` | {"website":"http://www.c21parkland.com","socials":[]} | {"website":null,"socials":[]} | {"website":null,"socials":[]} |
| `leadSource` | detail | detail | detail |
| `leadReveal` | visible | visible | visible |
| `leadAbsences` | {"emails":"gated","socials":"not_verified"} | {"emails":"gated","web":"not_verified","socials":"not_verified"} | {"emails":"gated","web":"not_verified","socials":"not_verified"} |
| `addressCheck` | {"status":"ok","precision":"address","countryCode":"CA","distanceKm":0.07,"refe… | {"status":"ok","precision":"address","countryCode":"CA","distanceKm":0.02,"refe… | {"status":"ok","precision":"address","countryCode":"CA","distanceKm":0,"referen… |

Published agent names and phones are hidden in the sample; public emails are included only when available and can be empty.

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
Use the OpenData MCP server to collect Realtor.ca Canadian Listings data. Request: Canadian city and province: Toronto, ON; For sale or for rent: For sale. Return up to 20 rows (one row per entity) as a table with these columns: listingId, mlsNumber, name, type, status, country, authority, listingType, propertyTypeGroup, propertySearchType. Tell me how many rows were delivered and what they cost before showing them.
```

**Prompt to analyse the CSV**

```text
I attached a CSV export of Realtor.ca Canadian Listings (88 columns, one row per entity). Sort by asking price to compare homes in your chosen city. Filter by bedroom count to compare homes of a similar size. Compare floor area and asking prices across neighborhoods. Use only the values in the file and point out empty columns instead of guessing. Note: Published agent names and phones are hidden in the sample; public emails are included only when available and can be empty.
```

## n8n, Clay and Make

All three run `lentic_clockss/realtor-ca-scraper` with your Apify token; cap spending with `maxTotalChargeUsd`.

**Apify API**

```bash
curl -X POST "https://api.apify.com/v2/acts/lentic_clockss~realtor-ca-scraper/run-sync-get-dataset-items?maxTotalChargeUsd=1" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"location": "Saskatoon, SK", "listingType": "sale", "maxResults": 3}'
```

**n8n**: Apify node ([integration docs](https://docs.apify.com/platform/integrations/n8n)) → *Run an Actor and get dataset* → Actor `lentic_clockss/realtor-ca-scraper` → paste the example input. Or the [n8n-nodes-opendata-actors](https://github.com/kaneliu120/n8n-nodes-opendata-actors) community node with *Max Total Charge (USD)* (`maxTotalChargeUsd`, default $1).

**Clay**: *Run Apify Actor* ([Clay × Apify](https://www.clay.com/integrations/data-provider/apify)); replace the `{{…}}` placeholder with a column reference.

```json
{
  "actorId": "lentic_clockss/realtor-ca-scraper",
  "input": {
    "location": "{{Location}}",
    "listingType": "sale",
    "maxResults": 3
  }
}
```

**Make**: Apify *Run an Actor* ([integration docs](https://docs.apify.com/platform/integrations/make)) with *Run synchronously* → *Get Dataset Items* (`defaultDatasetId`) → Google Sheets / CRM.

## Pricing, billing and limits

- One delivered row = one billable unit on every channel. A confirmed empty result, an input error, a source failure or a timeout creates no billable rows.
- OpenData Shop: first 1,000 rows $5.00 per 1,000, additional rows $3.00 per 1,000, $1.00 minimum. Missing rows are credited to your account balance automatically ([refund policy](https://shop.opendata.best/pages/refund)).
- MCP gateway: $0.005 per delivered row (prepaid OpenData balance).

### How much does it cost to scrape Realtor.ca?

The Actor uses pay-per-event pricing. The start event costs $0.005 per allocated GB, with a minimum of one event. At the default memory of 256 MB, one normal run start costs $0.005. Platform usage is included in these prices.

| Apify plan | Start at 256 MB | Price per row | Price per 1,000 rows |
| --- | --- | --- | --- |
| Free | $0.005 | $0.0030 | $3.00 |
| Starter | $0.005 | $0.0030 | $3.00 |
| Scale | $0.005 | $0.0026 | $2.60 |
| Business | $0.005 | $0.0022 | $2.20 |
| Platinum | $0.005 | $0.0020 | $2.00 |
| Diamond | $0.005 | $0.0016 | $1.60 |

- `maxResults` applies to the single location input. Its default is 70; larger requests are collected in parts of 70, up to the schema maximum of 200.
- Free Apify plan users have a developer-set limit of 10 runs of this Actor and up to 200 rows per run.
- The whole run stops at the **Maximum cost per run** you set in run options, named `maxTotalChargeUsd` in the API. This is not an input field.
- The Apify Free plan includes **$5.00** in monthly usage credit (about **1,666 rows** at `$0.003` per row across Free-plan runs capped at 200 rows per run).

Example: one location delivering 5 rows on the Free plan at 256 MB costs `5 × $0.003 + $0.005 = $0.020`. The 1,000-row prices are comparison rates, not a promise that one run accepts 1,000 rows.

### Limitations

- Each order covers one city with a two-letter province code; a province name alone does not search the whole province, and unrecognized places return no rows.
- Commercial property, off-market broker listings and private homeowner contacts are excluded.
- Published agent contacts can be empty, including email addresses.
- You can order 1 to 70,000 rows, with 200, 1,000 and 5,000 as presets, but only matching listings are delivered.

- Covers Canadian Realtor.ca listings, not the separate US Realtor.com site.
- Accepts a city search, not arbitrary property URLs, agent profiles, or a list of cities.
- Searches current active inventory; sold listings are not available. `sinceTimestamp` filters by insertion time, not by sale date.
- City search areas and source result limits can omit properties. A sample is not a complete city inventory.
- Excessive detail failures can fail the run according to `maxDetailFailRatio`.
- Photos, size units, public remarks, and contact details vary by listing. Keep the supplied unit and price-period text when comparing rows.
- A plain (not graceful) abort stops the run immediately and delivers nothing.

## FAQ

**What information is in the Realtor.ca listings file?**

Each row describes a residential listing with its address, property type and sale or rental status. You can compare asking prices in CAD, room counts and floor area in square feet. MLS numbers identify listings, and photos and links help you review them. Published agent contacts may be included; emails can be empty. Homeowner contacts are excluded. The sample on this page shows the exact column names.

**How do I order Realtor.ca listings for Toronto or Vancouver?**

Name the Canadian city with its province code, for example Toronto, ON or Vancouver, BC, and the status, sale or rent. The form also takes an optional property type (for example Condo or apartment, or Vacant land) and an order of results (for example Newest first or Lowest price first).

**Does Realtor.ca data include commercial real estate?**

No: the file covers public residential listings across Canadian provinces, and commercial real estate is not offered. Off-market broker pocket listings are not included. You can order any whole number of rows from 1 to 70,000, with 200, 1,000 and 5,000 as presets; if fewer listings match your city, only those are delivered.

**Can I get 50 Toronto homes for sale from Realtor.ca?**

Yes. Order Toronto, ON with For sale and set the record count to 50. Each row gives asking price, room counts and floor area alongside the MLS number and agent name, so you can compare homes of similar size and quote the MLS number when you contact the listing agent yourself. Rental apartments in Vancouver, BC are ordered the same way with For rent.

**How long does a Realtor.ca listings order take?**

Realtor.ca listings for your city are collected after you pay. Most orders arrive within 24–48 hours of payment and all within 72 hours; the CSV is downloaded from your order page. If fewer residential listings match than the rows you paid for, the amount for the missing rows is credited to your account balance automatically, and a guest order passes the credit on once you sign in.

**Is it legal to scrape Realtor.ca?**

This Actor collects publicly available listing data. Comply with Realtor.ca/CREA terms and applicable privacy law.

**Why did my run end as ABORTED?**

Timed-out runs finish SUCCEEDED with partial rows and a cursor. ABORTED occurs only on ungraceful manual abort.

**How many results can I get?**

Request 1–200 rows per location (default 70). Available inventory, filters, charge limits, and Free plan caps (10 runs / 200 rows) determine actual delivery.

**Why are some fields empty?**

Listings vary in published details; inspect leadAbsences for missing contact reasons ( not_verified , gated , not_on_list_page , or Not on source: ). Plaintext agent emails are not exposed by the public API ( emails stays [] ). Since November 2026 leadAbsences uses English codes: gated replaces "\u95f8\u95e8\u9501" , not_verified replaces "\u672a\u9a8c\u8bc1" , and Not on source: marks explicitly empty source arrays.

**Can I collect commercial properties or only condos?**

Use propertyTypeGroup: "commercial" for commercial listings, or propertyTypeGroup: "residential" with propertySearchType: "condo" . Non-residential groups ignore residential subtypes.

**Can I search several cities in one run?**

No. location accepts one Canadian city or city page URL per run; create separate runs for separate cities.

**Will I receive agent email addresses?**

Listing records on the public API do not expose plaintext emails ( emails stays [] ), and the Actor does not submit contact forms.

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
