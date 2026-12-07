# Properati Colombia Sale & Rent Listings | Prices & Area

**Properati 哥伦比亚租售房源｜挂牌价与面积**

Real estate / 房产 · Source: properati.com.co · Full web page: [https://kaneliu120.github.io/datasets/properati-com-co/](https://kaneliu120.github.io/datasets/properati-com-co/)

A spreadsheet of one Colombian city's Properati listings for sale (venta) or rent (arriendo), from a live search run for your order, one row per listing.

| | |
|---|---|
| Coverage | Colombian homes, apartments, lots and offices for sale or rent from Properati.com.co, one row per entity. |
| Collection modes | City search, Listing details |
| Row contract | 1 row = 1 entity. Each row is one Properati listing for the Colombian city, sale or rental option and Property type you choose. |
| Output fields | 17 documented; free sample has 11 columns |
| Order size | 1–100,000 rows per shop order (default 200) |

## Where to get it

| Channel | Link |
|---|---|
| OpenData Shop | [Order as CSV or Excel (English product page)](https://shop.opendata.best/products/properati-listings) |
| OpenData Shop | [中文商品页](https://shop.opendata.best/products/properati-listings?lang=zh) |
| Free sample | [Online sample preview](https://shop.opendata.best/samples/properati-listings) |
| Free sample | [Download the sample CSV (no login)](https://shop.opendata.best/samples/properati-listings.csv) |
| Claude | [Connect Claude to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-claude) |
| Gemini | [Connect Gemini CLI to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-gemini) |
| MCP gateway | [OpenAPI description of this source's MCP tool](https://ai.opendata.best/s/properati-com-co/openapi.json) |
| Apify Store | [Apify Actor properati-scraper](https://apify.com/lentic_clockss/properati-scraper) |
| x402 (USDC on Base) | [OpenAPI description, pay per row without an account](https://x402.opendata.best/s/properati-com-co/openapi.json) |
| RapidAPI | [RapidAPI listing (Regional Property Data team)](https://rapidapi.com/opendata-best-regional-property-data/api/properati-colombia-property-listings-data) |
| APIHub.io gateway | [OpenAPI 3.0 description of the APIHub.io gateway](https://ah-properati-com-co.opendata.best/s/properati-com-co/openapi.json) |
| n8n | [n8n-nodes-opendata-actors (OpenData Catalog node, source properati-com-co)](https://www.npmjs.com/package/n8n-nodes-opendata-actors) |
| Wiki | [Encyclopedia article for this Actor / Worker](https://kaneliu120.github.io/wiki/actors/properati-com-co/) |
| Wiki | [Directory of all public Apify Actors and Workers](https://kaneliu120.github.io/wiki/apify-actors/) |
| Hugging Face | [Sample CSV on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/samples/properati-listings.csv) |
| Hugging Face | [Product documentation on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/products/properati-com-co.md) |
| Web page | [https://kaneliu120.github.io/datasets/properati-com-co/](https://kaneliu120.github.io/datasets/properati-com-co/) |

MCP endpoint for this source: `https://ai.opendata.best/s/properati-com-co/mcp` · all sources: `https://ai.opendata.best/mcp` (MCP clients only).

x402 pay-per-call endpoint: `https://x402.opendata.best/s/properati-com-co/v1/search` (402 quote, USDC on Base).

## Overview

You get a file with one row per listing, read from public Properati search results for the Colombian city you choose. You can compare homes and other property for sale or rent.

Each listing describes the property type and locality. Asking prices and currency sit alongside bedroom and bathroom counts and floor area. Links take you back to the listings. Choose Add published phones, agency and address to include published phone and WhatsApp numbers, agency names, street addresses and photos.

The search covers the 15 Colombian cities on the form.

### What the file contains

- **Property and neighborhood.** You can see the property type, locality and sale or rental status, with a link back to the listing.
- **Price and home size.** You can compare asking prices and currencies alongside bedroom and bathroom counts and floor area.
- **Published contacts and photos.** With Add published phones, agency and address selected, you get published phone and WhatsApp numbers, agency names, street addresses and photos when available.

### What does Properati Scraper do?

Properati Scraper collects publicly available property listings. Use a Colombian city search, or supply listing links from `properati.com.co`, `properati.com.ar`, `properati.com.pe` or `properati.com.ec`. Each row is one property listing, not one agency or search page.

- **City search:** fill `geo` and choose sale or rent, property type and bedroom count.
- **Listing details:** fill `detailUrls` with existing listing links. Several links share a run.
- **Detail enrichment:** `enrichDetails` adds available contact and property details to search rows. It is off by default and updates the same row, with no separately billed row.

The form offers Colombian cities. Use direct listing links for the other three markets; their fields can differ.

### What data can you extract from Properati?

Search and detail results share one listing format. Optional fields depend on what each listing shows. Examples are illustrative.

| Field | Description | Example |
| --- | --- | --- |
| `listingId` | Listing identifier from its link | `REPLACE_WITH_LISTING_ID` |
| `url` | Link to the individual listing | `https://www.properati.com.co/detalle/REPLACE_WITH_LISTING_ID` |
| `title` | Listing title | `Apartment for sale in Bogotá` |
| `name` | Display name; may fall back to the listing ID | `Apartment for sale in Bogotá` |
| `type` | Property type used in the dataset preview | `apartamento` |
| `status` | Listing record status, not a transaction confirmation | `listed` |
| `country` | Country code for the listing's market | `CO` |
| `authority` | Source domain without the subdomain prefix | `properati.com.co` |
| `priceText` | Price as displayed | `$ 450.000.000` |
| `priceAmount` | Numeric asking price when readable | `450000000` |
| `currency` | Currency of the displayed price | `COP` |
| `localityLabel` | Location label on a search result | `Bogotá` |
| `bedrooms` | Bedroom count | `2` |
| `bathrooms` | Bathroom count | `2` |
| `areaText` | Property size with source units | `70 m²` |
| `operation` | Sale or rent label; wording can vary by market | `venta` |
| `propertyType` | Source property category | `apartamento` |
| `phones` | Available detail-page contacts with type labels | `[{"value":"+1 555 0100","type":"mobile"}]` |
| `address` | Available address components | `{"street":"Example Street 123","country":"CO"}` |
| `geo` | City slug in search rows; coordinates in detail rows when available | `{"lat":4.6,"lng":-74.1}` |
| `org` | Agency information, not the name of an individual | `{"name":"Example Agency"}` |
| `web.socials` | Available social contact entries, including WhatsApp | `[{"type":"whatsapp","value":"+1 555 0100"}]` |
| `images` | Listing photo URLs | `["https://example.com/property.jpg"]` |
| `stratum` | Property stratum when present on a detail page | `4` |
| `constructionYear` | Construction year when shown | `2018` |
| `floor` | Floor number when shown | `3` |
| `leadAbsences` | Reasons when `phones`, `emails`, `web.socials` or the street address is empty | `{"emails": "not_verified (…)"}` |
| `scrapedAt` | Collection timestamp | `2026-10-24T00:00:00Z` |

Search-only rows do not supply phone numbers. Detail contacts may include `phones` entries with `type` set to `whatsapp`. Agency names belong in `org`, while `person` remains empty. The Actor does not provide email addresses. An empty field does not prove the feature is absent.

### How to scrape Properati

1. Open Properati Scraper in Apify Console.
2. Fill `geo` for a city search, or paste listing links into `detailUrls`.
3. Set `maxResults` to `3` for a first sample. Leave `searchType` on `auto`.
4. Click **Start** and wait for the run to finish.
5. Download the dataset, or read it through the API.

Empty input `{}` starts an example search for Bogotá apartments for sale, capped at 3 rows using the form's sample values. It is a normal billed run, not a free preview. One filled target field selects its mode. With `auto`, listing links take priority over `geo`.

#### City search

Choose a `geo` slug from the form, such as `bogota-d-c-colombia`. Use `operation` values `venta` for sale or `arriendo` for rent. `bedrooms` adds a bedroom filter. `page` and `maxPages` request a starting page and count; inventory or the row limit can end collection sooner.

#### Listing details

Copy current `/detalle/` links from Properati search results into `detailUrls`, replacing the example placeholder. Links from the four supported country domains are accepted; subdomains are normalized and query strings removed. Duplicates create no extra rows. `enrichDetails` enriches search rows only.

### What you can do with it

- Sort by asking price to see the lowest prices first.
- Filter by neighborhood to compare listings within the city.
- Filter bedrooms and bathrooms to match a specific home size.

### Why use this Properati scraper?

- **Row-based billing.** Listing charges apply to delivered rows, not failed page attempts. The start fee still applies.
- **Keep delivered results.** A run reaching its timeout delivers the rows collected so far and gives a cursor to continue.
- **Readable input errors.** Validation errors name the field and suggest a fix.
- **Source-based values.** Missing contact details stay empty; a missing title falls back to the listing ID.
- **Several listing inputs.** Supply multiple detail links in one run.
- **No proxy configuration.** You do not need to set up proxies.

## 中文说明

每条是一处 Properati 房源，对应你选择的哥伦比亚城市、出售或出租选项和“房产类型”。你可以比较挂牌价和住房面积，也可选择补充公开联系方式及照片。

你会得到一份文件，每条是一处房源，来自你所选哥伦比亚城市的 Properati 公开搜索结果。你可以比较出售或出租的住宅及其他房产。

每条房源描述房产类型和所在片区，包含挂牌价、币种、卧室数、浴室数和建筑面积，并附链接供你返回房源页面。选择“补充公开的电话、中介和地址”，即可加入已公开的电话和 WhatsApp 号码、中介名称、街道地址及照片。

搜索覆盖表单中的 15 座哥伦比亚城市。

- **房产与街区**：你可以查看房产类型、所在片区和出售或出租状态，并通过链接返回房源。
- **价格与住房大小**：你可以结合卧室数、浴室数和建筑面积，比较挂牌价和币种。
- **公开联系方式与照片**：勾选“补充公开的电话、中介和地址”后，有提供时会包含已公开的电话和 WhatsApp 号码、中介名称、街道地址及照片。

**用法**

- 按挂牌价排序，先看价格较低的房源。
- 按街区筛选，比较城市内的房源。
- 筛选卧室和浴室数量，匹配特定住房大小。

**限制**

- 每笔订单覆盖 15 座哥伦比亚城市中的一座，不含阿根廷、秘鲁或厄瓜多尔，不接受粘贴房源链接。
- 电话和街道地址需勾选详情选项；公开号码可能属于中介或私人业主，不包含邮箱。
- 不包含仅在地图上显示的结果、开发项目或提交联系表单。
- 可要 1 至 100,000 条，价格为挂牌价而非成交价。

## Input parameters

All 12 parameters of the Apify Actor `lentic_clockss/properati-scraper` (from its input schema).

| Parameter | Title | Type | Default / allowed | What it does |
|---|---|---|---|---|
| `searchType` | Search type | string | default `"auto"`; one of `auto`, `search`, `detail` | Use Auto to select listing details when links are supplied, or a city search otherwise. For Argentina, Peru and Ecuador, provide existing listing links in Detail URLs. |
| `geo` | City | string | one of `bogota-d-c-colombia`, `medellin-antioquia`, `cali-valle-del-cauca`, `barranquilla-atlantico`, `cartagena-bolivar`, `bucaramanga`, `pereira`, `santa-marta`, `cucuta-norte-de-santander-colombia`, `manizales-caldas`, `armenia-quindio1`, `villavicencio`, `ibague-tolima-colombia`, `pasto`, `neiva` | Select one Colombian city for a search. With Auto, listing links take priority over the city; leaving both targets empty starts the 3-row Bogotá example. |
| `detailUrls` | Detail URLs | array | — | Paste existing Properati /detalle/ listing links from Colombia, Argentina, Peru or Ecuador. These links are collected instead of a city search; use current links copied from search results. |
| `maxResults` | Maximum rows per city or listing URL | integer | default `70`; 1–200 | Maximum billed listing rows per city search or detail URL, default 70; larger requests are collected in parts of up to 70 within the run cost limit. Free Apify plan: up to 200 rows per run and 10 runs. |
| `propertyType` | Property type | string | default `"apartamento"`; one of `apartamento`, `casa`, `lote`, `oficina`, `local`, `bodega`, `finca`, `consultorio`, `parqueadero`, `habitacion`, `penthouse`, `casa-campestre`, `apartaestudio` | Choose the property category to search, such as apartments or houses. Available listings depend on the selected city and operation. |
| `operation` | Sale or rent | string | default `"venta"`; one of `venta`, `arriendo` | Select sale (venta) or rent (arriendo) for Colombian city searches. |
| `bedrooms` | Bedrooms | integer | 1–20 | Filter the city search by bedroom count, from 1 to 20. Leave empty to search without this filter. |
| `maxPages` | Search page count | integer | default `1`; 1–20 | Requested number of search pages, from 1 to 20. Collection may end sooner when the row limit is reached or no more listings are available. |
| `page` | Start page | integer | default `1`; 1–20 | First search page to request, from 1 to 20. Use 1 to begin at the first page. |
| `enrichDetails` | Add listing details | boolean | default `false` | Add available phone numbers, addresses, agency information and photos to search rows. Off by default; enrichment updates the same listing row rather than adding a separately billed row. |
| `workerBaseUrl` | Developer test setting | string | default `""` | Leave empty. Used only by the developer for testing. |
| `cursor` | Continue from cursor | string | — | Continue a run that stopped at its time limit or was aborted gracefully: paste RUN_SUMMARY.nextCursor from that run and keep the rest of the input the same. A cursor works once and is valid for 6 hours. Usually leave empty. |

### Example input

**Example input**

```json
{
  "geo": "bogota-d-c-colombia",
  "operation": "venta",
  "propertyType": "apartamento",
  "bedrooms": 2,
  "enrichDetails": true,
  "maxResults": 3
}
```

**Example input**

```json
{
  "detailUrls": [
    "https://www.properati.com.co/detalle/REPLACE_WITH_LISTING_ID"
  ],
  "maxResults": 1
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
| `url` | string \| null |  |  |
| `title` | string \| null |  |  |
| `priceText` | string \| null |  |  |
| `priceAmount` | integer \| null |  |  |
| `currency` | string \| null |  |  |
| `localityLabel` | string \| null |  |  |
| `bedrooms` | integer \| null |  |  |
| `bathrooms` | integer \| null |  |  |
| `areaText` | string \| null |  |  |
| `operation` | string \| null |  |  |
| `propertyType` | string \| null |  |  |

## Sample preview

All 2 rows of the free sample, one column per line; personal contact columns removed and emails masked. [Full sample CSV](https://shop.opendata.best/samples/properati-listings.csv)

| Column | Row 1 | Row 2 |
|---|---|---|
| `listingId` | EXAMPLE-10481234 | EXAMPLE-20489901 |
| `title` | Apartamento en venta en Chapinero | Casa en arriendo en Laureles |
| `operation` | venta | arriendo |
| `propertyType` | apartamento | casa |
| `priceAmount` | 450000000 | 4800000 |
| `currency` | COP | COP |
| `localityLabel` | Chapinero, Bogotá | Laureles, Medellín |
| `bedrooms` | 2 | 3 |
| `bathrooms` | 2 | 2 |
| `areaText` | 70 m² | 140 m² |
| `url` | https://www.properati.com.co/detalle/EXAMPLE-10481234 | https://www.properati.com.co/detalle/EXAMPLE-20489901 |

Email addresses and listings outside Colombia are not included; phones and street addresses require the detail option and appear only where published.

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
Use the OpenData MCP server to collect Properati Colombia Sale & Rent Listings data. Request: City in Colombia: Bogotá, For sale or for rent: For sale (venta), Property type: Apartment (apartamento). Return up to 20 rows (one row per entity) as a table with these columns: listingId, title, operation, propertyType, priceAmount, currency, localityLabel, bedrooms, bathrooms, areaText. Tell me how many rows were delivered and what they cost before showing them.
```

**Prompt to analyse the CSV**

```text
I attached a CSV export of Properati Colombia Sale & Rent Listings (11 columns, one row per entity). Sort by asking price to see the lowest prices first. Filter by neighborhood to compare listings within the city. Filter bedrooms and bathrooms to match a specific home size. Use only the values in the file and point out empty columns instead of guessing. Note: Email addresses and listings outside Colombia are not included; phones and street addresses require the detail option and appear only where published.
```

## n8n, Clay and Make

All three run `lentic_clockss/properati-scraper` with your Apify token; cap spending with `maxTotalChargeUsd`.

**Apify API**

```bash
curl -X POST "https://api.apify.com/v2/acts/lentic_clockss~properati-scraper/run-sync-get-dataset-items?maxTotalChargeUsd=1" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"geo": "bogota-d-c-colombia", "operation": "venta", "propertyType": "apartamento", "bedrooms": 2, "enrichDetails": true, "maxResults": 3}'
```

**n8n**: Apify node ([integration docs](https://docs.apify.com/platform/integrations/n8n)) → *Run an Actor and get dataset* → Actor `lentic_clockss/properati-scraper` → paste the example input. Or the [n8n-nodes-opendata-actors](https://github.com/kaneliu120/n8n-nodes-opendata-actors) community node with *Max Total Charge (USD)* (`maxTotalChargeUsd`, default $1).

**Clay**: *Run Apify Actor* ([Clay × Apify](https://www.clay.com/integrations/data-provider/apify)); replace the `{{…}}` placeholder with a column reference.

```json
{
  "actorId": "lentic_clockss/properati-scraper",
  "input": {
    "geo": "bogota-d-c-colombia",
    "operation": "venta",
    "propertyType": "apartamento",
    "bedrooms": 2,
    "enrichDetails": true,
    "maxResults": 3,
    "detailUrls": [
      "{{Detail URLs}}"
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

### How much does it cost to scrape Properati?

The Actor uses pay-per-event pricing. One start event costs $0.005 per GB of run memory, with at least one. The default 512 MB therefore costs $0.005 to start. Platform usage is included.

| Apify plan | Start fee at 512 MB | Price per row | Price per 1,000 rows |
| --- | --- | --- | --- |
| Free | $0.005 | $0.003 | $3.00 |
| Starter | $0.005 | $0.0027 | $2.70 |
| Scale | $0.005 | $0.0024 | $2.40 |
| Business | $0.005 | $0.0021 | $2.10 |
| Platinum | $0.005 | $0.0021 | $2.10 |
| Diamond | $0.005 | $0.0021 | $2.10 |

- `maxResults` applies to each input: a city search or detail URL. Its default is 70 and its maximum is 200; larger requests are collected in parts of up to 70 rows.
- A detail URL identifies one listing, so a higher row limit does not multiply it.
- Free-plan runs are capped at 200 rows, and this Actor allows 10 runs for free-plan users.
- Set **Maximum cost per run** in the run options (`maxTotalChargeUsd` in the API) to cap the whole run's charge. It is not an input field.
- The Free plan includes **$5.00** in monthly usage credit (about **1,666 rows** at `$0.003` per row across Free-plan runs capped at 200 rows).

Example: a default-memory run delivering 3 rows on the Free plan costs `3 × $0.003 + $0.005 = $0.014`. A no-match run has no row charge, but the start fee still applies.

### Limitations

- Each order covers one of 15 Colombian cities, not Argentina, Peru or Ecuador, and pasted listing links are not accepted.
- Phones and street addresses need the detail option; published numbers may belong to agencies or private owners, and email addresses are excluded.
- Map-only results, development projects and contact-form submissions are excluded.
- You can order 1 to 100,000 rows, and prices are asking prices rather than completed sales.

- No independent map results, development-project mode or contact-form submission.
- Only the four named Properati country domains are accepted for detail links; other portals are outside scope.
- City and property-type options do not guarantee current inventory; start small.
- Search and detail rows can use different shapes for `geo`; handle a city string, a coordinate object or an empty value.
- Addresses, phone numbers and agency details are conditional. Image lists are limited to 40 URLs per listing.
- Prices are asking prices, not completed-sale values. A removed or changed listing can reduce rows delivered.
- A plain (not graceful) abort stops the run immediately and delivers nothing.

## FAQ

**What information is in the Properati listings file?**

Each row describes a listing with its property type, sale or rental status and locality. You can compare asking prices and currency with bedroom and bathroom counts and floor area, then open the listing link. With Add published phones, agency and address ticked, you also get published phone and WhatsApp numbers, agency names, street addresses and photos when available. Numbers can belong to an agency or private owner. Email addresses are not provided.

**How do I choose the city and property type for a Properati order?**

Pick one Colombian city from the list, such as Bogotá, Medellín, Cali, Barranquilla or Cartagena (15 in all), then For sale (venta) or For rent (arriendo) and a Property type such as Apartment (apartamento), House (casa), Plot of land (lote) or Office (oficina). Number of bedrooms and Add published phones, agency and address are optional.

**Can I get Properati listings from several cities or outside Colombia?**

One city per order: place separate orders for other cities. Searches cover the 15 Colombian cities in the form; Properati listings from other countries are not offered. Prices are asking prices, not completed sales. Rows can be ordered from 1 to 100,000; map results and development projects are not included.

**Can I refresh the prices of Properati listings I already track?**

Only by ordering the same search again: pasting saved listing links is not part of this form. Order the same city, sale or rental option and property type, then match the new rows to your saved listings by listing number or link. Compare asking prices and currencies with the figures you noted before. Listings no longer in the search will not appear.

**How soon does a Properati order arrive?**

Each Properati order runs a live search after payment, not a saved list, so asking prices reflect collection time. Most orders arrive within 24–48 hours of payment and all within 72 hours; download the file from the order page. If your city, property type and bedrooms match fewer listings than the rows you paid for, the missing rows are credited to your account balance automatically.

**Is it legal to scrape Properati?**

This Actor collects public data. You are responsible for the site's terms and applicable data protection law. Public availability does not remove privacy obligations; processing contact data requires a lawful basis.

**Why did my run end as ABORTED?**

Runs no longer pause as ABORTED when the timeout is too short; they end SUCCEEDED with partial results, as described above. ABORTED means the run was aborted. Use Abort gracefully to keep the rows collected so far and get a cursor.

**How many results can I get?**

Set maxResults between 1 and 200 per input. Free-plan runs have a 200-row cap and a 10-run allowance. Fewer rows can be returned when inventory is exhausted, links are unavailable or the cost cap is reached.

**Why are some fields empty?**

A listing may omit the price, size, address or contact information. Search-only rows have no phone numbers; use detail links or enrichment when those fields matter. Emails are not provided. Missing values are not estimates or zero. leadAbsences gives the reason when phones , emails , web.socials or the street address is empty: not_verified ( ) when the Actor did not read or find it, not_on_list_page ( ) when read only on the detail page, and gated ( ) when WhatsApp asks for an email or phone first.

**Why do `leadAbsences` reasons differ from earlier runs?**

Rows before 2026-11-13 08:49 UTC used Chinese labels, shown JSON-escaped, and a quality block that marked emails and web.socials as not_present ; the Actor no longer writes quality . Before Since "\u672a\u9a8c\u8bc1" ( phones , address ) not_verified ( ) "\u672c\u7ad9\u65e0\uff1a " ( emails , web.socials ) not_verified ( ) , or not_on_list_page ( ) for web.socials on search rows "\u95f8\u95e8\u9501" ( web.socials on detail rows) gated ( )

**Why did my run stop with a proxy message?**

"No proxy is available for this run." and "New runs are paused until the live proxy configuration is confirmed." mean the Actor could not start, so no rows are delivered. Start the run again later. Before 2026-11-13 08:49 UTC the first message ended with is required for curl provider. and the second was in Chinese, beginning "\u5b9e\u65f6\u4ee3\u7406\u914d\u7f6e" (JSON-escaped).

**Can I scrape markets outside Colombia?**

Use detailUrls from Properati Argentina, Peru or Ecuador. The city dropdown is Colombian. searchType=other-tld is rejected, as are map and projects .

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
