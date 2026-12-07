# Expedia Hotels & Car Rentals | Rates, Ratings & Links

**Expedia 酒店与租车｜价格、评分与链接**

Travel / 旅游出行 · Source: expedia.com · Full web page: [https://kaneliu120.github.io/datasets/expedia-com/](https://kaneliu120.github.io/datasets/expedia-com/)

A spreadsheet of Expedia search results for one destination, one row per hotel or rental car offer with prices and links. Ratings and review counts apply to hotels.

| | |
|---|---|
| Coverage | Expedia hotel stays, flights, rental cars, vacation packages and activities across regional Expedia domains, one row per entity. |
| Collection modes | Hotels, Flights, Cars, Packages, Activities |
| Row contract | 1 row = 1 entity. Each row is one hotel or rental car offer shown in Expedia search results. |
| Output fields | 84 documented; free sample has 39 columns, collected 2026-11-26 |
| Order size | 1–100,000 rows per shop order (default 200) |

## Where to get it

| Channel | Link |
|---|---|
| OpenData Shop | [Order as CSV or Excel (English product page)](https://shop.opendata.best/products/expedia-travel-list) |
| OpenData Shop | [中文商品页](https://shop.opendata.best/products/expedia-travel-list?lang=zh) |
| Free sample | [Online sample preview](https://shop.opendata.best/samples/expedia-travel-list) |
| Free sample | [Download the sample CSV (no login)](https://shop.opendata.best/samples/expedia-travel-list.csv) |
| Claude | [Connect Claude to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-claude) |
| Gemini | [Connect Gemini CLI to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-gemini) |
| MCP gateway | [OpenAPI description of this source's MCP tool](https://ai.opendata.best/s/expedia-com/openapi.json) |
| Apify Store | [Apify Actor expedia-scraper](https://apify.com/lentic_clockss/expedia-scraper) |
| x402 (USDC on Base) | [OpenAPI description, pay per row without an account](https://x402.opendata.best/s/expedia-com/openapi.json) |
| RapidAPI | [RapidAPI listing (Travel and Events Data team)](https://rapidapi.com/opendata-best-travel-and-events-data/api/expedia-hotels-flights-cars-and-activities-data) |
| APIHub.io gateway | [OpenAPI 3.0 description of the APIHub.io gateway](https://ah-expedia-com.opendata.best/s/expedia-com/openapi.json) |
| n8n | [n8n-nodes-opendata-actors (OpenData Catalog node, source expedia-com)](https://www.npmjs.com/package/n8n-nodes-opendata-actors) |
| Wiki | [Encyclopedia article for this Actor / Worker](https://kaneliu120.github.io/wiki/actors/expedia-com/) |
| Wiki | [Directory of all public Apify Actors and Workers](https://kaneliu120.github.io/wiki/apify-actors/) |
| Hugging Face | [Sample CSV on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/samples/expedia-travel-list.csv) |
| Hugging Face | [Product documentation on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/products/expedia-com.md) |
| Web page | [https://kaneliu120.github.io/datasets/expedia-com/](https://kaneliu120.github.io/datasets/expedia-com/) |

MCP endpoint for this source: `https://ai.opendata.best/s/expedia-com/mcp` · all sources: `https://ai.opendata.best/mcp` (MCP clients only).

x402 pay-per-call endpoint: `https://x402.opendata.best/s/expedia-com/v1/search` (402 quote, USDC on Base).

## Overview

You get a file with one row per hotel or rental car offer, read from public Expedia search results for your destination and dates.

You can compare prices and currencies and follow links to the offers. Hotel rows show nightly rates and totals for the stay, alongside guest ratings and review counts. Addresses, amenities and stay rules add context. Rental car rows show the rental company, car type and total price. The file marks sponsored results when included.

Coverage spans 21 regional Expedia country sites, with prices in the chosen site's currency.

### What the file contains

- **Hotels and rental cars.** You can see hotel or car offer names, the destination, country site and links back to Expedia.
- **Prices for your dates.** You can compare currency and price text, with nightly rates and stay totals for hotels or total prices and rental companies for cars.
- **Hotel reviews and stay details.** You can compare hotel ratings and review counts, and read addresses, amenities and stay rules.
- **Dates and sponsored results.** You can see the requested stay dates and whether included results are sponsored; rental car rows leave hotel ratings and review counts empty.

### What does Expedia Scraper do?

Expedia Scraper collects travel search offers for price comparisons, availability research and scheduled monitoring. Each row represents one offer or entity, identified by `rowType` and `id`. Choose one service and one destination or route per run.

- **Hotels:** destination searches with stay dates and room counts.
- **Flights:** one-way or round-trip searches with an origin and destination.
- **Cars:** rental searches with pickup destination and dates.
- **Packages:** flight-and-hotel offers with an origin and stay destination.
- **Activities:** things to do at a destination.

Cruises are unavailable. Supported regional hosts are `www.expedia.com`, `www.expedia.co.uk`, `www.expedia.ca`, `www.expedia.com.au`, `www.expedia.de`, `www.expedia.fr`, `www.expedia.it`, `www.expedia.es`, `www.expedia.nl`, `www.expedia.ie`, `www.expedia.co.jp`, `www.expedia.com.sg`, `www.expedia.com.hk`, `www.expedia.com.tw`, `www.expedia.com.my`, `www.expedia.co.th`, `www.expedia.co.id`, `www.expedia.co.in`, `www.expedia.com.mx`, `www.expedia.com.br` and `www.expedia.com.ar`. Hotels are available only on `www.expedia.com`, `www.expedia.ca`, `www.expedia.de` and `www.expedia.com.hk`; a hotel search on any other host stops at once with an input error and no row charges. Coverage of the other services varies by market; an accepted domain does not guarantee offers for every search.

### What data can you extract from Expedia?

The shared fields apply across row types. Service-specific tables describe additional fields when Expedia provides them. Examples illustrate the format, not live quotes.

#### Shared fields

| Field | Description | Example |
| --- | --- | --- |
| `rowType` | Entity type | `hotel` |
| `id` | Entity identifier, used with `rowType` | `12345678` |
| `listingId` | Listing identifier; flight identifiers are generated | `12345678` |
| `name` | Listing or offer name | `Example Downtown Hotel` |
| `url` | Offer page; flights use the search page | `https://www.expedia.com/Hotel-Search` |
| `price` | Main displayed price; meaning depends on service | `189` |
| `priceDisplay` | Price text as displayed | `$189 nightly` |
| `currency` | Price currency | `USD` |
| `rating` | Guest rating, generally out of ten | `8.8` |
| `reviewCount` | Number of reviews shown | `1240` |
| `sponsored` | Whether the offer is an advertisement | `false` |
| `domain` | Regional Expedia host searched | `www.expedia.com` |
| `destination` | Search destination | `Austin` |
| `country` | Country explicitly supplied with details, not the search market | `US` |
| `scrapedAt` | Collection timestamp | `2026-10-24T08:00:00+00:00` |

#### Hotel rows: `hotel`

| Field | Description | Example |
| --- | --- | --- |
| `priceNightly` | Explicit nightly price, as a number or text | `189` |
| `totalPrice` | Numeric stay total when available | `420` |
| `starRating` | Property star rating | `4` |
| `address` | Available city, postal code and country; not necessarily a street address | `Austin, US` |
| `amenities` | Up to 40 amenity descriptions | `["Free WiFi"]` |
| `needToKnow` | Available hotel policy text | `["Check-in starts at 3 PM"]` |

#### Flight rows: `flight`

| Field | Description | Example |
| --- | --- | --- |
| `airline` | Carrier name | `Example Airline` |
| `departTime` | Displayed local departure time | `8:00am` |
| `arriveTime` | Displayed local arrival time | `11:15am` |
| `originAirport` | Departure airport | `JFK` |
| `destAirport` | Arrival airport | `LAX` |
| `stops` | Displayed stop count | `Nonstop` |
| `priceBasis` | Explicit one-way or round-trip fare basis | `oneway_per_traveler` |

#### Car rows: `car`

| Field | Description | Example |
| --- | --- | --- |
| `supplierName` | Rental supplier | `Example Rentals` |
| `priceTotal` | Rental total when shown | `$180 total` |

For cars, `price` is the displayed daily rate, not the rental total.

#### Package rows: `package`

| Field | Description | Example |
| --- | --- | --- |
| `price` | Flight-and-hotel package price per traveler | `650` |
| `totalPrice` | Package total for all travelers | `1300` |

#### Activity rows: `activity`

| Field | Description | Example |
| --- | --- | --- |
| `supplierName` | Activity operator | `Example Tours` |
| `duration` | Displayed activity duration | `2 hours` |
| `freeCancellation` | Cancellation flag or text, when supplied | `true` |
| `address` | Meeting or redemption location, when available | `Visitor center` |

Activity `price` is the displayed starting price. Optional values can be absent or empty.

### How to scrape Expedia

1. Open Expedia Scraper in Apify Console.
2. Choose `service`, then enter `destination`; add `origin` for flights or packages.
3. Set `maxResults` to `3` for a small first run and review your dates.
4. Click **Start** and wait for completion.
5. Download the dataset or retrieve its rows through the API.

An empty input starts the prefilled hotel example for `Tulsa, OK`, limited to three rows. Normal start and row charges apply. Entering only `destination` or `regionId` uses hotels; the Actor does not infer flights or packages from an origin. Select those services explicitly.

#### Hotels

Use `destination`, optionally with a numeric Expedia `regionId`. Empty stay dates mean check-in 21 days ahead and checkout two days later. Keep `domain` on `www.expedia.com`, `www.expedia.ca`, `www.expedia.de` or `www.expedia.com.hk`; other hosts are refused for hotels.

#### Flights

Set `service` to `flights` with both `origin` and `destination`. Empty departure dates mean 28 days ahead. For `tripType` set to `roundtrip`, an empty return date means seven days after departure.

#### Cars

Set `service` to `cars`, enter the pickup destination and use `checkin` and `checkout` for rental dates. Empty dates use the same two-day window as hotels.

#### Packages

Set `service` to `packages`, supply `origin` and `destination`, and choose stay dates. Prices describe a flight-and-hotel package, not a hotel-only stay.

#### Activities

Set `service` to `activities` and enter a destination. This search does not use a stay-date window.

### What you can do with it

- Sort by nightly price to compare hotel rates for the same dates.
- Compare hotel ratings alongside the number of reviews.
- Filter out sponsored results to compare regular hotel listings.

### Why use this Expedia scraper?

- **Row-based billing:** pay for rows written to the dataset, plus the start fee, rather than pages attempted.
- **Useful partial output:** a run that reaches its timeout delivers the rows collected so far and gives you a cursor to continue.
- **Clear limits:** missing optional data stays empty rather than being invented; rows without a usable name, identifier or numeric price are skipped.
- **Repeatable comparisons:** keep destination, dates, party size and currency consistent across scheduled runs.
- **No proxy setup:** you do not need to set up proxies.

## 中文说明

每条是一项 Expedia 搜索结果中的酒店或租车报价。在“搜索内容”选择“酒店”或“租车”，填写“目的地城市或区域”，还可选择日期和“Expedia 国家站”。

你会得到一份文件，每条是一项酒店或租车报价，来自 Expedia 对你所选目的地和日期的公开搜索结果。

你可以比较价格和币种，通过链接查看报价。酒店条目含每晚价格和住宿总价，以及住客评分和评价数量，还提供地址、设施和入住规则供参考。租车条目含租车公司、车型和总价。文件包含赞助结果时会作出标记。

覆盖 21 个 Expedia 地区国家站，价格使用所选站点的币种。

- **酒店与租车**：你可以查看酒店或租车报价名称、目的地、国家站和通向 Expedia 的链接。
- **所选日期的价格**：你可以比较币种和价格原文，酒店含每晚价格和住宿总价，租车含总价和租车公司。
- **酒店评价与住宿详情**：你可以比较酒店评分和评价数量，阅读地址、设施和入住规则。
- **日期与赞助结果**：你可以查看所要求的住宿日期及所含结果是否为赞助内容；租车条目的酒店评分和评价数量留空。

**用法**

- 按每晚价格排序，比较相同日期的酒店价格。
- 结合评价数量比较酒店评分。
- 去除赞助结果，比较普通酒店条目。

**限制**

- 不填日期时，搜索使用下单当天后第 21 天起的 2 天时段；每笔订单可要 1 至 100,000 条。
- 不包含机票、度假套餐、活动、邮轮、Hotels.com 和 Vrbo。
- 不包含航司、车型等级或住客评分筛选、会员专享折扣、后台联系方式，也不代你预订。
- 部分页面会跳过赞助酒店，另一些页面则会保留并标记为赞助结果。

## Input parameters

All 21 parameters of the Apify Actor `lentic_clockss/expedia-scraper` (from its input schema).

| Parameter | Title | Type | Default / allowed | What it does |
|---|---|---|---|---|
| `destination` | Destination | string | — | City or region for hotels, cars, packages or activities, or the arrival city or airport for flights. An empty input uses the small hotel example. |
| `regionId` | Region ID | string | — | Numeric Expedia region identifier, such as 178293 for New York. Use it to specify or refine a destination; flights still require destination text. |
| `service` | Travel service | string | default `"hotels"`; one of `hotels`, `flights`, `cars`, `packages`, `activities` | Choose hotels, flights, cars, packages or activities. Hotels work only on www.expedia.com, www.expedia.ca, www.expedia.de and www.expedia.com.hk. Flights require an origin and destination, and packages require an origin plus a destination or region ID. |
| `origin` | Origin | string | — | Departure city or airport, such as JFK or Chicago (ORD). Required for flights and vacation packages; not used for hotels, cars or activities. |
| `domain` | Expedia Domain | string | default `"www.expedia.com"` | Regional Expedia host (e.g. www.expedia.com, www.expedia.co.uk, www.expedia.com.au). Hotels work only on www.expedia.com, www.expedia.ca, www.expedia.de and www.expedia.com.hk; other hosts are refused for hotels. |
| `checkin` | Check-in / Pickup Date | string | — | YYYY-MM-DD for hotels, cars and packages, today or later. Leave empty to search 3 weeks from today. |
| `checkout` | Check-out / Dropoff Date | string | — | YYYY-MM-DD, after the check-in date. Leave empty for a 2-night stay. |
| `departureDate` | Flight Departure Date | string | — | YYYY-MM-DD for flights, today or later. Leave empty for 4 weeks from today. |
| `returnDate` | Flight Return Date | string | — | YYYY-MM-DD when tripType=roundtrip, after the departure date. Leave empty for a 7-day trip. |
| `tripType` | Flight Trip Type | string | default `"oneway"`; one of `oneway`, `roundtrip` | oneway or roundtrip for flights |
| `adults` | Adults | integer | default `2`; 1–10 | Number of adult travelers |
| `children` | Children | integer | default `0`; 0–10 | Number of children |
| `rooms` | Rooms | integer | default `1`; 1–10 | Number of hotel rooms |
| `maxResults` | Maximum rows per destination or route | integer | default `70`; 1–500 | Maximum rows for one destination search or route: default 70, with larger requests collected in parts of 70 and fewer rows when unavailable. Your maximum total charge also limits delivery; Free plan users get up to 200 rows per run and 10 runs of this Actor. |
| `currency` | Currency | string | default `""` | Optional ISO currency override. Leave empty to derive it from the Expedia domain. |
| `locale` | Locale | string | default `""` | Optional Expedia locale override (e.g. en_US). Leave empty to derive it from the domain. |
| `sort` | Hotel Sort | string | default `"RECOMMENDED"` | Hotel result order, such as RECOMMENDED. Leave the default unless you know the Expedia sort value you need. |
| `includeSponsored` | Include Sponsored Ads | boolean | default `false` | Include sponsored ad cards in results on the HTML page lanes; the primary JSON channel serves no sponsored cards, so nothing is filtered there. |
| `cursor` | Continue from cursor | string | — | Continue a run that stopped at its time limit or was aborted gracefully: paste RUN_SUMMARY.nextCursor from that run and keep the rest of the input the same. A cursor works once and is valid for 6 hours. Usually leave empty. |
| `proxyCountry` | Legacy country setting | string | default `""` | Leave empty. This compatibility field does not override the country selected by domain. |
| `workerBaseUrl` | Developer test setting | string | default `""` | Leave empty. Used only by the developer for testing. |

### Example input

**Example input**

```json
{
  "service": "hotels",
  "destination": "Austin",
  "maxResults": 3
}
```

**Example input**

```json
{
  "service": "flights",
  "origin": "JFK",
  "destination": "LAX",
  "tripType": "oneway",
  "maxResults": 3
}
```

**Example input**

```json
{
  "service": "cars",
  "destination": "Los Angeles",
  "maxResults": 3
}
```

## Output fields

| Field | Type | Title | Description |
|---|---|---|---|
| `rowType` | string | Row type | Type of entity in the row: hotel, flight, car, package or activity. Flights can also emit flight_segment and fare sub-rows, linked to their offer by parentOfferId. Each delivered row is billed separately. |
| `id` | string | Entity ID | Entity identifier. Use it with rowType to identify the row. |
| `source` | string | Source | Always 'expedia'. |
| `service` | string | Service | Travel service used for the search: hotels, flights, cars, packages or activities. Cruise searches are unavailable. |
| `listingId` | string | Listing ID | Expedia's own id: propertyId for hotels and packages, the offer link's id for cars, the activity link's id for activities. For flights (no source listing id) the offer's offerIdentifier when the server supplies one, else a stable hash of route, date, times, airline, flight numbers and fare — prefixed 'flt-' on the JSON lane, 'flight-' on the browser fallback. |
| `listingType` | string | Listing type | Redundant copy of service. |
| `name` | string | Name | Listing or offer name. Required; rows without one are dropped. |
| `type` | string | Type | Redundant copy of service. |
| `status` | string | Status | Always 'available' (placeholder). |
| `domain` | string | Domain | Expedia regional host used for the search. |
| `market` | string | Market | Market searched, derived from the domain (US, CA, UK, ...). Not the destination's country. |
| `country` | string | Country | Country explicitly provided by the detail source, preserving its name or code. Empty when unavailable or ambiguous; never derived from the search market or proxy country. |
| `authority` | string | Authority | Redundant copy of domain. |
| `locale` | string | Locale | Market locale (en_US, en_CA, ...). |
| `destination` | string | Destination | Search destination echoed from input. |
| `origin` | string | Origin | Flight/package origin echoed from input. |
| `regionId` | string | Region ID | Expedia region id echoed from input when supplied. |
| `checkin` | string | Check-in | Check-in date echoed from input (hotels, cars, packages). |
| `checkout` | string | Check-out | Check-out date echoed from input (hotels, cars, packages). |
| `departureDate` | string | Departure date | Departure date echoed from input (flights). |
| `returnDate` | string | Return date | Return date echoed from input (flights roundtrip). |
| `url` | string | URL | Listing or offer page URL; for flights, the search results page. For hotels the per-search query is stripped. |
| `listingUrl` | string | Listing URL | Redundant copy of url. |
| `price` | number \| null | Price | Primary travel price displayed by Expedia. Hotels use the nightly rate when labeled, otherwise the displayed lead price; flights use the per-traveler fare with its priceBasis; cars use the displayed daily rate; packages use the per-traveler package price; activities use the displayed starting price. |
| `priceDisplay` | string | Price display | Raw price text from the card: hotels/packages=per-night or per-traveler, flights=per-traveler, cars=per-day. |
| `priceNightly` | number \| string \| null | Nightly price | Explicit per-night hotel price, as a number or displayed text such as $159 nightly. Empty when the nightly price is not stated. |
| `priceTotal` | number \| string \| null | Total price (raw) | Stay, rental or package total when shown, as a number or displayed text such as $337 total. |
| `totalPrice` | number \| null | Total price | Numeric total parsed from the displayed total price, when available. |
| `priceLabels` | array | Price labels | Available price labels as displayed beside the offer. |
| `priceUnitLabels` | array | Price unit labels | Available price-unit labels, such as for 2 nights or a date range. |
| `priceOneWayPerTraveler` | string | One-way price per traveler | Flights: displayed per-traveler price only when the source explicitly labels the fare one-way. Empty or omitted for round-trip or unknown-basis fares. |
| `pricePerTraveler` | string | Price per traveler | Flights: the displayed fare per traveler. The source's one-way or round-trip basis is given by priceBasis when stated. |
| `priceBasis` | string | Flight fare basis | Flights: journey basis explicitly stated beside the fare. Omitted when the source does not state it. |
| `currency` | string | Currency | Price currency code supplied with the offer, or the regional default when it is not supplied. |
| `starRating` | number \| null | Star rating | Hotel star rating, such as 3, 4 or 4.5, when available. Hotel detail additions cover up to 20 rows per collection part and may stop earlier. |
| `rating` | number \| null | Rating | Guest rating, generally out of ten, when present. Activity ratings supplied out of five are converted to a ten-point scale. |
| `reviewCount` | integer \| null | Review count | Number of reviews; null when the card shows none. |
| `sponsored` | boolean | Sponsored | True when the card is a sponsored ad. |
| `airline` | string | Airline | Flights: carrier name. |
| `offerIdentifier` | string \| null | Offer identifier | Flights: the server's own offer id, byte for byte; null when the card carries none. Also used as listingId when present. |
| `flightNumbers` | array | Flight numbers | Flights: leg flight numbers as ' ' strings, in leg order; empty when the card shows none. |
| `parentOfferId` | string \| null | Parent offer ID | Flight segment (flight_segment) and fare sub-rows: the parent offer's offerIdentifier linking the sub-row to its flight row. |
| `departTime` | string | Depart time | Flights: local departure time as displayed. The JSON lane also emits the same value as departureTime. |
| `arriveTime` | string | Arrive time | Flights: local arrival time as displayed. The JSON lane also emits the same value as arrivalTime. |
| `originAirport` | string | Origin airport | Flights: 3-letter origin IATA. |
| `destAirport` | string | Destination airport | Flights: 3-letter destination IATA. |
| `duration` | string \| null | Duration | Flights/activities duration text when the card states it. The flights JSON lane also emits the same value as durationText. |
| `stops` | string | Stops | Flights: 'Nonstop' or stop count text. The JSON lane also emits the same value as stopsLabel. |
| `stopCount` | integer \| null | Stop count | Flights: numeric stop count (0 for nonstop), when the card states it. |
| `a11ySummary` | string | Accessibility summary | Flights card's accessible text excerpt. |
| `area` | string | Area | Reserved (currently empty) neighborhood/area label. |
| `ratingPhrase` | string | Rating phrase | Reserved (currently empty) rating word. |
| `refundable` | string | Refundable | Reserved refundable-policy text. |
| `reservePayLater` | string | Reserve now, pay later | Reserved reserve-pay-later flag. |
| `supplierName` | string | Supplier name | Supplier or operator name for car rentals and activities, when available. Not currently supplied for hotels. Car rows also emit the same value as supplier. |
| `vehicleClass` | string \| null | Vehicle class | Cars: the vehicle's category or class label as displayed, when present. |
| `seats` | integer \| string \| null | Seats | Cars: seat count as displayed (number, or text when not a plain count). |
| `doors` | string \| null | Doors | Cars: door count label as displayed, when present. |
| `transmission` | string \| null | Transmission | Cars: transmission label as displayed, such as Automatic. |
| `badges` | array | Badges | Cars: offer badge texts shown on the card, such as deal or supplier badges. |
| `priceDaily` | number \| null | Daily price | Cars: the displayed per-day rental rate. |
| `propertyBrandId` | string | Property brand ID | Reserved property brand identifier; not currently supplied. |
| `address` | string | Address | Available hotel city, postal code and country, or an activity meeting or redemption address. Hotel addresses are optional and need not include street details. |
| `latLng` | string | Latitude, longitude | Activity coordinates as a latitude,longitude string, when available. |
| `freeCancellation` | boolean \| string \| null | Free cancellation | Free-cancellation flag or displayed text when supplied by the offer. Not guaranteed for every service or row. |
| `amenities` | array | Amenities | Available hotel amenity descriptions, with duplicates removed and source order preserved. Up to 40 entries are kept; amenitiesTotal records the original count when shortened. |
| `needToKnow` | array | Need to know | Available hotel policy text, as a list of lines. |
| `needToKnowTitle` | string | Need-to-know title | Heading for the available hotel policy text. |
| `detailSource` | string | Detail source | Label identifying the source of additional property or activity details, when present. |
| `cardIndex` | integer | Card index | Position of the offer on the results page, when available. |
| `misId` | string \| null | Multi-item search ID | Packages: Expedia's multi-item-search id carried in the offer link, when present. |
| `top_dp` | number \| null | Package total (link) | Packages: the package total parsed from the offer link's top_dp parameter, when present. |
| `route` | object | Route | Packages: the searched route as the request flight leg's origin and destination codes. |
| `sparse` | boolean | Sparse row | Packages: true when the card gave no usable price; price can be empty on such rows. |
| `selectedRoomType` | string \| null | Selected room type | Packages: room type identifier from the offer link, when present. |
| `selectedRatePlan` | string \| null | Selected rate plan | Packages: rate plan identifier from the offer link, when present. |
| `rawText` | string | Raw card text | Available text excerpt from the offer. |
| `amenitiesTotal` | integer | Amenities total | Original amenity count when the list is shortened to 40 entries. |
| `badgesTotal` | integer | Badges total | Original badge count when the list is shortened to 20 entries. |
| `featuresTotal` | integer | Features total | Original feature count when the list is shortened to 40 entries. |
| `reviewsTotal` | integer | Reviews total | Original review count when the list is shortened to 20 entries. |
| `roomsTotal` | integer | Rooms total | Original room count when the list is shortened to 20 entries. |
| `ratesTotal` | integer | Rates total | Original rate count when the list is shortened to 20 entries. |
| `scrapedAt` | string | Scraped at | ISO timestamp when the row was collected. |

## Sample preview

All 3 rows of the free sample, one column per line; personal contact columns removed and emails masked. [Full sample CSV](https://shop.opendata.best/samples/expedia-travel-list.csv)

| Column | Row 1 | Row 2 | Row 3 |
|---|---|---|---|
| `source` | expedia | expedia | expedia |
| `service` | hotels | hotels | hotels |
| `listingId` | 17117062 | 19681371 | 91827910 |
| `listingType` | hotels | hotels | hotels |
| `name` | PUBLIC, an Ian Schrager hotel | Pod Times Square | Hampton Inn New York Times Square |
| `type` | hotels | hotels | hotels |
| `status` | available | available | available |
| `market` | US | US | US |
| `country` | USA | USA | USA |
| `authority` | www.expedia.com | www.expedia.com | www.expedia.com |
| `domain` | www.expedia.com | www.expedia.com | www.expedia.com |
| `destination` | New York, NY | New York, NY | New York, NY |
| `origin` |  |  |  |
| `regionId` | 2621 | 2621 | 2621 |
| `checkin` | 2026-12-17 | 2026-12-17 | 2026-12-17 |
| `checkout` | 2026-12-19 | 2026-12-19 | 2026-12-19 |
| `departureDate` |  |  |  |
| `returnDate` |  |  |  |
| `url` | https://www.expedia.com/New-York-Hotels-PUBLIC.h17117062.Hotel-Information | https://www.expedia.com/New-York-Hotels-Pod-Times-Square.h19681371.Hotel-Inform… | https://www.expedia.com/New-York-Hotels-Hampton-Inn-New-York-Times-Square.h9182… |
| `listingUrl` | https://www.expedia.com/New-York-Hotels-PUBLIC.h17117062.Hotel-Information | https://www.expedia.com/New-York-Hotels-Pod-Times-Square.h19681371.Hotel-Inform… | https://www.expedia.com/New-York-Hotels-Hampton-Inn-New-York-Times-Square.h9182… |
| `price` | 402 | 284 | 534 |
| `totalPrice` | 1033 | 718 | 1233 |
| `priceDisplay` | $402 nightly | $284 nightly | $534 nightly |
| `currency` | USD | USD | USD |
| `rating` | 8.8 | 9.2 | 8.4 |
| `reviewCount` | 4112 | 6415 | 6961 |
| `sponsored` | false | false | false |
| `locale` | en_US | en_US | en_US |
| `scrapedAt` | 2026-11-26T00:06:07Z | 2026-11-26T00:06:07Z | 2026-11-26T00:06:07Z |
| `priceNightly` | 402 | 284 | 534 |
| `rowType` | hotel | hotel | hotel |
| `priceTotal` | 1033 | 718 | 1233 |
| `priceLabels` | ["$402 nightly","$1,648","$1,033 total","Total with taxes and fees"] | ["$284 nightly","$1,260","$718 total","Total with taxes and fees"] | ["$534 nightly","$1,233 total","Total with taxes and fees"] |
| `priceUnitLabels` | ["for 2 nights","Dec 17 - Dec 19"] | ["for 2 nights","Dec 17 - Dec 19"] | ["for 2 nights","Dec 17 - Dec 19"] |
| `address` | New York, 10002, USA | New York, 10036, USA | New York, 10017, USA |
| `amenities` | ["Covered self parking on site (USD 40 per night)","Daily full breakfast availa… | ["Offsite parking available (USD 67 per night)","Daily on-the-go breakfast avai… | ["Height restrictions apply for onsite parking","Covered, secured valet parking… |
| `needToKnow` | ["Extra-person charges may apply and vary depending on property policy","Govern… | ["Extra-person charges may apply and vary depending on property policy","Govern… | ["Extra-person charges may apply and vary depending on property policy","Govern… |
| `needToKnowTitle` | You need to know | You need to know | You need to know |
| `starRating` | 4 | 3 | 2.5 |

Hotel prices include nightly rates and stay totals; rental car rows leave hotel ratings and review counts empty.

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
Use the OpenData MCP server to collect Expedia Hotels & Car Rentals data. Request: What to search: Hotels; Destination city or area: New York, NY; Expedia country site: United States. Return up to 20 rows (one row per entity) as a table with these columns: source, service, listingId, listingType, name, type, status, market, country, authority. Tell me how many rows were delivered and what they cost before showing them.
```

**Prompt to analyse the CSV**

```text
I attached a CSV export of Expedia Hotels & Car Rentals (39 columns, one row per entity). Sort by nightly price to compare hotel rates for the same dates. Compare hotel ratings alongside the number of reviews. Filter out sponsored results to compare regular hotel listings. Use only the values in the file and point out empty columns instead of guessing. Note: Hotel prices include nightly rates and stay totals; rental car rows leave hotel ratings and review counts empty.
```

## n8n, Clay and Make

All three run `lentic_clockss/expedia-scraper` with your Apify token; cap spending with `maxTotalChargeUsd`.

**Apify API**

```bash
curl -X POST "https://api.apify.com/v2/acts/lentic_clockss~expedia-scraper/run-sync-get-dataset-items?maxTotalChargeUsd=1" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"service": "hotels", "destination": "Austin", "maxResults": 3}'
```

**n8n**: Apify node ([integration docs](https://docs.apify.com/platform/integrations/n8n)) → *Run an Actor and get dataset* → Actor `lentic_clockss/expedia-scraper` → paste the example input. Or the [n8n-nodes-opendata-actors](https://github.com/kaneliu120/n8n-nodes-opendata-actors) community node with *Max Total Charge (USD)* (`maxTotalChargeUsd`, default $1).

**Clay**: *Run Apify Actor* ([Clay × Apify](https://www.clay.com/integrations/data-provider/apify)); replace the `{{…}}` placeholder with a column reference.

```json
{
  "actorId": "lentic_clockss/expedia-scraper",
  "input": {
    "service": "hotels",
    "destination": "{{Destination}}",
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

### How much does it cost to scrape Expedia?

The Actor uses pay-per-event pricing. An Actor start event costs $0.005, with one event per GB of memory and a minimum of one event. At the default 256 MB, the start fee is $0.005. Platform usage is included in these prices.

| Apify plan | Start fee at 256 MB | Price per row | Price per 1,000 rows |
| --- | --- | --- | --- |
| Free | $0.005 | $0.003 | $3.00 |
| Starter | $0.005 | $0.003 | $3.00 |
| Scale | $0.005 | $0.0026 | $2.60 |
| Business | $0.005 | $0.0022 | $2.20 |
| Platinum | $0.005 | $0.002 | $2.00 |
| Diamond | $0.005 | $0.0016 | $1.60 |

`maxResults` applies to each input: this Actor accepts one destination search or route per run. The default is 70 rows, with larger requests collected in parts of 70, up to the input maximum of 500. All row types count toward the same limit. Fewer rows may be available.

Free Apify plan runs are capped at 200 rows, and the free allowance permits 10 runs of this Actor. Set **Maximum cost per run** to control total spending (`maxTotalChargeUsd` in the API); the run stops delivering when its budget is exhausted.

Example: 100 delivered hotel rows on the Free plan at 256 MB cost `100 × $0.003 + $0.005 = $0.305`. Requesting 100 but receiving 20 costs `$0.065`, including the same start fee.

- The Apify Free plan includes **$5.00** in monthly usage credit (about **1,666 rows** at `$0.003` per row across Free-plan runs capped at 200 rows per run).

### Limitations

- Without dates, the search uses a two-day window starting 21 days after the day you place the order; orders can request 1 to 100,000 rows.
- Flights, vacation packages, activities, cruises, Hotels.com and Vrbo are not included.
- Airline, car-class and guest-rating filters, member-only discounts, back-office contacts and bookings on your behalf are not included.
- Sponsored hotels are skipped on some pages and marked as sponsored on others.

- Cruises and unlisted regional domains are unsupported.
- Hotels run only on `www.expedia.com`, `www.expedia.ca`, `www.expedia.de` and `www.expedia.com.hk`.
- Service availability differs across markets; no search guarantees the requested row count.
- Hotel detail additions cover up to 20 rows per collection part and may stop earlier. Hotel addresses need not include street details.
- Amenity lists are capped at 40 entries; `amenitiesTotal` records the original count when truncated.
- Flight identifiers are generated from offer details and may change with the price.
- Prices are search-time offers, not booking guarantees. Compare equivalent dates, travelers, currencies and price units.
- A plain (not graceful) abort stops the run immediately and delivers nothing.

## FAQ

**What information is in the Expedia travel file?**

Each row describes a hotel or rental car offer, with its name, destination, country site and link. You can compare currencies and price text. Hotels show nightly rates, stay totals, ratings and review counts, plus addresses, amenities and stay rules. Cars add the rental company and car type, leaving hotel ratings and review counts empty. Included sponsored results are marked. The sample on this page shows the exact column names.

**What do I enter to order Expedia hotel or car data?**

Under What to search choose Hotels or Rental cars, and enter a city, region or airport area such as New York, NY in Destination city or area. Check-in or pick-up date and Check-out or drop-off date are optional; left empty, the stay starts 21 days after the day you place the order and ends two days later. Expedia country site picks the regional site and its currency. Filters such as airline, car class or guest rating are not available, so sort the file afterwards.

**Does the Expedia export include its affiliated sites?**

No. The file covers Expedia search results only; affiliated platforms such as Hotels.com or Vrbo are not offered. Results come from regional Expedia portals worldwide with prices in the designated currency. Member-only discounts, airline or hotel back-office contacts and bookings are not included. An order can ask for 1 to 100,000 rows.

**How can I compare weekend hotel rates in one city on Expedia?**

Order hotels for the city and dates, for example a New York City weekend. Sort by price and rating and compare the number of reviews to weigh the scores. Sponsored hotels are skipped on some pages and marked as sponsored on others, so filter them out when you want regular results only. You can also compare rental car prices and rental companies in Orlando.

**When will my Expedia travel file be ready?**

The search results are collected after you pay, so prices are those Expedia shows for your dates at that time. Most orders arrive within 24–48 hours of payment and the latest is 72 hours; download the file from the order page. If the search shows fewer offers than the rows you paid for, the amount for the missing rows is credited to your account balance automatically.

**Is it legal to scrape Expedia?**

This unofficial Actor collects public travel data and is not affiliated with Expedia Group. You are responsible for Expedia's terms, applicable law and data-protection requirements. Any personal data requires a lawful basis for its use.

**Why did my run end as ABORTED?**

Runs no longer pause as ABORTED when the timeout is too short; they end SUCCEEDED with partial results, as described above. ABORTED means the run was aborted. Use Abort gracefully to keep the rows collected so far and get a cursor.

**How many results can I get?**

Request 1–500 rows for one search. The default is 70, while the form prefill is three. Free-plan and spending limits can lower delivery, and Expedia may have fewer matching offers.

**Why are some fields empty?**

Expedia does not show every optional field for every offer. Hotel details such as stars, amenities and addresses are best-effort additions, not guaranteed values. An empty country is not filled from the search market.

**Does this Actor cover flights and cars too?**

Yes. Select flights or cars explicitly. Flights require an origin and destination; car searches use a pickup destination. Cruises remain unavailable, and car quote coverage can be limited.

**Why do two price fields disagree?**

They may describe different units: nightly versus whole-stay cost, daily rental versus rental total, or per-traveler versus full-package cost. For flights, check priceBasis ; an unknown basis is not guessed.

**Can I search several destinations at once?**

No. This input accepts one destination or route, not an array. Use separate runs or scheduled tasks for different destinations.

## Related travel sources

- [Agoda Stays | Hotel Prices, Guest Ratings & Review Counts](agoda-com.md)
- [Airbnb Stays | Stay Totals, Guest Ratings & Photos](airbnb-com.md)
- [Booking.com Hotels & Lodging | Nightly Rates & Ratings](booking-com.md)
- [Despegar Latin America Hotels | Prices, Scores & Reviews](despegar-com.md)
- [Skyscanner Flight Offers | Fares, Airlines & Partners](skyscanner-net.md)
- [Traveloka Hotel Stays | Nightly Rates, Stars & Reviews](traveloka-com.md)
- [Travelstart Flight Offers | Fares, Airlines & Baggage Rules](travelstart-com.md)
- [Trip.com Hotels | Prices, Ratings & Review Counts](trip-com.md)
- [TripAdvisor Places | Hotels, Restaurants & Attractions](tripadvisor-com.md)

_Generated 2026-11-30 from the live shop catalog, the Actor schemas and README, and the channel configs. Every link returned HTTP 200 when generated._
