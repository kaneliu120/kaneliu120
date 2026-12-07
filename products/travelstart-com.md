# Travelstart Flight Offers | Fares, Airlines & Baggage Rules

**Travelstart 机票报价｜票价、航司与行李规则**

Travel / 旅游出行 · Source: travelstart.co.za · Full web page: [https://kaneliu120.github.io/datasets/travelstart-com/](https://kaneliu120.github.io/datasets/travelstart-com/)

A spreadsheet of Travelstart flight search results for one route in Africa or the Middle East, one row per flight offer with fare, airline and baggage rule.

| | |
|---|---|
| Coverage | Travelstart flight fares, airline segments, hotel offers, bus trips and airport suggestions, one row per entity. |
| Collection modes | Auto (infer from the fields you fill) (`auto`), Flights search (`flightsSearch`), Airport / city suggestions (`suggestions`), Airport suggest (alias) (`airportSuggest`), Hotel search (`hotelsSearch`), Hotel details and optional room offers (`hotelDetails`), Recommended hotels (`hotelsRecommended`), Bus trips (Intercape, Carma, Eldo) (`buses`), Bus stops (`busLocations`), Cars (not available) (`carsSearch`), Packages (not available) (`packages`) |
| Row contract | 1 row = 1 entity. Each row is one Travelstart flight offer for your Departure airport or city, Arrival airport or city and Departure date. |
| Output fields | 153 documented; free sample has 10 columns |
| Order size | 1–70,000 rows per shop order (default 200) |

## Where to get it

| Channel | Link |
|---|---|
| OpenData Shop | [Order as CSV or Excel (English product page)](https://shop.opendata.best/products/travelstart-flights) |
| OpenData Shop | [中文商品页](https://shop.opendata.best/products/travelstart-flights?lang=zh) |
| Free sample | [Online sample preview](https://shop.opendata.best/samples/travelstart-flights) |
| Free sample | [Download the sample CSV (no login)](https://shop.opendata.best/samples/travelstart-flights.csv) |
| Claude | [Connect Claude to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-claude) |
| Gemini | [Connect Gemini CLI to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-gemini) |
| MCP gateway | [OpenAPI description of this source's MCP tool](https://ai.opendata.best/s/travelstart-com/openapi.json) |
| Apify Store | [Apify Actor travelstart-scraper](https://apify.com/lentic_clockss/travelstart-scraper) |
| n8n | [n8n-nodes-opendata-actors (OpenData Catalog node, source travelstart-com)](https://www.npmjs.com/package/n8n-nodes-opendata-actors) |
| Wiki | [Encyclopedia article for this Actor / Worker](https://kaneliu120.github.io/wiki/actors/travelstart-com/) |
| Wiki | [Directory of all public Apify Actors and Workers](https://kaneliu120.github.io/wiki/apify-actors/) |
| Hugging Face | [Sample CSV on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/samples/travelstart-flights.csv) |
| Hugging Face | [Product documentation on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/products/travelstart-com.md) |
| Web page | [https://kaneliu120.github.io/datasets/travelstart-com/](https://kaneliu120.github.io/datasets/travelstart-com/) |

MCP endpoint for this source: `https://ai.opendata.best/s/travelstart-com/mcp` · all sources: `https://ai.opendata.best/mcp` (MCP clients only).

## Overview

You get a file with one row per flight offer, read from public Travelstart search results for your route and departure date. Outbound and return offers appear as separate rows.

You can compare displayed fares and currencies, airlines and cabins. Departure and arrival times help you compare schedules. Trip lengths are stored in milliseconds, and baggage details say whether checked bags are included on every flight segment. Direction and destination details distinguish the two legs.

Coverage includes travelstart.com routes across Africa, the Middle East and connecting hubs.

### What the file contains

- **Routes and airlines.** You get airline names and codes, destinations and travel directions to separate outbound and return offers.
- **Fares and cabins.** You can compare displayed fares and currencies alongside cabin choices and the country site.
- **Times and baggage.** You get departure and arrival times, trip lengths in milliseconds and whether checked bags are included on every segment.

### What does Travelstart Scraper do?

Travelstart Scraper collects public travel search results without booking tickets or accessing private accounts. Flight markets include South Africa, Nigeria, Kenya and the global site via `countrySite`.

- **Flights:** `flightsSearch` supports return, one-way and multi-city trips with four cabin choices.
- **Locations:** `suggestions` and its alias `airportSuggest` return airport/city matches.
- **Hotels:** `hotelsSearch`, `hotelDetails` and `hotelsRecommended` return hotel rows. `scrapeDetails` adds available hotel details to search rows and is off by default.
- **Rooms:** `includeRooms` adds separately billed room-offer rows from `hotelDetails`; it is off by default.
- **Buses:** `buses` returns trips; `busLocations` returns stops. Providers include Intercape, Carma and Eldo.

`carsSearch` and `packages` are not available. This is an unofficial Actor, not affiliated with Travelstart.

### What data can you extract from Travelstart?

Each row has a string `id` and a `rowType`; use them together to identify rows. Most travel rows also include `mode`, `countrySite` and `capturedAt`; room rows name their parent via `hotelId`.

#### Flight rows: `flight_itinerary`

| Field | Description | Example |
| --- | --- | --- |
| `amount` | Itinerary fare returned by Travelstart. | `849` |
| `currencyCode` | Currency for that fare. | `ZAR` |
| `airlineName` | Airline name, when supplied. | `FlySafair` |
| `direction` | Outbound, inbound or bundled itinerary. | `outbound` |
| `origin` | First leg's starting airport. | `JNB` |
| `destination` | First leg's endpoint, not necessarily the final airport. | `CPT` |
| `finalDestination` | Last leg's endpoint. | `DUR` |
| `segments` | Flight numbers, airports and times across the legs. | `[]` |
| `durationMinutes` | First leg's duration in minutes. | `120` |
| `stops` | Connection count; technical stops are separate. | `0` |

#### Hotel rows: `hotel`

| Field | Description | Example |
| --- | --- | --- |
| `name` | Property name. | `Example Hotel` |
| `price` | Search price or lowest available room price in details. | `1250` |
| `currency` | Currency accompanying a price. | `ZAR` |
| `priceAvailable` | Indicates whether a price was returned. | `true` |
| `stars` | Property star rating. | `4` |
| `address` | Structured address, with missing parts left empty. | `{"locality":"Cape Town"}` |
| `phones` | Hotel's own phone, when available in details. | `[]` |
| `roomCount` | Number of room offers before the row limit. | `3` |

#### Room-offer rows: `room`

| Field | Description | Example |
| --- | --- | --- |
| `hotelId` | Parent hotel identifier. | `lp2a8f4` |
| `boardName` | Included meal arrangement. | `Room only` |
| `price` | Offer price; `currency` gives its currency. | `1250` |
| `cancellation` | Cancellation-policy messages. | `[]` |

#### Bus-trip rows: `bus_trip`

| Field | Description | Example |
| --- | --- | --- |
| `provider` | Bus operator. | `Intercape` |
| `classType` | Fare class; classes can be separate rows. | `Saver` |
| `departureDateTime` | Departure date and time. | `2026-12-10T18:00:00` |
| `availableSeats` | Seats shown for the service. | `12` |
| `price` | Trip fare; `currency` is usually `ZAR`. | `450` |

#### Bus-location rows: `bus_location`

| Field | Description | Example |
| --- | --- | --- |
| `locationId` | Bus-location identifier. | `100` |
| `locationName` | Stop or city name. | `Johannesburg` |
| `stops` | Associated provider stops. | `[]` |

#### Airport/city suggestion rows

The source location type is retained in `rowType`, with `location` as the fallback.

| Field | Description | Example |
| --- | --- | --- |
| `iata` | Airport or city code. | `JNB` |
| `airport` | Airport name, if applicable. | `O. R. Tambo International Airport` |
| `city` | City name. | `Johannesburg` |
| `locationId` | Travelstart location identifier. | `JNB` |

`leadAbsences` explains missing contact information; `org` identifies the relevant business, not Travelstart customer support.

### How to scrape Travelstart

1. Open Travelstart Scraper in Apify Console.
2. Fill the target fields for your mode (see below).
3. Set `maxResults` to `3` for a first run.
4. Click **Start** and wait for completion.
5. Download the dataset or read its rows through the API.

Empty input starts the form's example: `suggestions` for `JNB`, limited to 1 row (normal charges apply). With `mode: auto`, `hotelIds` selects hotel details, `placeId` hotel search, `query` suggestions, and `from`+`to` flights; that is also the priority when fields conflict. Choose an explicit mode for hotel text searches or buses.

#### Flights

Fill `from` and `to` with IATA codes or city names. Omitted departure dates default to 24 days ahead; returns to seven days later. Multi-city trips need `tripType: multi` and at least two `legs`, each with `from`, `to` and `departureDate`.

#### Suggestions and airport suggestions

Use `query` for a city, airport name or IATA code.

#### Hotel search

Choose `hotelsSearch` and enter a city in `query`, or use a known `placeId`. Optional `scrapeDetails` adds the hotel's phone, postal code and policies.

#### Hotel details

Choose `hotelDetails` and supply `hotelIds` from a hotel search. Enable `includeRooms` for individual offers. Hotel and room rows share the per-hotel limit; a small limit may leave no room rows.

#### Recommended hotels

Choose `hotelsRecommended`; no city or hotel identifier is required. These are recommendations, not a city search.

#### Bus trips

Choose `buses`, enter the cities in `from` and `to`, and set `departureDate`. Use `oneway` for a single journey; supply `returnDate` for a return.

#### Bus locations

Choose `busLocations` and put a stop or city name in `query` before searching trips.

### What you can do with it

- Sort by fare within one currency to find lower-priced offers.
- Filter by airline to compare its flight schedules.
- Compare trip lengths and checked-bag inclusion for similar routes.

### Why use this Travelstart scraper?

- **Pay for delivered rows:** unsuccessful searches do not create billable result rows.
- **Keep delivered data:** a timed-out run delivers the rows collected so far and gives you a cursor to continue.
- **Inspect missing values:** unavailable fields remain empty rather than being invented.
- **Compare travel options:** use consistent fields for fares, routes and hotel offers.
- **Several hotel inputs:** pass multiple `hotelIds` in one details run.
- **No proxy setup:** you do not need to set up proxies or provide a Travelstart account.

## 中文说明

每条是按“出发机场或城市”“到达机场或城市”和“出发日期”查询的一份 Travelstart 航班报价。可选“舱位”，比较票价、航班时间和是否包含托运行李。

你会得到一份文件，每条是一份航班报价，来自按航线和出发日期查询的 Travelstart 公开搜索结果。去程和回程报价分开成条。

你可以比较页面显示的票价及币种、航司和舱位，通过起飞及到达时间比较航班安排。行程时长以毫秒保存，行李信息说明是否每一航段都含托运行李。方向和目的地信息区分去程与回程。

覆盖 travelstart.com 在非洲、中东及连接枢纽的航线。

- **航线与航司**：包含航司名称和代码、目的地及行程方向，方便区分去程和回程报价。
- **票价与舱位**：可对照舱位选择和国家站，比较页面显示的票价及币种。
- **时间与行李**：包含起飞及到达时间、以毫秒计的行程时长，以及是否每一航段都含托运行李。

**用法**

- 在同一币种内按票价排序，寻找价格较低的报价。
- 按航司筛选，比较该航司的航班时间。
- 比较相似航线的行程时长和是否包含托运行李。

**限制**

- 使用机场代码或可识别的城市名，出发日期须为下单当天至少 3 天后；“舱位”留空则选择“经济舱”。
- 回程按“出发日期”的 7 天后搜索，去程和回程报价分开成条。
- 不含酒店住宿、护照、预订编号、出票和航司联系方式；不会代订，也无需账户。
- 可订购 1 到 70,000 条，票价反映采集时的可售情况。

## Input parameters

All 27 parameters of the Apify Actor `lentic_clockss/travelstart-scraper` (from its input schema).

| Parameter | Title | Type | Default / allowed | What it does |
|---|---|---|---|---|
| `mode` | Mode | string | default `"auto"`; one of `auto`, `flightsSearch`, `suggestions`, `airportSuggest`, `hotelsSearch`, `hotelDetails`, `hotelsRecommended`, `buses`, `busLocations`, `carsSearch`, `packages` | Choose a mode or leave auto to infer it from target fields. Hotel IDs select hotelDetails, a place ID selects hotelsSearch, a query selects suggestions, and from plus to selects flightsSearch. |
| `query` | Query | string | — | Enter airport or city text for suggestions, a hotel city for hotelsSearch, or a stop name for busLocations. Choose hotelsSearch explicitly for a hotel city query. |
| `from` | Origin | string | — | Flights: origin IATA code or city. Buses: departure city (e.g. Johannesburg). |
| `to` | Destination | string | — | Flights: destination IATA code or city. Buses: arrival city (e.g. Cape Town). |
| `hotelIds` | Hotel ids | array | — | For hotelDetails, enter hotel IDs returned by hotelsSearch. Multiple IDs can be supplied in one run. |
| `placeId` | Hotel place id | string | — | For hotelsSearch, enter a known hotel place identifier instead of a city query. |
| `countrySite` | Country site | string | default `"travelstart.com"`; one of `travelstart.com`, `travelstart.co.za`, `travelstart.com.ng`, `travelstart.co.ke`, `AE`, `BH`, `BW`, `DZ`, `EG`, `GH`, `JO`, `KW`, `LY`, `MA`, `ME`, `MW`, `NA`, `OM`, `PK`, `QA`, `SA`, `TN`, `TT`, `TZ` | Select a flight market using a Travelstart domain or a listed market code. Flight prices use that market currency; hotel and bus coverage is mode-specific. |
| `departureDate` | Departure date | string | — | Departure date in YYYY-MM-DD format. When omitted, defaults to 24 days from today. |
| `returnDate` | Return date | string | — | Return date in YYYY-MM-DD format. Return flights default to seven days after departure; enter a date explicitly for return bus trips. |
| `tripType` | Trip type | string | default `"return"`; one of `return`, `oneway`, `multi` | Choose return, oneway or multi. Multi-city flights require at least two entries in legs, each with from, to and departureDate. |
| `cabin` | Cabin | string | default `"ECONOMY"`; one of `ECONOMY`, `PREMIUM`, `BUSINESS`, `FIRST` | Choose ECONOMY, PREMIUM, BUSINESS or FIRST for flight searches. |
| `adults` | Adults | integer | default `1`; 1–… | Number of adult flight travellers or bus passengers, from 1 to 9. For hotels, this is the adult count per room. |
| `children` | Children | integer | default `0`; 0–… | Number of child flight travellers, from 0 to 8. Use childrenAges for hotels. |
| `infants` | Infants | integer | default `0`; 0–… | Number of infant flight travellers, from 0 to 4. |
| `youngAdults` | Young adults | integer | default `0`; 0–… | Number of young-adult flight travellers, from 0 to 8. |
| `currency` | Hotel currency | string | — | Hotels: price currency (default ZAR). Flight prices come in the market's currency. |
| `legs` | Multi-city legs | array | — | For multi-city flights, enter at least two objects containing from, to and departureDate. Use IATA codes or city names and YYYY-MM-DD dates. |
| `checkin` | Hotel check-in | string | — | YYYY-MM-DD (default: 24 days from today). |
| `checkout` | Hotel check-out | string | — | Hotel check-out date in YYYY-MM-DD format. If omitted or not after check-in, it is set to one day after check-in. |
| `rooms` | Hotel rooms | integer | 1–8 | Hotel room count from 1 to 8; defaults to 1. The adults and childrenAges values apply to each room. |
| `childrenAges` | Hotel children ages | array | — | Hotel children's ages per room, such as [5, 9], with at most eight ages. Omit for no children. |
| `guestNationality` | Guest nationality | string | — | Hotels: ISO country of the guests (default ZA). |
| `scrapeDetails` | Hotel details in search | boolean | default `false` | hotelsSearch: also read each hotel's details (its own phone, postal code, policies). Slower. |
| `includeRooms` | Emit room offers | boolean | default `false` | For hotelDetails, emit separate room-offer rows when available; each is billed at the same price as a hotel row. Off by default; all rows share the per-hotel limit. |
| `maxResults` | Max results per search or hotel ID | integer | default `70`; 1–1000 | Maximum rows for each search route/query or each hotel ID (default 70, up to 1000). Larger values are collected in parts of up to 70 rows. All row types, including opt-in room offers, share the budget for their input. The run stops at your maximum total charge; free Apify plans allow 200 rows per run and 10 runs. |
| `workerBaseUrl` | Developer test setting | string | — | Leave empty. Used only by the developer for testing. |
| `cursor` | Continue from cursor | string | — | Continue a run that stopped at its time limit or was aborted gracefully: paste RUN_SUMMARY.nextCursor from that run and keep the rest of the input the same. A cursor works once and is valid for 6 hours. Usually leave empty. |

### Example input

**Example input**

```json
{
  "mode": "flightsSearch",
  "from": "JNB",
  "to": "CPT",
  "tripType": "oneway",
  "maxResults": 3
}
```

**Example input**

```json
{
  "mode": "suggestions",
  "query": "Johannesburg",
  "maxResults": 3
}
```

**Example input**

```json
{
  "mode": "airportSuggest",
  "query": "JNB",
  "maxResults": 3
}
```

## Output fields

| Field | Type | Title | Description |
|---|---|---|---|
| `rowType` | string \| null |  | Row category: a location type, flight_itinerary, hotel, room, bus_trip or bus_location. |
| `type` | string \| null |  | Original result category, when present. Use rowType to distinguish delivered row types. |
| `mode` | string \| null |  | Search mode that produced this row, when present. |
| `source` | string \| null |  | Travelstart source label identifying where the row was found. |
| `capturedAt` | string \| null |  | UTC ISO-8601 collection time. |
| `countrySite` | string \| null |  | Selected Travelstart domain or market code. |
| `market` | string \| null |  | Normalized market code: ZA GO KE NG AE BH BW DZ EG GH JO KW LY MA ME MW NA OM PK QA SA TN TT TZ. |
| `id` | string \| number \| integer \| boolean \| object \| array \| null |  | String row identifier; use with rowType to distinguish entities. |
| `direction` | string \| null |  | Flight/bus direction. |
| `city` | string \| null |  |  |
| `airport` | string \| null |  |  |
| `iata` | string \| null |  |  |
| `code` | string \| null |  | Alias of iata. |
| `country` | string \| null |  | Country name. |
| `countryIata` | string \| null |  | ISO-3166 alpha-2. |
| `locationId` | string \| integer \| null |  | Travelstart location id (string on flights/suggestions, integer on bus_locations). |
| `locale` | string \| null |  |  |
| `phones` | array \| null |  | Entity-owned phones. |
| `phone` | string \| null |  | Business phone number when supplied. |
| `emails` | array \| null |  | Entity-owned emails. |
| `address` | object \| null |  | Structured address. |
| `geo` | object \| null |  | {lat,lng}; supplements an address, never replaces it. |
| `person` | object \| null |  | {name,role} or null. |
| `org` | object \| null |  | {name,id}: airline code / bus provider / hotel lp* id / locationId, by mode. |
| `web` | object \| null |  | {website,socials[]}. |
| `leadSource` | string \| null |  | Surface that supplied the lead. |
| `leadReveal` | string \| null |  | How the information was exposed; visible means it was publicly shown. |
| `leadAbsences` | object \| null |  | Reasons for missing contact fields. Values distinguish information absent from the source from information not verified. |
| `itineraryKey` | string \| null |  | Flight reference combining the search identifier, direction and original itinerary ID. |
| `amount` | number \| null |  |  |
| `ppsAmount` | number \| null |  | Per-person price. |
| `currencyCode` | string \| null |  |  |
| `decimalPlaces` | integer \| null |  |  |
| `priceText` | string \| null |  |  |
| `fareBreakdown` | object \| null |  | Fare components supplied by Travelstart, such as base fare, taxes and markup. |
| `fareFamilies` | string \| number \| integer \| boolean \| object \| array \| null |  |  |
| `hasCheckedBagsForAllSegments` | boolean \| null |  |  |
| `baggage` | array \| null |  | Allowance text list. |
| `isCheapest` | boolean \| null |  |  |
| `isFastest` | boolean \| null |  |  |
| `airlineCode` | string \| null |  |  |
| `airlineName` | string \| null |  |  |
| `validatingCarrierCode` | string \| null |  |  |
| `origin` | string \| null |  | First-leg first-segment IATA. |
| `originName` | string \| null |  |  |
| `originCity` | string \| null |  |  |
| `destination` | string \| null |  | First-leg endpoint only — NOT the whole trip's destination on multi-leg rows. |
| `destinationName` | string \| null |  |  |
| `destinationCity` | string \| null |  |  |
| `firstLegDestination` | string \| null |  | Alias of destination, explicit. |
| `finalDestination` | string \| null |  | Last leg's endpoint: the real trip destination. |
| `finalDestinationName` | string \| null |  |  |
| `finalDestinationCity` | string \| null |  |  |
| `departureDateTime` | string \| null |  |  |
| `arrivalDateTime` | string \| null |  |  |
| `durationMs` | number \| null |  | Duration of the first flight leg in milliseconds. |
| `durationMinutes` | number \| null |  | Duration of the first flight leg in minutes. |
| `legs` | array \| null |  |  |
| `segments` | array \| null |  | Flight segments across all legs, capped at 50 entries. |
| `segmentCount` | integer \| null |  |  |
| `stops` | integer \| array \| null |  | Flights: layover count (int). bus_location: provider stop list (array). |
| `technicalStops` | integer \| null |  | Σ technical stops (not counted in stops). |
| `legCount` | integer \| null |  | Total flight-leg count when more than 50 legs were returned and the list was shortened. |
| `tripType` | string \| null |  |  |
| `cabin` | string \| null |  |  |
| `correlationId` | string \| null |  |  |
| `deepLinkUrl` | string \| null |  | Reproduces the search on the site. |
| `isBundled` | boolean \| null |  |  |
| `isIntl` | boolean \| null |  |  |
| `name` | string \| null |  |  |
| `addressSuburb` | string \| null |  |  |
| `stars` | number \| null |  |  |
| `rating` | number \| null |  |  |
| `reviewsCount` | number \| null |  |  |
| `latitude` | number \| null |  |  |
| `longitude` | number \| null |  |  |
| `distanceKm` | number \| null |  | Distance to the searched place. |
| `hotelType` | string \| null |  |  |
| `mainPhoto` | string \| null |  |  |
| `images` | array \| null |  | Up to 10 image URLs. |
| `price` | number \| null |  | Hotel search price, lowest available room price in details, room-offer price or bus-trip fare. |
| `guestPrice` | number \| null |  |  |
| `memberPrice` | number \| null |  |  |
| `suggestedSellingPrice` | number \| null |  |  |
| `taxesAndFees` | string \| number \| integer \| boolean \| object \| array \| null |  |  |
| `commission` | string \| number \| integer \| boolean \| object \| array \| null |  | Commission amount when supplied by Travelstart. |
| `discount` | string \| number \| integer \| boolean \| object \| array \| null |  |  |
| `hasFreeCancellation` | boolean \| null |  |  |
| `mealPlans` | string \| number \| integer \| boolean \| object \| array \| null |  |  |
| `perks` | string \| number \| integer \| boolean \| object \| array \| null |  |  |
| `currency` | string \| null |  | Set only when a price is present. |
| `priceSource` | string \| null |  | Hotel source label retained for compatibility; use priceAvailable to check whether a price exists. |
| `inventorySource` | string \| null |  | Hotel source label, matching priceSource. |
| `priceAvailable` | boolean \| null |  | True when the row carries a price. |
| `checkin` | string \| null |  |  |
| `checkout` | string \| null |  |  |
| `rooms` | integer \| null |  |  |
| `adults` | integer \| null |  |  |
| `placeId` | string \| null |  |  |
| `placeName` | string \| null |  |  |
| `zip` | string \| null |  | Hotel postal code when available from details. |
| `description` | string \| null |  |  |
| `facilities` | array \| null |  |  |
| `policies` | string \| number \| integer \| boolean \| object \| array \| null |  |  |
| `checkinCheckoutTimes` | string \| number \| integer \| boolean \| object \| array \| null |  |  |
| `importantInfo` | string \| number \| integer \| boolean \| object \| array \| null |  |  |
| `parking` | string \| number \| integer \| boolean \| object \| array \| null |  |  |
| `isAccessible` | boolean \| null |  |  |
| `chainId` | string \| number \| integer \| null |  | Hotel-chain identifier when supplied in hotel details. |
| `detailsRead` | boolean \| null |  | Whether additional hotel details were read. |
| `roomOffers` | array \| null |  | Legacy nested room offers. Delivered hotel rows omit this list; use includeRooms for separate room rows. |
| `roomOfferCount` | integer \| null |  |  |
| `available` | boolean \| null |  | For hotelDetails, whether room offers were returned. |
| `bestSeller` | boolean \| null |  | Bestseller flag when supplied for a recommended hotel. |
| `bookingsLast30Days` | integer \| null |  | Recent booking count when supplied for a recommended hotel. |
| `ranking` | string \| number \| integer \| boolean \| object \| array \| null |  | Ranking value when supplied for a recommended hotel. |
| `roomCount` | integer \| null |  | Number of available room offers before the row limit, when offers are present. |
| `roomPriceMin` | number \| null |  |  |
| `roomPriceMax` | number \| null |  |  |
| `hotelId` | string \| null |  |  |
| `hotelName` | string \| null |  |  |
| `hotelUrl` | string \| null |  |  |
| `roomTypeId` | string \| null |  |  |
| `offerId` | string \| null |  |  |
| `boardType` | string \| null |  |  |
| `boardName` | string \| null |  |  |
| `maxOccupancy` | integer \| null |  |  |
| `adultCount` | integer \| null |  |  |
| `childCount` | integer \| null |  |  |
| `cancellation` | array \| null |  |  |
| `refundableTag` | string \| null |  |  |
| `paymentTypes` | string \| number \| integer \| boolean \| object \| array \| null |  |  |
| `supplier` | string \| number \| integer \| boolean \| object \| array \| null |  |  |
| `provider` | string \| null |  | Bus operator, such as Intercape, Carma or Eldo. |
| `serviceName` | string \| null |  |  |
| `serviceCode` | string \| null |  |  |
| `classType` | string \| null |  | Bus fare class; different classes for one trip can be separate rows. |
| `tripCode` | string \| null |  |  |
| `tripKey` | string \| null |  | {direction}:{provider}:{tripCode}:{departureDate}:{classType}. |
| `departureLocation` | string \| null |  |  |
| `departureLocationDescription` | string \| null |  |  |
| `destinationLocation` | string \| null |  |  |
| `destinationLocationDescription` | string \| null |  |  |
| `departureDate` | string \| null |  | Original departure-date value supplied for a bus trip. |
| `arrivalDate` | string \| null |  | Original arrival-date value supplied for a bus trip. |
| `boardDate` | string \| null |  |  |
| `availableSeats` | integer \| null |  |  |
| `passengers` | integer \| null |  |  |
| `from` | string \| null |  | Resolved origin stop. |
| `to` | string \| null |  | Resolved destination stop. |
| `fromLocationId` | integer \| null |  |  |
| `toLocationId` | integer \| null |  |  |
| `locationName` | string \| null |  |  |

## Sample preview

All 2 rows of the free sample, one column per line; personal contact columns removed and emails masked. [Full sample CSV](https://shop.opendata.best/samples/travelstart-flights.csv)

| Column | Row 1 | Row 2 |
|---|---|---|
| `id` | 10481234 | 20489901 |
| `priceText` | $142 | $98 |
| `departureDate` | 2026-03-12T14:00:00Z | 2026-04-02T09:30:00Z |
| `returnDate` | 2026-03-12T14:00:00Z | 2026-04-02T09:30:00Z |
| `airlineName` | Example Riverside Inn | Sample Park Hotel |
| `airlineCode` | example | example |
| `amount` | example | example |
| `cabin` | example | example |
| `countrySite` | 87 | 87 |
| `currencyCode` | USD | USD |

Outbound and return offers are separate rows, with the return searched 7 days later; fares can change after collection.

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
Use the OpenData MCP server to collect Travelstart Flight Offers data. Request: Departure airport or city: JNB; Arrival airport or city: CPT; Departure date: 2027-01-15. Return up to 20 rows (one row per entity) as a table with these columns: id, priceText, departureDate, returnDate, airlineName, airlineCode, amount, cabin, countrySite, currencyCode. Tell me how many rows were delivered and what they cost before showing them.
```

**Prompt to analyse the CSV**

```text
I attached a CSV export of Travelstart Flight Offers (10 columns, one row per entity). Sort by fare within one currency to find lower-priced offers. Filter by airline to compare its flight schedules. Compare trip lengths and checked-bag inclusion for similar routes. Use only the values in the file and point out empty columns instead of guessing. Note: Outbound and return offers are separate rows, with the return searched 7 days later; fares can change after collection.
```

## n8n, Clay and Make

All three run `lentic_clockss/travelstart-scraper` with your Apify token; cap spending with `maxTotalChargeUsd`.

**Apify API**

```bash
curl -X POST "https://api.apify.com/v2/acts/lentic_clockss~travelstart-scraper/run-sync-get-dataset-items?maxTotalChargeUsd=1" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"mode": "flightsSearch", "from": "JNB", "to": "CPT", "tripType": "oneway", "maxResults": 3}'
```

**n8n**: Apify node ([integration docs](https://docs.apify.com/platform/integrations/n8n)) → *Run an Actor and get dataset* → Actor `lentic_clockss/travelstart-scraper` → paste the example input. Or the [n8n-nodes-opendata-actors](https://github.com/kaneliu120/n8n-nodes-opendata-actors) community node with *Max Total Charge (USD)* (`maxTotalChargeUsd`, default $1).

**Clay**: *Run Apify Actor* ([Clay × Apify](https://www.clay.com/integrations/data-provider/apify)); replace the `{{…}}` placeholder with a column reference.

```json
{
  "actorId": "lentic_clockss/travelstart-scraper",
  "input": {
    "mode": "flightsSearch",
    "from": "JNB",
    "to": "CPT",
    "tripType": "oneway",
    "maxResults": 3,
    "query": "{{Query}}"
  }
}
```

**Make**: Apify *Run an Actor* ([integration docs](https://docs.apify.com/platform/integrations/make)) with *Run synchronously* → *Get Dataset Items* (`defaultDatasetId`) → Google Sheets / CRM.

## Pricing, billing and limits

- One delivered row = one billable unit on every channel. A confirmed empty result, an input error, a source failure or a timeout creates no billable rows.
- OpenData Shop: first 1,000 rows $5.00 per 1,000, additional rows $3.00 per 1,000, $1.00 minimum. Missing rows are credited to your account balance automatically ([refund policy](https://shop.opendata.best/pages/refund)).
- Apify: $0.003 per delivered row (Free plan) plus a $0.005 start event per GB of memory.
- MCP gateway: $0.005 per delivered row (prepaid OpenData balance).

### How much does it cost to scrape Travelstart?

Pricing is pay-per-event. At the default 512 MB, one start event costs $0.005 (one event per GB, minimum one). Platform usage is included.

| Apify plan | Start at 512 MB | Price per row | Price per 1,000 rows |
| --- | --- | --- | --- |
| Free | $0.005 | $0.003 | $3.00 |
| Starter | $0.005 | $0.0027 | $2.70 |
| Scale | $0.005 | $0.0024 | $2.40 |
| Business | $0.005 | $0.0021 | $2.10 |
| Platinum | $0.005 | $0.0021 | $2.10 |
| Diamond | $0.005 | $0.0021 | $2.10 |

`maxResults` applies per search or hotel ID: default 70, maximum 1000. Larger requests collect in parts of up to 70 rows. Every row type, including optional rooms, shares that input's budget and costs the same.

Free Apify-plan runs are capped at 200 rows and 10 runs of this Actor. The run also stops at **Maximum cost per run** (`maxTotalChargeUsd` in the API); availability or these limits may deliver fewer rows.

Example: one search delivering 3 rows on the Free plan costs `3 × $0.003 + $0.005 = $0.014` at 512 MB.

- The Apify Free plan includes **$5.00** in monthly usage credit (about **1,666 rows** at `$0.003` per row, within the 200-row cap).

### Limitations

- Use airport codes or recognized city names, with departure at least three days after the day you place the order; leaving Cabin empty selects Economy.
- The return flight is searched 7 days after Departure date, and outbound and return offers appear as separate rows.
- Hotel stays, passports, booking references, ticket issuance and airline contacts are excluded; nothing is booked and no account is needed.
- You can order 1 to 70,000 rows, and fares reflect availability at collection time.

- Prices and availability can change between collection and booking; rows are not reservations.
- Flight market choices do not imply worldwide bus or hotel coverage. Bus searches target South African services.
- No guaranteed number of matching rows, priced hotels or contact fields.
- Attribute lists are capped at 50 entries; hotel images are capped at 10.
- Use explicit future dates for repeatable comparisons. Defaults change with the day of the run.
- A plain (not graceful) abort stops the run immediately and delivers nothing.

## FAQ

**What information is in the Travelstart flights file?**

Each row describes a flight offer with its airline, cabin and destination. You can compare displayed fares in the stated currency and review departure and arrival times. Trip lengths are stored in milliseconds. Baggage details say whether checked bags come with every segment, and direction details separate outbound and return offers.

**How do I order Travelstart fares for a route?**

Enter the origin and destination airport codes, such as JNB and CPT, NBO and DXB or LOS and LHR; a city name also works when Travelstart's search box knows it. Choose the departure date and cabin; the return flight is searched 7 days later, and outbound and return offers come as separate rows.

**Does Travelstart data include passenger records or hotels?**

No. Only public flight search results on travelstart.com are read, for routes across Africa and the Middle East. Passenger passport details, booking references (PNR), ticket issuance, airline contacts and hotel stays are excluded. Fares change with dates and inventory. An order can ask for 1 to 70,000 rows.

**Can I compare airlines on the Johannesburg to Cape Town route?**

Yes. Order JNB-CPT for your dates, then group by airline to compare carriers, sort by fare to see the lowest fares and check the checked-bag information to see which fares include bags. For a longer route such as Nairobi to Dubai, compare trip length as well, and choose Cabin to compare Economy with Business.

**When will my Travelstart fare file be delivered?**

The flight offers are collected after you pay, so fares reflect the dates and seats on offer at collection time. Most orders arrive within 24–48 hours of payment and the latest is 72 hours; you download the file from the order page. If the route shows fewer offers than the rows you paid for, the amount for the missing rows is credited to your account balance automatically.

**Is it legal to scrape Travelstart?**

This Actor collects public data. You are responsible for Travelstart's terms and data-protection law; processing personal data requires a lawful basis.

**Why did my run end as ABORTED?**

Runs no longer pause as ABORTED when the timeout is too short; they end SUCCEEDED with partial results, as described above. ABORTED means the run was aborted. Use Abort gracefully to keep the rows collected so far and get a cursor.

**How many results can I get?**

Request 1–1000 rows per input with maxResults . Availability, your spending limit and free-plan caps may reduce delivery. Airport suggestions have a maximum of 50 source matches.

**Why are some fields empty?**

Travelstart may omit prices, airline names or contacts; hotel search can return unpriced inventory. An empty field is not a fabricated zero or a confirmed absence.

**Why do `leadAbsences` reasons look different from earlier runs?**

Since November 2026 the reasons are English codes; earlier runs returned two Chinese labels. If you filter on them, switch to the new values: Earlier label (JSON-escaped) Fields and rows New value "\u672c\u7ad9\u65e0" emails , person , web.website , web.socials on every row not_verified (emails are not read from Travelstart) , not_verified (contact names are not read from Travelstart) , not_verified (websites are not read from Travelstart) , not_verified (social links are not read from Travelstart) "\u672a\u9a8c\u8bc1" phones on hotel search and recommended rows not_on_list_page (phone comes from the hotel's details page) "\u672c\u7ad9\u65e0" address.postalCode , address.country , address.street , address.locality , geo on hotel search and recommended rows not_on_list_page (postal code comes from the hotel's details page) , not_on_list_page (country comes from the hotel's details page) , not_on_list_page (this hotel search result has no street) , not_on_list_page (this hotel search result has no city) , not_on_list_page (this hotel search result has no coordinates) "\u672c\u7ad9\u65e0" phones , address.* , geo on hotel rows with details ( hotelDetails , scrapeDetails ) where the details answer has the key but leaves it empty Not on source: hotel details response for hotel : hotel.phone is empty , naming hotel.address , hotel.zip , hotel.city , hotel.country or hotel.latitude and hotel.longitude are empty for the other fields "\u672c\u7ad9\u65e0" phones , address.* , geo on all other rows not_verified A Not on source value also sets quality.missingFields to not_present , with the same evidence in quality.evidence ; the other codes do not mean Travelstart lacks the value.

**How do I get room offers?**

Use hotelDetails with valid hotelIds and includeRooms: true ; offers depend on dates and occupancy.

**Why is my city query returning airports instead of hotels?**

A query alone selects suggestions ; set mode: hotelsSearch explicitly for a hotel city search.

## Related travel sources

- [Agoda Stays | Hotel Prices, Guest Ratings & Review Counts](agoda-com.md)
- [Airbnb Stays | Stay Totals, Guest Ratings & Photos](airbnb-com.md)
- [Booking.com Hotels & Lodging | Nightly Rates & Ratings](booking-com.md)
- [Despegar Latin America Hotels | Prices, Scores & Reviews](despegar-com.md)
- [Expedia Hotels & Car Rentals | Rates, Ratings & Links](expedia-com.md)
- [Skyscanner Flight Offers | Fares, Airlines & Partners](skyscanner-net.md)
- [Traveloka Hotel Stays | Nightly Rates, Stars & Reviews](traveloka-com.md)
- [Trip.com Hotels | Prices, Ratings & Review Counts](trip-com.md)
- [TripAdvisor Places | Hotels, Restaurants & Attractions](tripadvisor-com.md)

_Generated 2026-11-30 from the live shop catalog, the Actor schemas and README, and the channel configs. Every link returned HTTP 200 when generated._
