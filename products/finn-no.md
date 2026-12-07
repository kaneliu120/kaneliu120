# FINN.no Norway Property Listings | Sale & Rent

**FINN.no 挪威房源｜出售与出租**

Real estate / 房产 · Source: finn.no/realestate · Full web page: [https://kaneliu120.github.io/datasets/finn-no/](https://kaneliu120.github.io/datasets/finn-no/)

This product delivers public FINN.no real estate listings from across Norway as a CSV, gathered for the city or municipality and the til salgs or til leie category you choose.

| | |
|---|---|
| Coverage | Norwegian property listings from FINN.no across homes for sale, rentals, leisure properties and new developments, one row per entity. |
| Collection modes | Search, Specific ads, Office profiles, Discovery, Services and Nybrukt |
| Row contract | 1 row = 1 entity. Each row is one public FINN.no home listing in Norway, with prices and details to compare homes. |
| Output fields | 187 documented; free sample has 62 columns, collected 2026-11-26 |
| Order size | 1–100,000 rows per shop order (default 200) |

## Where to get it

| Channel | Link |
|---|---|
| OpenData Shop | [Order as CSV or Excel (English product page)](https://shop.opendata.best/products/finn-listings) |
| OpenData Shop | [中文商品页](https://shop.opendata.best/products/finn-listings?lang=zh) |
| Free sample | [Online sample preview](https://shop.opendata.best/samples/finn-listings) |
| Free sample | [Download the sample CSV (no login)](https://shop.opendata.best/samples/finn-listings.csv) |
| Claude | [Connect Claude to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-claude) |
| Gemini | [Connect Gemini CLI to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-gemini) |
| MCP gateway | [OpenAPI description of this source's MCP tool](https://ai.opendata.best/s/finn-no/openapi.json) |
| Apify Store | [Apify Actor finn-scraper](https://apify.com/lentic_clockss/finn-scraper) |
| x402 (USDC on Base) | [OpenAPI description, pay per row without an account](https://x402.opendata.best/s/finn-no/openapi.json) |
| RapidAPI | [RapidAPI listing (Regional Property Data team)](https://rapidapi.com/opendata-best-regional-property-data/api/finn-no-norway-real-estate-listings) |
| APIHub.io gateway | [OpenAPI 3.0 description of the APIHub.io gateway](https://ah-finn-no.opendata.best/s/finn-no/openapi.json) |
| n8n | [n8n-nodes-opendata-actors (OpenData Catalog node, source finn-no)](https://www.npmjs.com/package/n8n-nodes-opendata-actors) |
| Wiki | [Encyclopedia article for this Actor / Worker](https://kaneliu120.github.io/wiki/actors/finn-no/) |
| Wiki | [Directory of all public Apify Actors and Workers](https://kaneliu120.github.io/wiki/apify-actors/) |
| Hugging Face | [Sample CSV on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/samples/finn-listings.csv) |
| Hugging Face | [Product documentation on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/products/finn-no.md) |
| Web page | [https://kaneliu120.github.io/datasets/finn-no/](https://kaneliu120.github.io/datasets/finn-no/) |

MCP endpoint for this source: `https://ai.opendata.best/s/finn-no/mcp` · all sources: `https://ai.opendata.best/mcp` (MCP clients only).

x402 pay-per-call endpoint: `https://x402.opendata.best/s/finn-no/v1/search` (402 quote, USDC on Base).

## Overview

You get a file with one row per home listing, read from public FINN.no real estate pages for your chosen place.

You can compare addresses, map positions and home types, with bedroom counts, floor area and building details. You get price text in Norwegian kroner, including the total shown, plus asking prices and common monthly costs where published. You can read home descriptions, see photos and listing links, and compare amenities, viewing times and update dates. You can see agency names and public agent names, job titles, work phones and emails; private-seller contacts stay empty.

Coverage is residential homes for sale or rent in a Norwegian city, municipality, county or FINN location code.

### What the file contains

- **Homes and locations.** You can compare addresses, map positions and home types, with bedroom counts, floor area and building details.
- **Prices and costs.** You get price text in Norwegian kroner, including the total shown, plus asking prices and common monthly costs where published.
- **Photos and viewing details.** You can read home descriptions, see photos and listing links, and compare amenities, viewing times and update dates.
- **Agents and agencies.** You can see agency names and public agent names, job titles, work phones and emails; private-seller contacts stay empty.

### What does FINN.no Scraper do?

FINN.no Scraper collects public information from `finn.no`. Start with a location, keyword or listing URL. Each row represents a listing, office profile or service result, depending on your input.

- **Search:** choose a `channel` and enter `location` or `q`.
- **Specific ads:** use `detailUrls` instead of searching.
- **Office profiles:** use `channel: "office"` with `officeUrl`.
- **Discovery:** use feeds, sitemaps or map areas to find ads.
- **Additional data:** select an `appsgwService`, or browse refurbished electronics with `channel: "nybrukt"`.

`enrichDetails` is on by default. Optional neighborhood, ownership-history, area-profile and office enrichment is off by default and adds fields to the listing row, not separate billed rows. Nybrukt variant expansion is also off by default; each delivered variant row is billed.

### What data can you extract from FINN.no?

#### Listing rows

Fields vary by channel and what FINN publishes. Search-only rows can contain fewer details than individual ads.

| Field | Description | Example |
| --- | --- | --- |
| `listingId` | FINN identifier; also available as `finnkode` for ads | `123456789` |
| `name` | Listing headline | `Example apartment in Oslo` |
| `listingUrl` | Source ad URL | `https://www.finn.no/realestate/homes/ad.html?finnkode=123456789` |
| `channel` | Selected listing category | `sale` |
| `priceDisplay` | Published price text, usually NOK | `3 900 000 kr` |
| `bedrooms` | Number of bedrooms | `2` |
| `areaSqm` | Property area in square metres | `65` |
| `address` | Location text or structured address | `Oslo` |
| `propertyType` | Property category | `Leilighet` |
| `ownershipType` | Ownership category | `Selveier` |
| `imageUrls` | Available photo URLs | `[]` |
| `facilities` | Published amenities | `["Balkong"]` |
| `viewings` | Viewing information, when available | `[]` |
| `phones` | Published contact numbers | `[{"value":"+1 555 0100","type":"mobile"}]` |
| `emails` | Published contact emails | `[{"value":"name@example.com","type":"work"}]` |
| `person` | Contact name and role | `{"name":"Jane Doe","role":"Agent"}` |
| `org` | Brokerage or company | `{"name":"Example Agency"}` |
| `leadAbsences` | Reasons contact information is missing | `{}` |
| `enrichment` | Optional supplementary information | `{}` |
| `scrapedAt` | Collection timestamp | `2026-10-24T08:00:00+00:00` |

#### Office rows

These use `type: "office"`; a profile title is not a guarantee of complete contact information.

| Field | Description | Example |
| --- | --- | --- |
| `officeName` | Profile heading | `Example Agency` |
| `officeUrl` | Supplied FINN profile URL | `https://www.finn.no/realestate/agent/` |

#### Nybrukt rows

Products and reseller variants use listing rows with additional fields when available.

| Field | Description | Example |
| --- | --- | --- |
| `sku` | Variant identifier | `EXAMPLE-SKU` |
| `condition` | Published condition | `Grade A` |
| `storage` | Storage capacity | `128 GB` |
| `seller_name` | Reseller name | `Example Seller` |
| `price_currency` | Currency code | `NOK` |

#### Service rows

| Field | Description | Example |
| --- | --- | --- |
| `service` | Requested service | `location_autocomplete` |
| `serviceDataJson` | Structured service result stored as a JSON string | `"{\"name\":\"Oslo\"}"` |
| `httpStatus` | Service response status | `200` |

### How to scrape FINN.no

1. Open FINN.no Scraper in Apify Console.
2. Enter `location`, such as `Oslo`, or paste a listing into `detailUrls`.
3. Set `maxResults` to `3` for a small first run.
4. Click **Start** and inspect the dataset when the run finishes.
5. Download rows or read them through the API.

Empty input starts an example requesting 3 homes for sale in Oslo from the form's sample values. It is billed normally; it is not a free preview. A place, keyword or listing URL can be the only target field. Specialized channels still need the settings described below; there is no `mode` input.

#### Search

Real-estate channels are `sale`, `rent`, `projects`, `leisure`, `leisure_plots`, `plot`, `commercial`, `abroad` and `planned`. Other search channels are `torget`, `car`, `mc`, `boat`, `caravan` and `job`. A keyword without a location uses Oslo. For `abroad`, leave location unset; Norwegian location filters can exclude overseas listings.

#### Specific ads

Fill `detailUrls` with one or more FINN ad URLs. These replace the usual search. FINN subdomains, addresses without a scheme and `http://` addresses are normalized to `https://www.finn.no`.

#### Office profiles

Set `channel` to `office` and provide `officeUrl` or profile URLs in `detailUrls`. Do not rely on `officeUrl` alone to select this channel.

#### Discovery

`feed: true` reads recent entries for `torget` or `job`. `enumerateMode: "sitemap"` discovers listing URLs; `seed_pool` uses previously discovered URLs with a sitemap fallback. Map options use `mapBbox` and optional `mapLayers`; rows from several layers are merged and deduplicated. Discovery does not guarantee every active ad.

#### Services and Nybrukt

Use `appsgwService` with the matching term or identifier. Service results are not necessarily property listings. For refurbished electronics, set `channel: "nybrukt"` and use `nybruktCategory` or `nybruktProduct`. `nybruktExpandVariants` changes category collection to reseller-variant rows.

### What you can do with it

- Filter by bedroom count to compare similarly sized homes.
- Compare asking prices with the displayed total and common monthly costs.
- Count listings by property type to compare houses and apartments.

### Why use this FINN.no scraper?

- **Pay per delivered row:** unsuccessful page attempts are not billed as rows.
- **Keep partial results:** a run that reaches its timeout delivers the rows collected so far and gives you a cursor to continue.
- **Understand failures:** `ERROR_SUMMARY` and `RUN_SUMMARY` provide failure or partial-result information.
- **Avoid invented details:** unavailable source fields remain empty or absent.
- **Batch specific inputs:** provide several `detailUrls` or supported `appsgwIds` in one run.
- **No proxy configuration:** you do not need to set up proxies.

## 中文说明

每条是挪威 FINN.no 上的一条公开住宅房源，提供价格和详情，方便比较。填写“挪威城市或市镇”，选择“出售或出租房屋”，还可选择“房产类型”。

你会得到一份文件，每条是一条住宅房源，来自你所选地点的 FINN.no 公开房地产页面。

你可以比较地址、地图位置、住宅类型、卧室数、面积和建筑信息。价格文字以挪威克朗标示，包含显示的总价，以及已公布的要价和每月公共费用。你可以阅读住宅介绍、查看照片和房源链接，比较设施、看房时间和更新日期。还可查看中介机构名称和公开的经纪人姓名、职位、工作电话及邮箱；个人卖家的联系方式保持为空。

覆盖挪威城市、市镇、郡或 FINN 地点代码对应的出售或出租住宅。

- **住宅与位置**：你可以比较地址、地图位置、住宅类型、卧室数、面积和建筑信息。
- **价格与费用**：你会得到以挪威克朗标示的价格文字，包括显示的总价，以及已公布的要价和每月公共费用。
- **照片与看房信息**：你可以阅读住宅介绍、查看照片和房源链接，比较设施、看房时间和更新日期。
- **经纪人与中介机构**：你可以查看中介机构名称和公开的经纪人姓名、职位、工作电话及邮箱；个人卖家的联系方式保持为空。

**用法**

- 按卧室数筛选，比较大小相近的住宅。
- 比较要价、页面显示的总价和每月公共费用。
- 按房产类型统计房源数量，比较独立住宅与公寓。

**限制**

- 仅覆盖 FINN.no Eiendom 的住宅房源；不包含 FINN Bil、Torget、Jobb 和全挪威搜索。
- 不包含挪威个人身份证号码，不代为出价竞买，个人卖家的联系方式保持为空。
- 表单没有卧室数筛选；你可以在文件中按卧室数筛选。
- 可订购 1 至 100,000 条，预设为 200、1,000 和 5,000 条；匹配住宅较少时返回的条数也会较少。

## Input parameters

All 54 parameters of the Apify Actor `lentic_clockss/finn-scraper` (from its input schema).

| Parameter | Title | Type | Default / allowed | What it does |
|---|---|---|---|---|
| `location` | Location | string | — | Enter a Norwegian place name, such as Oslo or Bergen, or a FINN location code such as 0.20061. With no target supplied, the Actor requests a small Oslo example. |
| `channel` | Channel | string | default `"sale"`; one of `sale`, `rent`, `projects`, `leisure`, `leisure_plots`, `plot`, `commercial`, `abroad`, `planned`, `office`, `torget`, `car`, `mc`, `boat`, `caravan`, `job`, `nybrukt` | Choose the FINN category to collect. Office profiles require officeUrl or profile URLs in detailUrls; Nybrukt collects refurbished electronics. |
| `q` | Search query | string | — | Search words for the selected FINN category. A keyword without a location uses Oslo. |
| `detailUrls` | Detail URLs | array | — | Collect specific FINN ad URLs instead of running the usual search. Enter one URL per line, such as https://www.finn.no/realestate/homes/ad.html?finnkode=123456789. |
| `officeUrl` | Office URL | string | — | FINN agency or company profile URL. Set channel to office; officeUrl or profile URLs in detailUrls are required for that channel. |
| `maxResults` | Max results per location, URL, or ID | integer | default `70`; 1–2000 | Maximum delivered rows per location search, detail URL or service ID. Default 70; larger requests are collected in parts of 70, within the run charge limit and the free-plan limit of 200 rows per run and 10 runs. |
| `maxPages` | Max pages | integer | default `1`; 1–100 | Search-page setting from 1 to 100. Collection may expand this setting to reach maxResults, so it is not a strict one-page limit. |
| `fetchAllPages` | Fetch all pages | boolean | default `false` | Continue through available search pages while staying within maxResults. This does not guarantee that every matching ad is available. |
| `feed` | Feed enumeration | boolean | default `false` | Read recent feed entries for the torget or job channel instead of a regular search. |
| `enumerateMode` | Discover listing URLs | string | one of `sitemap`, `seed_pool`, `map`, `mapBbox`, `mapLayers` | Discover ads from a sitemap, a saved collection of URLs or a map area. To collect individual listings you already know, put their URLs in detailUrls instead. |
| `revealPhones` | Include available vehicle phone numbers | boolean | default `false` | Request available phone numbers for vehicle ads. Numbers that are not publicly provided remain unavailable. |
| `appsgwService` | FINN data service | string | — | Choose a FINN data service, such as location_autocomplete, company_profile or messaging_ad_store. Supply the matching term or identifier in the fields below. |
| `appsgwTerm` | Service search term | string | — | Search term for suggestion services, or job-title text for supported occupation services. |
| `appsgwId` | Service identifier | string | — | One identifier for the selected service: an ad, organization, postal area, occupation or agent identifier. |
| `appsgwIds` | Service identifiers | array | — | List of ad identifiers for messaging_ad_store. All returned rows count toward the run charge limit. |
| `appsgwLimit` | Suggestion limit | integer | 1–100 | Maximum suggestions requested from a suggestion service, from 1 to 100. Leave empty to use its default; maxResults still limits delivered rows. |
| `nybruktCategory` | Nybrukt category | string | — | Refurbished-electronics category with channel set to nybrukt: mobil, nettbrett, smartklokke, lyd or laptop. These mean phones, tablets, smartwatches, audio and laptops. |
| `nybruktProduct` | Nybrukt product slug | string | — | Product slug with channel set to nybrukt, for example apple,iphone-14. Returns available reseller or product-variant rows. |
| `nybruktExpandVariants` | Expand Nybrukt variants | boolean | default `false` | For a Nybrukt category, expand products into available reseller-variant rows. Off by default; each delivered variant counts as one billed row. |
| `mapBbox` | Map area coordinates | string | — | Map area as min_lon,min_lat,max_lon,max_lat. If omitted for map discovery, the default covers southern Norway. |
| `mapLayers` | Map layers | array | — | FINN map-layer identifiers to include. Several layers are queried for the same area, then merged and deduplicated by listing ID; the combined result still stays within maxResults. Leave empty to use the available public-search layers. |
| `priceFrom` | Price from (NOK) | integer | 0–… | Minimum price in Norwegian kroner for supported search channels. |
| `priceTo` | Price to (NOK) | integer | 0–… | Maximum price in Norwegian kroner for supported search channels. |
| `priceCollectiveFrom` | Collective price from | integer | 0–… | Minimum collective price in Norwegian kroner, where this property filter is supported. |
| `priceCollectiveTo` | Collective price to | integer | 0–… | Maximum collective price in Norwegian kroner, where this property filter is supported. |
| `areaFrom` | Area from (m²) | integer | 0–… | Minimum property area in square metres. |
| `areaTo` | Area to (m²) | integer | 0–… | Maximum property area in square metres. |
| `plotAreaFrom` | Plot area from (m²) | integer | 0–… | Minimum plot area in square metres. |
| `plotAreaTo` | Plot area to (m²) | integer | 0–… | Maximum plot area in square metres. |
| `minBedrooms` | Min bedrooms | integer | 0–20 | Minimum number of bedrooms, from 0 to 20. |
| `propertyType` | Property type | string | — | FINN property category ID or label, such as 3 or leilighet for apartments. |
| `ownershipType` | Ownership type | string | — | FINN ownership category ID or label, such as 3 or selveier for freehold ownership. |
| `constructionYearFrom` | Construction year from | integer | — | Earliest construction year to include, from 1800 to 2100. |
| `constructionYearTo` | Construction year to | integer | — | Latest construction year to include, from 1800 to 2100. |
| `published` | Published filter | string | — | FINN recency-filter value. This is not an automatically advancing date range. |
| `videoType` | Video type | string | — | FINN video-filter value, where supported by the selected property category. |
| `energyLabel` | Energy label | array | — | Optional energy grades to keep, such as A, B or C. Grades A to G are accepted, as are FINN's numeric codes 1 to 7 (1 = A). Leave empty for all grades. |
| `sort` | Sort | string | one of `PUBLISHED_DESC`, `PRICE_ASC`, `PRICE_DESC`, `PRICE_ASKING_ASC`, `PRICE_ASKING_DESC`, `PRICE_SQM_ASC`, `PRICE_SQM_DESC`, `AREA_PROM_ASC`, `AREA_PROM_DESC` | Choose the ordering of search results. Unrecognized values are ignored rather than failing the run. |
| `enrichDetails` | Enrich details | boolean | default `true` | Add available listing details, including viewing information, facilities, photos and contact fields. Enabled by default; field availability varies by ad. |
| `enrichOffice` | Enrich office | boolean | default `false` | Add available office information to a listing row. Off by default; a published office link is required for additional profile details. |
| `enrichAreaProfile` | Enrich area profile | boolean | default `false` | Add available area-profile information to enrichment.areaProfile. Off by default; unavailable information may include an error description. |
| `enrichOwnershipHistory` | Enrich ownership history | boolean | default `false` | Add available property ownership-history information to enrichment.ownershipHistory. Off by default; coverage varies by ad. |
| `enrichNeighborhood` | Enrich neighborhood | boolean | default `false` | Add available neighborhood information to enrichment.neighborhood. Off by default; coverage varies by ad. |
| `incremental` | Skip previously seen ads | boolean | default `false` | Skip listing IDs remembered from previous runs. This does not detect price changes; a run with only previously seen listings can succeed with no new rows. |
| `stateKey` | Seen-ads memory name | string | — | Optional name for the list of previously seen ads used by incremental runs, so separate saved searches do not share one list. Use auto to derive a name from channel, location and search words. Leave empty to keep the shared list used by earlier runs. |
| `includeRaw` | Include extra source fields | boolean | default `false` | Include additional source fields on rows where supported. Off by default. |
| `fields` | Output field selection | array | — | Optional list of output field names to keep. Leave empty for full rows; selecting fields can omit useful listing details. |
| `omitNulls` | Omit empty fields | boolean | default `false` | Leave out fields that have no value instead of writing them as null. Off by default. |
| `compact` | Compact rows | boolean | default `false` | Keep the main listing fields and drop bulky optional fields such as extra source data. Off by default. |
| `webhookUrl` | Webhook URL | string | — | Optional HTTPS address for a result notification. Notification failures are reported as warnings. |
| `notifyOnlyChanges` | Notify only about new ads | boolean | default `false` | Send the result notification only when the run delivered at least one ad that was not seen before. Off by default. |
| `notificationLimit` | Ads per notification | integer | default `10`; 1–500 | Maximum number of ads summarized in one result notification, from 1 to 500. |
| `workerBaseUrl` | Developer testing | string | — | Leave empty. Used only by the developer for testing. |
| `cursor` | Continue from cursor | string | — | Continue a run that stopped at its time limit or was aborted gracefully: paste RUN_SUMMARY.nextCursor from that run and keep the rest of the input the same. A cursor works once and is valid for 6 hours. Usually leave empty. |

### Example input

**Example input**

```json
{
  "location": "Bergen",
  "channel": "rent",
  "maxResults": 3
}
```

**Example input**

```json
{
  "detailUrls": [
    "https://www.finn.no/realestate/homes/ad.html?finnkode=123456789"
  ],
  "maxResults": 1
}
```

**Example input**

```json
{
  "channel": "office",
  "officeUrl": "https://www.finn.no/realestate/agent/",
  "maxResults": 1
}
```

## Output fields

| Field | Type | Title | Description |
|---|---|---|---|
| `name` | string \| null |  |  |
| `type` | string \| null |  |  |
| `status` | string \| null |  |  |
| `country` | string \| null |  |  |
| `authority` | string \| null |  |  |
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
| `finnkode` | string \| null |  |  |
| `listingId` | string \| null |  |  |
| `listingUrl` | string \| null |  |  |
| `channel` | string \| null |  |  |
| `listingType` | string \| null |  |  |
| `sellerType` | string \| null |  |  |
| `integrityToken` | string \| null |  |  |
| `phoneCallbackUrl` | string \| null |  |  |
| `phoneNumberCallbackUrl` | string \| null |  |  |
| `contactType` | string \| null |  |  |
| `messagingUrl` | string \| null |  |  |
| `dealerProfileUrl` | string \| null |  |  |
| `dealerLogo` | string \| null |  |  |
| `dealerRegistrationUrl` | string \| null |  |  |
| `sitemapSeed` | string \| null |  |  |
| `phoneRevealRoute` | string \| null |  |  |
| `dealerName` | string \| null |  |  |
| `dealerPhone` | string \| null |  |  |
| `dealerEmail` | string \| null |  |  |
| `organisationName` | string \| null |  |  |
| `price` | number \| string \| null |  |  |
| `priceDisplay` | string \| number \| null |  |  |
| `description` | string \| null |  |  |
| `year` | number \| string \| null |  |  |
| `mileage` | number \| string \| null |  |  |
| `mileageUnit` | string \| null |  |  |
| `vin` | string \| null |  |  |
| `registrationNumber` | string \| null |  |  |
| `imageUrl` | string \| null |  |  |
| `imageUrls` | array \| null |  |  |
| `make` | string \| null |  |  |
| `model` | string \| null |  |  |
| `modelSpec` | string \| null |  |  |
| `fuel` | string \| null |  |  |
| `transmission` | string \| null |  |  |
| `tradeType` | string \| null |  |  |
| `mainSearchKey` | string \| null |  |  |
| `timestamp` | number \| string \| null |  |  |
| `scrapedAt` | string \| null |  |  |
| `sourceLayer` | string \| null |  |  |
| `contentDepth` | string \| null |  |  |
| `bedrooms` | number \| string \| null |  |  |
| `rooms` | number \| string \| null |  |  |
| `areaSqm` | number \| string \| null |  |  |
| `propertyType` | string \| null |  |  |
| `ownershipType` | string \| null |  |  |
| `facilities` | array \| null |  |  |
| `viewings` | array \| null |  |  |
| `agentName` | string \| null |  |  |
| `officeName` | string \| null |  |  |
| `officeUrl` | string \| null |  |  |
| `labels` | array \| null |  |  |
| `extras` | array \| null |  |  |
| `flags` | array \| null |  |  |
| `url` | string \| null |  |  |
| `dataType` | string \| null |  |  |
| `brand` | string \| null |  |  |
| `source` | string \| null |  |  |
| `updated` | string \| null |  |  |
| `published` | string \| null |  |  |
| `enrichment` | object \| null |  |  |
| `raw` | object \| null |  |  |
| `service` | string \| null |  |  |
| `serviceDataJson` | string \| null |  |  |
| `httpStatus` | number \| null |  |  |
| `value` | string \| number \| boolean \| null |  |  |
| `code` | string \| number \| null |  |  |
| `average` | number \| null |  |  |
| `median` | number \| null |  |  |
| `lowerQuartile` | number \| null |  |  |
| `upperQuartile` | number \| null |  |  |
| `numberOfEmploymentsWithEarnings` | number \| null |  |  |
| `updatedAt` | string \| null |  |  |
| `count` | number \| null |  |  |
| `totalCount` | number \| null |  |  |
| `subject` | string \| null |  |  |
| `image` | string \| null |  |  |
| `vertical` | string \| null |  |  |
| `trackingCategory` | string \| null |  |  |
| `segment` | string \| null |  |  |
| `isOwner` | boolean \| null |  |  |
| `disclaimer` | string \| null |  |  |
| `seller_id` | string \| null |  |  |
| `seller_name` | string \| null |  |  |
| `seller_logo` | string \| null |  |  |
| `seller_description` | string \| null |  |  |
| `product_id` | string \| number \| null |  |  |
| `productId` | string \| number \| null |  |  |
| `sku` | string \| null |  |  |
| `gtin` | string \| number \| null |  |  |
| `variant_id` | string \| null |  |  |
| `variantId` | string \| null |  |  |
| `variantSpecification` | object \| null |  |  |
| `condition` | string \| null |  |  |
| `storage` | string \| null |  |  |
| `colour` | string \| null |  |  |
| `battery_health_pct` | string \| number \| null |  |  |
| `reseller_variant_id` | string \| null |  |  |
| `reseller_lowest_price` | number \| null |  |  |
| `reseller_count_on_hand` | number \| null |  |  |
| `shipping_price_ore` | number \| null |  |  |
| `lowest_price` | number \| null |  |  |
| `price_currency` | string \| null |  |  |
| `url_slug` | string \| null |  |  |
| `available_discounts` | array \| null |  |  |
| `categories` | array \| null |  |  |
| `images` | array \| null |  |  |
| `model_id` | string \| number \| null |  |  |
| `bodyType` | string \| null |  |  |
| `fuelConsumption` | number \| string \| null |  |  |
| `wheelDrive` | string \| null |  |  |
| `owners` | number \| string \| null |  |  |
| `co2Emissions` | number \| string \| null |  |  |
| `equipment` | array \| null |  |  |
| `warranty` | string \| null |  |  |
| `damages` | array \| null |  |  |
| `repairs` | array \| null |  |  |
| `servicePlanFollowed` | string \| boolean \| null |  |  |
| `firstRegistration` | string \| null |  |  |
| `salesForm` | string \| null |  |  |
| `rightToExchange` | string \| boolean \| null |  |  |
| `exteriorColor` | string \| null |  |  |
| `doors` | number \| string \| null |  |  |
| `seats` | number \| string \| null |  |  |
| `bootSize` | number \| string \| null |  |  |
| `maxTrailerWeight` | number \| string \| null |  |  |
| `weight` | number \| string \| null |  |  |
| `engine` | string \| object \| null |  |  |
| `modelAndMake` | string \| null |  |  |
| `orgId` | string \| number \| null |  |  |
| `dealerAddress` | string \| object \| null |  |  |
| `tradeTypeLabel` | string \| null |  |  |
| `category` | string \| object \| null |  |  |
| `subCategory` | string \| object \| null |  |  |
| `adType` | string \| null |  |  |
| `docType` | string \| null |  |  |
| `series` | string \| null |  |  |
| `registrationClass` | string \| null |  |  |
| `title` | string \| null | Title | Listing headline, same as name. |
| `rowType` | string \| null | Row type | Kind of row, such as listing, variant or service result. |
| `item` | string \| object \| null | Service item | Item returned by a FINN data service, such as a suggestion link. |
| `indicativePrice` | number \| string \| null | Asking price | Published asking price. |
| `totalPrice` | number \| string \| null | Total price | Published total price including costs. |
| `commonMonthlyCost` | number \| string \| null | Shared monthly cost | Published shared monthly cost. |
| `monthlyRent` | number \| string \| null | Monthly rent | Published monthly rent for rentals. |
| `registrationCharge` | number \| string \| null | Registration charge | Published registration charge. |
| `collectiveAssets` | number \| string \| null | Collective assets | Published share of collective assets. |
| `taxValue` | number \| string \| null | Tax value | Published tax value. |
| `salesCostSum` | number \| string \| null | Sales costs | Published sum of purchase costs. |
| `floor` | number \| string \| null | Floor | Floor the unit is on. |
| `constructionYear` | number \| string \| null | Construction year | Year the building was constructed. |
| `plotArea` | number \| string \| null | Plot area | Plot area in square metres. |
| `usableArea` | number \| string \| null | Usable area | Usable area in square metres. |
| `usableIArea` | number \| string \| null | Internal usable area | Internal usable area in square metres. |
| `usableEArea` | number \| string \| null | External usable area | External usable area in square metres. |
| `openArea` | number \| string \| null | Open area | Open area, such as a balcony, in square metres. |
| `energyLabel` | string \| null | Energy label | Energy grade from A to G, when published. |
| `facilitiesRaw` | string \| null | Facilities text | Facilities as published, before splitting into a list. |
| `objectInfo` | string \| object \| null | Ad information | Ad reference block, including the FINN code and last change. |
| `officeId` | string \| number \| null | Office ID | FINN identifier of the listing office. |
| `edited` | string \| null | Last edited | Time the ad was last changed. |
| `adVersion` | string \| integer \| null | Ad version | Version number of the ad. |
| `broadcastedAt` | string \| null | First shown | Time the ad was first shown on FINN. |
| `disposed` | boolean \| null | Sold or taken down | Whether the ad is marked as sold or removed. |
| `datePosted` | string \| null | Date posted | Publication date given by the ad. |
| `validThrough` | string \| null | Valid through | Date the ad is shown until. |
| `hasBeenPublished` | boolean \| null | Has been published | Whether the ad has been published. |
| `isInactive` | boolean \| null | Inactive | Whether the ad is no longer active. |
| `keySha` | string \| null | Ad key fingerprint | Stable fingerprint of the ad identity. |
| `contacts` | array \| null | Contacts | Published contact people for the ad. |
| `contentHash` | string \| null | Content fingerprint | Fingerprint of the row content, useful for spotting changes between runs. |
| `capturedAt` | string \| null | Captured at | Time the row was captured. |

## Sample preview

All 3 rows of the free sample, one column per line; personal contact columns removed and emails masked. [Full sample CSV](https://shop.opendata.best/samples/finn-listings.csv)

| Column | Row 1 | Row 2 | Row 3 |
|---|---|---|---|
| `listingId` | 481552471 | 476484301 | 481610204 |
| `finnkode` | 481552471 | 476484301 | 481610204 |
| `name` | Lekker 3-R hjørneleilighet med solrik balkong \| Bad 2020 \| "Alt" inkl. i felles… | Nyrenovert og innbydende 4-roms leilighet \| Stor sydvendt terrasse på 84 m² \| D… | Innbydende 3-roms i toppleilighet - V.v og fyring inkl. -17 kvm terrasse med fa… |
| `title` | Lekker 3-R hjørneleilighet med solrik balkong \| Bad 2020 \| "Alt" inkl. i felles… | Nyrenovert og innbydende 4-roms leilighet \| Stor sydvendt terrasse på 84 m² \| D… | Innbydende 3-roms i toppleilighet - V.v og fyring inkl. -17 kvm terrasse med fa… |
| `type` | listing | listing | listing |
| `dataType` | listing | listing | listing |
| `status` | active | active | active |
| `country` | NO | NO | NO |
| `authority` | finn.no | finn.no | finn.no |
| `source` | finn.no | finn.no | finn.no |
| `brand` | finn | finn | finn |
| `channel` | sale | sale | sale |
| `listingType` | sale | sale | sale |
| `listingUrl` | https://www.finn.no/realestate/homes/ad.html?finnkode=481552471 | https://www.finn.no/realestate/homes/ad.html?finnkode=476484301 | https://www.finn.no/realestate/homes/ad.html?finnkode=481610204 |
| `url` | https://www.finn.no/realestate/homes/ad.html?finnkode=481552471 | https://www.finn.no/realestate/homes/ad.html?finnkode=476484301 | https://www.finn.no/realestate/homes/ad.html?finnkode=481610204 |
| `address` | {"street":"Dælenenggata 16 B","unit":null,"locality":"Oslo","region":null,"post… | {"street":"Bærumsveien 18","unit":null,"locality":"Oslo","region":null,"postalC… | {"street":"Brandts gate 2B","unit":null,"locality":"Oslo","region":null,"postal… |
| `priceDisplay` | 6 717 469 kr | 10 968 590 kr | 6 733 221 kr |
| `bedrooms` | 2 | 3 | 2 |
| `rooms` | 3 | 4 | 3 |
| `areaSqm` | 62 | 111 | 60 |
| `propertyType` | Leilighet | Leilighet | Leilighet |
| `ownershipType` | Andel | Selveier | Aksje |
| `imageUrl` | https://images.finncdn.no/dynamic/1600w/2026/11/vertical-2/22/1/481/552/471_912… | https://images.finncdn.no/dynamic/1600w/2026/11/vertical-2/03/1/476/484/301_f31… | https://images.finncdn.no/dynamic/1600w/2026/11/vertical-2/24/4/481/610/204_608… |
| `imageUrls` | ["https://images.finncdn.no/dynamic/1600w/2026/11/vertical-2/22/1/481/552/471_9… | ["https://images.finncdn.no/dynamic/1600w/2026/11/vertical-2/03/1/476/484/301_f… | ["https://images.finncdn.no/dynamic/1600w/2026/11/vertical-2/24/4/481/610/204_6… |
| `facilities` | ["Barnevennlig","Balkong/Terrasse","Offentlig vann/kloakk","Utsikt","Vaktmester… | ["Balkong/Terrasse","Barnevennlig","Bredbåndstilknytning","Garasje/P-plass","Ha… | ["Takterrasse","Balkong/Terrasse","Bredbåndstilknytning","Ingen gjenboere","Off… |
| `viewings` | [{"index":0,"raw":"søndag, 29. november 13:00 – 13:45","testId":"viewings-0","n… | [{"index":0,"raw":"søndag, 29. november 12:00 – 12:45","testId":"viewings-0"}] | [{"index":0,"raw":"søndag, 29. november 13:00 – 13:45","testId":"viewings-0"},{… |
| `officeName` | &Partners Grünerløkka | Nordvik Bærum | Nordvik Majorstuen |
| `officeUrl` |  |  |  |
| `contentDepth` | guest_preview | guest_preview | guest_preview |
| `scrapedAt` | 2026-11-26T00:07:26.440633+00:00 | 2026-11-26T00:07:26.440633+00:00 | 2026-11-26T00:07:26.440633+00:00 |
| `sourceLayer` | serp+ldp | serp+ldp | serp+ldp |
| `contentHash` | 88fa44c0c0381cf6 | d643b1ff04bea254 | 27ed4bed41a3babf |
| `indicativePrice` | 6 500 000 kr | 10 700 000 kr | 6 500 000 kr |
| `totalPrice` | 6 717 469 kr | 10 968 590 kr | 6 733 221 kr |
| `commonMonthlyCost` | 5 087 kr | 2 500 kr | 5 737 kr |
| `registrationCharge` | 1 358 kr | 268 590 kr | 14 650 kr |
| `collectiveAssets` | 6 903 kr | 3 916 kr | 19 436 kr |
| `taxValue` | 1 550 076 kr |  | 1 476 626 kr |
| `floor` | 3 | 1 | 5 |
| `constructionYear` | 1934 | 1924 | 1936 |
| `plotArea` | 1209 | 1028 | 1841 |
| `energyLabel` | G - Mørkegrønn | G |  |
| `facilitiesRaw` | Fasiliteter Barnevennlig Balkong/Terrasse Offentlig vann/kloakk Utsikt Vaktmest… | Fasiliteter Balkong/Terrasse Barnevennlig Bredbåndstilknytning Garasje/P-plass … | Fasiliteter Takterrasse Balkong/Terrasse Bredbåndstilknytning Ingen gjenboere O… |
| `objectInfo` | Annonseinformasjon FINN-kode (hidden in sample) Sist endret 22. nov. 2026 18:09… | Annonseinformasjon FINN-kode (hidden in sample) Sist endret 19. nov. 2026 19:05… | Annonseinformasjon FINN-kode (hidden in sample) Sist endret 24. nov. 2026 19:59… |
| `usableArea` | 62 | 111 | 60 |
| `usableIArea` | 62 | 102 | 54 |
| `openArea` | 4 | 83 | 17 |
| `salesCostSum` | 1 358 kr | 268 590 kr | 14 650 kr |
| `energyLabelRaw` | G - Mørkegrønn |  |  |
| `edited` | 2026-11-22T18:09+01:00 | 2026-11-19T19:05+01:00 | 2026-11-24T19:59+01:00 |
| `geo` | {"lat":59.92621509089195,"lng":10.772647435849928} | {"lat":59.9269,"lng":10.6384} | {"lat":59.9264,"lng":10.7441} |
| `org` | {"name":"&Partners Grünerløkka","id":"157274047"} | {"name":"Nordvik Bærum","id":"2424992"} | {"name":"Nordvik Majorstuen","id":"221660052"} |
| `leadSource` | detail | detail | detail |
| `leadReveal` | visible | visible | visible |
| `leadAbsences` | {} | {} | {} |
| `web` | {"website":"https://partners.no/kontor/grunerlokka?tab=information","socials":[… | {"website":null,"socials":[]} | {"website":null,"socials":[]} |
| `description` | Bo høyt, fritt og solrikt i en lekker 3-R hjørneleilighet med store rom og god … | Velkommen til Bærumsveien 18 presentert av (hidden in sample) og (hidden in sam… | Toppleilighet med 17 kvm terrasse og utsikt over byens tak. Lys og gjennomgåend… |
| `updated` | 2026-11-22T18:09+01:00 | 2026-11-19T19:05+01:00 | 2026-11-24T19:59+01:00 |
| `addressCheck` | {"status":"ok","precision":"street","countryCode":"NO","distanceKm":0.21,"refer… | {"status":"ok","precision":"address","countryCode":"NO","distanceKm":0.01,"refe… | {"status":"ok","precision":"address","countryCode":"NO","distanceKm":0.01,"refe… |
| `scopeLevel` | city | city | city |
| `distanceKm` | 2.1 | 6.2 | 1.5 |
| `usableEArea` |  | 9 | 6 |

The sample hides agent names, work phones and emails; agency listings can include these public details in the delivered file.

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
Use the OpenData MCP server to collect FINN.no Norway Property Listings data. Request: City or municipality in Norway: Oslo; Homes for sale or for rent: For sale (til salgs). Return up to 20 rows (one row per entity) as a table with these columns: listingId, finnkode, name, title, type, dataType, status, country, authority, source. Tell me how many rows were delivered and what they cost before showing them.
```

**Prompt to analyse the CSV**

```text
I attached a CSV export of FINN.no Norway Property Listings (62 columns, one row per entity). Filter by bedroom count to compare similarly sized homes. Compare asking prices with the displayed total and common monthly costs. Count listings by property type to compare houses and apartments. Use only the values in the file and point out empty columns instead of guessing. Note: The sample hides agent names, work phones and emails; agency listings can include these public details in the delivered file.
```

## n8n, Clay and Make

All three run `lentic_clockss/finn-scraper` with your Apify token; cap spending with `maxTotalChargeUsd`.

**Apify API**

```bash
curl -X POST "https://api.apify.com/v2/acts/lentic_clockss~finn-scraper/run-sync-get-dataset-items?maxTotalChargeUsd=1" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"location": "Bergen", "channel": "rent", "maxResults": 3}'
```

**n8n**: Apify node ([integration docs](https://docs.apify.com/platform/integrations/n8n)) → *Run an Actor and get dataset* → Actor `lentic_clockss/finn-scraper` → paste the example input. Or the [n8n-nodes-opendata-actors](https://github.com/kaneliu120/n8n-nodes-opendata-actors) community node with *Max Total Charge (USD)* (`maxTotalChargeUsd`, default $1).

**Clay**: *Run Apify Actor* ([Clay × Apify](https://www.clay.com/integrations/data-provider/apify)); replace the `{{…}}` placeholder with a column reference.

```json
{
  "actorId": "lentic_clockss/finn-scraper",
  "input": {
    "location": "{{Location}}",
    "channel": "rent",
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

### How much does it cost to scrape FINN.no?

The Actor uses pay-per-event pricing. At the default 512 MB memory, one start event costs $0.005. Memory billing uses one start event per GB, with a minimum of one.

| Apify plan | Start event at 512 MB | Price per row | Price per 1,000 rows |
| --- | --- | --- | --- |
| Free | $0.005 | $0.003 | $3.00 |
| Starter | $0.005 | $0.0027 | $2.70 |
| Scale | $0.005 | $0.0024 | $2.40 |
| Business | $0.005 | $0.0021 | $2.10 |
| Platinum | $0.005 | $0.0021 | $2.10 |
| Diamond | $0.005 | $0.0021 | $2.10 |

These are event prices. The current Actor configuration marks platform usage as user-paid, so do not assume platform usage is included; check the run's pricing before starting.

- `maxResults` applies to each input. Its default is 70; larger requests are collected in parts of 70.
- Free-plan users have up to 200 rows per run and 10 runs of this Actor. Paid plans remove the 10-run restriction, not the input limits.
- Set **Maximum cost per run** (`maxTotalChargeUsd` in the API) to cap event charges across all inputs.
- The Apify Free plan includes **$5.00** in monthly usage credit (about **1,666 rows** at `$0.003` per row across Free-plan runs capped at 200 rows per run).

Example: 5 delivered rows cost 5 × $0.003 + $0.005 = **$0.020 in events** at 512 MB, before any separately charged platform usage. Empty runs have no row charge, but a start charge can still apply.

### Limitations

- Only residential listings in FINN.no Eiendom are covered; FINN Bil, Torget, Jobb and all-of-Norway searches are excluded.
- Norwegian national identity numbers and bidding actions are excluded, and private-seller contacts stay empty.
- There is no bedroom filter on the form; you can filter by bedroom count in the file.
- You can order 1 to 100,000 rows, with presets of 200, 1,000 and 5,000; fewer arrive if fewer homes match.

- FINN coverage is not a complete inventory of Norway's property market.
- Filters and field availability differ between channels; property filters do not apply universally.
- Office profiles do not guarantee phone numbers, emails or individual agent details.
- There is no lookup by bare FINN code; put the URLs of known listings in `detailUrls`.
- Map and sitemap discovery may return limited details. No complete historical archive is promised.
- A plain (not graceful) abort stops the run immediately and delivers nothing.

## FAQ

**What information is in the FINN.no property file?**

Each row describes one home, with its location, home type, size, photos and link. You can compare asking prices, displayed totals and common monthly costs in Norwegian kroner. Public agency profiles can add agent names, job titles, work phones and emails. Private-seller contacts stay empty, and Norwegian national identity numbers are never collected. The sample on this page shows the exact column names.

**How do I order FINN.no listings for Oslo or Bergen?**

Name the Norwegian city or municipality, for example Oslo, Bergen or Trondheim, and the choice: For sale (til salgs) or For rent (til leie). The order form asks for City or municipality in Norway and Homes for sale or for rent, with an optional Property type, plus the number of rows. Property type offers Apartment (leilighet), Detached house (enebolig), Terraced house (rekkehus) and other types, or all types when left empty; there is no bedroom filter, but you can sort by bedroom count afterwards.

**Does the FINN.no file include cars, jobs or Torget ads?**

No. It covers residential homes for sale and for rent in the FINN.no real estate (Eiendom) section for a Norwegian city, municipality or county; FINN Bil, Torget, Jobb and all-of-Norway searches are not covered. Rows come only from publicly visible listings. You can order any whole number of rows from 1 to 100,000, with presets of 200, 1,000 and 5,000. If fewer homes match your city and category, the file contains only those.

**Can I compare Bergen houses and apartments for sale from FINN.no?**

Yes. Order Bergen with For sale (til salgs) and the number of rows you want. The file gives each listing's displayed price, bedroom count, home type and address, so you can set detached houses (enebolig) against apartments (leilighet) and compare prices by bedroom count. For Oslo rental rates, order For rent (til leie) instead.

**How soon do I receive a FINN.no listings order?**

FINN.no listings for your city are collected after payment. Most orders are ready within 24–48 hours of payment and every order within 72 hours; you download the CSV on the order page. Should fewer listings match than the rows you paid for, the missing rows are credited to your account balance automatically, or kept with the order until you sign in if you checked out without an account.

**Is it legal to scrape FINN.no?**

Public availability does not remove your obligations. You are responsible for FINN's terms and applicable data-protection law. Collecting or using personal data requires a lawful basis; this Actor does not grant one.

**Why did my run end as ABORTED?**

Timeout stops now finish SUCCEEDED with partial rows; ABORTED occurs only after manual abort (use Abort gracefully to save partial rows and a cursor).

**How many results can I get?**

Up to 2,000 rows per input ( maxResults ), subject to available listings, pagination depth, charge limits, and Free-plan caps.

**Why are some fields empty?**

Search cards carry fewer fields than full details, and FINN may omit optional values or expose only contact forms on private ads.

**Does it collect listing details?**

Yes ( enrichDetails defaults to true ); disable it for fast search-only cards.

**Can I use this as a FINN.no API?**

Yes — use the Apify API or MCP endpoints above. This is an independent scraper, not an official FINN API.

**Why did my free-plan run stop after 10 runs?**

Free plans allow up to 10 runs of this Actor; paid Apify plans lift that limit.

## Related real estate sources

- [99.co Singapore Property Listings | Prices, Area & Type](ninetynine-co-sg.md)
- [Apartments.com Rentals | US & Canada Apartments & Houses](apartments-com.md)
- [Bayut Listings | UAE, Saudi Arabia, Egypt & Gulf Property](bayut-com.md)
- [Booli Sweden Homes | List Prices, Sold Prices & Agencies](booli-se.md)
- [Craigslist Housing | City Site Rentals & For-Sale Posts](craigslist-com.md)
- [Daft.ie Irish Listings | Ireland Residential Sale & Rent](daft-ie.md)
- [Dot Property Listings | Price, Beds & Indoor Area](dotproperty-com.md)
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
