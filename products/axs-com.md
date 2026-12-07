# AXS Event Data | Venues, On-Sale Dates & Ticket Status

**AXS 演出赛事数据表｜场馆、开售与预售时间、售票状态**

Events & tickets / 演出票务 · Source: axs.com · Full web page: [https://kaneliu120.github.io/datasets/axs-com/](https://kaneliu120.github.io/datasets/axs-com/)

A spreadsheet of AXS events for your city, keyword or category, with date, venue, sale status and on-sale dates and any published presale dates, from nine regional AXS catalogs, collected after you order.

| | |
|---|---|
| Coverage | AXS live events, venues, performers, offers and ticketing status across 9 international markets, one row per entity. |
| Collection modes | Auto (infer from the fields you fill) (`auto`), Home (upcoming events) (`home`), Search (keyword) (`search`), Event details (event URL or ID) (`detail`), Venue (venue URL or ID) (`venue`), Category or city listing (`category`), Inventory snapshot (invitation only) (`inventory`), On-sale configuration (event ID or purchase link) (`onsale`), Catalog (sitemap) (`catalog`), Performers (`performer`), Series (series ID) (`series`), Offers (`offers`), Genres (`genres`), Discovery export (`discovery`), Watch sale status (event IDs) (`watch`) |
| Markets (9) | United States, United Kingdom, Australia, Sweden, Canada, New Zealand, Germany, France, Japan |
| Row contract | 1 row = 1 entity. Each row is one public AXS event, with dates, venue details and ticket sale status to compare. |
| Output fields | 83 documented; free sample has 111 columns, collected 2026-11-27 |
| Order size | 1–20,000 rows per shop order (default 200) |

## Where to get it

| Channel | Link |
|---|---|
| OpenData Shop | [Order as CSV or Excel (English product page)](https://shop.opendata.best/products/axs-events) |
| OpenData Shop | [中文商品页](https://shop.opendata.best/products/axs-events?lang=zh) |
| Free sample | [Online sample preview](https://shop.opendata.best/samples/axs-events) |
| Free sample | [Download the sample CSV (no login)](https://shop.opendata.best/samples/axs-events.csv) |
| Claude | [Connect Claude to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-claude) |
| Gemini | [Connect Gemini CLI to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-gemini) |
| MCP gateway | [OpenAPI description of this source's MCP tool](https://ai.opendata.best/s/axs-com/openapi.json) |
| Apify Store | [Apify Actor axs-scraper](https://apify.com/lentic_clockss/axs-scraper) |
| x402 (USDC on Base) | [OpenAPI description, pay per row without an account](https://x402.opendata.best/s/axs-com/openapi.json) |
| RapidAPI | [RapidAPI listing (Travel and Events Data team)](https://rapidapi.com/opendata-best-travel-and-events-data/api/axs-live-events-venues-and-tickets-data) |
| APIHub.io gateway | [OpenAPI 3.0 description of the APIHub.io gateway](https://ah-axs-com.opendata.best/s/axs-com/openapi.json) |
| n8n | [n8n-nodes-opendata-actors (OpenData Catalog node, source axs-com)](https://www.npmjs.com/package/n8n-nodes-opendata-actors) |
| Wiki | [Encyclopedia article for this Actor / Worker](https://kaneliu120.github.io/wiki/actors/axs-com/) |
| Wiki | [Directory of all public Apify Actors and Workers](https://kaneliu120.github.io/wiki/apify-actors/) |
| Hugging Face | [Sample CSV on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/samples/axs-events.csv) |
| Hugging Face | [Product documentation on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/products/axs-com.md) |
| Web page | [https://kaneliu120.github.io/datasets/axs-com/](https://kaneliu120.github.io/datasets/axs-com/) |

MCP endpoint for this source: `https://ai.opendata.best/s/axs-com/mcp` · all sources: `https://ai.opendata.best/mcp` (MCP clients only).

x402 pay-per-call endpoint: `https://x402.opendata.best/s/axs-com/v1/search` (402 quote, USDC on Base).

## Overview

You get a file with one row per event, read from public AXS event and venue pages. You can compare events matching your search words, city or kind of event.

You can see event names, dates and venue locations, with event and ticket links. Event and general on-sale times include UTC times for comparison. Presale dates and price ranges appear only when AXS publishes them and can be empty. Ticket sale status shows whether sales are open, upcoming or sold out. Public venue contact details are included if listed; emails can be empty.

The nine catalogs cover United States, United Kingdom, Australia, Sweden, Canada, New Zealand, Germany, France and Japan.

### What the file contains

- **Events and dates.** You get event names, categories and dates, with UTC times to put events in order.
- **Venues and locations.** You get venue names, addresses and map positions, with public phone numbers if published.
- **Ticket sales and prices.** You get general on-sale times and sale status, while presale dates and price ranges appear only if published and can be empty.
- **Links and contact details.** You get event and ticket links, plus venue websites and emails if published; emails can be empty.

### What does AXS Scraper do?

AXS Scraper collects public information from AXS.com. It does not buy or reserve tickets and is not affiliated with AXS or AEG.

- **Find events:** `home`, `search`, `category`, `detail` and `venue`.
- **Find entities:** `performer`, `series`, `offers`, `genres`, `catalog` and `discovery`.
- **Check ticketing:** `onsale`, `inventory` and `watch`.
- **Optional ticket-offer rows:** `includeOffers` is off by default. Each additional row is billed at the same rate and counts toward the input's row limit.

### What data can you extract from AXS?

Every row has `rowType` and a string `id`. Tables show selected fields; not every source supplies all of them. Catalog event entries use rowType `event_link`; other catalog entries use their entity's row type. All catalog rows have `recordType: "catalog"` and hold IDs and URLs only.

#### Events (`event`)

| Field | Description | Example |
| --- | --- | --- |
| `eventId` | AXS event ID | `1445907` |
| `title` | Event name | `Example concert` |
| `url` | Event page | `https://www.axs.com/events/1445907` |
| `eventDateTimeUTC` | Start time in UTC | `2026-12-12T02:00:00Z` |
| `statusLabel` | Public sale label | `On Sale` |
| `priceBasis` | How to interpret prices | `unavailable` |

#### Venues (`venue`)

| Field | Description | Example |
| --- | --- | --- |
| `venueName` | Venue name | `Example Hall` |
| `address` | Venue address fields | `{"locality":"Denver","country":"US"}` |
| `phones` | Public contact numbers, if shown | `[]` |
| `emails` | Public email addresses, if shown | `[]` |
| `leadAbsences` | Reasons contact fields are empty | `{"emails":"not_exposed_by_source"}` |

#### Performers (`performer`)

| Field | Description | Example |
| --- | --- | --- |
| `performerId` | Artist ID | `9` |
| `name` | Public artist name | `Example Band` |

#### Series (`series`)

| Field | Description | Example |
| --- | --- | --- |
| `seriesId` | Series ID | `12` |

#### Promotions (`offer`)

| Field | Description | Example |
| --- | --- | --- |
| `offerId` | Promotion ID, not a seat ID | `1` |

#### Genres (`genre`)

| Field | Description | Example |
| --- | --- | --- |
| `title` | Genre label | `Rock` |

#### Tours (`tour`)

| Field | Description | Example |
| --- | --- | --- |
| `tourId` | Tour ID from `discovery` | `123` |

#### Sale-status checks (`watch`)

| Field | Description | Example |
| --- | --- | --- |
| `availabilityStatus` | Public availability label | `on_sale` |
| `changedFields` | Changes since the previous available check | `["availabilityStatus"]` |
| `becameAvailable` | Transition back to sale | `true` |
| `resaleShell` | Primary sold out, AXS Official Resale still lists tickets | `false` |
| `recommendedIntervalSec` | Suggested time before another check | `180` |

#### On-sale configuration (`onsale`)

| Field | Description | Example |
| --- | --- | --- |
| `ticketUrlKind` | Ticket page category | `primary` |
| `onsale` | Available delivery methods, restrictions and configuration | `{}` |

#### Inventory snapshots (`inventory`)

| Field | Description | Example |
| --- | --- | --- |
| `inventoryObserved` | Whether inventory was observed | `true` |
| `inventoryGranularity` | Detail level of the observation | `price_level` |

#### Ticket offers (`ticket_offer`)

| Field | Description | Example |
| --- | --- | --- |
| `parentId` | Parent event-level row ID | `1445907` |
| `offerGranularity` | Offer, product or price-level detail | `price_level` |
| `availableQuantity` | Observed quantity, when supplied | `8` |

### How to scrape AXS

1. Open AXS Scraper in Apify Console.
2. Fill one target field, such as `searchQuery` with `concert`.
3. Set `maxResults` to `3` for a small first run.
4. Click **Start** and wait for completion.
5. Download the dataset or read it through the API.

An empty input runs a `concert` search with the form's example values, capped at 3 rows, billed normally. With `mode: "auto"`, a target field selects the mode. Clear the prefilled keyword when switching to another target.

#### Home

Use `home` for upcoming events in the scanned pages, not a complete calendar.

#### Search

Use `searchQuery` for a keyword. Put locations in `city`, not the keyword.

#### Category

Choose `music`, `sports`, `theatre`, `festival` or `comedy`. A supported city or AXS city listing URL also selects a listing.

#### Detail

Supply `eventIds` or event URLs in `startUrls`.

#### Venue

Supply `venueIds` or venue URLs.

#### Catalog

Enumerate event, venue, performer or series URLs. Continue with `RUN_SUMMARY.diagnostics.nextCursor` as `cursor`, keeping the same `entityTypes`.

Catalog event entries are `event_link` rows. An `event_link` row has `rowType`, `id`, `eventId`, `entityType`, `url`, `title`, `lastModified`, `images`, `source`, `engine`, `coverageBasis`, `recordType` and `scrapedAt`. The `id` is the numeric event ID.

The `title` is built from the URL slug. It is not the real event name. An `event_link` row has no event name, date, venue or prices. For full event rows, run `detail` mode with `eventIds`.

#### Performer

Supply `performerIds` for specific artists, or leave them empty to list performers.

#### Series

Supply `seriesIds`, found via `catalog`.

#### Offers

List promotions, optionally by `offerIds`; they are not ticket-seat offers.

#### Genres

Use `genres` without a target for genre labels.

#### Discovery

Export `events`, `venues`, `performers` or `tours`. Keyword, city, category and date filters are unsupported here.

#### Onsale

Use `onsale` with event IDs or purchase links for configuration, not guaranteed inventory; no invitation key is needed. Supply at most 20 targets per run.

#### Inventory

Supply up to 10 targets and a developer-issued `inventoryKey`. Without valid access, no inventory rows return and warnings include `inventory_locked`; queues, expired links or rate limits can also block access.

#### Watch

Check up to 50 event IDs once per run. The suggested interval is 180 seconds, or 60 near the show; `null` means the show is over. `inventoryOnChange` optionally captures inventory after a return to sale, requires an invitation key and is limited to two events per run.

### What you can do with it

- Sort by event date and time in UTC to put upcoming shows in order.
- Filter by ticket sale status to compare events that are on sale.
- Count events by venue to compare how many each location hosts.

### Why use this AXS scraper?

- **Pay for delivered rows:** unsuccessful requests are not separate billable rows.
- **Understand missing data:** unavailable prices stay `null` and absent contacts stay empty.
- **Batch targets:** send several IDs or URLs in one run.
- **No proxy setup:** you do not need to set up proxies.

## 中文说明

每条是一场公开的 AXS 活动，附日期、场馆详情和售票状态，方便比较。填写“搜索词”，或选择“城市（仅限美国）”或“活动类型”，还可选择“AXS 国家目录”。

你会得到一份文件，每条是一场活动，来自 AXS 公开活动及场馆页面。你可以比较符合搜索词、城市或活动类型的活动。

你可以查看活动名称、日期和场馆位置，以及活动和购票链接。活动时间与正式开售时间包含 UTC 时间，方便比较。预售日期和价格区间仅在 AXS 公布时提供，可能为空。售票状态说明正在售票、即将开售或已售罄。若页面列有场馆的公开联系方式，也会包含；邮箱可能为空。

9 个目录覆盖美国、英国、澳大利亚、瑞典、加拿大、新西兰、德国、法国和日本。

- **活动与日期**：你会得到活动名称、类别和日期，以及方便按时间排序的 UTC 时间。
- **场馆与位置**：你会得到场馆名称、地址和地图位置，以及已公布的公开电话号码。
- **售票与价格**：你会得到正式开售时间和售票状态，预售日期和价格区间仅在公布时提供，可能为空。
- **链接与联系方式**：你会得到活动及购票链接，以及已公布的场馆网站和邮箱；邮箱可能为空。

**用法**

- 按活动的 UTC 日期和时间排序，依次列出即将举行的演出。
- 按售票状态筛选，比较正在售票的活动。
- 按场馆统计活动数量，比较各处举办多少场活动。

**限制**

- 含 14 座城市的选择列表只适用于美国目录；美国城市搭配其他目录会返回零场活动。
- 城市和类型筛选仅在读取到的页面内生效，文件不是完整日历；每笔订单可要 1 至 20,000 条。
- 售票状态反映采集当时的情况，不包含各座位余票库存，也不包含购票或锁定座位。

## Input parameters

All 38 parameters of the Apify Actor `lentic_clockss/axs-scraper` (from its input schema).

| Parameter | Title | Type | Default / allowed | What it does |
|---|---|---|---|---|
| `mode` | Mode | string | default `"auto"`; one of `auto`, `home`, `search`, `detail`, `venue`, `category`, `inventory`, `onsale`, `catalog`, `performer`, `series`, `offers`, `genres`, `discovery`, `watch` | Auto selects a mode from the target fields you fill; empty input starts a small example search. Choose inventory for invitation-only snapshots, onsale for ticket configuration, watch for one status check, or discovery for an unfiltered export. |
| `startUrls` | Start URLs | array | — | AXS event, venue or category URLs. In inventory or onsale mode, AXS purchase links and shop.axs.com redirect links are also accepted; no ticket purchase or reservation is made. |
| `eventIds` | Event IDs | array | — | Numeric AXS IDs from event URLs such as /events/1445907. Each ID is a separate input for maxResults; all targets share the run timeout and maximum cost. |
| `ticketUrls` | FanSight purchase URLs | array | — | AXS purchase links for inventory or onsale, such as https://tix.axs.com/ or https://tickets-{cc}.axs.com/ . Used only to observe ticket information, never to buy or reserve. |
| `venueIds` | Venue IDs | array | — | Numeric AXS IDs from venue URLs such as /venues/124944. |
| `performerIds` | Performer IDs | array | — | Numeric artist IDs from AXS performer URLs or catalog rows. Leave empty in performer mode to list performers. |
| `seriesIds` | Series IDs | array | — | AXS series IDs for series mode. Find IDs with catalog mode first. |
| `offerIds` | Promotion offer IDs | array | — | Promotion IDs for offers mode. These identify promotions, not ticket seats. |
| `searchQuery` | Search query | string | — | Keyword for search mode, such as concert. Enter a location in city or cityId instead. |
| `q` | Query alias | string | — | Alternative name for searchQuery. |
| `category` | Category | string | one of `music`, `sports`, `theatre`, `festival`, `comedy` | Filter events by music, sports, theatre, festival or comedy within the scanned pages. A limited scan does not guarantee complete coverage. |
| `city` | City | string | — | Supported US city name, such as Denver, CO. Results are matched against the venue city and state. |
| `cityId` | City GeoNames id | string | — | City ID from an AXS URL with the form /category/cities/{id}/{slug}. For an unknown ID, also provide citySlug. |
| `citySlug` | City slug | string | — | City slug from an AXS city URL, such as denver-co. Required when the cityId is not already recognized. |
| `maxResults` | Max results per input | integer | default `70`; 1–5000 | Most Dataset rows for each search query, URL, or ID input (or for the selected browse mode when no list is supplied). Default 70; larger numbers are collected in parts of 70. All row types count together for that input. The run stops at your maximum total charge. Free Apify plan: 200 rows per run and 10 runs of this Actor. |
| `maxPages` | Max listing pages | integer | default `1`; 1–5 | Maximum listing pages to scan, from 1 to 5, starting at page. This does not guarantee that the entire catalog has been scanned. |
| `market` | Market | string | default `"us"`; one of `us`, `uk`, `au`, `se`, `ca`, `nz`, `de`, `fr`, `jp` | Regional AXS catalog: us, uk, au, se, ca, nz, de, fr or jp. us/uk use their siteId partitions; other markets filter the discovery feed by country. Inventory and onsale modes route by the event's region automatically. |
| `enrichDetails` | Enrich event detail | boolean | default `true` | Add event details to listing rows when available. Enabled by default. |
| `enrichVenue` | Enrich venue page | boolean | default `true` | Add information from the venue page when an event lacks a full address. Enabled by default. |
| `memberLinks` | Resolve member purchase links | boolean | default `true` | Series mode only: add each member event's promotion purchase page (promoId, promoPageUrl, and ticketUrl when missing). Uses the headless page lane once per series and may fail gracefully behind region blocks, in which case rows are still returned without links. Enabled by default. |
| `entityTypes` | Entity types | array | default `["events"]` | Catalog supports events, venues, performers and series; search supports events, venues and performers. Discovery supports events, venues, performers and tours. |
| `siteIds` | Catalog partitions | array | — | Optional numeric AXS catalog partition IDs for event listings, up to 8. The default is the selected market's main catalog partition; search, discovery, catalog and entity modes ignore this field. |
| `includeSeats` | Include seat labels on ticket-offer rows | boolean | default `true` | Keep observed seat labels on ticket-offer rows when includeOffers is enabled. Attribute lists are limited to 50 entries, with a count when shortened. |
| `includeOffers` | One Dataset row per ticket offer | boolean | default `false` | Return separate ticket-offer rows in inventory or onsale mode, with parent event fields copied onto each row. All row types share the input limit; disabled by default. |
| `nearShowHours` | Watch: near-show window (hours) | integer | default `24`; 1–168 | For watch mode, the suggested check interval drops from 180 to 60 seconds inside this many hours before the show. |
| `inventoryOnChange` | Watch: capture inventory when tickets come back | boolean | default `false` | In watch mode, also capture inventory when tickets return to sale, for at most two events per run. Requires an inventoryKey and is disabled by default. |
| `watchState` | Watch state | object | default `{}` | Optional baseline map eventId -> previous watch snapshot (fields availabilityStatus/statusLabel/onsaleUrlLookupId/priceLow/priceHigh/onsaleDateTimeUTC/presaleDateTimeUTC/ticketEntry/checkedAt). Pass the prior run's row fields back so transition detection works across separate scheduled runs. |
| `inventoryKey` | Inventory invitation key | string | — | Developer-issued invitation key required for inventory mode and watch inventoryOnChange. Without valid access, inventory is not collected and warnings include inventory_locked; onsale and status-only watch need no key. |
| `includeRaw` | Include public source fields | boolean | default `false` | Include additional public source fields after removing credential-like keys. Disabled by default. |
| `availabilityStatus` | Availability status | array | default `[]` | Only emit event rows whose availabilityStatus is one of the selected values (listing modes only). |
| `officialOnly` | Official inventory only | boolean | default `false` | Skip resale-marketplace targets in inventory mode; emit primary/official rows only. |
| `fields` | Output fields | array | — | Optional list of output fields to retain. Identity and contact fields are kept even when not listed. |
| `page` | Starting page | integer | default `1`; 1–100000 | Starting page for listing or entity results. Use the previous run's nextPage value to continue with the same filters. |
| `pageOffset` | Starting row within page | integer | default `0`; 0–49 | Rows to skip within the starting page, from 0 to 49. Use the previous run's nextPageOffset value. |
| `cursor` | Continuation cursor | string | — | Catalog continuation string from RUN_SUMMARY.diagnostics.nextCursor. Keep the same entityTypes when continuing. |
| `startDate` | Event start date inclusive | string | — | Inclusive lower bound for event time, as an ISO date or datetime in UTC. Applies within the scanned results and does not move forward automatically. |
| `endDate` | Event end date inclusive | string | — | Inclusive upper bound for event time, as an ISO date or datetime in UTC. Applies within the scanned results and does not move forward automatically. |
| `workerBaseUrl` | Developer test endpoint | string | — | Leave empty. Used only by the developer for testing. |

### Example input

**Example input**

```json
{
  "mode": "home",
  "maxResults": 3
}
```

**Example input**

```json
{
  "mode": "search",
  "searchQuery": "concert",
  "maxResults": 3
}
```

**Example input**

```json
{
  "mode": "category",
  "category": "music",
  "city": "Denver, CO",
  "maxResults": 3
}
```

## Output fields

| Field | Type | Title | Description |
|---|---|---|---|
| `rowType` | string |  | Kind of row, such as event, venue, performer, series or ticket_offer. Catalog event entries use event_link. |
| `id` | string |  |  |
| `recordType` | string \| null |  |  |
| `parentRowType` | string \| null |  |  |
| `parentId` | string \| null |  |  |
| `eventTitle` | string \| null |  |  |
| `eventUrl` | string \| null |  |  |
| `offerGranularity` | string \| null |  |  |
| `offerOffset` | integer \| null |  |  |
| `ticketEntry` | string \| null |  | Ticket link category: tix, shop, ticketmaster, international, external or none. |
| `ticketmasterEventId` | string \| null |  |  |
| `venueCountryCode` | string \| null |  |  |
| `eventDateTimeUTC` | string \| null |  |  |
| `statusId` | integer \| null |  |  |
| `currency` | string \| null |  |  |
| `ticketUrl` | string \| null |  |  |
| `ticketUrlKind` | string \| null |  |  |
| `region` | string \| null |  |  |
| `onsaleHost` | string \| null |  |  |
| `onsale` | object \| null |  |  |
| `preflow` | object \| null |  |  |
| `startFlow` | object \| null |  |  |
| `startFlowStatus` | integer \| null |  |  |
| `engine` | string \| null |  |  |
| `veritix` | object \| null |  |  |
| `inventoryCapturable` | boolean \| null |  |  |
| `hoursToStart` | number \| null |  |  |
| `recommendedIntervalSec` | integer \| null |  |  |
| `checkedAt` | string \| null |  |  |
| `previous` | object \| null |  |  |
| `changedFields` | array \| null |  |  |
| `becameAvailable` | boolean \| null |  |  |
| `resaleShell` | boolean \| null |  |  |
| `inventory` | object \| null |  |  |
| `eventId` | string \| null |  |  |
| `name` | string \| null |  |  |
| `title` | string \| null |  |  |
| `url` | string \| null |  |  |
| `market` | string \| null |  |  |
| `statusLabel` | string \| null |  |  |
| `priceLow` | number \| null |  |  |
| `priceHigh` | number \| null |  |  |
| `priceBasis` | string \| null |  |  |
| `coverageBasis` | string \| null |  |  |
| `waitingRoomTime` | number \| null |  |  |
| `axsTicketedEvent` | boolean \| null |  |  |
| `onsaleDateTimeUTC` | string \| null |  |  |
| `presaleDateTimeUTC` | string \| null |  |  |
| `externalPartnerTicketing` | object \| array \| boolean \| null |  |  |
| `performerId` | string \| null |  |  |
| `seriesId` | string \| null |  |  |
| `offerId` | string \| null |  |  |
| `tourId` | string \| null |  |  |
| `entityType` | string \| null |  |  |
| `availabilityStatus` | string \| null |  |  |
| `availabilityBasis` | string \| null |  |  |
| `inventoryObserved` | boolean \| null |  |  |
| `inventoryType` | string \| null |  |  |
| `inventoryGranularity` | string \| null |  |  |
| `priceLevelAvailability` | array \| null |  |  |
| `boxOffice` | string \| null |  |  |
| `timezone` | string \| null |  |  |
| `ticketing` | object \| null |  |  |
| `summary` | object \| null |  |  |
| `sections` | array \| null |  |  |
| `offers` | array \| null |  |  |
| `offersCount` | integer \| null |  |  |
| `priceLevelAvailabilityCount` | integer \| null |  |  |
| `raw` | object \| null |  |  |
| `venueId` | string \| null |  |  |
| `venueName` | string \| null |  |  |
| `source` | string \| null |  |  |
| `scrapedAt` | string \| null |  |  |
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

All 3 rows of the free sample, one column per line; personal contact columns removed and emails masked. [Full sample CSV](https://shop.opendata.best/samples/axs-events.csv)

| Column | Row 1 | Row 2 | Row 3 |
|---|---|---|---|
| `recordType` | event | event | event |
| `source` | axs.com | axs.com | axs.com |
| `eventId` | 1379049 | 1595721 | 1604728 |
| `title` | Los Angeles Philharmonic - Home Alone in Concert | The Holiday in Concert | The Holiday in Concert Parking |
| `name` | Los Angeles Philharmonic - Home Alone in Concert | The Holiday in Concert | The Holiday in Concert Parking |
| `url` | https://www.axs.com/events/1379049/los-angeles-philharmonic-home-alone-in-conce… | https://www.axs.com/events/1595721/the-holiday-in-concert-tickets | https://www.axs.com/events/1604728/the-holiday-in-concert-parking-tickets |
| `market` | us | us | us |
| `venueCountryCode` | US | US | US |
| `category` |  |  |  |
| `statusLabel` | Buy Tickets | Buy Tickets | Buy Tickets |
| `statusId` | 1 | 1 | 1 |
| `currency` | USD | USD | USD |
| `priceLow` |  |  |  |
| `priceHigh` |  |  |  |
| `priceBasis` | unavailable | unavailable | unavailable |
| `coverageBasis` | axs_edp_ticketing_status | axs_edp_ticketing_status | axs_edp_ticketing_status |
| `coverageTruncated` | true | true | true |
| `ticketUrl` | https://tix.axs.com/qyNwCQAAAABnr4HNAAAAAACT%2fv%2f%2f%2fwD%2f%2f%2f%2f%2fA2F4c… | https://tix.axs.com/qyNwCQAAAADjQJLcAAAAAACy%2fv%2f%2f%2fwD%2f%2f%2f%2f%2fA2F4c… | https://tix.axs.com/qyNwCQAAAAAGYzbdAAAAAAAU%2fv%2f%2f%2fwD%2f%2f%2f%2f%2fA2F4c… |
| `ticketEntry` | tix | tix | tix |
| `ticketUrlKind` | marketplace_resale | marketplace_resale | marketplace_resale |
| `ticketmasterEventId` |  |  |  |
| `shopEventId` |  |  |  |
| `onsaleUrlLookupId` |  |  |  |
| `venueId` | 101361 | 125260 | 125260 |
| `venueName` | Walt Disney Concert Hall | Dolby Theatre | Dolby Theatre |
| `venueUrl` | https://www.axs.com/venues/101361 | https://www.axs.com/venues/125260 | https://www.axs.com/venues/125260 |
| `eventDateTime` | 2026-11-27T20:00:00 | 2026-11-27T20:00:00 | 2026-11-27T20:01:00 |
| `artists` | [] | [] | [] |
| `engine` | axs_metadata_api | axs_metadata_api | axs_metadata_api |
| `waitingRoomTime` |  |  |  |
| `axsTicketedEvent` | true | true | true |
| `onsaleDateTimeUTC` | 2026-03-18T00:30:13 | 2026-08-29T00:30:07 | 2026-09-06T00:30:10 |
| `presaleDateTimeUTC` |  |  |  |
| `externalPartnerTicketing` | {"29":["6796442"]} | {"29":["7479382"]} | {"29":["7479383"]} |
| `queueItId` |  |  |  |
| `availabilityStatus` | on_sale | on_sale | on_sale |
| `availabilityBasis` | ticketing_status_not_seat_inventory | ticketing_status_not_seat_inventory | ticketing_status_not_seat_inventory |
| `primaryOnSale` | true | true | true |
| `ticketing` | {"externalPartnerTicketing":{"29":["6796442"]},"externalPartnerTicketingFormatt… | {"externalPartnerTicketing":{"29":["7479382"]},"externalPartnerTicketingFormatt… | {"externalPartnerTicketing":{"29":["7479383"]},"externalPartnerTicketingFormatt… |
| `eventDateTimeUTC` | 2026-11-28T04:00:00 | 2026-11-28T04:00:00 | 2026-11-28T04:01:00 |
| `eventDateTimeTimeZone` |  |  |  |
| `doorDateTime` |  |  |  |
| `doorDateTimeUTC` |  |  |  |
| `announceDateTimeUTC` | 2026-03-18T00:30:13 | 2026-08-29T00:30:07 | 2026-09-06T00:30:10 |
| `expirationDateTimeUTC` |  |  |  |
| `description` |  |  |  |
| `bio` |  |  |  |
| `majorCategoryId` |  |  |  |
| `majorCategoryText` |  |  |  |
| `minorCategoryId` |  |  |  |
| `minorCategoryText` |  |  |  |
| `media` | {} | {} | {} |
| `relatedMedia` | {"1":{"media_id":0,"width":318,"height":187,"file_name":"https://static.discove… | {"1":{"media_id":0,"width":318,"height":187,"file_name":"https://static.discove… | {"1":{"media_id":0,"width":318,"height":187,"file_name":"https://static.discove… |
| `links` | [] | [] | [] |
| `associations` | {"performerIds":["1113911"],"headliners":[{"performerId":"1113911","active":tru… | {"performerIds":["1120266"],"headliners":[{"performerId":"1120266","active":tru… | {"performerIds":[],"headliners":[],"supportingActs":[],"additionalPerformers":[… |
| `promoters` |  |  |  |
| `tour` | [] | [] | [] |
| `tourUrlSlug` |  |  |  |
| `fanSkins` | [] | [] | [] |
| `shortCodeId` |  |  |  |
| `shortCodeName` |  |  |  |
| `livestreamEnabled` |  |  |  |
| `livestreamUrl` |  |  |  |
| `thirdPartyAccessBarcodeRevealDateTime` |  |  |  |
| `axsMarketplaceEvent` |  |  |  |
| `publishStatus` | 1 | 1 | 1 |
| `faqSections` |  |  |  |
| `safetyIcons` | [] | [] | [] |
| `eventSeoContents` |  |  |  |
| `additionalDates` | [] | [] | [] |
| `quality` | {"missingFields":{"additionalDates":"unavailable_in_surface","eventDateTimeTime… | {"missingFields":{"additionalDates":"unavailable_in_surface","eventDateTimeTime… | {"missingFields":{"additionalDates":"unavailable_in_surface","eventDateTimeTime… |
| `venue` | {"venueId":"101361","active":true,"distanceMiles":null,"distanceKilometers":nul… | {"venueId":"125260","active":true,"distanceMiles":null,"distanceKilometers":nul… | {"venueId":"125260","active":true,"distanceMiles":null,"distanceKilometers":nul… |
| `eventDateTimeZone` | America/Los_Angeles | America/Los_Angeles | America/Los_Angeles |
| `eventDateTimeZoneAbbr` | PST | PST | PST |
| `eventDateTimeISO` | 2026-11-27T20:00:00-08:00 | 2026-11-27T20:00:00-08:00 | 2026-11-27T20:01:00-08:00 |
| `thirdPartyAccessBarcodeRevealDateTimeTimeZone` |  |  |  |
| `expirationDateTime` |  |  |  |
| `announceDateTime` | 2026-03-17T17:30:13 | 2026-08-28T17:30:07 | 2026-09-05T17:30:10 |
| `announceDateTimeTimeZone` | America/Los_Angeles | America/Los_Angeles | America/Los_Angeles |
| `presaleDateTime` |  |  |  |
| `presaleDateTimeTimeZone` | America/Los_Angeles | America/Los_Angeles | America/Los_Angeles |
| `presaleEndDateTime` |  |  |  |
| `presaleEndDateTimeTimeZone` | America/Los_Angeles | America/Los_Angeles | America/Los_Angeles |
| `presaleEndDateTimeUTC` |  |  |  |
| `onsaleDateTime` | 2026-03-17T17:30:13 | 2026-08-28T17:30:07 | 2026-09-05T17:30:10 |
| `onsaleDateTimeTimeZone` | America/Los_Angeles | America/Los_Angeles | America/Los_Angeles |
| `onsaleDateTimeZoneAbbr` | PST | PST | PST |
| `minorCategoryId1` | 7 | 13 | 28 |
| `minorCategoryId1Label` | Other | Classical | Other |
| `minorCategoryId2` |  |  |  |
| `minorCategoryId2Label` |  |  |  |
| `minorCategoryId3` |  |  |  |
| `minorCategoryId3Label` |  |  |  |
| `majorCategoryId1` | 1 | 2 | 2 |
| `majorCategoryId1Label` | Arts & Family | Music | Music |
| `majorCategoryId2` |  |  |  |
| `majorCategoryId2Label` |  |  |  |
| `majorCategoryId3` |  |  |  |
| `majorCategoryId3Label` |  |  |  |
| `address` | {"street":"111 South Grand Avenue","unit":null,"locality":"Los Angeles","region… | {"street":"6801 Hollywood Boulevard","unit":null,"locality":"Los Angeles","regi… | {"street":"6801 Hollywood Boulevard","unit":null,"locality":"Los Angeles","regi… |
| `geo` | {"lat":33.7430247,"lng":-118.2901064} | {"lat":34.1026261,"lng":-118.3403753999} | {"lat":34.1026261,"lng":-118.3403753999} |
| `org` | {"name":"Walt Disney Concert Hall","id":"101361"} | {"name":"Dolby Theatre","id":"125260"} | {"name":"Dolby Theatre","id":"125260"} |
| `web` | {"website":"http://wdch.laphil.com/home.cfm","socials":[]} | {"website":"http://www.dolbytheatre.com/","socials":[]} | {"website":"http://www.dolbytheatre.com/","socials":[]} |
| `boxOffice` |  |  |  |
| `timezone` | America/Los_Angeles | America/Los_Angeles | America/Los_Angeles |
| `leadSource` | detail | detail | detail |
| `leadReveal` | visible | visible | visible |
| `leadAbsences` | {"emails":"not_exposed_by_source"} | {"phones":"not_exposed_by_source","emails":"not_exposed_by_source"} | {"phones":"not_exposed_by_source","emails":"not_exposed_by_source"} |
| `scrapedAt` | 2026-11-27T01:14:07.373635+00:00 | 2026-11-27T01:14:07.373635+00:00 | 2026-11-27T01:14:07.373635+00:00 |
| `rowType` | event | event | event |
| `id` | 1379049 | 1595721 | 1604728 |

Prices and presale dates can be empty if AXS does not publish them; sale status reflects collection time, not seat-level inventory.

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
Use the OpenData MCP server to collect AXS Event Data data. Request: Search words: concert, City (United States only): Denver, CO, AXS country catalog: United States. Return up to 20 rows (one row per entity) as a table with these columns: source, eventId, title, name, url, market, venueCountryCode, category, statusLabel, statusId. Tell me how many rows were delivered and what they cost before showing them.
```

**Prompt to analyse the CSV**

```text
I attached a CSV export of AXS Event Data (111 columns, one row per entity). Sort by event date and time in UTC to put upcoming shows in order. Filter by ticket sale status to compare events that are on sale. Count events by venue to compare how many each location hosts. Use only the values in the file and point out empty columns instead of guessing. Note: Prices and presale dates can be empty if AXS does not publish them; sale status reflects collection time, not seat-level inventory.
```

## n8n, Clay and Make

All three run `lentic_clockss/axs-scraper` with your Apify token; cap spending with `maxTotalChargeUsd`.

**Apify API**

```bash
curl -X POST "https://api.apify.com/v2/acts/lentic_clockss~axs-scraper/run-sync-get-dataset-items?maxTotalChargeUsd=1" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"mode": "home", "maxResults": 3}'
```

**n8n**: Apify node ([integration docs](https://docs.apify.com/platform/integrations/n8n)) → *Run an Actor and get dataset* → Actor `lentic_clockss/axs-scraper` → paste the example input. Or the [n8n-nodes-opendata-actors](https://github.com/kaneliu120/n8n-nodes-opendata-actors) community node with *Max Total Charge (USD)* (`maxTotalChargeUsd`, default $1).

**Clay**: *Run Apify Actor* ([Clay × Apify](https://www.clay.com/integrations/data-provider/apify)); replace the `{{…}}` placeholder with a column reference.

```json
{
  "actorId": "lentic_clockss/axs-scraper",
  "input": {
    "mode": "home",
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
- MCP gateway: $0.005 per delivered row (prepaid OpenData balance).
- x402: $0.003 per delivered row in USDC on Base.

### How much does it cost to scrape AXS?

Pricing is pay-per-event: a $0.005 start event plus a price per delivered row. The start charge is one event per GB of memory, with a minimum of one event. At the default 512 MB, the start charge is $0.005. Platform usage is included in these prices.

| Apify plan | Price per row | Price per 1,000 rows |
| --- | --- | --- |
| Free | $0.003 | $3.00 |
| Starter | $0.003 | $3.00 |
| Scale | $0.0026 | $2.60 |
| Business | $0.0022 | $2.20 |
| Platinum | $0.002 | $2.00 |
| Diamond | $0.0016 | $1.60 |

`maxResults` applies to each input, defaults to 70 and allows up to 5,000. Larger requests are collected in parts of 70. All row types share that input's limit. Free-plan runs stop at 200 rows, and the developer allows 10 runs of this Actor on that plan. The whole run stops at **Maximum cost per run** (`maxTotalChargeUsd` in the API).

Example: one search delivering 3 rows on the Free plan at 512 MB costs `3 × $0.003 + $0.005 = $0.014`.

- The Apify Free plan includes **$5.00** in monthly usage credit (about **1,666 rows** at `$0.003` per row across Free-plan runs capped at 200 rows per run).

### Limitations

- The 14-city selector works only with the United States catalog; combining a US city with another catalog returns no events.
- City and kind filters apply within the pages read, so the file is not a complete calendar; orders allow 1 to 20,000 rows.
- Sale status reflects collection time, and seat-level ticket inventory, ticket purchases and seat holds are not included.

- Nine regional catalogs are supported (`us`, `uk`, `au`, `se`, `ca`, `nz`, `de`, `fr`, `jp`). `inventory` and `onsale` route by the event's region, not `market`; other storefronts are not covered.
- City, category and date filters apply within scanned pages. Check `coverageTruncated`; a short page does not prove complete coverage.
- Inventory access and seat detail are not guaranteed.
- `includeOffers` works only in `onsale` and `inventory`. A target without offers may still return an event-level row.
- Attribute lists are capped at 50 entries, with counts when truncated.
- Watch comparisons need a previous observation (in-memory, or passed in `watchState`); not a permanent history.
- A plain (not graceful) abort stops the run immediately and delivers nothing.

## FAQ

**What information is in the AXS events file?**

Each row describes an event, with its date, venue location and event and ticket links. You get event and general on-sale times in UTC, plus ticket sale status. Presale dates and price ranges appear only when AXS publishes them and can be empty, rather than being estimated. The sample on this page shows the exact column names.

**How do I filter AXS events by keyword, city and kind of event?**

Enter search words such as a band or team name, pick a US city such as Denver, CO, or pick a kind of event: Music, Sports, Theatre, Festivals or Comedy. Choose the AXS country catalog: United States, United Kingdom, Australia, Sweden, Canada, New Zealand, Germany, France or Japan; the city list works with the United States catalog only.

**Is the AXS file a complete calendar with ticket inventory?**

No. City and category filters apply within the pages scanned, so a result is not a full calendar, and seat-level ticket inventory is not part of this product. Sale status reflects the moment of collection. Venue phone numbers and emails appear only when the venue page shows them. You can order 1 to 20,000 rows.

**How can I track AXS presale and on-sale dates before tickets open?**

Order your city, for example Denver, CO. Sort by general on-sale time in UTC to see what opens next. Compare presale dates if AXS publishes them; these can be empty. Filter by sale status to separate on-sale, sold-out and coming-soon events. Group by venue to compare the busiest locations.

**When does an AXS events file arrive, and how current is the status?**

Events are read from AXS after you pay, and most files arrive within 24–48 hours of payment, all within 72 hours. Sale status and dates are as of collection, so a show can change later. If fewer events match than you paid for, the amount for the missing rows is credited to your account balance automatically.

**Is it legal to scrape AXS?**

The Actor collects public data. You are responsible for complying with applicable terms and data-protection law. Processing personal data requires a lawful basis; public availability alone does not establish one.

**Why did my run end as ABORTED?**

Runs no longer pause as ABORTED when the timeout is too short; they end SUCCEEDED with partial results, as described above. ABORTED means the run was aborted. Use Abort gracefully to keep the rows collected so far and get a cursor.

**What does "New runs are paused until the live proxy configuration is confirmed." mean?**

The Actor is temporarily not accepting new runs, so the run collects no rows; start it again later.

**How many results can I get?**

Up to maxResults per input, subject to available matches, scanned pages, the run's cost cap and free-plan limits — a ceiling, not a guaranteed count. An event AXS returns without a required field does not count toward maxResults ; a run left with no rows because every event was skipped fails.

**Why are some fields empty?**

AXS may not expose them. Metadata prices are not final quotes, and a zero placeholder is not a free ticket.

**Why are event fields gone from `leadAbsences`?**

leadAbsences explains empty contact fields only. Missing event fields are reported under quality.missingFields as unavailable_in_surface , with no quality.evidence .

**Are inventory quantities individual seats?**

Not necessarily. inventoryGranularity can be price_level .

## Related events & tickets sources

- [Eventbrite Public Events | Dates, Locations & Organizers](eventbrite-com.md)
- [Eventim European Events | Venues, Cities & Dates](eventim-com.md)
- [Polymarket Prediction Events | Odds, Volume & Status](polymarket-com.md)
- [SeatGeek Events | Ticket Prices, Deal Scores & Venues](seatgeek-com.md)
- [StubHub Resale Events | Ticket Prices, Venues & Dates](stubhub-com.md)
- [Ticketmaster Events | Dates, Venues & Sale Status](ticketmaster-com.md)

_Generated 2026-11-30 from the live shop catalog, the Actor schemas and README, and the channel configs. Every link returned HTTP 200 when generated._
