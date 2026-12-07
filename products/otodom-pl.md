# Otodom Poland Property Listings | Sale & Rent

**Otodom 波兰房源｜出售与出租**

Real estate / 房产 · Source: otodom.pl · Full web page: [https://kaneliu120.github.io/datasets/otodom-pl/](https://kaneliu120.github.io/datasets/otodom-pl/)

This page offers public Otodom.pl residential listings from Poland as a CSV, collected for the city or voivodeship and the For sale (sprzedaż) or For rent (wynajem) option you choose.

| | |
|---|---|
| Coverage | Polish property listings from Otodom.pl with prices in PLN, area, rooms, primary/secondary market and agencies, one row per entity. |
| Collection modes | Sale and rent, Listing URLs, Developer profiles, Agency profiles |
| Markets (3) | All markets, Primary market, Secondary market |
| Row contract | 1 row = 1 entity. Each row is one public Otodom.pl home listing in Poland. |
| Output fields | 17 documented; free sample has 10 columns |
| Order size | 1–100,000 rows per shop order (default 200) |

## Where to get it

| Channel | Link |
|---|---|
| OpenData Shop | [Order as CSV or Excel (English product page)](https://shop.opendata.best/products/otodom-listings) |
| OpenData Shop | [中文商品页](https://shop.opendata.best/products/otodom-listings?lang=zh) |
| Free sample | [Online sample preview](https://shop.opendata.best/samples/otodom-listings) |
| Free sample | [Download the sample CSV (no login)](https://shop.opendata.best/samples/otodom-listings.csv) |
| Claude | [Connect Claude to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-claude) |
| Gemini | [Connect Gemini CLI to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-gemini) |
| MCP gateway | [OpenAPI description of this source's MCP tool](https://ai.opendata.best/s/otodom-pl/openapi.json) |
| Apify Store | [Apify Actor otodom-scraper](https://apify.com/lentic_clockss/otodom-scraper) |
| x402 (USDC on Base) | [OpenAPI description, pay per row without an account](https://x402.opendata.best/s/otodom-pl/openapi.json) |
| RapidAPI | [RapidAPI listing (Regional Property Data team)](https://rapidapi.com/opendata-best-regional-property-data/api/otodom-poland-property-listings-data) |
| APIHub.io gateway | [OpenAPI 3.0 description of the APIHub.io gateway](https://ah-otodom-pl.opendata.best/s/otodom-pl/openapi.json) |
| n8n | [n8n-nodes-opendata-actors (OpenData Catalog node, source otodom-pl)](https://www.npmjs.com/package/n8n-nodes-opendata-actors) |
| Wiki | [Encyclopedia article for this Actor / Worker](https://kaneliu120.github.io/wiki/actors/otodom-pl/) |
| Wiki | [Directory of all public Apify Actors and Workers](https://kaneliu120.github.io/wiki/apify-actors/) |
| Hugging Face | [Sample CSV on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/samples/otodom-listings.csv) |
| Hugging Face | [Product documentation on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/products/otodom-pl.md) |
| Web page | [https://kaneliu120.github.io/datasets/otodom-pl/](https://kaneliu120.github.io/datasets/otodom-pl/) |

MCP endpoint for this source: `https://ai.opendata.best/s/otodom-pl/mcp` · all sources: `https://ai.opendata.best/mcp` (MCP clients only).

x402 pay-per-call endpoint: `https://x402.opendata.best/s/otodom-pl/v1/search` (402 quote, USDC on Base).

## Overview

You get a file with one row per home, read from public Otodom.pl residential listings in Poland.

You can see listing titles and addresses, including cities, regions and postal codes, with links to the properties. You can compare prices and currencies, usually Polish zloty or euros if indicated, alongside room counts and floor area in square meters. You get published seller names and phones, including private owners, plus street addresses, but not email addresses.

Coverage is Polish residential apartments, houses and rooms on Otodom.pl.

### What the file contains

- **Homes and locations.** You can see listing titles and addresses, including cities, regions and postal codes, with links to the properties.
- **Prices and living space.** You can compare prices and currencies, usually Polish zloty or euros if indicated, alongside room counts and floor area in square meters.
- **Public seller contacts.** You get published seller names and phones, including private owners, plus street addresses, but not email addresses.

### What does Otodom Scraper do?

Otodom Scraper collects public property information from otodom.pl in Poland. Each listing or company profile becomes a separate row. Use the results to compare asking prices, monitor inventory or build a property research dataset.

- **Sale and rent:** search `location` or `locations`; choose `channel: "rent"` for rentals.
- **Listing URLs:** supply known listing links in `detailUrls`.
- **Developer:** supply `developerUrl` for a profile and available portfolio listings.
- **Agency:** supply `agencyUrl` for a property broker's profile and available portfolio listings.
- **Detail enrichment:** `enrichDetails: true` adds available listing attributes to the same row, not an extra billed row.

### What data can you extract from Otodom?

#### Listing rows

Rows use `rowType: "listing"`. Availability varies by listing and whether details were requested.

| Field | Description | Example |
| --- | --- | --- |
| `id` | Entity identifier used for deduplication | `68241709` |
| `rowType` | Row category | `listing` |
| `name` | Listing title | `Two-room apartment with balcony` |
| `listingId` | Otodom listing identifier | `68241709` |
| `channel` | Sale or rental channel | `sale` |
| `market` | Primary or secondary market | `PRIMARY` |
| `estate` | Otodom property category | `FLAT` |
| `price` | Numeric asking price, when present | `610000` |
| `priceDisplay` | Display price including currency | `610000 PLN` |
| `currency` | Price currency | `PLN` |
| `rooms` | Room count | `2` |
| `sqm` | Area in square metres | `48.5` |
| `pricePerSqm` | Price per square metre | `12577` |
| `floor` | Floor number or label | `2` |
| `city` | Listing city | `Warszawa` |
| `address` | Available structured address | `{"locality":"Warszawa","country":"PL"}` |
| `geo` | Available coordinates | `{"lat":52.23,"lng":21.01}` |
| `listingUrl` | Direct listing link | `https://www.otodom.pl/pl/oferta/example-ID4abc` |
| `imageUrls` | Available image links | `[]` |
| `yearBuilt` | Construction year from details | `2020` |
| `energyCertificate` | Energy information from details | `null` |
| `phones` | Available public contact numbers | `[{"value":"+1 555 0100","type":"mobile"}]` |
| `person` | Named owner or agent, when present | `{"name":"Jane Doe","role":"agent"}` |
| `org` | Agency identity, when present | `{"name":"Example Agency","id":"123"}` |
| `contentDepth` | Preview or detailed row | `detail` |
| `leadAbsences` | Reasons unavailable contact fields are empty | `{"emails":"gated"}` |

#### Developer and agency profile rows

Both profile modes currently use `rowType: "developer"` and `type: "developer"`. Agency profiles also contain `agencyId`; there is no separate agency row category. Portfolio listings use the listing format above. The profile and every listing count separately toward the same input's row limit.

| Field | Description | Example |
| --- | --- | --- |
| `id` | Profile identifier | `10556359` |
| `rowType` | Profile row category | `developer` |
| `name` | Company name | `Example Property Company` |
| `developerId` | Profile identifier, also populated for agencies | `10556359` |
| `agencyId` | Additional identifier on agency profiles | `7893026` |
| `listingUrl` | Company profile link | `/pl/firmy/deweloperzy/develia-ID10556359` |
| `city` | Company location | `Warszawa` |
| `description` | Company description, when present | `Example company description` |
| `phones` | Available profile phone contacts | `[]` |
| `sellAds` | Sale-ad count reported by the profile | `12` |
| `investmentAds` | Investment-ad count reported by the profile | `2` |

### How to scrape Otodom

1. Open Otodom Scraper in Apify Console.
2. Fill one target field, such as `location: "warszawa"`.
3. Set `maxResults` to `3` or `5` for a first run.
4. Click **Start** and wait for the run to finish.
5. Download the dataset or read it through the API.

With all target fields empty, the Actor starts an example run using the form's Warsaw apartment sample, limited to 3 rows. Normal event charges apply. With `channel: "auto"`, a single target selects the mode. When targets conflict, the priority is `detailUrls`, developer fields, agency fields, then locations. Use one target family per run to avoid unintended choices.

#### Sale and rent

Enter a city slug such as `warszawa`, a voivodeship such as `mazowieckie`, a full Otodom location path, or `national` / `polska`. Use `locations` for several places. A place alone selects sale; rentals require `channel: "rent"`. Clear the form's sample location when entering only other locations.

#### Listing URLs

Paste listing links containing `/pl/oferta/` into `detailUrls`. Otodom subdomains and site-relative paths are accepted. This reads known listings rather than discovering matching properties by location.

#### Developer profiles

Use `developerUrl`, or a developer slug and ID. The output starts with the profile, followed by available portfolio listings within the row limit. A complete profile URL is the least ambiguous input.

#### Agency profiles

Use `agencyUrl`, or an agency slug and ID. This returns the company profile and available portfolio listings, not a directory of every agency in Poland.

### What you can do with it

- Group by postal code to compare rents in the same area.
- Filter by room count to compare homes of a similar size.
- Compare prices in the same currency against floor area.

### Why use this Otodom scraper?

- **Pay per delivered row.** Listings and profiles are billed individually, plus the run start fee.
- **Comparable fields.** Prices, room counts and area appear under consistent field names.
- **Several inputs.** Search multiple places or supply several listing URLs in one run; duplicates are removed before delivery.
- **Visible gaps.** Missing property and contact values remain empty rather than being invented.
- **No proxy setup.** You do not need to set up proxies.
- **Keep delivered results.** A run that reaches its timeout delivers the rows collected so far and gives you a cursor to continue.

## 中文说明

每条是波兰 Otodom.pl 的一个公开住宅房源。填写“波兰城市或省”，选择“出售或出租”，还可选择“房产类型”和“房间数”来比较住宅。

你会得到一份文件，每条对应一套住宅，内容来自波兰 Otodom.pl 上的公开住宅房源。

你可以查看房源标题和地址，包括城市、地区和邮编，以及房产链接。可以结合房间数和以平方米计的面积比较价格及币种，通常为波兰兹罗提，标明时也可能为欧元。文件提供已公开的卖家姓名和电话，包括私人业主，以及街道地址，但不含邮箱地址。

覆盖 Otodom.pl 上波兰的住宅公寓、独栋和单间。

- **住宅与地点**：你可以查看房源标题和地址，包括城市、地区和邮编，以及房产链接。
- **价格与居住面积**：你可以结合房间数和以平方米计的面积比较价格及币种，通常为波兰兹罗提，标明时也可能为欧元。
- **公开卖家联系方式**：你会得到已公开的卖家姓名和电话，包括私人业主，以及街道地址，但不含邮箱地址。

**用法**

- 按邮编分组，比较同一地区的租金。
- 按房间数筛选，比较大小相近的住宅。
- 结合面积比较同一币种的价格。

**限制**

- 覆盖波兰 Otodom.pl 的住宅公寓、独栋和单间，不含商业写字楼或仓库。
- 按 Otodom 网址的写法填写地点，不用波兰语字母；默认房产类型为公寓。
- “房间数”统计所有房间，不只是卧室；面积和邮编可在文件中筛选，不含预约看房。
- 可选择 1 至 100,000 条，200、1,000 和 5,000 为预设条数；匹配住宅较少时，收到的条数也较少。

## Input parameters

All 26 parameters of the Apify Actor `lentic_clockss/otodom-scraper` (from its input schema).

| Parameter | Title | Type | Default / allowed | What it does |
|---|---|---|---|---|
| `location` | City / location | string | — | Polish city (warszawa), voivodeship (mazowieckie), full path, or polska for the whole country. Leave empty when you fill Detail URLs, a developer or an agency. |
| `locations` | Extra locations | array | — | Additional Polish places to search. Results are combined with location and duplicate entities are removed. |
| `detailUrls` | Detail URLs | array | — | Otodom listing links (/pl/oferta/…) or developer links. Each link is one input. |
| `channel` | Channel | string | default `"auto"`; one of `auto`, `sale`, `rent`, `developer`, `agency` | Auto picks the channel from what you fill: listing links, a developer, an agency, or a place (a place alone searches listings for sale). Choose For rent to search rentals. |
| `developerUrl` | Developer URL | string | — | Otodom developer profile URL or site-relative path. Use this instead of developerSlug and developerId when you have the full link. |
| `developerId` | Developer ID | string | — | Developer identifier from the profile URL. Pair it with developerSlug when available. |
| `developerSlug` | Developer slug | string | — | Developer profile URL slug, with or without its ID suffix. A complete developerUrl is recommended. |
| `agencyUrl` | Agency URL | string | — | Otodom real estate agency profile URL or site-relative path. Use this instead of agencySlug and agencyId when you have the full link. |
| `agencyId` | Agency ID | string | — | Agency identifier from the profile URL. Pair it with agencySlug when available. |
| `agencySlug` | Agency slug | string | — | Agency profile URL slug, with or without its ID suffix. A complete agencyUrl is recommended. |
| `maxResults` | Max rows per location or URL | integer | default `70`; 1–500 | Most rows for each location, detail URL, or developer input. Default 70; larger numbers are collected in parts of 70. All row types count together. The whole run stops at your maximum total charge. Free Apify plan: up to 200 rows per run and 10 runs of this Actor (limits set by the Actor developer). |
| `propertyType` | Property type | string | default `"mieszkanie"`; one of `mieszkanie`, `dom`, `dzialka`, `lokal`, `pokoj`, `garaz`, `inwestycja` | Property category to search: apartment, house, land, commercial property, room, garage or investment. |
| `market` | Market | string | default `"ALL"`; one of `ALL`, `PRIMARY`, `SECONDARY` | Choose all properties, primary-market properties or secondary-market properties. |
| `sortBy` | Sort by | string | default `""`; one of ``, `DEFAULT`, `PRICE`, `AREA`, `DATE` | Sort search listings by the site default, price, area or date. |
| `sortDirection` | Sort direction | string | default `""`; one of ``, `ASC`, `DESC` | Choose ascending or descending order when sortBy is set. |
| `minPrice` | Min price (PLN) | integer | 0–… | Minimum listing price filter (PLN). |
| `maxPrice` | Max price (PLN) | integer | 0–… | Maximum listing price filter (PLN). |
| `minArea` | Min area (m²) | number | 0–… | Minimum living area in square meters. |
| `maxArea` | Max area (m²) | number | 0–… | Maximum living area in square meters. |
| `rooms` | Rooms | string | default `""` | Room count from 1 to 6, or ONE to SIX. Leave empty to include all room counts. |
| `privateOnly` | Private owners only | boolean | default `false` | Keep listings marked as private-owner offers rather than agency offers. |
| `maxPages` | Max pages | integer | default `1`; 1–50 | Retained for compatibility. Current search pagination is automatic; use maxResults to limit delivered rows. |
| `enrichDetails` | Enrich details | boolean | default `true` | Add available detail information to listing rows. Enabled in the input form; set true explicitly in API input to request enrichment. |
| `includeRaw` | Include source data | boolean | default `false` | Include source data in raw. Large values are shortened to a size-limited preview. |
| `workerBaseUrl` | Developer testing setting | string | default `""` | Leave empty. Used only by the developer for testing. |
| `cursor` | Continue from cursor | string | — | Continue a run that stopped at its time limit or was aborted gracefully: paste RUN_SUMMARY.nextCursor from that run and keep the rest of the input the same. A cursor works once and is valid for 6 hours. Usually leave empty. |

### Example input

**Sale example**

```json
{
  "location": "warszawa",
  "channel": "sale",
  "market": "PRIMARY",
  "maxResults": 3,
  "enrichDetails": true
}
```

**Rent example**

```json
{
  "locations": [
    "krakow",
    "wroclaw"
  ],
  "channel": "rent",
  "maxResults": 3
}
```

**Listing URL example**

```json
{
  "detailUrls": [
    "https://www.otodom.pl/pl/oferta/example-ID4abc"
  ],
  "maxResults": 1
}
```

## Output fields

| Field | Type | Title | Description |
|---|---|---|---|
| `name` | string |  |  |
| `id` | string |  |  |
| `rowType` | string |  |  |
| `type` | string |  |  |
| `status` | string |  |  |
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

All 2 rows of the free sample, one column per line; personal contact columns removed and emails masked. [Full sample CSV](https://shop.opendata.best/samples/otodom-listings.csv)

| Column | Row 1 | Row 2 |
|---|---|---|
| `title` | 3 bed terrace near the river | 2 bed apartment near the park |
| `name` | 12 Example Street | 88 Sample Avenue |
| `listingId` | 10481234 | 20489901 |
| `listingUrl` | https://www.otodom.pl/listing/10481234 | https://www.otodom.pl/listing/20489901 |
| `price` | $685,000 | $2,150/mo |
| `priceDisplay` | $685,000 | $2,150/mo |
| `currency` | USD | USD |
| `address` | 12 Example Street | 88 Sample Avenue |
| `city` | Austin | Austin |
| `state` | TX | TX |

Room counts include all rooms, not only bedrooms; published seller phones can appear, but email addresses are excluded.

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
Use the OpenData MCP server to collect Otodom Poland Property Listings data. Request: City or voivodeship in Poland: warszawa; For sale or for rent: For sale (sprzedaż). Return up to 20 rows (one row per entity) as a table with these columns: title, name, listingId, listingUrl, price, priceDisplay, currency, address, city, state. Tell me how many rows were delivered and what they cost before showing them.
```

**Prompt to analyse the CSV**

```text
I attached a CSV export of Otodom Poland Property Listings (10 columns, one row per entity). Group by postal code to compare rents in the same area. Filter by room count to compare homes of a similar size. Compare prices in the same currency against floor area. Use only the values in the file and point out empty columns instead of guessing. Note: Room counts include all rooms, not only bedrooms; published seller phones can appear, but email addresses are excluded.
```

## n8n, Clay and Make

All three run `lentic_clockss/otodom-scraper` with your Apify token; cap spending with `maxTotalChargeUsd`.

**Apify API**

```bash
curl -X POST "https://api.apify.com/v2/acts/lentic_clockss~otodom-scraper/run-sync-get-dataset-items?maxTotalChargeUsd=1" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"location": "warszawa", "channel": "sale", "market": "PRIMARY", "maxResults": 3, "enrichDetails": true}'
```

**n8n**: Apify node ([integration docs](https://docs.apify.com/platform/integrations/n8n)) → *Run an Actor and get dataset* → Actor `lentic_clockss/otodom-scraper` → paste the example input. Or the [n8n-nodes-opendata-actors](https://github.com/kaneliu120/n8n-nodes-opendata-actors) community node with *Max Total Charge (USD)* (`maxTotalChargeUsd`, default $1).

**Clay**: *Run Apify Actor* ([Clay × Apify](https://www.clay.com/integrations/data-provider/apify)); replace the `{{…}}` placeholder with a column reference.

```json
{
  "actorId": "lentic_clockss/otodom-scraper",
  "input": {
    "location": "{{City / location}}",
    "channel": "sale",
    "market": "PRIMARY",
    "maxResults": 3,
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
- x402: $0.003 per delivered row in USDC on Base.

### How much does it cost to scrape Otodom?

The Actor uses pay-per-event pricing. The start event costs $0.005 per GB of allocated memory, with at least one event. At the default 1024 MB, one start costs $0.005. Platform usage is included in these prices.

| Apify plan | Start at 1024 MB | Price per row | Price per 1,000 rows |
| --- | --- | --- | --- |
| Free | $0.005 | $0.003 | $3.00 |
| Starter | $0.005 | $0.0027 | $2.70 |
| Scale | $0.005 | $0.0024 | $2.40 |
| Business | $0.005 | $0.0021 | $2.10 |
| Platinum | $0.005 | $0.0021 | $2.10 |
| Diamond | $0.005 | $0.0021 | $2.10 |

- `maxResults` applies to each input, not to every row type separately. Default: 70; larger requests are collected in parts of 70, up to the input maximum of 500.
- Free Apify plan users are limited to 200 rows per run and 10 runs of this Actor. These are limits set by the Actor's developer.
- The **Maximum cost per run** setting (`maxTotalChargeUsd` in the API) limits the whole run, including multiple inputs.
- Available matches, finite search coverage and duplicate removal can reduce the number delivered.
- The Apify Free plan includes **$5.00** in monthly usage credit (about **1,666 rows** at `$0.003` per row across Free-plan runs capped at 200 rows per run).

Example: three locations returning five distinct rows each produce 15 rows. On the Free plan at 1024 MB, the event cost is `15 × $0.003 + $0.005 = $0.050`. A profile row counts toward this calculation just like a listing.

### Limitations

- Coverage is residential apartments, houses and rooms on Otodom.pl in Poland, not commercial offices or warehouses.
- Enter the place as in an Otodom address without Polish letters; apartments are the default property type.
- Number of rooms counts all rooms, not only bedrooms; floor area and postal code are file filters, and viewing bookings are excluded.
- You can request 1 to 100,000 rows, with 200, 1,000 and 5,000 as presets; fewer arrive if fewer homes match.

- Poland and Otodom only; this Actor does not combine other property portals.
- Listings can change or disappear between discovery and detail collection.
- Search coverage is finite, and filters can reduce results below the requested count.
- Developer and agency portfolios may be incomplete; their profile counts can exceed delivered listings.
- Agency profiles retain the `developer` row category. Use `agencyId` to identify agency profile rows.
- A plain (not graceful) abort stops the run immediately and delivers nothing.
- Detail enrichment can fail for individual listings, leaving preview-level information.
- Emails and website links are not supplied; phone numbers and exact addresses are not guaranteed.

## FAQ

**What information is in the Otodom listings CSV?**

Each row describes one home, with its title, address and listing link. You can compare room counts and floor area in square meters, alongside prices and currencies. Most listings use Polish zloty (PLN), with euros (EUR) where indicated. Public seller names and phones can appear, including private owners, but email addresses are not collected.

**How do I order Otodom listings for Warsaw or Kraków?**

Type the City or voivodeship in Poland as written in an Otodom search address, without Polish letters, for example warszawa, krakow or mazowieckie, and choose For sale (sprzedaż) or For rent (wynajem). If you like, also pick a Property type, Apartment (mieszkanie), House (dom) or Room (pokój), and the Number of rooms; floor area and postal code are columns you can filter in the file.

**Does the Otodom file include commercial property or offices?**

No. This form covers residential sales and rentals on Otodom.pl in Poland, with Apartment (mieszkanie), House (dom) and Room (pokój) as the property types, and commercial spaces such as offices or warehouses are not offered. You can ask for any whole number of rows from 1 to 100,000, with 200, 1,000 and 5,000 as presets. If fewer listings match your city, you get only those.

**Can I get Warsaw rental listings with postal codes from Otodom?**

Yes. Order Warsaw with For rent (wynajem) and the number of rows you need. Each row gives price and currency, address and postal code, room count and floor area, so you can group rentals by postal code and compare rents for the same room count. Kraków apartments and houses for sale are ordered the same way with For sale (sprzedaż).

**How long does it take to receive an Otodom order?**

Otodom listings for your city are collected after you pay. Most orders arrive within 24–48 hours of payment and every order within 72 hours; the CSV is downloaded from the order page. If fewer sprzedaż or wynajem listings match than the rows you paid for, the amount for the missing rows is credited to your account balance automatically.

**Is it legal to scrape Otodom?**

The Actor collects public data. You are responsible for Otodom's terms and applicable data protection law. Processing personal data requires a lawful basis; public availability alone is not permission for every use.

**Why did my run end as ABORTED?**

Runs no longer pause as ABORTED when the timeout is too short; they end SUCCEEDED with partial results, as described above. ABORTED means the run was aborted. Use Abort gracefully to keep the rows collected so far and get a cursor.

**How many results can I get?**

Set maxResults from 1 to 500 per input. The default is 70, while the form sample is 3. Available listings, search coverage, your cost ceiling and the free-plan cap can all reduce the final count.

**Why are some fields empty?**

Listings do not always show prices, coordinates or contact details. Preview rows contain fewer details. Company profiles have different fields from listings. emails remains empty and web is not populated by this Actor.

**Why do `leadAbsences` reasons look different from earlier runs?**

From 13 November 2026 the reasons are English codes; earlier runs returned Chinese-language labels. If you filter on the old labels, switch to the new values: Rows Field Earlier label (JSON-escaped) New value listing , developer emails "\u95f8\u95e8\u9501" gated listing , developer phones , geo , person "\u672a\u9a8c\u8bc1" not_verified listing , developer web "\u672c\u7ad9\u65e0" alone, or followed by "\uff1a" and search card agency has only … , LDP ad agency/owner/contact carry phones … , GraphQL advert agency has only … or agency profile account carries phones … not_verified listing org "\u672c\u7ad9\u65e0" alone, or followed by "\uff1a" and search card has no agency object … , LDP ad has no agency object … or GraphQL advert has no agency object … not_verified gated means the email sits behind Otodom's contact form. not_verified means no value was read, not that none exists. Rows no longer have a quality field; runs from 11 November 2026 used it to list web and org as not_present . A filled field, such as person with a name, no longer keeps a reason after details are merged. Reasons are still plain strings.

**Does it return phone numbers?**

When public contact numbers are available, they appear in phones . Set enrichDetails: true for search listings. Phone availability is not guaranteed, and no contact form is submitted.

**Can I get a developer's entire portfolio?**

Not necessarily. Company profiles expose a limited set of portfolio listings. Increasing maxResults does not guarantee access to all of them.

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
