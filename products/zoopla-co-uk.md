# Zoopla UK Property Listings | Sale, Rent & Sold Prices

**Zoopla 英国房源｜出售、出租与历史成交价**

Real estate / 房产 · Source: zoopla.co.uk · Full web page: [https://kaneliu120.github.io/datasets/zoopla-co-uk/](https://kaneliu120.github.io/datasets/zoopla-co-uk/)

A spreadsheet of Zoopla search results for one UK area: homes for sale or to rent, new homes or sold prices, one row each, collected after you order.

| | |
|---|---|
| Coverage | Zoopla UK properties for sale, rent, sold house prices, commercial listings and estate agents, one row per entity. |
| Collection modes | For sale, To rent, New homes, Commercial for sale, Commercial to rent, Overseas, Sold house prices, Estate agents, Listing details, Postcode addresses |
| Row contract | 1 row = 1 entity. Each row is one Zoopla property listing or past sale record for the UK town, district or postcode district you choose. |
| Output fields | 39 documented; free sample has 11 columns |
| Order size | 1–20,000 rows per shop order (default 200) |

## Where to get it

| Channel | Link |
|---|---|
| OpenData Shop | [Order as CSV or Excel (English product page)](https://shop.opendata.best/products/zoopla-listings) |
| OpenData Shop | [中文商品页](https://shop.opendata.best/products/zoopla-listings?lang=zh) |
| Free sample | [Online sample preview](https://shop.opendata.best/samples/zoopla-listings) |
| Free sample | [Download the sample CSV (no login)](https://shop.opendata.best/samples/zoopla-listings.csv) |
| Claude | [Connect Claude to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-claude) |
| Gemini | [Connect Gemini CLI to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-gemini) |
| MCP gateway | [OpenAPI description of this source's MCP tool](https://ai.opendata.best/s/zoopla-co-uk/openapi.json) |
| Apify Store | [Apify Actor zoopla-scraper](https://apify.com/lentic_clockss/zoopla-scraper) |
| x402 (USDC on Base) | [OpenAPI description, pay per row without an account](https://x402.opendata.best/s/zoopla-co-uk/openapi.json) |
| RapidAPI | [RapidAPI listing (Global Real Estate Data team)](https://rapidapi.com/opendata-best-global-real-estate-data/api/zoopla-uk-listings-sold-prices-and-agents) |
| APIHub.io gateway | [OpenAPI 3.0 description of the APIHub.io gateway](https://ah-zoopla-co-uk.opendata.best/s/zoopla-co-uk/openapi.json) |
| n8n | [n8n-nodes-opendata-actors (OpenData Catalog node, source zoopla-co-uk)](https://www.npmjs.com/package/n8n-nodes-opendata-actors) |
| Wiki | [Encyclopedia article for this Actor / Worker](https://kaneliu120.github.io/wiki/actors/zoopla-co-uk/) |
| Wiki | [Directory of all public Apify Actors and Workers](https://kaneliu120.github.io/wiki/apify-actors/) |
| Hugging Face | [Sample CSV on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/samples/zoopla-listings.csv) |
| Hugging Face | [Product documentation on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/products/zoopla-co-uk.md) |
| Web page | [https://kaneliu120.github.io/datasets/zoopla-co-uk/](https://kaneliu120.github.io/datasets/zoopla-co-uk/) |

MCP endpoint for this source: `https://ai.opendata.best/s/zoopla-co-uk/mcp` · all sources: `https://ai.opendata.best/mcp` (MCP clients only).

x402 pay-per-call endpoint: `https://x402.opendata.best/s/zoopla-co-uk/v1/search` (402 quote, USDC on Base).

## Overview

You get a file with one row per property listing or past sale record, read from public Zoopla pages for your chosen UK area.

Active listings show asking prices, currencies, bedroom counts and property types. Addresses and postcode districts help you compare locations. Agency details, published phones and emails and listing links help you review homes. Past sale records show the property reference, address and last sale price and date.

Coverage includes For sale, To rent, New homes and Sold house prices in the United Kingdom.

### What the file contains

- **Homes and locations.** Active listings show home types, bedroom counts and addresses or postcode districts, with links to the listings.
- **Prices and past sales.** You can compare active asking prices or, for past sale records, property references and last sale prices and dates.
- **Agency contact details.** Active listings can include published agency phones and emails, while private seller contacts are excluded.

### What does Zoopla Scraper do?

Zoopla Scraper collects public data from `zoopla.co.uk`. Use it to compare asking prices, review rental inventory, research published sales or build an estate-agent directory. It is an independent tool, not affiliated with Zoopla.

- **Property searches:** choose `sale`, `rent`, `new-homes`, `commercial` or `commercial-rent` and enter an `area`.
- **Overseas searches:** choose `overseas` and enter a country slug such as `spain`.
- **Sold prices:** choose `house-prices` (alias `sold`) for property records identified by `uprn`.
- **Estate agents:** choose `agents` for directory rows identified by `agentId`.
- **Individual properties:** use `detailUrls` and `searchType: "detail"` for listing details.
- **Postcode addresses:** choose `postcode` and enter a full UK `postcode` for one row per address with its `uprn`.

`searchType` has ten supported choices: `sale`, `rent`, `new-homes`, `commercial`, `commercial-rent`, `overseas`, `house-prices` (or `sold`), `agents`, `detail` and `postcode`. `map` is listed in the input form but is not supported.
- **Optional enrichment:** `enrichDetails` defaults to `false`. Turning it on adds detail or branch-profile fields to the same row, not a separately billed row.

### What data can you extract from Zoopla?

Fields vary by search type and by what Zoopla publishes. A row is one listing, one sold-price property record or one estate-agent record. Missing fields may be omitted, `null` or empty lists.

#### Property listing and detail rows

| Field | Description | Example |
| --- | --- | --- |
| `listingId` | Property listing identifier | `12345678` |
| `type` | Search channel or detail row type | `sale` |
| `title` | Published listing title | `2 bed flat for sale` |
| `url` | Listing detail link | `https://www.zoopla.co.uk/for-sale/details/12345678/` |
| `price` | Displayed asking price, including rental wording when supplied | `£250,000` |
| `priceUnformatted` | Asking price without display formatting | `250000` |
| `priceCurrency` | Currency code on listing rows | `GBP` |
| `offerPrice` | Price found in listing details, when present | `250000` |
| `numberOfBeds` | Bedroom count on search rows | `2` |
| `propertyType` | Published property category | `Flat` |
| `outcode` | First part of a postcode | `S1` |
| `images` | Available property image links | `[]` |
| `address` | Available display address; completeness varies | `{"full":"[example property address]"}` |
| `phones` | Branch phone numbers, returned directly on search cards when Zoopla shows them | `[{"value":"+44 1632 960000","type":"landline"}]` |
| `branch.phone` / `branchPhone` | Branch phone from the search card itself, without enrichment | `+44 1632 960000` |
| `geo` | Published location coordinates, not necessarily exact | `null` |
| `org` | Agency name and identifier | `{"name":"Example Agency","id":"12345"}` |
| `leadAbsences` | Reasons contact fields are missing | `{"emails":"gated (Zoopla offers a contact form, no email address)"}` |

#### Sold-price rows

| Field | Description | Example |
| --- | --- | --- |
| `uprn` | Property reference number | `100000000001` |
| `type` | Identifies the sold-price search | `house-prices` |
| `name` | Display address, or property identifier when absent | `[example property address]` |
| `url` | Zoopla property history link | `https://www.zoopla.co.uk/property/uprn/100000000001/` |
| `lastSalePrice` | Latest published sale price | `245000` |
| `lastSaleDate` | Date of that sale | `2025-06-12` |
| `postcode` | Published postcode | `[example postcode]` |
| `bedrooms` | Bedroom count on sold-price rows | `2` |
| `floorAreaSqM` | Published floor area in square metres | `75` |
| `tenure` | Published tenure | `Freehold` |
| `lastSaleCurrency` | Currency of `lastSalePrice` | `GBP` |
| `priceHistory` | Published sales for the property, newest first | `[{"date":"2025-06-12","price":245000}]` |
| `historicListings` | Earlier Zoopla listings of the property, when published | `[]` |

When the latest-sale block is missing, `lastSalePrice` and `lastSaleDate` fall back to the newest `priceHistory` entry. An empty sale history is explained in `priceHistoryAbsence`.

#### Estate-agent rows

| Field | Description | Example |
| --- | --- | --- |
| `agentId` | Directory record identifier | `12345` |
| `type` | Identifies an agent directory row | `agents` |
| `name` | Agency or branch name | `Example Agency` |
| `url` | Branch profile link | `https://www.zoopla.co.uk/find-agents/branch/example-agency-12345/` |
| `phones` | Available branch contact numbers | `[]` |
| `phone` / `email` | Branch phone and email when the branch page shows them | `null` |
| `memberships` | Trade bodies the branch belongs to | `[]` |
| `address` | Branch address when available, especially with enrichment | `null` |
| `org` | Agency identity | `{"name":"Example Agency","id":"12345"}` |
| `geo` | Branch coordinates when published | `null` |
| `leadAbsences` | Why a contact field is missing; `not_on_page` means the branch page does not show it | `{"emails":"not_on_page (...)"}` |

### How to scrape Zoopla

1. Open Zoopla Scraper in Apify Console. A free Apify account is enough to try it.
2. Enter an `area`, such as `sheffield`, and select the search type you need.
3. Set `maxResults` to `3` or `5` for your first run.
4. Click **Start** and wait for the run to finish.
5. Open the dataset and download it, or read its rows through the API.

An empty input runs the Sheffield sale example: 3 rows, enrichment off. Normal event charges still apply. Filled `detailUrls` take priority over `area`.

#### For sale

Use `sale` with a UK city, locality or postcode area for asking-price listings.

#### To rent

Use `rent` for rental inventory. Keep the displayed price wording when comparing periods.

#### New homes

Use `new-homes` for Zoopla's new-build listings.

#### Commercial for sale

Use `commercial` for commercial properties for sale.

#### Commercial to rent

Use `commercial-rent` for commercial rentals.

#### Overseas

Use `overseas` with a country slug such as `spain`, not a UK city.

#### Sold house prices

Use `house-prices` (`sold`) for each property's latest sale; earlier sales stay in `priceHistory` and `historicListings` on the same row.

#### Estate agents

Use `agents` for directory rows. Enable `enrichDetails` for branch phone, email and memberships.

#### Listing details

Use `detail` with listing URLs in `detailUrls` (not property-history, agent or contact-form URLs). Each URL keeps its own `maxResults` row limit.

#### Postcode addresses

Use `postcode` with a full UK `postcode` (such as `SE24 9BD`) for one row per address and `uprn`.

### What you can do with it

- Sort by asking price to compare the price spread in an area.
- Compare asking prices across postcode districts.
- Filter by bedroom count to compare similarly sized homes.

### Why use this Zoopla scraper?

- **Row-based pricing:** Pay per delivered dataset row plus start fee.
- **Partial results and resume:** Timeout stops deliver collected rows with a `nextCursor` in `RUN_SUMMARY`.
- **Stable IDs:** Join records by `listingId`, `uprn` or `agentId`.
- **Search card phones:** `branch.phone` and `phones` come directly on search cards without enrichment.
- **No accounts or proxies needed:** No Zoopla login, cookies or proxy setup required.

## 中文说明

每条是所选“英国城镇、地区或邮编片区”的一个 Zoopla 房源或历史成交记录。选择“房源类型”；当前房源还可设置价格、卧室数和结果排序选项。

你会得到一份文件，每条对应一个房源或历史成交记录，内容来自所选英国地区的 Zoopla 公开页面。

当前房源显示挂牌价、币种、卧室数和房产类型。地址和邮编片区便于比较地点，中介详情、公开电话和邮箱以及房源链接便于查看住宅。历史成交记录则显示房产编号、地址，以及最近一次成交价格和日期。

覆盖英国的“出售”“出租”“新房”和“历史成交价”。

- **住宅与地点**：当前房源显示住宅类型、卧室数、地址或邮编片区，并附房源链接。
- **价格与历史成交**：你可以比较当前挂牌价，或查看历史成交记录中的房产编号及最近一次成交价格和日期。
- **中介联系方式**：当前房源可能包含中介公开的电话和邮箱，但不含私人卖家联系方式。

**用法**

- 按挂牌价排序，比较同一地区的价格差异。
- 比较不同邮编片区的挂牌价格。
- 按卧室数筛选，比较大小相近的住宅。

**限制**

- 每次搜索最多返回 200 个房源，每个订单可选 1 至 20,000 条；将大城市拆成多个地区可获取更多结果。
- 未知地区会报错停止；“最高价格（英镑）”“卧室数”和“排序方式”不适用于“历史成交价”。
- 不含海外房源、商业地产、房产中介名录、地图标记点或单个房源链接订单。
- 地址通常不完整，不含私人卖家联系方式，也不会提交咨询表单。

## Input parameters

All 16 parameters of the Apify Actor `lentic_clockss/zoopla-scraper` (from its input schema).

| Parameter | Title | Type | Default / allowed | What it does |
|---|---|---|---|---|
| `area` | Area | string | — | UK place: a Zoopla place slug or free-text name, for example Islington, London; London; N1; or Didsbury, Manchester. Fill this or Detail URLs. Each area search is one input with its own Max results allowance. Overseas mode also accepts country slugs such as spain or france. Leave both empty to get a small example run (3 Sheffield sale listings). |
| `postcode` | Postcode | string | — | A full UK postcode such as "SE24 9BD". Required when Search type is Postcode addresses; returns one row per address with its UPRN. |
| `detailUrls` | Detail URLs | array | — | Zoopla listing links, for example https://www.zoopla.co.uk/for-sale/details/12345678/ (also to-rent, new-homes, commercial and overseas details links). Each URL is one input with its own Max results allowance. When filled, Area is not searched. |
| `searchType` | Search type | string | default `"sale"`; one of `sale`, `rent`, `new-homes`, `detail`, `house-prices`, `agents`, `commercial`, `commercial-rent`, `overseas`, `postcode`, `map` | Which Zoopla listings to collect: for sale, to rent, new homes, listing details, sold house prices, estate agents, commercial or overseas. Map pins are not available yet. Postcode mode looks up every address on a UK postcode. |
| `maxResults` | Max results per area or URL | integer | default `70`; 1–200 | Maximum Dataset rows for each detail URL or area search (1–200; default 70). Larger values are collected in parts of up to 70 rows. All row types count together. The whole run stops at your maximum total charge. Free Apify plan users: up to 200 rows per run and 10 runs total. |
| `enrichDetails` | Enrich listing or agent details | boolean | default `false` | Add available property-detail or agent-profile fields, including prices, addresses and agency phone numbers, to the same row. Off by default; when enabled, maxPages is limited to 3. |
| `enrichAgents` | Enrich agent contact fields | boolean | default `true` | When detail enrichment is on, also fetch the listing's agency branch to add the agent phone, email and address to the row's lead fields. |
| `priceMin` | Min price (GBP) | integer | 0–… | Optional minimum property listing price in GBP. |
| `priceMax` | Max price (GBP) | integer | 0–… | Optional maximum property listing price in GBP. |
| `bedsMin` | Min bedrooms | integer | 0–… | Optional minimum bedroom count for property searches. |
| `bedsMax` | Max bedrooms | integer | 0–… | Optional maximum bedroom count for property searches. |
| `radius` | Radius (miles) | integer | 0–40 | Optional search radius in miles, from 0 to 40. |
| `sort` | Sort | string | default `""`; one of ``, `recommended`, `newest_listings`, `highest_price`, `lowest_price`, `most_reduced` | Order property search results by recommendation, newest listings, highest price, lowest price or most reduced. Leave empty to use the site default. |
| `maxPages` | Max pages | integer | default `1`; 1–8 | Page limit for listing, sold-price and agent searches, from 1 to 8. Enabling enrichDetails reduces this limit to at most 3; the row limit still applies. |
| `workerBaseUrl` | Developer test setting | string | default `""` | Leave empty. Used only by the developer for testing. |
| `cursor` | Continue from cursor | string | — | Continue a run that stopped at its time limit or was aborted gracefully: paste RUN_SUMMARY.nextCursor from that run and keep the rest of the input the same. A cursor works once and is valid for 6 hours. Usually leave empty. |

### Example input

**Example input**

```json
{
  "area": "sheffield",
  "searchType": "sale",
  "maxResults": 3
}
```

**Example input**

```json
{
  "area": "leeds",
  "searchType": "rent",
  "bedsMin": 2,
  "maxResults": 3
}
```

**Example input**

```json
{
  "area": "sheffield",
  "searchType": "new-homes",
  "maxResults": 3
}
```

## Output fields

| Field | Type | Title | Description |
|---|---|---|---|
| `name` | string |  |  |
| `type` | string |  |  |
| `status` | string |  |  |
| `country` | string \| null |  |  |
| `authority` | string |  |  |
| `listingId` | string \| null |  |  |
| `uprn` | string \| null |  |  |
| `agentId` | string \| null |  |  |
| `url` | string \| null |  |  |
| `title` | string \| null |  |  |
| `price` | string \| number \| null |  | Price text as shown by Zoopla (e.g. "£3,292 pcm", "Non quoting"). |
| `priceUnformatted` | string \| number \| null |  | Numeric price as collected. On the SSR channel it is Zoopla's own number (commercial lettings give the yearly rent while price shows pcm); on the GraphQL channel it is parsed from the price text, so a pcm label yields the monthly figure. Read pricePeriod for the unit. |
| `pricePeriod` | string \| null |  | Period printed on the price text (pcm -> month, pw -> week, pa -> year); null for sale prices and unpriced rows. |
| `offerPrice` | string \| number \| null |  |  |
| `priceCurrency` | string \| null |  | Currency given by Zoopla, or GBP when the price text starts with £; null when the source gives neither. |
| `numberOfBeds` | integer \| null |  |  |
| `outcode` | string \| null |  |  |
| `propertyType` | string \| null |  |  |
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
| `priceHistory` | array \| null |  | Price events for the property, newest first (sold-price rows: Land Registry sales; listing rows: Zoopla price changes). |
| `priceHistoryAbsence` | string \| null |  | Why priceHistory is empty when the source returned no price events. |
| `historicListings` | array \| null |  | Earlier Zoopla listings of the same property (sold-price rows). |
| `lastSaleCurrency` | string \| null |  | Currency of lastSalePrice (GBP for UK sold-price rows). |
| `branchPhone` | string \| null |  | Branch phone number shown on the listing or search card. |
| `agentEmail` | string \| null |  | Agent email when the page shows one. |
| `memberships` | array \| null |  | Trade bodies the estate agent branch belongs to. |
| `floorArea` | object \| string \| number \| null |  | Floor area as published by Zoopla (value, units and label). |
| `floorAreaSqM` | number \| string \| null |  | Floor area in square metres. |
| `derivedEpcRating` | string \| null |  | Energy performance rating band derived from the listing. |
| `tenure` | string \| null |  | Tenure (e.g. freehold, leasehold, share of freehold). |

## Sample preview

All 2 rows of the free sample, one column per line; personal contact columns removed and emails masked. [Full sample CSV](https://shop.opendata.best/samples/zoopla-listings.csv)

| Column | Row 1 | Row 2 |
|---|---|---|
| `listingId` | EXAMPLE10481234 | EXAMPLE20489901 |
| `title` | 2 bed flat for sale | 3 bed terraced house to rent |
| `type` | sale | rent |
| `priceUnformatted` | 250000 | 1450 |
| `priceCurrency` | GBP | GBP |
| `numberOfBeds` | 2 | 3 |
| `propertyType` | Flat | Terraced house |
| `outcode` | S1 | LS6 |
| `address` | Example Road, Sheffield S1 | Sample Street, Leeds LS6 |
| `org` | Example Homes Sheffield | Sample Lettings Leeds |
| `url` | https://www.zoopla.co.uk/for-sale/details/EXAMPLE10481234/ | https://www.zoopla.co.uk/to-rent/details/EXAMPLE20489901/ |

Addresses appear as Zoopla displays them; agency phones and emails appear only when published, and private seller contacts are excluded.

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
Use the OpenData MCP server to collect Zoopla UK Property Listings data. Request: UK town, district or postcode district: Islington, London, Type of listing: To rent, Number of bedrooms: 2. Return up to 20 rows (one row per entity) as a table with these columns: listingId, title, type, priceUnformatted, priceCurrency, numberOfBeds, propertyType, outcode, address, org. Tell me how many rows were delivered and what they cost before showing them.
```

**Prompt to analyse the CSV**

```text
I attached a CSV export of Zoopla UK Property Listings (11 columns, one row per entity). Sort by asking price to compare the price spread in an area. Compare asking prices across postcode districts. Filter by bedroom count to compare similarly sized homes. Use only the values in the file and point out empty columns instead of guessing. Note: Addresses appear as Zoopla displays them; agency phones and emails appear only when published, and private seller contacts are excluded.
```

## n8n, Clay and Make

All three run `lentic_clockss/zoopla-scraper` with your Apify token; cap spending with `maxTotalChargeUsd`.

**Apify API**

```bash
curl -X POST "https://api.apify.com/v2/acts/lentic_clockss~zoopla-scraper/run-sync-get-dataset-items?maxTotalChargeUsd=1" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"area": "sheffield", "searchType": "sale", "maxResults": 3}'
```

**n8n**: Apify node ([integration docs](https://docs.apify.com/platform/integrations/n8n)) → *Run an Actor and get dataset* → Actor `lentic_clockss/zoopla-scraper` → paste the example input. Or the [n8n-nodes-opendata-actors](https://github.com/kaneliu120/n8n-nodes-opendata-actors) community node with *Max Total Charge (USD)* (`maxTotalChargeUsd`, default $1).

**Clay**: *Run Apify Actor* ([Clay × Apify](https://www.clay.com/integrations/data-provider/apify)); replace the `{{…}}` placeholder with a column reference.

```json
{
  "actorId": "lentic_clockss/zoopla-scraper",
  "input": {
    "area": "{{Area}}",
    "searchType": "sale",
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

### How much does it cost to scrape Zoopla?

Pay-per-event pricing charges one start event plus one charge per dataset row. Start events bill per GB of run memory (1 GB floor), so the **256 MB** default (range 128–512 MB) bills one unit at **$0.005**. Platform usage is included.

| Apify plan | Price per row | Price per 1,000 rows |
| --- | --- | --- |
| Free | $0.003 | $3.00 |
| Starter | $0.0027 | $2.70 |
| Scale | $0.0024 | $2.40 |
| Business / Platinum / Diamond | $0.0021 | $2.10 |

- `maxResults` applies per input (`1`–`200`, default `70`); requests over `70` split into 70-row batches. Each `detailUrls` entry keeps its own per-input row limit.
- Free-plan accounts are capped at `200` rows per run and `10` runs (`$5.00` monthly credit ≈ `1,666` rows at `$0.003`).
- Set `maxTotalChargeUsd` in Apify run options to cap run spending.
- `RUN_SUMMARY` echoes `memoryMbytes`, `startEventUsd`, `itemEventUsd`, `maxTotalChargeUsd` and `usageTotalUsd`.
- Empty runs pay only the start event. At 256 MB on the Free plan, 5 rows cost `$0.020` (`5 × $0.003 + $0.005`).

### Limitations

- Each search returns up to 200 listings, while an order can request 1 to 20,000 rows; split large cities into districts for more results.
- Unknown areas stop with an error, and Maximum price (pounds), Number of bedrooms and Order of results do not apply to Sold house prices.
- Overseas listings, commercial property, estate-agent directories, map pins and individual listing-link orders are excluded.
- Addresses are often partial, private seller contacts are excluded and no inquiry forms are sent.

- Covers Zoopla UK and Zoopla Overseas only; `area` takes one place per run; map pins are excluded.
- `detailUrls` only accepts listing-detail URLs; sold-price rows report published `priceHistory` rather than a full Land Registry archive.
- Plain aborts and site availability can limit delivered rows.

## FAQ

**What information is in the Zoopla listings file?**

Active listing rows describe homes with their property type, bedroom count and address or postcode district. You can compare asking prices and currencies and review agency details and links. Prices and published agency contacts are added from listing pages. Past sale rows instead show the property reference, address and last sale price and date, with a source link.

**How do I choose the area and filters for a Zoopla export?**

Type one UK area into the order form, such as Islington, London or a postcode district like N1. Then pick the Type of listing: For sale, To rent, New homes or Sold house prices. Maximum price (pounds) and Number of bedrooms narrow the list, and Order of results sets the order; none of these apply to sold house prices.

**How many Zoopla listings can one area search return?**

One area search returns up to 200 listings however many exist there, so split a large city into districts if you need more. An order can ask for 1 to 20,000 rows. Coverage is public Zoopla pages for the United Kingdom. Addresses are often partial, private seller contacts are not included, map pins are not offered and no inquiry forms are sent.

**Can I compare asking prices across districts of one UK town?**

Yes. Order the for-sale search for the town or each district you want, for example 2-bedroom homes for sale in Sheffield, then group the file by postcode district and sort by asking price to see the price spread. Filter by bedroom count to match your brief. The same file works as a rental check: choose To rent and set Number of bedrooms to 2 for Leeds.

**When will my Zoopla file arrive after I pay?**

The listings are searched live on Zoopla after your order, not taken from a stored copy. Most orders arrive within 24–48 hours of payment, and the latest delivery time is 72 hours. You download the file from the order page. If the area holds fewer matching listings than you paid for, the amount for the missing rows is credited to your account balance automatically.

**Is it legal to scrape Zoopla?**

Comply with Zoopla's terms and applicable data-protection laws; you are responsible for lawful processing of any personal data.

**Why did my run end as ABORTED?**

Timeout stops now finish SUCCEEDED with a resume cursor. ABORTED only occurs on manual non-graceful aborts; use Abort gracefully to save partial rows.

**How many results can I get?**

Set maxResults between 1 and 200 per input, subject to available matches, page caps, cost caps and free-plan limits.

**Why are some fields empty?**

Zoopla omits optional fields on some listings. Enabling enrichDetails adds detail or branch fields when published, but completeness is not guaranteed.

**Why do `leadAbsences` reasons look different from earlier runs?**

Since November 2026 reasons use structured English codes: gated (...) where Zoopla exposes a contact form instead of email, and not_verified (...) or not_on_page (...) when the checked upstream record omitted the field. Filter on the prefix code before ( .

**Can I get addresses and agent phone numbers?**

Yes, when published. Search cards return branch.phone / phones directly without enrichment; detail and agent enrichment add addresses, email and memberships or mark missing upstream fields not_on_page in leadAbsences . Contact forms are never submitted.

**Can I scrape the map view?**

No. searchType: "map" returns INVALID_INPUT ; use an area searchType instead.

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
- [Realtor.com US Listings | Sale & Rent Prices, Beds & MLS](realtor-com.md)
- [Rightmove UK Listings | UK Residential Sale & Rent](rightmove-com.md)
- [SeLoger France Property Listings | Prices, Rooms & DPE](seloger-com.md)
- [SUUMO Japan Property Listings | Rent & Sale Homes](suumo-com.md)
- [Zillow US Home Listings | Prices, Comps & Zestimates](zillow-com.md)
- [Zonaprop Argentina Listings | Prices, Expensas & Area](zonaprop-com-ar.md)
- [Zumper US Rental Listings | Rent Ranges, Beds & Phones](zumper-com.md)

_Generated 2026-11-30 from the live shop catalog, the Actor schemas and README, and the channel configs. Every link returned HTTP 200 when generated._
