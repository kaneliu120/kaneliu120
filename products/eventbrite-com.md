# Eventbrite Public Events | Dates, Locations & Organizers

**Eventbrite 公开活动｜日期、地点与主办方**

Events & tickets / 演出票务 · Source: eventbrite.com · Full web page: [https://kaneliu120.github.io/datasets/eventbrite-com/](https://kaneliu120.github.io/datasets/eventbrite-com/)

A spreadsheet of public Eventbrite events for a city or topic, with dates, locations and links. You can group events by organizer and see which recur, covering in-person events and online webinars.

| | |
|---|---|
| Coverage | Public Eventbrite events, ticket availability, venues, categories and organizer profiles by city or keyword, one row per entity. |
| Collection modes | Auto (infer from the fields you fill) (`auto`), Discover (city event list) (`discover`), Category (city + category) (`category`), Search (keyword) (`search`), Event (event IDs or URLs) (`event`), Organizer (organizer IDs or URLs) (`organizer`), Categories (category catalog) (`categories`), Geos (city / country pack) (`geos`) |
| Row contract | 1 row = 1 entity. Each row is one public Eventbrite event, with dates and details to help you plan. |
| Output fields | 31 documented; free sample has 71 columns, collected 2026-11-27 |
| Order size | 1–100,000 rows per shop order (default 200) |

## Where to get it

| Channel | Link |
|---|---|
| OpenData Shop | [Order as CSV or Excel (English product page)](https://shop.opendata.best/products/eventbrite-events) |
| OpenData Shop | [中文商品页](https://shop.opendata.best/products/eventbrite-events?lang=zh) |
| Free sample | [Online sample preview](https://shop.opendata.best/samples/eventbrite-events) |
| Free sample | [Download the sample CSV (no login)](https://shop.opendata.best/samples/eventbrite-events.csv) |
| Claude | [Connect Claude to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-claude) |
| Gemini | [Connect Gemini CLI to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-gemini) |
| MCP gateway | [OpenAPI description of this source's MCP tool](https://ai.opendata.best/s/eventbrite-com/openapi.json) |
| Apify Store | [Apify Actor eventbrite-scraper](https://apify.com/lentic_clockss/eventbrite-scraper) |
| RapidAPI | [RapidAPI listing (Travel and Events Data team)](https://rapidapi.com/opendata-best-travel-and-events-data/api/eventbrite-events-organizers-and-tickets-data) |
| n8n | [n8n-nodes-opendata-actors (OpenData Catalog node, source eventbrite-com)](https://www.npmjs.com/package/n8n-nodes-opendata-actors) |
| Wiki | [Encyclopedia article for this Actor / Worker](https://kaneliu120.github.io/wiki/actors/eventbrite-com/) |
| Wiki | [Directory of all public Apify Actors and Workers](https://kaneliu120.github.io/wiki/apify-actors/) |
| Hugging Face | [Sample CSV on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/samples/eventbrite-events.csv) |
| Hugging Face | [Product documentation on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/products/eventbrite-com.md) |
| Web page | [https://kaneliu120.github.io/datasets/eventbrite-com/](https://kaneliu120.github.io/datasets/eventbrite-com/) |

MCP endpoint for this source: `https://ai.opendata.best/s/eventbrite-com/mcp` · all sources: `https://ai.opendata.best/mcp` (MCP clients only).

## Overview

You get a file with one row per event, read from public Eventbrite discovery and event pages. You can compare events in a city or find online events.

You can read event names and descriptions, see photos and follow event links. Dates, times and venue addresses help you plan. Ticket details show availability and currency. Organizer names, account numbers and public links help you group events by host. The file also marks recurring events. Public phone numbers and emails can be empty.

The file covers public Eventbrite events worldwide, both in-person events and online events.

### What the file contains

- **About the event.** You can read event names, descriptions and topics, see photos and follow links to the event pages.
- **Dates and places.** You can compare start and end times, venue addresses and whether events are online or part of a recurring series.
- **Tickets and availability.** You can see ticket availability, the currency and whether an event is free or paid.
- **Organizers and public contacts.** You get organizer names, account numbers and public links, with phone numbers and emails only when the site shows it; these can be empty.

### What does Eventbrite Scraper do?

Eventbrite Scraper collects public listings and profiles for event calendars, venue research and organizer lists. It is unofficial and is not affiliated with Eventbrite. It does not buy tickets or access private attendee information.

- **Seven modes:** `discover`, `category`, `search`, `event`, `organizer`, `categories` and `geos`.
- **Markets:** 29 configured domain options, including `com`, `co.uk`, `com.au`, `ca`, `de`, `fr`, `es` and `com.br`. Use `host` to choose the country site.
- **Rows:** events, organizers, geographic entries and a category catalog. Each row has `rowType` and a string `id`.
- **Optional rows:** `includeOrganizerEvents` adds upcoming events; `expandSeries` adds dated occurrences. Both are off by default. Each added row is billed at the same rate and counts toward the input's row limit.

### What data can you extract from Eventbrite?

Fields depend on the mode and what Eventbrite publishes. All rows include `rowType`, `id` and `scrapedAt`; optional fields may be absent or empty.

#### Event rows

| Field | Description | Example |
| --- | --- | --- |
| `rowType` | Kind of row | `event` |
| `id` | Event identifier | `1234567890` |
| `name` | Event title | `Example Community Workshop` |
| `url` | Event page | `https://www.eventbrite.com/e/example-1234567890` |
| `startDate` | Start date or date/time object | `2026-12-12T18:00:00Z` |
| `endDate` | End date or date/time object | `2026-12-12T20:00:00Z` |
| `timezone` | Event timezone, when supplied | `America/Los_Angeles` |
| `venue` | Venue name and address details | `{"name":"Example Venue"}` |
| `ticketAvailability` | Published prices and availability | `{"isFree":true,"isSoldOut":false}` |
| `organizer` | Organizer details | `{"name":"Example Organizer"}` |
| `seriesId` | Parent recurring-series identifier | `1234567890` |
| `tags` | Category, subcategory and format information | Category tags |
| `address` | Structured venue address | `{"locality":"San Francisco"}` |
| `geo` | Coordinates, when available | `{"lat":37.77,"lng":-122.42}` |
| `geoSlug` | Original city or country identifier | `ca--san-francisco` |
| `phones` | Public organizer phone numbers, if found | `[]` |
| `emails` | Empty; organizer contact forms are not submitted | `[]` |
| `web` | Public website and social links | `{"website":"https://example.com","socials":[]}` |
| `leadAbsences` | Reasons contact or address details are missing | Missing-contact explanations |
| `scrapedAt` | Collection timestamp | `2026-10-24T10:00:00+00:00` |

#### Organizer rows

These use `rowType: "organizer"` and the same identity fields.

| Field | Description | Example |
| --- | --- | --- |
| `bio` | Public organizer biography | `Community events and workshops` |
| `metrics` | Published profile metrics | Profile statistics |
| `socials` | Public social links | `[]` |
| `upcomingEventsCount` | Available upcoming-event count | `8` |
| `upcomingEventIds` | Up to 50 upcoming event identifiers | `["1234567890"]` |

#### Geographic rows

These use `rowType: "geo"`; geographic entries are not events.

| Field | Description | Example |
| --- | --- | --- |
| `geoSlug` | City, country or online listing identifier | `online` |
| `host` | Eventbrite domain | `www.eventbrite.com` |
| `url` | Listing page for this place | `https://www.eventbrite.com/d/online/events/` |

#### Catalog rows

The `categories` mode returns a catalog row, not one row per event or category.

| Field | Description | Example |
| --- | --- | --- |
| `categories` | Category identifiers | `["music","business"]` |
| `categoryTree` | Categories with subcategories | Music and jazz |
| `hosts` | Configured country-site options | Country domains |

### How to scrape Eventbrite

1. Open Eventbrite Scraper in Apify Console.
2. Leave `mode` on `auto` and fill one target field, such as `geo` or `eventUrls`.
3. Set `maxResults` to `5` for a small first run.
4. Click **Start** and wait for the run to finish.
5. Open the dataset to view or download rows.

Empty input starts a San Francisco example run capped at 3 billable rows. Filling a target selects the matching mode automatically. An explicit `discover` or `search` without a place uses San Francisco with your row limit.

#### Discover

Fill `geo`, or `geos` for several cities; use a date facet such as `events--this-weekend` for a local feed.

#### Category

Supply a city and `category`, optionally `subcategory`, such as music and jazz. A category alone starts the sample-city example, not a worldwide search.

#### Search

Enter `query`; add a city or `geo: "online"` for online events. Price and attendance filters narrow results.

#### Event

Supply `eventIds` or `eventUrls` for specific events. Turn on `expandSeries` to also collect available occurrences within your row limit.

#### Organizer

Supply `organizerIds` or `organizerUrls`. Enable `includeOrganizerEvents` to receive event rows alongside the organizer profile.

#### Categories

Choose `mode: "categories"` explicitly. No target is required; the result describes the category catalog.

#### Geos

Choose `mode: "geos"` explicitly to list geographic entries for the selected country site; use returned `geoSlug` values in a later discovery run.

### What you can do with it

- Sort by the start date to put upcoming events in calendar order.
- Count events by organizer account number to find hosts with several events.
- Filter by recurring events to compare them with one-time events.

### Why use this Eventbrite scraper?

- **Pay per delivered row:** unsuccessful page requests are not result rows.
- **Several inputs:** collect multiple cities, event IDs or organizer profiles together.
- **Optional detail:** keep the default ticket and venue enrichment, or request additional profile information.
- **Missing data stays missing:** the Actor does not invent contact details.
- **No proxy setup:** you do not need to set up proxies or provide Eventbrite cookies.
- **Keep delivered rows:** a run that reaches its timeout delivers the rows collected so far and gives you a cursor to continue.

## 中文说明

每条是一场 Eventbrite 公开活动，含日期和详情，便于安排行程。填写“城市或 Eventbrite 地点”，可添加“关键词”，并选择“免费或付费”和日期范围。

你会得到一份文件，每条对应一场活动，来自 Eventbrite 公开的活动发现页和活动页面。你可以比较同一城市的活动，或寻找线上活动。

你可以阅读活动名称和介绍、查看照片并打开活动链接。日期、时间和场地地址便于安排行程，票务详情显示余票情况和币种。主办方名称、账户编号和公开链接便于按主办方分组，文件也会标记定期举办的活动。公开电话和邮箱可能为空。

文件覆盖全球 Eventbrite 公开活动，包括线下和线上活动。

- **活动介绍**：你可以阅读活动名称、介绍和主题，查看照片，并通过链接打开活动页面。
- **日期与地点**：你可以比较开始及结束时间、场地地址，以及活动是否在线上或属于定期举办的系列。
- **票务与余票**：你可以查看余票情况、币种，以及活动是免费还是付费。
- **主办方与公开联系方式**：你会得到主办方名称、账户编号和公开链接；电话和邮箱仅在网站展示时提供，也可能为空。

**用法**

- 按开始日期排序，将即将举办的活动按日历顺序排列。
- 按主办方账户编号统计活动数，找到举办多场活动的主办方。
- 筛选定期举办的活动，与一次性活动比较。

**限制**

- 覆盖全球 Eventbrite 公开活动，日程和票务详情反映采集时的情况。
- 不含参与者名单、参与者邮箱、票券条码和主办方私人电话，也不代你报名。
- 每个订单可选 1 至 100,000 条；不含采集后才发布的活动。

## Input parameters

All 35 parameters of the Apify Actor `lentic_clockss/eventbrite-scraper` (from its input schema).

| Parameter | Title | Type | Default / allowed | What it does |
|---|---|---|---|---|
| `mode` | Collection mode | string | default `"auto"`; one of `auto`, `discover`, `category`, `search`, `event`, `organizer`, `categories`, `geos` | Leave on Auto to choose a mode from your target fields. Categories and Geos need no target; a selected mode may fall back when its required targets are missing. |
| `startUrls` | Start URLs | array | — | Eventbrite event (/e/), organizer (/o/), or listing (/d/ or /b/) links. With Auto and only start URLs, all event links select Event, all organizer links select Organizer, and other links select Discover. |
| `eventUrls` | Event URLs | array | — | Eventbrite event links ending in an event number, from any supported country site. |
| `eventIds` | Event IDs | array | — | Numeric Eventbrite event identifiers for Event mode. |
| `organizerUrls` | Organizer URLs | array | — | Eventbrite organizer profile links containing /o/ and the organizer number. |
| `organizerIds` | Organizer IDs | array | — | Numeric organizer identifiers for Organizer mode. |
| `query` | Search query | string | — | Words to search for, optionally combined with a city and filters. |
| `geo` | City or geographic identifier | string | — | Use a city identifier such as ca--san-francisco, online, or a country identifier. Discover and Search without a place use San Francisco. |
| `geos` | Multiple places | array | — | Places for Discover, Category or Search, such as ny--new-york, wa--seattle or online. Each place has its own maxResults allowance within the run limits. |
| `category` | Category | string | one of `music`, `business`, `food-and-drink`, `health`, `arts`, `community`, `sports-and-fitness`, `film-and-media`, `science-and-tech`, `holiday`, `fashion`, `home-and-lifestyle`, `hobbies`, `school-activities`, `government`, `spirituality`, `charity-and-causes`, `family-and-education`, `travel-and-outdoor`, `auto-boat-and-air`, `other`, `politics`, `tech`, `nightlife` | Category identifier, such as music, business or food-and-drink. Use subcategory for a narrower category, such as jazz. |
| `maxResults` | Maximum rows per input | integer | default `70`; 1–500 | Most rows for each place, event ID/link, organizer ID/link or start URL; default 70, with all row types counted together. The maximum charge limits the whole run; Free Apify-plan users are limited to 200 rows per run and 10 runs of this Actor. |
| `host` | Eventbrite country site | string | default `"com"`; one of `com`, `co.uk`, `com.au`, `ca`, `de`, `es`, `fr`, `it`, `nl`, `ie`, `com.br`, `com.mx`, `com.ar`, `cl`, `co`, `com.pe`, `sg`, `hk`, `co.nz`, `in`, `com.ng`, `ae`, `at`, `be`, `ch` … | Choose the country-domain suffix, such as com for eventbrite.com or co.uk for eventbrite.co.uk. |
| `subcategory` | Subcategory | string | — | Optional category subdivision, such as jazz under music or wine under food-and-drink. |
| `facet` | Date or listing filter | string | default `"events"`; one of `events`, `all-events`, `events--today`, `events--tomorrow`, `events--this-weekend`, `events--this-week`, `events--next-week`, `events--this-month`, `events--next-month`, `free--events`, `online--events`, `price-free`, `price-paid` | Choose a date or listing filter, such as events--this-weekend. Combine it with category, price and attendance options where applicable. |
| `price` | Price filter | string | default `"any"`; one of `any`, `free`, `paid` | Choose any, free or paid events. |
| `eventFormat` | Attendance format | string | default `"any"`; one of `any`, `online`, `offline` | Choose any, online or in-person events. Use geo=online to search online listings. |
| `neighborhood` | Neighborhood | string | — | Area identifier within a city, such as brooklyn. Use all or pack to expand the available neighborhood list for supported cities. |
| `expandNeighborhoods` | Include available neighborhoods | boolean | default `false` | Include available neighborhood listings for the chosen city within its row limit. Not every city has a neighborhood list. |
| `startDate` | Start date | string | — | Optional lower date bound in YYYY-MM-DD form. Leave empty for all upcoming dates. |
| `endDate` | End date | string | — | Optional upper date bound in YYYY-MM-DD form; use today or later. Leave empty for all upcoming dates. |
| `page` | First page | integer | default `1`; 1–1000 | Listing page to start from; numbering starts at 1. |
| `maxPages` | Maximum pages | integer | default `1`; 1–50 | Number of listing pages to consider, subject to the row limit and available results. |
| `maxGeos` | Maximum geographic entries | integer | default `200`; 1–5000 | Maximum geographic entries requested in Geos mode. The row limit and available entries may reduce the result count. |
| `enrichDetails` | Additional event-page details | boolean | default `false` | Add available event-page details to listing rows. This can make collection take longer. |
| `enrichDestination` | Ticket, venue and organizer details | boolean | default `true` | Add available ticket prices, venue information, organizer details and tags. Also enables the additional details selected by enrichV3 and enrichOrganizer. |
| `enrichV3` | Additional event details | boolean | default `true` | Add available ticket options, venue and organizer details to event rows. Requires enrichDestination. |
| `enrichOrganizer` | Additional organizer details | boolean | default `true` | Add available organizer website, social links, follower counts and public profile details. Requires enrichDestination. |
| `enrichBffDetail` | Extra event profile details | boolean | default `false` | Add available organizer verification, gallery, discount and event-information fields. Optional details vary by event and can increase collection time. |
| `expandSeries` | Include series occurrences | boolean | default `false` | Add available dated occurrences as separate billed event rows. Parent events and occurrences share the input row limit. |
| `maxSeriesEvents` | Maximum occurrences per series | integer | default `20`; 1–200 | Most occurrences to request for one recurring series when expandSeries is enabled, within the input row limit. |
| `includeOrganizerEvents` | Include upcoming organizer events | boolean | default `false` | Add upcoming events as separate billed rows in Organizer mode. The organizer and its events share the input row limit. |
| `scrapeSitemapGeos` | Look up geographic directory | boolean | default `true` | Include places from the public geographic directory in Geos mode, alongside known place identifiers. |
| `fields` | Preferred output fields | array | default `[]` | Select top-level output fields; identity fields are retained. Additional details may add fields after this selection. |
| `workerBaseUrl` | Developer testing URL | string | — | Leave empty. Used only by the developer for testing. |
| `cursor` | Continue from cursor | string | — | Continue a run that stopped at its time limit or was aborted gracefully: paste RUN_SUMMARY.nextCursor from that run and keep the rest of the input the same. A cursor works once and is valid for 6 hours. Usually leave empty. |

### Example input

**Example input**

```json
{
  "mode": "discover",
  "geo": "ny--new-york",
  "facet": "events--this-weekend",
  "maxResults": 5
}
```

**Example input**

```json
{
  "mode": "category",
  "geo": "ny--new-york",
  "category": "music",
  "subcategory": "jazz",
  "maxResults": 5
}
```

**Example input**

```json
{
  "mode": "search",
  "geo": "online",
  "query": "workshop",
  "price": "free",
  "eventFormat": "online",
  "maxResults": 5
}
```

## Output fields

| Field | Type | Title | Description |
|---|---|---|---|
| `recordType` | string |  |  |
| `rowType` | string |  |  |
| `type` | string \| null |  |  |
| `id` | string |  |  |
| `name` | string \| null |  |  |
| `url` | string \| null |  |  |
| `summary` | string \| null |  |  |
| `description` | string \| null |  |  |
| `startDate` | object \| string \| null |  |  |
| `endDate` | object \| string \| null |  |  |
| `location` | object \| null |  |  |
| `venue` | object \| null |  |  |
| `organizer` | object \| null |  |  |
| `host` | string \| null |  |  |
| `geo` | object \| string \| null |  | Coordinates as {lat,lng}, when available. The original place identifier is stored in geoSlug. |
| `geoSlug` | string \| null |  |  |
| `phones` | array |  | Public organizer phone numbers found in profile text, if any. Eventbrite customer-service numbers are excluded. |
| `emails` | array |  | Empty when organizer contact is available only through a form. Eventbrite support email addresses are excluded. |
| `address` | object \| null |  | Venue address with street, unit, locality, region, postalCode, country and full address where available. |
| `person` | object \| null |  |  |
| `org` | object \| null |  |  |
| `web` | object \| null |  |  |
| `leadSource` | string \| null |  |  |
| `leadReveal` | string \| null |  |  |
| `leadAbsences` | object |  |  |
| `category` | string \| null |  |  |
| `facet` | string \| null |  |  |
| `image` | string \| null |  |  |
| `isOnline` | boolean \| null |  |  |
| `isFree` | boolean \| null |  |  |
| `scrapedAt` | string |  |  |

## Sample preview

All 3 rows of the free sample, one column per line; personal contact columns removed and emails masked. [Full sample CSV](https://shop.opendata.best/samples/eventbrite-events.csv)

| Column | Row 1 | Row 2 | Row 3 |
|---|---|---|---|
| `type` | event | event | event |
| `id` | 1362903052719 | 69881985901 | 2003651718226 |
| `name` | Ghana Tech Summit - 2026 Ai Edition | Space Tech Summit | Networking Mixer \| Private Equity \| Venture Capital \| Law \| Fintech |
| `url` | https://www.eventbrite.com/e/ghana-tech-summit-2026-ai-edition-tickets-13629030… | https://www.eventbrite.com/e/space-tech-summit-tickets-69881985901 | https://www.eventbrite.com/e/networking-mixer-private-equity-venture-capital-la… |
| `image` | https://img.evbuc.com/https%3A%2F%2Fcdn.evbuc.com%2Fimages%2F1028583873%2F27279… | https://img.evbuc.com/https%3A%2F%2Fcdn.evbuc.com%2Fimages%2F346462109%2F272798… | https://img.evbuc.com/https%3A%2F%2Fcdn.evbuc.com%2Fimages%2F1196174677%2F22496… |
| `description` | Ghana Tech Summit | Space Tech Summit | Join us for a fun Fall Networking Mixer in Midtown Manhattan -- a great opportu… |
| `startDate` | {"local_date":"2026-12-30","local_time":"14:00","timezone":"America/New_York"} | {"local_date":"2027-09-24","local_time":"13:00","timezone":"America/New_York"} | {"local_date":"2026-12-07","local_time":"18:00","timezone":"America/New_York"} |
| `endDate` | {"local_date":"2026-12-30","local_time":"17:00","timezone":"America/New_York"} | {"local_date":"2027-09-24","local_time":"15:00","timezone":"America/New_York"} | {"local_date":"2026-12-07","local_time":"20:00","timezone":"America/New_York"} |
| `location` | {"name":"Fordham University School of Law","type":"Place","address":{"street":"… | {"name":"Location TBA","type":"Place","address":{"street":"Virtual","city":"New… | {"name":"Fushimi Times Square","type":"Place","address":{"street":"311 West 43r… |
| `eventAttendanceMode` | https://schema.org/OfflineEventAttendanceMode | https://schema.org/OfflineEventAttendanceMode | https://schema.org/OfflineEventAttendanceMode |
| `source` | jsonld_itemlist+v3+destination | jsonld_itemlist+v3+destination | jsonld_itemlist+v3+destination |
| `listUrl` | https://www.eventbrite.com/d/ny--new-york/networking/networking/?q=networking | https://www.eventbrite.com/d/ny--new-york/networking/networking/?q=networking | https://www.eventbrite.com/d/ny--new-york/networking/networking/?q=networking |
| `geo` | {"lat":"40.77126820000001","lng":"-73.9843521"} | {"lat":"40.711123","lng":"-73.966358"} | {"lat":"40.7584564","lng":"-73.9900329"} |
| `host` | www.eventbrite.com | www.eventbrite.com | www.eventbrite.com |
| `query` | networking | networking | networking |
| `rowType` | event | event | event |
| `summary` | Ghana Tech Summit | Space Tech Summit | Join us for a fun Fall Networking Mixer in Midtown Manhattan -- a great opportu… |
| `created` | 2025-05-12T12:04:52Z | 2019-08-20T14:08:09Z | 2026-10-20T09:36:07Z |
| `changed` | 2026-11-15T03:42:22Z | 2026-10-09T14:43:59Z | 2026-10-20T10:36:14Z |
| `published` | 2025-05-12T12:09:33Z | 2019-08-20T14:16:22Z | 2026-10-20T09:37:53Z |
| `status` | live | live | live |
| `listed` | true | true | true |
| `shareable` | true | true | true |
| `isOnline` | false | false | false |
| `isFree` | false | false | false |
| `isCancelled` | false | false | false |
| `isSeries` | false | false | false |
| `isSeriesParent` | false | false | false |
| `isExternallyTicketed` | false | false | false |
| `isReservedSeating` | false | false | false |
| `inventoryType` | limited | limited | limited |
| `privacySetting` | unlocked | unlocked | unlocked |
| `locale` | en_US | en_US | en_US |
| `currency` | USD | USD | USD |
| `txTimeLimit` | 480 | 480 | 1200 |
| `resourceUri` | https://www.eventbriteapi.com/v3/events/1362903052719/ | https://www.eventbriteapi.com/v3/events/69881985901/ | https://www.eventbriteapi.com/v3/events/2003651718226/ |
| `hideStartDate` | false | false | false |
| `hideEndDate` | false | false | false |
| `logo` | {"url":"https://img.evbuc.com/https%3A%2F%2Fcdn.evbuc.com%2Fimages%2F1028583873… | {"url":"https://img.evbuc.com/https%3A%2F%2Fcdn.evbuc.com%2Fimages%2F346462109%… | {"url":"https://img.evbuc.com/https%3A%2F%2Fcdn.evbuc.com%2Fimages%2F1196174677… |
| `venue` | {"id":"269791473","name":"Fordham University School of Law","address":{"street"… | {"id":"52341767","name":"Location TBA","address":{"street":"Virtual","street2":… | {"id":"299918059","name":"Fushimi Times Square","address":{"street":"311 West 4… |
| `organizer` | {"id":"26000946435","name":"Global Startup Ecosystem","url":"https://www.eventb… | {"id":"26000946435","name":"Global Startup Ecosystem","url":"https://www.eventb… | {"id":"87731782503","name":"NYC Networking Mixer","url":"https://www.eventbrite… |
| `format` | {"id":"10","name":"Meeting or Networking Event","shortName":"Networking"} | {"id":"10","name":"Meeting or Networking Event","shortName":"Networking"} | {"id":"10","name":"Meeting or Networking Event","shortName":"Networking"} |
| `ticketClasses` | [{"id":"2434397833","name":"Regular Delegate (Application)","displayName":"Regu… | [{"id":"125466831","name":"Regular Delegate Access( Application)","displayName"… | [{"id":"3457968270","name":"VIP SPEAKER","displayName":"VIP SPEAKER","free":fal… |
| `ticketAvailability` | {"isFree":false,"hasAvailableTickets":true,"isSoldOut":false,"hasBogoTickets":f… | {"isFree":false,"hasAvailableTickets":true,"isSoldOut":false,"hasBogoTickets":f… | {"isFree":false,"hasAvailableTickets":true,"isSoldOut":false,"hasBogoTickets":f… |
| `canonicalUrl` | https://www.eventbrite.com/api/v3/destination/events/?event_ids=1362903052719%2… | https://www.eventbrite.com/api/v3/destination/events/?event_ids=1362903052719%2… | https://www.eventbrite.com/api/v3/destination/events/?event_ids=1362903052719%2… |
| `organizerId` | 26000946435 | 26000946435 | 87731782503 |
| `ticketsUrl` | https://www.eventbrite.com/checkout-external?eid=1362903052719 | https://www.eventbrite.com/checkout-external?eid=69881985901 | https://www.eventbrite.com/checkout-external?eid=2003651718226 |
| `timezone` | America/New_York | America/New_York | America/New_York |
| `language` | en-us | en-us | en-us |
| `isProtected` | false | false | false |
| `primaryVenueId` | 269791473 | 52341767 | 299918059 |
| `primaryOrganizerId` | 26000946435 | 26000946435 | 87731782503 |
| `eventSalesStatus` | {"sales_status":"on_sale","start_sales_date":{"timezone":"America/New_York","ut… | {"sales_status":"on_sale","start_sales_date":{"timezone":"America/New_York","ut… | {"sales_status":"on_sale","start_sales_date":{"timezone":"America/New_York","ut… |
| `imageId` | 1028583873 | 346462109 | 1196174677 |
| `tags` | {"formats":["Meeting or Networking Event"]} | {"categories":["Business & Professional"],"subcategories":["Startups & Small Bu… | {"categories":["Business & Professional"],"subcategories":["Finance"],"formats"… |
| `publicCollections` | {"creator_collections":{"collections":[],"object_count":0}} | {"creator_collections":{"collections":[],"object_count":0}} | {"creator_collections":{"collections":[],"object_count":0}} |
| `saves` | {"saved_by_you":false} | {"saved_by_you":false} | {"saved_by_you":false} |
| `ticketsBy` | Eventbrite | Eventbrite | Eventbrite |
| `checkoutFlow` | widget | widget | widget |
| `geoSlug` | new-york | new-york | new-york |
| `address` | {"street":"150 West 62nd Street","unit":null,"locality":"New York","region":"NY… | {"street":"Virtual","unit":null,"locality":"New York","region":"NY","postalCode… | {"street":"311 West 43rd Street","unit":null,"locality":"New York","region":"NY… |
| `org` | {"name":"Global Startup Ecosystem","id":"26000946435"} | {"name":"Global Startup Ecosystem","id":"26000946435"} | {"name":"NYC Networking Mixer","id":"87731782503"} |
| `web` | {"website":"https://globalstartupecosystem.com","socials":[{"network":"facebook… | {"website":"https://globalstartupecosystem.com","socials":[{"network":"facebook… | {"website":"https://www.eventbrite.com/o/nyc-networking-mixer-87731782503","soc… |
| `leadSource` | detail | detail | detail |
| `leadReveal` | visible | visible | visible |
| `leadAbsences` | {"phones":{"reason":"not_verified (no phone number found in the organizer summa… | {"phones":{"reason":"not_verified (no phone number found in the organizer summa… | {"phones":{"reason":"not_verified (no phone number found in the organizer summa… |
| `addressCheck` | {"status":"ok","precision":"postal","countryCode":"US","distanceKm":0.81,"refer… | {"status":"ok","precision":"postal","countryCode":"US","distanceKm":3.19,"refer… | {"status":"ok","precision":"postal","countryCode":"US","distanceKm":0.17,"refer… |
| `category` |  | Business & Professional | Business & Professional |
| `categoryDetail` |  | {"id":"101","name":"Business & Professional","nameLocalized":"Business & Profes… | {"id":"101","name":"Business & Professional","nameLocalized":"Business & Profes… |
| `subcategory` |  | Startups & Small Business | Finance |
| `subcategoryDetail` |  | {"id":"1001","name":"Startups & Small Business","nameLocalized":"Startups & Sma… | {"id":"1002","name":"Finance","nameLocalized":"Finance"} |

Public phone numbers and emails can be empty; attendee lists and private organizer contacts are not included.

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
Use the OpenData MCP server to collect Eventbrite Public Events data. Request: City or Eventbrite place: New York; Keyword: networking. Return up to 20 rows (one row per entity) as a table with these columns: type, id, name, url, image, description, startDate, endDate, location, eventAttendanceMode. Tell me how many rows were delivered and what they cost before showing them.
```

**Prompt to analyse the CSV**

```text
I attached a CSV export of Eventbrite Public Events (71 columns, one row per entity). Sort by the start date to put upcoming events in calendar order. Count events by organizer account number to find hosts with several events. Filter by recurring events to compare them with one-time events. Use only the values in the file and point out empty columns instead of guessing. Note: Public phone numbers and emails can be empty; attendee lists and private organizer contacts are not included.
```

## n8n, Clay and Make

All three run `lentic_clockss/eventbrite-scraper` with your Apify token; cap spending with `maxTotalChargeUsd`.

**Apify API**

```bash
curl -X POST "https://api.apify.com/v2/acts/lentic_clockss~eventbrite-scraper/run-sync-get-dataset-items?maxTotalChargeUsd=1" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"mode": "discover", "geo": "ny--new-york", "facet": "events--this-weekend", "maxResults": 5}'
```

**n8n**: Apify node ([integration docs](https://docs.apify.com/platform/integrations/n8n)) → *Run an Actor and get dataset* → Actor `lentic_clockss/eventbrite-scraper` → paste the example input. Or the [n8n-nodes-opendata-actors](https://github.com/kaneliu120/n8n-nodes-opendata-actors) community node with *Max Total Charge (USD)* (`maxTotalChargeUsd`, default $1).

**Clay**: *Run Apify Actor* ([Clay × Apify](https://www.clay.com/integrations/data-provider/apify)); replace the `{{…}}` placeholder with a column reference.

```json
{
  "actorId": "lentic_clockss/eventbrite-scraper",
  "input": {
    "mode": "discover",
    "geo": "ny--new-york",
    "facet": "events--this-weekend",
    "maxResults": 5,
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
- Apify: $0.003 per delivered row (Free plan) plus a $0.005 start event per GB of memory.
- MCP gateway: $0.005 per delivered row (prepaid OpenData balance).

### How much does it cost to scrape Eventbrite?

Pricing is pay-per-event: a start event costs **$0.005**, plus a charge for each delivered row. The start charge is one event per GB of memory, with a minimum of one event. At the default **512 MB**, the start fee is **$0.005**. Platform usage is included in these prices.

| Apify plan | Price per row | Price per 1,000 rows |
| --- | --- | --- |
| Free | $0.003 | $3.00 |
| Starter | $0.0027 | $2.70 |
| Scale | $0.0024 | $2.40 |
| Business | $0.0021 | $2.10 |
| Platinum | $0.0021 | $2.10 |
| Diamond | $0.0021 | $2.10 |

`maxResults` applies to each geo, event ID/link, organizer ID/link or start URL. The default is 70. All row types share that input's limit. Larger requests are collected in parts; available events and page limits can reduce delivery.

Free Apify-plan users are limited to **200 rows per run** and **10 runs of this Actor**, set by the developer. The whole run is limited by **Maximum cost per run** (`maxTotalChargeUsd` in the API), even with multiple inputs.

Example: three cities returning five rows each produce 15 rows. On the Free plan at 512 MB, the charge is `15 × $0.003 + $0.005` = **$0.050**.

- The Apify Free plan includes **$5.00** in monthly usage credit (about **1,666 rows** at `$0.003` per row across Free-plan runs capped at 200 rows per run).

### Limitations

- Coverage is public Eventbrite events worldwide, and schedules and ticket details reflect the time of collection.
- Attendee lists, participant emails, ticket barcodes, private organizer phone numbers and registrations on your behalf are excluded.
- You can order 1 to 100,000 rows; events published after collection are not included.

- Geographic and category catalogs are discovery aids, not guarantees of current inventory.
- Default `maxPages` is 1; a high row limit alone does not guarantee more pages or matching events.
- Series occurrences and organizer events consume rows alongside their parent records.
- Prices and availability describe the published listing, not a guaranteed checkout price.
- Enrichment may add fields even when `fields` selects a smaller set.
- Missing contact details stay empty; Eventbrite support addresses are not organizer contacts.
- A plain (not graceful) abort stops the run immediately and delivers nothing.

## FAQ

**What information is in the Eventbrite events file?**

Each row describes one public event, with its name, description, photos and links. You can compare dates, venue locations and ticket details. Organizer account numbers help you group events run by the same host, and you can see which events recur. Public phone numbers and emails can be empty. The sample on this page shows the exact column names.

**Can I search Eventbrite by city and topic, such as tech workshops in London?**

Yes. Enter a city such as San Francisco or London, or online for online events, and a keyword such as startup events or tech workshops if you like. You can also choose Free only or Paid only and a From date and To date; for smaller cities, use the place part of an Eventbrite address, such as ca--san-francisco.

**Does the Eventbrite file include attendee lists?**

No. Attendee rosters, participant emails, ticket barcodes and organizers' private phone numbers are never collected; only contact channels published on the public event listing are captured. The file covers public Eventbrite listings worldwide, in person and online. Ticket prices and schedules are as published at collection time. You can order 1 to 100,000 rows.

**How do I build a list of Eventbrite organizers in one city?**

Order a city with a topic, for example San Francisco startup events. Group the rows by organizer account number to see which hosts run the most events. Check which events recur and sort by start date to make a calendar. Follow each event link for the organizer's published details.

**How long until my Eventbrite file is ready?**

Event listings are collected after payment. Most orders are delivered within 24–48 hours and all within 72 hours of payment, as a CSV on your order page. Events published after collection are not in the file. If fewer events match than you paid for, the amount for the missing rows is credited to your account balance automatically.

**Is it legal to scrape Eventbrite?**

This Actor collects public data. You are responsible for Eventbrite's terms and applicable data-protection law. Personal data requires a lawful basis.

**Why did my run end as ABORTED?**

Runs no longer pause as ABORTED when the timeout is too short; they end SUCCEEDED with partial results, as described above. ABORTED means the run was aborted. Use Abort gracefully to keep the rows collected so far and get a cursor.

**How many results can I get?**

Request 1–500 rows per input with maxResults . Availability, page limits and the cost cap can lower the count.

**Why are some fields empty?**

Eventbrite may omit dates, ticket prices, addresses or organizer details; some fields require enrichment. Contact forms do not provide public email addresses.

**Why do `leadAbsences` reasons look different from earlier runs?**

leadAbsences explains why a contact or address field is empty. Since 13 November 2026 every value is an object with an English reason and a surface naming only where the Actor looked. Earlier runs used Chinese-language reasons whose surface notes also said what the source lacks: Earlier reason (JSON-escaped) Fields New reason "\u672c\u7ad9\u65e0" phones not_verified (no phone number found in the organizer summary, description or bio) "\u95f8\u95e8\u9501" emails gated (Contact organizer opens a message form) "\u672c\u7ad9\u65e0" address.street , catalog and geo rows not_verified (catalog and geo rows carry no venue) "\u672c\u7ad9\u65e0" address.street , other rows not_verified (no venue street on this row) "\u672a\u9a8c\u8bc1" address.street , other rows not_verified (venue address not read for this row; enrichDestination reads it) "\u672c\u7ad9\u65e0" address.unit not_verified (no second address line on this row) "\u672c\u7ad9\u65e0" person not_verified (no named contact person on this row) "\u672c\u7ad9\u65e0" or "\u672a\u9a8c\u8bc1" geo not_verified (no venue coordinates on this row) "\u672c\u7ad9\u65e0" web.socials , organizer rows not_verified (no social links found on the organizer profile) "\u672a\u9a8c\u8bc1" web.socials , other rows not_verified (no organizer social links on this row) Between 11 and 13 November those values were plain strings; they are objects again, and rows no longer carry a quality object listing the fields as not_present . not_verified means the Actor found no value where it looked, not that the organizer has none.

**Is this an official Eventbrite API?**

No. This independent scraper needs no Eventbrite API key.

**Can I scrape several cities in one run?**

Yes. Put their identifiers in geos . Each city has its own maxResults allowance within the run's charge limit.

## Related events & tickets sources

- [AXS Event Data | Venues, On-Sale Dates & Ticket Status](axs-com.md)
- [Eventim European Events | Venues, Cities & Dates](eventim-com.md)
- [Polymarket Prediction Events | Odds, Volume & Status](polymarket-com.md)
- [SeatGeek Events | Ticket Prices, Deal Scores & Venues](seatgeek-com.md)
- [StubHub Resale Events | Ticket Prices, Venues & Dates](stubhub-com.md)
- [Ticketmaster Events | Dates, Venues & Sale Status](ticketmaster-com.md)

_Generated 2026-11-30 from the live shop catalog, the Actor schemas and README, and the channel configs. Every link returned HTTP 200 when generated._
