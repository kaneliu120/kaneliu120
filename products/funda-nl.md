# Funda Netherlands Listings | Koop & Huur Home Prices

**Funda 荷兰房源｜Koop 与 Huur 住宅房价**

Real estate / 房产 · Source: funda.nl · Full web page: [https://kaneliu120.github.io/datasets/funda-nl/](https://kaneliu120.github.io/datasets/funda-nl/)

A spreadsheet of public Funda.nl residential listings in the Netherlands, for sale (koop) or for rent (huur), collected for the Dutch city or municipality you name.

| | |
|---|---|
| Coverage | Dutch residential and new-build property listings, pricing, energy labels and broker offices from Funda.nl, one row per entity. |
| Collection modes | Sale search, Rental search, New-build search, Specific listings, Office lookup, Map search, Sitemap inventory, Area suggestions, Area insights |
| Markets (2) | Dutch (nl), English (en) |
| Row contract | 1 row = 1 entity. Each row is one public Funda.nl home listing, with prices and details to compare homes. |
| Output fields | 150 documented; free sample has 101 columns, collected 2026-11-27 |
| Order size | 1–100,000 rows per shop order (default 200) |

## Where to get it

| Channel | Link |
|---|---|
| OpenData Shop | [Order as CSV or Excel (English product page)](https://shop.opendata.best/products/funda-listings) |
| OpenData Shop | [中文商品页](https://shop.opendata.best/products/funda-listings?lang=zh) |
| Free sample | [Online sample preview](https://shop.opendata.best/samples/funda-listings) |
| Free sample | [Download the sample CSV (no login)](https://shop.opendata.best/samples/funda-listings.csv) |
| Claude | [Connect Claude to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-claude) |
| Gemini | [Connect Gemini CLI to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-gemini) |
| MCP gateway | [OpenAPI description of this source's MCP tool](https://ai.opendata.best/s/funda-nl/openapi.json) |
| Apify Store | [Apify Actor funda-scraper](https://apify.com/lentic_clockss/funda-scraper) |
| x402 (USDC on Base) | [OpenAPI description, pay per row without an account](https://x402.opendata.best/s/funda-nl/openapi.json) |
| RapidAPI | [RapidAPI listing (Regional Property Data team)](https://rapidapi.com/opendata-best-regional-property-data/api/funda-netherlands-property-listings) |
| n8n | [n8n-nodes-opendata-actors (OpenData Catalog node, source funda-nl)](https://www.npmjs.com/package/n8n-nodes-opendata-actors) |
| Wiki | [Encyclopedia article for this Actor / Worker](https://kaneliu120.github.io/wiki/actors/funda-nl/) |
| Wiki | [Directory of all public Apify Actors and Workers](https://kaneliu120.github.io/wiki/apify-actors/) |
| Hugging Face | [Sample CSV on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/samples/funda-listings.csv) |
| Hugging Face | [Product documentation on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/products/funda-nl.md) |
| Web page | [https://kaneliu120.github.io/datasets/funda-nl/](https://kaneliu120.github.io/datasets/funda-nl/) |

MCP endpoint for this source: `https://ai.opendata.best/s/funda-nl/mcp` · all sources: `https://ai.opendata.best/mcp` (MCP clients only).

x402 pay-per-call endpoint: `https://x402.opendata.best/s/funda-nl/v1/search` (402 quote, USDC on Base).

## Overview

You get a file with one row per home listing, read from public Funda.nl residential pages in the Netherlands.

You can compare home types, addresses and neighborhoods, with room counts and living area in square meters. You get prices in euros, energy ratings and descriptions, with details such as heating and ownership arrangements. You can see photos, listing links and publication dates to review homes and compare when they were offered. You can see agency names and links, plus published agent names, photos and office phones or emails.

### What the file contains

- **Homes and neighborhoods.** You can compare home types, addresses and neighborhoods, with room counts and living area in square meters.
- **Prices and home details.** You get prices in euros, energy ratings and descriptions, with details such as heating and ownership arrangements.
- **Photos and listing dates.** You can see photos, listing links and publication dates to review homes and compare when they were offered.
- **Agents and offices.** You can see agency names and links, plus published agent names, photos and office phones or emails.

### What does Funda Scraper do?

Funda Scraper collects public data from Funda.nl for property research, price monitoring and agency directories. Each row represents a listing, project, office, area or insights record; `rowType` identifies it.

- **Property search:** `koop` for sale, `huur` for rent and `nieuwbouw` for new builds.
- **Other channels:** `makelaar` for offices, `map` for map search, `sitemap` for URL inventory, `suggest` for area suggestions and `insights` for area statistics.
- **Specific listings:** `detailUrls` collects the links you supply instead of an area search.
- **Enrichment:** `enrichDetails` and `enrichLead` default to `true`; `enrichMedia` and `sitemapDetails` default to `false`. They add fields to the same row, not separately billed contact or photo rows.

### What data can you extract from Funda?

Fields depend on the channel and public availability; missing values stay empty. Examples are illustrative.

#### Listing rows

| Field | Description | Example |
| --- | --- | --- |
| `rowType` | Entity category | `listing` |
| `id` | String identifier | `43000000` |
| `listingUrl` | Funda detail link | `https://www.funda.nl/detail/koop/amsterdam/appartement-example-street-1/43000000/` |
| `address` | Structured property address | `{"street":"Example Street","unit":"1","locality":"Amsterdam"}` |
| `city` | City | `Amsterdam` |
| `price` | Asking price or rent; usually numeric | `450000` |
| `priceCurrency` | Currency when a price is present | `EUR` |
| `floorArea` | Living area in square metres | `85` |
| `rooms` | Room count | `4` |
| `bedrooms` | Bedroom count | `3` |
| `energyLabel` | Published energy rating | `A` |
| `agentName` | Property agency name | `Example Agency` |
| `features` | Detailed property characteristics | `{"overdracht.Aanvaarding":"In overleg"}` |
| `media` | Available photos, floor plans and videos | `{"photos":[]}` |
| `contentDepth` | Public-access scope | `guest_preview` |
| `pricePerM2` | Price per m² | `5294` |
| `sharingUrl` | Share link | Link |
| `views`, `saves` | View and save counts | `1200` |
| `offeredSince` | Date first offered | `2026-10-01` |
| `timeOnMarket` | Days on market | `30` |
| `balconyGarden`, `garage`, `heating`, `insulation`, `roofType` | Characteristics | `Balkon` |
| `ownershipSituation` | Ownership | `Volle eigendom` |
| `vveContribution` | Monthly VvE fee, EUR | `150` |
| `locationType` | Location | `In woonwijk` |
| `volumeM3` | Volume in m³ | `270` |
| `energyLabelDetail` | Detailed energy label | `A` |
| `photos`, `floorplans`, `videos`, `view360` | Media links, up to 50 | `[]` |
| `brochureUrl` | Brochure link | Link |

#### Project rows

New-build searches can return individual listings as well as projects.

| Field | Description | Example |
| --- | --- | --- |
| `rowType` | Project category | `project` |
| `name` | Project name | `Example Development` |
| `listingKind` | Grouped offering when provided | `group` |
| `constructionType` | Construction category | `newly_built` |
| `listingUrl` | Project page | `https://www.funda.nl/nieuwbouw/` |
| `id` | Project identifier | `43000001` |
| `city` | Project location | `Amsterdam` |
| `price` | Price when supplied | `450000` |
| `floorArea` | Area when supplied, in square metres | `85` |
| `status` | Availability when supplied | `active` |

#### Office rows

| Field | Description | Example |
| --- | --- | --- |
| `rowType` | Office category | `office` |
| `officeName` | Brokerage name | `Example Agency` |
| `officeUrl` | Office page | `https://www.funda.nl/makelaar/12345-example-agency/` |
| `phones` | Public office phone numbers | `[{"value":"+1 555 0100","type":"landline"}]` |
| `emails` | Public office email addresses | `[{"value":"name@example.com","type":"office"}]` |
| `listingUrls` | Office listing links | `[]` |
| `id` | Office identifier | `12345` |
| `address` | Structured office address | `{"street":"Example Street","unit":"1"}` |
| `web` | Office website and social links | `{"website":"https://example.com","socials":[]}` |
| `employeeCount` | Published employee count | `5` |
| `officeReviewScore` | Review score | `9.2` |
| `officeReviewCount`, `officeTransactionCount` | Review and transaction counts | `150` |
| `officeServices` | Services | `["Verkoop"]` |
| `officeDescription`, `officeWebsite` | Description and website | Text |

#### Area rows

| Field | Description | Example |
| --- | --- | --- |
| `rowType` | Suggestion category | `area` |
| `name` | Display name | `Amsterdam` |
| `geoIdentifier` | Value usable in `selectedArea` | `amsterdam` |
| `areaType` | Funda area classification | `Plaats` |
| `listingCount` | Published listing count | `120` |
| `id` | Area identifier | `amsterdam` |
| `exact` | Exact-match indicator | `true` |

#### Insights rows

| Field | Description | Example |
| --- | --- | --- |
| `rowType` | Statistics category | `insights` |
| `insightsCity` | Requested city | `amsterdam` |
| `population` | Published population | `100000` |
| `averageAskingPrice` | Asking-price statistics | `{"value":450000}` |
| `averageAskingPricePerM2` | Price-per-square-metre statistics | `{"value":5000}` |
| `averageSellingTimeInDays` | Selling-time statistics | `{"value":30}` |
| `id` | City identifier | `amsterdam` |
| `province` | Province name | `Noord-Holland` |

### How to scrape Funda

1. Open Funda Scraper in Apify Console.
2. Fill `selectedArea`, such as `amsterdam`, and choose `channel`.
3. Set `maxResults` to `3` for a small first run.
4. Click **Start** and wait for completion.
5. Download the dataset or read it through the API.

An empty input starts an Amsterdam `koop` example with at most 3 rows from the form's sample values. Normal event charges apply. A single area field is enough for the default sale search; other channels still require `channel`. There is no public `mode` field.

#### Sale search

Use `channel: "koop"` and an area. `selectedAreas` accepts several areas; duplicate entities across them are delivered once. Optional filters:

```json
{
  "channel": "koop",
  "selectedArea": "utrecht",
  "minPrice": 300000,
  "maxPrice": 600000,
  "minFloorArea": 80,
  "minBedrooms": 2,
  "energyLabels": ["A+", "A"],
  "maxResults": 3
}
```

#### Rental search

Use `channel: "huur"`. A `price` filter such as `Max-2000`, or `maxPrice: 2000`, limits the advertised monthly rent.

#### New-build search

Use `channel: "nieuwbouw"`. When omitted, `constructionType` becomes `newly_built`.

#### Specific listings

Fill `detailUrls` with Funda listing links. Leave `channel` on a property channel rather than combining it with office or statistics queries.

#### Office lookup

Set `channel: "makelaar"` and supply `officeId` or `officeUrl`. An office ID alone does not select this channel. To list an area's offices, give `selectedArea` or `postalCode`, optionally with `makelaarService` and `makelaarSort`:

```json
{
  "channel": "makelaar",
  "selectedArea": "amsterdam",
  "makelaarService": "verkoop",
  "makelaarSort": "reviews",
  "maxResults": 3
}
```

#### Map search

Set `channel: "map"`, `bbox` and `mapListingType`. Coordinates use longitude first.

#### Sitemap inventory

Set `channel: "sitemap"` and select `sitemapBuckets`; no area is needed. Rows contain URLs and modification dates unless details are requested. `sitemapLastmodDays` keeps recently changed URLs:

```json
{"channel":"sitemap","sitemapBuckets":["huur"],"sitemapLastmodDays":7,"maxResults":3}
```

#### Area suggestions

Set `channel: "suggest"` and use `selectedArea` as the search text. Returned `geoIdentifier` values can be used in later searches.

#### Area insights

Set `channel: "insights"` and a city. Each available city produces one statistics row, not one row per property.

### What you can do with it

- Compare prices for homes with similar living areas.
- Filter by bedroom count to compare homes of a similar size.
- Sort by publication date to review recently listed homes.

### Why use this Funda scraper?

- **Delivery-based billing:** row charges apply to rows written to the dataset, plus the start fee.
- **Partial results:** rows returned before a handled stop or deadline are still delivered.
- **Clear reporting:** `RUN_SUMMARY` records partial results and failed or skipped areas; `ERROR_SUMMARY` records failures.
- **Source-based values:** absent information is not invented.
- **Batch input:** combine several areas or listing URLs in one run.
- **No proxy setup:** you do not need to set up proxies.

## 中文说明

每条是一套公开的 Funda.nl 住宅，附价格和详情，方便比较。填写“荷兰城市、市镇或省”，选择“出售（koop）”或“出租（huur）”，还可设置住房类型和居住面积。

你会得到一份文件，每条是一套住宅房源，来自荷兰 Funda.nl 的公开住宅页面。

你可以比较住房类型、地址和街区，以及房间数量和以平方米计的居住面积。文件提供欧元价格、能效评级和描述，以及供暖和产权安排等详情。你可以查看照片、房源链接和发布日期，了解住房并比较挂牌时间。你还可以查看中介机构名称和链接，以及已公开的经纪人姓名、照片和门店电话或邮箱。

- **住房与街区**：你可以比较住房类型、地址和街区，以及房间数量和以平方米计的居住面积。
- **价格与住房详情**：你会得到欧元价格、能效评级和描述，以及供暖和产权安排等详情。
- **照片与挂牌日期**：你可以查看照片、房源链接和发布日期，了解住房并比较挂牌时间。
- **经纪人与门店**：你可以查看中介机构名称和链接，以及已公开的经纪人姓名、照片和门店电话或邮箱。

**用法**

- 比较居住面积相近的住房价格。
- 按卧室数量筛选，比较大小相近的住房。
- 按发布日期排序，查看近期挂牌的住房。

**限制**

- 覆盖荷兰公开住宅房源，不含比利时、其他欧洲市场或未公开挂牌的 NVM 房源。
- 不包含中介筛选、私人房主或房东联系方式、竞价及看房服务。
- 可要 1 至 100,000 条，预设有 200、1,000 和 5,000 条；匹配房源少时，交付也会较少。

## Input parameters

All 33 parameters of the Apify Actor `lentic_clockss/funda-scraper` (from its input schema).

| Parameter | Title | Type | Default / allowed | What it does |
|---|---|---|---|---|
| `selectedArea` | Selected area | string | — | City, province, neighbourhood or postcode as used by Funda, such as amsterdam, provincie-zuid-holland or 1012AB; use nl for the Netherlands. With no target, the Actor runs an Amsterdam sale example with at most 3 rows. |
| `selectedAreas` | Selected areas (batch) | array | — | Array of areas to search in one run. maxResults applies to each area; duplicate entities are delivered once. |
| `detailUrls` | Detail URLs | array | — | Funda listing URLs to collect instead of an area search. Use current links from funda.nl. |
| `officeUrl` | Makelaar office URL | string | — | Funda office page URL, used with channel set to makelaar. For example, replace the placeholder in https://www.funda.nl/makelaar/12345-example-agency/. |
| `officeId` | Makelaar office ID | string | — | Numeric Funda office ID as a string, used with channel set to makelaar. Use this when you do not supply officeUrl. |
| `makelaarService` | Makelaar service | string | one of `verkoop`, `aankoop` | With channel set to makelaar and an area instead of an office, list offices offering this service: verkoop (selling) or aankoop (buying). |
| `makelaarSort` | Makelaar sort | string | one of `relevance`, `reviews`, `transactions` | Order of offices in an area office listing: relevance, reviews or transactions. |
| `postalCode` | Postal code | string | — | Dutch postcode, such as 1012AB, used as the search area when no area is supplied. |
| `maxResults` | Max results per selected area or URL | integer | default `70`; 1–500 | Maximum rows per selected area or detail URL, across all row types: default 70, with larger requests collected in parts of 70. The whole run also stops at your maximum total charge; Free-plan users have a 200-row run limit and 10 runs of this Actor. |
| `channel` | Channel | string | default `"koop"`; one of `koop`, `huur`, `nieuwbouw`, `makelaar`, `map`, `sitemap`, `suggest`, `insights`, `sale`, `rent` | Choose sale listings, rentals, new builds, an office, map search, sitemap URLs, area suggestions or area statistics. Office and map inputs do not select their channel automatically. |
| `mapListingType` | Map listing type | string | default `"koop"`; one of `koop`, `huur`, `sale`, `rent` | Property offering for map searches: koop for sale or huur for rent. The aliases sale and rent are also accepted. |
| `bbox` | Map bounding box | string | — | Map search bounds in longitude/latitude order: minLon,minLat,maxLon,maxLat. For example, 4.85,52.35,4.95,52.40 with channel set to map. |
| `zoom` | Map zoom | number | — | Optional zoom level for a map search. |
| `objectType` | Object type | string | default `""` | Property type: house, apartment, parking, land, storage, office or garage. Equivalent Dutch property-type names are accepted. |
| `price` | Price filter | string | default `""` | Funda price range, such as Max-750000 or Min-200000-Max-500000. For rentals, use the advertised rent range. |
| `minPrice` | Minimum price (EUR) | integer | 0–… | Lowest asking price in euros; for rentals, the lowest monthly rent. Leave empty for no lower limit. |
| `maxPrice` | Maximum price (EUR) | integer | 0–… | Highest asking price in euros; for rentals, the highest monthly rent. Must not be below minPrice. Leave empty for no upper limit. |
| `minFloorArea` | Minimum floor area (m²) | integer | 0–… | Smallest living area in square metres (m²). Leave empty for no limit. |
| `minBedrooms` | Minimum bedrooms | integer | 0–… | Smallest number of bedrooms. Leave empty for no limit. |
| `energyLabels` | Energy labels | array | — | Dutch energy labels to keep, such as A+ and A. Leave empty for every label. |
| `sort` | Sort | string | default `""` | Funda sorting value, such as price.selling_price_asc for ascending sale price. |
| `constructionType` | Construction type | string | default `""` | Construction filter, such as newly_built. New-build searches use newly_built when this field is empty. |
| `locale` | Locale | string | default `"nl"`; one of `nl`, `en` | Detail-page language: nl for Dutch or en for English where available. This does not translate every source field. |
| `maxPages` | Max pages | integer | default `1`; 1–50 | Maximum search pages per selected area, from 1 to 50. Fewer pages or available listings can reduce the number of rows delivered. |
| `enrichDetails` | Enrich details | boolean | default `true` | Include additional property characteristics from listing detail pages. Enabled by default. |
| `enrichMedia` | Enrich media | boolean | default `false` | Include additional photos, floor plans, videos and cadastral information where available. Disabled by default. |
| `enrichLead` | Include broker contacts | boolean | default `true` | Include public broker office contact details, such as phone numbers, email addresses and organization information. Enabled by default; this does not provide private homeowner contacts. |
| `fields` | Fields | array | default `[]` | Optional list of output fields, such as price and city. Requested fields also select the detail information needed; identity fields remain in each row. |
| `sitemapBuckets` | Sitemap buckets | array | default `["koop"]` | Sitemap categories to collect when channel is sitemap: koop, huur, nieuwbouw, recreatie or europe. The input form selects koop by default. |
| `sitemapLastmodDays` | Sitemap changed within (days) | integer | 1–3650 | With channel set to sitemap, keep only URLs whose last-modified date is within this many days, from 1 to 3650. Leave empty for every URL. |
| `sitemapDetails` | Include sitemap listing details | boolean | default `false` | Add listing details to sitemap rows where available. Disabled by default; requesting detail fields through fields can also enable this. |
| `includeRaw` | Include raw | boolean | default `false` | Include available original source data in each row. Large values are trimmed. |
| `workerBaseUrl` | Developer test setting | string | default `""` | Leave empty. Used only by the developer for testing. |

### Example input

**Example input**

```json
{
  "channel": "koop",
  "selectedAreas": [
    "amsterdam",
    "utrecht"
  ],
  "maxResults": 3
}
```

**Example input**

```json
{
  "channel": "huur",
  "selectedArea": "rotterdam",
  "objectType": "apartment",
  "price": "Max-2000",
  "maxResults": 3
}
```

**Example input**

```json
{
  "channel": "nieuwbouw",
  "selectedArea": "amsterdam",
  "maxResults": 3
}
```

## Output fields

| Field | Type | Title | Description |
|---|---|---|---|
| `name` | string \| null |  | Entity name from Funda, or its street address when a name is absent. Empty when neither is available. |
| `id` | string |  | String identifier for the listing, project, office, area or city-insights row. |
| `rowType` | string |  | Row category: listing, project, office, area, insights or sitemap. |
| `type` | string |  | Entity category used in the dataset preview. |
| `status` | string \| null |  | Listing availability from the source's status or sold/rented flag; null when the source gives neither. |
| `country` | string |  | Fixed 'NL'. |
| `authority` | string |  | Fixed 'funda.nl'. |
| `source` | string |  | Fixed 'funda.nl'. |
| `brand` | string |  | Fixed 'funda'. |
| `listingUrl` | string \| null |  |  |
| `channel` | string \| null |  |  |
| `priceDisplay` | string \| null |  |  |
| `city` | string \| null |  |  |
| `phones` | array \| null |  |  |
| `emails` | array \| null |  |  |
| `address` | object \| null |  |  |
| `geo` | object \| null |  |  |
| `person` | object \| null |  |  |
| `org` | object \| null |  |  |
| `web` | object \| null |  |  |
| `leadSource` | string \| null |  | Source category for the public contact information. |
| `leadReveal` | string \| null |  | Visibility status of the public contact information. |
| `leadAbsences` | object \| null |  | Reasons for missing contact fields, keyed by field name. Each reason is not_on_list_page, not_on_index_page, not_collected, not_extracted, not_queried, gated or not_verified, alone or followed by an English note in parentheses. |
| `loginGatedFields` | boolean \| null |  | True when the page indicates that some information requires signing in. Absent when not checked. |
| `listingId` | string \| null |  | Listing identifier from its URL, or the office identifier on office rows. |
| `urlId` | string \| null |  | Identifier taken from the Funda listing URL. |
| `internalListingId` | string \| null |  | Additional listing identifier when supplied by Funda. |
| `globalId` | string \| null |  | Funda identifier associated with the listing. |
| `listingType` | string \| null |  | Normalized collection channel, also provided as channel. |
| `listingKind` | string \| null |  | Offering kind, such as listing or group for a new-build project. |
| `constructionType` | string \| null |  | Construction category, such as newly_built or resale. Defaults to newly_built for new-build searches when omitted. |
| `sitemapBucket` | string \| null |  | Sitemap category that supplied the URL, on sitemap rows. |
| `lastModified` | string \| null |  | Source modification timestamp when available. |
| `scrapedAt` | string \| null |  |  |
| `sourceLayer` | string \| null |  | Source attribution for the extracted fields. |
| `engine` | string \| null |  | Collection method identifier, included for support diagnostics. |
| `contentDepth` | string \| null |  | Public-access scope; guest_preview indicates information visible without signing in. |
| `price` | integer \| string \| null |  | Advertised price in euros. Usually numeric; may retain source formatting. |
| `priceCurrency` | string \| null |  | EUR when a price is available; otherwise empty. |
| `priceType` | string \| null |  |  |
| `priceCondition` | string \| null |  |  |
| `originalPrice` | integer \| null |  | Previous advertised price when supplied. A value of -1 means no previous price is available. |
| `isAuction` | boolean \| null |  |  |
| `isSoldOrRented` | boolean \| null |  |  |
| `streetAddress` | string \| null |  |  |
| `postalCode` | string \| null |  |  |
| `region` | string \| null |  |  |
| `municipality` | string \| null |  |  |
| `neighborhood` | string \| null |  |  |
| `neighborhoodId` | string \| null |  |  |
| `areaIdentifiers` | array \| null |  |  |
| `floorArea` | integer \| string \| null |  | Living area in square metres; may be a number or source-formatted text. |
| `plotArea` | integer \| string \| null |  | Plot area in square metres; may be a number or source-formatted text. |
| `rooms` | integer \| null |  |  |
| `bedrooms` | integer \| null |  |  |
| `energyLabel` | string \| null |  |  |
| `objectType` | string \| null |  |  |
| `offeringType` | string \| null |  |  |
| `zoning` | string \| null |  |  |
| `publishDate` | string \| null |  |  |
| `promoText` | string \| null |  |  |
| `labels` | array \| null |  |  |
| `highlights` | array \| null |  |  |
| `availableMediaTypes` | array \| null |  |  |
| `productEntitlement` | array \| null |  |  |
| `imageUrl` | string \| null |  |  |
| `images` | array \| null |  | Available image links, limited to 50 entries. |
| `imagesCount` | integer \| null |  |  |
| `media` | object \| null |  | Available photos, floor plans, 360-degree images, videos, brochure and virtual tour links. Individual media lists are limited to 50 entries, with corresponding total counts. |
| `cadastral` | object \| null |  |  |
| `features` | object \| null |  | Detailed property characteristics, with grouped names represented as dotted keys. |
| `featuresFastView` | object \| null |  | Summary characteristics such as living area, bedroom count and energy rating. |
| `description` | string \| null |  |  |
| `googleMapsUrl` | string \| null |  |  |
| `cadastralMapBaseUrl` | string \| null |  |  |
| `advertising` | object \| null |  |  |
| `salesHistory` | array \| null |  |  |
| `objectInsights` | object \| null |  |  |
| `embeddedLocalInsights` | object \| null |  |  |
| `brokers` | array \| null |  | Property broker information associated with the listing. |
| `reportErrorUrl` | string \| null |  |  |
| `friendlyUrlSlug` | string \| null |  |  |
| `nuxtCoordinates` | object \| null |  | Original source coordinates before conversion to the geo field. |
| `officeId` | string \| null |  |  |
| `officeUuid` | string \| null |  |  |
| `officeTenant` | string \| null |  |  |
| `officeUrl` | string \| null |  |  |
| `officeName` | string \| null |  |  |
| `office` | object \| null |  | Public office information when included in an office lookup or contact enrichment. |
| `agentName` | string \| null |  |  |
| `agentId` | string \| null |  |  |
| `agentAssociation` | string \| null |  |  |
| `agentPersonName` | string \| null |  |  |
| `agentPersonImage` | string \| null |  |  |
| `employees` | array \| null |  | Public office employee details, such as names, roles and images, limited to 50 entries. |
| `employeeCount` | integer \| null |  |  |
| `slogan` | string \| null |  |  |
| `affiliation` | string \| null |  |  |
| `characteristics` | object \| null |  |  |
| `openingHours` | object \| null |  |  |
| `reviews` | object \| array \| null |  |  |
| `listingUrls` | array \| null |  | Available listing links associated with an office lookup. |
| `listingsCount` | integer \| null |  |  |
| `insightsCity` | string \| null |  | City requested for an insights row. |
| `province` | string \| null |  |  |
| `population` | integer \| null |  |  |
| `ageGroups` | array \| null |  |  |
| `householdSituation` | array \| null |  |  |
| `relatedAreas` | array \| null |  |  |
| `staticMapUrl` | string \| null |  |  |
| `brokerSearchUrl` | string \| null |  |  |
| `geoJsonGeometry` | object \| string \| null |  |  |
| `averageAskingPrice` | object \| null |  |  |
| `averageAskingPricePerM2` | object \| null |  |  |
| `averageSellingTimeInDays` | object \| null |  |  |
| `localInsights` | object \| null |  |  |
| `marketInsights` | object \| null |  |  |
| `insightsSources` | array \| null |  |  |
| `geoIdentifier` | string \| null |  | Area identifier returned by suggestions, usable as selectedArea. |
| `areaType` | string \| null |  |  |
| `listingCount` | integer \| null |  |  |
| `exact` | boolean \| null |  |  |
| `pricePerM2` | number \| null |  | Asking price per square metre of living area, in euros. |
| `sharingUrl` | string \| null |  | Public share link for the listing. |
| `views` | integer \| null |  | Number of times the listing was viewed on Funda. |
| `saves` | integer \| null |  | Number of times the listing was saved on Funda. |
| `offeredSince` | string \| null |  | Date the listing was first offered, as an ISO date when it can be read; otherwise the source text. |
| `timeOnMarket` | integer \| null |  | Days the listing has been on the market up to the collection date. |
| `balconyGarden` | string \| null |  | Balcony, roof terrace or garden description. |
| `garage` | string \| null |  | Garage or parking type. |
| `heating` | string \| null |  | Heating system. |
| `insulation` | string \| null |  | Insulation measures. |
| `ownershipSituation` | string \| null |  | Ownership situation, such as full ownership or leasehold land (erfpacht). |
| `vveContribution` | number \| null |  | Monthly owners' association (VvE) contribution in euros. |
| `locationType` | string \| null |  | Location description, such as in a residential area or on a quiet road. |
| `volumeM3` | integer \| null |  | Building volume in cubic metres. |
| `roofType` | string \| null |  | Roof type. |
| `energyLabelDetail` | string \| null |  | Energy label from the detailed property characteristics. |
| `photos` | array \| null |  | Photo links, limited to 50 entries. |
| `floorplans` | array \| null |  | Floor plan links. |
| `videos` | array \| null |  | Video links. |
| `view360` | array \| null |  | 360-degree image links. |
| `brochureUrl` | string \| null |  | Brochure (PDF) link. |
| `officeReviewScore` | number \| null |  | Average review score of the office. |
| `officeReviewCount` | integer \| null |  | Number of reviews of the office. |
| `officeTransactionCount` | integer \| null |  | Number of transactions reported for the office. |
| `officeServices` | array \| null |  | Services offered by the office, such as buying, selling or renting. |
| `officeDescription` | string \| null |  | Office description as plain text. |
| `officeWebsite` | string \| null |  | Office website. |
| `raw` | object \| null |  | Original source data when includeRaw is true. Values larger than 180 KiB are replaced with a trimmed preview. |

## Sample preview

All 3 rows of the free sample, one column per line; personal contact columns removed and emails masked. [Full sample CSV](https://shop.opendata.best/samples/funda-listings.csv)

| Column | Row 1 | Row 2 | Row 3 |
|---|---|---|---|
| `rowType` | listing | listing | listing |
| `name` | Admiralengracht 164-H 1057 GH Amsterdam | Quellijnstraat 138-H 1073 XM Amsterdam | Kromme Leimuidenstraat 8-1 1059 EM Amsterdam |
| `type` | listing | listing | listing |
| `status` | active | active | active |
| `country` | NL | NL | NL |
| `authority` | funda.nl | funda.nl | funda.nl |
| `source` | funda.nl | funda.nl | funda.nl |
| `brand` | funda | funda | funda |
| `listingId` | 44699360 | 44698616 | 80053926 |
| `urlId` | 44699360 | 44698616 | 80053926 |
| `internalListingId` | 8244907 | 8243253 | 8244927 |
| `globalId` | 8244907 | 8243253 | 8244927 |
| `listingType` | koop | koop | koop |
| `channel` | koop | koop | koop |
| `constructionType` | resale | resale | resale |
| `listingKind` | single | single | single |
| `listingUrl` | https://www.funda.nl/detail/koop/amsterdam/appartement-admiralengracht-164-h/44… | https://www.funda.nl/detail/koop/amsterdam/appartement-quellijnstraat-138-h/446… | https://www.funda.nl/detail/koop/amsterdam/appartement-kromme-leimuidenstraat-8… |
| `lastModified` |  |  |  |
| `sitemapBucket` |  |  |  |
| `officeId` | 24605 | 10164 | 63851 |
| `officeUuid` |  |  |  |
| `officeTenant` |  |  |  |
| `officeUrl` | https://www.funda.nl/makelaar/24605-hallie-en-van-klooster-makelaardij/ | https://www.funda.nl/makelaar/10164-jeroen-van-den-boogaard-makelaars/ | https://www.funda.nl/makelaar/63851-de-huizenbemiddelaar-betrokken-bij-iedere-s… |
| `officeName` | (hidden in sample) | (hidden in sample) | (hidden in sample) |
| `listingsCount` |  |  |  |
| `streetAddress` | Admiralengracht 164 | Quellijnstraat 138 | Kromme Leimuidenstraat 8 |
| `city` | Amsterdam | Amsterdam | Amsterdam |
| `region` | Noord-Holland | Noord-Holland | Noord-Holland |
| `postalCode` | 1057GH | 1073XM | 1059EM |
| `neighborhood` | Filips van Almondekwartier | Gerard Doubuurt | Aalsmeerwegbuurt-Oost |
| `neighborhoodId` |  |  |  |
| `municipality` | Amsterdam | Amsterdam | Amsterdam |
| `areaIdentifiers` | ["nl","amsterdam/straat-admiralengracht","amsterdam","gemeente-amsterdam","prov… | ["nl","amsterdam/straat-quellijnstraat","amsterdam","gemeente-amsterdam","provi… | ["nl","amsterdam/straat-kromme-leimuidenstraat","amsterdam","gemeente-amsterdam… |
| `price` | 995000 | 1250000 | 525000 |
| `priceCurrency` | EUR | EUR | EUR |
| `priceDisplay` | € 995.000 | € 1.250.000 | € 525.000 |
| `priceType` | regular | regular | regular |
| `priceCondition` | kosten_koper | kosten_koper | kosten_koper |
| `originalPrice` |  |  |  |
| `isAuction` | false | false | false |
| `isSoldOrRented` | false | false | false |
| `floorArea` | 125 | 132 | 53 |
| `plotArea` |  |  |  |
| `rooms` | 6 | 6 | 3 |
| `bedrooms` | 5 | 3 | 2 |
| `energyLabel` | B | A | D |
| `objectType` | apartment | apartment | apartment |
| `offeringType` | buy | buy | buy |
| `zoning` | residential | residential | residential |
| `publishDate` | 2026-11-27T01:00:03.0910762+01:00 | 2026-11-27T00:00:03.7306324+01:00 | 2026-11-26T21:15:48.8294729+01:00 |
| `promoText` | 4/5 bedrooms - Large garden - Recently renovated - Canal view | Fantastisch drie laags benedenhuis met tuin in de bruisende Pijp | Za & zo 28/29-11: eerste bezichtigingen! Plan nu jouw bezichtiging. |
| `agentAssociation` | NVM | NVM | VN |
| `agentPersonName` | (hidden in sample) |  |  |
| `agentPersonImage` | (hidden in sample) |  |  |
| `imageUrl` | https://cloud.funda.nl/tiara-media/a125b726-58bf-4bcf-9df8-be9f299d02d7/9af0ed1… | https://cloud.funda.nl/tiara-media/b1672c2d-cb89-4915-88e9-a829382c94bc/d807e32… | https://cloud.funda.nl/tiara-media/d1a6732f-ee72-42ea-a280-0aba21c5e476/0b73395… |
| `images` | ["https://cloud.funda.nl/tiara-media/a125b726-58bf-4bcf-9df8-be9f299d02d7/9af0e… | ["https://cloud.funda.nl/tiara-media/b1672c2d-cb89-4915-88e9-a829382c94bc/d807e… | ["https://cloud.funda.nl/tiara-media/d1a6732f-ee72-42ea-a280-0aba21c5e476/0b733… |
| `imagesCount` | 50 | 50 | 50 |
| `availableMediaTypes` | ["floor_plan","photo_360","video"] | ["floor_plan","photo_360","video"] | ["floor_plan","photo_360","video"] |
| `productEntitlement` | ["agent_name","agent_profile_link","all_characteristics","association_logo","br… | ["agent_name","agent_profile_link","all_characteristics","association_logo","br… | ["agent_name","agent_profile_link","all_characteristics","association_logo","br… |
| `description` | Aan de geliefde Admiralengracht in De Baarsjes vind je deze sfeervolle dubbele … | Fantastisch gerenoveerd drie laags benedenhuis met zonnige tuin, midden in de b… | De charme van de Amsterdamse jaren ’30-architectuur, gecombineerd met een inter… |
| `googleMapsUrl` |  |  |  |
| `cadastralMapBaseUrl` |  |  |  |
| `insightsCity` |  |  |  |
| `province` |  |  |  |
| `population` |  |  |  |
| `staticMapUrl` |  |  |  |
| `brokerSearchUrl` |  |  |  |
| `geoJsonGeometry` |  |  |  |
| `geoIdentifier` |  |  |  |
| `areaType` |  |  |  |
| `listingCount` |  |  |  |
| `affiliation` |  |  |  |
| `slogan` |  |  |  |
| `employeeCount` | 0 | 0 | 0 |
| `office` | {"officeId":"24605","name":"(hidden in sample)","url":"https://www.funda.nl/mak… | {"officeId":"10164","name":"(hidden in sample)","url":"https://www.funda.nl/mak… | {"officeId":"63851","name":"(hidden in sample)","url":"https://www.funda.nl/mak… |
| `contentDepth` | guest_preview | guest_preview | guest_preview |
| `sourceLayer` | pinia+jsonld+dom+app-v4 | pinia+jsonld+dom+app-v4 | pinia+jsonld+dom+app-v4 |
| `scrapedAt` | 2026-11-27T01:14:19.483788+00:00 | 2026-11-27T01:14:19.483788+00:00 | 2026-11-27T01:14:19.483788+00:00 |
| `address` |  |  |  |
| `geo` | {"lat":52.370358,"lng":4.857276} | {"lat":52.356487,"lng":4.8939924} | {"lat":52.34889,"lng":4.8501496} |
| `org` | {"name":"(hidden in sample)","id":"24605"} | {"name":"(hidden in sample)","id":"10164"} | {"name":"(hidden in sample)","id":"63851"} |
| `web` | {"website":"https://www.hallie-vanklooster.nl","socials":["https://www.facebook… | {"website":"https://www.jeroenvandenboogaard.nl","socials":["https://www.facebo… | {"website":"https://www.dehuizenbemiddelaar.nl/amsterdam","socials":[]} |
| `leadSource` | detail+office | detail+office | detail+office |
| `leadReveal` | visible | visible | visible |
| `leadAbsences` | {} | {"person":"not_verified"} | {"person":"not_verified","web_socials":"not_verified"} |
| `sharingUrl` | https://www.funda.nl/detail/17326633 | https://www.funda.nl/detail/17325989 | https://www.funda.nl/detail/17326653 |
| `offeredSince` | Vandaag | Vandaag | 2026-11-26 |
| `balconyGarden` | Achtertuin | Achtertuin |  |
| `heating` | Cv-ketel | Cv-ketel en gehele vloerverwarming | Elektrische verwarming en gehele vloerverwarming |
| `insulation` | Dubbel glas, HR-glas en HR+ glas | Dakisolatie, dubbel glas, HR+ glas, muurisolatie en vloerisolatie | Grotendeels dubbelglas, HR-glas en vloerisolatie |
| `ownershipSituation` | Gemeentelijk eigendom belast met erfpacht | Volle eigendom | Volle eigendom |
| `vveContribution` | 204 | 200 | 202.56 |
| `locationType` | Aan rustige weg, aan vaarwater, aan water, in woonwijk en vrij uitzicht | Aan rustige weg en in woonwijk | Aan rustige weg en in woonwijk |
| `volumeM3` | 441 | 470 | 175 |
| `roofType` | Plat dak bedekt met bitumineuze dakbedekking |  | Plat dak bedekt met bitumineuze dakbedekking |
| `energyLabelDetail` | B | A | D |
| `pricePerM2` | 7960 | 9470 | 9906 |
| `timeOnMarket` | 0 | 0 | 1 |
| `id` | 44699360 | 44698616 | 80053926 |
| `engine` | funda-http | funda-http | funda-http |
| `addressCheck` | {"status":"ok","precision":"address","countryCode":"NL","distanceKm":0,"referen… | {"status":"ok","precision":"address","countryCode":"NL","distanceKm":0,"referen… | {"status":"ok","precision":"address","countryCode":"NL","distanceKm":0,"referen… |

The sample hides agent and office contact details; published names, agent photos and office phones or emails can be delivered.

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
Use the OpenData MCP server to collect Funda Netherlands Listings data. Request: Dutch city, municipality or province: amsterdam; Homes for sale or for rent: For sale (koop). Return up to 20 rows (one row per entity) as a table with these columns: name, type, status, country, authority, source, brand, listingId, urlId, internalListingId. Tell me how many rows were delivered and what they cost before showing them.
```

**Prompt to analyse the CSV**

```text
I attached a CSV export of Funda Netherlands Listings (101 columns, one row per entity). Compare prices for homes with similar living areas. Filter by bedroom count to compare homes of a similar size. Sort by publication date to review recently listed homes. Use only the values in the file and point out empty columns instead of guessing. Note: The sample hides agent and office contact details; published names, agent photos and office phones or emails can be delivered.
```

## n8n, Clay and Make

All three run `lentic_clockss/funda-scraper` with your Apify token; cap spending with `maxTotalChargeUsd`.

**Apify API**

```bash
curl -X POST "https://api.apify.com/v2/acts/lentic_clockss~funda-scraper/run-sync-get-dataset-items?maxTotalChargeUsd=1" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"channel": "koop", "selectedAreas": ["amsterdam", "utrecht"], "maxResults": 3}'
```

**n8n**: Apify node ([integration docs](https://docs.apify.com/platform/integrations/n8n)) → *Run an Actor and get dataset* → Actor `lentic_clockss/funda-scraper` → paste the example input. Or the [n8n-nodes-opendata-actors](https://github.com/kaneliu120/n8n-nodes-opendata-actors) community node with *Max Total Charge (USD)* (`maxTotalChargeUsd`, default $1).

**Clay**: *Run Apify Actor* ([Clay × Apify](https://www.clay.com/integrations/data-provider/apify)); replace the `{{…}}` placeholder with a column reference.

```json
{
  "actorId": "lentic_clockss/funda-scraper",
  "input": {
    "channel": "koop",
    "selectedAreas": [
      "amsterdam",
      "utrecht"
    ],
    "maxResults": 3,
    "selectedArea": "{{Selected area}}"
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

### How much does it cost to scrape Funda?

The Actor uses pay-per-event pricing. The start event costs $0.005 per GB of allocated memory, with a minimum of one event. Default memory is 256 MB, so a normal start costs $0.005. Platform usage is included in these prices.

| Apify plan | Start at 256 MB | Price per row | Price per 1,000 rows |
| --- | --- | --- | --- |
| Free | $0.005 | $0.003 | $3.00 |
| Starter | $0.005 | $0.0027 | $2.70 |
| Scale | $0.005 | $0.0024 | $2.40 |
| Business | $0.005 | $0.0021 | $2.10 |
| Platinum | $0.005 | $0.0021 | $2.10 |
| Diamond | $0.005 | $0.0021 | $2.10 |

`maxResults` applies to each selected area or detail URL, defaults to 70 and accepts up to 500. Larger requests are collected in parts of 70. All row types count together; `maxPages`, availability and duplicate removal can reduce the number delivered.

The Free plan is limited to 200 rows per run and 10 runs of this Actor. These are limits set by the publisher. Paid plans do not have the 10-run cap. Set **Maximum cost per run** (`maxTotalChargeUsd` in the API) to cap the whole run's charges.

Example: two areas delivering 3 distinct rows each give 6 rows. On the Free plan at 256 MB, the cost is `6 × $0.003 + $0.005 = $0.023` for one normal start.

- The Apify Free plan includes **$5.00** in monthly usage credit (about **1,666 rows** at `$0.003` per row across Free-plan runs capped at 200 rows per run).

### Limitations

- Coverage is public Dutch residential listings, not Belgium, other European markets or unlisted NVM homes.
- Agency filters, private homeowner or landlord contacts, bidding and viewing services are excluded.
- You can request 1 to 100,000 rows, with 200, 1,000 and 5,000 as presets; fewer arrive if fewer homes match.

- Coverage is Funda's Dutch property offering only.
- No signed-in content or guaranteed contact-field completeness. Rows use `contentDepth: "guest_preview"`.
- Sitemap rows omit property details by default. Enable `sitemapDetails` or request relevant fields to add them.
- Image lists, individual media lists and office employee lists are capped at 50 entries; count fields can show larger totals. Oversized `raw` data is trimmed.
- Searches cover current listings, not a historical sales archive.

## FAQ

**What information is in the Funda listings CSV?**

Each row describes one home, with its location, type, room counts and living area in square meters. You can compare prices in euros and energy ratings, read descriptions and view photos and listing links. Agency details can include published agent names and photos and office phones or emails. Private seller phones and emails are not collected. The sample on this page shows the exact column names.

**How do I order Funda koop or huur listings for Amsterdam?**

Name the Dutch city or municipality, such as Amsterdam, Rotterdam or Utrecht, and choose For sale (koop) or For rent (huur). Write the place as in a Funda search link, in lower case with hyphens, for example den-haag; a province also works. Property type (House or Apartment) and Minimum living area in square metres are optional, and you set the number of rows. There is no agency filter, but the agency name appears on every row.

**Does the Funda file include Belgian listings or unlisted homes?**

No. Coverage is public residential listings on Funda.nl in the Netherlands; Belgium and other European markets are not included, and neither are unlisted NVM broker pocket listings. You can request any whole number of rows from 1 to 100,000, with 200, 1,000 and 5,000 as presets. If fewer homes match your city, you receive only the matching ones.

**Can I get a list of Rotterdam homes for sale on Funda with the agency?**

Yes. Order Rotterdam with For sale (koop) and set the number of rows. Each row carries the price as displayed, the agency name and the listing link, so you can sort the homes by price, see which agency markets each one and open the listing for detail. Amsterdam rentals are ordered the same way with For rent (huur).

**How long does a Funda listings order take?**

Funda listings for your city are collected after you pay. Most orders arrive within 24–48 hours of payment and all within 72 hours, and the CSV is downloaded from the order page. If the city has fewer koop or huur listings than the rows you paid for, the amount for the rows not delivered is credited to your account balance automatically.

**Is it legal to scrape Funda?**

This Actor collects public data. You are responsible for checking Funda's terms and applicable data-protection law. Personal data requires a lawful basis; public availability alone does not authorize every reuse.

**Why did my run end as ABORTED?**

Read the status message. The automatic-resumption message described above means a temporary pause, not a completed failure. Other aborts, including manual stops, do not imply automatic resumption.

**Why are some fields empty?**

Funda may not publish them, the chosen channel may not include them, or enrichment may be disabled or unsuccessful. loginGatedFields flags detected sign-in restrictions; it does not grant access.

**Why do `leadAbsences` reasons look different?**

From November 2026 each reason is an English code, sometimes followed by a note in parentheses. Filter on the code before the parenthesis. Earlier values were Chinese (JSON-escaped here): "\u95f8\u95e8\u9501" → gated . "\u672a\u9a8c\u8bc1" → not_verified ( not_queried on area and insights rows). "\u672c\u7ad9\u65e0" , with or without "\uff1a" and a note → not_verified . Runs before 12 November 2026 also used it for "\u672a\u91c7\u96c6" ; use the table there. "\u672a\u91c7\u96c6" → the first matching line: Rows New code rowType office , emails gated rowType office , other fields not_verified rowType area or insights not_queried leadSource detail+office not_collected sourceLayer has makelaar not_extracted sourceLayer has ldp not_collected sourceLayer has sitemap not_on_index_page other rows not_on_list_page not_verified does not prove that Funda lacks the value.

**Can I get English descriptions?**

Set locale to en for English detail pages where available; not every source field is translated.

**Are broker contacts the homeowner's details?**

No. Public office contacts are not private owner contacts. Contact forms and signed-in details are not exposed by this Actor.

**Why did my Free-plan runs stop after ten runs?**

The publisher allows 10 runs and at most 200 rows per run on the Free plan. A paid Apify plan removes that run-count cap.

## Related real estate sources

- [99.co Singapore Property Listings | Prices, Area & Type](ninetynine-co-sg.md)
- [Apartments.com Rentals | US & Canada Apartments & Houses](apartments-com.md)
- [Bayut Listings | UAE, Saudi Arabia, Egypt & Gulf Property](bayut-com.md)
- [Booli Sweden Homes | List Prices, Sold Prices & Agencies](booli-se.md)
- [Craigslist Housing | City Site Rentals & For-Sale Posts](craigslist-com.md)
- [Daft.ie Irish Listings | Ireland Residential Sale & Rent](daft-ie.md)
- [Dot Property Listings | Price, Beds & Indoor Area](dotproperty-com.md)
- [FINN.no Norway Property Listings | Sale & Rent](finn-no.md)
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
