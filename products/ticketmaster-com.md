# Ticketmaster Events | Dates, Venues & Sale Status

**Ticketmaster 演出赛事｜日期、场馆与售票状态**

Events & tickets / 演出票务 · Source: ticketmaster.com · Full web page: [https://kaneliu120.github.io/datasets/ticketmaster-com/](https://kaneliu120.github.io/datasets/ticketmaster-com/)

Review public Ticketmaster event schedules for an artist, team, venue or event in a spreadsheet. You get dates and local start times, venue details and ticket sale status collected after you order.

| | |
|---|---|
| Coverage | Ticketmaster concerts, sports and theater events, venues, artist calendars and ticket prices across 23 markets, one row per entity. |
| Collection modes | Auto (infer from the fields you fill) (`auto`), Search by keyword (`search`), Artist (`artist`), Venue (`venue`), Category (`category`), Event (`event`) |
| Markets (23) | us, uk, ie, ca, au, nz, mx, de, at, ch, fr, be, nl, it, es, se, no, dk, fi, pl, cz, ae, za |
| Row contract | 1 row = 1 entity. Each row is one public Ticketmaster event, with schedule and venue details to help you compare events. |
| Output fields | 34 documented; free sample has 10 columns |
| Order size | 1–100,000 rows per shop order (default 200) |

## Where to get it

| Channel | Link |
|---|---|
| OpenData Shop | [Order as CSV or Excel (English product page)](https://shop.opendata.best/products/ticketmaster-events) |
| OpenData Shop | [中文商品页](https://shop.opendata.best/products/ticketmaster-events?lang=zh) |
| Free sample | [Online sample preview](https://shop.opendata.best/samples/ticketmaster-events) |
| Free sample | [Download the sample CSV (no login)](https://shop.opendata.best/samples/ticketmaster-events.csv) |
| Claude | [Connect Claude to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-claude) |
| Gemini | [Connect Gemini CLI to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-gemini) |
| MCP gateway | [OpenAPI description of this source's MCP tool](https://ai.opendata.best/s/ticketmaster-com/openapi.json) |
| Apify Store | [Apify Actor ticketmaster-scraper](https://apify.com/lentic_clockss/ticketmaster-scraper) |
| x402 (USDC on Base) | [OpenAPI description, pay per row without an account](https://x402.opendata.best/s/ticketmaster-com/openapi.json) |
| RapidAPI | [RapidAPI listing (Travel and Events Data team)](https://rapidapi.com/opendata-best-travel-and-events-data/api/ticketmaster-events-venues-and-pricing-data) |
| API.market | [API.market listing](https://api.market/store/opendata-best/ticketmaster-events) |
| APIHub.io gateway | [OpenAPI 3.0 description of the APIHub.io gateway](https://ah-ticketmaster-com.opendata.best/s/ticketmaster-com/openapi.json) |
| n8n | [n8n-nodes-opendata-actors (OpenData Catalog node, source ticketmaster-com)](https://www.npmjs.com/package/n8n-nodes-opendata-actors) |
| Wiki | [Encyclopedia article for this Actor / Worker](https://kaneliu120.github.io/wiki/actors/ticketmaster-com/) |
| Wiki | [Directory of all public Apify Actors and Workers](https://kaneliu120.github.io/wiki/apify-actors/) |
| Hugging Face | [Sample CSV on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/samples/ticketmaster-events.csv) |
| Hugging Face | [Product documentation on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/products/ticketmaster-com.md) |
| Web page | [https://kaneliu120.github.io/datasets/ticketmaster-com/](https://kaneliu120.github.io/datasets/ticketmaster-com/) |

MCP endpoint for this source: `https://ai.opendata.best/s/ticketmaster-com/mcp` · all sources: `https://ai.opendata.best/mcp` (MCP clients only).

API.market native MCP endpoint: `https://api.market/api/mcp/opendata-best/ticketmaster-events` (API.market key required).

x402 pay-per-call endpoint: `https://x402.opendata.best/s/ticketmaster-com/v1/search` (402 quote, USDC on Base).

## Overview

You get a file with one row per event, read from public Ticketmaster keyword search schedules. You can review events for an artist, team or venue without opening every event page.

You can see what the event is, when it takes place and the local start time. Venue names and cities help you plan around locations, while venue codes group events held at the same place. Event categories distinguish music from sports and other events. You get event and venue links, along with the ticket sale status shown when the pages were read.

The file covers public schedules across the 23 Ticketmaster country sites in the form.

### What the file contains

- **Events and categories.** You can identify events by name and event codes, with categories such as Music or Sports.
- **Dates and venues.** You get event dates, local start times and venue names and cities, with venue codes to group events at the same place.
- **Ticket sale status and links.** You get the ticket sale status shown at collection time and links to event and venue pages.

### What does Ticketmaster Scraper do?

Ticketmaster Scraper collects public event and ticket information from Ticketmaster country sites. Each row represents one entity, not an entire event's ticket inventory.

- `search`: keyword, classification or geographic search.
- `artist` and `venue`: calendars and available profile information.
- `category`: concerts, sports, arts and theater, or family events.
- `event`: event details from a URL or ID, including batch inputs.
- Optional listing, offer, review and suggestion rows share the input's row allowance and are billed like event rows. Their switches are off by default.

Supported `market` values are `us`, `uk`, `ie`, `ca`, `au`, `nz`, `mx`, `de`, `at`, `ch`, `fr`, `be`, `nl`, `it`, `es`, `se`, `no`, `dk`, `fi`, `pl`, `cz`, `ae` and `za`. Coverage varies by market and event; support does not guarantee ticket inventory for every event.

### What data can you extract from Ticketmaster?

Every row has `id` and `rowType`. The following fields are available when the source provides them. Examples illustrate structure, not current ticket availability.

#### Event rows

| Field | Description | Example |
| --- | --- | --- |
| `id` | Event identifier | `0D0064EA9A88501D` |
| `rowType` | Entity type | `event` |
| `title` | Event name | `Example Arena Concert` |
| `url` | Event page | `https://www.ticketmaster.com/example/event/0D0064EA9A88501D` |
| `datetimeLocal` | Local event date and time | `2027-05-15T19:30:00` |
| `venueName` | Venue name | `Example Arena` |
| `venueCity` | Venue city | `Miami` |
| `market` | Ticketmaster market | `us` |
| `lowestPrice` | Lowest reported price | `45` |
| `priceCurrency` | Price currency | `USD` |
| `ticketingStatus` | Reported ticketing status | `onsale` |
| `detailLevel` | Coverage label, not the requested setting | `discovery-metadata` |
| `inventorySystem` | Reported inventory label; `TMR` marks resale events | `TMR` |
| `totalResaleAvailable` | Resale tickets reported when offered | `128` |
| `resaleSections` | Resale section groups on the event row, when offered | `[{"section":"112"}]` |
| `tracking` | Snapshot comparison when enabled | `{"firstSnapshot": true}` |

#### Listing rows

| Field | Description | Example |
| --- | --- | --- |
| `eventId` | Parent event identifier | `0D0064EA9A88501D` |
| `listingKind` | `quickpick` for recommended picks, `resaleSection` for resale groups | `quickpick` |
| `listingSource` | Listing feed that produced the row; `edp-ssr-quickpicks` marks resale picks parsed from the event page markup | `ticketmaster-quickpicks` |
| `section` | Seating section | `112` |
| `row` | Seating row | `F` |
| `price` | Reported listing price | `89` |
| `available` | Reported open resale count for the group, when offered | `6` |
| `pickSize` | Pick group size, not remaining stock | `2` |

#### Offer rows

| Field | Description | Example |
| --- | --- | --- |
| `offerKind` | Offer or price-level grouping | `rasPriceLevel` |
| `faceValue` | Price-level face value | `80` |
| `openSeats` | Open seats reported for that price level | `12` |

#### Review rows

| Field | Description | Example |
| --- | --- | --- |
| `rating` | Artist review rating | `5` |
| `text` | Public review text | `Example review text` |
| `author` | Public reviewer name | `Jane Doe` |

#### Suggestion rows

| Field | Description | Example |
| --- | --- | --- |
| `suggestedEventId` | Suggested event identifier | `0D0064EA9A88501D` |
| `title` | Suggested event name | `Example Arena Concert` |

#### Artist rows

| Field | Description | Example |
| --- | --- | --- |
| `title` | Artist name | `Example Artist` |
| `url` | Artist page | `https://www.ticketmaster.com/artist/779049` |

#### Venue rows

| Field | Description | Example |
| --- | --- | --- |
| `phones` | Public venue phone objects, when present | `[{"value":"+1 555 0100","type":"landline"}]` |
| `address` | Structured venue address | `{"locality":"Miami"}` |

#### Category rows

| Field | Description | Example |
| --- | --- | --- |
| `id` | Category identifier | `category:KZFzniwnSyZfZ7v7nJ` |
| `title` | Category label | `Music` |

### How to scrape Ticketmaster

1. Open Ticketmaster Scraper in Apify Console.
2. Fill one target field and leave `mode` on `auto`.
3. Set `maxResults` to `3` for a small first run.
4. Click **Start** and wait for completion.
5. Open the dataset and download your rows.

Empty input starts a `concert` search with the form's prefilled limit of 3 rows. This example uses normal pricing; it is not an uncharged preview. A single target selects its matching mode automatically. If you select a mode but leave its target empty, the Actor follows the target you supplied instead.

#### Search

Fill `query`, or use `classificationId` or paired `latitude` and `longitude`. Leave dates empty for all upcoming dates. Choose either a keyword or a classification rather than combining them.

#### Artist

Fill `artistId`; `artistSlug` alone is not sufficient. Enable `includeReviews` if you also want review rows.

#### Venue

Fill `venueId`; `venueSlug` is optional. Public box-office contacts may be included with `enrichDetails` enabled.

#### Category

Fill `categorySlug`, `categoryId` or `classificationId`. Category slugs are `concerts`, `sports`, `arts-theater` and `family`.

#### Event

Fill `eventUrl` or `eventId`. For batches, use `startUrls`, `detailUrls` or `listingIds`; nonempty target lists replace scalar event targets. `startUrls` also accepts browse pages. Turn on `includePricing` for listing and offer rows.

Resale-marketplace events carry `inventorySystem: TMR`. `includePricing` adds resale section rows (`listingKind: resaleSection`) when the resale feed offers them; when it declines, the event row still returns and the run reports a warning in `RUN_SUMMARY`.

### What you can do with it

- Sort by local event date and time to put upcoming events in order.
- Filter for sports events to separate games from other events.
- Count events by venue to compare how many take place at each location.

### Why use this Ticketmaster scraper?

- **Row-based billing.** You pay for delivered rows plus the start fee, not unsuccessful page attempts.
- **Partial delivery.** A run that reaches its time limit, or is aborted gracefully, delivers the rows collected so far and gives a cursor to continue.
- **Clear failures.** Input errors explain what to fix; collection failures have an `ERROR_SUMMARY`.
- **Missing means missing.** Unavailable prices or contacts stay empty rather than being invented.
- **Batch inputs.** Collect several event URLs or IDs in one run.
- **No proxy setup.** You do not need to set up proxies.

## 中文说明

每条是 Ticketmaster 的一场公开活动，日程和场馆信息方便比较。填写“艺人、球队、场馆或活动”，还可选择“Ticketmaster 国家站”、日期范围和“活动排序方式”。

你会得到一份文件，每条是一场活动，来自 Ticketmaster 公开的关键词搜索日程。无需逐个打开活动页面，就能查看某位艺人、某支球队或某个场馆的活动。

你可以了解活动内容、举办日期和当地开始时间。场馆名称和城市方便按地点安排计划，场馆编号可将同一地点的活动归在一起。活动类别区分音乐、体育及其他活动。文件包含活动和场馆链接，以及读取页面时显示的售票状态。

覆盖表单中 23 个 Ticketmaster 国家站的公开日程。

- **活动与类别**：可通过名称和活动编号识别活动，查看音乐、体育等类别。
- **日期与场馆**：包含活动日期、当地开始时间、场馆名称及城市，场馆编号方便将同一地点的活动分组。
- **售票状态与链接**：包含采集时显示的售票状态，以及活动和场馆页面链接。

**用法**

- 按活动当地日期和时间排序，排列即将举办的活动。
- 筛选体育活动，将比赛与其他活动分开。
- 按场馆统计活动数，比较各地点举办的活动数量。

**限制**

- 覆盖 23 个 Ticketmaster 国家站的关键词搜索，默认美国，每单可订购 1 到 100,000 条。
- 不含票价、币种、按座位划分的票价档位，以及类型或子类型的识别代码。
- 表单不支持城市半径筛选或按单个活动的识别代码搜索。
- 不含已售出的个人门票、账户条码、参与者或艺人私人联系方式，也不会代购门票。

## Input parameters

All 41 parameters of the Apify Actor `lentic_clockss/ticketmaster-scraper` (from its input schema).

| Parameter | Title | Type | Default / allowed | What it does |
|---|---|---|---|---|
| `mode` | Mode | string | default `"auto"`; one of `auto`, `search`, `artist`, `venue`, `category`, `event` | Leave on Auto to select a mode from your target fields. If a selected mode has no target, the Actor follows another target you supplied. |
| `query` | Search query | string | — | Search keyword, such as concert. With no target fields, the Actor starts a normally billed concert example with at most 3 rows. |
| `eventUrl` | Event URL | string | — | Link to a Ticketmaster event page on a supported country site, with or without www. The event ID is read from the event link. |
| `eventId` | Event ID | string | — | Event ID from a Ticketmaster link: 6 to 40 letters, numbers, underscores or hyphens. Standard and resale event IDs are accepted. |
| `artistId` | Artist ID | string | — | Numeric artist ID from a Ticketmaster artist page, such as 779049. Required for artist mode unless you provide a target URL list. |
| `artistSlug` | Artist slug | string | — | Optional artist URL label alongside artistId. A slug alone does not identify an artist for collection. |
| `venueId` | Venue ID | string | — | Numeric venue ID from a Ticketmaster venue page, such as 106601. Required for venue mode unless you provide a target URL list. |
| `venueSlug` | Venue slug | string | — | Optional venue URL label alongside venueId. A slug alone does not identify a venue for collection. |
| `categorySlug` | Category slug | string | one of `concerts`, `sports`, `arts-theater`, `family` | Browse concerts, sports, arts-theater or family events. Use categoryId or classificationId for other supported category filters. |
| `categoryId` | Category ID | string | — | Ticketmaster segment ID, such as KZFzniwnSyZfZ7v7nJ for Music. Known IDs select the matching category. |
| `startUrls` | Start URLs (override) | array | — | List of Ticketmaster event or browse page URLs. A nonempty target list replaces scalar event targets; each input has its own maxResults allowance. |
| `detailUrls` | Detail URLs | array | — | List of Ticketmaster event page URLs. Each input has its own maxResults allowance. |
| `listingIds` | Event IDs | array | — | List of event IDs or Ticketmaster event page URLs. A nonempty target list replaces eventId and eventUrl. |
| `maxResults` | Max results per input | integer | default `70`; 1–500 | Maximum delivered and billed rows per input, shared by events and optional rows: default 70, prefill 3, maximum 500; larger requests are collected in parts of 70. The run also stops at your maximum cost; Free plan users have 10 runs with at most 200 rows per run. |
| `market` | Market | string | default `"us"`; one of `us`, `uk`, `ie`, `ca`, `au`, `nz`, `mx`, `de`, `at`, `ch`, `fr`, `be`, `nl`, `it`, `es`, `se`, `no`, `dk`, `fi`, `pl`, `cz`, `ae`, `za` | Ticketmaster country site to search, such as us, uk, de or au. Choose one of the 23 listed markets; event and ticket coverage varies by country. |
| `startDate` | Start date (search filter) | string | — | Include events on or after this calendar date in YYYY-MM-DD format. Leave empty for all upcoming dates; it must not be later than endDate. |
| `endDate` | End date (search filter) | string | — | Include events on or before this calendar date in YYYY-MM-DD format. Use a current or future date, not earlier than startDate, or leave empty. |
| `sort` | Sort (search) | string | default `"relevance"`; one of `relevance`, `date` | Search ordering: relevance or date. The input form selects relevance. |
| `classificationId` | Classification (genre/segment) | string | — | Classification ID, category slug or alias such as comedy, rock, nfl or musicals. Use it instead of query to browse a classification. |
| `latitude` | Latitude (geo search) | number | -90–90 | Search-center latitude from -90 to 90. Supply longitude as well. |
| `longitude` | Longitude (geo search) | number | -180–180 | Search-center longitude from -180 to 180. Supply latitude as well. |
| `radius` | Radius (geo search) | number | 0.1–20000 | Search radius from 0.1 to 20000 in radiusUnit. When omitted, the distance is 50. |
| `radiusUnit` | Radius unit | string | default `"miles"`; one of `miles`, `km` | Distance unit for geographic search: miles or km. The default is miles. |
| `detailLevel` | Event detail level | string | default `"full"`; one of `full`, `fast` | Choose full for more event details, or fast for reduced-detail collection. Returned detailLevel labels describe actual coverage and do not guarantee live inventory. |
| `includePricing` | Include pricing (event mode) | boolean | default `false` | Add separately billed listing and offer rows within the same maxResults allowance as the event. Recommended pick quantity is a purchase group size, not remaining stock. |
| `includeSeatManifest` | Include seating layout and availability | boolean | default `false` | Request seating layout and available seat counts; price levels may add separately billed offer rows within maxResults. Layout geometry is not remaining inventory. |
| `includeReviews` | Include reviews (artist mode) | boolean | default `false` | Add separately billed public artist review rows when available. Reviews share the same maxResults allowance. |
| `includeSuggestions` | Include top suggestions | boolean | default `false` | Add separately billed suggested-event rows in browse modes when available. Suggestions share the same maxResults allowance. |
| `enrichDetails` | Include venue contacts | boolean | default `true` | Add available public venue box-office phone numbers and address details. Enabled by default; missing contacts remain empty. |
| `shardByDate` | Search date windows | boolean | default `false` | Split supported browse searches into date windows to work beyond individual search-page limits. Results are deduplicated by event ID but still respect row and cost limits. |
| `dateShardDays` | Date window length (days) | integer | default `7`; 1–92 | Date-window length when shardByDate is enabled: 1 to 92 days. The default is 7. |
| `enumerate` | Browse saved market targets | boolean | default `false` | With no keyword or ID target, browse saved targets for the selected market instead of starting the small example search. Coverage depends on available targets and does not guarantee every event. |
| `seedKind` | Saved target type | string | default `"classification"`; one of `classification`, `venue`, `attraction`, `all` | Saved target family for enumerate: classification, venue, attraction or all. Classification targets find events; venue and attraction targets can provide profile rows. |
| `trackChanges` | Track changes (monitoring) | boolean | default `false` | Compare delivered rows with previously saved pricing and status snapshots and add a tracking field. The first snapshot does not trigger an alert. |
| `alertWebhookUrl` | Alert webhook URL | string | — | With trackChanges enabled, send ticketmaster.event.changed alerts to this public HTTPS URL when observed prices or status change. First snapshots do not alert; redirects are not followed. |
| `maxPages` | Max pages | integer | default `1`; 1–25 | Page-count hint from 1 to 25. Collection can continue until the row allowance is filled or the source ends. |
| `workerBaseUrl` | Developer test setting | string | — | Leave empty. Used only by the developer for testing. |
| `timeBudgetSecs` | Time budget (seconds) | integer | 30–3600 | Total time allowance, including waiting, from 30 to 3600 seconds. Leave empty to use the run timeout; if both are set, the shorter limit applies. |
| `onTimeout` | When time runs out | string | default `"partial"`; one of `partial`, `fail` | Choose partial to save available rows and finish with RUN_SUMMARY.status=PARTIAL, or fail to reject the unfinished result without saving those rows. A deadline reached without rows fails with a reason. |
| `progressIntervalSecs` | Progress update interval (seconds) | integer | default `4`; 2–30 | How often the status message and PROGRESS record are refreshed, from 2 to 30 seconds. The default is 4. |
| `cursor` | Continue from cursor | string | — | Continue a run that stopped at its time limit or was aborted gracefully: paste RUN_SUMMARY.nextCursor from that run and keep the rest of the input the same. A cursor works once and is valid for 6 hours. Usually leave empty. |

### Example input

**Example input**

```json
{
  "query": "concert",
  "market": "us",
  "maxResults": 3
}
```

**Example input**

```json
{
  "artistId": "779049",
  "includeReviews": true,
  "maxResults": 3
}
```

**Example input**

```json
{
  "venueId": "106601",
  "maxResults": 3
}
```

## Output fields

| Field | Type | Title | Description |
|---|---|---|---|
| `rowType` | string |  | Entity type for this billed row, such as event, listing, offer, review, suggestion, artist, venue or category. |
| `recordType` | string \| null |  |  |
| `eventId` | string \| null |  | Parent event ID, also used as id on event rows. Listing and offer rows copy it to identify their event. |
| `id` | string |  |  |
| `title` | string \| null |  |  |
| `url` | string \| null |  |  |
| `phones` | array |  | Available public venue box-office or accessibility phone numbers. Enable enrichDetails to request venue contacts. |
| `emails` | array |  | Usually empty: supported venue pages do not provide a public venue email field. Contact forms and Ticketmaster company emails are not venue email addresses. |
| `address` | object |  | Structured venue street address. The unit field is empty when a separate unit is not provided. |
| `geo` | object |  |  |
| `person` | object |  | Named venue staff are not provided by supported venue pages. Review rows may identify a public reviewer. |
| `org` | object |  | Venue name and ID, or artist name on artist rows. |
| `web` | object |  |  |
| `leadSource` | string \| null |  |  |
| `leadReveal` | string \| null |  |  |
| `leadAbsences` | object |  |  |
| `cancelled` | boolean \| null |  | Whether Ticketmaster reports the event as cancelled. |
| `postponed` | boolean \| null |  | Whether Ticketmaster reports the event as postponed. |
| `rescheduled` | boolean \| null |  | Whether Ticketmaster reports the event as rescheduled. |
| `ticketingStatus` | string \| null |  | Ticketing status code or label reported for the event. |
| `inventorySystem` | string \| null |  | Ticketmaster inventory label. TMR identifies Ticketmaster Resale. |
| `detailLevel` | string \| null |  | Returned coverage label, not the requested input setting. Metadata and seating-layout coverage do not establish live ticket availability. |
| `discoveryId` | string \| null |  | Additional Ticketmaster event identifier when available. |
| `globalId` | string \| null |  | Global Ticketmaster event identifier when available. |
| `totalResaleAvailable` | integer \| number \| null |  | Reported total resale availability when available. This is separate from primary ticket availability. |
| `listingKind` | string \| null |  | Listing grouping: quickpick for recommended ticket picks, or resaleSection for resale groups. |
| `listingSource` | string \| null |  |  |
| `offerKind` | string \| null |  | Offer grouping: seatmapOffer for a ticket offer, or rasPriceLevel for an availability price level. |
| `offerSource` | string \| null |  |  |
| `seatAvailability` | object \| null |  | Reported open-seat counts and price levels when present. Event rows may present this information as compact summary fields. |
| `seatSkeleton` | object \| null |  | Seating layout summary. Geometry counts describe the layout, not remaining inventory. |
| `resaleSections` | array \| null |  | Resale section groups when present. Individual groups are delivered as separately billed listing rows in entity output. |
| `offerIds` | array \| null |  | Ticketmaster offer identifiers when present. Treat identifiers as opaque values. |
| `seatmapStaticUrl` | string \| null |  | Static seating-map image URL when available. The image does not show live availability. |

## Sample preview

All 2 rows of the free sample, one column per line; personal contact columns removed and emails masked. [Full sample CSV](https://shop.opendata.best/samples/ticketmaster-events.csv)

| Column | Row 1 | Row 2 |
|---|---|---|
| `title` | Example Jazz Night | Sample Folk Festival |
| `eventId` | 10481234 | 20489901 |
| `url` | https://www.ticketmaster.com/event/10481234 | https://www.ticketmaster.com/event/20489901 |
| `venueName` | Example Hall | Sample Arena |
| `venueCity` | Austin | Austin |
| `discoveryId` | 10481234 | 20489901 |
| `genreId` | 10481234 | 20489901 |
| `id` | 10481234 | 20489901 |
| `segmentId` | 10481234 | 20489901 |
| `subGenreId` | 10481234 | 20489901 |

Ticket prices and seat-level price tiers are not included; schedules and ticket sale status reflect collection time.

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
Use the OpenData MCP server to collect Ticketmaster Events data. Request: Artist, team, venue or event: Los Angeles Lakers; Ticketmaster country site: United States. Return up to 20 rows (one row per entity) as a table with these columns: title, eventId, url, venueName, venueCity, discoveryId, genreId, id, segmentId, subGenreId. Tell me how many rows were delivered and what they cost before showing them.
```

**Prompt to analyse the CSV**

```text
I attached a CSV export of Ticketmaster Events (10 columns, one row per entity). Sort by local event date and time to put upcoming events in order. Filter for sports events to separate games from other events. Count events by venue to compare how many take place at each location. Use only the values in the file and point out empty columns instead of guessing. Note: Ticket prices and seat-level price tiers are not included; schedules and ticket sale status reflect collection time.
```

## n8n, Clay and Make

All three run `lentic_clockss/ticketmaster-scraper` with your Apify token; cap spending with `maxTotalChargeUsd`.

**Apify API**

```bash
curl -X POST "https://api.apify.com/v2/acts/lentic_clockss~ticketmaster-scraper/run-sync-get-dataset-items?maxTotalChargeUsd=1" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"query": "concert", "market": "us", "maxResults": 3}'
```

**n8n**: Apify node ([integration docs](https://docs.apify.com/platform/integrations/n8n)) → *Run an Actor and get dataset* → Actor `lentic_clockss/ticketmaster-scraper` → paste the example input. Or the [n8n-nodes-opendata-actors](https://github.com/kaneliu120/n8n-nodes-opendata-actors) community node with *Max Total Charge (USD)* (`maxTotalChargeUsd`, default $1).

**Clay**: *Run Apify Actor* ([Clay × Apify](https://www.clay.com/integrations/data-provider/apify)); replace the `{{…}}` placeholder with a column reference.

```json
{
  "actorId": "lentic_clockss/ticketmaster-scraper",
  "input": {
    "query": "{{Search query}}",
    "market": "us",
    "maxResults": 3
  }
}
```

**Make**: Apify *Run an Actor* ([integration docs](https://docs.apify.com/platform/integrations/make)) with *Run synchronously* → *Get Dataset Items* (`defaultDatasetId`) → Google Sheets / CRM.

## Pricing, billing and limits

- One delivered row = one billable unit on every channel. A confirmed empty result, an input error, a source failure or a timeout creates no billable rows.
- OpenData Shop: first 1,000 rows $5.00 per 1,000, additional rows $3.00 per 1,000, $1.00 minimum. Missing rows are credited to your account balance automatically ([refund policy](https://shop.opendata.best/pages/refund)).
- MCP gateway: $0.005 per delivered row (prepaid OpenData balance).
- x402: $0.003 per delivered row in USDC on Base.

### How much does it cost to scrape Ticketmaster?

The Actor uses pay-per-event pricing. Platform usage is included in these prices.

| Apify plan | Start event | Price per row | Price per 1,000 rows |
| --- | --- | --- | --- |
| Free | $0.005 | $0.003 | $3.00 |
| Starter | $0.005 | $0.003 | $3.00 |
| Scale | $0.005 | $0.0026 | $2.60 |
| Business | $0.005 | $0.0022 | $2.20 |
| Platinum | $0.005 | $0.002 | $2.00 |
| Diamond | $0.005 | $0.0016 | $1.60 |

The start charge is one event per GB of memory, with a minimum of one event. At the default **256 MB**, the start costs **$0.005**.

- `maxResults` applies to each explicit URL or ID; a scalar search is one input. The default is 70, and larger requests are collected in parts of 70.
- All row types share that input's allowance. Asking for 3 rows does not mean 3 events plus unlimited tickets.
- Free Apify plan runs are capped at 200 rows, with a developer-set allowance of 10 runs.
- The whole run stops at **Maximum cost per run** (`maxTotalChargeUsd` in the API).
- The Apify Free plan includes **$5.00** in monthly usage credit (about **1,666 rows** at `$0.003` per row across Free-plan runs capped at 200 rows per run).

Example: three event URLs delivering 5 rows each produce 15 billed rows. On the Free plan at 256 MB: `15 × $0.003 + $0.005 = $0.050`.

### Limitations

- The file covers keyword searches on 23 Ticketmaster country sites, with United States used by default and 1 to 100,000 rows per order.
- Ticket prices, currencies, seat-level price tiers and identifying codes for genres or subgenres are not included.
- The form does not offer a city-radius filter or searches by a single event's identifying code.
- Sold personal tickets, account barcodes, attendee or artist private contacts, and ticket purchases on your behalf are excluded.

- Greece, Brazil, Chile, Peru, Argentina and Colombia are not supported markets.
- Seat-level pricing and resale availability are not guaranteed for every event or country.
- `detailLevel` output labels describe returned coverage: `bff-metadata`, `ras-avsc`, `ras-manifest`, `tmr-ismds`, `edp-qp-resale`, `edp-metadata` or `discovery-metadata`; none alone proves live inventory.
- Resale listing rows (`listingSource=edp-ssr-quickpicks`, `priceBasis=listed`) are the listings the event page displays, not a complete resale inventory.
- Venue emails and named venue staff are not provided by the supported contact fields.
- Date-window searches and saved-target enumeration do not guarantee a complete market census.
- Optional rows compete with event rows for the same allowance; attribute lists are capped at 50 entries.

## FAQ

**What information is in the Ticketmaster events file?**

Each row describes one event, with its date, local start time, venue and city. Categories such as Music or Sports help you compare similar events. Event and venue codes distinguish events and group those held at the same place. You get ticket sale status and links to event and venue pages. Ticket prices and identifying codes for genres are not included.

**Can I search Ticketmaster by artist, team or venue?**

Yes. Enter an artist, team, venue or event name, for example Wembley Stadium, and choose the Ticketmaster country site, for example United Kingdom. You can limit the search to a date range with Events from and Events until, and choose Soonest first to list the nearest events first.

**Which countries does the Ticketmaster file cover?**

It covers public Ticketmaster event schedules found by keyword search on the 23 country sites in the form, including the United States, Canada, Mexico, the United Kingdom, Germany and Australia. United States is used when you leave the country site empty. Ticket prices and seat-level price tiers are not included. Sold personal tickets, account barcodes, holder contacts and ticket purchases are excluded. You can order 1 to 100,000 rows.

**How do I list a sports league's upcoming home games on Ticketmaster?**

Order the team name and choose Soonest first under Order of events. Sort by local date and time to see the schedule, with the venue and city for each game. Filter for Sports to separate games from other events. Group by venue to compare games at the same place. Ticket sale status is what Ticketmaster showed at collection time.

**How long does a Ticketmaster events file take to arrive?**

Events are read from public Ticketmaster pages after you pay. Most orders arrive within 24–48 hours of payment, and delivery is guaranteed within 72 hours. Schedules and ticketing status are those shown at collection time. If fewer events match than you paid for, the amount for the missing rows is credited automatically: to your account balance, or, for a guest order, kept with the order until you sign in.

**Is it legal to scrape Ticketmaster?**

This Actor collects public data. You are responsible for Ticketmaster's terms and applicable data-protection law. Processing personal data requires a lawful basis. This tool is independent of Ticketmaster and Live Nation Entertainment.

**Why did my run end as ABORTED?**

Runs no longer pause as ABORTED when the timeout is too short; they end SUCCEEDED with partial results, as described above. ABORTED means the run was aborted. Use Abort gracefully to keep the rows collected so far and get a cursor.

**How many results can I get?**

Set maxResults from 1 to 500 per input. Actual rows depend on source availability, selected options, time and spending limits. Free-plan runs stop at 200 rows.

**Why are some fields empty?**

Not every page exposes prices, seats, contacts or reviews. Metadata-only results do not prove an event has no tickets.

**Why do `leadAbsences` reasons look different from earlier runs?**

From 13 November 2026, leadAbsences reasons are English codes ( not_verified , not_on_list_page or not_collected ) instead of Chinese text, and surface names where the Actor looks for the field, not what Ticketmaster lacks. Event detail rows without venue page data now report leadReveal as visible when the row shows a phone, venue name or street line, otherwise absent , as search rows do; they used to report gated .

**Why did my resale event return no listing rows?**

Resale-marketplace events ( inventorySystem: TMR ) rely on the resale feed. When it offers sections, they arrive as separately billed rows with listingKind: resaleSection and reported available counts. When it declines, the event row is still delivered with a warning in RUN_SUMMARY ; an absent resaleSections value means none were offered, not that none exist.

**Are ticket quantities remaining inventory?**

Not always. Recommended picks describe purchase groups. Static seating geometry describes layout. Only reported availability counts describe observed availability; prices and stock can change after collection.

## Related events & tickets sources

- [AXS Event Data | Venues, On-Sale Dates & Ticket Status](axs-com.md)
- [Eventbrite Public Events | Dates, Locations & Organizers](eventbrite-com.md)
- [Eventim European Events | Venues, Cities & Dates](eventim-com.md)
- [Polymarket Prediction Events | Odds, Volume & Status](polymarket-com.md)
- [SeatGeek Events | Ticket Prices, Deal Scores & Venues](seatgeek-com.md)
- [StubHub Resale Events | Ticket Prices, Venues & Dates](stubhub-com.md)

_Generated 2026-11-30 from the live shop catalog, the Actor schemas and README, and the channel configs. Every link returned HTTP 200 when generated._
