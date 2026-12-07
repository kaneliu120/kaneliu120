# Hepsiemlak Turkey Property Listings | Sale & Rent

**Hepsiemlak 土耳其房源｜出售与出租**

Real estate / 房产 · Source: hepsiemlak.com · Full web page: [https://kaneliu120.github.io/datasets/hepsiemlak-com/](https://kaneliu120.github.io/datasets/hepsiemlak-com/)

This page offers a CSV of public hepsiemlak.com residential listings from across Turkey, collected for the province or district and the For sale (satılık) or For rent (kiralık) option you choose.

| | |
|---|---|
| Coverage | Turkish residential, seasonal, office and new-project property listings from Hepsiemlak.com, one row per entity. |
| Collection modes | Sale, rent and seasonal searches, Specific listings, Projects, Offices and portfolios |
| Markets (3) | English, Turkish, Russian |
| Row contract | 1 row = 1 entity. Each row is one public Hepsiemlak home listing in Turkey, with prices and details to compare. |
| Output fields | 17 documented; free sample has 59 columns, collected 2026-11-26 |
| Order size | 1–100,000 rows per shop order (default 200) |

## Where to get it

| Channel | Link |
|---|---|
| OpenData Shop | [Order as CSV or Excel (English product page)](https://shop.opendata.best/products/hepsiemlak-listings) |
| OpenData Shop | [中文商品页](https://shop.opendata.best/products/hepsiemlak-listings?lang=zh) |
| Free sample | [Online sample preview](https://shop.opendata.best/samples/hepsiemlak-listings) |
| Free sample | [Download the sample CSV (no login)](https://shop.opendata.best/samples/hepsiemlak-listings.csv) |
| Claude | [Connect Claude to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-claude) |
| Gemini | [Connect Gemini CLI to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-gemini) |
| MCP gateway | [OpenAPI description of this source's MCP tool](https://ai.opendata.best/s/hepsiemlak-com/openapi.json) |
| Apify Store | [Apify Actor hepsiemlak-scraper](https://apify.com/lentic_clockss/hepsiemlak-scraper) |
| RapidAPI | [RapidAPI listing (Regional Property Data team)](https://rapidapi.com/opendata-best-regional-property-data/api/hepsiemlak-turkey-properties-and-projects) |
| n8n | [n8n-nodes-opendata-actors (OpenData Catalog node, source hepsiemlak-com)](https://www.npmjs.com/package/n8n-nodes-opendata-actors) |
| Wiki | [Encyclopedia article for this Actor / Worker](https://kaneliu120.github.io/wiki/actors/hepsiemlak-com/) |
| Wiki | [Directory of all public Apify Actors and Workers](https://kaneliu120.github.io/wiki/apify-actors/) |
| Hugging Face | [Sample CSV on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/samples/hepsiemlak-listings.csv) |
| Hugging Face | [Product documentation on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/products/hepsiemlak-com.md) |
| Web page | [https://kaneliu120.github.io/datasets/hepsiemlak-com/](https://kaneliu120.github.io/datasets/hepsiemlak-com/) |

MCP endpoint for this source: `https://ai.opendata.best/s/hepsiemlak-com/mcp` · all sources: `https://ai.opendata.best/mcp` (MCP clients only).

## Overview

You get a file with one row per home, read from public Hepsiemlak residential listings in Turkey.

You can compare home descriptions, property types and neighborhood addresses, with photos and links to listings. You can compare published prices in Turkish lira, room and bedroom counts and floor area; some prices and home details can be empty. You get company names and reference numbers, plus advertiser names and public phones if published.

### What the file contains

- **Homes and locations.** You can compare home descriptions, property types and neighborhood addresses, with photos and links to listings.
- **Prices and size.** You can compare published prices in Turkish lira, room and bedroom counts and floor area; some prices and home details can be empty.
- **Advertisers and contacts.** You get company names and reference numbers, plus advertiser names and public phones if published.

### What does Hepsiemlak Scraper do?

Hepsiemlak Scraper collects real-estate information from hepsiemlak.com for property research, inventory monitoring and agency analysis. Each row represents one listing, project or office, identified by `rowType` and `id`.

- **Listing search:** use `location` and choose `sale`, `rent` or `seasonal` in `channel`.
- **Listing details:** provide listing links in `detailUrls` instead of a search.
- **Projects:** select `channel=projects` for the project directory, or provide project page URLs in `projectIds`.
- **Offices:** select `channel=office` and provide `firmId` or `officeUrl`.

`enrichDetails` adds available details to existing listing rows; it creates no separately billed contact row.

### What data can you extract from Hepsiemlak?

Fields vary by page and row type. Missing values can be `null`, empty arrays or absent keys. Examples show the format, not that each field is present.

#### Listing rows

| Field | Description | Example |
| --- | --- | --- |
| `rowType` | Entity represented by this row | `listing` |
| `id` | String identifier | `12345-6789` |
| `name` | Listing title | `Example apartment in Istanbul` |
| `listingUrl` | Direct Hepsiemlak page link | `https://www.hepsiemlak.com/istanbul-satilik/daire/12345-6789` |
| `price` | Numeric asking price, when supplied | `2850000` |
| `priceCurrency` | Source currency; commonly Turkish lira | `TRY` |
| `roomsText` | Room layout | `2+1` |
| `floorSize` | Area; net size when available, otherwise gross size | `75` |
| `floorSizeUnit` | Area unit | `m²` |
| `propertyType` | Property category | `daire` |
| `address` | Available city, district and neighborhood information | `{"region":"İstanbul","country":"TR"}` |
| `geo` | Available coordinates; inspect `isHidden` when present | `null` |
| `phones` | Available phone values and types | `[{"value":"+1 555 0100","type":"mobile"}]` |
| `person` | Named contact; role may be unknown | `{"name":"Jane Doe","role":null}` |
| `org` | Agency name and identifier | `{"name":"Example Agency","id":"12345"}` |
| `leadAbsences` | Reasons for missing contact fields | `{"emails":"gated (email is only reachable through the contact form)"}` |
| `quality` | Additional missing-field information, when present | `{"missingFields":{"status":"not_collected"}}` |

#### Project rows

| Field | Description | Example |
| --- | --- | --- |
| `rowType` | Project entity | `project` |
| `projectId` | Project identifier | `12345` |
| `name` | Project name | `Example Residences` |
| `listingUrl` | Project page link | `https://www.hepsiemlak.com/proje/example-12345` |
| `constructorName` | Developer name, when supplied | `Example Developer` |
| `priceDisplay` | Display price or price-on-request text | `Price on request` |
| `roomsAndLivingRooms` | Available room layouts | `["2+1","3+1"]` |

#### Office rows

| Field | Description | Example |
| --- | --- | --- |
| `rowType` | Office entity | `office` |
| `firmId` | Office identifier, also used to associate listings | `12345` |
| `name` | Office name, when confirmed | `Example Agency` |
| `listingUrl` | Office page link | `https://www.hepsiemlak.com/emlak-ofisi/example-12345` |
| `org` | Agency information | `{"name":"Example Agency","id":"12345"}` |
| `phones` | Available office contact numbers | `[]` |

### How to scrape Hepsiemlak

1. Open Hepsiemlak Scraper in Apify Console. A free Apify account is enough to try it.
2. Enter `istanbul` in `location`, or supply another target described below.
3. Set `maxResults` to `5` for a small first run.
4. Click **Start** and wait for completion.
5. Download the dataset or read its rows through the Apify API.

Empty input `{}` starts an Istanbul sale example of at most 3 rows from the form's sample values; inputs with no target fields also use sample targets and the 3-row cap. A location selects listing search and `projectIds` selects projects automatically; office inputs still require `channel=office` (`officeUrl` alone does not).

#### Sale, rent and seasonal searches

Enter a city slug such as `istanbul`, `ankara`, `izmir` or `antalya`. Choose the channel explicitly for rent or seasonal stays. Use `national`, `_` or `all` for a Turkey-wide listing search. Add `district` and, if needed, `neighborhood` site slugs.

#### Specific listings

Paste individual property links into `detailUrls`, not search pages. Subdomains of hepsiemlak.com are accepted; other domains are rejected.

#### Projects

Set `channel=projects` to browse the directory. For specific projects, put full page URLs ending in a numeric project identifier into `projectIds`; bare numeric IDs are rejected. Do not combine `projectIds` with `detailUrls` or office inputs. Project directory searches do not apply listing location filters.

#### Offices and portfolios

Set `channel=office` with an office's `firmId` or `officeUrl`. A returned office row counts toward `maxResults`; listing rows use the rest. An office's property locations are not its own business address.

### What you can do with it

- Compare bedroom counts and floor areas to find similarly sized homes.
- Filter by company reference number to review one advertiser’s listings.
- Compare available prices for homes in similar neighborhoods.

### Why use this Hepsiemlak scraper?

- **Pay per delivered row.** Charges apply to rows written to the dataset, not unsuccessful page attempts.
- **Keep partial results.** A run that reaches its timeout delivers the rows collected so far and gives you a cursor to continue.
- **Inspect missing information.** Contact omissions have reasons in `leadAbsences`; some other unknown values go to `quality.missingFields`.
- **Use several URLs.** `detailUrls` and `projectIds` accept arrays; a location search takes one location.
- **No proxy setup.** You do not need to set up proxies.

## 中文说明

每条是土耳其的一个 Hepsiemlak 公开住宅房源，含价格和详情，便于比较。选择“出售或出租”，填写“土耳其省或区”，即可比较房屋面积和广告发布者。

你会得到一份文件，其中每一条记录对应一套住宅，内容来自土耳其 Hepsiemlak 上公开展示的住宅房源。

你可以比较房屋描述、房产类型和所在街区的地址，并查看照片和房源页面的链接。可以比较以土耳其里拉计的公开价格、房间数量、卧室数量和面积；部分价格和房屋详情可能为空。文件提供公司名称和编号，以及公开发布的广告发布者姓名和公开电话。

- **住宅与地点**：你可以比较房屋描述、房产类型和所在街区地址，并查看照片和房源链接。
- **价格与面积**：你可以比较以土耳其里拉计的公开价格、房间数、卧室数和面积；部分价格和房屋详情可能为空。
- **发布者与联系方式**：你会得到公司名称和编号，以及公开发布的广告发布者姓名和公开电话。

**用法**

- 比较卧室数和面积，找到大小相近的住宅。
- 按公司编号筛选，查看同一广告发布者的房源。
- 比较相似街区住宅已提供的价格。

**限制**

- 仅覆盖土耳其 Hepsiemlak 公开住宅房源；土耳其其他房产平台需单独下单。
- 表单没有户型和面积筛选，新开发项目和二手房可能展示不同详情。
- 不含官方 Tapu 土地登记地契，也不代你提交看房请求。
- 可选择 1 至 100,000 条，200、1,000 和 5,000 为预设条数；匹配住宅较少时，收到的条数也较少。

## Input parameters

All 16 parameters of the Apify Actor `lentic_clockss/hepsiemlak-scraper` (from its input schema).

| Parameter | Title | Type | Default / allowed | What it does |
|---|---|---|---|---|
| `location` | City / location slug | string | — | City slug such as istanbul, or national, _ or all for a Turkey-wide listing search. Empty input starts an Istanbul sale example with at most 3 rows; normal event pricing applies. |
| `detailUrls` | Detail URLs | array | — | Individual Hepsiemlak listing URLs to collect instead of a search. For project page URLs, also set channel to projects; for an office page use channel office and officeUrl. |
| `projectIds` | Project URLs | array | — | Full Hepsiemlak project page URLs ending in a numeric project identifier, not bare IDs. Selects projects automatically; cannot be combined with detailUrls or office inputs. |
| `officeUrl` | Office URL | string | — | Hepsiemlak office page URL under /emlak-ofisi/. Set channel to office; either this field or firmId is required. |
| `firmId` | Office firm ID | string | — | Numeric office ID or a slug ending in that ID. Set channel to office; either this field or officeUrl is required. |
| `district` | District slug | string | — | District slug without the city prefix, such as arnavutkoy. Used to narrow listing searches, not the project directory. |
| `channel` | Channel | string | default `"sale"`; one of `sale`, `rent`, `seasonal`, `projects`, `office` | Choose sale, rent or seasonal listings, the project directory, or an office and its listings. projectIds selects projects automatically; officeUrl and firmId still require channel office. |
| `neighborhood` | Neighborhood slug | string | default `""` | Neighborhood slug for listing searches; also provide the district. Does not filter the project directory. |
| `propertyType` | Property type | string | default `""` | Accepted property category, such as daire or villa. Not currently applied to standard listing searches; do not rely on it for land or commercial-property coverage. |
| `locale` | Locale | string | default `"en"`; one of `en`, `tr`, `ru` | Accepted language setting: en, tr or ru. Source titles and descriptions may remain Turkish; this does not change the country. |
| `maxResults` | Max results per input | integer | default `70`; 1–500 | Maximum delivered rows per location, detail URL, project URL or office input, from 1 to 500; default 70, with larger requests collected in parts of 70. Your maximum cost caps the run; free-plan accounts have 200 rows per run and 10 total runs of this Actor. |
| `maxPages` | Max pages | integer | default `1`; 1–50 | Maximum search pages to request, from 1 to 50. This page limit can stop collection before maxResults is reached. |
| `enrichDetails` | Enrich details | boolean | default `true` | Add available listing details such as description, contacts and coordinates to the same row. Enabled in the form and empty-input example; set explicitly for direct API input, where an omitted value is false. |
| `includeRaw` | Include raw payloads | boolean | default `false` | Include additional source data under raw. Leave disabled for smaller, simpler rows. |
| `workerBaseUrl` | Developer testing URL | string | default `""` | Leave empty. Used only by the developer for testing. |
| `cursor` | Continue from cursor | string | — | Continue a run that stopped at its time limit or was aborted gracefully: paste RUN_SUMMARY.nextCursor from that run and keep the rest of the input the same. A cursor works once and is valid for 6 hours. Usually leave empty. |

### Example input

**Example input**

```json
{
  "location": "istanbul",
  "channel": "sale",
  "maxResults": 5,
  "enrichDetails": true
}
```

**Example input**

```json
{
  "location": "ankara",
  "channel": "rent",
  "maxResults": 5
}
```

**Example input**

```json
{
  "location": "antalya",
  "channel": "seasonal",
  "maxResults": 5
}
```

## Output fields

| Field | Type | Title | Description |
|---|---|---|---|
| `rowType` | string |  |  |
| `id` | string |  |  |
| `name` | string |  |  |
| `type` | string |  |  |
| `status` | string \| null |  |  |
| `country` | string |  |  |
| `authority` | string |  |  |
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

## Sample preview

All 3 rows of the free sample, one column per line; personal contact columns removed and emails masked. [Full sample CSV](https://shop.opendata.best/samples/hepsiemlak-listings.csv)

| Column | Row 1 | Row 2 | Row 3 |
|---|---|---|---|
| `listingId` | 2525-20173 | 2525-20009 | 2525-20148 |
| `name` | 200 Square Meters Apartment For Rent in Sarıyer, Istanbul | 365 Square Meters Residence For Rent in Şişli, Istanbul | 248 Square Meters Apartment For Rent in Beşiktaş, Istanbul |
| `title` | 200 Square Meters Apartment For Rent in Sarıyer, Istanbul | 365 Square Meters Residence For Rent in Şişli, Istanbul | 248 Square Meters Apartment For Rent in Beşiktaş, Istanbul |
| `type` | listing | listing | listing |
| `dataType` | listing | listing | listing |
| `status` |  |  |  |
| `country` | TR | TR | TR |
| `authority` | hepsiemlak.com | hepsiemlak.com | hepsiemlak.com |
| `source` | hepsiemlak.com | hepsiemlak.com | hepsiemlak.com |
| `brand` | hepsiemlak | hepsiemlak | hepsiemlak |
| `channel` | rent | rent | rent |
| `listingType` | rent | rent | rent |
| `intent` | kiralik | kiralik | kiralik |
| `locale` | en | en | en |
| `listingUrl` | https://www.hepsiemlak.com/en/istanbul-sariyer-ferahevler-kiralik/daire/2525-20… | https://www.hepsiemlak.com/en/istanbul-sisli-tesvikiye-kiralik/residence/2525-2… | https://www.hepsiemlak.com/en/istanbul-besiktas-etiler-kiralik/daire/2525-20148 |
| `url` | https://www.hepsiemlak.com/en/istanbul-sariyer-ferahevler-kiralik/daire/2525-20… | https://www.hepsiemlak.com/en/istanbul-sisli-tesvikiye-kiralik/residence/2525-2… | https://www.hepsiemlak.com/en/istanbul-besiktas-etiler-kiralik/daire/2525-20148 |
| `price` | 155000 |  |  |
| `priceCurrency` | TRY | TRY | TRY |
| `priceDisplay` | 155000 TRY |  |  |
| `rooms` | 5 | 3 | 5 |
| `roomsText` |  |  |  |
| `bedrooms` | 4 | 2 | 4 |
| `bathrooms` | 2 |  |  |
| `floorSize` | 200 | 300 | 234 |
| `floorSizeUnit` | MTK | MTK | MTK |
| `yearBuilt` | 2010 |  |  |
| `propertyType` | daire | residence | daire |
| `addressLocality` | Istanbul | Istanbul | Istanbul |
| `streetAddress` | Ferahevler, Sarıyer/Istanbul | Teşvikiye, Şişli/Istanbul | Etiler, Beşiktaş/Istanbul |
| `addressCountry` | TR | TR | TR |
| `sellerName` | KW PLATİN | KW PLATİN | KW PLATİN |
| `sellerUrl` | https://www.hepsiemlak.com/emlak-ofisi/kw-platin-2525 | https://www.hepsiemlak.com/en/emlak-ofisi/kw-platin-2525 | https://www.hepsiemlak.com/en/emlak-ofisi/kw-platin-2525 |
| `firmId` | 2525 | 2525 | 2525 |
| `imageUrl` | https://hecdn01.hemlak.com/mnresize/552/329/ds01/2/0/9/1/9/4/7/4/a75edc05f52f80… | https://hecdn01.hemlak.com/mnresize/552/329/ds01/5/9/6/6/3/9/6/4/73bc1262-d438-… | https://hecdn01.hemlak.com/mnresize/552/329/ds01/7/6/9/7/1/4/7/4/1d1f8241-abed-… |
| `description` | TARABYA KAPALI OTOPARKLI HAVUZLU ARAKAT 4+1 KİRALIK DAİRE hepsiemlak'ta! İstanb… | 365 square meters, 2+1 rooms Residence For Rent in Şişli Teşvikiye, Istanbul an… | 248 square meters, 4+1 rooms Apartment For Rent in Beşiktaş Etiler, Istanbul an… |
| `contentDepth` | guest_preview | guest_preview | guest_preview |
| `sourceLayer` | jsonld_ldp+dom_ldp | jsonld_itemlist | jsonld_itemlist |
| `scrapedAt` | 2026-11-26T00:07:29.048031+00:00 | 2026-11-26T00:07:29.048031+00:00 | 2026-11-26T00:07:29.048031+00:00 |
| `address` | {"street":"Ferahevler, Sarıyer/Istanbul","unit":null,"locality":"Istanbul","reg… | {"street":"Teşvikiye, Şişli/Istanbul","unit":null,"locality":"Istanbul","region… | {"street":"Etiler, Beşiktaş/Istanbul","unit":null,"locality":"Istanbul","region… |
| `geo` |  |  |  |
| `org` | {"name":"KW PLATİN","id":"2525"} | {"name":"KW PLATİN","id":"2525"} | {"name":"KW PLATİN","id":"2525"} |
| `web` |  |  |  |
| `leadSource` | detail | search | search |
| `leadReveal` | visible | absent | absent |
| `leadAbsences` | {"emails":"gated (email is only reachable through the contact form)","address.u… | {"emails":"gated (email is only reachable through the contact form)","address.u… | {"emails":"gated (email is only reachable through the contact form)","address.u… |
| `quality` | {"missingFields":{"status":"not_collected","person.role":"not_collected"}} | {"missingFields":{"status":"not_collected"}} | {"missingFields":{"status":"not_collected"}} |
| `rowType` | listing | listing | listing |
| `id` | 2525-20173 | 2525-20009 | 2525-20148 |
| `listingNo` | 2525-20173 |  |  |
| `listingStatus` | For Rent |  |  |
| `residenceType` | Apartment |  |  |
| `propertyStructure` | Ara Kat |  |  |
| `floors` | 4 Storey |  |  |
| `floor` | 3. Floor |  |  |
| `propertyAge` | 16 at Age |  |  |
| `heating` | Combi Boiler |  |  |
| `titleDeed` | Floor Easement |  |  |
| `usageStatus` | Empty |  |  |
| `addressCheck` | {"status":"ok","precision":"city","countryCode":"TR","reference":{"city":"Istan… | {"status":"ok","precision":"city","countryCode":"TR","reference":{"city":"Istan… | {"status":"ok","precision":"city","countryCode":"TR","reference":{"city":"Istan… |

Some prices and home details can be empty; the sample hides public advertiser names and phone numbers.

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
Use the OpenData MCP server to collect Hepsiemlak Turkey Property Listings data. Request: For sale or for rent: For rent (kiralık); Province or district in Turkey: Istanbul. Return up to 20 rows (one row per entity) as a table with these columns: listingId, name, title, type, dataType, status, country, authority, source, brand. Tell me how many rows were delivered and what they cost before showing them.
```

**Prompt to analyse the CSV**

```text
I attached a CSV export of Hepsiemlak Turkey Property Listings (59 columns, one row per entity). Compare bedroom counts and floor areas to find similarly sized homes. Filter by company reference number to review one advertiser’s listings. Compare available prices for homes in similar neighborhoods. Use only the values in the file and point out empty columns instead of guessing. Note: Some prices and home details can be empty; the sample hides public advertiser names and phone numbers.
```

## n8n, Clay and Make

All three run `lentic_clockss/hepsiemlak-scraper` with your Apify token; cap spending with `maxTotalChargeUsd`.

**Apify API**

```bash
curl -X POST "https://api.apify.com/v2/acts/lentic_clockss~hepsiemlak-scraper/run-sync-get-dataset-items?maxTotalChargeUsd=1" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"location": "istanbul", "channel": "sale", "maxResults": 5, "enrichDetails": true}'
```

**n8n**: Apify node ([integration docs](https://docs.apify.com/platform/integrations/n8n)) → *Run an Actor and get dataset* → Actor `lentic_clockss/hepsiemlak-scraper` → paste the example input. Or the [n8n-nodes-opendata-actors](https://github.com/kaneliu120/n8n-nodes-opendata-actors) community node with *Max Total Charge (USD)* (`maxTotalChargeUsd`, default $1).

**Clay**: *Run Apify Actor* ([Clay × Apify](https://www.clay.com/integrations/data-provider/apify)); replace the `{{…}}` placeholder with a column reference.

```json
{
  "actorId": "lentic_clockss/hepsiemlak-scraper",
  "input": {
    "location": "{{City / location slug}}",
    "channel": "sale",
    "maxResults": 5,
    "enrichDetails": true
  }
}
```

**Make**: Apify *Run an Actor* ([integration docs](https://docs.apify.com/platform/integrations/make)) with *Run synchronously* → *Get Dataset Items* (`defaultDatasetId`) → Google Sheets / CRM.

## Pricing, billing and limits

- One delivered row = one billable unit on every channel. A confirmed empty result, an input error, a source failure or a timeout creates no billable rows.
- OpenData Shop: first 1,000 rows $5.00 per 1,000, additional rows $3.00 per 1,000, $1.00 minimum. Missing rows are credited to your account balance automatically ([refund policy](https://shop.opendata.best/pages/refund)).
- Apify: $0.003 per delivered row (Free plan) plus a $0.005 start event per GB of memory.
- MCP gateway: $0.005 per delivered row (prepaid OpenData balance).

### How much does it cost to scrape Hepsiemlak?

The Actor uses pay-per-event pricing: $0.005 per start event plus a price per delivered row. Platform usage is included in these prices.

| Apify plan | Price per row | Price per 1,000 rows |
| --- | --- | --- |
| Free | $0.003 | $3.00 |
| Starter | $0.0027 | $2.70 |
| Scale | $0.0024 | $2.40 |
| Business | $0.0021 | $2.10 |
| Platinum | $0.0021 | $2.10 |
| Diamond | $0.0021 | $2.10 |

Start billing is one event per GB of allocated memory, with a minimum of one event. At the default 512 MB, one start event costs $0.005.

- `maxResults` applies to each location, detail URL, project URL or office input. Its default is 70; larger requests are collected in parts of 70, up to the input maximum of 500.
- `maxPages` also limits search results; raising the row limit alone does not lift it.
- Free Apify plan users have a 200-row cap per run and 10 total runs of this Actor. These are developer-set limits; paid plans do not have the 10-run cap.
- Set **Maximum cost per run** in run options (`maxTotalChargeUsd` in the API) to cap the whole run's charges.
- The Apify Free plan includes **$5.00** in monthly usage credit (about **1,666 rows** at `$0.003` per row across Free-plan runs capped at 200 rows per run).

Example: 5 delivered rows on the Free plan at 512 MB cost `5 × $0.003 + $0.005 = $0.020`. An office plus four listings is also five billable rows, not four.

### Limitations

- Only public Hepsiemlak residential listings in Turkey are covered; other Turkish portals need separate orders.
- Room layout and floor area are not form filters, and new developments and resale homes can show different details.
- Official Tapu land registry deeds and viewing requests on your behalf are excluded.
- You can request 1 to 100,000 rows, with 200, 1,000 and 5,000 as presets; fewer arrive if fewer homes match.

- Coverage is Turkey, not a multi-country property search.
- Standard listing searches cover residential categories; `propertyType` does not currently narrow them, so do not rely on it for land or commercial coverage.
- Project directory searches do not apply `location`, `district` or `neighborhood` filters.
- Detail enrichment can be incomplete. Contacts, exact locations and prices are not guaranteed for every row.
- An office portfolio may be partial. It shares the input's row allowance with the office row.
- A plain (not graceful) abort stops the run immediately and delivers nothing.

## FAQ

**What information is in the Hepsiemlak listings file?**

Each row describes one home, with its location, type, photos and link. You can compare prices in Turkish lira, room and bedroom counts and floor area. Descriptions can show layouts such as 2+1 or 3+1; the room count itself is a number. New developments and resale homes can show different details. Public advertiser names and phones can appear. Tapu deed records are not included. The sample on this page shows the exact column names.

**How do I filter a Hepsiemlak order by city, sale or rent and room layout?**

Name the Turkish province or city, such as Istanbul, Ankara, Izmir or Antalya, and choose For sale (satılık) or For rent (kiralık). The order form has two choices, For sale or for rent and Province or district in Turkey (one district is written as province/district, such as Ankara/Cankaya), and you set the number of rows. Room layout and floor size are not order options; you can compare room counts, listing descriptions and floor area in the file, so you can filter them afterwards.

**Does the Hepsiemlak file also include listings from other Turkish portals?**

No. Rows come only from public residential listings on hepsiemlak.com across Turkey; other platforms need a separate order. Rows can include the advertiser's name and phone number as shown on the public listing; official land registry records are not collected. You can ask for any whole number of rows from 1 to 100,000, with 200, 1,000 and 5,000 as presets, and if fewer listings match you get only those.

**Can I compare 2+1 and 3+1 flats for rent in Istanbul on Hepsiemlak?**

Yes. Order Istanbul with For rent (kiralık) and set the number of rows. The file holds different room counts, with layouts such as 2+1 and 3+1 in listing descriptions when available. Compare bedroom counts and floor areas, and use published prices where available to compare rent against size. Homes for sale in Ankara or Izmir are ordered the same way with For sale (satılık).

**How fast is a Hepsiemlak listings CSV delivered?**

Hepsiemlak listings are collected for your city after payment. Most orders arrive within 24–48 hours of paying, and delivery is made within 72 hours at the latest; download the CSV from the order page. If fewer satılık or kiralık listings match than the rows you paid for, the missing rows are credited to your account balance automatically.

**Is it legal to scrape Hepsiemlak?**

Public availability is not permission for every use. You are responsible for the site's terms and applicable data-protection requirements; processing personal data needs a lawful basis, so collected contacts do not permit unsolicited outreach.

**Why did my run end as ABORTED?**

Runs no longer pause as ABORTED when the timeout is too short; they end SUCCEEDED with partial results, as described above. ABORTED means the run was aborted. Use Abort gracefully to keep the rows collected so far and get a cursor.

**How many results can I get?**

maxResults accepts 1-500 rows per input; default 70. Actual delivery also depends on maxPages , available matches and your maximum cost. Free-plan runs stop at 200 rows total.

**Why are some fields empty?**

The source may omit them, or detail collection may not provide them. Inspect leadAbsences and available quality information. Unknown listing status or contact role is never guessed.

**Why do `leadAbsences` reasons look different from earlier runs?**

From November 2026 the reasons are English codes; earlier runs returned Chinese-language labels and filters on them need the new values. Field Earlier label (JSON-escaped) New value emails "\u95f8\u95e8\u9501" gated (email is only reachable through the contact form) phones , person , org , geo "\u672a\u9a8c\u8bc1" not_verified address.unit , address.postalCode , web , geo "\u672c\u7ad9\u65e0" , alone or followed by "\uff1a " not_verified ( ) ; web may instead be not_on_list_page (search card firm has no googlePlace or logo) geo "\u641c\u7d22\u9762\u7f3a" not_on_list_page (search results have no map location) on listing search rows, otherwise not_verified ( ) geo "\u672c\u7ad9\u9690\u85cf" gated (isHidden=true) not_verified means no value was read, not that none exists; not_on_list_page means search results lack the field while listing details may have it. A hidden map location sets quality.missingFields.geo to redacted_by_policy . Reasons are plain strings and no longer add not_present to quality . Rows written since 2026-11-13 11:46 UTC show not_on_list_page (search results have no map location) ; earlier rows had not_on_list_page (search surface has no map location) . Listing rows of sale, rent, seasonal and office searches carry it unless a detail page was added ( enrichDetails=false or none returned); detailUrls , office and project rows do not.

**Can I collect phone numbers?**

Available numbers may appear on listing and office rows; coverage is not guaranteed. Set enrichDetails=true for more listing details. Listing output does not supply email addresses or apartment numbers.

**Does locale translate all text?**

No. en , tr and ru are accepted, but names, descriptions and other source text can stay Turkish. The market remains Turkey.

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
