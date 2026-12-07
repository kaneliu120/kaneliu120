# Traveloka Hotel Stays | Nightly Rates, Stars & Reviews

**Traveloka 酒店住宿｜每晚房价、星级与评价**

Travel / 旅游出行 · Source: traveloka.com · Full web page: [https://kaneliu120.github.io/datasets/traveloka-com/](https://kaneliu120.github.io/datasets/traveloka-com/)

A spreadsheet of Traveloka hotel results for one Southeast Asian destination and your dates, one row per stay with its price in the local currency.

| | |
|---|---|
| Coverage | Traveloka hotel rates, rooms, guest reviews and flight offers across Southeast Asian markets, one row per entity. |
| Collection modes | Hotels, Flights, Activities, Car rental, Airport transfer, Trains |
| Markets (13) | English, Indonesia (IDR), Indonesian, Indonesia (IDR), English, Malaysia (MYR), English, Singapore (SGD), English, Philippines (PHP), English, Thailand (THB), Thai, Thailand (THB), English, Vietnam (VND), Vietnamese, Vietnam (VND), English, Australia (AUD), Japanese, Japan (JPY), Korean, Korea (KRW), English, global (USD) |
| Row contract | 1 row = 1 entity. Each row is one Traveloka hotel stay for your City or area, Check-in date and Check-out date. |
| Output fields | 95 documented; free sample has 41 columns, collected 2026-11-26 |
| Order size | 1–100,000 rows per shop order (default 200) |

## Where to get it

| Channel | Link |
|---|---|
| OpenData Shop | [Order as CSV or Excel (English product page)](https://shop.opendata.best/products/traveloka-stays) |
| OpenData Shop | [中文商品页](https://shop.opendata.best/products/traveloka-stays?lang=zh) |
| Free sample | [Online sample preview](https://shop.opendata.best/samples/traveloka-stays) |
| Free sample | [Download the sample CSV (no login)](https://shop.opendata.best/samples/traveloka-stays.csv) |
| Claude | [Connect Claude to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-claude) |
| Gemini | [Connect Gemini CLI to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-gemini) |
| MCP gateway | [OpenAPI description of this source's MCP tool](https://ai.opendata.best/s/traveloka-com/openapi.json) |
| Apify Store | [Apify Actor traveloka-scraper](https://apify.com/lentic_clockss/traveloka-scraper) |
| RapidAPI | [RapidAPI listing (Travel and Events Data team)](https://rapidapi.com/opendata-best-travel-and-events-data/api/traveloka-hotels-flights-and-reviews-data) |
| APIHub.io gateway | [OpenAPI 3.0 description of the APIHub.io gateway](https://ah-traveloka-com.opendata.best/s/traveloka-com/openapi.json) |
| n8n | [n8n-nodes-opendata-actors (OpenData Catalog node, source traveloka-com)](https://www.npmjs.com/package/n8n-nodes-opendata-actors) |
| Wiki | [Encyclopedia article for this Actor / Worker](https://kaneliu120.github.io/wiki/actors/traveloka-com/) |
| Wiki | [Directory of all public Apify Actors and Workers](https://kaneliu120.github.io/wiki/apify-actors/) |
| Hugging Face | [Sample CSV on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/samples/traveloka-stays.csv) |
| Hugging Face | [Product documentation on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/products/traveloka-com.md) |
| Web page | [https://kaneliu120.github.io/datasets/traveloka-com/](https://kaneliu120.github.io/datasets/traveloka-com/) |

MCP endpoint for this source: `https://ai.opendata.best/s/traveloka-com/mcp` · all sources: `https://ai.opendata.best/mcp` (MCP clients only).

## Overview

You get a file with one row per hotel stay, read from public Traveloka search results for your destination and dates.

You can compare property names, accommodation types and star ratings. Guest scores and review counts help you compare feedback. Prices are per room per night in the chosen country site’s currency, with stay totals and taxes shown separately when published. Area names, map positions, photos and listing links help you review locations. Cancellation and payment details add context.

Coverage includes Traveloka sites for Indonesia, Malaysia, Singapore, the Philippines, Thailand and Vietnam.

### What the file contains

- **Hotels and locations.** You get property names and accommodation types, with areas, map positions, photos and listing links.
- **Prices for your stay.** You can compare nightly room prices, taxes and stay totals in the chosen currency, alongside your stay dates.
- **Stars and guest reviews.** You can compare hotel star ratings, guest scores and review counts to review guest feedback.
- **Cancellation and payment.** You can see available free-cancellation and payment details alongside listed hotel features.

### What does Traveloka Scraper do?

Traveloka Scraper collects public travel listings from `traveloka.com`. It does not make bookings or access private accounts, and is not affiliated with Traveloka.

- **Hotels:** date-specific prices, ratings and locations. Hotel-list URLs instead return advertised “from” prices.
- **Details and reviews:** `enrichDetails` adds hotel information and separate room rows; `includeReviews` adds separate review rows. Both default to `false`. Each extra row is billed at the same price as a hotel row.
- **Flights:** fares and itinerary fields where available.
- **Other services:** relevant page links, not bookable inventory or confirmed fares.

Locales cover Indonesia, Malaysia, Singapore, the Philippines, Thailand, Vietnam, Australia, Japan, Korea and global English. Service availability varies by locale.

### What data can you extract from Traveloka?

Every row has `rowType` and `id`. Fields depend on the service and what Traveloka shows; missing values may be omitted.

#### Hotel rows

| Field | Description | Example |
| --- | --- | --- |
| `rowType` | Entity type | `hotel` |
| `id` | Hotel identifier | `148997` |
| `name` | Hotel name | `Example Hotel` |
| `url` | Traveloka listing | `https://www.traveloka.com/en-sg/hotel/indonesia/aston-kuta-hotel--residence-148997` |
| `area` | Hotel area | `Kuta, Badung` |
| `starRating` | Hotel stars | `4` |
| `rating` | Guest score | `8.7` |
| `reviewCount` | Reported review count | `3271` |
| `price` | Nightly or advertised starting price | `55.01` |
| `currency` | Price currency | `SGD` |
| `priceType` | Meaning of the price | `per_room_per_night` |
| `priceBeforeTaxes` | Nightly price before tax | `45.46` |
| `taxesAndFees` | Nightly taxes and fees | `9.55` |
| `originalPrice` | Higher crossed-out price, if shown | `65.00` |
| `totalPrice` | Total for the requested stay | `110.02` |
| `freeCancellation` | Cancellation flag | `true` |
| `sponsored` | Sponsored placement | `false` |

Details can also add `address`, `postalCode`, `checkInTime`, `checkOutTime`, `facilities`, `policies`, `description` and `reviewSources`. Coordinates, photos and stay dates are included where available.

#### Room rows

| Field | Description | Example |
| --- | --- | --- |
| `rowType` | Entity type | `room` |
| `parentId` | Parent hotel ID | `148997` |
| `name` | Room name | `Deluxe Room` |
| `price` | Room offer price, if available | `65.00` |
| `maxOccupancy` | Maximum guests | `2` |
| `breakfast` | Breakfast terms | `Breakfast Included` |
| `refundable` | Refundable rate flag | `true` |
| `cancellationPolicy` | Cancellation terms | `Free cancellation` |
| `remainingRooms` | Remaining rooms shown | `2` |

Room and review rows also carry `parentName`, `parentUrl` and `parentLocation`. A room can be an unpriced catalog entry if no dated offer is available.

#### Review rows

| Field | Description | Example |
| --- | --- | --- |
| `rowType` | Entity type | `review` |
| `parentId` | Parent hotel ID | `148997` |
| `reviewId` | Source review ID, if present | `review-example` |
| `rating` | Review score | `9.0` |
| `text` | Review text | `Comfortable room.` |
| `originalText` | Original text when supplied alongside a translation | `Comfortable room.` |
| `date` | Review date | `2026-10-01` |
| `reviewSource` | Review provider | `TRAVELOKA` |

#### Flight rows

| Field | Description | Example |
| --- | --- | --- |
| `rowType` | Entity type | `flight` |
| `airline` | Airline name | `Example Airline` |
| `departureAirport` | Departure airport | `CGK` |
| `arrivalAirport` | Arrival airport | `DPS` |
| `departureTime` | Displayed departure time | `09:00` |
| `arrivalTime` | Displayed arrival time | `12:00` |
| `duration` | Displayed duration | `2h` |
| `stops` | Stop information | `Direct` |
| `price` | Displayed fare | `120.00` |

#### Activity links

| Field | Description | Example |
| --- | --- | --- |
| `rowType` | Entity type | `activity_link` |
| `name` | Link text | `Example activity` |
| `locale` | Selected locale | `en-sg` |

#### Car rental links

| Field | Description | Example |
| --- | --- | --- |
| `rowType` | Entity type | `car_rental_link` |
| `name` | Link text | `Example car rental` |
| `locale` | Selected locale | `en-sg` |

#### Airport transfer links

| Field | Description | Example |
| --- | --- | --- |
| `rowType` | Entity type | `airport_transfer_link` |
| `name` | Link text | `Example airport transfer` |
| `locale` | Selected locale | `en-sg` |

#### Train links

| Field | Description | Example |
| --- | --- | --- |
| `rowType` | Entity type | `train_link` |
| `name` | Link text | `Example train route` |
| `locale` | Selected locale | `en-id` |

All four link types include `url`; they do not represent confirmed availability.

### How to scrape Traveloka

1. Open Traveloka Scraper in Apify Console.
2. Fill a target, such as `destination: "Bali"`.
3. Set `maxResults` to `3` for a small first run.
4. Click **Start** and wait for completion.
5. Open the dataset and download it or read it through the API.

Empty input with `service` left on `auto` starts a Bali hotel example with at most 3 rows. Normal event charges apply. Filling a hotel target selects hotels automatically; filling `origin` selects flights. Conflicting targets take priority in this order: `hotelListUrl`, `geoId`, `origin`, `destination`.

#### Hotels

Use `destination` for a place name or `geoId` for an exact area. Explicit `service: "hotels"` without a target uses Bali and your normal row limit. Check-in defaults to 21 days ahead, with a two-night stay.

#### Flights

Fill `origin` and `destination` with three-letter IATA codes. Explicit `service: "flights"` defaults missing codes to `CGK` and `DPS`. Departure defaults to 28 days ahead; a round trip defaults to returning seven days later.

#### Activities

Set `service` to `activities`; no destination is needed. Results are links from the selected locale's activities page.

#### Car rental

Set `service` to `car_rental` for car-rental page links, not vehicle availability.

#### Airport transfer

Set `service` to `airport_transfer` for transfer page links, not journey quotes.

#### Trains

Set `service` to `trains` for train page links. A missing page or redirect to the home page is treated as a failure, not a successful train search.

### What you can do with it

- Sort by nightly room price within the same currency.
- Filter by accommodation type to compare hotels with resorts.
- Compare guest scores alongside review counts.

### Why use this Traveloka scraper?

- **Pay for delivered rows:** unsuccessful searches do not create row charges.
- **Keep delivered results.** A run that reaches its timeout delivers the rows collected so far and gives you a cursor to continue.
- **Separate entities:** hotels, rooms and reviews can be joined by `parentId`.
- **Check missing fields:** unavailable information stays empty or absent instead of becoming invented values.
- **No proxy setup:** you do not need to set up proxies.

## 中文说明

每条是一处对应所填“城市或地区”、“入住日期”和“退房日期”的 Traveloka 酒店住宿。可选择“Traveloka 国家站”，比较每间房每晚价格、酒店类型和住客反馈。

你会得到一份文件，每条是一处酒店住宿，来自 Traveloka 对所选目的地和日期的公开搜索结果。

你可以比较住宿名称、类型和酒店星级，通过住客评分和评价数量比较反馈。价格为所选国家站币种下的每间房每晚价格，住宿总价和税费在公开时单独列出。区域名称、地图位置、照片和房源链接方便你了解位置。取消和付款详情可供参考。

覆盖 Traveloka 的印度尼西亚、马来西亚、新加坡、菲律宾、泰国和越南站点。

- **酒店与位置**：你会得到住宿名称和类型，以及区域、地图位置、照片和房源链接。
- **住宿价格**：你可以结合住宿日期，比较所选币种下的每间房每晚价格、税费和住宿总价。
- **星级与住客评价**：你可以比较酒店星级、住客评分和评价数量，了解住客反馈。
- **取消与付款**：你可以查看有提供的免费取消及付款详情，以及列出的酒店特点。

**用法**

- 在同一币种内按每间房每晚价格排序。
- 按住宿类型筛选，比较酒店和度假村。
- 结合评价数量比较住客评分。

**限制**

- 入住日期至少在下单当天 3 天后，住宿最多 30 晚；国家站留空时使用印度尼西亚站及印尼盾。
- 不含机票、活动、租车、机场接送、火车和旅行保险。
- 不含房东私人联系方式、会员折扣，也不代你预订。
- 可要 1 至 100,000 条，价格反映采集时情况。

## Input parameters

All 26 parameters of the Apify Actor `lentic_clockss/traveloka-scraper` (from its input schema).

| Parameter | Title | Type | Default / allowed | What it does |
|---|---|---|---|---|
| `service` | Service | string | default `"auto"`; one of `auto`, `hotels`, `flights`, `activities`, `car_rental`, `airport_transfer`, `trains` | What to collect. Auto picks Hotels when you fill Destination, Hotel geo ID or Hotel list URL, and Flights when you fill Origin. Hotels come from Traveloka's own hotel search with live prices for your dates; flights from the flight search page; the other services list links from their Traveloka pages and need no destination. |
| `destination` | Destination | string | — | Hotels: a city, region or area as you would type it on Traveloka (Bali, Ubud, Bangkok, Singapore). Flights: destination airport IATA code (e.g. DPS). Leave every target empty with Service on Auto for a short example run. |
| `origin` | Origin IATA (flights) | string | — | Flights: origin airport IATA code (e.g. CGK). Filling it with Service on Auto runs a flight search. With Service = Flights and no codes, the route is CGK to DPS. |
| `hotelListUrl` | Hotel list URL (optional) | string | — | A Traveloka hotel area or region URL, such as https://www.traveloka.com/en-id/hotel/indonesia/area/ubud-102771. Returns hotels up to your row limit, with advertised starting prices rather than rates for your dates. |
| `geoId` | Hotel geo ID (optional) | string | — | Traveloka's id of the city/area (e.g. 102746 = Bali). Use it instead of Destination to skip the lookup. |
| `maxResults` | Max results per search | integer | default `70`; 1–500 | Maximum rows for this destination, geo ID, hotel-list URL, flight route, or other scalar service target. The default is 70; larger values are collected in parts of 70. Hotels, room offers, reviews, flights, and all other row types count together. The run stops at your maximum total charge. Free Apify plan users are limited to 200 rows per run and 10 total runs. |
| `checkin` | Check-in | string | — | Hotels: check-in date, YYYY-MM-DD. Default: 21 days from today. |
| `checkout` | Check-out | string | — | Hotels: check-out date, YYYY-MM-DD, after check-in, at most 30 nights. Default: 2 nights. |
| `adults` | Adults | integer | default `2`; 1–… | Number of adults. |
| `children` | Children | integer | default `0`; 0–… | Number of children. With hotels, set Child ages instead (one age per child). |
| `childAges` | Child ages (hotels) | array | — | One age (0-17) per child, e.g. [7, 10]. |
| `rooms` | Rooms | integer | default `1`; 1–… | Number of hotel rooms. |
| `enrichDetails` | Hotel details and rooms | boolean | default `false` | Add hotel details and separate room rows for up to the first 100 hotels, within your combined row limit. Room rows are billed individually and may be unpriced catalog entries when dated offers are unavailable. |
| `includeReviews` | Hotel reviews | boolean | default `false` | Add reviews shown on the hotel page as separate billed rows, within maxReviews and the combined row limit. This is a sample, not the full review history. |
| `maxReviews` | Max reviews per hotel | integer | default `20`; 1–20 | Maximum review rows per hotel when includeReviews is enabled, from 1 to 20. Reviews share maxResults with hotel and room rows. |
| `departureDate` | Departure date | string | — | Flights: departure date, YYYY-MM-DD. Default: 28 days from today. |
| `returnDate` | Return date | string | — | Flights (round trip): return date, YYYY-MM-DD. Default: 7 days after departure. |
| `tripType` | Trip type | string | default `"oneway"`; one of `oneway`, `roundtrip` | oneway or roundtrip for flights. |
| `cabinClass` | Cabin class | string | default `"ECONOMY"`; one of `ECONOMY`, `PREMIUM_ECONOMY`, `BUSINESS`, `FIRST` | Flight cabin class. |
| `infants` | Infants | integer | default `0`; 0–… | Number of infants. |
| `locale` | Locale | string | default `"en-sg"`; one of `en-id`, `id-id`, `en-my`, `en-sg`, `en-ph`, `en-th`, `th-th`, `en-vn`, `vi-vn`, `en-au`, `ja-jp`, `ko-kr`, `en-en` | Traveloka site language and market (e.g. en-sg = English, Singapore dollars). Sets the default currency. |
| `currency` | Currency | string | — | Optional currency override (e.g. USD). Defaults to the locale's currency. |
| `domain` | Domain | string | default `"www.traveloka.com"` | Host. Default www.traveloka.com. |
| `proxyCountry` | Collection country hint | string | — | Optional two-letter country code, such as SG. Leave empty to use the selected market. |
| `workerBaseUrl` | Developer test setting | string | — | Leave empty. Used only by the developer for testing. |
| `cursor` | Continue from cursor | string | — | Continue a run that stopped at its time limit or was aborted gracefully: paste RUN_SUMMARY.nextCursor from that run and keep the rest of the input the same. A cursor works once and is valid for 6 hours. Usually leave empty. |

### Example input

**Example input**

```json
{
  "destination": "Bali",
  "maxResults": 3
}
```

**Example input**

```json
{
  "destination": "Ubud",
  "enrichDetails": true,
  "includeReviews": true,
  "maxReviews": 2,
  "maxResults": 5
}
```

**Example input**

```json
{
  "hotelListUrl": "https://www.traveloka.com/en-id/hotel/indonesia/area/ubud-102771",
  "maxResults": 3
}
```

## Output fields

| Field | Type | Title | Description |
|---|---|---|---|
| `rowType` | string \| null |  |  |
| `id` | string \| null |  |  |
| `parentId` | string \| null |  |  |
| `parentName` | string \| null |  |  |
| `parentUrl` | string \| null |  |  |
| `parentLocation` | string \| object \| null |  |  |
| `hotelName` | string \| null |  |  |
| `roomId` | string \| null |  |  |
| `roomInventoryId` | string \| null |  |  |
| `roomOfferCount` | integer \| null |  |  |
| `maxOccupancy` | integer \| null |  |  |
| `sizeSqm` | number \| null |  |  |
| `breakfast` | string \| null |  |  |
| `refundable` | boolean \| null |  |  |
| `cancellationPolicy` | string \| null |  |  |
| `remainingRooms` | integer \| null |  |  |
| `reviewId` | string \| null |  |  |
| `reviewSampleCount` | integer \| null |  |  |
| `text` | string \| null |  |  |
| `originalText` | string \| null |  |  |
| `reviewerName` | string \| null |  |  |
| `date` | string \| null |  |  |
| `reviewSource` | string \| null |  |  |
| `source` | string \| null |  |  |
| `service` | string \| null |  |  |
| `locale` | string \| null |  |  |
| `hotelId` | string \| null |  |  |
| `listingId` | string \| null |  |  |
| `name` | string \| null |  |  |
| `price` | number \| null |  |  |
| `rating` | number \| null |  |  |
| `area` | string \| null |  |  |
| `geoId` | string \| null |  |  |
| `currency` | string \| null |  |  |
| `url` | string \| null |  |  |
| `origin` | string \| null |  |  |
| `destination` | string \| null |  |  |
| `checkin` | string \| null |  |  |
| `checkout` | string \| null |  |  |
| `scrapedAt` | string \| null |  |  |
| `type` | string \| null |  |  |
| `accommodationType` | string \| null |  |  |
| `travelTheme` | string \| null |  |  |
| `ratingText` | string \| null |  |  |
| `priceType` | string \| null |  |  |
| `dealLabel` | string \| null |  |  |
| `imageUrl` | string \| null |  |  |
| `searchId` | string \| null |  |  |
| `address` | string \| null |  |  |
| `city` | string \| null |  |  |
| `province` | string \| null |  |  |
| `postalCode` | string \| null |  |  |
| `country` | string \| null |  |  |
| `checkInTime` | string \| null |  |  |
| `checkOutTime` | string \| null |  |  |
| `description` | string \| null |  |  |
| `airline` | string \| null |  |  |
| `departureTime` | string \| null |  |  |
| `arrivalTime` | string \| null |  |  |
| `departureAirport` | string \| null |  |  |
| `arrivalAirport` | string \| null |  |  |
| `duration` | string \| null |  |  |
| `stops` | string \| null |  |  |
| `departureDate` | string \| null |  |  |
| `returnDate` | string \| null |  |  |
| `cabinClass` | string \| null |  |  |
| `roomsSource` | string \| null |  |  |
| `flightCardId` | string \| null |  |  |
| `starRating` | number \| null |  |  |
| `ratingScale` | number \| null |  |  |
| `latitude` | number \| null |  |  |
| `longitude` | number \| null |  |  |
| `priceBeforeTaxes` | number \| null |  |  |
| `taxesAndFees` | number \| null |  |  |
| `originalPrice` | number \| null |  |  |
| `totalPrice` | number \| null |  |  |
| `reviewCount` | integer \| null |  |  |
| `rank` | integer \| null |  |  |
| `nights` | integer \| null |  |  |
| `adults` | integer \| null |  |  |
| `children` | integer \| null |  |  |
| `roomsRequested` | integer \| null |  |  |
| `numberOfRooms` | integer \| null |  |  |
| `builtYear` | integer \| null |  |  |
| `available` | boolean \| null |  |  |
| `freeCancellation` | boolean \| null |  |  |
| `hotelFreeCancellation` | boolean \| null |  |  |
| `payAtHotel` | boolean \| null |  |  |
| `sponsored` | boolean \| null |  |  |
| `imageUrls` | array \| null |  |  |
| `features` | array \| null |  |  |
| `facilities` | array \| null |  |  |
| `policies` | array \| null |  |  |
| `reviewSources` | array \| null |  |  |
| `priceDisplay` | string \| null |  |  |

## Sample preview

All 3 rows of the free sample, one column per line; personal contact columns removed and emails masked. [Full sample CSV](https://shop.opendata.best/samples/traveloka-stays.csv)

| Column | Row 1 | Row 2 | Row 3 |
|---|---|---|---|
| `source` | traveloka.com | traveloka.com | traveloka.com |
| `service` | hotels | hotels | hotels |
| `type` | hotel | hotel | hotel |
| `listingId` | 3000010016201 | 3000020019601 | 461763 |
| `hotelId` | 3000010016201 | 3000020019601 | 461763 |
| `name` | The Anvaya Beach Resort Bali | The Apurva Kempinski Bali | Lv8 Resort Hotel |
| `url` | https://www.traveloka.com/en-id/hotel/indonesia/the-anvaya-beach-resort-bali-30… | https://www.traveloka.com/en-id/hotel/indonesia/the-apurva-kempinski-bali-30000… | https://www.traveloka.com/en-id/hotel/indonesia/lv8-resort-hotel-461763 |
| `accommodationType` | Resorts | Hotels | Resorts |
| `starRating` | 5 | 5 | 5 |
| `rating` | 9 | 9 | 8.6 |
| `ratingScale` | 10 | 10 | 10 |
| `reviewCount` | 3348 | 1837 | 4646 |
| `area` | Kuta, Badung | Nusa Dua Beach, Nusa Dua | Canggu, North Kuta |
| `latitude` | -8.7326094 | -8.828413 | -8.66891145764746 |
| `longitude` | 115.16728599999999 | 115.216006 | 115.140938758632 |
| `price` | 2817750 | 7763025 | 1427930 |
| `priceBeforeTaxes` | 2307739 | 6415723 | 1169476 |
| `taxesAndFees` | 510010 | 1347302 | 258453 |
| `originalPrice` | 4143750 |  | 2268000 |
| `totalPrice` | 5635500 | 15526050 | 2855860 |
| `currency` | IDR | IDR | IDR |
| `priceType` | per_room_per_night | per_room_per_night | per_room_per_night |
| `hotelFreeCancellation` | true | true | true |
| `payAtHotel` | false | false | false |
| `dealLabel` | Special for you! |  | Featured Hotel |
| `features` | ["Great value in its class","Free Cancellation available"] | ["Free Cancellation available"] | ["Free Cancellation available"] |
| `imageUrl` | https://img.cnt.traveloka.com/tvlk/apr-asset/Ixf4aptF5N2Qdfmh4fGGYhTN274kJXuNMk… | https://img.cnt.traveloka.com/tvlk/apr-asset/dgXfoyh24ryQLRcGq00cIdKHRmotrWLNlv… | https://img.cnt.traveloka.com/tvlk/apr-asset/dgXfoyh24ryQLRcGq00cIdKHRmotrWLNlv… |
| `imageUrls` | ["https://img.cnt.traveloka.com/tvlk/apr-asset/Ixf4aptF5N2Qdfmh4fGGYhTN274kJXuN… | ["https://img.cnt.traveloka.com/tvlk/apr-asset/dgXfoyh24ryQLRcGq00cIdKHRmotrWLN… | ["https://img.cnt.traveloka.com/tvlk/apr-asset/dgXfoyh24ryQLRcGq00cIdKHRmotrWLN… |
| `rank` | 1 | 2 | 3 |
| `sponsored` | false | false | false |
| `checkin` | 2027-01-15 | 2027-01-15 | 2027-01-15 |
| `checkout` | 2027-01-17 | 2027-01-17 | 2027-01-17 |
| `nights` | 2 | 2 | 2 |
| `adults` | 2 | 2 | 2 |
| `children` | 0 | 0 | 0 |
| `roomsRequested` | 1 | 1 | 1 |
| `destination` | Bali, Indonesia | Bali, Indonesia | Bali, Indonesia |
| `geoId` | 102746 | 102746 | 102746 |
| `searchId` | 1882877176800371497 | 1882877176800371497 | 1882877176800371497 |
| `locale` | en-id | en-id | en-id |
| `scrapedAt` | 2026-11-26T00:06:46Z | 2026-11-26T00:06:46Z | 2026-11-26T00:06:46Z |

Prices are per room per night for your dates; stay totals and taxes are separate details when published.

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
Use the OpenData MCP server to collect Traveloka Hotel Stays data. Request: City or area: Bali; Check-in date: 2027-01-15; Check-out date: 2027-01-17. Return up to 20 rows (one row per entity) as a table with these columns: source, service, type, listingId, hotelId, name, url, accommodationType, starRating, rating. Tell me how many rows were delivered and what they cost before showing them.
```

**Prompt to analyse the CSV**

```text
I attached a CSV export of Traveloka Hotel Stays (41 columns, one row per entity). Sort by nightly room price within the same currency. Filter by accommodation type to compare hotels with resorts. Compare guest scores alongside review counts. Use only the values in the file and point out empty columns instead of guessing. Note: Prices are per room per night for your dates; stay totals and taxes are separate details when published.
```

## n8n, Clay and Make

All three run `lentic_clockss/traveloka-scraper` with your Apify token; cap spending with `maxTotalChargeUsd`.

**Apify API**

```bash
curl -X POST "https://api.apify.com/v2/acts/lentic_clockss~traveloka-scraper/run-sync-get-dataset-items?maxTotalChargeUsd=1" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"destination": "Bali", "maxResults": 3}'
```

**n8n**: Apify node ([integration docs](https://docs.apify.com/platform/integrations/n8n)) → *Run an Actor and get dataset* → Actor `lentic_clockss/traveloka-scraper` → paste the example input. Or the [n8n-nodes-opendata-actors](https://github.com/kaneliu120/n8n-nodes-opendata-actors) community node with *Max Total Charge (USD)* (`maxTotalChargeUsd`, default $1).

**Clay**: *Run Apify Actor* ([Clay × Apify](https://www.clay.com/integrations/data-provider/apify)); replace the `{{…}}` placeholder with a column reference.

```json
{
  "actorId": "lentic_clockss/traveloka-scraper",
  "input": {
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

### How much does it cost to scrape Traveloka?

Pricing is pay-per-event. An Actor start event costs $0.005, with one event per GB of allocated memory and a minimum of one. At the default **512 MB**, the start charge is **$0.005**. Platform usage is included in these prices.

| Apify plan | Start at 512 MB | Price per row | Price per 1,000 rows |
| --- | --- | --- | --- |
| Free | $0.005 | $0.003 | $3.00 |
| Starter | $0.005 | $0.003 | $3.00 |
| Scale | $0.005 | $0.0026 | $2.60 |
| Business | $0.005 | $0.0022 | $2.20 |
| Platinum | $0.005 | $0.002 | $2.00 |
| Diamond | $0.005 | $0.0016 | $1.60 |

`maxResults` applies to the run's single destination, area ID, hotel-list URL, flight route or service input. It defaults to 70; larger counts are collected in parts of 70, up to the input limit of 500. All row types share the limit: `maxResults: 3` can mean one hotel and two room/review rows, not three hotels plus unlimited children.

Free Apify plan users are limited to 200 rows per run and 10 total runs of this Actor. These are publisher-set limits. The whole run also stops at your **Maximum cost per run** (`maxTotalChargeUsd` in the API).

Example: 5 delivered rows on the Free plan at 512 MB cost `5 × $0.003 + $0.005 = $0.020`.

- The Apify Free plan includes **$5.00** in monthly usage credit (about **1,666 rows** at `$0.003` per row across Free-plan runs capped at 200 rows per run).

### Limitations

- Choose check-in at least 3 days after ordering and a stay of at most 30 nights; an empty country site uses Indonesia and rupiah.
- Flights, activities, car rentals, airport transfers, trains and travel insurance are excluded.
- Private host contacts, loyalty discounts and bookings on your behalf are excluded.
- You can order 1 to 100,000 rows, with prices reflecting collection time.

- One scalar input per run; no destination or route arrays.
- Hotel details cover at most the first 100 hotels, subject to the shared row limit.
- Reviews are a page-provided sample, at most 20 per hotel, not the full review history.
- Activities, car rental, airport transfer and trains provide links only. Train pages may be unavailable in a locale.
- Locale selection does not guarantee every service or translated text is available.
- Prices and availability can change after collection. The Actor does not reserve a price.
- Attribute lists such as photos, facilities and policies are capped at 50 entries, sometimes fewer.
- A plain (not graceful) abort stops the run immediately and delivers nothing.

## FAQ

**What information is in the Traveloka file?**

Each row describes a hotel stay with its name, accommodation type and listing link. You can compare star ratings, guest scores and review counts. Prices are per room per night for your dates, in the chosen country site’s currency. Stay totals and taxes, areas, photos and map positions are included when published. The sample on this page shows the exact column names.

**What do I enter to order Traveloka data for a city?**

Enter a destination city or tourist region, such as Jakarta, Bali, Bangkok or Kuala Lumpur, with your check-in and check-out dates; pick a check-in at least 3 days after your order and a stay of at most 30 nights. Choose the Traveloka country site to set the currency; left empty, the Indonesian site in rupiah is used.

**Which countries does Traveloka data cover?**

Public Traveloka listings on its sites for Indonesia, Malaysia, Thailand, Vietnam, the Philippines and Singapore. The currency matches the country site. Hotel stays are in scope; flights, activities and travel insurance are not part of this product. Host phone numbers, loyalty discounts and bookings are not included. An order can ask for 1 to 100,000 rows.

**Can I compare Bali villa prices on Traveloka?**

Yes. Order Bali for your dates and you get resort villas and hotels as separate rows; sort by price and filter by accommodation type. For city hotels, a Jakarta order lists nightly rates for your dates, with star ratings and review counts next to each price.

**When will my Traveloka file be delivered?**

The hotel results are collected from public Traveloka pages after payment, so prices are those shown on the country site at that time. Most orders arrive within 24–48 hours and every order within 72 hours of payment; download the file from the order page. If the destination returns fewer listings than you paid for, the amount for the missing rows is credited to your account balance automatically.

**Is it legal to scrape Traveloka?**

This Actor collects public data. You are responsible for applicable terms and data-protection law. Personal data, including review content, needs a lawful basis; consult qualified counsel when uncertain.

**Why did my run end as ABORTED?**

Runs no longer pause as ABORTED when the timeout is too short; they end SUCCEEDED with partial results, as described above. ABORTED means the run was aborted. Use Abort gracefully to keep the rows collected so far and get a cursor.

**How many results can I get?**

Request 1–500 rows for one input. Free-plan runs stop at 200; your cost limit and available results can reduce this further. Multiple destinations or routes require separate runs.

**Why are some fields empty?**

Traveloka may not show them for that listing, locale or date. Room catalog entries can lack prices. Detail fields also require enrichDetails and enough remaining rows.

**Do I need a geoId?**

No. Use a destination name, or supply geoId to select an exact area when a name is ambiguous.

**Are hotel prices for my dates?**

Normal searches use your dates. Hotel-list URLs return priceType: "seo_from_price" , an advertised starting price rather than a dated quote.

**Why did a search return no rows?**

An unresolved destination or no matching availability can finish successfully with zero rows and an explanation. A search that cannot load results can fail instead. Check RUN_SUMMARY or ERROR_SUMMARY .

## Related travel sources

- [Agoda Stays | Hotel Prices, Guest Ratings & Review Counts](agoda-com.md)
- [Airbnb Stays | Stay Totals, Guest Ratings & Photos](airbnb-com.md)
- [Booking.com Hotels & Lodging | Nightly Rates & Ratings](booking-com.md)
- [Despegar Latin America Hotels | Prices, Scores & Reviews](despegar-com.md)
- [Expedia Hotels & Car Rentals | Rates, Ratings & Links](expedia-com.md)
- [Skyscanner Flight Offers | Fares, Airlines & Partners](skyscanner-net.md)
- [Travelstart Flight Offers | Fares, Airlines & Baggage Rules](travelstart-com.md)
- [Trip.com Hotels | Prices, Ratings & Review Counts](trip-com.md)
- [TripAdvisor Places | Hotels, Restaurants & Attractions](tripadvisor-com.md)

_Generated 2026-11-30 from the live shop catalog, the Actor schemas and README, and the channel configs. Every link returned HTTP 200 when generated._
