# Zonaprop Argentina Listings | Prices, Expensas & Area

**Zonaprop 阿根廷房源｜价格、Expensas 与面积**

Real estate / 房产 · Source: pages and data you supply · Full web page: [https://kaneliu120.github.io/datasets/zonaprop-com-ar/](https://kaneliu120.github.io/datasets/zonaprop-com-ar/)

A spreadsheet of an Argentine area's Zonaprop property market from a live search: sale, rent or short-term rent listings, each in its own row with its original currency.

| | |
|---|---|
| Coverage | Extract Argentina property listings from Zonaprop, including sale and rental prices, rooms, area, agency details and published contacts. Pay per delivered row plus a start fee. |
| Collection modes | Search by area, Search or listing URLs |
| Row contract | 1 row = 1 entity. Each row is one Zonaprop property listing for the Argentine city or province you enter, such as capital-federal or cordoba. |
| Output fields | 83 documented; free sample has 14 columns |
| Order size | 1–70,000 rows per shop order (default 200) |

## Where to get it

| Channel | Link |
|---|---|
| OpenData Shop | [Order as CSV or Excel (English product page)](https://shop.opendata.best/products/zonaprop-listings) |
| OpenData Shop | [中文商品页](https://shop.opendata.best/products/zonaprop-listings?lang=zh) |
| Free sample | [Online sample preview](https://shop.opendata.best/samples/zonaprop-listings) |
| Free sample | [Download the sample CSV (no login)](https://shop.opendata.best/samples/zonaprop-listings.csv) |
| Apify Store | [Apify Actor zonaprop-scraper](https://apify.com/lentic_clockss/zonaprop-scraper) |
| n8n | [n8n-nodes-opendata-actors (OpenData Catalog node, source zonaprop-com-ar)](https://www.npmjs.com/package/n8n-nodes-opendata-actors) |
| Wiki | [Encyclopedia article for this Actor / Worker](https://kaneliu120.github.io/wiki/actors/zonaprop-com-ar/) |
| Wiki | [Directory of all public Apify Actors and Workers](https://kaneliu120.github.io/wiki/apify-actors/) |
| Hugging Face | [Sample CSV on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/samples/zonaprop-listings.csv) |
| Hugging Face | [Product documentation on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/products/zonaprop-com-ar.md) |
| Web page | [https://kaneliu120.github.io/datasets/zonaprop-com-ar/](https://kaneliu120.github.io/datasets/zonaprop-com-ar/) |

## Overview

You get a file with one row per listing, read from public Zonaprop pages for the Argentine city or province you choose.

You can compare asking prices in each listing’s original currency, with building fees called expensas. Room, bedroom and bathroom counts and area in square meters help you compare sizes. Location details and links let you review each property. Agency or private-owner names and public phone numbers, emails and WhatsApp availability may be included.

The file covers properties for sale, rent or short-term rent on zonaprop.com.ar in Argentina.

### What the file contains

- **Property and location.** You can see the property type, sale or rental status and location, with links to review each listing.
- **Prices and building fees.** You can compare asking prices and building fees, called expensas, in each listing’s original currency.
- **Rooms and property size.** You get room, bedroom and bathroom counts alongside area in square meters to compare property sizes.
- **Agencies and owner contacts.** Published names, phones, emails and WhatsApp availability may be included for agencies and private owners.

### What does Zonaprop Scraper do?

Zonaprop Scraper collects public property listings in Argentina. Use it to compare asking prices, follow rental inventory or organize listings for analysis. It is an unofficial tool, not affiliated with Zonaprop or Navent.

- **Area search:** enter `geo`, then choose `operation` and `propertyType`.
- **URL input:** enter search or listing addresses in `startUrls`. These take precedence over `geo`; no separate mode setting is needed.
- **Detail enrichment:** `scrapeDetails` is on by default and adds available property and contact information to the same row.
- **Developments:** `includeDevelopments` is off by default. When enabled, each development listing is a separate row, billed at the same rate as a property listing.

### What data can you extract from Zonaprop?

#### Property listings

Availability depends on what the listing publishes. Missing values can be null, empty or omitted.

| Field | Description | Example |
| --- | --- | --- |
| `listingId` | Listing ID | `12345678` |
| `listingUrl` | Canonical listing URL | Zonaprop URL |
| `listingKind` | Listing kind | `property` |
| `title` | Listing headline | `Example apartment` |
| `operation` | Sale or rental type | `venta` |
| `propertyType` | Property category | `departamentos` |
| `price` | Advertised asking price | `120000` |
| `currency` | Price currency | `USD` |
| `expenses` | Monthly building fees | `45000` |
| `rooms` | Rooms (`ambientes`) | `3` |
| `bedrooms` | Bedroom count | `2` |
| `bathrooms` | Bathroom count | `1` |
| `areaM2` | Advertised area in m² | `65` |
| `areaTotalM2` | Total area in m² | `70` |
| `areaCoveredM2` | Covered area in m² | `65` |
| `garages` | Parking spaces | `1` |
| `disposition` | Front or internal unit | `Frente` |
| `orientation` | Compass orientation | `Norte` |
| `luminosity` | Natural light rating | `Muy luminoso` |
| `geo` | Published `{lat,lng}` coordinates | `{"lat":-34.6,"lng":-58.4}` |
| `geoSlug` | Search area slug | `capital-federal` |
| `location` | Neighborhood, city, region, country | Location object |
| `locationText` | Listing location display text | `Palermo, Capital Federal` |
| `address.street` | Street name when published | `Example Street` |
| `address.unit` | Floor or unit number | `2A` |
| `org.name` | Agency or developer name | `Example Agency` |
| `phones` | Published phone numbers | `[{"value":"+1 555 0100","type":"landline"}]` |
| `emails` | Published email addresses | `[{"value":"name@example.com","type":"email"}]` |
| `whatsapp` | WhatsApp indicator | `true` |
| `leadSource` | Contact context | `contact` |
| `leadReveal` | Contact availability | `visible` |
| `leadAbsences` | Missing contact field reasons | Field-keyed object |
| `images` | Listing photo URLs | URL array |
| `floorPlans` | Floor-plan image URLs | URL array |
| `videos` | Embedded video URLs | URL array |
| `features` | Property feature labels | Label array |
| `tags` | Card and media tags | Label array |
| `listCardFlags` | Premier, favorite and WhatsApp flags | Flags object |
| `postingCode` | Zonaprop listing code | `ABC123` |
| `apiDetailUrl` | Detail resource URL | URL string |
| `publicationPlan` | Visibility tier | `SUPERHIGHLIGHTED` |
| `firstDateOnline` | First published timestamp | `2026-10-01T00:00:00Z` |
| `detailReady` | Detail information returned | `true` |
| `scrapedAt` | Collection timestamp | `2026-10-24T00:00:00Z` |

#### Development listings

These use the same row structure, with `listingKind` set to `development`. A development row represents the advertised project, not each apartment in it.

| Field | Description | Example |
| --- | --- | --- |
| `listingId` | Development ID | `12345678` |
| `listingUrl` | Development page URL | `/propiedades/emprendimiento/` URL |
| `listingKind` | Discriminator | `development` |
| `title` | Project name | `Example development` |
| `price` | Project price, if published | `null` |
| `currency` | Price currency | `USD` |
| `locationText` | Project location | `Capital Federal` |
| `address` | Address object | Address fields |
| `org` | Developer or agency | `{"name":"Example Agency"}` |
| `phones` | Published contacts | `[]` |

### How to scrape Zonaprop

1. Open Zonaprop Scraper in Apify Console.
2. Enter an area in `geo`, or paste addresses into `startUrls`.
3. Set `maxResults` to 3 or 5 for a first run.
4. Click **Start** and wait for completion.
5. Open the dataset and download the rows, or retrieve them through the API.

An empty `{}` input starts an example search for apartments for sale in Capital Federal, capped at 3 rows. It uses the form's sample values and normal event pricing; it is not a free preview. Filling either target field selects the search workflow automatically.

#### Search by area

Use `geo: "argentina"` for a national search. Other examples include `capital-federal`, `buenos-aires`, `cordoba`, `rosario`, `mendoza`, `la-plata`, `mar-del-plata`, `tucuman`, `salta` and `neuquen`. Names such as `Mar del Plata` are normalized into slugs. Availability varies by location and property category.

#### Search or listing URLs

Paste live Zonaprop search pages, `/propiedades/clasificado/` property pages or `/propiedades/emprendimiento/` development pages into `startUrls`. Search-page paths supply their location and category. Keep `scrapeDetails: true` for details, and enable `includeDevelopments` for development URLs. Do not construct listing IDs or use map URLs.

### What you can do with it

- Compare asking price per square meter within one currency.
- Filter rooms (ambientes) to match a buyer's brief.
- Compare rents and building fees across neighborhoods.

### Why use this Zonaprop scraper?

- **Pay for delivered rows.** Result charges apply to rows written to the dataset, plus the start fee.
- **Keep delivered data.** A run that reaches its timeout delivers the rows collected so far and gives you a cursor to continue.
- **Check problems.** `ERROR_SUMMARY` records failures; `RUN_SUMMARY` describes completed runs, including confirmed empty searches.
- **No invented contact details.** Missing phones and emails remain empty; available absence reasons help explain gaps.
- **Several inputs.** Supply multiple URLs in one run, each with its own row limit.
- **No proxy setup.** Proxies are not required.

## 中文说明

每条是按你填写的“阿根廷城市或省”（如 capital-federal 或 cordoba）查询的一套 Zonaprop 房源。选择“出售或出租”和“房产类型”，比较挂牌价、物业费及住房大小。

你会得到一份文件，每条是一套房源，来自所选阿根廷城市或省的 Zonaprop 公开页面。

你可以比较各房源以原币种显示的挂牌价和称为 expensas 的物业费。房间数、卧室数、卫生间数及平方米面积方便比较大小，位置详情和链接方便查看各套房产。文件可能包含中介或私人业主姓名，以及公开的电话、邮箱和是否支持 WhatsApp。

覆盖阿根廷 zonaprop.com.ar 的出售、出租或短租房产。

- **房产与位置**：可查看房产类型、出售或出租状态和位置，并通过链接查看各套房源。
- **价格与物业费**：可用各房源的原币种比较挂牌价和称为 expensas 的物业费。
- **房间与房产大小**：包含房间数、卧室数、卫生间数及平方米面积，方便比较房产大小。
- **中介与业主联系方式**：可能包含中介和私人业主公开的姓名、电话、邮箱及是否支持 WhatsApp。

**用法**

- 在同一币种内比较每平方米挂牌价。
- 按房间数（ambientes）筛选，匹配买家需求。
- 比较不同街区的租金和物业费。

**限制**

- 仅支持阿根廷城市或省的搜索，不支持全国搜索；无法识别的地区会返回空文件。
- 价格保留原币种，不做换算，且是挂牌价而非成交价。
- 不支持粘贴房源链接、新开发项目选项、地图页面、中介目录或提交咨询。
- 可订购 1 到 70,000 条，联系方式仅在公开时包含。

## Input parameters

All 11 parameters of the Apify Actor `lentic_clockss/zonaprop-scraper` (from its input schema).

| Parameter | Title | Type | Default / allowed | What it does |
|---|---|---|---|---|
| `startUrls` | Start URLs | array | — | Enter Zonaprop search, /propiedades/clasificado/ property or /propiedades/emprendimiento/ development URLs; each URL has its own row limit and takes precedence over Geo. Map and agency-directory pages are not supported; enable Include development listings for development URLs. |
| `geo` | Geo | string | — | Enter an Argentina area slug or name, such as capital-federal, cordoba or Mar del Plata. Use argentina for a national search. |
| `operation` | Operation | string | default `"venta"`; one of `venta`, `alquiler`, `alquiler-temporal` | Choose sale, rent or short-term rent for an area search. |
| `propertyType` | Property type | string | default `"departamentos"`; one of `departamentos`, `casas`, `terrenos`, `ph`, `inmuebles` | Kind of property to search for. |
| `maxResults` | Max results per start URL or geo | integer | default `70`; 1–200 | Maximum billed rows per start URL, or for the single area search: default 70, with larger requests collected in parts of 70. Property and development listings share this allowance; your maximum run cost and Free-plan limits also apply. |
| `sort` | Sort order | string | default `""`; one of ``, `precio-ascendente`, `recientes`, `precio-descendente`, `bajaron-de-precio` | Choose a preferred order, or leave empty for the default. The requested order may not be applied to every search. |
| `maxPages` | Max pages | integer | default `1`; 1–20 | Requested search-page limit, from 1 to 20. Row-based collection can continue beyond this setting; use Max results to limit delivered rows. |
| `scrapeDetails` | Enrich listing details | boolean | default `true` | Add property details and published phone, email and WhatsApp contacts to each listing row. Enabled by default; inquiry forms are not submitted. |
| `includeDevelopments` | Include development listings | boolean | default `false` | Include new-development listings alongside properties, or when supplied as development URLs. Disabled by default; each development is a billed row within the same row limit. |
| `workerBaseUrl` | Developer test address | string | default `""` | Leave empty. Used only by the developer for testing. |
| `cursor` | Continue from cursor | string | — | Continue a run that stopped at its time limit or was aborted gracefully: paste RUN_SUMMARY.nextCursor from that run and keep the rest of the input the same. A cursor works once and is valid for 6 hours. Usually leave empty. |

### Example input

**Example input**

```json
{
  "geo": "capital-federal",
  "operation": "alquiler",
  "propertyType": "departamentos",
  "maxResults": 3
}
```

**Example input**

```json
{
  "startUrls": [
    "https://www.zonaprop.com.ar/departamentos-alquiler-palermo.html"
  ],
  "maxResults": 3,
  "scrapeDetails": true
}
```

## Output fields

| Field | Type | Title | Description |
|---|---|---|---|
| `name` | string |  |  |
| `type` | string |  |  |
| `status` | string |  |  |
| `country` | string |  |  |
| `authority` | string |  |  |
| `listingId` | string \| null |  |  |
| `listingUrl` | string \| null |  |  |
| `operation` | string \| null |  |  |
| `propertyType` | string \| null |  |  |
| `geo` | object \| null |  | Published latitude and longitude as {lat,lng}, when available. |
| `geoSlug` | string \| null |  | Search area slug, such as capital-federal or cordoba. |
| `location` | object \| null |  | Available neighborhood, city, region and country fields. |
| `locationText` | string \| null |  |  |
| `price` | number \| null |  |  |
| `currency` | string \| null |  |  |
| `expenses` | number \| null |  |  |
| `expensesCurrency` | string \| null |  | Currency of the advertised building fees, when provided. |
| `bedrooms` | number \| null |  |  |
| `bathrooms` | number \| null |  |  |
| `rooms` | number \| null |  |  |
| `garages` | number \| null |  | Number of parking spaces when published. |
| `expensesIncluded` | boolean \| null |  | Whether building fees are included, when specified. |
| `areaM2` | number \| null |  |  |
| `latitude` | number \| null |  |  |
| `longitude` | number \| null |  |  |
| `listingKind` | string \| null |  |  |
| `title` | string \| null |  |  |
| `description` | string \| null |  |  |
| `antiquity` | string \| null |  |  |
| `imageUrl` | string \| null |  |  |
| `images` | array |  |  |
| `features` | array |  | Property feature labels published in the listing. |
| `comments` | string \| null |  |  |
| `priceDifferences` | object \| array \| null |  |  |
| `postingCode` | string \| null |  | Listing code supplied by Zonaprop. |
| `hasVideo` | boolean \| null |  |  |
| `hasTour` | boolean \| null |  |  |
| `hasPlans` | boolean \| null |  |  |
| `modifiedDate` | string \| null |  |  |
| `usersViews` | number \| null |  | Listing view count when published and detail enrichment is enabled. |
| `publisherPremium` | boolean \| null |  | Whether the listing publisher is marked as premium. |
| `publisherRating` | number \| string \| null |  |  |
| `whatsapp` | boolean \| null |  | WhatsApp availability indicator; published numbers appear in phones. |
| `detailReady` | boolean \| null |  | Whether listing detail information was returned. |
| `searchUrl` | string \| null |  |  |
| `sourceLayer` | string \| null |  |  |
| `phones` | array |  | Published phone objects with value, type and an optional normalized e164 number; types are landline, mobile or whatsapp. |
| `emails` | array |  |  |
| `address` | object \| null |  |  |
| `person` | object \| null |  |  |
| `org` | object \| null |  | Agency or developer information: name, id, url, logo and premier when available; individual fields may be null. |
| `web` | object \| null |  |  |
| `leadSource` | string \| null |  |  |
| `leadReveal` | string \| null |  |  |
| `leadAbsences` | object \| null |  | Reasons for unavailable contact fields, keyed by field name. Each reason is not_on_list_page, not_verified, not_collected or gated, followed by an English note in parentheses. |
| `apiDetailUrl` | string \| null |  | Mobile API detail resource URL for this listing, when available. |
| `site` | string \| null |  | Source portal site code, such as ZPAR. |
| `online` | boolean \| null |  | Whether the listing is marked online by the source. |
| `statuses` | array |  | Published status labels for the listing. |
| `tags` | array |  | Published card and media tags for the listing. |
| `pills` | array |  | Highlight pills shown on the listing detail view. |
| `premier` | boolean \| null |  | Whether the listing carries a featured placement flag. |
| `hasWhatsapp` | boolean \| null |  | Whether WhatsApp contact is enabled on the listing card or preferences. |
| `dniRequired` | boolean \| null |  | Whether the advertiser requires an ID document for inquiries. |
| `listCardFlags` | object \| null |  | Card metadata flags such as internalCode, favorite, hasWhatsapp, premier and tags. |
| `publicationPlan` | string \| null |  | Published visibility tier or publication plan, when shown. |
| `beginDate` | string \| null |  | Publication period start timestamp, when provided. |
| `firstDateOnline` | string \| null |  | First published online timestamp, when provided. |
| `onHold` | boolean \| null |  | Whether the publication is marked on hold. |
| `floorPlans` | array |  | Published floor-plan image URLs, when available. |
| `videos` | array |  | Published embedded video URLs, when available. |
| `areaTotalM2` | number \| null |  | Total area in square metres, when published separately. |
| `areaCoveredM2` | number \| null |  | Covered area in square metres, when published separately. |
| `disposition` | string \| null |  | Unit disposition (such as front or internal), when published. |
| `luminosity` | string \| null |  | Natural light rating, when published. |
| `orientation` | string \| null |  | Compass orientation, when published. |
| `realEstateSubtype` | string \| null |  | Specific property subtype description, when available. |
| `postingType` | string \| null |  | Source posting classification string, such as PROPERTY or DEVELOPMENT. |
| `unitsQuantity` | string \| null |  | Advertised unit count summary text for developments. |
| `unitsTotalAreaRange` | string \| null |  | Advertised total area range text across units. |
| `unitsRoomsRange` | string \| null |  | Advertised room count range text across units. |
| `unitsGaragesRange` | string \| null |  | Advertised parking space range text across units. |
| `unitsBathroomRange` | string \| null |  | Advertised bathroom count range text across units. |

## Sample preview

All 2 rows of the free sample, one column per line; personal contact columns removed and emails masked. [Full sample CSV](https://shop.opendata.best/samples/zonaprop-listings.csv)

| Column | Row 1 | Row 2 |
|---|---|---|
| `listingId` | EXAMPLE10481234 | EXAMPLE20489901 |
| `title` | Departamento 3 ambientes con balcón | Casa con jardín cerca de la playa |
| `operation` | alquiler | alquiler-temporal |
| `propertyType` | departamentos | casas |
| `price` | 650000 | 120000 |
| `currency` | ARS | ARS |
| `expenses` | 95000 |  |
| `rooms` | 3 | 4 |
| `bedrooms` | 2 | 3 |
| `bathrooms` | 1 | 2 |
| `areaM2` | 65 | 140 |
| `locationText` | Palermo, Capital Federal | Playa Grande, Mar del Plata |
| `org` | Example Propiedades | Sample Inmobiliaria |
| `listingUrl` | https://www.zonaprop.com.ar/propiedades/clasificado/alclapin-example-EXAMPLE104… | https://www.zonaprop.com.ar/propiedades/clasificado/tclapin-sample-EXAMPLE20489… |

Prices keep the listing's own currency; contacts appear only where the listing publishes them.

## Use it from Claude and Gemini

Not on the OpenData MCP server yet; Claude and Gemini can run `lentic_clockss/zonaprop-scraper` through the [Apify MCP server](https://docs.apify.com/platform/integrations/mcp).

**Prompt to collect data**

```text
Use the OpenData MCP server to collect Zonaprop Argentina Listings data. Request: capital-federal, For sale (venta), Apartments (departamentos), Order of results: Newest (recientes). Return up to 20 rows (one row per entity) as a table with these columns: listingId, title, operation, propertyType, price, currency, expenses, rooms, bedrooms, bathrooms. Tell me how many rows were delivered and what they cost before showing them.
```

**Prompt to analyse the CSV**

```text
I attached a CSV export of Zonaprop Argentina Listings (14 columns, one row per entity). Compare asking price per square meter within one currency. Filter rooms (ambientes) to match a buyer's brief. Compare rents and building fees across neighborhoods. Use only the values in the file and point out empty columns instead of guessing. Note: Prices keep the listing's own currency; contacts appear only where the listing publishes them.
```

## n8n, Clay and Make

All three run `lentic_clockss/zonaprop-scraper` with your Apify token; cap spending with `maxTotalChargeUsd`.

**Apify API**

```bash
curl -X POST "https://api.apify.com/v2/acts/lentic_clockss~zonaprop-scraper/run-sync-get-dataset-items?maxTotalChargeUsd=1" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"geo": "capital-federal", "operation": "alquiler", "propertyType": "departamentos", "maxResults": 3}'
```

**n8n**: Apify node ([integration docs](https://docs.apify.com/platform/integrations/n8n)) → *Run an Actor and get dataset* → Actor `lentic_clockss/zonaprop-scraper` → paste the example input. Or the [n8n-nodes-opendata-actors](https://github.com/kaneliu120/n8n-nodes-opendata-actors) community node with *Max Total Charge (USD)* (`maxTotalChargeUsd`, default $1).

**Clay**: *Run Apify Actor* ([Clay × Apify](https://www.clay.com/integrations/data-provider/apify)); replace the `{{…}}` placeholder with a column reference.

```json
{
  "actorId": "lentic_clockss/zonaprop-scraper",
  "input": {
    "geo": "capital-federal",
    "operation": "alquiler",
    "propertyType": "departamentos",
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

### How much does it cost to scrape Zonaprop?

The Actor uses pay-per-event pricing. The start event costs $0.005 per GB of allocated memory, with a minimum of one event. At the default **512 MB**, a normal run start costs **$0.005**. Platform usage is included in these event prices.

| Apify plan | Start at 512 MB | Price per row | Price per 1,000 rows |
| --- | --- | --- | --- |
| Free | $0.005 | $0.003 | $3.00 |
| Starter | $0.005 | $0.003 | $3.00 |
| Scale | $0.005 | $0.0026 | $2.60 |
| Business | $0.005 | $0.0022 | $2.20 |
| Platinum | $0.005 | $0.0020 | $2.00 |
| Diamond | $0.005 | $0.0016 | $1.60 |

- `maxResults` applies to each URL, or to the single `geo` search when no URLs are supplied. Requests above 70 are collected in parts of 70, up to the input maximum of 200.
- Property and development rows share that allowance. Detail enrichment does not create an extra billed row.
- Free Apify plan users are limited to 200 rows per run and 10 runs of this Actor. These are developer-set limits; paid plans remove the 10-run cap, not event charges.
- Set **Maximum cost per run** (`maxTotalChargeUsd` in the API) to cap total charges across inputs.
- The Apify Free plan includes **$5.00** in monthly usage credit (about **1,666 rows** at `$0.003` per row across Free-plan runs capped at 200 rows per run).

Example: two search URLs delivering 5 rows each cost `10 × $0.003 + $0.005 = $0.035` on the Free plan, assuming one start at 512 MB. A run delivering zero rows has no row charge, but still has the start fee.

### Limitations

- Only Argentine city or province searches are covered, not nationwide searches, and an unrecognized area returns an empty file.
- Prices keep their original currency without conversion and are asking prices, not completed sales.
- Pasted listing links, new-development project choices, map pages, agency directories and inquiry submissions are excluded.
- You can order 1 to 70,000 rows, with contacts included only when published.

- Argentina's `zonaprop.com.ar` only; related websites in other countries are outside scope.
- Listing availability changes. No fixed count, complete national inventory or current coverage of every neighborhood is guaranteed.
- Sort preferences may not affect every search.
- Developments may lack prices, contacts or unit-level details.
- Personal broker names and agent social profiles are not supplied as verified individual contacts. Agency information is separate.
- Asking prices are not completed sale prices, and currencies are not converted.
- A plain (not graceful) abort stops the run immediately and delivers nothing.

## FAQ

**What information is in the Zonaprop listings file?**

Each row describes a property with its type, sale or rental status, location and listing link. You can compare asking prices and currencies, building fees called expensas, room counts and area in square meters. Published agency or owner names, phone numbers, emails and WhatsApp availability may be included. For private-owner listings, the published name and phone can be the owner’s.

**How do I choose the area and operation for a Zonaprop order?**

Enter one Argentine city or province as written in Zonaprop's web address, such as capital-federal, cordoba or mar-del-plata (plain names such as Mar del Plata or CABA are converted; a nationwide search is not offered). Pick For sale (venta), For rent (alquiler) or Short-term rent (alquiler temporal) and a property type: Apartments (departamentos), Houses (casas), Land (terrenos), Horizontal property unit (PH) or All property types (inmuebles). You may also set Order of results, for example Price: low to high (precio ascendente) or Newest (recientes); left empty, Zonaprop's own order is used.

**Are Zonaprop prices converted to one currency?**

No. Each row keeps the listing's own currency in the currency column, and prices are asking prices, not completed sales. Coverage is Argentina only, from public zonaprop.com.ar pages; map pages, agency directories and inquiry forms are not included. You can order 1 to 70,000 rows.

**Can I compare rent plus expensas across barrios in Capital Federal on Zonaprop?**

Yes. Order capital-federal with For rent (alquiler) and Apartments (departamentos), then set the row count. Compare monthly rent and building fees alongside room counts and area in square meters before shortlisting. Group by neighborhood to compare locations. Divide price by area within one currency to compare price per square meter.

**How soon is a Zonaprop order delivered?**

Each Zonaprop order is a live search run after payment, not a saved list. Most orders arrive within 24–48 hours of payment and all within 72 hours; download the file from the order page. If your area and operation match fewer listings than the rows you paid for, the amount for the missing rows is credited to your account balance automatically, or kept with a guest order until you sign in.

**Is it legal to scrape Zonaprop?**

Public availability does not automatically authorize every use. Follow Zonaprop's terms and applicable data protection law. You are responsible for a lawful basis when processing personal data, including contact details.

**Why did my run end as ABORTED?**

Runs no longer pause as ABORTED when the timeout is too short; they end SUCCEEDED with partial results, as described above. ABORTED means the run was aborted. Use Abort gracefully to keep the rows collected so far and get a cursor.

**How many results can I get?**

Request 1–200 rows per input with maxResults . Actual delivery depends on available listings, your spending cap and Free-plan limits. Overlapping URLs can produce fewer unique rows.

**Why are some fields empty?**

Listings do not publish every field. Details may be unavailable, or scrapeDetails may be off. Check leadAbsences for missing contact information; a missing value is not a zero price or proof that an amenity is absent.

**Why do `leadAbsences` reasons look different from earlier runs?**

From November 2026 each reason is an English code and a note, such as not_verified (no agent name in the listing detail) . Earlier values started with absent , gated or not_verified . Filter on the code before the parenthesis: Rows Field Earlier value (JSON-escaped) New code Search results only, including rows with detailError Every field Any not_on_list_page Detail read phones "gated JSON-LD \u65e0 telephone\uff1bVer tel\u00e9fono \u4e3a\u8be2\u76d8\u95f8\u95e8" ; development rows "gated \u697c\u76d8 JSON-LD \u65e0 telephone\uff1bVer tel\u00e9fono \u4e3a\u8be2\u76d8\u95f8\u95e8" gated Detail read emails "absent consultas@consumidor.gob.ar \u4e3a\u5e73\u53f0/\u653f\u5e9c\u4fe1\u7bb1\uff0c\u975e\u7ecf\u7eaa\u4eba" or "absent contact_info \u672a\u8fd4\u56de listing email" not_verified Detail read phones "absent contact_info \u672a\u8fd4\u56de listing phone" not_verified Detail read person "absent \u8bbf\u5ba2\u9875\u53ea\u89c1\u673a\u6784\u540d\uff0c\u4e0d\u89c1\u4e2a\u4eba\u7ecf\u7eaa\u4eba" not_verified Detail read socials "absent \u54c1\u724c sameAs \u5c5e Zonaprop\uff0c\u4e0d\u662f\u7ecf\u7eaa\u4eba" not_verified Detail read geo "absent \u901a\u9053\u5e94\u6709 postingGeolocation \u4f46\u672a\u53d6\u5230" not_verified Detail read org "absent HTML \u65e0\u673a\u6784\u94fe" not_verified Detail read address.street "absent JSON-LD/locationText \u65e0 streetAddress" not_verified Detail read phones , emails "not_verified contact_circuit_open" or "not_verified contact_fetch_failed" not_collected

**Can I get phone numbers and street addresses?**

Yes, when published. Keep scrapeDetails enabled. WhatsApp numbers can appear in phones with type whatsapp ; the separate whatsapp field is an indicator. The Actor does not submit inquiry forms to obtain additional contacts.

**Can I scrape map pages?**

No. Use search or listing URLs, not addresses ending in -map.html . Agency-directory pages such as /inmobiliarias.bum are also unsupported.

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
- [Zoopla UK Property Listings | Sale, Rent & Sold Prices](zoopla-co-uk.md)
- [Zumper US Rental Listings | Rent Ranges, Beds & Phones](zumper-com.md)

_Generated 2026-11-30 from the live shop catalog, the Actor schemas and README, and the channel configs. Every link returned HTTP 200 when generated._
