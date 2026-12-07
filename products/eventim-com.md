# Eventim European Events | Venues, Cities & Dates

**Eventim 欧洲演出｜场馆、城市与日期**

Events & tickets / 演出票务 · Source: eventim.de · Full web page: [https://kaneliu120.github.io/datasets/eventim-com/](https://kaneliu120.github.io/datasets/eventim-com/)

A spreadsheet of public Eventim listings from Germany, Austria, Switzerland and the Netherlands, with event name, venue, city, date and artist links for the artist or show you search.

| | |
|---|---|
| Coverage | Public Eventim European events, tours, artists, venues, categories and ticket prices across regional storefronts, one row per entity. |
| Collection modes | Auto (infer from the fields you fill) (`auto`), Home page events (`home`), Live category navigation (`live_categories`), Help / contacts (`help`), Keyword search (`search`), Category (`category`), City (`city`), Venue (`venue`), Event detail (`event`), Artist (`artist`), Tour (`tour`), Event series (`eventseries`), Start URLs (`start_urls`), Categories catalog (`categories`), Hosts catalog (`hosts`) |
| Row contract | 1 row = 1 entity. Each row is one public Eventim event, with its schedule and venue to help you compare shows. |
| Output fields | 56 documented; free sample has 51 columns, collected 2026-11-26 |
| Order size | 1–100,000 rows per shop order (default 200) |

## Where to get it

| Channel | Link |
|---|---|
| OpenData Shop | [Order as CSV or Excel (English product page)](https://shop.opendata.best/products/eventim-events) |
| OpenData Shop | [中文商品页](https://shop.opendata.best/products/eventim-events?lang=zh) |
| Free sample | [Online sample preview](https://shop.opendata.best/samples/eventim-events) |
| Free sample | [Download the sample CSV (no login)](https://shop.opendata.best/samples/eventim-events.csv) |
| Claude | [Connect Claude to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-claude) |
| Gemini | [Connect Gemini CLI to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-gemini) |
| MCP gateway | [OpenAPI description of this source's MCP tool](https://ai.opendata.best/s/eventim-com/openapi.json) |
| Apify Store | [Apify Actor eventim-scraper](https://apify.com/lentic_clockss/eventim-scraper) |
| RapidAPI | [RapidAPI listing (Travel and Events Data team)](https://rapidapi.com/opendata-best-travel-and-events-data/api/eventim-europe-events-venues-and-tickets-data) |
| n8n | [n8n-nodes-opendata-actors (OpenData Catalog node, source eventim-com)](https://www.npmjs.com/package/n8n-nodes-opendata-actors) |
| Wiki | [Encyclopedia article for this Actor / Worker](https://kaneliu120.github.io/wiki/actors/eventim-com/) |
| Wiki | [Directory of all public Apify Actors and Workers](https://kaneliu120.github.io/wiki/apify-actors/) |
| Hugging Face | [Sample CSV on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/samples/eventim-events.csv) |
| Hugging Face | [Product documentation on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/products/eventim-com.md) |
| Web page | [https://kaneliu120.github.io/datasets/eventim-com/](https://kaneliu120.github.io/datasets/eventim-com/) |

MCP endpoint for this source: `https://ai.opendata.best/s/eventim-com/mcp` · all sources: `https://ai.opendata.best/mcp` (MCP clients only).

## Overview

You get a file with one row per public event, read from Eventim listings and event pages. You can compare performances for the artist, show or keyword you choose.

You can see event names, descriptions, performers and promoters. Venue names, addresses and map positions show where the shows take place. Dates and the schedule text help you plan. You get photos and event, artist and venue links, plus ticket availability at collection time. Public venue phone numbers and emails can be empty.

Coverage includes Germany (eventim.de), Austria (oeticket.com), Switzerland (ticketcorner.ch) and the Netherlands (eventim.nl).

### What the file contains

- **Shows and performers.** You can compare event names, descriptions, performers and promoters, with photos and links to artists and shows.
- **Dates and ticket availability.** You get start dates, the schedule text as written on the page and whether tickets were listed as available at collection time.
- **Venues and places.** You can see venue names, street addresses, cities and map positions, with links to the venues.
- **Public venue contacts.** You get venue phone numbers and emails when the site shows it, but these can be empty in your file.

### What does Eventim Scraper do?

Eventim Scraper collects public listings from Eventim shops: Germany (`de`), Austria's oeticket (`at`), Switzerland's Ticketcorner (`ch`), the Netherlands (`nl`), TicketOne (`it`) and FNAC Spectacles (`fr`); field availability differs by shop. This is an unofficial Actor, not affiliated with CTS EVENTIM AG.

- **Find events:** search by keyword, category, city or venue.
- **Follow performers:** collect artist, tour and event-series pages; optionally expand a series into dated events.
- **Read selected pages:** provide event IDs, event URLs or list URLs.
- **Browse information:** promotions, categories, help and market/category catalogs.
- **Optional rows:** `includeOffers` and `includeInventory` are off by default. Each offer or inventory listing is a separate row, billed like an event row.

### What data can you extract from Eventim?

Fields depend on the row type and what the page publishes; missing values may be omitted or empty. The examples below illustrate the format, not current ticket availability.

#### Event rows

| Field | Description | Example |
| --- | --- | --- |
| `recordType` | Actor's row classification | `event` |
| `rowType` | Entity represented by this row | `event` |
| `id` | Entity identifier | `21548002` |
| `name` | Event title | `Example concert` |
| `url` | Public source URL | `https://www.eventim.de/event/example-21548002/` |
| `host` | Market key | `de` |
| `startDate` | Published start date/time | `2027-06-12T19:30:00+02:00` |
| `venueName` | Venue name | `Example Hall` |
| `city` | Venue city | `Berlin` |
| `lowPrice` | Lowest published price | `49.90` |
| `priceCurrency` | Currency code | `EUR` |
| `availability` | Published ticket status | `InStock` |
| `offerCount` | Number of known ticket offers | `2` |
| `scrapedAt` | Collection time | `2026-10-24T10:00:00+00:00` |

#### Offer rows

| Field | Description | Example |
| --- | --- | --- |
| `rowType` | One ticket offer | `offer` |
| `offerId` | Offer identifier | `de:21548002:offer:1` |
| `eventId` | Associated event identifier | `21548002` |
| `eventName` | Associated event name | `Example concert` |
| `price` | This offer's price | `49.90` |

#### Listing rows

| Field | Description | Example |
| --- | --- | --- |
| `rowType` | Inventory or separately sold product | `listing` |
| `listingId` | Inventory listing identifier | `de:21548002:inventory:category:1` |
| `listingKind` | Inventory grouping | `seatCategory` |
| `availableSeats` | Available seats in the exposed group | `120` |
| `mappedSeats` | Seats mapped in that group | `200` |

#### Venue rows

| Field | Description | Example |
| --- | --- | --- |
| `venueName` | Venue name | `Example Hall` |
| `venueWebsite` | Venue's own website, when published | `https://example.com` |
| `address` | Structured venue address | `{"locality":"Berlin"}` |

#### Artist rows

| Field | Description | Example |
| --- | --- | --- |
| `artistSlug` | Artist's URL identifier | `remode` |
| `name` | Artist name | `Example artist` |

#### Tour rows

| Field | Description | Example |
| --- | --- | --- |
| `productGroupId` | Related event-group identifier | `864624` |
| `url` | Tour page | `https://www.eventim.de/artist/remode/remode-864624/` |

#### Event-series rows

| Field | Description | Example |
| --- | --- | --- |
| `productGroupId` | Related event-group identifier | `864624` |
| `url` | Series page | `https://www.eventim.de/eventseries/remode-864624/` |

#### Category rows

| Field | Description | Example |
| --- | --- | --- |
| `name` | Navigation category name | `Konzerte` |
| `url` | Category page | `https://www.eventim.de/events/konzerte-1/` |

#### Catalog rows

| Field | Description | Example |
| --- | --- | --- |
| `recordType` | Reference information rather than an event | `catalog` |
| `rowType` | Catalog entity | `catalog` |

#### Help rows

| Field | Description | Example |
| --- | --- | --- |
| `platformContacts` | Platform support contacts, not venue contacts | `[]` |
| `url` | Public help page | `https://www.eventim.de/help/` |

### How to scrape Eventim

1. Open Eventim Scraper in Apify Console.
2. Fill one target field, such as `query`, and select the market with `host`.
3. Set `maxResults` to `3` for a first run.
4. Click **Start** and wait for completion.
5. Download the dataset or read its rows through the API.

Empty input starts an example search for `Konzert` on `de`, limited to 3 rows (normal start and row charges apply). With `mode: "auto"`, filling one target field selects its mode. When combining targets, URL inputs take priority over IDs, then keywords, artist/tour/series, categories, venues and cities; remove unrelated targets to avoid ambiguity.

#### Search

Fill `query`. Common English terms can be localized, such as `concert` to `Konzert` on `de`.

#### Category

Fill `category`, optionally `subcategory`, or copy `categoryPath` from the shop. Use `categoryPaths` for several inputs.

#### City

Use the city slug from its URL, such as `berlin-1`. `cities` and `cityPack` accept batches. City fields are not search filters: combining `query` with them is rejected.

#### Venue

Use `venuePath`, or `venue` with `city`, to identify the venue page.

#### Event

Supply `eventUrls` or numeric `eventIds`. Use the matching `host` for IDs.

#### Artist

Fill `artistSlug` or `artist` with the page's artist identifier.

#### Tour

Fill `tourPath` with the tour's path under the artist page; set `mode: "tour"` explicitly when also supplying an artist.

#### Event series

Fill `eventseriesPath`. Set `expandSeries` to `true` for child events; `maxSeriesEvents` defaults to 20 and `futureOnly` to `true`.

#### Start URLs

Supply public list or detail pages in `startUrls`. Copy URLs from the appropriate shop rather than translating paths.

#### Home

Set `mode: "home"` for promoted artists and series, not a full calendar of dated events.

#### Live categories

Set `mode: "live_categories"` for current navigation links.

#### Help

Set `mode: "help"` for public help information and platform contacts.

#### Categories

Set `mode: "categories"` for reference category information, not event listings.

#### Hosts

Set `mode: "hosts"` for registered shops and market information. Registration is not a guarantee that every page works.

### What you can do with it

- Sort by the start date to put performances in calendar order.
- Filter by city to compare shows at venues in the same place.
- Count shows by performer to compare how often artists appear.

### Why use this Eventim scraper?

- **Pay per delivered row:** failed page reads do not count as rows; the start fee still applies.
- **Useful partial results:** a run that reaches its timeout delivers the rows collected so far and gives you a cursor to continue.
- **Clear input feedback:** inspect `INPUT_REPORT`, `RUN_SUMMARY` and, on failure, `ERROR_SUMMARY`.
- **No invented fields:** missing prices, contacts or dates are not filled with guesses.
- **Several inputs:** batch cities, categories, markets or event URLs.
- **No proxy setup:** you do not need to set up proxies.

## 中文说明

每条是一场公开的 Eventim 演出，提供日程和场馆，方便比较。填写“艺人、演出或关键词”，选择“Eventim 国家站”，还可设置日期和“排序方式”。

你会得到一份文件，每条是一场公开演出，来自 Eventim 列表和演出页面。你可以比较所选艺人、演出或关键词对应的场次。

你可以查看演出名称、介绍、表演者和主办方。场馆名称、地址和地图位置说明演出地点，日期和日程文字方便安排行程。你会得到照片、演出、艺人及场馆链接，以及采集时的有票状态。公开的场馆电话和邮箱可能为空。

覆盖德国（eventim.de）、奥地利（oeticket.com）、瑞士（ticketcorner.ch）和荷兰（eventim.nl）。

- **演出与表演者**：你可以比较演出名称、介绍、表演者和主办方，并查看照片以及艺人和演出链接。
- **日期与有票状态**：你会得到开始日期、页面原样显示的日程文字，以及采集时是否显示有票可售。
- **场馆与地点**：你可以查看场馆名称、街道地址、城市和地图位置，以及场馆链接。
- **场馆公开联系方式**：网站显示时会提供场馆电话号码和邮箱，但这些信息在你的文件中可能为空。

**用法**

- 按开始日期排序，将演出按日历顺序排列。
- 按城市筛选，比较同一地点不同场馆的演出。
- 按表演者统计演出次数，比较艺人出场频率。

**限制**

- 国家站默认为“德国（eventim.de）”；不覆盖 Ticketmaster UK 和其他 Eventim 站点。
- 城市名只作为关键词搜索，不会将结果限定在该城市。
- 不包含观演者和购票者个人数据、艺人私人联系方式、主办方配额和代购票服务。
- 你可以订购 1 至 100,000 之间任意整数条。

## Input parameters

All 48 parameters of the Apify Actor `lentic_clockss/eventim-scraper` (from its input schema).

| Parameter | Title | Type | Default / allowed | What it does |
|---|---|---|---|---|
| `mode` | Collection mode | string | default `"auto"`; one of `auto`, `home`, `live_categories`, `help`, `search`, `category`, `city`, `venue`, `event`, `artist`, `tour`, `eventseries`, `start_urls`, `categories`, `hosts` | Leave on auto to select a mode from the target fields you fill: URLs, event IDs, keyword, artist, tour, series, category, venue, then city. Choose home, live_categories, help, categories or hosts explicitly when no target is needed. |
| `query` | Search query | string | — | Keyword for event search, such as Konzert. Leave other target fields empty when searching by keyword. |
| `startUrls` | Start URLs | array | — | Public Eventim list or detail URLs, such as search, category, city or event pages. Each URL is a separate input with its own maxResults limit. |
| `eventUrls` | Event URLs | array | — | Full public event-page URLs. Use these when you already know which events to collect. |
| `eventIds` | Event IDs | array | — | Numeric event IDs entered as strings. Select the matching market with host. |
| `artist` | Artist | string | — | Artist identifier from the public artist page, used for artist mode. You can also supply it in artistSlug. |
| `artistSlug` | Artist slug | string | — | Artist identifier from the URL, such as herbert-groenemeyer. This selects artist mode automatically. |
| `tourPath` | Tour path | string | — | Tour path copied from the artist page, such as /artist/remode/remode-864624/. Select tour mode explicitly if you also provide an artist. |
| `eventseriesPath` | EventSeries path | string | — | Event-series path, such as /eventseries/remode-864624/. Enable expandSeries to collect dated child events. |
| `category` | Category slug | string | — | Category identifier from a German shop URL, such as konzerte-1. Add subcategory, such as rock-pop-1, to narrow it. |
| `subcategory` | Subcategory slug | string | — | Subcategory identifier, such as rock-pop-1 under konzerte-1. Use with category. |
| `categoryPath` | Category path (free-form) | string | — | Category path copied from the selected shop, such as /events/konzerte-1/rock-pop-1/. This takes precedence over category and subcategory. |
| `categoryPaths` | Multiple category paths | array | — | Several category paths to collect. Each path has its own maxResults limit. |
| `venue` | Venue slug | string | — | Venue identifier, such as uber-arena-berlin-2. Supply city context or use a complete venuePath. |
| `venuePath` | Venue path | string | — | Venue-page path, such as /city/berlin-1/venue/uber-arena-berlin-2/. Use a path copied from the selected shop. |
| `city` | City slug | string | — | City identifier for city mode, such as berlin-1. Venue mode also accepts it as context; other modes reject it. |
| `cities` | Multiple city slugs | array | — | City identifiers for city mode only, such as berlin-1 and hamburg-7; maxResults applies per city. With several hosts, each city tries its hosts in order until its limit is reached. |
| `cityPack` | City pack | string | — | Named city group for city mode: de-top15 or de-capitals. Its cities are combined with cities, and maxResults applies to each city. |
| `cityPath` | City path | string | — | City-page path for city mode. Venue mode can also use it to identify the city; other modes reject it. |
| `maxResults` | Maximum rows per input | integer | default `70`; 1–500 | Most delivered rows per host, city, category path, event ID/URL or start URL; all row types count together, default 70 and larger requests are collected in parts of 70. In city mode, hosts are tried in order for each city until its limit is reached; the maximum run charge and Free-plan limits of 200 rows per run and 10 runs also apply. |
| `includeOffers` | Include ticket offers | boolean | default `false` | Return each public ticket offer as a separate billed row. Off by default; event rows still contain price summaries and offerCount when available. |
| `includeInventory` | Read ticket and seat inventory | boolean | default `false` | Add separately billed rows for public seat-category or standing-area availability, when available. No seats are selected or reserved, individual seats are not listed, and an unavailable snapshot does not mean zero inventory. |
| `host` | Eventim market / host | string | default `"de"`; one of `de`, `at`, `ch`, `nl`, `be`, `dk`, `se`, `no`, `fi`, `pl`, `cz`, `hu`, `ro`, `hr`, `si`, `sk`, `bg`, `ee`, `lt`, `lv`, `es`, `pt`, `it`, `uk`, `co.uk` … | Market key, such as de for Germany, at for oeticket in Austria or ch for Ticketcorner in Switzerland. Other registered shops include it for TicketOne and fr for FNAC Spectacles; coverage varies. |
| `hosts` | Multiple host keys | array | default `[]` | Several market keys, such as de, nl and uk; maxResults applies to each host outside city mode. In city mode the limit applies per city, with hosts tried in order, so later hosts may contribute no rows. |
| `hostPack` | Host pack | string | — | Named market group: dach, benelux, nordics, cee, iberia, ukie, latam or core-verified. Its markets are combined with hosts; a registered market is not a guarantee of current coverage. |
| `localizeQuery` | Localize search query | boolean | default `true` | Localize recognized English search terms for the selected market, such as concert to Konzert on de. This does not translate arbitrary text. |
| `dateFrom` | Date from (YYYY-MM-DD) | string | — | Earliest event date, in YYYY-MM-DD form. Leave empty for no lower date boundary; dates are not filled automatically. |
| `dateTo` | Date to (YYYY-MM-DD) | string | — | Latest event date, in YYYY-MM-DD form. Must not be earlier than dateFrom. |
| `priceMin` | Min price | number | 0–… | Minimum ticket price in the event currency. Events without a usable price cannot satisfy this filter. |
| `priceMax` | Max price | number | 0–… | Maximum ticket price in the event currency. Must not be less than priceMin. |
| `onlyAvailable` | Only available | boolean | default `false` | Keep events marked as available for sale, including limited availability and presales. Unknown availability does not count as available. |
| `isFree` | Free events only | boolean | default `false` | Keep events with a published zero admission price. An unknown price does not count as free. |
| `onlineOnly` | Online events only | boolean | default `false` | Keep events explicitly marked as online or mixed attendance. Not supported for de, at, ch or nl; these markets reject the setting because the required information is unavailable. |
| `sort` | Sort by | string | — | Source ordering: DateAsc, DateDesc, NameAsc, NameDesc, Rating or Recommendation; date and relevance are aliases. Price sorting is not supported. |
| `futureOnly` | Future events only (series) | boolean | default `true` | Keep only future child events when expanding a series. This is not an automatic date filter for every mode. |
| `page` | Start page | integer | default `1`; 1–… | Starting list page, beginning at 1. |
| `maxPages` | Max pages | integer | default `1`; 1–50 | Maximum number of list pages per input URL, from 1 to 50. Collection can stop sooner when no next page or no new rows remain. |
| `expandSeries` | Expand event series | boolean | default `false` | Collect child events from an event-series page. Off by default; child events count toward maxResults. |
| `maxSeriesEvents` | Max series events | integer | default `20`; 1–100 | Maximum child events per series when expandSeries is enabled, from 1 to 100. The delivered-row limit still applies. |
| `enrichDetails` | Enrich event details | boolean | default `true` | Add available event-detail fields, such as venue address, to list rows. Enabled by default; unpublished fields remain empty or omitted. |
| `enrichTopN` | Enrich top N only | integer | 0–… | Limit event-detail expansion to the first N events across the run. Set 0 to disable it; also requires enrichDetails. |
| `enrichVenues` | Enrich venue information | boolean | default `true` | Add available information from linked public venue pages. Venue websites and contacts remain separate from platform support contacts. |
| `acquisitionMode` | Advanced collection option | string | default `"auto"`; one of `auto`, `http`, `browser` | Leave auto for normal runs; other values can restrict the available fields. Category collection and ticket inventory are not supported with http. |
| `affiliate` | Search affiliate param | string | default `"EVE"` | Search affiliate value. Leave the default EVE unless you need a different value supported by the shop. |
| `proxyCountry` | Developer testing country | string | — | Leave empty. Used only by the developer for testing. |
| `fields` | Output fields | array | default `[]` | Optional list of output field names to keep. Leave empty to return all available fields. |
| `workerBaseUrl` | Developer testing URL | string | — | Leave empty. Used only by the developer for testing. |
| `cursor` | Continue from cursor | string | — | Continue a run that stopped at its time limit or was aborted gracefully: paste RUN_SUMMARY.nextCursor from that run and keep the rest of the input the same. A cursor works once and is valid for 6 hours. Usually leave empty. |

### Example input

**Example input**

```json
{
  "mode": "auto",
  "maxResults": 3
}
```

**Example input**

```json
{
  "query": "Konzert",
  "host": "de",
  "maxResults": 3
}
```

**Example input**

```json
{
  "category": "konzerte-1",
  "subcategory": "rock-pop-1",
  "maxResults": 3
}
```

## Output fields

| Field | Type | Title | Description |
|---|---|---|---|
| `recordType` | string |  |  |
| `type` | string \| null |  |  |
| `rowType` | string \| null |  | Entity represented by this row, such as event, offer or listing. Each row is billed separately. |
| `id` | string \| null |  |  |
| `name` | string \| null |  |  |
| `url` | string \| null |  |  |
| `listUrl` | string \| null |  |  |
| `startDate` | string \| null |  |  |
| `endDate` | string \| null |  |  |
| `venueName` | string \| null |  |  |
| `city` | string \| null |  |  |
| `host` | string \| null |  |  |
| `hostName` | string \| null |  |  |
| `lowPrice` | string \| number \| null |  |  |
| `highPrice` | string \| number \| null |  |  |
| `price` | string \| number \| null |  |  |
| `priceText` | string \| null |  |  |
| `priceCurrency` | string \| null |  |  |
| `availability` | string \| null |  |  |
| `offerCount` | integer \| null |  |  |
| `inventoryCategoryCount` | integer \| null |  |  |
| `inventoryGeneralAdmissionCount` | integer \| null |  |  |
| `performerName` | string \| null |  |  |
| `artistSlug` | string \| null |  |  |
| `ticketTiers` | array \| null |  |  |
| `eventId` | string \| null |  |  |
| `eventName` | string \| null |  |  |
| `eventUrl` | string \| null |  |  |
| `offerId` | string \| null |  |  |
| `listingId` | string \| null |  |  |
| `listingKind` | string \| null |  |  |
| `categoryId` | string \| null |  |  |
| `ticketTypeId` | string \| null |  |  |
| `priceId` | string \| null |  |  |
| `available` | integer \| null |  |  |
| `availableSeats` | integer \| null |  |  |
| `mappedSeats` | integer \| null |  |  |
| `productId` | string \| null |  | Native product identity; linked extras may differ from the event URL. |
| `linkedEventId` | string \| null |  | Event addressed by the source link, not necessarily the sold product. |
| `productGroupId` | string \| null |  |  |
| `inventory` | object \| null |  | Inventory information, when available. Published rows use summary counts and separate listing rows rather than an embedded inventory list; unavailable does not mean zero seats. |
| `detailStatus` | string \| null |  |  |
| `venueEnriched` | boolean |  |  |
| `venueWebsite` | string \| null |  |  |
| `platformContacts` | array |  | Public platform help contacts. These are not venue contacts. |
| `scrapedAt` | string |  |  |
| `phones` | array |  | Public venue or box-office phone numbers, when present. Platform support numbers are excluded. |
| `emails` | array |  | Public venue email addresses, when present. Platform support addresses are excluded. |
| `address` | object |  | Structured venue address, when available from event or venue details. The building number remains in street; unit is not filled separately. |
| `geo` | object |  |  |
| `person` | object |  |  |
| `org` | object |  |  |
| `web` | object |  |  |
| `leadSource` | string \| null |  |  |
| `leadReveal` | string \| null |  |  |
| `leadAbsences` | object |  |  |

## Sample preview

All 3 rows of the free sample, one column per line; personal contact columns removed and emails masked. [Full sample CSV](https://shop.opendata.best/samples/eventim-events.csv)

| Column | Row 1 | Row 2 | Row 3 |
|---|---|---|---|
| `type` | event | event | event |
| `host` | de | de | de |
| `id` | 21153345 | 21517844 | 22259255 |
| `productId` | 21153345 | 21517844 | 22259255 |
| `linkedEventId` | 21153345 | 21517844 | 22259255 |
| `sourceProductType` | LiveEntertainment | LiveEntertainment | LiveEntertainment |
| `productGroupId` | 3815670 | 3657442 | 4244222 |
| `name` | Bülent Ceylan - Diktatürk | Lisa Eckhart - Ich war mal wer - Zusatzshow | EMMVEE - Ich bitte um Verzeihung |
| `url` | https://www.eventim.de/event/buelent-ceylan-diktatuerk-konzert-und-kongresszent… | https://www.eventim.de/event/lisa-eckhart-ich-war-mal-wer-konzert-und-kongressz… | https://www.eventim.de/event/emmvee-ich-bitte-um-verzeihung-konzert-und-kongres… |
| `listUrl` | https://www.eventim.de/event/buelent-ceylan-diktatuerk-konzert-und-kongresszent… | https://www.eventim.de/event/lisa-eckhart-ich-war-mal-wer-konzert-und-kongressz… | https://www.eventim.de/event/emmvee-ich-bitte-um-verzeihung-konzert-und-kongres… |
| `description` | Bülent hat die Nase voll. Überall Diktatoren! Egal ob Politik, Mode, Beziehung … | Lisa Eckhart live mit ihrem neuen Programm "Ich war mal wer"! | EMMVEE geht mit seinem neuen Programm "Ich bitte um Verzeihung" ab Dezember 202… |
| `image` | https://www.eventim.de/obj/media/DE-eventim/teaser/222x222/2025/buelent-ceylan-… | https://www.eventim.de/obj/media/DE-eventim/teaser/222x222/2025/lisa-eckhart-ti… | https://www.eventim.de/obj/media/DE-eventim/teaser/222x222/2026/emmvee-ich-bitt… |
| `startDate` | 2027-01-16T19:00:00.000+01:00 | 2027-02-19T20:00:00.000+01:00 | 2027-04-22T19:30:00.000+02:00 |
| `venueName` | Konzert- und Kongresszentrum Harmonie | Konzert- und Kongresszentrum Harmonie | Konzert- und Kongresszentrum Harmonie |
| `city` | Heilbronn | Heilbronn | Heilbronn |
| `addressLocality` | Heilbronn | Heilbronn | Heilbronn |
| `postalCode` | 74072 | 74072 | 74072 |
| `geoLat` | 49.140299976063574 | 49.140299976063574 | 49.140299976063574 |
| `geoLng` | 9.21999999805898 | 9.21999999805898 | 9.21999999805898 |
| `sourceStatus` | Available | Available | Available |
| `inStock` | true | true | true |
| `promoter` | {"id":"32214","name":"S-PROMOTION Event GmbH"} | {"id":"871","name":"Roth & Friends Inh. Andreas Roth"} | {"id":"425374","name":"Meyer-Konzerte GmbH & Co. KG"} |
| `performers` | [{"name":"Bülent Ceylan"}] | [{"name":"Lisa Eckhart"}] | [{"name":"EMMVEE"}] |
| `categories` | [{"name":"Humor"},{"name":"Comedy","parentCategory":{"name":"Humor"}},{"name":"… | [{"name":"VIP & Extras"},{"name":"VIP & Specials","parentCategory":{"name":"VIP… | [{"name":"VIP & Extras"},{"name":"VIP & Specials","parentCategory":{"name":"VIP… |
| `ticketTags` | ["TICKETDIRECT","FANTICKET"] | ["TICKETDIRECT","FANTICKET"] | ["TICKETDIRECT","FANTICKET"] |
| `source` | json-ld-event | json-ld-event | json-ld-event |
| `dataChannel` | json-ld | json-ld | json-ld |
| `hostName` | www.eventim.de | www.eventim.de | www.eventim.de |
| `endDate` | 2027-01-16T19:00:00.000+01:00 | 2027-02-19T20:00:00.000+01:00 | 2027-04-22T19:30:00.000+02:00 |
| `eventStatus` | https://schema.org/EventScheduled | https://schema.org/EventScheduled | https://schema.org/EventScheduled |
| `venueUrl` | https://www.eventim.de/city/heilbronn-63/venue/konzert-und-kongresszentrum-harm… | https://www.eventim.de/city/heilbronn-63/venue/konzert-und-kongresszentrum-harm… | https://www.eventim.de/city/heilbronn-63/venue/konzert-und-kongresszentrum-harm… |
| `streetAddress` | Allee 28 | Allee 28 | Allee 28 |
| `addressCountry` | DE | DE | DE |
| `performerName` | Bülent Ceylan | Lisa Eckhart | EMMVEE |
| `artistUrl` | https://www.eventim.de/artist/buelent-ceylan/ | https://www.eventim.de/artist/lisa-eckhart/ | https://www.eventim.de/artist/emmvee/ |
| `artistSlug` | buelent-ceylan | lisa-eckhart | emmvee |
| `dateText` | Samstag, 16.01.2027 \| 19:00 | Freitag, 19.02.2027 \| 20:00 | Donnerstag, 22.04.2027 \| 19:30 |
| `hasSeatmap` | true | true | true |
| `hasBestSeat` | true | true | true |
| `detailEnriched` | true | true | true |
| `detailStatus` | ok | ok | ok |
| `addressRegion` |  |  |  |
| `venueId` | 8125 | 8125 | 8125 |
| `venueEnriched` | true | true | true |
| `address` | {"street":"Allee 28","unit":null,"locality":"Heilbronn","region":null,"postalCo… | {"street":"Allee 28","unit":null,"locality":"Heilbronn","region":null,"postalCo… | {"street":"Allee 28","unit":null,"locality":"Heilbronn","region":null,"postalCo… |
| `geo` | {"lat":49.140299976063574,"lng":9.21999999805898} | {"lat":49.140299976063574,"lng":9.21999999805898} | {"lat":49.140299976063574,"lng":9.21999999805898} |
| `org` | {"name":"Konzert- und Kongresszentrum Harmonie","id":"8125"} | {"name":"Konzert- und Kongresszentrum Harmonie","id":"8125"} | {"name":"Konzert- und Kongresszentrum Harmonie","id":"8125"} |
| `web` | {"website":null,"socials":[]} | {"website":null,"socials":[]} | {"website":null,"socials":[]} |
| `leadSource` | entity | entity | entity |
| `leadReveal` | visible | visible | visible |
| `leadAbsences` | {"phones":{"reason":"not_verified","surface":"no venue phone read from the row'… | {"phones":{"reason":"not_verified","surface":"no venue phone read from the row'… | {"phones":{"reason":"not_verified","surface":"no venue phone read from the row'… |

Venue phone numbers and emails can be empty; dates and ticket availability reflect the time of collection.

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
Use the OpenData MCP server to collect Eventim European Events data. Request: Artist, show or keyword: concert; Eventim country site: Germany (eventim.de). Return up to 20 rows (one row per entity) as a table with these columns: type, host, id, productId, linkedEventId, sourceProductType, productGroupId, name, url, listUrl. Tell me how many rows were delivered and what they cost before showing them.
```

**Prompt to analyse the CSV**

```text
I attached a CSV export of Eventim European Events (51 columns, one row per entity). Sort by the start date to put performances in calendar order. Filter by city to compare shows at venues in the same place. Count shows by performer to compare how often artists appear. Use only the values in the file and point out empty columns instead of guessing. Note: Venue phone numbers and emails can be empty; dates and ticket availability reflect the time of collection.
```

## n8n, Clay and Make

All three run `lentic_clockss/eventim-scraper` with your Apify token; cap spending with `maxTotalChargeUsd`.

**Apify API**

```bash
curl -X POST "https://api.apify.com/v2/acts/lentic_clockss~eventim-scraper/run-sync-get-dataset-items?maxTotalChargeUsd=1" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"mode": "auto", "maxResults": 3}'
```

**n8n**: Apify node ([integration docs](https://docs.apify.com/platform/integrations/n8n)) → *Run an Actor and get dataset* → Actor `lentic_clockss/eventim-scraper` → paste the example input. Or the [n8n-nodes-opendata-actors](https://github.com/kaneliu120/n8n-nodes-opendata-actors) community node with *Max Total Charge (USD)* (`maxTotalChargeUsd`, default $1).

**Clay**: *Run Apify Actor* ([Clay × Apify](https://www.clay.com/integrations/data-provider/apify)); replace the `{{…}}` placeholder with a column reference.

```json
{
  "actorId": "lentic_clockss/eventim-scraper",
  "input": {
    "mode": "auto",
    "maxResults": 3,
    "query": "{{Search query}}"
  }
}
```

**Make**: Apify *Run an Actor* ([integration docs](https://docs.apify.com/platform/integrations/make)) with *Run synchronously* → *Get Dataset Items* (`defaultDatasetId`) → Google Sheets / CRM.

## Pricing, billing and limits

- One delivered row = one billable unit on every channel. A confirmed empty result, an input error, a source failure or a timeout creates no billable rows.
- OpenData Shop: first 1,000 rows $5.00 per 1,000, additional rows $3.00 per 1,000, $1.00 minimum. Missing rows are credited to your account balance automatically ([refund policy](https://shop.opendata.best/pages/refund)).
- Apify: $0.003 per delivered row (Free plan) plus a $0.005 start event per GB of memory.
- MCP gateway: $0.005 per delivered row (prepaid OpenData balance).

### How much does it cost to scrape Eventim?

Pay-per-event pricing includes a **$0.005 start event** and a charge per delivered row. The start event is billed per GB of memory (minimum one); the default 512 MB run incurs one.

| Apify plan | Price per row | Price per 1,000 rows |
| --- | --- | --- |
| Free | $0.003 | $3.00 |
| Starter | $0.0027 | $2.70 |
| Scale | $0.0024 | $2.40 |
| Business | $0.0021 | $2.10 |

Platinum and Diamond have the same row price as Business.

`maxResults` applies per input: host, city, category path, event ID/URL or start URL. Default 70; larger requests collect in parts of 70 up to the input maximum of 500. Event, offer and inventory rows count together: one event plus two offers uses three rows.

In city mode with several hosts, each city's hosts are tried **in order** until its limit is reached; later hosts may contribute nothing. Packs count their individual cities or hosts.

Free-plan runs stop at 200 rows (developer limit: 10 runs). The run also stops at **Maximum cost per run** (`maxTotalChargeUsd` in the API).

Example: two cities × three delivered rows = six rows; on the Free plan `6 × $0.003 + $0.005 = $0.023` at default memory.

- The Apify Free plan includes **$5.00** in monthly usage credit (about **1,666 rows** at `$0.003` per row across Free-plan runs capped at 200 rows per run).

### Limitations

- Germany is the default country site; Ticketmaster UK and other Eventim portals are not covered.
- A city name searches that word rather than filtering results to that city.
- Attendee and buyer personal data, artist private contacts, promoter quotas and ticket purchasing are excluded.
- You can order any whole number of rows from 1 to 100,000.

- Registered markets are not all verified, and search coverage does not guarantee inventory coverage. Retired Serbia and Australia shops are rejected.
- `onlineOnly` is rejected for `de`, `at`, `ch` and `nl`; elsewhere it requires explicit attendance data.
- Filtering can exclude rows with insufficient date, price or availability information. Price sorting is not supported.
- Page limits and repeated-page detection can end collection before the requested row count.
- Parking and upgrades can be listing rows rather than events. Checkout, ticket purchases and private account data are excluded.
- A plain (not graceful) abort stops the run immediately and delivers nothing.

## FAQ

**What information is in the Eventim events file?**

Each row describes one public event, with the show, performers, venue and city. You can compare dates and read the schedule as the page writes it. Ticket availability reflects collection time. You get photos and event, artist and venue links. Public venue phone numbers and emails can be empty. The sample on this page shows the exact column names.

**How do I search Eventim by artist or country?**

Enter a keyword such as an artist name, a show or a word like concert, and pick the country site: Germany (eventim.de), Austria (oeticket.com), Switzerland (ticketcorner.ch) or Netherlands (eventim.nl). If you like, add a From date and To date and choose the Order. A city name is searched as a word, not used as a city filter.

**Which countries does the Eventim file cover?**

It covers the public Eventim sites of Germany, Austria, Switzerland and the Netherlands. Buyer personal data, artist private contacts, promoter quotas and ticket purchasing are excluded. You can order any whole number of rows from 1 to 100,000.

**Can I get a German tour schedule for one artist from Eventim?**

Yes. Order the artist's name for the German site. Each row gives one show with its venue, city and schedule, so you can lay out the tour city by city. Artist links take you back to Eventim, and you can group rows for the same artist to compare dates.

**How long does an Eventim events file take?**

Listings are collected from Eventim after you pay. Most orders arrive within 24–48 hours of payment, and delivery is guaranteed within 72 hours. Dates and venues are those listed at that moment and can change later. If fewer events match than you paid for, the amount for the missing rows is credited to your account balance automatically.

**Is it legal to scrape Eventim?**

The Actor collects public data. You are responsible for checking Eventim's terms and data-protection law; processing personal data needs a lawful basis.

**Why did my run end as ABORTED?**

Runs no longer pause as ABORTED when the timeout is too short; they end SUCCEEDED with partial results, as described above. ABORTED means the run was aborted. Use Abort gracefully to keep the rows collected so far and get a cursor.

**How many results can I get?**

Request 1–500 rows per input. Page limits, available matches, the run's maximum cost and free-plan restrictions can reduce delivery; a limit is not a promise of matches.

**Why are some fields empty?**

Not every page publishes dates, venue contacts or availability. Detail expansion adds fields but cannot supply unpublished information; venue contacts exclude platform support contacts.

**Why do `leadAbsences` reasons look different from earlier runs?**

leadAbsences explains why a contact or address field is empty. Since November 2026 every value is an object whose reason is not_verified , with an English surface note; earlier runs used Chinese reasons, and runs from 11–13 November returned plain strings. If you filter on the old values, switch: Earlier value (JSON-escaped) Fields New value {"reason":"\u672c\u7ad9\u65e0","surface":" "} phones , emails , address.street , address.unit , person , geo , web.website , web.socials {"reason":"not_verified","surface":" "} ; the note is reworded "\u672c\u7ad9\u65e0\uff1a " (a string) The same fields The same object {"reason":"\u672a\u9a8c\u8bc1","surface":" "} phones , emails , address.street {"reason":"not_verified","surface":" "} ; the note is unchanged not_verified means the value was not read for this row; it does not show that the venue has none. When event details were not fetched, phones and emails give the detail status as surface ( failed , blocked , budget_exhausted ) or report only list data. These fields no longer add not_present to quality.missingFields .

**Can I filter keyword searches by city?**

Not with the city input fields. Use city mode for city pages; use a keyword alone for search. In venue mode, city and cityPath can provide venue context.

**Does inventory mean I can buy those seats?**

No. Inventory is a snapshot of exposed ticket groups, not all sales channels. No seats are selected or reserved, and individual seats are not enumerated. Unavailable inventory does not mean zero seats.

## Related events & tickets sources

- [AXS Event Data | Venues, On-Sale Dates & Ticket Status](axs-com.md)
- [Eventbrite Public Events | Dates, Locations & Organizers](eventbrite-com.md)
- [Polymarket Prediction Events | Odds, Volume & Status](polymarket-com.md)
- [SeatGeek Events | Ticket Prices, Deal Scores & Venues](seatgeek-com.md)
- [StubHub Resale Events | Ticket Prices, Venues & Dates](stubhub-com.md)
- [Ticketmaster Events | Dates, Venues & Sale Status](ticketmaster-com.md)

_Generated 2026-11-30 from the live shop catalog, the Actor schemas and README, and the channel configs. Every link returned HTTP 200 when generated._
