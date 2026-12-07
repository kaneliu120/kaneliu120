# SeatGeek Events | Ticket Prices, Deal Scores & Venues

**SeatGeek 演出赛事｜票价、Deal Score 与场馆**

Events & tickets / 演出票务 · Source: seatgeek.com · Full web page: [https://kaneliu120.github.io/datasets/seatgeek-com/](https://kaneliu120.github.io/datasets/seatgeek-com/)

Compare SeatGeek events in your city in a spreadsheet, with dates, venues and links. Ticket price summaries appear when available and can be empty.

| | |
|---|---|
| Coverage | SeatGeek events, performers, venues and individual ticket listings with prices and seat locations (US and Canada), one row per entity. |
| Collection modes | Auto (infer from the fields you fill) (`auto`), City events (`city`), Performer / team (`performer`), Venue (`venue`), Single event (by ID or link) (`event`), Category landing (`category`), Sports (`sports`), Keyword search (`search`), Discover entities (`discover`) |
| Row contract | 1 row = 1 entity. Each row is one SeatGeek event for the US or Canadian City and optional Event type you choose. |
| Output fields | 180 documented; free sample has 72 columns, collected 2026-11-27 |
| Order size | 1–100,000 rows per shop order (default 200) |

## Where to get it

| Channel | Link |
|---|---|
| OpenData Shop | [Order as CSV or Excel (English product page)](https://shop.opendata.best/products/seatgeek-events) |
| OpenData Shop | [中文商品页](https://shop.opendata.best/products/seatgeek-events?lang=zh) |
| Free sample | [Online sample preview](https://shop.opendata.best/samples/seatgeek-events) |
| Free sample | [Download the sample CSV (no login)](https://shop.opendata.best/samples/seatgeek-events.csv) |
| Claude | [Connect Claude to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-claude) |
| Gemini | [Connect Gemini CLI to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-gemini) |
| MCP gateway | [OpenAPI description of this source's MCP tool](https://ai.opendata.best/s/seatgeek-com/openapi.json) |
| Apify Store | [Apify Actor seatgeek-scraper](https://apify.com/lentic_clockss/seatgeek-scraper) |
| x402 (USDC on Base) | [OpenAPI description, pay per row without an account](https://x402.opendata.best/s/seatgeek-com/openapi.json) |
| RapidAPI | [RapidAPI listing (kaneliu10 team)](https://rapidapi.com/kaneliu10/api/seatgeek-events-and-tickets) |
| APIHub.io gateway | [OpenAPI 3.0 description of the APIHub.io gateway](https://ah-seatgeek-com.opendata.best/s/seatgeek-com/openapi.json) |
| n8n | [n8n-nodes-opendata-actors (OpenData Catalog node, source seatgeek-com)](https://www.npmjs.com/package/n8n-nodes-opendata-actors) |
| Wiki | [Encyclopedia article for this Actor / Worker](https://kaneliu120.github.io/wiki/actors/seatgeek-com/) |
| Wiki | [Directory of all public Apify Actors and Workers](https://kaneliu120.github.io/wiki/apify-actors/) |
| Hugging Face | [Sample CSV on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/samples/seatgeek-events.csv) |
| Hugging Face | [Product documentation on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/products/seatgeek-com.md) |
| Web page | [https://kaneliu120.github.io/datasets/seatgeek-com/](https://kaneliu120.github.io/datasets/seatgeek-com/) |

MCP endpoint for this source: `https://ai.opendata.best/s/seatgeek-com/mcp` · all sources: `https://ai.opendata.best/mcp` (MCP clients only).

x402 pay-per-call endpoint: `https://x402.opendata.best/s/seatgeek-com/v1/events` (402 quote, USDC on Base).

## Overview

You get a file with one row per event, read from public SeatGeek pages for the US or Canadian city you choose. SeatGeek is an independent marketplace, separate from Ticketmaster.

You can compare event names, performers, local and UTC times and venues. Addresses and map positions help you place each event. Event and venue links let you review the original pages. Lowest, average and highest ticket prices and the lowest good-deal price appear when the site shows them and can be empty. The file also carries SeatGeek Deal Score for each event.

### What the file contains

- **Events and times.** You can see event names, performers, local and UTC times and whether a date or time is still to be confirmed.
- **Ticket prices and scores.** You get SeatGeek Deal Score and any published lowest, average, highest and good-deal ticket prices; all four price summaries can be empty.
- **Venues and page links.** You get venue names, addresses and map positions, plus event and venue links to review the original pages.

### What does SeatGeek Scraper do?

SeatGeek Scraper collects information from `seatgeek.com` for event research and ticket-price comparisons. Each dataset row represents one entity or ticket listing, not a whole inventory hidden inside one row.

- **Browse events:** choose `city`, `performer`, `venue`, `category` or `sports`.
- **Select an event:** use `event` with an event URL or ID.
- **Search:** use `search` for matching events, performers and venues.
- **Discover:** use `discover` for a selected entity type.
- **Ticket listings:** `includeListings` is off by default. Each listing is a separately billed row; event details are copied onto it.
- **Optional detail:** `includeSeatMap` adds available map information; `includeRaw` retains original entity data. Both are off by default.

### What data can you extract from SeatGeek?

#### Event and discovery rows

Each row has a `rowType` that names what it describes: `event`, `performer`, `venue`, `taxonomy` or `performer-section`. Browsing by city, performer, venue, category or sport returns `event` rows. `discover` returns rows of the entity type you select. `search` returns matching events, performers and venues, each under its own `rowType`. Fields depend on the row type.

Before 18 November 2026, 05:17 UTC, performer, venue, taxonomy and performer-section rows were delivered with `rowType: "event"`. If you filter on `rowType`, add the new values. `type` carries the same values as before.

| Field | Description | Example |
| --- | --- | --- |
| `rowType` | What the row describes | `event`, `performer`, `venue` |
| `id` | Event or entity identifier | `17123456` |
| `title` | Event title or entity name | `New York Knicks vs. Boston Celtics` |
| `type` | Event category or entity type | `nba`, `performer` |
| `datetimeLocal` | Start time at the venue | `2026-11-20T19:30:00` |
| `datetimeUtc` | Start time in UTC | `2026-11-21T00:30:00Z` |
| `venueName` | Venue name | `Madison Square Garden` |
| `venueCity` | Venue city | `New York` |
| `venueCountry` | Venue country | `US` |
| `lowestPrice` | Lowest reported event price | `85` |
| `currency` | ISO currency code when supplied by the source | `USD` |
| `listingCount` | Reported listings, not delivered rows | `342` |
| `performerNames` | Performing acts or teams | `["New York Knicks"]` |
| `url` | SeatGeek page | `https://seatgeek.com/events/17123456` |
| `slug` | Discovery identifier for later input | `new-york-yankees` |
| `numUpcomingEvents` | Upcoming count, when available | `12` |
| `score` | SeatGeek popularity score | `0.82` |

#### Ticket-listing rows

These rows use `rowType: "listing"`. Event dates, venue details and the event URL accompany each listing.

| Field | Description | Example |
| --- | --- | --- |
| `listingId` | Ticket listing identifier; also `id` | `example-listing-001` |
| `eventId` | Parent event identifier | `17123456` |
| `section` | Seating section | `101` |
| `row` | Seat row label | `12` |
| `seats` | Seat numbers, if supplied | `["1", "2"]` |
| `quantity` | Tickets available in this listing | `2` |
| `splitQuantities` | Allowed purchase quantities | `[2]` |
| `price` | Price excluding fees | `180` |
| `priceWithFees` | Price including fees | `214.25` |
| `dealScore` | SeatGeek listing value score | `82.4` |
| `deliveryMethod` | Ticket delivery method | `mobile_transfer` |
| `currency` | Listing or inventory ISO currency code | `USD` |
| `inventoryCurrency` | Currency information from the source | `USD` |
| `inventoryComplete` | Whether the collected inventory was complete | `true` |
| `inventoryUnfilteredTotal` | Inventory count before filters | `342` |
| `seatGeometryStatus` | Seat-to-map join: `matched`, `partial`, `unmatched`, `no_seat_numbers` | `matched` |
| `seatGeometrySource` | Which join path matched: `primary`, `spatial_key` or `suffix` | `spatial_key` |
| `rawFields` | Original fields for this listing | `{"id":"example-listing-001"}` |

An inventory total is not a promise that every listing is in your dataset: filters and `maxResults` still apply.

Since 18 November 2026, 05:17 UTC, listing rows no longer carry the undocumented `sourceTag` key. The same source value remains in `rawFields.st`.

### How to scrape SeatGeek

1. Open SeatGeek Scraper in Apify Console.
2. Fill one target field and leave `mode` on `auto`.
3. Set `maxResults` to `3` for a small first run.
4. Click **Start** and wait for completion.
5. Open the dataset and download the rows.

Empty input starts an example run using `city: "nyc"` and at most 3 rows. Normal pricing applies; this is not a free preview. One filled target selects its matching mode automatically. Use explicit `mode` for `sports` or `discover`.

#### City

Enter a city slug such as `nyc`, `chicago` or `toronto`. Optionally select a `cityTab`.

#### Performer

Enter `performerSlug` to list a team's or act's events.

#### Venue

Enter `venueSlug` to list events at that venue.

#### Event

Paste `eventUrl` or enter numeric `eventId`. Turn on `includeListings` for individual ticket rows instead of event metadata.

#### Category

Enter `categorySlug`, such as `mlb-tickets`, to browse that category.

#### Sports

Set `mode: "sports"`. With no category, the Actor uses the sports listing.

#### Search

Enter `query` for mixed event, performer and venue matches. With `includeListings`, only matching events are used to collect ticket rows.

#### Discover

Set `mode: "discover"` and choose `discoverType`. `query` is optional. Use returned IDs or slugs as inputs for later runs.

With `discoverType: "events"`, `city` scopes the event list to that city and `dateFrom`/`dateTo` bound the date window — all three filter server-side via SeatGeek's public API.

### What you can do with it

- Sort by local event date to compare scheduled events.
- Filter by event type to compare similar entertainment.
- Count events by venue to compare activity across the city.

### Why use this SeatGeek scraper?

- **Row-based billing:** failed pages do not become charged result rows; the start fee is separate.
- **Partial delivery:** a run that reaches its timeout delivers the rows collected so far and gives you a cursor to continue.
- **Visible problems:** input errors identify what to fix; run records retain warnings.
- **Source values:** missing seat details and contacts are not invented.
- **Several inputs:** submit multiple URLs or event IDs in one run.
- **No proxy setup:** you do not need to set up proxies.

## 中文说明

每条是与你选择的美国或加拿大“城市”及可选“活动类型”匹配的一场 SeatGeek 活动。你可以比较活动日期、表演者和场馆，并查看有提供时的票价汇总。

你会得到一份文件，每条对应一场活动，内容来自所选美国或加拿大城市的 SeatGeek 公开页面。SeatGeek 是独立于 Ticketmaster 的交易平台。

你可以比较活动名称、表演者、当地时间、UTC 时间和场馆。地址和地图位置便于了解活动地点，活动及场馆链接可打开原始页面。最低、平均和最高票价，以及划算票中的最低价，仅在网站展示时提供，也可能为空。文件还含每场活动的 SeatGeek Deal Score。

- **活动与时间**：你可以查看活动名称、表演者、当地时间和 UTC 时间，以及日期或时间是否尚待确认。
- **票价与评分**：你会得到 SeatGeek Deal Score 及已公开的最低、平均、最高和划算票价；这 4 项票价汇总都可能为空。
- **场馆与页面链接**：你会得到场馆名称、地址和地图位置，以及可打开原始页面的活动和场馆链接。

**用法**

- 按活动当地日期排序，比较已排期活动。
- 按活动类型筛选，比较相似娱乐活动。
- 按场馆统计活动数，比较全城的活动情况。

**限制**

- 仅覆盖美国和加拿大城市，不支持表演者或球队搜索、单个座位明细、最低评分筛选或日期范围筛选。
- 不含卖家账户、票商身份、个人联系方式、锁座和购票。
- 可选择 1 至 100,000 条，但匹配结果可能较少；价格反映采集时情况，也可能为空。

## Input parameters

All 29 parameters of the Apify Actor `lentic_clockss/seatgeek-scraper` (from its input schema).

| Parameter | Title | Type | Default / allowed | What it does |
|---|---|---|---|---|
| `mode` | Mode | string | default `"auto"`; one of `auto`, `city`, `performer`, `venue`, `event`, `category`, `sports`, `search`, `discover` | Choose what to collect, or leave Auto to select the mode from your target fields. Use Discover explicitly when query should filter a discovery list rather than run keyword search. |
| `startUrls` | SeatGeek page URLs | array | — | List SeatGeek event, performer, venue, city or category URLs. The page type is detected for each URL. |
| `city` | City slug | string | — | Enter a SeatGeek city slug such as nyc, chicago, toronto, montreal or vancouver. This selects city mode when no higher-priority target is filled. |
| `performerSlug` | Performer or team slug | string | — | Enter the performer or team slug, such as new-york-yankees, to list its events. |
| `venueSlug` | Venue slug | string | — | Enter a venue slug, such as madison-square-garden, to list its events. |
| `eventUrl` | Event URL | string | — | Enter a SeatGeek event URL ending in the event number. The event ID is read from the URL when eventId is not filled. |
| `eventId` | Event ID | string | — | Enter the numeric SeatGeek event ID, with at least 5 digits. Put a full event link in eventUrl instead. |
| `listingIds` | Event IDs | array | — | Enter a list of numeric SeatGeek event IDs. Despite the field name, these are event IDs, not individual ticket listing IDs. |
| `detailUrls` | Event detail URLs | array | — | Enter a list of SeatGeek event URLs. These select the same event-detail collection as eventUrl. |
| `categorySlug` | Category slug | string | — | Enter a category slug such as sports-tickets, concert-tickets or mlb-tickets. |
| `query` | Search keyword or discovery filter | string | — | Enter a keyword for search mode, which can return events, performers and venues. With mode set to discover, this is an optional text filter. |
| `dateFrom` | Date from | string | — | For mode=discover with discoverType=events: only events on or after this date (YYYY-MM-DD, compared against the event's UTC date). Combined with city, filters server-side via SeatGeek's public API. |
| `dateTo` | Date to | string | — | For mode=discover with discoverType=events: only events on or before this date (YYYY-MM-DD, compared against the event's UTC date; the whole dateTo day is included). |
| `discoverType` | Discovery type | string | default `"performers"`; one of `performers`, `venues`, `taxonomies`, `events`, `recommendations`, `performerSections` | Choose the entity type to collect in discover mode. Source availability varies; performerSections also requires a numeric performerId. |
| `maxResults` | Max results per input | integer | default `70`; 1–500 | Maximum Dataset rows for each listed start/detail URL or event ID; a scalar city, performer, venue, event, category, sports, search, or discover target counts as one input. Default 70. Larger values are collected in parts of 70. Event and ticket-listing rows count together. The run stops at your maximum total charge. Free Apify plan: 200 rows per run and 10 runs. |
| `includeListings` | Include ticket listings | boolean | default `false` | Return one separately billed dataset row per ticket listing, with event details copied onto it. Each listing has rowType listing and counts toward maxResults for its input. |
| `cityTab` | City event category | string | one of `concerts`, `sports`, `theater`, `festivals`, `comedy`, `family`, `nightlife` | Filter city events to concerts, sports, theater, festivals, comedy, family or nightlife. |
| `minDealScore` | Minimum deal score | number | 0–100 | With includeListings, keep listings whose dealScore meets this threshold from 0 to 100. inventoryUnfilteredTotal retains the inventory count before filtering. |
| `listingFilters` | Ticket listing filters | object | — | Filter by minPrice or maxPrice including fees, quantity, sections, markets or deliveryMethods; sort by price, priceDesc or dealScore. quantity must be an available purchase split, and inventoryUnfilteredTotal retains the count before filtering. |
| `maxPages` | Maximum catalog pages | integer | default `1`; 1–50 | Set how many catalog pages to inspect while finding events or discovery entities. This is not a ticket listing count. |
| `includeSeatMap` | Include seating map | boolean | default `false` | Include available seating-map information and matching seat geometry. General-admission or missing seats are not assigned invented coordinates. |
| `enrichDetails` | Include venue details | boolean | default `true` | Include venue address and organization details where available. This does not add a phone or email lookup; those contact arrays remain empty. |
| `includeRaw` | Include original entity data | boolean | default `false` | Keep original event or entity data in raw; ticket listings already retain rawFields. Large row details may be stored as run key-value-store attachments referenced by inventoryStorage. |
| `trackChanges` | Compare complete inventories | boolean | default `false` | Compare complete, unfiltered inventory snapshots when available; this is skipped for ticket-listing rows. Missing listings are not confirmed sales, and no recurring runs are started. |
| `alertWebhookUrl` | Tracking alert URL | string | — | With trackChanges, send an alert to this URL only when a complete inventory comparison finds changes. No alert is sent for the first snapshot or skipped listing-row tracking. |
| `eventHints` | Previous event details | object | — | Optionally map old event IDs to title, venueId and datetimeUtc to help match an unavailable event. Matching is probabilistic; ambiguous candidates are not substituted. |
| `performerId` | Performer ID | string | — | Enter a numeric performer ID when discoverType is performerSections. |
| `clientId` | SeatGeek client ID | string | — | Optional SeatGeek public API client_id override for catalog and discovery requests. Leave empty to use the built-in client ID. |
| `cursor` | Continue from cursor | string | — | Continue a run that stopped at its time limit or was aborted gracefully: paste RUN_SUMMARY.nextCursor from that run and keep the rest of the input the same. A cursor works once and is valid for 6 hours. Usually leave empty. |

### Example input

**Example input**

```json
{
  "city": "nyc",
  "cityTab": "concerts",
  "maxResults": 3
}
```

**Example input**

```json
{
  "performerSlug": "new-york-yankees",
  "maxResults": 3
}
```

**Example input**

```json
{
  "venueSlug": "madison-square-garden",
  "maxResults": 3
}
```

## Output fields

| Field | Type | Title | Description |
|---|---|---|---|
| `rowType` | string | Row type | What the row describes: listing is one ticket listing, event is one event, and performer, venue, taxonomy and performer-section are discovery or search entities. Before 18 November 2026, 05:17 UTC, those entities were delivered as event. |
| `listingId` | string \| null | Listing ID | SeatGeek ticket listing ID. On listing rows this is also the top-level id. |
| `section` | string \| null | Section | Formatted seating-section name supplied by SeatGeek. |
| `sectionCode` | string \| null | Normalized section | Normalized seating-section code. |
| `sectionRow` | string \| null | Unnormalized section | Original section label supplied by SeatGeek. |
| `row` | string \| null | Row | Formatted seat-row label. |
| `rowCode` | string \| null | Normalized row | Normalized seat-row code. |
| `quantity` | integer \| null | Available quantity |  |
| `seats` | array \| null | Seat numbers | Individual seat numbers when the source supplies them. |
| `splitQuantities` | array \| null | Allowed purchase splits | Ticket quantities that can be purchased from this listing. |
| `splitType` | string \| null | Split type | Purchase-splitting rule, such as default, any or neverleaveone. |
| `price` | number \| null | Price excluding fees |  |
| `priceWithFees` | number \| null | Price including fees |  |
| `fees` | number \| null | Fees |  |
| `displayPrice` | number \| null | Display price |  |
| `displayFees` | number \| null | Display fees |  |
| `currency` | string \| null | Currency | ISO currency code supplied by SeatGeek, such as USD or CAD, when available. |
| `dealScore` | number \| null | SeatGeek deal score |  |
| `dealGrade` | string \| null | Deal grade | SeatGeek deal grade, represented as a string. |
| `estimatedValue` | number \| null | Estimated value | Ticket value estimate supplied by SeatGeek. |
| `ticketFormat` | string \| null | Ticket format | Ticket format, such as mobile or electronic, when supplied. |
| `seatDealQuality` | array \| object \| number \| null | Seat deal quality | Deal quality values SeatGeek supplies for the seats in this listing, one per seat, when supplied. |
| `eTicket` | boolean \| null | Is e-ticket | Whether the listing is marked as an electronic ticket. |
| `isAffirmEligible` | boolean \| null | Affirm eligible | Whether the listing offers Affirm installment payments; this is not an age restriction. |
| `marqueeModeEnabled` | boolean \| null | Marquee mode enabled | Whether SeatGeek marks this listing for marquee display; this is not a mobile-entry flag. |
| `seatGroupKey` | string \| null | Seat group key | Identifier grouping listings with the same section and row. |
| `brokerNotes` | string \| null | Seller notes | Seller notes about the listing, such as viewing restrictions or purchase splits. |
| `deliveryMethod` | string \| null | Delivery method | Ticket delivery method, such as mobile_transfer or electronic. |
| `deliveryInfoId` | string \| integer \| null | Delivery info key | Identifier of the listing delivery information. |
| `deliveryDetails` | object \| null | Delivery details | Available delivery information for this listing. |
| `adaSubtypes` | array \| null | ADA subtypes | Accessible-seating categories supplied for the listing. |
| `adaDetails` | string \| null | ADA details | Accessible-seating notes supplied for the listing. |
| `spatialCollectionIds` | array \| null | Spatial collection IDs | References to collections of seating-map geometry. |
| `seatgeekPrice` | number \| null | SeatGeek base price | Base ticket price supplied by SeatGeek. |
| `seatgeekFees` | number \| null | SeatGeek base fees | Ticket fees supplied by SeatGeek. |
| `seatgeekDisplayPrice` | number \| null | SeatGeek display price | Display price supplied by SeatGeek. |
| `shippingFee` | number \| null | Shipping fee | Shipping fee, when supplied. |
| `inHandDate` | string \| null | In-hand date | Date the seller expects to have the tickets, in YYYY-MM-DD format. |
| `mapKey` | string \| null | Seat-map key | Reference used to match the listing to seating-map geometry. |
| `seatFeatureIds` | array \| null | Seat feature indices | Identifiers of features associated with these seats. |
| `seatFeatureDetails` | array \| null | Seat feature details | Available descriptions of the seat features. |
| `seatViewFlatImageGUID` | string \| null | 2D seat-view GUID | Identifier of the two-dimensional seat-view image. |
| `seatViewSphericalImageGUID` | string \| null | 360 seat-view GUID | Identifier of the panoramic seat-view image. |
| `packagePriceTypeLabel` | string \| null | Package price type label | Price label for a ticket package. |
| `packageTypeDescription` | string \| null | Package type description | Description of the ticket package. |
| `pricingPackageType` | string \| null | Pricing package type | Package pricing category supplied by SeatGeek. |
| `isObstructedView` | boolean \| null | Obstructed view | Whether the listing is marked as having an obstructed view. |
| `isPartialView` | boolean \| null | Partial view | Whether the listing is marked as having a partial view. |
| `isWheelchairAccessible` | boolean \| null | Wheelchair accessible | Whether the listing is marked as wheelchair accessible. |
| `taxesPerTicket` | number \| null | Taxes per ticket | Tax amount per ticket, when supplied. |
| `isVerifiedPrimary` | boolean \| null | Verified primary | Whether SeatGeek identifies the listing as an official primary-ticket offer. |
| `standingRoomOnly` | boolean \| null | Standing room only | Whether the listing is marked as standing room only. |
| `instantDownload` | boolean \| null | Instant download | Whether the listing is marked as available for instant download. |
| `pickupOnly` | boolean \| null | Pickup only | Whether the listing requires ticket pickup. |
| `isEligibleForPromo` | boolean \| null | Promo eligible | Whether the listing is marked as eligible for a promotion. |
| `isSeatGeekCheckoutOnly` | boolean \| null | SeatGeek checkout only | Whether checkout is restricted to SeatGeek. |
| `isSeatInfo` | boolean \| null | Has seat info | Whether SeatGeek marks additional seat information as available. |
| `obstructedViewCaption` | string \| null | Obstructed-view caption | Description of the obstructed view. |
| `partialViewCaption` | string \| null | Partial-view caption | Description of the partial view. |
| `coordinates` | object \| null | Seat-map coordinates | Available seating-map coordinates. |
| `groupRanking` | integer \| null | Group ranking | SeatGeek ranking value for the listing group. |
| `hidden` | boolean \| null | Hidden listing | Whether SeatGeek marks the listing as hidden. |
| `seatDetailIds` | array \| null | Seat detail IDs | Identifiers for additional seat details. |
| `seatGeekAddedNotes` | string \| null | SeatGeek added notes | Additional listing notes supplied by SeatGeek. |
| `seatInfoCaption` | string \| null | Seat info caption | Caption describing seat information. |
| `sellerDirectBrokerId` | integer \| null | Direct seller ID | Direct-seller identifier supplied with the listing. |
| `stubhubBrokerId` | string \| null | StubHub seller ID | StubHub seller identifier supplied with the listing. |
| `wholesalePrice` | number \| null | Wholesale price | Wholesale price field, when supplied by SeatGeek. |
| `spatialSectionKey` | string \| null | Spatial section key | Identifier linking the listing to a seating-map section. |
| `shouldDisplaySeats` | boolean \| null | Should display seats | Whether SeatGeek marks the seat numbers for display. |
| `seatSelectionEnabled` | boolean \| null | Seat selection enabled | Whether individual seat selection is enabled. |
| `marqueeModePrices` | object \| null | Marquee mode prices | Price information for SeatGeek marquee placements. |
| `seller` | string \| null | Seller display name | Seller or marketplace display name supplied with the listing. |
| `sellerLogoUrl` | string \| null | Seller logo URL |  |
| `eventIndex` | integer \| null | Event index | Position of the parent event within the collected results. |
| `listingIndex` | integer \| null | Listing index | Position of the listing within its event inventory. |
| `inventoryTotal` | integer \| null | Inventory total |  |
| `inventorySourceTotal` | integer \| null | Inventory source total |  |
| `inventoryUnfilteredTotal` | integer \| null | Inventory unfiltered total |  |
| `inventoryContractDropped` | integer \| null | Excluded inventory listings |  |
| `inventoryFiltered` | boolean \| null | Inventory filtered |  |
| `inventoryComplete` | boolean \| null | Inventory complete |  |
| `inventoryCurrency` | string \| object \| null | Inventory currency |  |
| `inventorySource` | string \| null | Inventory source |  |
| `inventoryScrapeUuid` | string \| null | Inventory scrape UUID |  |
| `inventoryUpstreamCursor` | string \| null | Inventory continuation token | Set to none when the source does not supply an inventory continuation token. |
| `mainEventId` | string \| integer \| null | Main event ID |  |
| `eventGroupIds` | array \| null | Event group IDs |  |
| `domainInformation` | array \| null | Domain information | Domain information supplied with the event. |
| `categorySlug` | string \| null | Category slug | Category-mode entry context. |
| `performerSlug` | string \| null | Performer slug | Performer-mode entry context. |
| `raw` | object \| null | Raw event | Original event or entity data when includeRaw is true. |
| `rawFields` | object \| null |  | Lossless abbreviated source fields for this listing. |
| `inventoryStorage` | object \| null | Lossless full-event attachment | References to large row details in the run key-value store. Concatenate the listed records, decompress gzip and parse JSON; sha256 verifies the uncompressed bytes. |
| `inventoryStatus` | string \| null |  | Inventory availability: complete, partial or unavailable; separate from event metadata availability. |
| `inventoryDiagnostics` | object \| null |  | Inventory counts and completeness information for the event. |
| `eventResolution` | object \| null |  | Details of a probable replacement event matched by venue, title and date; not an official redirect. |
| `ticketmasterEventId` | string \| null |  | Original Ticketmaster source event ID when present, separate from the legacy boolean. |
| `id` | string | Entity ID | SeatGeek listing ID on listing rows; event/entity ID on event rows. |
| `eventId` | string \| null | Event ID | Parent SeatGeek event ID. On event rows this matches id; on listing rows id identifies the ticket listing. |
| `title` | string | Title | Full event title as shown on SeatGeek. |
| `shortTitle` | string \| null | Short title |  |
| `name` | string \| null | Name | Event name, or performer/venue name on discover rows. |
| `type` | string | Type | Event type/taxonomy slug (e.g. mlb, nba, concert) or discover row type (performer, venue, taxonomy). |
| `status` | string \| null | Status |  |
| `url` | string | URL | Absolute SeatGeek URL of the event or discovered entity. |
| `relativeUrl` | string \| null | Relative URL |  |
| `source` | string | Source |  |
| `sourceLayer` | string \| null | Source layer | Which collection layer produced the row (city, category, performer, venue, event, discover-*). |
| `scrapedAt` | string | Scraped at | ISO-8601 UTC timestamp of collection. |
| `datetimeLocal` | string \| null | Date (local) | Event start date/time in venue local time, ISO-8601. |
| `datetimeUtc` | string \| null | Date (UTC) |  |
| `announceDate` | string \| null | Announce date |  |
| `dateTbd` | boolean \| null | Date TBD |  |
| `datetimeTbd` | boolean \| null | Datetime TBD |  |
| `timeTbd` | boolean \| null | Time TBD |  |
| `isOpen` | boolean \| null | Is open |  |
| `lowestPrice` | number \| null | Lowest price | Lowest event ticket price reported by the source; do not assume every market uses the same currency. |
| `highestPrice` | number \| null | Highest price |  |
| `averagePrice` | number \| null | Average price |  |
| `medianPrice` | number \| null | Median price |  |
| `lowestPriceGoodDeals` | number \| null | Lowest good-deal price | Lowest price among listings SeatGeek flags as good deals. Null when no good-deal listings. |
| `listingCount` | integer \| null | Listing count | Number of ticket listings available for the event. |
| `ticketCount` | integer \| null | Ticket count | Total number of individual tickets across listings. |
| `visibleListingCount` | integer \| null | Visible listing count |  |
| `visibleListingCountGoodDeals` | integer \| null | Visible good-deal listings |  |
| `score` | number \| null | Score | SeatGeek event/entity popularity score (0-1). |
| `popularity` | number \| null | Popularity |  |
| `performerNames` | array \| null | Performer names |  |
| `performers` | array \| null | Performers | Performer objects with id, name, slug, type and stats. |
| `taxonomies` | array \| null | Taxonomies |  |
| `citySlug` | string \| null | City slug | Present on city-mode rows. |
| `venueId` | integer \| null | Venue ID |  |
| `venueName` | string \| null | Venue name |  |
| `venueCity` | string \| null | Venue city |  |
| `venueState` | string \| null | Venue state |  |
| `venueCountry` | string \| null | Venue country |  |
| `venueAddress` | string \| null | Venue address |  |
| `venueExtendedAddress` | string \| null | Venue extended address |  |
| `venuePostalCode` | string \| null | Venue postal code |  |
| `venueSlug` | string \| null | Venue slug |  |
| `venueUrl` | string \| null | Venue URL |  |
| `venueCapacity` | integer \| null | Venue capacity |  |
| `venueNumUpcomingEvents` | integer \| null | Venue upcoming events |  |
| `venueHasUpcomingEvents` | boolean \| null | Venue has upcoming events |  |
| `venueLat` | number \| null | Venue latitude |  |
| `venueLon` | number \| null | Venue longitude |  |
| `listings` | object \| null | Ticket listings | Legacy nested-inventory shape. Normal ticket output uses separate listing rows rather than this nested field. |
| `inventoryListings` | array \| null | Inventory listings | Legacy nested raw listings. Normal ticket output uses separate listing rows. |
| `venueConfig` | object \| null | Venue seating config | Venue seating configuration, when available. |
| `preloadedState` | object \| null | Preloaded state | Original event-page data, when available. |
| `changes` | object \| null | Changes since last run | Changes between complete inventory snapshots when available. Skipped for ticket-listing rows; removed or sold counts mean absent from the snapshot, not confirmed sales. |
| `slug` | string \| null | Slug | Discover rows only. |
| `image` | string \| null | Image URL | Discover rows only. |
| `numUpcomingEvents` | integer \| null | Upcoming events | Discover rows only: number of upcoming events for the performer/venue. |
| `performerType` | string \| null | Performer type | Discover performer rows only. |
| `phones` | array |  | Venue phone fields; currently returned as an empty array. |
| `emails` | array |  | Venue email fields; currently returned as an empty array. |
| `address` | object |  | Venue address where available. The building and street are kept in street; unit is null when not supplied. |
| `geo` | object |  |  |
| `person` | object |  | No named box-office contact is supplied. |
| `org` | object |  | Venue name/id, or performer name on discover-performer rows. |
| `web` | object |  |  |
| `leadSource` | string \| null |  |  |
| `leadReveal` | string \| null |  |  |
| `leadAbsences` | object |  |  |
| `lowestSgBasePrice` | number |  | SeatGeek price before fees, when available in search results. |
| `salesEndDatetimeUtc` | string |  | Resale listing cutoff in UTC, not the time ticket sales begin. |
| `createdAt` | string |  | Event creation timestamp |
| `endDatetimeUtc` | string |  |  |
| `expectedExperienceEnd` | string |  |  |
| `venueTimezone` | string |  | IANA timezone of the venue |
| `allInPriceOnEventPage` | boolean |  |  |
| `allInPriceBeforeCheckout` | boolean |  |  |
| `ticketmaster` | boolean |  | Cross-listed Ticketmaster partner event |
| `seatMap` | object |  | Available seating-map identifiers, URLs, sections and geometry when includeSeatMap is true. |
| `eventCount` | integer |  |  |
| `venueDisplayLocation` | string |  |  |
| `detailLevel` | string |  |  |
| `dqBucketCounts` | array |  |  |

## Sample preview

All 3 rows of the free sample, one column per line; personal contact columns removed and emails masked. [Full sample CSV](https://shop.opendata.best/samples/seatgeek-events.csv)

| Column | Row 1 | Row 2 | Row 3 |
|---|---|---|---|
| `id` | 18186321 | 18156589 | 18873115 |
| `eventId` | 18186321 | 18156589 | 18873115 |
| `title` | George Dalaras | The Second City - 113th Mainstage Revue | Chicago Theatre Tour Experience - Chicago |
| `shortTitle` | George Dalaras | The Second City - 113th Mainstage Revue | Chicago Theatre Tour Experience - Chicago |
| `type` | concert | comedy | entertainment |
| `status` | normal | normal | normal |
| `url` | https://seatgeek.com/george-dalaras-tickets/chicago-illinois-copernicus-center-… | https://seatgeek.com/the-second-city-113th-mainstage-revue-tickets/comedy/2026-… | https://seatgeek.com/chicago-theatre-tour-experience-tickets/entertainment/2026… |
| `relativeUrl` | /george-dalaras-tickets/chicago-illinois-copernicus-center-2026-11-26-7-pm/conc… | /the-second-city-113th-mainstage-revue-tickets/comedy/2026-11-26-8-pm/18156589 | /chicago-theatre-tour-experience-tickets/entertainment/2026-11-27-3-30-am/18873… |
| `datetimeLocal` | 2026-11-26T19:00:00 | 2026-11-26T20:00:00 | 2026-11-27T03:30:00 |
| `datetimeUtc` | 2026-11-27T01:00:00 | 2026-11-27T02:00:00 | 2026-11-27T09:30:00 |
| `datetimeTbd` | false | false | false |
| `dateTbd` | false | false | false |
| `timeTbd` | false | false | true |
| `isOpen` | false | false | false |
| `popularity` | 0.6516147809 | 0.6407603519 | 0.7024557765 |
| `score` | 0.2244949376 | 0.210275759 | 0.3942409049 |
| `announceDate` | 2026-04-16T00:00:00 | 2026-03-23T00:00:00 | 2026-08-16T00:00:00 |
| `createdAt` | 2026-04-16T19:54:10 | 2026-04-01T13:39:29 | 2026-11-26T14:21:39 |
| `endDatetimeUtc` | 2026-11-27T02:30:00 | 2026-11-27T02:00:00 |  |
| `expectedExperienceEnd` | 2026-11-27T02:30:00 | 2026-11-27T02:00:00 |  |
| `salesEndDatetimeUtc` | 2026-11-27T02:30:00 | 2026-11-27T02:00:00 |  |
| `allInPriceOnEventPage` | true | true | true |
| `allInPriceBeforeCheckout` | true | true | true |
| `ticketmaster` |  |  |  |
| `ticketmasterEventId` |  |  |  |
| `mainEventId` |  |  |  |
| `eventGroupIds` | [] | [] | [] |
| `domainInformation` | [] | [] | [] |
| `source` | seatgeek | seatgeek | seatgeek |
| `sourceLayer` | city | city | city |
| `performers` | [{"id":241559,"name":"George Dalaras","slug":"george-dalaras","type":"band","pr… | [{"id":1964295,"name":"The Second City - 113th Mainstage Revue","slug":"the-sec… | [{"id":1960885,"name":"Chicago Theatre Tour Experience","slug":"chicago-theatre… |
| `performerNames` | ["George Dalaras"] | ["The Second City - 113th Mainstage Revue"] | ["Chicago Theatre Tour Experience"] |
| `taxonomies` | [{"id":2000000,"name":"concert","parent_id":null,"seo_event_type":"concert","ra… | [{"id":3000000,"name":"theater","parent_id":null,"seo_event_type":"theater","ra… | [{"id":3000000,"name":"theater","parent_id":null,"seo_event_type":"theater","ra… |
| `venueId` | 16312 | 5929 | 5501 |
| `venueName` | Copernicus Center | The Second City Mainstage Theatre | The Chicago Theatre |
| `venueSlug` | copernicus-center | the-second-city-mainstage-theatre | the-chicago-theatre |
| `venueAddress` | 5216 W. Lawrence Ave. | 1616 N. Wells St | 175 North State Street |
| `venueExtendedAddress` | Chicago, IL 60630 | Chicago, IL 60614 | Chicago, IL 60601 |
| `venueDisplayLocation` | Chicago, IL | Chicago, IL | Chicago, IL |
| `venueCity` | Chicago | Chicago | Chicago |
| `venueState` | IL | IL | IL |
| `venueCountry` | US | US | US |
| `venuePostalCode` | 60630 | 60614 | 60601 |
| `venueLat` | 41.9683 | 41.91156 | 41.8854 |
| `venueLon` | -87.759 | -87.635 | -87.6275 |
| `venueTimezone` | America/Chicago | America/Chicago | America/Chicago |
| `venueCapacity` | 0 | 0 | 3600 |
| `venueHasUpcomingEvents` | true | true | true |
| `venueNumUpcomingEvents` | 16 | 133 | 43 |
| `venueUrl` | https://seatgeek.com/venues/copernicus-center/tickets | https://seatgeek.com/venues/the-second-city-mainstage-theatre/tickets | https://seatgeek.com/venues/the-chicago-theatre/tickets |
| `listingCount` | 0 | 0 | 0 |
| `ticketCount` | 0 | 0 | 0 |
| `averagePrice` |  |  |  |
| `lowestPrice` |  |  |  |
| `lowestSgBasePrice` |  |  |  |
| `highestPrice` |  |  |  |
| `medianPrice` | 0 | 0 | 0 |
| `visibleListingCount` |  |  |  |
| `lowestPriceGoodDeals` |  |  |  |
| `visibleListingCountGoodDeals` |  |  |  |
| `dqBucketCounts` |  |  |  |
| `scrapedAt` | 2026-11-27T01:13:34.212016+00:00 | 2026-11-27T01:13:34.212060+00:00 | 2026-11-27T01:13:34.212083+00:00 |
| `citySlug` | chicago | chicago | chicago |
| `quality` | {"missingFields":{"phones":"unavailable_in_surface","emails":"unavailable_in_su… | {"missingFields":{"phones":"unavailable_in_surface","emails":"unavailable_in_su… | {"missingFields":{"phones":"unavailable_in_surface","emails":"unavailable_in_su… |
| `address` | {"street":"5216 W. Lawrence Ave.","unit":null,"locality":"Chicago","region":"IL… | {"street":"1616 N. Wells St","unit":null,"locality":"Chicago","region":"IL","po… | {"street":"175 North State Street","unit":null,"locality":"Chicago","region":"I… |
| `geo` | {"lat":41.9683,"lng":-87.759} | {"lat":41.91156,"lng":-87.635} | {"lat":41.8854,"lng":-87.6275} |
| `org` | {"name":"Copernicus Center","id":"16312"} | {"name":"The Second City Mainstage Theatre","id":"5929"} | {"name":"The Chicago Theatre","id":"5501"} |
| `web` | {"website":"https://seatgeek.com/venues/copernicus-center/tickets","socials":[]} | {"website":"https://seatgeek.com/venues/the-second-city-mainstage-theatre/ticke… | {"website":"https://seatgeek.com/venues/the-chicago-theatre/tickets","socials":… |
| `leadSource` | search | search | search |
| `leadReveal` | visible | visible | visible |
| `leadAbsences` | {"phones":{"reason":"unavailable_in_surface","surface":"SeatGeek /2/venues sche… | {"phones":{"reason":"unavailable_in_surface","surface":"SeatGeek /2/venues sche… | {"phones":{"reason":"unavailable_in_surface","surface":"SeatGeek /2/venues sche… |
| `rowType` | event | event | event |

Ticket price summaries can be empty; event dates and status should be checked before comparing availability.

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
Use the OpenData MCP server to collect SeatGeek Events data. Request: City: la; Event type: Concerts. Return up to 20 rows (one row per entity) as a table with these columns: id, eventId, title, shortTitle, type, status, url, relativeUrl, datetimeLocal, datetimeUtc. Tell me how many rows were delivered and what they cost before showing them.
```

**Prompt to analyse the CSV**

```text
I attached a CSV export of SeatGeek Events (72 columns, one row per entity). Sort by local event date to compare scheduled events. Filter by event type to compare similar entertainment. Count events by venue to compare activity across the city. Use only the values in the file and point out empty columns instead of guessing. Note: Ticket price summaries can be empty; event dates and status should be checked before comparing availability.
```

## n8n, Clay and Make

All three run `lentic_clockss/seatgeek-scraper` with your Apify token; cap spending with `maxTotalChargeUsd`.

**Apify API**

```bash
curl -X POST "https://api.apify.com/v2/acts/lentic_clockss~seatgeek-scraper/run-sync-get-dataset-items?maxTotalChargeUsd=1" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"city": "nyc", "cityTab": "concerts", "maxResults": 3}'
```

**n8n**: Apify node ([integration docs](https://docs.apify.com/platform/integrations/n8n)) → *Run an Actor and get dataset* → Actor `lentic_clockss/seatgeek-scraper` → paste the example input. Or the [n8n-nodes-opendata-actors](https://github.com/kaneliu120/n8n-nodes-opendata-actors) community node with *Max Total Charge (USD)* (`maxTotalChargeUsd`, default $1).

**Clay**: *Run Apify Actor* ([Clay × Apify](https://www.clay.com/integrations/data-provider/apify)); replace the `{{…}}` placeholder with a column reference.

```json
{
  "actorId": "lentic_clockss/seatgeek-scraper",
  "input": {
    "city": "nyc",
    "cityTab": "concerts",
    "maxResults": 3,
    "startUrls": [
      "{{SeatGeek page URLs}}"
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

### How much does it cost to scrape SeatGeek?

The Actor uses pay-per-event pricing. Platform usage is included in these prices. The start event costs $0.005 per GB of allocated memory, with a minimum of one event. At the default 1024 MB, the start fee is $0.005.

| Apify plan | Start fee at 1024 MB | Price per row | Price per 1,000 rows |
| --- | --- | --- | --- |
| Free | $0.005 | $0.003 | $3.00 |
| Starter | $0.005 | $0.003 | $3.00 |
| Scale | $0.005 | $0.0026 | $2.60 |
| Business | $0.005 | $0.0022 | $2.20 |
| Platinum | $0.005 | $0.002 | $2.00 |
| Diamond | $0.005 | $0.0016 | $1.60 |

`maxResults` applies to each listed URL or event ID; a single city, performer, venue, category, search or discovery target counts as one input. The default is 70; larger requests are collected in parts of 70. Event/entity and listing rows count toward the same input limit.

Free Apify plan runs are capped at 200 rows, with a developer-set allowance of 10 runs of this Actor. The whole run stops at **Maximum cost per run** (`maxTotalChargeUsd` in the API). Limits do not guarantee enough matching data exists.

Example: three event IDs with `maxResults: 5` deliver 15 listing rows. On the Free plan at 1024 MB, the cost is 15 × $0.003 + $0.005 = **$0.050**. Zero delivered rows incur no row charges, but the start fee still applies.

- The Apify Free plan includes **$5.00** in monthly usage credit (about **1,666 rows** at `$0.003` per row across Free-plan runs capped at 200 rows per run).

### Limitations

- Coverage is US and Canadian cities only, not performer or team searches, individual seat breakdowns, minimum-score filters or date-range filters.
- Seller accounts, broker identities, personal contacts, seat holds and ticket purchases are excluded.
- You can request 1 to 100,000 rows, but fewer may match; prices reflect collection time and can be empty.

- Coverage is for SeatGeek's US and Canadian catalog, not every ticket marketplace or country.
- Inventory, prices and event availability can change between runs; completeness does not imply a guaranteed purchase price.
- Discovery surfaces, maps and seat geometry depend on source availability. General-admission tickets may have no individual seat geometry; listings without seat numbers report `seatGeometryStatus: "no_seat_numbers"`.
- `eventHints` may identify a replacement for an unavailable event, but matching is probabilistic. Ambiguous candidates are not substituted; check `eventResolution`.
- Normal output uses separate ticket rows, not nested full inventories or per-section summary arrays.
- A plain (not graceful) abort stops the run immediately and delivers nothing.

## FAQ

**What information is in the SeatGeek events file?**

Each row describes an event, with its name, performers, local and UTC times, venue and links. You can compare the lowest, average and highest ticket prices and the lowest price among good deals when the site shows them; these prices can be empty. The file also includes SeatGeek Deal Score for the event. The sample on this page shows the exact column names.

**How do I filter SeatGeek events by city and event type?**

Enter a US or Canadian city as SeatGeek uses it, for example chicago or boston; short codes such as nyc or la also work. You can pick an event type such as Sports or Concerts to narrow the city's events, then sort the file by score or date. Searching by performer or team is not offered; to follow one team, order its city with the event type Sports and filter the title column.

**Which markets does SeatGeek data cover, and what is left out?**

The file covers public SeatGeek events in US and Canadian cities, with the price summary SeatGeek shows for each event. Prices follow live seller listings and Deal Scores at collection time. Seller account data, broker identities, personal contacts, seat holds and ticket purchases are not included. You can ask for 1 to 100,000 rows; fewer may match.

**How can I find good-value SeatGeek tickets for Chicago games?**

Order chicago with Event type set to Sports. When prices are available, compare the lowest and average ticket prices, then review the highest price and the lowest price among good deals. Prices can be empty. Venue names and cities tell you where each game is played.

**How long does a SeatGeek file take, and are the prices current?**

SeatGeek events are collected after you pay, and prices are the seller listings and Deal Scores of that moment; they move afterwards. Most orders arrive within 24–48 hours of payment, all within 72 hours. If fewer events match than you paid for, the amount for the missing rows is credited to your account balance automatically.

**Is it legal to scrape SeatGeek?**

This Actor collects public data. You are responsible for checking SeatGeek's terms and applicable data-protection law. Processing personal data requires a lawful basis; public visibility alone does not establish one.

**Why did my run end as ABORTED?**

Runs no longer pause as ABORTED when the timeout is too short; they end SUCCEEDED with partial results, as described above. ABORTED means the run was aborted. Use Abort gracefully to keep the rows collected so far and get a cursor.

**How many results can I get?**

maxResults accepts 1–500 per input. Available matches, maxPages , the Free-plan allowance and your spending cap can reduce delivery. Start with 3 rows before increasing the limit.

**Why are some fields empty?**

Availability varies by event and entity. Venue phones and emails are returned as empty arrays; no named box-office contact is supplied. Missing seats are not guessed.

**Do I need a SeatGeek API key?**

No SeatGeek API key is required: leave clientId empty to use the built-in public client ID, or supply your own clientId to override catalog and discovery requests. Calling the Actor through the Apify API requires your Apify token.

**How do I track price changes?**

Schedule runs and compare listingId and priceWithFees yourself. Built-in trackChanges is skipped for listing-row runs; alertWebhookUrl does not enable tracking of partial inventories. A missing listing is not proof of a sale.

**What if there are no matching events?**

A confirmed empty result can finish successfully with zero rows. Collection failures are different and are reported as errors. Neither case creates billable placeholder rows.

## Related events & tickets sources

- [AXS Event Data | Venues, On-Sale Dates & Ticket Status](axs-com.md)
- [Eventbrite Public Events | Dates, Locations & Organizers](eventbrite-com.md)
- [Eventim European Events | Venues, Cities & Dates](eventim-com.md)
- [Polymarket Prediction Events | Odds, Volume & Status](polymarket-com.md)
- [StubHub Resale Events | Ticket Prices, Venues & Dates](stubhub-com.md)
- [Ticketmaster Events | Dates, Venues & Sale Status](ticketmaster-com.md)

_Generated 2026-11-30 from the live shop catalog, the Actor schemas and README, and the channel configs. Every link returned HTTP 200 when generated._
