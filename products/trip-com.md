# Trip.com Hotels | Prices, Ratings & Review Counts

**携程 Trip.com 酒店｜价格、评分与评价数**

Travel / 旅游出行 · Source: trip.com · Full web page: [https://kaneliu120.github.io/datasets/trip-com/](https://kaneliu120.github.io/datasets/trip-com/)

A spreadsheet of Trip.com hotel results for one city and your dates, one row per hotel with the price shown and its rating.

| | |
|---|---|
| Coverage | Trip.com hotel listings, prices, ratings, train routes and attraction offers across regional storefronts, one row per entity. |
| Collection modes | Hotels, Trains, Attractions |
| Row contract | 1 row = 1 entity. Each row is one Trip.com hotel result for the City, Check-in date and Check-out date you enter, such as Shanghai or Tokyo. |
| Output fields | 33 documented; free sample has 45 columns, collected 2026-11-26 |
| Order size | 1–100,000 rows per shop order (default 200) |

## Where to get it

| Channel | Link |
|---|---|
| OpenData Shop | [Order as CSV or Excel (English product page)](https://shop.opendata.best/products/trip-com-travel) |
| OpenData Shop | [中文商品页](https://shop.opendata.best/products/trip-com-travel?lang=zh) |
| Free sample | [Online sample preview](https://shop.opendata.best/samples/trip-com-travel) |
| Free sample | [Download the sample CSV (no login)](https://shop.opendata.best/samples/trip-com-travel.csv) |
| Claude | [Connect Claude to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-claude) |
| Gemini | [Connect Gemini CLI to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-gemini) |
| MCP gateway | [OpenAPI description of this source's MCP tool](https://ai.opendata.best/s/trip-com/openapi.json) |
| Apify Store | [Apify Actor trip-com-scraper](https://apify.com/lentic_clockss/trip-com-scraper) |
| x402 (USDC on Base) | [OpenAPI description, pay per row without an account](https://x402.opendata.best/s/trip-com/openapi.json) |
| RapidAPI | [RapidAPI listing (Travel and Events Data team)](https://rapidapi.com/opendata-best-travel-and-events-data/api/trip-com-hotels-trains-and-attractions-data) |
| APIHub.io gateway | [OpenAPI 3.0 description of the APIHub.io gateway](https://ah-trip-com.opendata.best/s/trip-com/openapi.json) |
| n8n | [n8n-nodes-opendata-actors (OpenData Catalog node, source trip-com)](https://www.npmjs.com/package/n8n-nodes-opendata-actors) |
| Wiki | [Encyclopedia article for this Actor / Worker](https://kaneliu120.github.io/wiki/actors/trip-com/) |
| Wiki | [Directory of all public Apify Actors and Workers](https://kaneliu120.github.io/wiki/apify-actors/) |
| Hugging Face | [Sample CSV on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/samples/trip-com-travel.csv) |
| Hugging Face | [Product documentation on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/products/trip-com.md) |
| Web page | [https://kaneliu120.github.io/datasets/trip-com/](https://kaneliu120.github.io/datasets/trip-com/) |

MCP endpoint for this source: `https://ai.opendata.best/s/trip-com/mcp` · all sources: `https://ai.opendata.best/mcp` (MCP clients only).

x402 pay-per-call endpoint: `https://x402.opendata.best/s/trip-com/v1/search` (402 quote, USDC on Base).

## Overview

You get a file with one row per hotel, read from public Trip.com search results for the city and stay dates you choose.

You can compare hotel names, displayed prices and guest scores. Star ratings, review counts and the number of room offers add context when available. Displayed prices and separate stay totals including taxes are included when published. Stay dates and destination details identify the search, and links let you review each hotel. Sponsored results are marked.

The file covers cities Trip.com recognizes by English name on www.trip.com, with prices in USD.

### What the file contains

- **Hotels and stay dates.** You get hotel names, your destination and stay dates, with links to the hotel pages.
- **Displayed prices and totals.** You can compare displayed USD prices and separate stay totals including taxes when published.
- **Ratings and room choices.** You get guest scores, with star ratings, review counts and room-offer counts when available, plus sponsored-result markers.

### What does Trip.com Scraper do?

Trip.com Scraper collects public travel listings from `trip.com`. Use the rows for price comparisons, destination research or scheduled checks. Each run searches one destination or region for one selected service; it does not accept a list of destinations.

- **Hotels:** choose `service: "hotels"` and enter `destination` or `regionId`.
- **Trains:** choose `service: "trains"` and enter `origin` and `destination`.
- **Attractions:** choose `service: "attractions"` and enter a destination. Rows may represent places or bookable offers, identified by `listingType`.
- **Optional details:** `enrichDetails` is off by default. It adds available hotel contact details or attraction offers to the existing row. Attraction offers are nested in `offers`, not delivered as additional rows by this option.

Flights, cars and packages are unavailable. Selecting them fails input validation.

### What data can you extract from Trip.com?

#### Fields shared by listing rows

| Field | Description | Example |
| --- | --- | --- |
| `service` | Selected travel service | `hotels` |
| `listingId` | Listing identifier when available | `1234567` |
| `listingType` | Kind of listing | `hotels` |
| `name` | Listing or offer name | `Example Riverside Hotel` |
| `url` | Listing or route link | `https://www.trip.com/hotels/detail/?hotelId=1234567` |
| `price` | Numeric price when shown | `89` |
| `priceDisplay` | Price text from the listing | `US$89` |
| `priceKind` | Meaning of the price | `nightly` |
| `currency` | Currency reported for the row | `USD` |
| `rating` | Source rating, when present | `8.6` |
| `reviewCount` | Review count, omitted when unknown | `2140` |
| `domain` | Regional Trip.com host | `www.trip.com` |
| `scrapedAt` | Collection timestamp | `2026-10-24T02:00:00Z` |

#### Hotel rows: `listingType: "hotels"`

| Field | Description | Example |
| --- | --- | --- |
| `phones` | Public hotel numbers, when available | `[{"value":"+1 555 0100"}]` |
| `emails` | Public hotel email addresses | `[{"value":"name@example.com"}]` |
| `address` | Structured hotel address | `{"locality":"Bangkok"}` |
| `geo` | Coordinates, when available | `{"lat":13.75,"lng":100.5}` |
| `org` | Hotel organization identity | `{"name":"Example Riverside Hotel"}` |

#### Train rows: `listingType: "trains"`

| Field | Description | Example |
| --- | --- | --- |
| `carrier` | Train operator | `Example Rail` |
| `departStation` | Departure station | `Tokyo` |
| `arriveStation` | Arrival station | `Kyoto` |
| `departTime` | Published departure time | `09:00` |
| `arriveTime` | Published arrival time | `11:15` |
| `duration` | Published journey duration | `2h 15m` |

#### Attraction rows: `listingType: "attractions"`

| Field | Description | Example |
| --- | --- | --- |
| `image` | Listing image URL | `https://example.com/attraction.jpg` |
| `sourceStatus` | Status shown by Trip.com, not a booking guarantee | `Open` |
| `offers` | Up to eight offers when detail enrichment succeeds | `[]` |
| `offerCount` | Number of detail offers found before the eight-offer limit | `3` |

#### Attraction offer rows: `listingType: "attractions_offer"`

These can appear directly among attraction search results. They count as rows like other listings.

| Field | Description | Example |
| --- | --- | --- |
| `listingType` | Distinguishes an offer from a place | `attractions_offer` |
| `name` | Tour, ticket or other offer name | `Example city tour` |
| `priceKind` | Price category | `ticket` |

Fields vary by service and source availability. Contact details are not guaranteed. Ratings retain the source scale; do not assume every service uses the same scale.

### How to scrape Trip.com

1. Open Trip.com Scraper in Apify Console.
2. Fill `destination`, for example `Bangkok`, and choose `service`.
3. Set `maxResults` to `3` for a small first run.
4. Click **Start** and wait for completion.
5. Open the dataset and download your rows or read them through the API.

An empty JSON input starts the form's Bangkok hotel example, capped at 3 rows. It is a normal billed run, not a free preview. Filling `destination` or `regionId` selects the destination search automatically; `service` still chooses hotels, trains or attractions and defaults to `hotels`.

#### Hotels

Enter a city name or a numeric Trip.com `regionId`; Bangkok is `359`. If both are supplied, keep them consistent. Without stay dates, the Actor selects check-in 21 days from today and a two-night stay. Explicit `checkin` and `checkout` use `YYYY-MM-DD`; past check-in dates are rejected.

#### Trains

Provide both `origin` and `destination`, such as Tokyo to Kyoto. Results depend on Trip.com publishing that route. `departureDate` is accepted, but it does not reliably filter the published route offers to that date. Confirm dates and fares on Trip.com before booking.

#### Attractions

Enter a destination such as Singapore. The results can mix attractions and offers such as tours, tickets or travel products. Enable `enrichDetails` if you also need available offers attached to attraction rows.

### What you can do with it

- Sort by displayed price to compare hotels for the same dates.
- Compare guest scores alongside review counts.
- Filter out sponsored results to compare the remaining hotels.

### Why use this Trip.com scraper?

- **Pay per delivered row.** Row charges apply to rows written to the dataset, not unsuccessful searches. The start fee still applies.
- **Keep partial results.** A run that reaches its timeout delivers the rows collected so far and gives you a cursor to continue.
- **Understand failures.** Check the status message and `ERROR_SUMMARY` for failures, or `RUN_SUMMARY` for completed searches, empty results and capacity limits.
- **Keep missing data missing.** Unavailable prices and contacts remain empty, null or absent rather than being invented.
- **Compare markets.** Set the domain, currency and locale explicitly for repeatable comparisons.
- **No proxy setup.** You do not need to set up proxies.

## 中文说明

每条是一家与你填写的“城市”“入住日期”和“退房日期”匹配的 Trip.com 酒店结果，例如 Shanghai 或 Tokyo。你可以比较显示的价格和住客反馈，并通过链接查看酒店。

你会得到一份文件，每条对应一家酒店，内容来自所选城市和住宿日期的 Trip.com 公开搜索结果。

你可以比较酒店名称、显示的价格和住客评分。有提供时，星级、评价数和客房报价数量会提供更多参考。页面显示的价格与单列的含税住宿总价在公开发布时提供。住宿日期和目的地详情标明搜索条件，链接便于查看每家酒店。付费推广结果会标记。

文件覆盖 www.trip.com 上可用英文名称识别的城市，价格以 USD 计。

- **酒店与住宿日期**：你会得到酒店名称、目的地和住宿日期，以及酒店页面链接。
- **显示价格与总价**：你可以比较公开发布的 USD 显示价格和单列的含税住宿总价。
- **评分与客房选择**：你会得到住客评分，以及有提供时的星级、评价数和客房报价数量，并附付费推广结果标记。

**用法**

- 按显示的价格排序，比较相同日期的酒店。
- 结合评价数量一起比较住客评分。
- 筛除付费推广结果，比较其余酒店。

**限制**

- 用英文填写城市，入住日期须至少晚于下单当天 3 天，退房日期须晚于入住日期。
- 不提供机票、火车票、租车、景点、星级筛选或区域域名切换。
- 不含住客记录、会员登录、酒店私人联系方式和预订，会员专享价可能不同。
- 每个订单可选 1 至 100,000 条，公开价格反映采集时情况。

## Input parameters

All 22 parameters of the Apify Actor `lentic_clockss/trip-com-scraper` (from its input schema).

| Parameter | Title | Type | Default / allowed | What it does |
|---|---|---|---|---|
| `destination` | Destination | string | — | City or region to search, for example Bangkok or Tokyo. Leave it empty if you fill in City ID. |
| `regionId` | City ID | string | — | Optional Trip.com city id (for example Bangkok = 359). Use it instead of Destination, or together with it for more precise hotel results. |
| `service` | Travel service | string | default `"hotels"`; one of `hotels`, `trains`, `attractions` | Choose hotels, trains or attractions. Flights, cars and packages are not available. |
| `maxResults` | Max results per search | integer | default `70`; 1–500 | Maximum rows for this destination or region, from 1 to 500 (default 70); delivery also stops at your maximum run cost. Free Apify plan users are limited to 200 rows per run and 10 runs of this Actor. |
| `checkin` | Check-in date | string | — | Hotels: check-in date (year-month-day). Leave empty to search 21 days from today. |
| `checkout` | Check-out date | string | — | Hotels: check-out date (year-month-day). Leave empty for a two-night stay. |
| `adults` | Adults | integer | default `2`; 1–10 | Number of adult travelers |
| `children` | Children | integer | default `0`; 0–10 | Number of children |
| `rooms` | Rooms | integer | default `1`; 1–10 | Number of hotel rooms |
| `departureDate` | Train departure date | string | — | Optional train search date in YYYY-MM-DD format. Published route offers are not guaranteed to match this date. |
| `domain` | Trip.com Domain | string | default `"www.trip.com"` | Regional Trip.com host (e.g. www.trip.com, ph.trip.com, uk.trip.com, jp.trip.com). |
| `currency` | Currency | string | default `"USD"` | Requested currency code, such as USD or GBP. Set it explicitly when changing regional domains. |
| `locale` | Locale | string | default `"en_US"` | Language setting, such as en_US or en_GB. Set it explicitly when changing regional domains. |
| `sort` | Hotel sorting | string | default `"RECOMMENDED"` | Hotel result ordering preference, such as RECOMMENDED. Available ordering depends on the selected search. |
| `includeSponsored` | Include Sponsored Ads | boolean | default `false` | Include sponsored ad cards in results |
| `enrichDetails` | Include listing details | boolean | default `false` | Add available public hotel contacts and address details, or attach available attraction offers to the listing row. Off by default; additional details are not guaranteed. |
| `proxyCountry` | Search country | string | default `""` | Optional two-letter country code for the search, such as US or GB. Leave empty to use the country associated with the regional domain. |
| `workerBaseUrl` | Developer test setting | string | default `""` | Leave empty. Used only by the developer for testing. |
| `origin` | Train origin | string | — | Departure city for a train route, such as Tokyo. Use with destination and service set to trains. |
| `returnDate` | Return date (reserved) | string | — | Reserved setting. Leave empty for the supported travel services. |
| `tripType` | Trip type (reserved) | string | default `"oneway"`; one of `oneway`, `roundtrip` | Reserved setting. Keep the default for the supported travel services. |
| `cursor` | Continue from cursor | string | — | Continue a run that stopped at its time limit or was aborted gracefully: paste RUN_SUMMARY.nextCursor from that run and keep the rest of the input the same. A cursor works once and is valid for 6 hours. Usually leave empty. |

### Example input

**Example input**

```json
{
  "service": "hotels",
  "destination": "Bangkok",
  "regionId": "359",
  "maxResults": 3
}
```

**Example input**

```json
{
  "service": "trains",
  "origin": "Tokyo",
  "destination": "Kyoto",
  "maxResults": 3
}
```

**Example input**

```json
{
  "service": "attractions",
  "destination": "Singapore",
  "enrichDetails": true,
  "maxResults": 3
}
```

## Output fields

| Field | Type | Title | Description |
|---|---|---|---|
| `source` | string | Source | Always 'trip.com'. |
| `service` | string | Service | Travel service: hotels, trains or attractions. |
| `listingId` | string | Listing ID | Stable id (hotel id / offer id when available). |
| `name` | string | Name | Listing or offer name. |
| `domain` | string | Domain | Trip.com regional host used for the search. |
| `destination` | string | Destination | Search destination echoed from input. |
| `origin` | string | Origin | Departure city supplied for a train search, when applicable. |
| `url` | string | URL | Listing or search-result URL. |
| `price` | number \| null | Price | Parsed primary price amount when available. |
| `priceDisplay` | string | Price display | Raw price text from the card. |
| `currency` | string \| null | Currency | ISO currency code as reported by the source; null when the source carries none. |
| `rating` | number \| null | Rating | Guest rating when present. |
| `reviewCount` | integer | Review count | Number of reviews when present. |
| `country` | string | Country | Country of the listing when Trip.com supplies it. This may differ from the country selected for the search. |
| `proxyCountry` | string | Search country | Two-letter country code used for the search, not necessarily the country of the listing. |
| `listingType` | string | Listing type | Row subtype within the service (e.g. attractions vs attractions_offer). |
| `priceKind` | string \| null | Price kind | Meaning of the primary price: nightly for hotels, ticket for attractions or oneWay for trains. |
| `carrier` | string | Carrier | Train operator name for trains rows. |
| `departStation` | string | Departure station | Train departure station name. |
| `arriveStation` | string | Arrival station | Train arrival station name. |
| `sourceLayer` | string | Source reference | Source reference included with the row. Include it when reporting a data problem. |
| `sponsored` | boolean | Sponsored | True when the card is a sponsored ad. |
| `scrapedAt` | string | Scraped at | ISO timestamp when the row was collected. |
| `phones` | array | Phones | Public hotel phone numbers when available. May remain empty when listing details are not requested or not shown. |
| `emails` | array | Emails | Public hotel email addresses when available. May remain empty when listing details are not requested or not shown. |
| `address` | object \| null | Address | Structured listing address when available. The unit field holds a street or door number when identified. |
| `geo` | object \| null | Coordinates |  |
| `person` | object \| null | Person | Named contact fields when available. Empty values do not imply that a contact exists. |
| `org` | object \| null | Organization | Hotel organization name and identifier when available. |
| `web` | object \| null | Web | Hotel-owned website and social profiles. Trip.com platform links are excluded. |
| `leadSource` | string \| null | Lead source |  |
| `leadReveal` | string \| null | Lead reveal |  |
| `leadAbsences` | object | Lead absences | Reasons for missing contact fields, such as not shown on the site, access restricted, or not verified. |

## Sample preview

All 3 rows of the free sample, one column per line; personal contact columns removed and emails masked. [Full sample CSV](https://shop.opendata.best/samples/trip-com-travel.csv)

| Column | Row 1 | Row 2 | Row 3 |
|---|---|---|---|
| `source` | trip.com | trip.com | trip.com |
| `service` | hotels | hotels | hotels |
| `listingId` | 425174 | 115585710 | 76482502 |
| `listingType` | hotels | hotels | hotels |
| `name` | MaxX By Steigenberger on the Bund Shanghai | Regent Shanghai on The Bund | Shanghai Hyakumangoku Onsen Hotel |
| `type` | hotels | hotels | hotels |
| `status` |  |  |  |
| `country` | 1 | 1 | 1 |
| `proxyCountry` | US | US | US |
| `authority` | www.trip.com | www.trip.com | www.trip.com |
| `domain` | www.trip.com | www.trip.com | www.trip.com |
| `destination` | Shanghai | Shanghai | Shanghai |
| `origin` |  |  |  |
| `regionId` |  |  |  |
| `checkin` | 2027-01-15 | 2027-01-15 | 2027-01-15 |
| `checkout` | 2027-01-17 | 2027-01-17 | 2027-01-17 |
| `departureDate` |  |  |  |
| `returnDate` |  |  |  |
| `url` | https://www.trip.com/hotels/detail/?cityId=2&hotelId=425174 | https://www.trip.com/hotels/detail/?cityId=2&hotelId=115585710 | https://www.trip.com/hotels/detail/?cityId=2&hotelId=76482502 |
| `listingUrl` | https://www.trip.com/hotels/detail/?cityId=2&hotelId=425174 | https://www.trip.com/hotels/detail/?cityId=2&hotelId=115585710 | https://www.trip.com/hotels/detail/?cityId=2&hotelId=76482502 |
| `price` | 184 | 429 | 128 |
| `priceKind` | unknown | unknown | unknown |
| `totalPrice` | 389.4 | 909.02 | 272.32 |
| `priceDisplay` | $184 | $429 | $128 |
| `currency` | USD | USD | USD |
| `rating` | 9.6 | 9.3 | 9.4 |
| `sponsored` | false | false | false |
| `locale` | en-US | en-US | en-US |
| `scrapedAt` | 2026-11-26T00:06:54Z | 2026-11-26T00:06:54Z | 2026-11-26T00:06:54Z |
| `address` | {"street":null,"unit":null,"locality":null,"region":null,"postalCode":null,"cou… | {"street":null,"unit":null,"locality":null,"region":null,"postalCode":null,"cou… | {"street":null,"unit":null,"locality":null,"region":null,"postalCode":null,"cou… |
| `geo` |  |  |  |
| `org` | {"name":"MaxX By Steigenberger on the Bund Shanghai","id":"425174"} | {"name":"Regent Shanghai on The Bund","id":"115585710"} | {"name":"Shanghai Hyakumangoku Onsen Hotel","id":"76482502"} |
| `web` | {"website":null,"socials":[]} | {"website":null,"socials":[]} | {"website":null,"socials":[]} |
| `leadSource` | search | search | search |
| `leadReveal` | absent | absent | absent |
| `leadAbsences` | {"phones":"not_on_list_page (hotel list card has no phone; Hotel Detail enrich … | {"phones":"not_on_list_page (hotel list card has no phone; Hotel Detail enrich … | {"phones":"not_on_list_page (hotel list card has no phone; Hotel Detail enrich … |
| `reviewCount` | 12162 | 2277 | 3907 |
| `priceTotal` | $389.40 | $909.02 | $272.32 |
| `sourceStatus` | 1 | 1 | 1 |
| `sourceLayer` | fetchHotelList | fetchHotelList | fetchHotelList |
| `sourceHotelId` | 425174 | 115585710 | 76482502 |
| `cityId` | 2 | 2 | 2 |
| `star` | 5 | 5 | 5 |
| `roomOfferCount` | 1 | 1 | 1 |
| `priceExplanation` | Total price: $389 1 room × 2 nights incl. taxes & fees | Total price: $909 1 room × 2 nights incl. taxes & fees | Total price: $272 1 room × 2 nights incl. taxes & fees |

Displayed prices and stay totals including taxes are separate; the displayed price period may be unspecified, and member-only prices may differ.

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
Use the OpenData MCP server to collect Trip.com Hotels data. Request: City: Shanghai; Check-in date: 2027-01-15; Check-out date: 2027-01-17. Return up to 20 rows (one row per entity) as a table with these columns: source, service, listingId, listingType, name, type, status, country, proxyCountry, authority. Tell me how many rows were delivered and what they cost before showing them.
```

**Prompt to analyse the CSV**

```text
I attached a CSV export of Trip.com Hotels (45 columns, one row per entity). Sort by displayed price to compare hotels for the same dates. Compare guest scores alongside review counts. Filter out sponsored results to compare the remaining hotels. Use only the values in the file and point out empty columns instead of guessing. Note: Displayed prices and stay totals including taxes are separate; the displayed price period may be unspecified, and member-only prices may differ.
```

## n8n, Clay and Make

All three run `lentic_clockss/trip-com-scraper` with your Apify token; cap spending with `maxTotalChargeUsd`.

**Apify API**

```bash
curl -X POST "https://api.apify.com/v2/acts/lentic_clockss~trip-com-scraper/run-sync-get-dataset-items?maxTotalChargeUsd=1" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"service": "hotels", "destination": "Bangkok", "regionId": "359", "maxResults": 3}'
```

**n8n**: Apify node ([integration docs](https://docs.apify.com/platform/integrations/n8n)) → *Run an Actor and get dataset* → Actor `lentic_clockss/trip-com-scraper` → paste the example input. Or the [n8n-nodes-opendata-actors](https://github.com/kaneliu120/n8n-nodes-opendata-actors) community node with *Max Total Charge (USD)* (`maxTotalChargeUsd`, default $1).

**Clay**: *Run Apify Actor* ([Clay × Apify](https://www.clay.com/integrations/data-provider/apify)); replace the `{{…}}` placeholder with a column reference.

```json
{
  "actorId": "lentic_clockss/trip-com-scraper",
  "input": {
    "service": "hotels",
    "destination": "{{Destination}}",
    "regionId": "359",
    "maxResults": 3
  }
}
```

**Make**: Apify *Run an Actor* ([integration docs](https://docs.apify.com/platform/integrations/make)) with *Run synchronously* → *Get Dataset Items* (`defaultDatasetId`) → Google Sheets / CRM.

## Pricing, billing and limits

- One delivered row = one billable unit on every channel. A confirmed empty result, an input error, a source failure or a timeout creates no billable rows.
- OpenData Shop: first 1,000 rows $5.00 per 1,000, additional rows $3.00 per 1,000, $1.00 minimum. Missing rows are credited to your account balance automatically ([refund policy](https://shop.opendata.best/pages/refund)).
- Apify: $0.003 per delivered row (Free plan) plus a $0.005 start event per GB of memory.
- MCP gateway: $0.005 per delivered row (prepaid OpenData balance).
- x402: $0.005 per delivered row in USDC on Base.

### How much does it cost to scrape Trip.com?

The Actor uses pay-per-event pricing. Platform usage is included in these prices.

| Apify plan | Start event | Price per row | Price per 1,000 rows |
| --- | --- | --- | --- |
| Free | $0.005 | $0.003 | $3.00 |
| Starter | $0.005 | $0.003 | $3.00 |
| Scale | $0.005 | $0.0026 | $2.60 |
| Business | $0.005 | $0.0022 | $2.20 |
| Platinum | $0.005 | $0.0020 | $2.00 |
| Diamond | $0.005 | $0.0016 | $1.60 |

The start event is memory-scaled: one event per GB, with a minimum of one event. At the default **512 MB**, the start charge is **$0.005**.

- `maxResults` limits rows for the one destination or region in this run. The default is 70 and the maximum is 500. All delivered listing types share the limit.
- Free Apify plan users are limited to 200 rows per run and 10 runs of this Actor.
- The whole run stops at your **Maximum cost per run** setting (`maxTotalChargeUsd` in the API); set it in run options, not the input JSON.
- The Apify Free plan includes **$5.00** in monthly usage credit (about **1,666 rows** at `$0.003` per row across Free-plan runs capped at 200 rows per run).

Example: one Bangkok search delivering 3 rows at 512 MB on the Free plan costs **$0.005 + 3 × $0.003 = $0.014**. Fewer delivered rows mean fewer row charges. A zero-row run can still incur the start charge.

### Limitations

- Enter a city in English, with check-in at least three days after the day you place the order and check-out after check-in.
- Flights, trains, car rentals, attractions, star-level filters and regional domain switches are not offered.
- Guest records, loyalty logins, private hotel contacts and reservations are excluded, and member-only prices may differ.
- You can order 1 to 100,000 rows, with public prices reflecting collection time.

- One service and one destination per run; use separate runs for multiple destinations or regional comparisons.
- Train results require a published route, and requested departure dates do not guarantee date-specific fares.
- Attractions may include travel products rather than only physical places.
- Detail enrichment can take longer and may leave contact or offer fields empty.
- Prices and availability can change; displayed listings are not confirmed bookings or final checkout totals.
- No guaranteed row count or complete market coverage.
- A plain (not graceful) abort stops the run immediately and delivers nothing.

## FAQ

**What information is in the Trip.com travel file?**

Each row describes a hotel with its name, destination, stay dates and listing link. You can compare displayed prices in USD and guest scores, with star ratings, review counts and room-offer counts when available. A separate total for the stay including taxes is included when published. Sponsored results are marked. The sample on this page shows the exact column names.

**What do I enter to order Trip.com data?**

Enter a destination city in English, such as Shanghai or Tokyo, with your check-in and check-out dates. Pick a check-in date at least 3 days after your order and a check-out date after it. Flights, trains and other travel services are not part of this product.

**Does the Trip.com hotel file include guest or booking details?**

No. Rows carry public hotel names, prices, ratings and review counts only; guest names, personal booking data and reservations are excluded. Results cover the cities Trip.com can find by name, with public rates at query time, and member-only rates may differ. An order can ask for 1 to 100,000 rows.

**Can I compare Shanghai hotel prices on Trip.com?**

Yes. Order Shanghai for your dates and sort the rows by price, then compare guest scores and review counts to see which hotels guests rate well for the money. For a second city, such as Tokyo, place another order with the same dates and compare the two files.

**When is a Trip.com order delivered?**

Search results are read after payment and reflect the public rates at that moment. Most orders arrive within 24–48 hours and every order within 72 hours of payment; download the file from the order page. If the city shows fewer results than the rows you paid for, the amount for the missing rows is credited to your account balance automatically.

**Is it legal to scrape Trip.com?**

This unofficial Actor collects public data and is not affiliated with Trip.com. You are responsible for complying with the site's terms and applicable data-protection law. Processing personal data requires a lawful basis; public availability does not remove that responsibility.

**Why did my run end as ABORTED?**

Runs no longer pause as ABORTED when the timeout is too short; they end SUCCEEDED with partial results, as described above. ABORTED means the run was aborted. Use Abort gracefully to keep the rows collected so far and get a cursor.

**How many results can I get?**

Request 1–500 rows for one search. The default is 70, while the form example uses 3. Free-plan and spending limits may reduce delivery, and the source may contain fewer matching rows.

**Why are some fields empty?**

Trip.com does not show every price, rating or contact field for every listing. Detail enrichment is optional and may not return additional data. A missing reviewCount is omitted, not replaced with zero.

**Which regional domains can I use?**

Configured hosts include www.trip.com , us.trip.com , uk.trip.com , ph.trip.com , sg.trip.com , jp.trip.com , kr.trip.com , hk.trip.com , tw.trip.com , my.trip.com , th.trip.com , id.trip.com , in.trip.com , au.trip.com , de.trip.com , fr.trip.com , es.trip.com , it.trip.com , nl.trip.com , ca.trip.com , mx.trip.com , br.trip.com and ae.trip.com . Coverage varies by service. Set currency and locale yourself; choosing a domain does not replace their input defaults.

**Does this scrape the mainland Ctrip site?**

No. The documented targets are Trip.com regional hosts, not ctrip.com .

**Do I need a Trip.com login or official API key?**

No Trip.com login or official Trip.com API key is required. You need an Apify account to run the Actor and an Apify token for API access.

## Related travel sources

- [Agoda Stays | Hotel Prices, Guest Ratings & Review Counts](agoda-com.md)
- [Airbnb Stays | Stay Totals, Guest Ratings & Photos](airbnb-com.md)
- [Booking.com Hotels & Lodging | Nightly Rates & Ratings](booking-com.md)
- [Despegar Latin America Hotels | Prices, Scores & Reviews](despegar-com.md)
- [Expedia Hotels & Car Rentals | Rates, Ratings & Links](expedia-com.md)
- [Skyscanner Flight Offers | Fares, Airlines & Partners](skyscanner-net.md)
- [Traveloka Hotel Stays | Nightly Rates, Stars & Reviews](traveloka-com.md)
- [Travelstart Flight Offers | Fares, Airlines & Baggage Rules](travelstart-com.md)
- [TripAdvisor Places | Hotels, Restaurants & Attractions](tripadvisor-com.md)

_Generated 2026-11-30 from the live shop catalog, the Actor schemas and README, and the channel configs. Every link returned HTTP 200 when generated._
