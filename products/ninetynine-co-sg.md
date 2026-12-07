# 99.co Singapore Property Listings | Prices, Area & Type

**99.co 新加坡房产房源｜价格、面积与房型**

Real estate / 房产 · Source: 99.co · Full web page: [https://kaneliu120.github.io/datasets/ninetynine-co-sg/](https://kaneliu120.github.io/datasets/ninetynine-co-sg/)

This product is a CSV of public 99.co listings from the Singapore site, gathered for the area or town, sale or rent choice and property type you choose.

| | |
|---|---|
| Coverage | 99.co property listings in Singapore and Indonesia including condos, HDB, landed homes and floor area metrics, one row per entity. |
| Markets (3) | Singapore, Indonesia, All 99.co markets (SG + ID) |
| Row contract | 1 row = 1 entity. Each row is one public 99.co Singapore property listing, with prices and details to compare. |
| Output fields | 50 documented; free sample has 52 columns, collected 2026-11-27 |
| Order size | 1–70,000 rows per shop order (default 200) |

## Where to get it

| Channel | Link |
|---|---|
| OpenData Shop | [Order as CSV or Excel (English product page)](https://shop.opendata.best/products/ninetynine-listings) |
| OpenData Shop | [中文商品页](https://shop.opendata.best/products/ninetynine-listings?lang=zh) |
| Free sample | [Online sample preview](https://shop.opendata.best/samples/ninetynine-listings) |
| Free sample | [Download the sample CSV (no login)](https://shop.opendata.best/samples/ninetynine-listings.csv) |
| Claude | [Connect Claude to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-claude) |
| Gemini | [Connect Gemini CLI to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-gemini) |
| MCP gateway | [OpenAPI description of this source's MCP tool](https://ai.opendata.best/s/ninetynine-co-sg/openapi.json) |
| Apify Store | [Apify Actor ninetynine-co-sg-scraper](https://apify.com/lentic_clockss/ninetynine-co-sg-scraper) |
| x402 (USDC on Base) | [OpenAPI description, pay per row without an account](https://x402.opendata.best/s/ninetynine-co-sg/openapi.json) |
| RapidAPI | [RapidAPI listing (Global Real Estate Data team)](https://rapidapi.com/opendata-best-global-real-estate-data/api/99-co-singapore-and-indonesia-property) |
| APIHub.io gateway | [OpenAPI 3.0 description of the APIHub.io gateway](https://ah-ninetynine-co-sg.opendata.best/s/ninetynine-co-sg/openapi.json) |
| n8n | [n8n-nodes-opendata-actors (OpenData Catalog node, source ninetynine-co-sg)](https://www.npmjs.com/package/n8n-nodes-opendata-actors) |
| Wiki | [Encyclopedia article for this Actor / Worker](https://kaneliu120.github.io/wiki/actors/ninetynine-co-sg/) |
| Wiki | [Directory of all public Apify Actors and Workers](https://kaneliu120.github.io/wiki/apify-actors/) |
| Hugging Face | [Sample CSV on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/samples/ninetynine-listings.csv) |
| Hugging Face | [Product documentation on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/products/ninetynine-co-sg.md) |
| Web page | [https://kaneliu120.github.io/datasets/ninetynine-co-sg/](https://kaneliu120.github.io/datasets/ninetynine-co-sg/) |

MCP endpoint for this source: `https://ai.opendata.best/s/ninetynine-co-sg/mcp` · all sources: `https://ai.opendata.best/mcp` (MCP clients only).

x402 pay-per-call endpoint: `https://x402.opendata.best/s/ninetynine-co-sg/v1/search` (402 quote, USDC on Base).

## Overview

You get a file with one row per property, read from public 99.co Singapore listings.

You can compare property types and addresses, with map positions, nearby transit and listing links. You get prices in Singapore dollars with their price period, alongside bedroom and bathroom counts and floor area in square feet. You can see photos, publication dates, building years and tenure details, with other advertised features. You can see published agent names, CEA registration numbers, phones, WhatsApp numbers and emails.

Coverage is 99.co Singapore residential and commercial property listings.

### What the file contains

- **Properties and locations.** You can compare property types and addresses, with map positions, nearby transit and listing links.
- **Prices and size.** You get prices in Singapore dollars with their price period, alongside bedroom and bathroom counts and floor area in square feet.
- **Photos and building details.** You can see photos, publication dates, building years and tenure details, with other advertised features.
- **Agents and public contacts.** You can see published agent names, CEA registration numbers, phones, WhatsApp numbers and emails.

### What does 99.co Scraper do?

99.co Scraper collects data from `www.99.co/singapore` and `www.99.co/id`. Each row carries `rowType`:

| `rowType` | Entity per row | How to request |
| --- | --- | --- |
| `listing` | Property listing | Default (`supplyMode: "search"` or `"listings"`) |
| `project` | Singapore development | `supplyMode: "projects"` or `includeProjects: true` |
| `agent` | Singapore CEA agent | `supplyMode: "agents"` with `agentNumbers`, or `includeAgents: true` |

All row types share the same `maxItems` limit and per-row pricing. `scrapeAgentProfile` (on by default) enriches Singapore listing rows without extra rows; `scrapeDetails` (off by default) adds full detail fields.

- **Singapore:** HDB, condos, executive condos, landed homes, rooms (`RENT`), `offices`, `retail`, `industrial`, `warehouse`, `shophouse`, `commercial`, plus 15 commercial sub-categories (`fnb`, `fnb-standalone`, `mall-shop`, `shop`, `medical-suite`, `showroom`, `generic-retail`, `generic-office`, `dormitory`, `factory`, `general-industrial`, `ebiz`, `land`, `land-with-building`, `general-land`).
- **Indonesia:** `rumah`, `apartemen`, `ruko`, `tanah`, `kost`, `gudang`, `vila`, `ruang-kantor`, `komersial`, `hotel`, `pabrik`, `gedung-bertingkat`, `toko`, and `kios` (`RENT`).

### What data can you extract from 99.co?

| Field | Description | Example |
| --- | --- | --- |
| `id` | Entity identifier | `example-SG-001` |
| `rowType` | `listing`, `project`, or `agent` | `listing` |
| `url` | Canonical 99.co URL | `https://www.99.co/singapore/sale/property/example-SG-001` |
| `sourceCountry` | `SG` or `ID` | `SG` |
| `channel` | `BUY` or `RENT` | `BUY` |
| `propertyType` | Source category | `condo` |
| `title` / `name` | Listing, project, or agent headline/name | `Example condominium` |
| `description` | Description text (`scrapeDetails: true`) | `Two-bedroom apartment` |
| `price` / `priceCurrency` / `pricePeriod` | Numeric price, currency, period | `1500000`, `SGD`, `total` |
| `pricePsf` | Asking price per square foot | `1500` |
| `bedrooms` / `bathrooms` | Room counts (may retain source labels like `3+`) | `2` |
| `floorAreaSqft` / `floorAreaSqm` | Floor area in sqft / sqm | `1000` / `92.9` |
| `tenure` / `builtYear` | Ownership tenure and completion year | `Freehold` / `2015` |
| `furnishingStatus` | Furnishing status | `Fully furnished` |
| `mrt` | Nearby Singapore MRT station and walk distance | `{"name":"Newton MRT","walkMinutes":8}` |
| `address` / `geo` | Address fields and coordinates | `{"lat":1.30,"lng":103.83}` |
| `person` / `org` | Agent (`cea`, `name`) and agency (`agencyName`, `agencyNumber`) | `{"name":"Jane Doe"}` |
| `phones` / `emails` / `web` | Verified contacts and social/web links | `[{"value":"+1 555 0100"}]` |
| `media.photos` | Up to 20 photo URLs | `[]` |
| `completionYear` / `totalUnits` | Project completion year and unit count (`project`) | `2027` / `420` |
| `cea` / `agencyName` / `agencyNumber` | Agent registration and agency (`agent`) | `R000000X` |
| `leadAbsences` | Source reasons for absent contacts | `{}` |
| `postedAt` / `scrapedAt` | Post timestamp (when shown) and collection ISO timestamp | `2026-10-24T08:00:00+00:00` |

Missing source values remain `null` and are never fabricated.

### How to scrape 99.co

1. Open 99.co Scraper in Apify Console.
2. Set `market` / `location` / `propertyType` or `startUrls`, and set `maxItems` (e.g. `3`).
3. Click **Start**, then export from Dataset (JSON, CSV, Excel, XML, RSS, HTML).

Empty input runs the form's billed 3-row Singapore condo example. Non-empty `markets` and `propertyTypes` override singular `market` and `propertyType`. Singapore `propertyType: "all"` searches residential categories; use `location`/`locations`/`query` for Singapore areas (unapplied in Indonesia).

Set `sort: "date,desc"` (`posted_at,desc`, `recency,desc`, `newest`) and `since` (`YYYY-MM-DD`, `24h`, `7d`) for newest Singapore listings; combine `knownIds` with `emitUnchanged: false` to skip unchanged rows. `supplyMode: "projects"` reads Singapore's project index (up to 10,000 projects per search); `supplyMode: "agents"` queries `agentNumbers` (and discovers CEA profiles within `maxItems`). Put 99.co URLs in `startUrls` to scrape specific searches, listings, or project pages.

### What you can do with it

- Compare prices for homes with similar floor areas.
- Filter by bedroom and bathroom counts to compare similar properties.
- Sort by publication date to review recently posted listings.

### Why use this 99.co scraper?

- **Row-based charges:** listing charges apply to delivered rows, not attempted pages.
- **Usable partial output:** a run that reaches its timeout delivers the rows collected so far and gives you a cursor to continue.
- **Missing values stay missing:** absent contact details or property attributes are not invented.
- **Several inputs:** combine URLs or markets, with a row limit for each and a spending cap for the run.
- **No proxy setup:** you do not need to set up proxies.

## 中文说明

每条是一处公开的 99.co 新加坡房源，附价格和详情，方便比较。选择“新加坡区域或市镇”、“出售或出租”和“房产类型”，订购住宅或商业房产。

你会得到一份文件，每条是一处房产，来自 99.co 新加坡的公开房源。

你可以比较房产类型和地址，并查看地图位置、附近交通和房源链接。文件含新加坡元价格及计价周期，以及卧室数、浴室数和以平方英尺计的建筑面积。你可以查看照片、发布日期、建成年份、产权年限和其他宣传的特点。你还可以查看已公开的中介姓名、CEA 注册编号、电话、WhatsApp 号码和邮箱。

覆盖 99.co 新加坡住宅和商业房产房源。

- **房产与位置**：你可以比较房产类型和地址，并查看地图位置、附近交通和房源链接。
- **价格与面积**：你会得到新加坡元价格及计价周期，以及卧室数、浴室数和以平方英尺计的建筑面积。
- **照片与建筑详情**：你可以查看照片、发布日期、建成年份、产权年限和其他宣传的特点。
- **中介与公开联系方式**：你可以查看已公开的中介姓名、CEA 注册编号、电话、WhatsApp 号码和邮箱。

**用法**

- 比较建筑面积相近的住房价格。
- 按卧室和浴室数量筛选，比较相似房产。
- 按发布日期排序，查看近期发布的房源。

**限制**

- 每笔订单覆盖新加坡一个规划区、HDB 市镇或大区；小型住宅区请选择其所属市镇。
- 不含 99.co 印度尼西亚、PropertyGuru、未公开挂牌房源、中介后台详情、私人 WhatsApp 聊天或安排看房。
- 表单没有卧室数筛选；请在文件中按卧室数量筛选。
- 可要 1 至 70,000 条，预设有 200、1,000 和 5,000 条；匹配房产少时，交付也会较少。

## Input parameters

All 32 parameters of the Apify Actor `lentic_clockss/ninetynine-co-sg-scraper` (from its input schema).

| Parameter | Title | Type | Default / allowed | What it does |
|---|---|---|---|---|
| `startUrls` | Start URLs | array | — | 99.co Singapore or Indonesia search, listing or project URLs; use www.99.co addresses. These replace market-built searches; with no target fields, the Actor starts a short billed example run. |
| `query` | Search query (Singapore) | string | — | Singapore place, project or keyword, such as Orchard or Tampines. A resolved location takes precedence; this field does not filter Indonesia searches. |
| `location` | Location (Singapore) | string | — | Singapore region, area or place name, such as east-region, bedok or Tampines. Combines with locations; unresolved places are skipped with a warning, and this field is ignored for Indonesia. |
| `locations` | Locations (Singapore, multiple) | array | — | Several Singapore regions or areas to search within the market row allowance. Combines with location; ignored for Indonesia. |
| `market` | Market | string | one of `SG`, `ID`, `all` | Choose SG for Singapore, ID for Indonesia, or all for both, each with its own maxItems allowance. Non-empty markets replaces this selection; omitted market means SG. |
| `markets` | Markets (multiple) | array | — | Several market codes; a non-empty list replaces market. Each market gets its own maxItems allowance, subject to the total run limits; all selects SG and ID. |
| `propertyType` | Property type | string | one of `all`, `apartemen`, `apartment`, `commercial`, `condo`, `condos-apartments`, `dormitory`, `ebiz`, `executive-condo`, `executive-condominiums`, `factory`, `fnb`, `fnb-standalone`, `gedung-bertingkat`, `general-industrial`, `general-land`, `generic-office`, `generic-retail`, `gudang`, `hdb`, `hotel`, `houses`, `industrial`, `kios`, `komersial` … | Choose one category; omitted means condo, and non-empty propertyTypes replaces it. all searches Singapore residential homes or Indonesia categories; a supported counterpart is used when a category belongs to the other market. Singapore commercial sub-categories: fnb, fnb-standalone, mall-shop, shop, medical-suite, showroom, generic-retail, generic-office, dormitory, factory, general-industrial, ebiz, warehouse, land, land-with-building and general-land. |
| `propertyTypes` | Property types (multiple) | array | — | Several property categories, replacing propertyType. Categories share each URL or market row allowance rather than receiving separate allowances. |
| `channel` | Sale or rent | string | default `"BUY"`; one of `BUY`, `RENT` | Choose BUY for sale listings or RENT for rental listings. Some categories, including Singapore rooms and Indonesia kios, are rental-only. |
| `maxItems` | Maximum rows per URL or market | integer | default `70`; 1–5000 | Maximum listing rows per start URL or selected market: default 70, with larger requests collected in parts of 70 and limited by your run spending cap. Free-plan users have a total cap of 200 rows per run and 10 runs of this Actor. |
| `includeProjects` | Include project rows | boolean | default `false` | Also return Singapore project (new launch / condo development) rows with rowType project. Each project row is a billed row and shares the same maxItems allowance. |
| `includeAgents` | Include agent rows | boolean | default `false` | Also return one row per Singapore listing agent with rowType agent (name, CEA number, agency). Each agent row is a billed row and shares the same maxItems allowance. |
| `agentNumbers` | CEA agent numbers (Singapore) | array | — | Singapore CEA registration numbers, such as R012345A. Used with supplyMode agents or includeAgents to collect those agents' profiles. |
| `rooms` | Bedrooms (Singapore) | integer | 0–20 | Filter Singapore searches by bedroom count. Does not filter Indonesia searches. |
| `priceMin` | Minimum price (Singapore, SGD) | integer | 0–… | Minimum Singapore asking price in SGD. Does not filter Indonesia searches. |
| `priceMax` | Maximum price (Singapore, SGD) | integer | 0–… | Maximum Singapore asking price in SGD. Does not filter Indonesia searches. |
| `floorAreaMin` | Minimum floor area (Singapore, sqft) | integer | 0–… | Minimum Singapore floor area in square feet. Does not filter Indonesia searches. |
| `floorAreaMax` | Maximum floor area (Singapore, sqft) | integer | 0–… | Maximum Singapore floor area in square feet. Does not filter Indonesia searches. |
| `tenure` | Tenure (Singapore) | string | one of `freehold`, `99` | Filter Singapore searches to freehold or 99-year tenure using freehold or 99. Unsupported values are ignored. |
| `furnishing` | Furnishing (Singapore) | string | one of `fully`, `partial`, `unfurnished` | Filter Singapore searches using fully, partial or unfurnished. Does not filter Indonesia searches. |
| `sort` | Sort (Singapore) | string | one of `relevance`, `relevance,desc`, `price,asc`, `price,desc`, `floorarea,desc`, `date,desc`, `posted_at,desc`, `recency,desc`, `newest` | Sort Singapore searches by relevance, price, floor area or newest first (date,desc, posted_at,desc, recency,desc or newest). Does not change Indonesia search order. |
| `since` | Only rows newer than | string | — | Optional freshness cutoff: an ISO date or date-time (2026-11-01, 2026-11-01T08:00:00Z) or a relative duration such as 24h or 7d. Works best with sort date,desc. Leave empty for no cutoff. |
| `supplyMode` | Collection setting | string | default `"search"`; one of `search`, `listings`, `projects`, `agents`, `auto` | What to collect. search and listings return listing rows; projects returns Singapore project rows (rowType project) from the project index; agents returns Singapore agent rows (rowType agent) for the agentNumbers you give. auto lets the supplied URL type decide. |
| `scrapeDetails` | Include listing details | boolean | default `false` | Add available listing descriptions and property details to each row. Off by default; detail information does not create extra listing rows. |
| `scrapeAgentProfile` | Include agent email and agency | boolean | default `true` | Add available Singapore agent email and agency information when an agent licence number is available. On by default; information is merged into the listing row without submitting an enquiry form. |
| `maxPages` | Search page setting | integer | default `1`; 1–200 | Advanced page setting, not a reliable cap for current Actor searches. Use maxItems to limit rows; Singapore searches and Indonesia listing pagination may continue beyond this setting. |
| `requestDelayMillis` | Page-load delay (milliseconds) | integer | default `2000`; 0–20000 | Delay between applicable page loads in milliseconds. Does not control all collection requests. |
| `knownIds` | Known listing IDs | array | default `[]` | Listing IDs you already hold from earlier runs, used with emitUnchanged and emitExpired. Usually leave empty. |
| `emitUnchanged` | Return unchanged known rows | boolean | default `true` | For repeat runs with knownIds: on returns rows you already have as well; off returns only new or changed rows. |
| `emitExpired` | Return expired known rows | boolean | default `false` | For repeat runs with knownIds: also return a row for known listings that are no longer live. |
| `workerBaseUrl` | Developer test setting | string | — | Leave empty. Used only by the developer for testing. |
| `cursor` | Continue from cursor | string | — | Continue a run that stopped at its time limit or was aborted gracefully: paste RUN_SUMMARY.nextCursor from that run and keep the rest of the input the same. A cursor works once and is valid for 6 hours. Usually leave empty. |

### Example input

**Search 99.co Singapore and Indonesia listings**

```json
{
  "market": "SG",
  "location": "orchard",
  "channel": "BUY",
  "propertyType": "condo",
  "scrapeDetails": false,
  "maxResults": 3
}
```

## Output fields

| Field | Type | Title | Description |
|---|---|---|---|
| `rowType` | string |  |  |
| `id` | string |  |  |
| `url` | string \| null |  |  |
| `source` | string |  |  |
| `sourceCountry` | string \| null |  |  |
| `sourceLayer` | string \| null |  |  |
| `pageType` | string \| null |  |  |
| `channel` | string \| null |  |  |
| `operationType` | string \| null |  |  |
| `propertyType` | string \| null |  |  |
| `propertySubType` | string \| null |  |  |
| `propertySegment` | string \| null |  |  |
| `listingType` | string \| null |  |  |
| `status` | string \| null |  |  |
| `districtNumber` | number \| null |  |  |
| `whatsappNumber` | string \| null |  |  |
| `title` | — |  |  |
| `price` | — |  |  |
| `priceCurrency` | — |  |  |
| `pricePeriod` | — |  |  |
| `priceFormatted` | — |  |  |
| `pricePsf` | — |  |  |
| `bedrooms` | — |  |  |
| `bathrooms` | — |  |  |
| `floorAreaSqft` | — |  |  |
| `tenure` | — |  |  |
| `builtYear` | — |  |  |
| `furnishingStatus` | — |  |  |
| `mrt` | — |  |  |
| `listingTags` | — |  |  |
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
| `leadAbsences` | object \| null |  |  |
| `addressRegion` | string \| null |  |  |
| `geoClusterId` | string \| null |  |  |
| `locationSlug` | string \| null |  |  |
| `postedAt` | string \| null |  |  |
| `completionYear` | integer \| string \| null |  |  |
| `totalUnits` | integer \| null |  |  |
| `agencyName` | string \| null |  |  |
| `agencyNumber` | string \| null |  |  |
| `cea` | string \| null |  |  |

## Sample preview

All 3 rows of the free sample, one column per line; personal contact columns removed and emails masked. [Full sample CSV](https://shop.opendata.best/samples/ninetynine-listings.csv)

| Column | Row 1 | Row 2 | Row 3 |
|---|---|---|---|
| `id` | eGDp7aWY44FaAneFoLkVsQ | TeuAjRDLondzp5hoSTN96P | dbhoqNdNwNCnm6pg78gmJa |
| `url` | https://www.99.co/singapore/sale/property/303b-anchorvale-link-hdb-eGDp7aWY44Fa… | https://www.99.co/singapore/sale/property/289-choa-chu-kang-avenue-3-hdb-TeuAjR… | https://www.99.co/singapore/sale/property/111a-alkaff-crescent-hdb-dbhoqNdNwNCn… |
| `source` | 99.co | 99.co | 99.co |
| `market` | SG | SG | SG |
| `sourceCountry` | SG | SG | SG |
| `sourceLayer` | api-srp | api-srp | api-srp |
| `pageType` | SRP | SRP | SRP |
| `channel` | BUY | BUY | BUY |
| `operationType` | sale | sale | sale |
| `propertyType` | hdb | hdb | hdb |
| `propertySubType` | hdb_4r | hdb_4r | hdb_4r |
| `propertySegment` | residential | residential | residential |
| `title` | 4 Room (4A2) HDB for Sale in 303B Anchorvale Link | 4 Room (4A) HDB for Sale in 289 Choa Chu Kang Avenue 3 | 4 Room (4A) HDB for Sale in 111A Alkaff Crescent |
| `datePosted` | 2026-11-27T01:08:01.283055+00:00 | 2026-11-27T01:00:35.605932+00:00 | 2026-11-27T00:30:06.993967+00:00 |
| `postedAt` | 2026-11-27T01:08:01Z | 2026-11-27T01:00:35Z | 2026-11-27T00:30:06Z |
| `price` | 608888 | 568000 | 1120000 |
| `priceCurrency` | SGD | SGD | SGD |
| `pricePeriod` | total | total | total |
| `priceFormatted` | S$ 608,888 | S$ 568,000 | S$ 1,120,000 |
| `pricePsf` | 666 | 512 | 1119 |
| `bedrooms` | 3 | 3 | 3 |
| `bathrooms` | 2 | 2 | 2 |
| `floorAreaSqft` | 914 | 1109 | 1001 |
| `floorAreaSqm` | 84.9 | 103 | 93 |
| `tenure` | 99 yrs | 99 yrs | 99 yrs |
| `builtYear` | 2001 | 1990 | 2021 |
| `addressLocality` | 303B Anchorvale Link 542303 | 289 Choa Chu Kang Avenue 3 680289 | 111A Alkaff Crescent 341111 |
| `addressRegion` | North-East Region | West Region | Central Region |
| `latitude` | 1.38742376759553 | 1.37932566987434 | 1.33469497701906 |
| `longitude` | 103.889848758135 | 103.740718372569 | 103.873122770802 |
| `mrt` | {"name":"Renjong LRT","walkMinutes":2,"distanceM":110} | {"name":"Choa Chu Kang West MRT","walkMinutes":2,"distanceM":114} | {"name":"Woodleigh MRT","walkMinutes":7,"distanceM":539} |
| `agentUserId` | (hidden in sample) | (hidden in sample) | (hidden in sample) |
| `listingTags` | ["High Floor","Convenient Location","Quiet Environment","No Extension Needed","… | ["Spacious Layout","Direct Owner Listing","Near South View LRT","Upgraded Bathr… | ["Corner Unit","Move-In Ready","Renovated","Within 1KM to Schools","Near The Wo… |
| `media` | {"hasFloorPlan":true,"hasVideo":false,"photos":["https://pic2.99.co/v3/pmyKTFxn… | {"hasFloorPlan":true,"hasVideo":true,"photos":["https://pic2.99.co/v3/ByzM8PKyX… | {"hasFloorPlan":false,"hasVideo":false,"photos":["https://pic2.99.co/v3/EFbLaj5… |
| `whatsappNumber` | (hidden in sample) | (hidden in sample) | (hidden in sample) |
| `quality` | {"missingFields":{"socials":"not_present"},"evidence":{"socials":"99.co Singapo… | {"missingFields":{"socials":"not_present"},"evidence":{"socials":"99.co Singapo… | {"missingFields":{"socials":"not_present"},"evidence":{"socials":"99.co Singapo… |
| `address` | {"full":"303B Anchorvale Link 542303","street":"303B Anchorvale Link","unit":nu… | {"full":"289 Choa Chu Kang Avenue 3 680289","street":"289 Choa Chu Kang Avenue … | {"full":"111A Alkaff Crescent 341111","street":"111A Alkaff Crescent","unit":nu… |
| `geo` | {"lat":1.38742376759553,"lng":103.889848758135} | {"lat":1.37932566987434,"lng":103.740718372569} | {"lat":1.33469497701906,"lng":103.873122770802} |
| `org` | {"name":"PROPNEX REALTY PTE. LTD.","id":"L3008022J","type":"agency"} | {"name":"PROPNEX REALTY PTE. LTD.","id":"L3008022J","type":"agency"} | {"name":"PROPNEX REALTY PTE. LTD.","id":"L3008022J","type":"agency"} |
| `web` | {"website":null,"socials":[]} | {"website":null,"socials":[]} | {"website":null,"socials":[]} |
| `leadSource` | search | search | search |
| `leadReveal` | visible | visible | visible |
| `leadAbsences` | {"socials":"本站无：99.co Singapore does not expose agent social links on cards or … | {"socials":"本站无：99.co Singapore does not expose agent social links on cards or … | {"socials":"本站无：99.co Singapore does not expose agent social links on cards or … |
| `scrapedAt` | 2026-11-27T01:13:10.114066+00:00 | 2026-11-27T01:13:10.114243+00:00 | 2026-11-27T01:13:10.114330+00:00 |
| `apiNative` | true | true | true |
| `recordType` | listing | listing | listing |
| `pageNum` | 1 | 1 | 1 |
| `searchTotal` | 11650 | 11650 | 11650 |
| `rowType` | listing | listing | listing |
| `engine` | api-bff | api-bff | api-bff |
| `agentNumber` | (hidden in sample) | (hidden in sample) | (hidden in sample) |
| `addressCheck` | {"status":"ok","precision":"postal","countryCode":"SG","distanceKm":0.01,"refer… | {"status":"ok","precision":"postal","countryCode":"SG","distanceKm":0,"referenc… | {"status":"ok","precision":"postal","countryCode":"SG","distanceKm":0,"referenc… |

The sample hides public agent names and contact details; the delivered file can include them if 99.co publishes them.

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
Use the OpenData MCP server to collect 99.co Singapore Property Listings data. Request: Area or town in Singapore: Tampines; Sale or rent: For sale; Property type: HDB flats. Return up to 20 rows (one row per entity) as a table with these columns: id, url, source, market, sourceCountry, sourceLayer, pageType, channel, operationType, propertyType. Tell me how many rows were delivered and what they cost before showing them.
```

**Prompt to analyse the CSV**

```text
I attached a CSV export of 99.co Singapore Property Listings (52 columns, one row per entity). Compare prices for homes with similar floor areas. Filter by bedroom and bathroom counts to compare similar properties. Sort by publication date to review recently posted listings. Use only the values in the file and point out empty columns instead of guessing. Note: The sample hides public agent names and contact details; the delivered file can include them if 99.co publishes them.
```

## n8n, Clay and Make

All three run `lentic_clockss/ninetynine-co-sg-scraper` with your Apify token; cap spending with `maxTotalChargeUsd`.

**Apify API**

```bash
curl -X POST "https://api.apify.com/v2/acts/lentic_clockss~ninetynine-co-sg-scraper/run-sync-get-dataset-items?maxTotalChargeUsd=1" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"market": "SG", "location": "orchard", "channel": "BUY", "propertyType": "condo", "scrapeDetails": false, "maxResults": 3}'
```

**n8n**: Apify node ([integration docs](https://docs.apify.com/platform/integrations/n8n)) → *Run an Actor and get dataset* → Actor `lentic_clockss/ninetynine-co-sg-scraper` → paste the example input. Or the [n8n-nodes-opendata-actors](https://github.com/kaneliu120/n8n-nodes-opendata-actors) community node with *Max Total Charge (USD)* (`maxTotalChargeUsd`, default $1).

**Clay**: *Run Apify Actor* ([Clay × Apify](https://www.clay.com/integrations/data-provider/apify)); replace the `{{…}}` placeholder with a column reference.

```json
{
  "actorId": "lentic_clockss/ninetynine-co-sg-scraper",
  "input": {
    "market": "SG",
    "location": "orchard",
    "channel": "BUY",
    "propertyType": "condo",
    "scrapeDetails": false,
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
- Apify: $0.0025 per delivered row (Free plan) plus a $0.005 start event per GB of memory.
- MCP gateway: $0.005 per delivered row (prepaid OpenData balance).
- x402: $0.003 per delivered row in USDC on Base.

### How much does it cost to scrape 99.co?

The start event costs $0.005 per GB of run memory, with a minimum of one event. At the default **512 MB**, one start costs **$0.005**. Each delivered listing row costs **$0.0025**.

| Apify plan | Start at 512 MB | Price per row | Price per 1,000 rows |
| --- | --- | --- | --- |
| Free | $0.005 | $0.0025 | $2.50 |
| Starter | $0.005 | $0.00225 | $2.25 |
| Scale | $0.005 | $0.002 | $2.00 |
| Business | $0.005 | $0.00175 | $1.75 |
| Platinum | $0.005 | $0.00175 | $1.75 |
| Diamond | $0.005 | $0.00175 | $1.75 |

These are event charges. Platform usage is billed separately under the current Actor pricing configuration.

- `maxItems` applies to each start URL, or each selected market without URLs. Property types and locations share that input's allowance.
- The default is 70 rows per input; larger allowances are collected in parts of 70.
- Free-plan runs are capped at 200 rows in total and 10 runs of this Actor. These limits are set by the publisher.
- Set **Maximum cost per run** (`maxTotalChargeUsd` in the API) to cap event charges across the whole run. It is not an additional row allowance for each category.
- The Apify Free plan includes **$5.00** in monthly usage credit (about **1,999 rows** at `$0.0025` per row across Free-plan runs capped at 200 rows per run).

Example: two URLs delivering 3 rows each produce 6 rows. At 512 MB, event charges are `6 × $0.0025 + $0.005 = $0.020`, plus platform usage. Fewer delivered rows mean fewer row charges.

### Limitations

- Each order covers one Singapore planning area, HDB town or region; choose the parent town for smaller estates.
- 99.co Indonesia, PropertyGuru, off-market listings, agent back-office details, private WhatsApp chats and viewing arrangements are excluded.
- There is no bedroom filter on the form; filter by bedroom count in the file.
- You can request 1 to 70,000 rows, with 200, 1,000 and 5,000 as presets; fewer arrive if fewer properties match.

- Only 99.co Singapore and Indonesia are covered, not sister brands on other domains.
- Singapore text, location, price, bedroom, area, tenure, furnishing and sort filters are not applied to Indonesia searches.
- `maxPages` does not reliably limit current Actor pagination; use `maxItems` and a spending cap.
- Unresolved Singapore locations are skipped with a warning, so review the summary before treating results as location-filtered.
- Not every URL query parameter is retained; contact availability and project inventory are not guaranteed.
- Project, agent, newest-first sorting and `since` options cover Singapore only. The project index returns at most 10,000 projects per search.
- Singapore `warehouse` shares the industrial filter; `shophouse` shares the retail filter. The `rooms` selection can include broader residential rental inventory; check listings when you need a narrow category.
- Masked Indonesia phone numbers are not revealed. Unit numbers, coordinates, agency names and contact emails can be missing.
- Photo lists are capped at 20 URLs per row. Source display values and missing fields may differ between markets.
- A plain (not graceful) abort stops the run immediately and delivers nothing.

## FAQ

**What information is in the 99.co listings CSV?**

Each row describes one property, with its type, location, photos and listing link. You can compare prices in Singapore dollars and their stated period, bedroom and bathroom counts and floor area in square feet. Building and transit details add context. Published agent names, CEA registration numbers, phones, WhatsApp numbers and emails can appear. The sample on this page shows the exact column names.

**How do I choose an area and property type when ordering 99.co data?**

Pick the Area or town in Singapore, such as Tampines, Bishan or a whole region, then For sale or For rent and a Property type: All home types (residential only, not commercial), HDB flats, Condos and apartments, Landed houses, Executive condos (EC) or Commercial (shops, offices, industrial). Bedrooms is not a form choice; it is a column you can filter in the file.

**What does the 99.co file not cover, and how many rows can I order?**

Off-market listings are excluded, and so are agent back-office details and private WhatsApp chats; only public listings on 99.co Singapore are collected. You can order any whole number of rows from 1 to 70,000, with 200, 1,000 and 5,000 as presets. If fewer listings match your area, the file holds only those.

**Can I list HDB flats for sale in Tampines from 99.co?**

Yes. Order Tampines with For sale and the property type HDB flats, and set the row count. Each row gives prices, room counts, property type and floor area, so you can compare flats of similar size and keep the listing link for follow-up. Condos for rent in Bishan are ordered the same way with For rent.

**How long does a 99.co listings order take?**

99.co listings for your area are collected after you pay. Most orders arrive within 24–48 hours of payment, and delivery happens within 72 hours at the latest; the CSV is downloaded from the order page. If the area has fewer matching listings than the rows you paid for, for example with HDB flats as the Property type, the amount for the missing rows is credited automatically to your account balance.

**Is it legal to scrape 99.co?**

Public availability is not blanket permission to reuse data. You are responsible for the site's terms and applicable data protection law. Processing personal contact information requires a lawful basis; obtain legal advice for your use case if needed.

**Why did my run end as ABORTED?**

Runs no longer pause as ABORTED when the timeout is too short; they end SUCCEEDED with partial results, as described above. ABORTED means the run was aborted. Use Abort gracefully to keep the rows collected so far and get a cursor.

**How many results can I get?**

maxItems accepts 1–5,000 rows per input, subject to available listings, spending limits and the free-plan cap. It is a ceiling, not a promise that the site has that many matching listings. Singapore searches page through results up to 120 listings at a time and stop as soon as maxItems is reached, so a small maxItems does not fetch extra pages. Project searches are limited to 10,000 projects by 99.co's project index.

**Why are some fields empty?**

Not every listing exposes every field. Details are off by default, public agent profiles may omit email, and Indonesia phone numbers may be masked. Inspect leadAbsences where provided.

**How do I scrape room rentals or commercial property?**

For Singapore rooms, use channel: "RENT" and propertyType: "rooms" . For commercial searches, choose offices , retail , industrial , warehouse , shophouse or commercial , or a Singapore sub-category such as fnb , mall-shop , medical-suite , generic-office , factory , dormitory , showroom or land . The categories rooms and Indonesia's kios are rental-only.

**Why did my free-plan run stop after 10 runs?**

The publisher limits free-plan users to 10 runs of this Actor. RUN_SUMMARY reports FREE_TIER_LIMIT when the allowance is exhausted. Paid plans are not subject to that publisher run-count limit.

**What if a search returns zero rows?**

Check the market, category and URL, then inspect OUTPUT or RUN_SUMMARY for warnings. A confirmed empty search can succeed; a collection failure is not proof that no listings exist.

## Related real estate sources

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
- [Zillow US Home Listings | Prices, Comps & Zestimates](zillow-com.md)
- [Zonaprop Argentina Listings | Prices, Expensas & Area](zonaprop-com-ar.md)
- [Zoopla UK Property Listings | Sale, Rent & Sold Prices](zoopla-co-uk.md)
- [Zumper US Rental Listings | Rent Ranges, Beds & Phones](zumper-com.md)

_Generated 2026-11-30 from the live shop catalog, the Actor schemas and README, and the channel configs. Every link returned HTTP 200 when generated._
