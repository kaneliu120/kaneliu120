# Skyscanner Flight Offers | Fares, Airlines & Partners

**Skyscanner 机票报价｜票价、航司与预订平台**

Travel / 旅游出行 · Source: skyscanner.net · Full web page: [https://kaneliu120.github.io/datasets/skyscanner-net/](https://kaneliu120.github.io/datasets/skyscanner-net/)

A spreadsheet of the flight offers Skyscanner shows for one route and one set of dates, one row per offer, with fares as displayed in GBP.

| | |
|---|---|
| Coverage | Public Skyscanner flight fares, airlines, stops, destination route deals and hotel listings, one row per entity. |
| Collection modes | Flights, Destination deals, Hotels, Hotel details, Flight details |
| Row contract | 1 row = 1 entity. Each row is one public Skyscanner flight offer, with fares and journey details to compare. |
| Output fields | 18 documented; free sample has 11 columns |
| Order size | 1–50 rows per shop order (default 50) |

## Where to get it

| Channel | Link |
|---|---|
| OpenData Shop | [Order as CSV or Excel (English product page)](https://shop.opendata.best/products/skyscanner-flights) |
| OpenData Shop | [中文商品页](https://shop.opendata.best/products/skyscanner-flights?lang=zh) |
| Free sample | [Online sample preview](https://shop.opendata.best/samples/skyscanner-flights) |
| Free sample | [Download the sample CSV (no login)](https://shop.opendata.best/samples/skyscanner-flights.csv) |
| Claude | [Connect Claude to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-claude) |
| Gemini | [Connect Gemini CLI to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-gemini) |
| MCP gateway | [OpenAPI description of this source's MCP tool](https://ai.opendata.best/s/skyscanner-net/openapi.json) |
| Apify Store | [Apify Actor skyscanner-scraper](https://apify.com/lentic_clockss/skyscanner-scraper) |
| x402 (USDC on Base) | [OpenAPI description, pay per row without an account](https://x402.opendata.best/s/skyscanner-net/openapi.json) |
| RapidAPI | [RapidAPI listing (Travel and Events Data team)](https://rapidapi.com/opendata-best-travel-and-events-data/api/skyscanner-flights-hotels-and-travel-deals-data) |
| APIHub.io gateway | [OpenAPI 3.0 description of the APIHub.io gateway](https://ah-skyscanner-net.opendata.best/s/skyscanner-net/openapi.json) |
| n8n | [n8n-nodes-opendata-actors (OpenData Catalog node, source skyscanner-net)](https://www.npmjs.com/package/n8n-nodes-opendata-actors) |
| Wiki | [Encyclopedia article for this Actor / Worker](https://kaneliu120.github.io/wiki/actors/skyscanner-net/) |
| Wiki | [Directory of all public Apify Actors and Workers](https://kaneliu120.github.io/wiki/apify-actors/) |
| Hugging Face | [Sample CSV on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/samples/skyscanner-flights.csv) |
| Hugging Face | [Product documentation on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/products/skyscanner-net.md) |
| Web page | [https://kaneliu120.github.io/datasets/skyscanner-net/](https://kaneliu120.github.io/datasets/skyscanner-net/) |

MCP endpoint for this source: `https://ai.opendata.best/s/skyscanner-net/mcp` · all sources: `https://ai.opendata.best/mcp` (MCP clients only).

x402 pay-per-call endpoint: `https://x402.opendata.best/s/skyscanner-net/v1/search` (402 quote, USDC on Base).

## Overview

You get a file with one row per flight offer, read from public guest search results on skyscanner.net. You can compare offers for one route and one set of travel dates.

You can see which booking partner offers the fare and which airlines operate the journey. Route details include the departure and destination, travel dates and cabin. The journey summary shows flight times, stops and total duration. Fares appear in GBP, with a direct offer link where one exists.

The search uses skyscanner.net in English, with economy fares for one adult and one supported airport or city code pair.

### What the file contains

- **Route and travel dates.** You get the departure and destination, travel dates and cabin for each offer on your chosen route.
- **Airlines and journey.** You can see the airlines and a summary of flight times, stops and journey duration as shown.
- **Fares and booking partners.** You get the displayed fare in GBP and the booking partner's name, with a direct offer link where one exists.

### What does Skyscanner Scraper do?

Skyscanner Scraper collects guest listings from `skyscanner.net` (English, GBP market). Each run handles one search or detail link. It is an unofficial tool, not affiliated with Skyscanner, and does not log in or click **Go to site** or **Book**.

- **Flights** (`flights`): search a route using `origin` and `destination`.
- **Destination deals** (`flights_seo`): collect flights-to deal cards using `place`.
- **Hotels** (`hotels`): search a city using `entityId`, `geoId`, or a supported city name.
- **Hotel details** (`hotel_detail`): read one existing `hotelUrl`.
- **Flight details** (`flight_detail`): read one existing `flightUrl`.

Car hire and packages are not available. Other Skyscanner domains are not supported.

### What data can you extract from Skyscanner?

Fields vary by service. A row is a flight offer, a destination deal card, a hotel or a detail page; it is not a confirmed booking.

#### Common fields

| Field | Description | Example |
| --- | --- | --- |
| `listingId` | Source identifier | `dealCard_example` |
| `name` | Airline, destination or hotel name | `Singapore` |
| `service` | Selected service | `flights_seo` |
| `type` | Kind of row | `flights_seo` |
| `url` | Source link, when available | `null` |
| `price` | Numeric displayed price | `199` |
| `priceDisplay` | Price text | `£199` |
| `currency` | Currency code | `GBP` |
| `scrapedAt` | Collection time in UTC | `2026-10-24T08:00:00Z` |
| `phones` | Published phone numbers, otherwise empty | `[]` |
| `emails` | Published email addresses, otherwise empty | `[]` |
| `leadAbsences` | Reasons for missing contact fields | `{"person":"not_on_list_page (search cards show no contact person)"}` |

Absence reasons say why a contact field is empty. Destination deal cards may have no offer URL; detail pages may have no price.

#### Flight offers and destination deals

| Field | Description | Example |
| --- | --- | --- |
| `origin` | Flight origin code | `bkk` |
| `destination` | Flight destination or deal-page code | `sin` |
| `itineraryConfigId` | Identifier from a flight detail link | `example-config-id` |
| `carrierNames` | Airline names, when supplied | `["Scoot"]` |
| `legs` | Journey legs, including stop information when available | `[]` |
| `org.name` | Airline or booking partner shown by the source | `Scoot` |

#### Hotels and hotel details

| Field | Description | Example |
| --- | --- | --- |
| `hotelId` | Hotel identifier, distinct from the city's identifier | `105605419` |
| `address.full` | Published hotel address | `null` |
| `geo.lat` | Latitude | `1.2834` |
| `geo.lng` | Longitude | `103.8607` |
| `stars` | Hotel star rating | `5` |
| `reviewScore` | Source review score | `4.5` |
| `reviewCount` | Number of reviews reported | `120` |
| `pricePerNightRaw` | Nightly amount when supplied | `150` |
| `priceTotalRaw` | Stay total when supplied | `300` |
| `partnerNames` | Booking partners shown for the hotel | `["Example partner"]` |

Check the nightly and total fields separately before comparing hotel prices.

### How to scrape Skyscanner

1. Open Skyscanner Scraper in Apify Console.
2. Fill one target, such as `place`, and leave `service` on `auto`.
3. Set `maxResults` to `5` for a small first run.
4. Click **Start** and wait for the run to finish.
5. Open the dataset and download the rows or read them through the API.

Empty input `{}` starts a Bangkok-to-Singapore flight example limited to 3 rows (the form's sample values); it is billed, not a free preview.

#### Flights

Fill `origin` and `destination` with Skyscanner place codes such as `bkk` and `sin`. If you give only one end, the other stays `bkk` or `sin`. `tripType` selects `roundtrip` or `oneway`.

#### Destination deals

Fill `place` with a supported code or city name, such as `dxb` or `london`. This selects `flights_seo`: destination-page deals, not a dated route search. For an unfamiliar code, supply `placeSlug` from a real flights-to URL.

#### Hotels

Fill `entityId` or `geoId` with a city identifier. Or choose `service: "hotels"` and set `place` to a supported city such as `singapore`.

#### Hotel details

Paste a current hotel link into `hotelUrl`: HTTPS on `skyscanner.net` or `www.skyscanner.net`, containing `/ht-` and the hotel identifier.

#### Flight details

Paste a current flight link into `flightUrl`, using the same HTTPS hosts and a `/config/` path. Detail searches need a link, not just route codes or a city identifier.

With `auto`, links take priority over identifiers, then place names, then route codes. Select a service explicitly when a city name should mean hotels, not destination deals.

### What you can do with it

- Sort by price to find the cheapest offer first.
- Compare fares from different booking partners for the same route.
- Filter by airline to keep the airlines you trust.

### Why use this Skyscanner scraper?

- **Pay per delivered row.** Unsuccessful attempts are not billed as rows; the start fee is separate.
- **Keep delivered data.** A run that reaches its timeout delivers the rows collected so far and gives you a cursor to continue.
- **Inspect input decisions.** `INPUT_REPORT` explains how fields were interpreted; `ERROR_SUMMARY` records validation or collection failures.
- **See missing data.** Contact and address fields can remain empty rather than being inferred from unrelated pages.
- **No proxy setup.** You do not need to set up proxies or supply a Skyscanner account.

## 中文说明

每条是一份 Skyscanner 公开机票报价，含票价和航程详情，便于比较。填写“出发：机场代码”和“到达：机场代码”，选择“行程类型”和“出发日期”，还可添加“返程日期（仅限往返）”。

你会得到一份文件，每条对应一份机票报价，内容来自 skyscanner.net 的公开访客搜索结果。你可以比较一条航线和一组出行日期的报价。

你可以查看提供票价的预订平台和执飞航程的航空公司。航线详情含出发地、目的地、出行日期和舱位，航程摘要显示航班时刻、经停和总时长。票价以 GBP 计，有直达报价链接时也会提供。

搜索使用 skyscanner.net 英文版，提供 1 名成人的经济舱票价，限一组受支持的机场或城市代码。

- **航线与出行日期**：你会得到所选航线每份报价的出发地、目的地、出行日期和舱位。
- **航司与航程**：你可以查看航空公司，以及按页面显示的航班时刻、经停和航程时长摘要。
- **票价与预订平台**：你会得到以 GBP 计的显示票价和预订平台名称，有直达报价链接时也会提供。

**用法**

- 按价格从低到高排序，先查看排在前面的报价。
- 比较同一航线不同预订平台的票价。
- 按航空公司筛选，保留你信任的航司。

**限制**

- 每个订单限一条航线和一组日期，最多 50 份报价；不支持的机场代码和过去的出行日期会被拒绝。
- 表单使用 skyscanner.net 英文版，提供 1 名成人以 GBP 计的经济舱票价，不可选择舱位、乘客数或仅直飞筛选。
- 不提供其他 Skyscanner 域名、酒店、租车和度假套餐。
- 报价反映采集时情况，不是实时预订或保价承诺，部分报价没有直达链接。

## Input parameters

All 27 parameters of the Apify Actor `lentic_clockss/skyscanner-scraper` (from its input schema).

| Parameter | Title | Type | Default / allowed | What it does |
|---|---|---|---|---|
| `service` | Service | string | default `"auto"`; one of `auto`, `flights`, `hotels`, `flights_seo`, `hotel_detail`, `flight_detail` | Auto chooses a service from your target: hotel or flight link, city identifier, destination name, or route codes, in that order. Select a service explicitly to use a city name for hotels instead of destination deals. |
| `origin` | Origin place code | string | — | Skyscanner origin code for flights, such as bkk. You can enter a route as bkk\|sin; if only destination is supplied, the origin is bkk. |
| `destination` | Destination place code | string | — | Skyscanner destination code for flights, such as sin. If only origin is supplied, the destination is sin. |
| `place` | Destination code or city name | string | — | A supported destination code or city name, such as sin, dxb or london. Auto selects destination deals; select hotels to search a city for stays. |
| `entityId` | Hotel-search city identifier | string | — | City or area identifier for hotel searches, such as 27546111 for Singapore. This is not a hotel ID from an /ht- link; alternatively select hotels and supply a supported city in place. |
| `hotelUrl` | Live hotel URL | string | — | Paste a current HTTPS hotel detail link from skyscanner.net or www.skyscanner.net containing /ht- followed by the hotel ID. Copy a real result link rather than inventing an ID. |
| `flightUrl` | Flight detail URL | string | — | Paste a current HTTPS flight detail link from skyscanner.net or www.skyscanner.net containing /config/ followed by the itinerary ID. Copy a real result link rather than inventing an ID. |
| `maxResults` | Max results per search | integer | default `50`; 1–50 | Maximum rows for this single route, destination, hotel search or detail URL: 1 to 50, with a default of 50. Your maximum run cost may reduce delivery; Free plan accounts also have a 200-row allowance per run and a 10-run limit for this Actor. |
| `departureDate` | Flight departure (YYYY-MM-DD) | string | — | Flight departure in YYYY-MM-DD format. Leave empty for 21 days from today; past dates are not accepted. |
| `returnDate` | Flight return (YYYY-MM-DD) | string | — | Return date for a round trip, in YYYY-MM-DD format, on or after departure. Leave empty for seven days after departure. |
| `tripType` | Trip type | string | default `"roundtrip"`; one of `roundtrip`, `oneway` | Choose roundtrip to include a return flight, or oneway for an outbound flight only. |
| `checkin` | Hotel check-in (YYYY-MM-DD) | string | — | Hotel arrival date in YYYY-MM-DD format. Leave empty for 21 days from today. |
| `checkout` | Hotel check-out (YYYY-MM-DD) | string | — | Hotel departure date in YYYY-MM-DD format, after check-in. Leave empty for two days after check-in. |
| `adults` | Adults | integer | default `1`; 1–10 | Number of adult passengers or hotel guests, from 1 to 10. |
| `children` | Children count | integer | default `0`; 0–10 | Number of children, from 0 to 10. Flights assume age 8 if child ages are omitted; hotel searches use age 8 for every child. |
| `childrenv2` | Flight child ages | string | — | Flight child ages separated by a pipe, such as 8\|5. Hotel searches use the children count instead of these ages. |
| `rooms` | Hotel rooms | integer | default `1`; 1–8 | Number of hotel rooms, from 1 to 8. Not used for flight searches. |
| `cabinclass` | Cabin | string | default `"economy"`; one of `economy`, `premiumeconomy`, `business`, `first` | Flight cabin: economy, premiumeconomy, business or first. |
| `preferDirects` | Prefer direct flights | boolean | default `false` | Prefer direct flights and exclude itineraries with known stops. Rows without stop information may remain; this does not apply to hotels or destination deals. |
| `market` | Market | string | default `"skyscanner.net"`; one of `skyscanner.net` | Only skyscanner.net is supported, using English and GBP. |
| `placeSlug` | Destination-page URL slug | string | — | For a destination code outside the supported list, enter the exact slug after cheap-flights-to- from a real Skyscanner flights-to URL. Leave empty for supported codes and city names. |
| `geoId` | Alternative hotel-search city identifier | string | — | An alternative to entityId for selecting a hotel-search city or area. Auto selects hotels when this field is filled. |
| `dropoffGeoId` | Car drop-off identifier (not available) | string | — | Leave empty. Car-hire searches are not available in this Actor. |
| `driverAge` | Driver age (not available) | integer | default `30`; 18–99 | Not used by the supported services. Car-hire searches are not available in this Actor. |
| `sort` | Sort | string | — | Compatibility setting. Leave empty and sort exported rows yourself; a global result order is not guaranteed. |
| `includeDetail` | Optional flight detail follow-up | boolean | default `false` | Request a follow-up to a current flight detail link when available within the row limit. This is off by default, does not guarantee extra fields, and is not required for hotel-search addresses. |
| `workerBaseUrl` | Developer test setting | string | — | Leave empty. Used only by the developer for testing. |

### Example input

**Example input**

```json
{
  "origin": "bkk",
  "destination": "sin",
  "maxResults": 5
}
```

**Example input**

```json
{
  "place": "dxb",
  "maxResults": 5
}
```

**Example input**

```json
{
  "service": "hotels",
  "place": "singapore",
  "maxResults": 5
}
```

## Output fields

| Field | Type | Title | Description |
|---|---|---|---|
| `name` | string |  |  |
| `type` | string |  |  |
| `authority` | string |  |  |
| `listingId` | string |  |  |
| `hotelId` | string \| null |  |  |
| `itineraryConfigId` | string \| null |  |  |
| `service` | string \| null |  |  |
| `url` | string \| null |  |  |
| `priceDisplay` | string \| null |  |  |
| `price` | number \| null |  |  |
| `currency` | string \| null |  |  |
| `origin` | string \| null |  |  |
| `destination` | string \| null |  |  |
| `phones` | array |  |  |
| `emails` | array |  |  |
| `address` | object \| null |  |  |
| `person` | object \| null |  |  |
| `leadAbsences` | object \| null |  |  |

## Sample preview

All 2 rows of the free sample, one column per line; personal contact columns removed and emails masked. [Full sample CSV](https://shop.opendata.best/samples/skyscanner-flights.csv)

| Column | Row 1 | Row 2 |
|---|---|---|
| `name` | Example Travel | Sample Fares |
| `origin` | lhr | bkk |
| `destination` | edi | sin |
| `departureDate` | 2026-12-14 | 2026-12-20 |
| `returnDate` | 2026-12-17 | 2026-12-27 |
| `cabinclass` | economy | business |
| `carrierNames` | Example Air | Sample Airways |
| `price` | 121 | 684 |
| `currency` | GBP | GBP |
| `summary` | 2026-12-14T15:40 direct 90m \| 2026-12-17T11:05 direct 95m \| via Example Travel | 2026-12-20T08:10 direct 145m \| 2026-12-27T19:30 direct 150m \| via Sample Fares |
| `url` | https://www.skyscanner.net/transport_deeplink/4.0/UK/en-GB/GBP/EXAMPLE10481234 | https://www.skyscanner.net/transport_deeplink/4.0/UK/en-GB/GBP/EXAMPLE20489901 |

Fares are as displayed in GBP at collection time; some offers have no direct link.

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
Use the OpenData MCP server to collect Skyscanner Flight Offers data. Request: From: airport code lhr, To: airport code edi, Trip type Round trip, a Friday departure and a Monday return. Return up to 20 rows (one row per entity) as a table with these columns: name, origin, destination, departureDate, returnDate, cabinclass, carrierNames, price, currency, summary. Tell me how many rows were delivered and what they cost before showing them.
```

**Prompt to analyse the CSV**

```text
I attached a CSV export of Skyscanner Flight Offers (11 columns, one row per entity). Sort by price to find the cheapest offer first. Compare fares from different booking partners for the same route. Filter by airline to keep the airlines you trust. Use only the values in the file and point out empty columns instead of guessing. Note: Fares are as displayed in GBP at collection time; some offers have no direct link.
```

## n8n, Clay and Make

All three run `lentic_clockss/skyscanner-scraper` with your Apify token; cap spending with `maxTotalChargeUsd`.

**Apify API**

```bash
curl -X POST "https://api.apify.com/v2/acts/lentic_clockss~skyscanner-scraper/run-sync-get-dataset-items?maxTotalChargeUsd=1" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"origin": "bkk", "destination": "sin", "maxResults": 5}'
```

**n8n**: Apify node ([integration docs](https://docs.apify.com/platform/integrations/n8n)) → *Run an Actor and get dataset* → Actor `lentic_clockss/skyscanner-scraper` → paste the example input. Or the [n8n-nodes-opendata-actors](https://github.com/kaneliu120/n8n-nodes-opendata-actors) community node with *Max Total Charge (USD)* (`maxTotalChargeUsd`, default $1).

**Clay**: *Run Apify Actor* ([Clay × Apify](https://www.clay.com/integrations/data-provider/apify)); replace the `{{…}}` placeholder with a column reference.

```json
{
  "actorId": "lentic_clockss/skyscanner-scraper",
  "input": {
    "origin": "{{Origin place code}}",
    "destination": "sin",
    "maxResults": 5
  }
}
```

**Make**: Apify *Run an Actor* ([integration docs](https://docs.apify.com/platform/integrations/make)) with *Run synchronously* → *Get Dataset Items* (`defaultDatasetId`) → Google Sheets / CRM.

## Pricing, billing and limits

- One delivered row = one billable unit on every channel. A confirmed empty result, an input error, a source failure or a timeout creates no billable rows.
- OpenData Shop: first 1,000 rows $5.00 per 1,000, additional rows $3.00 per 1,000, $1.00 minimum. Missing rows are credited to your account balance automatically ([refund policy](https://shop.opendata.best/pages/refund)).
- MCP gateway: $0.005 per delivered row (prepaid OpenData balance).
- x402: $0.005 per delivered row in USDC on Base.

### How much does it cost to scrape Skyscanner?

The Actor uses pay-per-event pricing. The start event costs $0.005 per GB of memory (minimum one event; **$0.005** at the default **512 MB**). Platform usage is included.

| Apify plan | Price per row | Price per 1,000 rows |
| --- | --- | --- |
| Free | $0.003 | $3.00 |
| Starter | $0.003 | $3.00 |
| Scale | $0.0026 | $2.60 |
| Business | $0.0022 | $2.20 |
| Platinum | $0.002 | $2.00 |
| Diamond | $0.0016 | $1.60 |

- `maxResults` applies to this run's single search or detail URL. Its default and maximum are 50, not 70; use separate runs for other targets.
- The Free plan has a 200-row-per-run allowance and a 10-run limit for this Actor; the stricter 50-row search limit still applies.
- Set **Maximum cost per run** (`maxTotalChargeUsd` in the API) to cap the total charge; a smaller allowance may reduce delivered rows.
- A zero-row run has no row charge, but still incurs its start fee.
- The Apify Free plan includes **$5.00** in monthly usage credit (about **1,666 rows** at `$0.003` per row across Free-plan runs capped at 200 rows per run).

Example: one search delivering 5 rows at 512 MB on the Free plan costs `5 × $0.003 + $0.005 = $0.020`, assuming one start event.

### Limitations

- One order covers one route and date set, with at most 50 offers; unsupported airport codes and past travel dates are refused.
- The form uses skyscanner.net in English, with economy fares in GBP for one adult and no choice of cabin, passenger count or direct-flight filter.
- Other Skyscanner domains, hotels, car hire and holiday packages are not offered.
- Offers reflect collection time, not live bookings or guaranteed fares, and some have no direct link.

- Detail links must be current HTTPS links on the supported hosts; relative links are rejected.
- Results can be partial. The requested row count, optional detail follow-ups and every optional field are not guaranteed.
- A plain (not graceful) abort stops the run immediately and delivers nothing.

## FAQ

**What information is in the Skyscanner flights file?**

Each row describes a flight offer, with the booking partner, airlines, route and travel dates. You get the cabin and displayed fare, plus a journey summary with flight times, stops and duration, for example a direct flight lasting 90 minutes. An offer link is included where one exists.

**What do I enter to order Skyscanner fares for a route?**

Enter codes such as lhr and edi or bkk and sin under From: airport code and To: airport code. Choose Round trip or One way under Trip type. Set Departure date at least three days after the day you place the order. Return date (round trip only) is optional, cannot be before departure and defaults to 7 days after departure for a round trip. Cabin, number of adults and direct-only flights are not order options.

**How many Skyscanner offers does one order return?**

At most 50 offers: one order covers one route and one set of dates, and one search returns up to 50 offers. Only public guest search on skyscanner.net in English with fares in GBP is read; other Skyscanner domains, car hire and packages are not covered. For other routes, place separate orders.

**How can a travel agent compare booking partners on one route?**

Order the route and dates, for example London Heathrow to Edinburgh round trip with 30 offers. Sort by fare to see the lowest displayed offer and compare booking partners. Filter by airline to keep the ones you want. To test dates, order the same route for other dates and compare the lowest offers.

**Are Skyscanner fares in the file live, and when do they arrive?**

Fares are collected after your order and reflect the moment of collection; a row is a displayed offer, not a booking or a fixed fare. Most orders arrive within 24–48 hours of payment and all within 72 hours; download the file from the order page. If the route shows fewer offers than you paid for, the amount for the missing rows is credited to your account balance automatically.

**Is it legal to scrape Skyscanner?**

This Actor collects public guest data. You are responsible for checking site terms and data-protection law; personal data needs a lawful basis.

**Why did my run end as ABORTED?**

Runs no longer pause as ABORTED when the timeout is too short; they end SUCCEEDED with partial results, as described above. ABORTED means the run was aborted. Use Abort gracefully to keep the rows collected so far and get a cursor.

**How many results can I get?**

Request 1–50 rows for one search. Availability, missing required fields and your cost allowance may produce fewer. Detail mode reads one supplied page rather than a new search.

**Why are some fields empty?**

A page may omit addresses, ratings, contact information or prices. Guest search listings generally lack partner phone numbers and emails; detail-page contacts are included only when published.

**Why do `leadAbsences` reasons look different from earlier runs?**

From November 2026 the reasons are English codes. Earlier runs returned Chinese-language labels; the table shows which new code each one became. stands for the English text in brackets. Field Earlier label (JSON-escaped) New value phones , emails , person on search cards and destination deals "\u672c\u7ad9\u65e0" not_on_list_page ( ) , for example not_on_list_page (the hotel search card shows no phone number) phones , emails , person on detail rows and on hotel search rows that read the hotel page "\u672c\u7ad9\u65e0" not_verified ( ) , for example not_verified (no contact person is read from the detail page) address on flight search cards and destination deals "\u672c\u7ad9\u65e0" not_on_list_page (flight search results show itineraries, not a street address) address on flight details "\u672c\u7ad9\u65e0" not_verified (no street address is read from the flight booking page) address on hotel search cards "\u672a\u9a8c\u8bc1" not_on_list_page (the hotel street address is on the detail page JSON-LD, not on the search card) address , empty address key in the hotel page JSON-LD "\u672c\u7ad9\u65e0" (hotel details), "\u672a\u9a8c\u8bc1" (search rows) Not on source: the hotel detail page JSON-LD Hotel node has an empty address key address , other hotel details and hotel search rows that read the hotel page "\u672c\u7ad9\u65e0" (hotel details), "\u672a\u9a8c\u8bc1" (search rows) not_verified ( ) , for example not_verified (the hotel detail page JSON-LD Hotel node has no address fields, so no street address was read) Only the empty address key case lists address as not_present in quality.missingFields ; earlier rows listed none.

**Can I scrape flights, hotels and cars in one run?**

No. Each run selects one service and target; run flights and hotels separately. Cars and packages are unavailable.

**Is this the official Skyscanner API?**

No. This is an independent Actor for public listings, not the official API or a booking service.

## Related travel sources

- [Agoda Stays | Hotel Prices, Guest Ratings & Review Counts](agoda-com.md)
- [Airbnb Stays | Stay Totals, Guest Ratings & Photos](airbnb-com.md)
- [Booking.com Hotels & Lodging | Nightly Rates & Ratings](booking-com.md)
- [Despegar Latin America Hotels | Prices, Scores & Reviews](despegar-com.md)
- [Expedia Hotels & Car Rentals | Rates, Ratings & Links](expedia-com.md)
- [Traveloka Hotel Stays | Nightly Rates, Stars & Reviews](traveloka-com.md)
- [Travelstart Flight Offers | Fares, Airlines & Baggage Rules](travelstart-com.md)
- [Trip.com Hotels | Prices, Ratings & Review Counts](trip-com.md)
- [TripAdvisor Places | Hotels, Restaurants & Attractions](tripadvisor-com.md)

_Generated 2026-11-30 from the live shop catalog, the Actor schemas and README, and the channel configs. Every link returned HTTP 200 when generated._
