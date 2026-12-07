# US Building Permits & Licenses | Cost, Contractor & Status

**美国建筑许可与执照｜工程金额、承包商与状态**

Local business / 本地商家 · Source: data.gov · Full web page: [https://kaneliu120.github.io/datasets/us-permits-licenses/](https://kaneliu120.github.io/datasets/us-permits-licenses/)

New building permits and business licenses from official US open-data portals for the ZIP codes, city or states you choose, in one CSV with the same columns for every source.

| | |
|---|---|
| Coverage | US building permits, contractor and business licenses from 53 official US open-data sources by ZIP code, city or state, one row per entity. |
| Collection modes | Search by place, Read chosen sources |
| Row contract | 1 row = 1 entity. Each row is one official US permit or license for your US ZIP codes, US city and state or US states. |
| Output fields | 67 documented; free sample has 15 columns |
| Order size | 1–7,000 rows per shop order (default 200) |

## Where to get it

| Channel | Link |
|---|---|
| OpenData Shop | [Order as CSV or Excel (English product page)](https://shop.opendata.best/products/us-permits-licenses) |
| OpenData Shop | [中文商品页](https://shop.opendata.best/products/us-permits-licenses?lang=zh) |
| Free sample | [Online sample preview](https://shop.opendata.best/samples/us-permits-licenses) |
| Free sample | [Download the sample CSV (no login)](https://shop.opendata.best/samples/us-permits-licenses.csv) |
| Claude | [Connect Claude to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-claude) |
| Gemini | [Connect Gemini CLI to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-gemini) |
| MCP gateway | [OpenAPI description of this source's MCP tool](https://ai.opendata.best/s/us-permits-licenses/openapi.json) |
| Apify Store | [Apify Actor us-permits-licenses-scraper](https://apify.com/lentic_clockss/us-permits-licenses-scraper) |
| x402 (USDC on Base) | [OpenAPI description, pay per row without an account](https://x402.opendata.best/s/us-permits-licenses/openapi.json) |
| RapidAPI | [RapidAPI listing (Local and Home Services Data team)](https://rapidapi.com/opendata-best-local-and-home-services-data/api/us-building-permits-and-licenses-data) |
| APIHub.io gateway | [OpenAPI 3.0 description of the APIHub.io gateway](https://ah-permits.opendata.best/s/us-permits-licenses/openapi.json) |
| n8n | [n8n-nodes-opendata-actors (OpenData Catalog node, source us-permits-licenses)](https://www.npmjs.com/package/n8n-nodes-opendata-actors) |
| n8n | [Dedicated n8n node package for this source](https://www.npmjs.com/package/n8n-nodes-us-permits-licenses) |
| Wiki | [Encyclopedia article for this Actor / Worker](https://kaneliu120.github.io/wiki/actors/us-permits-licenses/) |
| Wiki | [Directory of all public Apify Actors and Workers](https://kaneliu120.github.io/wiki/apify-actors/) |
| Hugging Face | [Sample CSV on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/samples/us-permits-licenses.csv) |
| Hugging Face | [Product documentation on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/products/us-permits-licenses.md) |
| Web page | [https://kaneliu120.github.io/datasets/us-permits-licenses/](https://kaneliu120.github.io/datasets/us-permits-licenses/) |

MCP endpoint for this source: `https://ai.opendata.best/s/us-permits-licenses/mcp` · all sources: `https://ai.opendata.best/mcp` (MCP clients only).

x402 pay-per-call endpoint: `https://x402.opendata.best/s/us-permits-licenses/v1/search` (402 quote, USDC on Base).

## Overview

You get a file with one row per official US permit or license, read from government open-data pages. Records arrive newest first within each source.

You can compare record numbers, types, dates and status. Permit details describe the work, stated job value, contractor and applicant. License details identify the holder and business name. Owners, addresses and map positions help you locate records. Public phones, emails and source links let you review the published information. Missing details stay empty.

Coverage includes 53 city, county and state sources across 16 states, including Austin, Chicago, Los Angeles, New York City, San Francisco and Seattle, plus statewide lists in Colorado, New York, Oregon, Texas and Washington.

### What the file contains

- **Record type and status.** You can identify permits and licenses by their record numbers, types, dates and current status.
- **Work and business details.** Permit rows describe work, stated job value, contractors and applicants, while license rows identify holders and business names.
- **Locations and contacts.** You get owners, addresses and map positions, with phone numbers and emails only when the government publishes them.
- **Official source links.** You get the publishing source’s name and page link to review the official record, with unpublished details left empty.

### What does US Building Permits & Business Licenses Scraper do?

The scraper reads permit and license records that US cities, counties and states publish on official open-data portals, in one row format. Give a place or a source; it finds every covered source, reads the newest records first and merges them by date. A ZIP code in Austin returns Austin building permits next to Texas alcohol and sales tax licenses.

- **ZIP codes** (`zipCodes`): city and county sources that cover the ZIP code, plus statewide sources filtered to it.
- **Cities** (`cities`): the city's own sources, county sources that cover it, and statewide sources filtered to it.
- **States** (`states`): every source in the state. Add `recordTypes` to narrow it.
- **Sources** (`sources`): without a place, each picked source is one input and returns its newest records; with a place, only those sources are searched.
- **Professional licenses** (real estate agents, notaries, CPAs and similar) are left out unless you select `professional_license` in `recordTypes` or pick one of those sources.

#### Covered places

| State | Places and record types |
| --- | --- |
| AZ | Mesa: building permits |
| CA | Los Angeles: building, electrical and mechanical permits, certificates of occupancy. San Francisco, Marin County: building permits |
| CO | Statewide: liquor, professional, real estate and appraiser licenses |
| DE | Statewide: business and professional licenses |
| HI | Honolulu: building permits 2005 to June 2025 (historical, only when picked in `sources`) |
| IL | Chicago: building permits, business licenses |
| LA | New Orleans: building permits, business licenses. East Baton Rouge Parish: building permits |
| MA | Cambridge: new construction, addition and alteration permits |
| MD | Montgomery County: building and electrical permits, alcohol and home builder licenses. Prince George's County: permits |
| MO | Statewide: alcohol licenses |
| NJ | Statewide: construction permits, by town |
| NY | New York City: building and electrical permits (legacy permits only when picked in `sources`). Statewide: contractor registry, liquor licenses and applications, DMV facilities, elevator and mold contractors, real estate, appraiser, barber and notary licenses |
| OH | Cincinnati: building permits |
| OR | Statewide: contractor, liquor and cannabis licenses |
| TX | Austin: building permits. Statewide: alcohol licenses, sales tax permits, insurance agent licenses |
| WA | Seattle: building permits, business licenses. Statewide: contractor and CPA licenses |

### What data can you extract from US permit and license records?

Every row has `rowType` (`permit` or `license`), `recordType`, a unique `id` and its `source`.

| Field | Description | Example |
| --- | --- | --- |
| `recordType` | Kind of record | `building_permit` |
| `sourceName` | Readable source name | `Austin, TX building permits` |
| `jurisdiction` | Level, state and place of the issuing government | `{"state": "TX", "place": "Austin"}` |
| `permitId` | Permit number | `2026-130347 EP` |
| `permitType` | Kind of work, such as `roofing`, `hvac`, `solar` or `new_construction` | `electrical` |
| `permitTypeRaw` | Permit type in the source's words | `Electrical Permit` |
| `description` | Work description | `Replace main panel` |
| `status` | Permits: `issued`, `pending`, `expired`, `revoked`, `completed`, `cancelled`. Licenses: `active`, `inactive`, `suspended`, `expired`, `pending` | `issued` |
| `statusRaw` | Status in the source's words | `Active` |
| `estimatedCost` | Job value in US dollars | `15000` |
| `issueDate` | Issue date | `2026-10-25` |
| `expiryDate` | Expiry date | `2027-04-23` |
| `recordDate` | Date used for sorting and date filters | `2026-10-25` |
| `contractor` | Contractor name, license, phone, trade and address | `{"name": "Example Electric LLC"}` |
| `owner` | Owner or licensee | `{"name": "Jane Doe"}` |
| `contacts` | Other people and firms on the record, with role | `[{"type": "GENERAL CONTRACTOR"}]` |
| `licenseId` | License number | `200212427` |
| `licenseType` | License type in the source's words | `Retail Liquor Store (city)` |
| `holderName` | Name the license is issued to | `Example Foods LLC` |
| `dbaName` | Trade name | `Example Cafe` |
| `businessIds` | Other identifiers with their type | `[{"type": "TABC master file id"}]` |
| `specialties` | Trades or activities the license covers | `["Retail Sales"]` |
| `bond` | Surety bond company and amount | `{"amount": 25000}` |
| `insurance` | Insurer, amount and expiry | `{"amount": 1000000}` |
| `address` | `street`, `locality`, `county`, `region`, `postalCode`, `full` | `{"postalCode": "78727"}` |
| `geo` | Coordinates from the source | `{"lat": 30.42, "lng": -97.73}` |
| `phones` | Phone numbers in international format | `["+15125550100"]` |
| `matchedBy` | Which input found the row | `{"input": "zipCodes"}` |
| `addressCheck` | Address compared with a national address register | `{"status": "ok"}` |
| `geoFill` | Values missing in the source that the check found, with their origin | `{"postalCode": {"value": "60641"}}` |
| `sourceDataset` | Portal, dataset ID, record link, last update and data license | `{"domain": "data.austintexas.gov"}` |
| `leadAbsences`, `quality` | Why fields are empty | `{"emails": "not_collected (…)"}` |

`addressCheck.status` is `ok`, `conflict`, `unverifiable` or `unavailable`. The check never changes `address`; what it finds for empty fields goes to `geoFill`, so published values and added values stay apart.

### How to scrape US building permits and business licenses

1. Open US Building Permits & Business Licenses Scraper in Apify Console.
2. Fill one target field, for example `zipCodes` with `78701`. Leave everything else as it is.
3. Set `maxResults` to a small number such as 5 for your first run.
4. Click **Start** and wait for the run to finish.
5. Download the results as JSON, CSV, Excel or another format, or read them through the API.

An empty input starts an example run for ZIP code `78701`, limited to 5 rows. An input with filters but no place, such as only a `keyword`, stops with `INVALID_INPUT`.

#### Search by place

Fill `zipCodes`, `cities` (`City, ST`, such as `Seattle, WA`) or `states` (such as `NY`). A city without its state code is rejected.

#### Read chosen sources

Pick sources in `sources` and leave the place fields empty, for example the two historical sources and Oregon cannabis licenses, which have no ZIP code or city.

### What you can do with it

- Sort by record date to see the newest records first.
- Filter by kind of work to compare roofing or solar permits.
- Sort by stated job value to find the largest projects.

### Why use this US permits and licenses scraper?

- **One format for 53 sources.** A permit from Chicago and one from Seattle have the same fields, status words and permit types.
- **Partial results are kept.** A run that reaches its timeout delivers the rows collected so far and gives you a cursor to continue.
- **Clear errors.** A failed input names the field and the fix; an empty result says why it is empty.
- **No made-up data.** A field the source does not show stays empty, and `leadAbsences` says why.
- **Traceable rows.** Each row links to the source record and names its data license.
- **No setup.** You do not need proxies, a portal account or an API key.

## 中文说明

每条是一份与你填写的“美国邮编”“美国城市和州”或“美国州”匹配的美国官方许可或执照。选择“记录类型”，可加选“工程类别（仅限许可）”，比较项目、持证人及其地点。

你会得到一份文件，每条对应一份美国官方许可或执照，内容来自政府开放数据页面。各来源的记录均按最新在前排列。

你可以比较记录编号、类型、日期和状态。许可详情说明工程、申报工程价值、承包商和申请人；执照详情说明持证人和商家名称。业主、地址和地图位置便于定位记录，公开电话、邮箱和来源链接便于查看发布的信息。缺少的详情保持为空。

覆盖 16 个州的 53 个市、县和州级来源，包括 Austin、Chicago、Los Angeles、New York City、San Francisco 和 Seattle，以及 Colorado、New York、Oregon、Texas 和 Washington 的全州名单。

- **记录类型与状态**：你可以通过记录编号、类型、日期和当前状态识别许可及执照。
- **工程与商家详情**：许可记录说明工程、申报工程价值、承包商和申请人，执照记录则说明持证人和商家名称。
- **地点与联系方式**：你会得到业主、地址和地图位置，电话和邮箱仅在政府公开发布时提供。
- **官方来源链接**：你会得到发布来源名称和页面链接，便于查看官方记录，未公开的详情保持为空。

**用法**

- 按记录日期排序，先查看最新记录。
- 按工程类别筛选，比较屋顶或光伏许可。
- 按申报工程价值排序，找出规模最大的项目。

**限制**

- 覆盖 16 个州的 53 个官方来源；来源范围之外的地点不返回记录，不含公司注册。
- 每个订单填写一个城市，或每行一个列出邮编或州。
- 专业执照需在“记录类型”中选择；“工程类别（仅限许可）”会跳过执照和不提供工程类别详情的来源。
- 每个订单可选 1 至 7,000 条；记录可能列出作为业主、申请人或持证人的自然人，联系方式仅在官方公开发布时提供。

## Input parameters

All 17 parameters of the Apify Actor `lentic_clockss/us-permits-licenses-scraper` (from its input schema).

| Parameter | Title | Type | Default / allowed | What it does |
|---|---|---|---|---|
| `zipCodes` | ZIP codes | array | — | US ZIP codes, for example 78701. Each ZIP code is one input. Only places covered by the sources return rows; the README lists them. |
| `cities` | Cities | array | — | Cities written as City, ST, for example Austin, TX or New Orleans, LA. Each city is one input. |
| `states` | States | array | — | Two-letter state codes such as NY or TX. Each state is one input and reads every source in that state (city, county and statewide), so add Record types to narrow it. |
| `sources` | Sources | array | — | Without a place, each source you pick is one input and returns its newest records. With a place, only these sources are searched there. The two historical sources are read only when picked here. |
| `recordTypes` | Record types | array | — | Kinds of records to return. Empty means all kinds except professional licenses, which are returned only when selected here or when you pick a professional license source. |
| `keyword` | Keyword | string | — | Words to find anywhere in the record, for example solar or restaurant. Keyword searches are slower on large sources; add a date range to keep them fast. |
| `dateFrom` | Records from | string | — | Only records dated on or after this day: a date (YYYY-MM-DD) or a window such as 30 days, counted back from today. Permits use the issue date; licenses use the date each source keeps. Sources without a record date are skipped when a date is set. |
| `dateTo` | Records until | string | — | Only records dated on or before this day: a date (YYYY-MM-DD) or a window such as 7 days, counted back from today. |
| `permitTypes` | Permit types | array | — | Kinds of work, for permits only. Each permit gets one kind from its source's own wording. |
| `permitStatuses` | Permit statuses | array | — | Permit statuses to keep, for permits only. |
| `minEstimatedCost` | Minimum estimated cost (USD) | integer | 0–… | Only permits with a stated job value of at least this many US dollars. Permits without a job value are left out when this is set. |
| `maxEstimatedCost` | Maximum estimated cost (USD) | integer | 0–… | Only permits with a stated job value of at most this many US dollars. |
| `licenseStatuses` | License statuses | array | — | License statuses to keep, for licenses only. |
| `sortBy` | Sort order | string | default `"newest"`; one of `newest`, `oldest` | Newest records first or oldest first, by record date. Records of sources without a record date come after the dated ones. |
| `maxResults` | Max results per input | integer | 1–1000 | The most rows for each input: each ZIP code, city or state, or each source when no place is given. Leave empty for 70; larger numbers are collected in parts of 70. You pay only for rows delivered. |
| `includeRawFields` | Include the source record | boolean | default `false` | Add the record exactly as the source published it, under raw (up to 64 KiB per row). |
| `cursor` | Continue from cursor | string | — | Continue a run that stopped at its time limit or was aborted gracefully: paste RUN_SUMMARY.nextCursor from that run and keep the rest of the input the same. A cursor works once and is valid for 6 hours. Usually leave empty. |

### Example input

**Example input**

```json
{
  "zipCodes": [
    "78701",
    "78702"
  ],
  "recordTypes": [
    "building_permit"
  ],
  "dateFrom": "30 days",
  "maxResults": 10
}
```

**Example input**

```json
{
  "cities": [
    "Seattle, WA"
  ],
  "permitTypes": [
    "solar",
    "roofing"
  ],
  "minEstimatedCost": 10000,
  "maxResults": 5
}
```

**Example input**

```json
{
  "states": [
    "NY"
  ],
  "recordTypes": [
    "alcohol_license"
  ],
  "maxResults": 5
}
```

## Output fields

| Field | Type | Title | Description |
|---|---|---|---|
| `rowType` | string |  | permit or license. |
| `recordType` | string |  | Kind of record, for example building_permit, electrical_permit, business_license or alcohol_license. |
| `id` | string |  | Stable row ID: the source key, the record number and, when the source repeats a number, a short suffix. |
| `source` | string |  | Source key, the same value as in the Sources input. |
| `sourceName` | string \| null |  | Readable name of the source. |
| `jurisdiction` | object \| null |  | Who keeps the records: level (city, county, parish or state), state and place. |
| `datasetStatus` | string \| null |  | live (updated by the publisher), frozen (no longer updated) or historical (an older system). |
| `status` | string \| null |  | Status in a common vocabulary: permits issued, pending, expired, revoked, completed or cancelled; licenses active, inactive, suspended, expired or pending. |
| `statusRaw` | string \| null |  | Status exactly as the source writes it. |
| `recordDate` | string \| null |  | The date used for sorting and date filters (YYYY-MM-DD). |
| `recordDateKind` | string \| null |  | What recordDate means for this source, for example issue, effective or application. |
| `permitId` | string \| null |  | Permit number as the source writes it. |
| `permitType` | string \| null |  | Kind of work in a common vocabulary: roofing, hvac, electrical, plumbing, solar, new_construction, renovation, demolition, mechanical, fire_protection or other. |
| `permitTypeRaw` | string \| null |  | Permit type as the source writes it. |
| `permitSubtype` | string \| null |  |  |
| `workClass` | string \| null |  |  |
| `description` | string \| null |  | Work description of the permit. |
| `estimatedCost` | number \| null |  | Stated job value in US dollars, when the source gives one. |
| `currency` | string \| null |  |  |
| `issueDate` | string \| null |  |  |
| `applicationDate` | string \| null |  |  |
| `expiryDate` | string \| null |  |  |
| `statusDate` | string \| null |  |  |
| `finalDate` | string \| null |  |  |
| `housingUnits` | number \| null |  |  |
| `parcelNumber` | string \| null |  |  |
| `contractor` | object \| null |  | Contractor on the permit: name, license, phone, email, trade and address as the source gives them. |
| `owner` | object \| null |  | Property owner (permits) or license owner, when the source names one. |
| `applicant` | object \| null |  | Applicant on the permit, when the source names one. |
| `contacts` | array \| null |  | Further people or companies listed on the permit, each with a type. |
| `licenseId` | string \| null |  | License or permit number as the source writes it. |
| `licenseType` | string \| null |  | License type as the source writes it. |
| `licenseSubtype` | string \| null |  |  |
| `specialties` | array \| null |  | Trades, endorsements or business activities listed on the license. |
| `effectiveDate` | string \| null |  |  |
| `originalIssueDate` | string \| null |  |  |
| `renewalDate` | string \| null |  |  |
| `businessStartDate` | string \| null |  |  |
| `holderName` | string \| null |  | Name of the license holder: legal name, else trade name, person or firm. |
| `legalName` | string \| null |  |  |
| `dbaName` | string \| null |  | Trade name (doing business as). |
| `firmName` | string \| null |  |  |
| `businessIds` | array \| null |  | Business numbers the source gives, each with its type, for example a state taxpayer number. |
| `naicsCode` | string \| null |  |  |
| `businessDescription` | string \| null |  |  |
| `bond` | object \| null |  |  |
| `insurance` | object \| null |  |  |
| `disciplinary` | string \| null |  | Disciplinary or debarment note, when the source has one. |
| `address` | object \| null |  | Address as the source gives it: street (with the house number), unit, locality, county, region, postalCode, country, full and kind (site, business, mailing or firm). |
| `geo` | object \| null |  | Coordinates (lat, lng) as the source gives them. |
| `locationPrecision` | string \| null |  | How exactly the source places the record: address, municipality (town only), city (city only) or none. |
| `matchedBy` | object \| null |  | Which input found the row and how: input field, its value, and the method (ZIP column, city column, town, coordinates, state or source). |
| `phones` | array \| null |  |  |
| `emails` | array \| null |  |  |
| `web` | array \| null |  |  |
| `person` | object \| null |  |  |
| `org` | object \| null |  |  |
| `leadSource` | string \| null |  |  |
| `leadReveal` | string \| null |  |  |
| `leadAbsences` | object \| null |  |  |
| `addressCheck` | object \| null |  | Reference check of the address against a national address index: status (ok, conflict, unverifiable or unavailable), precision, suggested values with their origin, and the matched reference. It never changes the address fields. |
| `geoFill` | object \| null |  | Values the source leaves empty that the address check found, each as {value, from}. The address fields themselves keep the source's values. |
| `sourceUrl` | string \| null |  | Page of the record on the publisher's own site, when it has one. |
| `sourceDataset` | object \| null |  | The public dataset the row comes from: domain, datasetId, recordApiUrl, truthLastModified and license. |
| `collectedAt` | string \| null |  | When the row was collected (UTC). |
| `raw` | object \| null |  | The record exactly as the source published it, only with Include the source record. |
| `quality` | object \| null |  | Fields left empty and why: missingFields (field and reason) and evidence. |

## Sample preview

All 2 rows of the free sample, one column per line; personal contact columns removed and emails masked. [Full sample CSV](https://shop.opendata.best/samples/us-permits-licenses.csv)

| Column | Row 1 | Row 2 |
|---|---|---|
| `rowType` | permit | license |
| `recordType` | building_permit | alcohol_license |
| `recordDate` | 2026-10-25 | 2026-10-02 |
| `status` | issued | active |
| `permitId` | EXAMPLE-2026-0001 EP |  |
| `permitType` | electrical |  |
| `description` | Replace main panel |  |
| `estimatedCost` | 15000 |  |
| `contractor` | Example Electric LLC, +1 512-555-0100 |  |
| `licenseId` |  | EXAMPLE-LIC-0002 |
| `licenseType` |  | Retail Liquor Store |
| `holderName` |  | Example Foods LLC |
| `address` | 100 Example Dr, Austin, TX 78727 | 200 Sample Ave, Austin, TX 78701 |
| `sourceName` | Austin, TX building permits | Texas alcohol licenses |
| `sourceUrl` | https://permits.example/austin/EXAMPLE-2026-0001 | https://licenses.example/tx/EXAMPLE-LIC-0002 |

Permit and license rows each use the same columns across covered sources; details the publisher leaves out stay empty.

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
Use the OpenData MCP server to collect US Building Permits & Licenses data. Request: US ZIP codes: 78704; Record types: Building permits; Kinds of work (permits only): Roofing, Solar. Return up to 20 rows (one row per entity) as a table with these columns: recordDate, status, permitId, permitType, description, estimatedCost, contractor, licenseId, licenseType, holderName. Tell me how many rows were delivered and what they cost before showing them.
```

**Prompt to analyse the CSV**

```text
I attached a CSV export of US Building Permits & Licenses (15 columns, one row per entity). Sort by record date to see the newest records first. Filter by kind of work to compare roofing or solar permits. Sort by stated job value to find the largest projects. Use only the values in the file and point out empty columns instead of guessing. Note: Permit and license rows each use the same columns across covered sources; details the publisher leaves out stay empty.
```

## n8n, Clay and Make

All three run `lentic_clockss/us-permits-licenses-scraper` with your Apify token; cap spending with `maxTotalChargeUsd`.

**Apify API**

```bash
curl -X POST "https://api.apify.com/v2/acts/lentic_clockss~us-permits-licenses-scraper/run-sync-get-dataset-items?maxTotalChargeUsd=1" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"zipCodes": ["78701", "78702"], "recordTypes": ["building_permit"], "dateFrom": "30 days", "maxResults": 10}'
```

**n8n**: Apify node ([integration docs](https://docs.apify.com/platform/integrations/n8n)) → *Run an Actor and get dataset* → Actor `lentic_clockss/us-permits-licenses-scraper` → paste the example input. Or the [n8n-nodes-opendata-actors](https://github.com/kaneliu120/n8n-nodes-opendata-actors) community node with *Max Total Charge (USD)* (`maxTotalChargeUsd`, default $1).

**Clay**: *Run Apify Actor* ([Clay × Apify](https://www.clay.com/integrations/data-provider/apify)); replace the `{{…}}` placeholder with a column reference.

```json
{
  "actorId": "lentic_clockss/us-permits-licenses-scraper",
  "input": {
    "zipCodes": [
      "{{ZIP codes}}"
    ],
    "recordTypes": [
      "building_permit"
    ],
    "dateFrom": "30 days",
    "maxResults": 10
  }
}
```

**Make**: Apify *Run an Actor* ([integration docs](https://docs.apify.com/platform/integrations/make)) with *Run synchronously* → *Get Dataset Items* (`defaultDatasetId`) → Google Sheets / CRM.

## Pricing, billing and limits

- One delivered row = one billable unit on every channel. A confirmed empty result, an input error, a source failure or a timeout creates no billable rows.
- OpenData Shop: first 1,000 rows $5.00 per 1,000, additional rows $3.00 per 1,000, $1.00 minimum. Missing rows are credited to your account balance automatically ([refund policy](https://shop.opendata.best/pages/refund)).
- Apify: $0.002 per delivered row (Free plan) plus a $0.005 start event per GB of memory.
- MCP gateway: $0.005 per delivered row (prepaid OpenData balance).
- x402: $0.002 per delivered row in USDC on Base.

### How much does it cost to scrape US building permits and business licenses?

The Actor uses pay-per-event pricing. Platform usage is included in these prices.

| Apify plan | Price per row | Price per 1,000 rows |
| --- | --- | --- |
| Free | $0.002 | $2.00 |
| Starter | $0.0018 | $1.80 |
| Scale | $0.0016 | $1.60 |
| Business | $0.0014 | $1.40 |
| Platinum | $0.0014 | $1.40 |
| Diamond | $0.0014 | $1.40 |

- `maxResults` defaults to 70; bigger numbers are collected in parts of 70.
- Free-plan use is capped at 10 runs of this Actor, each stopping at 200 rows.
- The run never costs more than the **Maximum cost per run** you set in the run options (`maxTotalChargeUsd` in the API).
- The Apify Free plan includes **$5.00** in monthly usage credit, about **2,499 rows** at `$0.002` per row.

Example: 2 ZIP codes × 50 rows = 100 rows → 100 × $0.002 + $0.005 = $0.205 on the Free plan.

### Limitations

- Coverage is 53 official sources across 16 states; places outside these sources return no rows, and company registrations are excluded.
- Enter one city per order, or list ZIP codes or states one per line.
- Professional licenses need selection under Record types; Kinds of work (permits only) skips licenses and sources without work-type details.
- You can order 1 to 7,000 rows; records may name private people as owners, applicants or holders, with contacts only if officially published.

- Only the covered places return rows.
- Chicago, Mesa and Cambridge permits have no ZIP code column; ZIP code searches keep their rows only when the address check places them in that ZIP code.
- New Jersey permits are listed by town, so a ZIP code search returns the permits of the towns the ZIP code covers.
- Sources without a record date (Colorado liquor and real estate, Missouri and Montgomery County alcohol, New York real estate, Oregon contractor licenses and New York City legacy permits) are skipped when a date filter is set.
- `keyword` searches are slower on large sources such as Los Angeles or New York City permits; add a date range.
- `permitType` is `other` when the source gives no clear kind of work; `permitTypeRaw` keeps the original.
- A plain (not graceful) abort stops the run immediately and delivers nothing.

## FAQ

**What information is in the US permits and licenses file?**

Each row identifies a permit or license, its date, status and publishing source. Permit details describe the work, stated job value, contractor and applicant. License details identify the holder and business name. You also get owners, addresses and map positions, with public phones, emails and source links. Permit and license rows each keep the same layout across sources. Details the government leaves out stay empty.

**How do I filter building permits by ZIP code and kind of work?**

Enter US ZIP codes or state codes one per line, or one city as City, ST, for example Austin, TX. Then narrow with Record types, such as Building permits or Alcohol licenses, and Kinds of work (permits only), such as Roofing, Heating and air conditioning, Solar or New construction. Each source's records come newest first.

**Which US cities and states do the permit records cover?**

53 official open-data sources in 16 states, for example Austin, Chicago, Los Angeles, New York City, San Francisco and Seattle, plus statewide lists in Colorado, New York, Oregon, Texas and Washington. Places outside these sources return no rows. Rows can name private persons as owners or applicants, and phones and emails appear only where the government publishes them. Company registrations are not included. Orders run from 1 to 7,000 rows.

**How can I find new roofing and solar permits near me for sales leads?**

Enter your ZIP code, for example 78701, and choose Roofing and Solar under Kinds of work (permits only); the newest permits come first. The file shows who just pulled each permit, the contractor that holds it, the address and the stated job value. Sort by stated job value to find the largest jobs, or count permits per contractor to rank active firms.

**How current are the permit records, and when is the file delivered?**

Each order reads the sources after payment, newest records first; how current a source is depends on its publisher. Most orders arrive within 24–48 hours of payment and at the latest within 72 hours. If your area and filters match fewer records than the rows you paid for, the amount for the missing rows is credited to your account balance automatically.

**Is it legal to scrape US permit and license records?**

The Actor reads public records governments publish for anyone to use; each row names its license in sourceDataset.license . You are responsible for each portal's terms and data protection law. Some rows name private people such as homeowners; using that data needs a lawful basis, and calling or mailing them may fall under rules such as do-not-call lists.

**Why did my run end as ABORTED?**

Runs no longer pause as ABORTED when the timeout is too short; they end SUCCEEDED with partial results, as described above. ABORTED means the run was aborted. Use Abort gracefully to keep the rows collected so far and get a cursor.

**How many results can I get?**

Up to maxResults rows for each input, at most 1,000, as long as the sources hold that many matching records.

**Why did my ZIP code or city return no rows?**

The status message gives the reason: the place is not covered, the ZIP code or city was not found (check spelling and state code), or no record matched your filters.

**Why are some fields empty?**

Few governments publish phone numbers or emails. leadAbsences says why a contact or location field is empty: not_collected (no such column), not_verified (this record did not return it) or Not on source (empty or a placeholder such as N/A ). quality.missingFields holds unavailable_in_surface for not_collected and not_present for Not on source ; not_verified has no entry there.

**Why do `leadAbsences` reasons differ from earlier runs?**

Rows written before 2026-11-13 08:17 UTC differ in two cases: Case Before Since Source has no such column Not on source: dataset has no column , quality : not_present not_collected (dataset has no column) , quality : unavailable_in_surface Record did not return a column Not on source: empty on this record , quality : not_present not_verified ( not returned for this record) , no quality entry

**How current is the data?**

Each run reads the sources live. sourceDataset.truthLastModified shows when a source last changed. Honolulu permits and New York City legacy permits are historical.

## Related local business sources

- [AlloVoisins Providers | Ratings, SIRET & Registry Data](allovoisins-com.md)
- [Angi Contractors | Ratings, Review Counts & Award Flags](angi-com.md)
- [Care.com Caregivers & Care Businesses | Ratings & Cities](care-com.md)
- [Google Maps US Businesses | Phones, Websites & Ratings](google-maps-scraper.md)
- [HomeStars Contractors | Ratings, Phones & Websites](homestars-com.md)
- [Jiffy Home-Service Pros | Ranks, Ratings & Contacts](jiffyondemand-com.md)
- [TaskRabbit Featured Taskers | Ratings, Tasks & Badges](taskrabbit-com.md)
- [Yelp Business Leads | Ratings, Phones & Addresses by City](yelp-com.md)

_Generated 2026-11-30 from the live shop catalog, the Actor schemas and README, and the channel configs. Every link returned HTTP 200 when generated._
