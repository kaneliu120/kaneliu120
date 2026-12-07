# Booli Sweden Homes | List Prices, Sold Prices & Agencies

**Booli 瑞典房源｜挂牌价、成交价与中介机构**

Real estate / 房产 · Source: booli.se · Full web page: [https://kaneliu120.github.io/datasets/booli-se/](https://kaneliu120.github.io/datasets/booli-se/)

Public Booli.se listings for a Swedish county or municipality, either homes for sale (till salu) or registered sold records (slutpriser), delivered as a CSV file with prices in SEK.

| | |
|---|---|
| Coverage | Swedish property listings, final sold prices, new construction and broker agencies from Booli.se, one row per entity. |
| Collection modes | For-sale listings, Sold prices, New construction, Agents, Agencies, Housing cooperatives and direct URLs |
| Row contract | 1 row = 1 entity. Each row is one public Booli home listing or registered sale in Sweden. |
| Output fields | 137 documented; free sample has 89 columns, collected 2026-11-27 |
| Order size | 1–100,000 rows per shop order (default 200) |

## Where to get it

| Channel | Link |
|---|---|
| OpenData Shop | [Order as CSV or Excel (English product page)](https://shop.opendata.best/products/booli-listings) |
| OpenData Shop | [中文商品页](https://shop.opendata.best/products/booli-listings?lang=zh) |
| Free sample | [Online sample preview](https://shop.opendata.best/samples/booli-listings) |
| Free sample | [Download the sample CSV (no login)](https://shop.opendata.best/samples/booli-listings.csv) |
| Claude | [Connect Claude to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-claude) |
| Gemini | [Connect Gemini CLI to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-gemini) |
| MCP gateway | [OpenAPI description of this source's MCP tool](https://ai.opendata.best/s/booli-se/openapi.json) |
| Apify Store | [Apify Actor booli-scraper](https://apify.com/lentic_clockss/booli-scraper) |
| x402 (USDC on Base) | [OpenAPI description, pay per row without an account](https://x402.opendata.best/s/booli-se/openapi.json) |
| RapidAPI | [RapidAPI listing (Regional Property Data team)](https://rapidapi.com/opendata-best-regional-property-data/api/booli-sweden-listings-sold-prices-and-agents) |
| APIHub.io gateway | [OpenAPI 3.0 description of the APIHub.io gateway](https://ah-booli-se.opendata.best/s/booli-se/openapi.json) |
| n8n | [n8n-nodes-opendata-actors (OpenData Catalog node, source booli-se)](https://www.npmjs.com/package/n8n-nodes-opendata-actors) |
| Wiki | [Encyclopedia article for this Actor / Worker](https://kaneliu120.github.io/wiki/actors/booli-se/) |
| Wiki | [Directory of all public Apify Actors and Workers](https://kaneliu120.github.io/wiki/apify-actors/) |
| Hugging Face | [Sample CSV on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/samples/booli-listings.csv) |
| Hugging Face | [Product documentation on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/products/booli-se.md) |
| Web page | [https://kaneliu120.github.io/datasets/booli-se/](https://kaneliu120.github.io/datasets/booli-se/) |

MCP endpoint for this source: `https://ai.opendata.best/s/booli-se/mcp` · all sources: `https://ai.opendata.best/mcp` (MCP clients only).

x402 pay-per-call endpoint: `https://x402.opendata.best/s/booli-se/v1/search` (402 quote, USDC on Base).

## Overview

You get a file with one row per home listing or registered sale, read from public Booli.se pages in Sweden. For-sale searches can also include new-construction projects.

You can compare room counts and living area, with addresses, photos and listing links. Prices in SEK include asking prices and Booli estimates, with prices per square meter. Registered sales can add sold prices and dates when Booli publishes them; these can be empty in for-sale rows. Agency and housing cooperative details help you group homes. Public agent names, phones and emails are included if listed.

### What the file contains

- **Homes and locations.** You get home descriptions, property types and addresses, with room counts, living area and map positions.
- **Prices and sales.** You can compare asking prices and estimates in SEK; sold prices, prices per square meter and sale dates appear if published and can be empty.
- **Agencies and cooperatives.** You get agency and housing cooperative details, with public agent names and contact details if listed.
- **Photos and listing links.** You get photos and listing links, with home numbers to match properties across searches.

### What does Booli Scraper do?

Booli Scraper collects public real-estate data from Booli.se in Sweden. Compare asking and sold prices, track new construction or collect agent information. Each row represents a listing, sold property, project, agent, agency or housing cooperative; `rowType` distinguishes them.

- **For sale:** `till-salu` searches active listings.
- **Sold prices:** `slutpriser` searches sale history with optional dates.
- **New construction:** `nyproduktion` searches new-build properties and projects.
- **Agents:** `maklare` searches agents by area.
- **Agencies:** `maklarbyra` collects an agency's agents from its slug, or agency records directly from `/maklarbyra/` URLs.
- **Housing cooperatives:** `brf` collects associations directly from `/bostadsrattsforening/` URLs or discovers them through area listings.

`enrichDetails` is on by default and adds available property details and public agent contacts to listing rows. `enrichHousingCoop` (off by default) adds the housing cooperative (BRF) record from Booli's GraphQL `housingCoop` data: organization number, year, unit counts, total loan, up to 8 years of `annualReports`, `documents` and `addresses` with 5-digit postcodes. Neither option adds a separately priced event.

### What data can you extract from Booli?

Fields vary by row type and source availability. `rowType` identifies the row category; `type` holds the property or entity type. Missing values remain empty.

#### Listings: `listing`

| Field | Description | Example |
| --- | --- | --- |
| `listingId` | Booli identifier | `1234567` |
| `listingUrl` | Source page | `https://www.booli.se/annons/1234567` |
| `name` | Property name or address label | `Example Street 12` |
| `streetAddress` | Street and house number | `Example Street 12` |
| `descriptiveAreaName` | Neighborhood or area | `Stockholm` |
| `listPrice` | Asking price in SEK | `4950000` |
| `priceDisplay` | Formatted asking price | `4 950 000 kr` |
| `rooms` | Number of rooms | `3` |
| `livingArea` | Living space in square meters | `75` |
| `objectType` | Property category | `Lägenhet` |
| `tenureForm` | Ownership form | `Bostadsrätt` |
| `firstPrice` / `listPriceChange` | First asking price and the latest single price change in SEK, when supplied | `null` |
| `priceInfo` | Booli's price note, with `label` and `description` | `null` |
| `estimate` | Booli's price estimate with range and accuracy, when available | `null` |
| `geo` | Latitude and longitude | `{"lat":59.33,"lng":18.06}` |
| `images` | Image URLs, capped by `imageLimit` | `[]` |

#### Sold properties: `sold`

| Field | Description | Example |
| --- | --- | --- |
| `soldPrice` | Recorded sale price in SEK | `5100000` |
| `soldDate` | Source sale date | `2026-09-15` |
| `soldSqmPrice` | Sale price per square meter | `68000` |
| `soldPriceType` | Source's sale-price classification | `null` |
| `soldPriceSource` | Where the sale price came from, when supplied | `null` |
| `soldAsUpcomingSale` | Sold before public listing, when supplied | `null` |

#### New construction: `project`

| Field | Description | Example |
| --- | --- | --- |
| `isNewConstruction` | New-build indicator | `true` |
| `phase` | Project phase, when supplied | `null` |
| `listPriceRange` | Available project price range | `null` |

#### Agents: `agent`

| Field | Description | Example |
| --- | --- | --- |
| `agentSlug` | Profile identifier | `jane.doe` |
| `agencyName` | Associated agency | `Example Agency` |
| `phones` | Available public telephone numbers | `[{"value":"+46 555 0100","type":"work"}]` |
| `emails` | Available public email addresses | `[{"value":"name@example.com","type":"work"}]` |
| `agentRating` / `agentReviewCount` | Public rating and review count, when available | `null` |
| `agentPremium` | Booli premium-profile flag, when supplied | `null` |
| `agentListingStatistics` | Agent's published listing statistics, when supplied | `null` |
| `leadAbsences` | Reasons contact fields are empty | `{}` |

#### Agencies: `agency`

| Field | Description | Example |
| --- | --- | --- |
| `agencySlug` | Agency page identifier | `example-agency` |
| `profileUrl` | Agency source page | `https://www.booli.se/maklarbyra/example-agency` |

#### Housing cooperatives: `housing_coop`

| Field | Description | Example |
| --- | --- | --- |
| `housingCoopId` | Association identifier | `47201` |
| `orgNumber` | Published organization number | `null` |
| `housingCoopYear` | Year from the BRF record | `null` |
| `residenceCount` | Reported number of homes | `42` |
| `housingCoopTotalLoan` | Total loan in SEK, when published | `null` |
| `annualReports` | Up to 8 years of annual-report figures and document IDs | `[]` |
| `documents` | Published documents with type, label and link | `[]` |
| `addresses` | Street addresses with 5-digit `postCode` | `[]` |

Sold and project rows also carry available property fields. Entity rows include `name` and source links. `leadAbsences` gives a reason, `not_on_list_page` (a search card; the agent or listing page carries it) or `not_verified` (often with a note), for each empty contact field except `web.website`, which Booli rows never fill.

### How to scrape Booli

1. Open Booli Scraper in Apify Console.
2. Enter `location`, `areaIds` or `detailUrls`, and choose `channel`.
3. Set `maxResults` to `3` for a small first run.
4. Click **Start** and wait for completion.
5. Download the dataset or read it through the API.

Empty input starts an example run for Stockholms län (`areaIds: [2]`), with `channel: "till-salu"` and at most 3 rows. Normal event prices still apply. A target field selects search or detail collection; it does not infer the channel. Choose `channel` explicitly for anything other than for-sale listings.

#### For-sale listings

Use `till-salu` with a Swedish location or area IDs. Add price, room or size filters as needed.

#### Sold prices

Use `slutpriser`. Set `minSoldDate` and `maxSoldDate` if needed; leaving them blank does not create a date window.

#### New construction

Use `nyproduktion` with an area. Results depend on available new-build listings and projects.

#### Agents

Use `maklare` with a location. Area results are not a complete national agent directory.

#### Agencies

For an agency's agent roster, set `maklarbyra` and put its agency slug, not a place name, in `areaSlug` or `location`. Agency `detailUrls` return agency records instead; without either, this channel uses the national agency index.

#### Housing cooperatives and direct URLs

Use `brf` with association URLs, or an area to discover associations linked to listings. Other supported detail paths include `/annons/`, `/bostad/`, `/maklare/` and `/maklarbyra/`; choose the matching channel. Detail URLs take priority over search fields; use one target form at a time.

### What you can do with it

- Filter by room count and living area to compare similar homes.
- Compare asking prices with Booli estimates where both are filled.
- Count listings by agency to compare the homes each one represents.

### Why use this Booli scraper?

- **Row-based billing:** row charges cover delivered rows, not attempted pages; a start fee also applies.
- **Partial results:** a run that reaches its timeout delivers the rows collected so far and gives you a cursor to continue.
- **Missing data stays missing:** unavailable contacts are not invented.
- **Several inputs:** supply multiple area IDs or detail URLs; duplicate identifiers are removed.
- **No proxy setup:** you do not need to set up proxies or supply a Booli account.

## 中文说明

每条是瑞典 Booli 的一套公开房源或一笔已登记交易。选择“在售房屋或成交价”和“瑞典省份或市镇”，还可设置“房产类型”和“最小居住面积（平方米）”。

你会得到一份文件，每条是一套房源或一笔已登记交易，来自瑞典 Booli.se 的公开页面。在售房屋搜索也可能包含新建项目。

你可以比较房间数和居住面积，查看地址、照片和房源链接。价格以 SEK 计，包括挂牌价、Booli 估价和每平方米价格。已登记交易可包含 Booli 已公布的成交价和日期；在售记录中这些信息可能留空。中介机构和住房合作社信息方便你给房屋分组。公开列出的经纪人姓名、电话和邮箱也会包含。

- **房屋与位置**：你会得到房屋介绍、房产类型、地址、房间数、居住面积和地图位置。
- **价格与交易**：可比较以 SEK 计的挂牌价和估价；成交价、每平方米价格和成交日期仅在公布时出现，也可能留空。
- **中介与合作社**：包含中介机构和住房合作社信息，以及公开列出的经纪人姓名和联系方式。
- **照片与房源链接**：包含照片、房源链接和房屋编号，方便对应不同搜索中的同一房产。

**用法**

- 按房间数和居住面积筛选，比较相似房屋。
- 挂牌价和 Booli 估价都有时，可将两者对照。
- 按中介机构统计房源数，比较各家代理的房屋。

**限制**

- 仅覆盖瑞典全国 Booli 的公开房源和已登记交易，不含 Hemnet；每单可订购 1 到 100,000 条。
- 表单没有住房合作社筛选，请在 Excel 中使用合作社信息；在售结果会包含部分新建项目记录。
- 不采集买卖双方联系方式和竞价记录；可能包含公开的房产经纪人联系方式。

## Input parameters

All 32 parameters of the Apify Actor `lentic_clockss/booli-scraper` (from its input schema).

| Parameter | Title | Type | Default / allowed | What it does |
|---|---|---|---|---|
| `channel` | Channel | string | default `"till-salu"`; one of `till-salu`, `slutpriser`, `nyproduktion`, `maklare`, `maklarbyra`, `brf`, `sale`, `sold`, `projects`, `agents` | Choose for-sale listings, sold prices, new construction, agents, agencies or housing cooperatives. An agency slug with maklarbyra returns that agency's agents. |
| `areaIds` | Area IDs | array | — | Booli area IDs to search. The example value [2] selects Stockholms län; repeated properties across areas are removed. |
| `location` | Location | string | — | Swedish place name or slug, such as Lund or goteborg. For listing and agent searches, this takes precedence over areaIds. |
| `areaSlug` | Area slug | string | — | Place slug for area searches. With channel maklarbyra, enter an agency slug instead to collect its agents. |
| `detailUrls` | Detail URLs | array | — | Booli detail URLs or listing IDs. Match channel to the target: property, agent, agency or housing cooperative; these targets take priority over area searches. |
| `objectType` | Object type | string | default `""` | Property category to match, such as Lägenhet (apartment), Villa (house), Radhus (terraced house) or Tomt/Mark (land). Leave empty for all categories. |
| `tenureForm` | Tenure form | string | default `""` | Ownership form to match, such as Bostadsrätt (cooperative ownership), Äganderätt (freehold) or Hyresrätt (rental tenure). This is not a separate rental-search mode. |
| `minListPrice` | Min list price (SEK) | integer | — | Minimum asking price in SEK for listing searches. |
| `maxListPrice` | Max list price (SEK) | integer | — | Maximum asking price in SEK for listing searches. |
| `minSoldPrice` | Min sold price (SEK) | integer | — | Minimum sale price in SEK for sold-property searches. |
| `maxSoldPrice` | Max sold price (SEK) | integer | — | Maximum sale price in SEK for sold-property searches. |
| `minRooms` | Min rooms | number | — | Minimum room count for property searches. |
| `maxRooms` | Max rooms | number | — | Maximum room count for property searches. |
| `minLivingArea` | Min living area (m²) | integer | — | Optional minimum living area in square meters. |
| `maxLivingArea` | Max living area (m²) | integer | — | Optional maximum living area in square meters. |
| `minPlotArea` | Min plot area (m²) | integer | — | Optional minimum plot area in square meters. |
| `maxPlotArea` | Max plot area (m²) | integer | — | Optional maximum plot area in square meters. |
| `minConstructionYear` | Min construction year | integer | — | Earliest construction year to include, from 1600 to 2100. |
| `maxConstructionYear` | Max construction year | integer | — | Latest construction year to include, from 1600 to 2100. |
| `minSoldDate` | Min sold date | string | — | Earliest sale date for slutpriser. Use YYYY-MM-DD or YYYYMMDD; leave empty for no lower date bound. |
| `maxSoldDate` | Max sold date | string | — | Latest sale date for slutpriser. Use YYYY-MM-DD or YYYYMMDD; leave empty for no upper date bound. |
| `isNewConstruction` | New construction only | boolean | — | When true, only include new construction listings. |
| `sort` | Sort | string | default `""` | Sort field, such as listPrice, published, livingArea, rooms, soldPrice, soldDate or listSqmPrice. Leave empty for the source order. |
| `ascending` | Ascending | boolean | default `false` | Use ascending order when a sort field is set. |
| `maxResults` | Max results per area or URL | integer | default `70`; 1–500 | Most rows for each area, location, or detail URL. Default 70; larger numbers are collected in parts of 70. All row types count together. The whole run stops at your maximum total charge. Free Apify plan: up to 200 rows per run and 10 runs of this Actor (limits set by the Actor developer). |
| `maxPages` | Max pages | integer | default `1`; 1–50 | Maximum search pages to collect, from 1 to 50. A low page limit can return fewer rows than maxResults. |
| `pageSize` | Rows per search page | integer | default `100`; 1–1000 | Rows requested per search page, from 1 to 1000. This stays fixed during pagination; maxResults limits delivered rows per input. |
| `enrichDetails` | Enrich details | boolean | default `true` | Include available property details and public agent contacts in listing rows. Enabled by default; missing contacts remain empty. |
| `enrichHousingCoop` | Enrich housing coop (BRF) | boolean | default `false` | When enabled, housing cooperative (BRF) data is fetched directly from Booli's GraphQL housingCoop record: name, organization number, year, unit and residence counts, total loan, up to 8 years of annual reports, documents and addresses with 5-digit Swedish postcodes. Fields the source does not publish stay empty. |
| `imageLimit` | Image limit | integer | default `5`; 0–20 | Maximum image URLs per listing, from 0 to 20. Set 0 to omit images. |
| `includeRaw` | Include raw source data | boolean | default `false` | Attach available source data to each row. Disabled by default; enabling it can increase row size. |
| `cursor` | Continue from cursor | string | — | Continue a run that stopped at its time limit or was aborted gracefully: paste RUN_SUMMARY.nextCursor from that run and keep the rest of the input the same. A cursor works once and is valid for 6 hours. Usually leave empty. |

### Example input

**Example input**

```json
{
  "location": "Lund",
  "channel": "till-salu",
  "maxResults": 3
}
```

**Example input**

```json
{
  "location": "goteborg",
  "channel": "slutpriser",
  "sort": "soldDate",
  "maxResults": 3
}
```

**Example input**

```json
{
  "areaIds": [
    2
  ],
  "channel": "nyproduktion",
  "maxResults": 3
}
```

## Output fields

| Field | Type | Title | Description |
|---|---|---|---|
| `name` | string \| null |  |  |
| `type` | string |  |  |
| `rowType` | string |  |  |
| `status` | string \| null |  |  |
| `country` | string |  |  |
| `authority` | string |  |  |
| `listingId` | string \| null |  |  |
| `booliId` | string \| null |  |  |
| `listingUrl` | string \| null |  |  |
| `channel` | string \| null |  |  |
| `priceDisplay` | string \| null |  |  |
| `descriptiveAreaName` | string \| null |  |  |
| `streetAddress` | string \| null |  |  |
| `agentSlug` | string \| null |  |  |
| `agencyName` | string \| null |  |  |
| `housingCoopId` | string \| null |  |  |
| `residenceCount` | integer \| string \| null |  |  |
| `residencesTruncated` | boolean \| null |  |  |
| `amenities` | array \| null |  |  |
| `images` | array \| null |  |  |
| `phones` | array \| null |  |  |
| `emails` | array \| null |  |  |
| `address` | object \| null |  |  |
| `geo` | object \| null |  |  |
| `person` | object \| null |  |  |
| `org` | object \| null |  |  |
| `web` | object \| null |  |  |
| `leadSource` | string \| null |  |  |
| `leadReveal` | string \| null |  |  |
| `leadAbsences` | object \| null |  |  |
| `url` | string \| null |  |  |
| `upstreamUrl` | string \| null |  |  |
| `profileUrl` | string \| null |  |  |
| `sourceType` | string \| null |  |  |
| `entityType` | string \| null |  |  |
| `sourceLayer` | string \| null |  |  |
| `listingType` | string \| null |  |  |
| `title` | string \| null |  |  |
| `source` | object \| null |  |  |
| `apartmentNumber` | number \| string \| null |  |  |
| `municipality` | string \| null |  |  |
| `region` | string \| null |  |  |
| `locality` | string \| null |  |  |
| `postalCode` | string \| null |  |  |
| `postCode` | string \| null |  |  |
| `latitude` | number \| null |  |  |
| `longitude` | number \| null |  |  |
| `areas` | array \| null |  |  |
| `propertyType` | string \| null |  |  |
| `objectType` | string \| null |  |  |
| `tenureForm` | string \| null |  |  |
| `rooms` | number \| null |  |  |
| `livingArea` | number \| null |  |  |
| `additionalArea` | number \| null |  |  |
| `plotArea` | number \| null |  |  |
| `floor` | number \| string \| null |  |  |
| `constructionYear` | integer \| null |  |  |
| `rent` | number \| null |  |  |
| `operatingCost` | number \| null |  |  |
| `energyClass` | object \| null |  |  |
| `priceSek` | number \| null |  |  |
| `listPrice` | number \| null |  |  |
| `listPriceFormatted` | string \| null |  |  |
| `firstPrice` | number \| null |  |  |
| `firstPriceFormatted` | string \| null |  |  |
| `listPriceChange` | number \| null |  |  |
| `listPriceChangeFormatted` | string \| null |  |  |
| `listPricePerSqm` | number \| null |  |  |
| `listSqmPrice` | number \| null |  |  |
| `listSqmPriceDisplay` | string \| null |  |  |
| `soldPrice` | number \| null |  |  |
| `soldPriceFormatted` | string \| null |  |  |
| `soldPriceDisplay` | string \| null |  |  |
| `soldSqmPrice` | number \| null |  |  |
| `soldSqmPriceDisplay` | string \| null |  |  |
| `soldDate` | string \| null |  |  |
| `soldPriceType` | string \| null |  |  |
| `soldPriceSource` | string \| null |  |  |
| `soldAsUpcomingSale` | boolean \| null |  |  |
| `soldPricePercentageDiff` | number \| null |  |  |
| `soldPriceAbsoluteDiff` | number \| null |  |  |
| `priceInfo` | object \| null |  |  |
| `estimate` | object \| null |  |  |
| `estimatePrice` | number \| null |  |  |
| `published` | string \| null |  |  |
| `daysActive` | integer \| null |  |  |
| `upcomingSale` | boolean \| null |  |  |
| `isNewConstruction` | boolean \| null |  |  |
| `isSold` | boolean \| null |  |  |
| `primaryImageUrl` | string \| null |  |  |
| `imageUrl` | string \| null |  |  |
| `developer` | object \| null |  |  |
| `numberOfListingsForSale` | integer \| null |  |  |
| `phase` | string \| null |  |  |
| `lowestProjectListPrice` | number \| null |  |  |
| `livingAreaRange` | object \| string \| null |  |  |
| `listPriceRange` | object \| string \| null |  |  |
| `roomsList` | array \| null |  |  |
| `agentId` | string \| null |  |  |
| `agentName` | string \| null |  |  |
| `agentPhone` | string \| null |  |  |
| `agentEmail` | string \| null |  |  |
| `agentUrl` | string \| null |  |  |
| `agentRating` | number \| null |  |  |
| `agentReviewCount` | integer \| null |  |  |
| `agentPremium` | boolean \| null |  |  |
| `agentListingStatistics` | object \| null |  |  |
| `agent` | object \| null |  |  |
| `agencyId` | string \| null |  |  |
| `agencySlug` | string \| null |  |  |
| `agencyUrl` | string \| null |  |  |
| `agency` | object \| null |  |  |
| `email` | string \| null |  |  |
| `phone` | string \| null |  |  |
| `brfId` | string \| null |  |  |
| `orgNumber` | string \| null |  |  |
| `housingCoopName` | string \| null |  |  |
| `housingCoopOrgNumber` | string \| null |  |  |
| `housingCoopYear` | integer \| null |  |  |
| `housingCoopResidences` | integer \| null |  |  |
| `housingCoopTotalLoan` | number \| null |  |  |
| `housingCoop` | object \| null |  |  |
| `year` | integer \| null |  |  |
| `builtYear` | integer \| null |  |  |
| `numberOfResidences` | integer \| null |  |  |
| `numberOfUnits` | integer \| null |  |  |
| `totalLoan` | number \| null |  |  |
| `description` | string \| null |  |  |
| `residences` | array \| null |  |  |
| `annualReports` | array \| null |  |  |
| `documents` | array \| null |  |  |
| `addresses` | array \| null |  |  |
| `stats` | object \| null |  |  |
| `quality` | object \| null |  |  |
| `lead` | object \| null |  |  |
| `raw` | object \| null |  |  |
| `scrapedAt` | string \| null |  |  |

## Sample preview

All 3 rows of the free sample, one column per line; personal contact columns removed and emails masked. [Full sample CSV](https://shop.opendata.best/samples/booli-listings.csv)

| Column | Row 1 | Row 2 | Row 3 |
|---|---|---|---|
| `name` | Wollmar yxkullsgatan 10 Södermalm | Skridskovägen 7 Västertorp | Äspholmsvägen 23 Skärholmen |
| `type` | Lägenhet | Lägenhet | Lägenhet |
| `rowType` | listing | listing | listing |
| `status` | upcoming | for_sale | upcoming |
| `country` | SE | SE | SE |
| `authority` | booli.se | booli.se | booli.se |
| `listingId` | 6361904 | 6361002 | 6361870 |
| `booliId` | 6361904 | 6361002 | 6361870 |
| `channel` | till-salu | till-salu | till-salu |
| `listingType` | till-salu | till-salu | till-salu |
| `streetAddress` | Wollmar yxkullsgatan 10 | Skridskovägen 7 | Äspholmsvägen 23 |
| `apartmentNumber` | 1101 | 1202 | 1702 |
| `postalCode` |  |  |  |
| `locality` | Stockholm | Stockholm | Stockholm |
| `region` | Stockholms län | Stockholms län | Stockholms län |
| `descriptiveAreaName` | Södermalm | Västertorp | Skärholmen |
| `objectType` | Lägenhet | Lägenhet | Lägenhet |
| `tenureForm` | Bostadsrätt | Bostadsrätt | Bostadsrätt |
| `priceDisplay` |  | 4 950 000 kr |  |
| `listPrice` |  | 4950000 |  |
| `listSqmPrice` |  | 65132 |  |
| `listSqmPriceDisplay` |  | 65 100 kr/m² |  |
| `soldPrice` |  |  |  |
| `soldPriceDisplay` |  |  |  |
| `soldSqmPrice` |  |  |  |
| `soldSqmPriceDisplay` |  |  |  |
| `soldDate` |  |  |  |
| `soldPricePercentageDiff` |  |  |  |
| `soldPriceAbsoluteDiff` |  |  |  |
| `soldPriceType` |  |  |  |
| `estimate` | {"price":9980000,"priceDisplay":"9 980 000 kr","low":9480000,"lowDisplay":"9 48… | {"price":5260000,"priceDisplay":"5 260 000 kr","low":5000000,"lowDisplay":"5 00… | {"price":2440000,"priceDisplay":"2 440 000 kr","low":2320000,"lowDisplay":"2 32… |
| `estimatePrice` | 9980000 | 5260000 | 2440000 |
| `priceInfo` | {"label":"Utropspris","description":"Mäklaren har inte angett något pris för de… | {"label":"Utropspris","description":null,"descriptionMarkdown":null} | {"label":"Utropspris","description":"Mäklaren har inte angett något pris för de… |
| `rooms` | 3 | 3 | 4 |
| `livingArea` | 77 | 76 | 94 |
| `plotArea` |  |  |  |
| `additionalArea` |  |  |  |
| `operatingCost` | 564 | 450 | 150 |
| `livingAreaRange` |  |  |  |
| `listPriceRange` |  |  |  |
| `roomsList` |  |  |  |
| `rent` | 2741 | 5449 | 6141 |
| `floor` | 1 | 3 | 7 |
| `constructionYear` | 1927 | 1957 | 1968 |
| `latitude` | 59.3168932 | 59.2926358 | 59.2776506 |
| `longitude` | 18.0627195 | 17.97635488 | 17.90646945 |
| `published` | 2026-11-26 22:16:34 | 2026-11-26 21:26:26 | 2026-11-26 21:18:04 |
| `daysActive` | 1 | 1 | 1 |
| `upcomingSale` | true | false | true |
| `isNewConstruction` | false | false | false |
| `phase` |  |  |  |
| `amenities` | ["Hiss","Balkong","Eldstad"] | ["Hiss","Balkong"] | ["Hiss"] |
| `images` | ["https://bcdn.se/images/cache/57947243_1024x0.webp","https://bcdn.se/images/ca… | ["https://bcdn.se/images/cache/57937551_1024x0.webp","https://bcdn.se/images/ca… | ["https://bcdn.se/images/cache/57946608_1024x0.webp","https://bcdn.se/images/ca… |
| `listingUrl` | https://www.booli.se/bostad/795587 | https://www.booli.se/bostad/735696 | https://www.booli.se/bostad/4488199 |
| `imageUrl` | https://bcdn.se/images/cache/57947243_1024x0.webp | https://bcdn.se/images/cache/57937551_1024x0.webp | https://bcdn.se/images/cache/57946608_1024x0.webp |
| `agencyName` | Alicia Edelman Fastighetsmäkleri | Historiska Hem | Fastighetsbyrån |
| `agencyId` | 947 | 840 | 12 |
| `agentSlug` | (hidden in sample) | (hidden in sample) | (hidden in sample) |
| `housingCoopId` | 47909 | 78816 | 284740 |
| `housingCoop` | {"housingCoopId":"47909","name":"BRF Borätten 14","listingUrl":"https://www.boo… | {"housingCoopId":"78816","name":"BRF Lilla Isprinsessan","listingUrl":"https://… | {"housingCoopId":"284740","name":"BRF Harholmen 3","listingUrl":"https://www.bo… |
| `sourceLayer` | graphql_ldp | graphql_ldp | graphql_ldp |
| `scrapedAt` | 2026-11-27T01:14:07.622400+00:00 | 2026-11-27T01:14:07.622400+00:00 | 2026-11-27T01:14:07.622400+00:00 |
| `upstreamUrl` | https://connect-resolve.maklare.vitec.net/Description/M32413/OBJ5Q89HM43HCMJZJ8… | https://connect-resolve.maklare.vitec.net/Description/M18440/OBJ5QB3M7N2TJLSDM9… | https://www.fastighetsbyran.com/sv/sverige/till-salu/stockholms-lan/stockholms-… |
| `source` | {"name":"Alicia Edelman Fastighetsmäkleri","url":"https://aliciaedelman.se/"} | {"name":"Historiska Hem AB","url":"https://historiskahem.se/"} | {"name":"Fastighetsbyrån","url":"https://www.fastighetsbyran.com/"} |
| `addressId` | 290668 | 6360 | 124698183 |
| `areas` | [{"id":"1","name":"Stockholm","type":"municipality"},{"id":"2","name":"Stockhol… | [{"id":"1","name":"Stockholm","type":"municipality"},{"id":"2","name":"Stockhol… | [{"id":"1","name":"Stockholm","type":"municipality"},{"id":"2","name":"Stockhol… |
| `agentRating` | 4.9 | 4.9 | 5 |
| `agentReviewCount` | 179 | 34 | 3 |
| `agentPremium` | true | true | true |
| `agentListingStatistics` | {"publishedCount":32,"publishedValue":196235000} | {"publishedCount":30,"publishedValue":112260000} | {"publishedCount":23,"publishedValue":19040000} |
| `salesOfResidence` | [{"soldDate":"2024-05-14","soldPrice":8700000}] | [{"soldDate":"2018-11-29","soldPrice":3800000}] |  |
| `energyClass` | {"letterScore":"F","score":"F"} | {"letterScore":"D","score":"D"} | {"letterScore":"F","score":"F"} |
| `biddingOpen` | false | false | false |
| `showings` | [] | [{"startTime":"2026-12-06 13:10:00","endTime":"2026-12-06 13:55:00","comment":"… | [] |
| `address` | {"street":"Wollmar yxkullsgatan 10","unit":"1101","locality":"Stockholm","regio… | {"street":"Skridskovägen 7","unit":"1202","locality":"Stockholm","region":"Stoc… | {"street":"Äspholmsvägen 23","unit":"1702","locality":"Stockholm","region":"Sto… |
| `geo` | {"lat":59.3168932,"lng":18.0627195} | {"lat":59.2926358,"lng":17.97635488} | {"lat":59.2776506,"lng":17.90646945} |
| `org` | {"name":"Alicia Edelman Fastighetsmäkleri","id":"947"} | {"name":"Historiska Hem","id":"840"} | {"name":"Fastighetsbyrån","id":"12"} |
| `web` | {"website":null,"socials":[]} | {"website":null,"socials":[]} | {"website":null,"socials":[]} |
| `leadSource` | entity | entity | entity |
| `leadReveal` | visible | visible | visible |
| `leadAbsences` | {"web_socials":"not_verified"} | {"web_socials":"not_verified"} | {"web_socials":"not_verified"} |
| `engine` | booli-graphql | booli-graphql | booli-graphql |
| `addressCheck` | {"status":"ok","precision":"district","countryCode":"SE","distanceKm":1.43,"ref… | {"status":"ok","precision":"city","countryCode":"SE","distanceKm":6.65,"referen… | {"status":"ok","precision":"district","countryCode":"SE","distanceKm":10.86,"re… |
| `scopeLevel` | city | city | city |
| `distanceKm` | 1.4 | 6.6 | 10.9 |
| `monthlyPayment` |  | 15375 |  |
| `firstPrice` |  | 4950000 |  |
| `firstPriceFormatted` |  | 4 950 000 kr |  |
| `nextShowing` |  | {"startTime":"2026-12-06 13:10:00","endTime":"2026-12-06 13:55:00","comment":"K… |  |

Sold prices and sale dates can be empty in for-sale rows; seller and buyer contacts and bidding history are excluded. The sample hides agent contacts.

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
Use the OpenData MCP server to collect Booli Sweden Homes data. Request: Homes for sale or sold prices: For sale (till salu); Swedish county or municipality: Stockholms kommun. Return up to 20 rows (one row per entity) as a table with these columns: name, type, status, country, authority, listingId, booliId, channel, listingType, streetAddress. Tell me how many rows were delivered and what they cost before showing them.
```

**Prompt to analyse the CSV**

```text
I attached a CSV export of Booli Sweden Homes (89 columns, one row per entity). Filter by room count and living area to compare similar homes. Compare asking prices with Booli estimates where both are filled. Count listings by agency to compare the homes each one represents. Use only the values in the file and point out empty columns instead of guessing. Note: Sold prices and sale dates can be empty in for-sale rows; seller and buyer contacts and bidding history are excluded. The sample hides agent contacts.
```

## n8n, Clay and Make

All three run `lentic_clockss/booli-scraper` with your Apify token; cap spending with `maxTotalChargeUsd`.

**Apify API**

```bash
curl -X POST "https://api.apify.com/v2/acts/lentic_clockss~booli-scraper/run-sync-get-dataset-items?maxTotalChargeUsd=1" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"location": "Lund", "channel": "till-salu", "maxResults": 3}'
```

**n8n**: Apify node ([integration docs](https://docs.apify.com/platform/integrations/n8n)) → *Run an Actor and get dataset* → Actor `lentic_clockss/booli-scraper` → paste the example input. Or the [n8n-nodes-opendata-actors](https://github.com/kaneliu120/n8n-nodes-opendata-actors) community node with *Max Total Charge (USD)* (`maxTotalChargeUsd`, default $1).

**Clay**: *Run Apify Actor* ([Clay × Apify](https://www.clay.com/integrations/data-provider/apify)); replace the `{{…}}` placeholder with a column reference.

```json
{
  "actorId": "lentic_clockss/booli-scraper",
  "input": {
    "location": "Lund",
    "channel": "till-salu",
    "maxResults": 3,
    "areaIds": [
      "{{Area IDs}}"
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

### How much does it cost to scrape Booli?

Pay-per-event pricing includes platform usage. The start event costs **$0.005**, charged per GB of allocated memory with a minimum of one event. At the default **256 MB**, that is one event: **$0.005**.

| Apify plan | Price per row | Price per 1,000 rows |
| --- | --- | --- |
| Free | $0.003 | $3.00 |
| Starter | $0.003 | $3.00 |
| Scale | $0.0026 | $2.60 |
| Business | $0.0022 | $2.20 |
| Platinum | $0.002 | $2.00 |
| Diamond | $0.0016 | $1.60 |

`maxResults` applies to each area, location or detail URL. Its default is 70; larger requests are collected in parts of 70, up to the input maximum of 500. All row types count toward the limit. Fewer matches, page limits or unavailable pages can reduce delivery.

The Free plan is limited to **200 rows per run and 10 runs of this Actor**, set by the publisher. The whole run also stops at **Maximum cost per run** (`maxTotalChargeUsd` in the API).

Example: 2 areas delivering 5 rows each means 10 rows. On the Free plan at 256 MB, one start plus those rows costs `10 × $0.003 + $0.005 = $0.035`.

- The Apify Free plan includes **$5.00** in monthly usage credit (about **1,666 rows** at `$0.003` per row across Free-plan runs capped at 200 rows per run).

### Limitations

- Only public Booli listings and registered sales across Sweden are covered, not Hemnet; orders allow 1 to 100,000 rows.
- There is no housing cooperative filter in the form; use the cooperative details in Excel, and expect some new-construction project rows in for-sale results.
- Seller and buyer contacts and bidding history are not collected; public estate agent contacts may be included.

- Sweden only; no separate rental-search channel. `Hyresrätt` is a tenure filter, not a rental mode.
- Not every Booli URL is supported. Office `/maklarkontor/` and project `/projekt/` detail URLs are not supported targets; search new construction by area instead.
- Agent-area results are a selection, not guaranteed exhaustive coverage.
- Agency pages and BRF records may lack contacts. No contact forms are submitted.
- `enrichHousingCoop` returns only what the BRF record publishes; organization numbers, loans or annual reports can be missing.
- Unavailable pages can cause failures or partial results. A successful empty search is not proof that an entire area has no properties.
- A plain (not graceful) abort stops the run immediately and delivers nothing.

## FAQ

**What information is in the Booli listings file?**

Each row describes a home, with its location, photos and listing link. You can compare asking prices, estimates and prices per square meter in SEK. Agency details and housing cooperative numbers help you group homes. Registered sales add sold prices and dates if published; these can be empty in for-sale rows. The sample on this page shows the exact column names.

**How do I choose a Swedish city and sold prices on Booli?**

Pick the Swedish county or municipality from the list, for example Stockholms kommun, Göteborgs kommun or Malmö, and choose For sale (till salu) or Sold prices (slutpriser). A smallest living area in square metres and a property type, such as Apartment (lägenhet), can also be set in the form; there is no housing cooperative (BRF) filter. For a smaller place, leave the list empty and enter the number after areaIds= in its booli.se search link under Booli area numbers.

**Does the Booli data include Hemnet listings or buyer details?**

No. The file covers Booli.se and its public sold database across Sweden; Hemnet is an independent portal and is not included. Sold prices reflect registered public records. No seller or buyer contact details and no bidding history are collected; rows carry property figures and the agency, and can include the estate agent's name, phone number and e-mail address as shown on the public listing. An order can ask for 1 to 100,000 rows.

**How can I compare sold prices per square meter in Gothenburg and Malmö?**

Order Sold prices (slutpriser) for Göteborgs kommun (Gothenburg) and a second order for Malmö. Compare published sold prices per square meter between the cities and group homes by housing cooperative. Sale details appear only when Booli publishes them and can be empty. Add a For sale (till salu) order for Stockholms kommun to compare asking prices with recent sales.

**When will my Booli listings file be delivered?**

Most Booli orders arrive within 24–48 hours of payment and at the latest within 72 hours. Listings and sold records are read after you order, so the homes for sale are those on Booli that day. If your city and category give fewer homes than the rows you paid for, the amount for the missing rows is credited to your account balance automatically. Download the CSV from your order page.

**Is it legal to scrape Booli?**

The Actor collects public information. You are responsible for checking Booli's terms and applicable data-protection law. Personal data needs a lawful basis; public visibility alone is not permission for every use.

**Why did my run end as ABORTED?**

Runs no longer pause as ABORTED when the timeout is too short; they end SUCCEEDED with partial results, as described above. ABORTED means the run was aborted. Use Abort gracefully to keep the rows collected so far and get a cursor.

**How many results can I get?**

Set maxResults from 1 to 500 per input. Delivery also depends on matching records, page limits, your cost cap and Free-plan limits.

**Why are some fields empty?**

Booli does not publish every field on every surface. Search-only listings may lack contacts, and detail collection can fail. Check leadAbsences and run warnings.

**Why do some `leadAbsences` reasons read `not_verified` instead of `Not on source`?**

Since 13 November 2026, three reasons no longer claim Booli lacks a field, because the parser cannot confirm the page has none: org on a listing with no agency, and address on agency and housing cooperative pages now read not_verified (...) instead of Not on source: ... . They appear only on rows with detail-page data, and those rows no longer carry quality.missingFields.org / address = not_present . Other reasons are unchanged.

**Can I collect both asking and sold prices?**

Use separate runs with till-salu and slutpriser , then combine the datasets if needed.

**Does it collect listing details and full BRF profiles?**

Listing enrichment is on by default. enrichHousingCoop adds the BRF record to listing rows; brf returns association rows. Unpublished fields stay empty.

## Related real estate sources

- [99.co Singapore Property Listings | Prices, Area & Type](ninetynine-co-sg.md)
- [Apartments.com Rentals | US & Canada Apartments & Houses](apartments-com.md)
- [Bayut Listings | UAE, Saudi Arabia, Egypt & Gulf Property](bayut-com.md)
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
- [Zillow US Home Listings | Prices, Comps & Zestimates](zillow-com.md)
- [Zonaprop Argentina Listings | Prices, Expensas & Area](zonaprop-com-ar.md)
- [Zoopla UK Property Listings | Sale, Rent & Sold Prices](zoopla-co-uk.md)
- [Zumper US Rental Listings | Rent Ranges, Beds & Phones](zumper-com.md)

_Generated 2026-11-30 from the live shop catalog, the Actor schemas and README, and the channel configs. Every link returned HTTP 200 when generated._
