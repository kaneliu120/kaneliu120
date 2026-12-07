# PropertyGuru Listings | Singapore & Malaysia Real Estate

**PropertyGuru 房源表｜新加坡与马来西亚房产**

Real estate / 房产 · Source: propertyguru.com.sg · Full web page: [https://kaneliu120.github.io/datasets/propertyguru-com/](https://kaneliu120.github.io/datasets/propertyguru-com/)

Compare public PropertyGuru listings in Singapore and Malaysia in a spreadsheet, collected for the area or town and sale or rental option you choose.

| | |
|---|---|
| Coverage | PropertyGuru sale and rental listings across Singapore, Malaysia and regional portals with pricing and condo attributes, one row per entity. |
| Collection modes | URL inputs, Location searches, Market searches without a location, Fast mode and detail mode, Supported scope |
| Markets (4) | Singapore (PropertyGuru), Malaysia (PropertyGuru), Singapore Commercial (CommercialGuru), All PropertyGuru-branded markets |
| Row contract | 1 row = 1 entity. Each row is one public PropertyGuru listing for your Country site and Area or town. |
| Output fields | 57 documented; free sample has 48 columns, collected 2026-11-27 |
| Order size | 1–100,000 rows per shop order (default 200) |

## Where to get it

| Channel | Link |
|---|---|
| OpenData Shop | [Order as CSV or Excel (English product page)](https://shop.opendata.best/products/propertyguru-listings) |
| OpenData Shop | [中文商品页](https://shop.opendata.best/products/propertyguru-listings?lang=zh) |
| Free sample | [Online sample preview](https://shop.opendata.best/samples/propertyguru-listings) |
| Free sample | [Download the sample CSV (no login)](https://shop.opendata.best/samples/propertyguru-listings.csv) |
| Claude | [Connect Claude to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-claude) |
| Gemini | [Connect Gemini CLI to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-gemini) |
| MCP gateway | [OpenAPI description of this source's MCP tool](https://ai.opendata.best/s/propertyguru-com/openapi.json) |
| Apify Store | [Apify Actor propertyguru-sg-scraper](https://apify.com/lentic_clockss/propertyguru-sg-scraper) |
| x402 (USDC on Base) | [OpenAPI description, pay per row without an account](https://x402.opendata.best/s/propertyguru-com/openapi.json) |
| RapidAPI | [RapidAPI listing (Global Real Estate Data team)](https://rapidapi.com/opendata-best-global-real-estate-data/api/propertyguru-singapore-and-malaysia-homes) |
| APIHub.io gateway | [OpenAPI 3.0 description of the APIHub.io gateway](https://ah-propertyguru-com.opendata.best/s/propertyguru-com/openapi.json) |
| n8n | [n8n-nodes-opendata-actors (OpenData Catalog node, source propertyguru-com)](https://www.npmjs.com/package/n8n-nodes-opendata-actors) |
| Wiki | [Encyclopedia article for this Actor / Worker](https://kaneliu120.github.io/wiki/actors/propertyguru-com/) |
| Wiki | [Directory of all public Apify Actors and Workers](https://kaneliu120.github.io/wiki/apify-actors/) |
| Hugging Face | [Sample CSV on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/samples/propertyguru-listings.csv) |
| Hugging Face | [Product documentation on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/products/propertyguru-com.md) |
| Web page | [https://kaneliu120.github.io/datasets/propertyguru-com/](https://kaneliu120.github.io/datasets/propertyguru-com/) |

MCP endpoint for this source: `https://ai.opendata.best/s/propertyguru-com/mcp` · all sources: `https://ai.opendata.best/mcp` (MCP clients only).

x402 pay-per-call endpoint: `https://x402.opendata.best/s/propertyguru-com/v1/search` (402 quote, USDC on Base).

## Overview

You get a file with one row per residential listing, read from public PropertyGuru search results for the area or town you choose.

You can compare asking prices, home types, room counts and floor area in square feet. Addresses, map positions and nearby train stations help you compare locations. Photos, listing descriptions and dates add context. Published agent names, phone numbers and license numbers help you identify the lister when available.

Coverage includes PropertyGuru Singapore and PropertyGuru Malaysia, with SGD for Singapore and MYR for Malaysia.

### What the file contains

- **Home and location.** You can compare home types, room counts and addresses, with map positions and nearby train stations to help you place each home.
- **Prices and home details.** You can compare asking prices, currencies and floor area alongside ownership terms, building age and available furnishing details.
- **Photos and listing history.** You get photos, descriptions, listing dates and page links to review the homes that interest you.
- **Agents and agencies.** You get public agent and agency details, including phone and license numbers when available.

### What does PropertyGuru Scraper do?

PropertyGuru Scraper collects listings from `propertyguru.com.sg`, `propertyguru.com.my` and `commercialguru.com.sg`. Each row represents one property listing. Use the rows for market comparisons, inventory tracking or a property research spreadsheet.

- **URL inputs:** give search or listing URLs in `startUrls`; the URL determines the market.
- **Location searches:** fill `location`, then choose the market, sale or rent, and property types.
- **Market searches:** choose a non-default market, channel or category without a location to search that market's default area.
- **Details:** `scrapeDetails` is on by default. It adds available contact and property information to the same row, not separately billed rows.

Singapore supports HDB, condos, apartments, landed homes and room rentals. Malaysia supports condos, apartments, terrace houses, semi-detached houses, bungalows, townhouses and room rentals. CommercialGuru supports offices, retail, industrial property, warehouses and land. Rooms require `channel: "RENT"`.

### What data can you extract from PropertyGuru?

Fields depend on what the listing provides. These are listing rows, identified by `recordType: "listing"`.

| Field | Description | Example |
| --- | --- | --- |
| `id` | Listing identifier | `12345678` |
| `url` | Listing link | `https://www.propertyguru.com.sg/listing/12345678` |
| `market` | Site market | `SG`, `MY`, `CG` |
| `currency` | Listing currency | `SGD`, `MYR` |
| `channel` | Sale or rental | `BUY`, `RENT` |
| `category` | Search category, when known | `condo` |
| `propertyType` | Property type | `hdb` |
| `title` | Listing headline | `Example Residence` |
| `projectName` | Development name | `Example Residence` |
| `price` | Numeric asking price | `1500000` |
| `priceFormatted` | Price with currency | `S$1,500,000` |
| `pricePsf` | Price per square foot, when available | `1500` |
| `bedrooms` | Bedroom count | `3` |
| `bathrooms` | Bathroom count | `2` |
| `floorAreaSqft` | Floor area in square feet | `1000` |
| `address` | Address object; parts may be empty | `{"street":"123 Example Street","country":"SG"}` |
| `geo` | Coordinates, when present | `{"lat":1.3,"lng":103.8}` |
| `district` | District value provided by the listing | `D09` |
| `latitude`, `longitude` | Coordinates as numbers, when present | `1.3`, `103.8` |
| `tenure` | Property tenure | `Freehold` |
| `builtYear`, `mrt` | Completion year & nearby stations | `2020`, `[{"name":"Orchard"}]` |
| `projectId` | PropertyGuru development identifier | `12345` |
| `floorLevel` | Floor level band | `High Floor` |
| `furnishing` | Furnishing status | `Partially Furnished` |
| `description` | Listing description text | `Spacious 3-bedroom unit...` |
| `agentName` | Agent name | `Jane Doe` |
| `ceaNo` | Agent licence number (CEA in Singapore, REN in Malaysia) | `R000000A` |
| `person` | Agent name and available role | `{"name":"Jane Doe","role":null}` |
| `org` | Agency name and identifier | `{"name":"Example Agency","id":null}` |
| `phones` | Available agent phone numbers | `[{"value":"+65 6000 0000","type":"mobile"}]` |
| `images` | Up to 30 photo URLs | `["https://.../V800/..."]` |
| `priceType` | `sale` or `rent` | `sale` |
| `dates`, `verification` | Listing dates and verification flags, when the app source provides them | `{}` |
| `engine` | Collection path that produced the row | `app-bff` |
| `leadSource` | Search or detail information | `detail` |
| `leadAbsences` | Reasons for missing contact fields | `{"emails":"not_on_site"}` |
| `scrapedAt` | Collection timestamp | `2026-10-24T00:00:00+00:00` |

Schema also declares Data Insights transaction fields (`contractDate`, `transactedPrice`, `areaSqft`, `recentYearDistrictPsf`), left absent on listing searches.

`emails` is `[]`, `web` has empty socials, and `leadAbsences` explains missing contacts (output values only).

### How to scrape PropertyGuru

1. Open PropertyGuru Scraper in Apify Console. A free Apify account is enough to try it.
2. Fill `startUrls` or `location`. Clear the sample URL if you want a location search.
3. Set `maxItems` to `5` for a small first run.
4. Click **Start** and wait for the run to finish.
5. Download the dataset or read it through the API.

An empty input uses the form's Singapore condo search URL and requests at most **3 rows**. Normal fees still apply. Filling a target field selects how to search automatically; there is no mode field to set.

#### URL inputs

Paste supported search or individual listing URLs into `startUrls`. URLs take precedence over `location` and market selections. Put search filters in the URL itself; separate location, price and bedroom filters do not rewrite supplied URLs. Singapore and CommercialGuru listing URLs use `/listing/`; Malaysia uses `/property-listing/`.

#### Location searches

Leave `startUrls` empty. Enter an area such as `orchard` or `kuala-lumpur` in `location`, select `market`, and choose `channel` and `propertyType`. `propertyTypes` overrides `propertyType` when non-empty.

#### Market searches without a location

Changing `market`, `markets`, `channel` or property types from their defaults starts a market search without the sample URL. Singapore and CommercialGuru default to Singapore; Malaysia defaults to Malaysia. Leaving all those settings at their defaults still selects the example run. Price, bedroom or district filters alone do not select a new target.

#### Fast mode and detail mode

| | `scrapeDetails: false` (fast mode) | `scrapeDetails: true` (detail mode, default) |
| --- | --- | --- |
| Source | PropertyGuru app data feed | App data plus each listing's web detail page |
| Speed | Highest throughput; no detail-page requests or extra proxy traffic | Slower; one detail page per listing |
| Property fields | `builtYear`, `mrt`, `projectId`, `floorLevel`, `furnishing`, `description`, `dates`, `verification`, V800 photo URLs | Same fields |
| Agent fields | `agentName`, `ceaNo`, agency | Same, plus plain `+65` / `+60` agent phone numbers from the detail page when the app hides them |
| `engine` value | `app-bff` | `app-bff+direct-http` when a phone number was added from the detail page |

Use fast mode for inventory and project research, or detail mode for agent phones (no extra row fee).

#### Supported scope

- **Markets & channels:** `SG`, `MY`, `CG`; `BUY`, `RENT`, and `ROOM` (`propertyType: "room"` with `channel: "RENT"`, SG/MY).
- **Filters:** `districtCode`, `minPrice`, `maxPrice`, `bedrooms`, `propertyType`, `propertyTypes`.
- **Sorting & agents:** Malaysia `sort=` URLs fall back to web rendering; `/agent/...` URLs require login and are excluded.

### What you can do with it

- Sort by asking price to compare homes in the same area.
- Filter by bedroom count to compare homes of a similar size.
- Compare asking prices per square foot across listings.

### Why use this PropertyGuru scraper?

- **Row-based charges:** pay listing fees for rows delivered, not pages attempted.
- **Keep delivered results:** a run reaching its timeout delivers the rows collected so far and gives a cursor to continue.
- **Useful details:** available contacts and property details remain in the listing row.
- **Missing data stays empty:** contact fields are not invented.
- **Multiple inputs:** collect several URLs or selections in one run.
- **No setup:** you do not need to set up proxies or provide a PropertyGuru account.

## 中文说明

每条是与你选择的“国家站”和“区域或市镇”匹配的 PropertyGuru 公开房源。选择“出售或出租”，可加选“房产类型”，即可比较挂牌价和房屋面积，并查看公开的经纪人详情。

你会得到一份文件，每条对应一个住宅房源，内容来自所选区域或市镇的 PropertyGuru 公开搜索结果。

你可以比较挂牌价、住宅类型、房间数和以平方英尺计的面积。地址、地图位置和附近的轨道交通站便于比较地点，照片、房源描述和日期提供更多参考。已公开的经纪人姓名、电话号码和执照号在有提供时可帮你识别发布者。

覆盖 PropertyGuru 新加坡和 PropertyGuru 马来西亚，新加坡使用 SGD，马来西亚使用 MYR。

- **住宅与地点**：你可以比较住宅类型、房间数和地址，借助地图位置及附近轨道交通站了解各住宅的位置。
- **价格与住宅详情**：你可以比较挂牌价、币种和面积，以及产权条件、楼龄和已提供的家具配备详情。
- **照片与房源历史**：你会得到照片、描述、挂牌日期和页面链接，便于查看感兴趣的住宅。
- **经纪人与中介**：你会得到公开的经纪人和中介详情，包括有提供时的电话和执照号。

**用法**

- 按挂牌价排序，比较同一地区的住宅。
- 按卧室数筛选，比较大小相近的住宅。
- 比较不同房源每平方英尺的挂牌价。

**限制**

- 仅覆盖新加坡和马来西亚的公开住宅房源，不含泰国、其他区域站点、CommercialGuru 或未公开挂牌住宅。
- HDB 组屋和执行共管公寓仅限新加坡，“单间出租”仅限出租；不可用的房产类型会将搜索扩大到所有住宅类型。
- 不含 AgentNet 经纪人访问权限、邮箱、私人业主联系方式和预约看房。
- 可选择 1 至 100,000 条，200、1,000 和 5,000 为预设条数；匹配房源较少时，收到的条数也较少。

## Input parameters

All 16 parameters of the Apify Actor `lentic_clockss/propertyguru-sg-scraper` (from its input schema).

| Parameter | Title | Type | Default / allowed | What it does |
|---|---|---|---|---|
| `startUrls` | Search or listing URLs | array | — | PropertyGuru Singapore, PropertyGuru Malaysia or CommercialGuru search or listing URLs. URLs determine the market and take precedence over Location; include search filters in the URLs themselves. |
| `location` | Location | string | — | Area or city to search when no URLs are supplied, such as orchard or kuala-lumpur. Empty targets use the sample search unless you choose a different market, channel or property type. |
| `market` | Market | string | default `"SG"`; one of `SG`, `MY`, `CG`, `all` | Choose SG for Singapore, MY for Malaysia, CG for CommercialGuru Singapore, or all for all three sites. Supplied URLs determine their own markets. |
| `markets` | Multiple markets | array | — | Choose several markets. The single Market selection is also included unless URLs determine the markets; choose a Market already in this list to avoid adding another one. |
| `channel` | Channel | string | default `"BUY"`; one of `BUY`, `RENT` | Choose BUY for sale listings or RENT for rentals. For supplied search URLs, the URL determines sale or rent. |
| `propertyType` | Property type | string | default `"all"`; one of `all`, `residential`, `commercial`, `hdb`, `condo`, `apartment`, `landed`, `landed-house`, `terraced-house`, `terrace-house`, `semi-detached-house`, `bungalow`, `executive-condo`, `good-class-bungalow`, `cluster-house`, `townhouse`, `room`, `office`, `retail`, `industrial`, `warehouse`, `land` | Choose one property type or a group of types for a generated search. Multiple property types take precedence when supplied; all selects the market's supported primary categories. |
| `propertyTypes` | Multiple property types | array | — | Choose several property types or groups for a generated search. This selection replaces the single Property type when non-empty. |
| `districtCode` | District code | string | — | District filter for a generated search, such as D09 in Singapore. To filter a supplied search URL, include the district in that URL. |
| `minPrice` | Minimum price | integer | 0–… | Minimum asking price in the selected market currency for a generated search. |
| `maxPrice` | Maximum price | integer | 0–… | Maximum asking price in the selected market currency for a generated search. Must be greater than or equal to minPrice when both are supplied. |
| `bedrooms` | Bedrooms | integer | 0–20 | Bedroom count for a generated search. Accepts integers from 0 to 20. |
| `maxItems` | Maximum rows per input | integer | default `70`; 1–500 | Maximum listing rows per input: each start URL, otherwise each selected market, otherwise each selected property type; scalar settings count as one input. Larger requests are collected in parts, within the run charge limit and the Free plan's 200-row total cap. |
| `maxPages` | Maximum search pages (not available) | integer | default `1`; 1–50 | Not enforced as a strict page limit in current Actor runs. Use Maximum rows per input and Maximum cost per run to limit collection. |
| `scrapeDetails` | Collect listing details | boolean | default `true` | Add available property and contact information from listing detail pages to the same row. Basic details may still be fetched when this is off if needed to produce a usable listing. |
| `requestDelayMillis` | Request delay (ms) | integer | default `2000`; 0–20000 | Requested pause before page navigation, in milliseconds. It does not guarantee a pause between every request; leave the default unless needed. |
| `cursor` | Continue from cursor | string | — | Continue a run that stopped at its time limit or was aborted gracefully: paste RUN_SUMMARY.nextCursor from that run and keep the rest of the input the same. A cursor works once and is valid for 6 hours. Usually leave empty. |

### Example input

**Example input**

```json
{
  "startUrls": [
    {
      "url": "https://www.propertyguru.com.sg/condo-for-sale?market=residential"
    }
  ],
  "maxItems": 5
}
```

**Example input**

```json
{
  "location": "orchard",
  "market": "SG",
  "propertyType": "condo",
  "maxItems": 5
}
```

**Example input**

```json
{
  "market": "MY",
  "channel": "RENT",
  "propertyType": "condo",
  "maxItems": 5
}
```

## Output fields

| Field | Type | Title | Description |
|---|---|---|---|
| `id` | string \| null |  | Listing identifier; transaction rows use a stable tx- - key. |
| `url` | string \| null |  | Listing page URL. |
| `source` | string |  | Collection source: propertyguru (web), app-bff (App BFF listing) or app-bff-di (Data Insights transaction). |
| `sourceLayer` | string \| null |  | Page layer the row was built from: srp, ldp, srp+ldp or mobile_bff. |
| `engine` | string \| null |  | Collection engine that produced the row, such as app-bff, app-bff+direct-http, direct-http or browser. |
| `market` | string \| null |  | Market code: SG, MY or CG. |
| `marketLabel` | string \| null |  | Human-readable market name, such as PropertyGuru Singapore. |
| `marketplace` | string \| null |  | Lower-case market code. |
| `currency` | string \| null |  | Price currency: SGD or MYR. |
| `channel` | string \| null |  | BUY for sale listings or RENT for rentals. |
| `tradeType` | string \| null |  | Trade type: BUY/RENT for listings, sale/rent for transactions. |
| `listingType` | string \| null |  | Listing type reported by the App BFF: sale, rent or room. |
| `recordType` | string \| null |  | Row kind: listing or transaction. |
| `category` | string \| null |  | Search category requested, when known. |
| `propertyType` | string \| null |  | Property type, such as condo, hdb or office. |
| `title` | string \| null |  | Listing headline. |
| `projectName` | string \| null |  | Development or project name. |
| `projectId` | string \| null |  | PropertyGuru project (development) identifier. |
| `address` | object \| string \| null |  | Address object for listings (parts may be null); plain address text for transaction rows. |
| `addressText` | string \| null |  | Full address as a single line of text. |
| `addressCheck` | object \| null |  | Address and coordinate check result added by the collection service, such as {"status":"ok","precision":"postal","countryCode":"SG"}. |
| `district` | string \| null |  | District value provided by the listing, such as D09. |
| `latitude` | number \| null |  | Latitude in decimal degrees, when present. |
| `longitude` | number \| null |  | Longitude in decimal degrees, when present. |
| `price` | number \| null |  | Numeric asking price (or transacted price on transaction rows). |
| `priceFormatted` | string \| null |  | Price text with currency, such as S$1,500,000. |
| `priceType` | string \| null |  | Price kind: sale or rent (monthly). |
| `pricePsf` | number \| null |  | Price per square foot, when available. |
| `bedrooms` | number \| null |  | Bedroom count. |
| `bathrooms` | number \| null |  | Bathroom count. |
| `floorAreaSqft` | number \| null |  | Floor area in square feet. |
| `floorLevel` | string \| null |  | Floor level band, such as High Floor or 06 to 10. |
| `furnishing` | string \| null |  | Furnishing status, such as Fully Furnished. |
| `tenure` | string \| null |  | Property tenure, such as Freehold or 99-year Leasehold. |
| `builtYear` | integer \| null |  | Completion (TOP) year of the development. |
| `mrt` | array \| null |  | Nearby MRT/LRT stations with line, distance and walking time. |
| `images` | array \| null |  | Up to 30 listing photo URLs (App BFF rows use the V800 size). |
| `description` | string \| null |  | Listing description text. |
| `agentName` | string \| null |  | Listing agent name. |
| `ceaNo` | string \| null |  | Agent licence number (CEA registration in Singapore, REN in Malaysia). |
| `dates` | object \| null |  | Listing dates reported by the App BFF, such as first posted and last updated. |
| `verification` | object \| null |  | Listing verification flags reported by the App BFF. |
| `contractDate` | string \| null |  | Transaction contract date (Data Insights transaction rows). |
| `transactedPrice` | number \| null |  | Transacted price (Data Insights transaction rows). |
| `areaSqft` | number \| null |  | Transacted floor area in square feet (Data Insights transaction rows). |
| `areaSqm` | number \| null |  | Transacted floor area in square metres (Data Insights transaction rows). |
| `recentYearDistrictPsf` | number \| null |  | Recent-year average price per square foot for the district (Data Insights). |
| `scrapedAt` | string |  | Collection timestamp (ISO 8601, UTC). |
| `phones` | array \| null |  | Available agent phone numbers; masked numbers are never included. |
| `emails` | array \| null |  | Agent email addresses; currently not supplied by the site. |
| `geo` | object \| null |  | Coordinates object, when present. |
| `person` | object \| null |  | Contact person name and role. |
| `org` | object \| null |  | Agency name and identifier. |
| `web` | object \| null |  | Agent website and social links; currently not supplied by the site. |
| `leadSource` | string \| null |  | Where contact fields came from: search or detail. |
| `leadReveal` | string \| null |  | Whether contact details were visible or absent. |
| `leadAbsences` | object \| null |  | Reasons for missing contact fields, keyed by field name. |

## Sample preview

All 3 rows of the free sample, one column per line; personal contact columns removed and emails masked. [Full sample CSV](https://shop.opendata.best/samples/propertyguru-listings.csv)

| Column | Row 1 | Row 2 | Row 3 |
|---|---|---|---|
| `id` | 25214434 | 500219385 | 500216799 |
| `url` | https://www.propertyguru.com.sg/listing/for-sale-leedon-green-25214434 | https://www.propertyguru.com.sg/listing/for-sale-leedon-green-500219385 | https://www.propertyguru.com.sg/listing/for-sale-leedon-green-500216799 |
| `source` | app-bff | app-bff | app-bff |
| `sourceLayer` | mobile_bff | mobile_bff | mobile_bff |
| `engine` | app-bff+direct-http | app-bff+direct-http | app-bff+direct-http |
| `marketplace` | sg | sg | sg |
| `market` | SG | SG | SG |
| `marketLabel` | Singapore (PropertyGuru) | Singapore (PropertyGuru) | Singapore (PropertyGuru) |
| `currency` | SGD | SGD | SGD |
| `channel` | BUY | BUY | BUY |
| `tradeType` | BUY | BUY | BUY |
| `listingType` | sale | sale | sale |
| `recordType` | listing | listing | listing |
| `category` | condo | condo | condo |
| `propertyType` | condo | condo | condo |
| `title` | Leedon Green | Leedon Green | Leedon Green |
| `projectName` | Leedon Green | Leedon Green | Leedon Green |
| `projectId` | 23848 | 23848 | 23848 |
| `address` | {"street":"Leedon Heights","unit":null,"locality":"Tanglin / Holland / Bukit Ti… | {"street":"Leedon Heights","unit":null,"locality":"Tanglin / Holland / Bukit Ti… | {"street":"Leedon Heights","unit":null,"locality":"Tanglin / Holland / Bukit Ti… |
| `addressText` | 36 Leedon Heights, Tanglin / Holland / Bukit Timah | 32 Leedon Heights, Tanglin / Holland / Bukit Timah | 34 Leedon Heights, Tanglin / Holland / Bukit Timah |
| `district` | D10 | D10 | D10 |
| `latitude` | 1.3142023649834 | 1.3142023649834 | 1.3142023649834 |
| `longitude` | 103.80334704393 | 103.80334704393 | 103.80334704393 |
| `geo` | {"latitude":1.3142023649834,"longitude":103.80334704393,"lat":1.3142023649834,"… | {"latitude":1.3142023649834,"longitude":103.80334704393,"lat":1.3142023649834,"… | {"latitude":1.3142023649834,"longitude":103.80334704393,"lat":1.3142023649834,"… |
| `bedrooms` | 2 | 1 | 1 |
| `bathrooms` | 2 | 1 | 1 |
| `floorAreaSqft` | 710 | 602 | 474 |
| `floorLevel` |  | HIGH | HIGH |
| `furnishing` |  | UNFUR | PART |
| `tenure` | Freehold | Freehold | Freehold |
| `builtYear` | 2024 | 2024 | 2024 |
| `mrt` | [{"name":"CC20 Farrer Road MRT Station","line":"CC","distanceMeters":630,"walkM… | [{"name":"CC20 Farrer Road MRT Station","line":"CC","distanceMeters":630,"walkM… | [{"name":"CC20 Farrer Road MRT Station","line":"CC","distanceMeters":630,"walkM… |
| `price` | 2199999 | 1490000 | 1390000 |
| `priceFormatted` | S$ 2,199,999 | S$ 1,490,000 | S$ 1,390,000 |
| `pricePsf` | 3098.59 | 2475.08 | 2932.49 |
| `priceType` | sale | sale | sale |
| `images` | ["https://sg1-cdn.pgimgs.com/listing/25214434/UPHO.159343212.V800/Leedon-Green-… | ["https://sg1-cdn.pgimgs.com/listing/500219385/UPHO.160915266.V800/Leedon-Green… | ["https://sg1-cdn.pgimgs.com/listing/500216799/UPHO.161027650.V800/Leedon-Green… |
| `ceaNo` | R062699Z | R002920G | R000194B |
| `description` | Contact Dexter @ 9821 7941 for more details! **UNIT DETAILS** Sale with tenancy… | ** Bank's Sale ** ** Leedon Green Blk 32 ** 12th floor ** Floor Area: 602 sqft … | Situated on a high floor, this well-maintained unit enjoys unblocked greenery a… |
| `dates` | {"timezone":"UTC+08:00","available":null,"auction":null,"created":{"date":"2024… | {"timezone":"UTC+08:00","available":null,"auction":null,"created":{"date":"2026… | {"timezone":"UTC+08:00","available":{"date":"2027-07-01 00:00:00","timestamp":1… |
| `verification` | {"isVerified":false,"expiryDate":null,"statusUpdatedAt":"2026-04-09 13:05:13","… | {"isVerified":false,"expiryDate":null,"statusUpdatedAt":"2026-11-23 21:09:09","… | {"isVerified":false,"expiryDate":null,"statusUpdatedAt":"2026-11-25 00:41:11","… |
| `org` | {"name":"PROPNEX REALTY PTE. LTD.","id":"4618"} | {"name":"ERA REALTY NETWORK PTE LTD","id":"2"} | {"name":"CRESTBRICK PTE. LTD.","id":"14296"} |
| `web` | {"website":null,"socials":[]} | {"website":null,"socials":[]} | {"website":null,"socials":[]} |
| `leadSource` | detail | detail | detail |
| `leadReveal` | visible | visible | visible |
| `leadAbsences` | {"emails":"not_verified (email is not read from PropertyGuru listings)","web":"… | {"emails":"not_verified (email is not read from PropertyGuru listings)","web":"… | {"emails":"not_verified (email is not read from PropertyGuru listings)","web":"… |
| `scrapedAt` | 2026-11-27T01:13:18.055711+00:00 | 2026-11-27T01:13:26.379558+00:00 | 2026-11-27T01:13:29.875490+00:00 |
| `addressCheck` | {"status":"ok","precision":"street","countryCode":"SG","distanceKm":0.21,"refer… | {"status":"ok","precision":"street","countryCode":"SG","distanceKm":0.25,"refer… | {"status":"ok","precision":"street","countryCode":"SG","distanceKm":0.3,"refere… |

The sample hides agent names and phones; published contacts may be included, but email addresses are excluded.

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
Use the OpenData MCP server to collect PropertyGuru Listings data. Request: Country site: Singapore; Area or town: Orchard; For sale or for rent: For sale; Property type: Condo. Return up to 20 rows (one row per entity) as a table with these columns: id, url, source, sourceLayer, engine, marketplace, market, marketLabel, currency, channel. Tell me how many rows were delivered and what they cost before showing them.
```

**Prompt to analyse the CSV**

```text
I attached a CSV export of PropertyGuru Listings (48 columns, one row per entity). Sort by asking price to compare homes in the same area. Filter by bedroom count to compare homes of a similar size. Compare asking prices per square foot across listings. Use only the values in the file and point out empty columns instead of guessing. Note: The sample hides agent names and phones; published contacts may be included, but email addresses are excluded.
```

## n8n, Clay and Make

All three run `lentic_clockss/propertyguru-sg-scraper` with your Apify token; cap spending with `maxTotalChargeUsd`.

**Apify API**

```bash
curl -X POST "https://api.apify.com/v2/acts/lentic_clockss~propertyguru-sg-scraper/run-sync-get-dataset-items?maxTotalChargeUsd=1" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"startUrls": [{"url": "https://www.propertyguru.com.sg/condo-for-sale?market=residential"}], "maxItems": 5}'
```

**n8n**: Apify node ([integration docs](https://docs.apify.com/platform/integrations/n8n)) → *Run an Actor and get dataset* → Actor `lentic_clockss/propertyguru-sg-scraper` → paste the example input. Or the [n8n-nodes-opendata-actors](https://github.com/kaneliu120/n8n-nodes-opendata-actors) community node with *Max Total Charge (USD)* (`maxTotalChargeUsd`, default $1).

**Clay**: *Run Apify Actor* ([Clay × Apify](https://www.clay.com/integrations/data-provider/apify)); replace the `{{…}}` placeholder with a column reference.

```json
{
  "actorId": "lentic_clockss/propertyguru-sg-scraper",
  "input": {
    "startUrls": [
      "{{Search or listing URLs}}"
    ],
    "maxItems": 5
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

### How much does it cost to scrape PropertyGuru?

The Actor uses pay-per-event pricing. The start event costs **$0.005**, with one event per GB of run memory and a minimum of one event. At the default **256 MB**, the start fee is **$0.005**.

| Apify plan | Price per row | Price per 1,000 rows |
| --- | --- | --- |
| Free | $0.0025 | $2.50 |
| Starter | $0.00225 | $2.25 |
| Scale | $0.002 | $2.00 |
| Business | $0.00175 | $1.75 |
| Platinum | $0.00175 | $1.75 |
| Diamond | $0.00175 | $1.75 |

These are Actor event fees. **Platform usage is billed separately** under this Actor's current pricing configuration; it is not included in the table.

`maxItems` defaults to `70` per input and accepts up to `500`. Each start URL is an input. Without URLs, selected markets take precedence for counting inputs, followed by selected property types; scalar settings count as one input. Larger requests are collected in parts, subject to available listings.

The Free plan allows **10 runs of this Actor**, with **200 rows total per run**. Paid plans remove that trial run limit. Set **Maximum cost per run** (`maxTotalChargeUsd` in the API) to cap Actor event charges across all inputs, not just one search.

Example: one 256 MB run delivering 5 rows costs **5 × $0.0025 + $0.005 = $0.0175 in event fees**, plus platform usage. Adding details does not create an additional row charge.

- The Apify Free plan includes **$5.00** in monthly usage credit (about **1,999 rows** at `$0.0025` per row across Free-plan runs capped at 200 rows per run).

### Limitations

- Only public residential listings in Singapore and Malaysia are covered, not Thailand, other regional sites, CommercialGuru or off-market homes.
- HDB flats and executive condos are Singapore-only, and Room for rent is rental-only; an unavailable type widens the search to all home types.
- AgentNet broker access, emails, private owner contacts and viewing bookings are excluded.
- You can request 1 to 100,000 rows, with 200, 1,000 and 5,000 as presets, but fewer arrive if fewer listings match.

- DDproperty, Rumah123 and Batdongsan are not supported.
- Categories vary by market. `all` means supported primary categories, not every possible listing type.
- Current listings only; transaction fields (`contractDate`, `transactedPrice`) apply to Data Insights rows, not standard listing searches.
- Emails, agent websites and social links are not supplied. Addresses and coordinates can be incomplete.
- `maxPages` is not a strict cap in current Actor runs; use the row and cost limits instead.
- Some searches return fewer rows than requested. Detail collection can take longer and still leave fields empty.
- A plain (not graceful) abort stops the run immediately and delivers nothing.

## FAQ

**What information is in the PropertyGuru listings file?**

Each row describes a home, its address, property type and sale or rental status. You can compare bedroom and bathroom counts, floor area and asking price. Prices use SGD for Singapore or MYR for Malaysia. Photos and links help you review listings. Published agent names, phones and license numbers identify the lister. Email addresses are not included. The sample on this page shows the exact column names.

**How do I order PropertyGuru listings for Orchard or Mont Kiara?**

Pick the Country site, Singapore or Malaysia, type one Area or town on it, such as Orchard or Tampines in Singapore or Mont Kiara or Petaling Jaya in Malaysia, and choose For sale or For rent. A Property type is optional: Condo, Apartment, HDB flat (public housing), Executive condo, Landed house or Room for rent.

**Does PropertyGuru data include Thailand or off-market units?**

No. This form covers PropertyGuru Singapore and PropertyGuru Malaysia only; Thailand, other Southeast Asian markets and off-market or unlisted units are not offered. AgentNet broker portal data is not included. You can request any whole number of rows from 1 to 100,000, with 200, 1,000 and 5,000 as presets, and fewer arrive if fewer listings match.

**Can I compare Orchard condos for sale by floor area on PropertyGuru?**

Yes. Order Orchard with Singapore as the Country site, For sale and Condo as the Property type, then set the row count. Each row lists price, bedrooms, bathrooms and floor area in square feet, so you can work out price per square foot in a spreadsheet and see the agent name for each unit. Kuala Lumpur city center rentals are ordered the same way with Malaysia.

**How fast is a PropertyGuru listings order delivered?**

PropertyGuru listings for your area and market are collected after you pay. Most orders arrive within 24–48 hours of payment and all within 72 hours; you download the CSV from the order page. If fewer listings match your area and property type than the rows you paid for, the amount for the missing rows is credited automatically to your account balance.

**Is it legal to scrape PropertyGuru?**

Public availability does not by itself grant permission for every use. Follow the site's terms and applicable data protection law. Processing personal data, including agent contacts, needs a lawful basis. Obtain legal advice if unsure.

**Why did my run end as ABORTED?**

Runs no longer pause as ABORTED when the timeout is too short; they end SUCCEEDED with partial results, as described above. ABORTED means the run was aborted. Use Abort gracefully to keep the rows collected so far and get a cursor.

**How many results can I get?**

Request 1 – 500 rows per input with maxItems . Available inventory, your charge limit and the Free plan's 200-row total cap can reduce delivery. The requested count is not guaranteed.

**Why are some fields empty?**

Listings do not all provide the same details. Detail retrieval may also fail. Emails and agent websites are not collected; inspect leadAbsences for available reasons.

**How do I collect HDB listings or rooms?**

For HDB, set market: "SG" and propertyType: "hdb" . For rooms, use propertyType: "room" and channel: "RENT" in Singapore or Malaysia.

**How do I collect CommercialGuru offices?**

Set market: "CG" and propertyType: "office" . Choose BUY or RENT , and start with maxItems: 5 .

**Can I turn off detail collection?**

Set scrapeDetails: false for fast mode (app feed with property, project and licence fields, without detail-page phone numbers). Keep scrapeDetails: true for agent phone numbers.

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
