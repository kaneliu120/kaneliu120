# TripAdvisor Places | Hotels, Restaurants & Attractions

**TripAdvisor 地点｜酒店、餐厅与景点**

Travel / 旅游出行 · Source: tripadvisor.com · Full web page: [https://kaneliu120.github.io/datasets/tripadvisor-com/](https://kaneliu120.github.io/datasets/tripadvisor-com/)

A spreadsheet of TripAdvisor listings for one destination and one kind of place, hotels, restaurants or attractions, one row per venue.

| | |
|---|---|
| Coverage | Tripadvisor hotel rates, restaurants, things to do and location lookups across global Tripadvisor domains, one row per entity. |
| Collection modes | Hotels, Restaurants, Attractions, Sitemap, Location lookup |
| Row contract | 1 row = 1 entity. Each row is one public TripAdvisor venue for your Kind of place and City or region. |
| Output fields | 89 documented; free sample has 35 columns, collected 2026-11-26 |
| Order size | 1–100,000 rows per shop order (default 200) |

## Where to get it

| Channel | Link |
|---|---|
| OpenData Shop | [Order as CSV or Excel (English product page)](https://shop.opendata.best/products/tripadvisor-places) |
| OpenData Shop | [中文商品页](https://shop.opendata.best/products/tripadvisor-places?lang=zh) |
| Free sample | [Online sample preview](https://shop.opendata.best/samples/tripadvisor-places) |
| Free sample | [Download the sample CSV (no login)](https://shop.opendata.best/samples/tripadvisor-places.csv) |
| Claude | [Connect Claude to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-claude) |
| Gemini | [Connect Gemini CLI to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-gemini) |
| MCP gateway | [OpenAPI description of this source's MCP tool](https://ai.opendata.best/s/tripadvisor-com/openapi.json) |
| Apify Store | [Apify Actor tripadvisor-scraper](https://apify.com/lentic_clockss/tripadvisor-scraper) |
| x402 (USDC on Base) | [OpenAPI description, pay per row without an account](https://x402.opendata.best/s/tripadvisor-com/openapi.json) |
| RapidAPI | [RapidAPI listing (Travel and Events Data team)](https://rapidapi.com/opendata-best-travel-and-events-data/api/tripadvisor-hotels-restaurants-and-attractions-data) |
| APIHub.io gateway | [OpenAPI 3.0 description of the APIHub.io gateway](https://ah-tripadvisor-com.opendata.best/s/tripadvisor-com/openapi.json) |
| n8n | [n8n-nodes-opendata-actors (OpenData Catalog node, source tripadvisor-com)](https://www.npmjs.com/package/n8n-nodes-opendata-actors) |
| Wiki | [Encyclopedia article for this Actor / Worker](https://kaneliu120.github.io/wiki/actors/tripadvisor-com/) |
| Wiki | [Directory of all public Apify Actors and Workers](https://kaneliu120.github.io/wiki/apify-actors/) |
| Hugging Face | [Sample CSV on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/samples/tripadvisor-places.csv) |
| Hugging Face | [Product documentation on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/products/tripadvisor-com.md) |
| Web page | [https://kaneliu120.github.io/datasets/tripadvisor-com/](https://kaneliu120.github.io/datasets/tripadvisor-com/) |

MCP endpoint for this source: `https://ai.opendata.best/s/tripadvisor-com/mcp` · all sources: `https://ai.opendata.best/mcp` (MCP clients only).

x402 pay-per-call endpoint: `https://x402.opendata.best/s/tripadvisor-com/v1/search` (402 quote, USDC on Base).

## Overview

You get a file with one row per venue, read from public TripAdvisor listing pages for your chosen Kind of place and City or region.

You can compare venue names, ratings and review counts, then open page links. Restaurant results show price bands, not exact meal prices, and can include cuisines, public phones and street addresses. Numeric prices and currency can be empty. Hotel quotes cover a two-night stay starting about three weeks after collection.

Coverage includes hotels, restaurants and attractions worldwide on www.tripadvisor.com.

### What the file contains

- **Places and categories.** You get venue names, the kind of place and destination, with restaurant cuisines and links to review each venue.
- **Ratings and reviews.** You can compare ratings and review counts and see which results are sponsored.
- **Prices and price bands.** Restaurants show price bands rather than exact meal prices, while hotel quotes cover a two-night stay starting about three weeks after collection.
- **Restaurant contacts.** Public restaurant phones and street addresses may be included, with private manager contacts excluded.

### What does Tripadvisor Scraper do?

Tripadvisor Scraper collects public place information for travel research, destination inventories, and comparisons. Each row describes one listing, inventory entry, or location. Choose one `service` and one destination per run; this Actor does not accept a list of destinations.

- **Hotels**: search accommodation, with optional stay dates and guest counts.
- **Restaurants**: collect ratings, cuisines, price bands, and available contact details.
- **Attractions**: collect things to do and distinguish attractions from tour products with `kind` when present.
- **Sitemap**: find available listing or geographic inventory entries by destination.
- **Location lookup**: resolve a location's name and place type.

Regional domains include `www.tripadvisor.com`, `www.tripadvisor.co.uk`, `www.tripadvisor.com.au`, `www.tripadvisor.de`, `www.tripadvisor.fr`, and `www.tripadvisor.co.jp`. Accepted domains do not guarantee identical coverage or fields in every market. Use a small run to check your destination.

### What data can you extract from Tripadvisor?

Fields vary by service and source availability. A missing price is not zero. `service` identifies the selected service, and `scrapedAt` records the collection time. The following tables show useful fields, not a guarantee that every row contains them.

#### Hotel rows

| Field | Description | Example |
| --- | --- | --- |
| `listingId` | Listing identifier | `123456` |
| `name` | Hotel name | `Example Riverside Hotel` |
| `url` | Listing link | `https://www.tripadvisor.com/Hotel_Review-g293916-d123456-Reviews-Example.html` |
| `rating` | Rating out of five | `4.5` |
| `reviewCount` | Number of reviews | `1280` |
| `price` | Available price amount, not necessarily the final total | `120` |
| `currency` | Currency reported with the price | `USD` |
| `quoteStatus` | Quote completion state | `incomplete` |
| `actualCheckin` | Check-in date returned by the site | `2027-01-12` |
| `actualCheckout` | Check-out date returned by the site | `2027-01-14` |

#### Restaurant rows

| Field | Description | Example |
| --- | --- | --- |
| `listingId` | Listing identifier | `234567` |
| `name` | Restaurant name | `Example Kitchen` |
| `url` | Restaurant listing link | `https://www.tripadvisor.com/Restaurant_Review-g186338-d234567-Reviews-Example.html` |
| `rating` | Rating out of five | `4.5` |
| `reviewCount` | Number of reviews | `320` |
| `cuisines` | Cuisine labels | `["Italian"]` |
| `priceTier` | Restaurant price band | `$$-$$$` |
| `phone` | Public business contact, when shown | `+1 555 0100` |
| `addressCountry` | Listing's geographic country | `United Kingdom` |
| `openStatusText` | Opening status text, when shown | `Open now` |

#### Attraction rows

| Field | Description | Example |
| --- | --- | --- |
| `listingId` | Listing identifier; not always a native numeric ID | `345678` |
| `name` | Attraction or product name | `Example City Museum` |
| `url` | Listing link | `https://www.tripadvisor.com/Attraction_Review-g294265-d345678-Reviews-Example.html` |
| `rating` | Rating out of five | `4.5` |
| `reviewCount` | Number of reviews | `640` |
| `kind` | Attraction or tour-product distinction | `attraction` |
| `geoId` | Geographic identifier, when present | `294265` |
| `price` | Displayed price, if present | `25` |
| `currency` | Currency supplied with the price | `SGD` |
| `scrapedAt` | Collection time in UTC | `2026-10-24T04:00:00+00:00` |

#### Sitemap rows

| Field | Description | Example |
| --- | --- | --- |
| `listingId` | Inventory entry identifier | `293916` |
| `name` | Listing or geographic name | `Bangkok` |
| `kind` | Entry category, such as a hotel or location | `location` |
| `geoId` | Geographic identifier | `293916` |
| `url` | Available listing or destination link | `https://www.tripadvisor.com/Tourism-g293916-Bangkok-Vacations.html` |
| `slug` | Name component of a URL | `Bangkok` |

#### Location lookup rows

| Field | Description | Example |
| --- | --- | --- |
| `listingId` | Identifier written as text | `293916` |
| `locationId` | Numeric location identifier | `293916` |
| `name` | Resolved location name | `Bangkok` |
| `geoName` | Resolved geographic name | `Bangkok` |
| `placeType` | Place classification, when available | `ACCOMMODATION` |
| `localizedName` | Localized display name, when available | `Bangkok` |

Lookup and geographic inventory rows may have no listing URL. For listing geography, use `addressCountry`, not `country`: the latter describes the search market, not the property's address.

### How to scrape Tripadvisor

1. Open Tripadvisor Scraper in Apify Console.
2. Choose `service` and enter `destination`, or a `regionId` for listings and location lookups.
3. Set `maxResults` to `3` or `5` for a first run.
4. Click **Start** and check the run status and dataset.
5. Download the rows or read the dataset through the API.

An empty JSON input, `{}`, starts a Bangkok hotel example limited to three rows. Normal event prices apply; it is not a free preview. Filling either target is enough for a listing search. The default service remains `hotels`; a destination name does not automatically select restaurants or attractions.

#### Hotels

Set `service` to `hotels`. Enter both stay dates for a specific trip. With dates omitted, check-in is 21 days ahead and check-out is 23 days ahead. Supplied dates are not automatically moved forward. `quotePoll` can wait for more complete quotes, but does not guarantee a price.

#### Restaurants

Set `service` to `restaurants` and enter a city or geographic ID. Use `domain`, `locale`, and `currency` together for a regional search. Restaurant price bands are not reservation totals.

#### Attractions

Set `service` to `attractions` and enter a destination. Check `kind` when distinguishing places to visit from bookable products. Phone numbers are not provided for attractions.

#### Sitemap

Set `service` to `sitemap` and use `destination`. Results are inventory entries, not fully enriched listings or a complete live catalog. A city match can return a geographic entry instead of individual places. Do not use `regionId` alone as a geographic filter for this service.

#### Location lookup

Set `service` to `location_lookup`. Supply a numeric `regionId` for a known location, or `destination` to resolve a name first. This returns location information, not reviews or a list of hotels.

### What you can do with it

- Sort by rating to compare venues of the same kind.
- Compare review counts alongside ratings before shortlisting places.
- Filter by displayed price band to compare similar restaurants.

### Why use this Tripadvisor scraper?

- **Pay for delivered rows.** Attempted pages are not separate result charges.
- **Keep available partial data.** Rows already written remain in the dataset. When a run stops at its deadline with rows still pending, it finishes `SUCCEEDED` and `RUN_SUMMARY.nextCursor` holds a `cp1.` cursor to continue with the same search.
- **Understand failures.** Input errors name the field to fix; collection failures have an error summary.
- **Avoid invented values.** Missing prices and unavailable contact details remain empty or absent.
- **Reuse an input.** Schedule the same destination search and compare exported datasets over time.
- **No proxy setup.** You do not need to set up proxies or provide a Tripadvisor account.

## 中文说明

每条是符合你所选“地点类型”和“城市或地区”的一个 TripAdvisor 公开场所。选择“酒店”、“餐厅”或“景点玩乐”，比较顾客反馈和显示的价格或价格档次，并查看页面链接。

你会得到一份文件，每条是一个场所，来自你所选“地点类型”和“城市或地区”的 TripAdvisor 公开列表页。

你可以比较场所名称、评分和评价数，再打开页面链接。餐厅结果显示价格档次，不是具体餐价，还可能包含菜系、公开电话和街道地址。具体价格数字和币种可能为空。酒店报价对应采集后约 3 周开始的 2 晚住宿。

覆盖 www.tripadvisor.com 上全球的酒店、餐厅和景点。

- **场所与类别**：你会得到场所名称、地点类型和目的地，以及餐厅菜系和用于逐个查看场所的链接。
- **评分与评价**：你可以比较评分和评价数，并查看哪些结果属于广告推广。
- **价格与价格档次**：餐厅显示价格档次而非具体餐价，酒店报价则对应采集后约 3 周开始的 2 晚住宿。
- **餐厅联系方式**：可能包含餐厅公开电话和街道地址，不含经理私人联系方式。

**用法**

- 按评分排序，比较同一类型的场所。
- 筛选候选地点前，结合评价数比较评分。
- 按显示的价格档次筛选，比较相似餐厅。

**限制**

- 每个订单限一种地点类型和一个城市或地区，表单不提供评分、日期或价格档次筛选。
- 不包含完整评价正文、经理私人联系方式、业主后台和代预订服务。
- 餐厅的具体价格数字和币种可能为空；酒店日期设为采集后约 3 周开始，住 2 晚。
- 可订购 1 至 100,000 条，匹配场所较少时返回条数也会较少。

## Input parameters

All 29 parameters of the Apify Actor `lentic_clockss/tripadvisor-scraper` (from its input schema).

| Parameter | Title | Type | Default / allowed | What it does |
|---|---|---|---|---|
| `destination` | Destination | string | — | One city or region, such as Bangkok or London. Each run searches one destination; use regionId instead for a known geographic ID. |
| `regionId` | Geographic ID | string | — | Tripadvisor geographic ID, such as 293916 or g293916. Takes priority for listing searches and location lookups; use destination for sitemap searches. |
| `service` | Service | string | default `"hotels"`; one of `hotels`, `restaurants`, `attractions`, `sitemap`, `location_lookup` | Choose hotels, restaurants, attractions, sitemap inventory entries, or location details. Each delivered row is billed at the same result price. |
| `checkin` | Check-in Date | string | — | Hotel check-in in YYYY-MM-DD format. If omitted, the search uses a date 21 days ahead. |
| `checkout` | Check-out Date | string | — | Hotel check-out in YYYY-MM-DD format. If omitted, the search uses a date 23 days ahead; set both dates for a specific trip. |
| `adults` | Adults | integer | default `2`; 1–10 | Number of adult guests, from 1 to 10. |
| `children` | Children | integer | default `0`; 0–10 | Number of children, from 0 to 10. |
| `childrenAges` | Children Ages | array | — | Ages of children, each from 0 to 17, such as [4, 9]. Omitted ages remain an empty list rather than being guessed. |
| `rooms` | Rooms | integer | default `1`; 1–10 | Number of hotel rooms, from 1 to 10. |
| `maxResults` | Max Results per Destination | integer | default `70`; 1–500 | Maximum rows for the single destination or geographic input. Defaults to 70; larger requests are collected in parts of 70, subject to your maximum total charge and the Free-plan cap of 200 rows per run. |
| `quotePoll` | Wait for Hotel Quotes | boolean | default `false` | Hotels only: wait for more complete price quotes within the available run time. Default off; enabling this does not guarantee a price. |
| `includeSponsored` | Include Sponsored Ads | boolean | default `false` | Leave at the default. Sponsored listings remain excluded even when this option is enabled. |
| `sort` | Sort | string | default `"RECOMMENDED"` | Sorting preference where supported. Leave RECOMMENDED unless you need a different supported order. |
| `domain` | Tripadvisor Domain | string | default `"www.tripadvisor.com"` | Regional Tripadvisor domain, such as www.tripadvisor.com or www.tripadvisor.co.uk. Coverage and available fields can vary by domain. |
| `locale` | Locale | string | default `"en_US"` | Language and region tag, such as en_US or en_GB. Set this with domain and currency for regional searches. |
| `currency` | Currency | string | default `"USD"` | Three-letter currency code, such as USD or GBP. Returned prices include a currency only when the source provides one. |
| `proxyCountry` | Test Country | string | default `""` | Leave empty. Used only by the developer for testing. |
| `provider` | Developer Test Option | string | default `"auto"`; one of `auto`, `http`, `browser`, `camoufox` | Leave at the default. Used only by the developer for testing. |
| `origin` | Origin | string | — | Not available: flights are not supported. Leave empty. |
| `departureDate` | Departure Date | string | — | Not available: flights are not supported. Leave empty. |
| `returnDate` | Return Date | string | — | Not available: flights are not supported. Leave empty. |
| `tripType` | Trip Type | string | default `"oneway"`; one of `oneway`, `roundtrip`, `multi` | Not available: flights are not supported. Leave at the default. |
| `fields` | Field Selection (not available) | array | default `[]` | Reserved; this input does not select output fields in Actor runs. Choose columns through the dataset export controls instead. |
| `format` | Response Format | string | default `"json"`; one of `json` | Leave as json. Choose the download format through the dataset export controls. |
| `cursor` | Continue from cursor | string | — | Paste RUN_SUMMARY.nextCursor from an earlier run that stopped at its time limit to continue the same search. The site's own continuation object is pasted as JSON text. Leave empty to start a new search. |
| `webhookUrl` | Webhook Input (not available) | string | — | Reserved; this input is not used in Actor runs. Configure webhooks through Apify integrations instead. |
| `jobDeadlineAt` | Test Deadline | number | — | Leave empty. Used only by the developer for testing. |
| `proxyUrl` | Test Connection Override | string | default `""` | Leave empty. Used only by the developer for testing. |
| `workerBaseUrl` | Test Endpoint Override | string | default `""` | Leave empty. Used only by the developer for testing. |

### Example input

**Example input**

```json
{
  "service": "hotels",
  "destination": "Bangkok",
  "maxResults": 3
}
```

**Example input**

```json
{
  "service": "restaurants",
  "destination": "London",
  "domain": "www.tripadvisor.co.uk",
  "locale": "en_GB",
  "currency": "GBP",
  "maxResults": 3
}
```

**Example input**

```json
{
  "service": "attractions",
  "regionId": "294265",
  "maxResults": 3
}
```

## Output fields

| Field | Type | Title | Description |
|---|---|---|---|
| `source` | string | Source | Always 'tripadvisor'. |
| `service` | string | Service | Selected service: hotels, restaurants, attractions, sitemap, or location_lookup. |
| `listingId` | string | Listing ID | Listing or location identifier. Some rows use a generated identifier rather than a native numeric Tripadvisor ID. |
| `listingType` | string | Listing type | Compatibility alias for service. |
| `type` | string | Type | Compatibility alias for service. |
| `kind` | string | Seed kind | Inventory entry category, such as hotel, restaurant, attraction, attraction_product, location, or url. Attraction rows may distinguish attraction from tour_product. |
| `name` | string | Name | Listing or place name. |
| `url` | string | URL | Listing or geographic link when available. Location lookup rows may have no URL. |
| `listingUrl` | string | Listing URL | Alias of `url`. |
| `status` | string | Status | Combined availability and price status. Use listingStatus and quoteStatus to distinguish listing availability from quote completion. |
| `listingStatus` | string | Listing status | Listing availability when provided; otherwise available or unpriced according to whether a price is present. |
| `quoteStatus` | string | Quote status | Quote completion state: complete, incomplete, or pending when the source does not provide a completion flag. |
| `availabilityStatus` | string | Availability status | Availability label supplied by the source, such as SOLD_OUT or AVAILABLE. |
| `searchComplete` | boolean | Search complete | Whether the hotel quote search has finished, when the source provides this flag. |
| `price` | number \| null | Price | Parsed primary price amount (basePrice preferred; falls back to the first number in priceDisplay). Not guaranteed to be the final payable total when pricingMode indicates fees. |
| `priceDisplay` | string | Price display | Raw price text from the card (e.g. '$1,234'). |
| `displayPrice` | string | Display price | Display price supplied by the source, when distinct from priceDisplay. |
| `basePrice` | number \| null | Base price | Numeric base price, when provided. |
| `totalPrice` | number \| null | Total price | Numeric total price, when provided. |
| `priceNightly` | string | Nightly price | Per-night display price, when provided. |
| `pricingMode` | string | Pricing mode | How the displayed price treats fees, when specified. For example, BASE_PLUS_FEES indicates that fees are additional. |
| `priceMin` | number \| null | Price min | Lower end of the available hotel price range. |
| `priceMax` | number \| null | Price max | Upper end of the available hotel price range. |
| `priceRange` | object \| string \| null | Price range | Hotel price-range details when provided. Some rows contain a short price-band label instead. |
| `priceTier` | string | Price tier | Restaurant price band such as '$$-$$$' (restaurants only; split from priceRange because the two shapes differ). |
| `currency` | string \| null | Currency | Currency code reported with the listing price. Empty when the source does not provide it. |
| `rating` | number \| null | Rating | Tripadvisor bubble rating (typically out of 5) when present. |
| `reviewCount` | integer | Review count | Number of reviews when present. |
| `country` | string | Country | Search country context, not the geographic country of the listing. Use addressCountry for the listing address. |
| `proxyCountry` | string | Search Country | Alias for country; search country context, not the listing address. |
| `authority` | string | Authority | Regional host that served the listing (same as `domain`). |
| `domain` | string | Domain | Tripadvisor regional host used for the search. |
| `destination` | string | Destination | Search destination echoed from input. |
| `origin` | string | Origin | Reserved for flights; not currently supported. |
| `regionId` | string | Region ID | Geographic identifier from the input, without a leading g. |
| `geoId` | string | Geo ID | Geographic identifier associated with an inventory entry or attraction, when provided. |
| `checkin` | string | Check-in | Requested check-in date echoed from input (hotels). |
| `checkout` | string | Check-out | Requested check-out date echoed from input (hotels). |
| `departureDate` | string | Departure date | Reserved for flights; not currently supported. |
| `returnDate` | string | Return date | Reserved for flights; not currently supported. |
| `actualCheckin` | string | Actual check-in | Check-in date returned by the site for the hotel search, when available. |
| `actualCheckout` | string | Actual check-out | Check-out date returned by the site for the hotel search, when available. |
| `actualAdults` | integer | Actual adults | Adult guest count returned by the site, when available. |
| `actualRooms` | integer | Actual rooms | Room count returned by the site, when available. |
| `echoTravelInfo` | object | Echo travel info | Stay dates and guest details returned by the site for the hotel search, when available. |
| `sponsored` | boolean | Sponsored | Sponsored listings are excluded, so this is false or absent. Setting includeSponsored does not enable sponsored rows. |
| `phone` | string | Phone | Public business contact phone, when supplied by the listing. Attraction rows do not include phone numbers. |
| `phones` | array | Phones | Available business phone entries with value, type, e164, and source fields. |
| `address` | object \| null | Address | Address information as full text or structured components, depending on what the source supplies. |
| `streetAddress` | string | Street address | Street address when provided; may contain a complete address if separate components are unavailable. |
| `addressLocality` | string | Address locality | Listing city, when provided. |
| `addressRegion` | string | Address region | Listing state or region, when provided. |
| `addressCountry` | string | Address country | Geographic country of the listing. This differs from country, which describes the search context. |
| `postalCode` | string | Postal code | Listing postal code, when provided. |
| `latitude` | number \| null | Latitude |  |
| `longitude` | number \| null | Longitude |  |
| `imageUrl` | string | Image URL | Direct image link, when provided. |
| `imageUrlTemplate` | string | Image URL template | Image URL template; replace {width} and {height} placeholders with the desired dimensions before use. |
| `sourceLayer` | string | Diagnostic Source | Diagnostic source label; not a listing attribute. |
| `amenities` | array | Amenities | Hotel amenity labels, when provided. |
| `seoContent` | array | SEO content | Hotel summary snippets supplied by the source, when available. |
| `cuisines` | array | Cuisines | Restaurant cuisine labels. |
| `mealTypes` | array | Meal types | Restaurant meal types (breakfast, lunch, ...). |
| `establishmentTypes` | array | Establishment types | Restaurant establishment labels. |
| `menuUrl` | string | Menu URL | Restaurant menu link. |
| `openStatus` | string | Open status | Machine open state (e.g. 'OPEN'). |
| `openStatusText` | string | Open status text | Human open state text (e.g. 'Open now'). |
| `hasReservation` | boolean | Has reservation | Whether the restaurant exposes a reservation offer. |
| `reservationProvider` | string | Reservation provider | Display name of the reservation provider (e.g. TheFork). |
| `slug` | string | Slug | Name component of the listing or geographic URL. |
| `locationId` | string \| integer | Location ID | Numeric location identifier for inventory or location lookup rows. |
| `geoName` | string | Geo name | Resolved geographic name, when provided. |
| `placeType` | string | Place type | Place classification supplied by the source, such as ACCOMMODATION. |
| `localizedName` | string | Localized name | Localized display name (location_lookup). |
| `locale` | string | Locale | Input locale echoed. |
| `scrapedAt` | string | Scraped at | UTC ISO timestamp when the row was collected. |
| `airline` | string | Airline | Reserved for a future flights surface — not currently emitted. |
| `departTime` | string | Departure time | Reserved for flights. |
| `arriveTime` | string | Arrival time | Reserved for flights. |
| `originAirport` | string | Origin airport | Reserved for flights. |
| `destAirport` | string | Destination airport | Reserved for flights. |
| `duration` | string | Duration | Reserved for flights. |
| `stops` | integer \| null | Stops | Reserved for flights. |
| `priceOneWayPerTraveler` | string | One-way per traveler | Reserved for flights. |
| `a11ySummary` | string | Accessibility summary | Accessibility text, when provided. |
| `area` | string | Area | Sub-area / neighbourhood label when present. |
| `ratingPhrase` | string | Rating phrase | Human rating text (e.g. 'Excellent') when present. |
| `refundable` | boolean | Refundable | Whether the displayed offer is marked refundable, when provided. |
| `reservePayLater` | boolean | Reserve now pay later | Whether the offer permits reserving now and paying later, when provided. |

## Sample preview

All 3 rows of the free sample, one column per line; personal contact columns removed and emails masked. [Full sample CSV](https://shop.opendata.best/samples/tripadvisor-places.csv)

| Column | Row 1 | Row 2 | Row 3 |
|---|---|---|---|
| `source` | tripadvisor | tripadvisor | tripadvisor |
| `service` | restaurants | restaurants | restaurants |
| `listingId` | 23688992 | 25080227 | 9616696 |
| `listingType` | restaurants | restaurants | restaurants |
| `name` | Soba Tatsuichi | Japanese Noodle ISSUN BOUSHI | Kikyo Sushi |
| `type` | restaurants | restaurants | restaurants |
| `status` | unpriced | unpriced | unpriced |
| `listingStatus` | unpriced | unpriced | unpriced |
| `quoteStatus` | pending | pending | pending |
| `country` | US | US | US |
| `proxyCountry` | US | US | US |
| `authority` | www.tripadvisor.com | www.tripadvisor.com | www.tripadvisor.com |
| `domain` | www.tripadvisor.com | www.tripadvisor.com | www.tripadvisor.com |
| `destination` | Kyoto | Kyoto | Kyoto |
| `origin` |  |  |  |
| `regionId` |  |  |  |
| `checkin` |  |  |  |
| `checkout` |  |  |  |
| `departureDate` |  |  |  |
| `returnDate` |  |  |  |
| `url` | https://www.tripadvisor.com/Restaurant_Review-g298564-d23688992-Reviews-Soba_Ta… | https://www.tripadvisor.com/Restaurant_Review-g298564-d25080227-Reviews-Japanes… | https://www.tripadvisor.com/Restaurant_Review-g298564-d9616696-Reviews-Kikyo_Su… |
| `listingUrl` | https://www.tripadvisor.com/Restaurant_Review-g298564-d23688992-Reviews-Soba_Ta… | https://www.tripadvisor.com/Restaurant_Review-g298564-d25080227-Reviews-Japanes… | https://www.tripadvisor.com/Restaurant_Review-g298564-d9616696-Reviews-Kikyo_Su… |
| `price` |  |  |  |
| `priceDisplay` | $$ - $$$ | $$ - $$$ | $$ - $$$ |
| `currency` |  |  |  |
| `sponsored` | true | false | false |
| `locale` | en-US | en-US | en-US |
| `scrapedAt` | 2026-11-26T00:06:39Z | 2026-11-26T00:06:39Z | 2026-11-26T00:06:39Z |
| `rating` | 4.7 | 4.9 | 4.8 |
| `reviewCount` | 112 | 749 | 616 |
| `address` | {"full":"276 Aburanokoji-dori St, Kyoto 604-0051 Kyoto Prefecture"} | {"full":"4-148-6 Kiyomizu, Higashiyama-Ku, Kyoto 605-0862 Kyoto Prefecture"} | {"full":"43 Daimonjicho, Aburakojidori Marutamachi-Sagaru, Nakagyo-ku, Kyoto 60… |
| `streetAddress` | 276 Aburanokoji-dori St, Kyoto 604-0051 Kyoto Prefecture | 4-148-6 Kiyomizu, Higashiyama-Ku, Kyoto 605-0862 Kyoto Prefecture | 43 Daimonjicho, Aburakojidori Marutamachi-Sagaru, Nakagyo-ku, Kyoto 604-0071 Ky… |
| `sourceLayer` | ssr-urql | ssr-urql | ssr-urql |
| `cuisines` | ["Japanese","Kaiseki","Kappo","Kyoto cuisine","Japanese Fusion"] | ["Japanese","Asian","Healthy","Soups","Japanese Fusion"] | ["Japanese","Seafood","Sushi","Asian","Healthy"] |
| `addressCheck` | {"status":"ok","precision":"country","countryCode":"US","notes":["house_not_in_… | {"status":"ok","precision":"country","countryCode":"US"} | {"status":"ok","precision":"country","countryCode":"US","notes":["house_not_in_… |

Restaurant rows show price bands; numeric prices and currencies can be empty. The sample hides public phones that may be delivered.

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
Use the OpenData MCP server to collect TripAdvisor Places data. Request: Kind of place: Restaurants; City or region: Kyoto. Return up to 20 rows (one row per entity) as a table with these columns: source, service, listingId, listingType, name, type, status, listingStatus, quoteStatus, country. Tell me how many rows were delivered and what they cost before showing them.
```

**Prompt to analyse the CSV**

```text
I attached a CSV export of TripAdvisor Places (35 columns, one row per entity). Sort by rating to compare venues of the same kind. Compare review counts alongside ratings before shortlisting places. Filter by displayed price band to compare similar restaurants. Use only the values in the file and point out empty columns instead of guessing. Note: Restaurant rows show price bands; numeric prices and currencies can be empty. The sample hides public phones that may be delivered.
```

## n8n, Clay and Make

All three run `lentic_clockss/tripadvisor-scraper` with your Apify token; cap spending with `maxTotalChargeUsd`.

**Apify API**

```bash
curl -X POST "https://api.apify.com/v2/acts/lentic_clockss~tripadvisor-scraper/run-sync-get-dataset-items?maxTotalChargeUsd=1" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"service": "hotels", "destination": "Bangkok", "maxResults": 3}'
```

**n8n**: Apify node ([integration docs](https://docs.apify.com/platform/integrations/n8n)) → *Run an Actor and get dataset* → Actor `lentic_clockss/tripadvisor-scraper` → paste the example input. Or the [n8n-nodes-opendata-actors](https://github.com/kaneliu120/n8n-nodes-opendata-actors) community node with *Max Total Charge (USD)* (`maxTotalChargeUsd`, default $1).

**Clay**: *Run Apify Actor* ([Clay × Apify](https://www.clay.com/integrations/data-provider/apify)); replace the `{{…}}` placeholder with a column reference.

```json
{
  "actorId": "lentic_clockss/tripadvisor-scraper",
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
- Apify: $0.002 per delivered row (Free plan) plus a $0.005 start event per GB of memory.
- MCP gateway: $0.005 per delivered row (prepaid OpenData balance).
- x402: $0.005 per delivered row in USDC on Base.

### How much does it cost to scrape Tripadvisor?

The Actor uses pay-per-event pricing. The start event costs $0.005 per GB of allocated memory, with a minimum of one event. At the default 512 MB, one run start costs $0.005. Platform usage is included in these prices.

| Apify plan | Start at 512 MB | Price per row | Price per 1,000 rows |
| --- | --- | --- | --- |
| Free | $0.005 | $0.002 | $2.00 |
| Starter | $0.005 | $0.0018 | $1.80 |
| Scale | $0.005 | $0.0016 | $1.60 |
| Business | $0.005 | $0.0014 | $1.40 |
| Platinum | $0.005 | $0.0014 | $1.40 |
| Diamond | $0.005 | $0.0014 | $1.40 |

Every delivered row uses the same result price, including sitemap and location lookup rows.

- `maxResults` applies to the single destination or geographic input. It defaults to 70; larger requests are collected in parts of 70, up to the input maximum of 500.
- Free-plan runs are capped at 200 rows. A separate free-plan run allowance may also apply; check the run message if access is limited.
- Set **Maximum cost per run** in run options, or `maxTotalChargeUsd` through the API. The Actor stops delivering rows when that charge budget is exhausted.
- The Apify Free plan includes **$5.00** in monthly usage credit (about **2,499 rows** at `$0.002` per row across Free-plan runs capped at 200 rows per run).

Example: 50 delivered rows on the Free plan at 512 MB cost `50 × $0.002 + $0.005 = $0.105`. If only three rows are delivered, the corresponding total is $0.011. Requesting a limit does not guarantee that many matches.

### Limitations

- Each order covers one kind of place and one city or region, without rating, date or price-tier form filters.
- Full review texts, private manager contacts, owner portals and bookings are excluded.
- Restaurant numeric prices and currencies can be empty; hotel dates are set about three weeks after collection for two nights.
- You can order 1 to 100,000 rows, with fewer if fewer places match.

- One destination or geographic ID per run; no destination arrays or listing-URL input.
- Regional domains can differ in coverage, fields, and available results.
- Sitemap results are limited inventory entries, not a complete fresh listing search; use `destination`, not an ID-only filter.
- Listing IDs are not always native numeric IDs, particularly for some attraction rows.
- Hotel prices are observations, not booking quotes or guaranteed final totals.
- Attraction rows do not include phone numbers. Lookup rows do not include full listing details.
- The form's reserved fields do not add unsupported services or output projection to Actor runs.

## FAQ

**What information is in the TripAdvisor places file?**

Each row describes a hotel, restaurant or attraction with its name, destination and page link. You can compare ratings and review counts and identify sponsored results. Restaurant price bands are not exact meal prices; numeric prices and currencies can be empty. Hotel quotes cover a two-night stay starting about three weeks after collection. Public restaurant phones and addresses may be included. The sample on this page shows the exact column names.

**How do I choose the city and place type for a TripAdvisor export?**

Enter a destination city or tourism region, such as Kyoto, Rome or Bali, in the City or region box, and choose the Kind of place: Restaurants, Hotels or Things to do, one kind per order. There are no rating or price filters; sort and filter rating and price in the file.

**Does the TripAdvisor file include full review texts?**

No. Listings give rating summaries and review counts; full review texts are not part of this product. Public listings for destinations worldwide are covered, with prices taken from www.tripadvisor.com. Manager phone numbers and emails, owner portals and bookings are not included. An order can ask for 1 to 100,000 rows.

**Can I list the top-rated restaurants in Kyoto from TripAdvisor?**

Yes. Order Kyoto restaurants, then sort by rating and review count to see which places score well across many reviews, and use the price band to split budget from upscale places. The same order works for Rome city-center hotels with review counts and two-night price quotes, or for Bali attractions and cultural venues.

**When will my TripAdvisor places file arrive?**

Listings are collected from public TripAdvisor pages after payment, so ratings and review counts are those shown then. Most orders arrive within 24–48 hours and the latest is 72 hours after payment; you download the file from the order page. If the destination yields fewer places than you paid for, the amount for the missing rows is credited to your account balance automatically.

**Is it legal to scrape Tripadvisor?**

This unofficial Actor collects public data and is not affiliated with Tripadvisor. You are responsible for complying with site terms and applicable data protection laws. Processing personal data requires a lawful basis; public visibility alone is not permission for every use.

**Why did my run end as ABORTED?**

A run can be aborted by a user or an automation. Check its status message and log. This Actor does not automatically resume an aborted run. Already delivered rows remain available; start another run if needed, noting its separate start fee.

**How many results can I get?**

Request 1–500 rows for one input. The Free plan caps a run at 200 rows, and your charge budget may lower the limit. Available matches and complete listing identities can reduce the delivered count further.

**Why are some fields empty?**

Not every listing exposes contact details, prices, or address components. Hotel quotes may be incomplete. Check quoteStatus and actual stay dates before interpreting a price; missing data is not evidence of a free room or no availability.

**Do I need a Tripadvisor login or Content API key?**

No. The Actor does not ask for a Tripadvisor login or Content API key. An Apify account is needed to run it, and API examples require your Apify token.

**Does this collect review text?**

No. It returns listing information, ratings, and review counts, not individual review text.

**Can I collect cruises, vacation rentals, forums, or flights?**

No. Those are not supported services. Use one of the five service values listed above.

## Related travel sources

- [Agoda Stays | Hotel Prices, Guest Ratings & Review Counts](agoda-com.md)
- [Airbnb Stays | Stay Totals, Guest Ratings & Photos](airbnb-com.md)
- [Booking.com Hotels & Lodging | Nightly Rates & Ratings](booking-com.md)
- [Despegar Latin America Hotels | Prices, Scores & Reviews](despegar-com.md)
- [Expedia Hotels & Car Rentals | Rates, Ratings & Links](expedia-com.md)
- [Skyscanner Flight Offers | Fares, Airlines & Partners](skyscanner-net.md)
- [Traveloka Hotel Stays | Nightly Rates, Stars & Reviews](traveloka-com.md)
- [Travelstart Flight Offers | Fares, Airlines & Baggage Rules](travelstart-com.md)
- [Trip.com Hotels | Prices, Ratings & Review Counts](trip-com.md)

_Generated 2026-11-30 from the live shop catalog, the Actor schemas and README, and the channel configs. Every link returned HTTP 200 when generated._
