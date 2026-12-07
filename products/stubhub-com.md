# StubHub Resale Events | Ticket Prices, Venues & Dates

**StubHub 转售场次｜票价、场馆与日期**

Events & tickets / 演出票务 · Source: stubhub.com · Full web page: [https://kaneliu120.github.io/datasets/stubhub-com/](https://kaneliu120.github.io/datasets/stubhub-com/)

A spreadsheet of StubHub events for an artist, team or city, with the lowest and highest resale ticket price, currency, venue, local start time and performers, collected after you order.

| | |
|---|---|
| Coverage | StubHub event schedules, ticket listings, price ranges, venues and performer catalogs, one row per entity. |
| Collection modes | Auto (infer from the fields you fill) (`auto`), Search by keyword (`search`), Performer events (`performer`), Event detail (`event`), Venue events (`venue`), Grouping (tour or show) (`grouping`), Category events (`category`), Explore by city (`explore`), Suggest (autocomplete) (`suggest`), Category tree (`categories`), Performer city presets (`cities`), Sitemap discovery (`sitemap`) |
| Markets (11) | United States (stubhub.com), Canada (stubhub.ca), United Kingdom (stubhub.co.uk), Ireland (stubhub.ie), Germany (stubhub.de), France (stubhub.fr), Spain (stubhub.es), Italy (stubhub.it), Belgium (stubhub.be), Netherlands (stubhub.nl), Australia (stubhub.com.au) |
| Row contract | 1 row = 1 entity. Each row is one public StubHub event matching the Artist, team, show or city you enter. |
| Output fields | 284 documented; free sample has 10 columns |
| Order size | 1–70,000 rows per shop order (default 200) |

## Where to get it

| Channel | Link |
|---|---|
| OpenData Shop | [Order as CSV or Excel (English product page)](https://shop.opendata.best/products/stubhub-tickets) |
| OpenData Shop | [中文商品页](https://shop.opendata.best/products/stubhub-tickets?lang=zh) |
| Free sample | [Online sample preview](https://shop.opendata.best/samples/stubhub-tickets) |
| Free sample | [Download the sample CSV (no login)](https://shop.opendata.best/samples/stubhub-tickets.csv) |
| Claude | [Connect Claude to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-claude) |
| Gemini | [Connect Gemini CLI to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-gemini) |
| MCP gateway | [OpenAPI description of this source's MCP tool](https://ai.opendata.best/s/stubhub-com/openapi.json) |
| Apify Store | [Apify Actor stubhub-scraper](https://apify.com/lentic_clockss/stubhub-scraper) |
| x402 (USDC on Base) | [OpenAPI description, pay per row without an account](https://x402.opendata.best/s/stubhub-com/openapi.json) |
| RapidAPI | [RapidAPI listing (Travel and Events Data team)](https://rapidapi.com/opendata-best-travel-and-events-data/api/stubhub-events-performers-and-tickets-data) |
| APIHub.io gateway | [OpenAPI 3.0 description of the APIHub.io gateway](https://ah-stubhub-com.opendata.best/s/stubhub-com/openapi.json) |
| n8n | [n8n-nodes-opendata-actors (OpenData Catalog node, source stubhub-com)](https://www.npmjs.com/package/n8n-nodes-opendata-actors) |
| Wiki | [Encyclopedia article for this Actor / Worker](https://kaneliu120.github.io/wiki/actors/stubhub-com/) |
| Wiki | [Directory of all public Apify Actors and Workers](https://kaneliu120.github.io/wiki/apify-actors/) |
| Hugging Face | [Sample CSV on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/samples/stubhub-tickets.csv) |
| Hugging Face | [Product documentation on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/products/stubhub-com.md) |
| Web page | [https://kaneliu120.github.io/datasets/stubhub-com/](https://kaneliu120.github.io/datasets/stubhub-com/) |

MCP endpoint for this source: `https://ai.opendata.best/s/stubhub-com/mcp` · all sources: `https://ai.opendata.best/mcp` (MCP clients only).

x402 pay-per-call endpoint: `https://x402.opendata.best/s/stubhub-com/v1/search` (402 quote, USDC on Base).

## Overview

You get a file with one row per public event, read from StubHub search results for the artist, team, show or city you enter.

You can see event names and performers, with the local start time at the venue and an end date. Venue names and cities help you compare locations. Lowest and highest resale prices show the price range in the stated currency. Event, offer and venue links take you back to the public pages.

The file covers events searched on stubhub.com.

### What the file contains

- **Events and performers.** You can see event titles and performer names and open the event and offer links.
- **Dates and venues.** You get local start times, end dates, venue names and cities, with links to venue pages.
- **Resale price ranges.** You can compare the lowest and highest resale prices for each event in the stated currency.

### What does StubHub Scraper do?

StubHub Scraper collects public event and ticket information for concerts, sports, theater, comedy and festivals. It is an unofficial Actor, not affiliated with StubHub, and does not buy or reserve tickets.

- **Find events:** search by keyword, performer, venue, tour, category or location.
- **Inspect tickets:** collect event details or individual listing rows.
- **Find IDs:** use autocomplete, categories and performer city presets.
- **Discover URLs:** read the public sitemap; discovery rows are not price quotes.
- **Optional rows:** performer profiles, venue profiles and ticket listings are off by default. Each delivered row is billed at the same rate and shares its input's row limit.

The default host is `stubhub.com` (United States). Active storefronts: `stubhub.com`, `stubhub.ca`, `stubhub.co.uk`, `stubhub.ie`, `stubhub.de`, `stubhub.fr`, `stubhub.es`, `stubhub.it`, `stubhub.be`, `stubhub.nl` and `stubhub.com.au`. Set `market` (`US`, `CA`, `GB`, `IE`, `DE`, `FR`, `ES`, `IT`, `BE`, `NL`, `AU`) or `host`, or pass a regional link in `eventUrl`, `startUrls` or `detailUrls` to select its storefront automatically. Optional `currency` and `language` override display defaults; retired domains (`stubhub.at`, `stubhub.ch`) are rejected. Event IDs are not interchangeable across storefronts.

### What data can you extract from StubHub?

Fields vary by page. Use `rowType` to distinguish events, listings, profiles and helper rows.

#### Event rows

| Field | Description | Example |
| --- | --- | --- |
| `eventId` | Event identifier | `159358883` |
| `title` | Event name | `Example concert` |
| `datetimeLocal` | Local start time | `2026-11-20T19:30:00` |
| `venueName` | Venue name | `Example Arena` |
| `lowestPrice` | Lowest reported event price | `109.00` |
| `priceCurrency` | Price currency | `USD` |
| `url` | Event or entity link | `https://www.stubhub.com/event/159358883/` |

#### Ticket listing rows

| Field | Description | Example |
| --- | --- | --- |
| `listingId` | Listing identifier, when exposed | `3328712939` |
| `section` | Seating section | `Floor A` |
| `row` | Seating row | `7` |
| `seatRange` | Advertised seat interval, not coordinates | `{"start": 1, "end": 2}` |
| `quantity` | Tickets offered in this listing | `2` |
| `price` | Reported per-ticket buyer price | `109.00` |
| `inventoryStatus` | Inventory coverage, not proof of a sale | `partial` |
| `inventoryComplete` | Whether the returned slice covers the observed inventory | `false` |

#### Performer profile rows

| Field | Description | Example |
| --- | --- | --- |
| `performerId` | Performer identifier | `714235` |
| `name` | Artist or team name | `The Weeknd` |
| `genres` | Genres shown on the profile | `["Pop"]` |

#### Venue profile rows

| Field | Description | Example |
| --- | --- | --- |
| `venuePageId` | ID from the venue page URL; distinct from `venueId` | `137012189` |
| `venueCapacity` | Capacity when published | `20000` |
| `address` | Structured venue address | `{"locality": "London"}` |

#### Suggestion rows

| Field | Description | Example |
| --- | --- | --- |
| `entityType` | Suggested entity kind | `performer` |
| `entityId` | ID to use in a subsequent input | `714235` |

#### Category rows

| Field | Description | Example |
| --- | --- | --- |
| `categoryId` | Category identifier | Returned category ID |
| `parentTitle` | Parent category name | `Sports` |

#### City rows

| Field | Description | Example |
| --- | --- | --- |
| `citySlug` | Performer city filter text | `london` |
| `cityId` | Matching city filter ID | `4031` |

#### Sitemap discovery rows

These rows use `kind` to identify the linked page; they do not establish current inventory.

| Field | Description | Example |
| --- | --- | --- |
| `kind` | Discovered page kind | `event` |
| `eventDate` | Event date parsed from the URL, when present | `2026-11-20` |

### How to scrape StubHub

1. Open StubHub Scraper in Apify Console.
2. Fill a target, such as `query` or `eventUrl`.
3. Set `maxResults` to `3` for a small first run.
4. Click **Start** and wait for completion.
5. Download the dataset or read it through the API.

Empty input starts a 1-row billed example search for `weeknd`. With `mode: "auto"`, your filled target selects the mode; explicit `explore`, `categories` and `sitemap` runs need no target.

#### Search

Fill `query` with an artist, team or event name.

#### Performer

Supply `performerId` or `performerSlug`. Optional `citySlug` and `cityId` restrict cities; `includePerformerProfile` adds a billed profile row.

#### Event

Supply `eventUrl`, `eventId`, `detailUrls` or `listingIds` (numeric **event IDs**, not ticket-listing IDs). Enable `includeListings` for one billed row per ticket listing.

#### Venue

Supply `venueId` (after `/venue/`) or `venueSlug`. `includeVenueProfile` adds a billed profile row; `venueComplete` checks related performer pages.

#### Grouping

Use `groupingId` or `groupingSlug` for a tour or show grouping.

#### Category

Use `categoryId` from `categories`; `categorySlug` alone falls back to keyword search.

#### Explore

Set `city` (such as `london`) or both `lat` and `lon`; defaults to New York City.

#### Suggest

Select `suggest` with `query` to look up entity IDs.

#### Categories

Select `categories` for category IDs and parent categories.

#### Cities

Select `cities` with a performer ID or slug for city filter pairs.

#### Sitemap

Select `sitemap` with optional `sitemapChildLimit` and `sitemapKinds` to discover catalog URLs.

### What you can do with it

- Sort by local start time to compare event dates.
- Filter by venue city to keep games in the team’s home city.
- Compare the lowest and highest resale prices within one currency.

### Why use this StubHub scraper?

- **Pay for delivered rows:** event, listing and helper rows use the same pricing.
- **Keep delivered results.** A run that reaches its timeout delivers the rows collected so far and gives you a cursor to continue.
- **Understand input errors:** validation messages explain the expected format.
- **Batch URLs or IDs:** use the supported array fields for several inputs.
- **No proxy setup:** you do not need to set up proxies.

## 中文说明

每条是一场匹配你所填“艺人、球队、演出或城市”的 StubHub 公开活动。你可以比较不同场馆的转售价格范围和活动日程，并通过链接在 stubhub.com 查看活动。

你会得到一份文件，每条是一场公开活动，来自按你所填艺人、球队、演出或城市查询的 StubHub 搜索结果。

你可以查看活动名称和表演者、场馆当地的开始时间以及结束日期。场馆名称和城市方便比较地点，最低与最高转售价格说明以所列币种计的价格范围。活动、售票和场馆链接可带你返回对应的公开页面。

文件覆盖在 stubhub.com 上搜索到的活动。

- **活动与表演者**：你可以查看活动标题和表演者姓名，并打开活动及售票链接。
- **日期与场馆**：你会得到当地开始时间、结束日期、场馆名称和城市，以及场馆页面链接。
- **转售价格范围**：你可以比较每场活动以所列币种计的最低与最高转售价格。

**用法**

- 按当地开始时间排序，比较活动日期。
- 按场馆城市筛选，保留球队所在城市的比赛。
- 在同一币种下比较最低与最高转售价格。

**限制**

- 每个订单在 stubhub.com 搜索 1 次，不含其他国家域名、日期范围搜索或逐条座位分区和门票信息。
- 价格是否含手续费完全依照采集时公开页面的显示。
- 不包含卖家联系方式、票商身份、锁座预留和代购票服务。
- 可订购 1 至 70,000 条，但匹配条数可能较少，转售价格也可能在采集后变化。

## Input parameters

All 50 parameters of the Apify Actor `lentic_clockss/stubhub-scraper` (from its input schema).

| Parameter | Title | Type | Default / allowed | What it does |
|---|---|---|---|---|
| `mode` | Mode | string | default `"auto"`; one of `auto`, `search`, `performer`, `event`, `venue`, `grouping`, `category`, `explore`, `suggest`, `categories`, `cities`, `sitemap` | Leave on Auto to select a mode from your target fields. Select Suggest, Cities, Categories or Sitemap explicitly to request those results. |
| `startUrls` | StubHub URLs | array | — | StubHub event or list-page URLs. Each URL selects the matching page type; event links return event details. |
| `query` | Search query | string | — | One search phrase, such as weeknd, lakers or hamilton. Used by Search and Suggest; Auto selects Search when this is the only target. |
| `eventUrl` | Event URL | string | — | Canonical StubHub event link. The event ID is read from the URL when eventId is not supplied. |
| `eventId` | Event ID | string | — | Numeric StubHub event ID, such as 159358883. A current canonical event URL is preferable when available. |
| `detailUrls` | Detail URLs | array | — | List of StubHub event URLs to collect. Use these for event details or ticket listings. |
| `listingIds` | Event IDs | array | — | List of numeric StubHub event IDs. Despite the field name, these are event IDs, not ticket-listing IDs. |
| `performerId` | Performer ID | string | — | Numeric artist or team ID from /performer/ in a StubHub URL. Used by Performer and Cities. |
| `performerSlug` | Performer slug | string | — | Artist or team name as it appears in the URL, such as the-weeknd. Optional when performerId is supplied. |
| `citySlug` | City filter slug | string | — | City text from a performer city-filter URL, such as london. Use with cityId in Performer mode. |
| `cityId` | City filter ID | string | — | Numeric city filter ID from a performer URL, such as 4031. Use with citySlug in Performer mode. |
| `venueId` | Venue ID | string | — | Venue page ID from /venue/ in the URL. Output calls this venuePageId and may include a different venueId. |
| `venueSlug` | Venue slug | string | — | Venue name as it appears in the page URL. Optional when venueId is supplied. |
| `groupingId` | Grouping ID | string | — | Numeric tour or show grouping ID from /grouping/ in the URL, such as 130466796. |
| `groupingSlug` | Grouping slug | string | — | Tour or show name as it appears in the grouping URL. Optional when groupingId is supplied. |
| `categoryId` | Category ID | string | — | Numeric category ID from a category row or /category/ URL. |
| `categorySlug` | Category slug | string | — | Category text for Category mode. Without categoryId, this text is used as a search phrase. |
| `city` | Explore city | string | — | Explore city preset, such as london, nyc, warsaw or sydney. Supply both lat and lon to use explicit coordinates instead. |
| `lat` | Latitude (explore) | number | — | Latitude for Explore mode. Supply with lon to override the city preset. |
| `lon` | Longitude (explore) | number | — | Longitude for Explore mode. Supply with lat to override the city preset. |
| `maxResults` | Maximum rows per query, URL or ID | integer | default `70`; 1–500 | Maximum rows for each input query, URL or ID: 1-500, default 70; larger requests are collected in parts of up to 70. Profiles and listings share the limit; the run stops at your maximum charge, with Free plans capped at 200 rows per run and 10 runs. |
| `maxPages` | Max pages | integer | default `1`; 1–20 | Maximum list pages to examine, from 1 to 20. A higher value may find more events but does not guarantee complete coverage. |
| `includeListings` | Include ticket listings | boolean | default `false` | In Event mode, return one billed row per ticket listing, with event and venue fields copied onto each row. Missing listings do not prove an event is sold out; check inventoryStatus and inventoryComplete. |
| `maxShowMore` | Listing pagination effort | integer | default `5`; 0–20 | Listing pagination effort after the first page, from 0 to 20. Additional pages may be examined to continue results, but delivered rows still respect maxResults. |
| `quantity` | Ticket quantity | integer | 1–12 | Only return listings that can be bought in this ticket quantity, from 1 to 12. Leave empty for all listings. |
| `priceMin` | Minimum price | number | 0–… | Only return listings priced at or above this per-ticket amount. Leave empty for no lower bound. |
| `priceMax` | Maximum price | number | 0–… | Only return listings priced at or below this per-ticket amount. Leave empty for no upper bound. |
| `sectionIds` | Section IDs | array | — | Keep only listings in these numeric section IDs; local filtering applied to collected listing rows. |
| `zoneIds` | Zone IDs | array | — | Keep only listings in these numeric zone IDs; local filtering applied to collected listing rows. |
| `includeSeatMap` | Include venue geometry | boolean | default `false` | In Event mode, attach available zone, section and row geometry. This does not provide individual-seat coordinates or ticket availability. |
| `includePerformerProfile` | Include performer profile | boolean | default `false` | In Performer mode, add a separately billed performer profile row. Available fields may include genres, a Spotify track and viewer counts; this row shares maxResults with events. |
| `includeVenueProfile` | Include venue profile | boolean | default `false` | In Venue mode, add a separately billed venue profile row. Available fields may include capacity, coordinates and address; this row shares maxResults with events. |
| `enrichDetails` | Enrich venue street from event page | boolean | default `true` | Fill missing event times and venue addresses from event details when available. This does not guarantee phone numbers or email addresses. |
| `trackChanges` | Track price/inventory changes | boolean | default `false` | Compare complete event inventory observations across runs when includeListings is enabled. Incomplete observations are skipped; matching rows receive a changes object. |
| `alertWebhookUrl` | Alert webhook URL (optional) | string | — | With trackChanges, send a JSON alert to this URL for price drops or listing changes. The first snapshot does not send an alert. |
| `market` | Market | string | one of `US`, `CA`, `GB`, `IE`, `DE`, `FR`, `ES`, `IT`, `BE`, `NL`, `AU` | Optional market preset (US, CA, GB, IE, DE, FR, ES, IT, BE, NL, AU). Selects the matching StubHub storefront, currency and language when Target host is not set explicitly. |
| `host` | Target host | string | default `"stubhub.com"`; one of `stubhub.com`, `stubhub.ca`, `stubhub.co.uk`, `stubhub.ie`, `stubhub.de`, `stubhub.fr`, `stubhub.es`, `stubhub.it`, `stubhub.be`, `stubhub.nl`, `stubhub.com.au` | Select the StubHub storefront; regional event IDs are not interchangeable with stubhub.com IDs. Keep event URLs on their original host; coverage varies by storefront and mode. |
| `currency` | Display currency | string | — | Optional three-letter currency code for displayed prices, such as USD, CAD, GBP, EUR or AUD. Leave empty to use the storefront default. |
| `language` | Language locale | string | — | Optional language tag for localized labels, such as en-US, en-CA, en-GB, de-DE or fr-FR. Leave empty to use the storefront default. |
| `proxyCountry` | Proxy country (ISO-2) | string | — | Optional two-letter country code for country-sensitive results, such as gb. Leave empty unless you need a particular country. |
| `acquisitionMode` | Collection method | string | default `"auto"`; one of `auto`, `browser` | Leave on Auto for normal use. The alternative method is intended for developer comparisons. |
| `venueComplete` | Expand venue event coverage | boolean | default `false` | Look for additional venue events through related performer pages. This does not guarantee a complete venue calendar. |
| `venueUnionMaxPerformers` | Venue expansion performer limit | integer | default `12`; 1–30 | Maximum performer pages to check when venueComplete is enabled, from 1 to 30. |
| `venueUnionMaxDetailChecks` | Venue expansion detail limit | integer | default `24`; 0–60 | Maximum event details to check when verifying expanded venue results, from 0 to 60. |
| `sitemapChildLimit` | Sitemap child limit | integer | 1–51 | Maximum child sitemaps to examine in Sitemap mode, from 1 to 51. Use a small value for a first run; omission adds no explicit child limit. |
| `sitemapKinds` | Sitemap kinds | array | — | Filter discovery rows by page kind: event, performer, venue, grouping, category, performer_city or url. Leave empty for all kinds. |
| `sitemapPool` | Developer catalog test | boolean | default `false` | Leave disabled. Used only by the developer for testing. |
| `prewarmSeed` | Developer preparation test | integer | default `0`; 0–20 | Leave at 0. Used only by the developer for testing. |
| `workerBaseUrl` | Developer test URL | string | — | Leave empty. Used only by the developer for testing. |
| `cursor` | Continue from cursor | string | — | Continue a run that stopped at its time limit or was aborted gracefully: paste RUN_SUMMARY.nextCursor from that run and keep the rest of the input the same. A cursor works once and is valid for 6 hours. Usually leave empty. |

### Example input

**Example input**

```json
{
  "query": "lakers",
  "maxResults": 3
}
```

**Example input**

```json
{
  "mode": "search",
  "query": "hamilton",
  "maxResults": 3
}
```

**Example input**

```json
{
  "mode": "performer",
  "performerId": "714235",
  "maxResults": 3
}
```

## Output fields

| Field | Type | Title | Description |
|---|---|---|---|
| `rowType` | string |  | Kind of row: event, listing, suggestion, category, city, venue or performer. |
| `id` | string |  | Row identifier. Listing rows use a listing ID when available, otherwise a generated fallback key. |
| `eventId` | string \| null |  | Numeric StubHub event ID, stored as text. It is not a venue or seat-map ID. |
| `eventTitle` | string \| null |  | Parent event name copied onto a ticket-listing row. |
| `title` | string |  | Event or entity display name. |
| `name` | string \| null |  | Performer name on performer rows; usually matches title on other rows. |
| `source` | string |  | Data source, set to stubhub. |
| `sourceLayer` | string |  | Source label attached to the row. |
| `scrapedAt` | string |  | Time the row was generated, in UTC ISO format. |
| `raw` | object |  | Original source fields, when included. |
| `listingId` | string \| null |  | StubHub ticket-listing ID, when the source exposes one. |
| `listingKey` | string \| null |  | Fallback key derived from a listing label when no listing ID is exposed. It may change if the label changes. |
| `identitySource` | string \| null |  | Whether a listing uses an exposed listing ID or a label-derived fallback. |
| `listingOffset` | integer \| null |  | Position of this listing in the event's collected inventory, starting at zero. |
| `listingTotal` | integer \| null |  | Inventory total reported by the source, when available. |
| `listingSource` | string \| null |  | Source label for the ticket-listing data. |
| `inventorySourceComplete` | boolean \| null |  | Whether the source reports complete inventory coverage, independent of the returned slice. |
| `inventoryComplete` | boolean \| null |  | True only when the returned listing slice covers the event's complete observed inventory. |
| `inventoryStatus` | string |  | Inventory coverage status. Unavailable means inventory was not established, not that the event sold out. |
| `dateSource` | string \| null |  | How the event date was obtained, such as from its URL or event details. |
| `detailEnriched` | boolean \| null |  | Whether missing fields were filled from event details. |
| `venueUnionSource` | string \| null |  | Identifies venue data added through performer-page expansion. |
| `section` | string \| null |  | Seating section name. |
| `row` | string \| null |  | Seating row name or number. |
| `seat` | string \| null |  | Seat number when a single seat is identified. |
| `seatNumbers` | array \| null |  | Exact seat numbers when exposed. Some listings provide only a seat range. |
| `seatRange` | object \| null |  | Seller-advertised seat interval with start and end values. It is not seat geometry. |
| `rowLabel` | string \| null |  | Row label as displayed on the listing. |
| `seats` | string \| null |  | Seat-range text as displayed on the listing. |
| `admissionTier` | string \| null |  | Admission level for a general-admission listing, such as Gold Admission. |
| `zone` | string \| null |  | Ticket zone name. |
| `featureId` | string \| null |  | Listing feature identifier used to match available map geometry. |
| `geometryRef` | object \| null |  | Reference linking a listing to available section or row geometry. |
| `quantity` | integer \| null |  | Number of tickets offered by the listing. |
| `quantitySource` | string \| null |  | Label indicating where the ticket quantity was found. |
| `availableQuantities` | array \| null |  | Allowed purchase quantities on listing rows, or suggested quantities on event rows. |
| `maxQuantity` | integer \| null |  | Largest purchase quantity listed in availableQuantities. |
| `seatedTogether` | boolean \| null |  | Whether the listing says the tickets are seated together. |
| `delivery` | array \| null |  | Displayed ticket-delivery options, such as mobile transfer or instant download. |
| `view` | array \| null |  | Displayed view information, such as clear or obstructed view. |
| `viewImageUrl` | string \| null |  | Seat-view image URL when provided. |
| `price` | number \| null |  | Reported per-ticket buyer price, including fees when supplied in the displayed amount. |
| `priceWithFees` | number \| null |  | Reported buyer price including fees; normally matches price. |
| `priceText` | string \| null |  | Price text as displayed by StubHub. |
| `totalPriceText` | string \| null |  | Total price text as displayed by StubHub. |
| `priceCurrency` | string \| null |  | Currency code for price and priceWithFees. |
| `listingCurrencyCode` | string \| null |  | Seller-side currency, which may differ from the displayed buyer currency. |
| `faceValue` | number \| null |  | Listing face value, when published. |
| `faceValueCurrencyCode` | string \| null |  | Currency code for faceValue. |
| `originalPrice` | number \| null |  | Crossed-out original price, when shown. |
| `originalPriceText` | string \| null |  | Crossed-out original price as displayed text. |
| `lowStockText` | string \| null |  | Displayed low-stock message, such as Only 2 left. |
| `dealScore` | number \| null |  | Deal score reported for the listing. |
| `dealScoreText` | string \| null |  | Displayed deal-rating text, such as Great or Good. |
| `starRating` | number \| string \| null |  | Star rating reported for the listing. |
| `seatQualityScore` | number \| null |  | Seat-quality score reported by StubHub. |
| `ticketClass` | string \| null |  | Ticket class, such as Standard, VIP or Resale. |
| `ticketClassName` | string \| null |  | Ticket class label when supplied separately from listingType. |
| `sellerType` | string \| null |  | Seller classification reported by StubHub. |
| `notes` | array \| null |  | Notes attached to the ticket listing. |
| `createdDateTime` | string \| null |  | Listing publication time, when provided. |
| `flags` | object \| null |  | Listing attributes reported by StubHub, such as sponsored or cheapest-listing flags. |
| `isSponsored` | boolean \| null |  | Whether StubHub marks the listing as promoted. |
| `isSponsoredSecondary` | boolean \| null |  |  |
| `isBetterValueListing` | boolean \| null |  |  |
| `isCheapestListing` | boolean \| null |  |  |
| `isMostAffordable` | boolean \| null |  |  |
| `isSpeculativeRow` | boolean \| null |  |  |
| `isMirrorListing` | boolean \| null |  |  |
| `isZoneTicketClass` | boolean \| null |  |  |
| `isMLBVerified` | boolean \| null |  |  |
| `isSold` | boolean \| null |  | Whether the displayed listing is marked sold. |
| `badges` | array \| null |  | Displayed listing labels, such as best price or clear view. |
| `rawText` | string \| null |  | Listing text retained for reference, limited to 1,000 characters. |
| `rawPrice` | number \| null |  | Source price before normalization. Use price or priceWithFees for comparisons. |
| `sectionId` | integer \| string \| null |  | Numeric ID of the listing's seating section, usable in the sectionIds input. |
| `rowId` | integer \| string \| null |  | Numeric ID of the listing's seating row, when published. |
| `zoneId` | integer \| string \| null |  | Numeric ID of the listing's ticket zone, usable in the zoneIds input. |
| `ticketClassId` | integer \| string \| null |  | Numeric ID of the listing's ticket class. |
| `listingType` | integer \| string \| null |  | Listing type code reported by StubHub. |
| `multipleListing` | boolean \| integer \| null |  | Whether StubHub marks the listing as one of several from the same seller. |
| `dirtyTicketInd` | boolean \| integer \| null |  | Whether StubHub flags the listing's tickets as having a disclosed restriction or defect. |
| `sellerOwnInd` | boolean \| integer \| null |  | Whether StubHub reports that the seller owns the tickets. |
| `expectedInhandDate` | string \| null |  | Date the seller expects to have the tickets in hand, when published. |
| `deliveryOptionId` | integer \| string \| array \| null |  | Identifier or list of identifiers for the listing's delivery option. |
| `fulfillmentMethodId` | integer \| string \| array \| null |  | Identifier or list of identifiers for the listing's fulfillment method. |
| `listingAttributeList` | array \| null |  | Attributes attached to the listing, as reported by StubHub. |
| `listingAttributeCategoryList` | array \| null |  | Attribute categories attached to the listing, as reported by StubHub. |
| `deliveryTypeList` | array \| null |  | Delivery types offered for the listing, as reported by StubHub. |
| `deliveryMethodList` | array \| null |  | Delivery methods offered for the listing, as reported by StubHub. |
| `isGA` | boolean \| integer \| null |  | Whether the listing is for general admission. |
| `blendedLogicApplied` | boolean \| integer \| null |  | Whether StubHub applied blended pricing logic to the listing. |
| `blendedEvent` | boolean \| object \| null |  | Whether the event is marked as blended by StubHub. |
| `aggregateTicketCount` | integer \| null |  | Total ticket count reported for a section or group of listings. |
| `medianPrice` | number \| null |  | Median ticket price reported for a section or group of listings. |
| `isPremium` | boolean \| null |  | Whether StubHub marks the section or listing as premium. |
| `isOneListingLeftSection` | boolean \| null |  | Whether only one listing is left in the section. |
| `scoreInfo` | object \| null |  | Score details reported for the listing, such as deal or seat-quality scoring. |
| `noteBuckets` | array \| object \| null |  | Listing notes grouped by category, as reported by StubHub. |
| `popupCategory` | string \| null |  | Category label of a section or row summary entry. |
| `popupSortKey` | string \| number \| null |  | Sort key of a section or row summary entry. |
| `popupValue` | string \| number \| null |  | Value of a section or row summary entry. |
| `rowText` | string \| null |  | Row text as displayed for the listing or summary entry. |
| `sourceRowKey` | string \| null |  | Key of the source row a summary row was derived from. |
| `count` | integer \| null |  | Number of listings or tickets counted on a summary row. |
| `listings` | object |  | Legacy embedded inventory field. Current listing output uses separate billed rows instead of an embedded listing array. |
| `listingCount` | integer \| null |  | Reported listing count for the event, when available. |
| `totalListings` | integer \| null |  | Alternative source listing total. Prefer listingCount when available. |
| `activeListings` | integer \| null |  | Reported active listing count, not necessarily the number of tickets. |
| `availableTickets` | integer \| null |  | Source availability count; its meaning can differ between listings and tickets. Do not treat it as a consistent inventory total. |
| `availableTicketsText` | string \| null |  | Displayed ticket-availability text. |
| `eventType` | string \| null |  | Event type, such as MusicEvent, SportsEvent or TheaterEvent. |
| `eventTypeId` | integer \| null |  | Numeric event-type code from StubHub, separate from the text eventType. |
| `eventNameAtFestival` | string \| null |  | Event display name within a festival. |
| `eventNameWithSupport` | string \| null |  | Event display name including support acts. |
| `sellingFastInfo` | object \| null |  | Displayed selling-fast information. |
| `dateCountdownMessage` | string \| null |  | Displayed date countdown message. |
| `dateHolidayMessage` | string \| null |  | Holiday-related date message. |
| `countdownBadge` | object \| string \| null |  | Displayed countdown badge. |
| `ticketPercentRemainingMessage` | object \| null |  | Displayed ticket-percentage message and any accompanying disclaimer. |
| `merchTags` | array \| null |  | Promotional labels associated with the event. |
| `sportsMatchup` | object \| null |  | Sports matchup details, such as home team, away team and league ID. |
| `eventStatus` | string \| null |  | Published event status. |
| `scheduleState` | integer \| string \| null |  | Schedule state of the event as reported by StubHub. |
| `soldOutConfig` | object \| null |  | Sold-out display settings supplied by StubHub for the event. |
| `attendanceMode` | string \| null |  | Published attendance mode, such as an in-person event. |
| `description` | string \| null |  | Event description, limited to 500 characters. |
| `datetimeLocal` | string \| null |  | Local event start time. Check dateSource when the date was inferred from a URL. |
| `doorTime` | string \| null |  | Published door-opening time. |
| `endDate` | string \| null |  | Published event end date or time. |
| `startDate` | string \| null |  | Copy of the local start time on listing rows. |
| `datetimeUtc` | string \| null |  | UTC event time when provided. |
| `startDateTime` | string \| null |  | Start time as supplied by StubHub. |
| `endDateTime` | string \| null |  | End time as supplied by StubHub. |
| `onSaleDateTime` | string \| null |  | Published ticket on-sale time. |
| `onSaleDateTimeData` | object \| null |  | Structured ticket on-sale information. |
| `startDateTimeUtc` | string \| null |  |  |
| `endDateTimeUtc` | string \| null |  |  |
| `timeZone` | string \| null |  |  |
| `grpcStartDateTime` | integer \| number \| null |  | Alternative event start timestamp in milliseconds, when provided. |
| `grpcEndDateTime` | integer \| number \| null |  |  |
| `grpcOnSaleDateTime` | integer \| number \| null |  |  |
| `localDateTime` | string \| null |  | Formatted local event date and time. |
| `daysToEvent` | integer \| null |  | Reported number of days until the event. |
| `formattedDate` | string \| null |  | Event date as displayed by StubHub. |
| `formattedTime` | string \| null |  | Event time as displayed by StubHub. |
| `formattedDateWithDayOfWeek` | string \| null |  |  |
| `formattedDateWithoutYear` | string \| null |  |  |
| `dayOfWeek` | string \| null |  |  |
| `isTbd` | boolean \| null |  | Whether the event date is still to be determined. |
| `isDateConfirmed` | boolean \| null |  |  |
| `isTimeConfirmed` | boolean \| null |  |  |
| `isMultidayEvent` | boolean \| null |  | Whether the event spans multiple days. |
| `url` | string |  | Canonical event or entity URL. |
| `eventUrl` | string \| null |  | Link to the parent event. |
| `offerUrl` | string \| null |  | Link associated with the ticket offer. |
| `image` | string \| null |  | Published event image. |
| `imageUrl` | string \| null |  | Event image URL. |
| `sellUrl` | string \| null |  | Published link for selling tickets to the event. |
| `performers` | array \| null |  | Published performer names, links and types. |
| `performerNames` | array \| null |  | Names of performers associated with the event. |
| `venueId` | string \| null |  | Venue identifier supplied with event data; distinct from venuePageId and venueConfigId. |
| `venueName` | string \| null |  |  |
| `venueAddress` | string \| null |  | Venue street address when published. |
| `venueAddressLine2` | string \| null |  | Second address line of the venue, when published. |
| `venueMapInfo` | object \| null |  | Venue map details supplied by StubHub. |
| `noVfsBackgroundImageUrl` | string \| null |  | Background image URL used when no view-from-seat image is available. |
| `venueCity` | string \| null |  |  |
| `venueState` | string \| null |  |  |
| `venuePostalCode` | string \| null |  |  |
| `venueCountry` | string \| null |  |  |
| `venueCountryCode` | string \| null |  |  |
| `venueLatitude` | number \| null |  | Venue latitude when available. |
| `venueLongitude` | number \| null |  | Venue longitude when available. |
| `lat` | number \| null |  | Latitude for a city row, or a short alias for venueLatitude on venue profiles. |
| `lon` | number \| null |  | Longitude for a city row, or a short alias for venueLongitude on venue profiles. |
| `venueUrl` | string \| null |  | Link to the venue page. |
| `venuePageId` | string \| null |  | Venue page ID from the /venue/ URL. Use this for venueId in a new input. |
| `venueConfigId` | string \| integer \| null |  | Seat-map configuration ID, not an event ID or venue page ID. |
| `formattedVenueLocation` | string \| null |  | Displayed venue location, such as New York, NY, USA. |
| `venueCapacity` | integer \| null |  | Published venue capacity when available on a profile row. |
| `venueImageUrl` | string \| null |  | Venue profile image URL. |
| `capacity` | integer \| null |  | Alternative field for venueCapacity on venue profile rows. |
| `genres` | array \| null |  | Genres associated with the performer or venue profile. |
| `topLevelCategories` | array \| null |  | Top-level categories associated with the venue. |
| `postalAddress` | object \| null |  |  |
| `lowestPrice` | number \| null |  | Lowest event price reported by the source. |
| `highestPrice` | number \| null |  | Highest event price reported by the source. |
| `faceValueMin` | number \| null |  | Lowest reported event face value. Individual listing rows use faceValue. |
| `faceValueMax` | number \| null |  |  |
| `availability` | string \| null |  | Published offer availability. |
| `offerValidFrom` | string \| null |  |  |
| `offerCategory` | string \| null |  |  |
| `currencyCode` | string \| null |  | Event price currency; generally matches priceCurrency. |
| `buyerCurrencyCode` | string \| null |  | Currency of the buyer-facing price. |
| `eventState` | integer \| string \| null |  | Numeric event state reported by StubHub. |
| `eventStateId` | integer \| string \| null |  |  |
| `eventAvailabilityState` | string \| integer \| null |  | Availability state reported by StubHub. |
| `isActive` | boolean \| null |  |  |
| `hasActiveListings` | boolean \| null |  | Source active-listings flag. This flag is unreliable on some pages and must not be used alone as sold-out evidence. |
| `eventCountdownMessage` | string \| null |  |  |
| `soldOutMessage` | object \| string \| null |  | Sold-out message reported by StubHub, as text or a structured object. |
| `isUnderHundred` | boolean \| null |  |  |
| `isParkingEvent` | boolean \| null |  |  |
| `aggregateFavorites` | integer \| null |  | Reported number of favorites. |
| `allowPublicListing` | boolean \| null |  | Whether public ticket listing is allowed for the event. |
| `allowPublicPurchase` | boolean \| null |  | Whether public ticket purchasing is allowed for the event. |
| `hasRestrictions` | boolean \| null |  |  |
| `hasEticketsAvailable` | boolean \| null |  |  |
| `isFilteredListings` | boolean \| null |  |  |
| `isPrimaryEvent` | boolean \| null |  | Primary-event flag reported by StubHub. |
| `isRefetchedGlobalEvent` | boolean \| null |  | Event-refresh flag reported by StubHub. |
| `lastMinuteSalesDeliveryPlanId` | integer \| string \| null |  |  |
| `rowVersion` | integer \| string \| null |  | Version value supplied with the source row. |
| `viewersPastHour` | integer \| null |  | Reported event viewers in the past hour. |
| `hasSimilarListingsData` | boolean \| null |  | Whether StubHub reports similar-listing information. |
| `instantDeliveryAvailable` | boolean \| null |  | Whether instant ticket delivery is advertised. |
| `hasInstantDownload` | boolean \| null |  | Whether instant-download tickets are advertised. |
| `isGaConfig` | boolean \| null |  | Whether the event uses a general-admission seating configuration. |
| `isGeneralAdmissionOnly` | boolean \| null |  | Whether only general-admission tickets are indicated. |
| `categoryId` | integer \| string \| null |  |  |
| `categoryName` | string \| null |  | Category name attached to an event or category row. |
| `categoryTitle` | string \| null |  | Category display title. |
| `categoryUrl` | string \| null |  | Link to the category page. |
| `categorySlug` | string \| null |  | Category name as used in the page URL. |
| `parentCategoryId` | integer \| string \| null |  |  |
| `parentTitle` | string \| null |  | Parent category title on category rows. |
| `topLevelCategoryId` | integer \| string \| null |  |  |
| `categories` | array \| null |  | Categories associated with the event. |
| `grpcCategories` | array \| null |  | Alternative category information supplied by StubHub. |
| `priceClass` | string \| null |  | Price classification supplied by StubHub. |
| `eventMetadata` | object \| null |  | Additional event information supplied by StubHub. |
| `samePerformerEvents` | array \| object \| null |  | Other events associated with the same performer, when provided. |
| `eventNotes` | string \| null |  | Published event notes. |
| `eventRestrictions` | string \| null |  | Published event restrictions. |
| `sellerListingNotes` | string \| null |  | Seller notes associated with ticket listings. |
| `priceHistogram` | object \| array \| null |  | Reported distribution of ticket prices. |
| `ticketClasses` | array \| null |  | Ticket classes offered for the event. |
| `listingCompliance` | string \| object \| null |  | Listing disclosure information supplied by StubHub. |
| `priceDisplayStrategy` | string \| object \| null |  | Source information about how ticket prices are displayed. |
| `geoJsonUrl` | string \| null |  | Link to available seat-map geometry in GeoJSON format. |
| `geoJsonInlayUrl` | string \| null |  |  |
| `geoJsonEmptySeatsOverlayUrl` | string \| null |  |  |
| `geoJsonMetadata` | object \| null |  |  |
| `svgMapUrl` | string \| null |  | Link to an available SVG seat map. |
| `seatMap` | object |  | Available zone, section and row geometry when includeSeatMap is enabled. It does not represent individual-seat coordinates or ticket availability. |
| `cardText` | array \| string \| null |  | Text from the event's displayed card, when included. |
| `gridMeta` | object \| null |  | Source list-page metadata, when retained. |
| `entityType` | string \| null |  | Suggested entity kind: performer, venue, grouping, category or event. |
| `entityId` | string \| null |  | Numeric entity ID extracted from a suggestion's URL. |
| `searchIndexId` | integer \| string \| null |  | Source identifier for a suggestion. |
| `subtitle` | string \| null |  | Secondary description on a suggestion row. |
| `rank` | integer \| null |  | Suggestion rank reported by StubHub. |
| `query` | string \| null |  | Search phrase that produced the suggestion. |
| `performerId` | string \| null |  | StubHub performer identifier. |
| `performerSlug` | string \| null |  | Performer name as used in its URL. |
| `bio` | string \| null |  | Published performer biography, limited to 500 characters. |
| `leagueId` | string \| integer \| null |  | Sports league identifier associated with the performer. |
| `isTeamSport` | boolean \| null |  | Whether the performer represents a team sport. |
| `isResidency` | boolean \| null |  | Whether a residency is indicated for the performer. |
| `hottestEventId` | string \| null |  | ID of an event highlighted on the performer profile. |
| `hottestEventMessage` | string \| null |  | Message for the highlighted event. |
| `numViewersCount` | integer \| null |  | Viewer count reported on the performer profile. |
| `numViewersMessage` | string \| null |  | Displayed performer viewer-count message. |
| `numAvailableEvents` | integer \| null |  | Reported number of available performer events. |
| `totalUnfilteredEventsCount` | integer \| null |  | Reported event total before filtering. |
| `spotifyTopTrackId` | string \| null |  | Spotify track ID displayed on the performer profile. |
| `categorySummary` | object \| null |  | Category summary associated with the performer. |
| `city` | string \| null |  | City name on a city row. |
| `stateProvince` | string \| null |  | State or province on a city row. |
| `country` | string \| null |  | Country on a city row. |
| `eventCount` | integer \| null |  | Reported number of performer events in the city. |
| `citySlug` | string \| null |  | City text from a performer city-filter URL. |
| `cityId` | integer \| string \| null |  | City ID from a performer city-filter URL. |
| `address` | object |  | Structured venue address when available. The street may include its number; unit can remain empty. |
| `geo` | object |  |  |
| `person` | object |  |  |
| `org` | object |  |  |
| `web` | object |  |  |
| `leadSource` | string \| null |  |  |
| `leadReveal` | string \| null |  |  |
| `leadAbsences` | object |  |  |
| `phones` | array |  | Venue or box-office phone numbers when actually published. Platform customer-service contacts are excluded; values are often absent. |
| `emails` | array |  | Venue email addresses when actually published. Platform contact addresses are excluded; values are often absent. |

## Sample preview

All 2 rows of the free sample, one column per line; personal contact columns removed and emails masked. [Full sample CSV](https://shop.opendata.best/samples/stubhub-tickets.csv)

| Column | Row 1 | Row 2 |
|---|---|---|
| `title` | Example Jazz Night | Sample Folk Festival |
| `eventId` | 10481234 | 20489901 |
| `url` | https://www.stubhub.com/event/10481234 | https://www.stubhub.com/event/20489901 |
| `lowestPrice` | 45.00 | 29.00 |
| `venueName` | Example Hall | Sample Arena |
| `venueCity` | Austin | Austin |
| `id` | 10481234 | 20489901 |
| `offerUrl` | https://www.stubhub.com/event/10481234 | https://www.stubhub.com/event/20489901 |
| `venueUrl` | https://www.stubhub.com/event/10481234 | https://www.stubhub.com/event/20489901 |
| `highestPrice` | $29.99 | $29.99 |

Prices include or exclude fees as shown on the public page and can change after collection.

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
Use the OpenData MCP server to collect StubHub Resale Events data. Request: Artist, team, show or city: New York Yankees. Return up to 20 rows (one row per entity) as a table with these columns: title, eventId, url, lowestPrice, venueName, venueCity, id, offerUrl, venueUrl, highestPrice. Tell me how many rows were delivered and what they cost before showing them.
```

**Prompt to analyse the CSV**

```text
I attached a CSV export of StubHub Resale Events (10 columns, one row per entity). Sort by local start time to compare event dates. Filter by venue city to keep games in the team’s home city. Compare the lowest and highest resale prices within one currency. Use only the values in the file and point out empty columns instead of guessing. Note: Prices include or exclude fees as shown on the public page and can change after collection.
```

## n8n, Clay and Make

All three run `lentic_clockss/stubhub-scraper` with your Apify token; cap spending with `maxTotalChargeUsd`.

**Apify API**

```bash
curl -X POST "https://api.apify.com/v2/acts/lentic_clockss~stubhub-scraper/run-sync-get-dataset-items?maxTotalChargeUsd=1" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"query": "lakers", "maxResults": 3}'
```

**n8n**: Apify node ([integration docs](https://docs.apify.com/platform/integrations/n8n)) → *Run an Actor and get dataset* → Actor `lentic_clockss/stubhub-scraper` → paste the example input. Or the [n8n-nodes-opendata-actors](https://github.com/kaneliu120/n8n-nodes-opendata-actors) community node with *Max Total Charge (USD)* (`maxTotalChargeUsd`, default $1).

**Clay**: *Run Apify Actor* ([Clay × Apify](https://www.clay.com/integrations/data-provider/apify)); replace the `{{…}}` placeholder with a column reference.

```json
{
  "actorId": "lentic_clockss/stubhub-scraper",
  "input": {
    "query": "lakers",
    "maxResults": 3,
    "startUrls": [
      "{{StubHub URLs}}"
    ]
  }
}
```

**Make**: Apify *Run an Actor* ([integration docs](https://docs.apify.com/platform/integrations/make)) with *Run synchronously* → *Get Dataset Items* (`defaultDatasetId`) → Google Sheets / CRM.

## Pricing, billing and limits

- One delivered row = one billable unit on every channel. A confirmed empty result, an input error, a source failure or a timeout creates no billable rows.
- OpenData Shop: first 1,000 rows $5.00 per 1,000, additional rows $3.00 per 1,000, $1.00 minimum. Missing rows are credited to your account balance automatically ([refund policy](https://shop.opendata.best/pages/refund)).
- MCP gateway: $0.005 per delivered row (prepaid OpenData balance).
- x402: $0.003 per delivered row in USDC on Base.

### How much does it cost to scrape StubHub?

Pay-per-event pricing includes platform usage. The start event is $0.005 per GB of Actor memory, with a minimum of one event. At the default **256 MB**, the start fee is **$0.005**, plus delivered rows:

| Apify plan | Price per row | Price per 1,000 rows |
| --- | --- | --- |
| Free | $0.003 | $3.00 |
| Starter | $0.003 | $3.00 |
| Scale | $0.0026 | $2.60 |
| Business | $0.0022 | $2.20 |
| Platinum | $0.002 | $2.00 |
| Diamond | $0.0016 | $1.60 |

`maxResults` applies to each input (default 70, up to 500; larger requests are split into parts of 70). Profiles and listings share that input's limit. Free Apify plans are limited to 200 rows per run and 10 runs.

The whole run stops at **Maximum cost per run** (`maxTotalChargeUsd` in the API). Example: three event URLs returning five listing rows each give 15 rows. On the Free plan at 256 MB, that is `15 × $0.003 + $0.005 = $0.050`.

- The Apify Free plan includes **$5.00** in monthly usage credit (about **1,666 rows** at `$0.003` per row across Free-plan runs capped at 200 rows per run).

### Limitations

- Each order is one search on stubhub.com, not other country domains, a date-range search or individual seating-zone or ticket rows.
- Prices include or exclude fees exactly as the public page shows them at collection time.
- Seller contacts, broker identities, seat holds and ticket purchases are excluded.
- You can order 1 to 70,000 rows, but fewer may match, and resale prices can change after collection.

- Missing inventory is not sold-out evidence. Check `inventoryStatus` and `inventoryComplete`; `hasActiveListings` alone is unreliable.
- Small row limits can make inventory incomplete and prevent tracking updates.
- Some listings lack authoritative IDs; fallback identities can change with displayed labels.
- Sitemap rows can describe old URLs and do not confirm current prices or availability.
- Regional coverage, complete tours and complete venue calendars are not guaranteed.
- Examples show input shapes, not verified current availability. Replace event links with current targets.
- A plain (not graceful) abort stops the run immediately and delivers nothing.

## FAQ

**What information is in the StubHub tickets file?**

Each row describes an event with its title and performers. You can compare the lowest and highest resale prices in the stated currency. Venue names and cities show where events take place, and local start times and end dates help you compare schedules. Event, offer and venue links lead back to StubHub.

**How do I search StubHub for one team, artist or city?**

Fill in Artist, team, show or city (required) with the words you would type into the StubHub search box, such as New York Yankees, Hamilton or Las Vegas. Each order is one StubHub search on stubhub.com; to narrow by date, sort or filter local start times in the file.

**Do StubHub prices in the file include fees?**

Fees are included or excluded exactly as the public StubHub page shows them. The file covers public events on stubhub.com, without broker identities, seller contacts or purchases. You can order 1 to 70,000 rows.

**Can I compare StubHub resale prices for one team's home games?**

Yes. Search for the team, then filter by venue city to keep its home games. Sort by local start time and compare the lowest and highest resale prices from game to game. To follow several teams, place one order per team.

**When will my StubHub file arrive, and how current are the prices?**

Listings are collected after payment, so prices are the resale asks at that time and change later. Most orders arrive within 24–48 hours of payment and every order within 72 hours. If fewer events match than you paid for, the amount for the missing rows is credited to your account balance automatically.

**Is it legal to scrape StubHub?**

This Actor collects public data. You are responsible for checking applicable terms and data-protection law; personal data requires a lawful basis.

**Why did my run end as ABORTED?**

Runs no longer pause as ABORTED when the timeout is too short; they end SUCCEEDED with partial results, as described above. ABORTED means the run was aborted. Use Abort gracefully to keep the rows collected so far and get a cursor.

**How many results can I get?**

Request up to 500 rows per input, subject to available data, page limits, your maximum charge and the Free-plan limits above. Increasing maxResults does not guarantee that many rows exist.

**Why are some fields empty?**

StubHub does not expose every field on every page. Venue capacity, precise seats and performer details may be missing. Venue phone numbers and email addresses should not be expected.

**Why do `leadAbsences` reasons look different from earlier runs?**

From November 2026 the reasons are English codes. Earlier runs returned Chinese-language labels. Each entry is still an object; only reason changed, and surface keeps the same text. If you filter on the old labels, switch to the new codes: Rows Fields Earlier reason (JSON-escaped) New reason leadSource search phones , emails , address.unit , person , web.website , web.socials ; address.street on performer, suggestion, category and city rows; geo on performer, suggestion and category rows "\u672c\u7ad9\u65e0" not_on_list_page leadSource search address.street on event cards; geo on event and city rows "\u672a\u9a8c\u8bc1" not_verified leadSource detail or entity All of the above Either label not_verified Example: {"reason":"not_on_list_page","surface":"listings are anonymous sellers"} . not_on_list_page means the search result does not carry the field; not_verified means this row did not check it.

**Can I track price changes?**

Use trackChanges with event listings. Only complete inventory observations update snapshots; partial observations are skipped. alertWebhookUrl receives change alerts after the first snapshot. Removed listings do not prove completed sales.

**Can I use a UK event ID on stubhub.com?**

No. Keep regional URLs on their original host. Matching numbers can refer to different events across storefronts; a selectable host does not guarantee every mode works there.

## Related events & tickets sources

- [AXS Event Data | Venues, On-Sale Dates & Ticket Status](axs-com.md)
- [Eventbrite Public Events | Dates, Locations & Organizers](eventbrite-com.md)
- [Eventim European Events | Venues, Cities & Dates](eventim-com.md)
- [Polymarket Prediction Events | Odds, Volume & Status](polymarket-com.md)
- [SeatGeek Events | Ticket Prices, Deal Scores & Venues](seatgeek-com.md)
- [Ticketmaster Events | Dates, Venues & Sale Status](ticketmaster-com.md)

_Generated 2026-11-30 from the live shop catalog, the Actor schemas and README, and the channel configs. Every link returned HTTP 200 when generated._
