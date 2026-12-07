# Immobiliare.it Listings | Italy Real Estate & Energy Class

**Immobiliare.it 房源表｜意大利住宅租售与能效**

Real estate / 房产 · Source: immobiliare.it · Full web page: [https://kaneliu120.github.io/datasets/immobiliare-it/](https://kaneliu120.github.io/datasets/immobiliare-it/)

This product is a CSV of public Immobiliare.it residential listings throughout Italy, collected for the town or city and the sale or rent channel you choose.

| | |
|---|---|
| Coverage | Italian homes, apartments, villas and commercial listings for sale and rent from Immobiliare.it, one row per entity. |
| Collection modes | Search by city, Collect from URLs |
| Row contract | 1 row = 1 entity. Each row is one public Immobiliare.it home listing, with prices and details to compare. |
| Output fields | 112 documented; free sample has 80 columns, collected 2026-11-26 |
| Order size | 1–100,000 rows per shop order (default 200) |

## Where to get it

| Channel | Link |
|---|---|
| OpenData Shop | [Order as CSV or Excel (English product page)](https://shop.opendata.best/products/immobiliare-listings) |
| OpenData Shop | [中文商品页](https://shop.opendata.best/products/immobiliare-listings?lang=zh) |
| Free sample | [Online sample preview](https://shop.opendata.best/samples/immobiliare-listings) |
| Free sample | [Download the sample CSV (no login)](https://shop.opendata.best/samples/immobiliare-listings.csv) |
| Claude | [Connect Claude to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-claude) |
| Gemini | [Connect Gemini CLI to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-gemini) |
| MCP gateway | [OpenAPI description of this source's MCP tool](https://ai.opendata.best/s/immobiliare-it/openapi.json) |
| Apify Store | [Apify Actor immobiliare-property-scraper](https://apify.com/lentic_clockss/immobiliare-property-scraper) |
| x402 (USDC on Base) | [OpenAPI description, pay per row without an account](https://x402.opendata.best/s/immobiliare-it/openapi.json) |
| RapidAPI | [RapidAPI listing (Regional Property Data team)](https://rapidapi.com/opendata-best-regional-property-data/api/immobiliare-it-italy-property-listings) |
| APIHub.io gateway | [OpenAPI 3.0 description of the APIHub.io gateway](https://ah-immobiliare-it.opendata.best/s/immobiliare-it/openapi.json) |
| n8n | [n8n-nodes-opendata-actors (OpenData Catalog node, source immobiliare-it)](https://www.npmjs.com/package/n8n-nodes-opendata-actors) |
| Wiki | [Encyclopedia article for this Actor / Worker](https://kaneliu120.github.io/wiki/actors/immobiliare-it/) |
| Wiki | [Directory of all public Apify Actors and Workers](https://kaneliu120.github.io/wiki/apify-actors/) |
| Hugging Face | [Sample CSV on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/samples/immobiliare-listings.csv) |
| Hugging Face | [Product documentation on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/products/immobiliare-it.md) |
| Web page | [https://kaneliu120.github.io/datasets/immobiliare-it/](https://kaneliu120.github.io/datasets/immobiliare-it/) |

MCP endpoint for this source: `https://ai.opendata.best/s/immobiliare-it/mcp` · all sources: `https://ai.opendata.best/mcp` (MCP clients only).

x402 pay-per-call endpoint: `https://x402.opendata.best/s/immobiliare-it/v1/search` (402 quote, USDC on Base).

## Overview

You get a file with one row per home, read from public Immobiliare.it residential listings in Italy.

You can compare property types, addresses and neighborhoods, with descriptions, photos and listing links. You can compare prices in euros and see which homes list price on request, with published monthly costs and deposits. You can compare room counts, floor area and energy ratings, with details such as building age, condition and heating. You can see agency details and published advertiser names and phones, including private sellers.

Coverage is residential listings across Italy, for one town or city per order.

### What the file contains

- **Homes and locations.** You can compare property types, addresses and neighborhoods, with descriptions, photos and listing links.
- **Prices and costs.** You can compare prices in euros and see which homes list price on request, with published monthly costs and deposits.
- **Size and energy use.** You can compare room counts, floor area and energy ratings, with details such as building age, condition and heating.
- **Advertisers and contacts.** You can see agency details and published advertiser names and phones, including private sellers.

### What does Immobiliare.it Scraper do?

The Actor collects sale and rental listings from Immobiliare.it in Italy. Search by city and category, or provide search, listing or agency profile URLs. Use the rows to compare asking prices, monitor inventory or populate a property database.

- **City search:** fill `location`, with optional `channel` and property categories. Run several cities or categories by adding more URLs or categories; each has its own row limit.
- **URL collection:** fill `startUrls`; search URLs carry their own location, category and transaction type.
- **Agency profiles:** a direct profile URL produces an `agency` row, not its inventory.
- **Detail enrichment:** `scrapeDetails` tries listing pages for more property and agency details; off by default.
- **Project units:** `includeUnits` adds `unit` rows linked to their parent listing; off by default. Each unit is its own billed row.
- **Filters and sorting:** narrow searches by price, surface, rooms and bathrooms, and order them by price, date or surface.
- **Change monitoring:** `monitorMode` compares each run with the previous one and delivers only new listings and price changes.

With the default `provider` `auto`, the Actor reads Immobiliare.it's app data first, which is fast and carries the most fields, and falls back to the web pages only for requests the app data cannot serve.

### What data can you extract from Immobiliare.it?

Fields depend on the source page. An empty value is not a zero price, zero rooms or proof that an amenity is absent.

#### Listing rows

| Field | Description | Example |
| --- | --- | --- |
| `rowType` | Entity represented by the row | `listing` |
| `id` | Listing identifier | `123456789` |
| `url` | Listing link | `https://www.immobiliare.it/annunci/123456789/` |
| `title` | Advert headline | `Example apartment in Milano` |
| `channel` | Sale or rental | `RENT` |
| `category` | Property category | `case` |
| `typology` | Source property classification | `Appartamento` |
| `priceAmount` | Numeric asking price | `1050` |
| `priceFormatted` | Price with source formatting | `€ 1.050/mese` |
| `pricePerSquareMeter` | Published price per square metre | `3500` |
| `priceOnRequest` | Price available only on request | `true` |
| `priceStartPrice` | Price before a published discount | `1150` |
| `priceDiscount` | Published discount | `-8%` |
| `surface` | Published floor area | `70` |
| `rooms` | Room count | `2` |
| `bathrooms` | Bathroom count | `1` |
| `energyClass` | Published energy rating | `A` |
| `heating` | Heating description | `Autonomo` |
| `deposit` | Rental deposit when available | `2100` |
| `condominiumExpenses` | Published shared-building costs | `100` |
| `city` | Listing city | `Milano` |
| `address` | Structured property address | `{"street":"Example Street","country":"IT"}` |
| `geo` | Published coordinates | `{"lat":45.46,"lng":9.19}` |
| `agency` | Agency identification and contact details | `{"name":"Example Agency"}` |
| `phones` | Published numbers with type and normalized form | `[{"value":"+1 555 0100","type":"tel1"}]` |
| `images` | Available image links | `[]` |
| `descriptionCaption` | Short description headline | `Bright two-room flat` |
| `creationDate` | When the advert was first published | `2026-10-01T09:00:00Z` |
| `lastModified` | When the advert was last changed | `2026-10-20T15:30:00Z` |
| `fieldAbsences` | Detail fields the source did not publish | `{"epi":"missing_in_source"}` |
| `scrapedAt` | Collection timestamp | `2026-10-24T08:00:00Z` |

With `monitorMode` on, rows also carry `changeType` (`new`, `price_changed`, `unchanged`), `previousPrice`, `priceDirection` (`up`, `down`, `unchanged`, `new`), `priceDropPercent`, `originalPrice`, `firstSeenAt`, `isFirstCheck` and `checkedAt`.

#### Unit rows

These appear only with `includeUnits=true` and available project properties. Listing and unit rows share the input's row limit.

| Field | Description | Example |
| --- | --- | --- |
| `rowType` | Project unit | `unit` |
| `id` | Unit identifier | `123456789:0` |
| `listingId` | Parent listing identifier | `123456789` |
| `listingTitle` | Parent headline | `Example development` |
| `listingUrl` | Parent link | `https://www.immobiliare.it/annunci/123456789/` |
| `title` | Unit title or parent title | `Example two-room unit` |
| `priceAmount` | Unit asking price | `250000` |
| `surface` | Unit area | `60` |
| `rooms` | Unit rooms | `2` |
| `city` | Location inherited from the parent | `Milano` |

The parent can also contain `propertiesCount`, `priceMin`, `priceMax`, `surfaceMin` and `surfaceMax`.

#### Agency rows

A profile URL returns the agency itself.

| Field | Description | Example |
| --- | --- | --- |
| `rowType` | Agency entity | `agency` |
| `id` | Agency identifier | `51157` |
| `url` | Agency profile link | `https://www.immobiliare.it/agenzie-immobiliari/51157/` |
| `title` | Agency display name | `Example Agency` |
| `phones` | Published agency numbers | `[{"value":"+1 555 0100","type":"tel1"}]` |
| `address` | Agency address | `{"street":"Example Street"}` |
| `person` | Named agent when available | `{"name":"Jane Doe","role":"agent"}` |
| `org` | Agency name and ID | `{"name":"Example Agency","id":"51157"}` |
| `web` | Agency website and social-link list | `{"website":"https://example.com","socials":[]}` |
| `agency` | Agency details such as website, partnership, agents and listing counts when published | `{"realEstateCount":42}` |
| `leadAbsences` | Reasons contact fields are missing | `{"emails":"not_on_site"}` |

### How to scrape Immobiliare.it

1. Open Immobiliare.it Scraper in Apify Console.
2. Enter `location` or paste links into `startUrls`.
3. Keep `maxItems` at 3 for a small first run.
4. Click **Start** and inspect the dataset when the run finishes.
5. Download the rows or read them through the API.

Empty input runs an example rental search in `firenze`, capped at 3 billed rows. `startUrls` takes priority over `location`.

#### Search by city

Use an Italian city slug such as `milano`, `roma` or `firenze`. Choose `BUY` for sale or `RENT` for rental.

The 18 supported categories are `case`, `appartamenti`, `attici`, `case-indipendenti`, `loft`, `rustici`, `ville`, `villette`, `uffici`, `negozi`, `garage`, `palazzi`, `attivita`, `magazzini`, `capannoni`, `stanze`, `terreni` and `nuove-costruzioni`. `garage-posti-auto` is an alias for `garage`. `all` selects primary categories, excluding residential subtypes. Rooms are rental-only; new developments are sale-only.

#### Collect from URLs

Use search links such as `https://www.immobiliare.it/affitto-case/milano/`, listing links under `/annunci/{id}/`, or agency profiles under `/agenzie-immobiliari/{id}/`. Search links override the city, channel and category fields.

### What you can do with it

- Compare monthly rents for homes with similar floor areas.
- Filter by energy rating to compare similarly rated homes.
- Count listings by agency to compare the homes each agency offers.

### Why use this Immobiliare.it scraper?

- **Row-based billing:** you pay for delivered rows plus the start event.
- **Several inputs:** multiple URLs or categories per run, each with its own limit.
- **Visible gaps:** unpublished fields stay empty instead of being invented.
- **Partial delivery:** a timed-out run keeps its rows and gives you a cursor.
- **No proxy setup:** you do not need to set up proxies.

## 中文说明

每条是 Immobiliare.it 的一套公开住宅房源，可比较价格和详情。填写“意大利城镇或城市”，选择“出售或出租”，还可选择“房产类型”和“排序方式”。

你会得到一份文件，每条是一套住房，来自意大利 Immobiliare.it 的公开住宅房源。

你可以比较房产类型、地址和街区，阅读介绍，查看照片和房源链接；比较以欧元计的价格，了解哪些房屋标为价格面议，以及已公布的月度费用和押金。房间数、面积和能效评级方便比较住房，还包含楼龄、状况和供暖等详情。你可以查看中介信息，以及公开的发布者姓名和电话，包括私人卖家。

覆盖意大利全国的住宅房源，每单查询一个城镇或城市。

- **住房与位置**：可比较房产类型、地址和街区，阅读介绍，查看照片和房源链接。
- **价格与费用**：可比较欧元价格，查看哪些房屋价格面议，以及已公布的月度费用和押金。
- **面积与能耗**：可比较房间数、面积和能效评级，并查看楼龄、状况和供暖等详情。
- **发布者与联系方式**：可查看中介信息，以及公开的发布者姓名和电话，包括私人卖家。

**用法**

- 比较面积相近住房的每月租金。
- 按能效评级筛选，比较评级相近的住房。
- 按中介统计房源数，比较各家提供的住房。

**限制**

- 每单覆盖一个城镇或城市，不是整个省或大区；Milan、Rome 和 Florence 等英文名也可用。
- 不含商铺、办公室、邮箱和经纪人私有记录，不安排看房；无需账户。
- 表单不提供能效等级和价格面议筛选，但可在文件中筛选。
- 可订购 1 到 100,000 条，预设为 200、1,000 和 5,000 条；匹配住房较少时收到的条数也较少。

## Input parameters

All 29 parameters of the Apify Actor `lentic_clockss/immobiliare-property-scraper` (from its input schema).

| Parameter | Title | Type | Default / allowed | What it does |
|---|---|---|---|---|
| `startUrls` | Start URLs | array | — | Immobiliare.it search, listing or agency profile URLs. Each URL has its own maxItems limit; search URLs override location, channel and property categories. |
| `location` | Location | string | — | Italian city, e.g. milano, roma, torino, napoli or firenze. Used when no start URL is given. If you fill in neither, the Actor runs a short example search for firenze. |
| `channel` | Channel | string | default `"RENT"`; one of `BUY`, `RENT` | BUY (vendita) or RENT (affitto). Used when building searches from location. Some categories are sale-only (e.g. nuove-costruzioni). |
| `propertyType` | Property type (single) | string | default `"case"`; one of `case`, `appartamenti`, `attici`, `case-indipendenti`, `loft`, `rustici`, `ville`, `villette`, `uffici`, `negozi`, `garage`, `garage-posti-auto`, `palazzi`, `attivita`, `magazzini`, `capannoni`, `stanze`, `terreni`, `nuove-costruzioni`, `all` | One property category, ignored when propertyTypes is nonempty. Select all for primary categories without separate residential subtypes. |
| `propertyTypes` | Property types (multi) | array | default `[]` | Property categories to search, each with its own maxItems limit; overrides propertyType. Select all for primary categories without separate residential subtypes. |
| `maxItems` | Max rows per URL or category | integer | default `70`; 1–500 | Maximum listing, unit and agency rows per URL or category (1–500), collected in parts when needed; aliases are maxResults and limit. Default 70; the run is also capped by your maximum total charge and, on the Free plan, 200 rows per run and 10 runs of this Actor. |
| `scrapeDetails` | Scrape detail pages | boolean | default `false` | Try listing detail pages for more property details and agency contacts. A listing whose page cannot be read keeps its search-results data; missing source fields remain empty. |
| `includeRaw` | Developer test data | boolean | default `false` | Leave off. Used only by the developer for testing. |
| `includeUnits` | Include project units | boolean | default `false` | Add separate, billed unit rows for properties within project listings. Listing and unit rows share each input's maxItems limit. |
| `allowEmptyResults` | Allow empty results | boolean | default `true` | Allow the run to succeed with zero rows when the search has no matching inventory. Collection errors still fail. |
| `minPrice` | Minimum price (EUR) | integer | 0–… | Only listings priced at or above this amount in euros (monthly rent for RENT). Leave empty for no lower bound. |
| `maxPrice` | Maximum price (EUR) | integer | 0–… | Only listings priced at or below this amount in euros (monthly rent for RENT). Leave empty for no upper bound. |
| `minSurface` | Minimum surface (m²) | integer | 0–… | Only listings with at least this surface area in square metres. |
| `maxSurface` | Maximum surface (m²) | integer | 0–… | Only listings with at most this surface area in square metres. |
| `minRooms` | Minimum rooms | integer | 1–… | Only listings with at least this many rooms. |
| `maxRooms` | Maximum rooms | integer | 1–… | Only listings with at most this many rooms. |
| `minBathrooms` | Minimum bathrooms | integer | 1–… | Only listings with at least this many bathrooms. |
| `sortBy` | Sort by | string | one of `price`, `date`, `surface` | Order of search results. Leave empty for the site's default (relevance). |
| `sortOrder` | Sort order | string | one of `asc`, `desc` | Ascending or descending order for sortBy. |
| `monitorMode` | Monitor changes | boolean | default `false` | Compare this run with the previous run of the same watch and deliver only new listings and price changes. Rows gain changeType, previousPrice, priceDirection and priceDropPercent. The snapshot is kept in a named key-value store in your account. |
| `watchName` | Watch name | string | default `"default"` | Name of the monitored search, so several searches can be tracked separately. Letters, digits, hyphens and underscores. |
| `includeUnchanged` | Include unchanged listings | boolean | default `false` | With monitoring on, also deliver (and bill) listings whose price did not change, marked changeType unchanged. |
| `resetMonitoringState` | Reset monitoring state | boolean | default `false` | Forget the saved snapshot for this watch before comparing, so every listing counts as new. |
| `requestDelayMillis` | Delay between requests (ms) | integer | default `2000`; 0–20000 | Delay between collection requests in milliseconds, from 0 to 20000. Keep the default unless you need a longer pause. |
| `workerBaseUrl` | Developer test setting | string | default `""` | Leave empty. Used only by the developer for testing. |
| `provider` | Collection option | string | default `"auto"`; one of `auto`, `patchright`, `wsapp` | Leave at auto for standard searches across the supported categories. The App data option (wsapp) supports case searches and the optional listing selectors below, but not other categories or residential subtypes. |
| `wsappEnum` | Optional listing selector | string | default `"list"`; one of `list`, `markers`, `latest`, `agency` | With provider set to wsapp, choose list for search results, markers for map-based selection, latest for newest listings, or agency for one agency's inventory. The agency option requires agencyId. |
| `agencyId` | Agency ID for inventory | string | default `""` | Numeric agency ID for the agency listing selector, for example 51157. Used only with provider set to wsapp and wsappEnum set to agency. |
| `cursor` | Continue from cursor | string | — | Continue a run that stopped at its time limit or was aborted gracefully: paste RUN_SUMMARY.nextCursor from that run and keep the rest of the input the same. A cursor works once and is valid for 6 hours. Usually leave empty. |

### Example input

**Example input**

```json
{
  "location": "milano",
  "channel": "BUY",
  "propertyTypes": [
    "uffici",
    "negozi"
  ],
  "maxItems": 3
}
```

**Example input**

```json
{
  "startUrls": [
    {
      "url": "https://www.immobiliare.it/affitto-case/milano/"
    }
  ],
  "maxItems": 3
}
```

**Example input**

```json
{
  "startUrls": [
    "https://www.immobiliare.it/annunci/123456789/"
  ],
  "scrapeDetails": true,
  "maxItems": 1
}
```

## Output fields

| Field | Type | Title | Description |
|---|---|---|---|
| `id` | — |  |  |
| `rowType` | string |  |  |
| `uuid` | string \| null |  |  |
| `listingId` | string \| null |  |  |
| `url` | string \| null |  |  |
| `source` | string |  |  |
| `sourceLayer` | string \| null |  |  |
| `channel` | string \| null |  |  |
| `category` | string \| null |  | Property category slug, such as case, appartamenti or garage. |
| `categoryGroup` | string \| null |  | Property category group: residential, residential_subtype, commercial, rooms, land or new_build. |
| `categoryName` | string \| null |  | Category label as the source shows it (for example Residenziale). |
| `title` | — |  |  |
| `typology` | string \| null |  |  |
| `priceAmount` | — |  |  |
| `priceFormatted` | — |  |  |
| `pricePerSquareMeter` | — |  |  |
| `priceOnRequest` | boolean \| null |  |  |
| `priceStartPrice` | number \| string \| null |  | Starting price before a discount, when the source publishes one. |
| `priceDiscount` | — |  |  |
| `rooms` | — |  |  |
| `bathrooms` | — |  |  |
| `bedrooms` | — |  |  |
| `surface` | — |  |  |
| `floor` | — |  |  |
| `floors` | — |  |  |
| `elevator` | — |  |  |
| `condition` | string \| null |  |  |
| `heating` | string \| null |  |  |
| `energyClass` | — |  |  |
| `epi` | — |  |  |
| `airConditioning` | — |  |  |
| `condominiumExpenses` | — |  |  |
| `agencyCommission` | — |  |  |
| `deposit` | — |  |  |
| `availableToStudents` | boolean \| null |  |  |
| `availability` | — |  |  |
| `buildingYear` | — |  |  |
| `reference` | string \| null |  |  |
| `description` | string \| null |  |  |
| `descriptionCaption` | string \| null |  |  |
| `fieldAbsences` | object \| null |  | Detail fields the source did not publish, each marked missing_in_source. |
| `features` | — |  |  |
| `city` | — |  |  |
| `province` | — |  |  |
| `region` | — |  |  |
| `macrozone` | — |  |  |
| `microzone` | — |  |  |
| `postalCode` | string \| null |  |  |
| `latitude` | — |  |  |
| `longitude` | — |  |  |
| `visibility` | — |  |  |
| `isNew` | boolean \| null |  |  |
| `luxury` | boolean \| null |  |  |
| `isProjectLike` | boolean \| null |  |  |
| `propertiesCount` | — |  |  |
| `hasMultimedia` | boolean \| null |  |  |
| `createdAt` | — |  |  |
| `updatedAt` | — |  |  |
| `creationDate` | — |  |  |
| `lastModified` | — |  |  |
| `lastUpdate` | — |  |  |
| `state` | — |  |  |
| `availableState` | — |  |  |
| `partnership` | — |  |  |
| `searchUrl` | string \| null |  |  |
| `agency` | object \| null |  |  |
| `contactFlags` | object \| null |  |  |
| `images` | array \| null |  |  |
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
| `listingTitle` | string \| null |  |  |
| `listingUrl` | string \| null |  |  |
| `priceMin` | — |  |  |
| `priceMax` | — |  |  |
| `surfaceMin` | — |  |  |
| `surfaceMax` | — |  |  |
| `featuresCount` | — |  |  |
| `phonesCount` | — |  |  |
| `imagesCount` | — |  |  |
| `geoVisibilityType` | string \| null |  |  |
| `subProperties` | — |  |  |
| `shareUrl` | string \| null |  |  |
| `badge` | — |  |  |
| `analytics` | — |  |  |
| `soldTransactionDate` | — |  |  |
| `enabled` | boolean \| null |  |  |
| `isUnread` | boolean \| null |  |  |
| `infoCosts` | — |  |  |
| `mortgage` | — |  |  |
| `externalReferences` | — |  |  |
| `aiSettings` | — |  |  |
| `tracking` | — |  |  |
| `surfaceConstitution` | — |  |  |
| `mainData` | — |  |  |
| `featuresTags` | — |  |  |
| `changeType` | string \| null |  |  |
| `previousPrice` | number \| null |  |  |
| `priceDirection` | string \| null |  |  |
| `priceDropPercent` | number \| null |  |  |
| `originalPrice` | number \| null |  |  |
| `firstSeenAt` | string \| null |  |  |
| `isFirstCheck` | boolean \| null |  |  |
| `checkedAt` | string \| null |  |  |

## Sample preview

All 3 rows of the free sample, one column per line; personal contact columns removed and emails masked. [Full sample CSV](https://shop.opendata.best/samples/immobiliare-listings.csv)

| Column | Row 1 | Row 2 | Row 3 |
|---|---|---|---|
| `id` | 133825296 | 133477380 | 133628656 |
| `uuid` | 95dbe7f5-a38e-581c-a282-9fee51b25c2c | 37b76d9f-7078-5591-aa3f-debbbf17c766 | dbd24849-5a8c-50de-a896-78b71b9dfd86 |
| `url` | https://www.immobiliare.it/annunci/133825296/ | https://www.immobiliare.it/annunci/133477380/ | https://www.immobiliare.it/annunci/133628656/ |
| `source` | immobiliare | immobiliare | immobiliare |
| `sourceLayer` | wsapp_srp+ldp | wsapp_srp+ldp | wsapp_srp+ldp |
| `channel` | RENT | RENT | RENT |
| `title` | Appartamento | Attico - Mansarda | Appartamento |
| `typology` | Appartamento | Attico - Mansarda | Appartamento |
| `category` | case | case | case |
| `categoryGroup` | residential | residential | residential |
| `categoryName` | Residenziale | Residenziale | Residenziale |
| `priceAmount` | 1150 | 3500 | 1390 |
| `priceFormatted` | € 1.150/mese | € 3.500/mese | € 1.390/mese |
| `priceOnRequest` | false | false | false |
| `priceStartPrice` |  |  | 1490 |
| `priceDiscount` |  |  | 6.7 |
| `rooms` | 3 | 3 | 3 |
| `bathrooms` | 1 | 2 | 1 |
| `surface` | 95 | 120 | 72 |
| `floor` | 5 | 3 | 6 |
| `address` | {"street":"Via Fryderyk Chopin, 31","unit":null,"locality":"Milano","region":"L… | {"street":"Via Andrea Appiani, 7","unit":null,"locality":"Milano","region":"Lom… | {"street":"Via Mauro Macchi, 67","unit":null,"locality":"Milano","region":"Lomb… |
| `city` | Milano | Milano | Milano |
| `province` | Milano | Milano | Milano |
| `region` | Lombardia | Lombardia | Lombardia |
| `macrozone` | Ripamonti, Vigentino | Garibaldi, Moscova, Porta Nuova | Centrale, Repubblica |
| `microzone` | Vigentino - Fatima | Porta Nuova | Centrale |
| `postalCode` | 20141 | 20121 | 20124 |
| `latitude` | 45.4277 | 45.4769 | 45.487 |
| `longitude` | 9.2067 | 9.1938 | 9.2098 |
| `agency` | {"id":7687,"name":"Gabetti Franchising Milano - Ripamonti","type":"agency","pho… | {"id":36877,"name":"Classe Milano","type":"agency","phones":"(hidden in sample)… | {"id":182188,"name":"Welcome Home","type":"agency","phones":"(hidden in sample)… |
| `images` | ["https://pwm.im-cdn.it/image/2035472534/xxl.jpg","https://pwm.im-cdn.it/image/… | ["https://pwm.im-cdn.it/image/2029674700/xxl.jpg","https://pwm.im-cdn.it/image/… | ["https://pwm.im-cdn.it/image/2044981449/xxl.jpg","https://pwm.im-cdn.it/image/… |
| `isNew` |  |  |  |
| `luxury` | false | false | false |
| `createdAt` | 1792760358 | 1791821738 | 1792155246 |
| `creationDate` | 1792760358 | 1791821738 | 1792155246 |
| `updatedAt` | 1793988862 | 1793012592 | 1795532934 |
| `lastModified` | 1793988862 | 1793012592 | 1795532934 |
| `scrapedAt` | 2026-11-26T00:07:32.382132+00:00 | 2026-11-26T00:07:32.579024+00:00 | 2026-11-26T00:07:32.754083+00:00 |
| `geo` | {"lat":45.4277,"lng":9.2067} | {"lat":45.4769,"lng":9.1938} | {"lat":45.487,"lng":9.2098} |
| `org` | {"name":"Gabetti Franchising Milano - Ripamonti","id":7687} | {"name":"Classe Milano","id":36877} | {"name":"Welcome Home","id":182188} |
| `web` | {"website":null,"socials":[]} | {"website":null,"socials":[]} | {"website":null,"socials":[]} |
| `leadSource` | search | search | search |
| `leadReveal` | visible | visible | visible |
| `leadAbsences` | {"emails":"gated"} | {"emails":"gated"} | {"emails":"gated"} |
| `contactFlags` | {"bookVisitsEnabled":true,"priceProposalEnabled":true,"messageButtonEnabled":tr… | {"bookVisitsEnabled":true,"priceProposalEnabled":true,"messageButtonEnabled":tr… | {"bookVisitsEnabled":true,"priceProposalEnabled":true,"messageButtonEnabled":tr… |
| `description` | In VIA CHOPIN 31, all'interno di un contesto tranquillo e ben abitato con servi… | Situato in una delle zone più affascinanti di Milano, questo elegante appartame… | PROMO SENZA SPESE DI AGENZIA! Scopri questo splendido appartamento trilocale ar… |
| `reference` | AFFITTO CHOPIN 31 | Appiani 7 | EK-133628656 |
| `descriptionCaption` | 3 LOCALI ALL'ULTIMO PIANO - VIA CHOPIN, 31 | Appartamento mansardato in via Appiani | TRILOCALE ARREDATO - NOLO / CENTRALE |
| `condominiumExpenses` | € 350/mese | € 250/mese | € 200/mese |
| `deposit` | € 3.750 | € 10.500 | Non indicata |
| `pricePerSquareMeter` | 12 | 27 | 19 |
| `state` | Ottimo / Ristrutturato | Ottimo / Ristrutturato | Ottimo / Ristrutturato |
| `energyClass` | F | F | F |
| `epi` | 184.52 kWh/m² anno | ≥ 175 kWh/m² anno | ≥ 175 kWh/m² anno |
| `buildingYear` | 1960 | 1400 | 1900 |
| `condition` | Ottimo / Ristrutturato | Ottimo / Ristrutturato | Ottimo / Ristrutturato |
| `heating` | Centralizzato, a radiatori, alimentato a gas | Autonomo, a radiatori, alimentato a gas | Centralizzato, a radiatori, alimentato a gas |
| `airConditioning` | Autonomo, freddo | Autonomo, freddo/caldo | Autonomo, freddo |
| `availability` | libero | libero | libero |
| `bedrooms` | 2 | 2 | 2 |
| `floors` | 5 piani | 3 piani | 6 piani |
| `features` | [{"header":"Generali","rows":[{"icon":"typology_icon","value":"Appartamento \| I… | [{"header":"Generali","rows":[{"icon":"typology_icon","value":"Mansarda \| Inter… | [{"header":"Generali","rows":[{"icon":"typology_icon","value":"Appartamento \| I… |
| `fieldAbsences` | {} | {} | {} |
| `subProperties` |  |  |  |
| `shareUrl` | https://www.immobiliare.it/annunci/133825296/?utm_source=navigator-share&utm_me… | https://www.immobiliare.it/annunci/133477380/?utm_source=navigator-share&utm_me… | https://www.immobiliare.it/annunci/133628656/?utm_source=navigator-share&utm_me… |
| `badge` | {"visibility":{"key":"isSky","label":"Sky","opt":[{"label":"bgColor","value":"#… | {"visibility":{"key":"isSky","label":"Sky","opt":[{"label":"bgColor","value":"#… | {"visibility":{"key":"isSky","label":"Sky","opt":[{"label":"bgColor","value":"#… |
| `analytics` | {"price":"1150","priceRange":"1.001 - 1.500 &euro;","country":"Italia","region"… | {"price":"3500","priceRange":"oltre 2.000 &euro;","country":"Italia","region":"… | {"price":"1390","priceRange":"1.001 - 1.500 &euro;","country":"Italia","region"… |
| `soldTransactionDate` |  |  |  |
| `enabled` | true | true | true |
| `isUnread` | false | false | false |
| `infoCosts` | [{"key":"price","value":"€ 1.150/mese","label":"Prezzo","icon":"icon_price"},{"… | [{"key":"price","value":"€ 3.500/mese","label":"Prezzo","icon":"icon_price"},{"… | [{"key":"price","value":"€ 1.390/mese","label":"Prezzo","icon":"icon_price"},{"… |
| `mortgage` |  |  |  |
| `externalReferences` |  |  |  |
| `aiSettings` | {"voiceAiContactEnabled":false} | {"voiceAiContactEnabled":false} | {"voiceAiContactEnabled":false} |
| `tracking` | {"pixelUrls":["https://android-imm-v4.ws-app.com/b2c/v2/properties/133825296/tr… | {"pixelUrls":["https://android-imm-v4.ws-app.com/b2c/v2/properties/133477380/tr… | {"pixelUrls":["https://android-imm-v4.ws-app.com/b2c/v2/properties/133628656/tr… |
| `surfaceConstitution` | {"totals":[{"value":"95,0 m²","label":"Totale superficie principale"}],"details… | {"totals":[{"value":"120,0 m²","label":"Totale superficie principale"},{"value"… | {"totals":[{"value":"72,0 m²","label":"Totale superficie principale"}],"details… |
| `mainData` | [{"header":"Generali","rows":[{"icon":"typology_icon","value":"Appartamento \| I… | [{"header":"Generali","rows":[{"icon":"typology_icon","value":"Mansarda \| Inter… | [{"header":"Generali","rows":[{"icon":"typology_icon","value":"Appartamento \| I… |
| `featuresTags` | ["Cancello elettrico","Esposizione doppia","Fibra ottica","Impianto tv centrali… | ["Cancello elettrico","Esposizione interna","Fibra ottica","Impianto tv central… | ["Armadio a muro","Esposizione interna","Fibra ottica","Impianto tv centralizza… |
| `geoVisibilityType` | exact_location | exact_location | exact_location |
| `addressCheck` | {"status":"ok","precision":"postal","countryCode":"IT","distanceKm":1.5,"refere… | {"status":"ok","precision":"address","countryCode":"IT","distanceKm":0,"referen… | {"status":"ok","precision":"address","countryCode":"IT","distanceKm":0.01,"refe… |

Public advertiser names and phones can appear, including private sellers; the sample hides them, and emails are not collected.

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
Use the OpenData MCP server to collect Immobiliare.it Listings data. Request: Italian town or city: Milano; For sale or for rent: For rent. Return up to 20 rows (one row per entity) as a table with these columns: id, uuid, url, source, sourceLayer, channel, title, typology, category, categoryGroup. Tell me how many rows were delivered and what they cost before showing them.
```

**Prompt to analyse the CSV**

```text
I attached a CSV export of Immobiliare.it Listings (80 columns, one row per entity). Compare monthly rents for homes with similar floor areas. Filter by energy rating to compare similarly rated homes. Count listings by agency to compare the homes each agency offers. Use only the values in the file and point out empty columns instead of guessing. Note: Public advertiser names and phones can appear, including private sellers; the sample hides them, and emails are not collected.
```

## n8n, Clay and Make

All three run `lentic_clockss/immobiliare-property-scraper` with your Apify token; cap spending with `maxTotalChargeUsd`.

**Apify API**

```bash
curl -X POST "https://api.apify.com/v2/acts/lentic_clockss~immobiliare-property-scraper/run-sync-get-dataset-items?maxTotalChargeUsd=1" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"location": "milano", "channel": "BUY", "propertyTypes": ["uffici", "negozi"], "maxItems": 3}'
```

**n8n**: Apify node ([integration docs](https://docs.apify.com/platform/integrations/n8n)) → *Run an Actor and get dataset* → Actor `lentic_clockss/immobiliare-property-scraper` → paste the example input. Or the [n8n-nodes-opendata-actors](https://github.com/kaneliu120/n8n-nodes-opendata-actors) community node with *Max Total Charge (USD)* (`maxTotalChargeUsd`, default $1).

**Clay**: *Run Apify Actor* ([Clay × Apify](https://www.clay.com/integrations/data-provider/apify)); replace the `{{…}}` placeholder with a column reference.

```json
{
  "actorId": "lentic_clockss/immobiliare-property-scraper",
  "input": {
    "location": "milano",
    "channel": "BUY",
    "propertyTypes": [
      "uffici",
      "negozi"
    ],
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

### How much does it cost to scrape Immobiliare.it?

The Actor uses pay-per-event pricing. The start event costs $0.005 per GB of run memory, with at least one event. At the default **256 MB**, the start charge is **$0.005**. Platform usage is included in these prices. The default run timeout is 900 seconds.

| Apify plan | Start at 256 MB | Price per row | Price per 1,000 rows |
| --- | --- | --- | --- |
| Free | $0.005 | $0.003 | $3.00 |
| Starter | $0.005 | $0.0027 | $2.70 |
| Scale | $0.005 | $0.0024 | $2.40 |
| Business | $0.005 | $0.0021 | $2.10 |
| Platinum | $0.005 | $0.0021 | $2.10 |
| Diamond | $0.005 | $0.0021 | $2.10 |

`maxItems` applies to each URL or selected category: default 70, maximum 500. Larger requests are collected in parts. Every delivered row (listing, unit or agency) is one billed item. Availability, filters, monitoring and duplicate removal can reduce the rows delivered.

Free Apify plan users are limited to 200 rows per run and 10 runs of this Actor. These are publisher-set limits. The whole run is also limited by **Maximum cost per run** (`maxTotalChargeUsd` in the API).

Example: two categories delivering 3 rows each produce 6 billed rows. On the Free plan at 256 MB, the price is `6 × $0.003 + $0.005 = $0.023`.

- The Apify Free plan includes **$5.00** in monthly usage credit (about **1,666 rows** at `$0.003` per row across Free-plan runs capped at 200 rows per run).

### Limitations

- Each order covers one town or city, not a whole province or region; English names such as Milan, Rome and Florence also work.
- Commercial shops and offices, emails, private broker records and viewing arrangements are excluded; no account is needed.
- Energy class and price on request are not form filters, but you can filter them in the file.
- You can request 1 to 100,000 rows, with 200, 1,000 and 5,000 as presets; fewer arrive if fewer homes match.

- Italy only; auction and overseas categories are not supported.
- Optional `wsapp` search selection supports `case`, not commercial categories or residential subtypes.
- Contacts, exact street numbers, energy ratings and images vary by listing. Email extraction and agency social profiles are not provided.
- Image, phone and feature lists are capped at 50 entries.
- Asking prices are not completed-sale prices; the Actor does not provide valuations or a historical archive.
- A plain (not graceful) abort stops the run immediately and delivers nothing.

## FAQ

**What information is in the Immobiliare.it listings file?**

Each row describes one home, with its type, location, size, photos and link. You can compare prices in euros, monthly costs and deposits if published, and see when a price is available on request. Room counts, energy ratings and building details help you compare homes. Public advertiser names and phones can appear, including private sellers, but emails are not collected. The sample on this page shows the exact column names.

**How do I order Immobiliare.it listings for Rome or Milan?**

Enter one Italian town or city, for example Milano, Roma or Bologna; English names such as Rome, Milan or Florence also work, but provinces and regions are not searched as a whole. Choose For sale or For rent and, if you like, a Property type such as Apartments (appartamenti) and an Order by Price, Date updated or Floor area, then set the number of rows. Energy class and price on request are not order options; these details appear in the file, so you can filter afterwards.

**Are commercial shops and offices included in Immobiliare.it data?**

No: the scope is residential property such as apartments and houses across Italy; shops and offices are not part of this product. Broker CRM data is not included. You can request any whole number of rows from 1 to 100,000, with presets of 200, 1,000 and 5,000, and receive fewer if fewer listings match.

**Can I find Milan rentals with a published energy class on Immobiliare.it?**

Yes. Order Milan with the rent channel and the number of rows, then keep the rows that have an energy rating if you only want rated homes. Each row holds the displayed price, room count, floor area and energy rating, so you can compare monthly rents by size and energy rating in one sheet. Rome homes for sale are ordered the same way.

**When is an Immobiliare.it order delivered?**

Immobiliare.it listings for your city are collected after payment. Most orders arrive within 24–48 hours of paying and all within 72 hours, as a CSV you download from the order page. If fewer residential listings match than the rows you paid for, the amount for the missing rows goes to your account balance automatically; without an account it is kept with the order until you sign in.

**Is it legal to scrape Immobiliare.it?**

Public availability is not blanket permission for every use. You are responsible for the site's terms and applicable data-protection law. Processing personal data requires a lawful basis; seek legal advice when needed.

**Why did my run end as ABORTED?**

A run that reaches its timeout ends SUCCEEDED with partial results. ABORTED means someone aborted it; use Abort gracefully to keep collected rows and get a cursor.

**How many results can I get?**

Set maxItems from 1 to 500 per URL or category. Inventory, duplicate removal, the run's spending cap and free-plan limits can reduce delivery.

**Why are some fields empty?**

Not every listing publishes all details; fieldAbsences names the ones the source left out. scrapeDetails=true tries each listing page for more; an unreadable page keeps its search-results row.

**What if a listing page cannot be read?**

The run warns in RUN_SUMMARY and delivers no row for it. If nothing else was delivered, the run ends TARGET_BLOCKED with no rows charged.

**Why do `leadAbsences` reasons look different from earlier runs?**

From November 2026 the reasons are English codes instead of Chinese-language labels: not_on_list_page , gated , not_on_site , not_collected (\u2026) and not_verified (\u2026) . For person and web , filter on the code before the note in brackets. Listing-page rows say gated for emails because the page offers only a contact form.

**Why did my free-plan run stop after 10 runs?**

The publisher limits Free-plan accounts to 10 runs of this Actor. A paid Apify plan removes that run-count restriction, not row charges or your spending cap.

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
