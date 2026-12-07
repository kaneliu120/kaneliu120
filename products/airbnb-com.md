# Airbnb Stays | Stay Totals, Guest Ratings & Photos

**Airbnb 民宿房源｜总价、住客评分与照片**

Travel / 旅游出行 · Source: airbnb.com · Full web page: [https://kaneliu120.github.io/datasets/airbnb-com/](https://kaneliu120.github.io/datasets/airbnb-com/)

A spreadsheet of Airbnb stays from search results across 90+ country sites. Each row shows the price for your dates, usually the whole stay total, with the number of nights, currency, rating and review count.

| | |
|---|---|
| Coverage | Airbnb vacation rentals, nightly prices, ratings, amenities, host profiles and photos across country storefronts, one row per entity. |
| Collection modes | Destination search, Search links, Listing details |
| Markets (94) | AE — United Arab Emirates, AL — Albania, AM — Armenia, AR — Argentina, AR_AR — Arab Speaking Countries, AT — Austria, AU — Australia, AZ — Azerbaijan, BA — Bosnia and Herzegovina, BE — Belgium, BE_FR — Belgium (French), BG — Bulgaria, BO — Bolivia, BR — Brazil, BZ — Belize, CA — Canada, CA_FR — Canada (French), CH — Switzerland (German), CH_FR — Switzerland (French), CH_IT — Switzerland (Italian), CL — Chile, CN — China, CO — Colombia / Latin America, CR — Costa Rica, CZ — Czech Republic, DE — Germany, DK — Denmark, EC — Ecuador, EE — Estonia, ES — Spain, ES_CAT — Spain (Catalan), FI — Finland, FR — France, GB — United Kingdom, GE — Georgia, GR — Greece, GT — Guatemala, GY — Guyana, HK — Hong Kong, HN — Honduras, HR — Croatia, HU — Hungary, ID — Indonesia, IE — Ireland, IE_GA — Ireland (Irish), IL — Israel, IN — India, IN_HI — India (Hindi), IN_KN — India (Kannada), IN_MR — India (Marathi), IS — Iceland, IT — Italy, JP — Japan, KR — South Korea, LT — Lithuania, LU — Luxembourg, LU_DE — Luxembourg (German), LV — Latvia, ME — Montenegro, MK — North Macedonia |
| Row contract | 1 row = 1 entity. Each row is one stay from public Airbnb search results, with prices and guest ratings for comparison. |
| Output fields | 74 documented; free sample has 49 columns, collected 2026-11-26 |
| Order size | 1–100,000 rows per shop order (default 200) |

## Where to get it

| Channel | Link |
|---|---|
| OpenData Shop | [Order as CSV or Excel (English product page)](https://shop.opendata.best/products/airbnb-stays-snapshot) |
| OpenData Shop | [中文商品页](https://shop.opendata.best/products/airbnb-stays-snapshot?lang=zh) |
| Free sample | [Online sample preview](https://shop.opendata.best/samples/airbnb-stays-snapshot) |
| Free sample | [Download the sample CSV (no login)](https://shop.opendata.best/samples/airbnb-stays-snapshot.csv) |
| Claude | [Connect Claude to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-claude) |
| Gemini | [Connect Gemini CLI to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-gemini) |
| MCP gateway | [OpenAPI description of this source's MCP tool](https://ai.opendata.best/s/airbnb-com/openapi.json) |
| Apify Store | [Apify Actor airbnb-listings-scraper](https://apify.com/lentic_clockss/airbnb-listings-scraper) |
| x402 (USDC on Base) | [OpenAPI description, pay per row without an account](https://x402.opendata.best/s/airbnb-com/openapi.json) |
| RapidAPI | [RapidAPI listing (Travel and Events Data team)](https://rapidapi.com/opendata-best-travel-and-events-data/api/airbnb-stays-listings-prices-and-reviews-data) |
| APIHub.io gateway | [OpenAPI 3.0 description of the APIHub.io gateway](https://ah-airbnb-com.opendata.best/s/airbnb-com/openapi.json) |
| n8n | [n8n-nodes-opendata-actors (OpenData Catalog node, source airbnb-com)](https://www.npmjs.com/package/n8n-nodes-opendata-actors) |
| Wiki | [Encyclopedia article for this Actor / Worker](https://kaneliu120.github.io/wiki/actors/airbnb-com/) |
| Wiki | [Directory of all public Apify Actors and Workers](https://kaneliu120.github.io/wiki/apify-actors/) |
| Hugging Face | [Sample CSV on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/samples/airbnb-stays-snapshot.csv) |
| Hugging Face | [Product documentation on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/products/airbnb-com.md) |
| Web page | [https://kaneliu120.github.io/datasets/airbnb-com/](https://kaneliu120.github.io/datasets/airbnb-com/) |

MCP endpoint for this source: `https://ai.opendata.best/s/airbnb-com/mcp` · all sources: `https://ai.opendata.best/mcp` (MCP clients only).

x402 pay-per-call endpoint: `https://x402.opendata.best/s/airbnb-com/v1/search` (402 quote, USDC on Base).

## Overview

You get a file with one row per stay, read from public Airbnb search results and listing pages. You can compare stays for your chosen destination and dates.

You can see the type of property and where it is, with photo links and a link to the listing. You get Airbnb's price for the selected dates, usually the whole stay's total, with the number of nights and currency. Divide the total by the number of nights for a nightly average. Guest ratings and review counts show how travelers rate each stay. Public host details include a display name, an identifying number and a profile link.

The file covers stays across 90+ Airbnb country sites, with prices for 2 adults over your chosen dates without an Airbnb account.

### What the file contains

- **The stay and its amenities.** You can see what kind of stay it is, its description, guest capacity, sleeping arrangements and amenities where shown.
- **Prices and stay dates.** You get Airbnb's price for your dates, usually the whole stay's total, with the number of nights, currency and country site used.
- **Guest ratings.** You can compare overall ratings, review counts and ratings for aspects such as cleanliness and location where shown.
- **Location and photos.** You get the location, map position, photo links and listing link, with a street address where the listing shows one.
- **Host and contact details.** You get the host's public name, identifying number and profile link, plus any phone number or email written on the listing page.
- **House rules and safety.** You can read house rules, safety notes and property highlights where the listing includes them.

### What does Airbnb Scraper do?

Airbnb Scraper collects public accommodation listings from Airbnb. Each row represents one stay, suitable for rental-price comparisons, destination research or travel content. Supported storefront choices include the United States, Japan, the United Kingdom, Singapore, France and Canada; a storefront is not a guarantee of inventory in every destination.

- **Destination search:** enter a city, region or country in `destination`.
- **Search links:** give `startUrls` to reuse an Airbnb search.
- **Listing details:** give `detailUrls` to skip search and collect specific stays.
- **Detail additions:** `enrichDetails` defaults to `true`. Optional `detailExtras` and reviews are off by default. Reviews remain inside the listing row, not separately billed rows.

This Actor collects Stays, not Experiences or Services.

### What data can you extract from Airbnb?

Search rows contain card information. Listing-detail fields appear only when available and the listing was enriched.

| Field | Description | Example |
| --- | --- | --- |
| `listingId` | Airbnb listing identifier | `12345` |
| `name` | Listing title | `Example apartment in Paris` |
| `url` | Listing link | `https://www.airbnb.com/rooms/12345` |
| `market` | Selected storefront code | `FR` |
| `price` | Displayed nightly price or stay total | `120` |
| `priceIsTotal` | Whether the price covers the stay | `false` |
| `totalPrice` | Stay total when shown | `360` |
| `nights` | Number of nights for dated stays | `3` |
| `currency` | Currency of the price | `EUR` |
| `rating` | Guest rating when shown | `4.8` |
| `reviewCount` | Listing's total review count | `42` |
| `propertyType` | Accommodation type as displayed | `Apartment in Paris` |
| `roomType` | Detail-page room type code | `ENTIRE_HOME` |
| `location` | Public location text | `Paris` |
| `imageUrl` | Main listing photo | `https://example.com/photo.jpg` |
| `images` | Listing photo URLs | `[]` |
| `amenities` | Available amenity names | `["Wifi", "Kitchen"]` |
| `personCapacity` | Maximum guests | `4` |
| `bedrooms` | Bedroom count | `1` |
| `beds` | Bed count | `2` |
| `org` | Public host identity | `{"name": "Jane Doe"}` |
| `address` | Public locality and country | `{"locality": "Paris"}` |
| `geo` | Coordinates; often approximate | `{"lat": 48.86, "lng": 2.35, "exact": false}` |
| `reviews` | Optional public reviews | `[]` |
| `policies` | House rules and cancellation details | `{}` |
| `priceBreakdown` | Dated price lines and availability | `{"dated": false, "total": ""}` |
| `calendarMonths` | Optional daily availability by month | `[]` |
| `calendarSummary` | 30-, 90- and 365-day availability counts, occupancy proxies and default minimum nights, derived from `calendarMonths` | `{"available30": 12}` |
| `subRatings` | Six-category guest ratings when available: cleanliness, accuracy, check-in, communication, location, value | `{"cleanliness": 4.9}` |
| `registrationNumber` | Public short-term rental registration or license number when the listing states one | `"STR-12345"` |
| `businessDetails` | Public business registration, tax ID, address and contact details disclosed by professional hosts | `{"companyName": "Example Stays Ltd"}` |
| `detailExtrasFailed` | Additions that returned no data | `["reviews"]` |
| `leadAbsences` | Reasons contact or host fields are empty | `{"phones": "not_on_platform"}` |
| `scrapedAt` | Collection timestamp | `2026-10-24T09:00:00Z` |

`priceQualifier` preserves the source's price label. Check it with `priceIsTotal` before comparing rates. Host phone numbers, emails and private street addresses are not supplied. `geo.exact: false` means the coordinates describe an approximate area, not an exact property location.

### How to scrape Airbnb

1. Open Airbnb Scraper in Apify Console.
2. Fill one target field: `destination`, `startUrls`, `detailUrls` or `listingIds`.
3. Set `maxResults` to `3` for a small first run.
4. Click **Start** and wait for completion.
5. Download the dataset or read it through the API.

Empty input starts a Singapore example search capped at 3 rows. It uses the normal pricing below. Filling a target chooses the matching workflow automatically; there is no mode field to set. Listing links take precedence over search links, which take precedence over the destination.

#### Destination search

Enter a place such as `Paris`. Add `market`, currency, dates or filters as needed. Leave both dates empty for flexible-date results; dates are not filled or moved automatically.

#### Search links

Put Airbnb search URLs into `startUrls`, as strings or objects containing `url`. The destination is not used to build those searches. Results depend on the filters Airbnb accepts in the supplied links.

#### Listing details

Put `/rooms/<listing number>` links into `detailUrls` and keep `enrichDetails` enabled. Each listing link can produce one listing row. Start with one URL and increase `detailEnrichLimit` only when needed; its default is `3` and maximum is `50`. You can also give numeric `listingIds` instead of links.

### What you can do with it

- Sort by star rating and number of reviews to find established stays.
- Divide the stay total by the number of nights to compare average nightly costs.
- Filter by property type to compare similar stays.

### Why use this Airbnb scraper?

- **Pay for delivered rows.** Listing charges apply to rows written to the dataset, plus the start fee.
- **Keep available partial results.** A run that reaches its timeout delivers the rows collected so far and gives you a cursor to continue. Already saved rows remain accessible.
- **Know what is missing.** `leadAbsences` distinguishes unavailable information from details not checked.
- **Reuse inputs.** Supply multiple search URLs or category tags in one run instead of combining exports manually.
- **No proxy setup.** You do not need to set up proxies or supply an Airbnb account.

## 中文说明

每条是一处 Airbnb 公开搜索结果中的住宿，附价格和住客评分，方便比较。填写“目的地”、“入住日期”和“退房日期”，还可选择“房间类型”和“Airbnb 国家站”。

你会得到一份文件，每条是一处住宿，来自 Airbnb 公开搜索结果和房源页面。你可以比较所选目的地和日期的住宿。

你可以查看房源类型和位置，以及照片链接和房源链接。文件包含 Airbnb 对所选日期显示的价格，通常是整段住宿总价，并附晚数和币种。用总价除以晚数即可得到平均每晚价格。住客评分和评价数量反映旅客对各处住宿的评价。公开的房东信息包括显示名称、识别编号和个人主页链接。

文件覆盖 90+ 个 Airbnb 国家站的住宿，无需 Airbnb 账户，价格按 2 位成人在你所选日期入住计算。

- **住宿与设施**：你可以查看页面显示的住宿类型、描述、可住人数、床位安排和设施。
- **价格与住宿日期**：你会得到 Airbnb 对所选日期显示的价格，通常是整段住宿总价，并附晚数、币种和所用国家站。
- **住客评分**：你可以比较页面显示的总体评分、评价数量，以及清洁度和位置等方面的评分。
- **位置与照片**：你会得到位置、地图位置、照片链接和房源链接，房源显示街道地址时也会包含。
- **房东与联系方式**：你会得到房东公开的名称、识别编号和个人主页链接，以及房源页面上写出的任何电话号码或邮箱。
- **入住规则与安全**：房源提供时，你可以阅读入住规则、安全须知和房源亮点。

**用法**

- 按星级评分和评价数量排序，找出口碑成熟的住宿。
- 用住宿总价除以晚数，比较平均每晚费用。
- 按房源类型筛选，比较同类住宿。

**限制**

- 价格按 2 位成人在所选日期入住计算，覆盖 90+ 个 Airbnb 国家站，无需 Airbnb 账户。
- 不包含完整日历空房情况、临时预订锁定和满房日期。
- 不包含分类浏览栏目、价格区间选择、Airbnb 体验和 Airbnb 服务。
- 可要 1 至 100,000 条，但日期范围窄或目的地小，符合条件的住宿可能少于要求。

## Input parameters

All 28 parameters of the Apify Actor `lentic_clockss/airbnb-listings-scraper` (from its input schema).

| Parameter | Title | Type | Default / allowed | What it does |
|---|---|---|---|---|
| `destination` | Destination | string | — | City, region, or country to search (e.g. Osaka, Paris, Bali). Fill this, startUrls, or detailUrls. Leave all three empty to run a small example search for Singapore (3 rows). |
| `startUrls` | Start URLs | array | — | Optional Airbnb search links (any Airbnb country site, e.g. https://www.airbnb.com/s/Paris/homes). When set, destination is not used to build the search; pages are still followed up to maxResults. |
| `detailUrls` | Listing detail URLs | array | — | Optional Airbnb listing links like https://www.airbnb.com/rooms/12345 (any Airbnb country site). When set, the search is skipped and up to detailEnrichLimit listing pages are read. Requires enrichDetails=true. |
| `listingIds` | Listing IDs | array | — | Optional numeric Airbnb listing IDs (for example 46416127 or 1775492715633747148). When set, search is skipped and up to detailEnrichLimit listings are collected. |
| `maxResults` | Max results per input | integer | default `70`; 1–500 | Most rows for each destination, category tag, start URL, or detail URL. Default 70; larger numbers are collected in parts of 70. All row types count together. The whole run stops at your maximum total charge. Free Apify plan: up to 200 rows per run and 10 runs of this Actor (limits set by the Actor developer). |
| `market` | Market / storefront | string | one of `AE`, `AL`, `AM`, `AR`, `AR_AR`, `AT`, `AU`, `AZ`, `BA`, `BE`, `BE_FR`, `BG`, `BO`, `BR`, `BZ`, `CA`, `CA_FR`, `CH`, `CH_FR`, `CH_IT`, `CL`, `CN`, `CO`, `CR`, `CZ` … | Airbnb storefront used for the search. Sets the default domain, language and currency; it does not restrict results to that country. |
| `checkin` | Check-in Date | string | — | Check-in date (year-month-day). Leave both dates empty for a flexible-date search (prices are then per night). |
| `checkout` | Check-out Date | string | — | Check-out date (year-month-day), after check-in. Leave both dates empty for a flexible-date search. |
| `adults` | Number of Adults | integer | default `2`; 1–10 | Number of adult guests. |
| `children` | Number of Children | integer | default `0`; 0–10 | Number of children (ages 2-12). |
| `infants` | Number of Infants | integer | default `0`; 0–5 | Number of infants (under 2). |
| `pets` | Number of Pets | integer | default `0`; 0–5 | Number of pets traveling with guests. |
| `roomTypes` | Room types | array | default `[]` | Choose one or more room types; matching any selected type is sufficient. Leave empty for all room types. |
| `categoryTags` | Category tags | array | default `[]` | Choose category labels such as Beach or Cabins; Tag:NNNN codes are also accepted. Each category has its own maxResults allowance, and duplicate listings are removed. |
| `propertyTypeIds` | Property types | array | default `[]` | Property type filters (property_type_id[]). Choose labels and/or numeric IDs. |
| `priceMin` | Minimum price | integer | 0–… | Optional minimum nightly price in the active currency. |
| `priceMax` | Maximum price | integer | 0–… | Optional maximum nightly price in the active currency. |
| `bounds` | Map bounding box | object | — | Optional geographic bounding box object with neLat, neLng, swLat and swLng coordinates to search a specific map area. |
| `enrichDetails` | Enrich listing details | boolean | default `true` | Add public host, location, amenity and rating details to up to detailEnrichLimit listings. |
| `detailEnrichLimit` | Detail enrichment limit | integer | default `3`; 1–50 | Maximum number of listings selected for detail enrichment, from 1 to 50. Listings not checked retain empty detail fields with not_verified reasons. |
| `reviewsLimit` | Reviews limit | integer | default `0`; 0–50 | Maximum reviews fetched per enriched listing, newest first. Zero disables reviews unless Detail extras includes reviews, which then fetches up to 24. |
| `reviewRows` | Reviews as rows | boolean | default `false` | Deliver each review as its own row (rowType review) instead of a reviews list inside the listing row. Each review row is charged as a result and counts against Max results, so fewer listings fit in the same budget. |
| `detailExtras` | Detail extras | array | default `[]` | Optional additions to an enriched listing: detailApi for additional listing details, reviews, policies, priceBreakdown for dated prices, hostProfile for public host facts, and calendar for availability when supported. rooms delivers each bookable room of a multi-room property as its own row (rowType room), charged as a result and counted against Max results. Reviews stay inside the listing row unless Reviews as rows is on; similarListings is retired and ignored. |
| `domain` | Domain override | string | default `""` | Optional Airbnb storefront address, such as www.airbnb.jp. Leave empty to use the market default. |
| `locale` | Locale override | string | default `""` | Optional storefront language, such as ja-JP. Leave empty to use the market default. |
| `currency` | Currency | string | default `""` | Optional three-letter price currency, such as USD, JPY or EUR. Leave empty to use the market default. |
| `placeId` | Google Place ID | string | — | Optional known place identifier to refine the search location. Leave empty if you do not have one. |
| `cursor` | Continue from cursor | string | — | Continue a run that stopped at its time limit or was aborted gracefully: paste RUN_SUMMARY.nextCursor from that run and keep the rest of the input the same. A cursor works once and is valid for 6 hours. Usually leave empty. |

### Example input

**Example input**

```json
{
  "destination": "Paris",
  "market": "FR",
  "currency": "EUR",
  "maxResults": 3
}
```

**Example input**

```json
{
  "startUrls": [
    {
      "url": "https://www.airbnb.com/s/Paris/homes"
    }
  ],
  "maxResults": 3
}
```

**Example input**

```json
{
  "detailUrls": [
    {
      "url": "https://www.airbnb.com/rooms/12345"
    }
  ],
  "enrichDetails": true,
  "detailEnrichLimit": 1,
  "reviewsLimit": 3,
  "maxResults": 1
}
```

## Output fields

| Field | Type | Title | Description |
|---|---|---|---|
| `rowType` | string \| null | Row type | listing for a listing row; room for one bookable room of a multi-room property (detailExtras rooms); review for one public review (reviewRows). Every row type is one charged result counted against maxResults. |
| `id` | string \| null | Row id | Room and review rows: the room's own listing id or the review id. |
| `parentListingId` | string | Parent listing ID | Room and review rows: listingId of the listing the row belongs to (listingId carries the same value). |
| `listingName` | string | Parent listing name | Room and review rows: name of the parent listing. |
| `platform` | string | Platform | Source platform for the listing. |
| `market` | string | Market | Airbnb storefront market code used for this scrape. |
| `domain` | string | Domain | Airbnb host domain used for the search. |
| `categoryTag` | string | Category tag | Category rail Tag:NNNN applied to the search, when any. |
| `roomTypesApplied` | array | Room types applied | Room type filters applied to the search. |
| `propertyTypeIdsApplied` | array | Property type IDs applied | Property type ID filters applied to the search. |
| `name` | string | Name | Stay or listing name shown on the Airbnb card. |
| `url` | string | URL | Canonical Airbnb listing URL. |
| `price` | number \| null | Price | Amount from the card's main price line in `currency`; a stay total when `priceIsTotal` is true, otherwise a nightly price. |
| `priceIsTotal` | boolean \| null | Price is total | Whether `price` is the total for the dated stay. |
| `priceQualifier` | string \| null | Price qualifier | The card's own qualifier text, such as total, au total, or night. |
| `nights` | integer \| null | Nights | Number of nights in the dated stay. |
| `totalPrice` | number \| null | Total price | Stay total in `currency` when the card shows one (equals `price` when `priceIsTotal` is true). |
| `currency` | string \| null | Currency | ISO currency code of `price` and `totalPrice`: the code the card states, else the market's currency. Null when the row has no price. |
| `rating` | number \| null | Rating | Parsed numeric rating, when present. |
| `ratingText` | string | Rating text | Rating text shown on the listing card; rows that read the listing page without card text use the page's overall rating line (e.g. "Rated 4.53 out of 5 from 1,028 reviews."). |
| `reviewCount` | integer \| null | Review count | Number of reviews the listing card or listing page states. Null when it states none, as on new listings. |
| `propertyType` | string | Property type | Accommodation type as the page shows it. Search rows carry the type line of the listing card, such as Condo in East Austin or Hôtel · Bron; detail rows carry the listing page's type line, such as Hotel in Vanves, France. The Airbnb room type code is in roomType. |
| `roomType` | string | Room type | Airbnb room type code from the listing page, such as ENTIRE_HOME, PRIVATE_ROOM or SHARED_ROOM. Detail rows only. |
| `location` | string | Location | Location or neighborhood text shown on the listing card. |
| `imageUrl` | string | Image URL | Primary image URL from the listing card. |
| `images` | array | Images | Listing photo URLs when detail information is available. imageUrl contains the primary photo. |
| `listingId` | string | Listing ID | Airbnb listing identifier when available. |
| `amenities` | array | Amenities | Amenity names from the listing detail page (detail enrichment only). |
| `personCapacity` | integer | Guest capacity | Maximum guest count from the listing detail page. |
| `bedrooms` | integer | Bedrooms | Bedroom count derived from sleeping arrangements on the detail page. |
| `beds` | integer | Beds | Bed count from structured detail data. |
| `baths` | integer \| null | Baths | Bathroom count shown in the listing details. Omitted when unavailable. |
| `isGuestFavorite` | boolean | Guest favorite | Whether Airbnb marks the listing as a guest favorite. |
| `description` | string | Description | Listing description summary from the detail page. |
| `reviews` | array | Reviews | Public reviews inside the listing row, newest first, up to reviewsLimit (paged by offset when needed). With reviewRows on, reviews are delivered as separate review rows instead and this list is absent. reviewCount carries the listing's total review count. |
| `policies` | object | Policies | Cancellation policy and public house rules. |
| `priceBreakdown` | object | Price breakdown | Booking-panel price for the requested stay. With checkin and checkout: total, originalTotal (before a discount), totalQualifier, itemized lines (nights, fees, taxes, total; de-duplicated), notes (price disclaimers), availability, and currency (the request currency). Without dates Airbnb shows no price, so total is empty and dated is false. |
| `listingHighlights` | array | Listing highlights | Public listing highlights, such as guest favorite or exceptional check-in. |
| `overview` | object | Overview | Listing overview title and summary details. |
| `safetyAndProperty` | array | Safety & property | Public safety and property disclosures. |
| `reviewTags` | array | Review tags | Review-topic counts, such as cleanliness or hospitality, when shown. |
| `capacitySummary` | array | Capacity summary | Guest, bedroom and bed capacity summaries when available. |
| `cohosts` | array | Co-hosts | Public co-host entries with identifiers, display names and profile pictures. Omitted when absent. |
| `calendarMonths` | array | Calendar months | Daily availability grouped by month, when the calendar addition is available. |
| `subRatings` | object \| null | Category ratings | Six-category guest ratings (cleanliness, accuracy, checkin, communication, location, value) when available. |
| `registrationNumber` | string \| null | Registration number | Public municipal short-term rental registration or license number when stated on the listing. |
| `businessDetails` | object \| null | Business host disclosure | Public business registration, tax ID, address and contact details disclosed by professional hosts (for example under EU trader rules). |
| `calendarSummary` | object \| null | Calendar availability summary | Aggregated 30-day, 90-day and 365-day availability counts, occupancy rate proxies and default minimum nights derived from calendarMonths. |
| `detailExtrasFailed` | array | Detail extras failed | Requested detail extras that returned no data for this listing; the row itself is kept. |
| `detailExtrasErrors` | object | Detail extras errors | Reason codes for failed or incomplete additions. A partial prefix indicates that only part of the requested addition was returned. |
| `detailExtrasUnavailable` | array | Detail extras unavailable | Requested additions that were unavailable for this listing during the run. |
| `extractionSource` | string | Extraction source | Source label for the row: ssr for search results, or detail and detailApi for listing details. |
| `phones` | array | Phones | Host phone numbers. Airbnb does not publish them before booking (leadAbsences.phones = not_on_platform). |
| `emails` | array | Emails | Host email addresses. Airbnb does not publish them before booking (leadAbsences.emails = not_on_platform). |
| `address` | object | Address | Listing location from the listing page: locality, country, and Airbnb's location line in full. Street and door number are not published before booking. |
| `geo` | object \| null | Geo | Listing coordinates. Search rows carry the card coordinate (exact=false); rows that read the listing page use the page coordinates and its exact flag, keeping the card coordinate when the page has none. exact=false means Airbnb blurred them to the neighbourhood. |
| `person` | object \| null | Person | Always null: Airbnb shows a host display name (in org), not a separately named person. |
| `org` | object \| null | Host organization | Public host identity and profile facts from the listing page. With the hostProfile extra, fields the page left empty are filled from the public host profile, which also adds profilePrompts, timeAsHost, verifiedSince, identityVerificationTypes, listingsCount, and aboutOriginal. |
| `web` | object | Web | website is always null (an Airbnb profile is not a host website; see org.profileUrl). Host social accounts are not published; Airbnb's own accounts are never attributed to the host. |
| `leadSource` | string | Lead source |  |
| `leadReveal` | string | Lead reveal |  |
| `leadAbsences` | object | Lead absences | Per-field reason codes: not_on_platform (Airbnb does not publish the field on public pages), not_extracted (listing page read, field missing), or not_verified (listing page not read: beyond detailEnrichLimit, enrichDetails=false, or the request failed). |
| `scrapedAt` | string | Scraped at | ISO timestamp when the listing was normalized. |
| `roomListingId` | string | Room listing ID | Room rows: Airbnb listing id of the bookable room. |
| `roomAttributes` | array | Room attributes | Room rows: attribute lines as shown (beds, guests, size), up to 20. |
| `bedTypes` | array | Bed types | Room rows: bed lines such as 1 double bed. |
| `capacity` | integer \| null | Room capacity | Room rows: guests the room sleeps. |
| `roomSize` | string | Room size | Room rows: size as shown, such as 118 sq ft. |
| `isAvailable` | boolean \| null | Available | Room rows: whether the room can be booked for the requested stay. |
| `displayPrice` | string | Display price | Room rows: price text as shown for the requested stay. |
| `ratePlans` | array | Rate plans | Room rows: rate options (ratePlanId, title, subtitle, priceDelta), up to 20. |
| `text` | string | Review text | Review rows: the review comment. |
| `reviewer` | object | Reviewer | Review rows: reviewer name, location, picture, profile path and superhost flag. |
| `createdAt` | string | Review date | Review rows: when the review was written, as shown. |

## Sample preview

All 3 rows of the free sample, one column per line; personal contact columns removed and emails masked. [Full sample CSV](https://shop.opendata.best/samples/airbnb-stays-snapshot.csv)

| Column | Row 1 | Row 2 | Row 3 |
|---|---|---|---|
| `rowType` | listing | listing | listing |
| `platform` | airbnb | airbnb | airbnb |
| `name` | Tram 28 - Amazing Balcony & Tagus River Views 3B | NEW-Renovated Elegant Studio in Historic Center | Restored Cottage on Patio in Historic Center A |
| `url` | https://www.airbnb.com/rooms/29928338 | https://www.airbnb.com/rooms/31990160 | https://www.airbnb.com/rooms/23880205 |
| `price` | 207 | 200 | 290 |
| `priceIsTotal` | true | true | true |
| `priceQualifier` | for 2 nights | for 2 nights | for 2 nights |
| `totalPrice` | 207 | 200 | 290 |
| `nights` | 2 | 2 | 2 |
| `currency` | USD | USD | USD |
| `rating` | 4.92 | 4.93 | 4.96 |
| `ratingText` | 4.92 out of 5 average rating, 718 reviews | 4.93 out of 5 average rating, 455 reviews | 4.96 out of 5 average rating, 328 reviews |
| `reviewCount` | 718 | 455 | 328 |
| `propertyType` | Apartment in Graça | Apartment in Lisbon | Cottage in Graça |
| `location` | Graça | Lisbon | Graça |
| `imageUrl` | https://a0.muscache.com/im/pictures/2dc4bc27-9d56-498e-82ee-3295cdae3efd.jpg | https://a0.muscache.com/im/pictures/93448ebd-f1e5-4413-b9e4-84e1d2a59aff.jpg | https://a0.muscache.com/im/pictures/6d3da3b5-d49a-4c5a-9413-c5a60a83c3f3.jpg |
| `scrapedAt` | 2026-11-26T00:07:06Z | 2026-11-26T00:07:06Z | 2026-11-26T00:07:06Z |
| `listingId` | 29928338 | 31990160 | 23880205 |
| `id` | 29928338 | 31990160 | 23880205 |
| `extractionSource` | ssr | ssr | ssr |
| `geo` | {"lat":38.71613,"lng":-9.13022,"exact":false} | {"lat":38.7163,"lng":-9.1353,"exact":true} | {"lat":38.7156,"lng":-9.128,"exact":true} |
| `market` | US | US | US |
| `domain` | www.airbnb.com | www.airbnb.com | www.airbnb.com |
| `categoryTag` |  |  |  |
| `roomTypesApplied` | ["Entire home/apt"] | ["Entire home/apt"] | ["Entire home/apt"] |
| `propertyTypeIdsApplied` | [] | [] | [] |
| `address` | {"street":null,"unit":null,"locality":"Lisbon","region":null,"postalCode":null,… | {"street":null,"unit":null,"locality":"Lisbon","region":null,"postalCode":null,… | {"street":null,"unit":null,"locality":"Lisbon","region":null,"postalCode":null,… |
| `org` | (hidden in sample) | (hidden in sample) | (hidden in sample) |
| `web` | {"website":null,"socials":[]} | {"website":null,"socials":[]} | {"website":null,"socials":[]} |
| `leadSource` | detail | detail | detail |
| `leadReveal` | visible | visible | visible |
| `leadAbsences` | {"phones":"not_on_platform","emails":"not_on_platform","address.street":"not_on… | {"phones":"not_on_platform","emails":"not_on_platform","address.street":"not_on… | {"phones":"not_on_platform","emails":"not_on_platform","address.street":"not_on… |
| `amenities` | ["City skyline view","River view","Kitchen","Wifi","40 inch TV with Netflix, pr… | ["Kitchen","Fast wifi – 340 Mbps","32 inch HDTV with HBO Max, premium cable, st… | ["Kitchen","Fast wifi – 359 Mbps","Dedicated workspace","TV with standard cable… |
| `personCapacity` | 4 | 3 | 4 |
| `bedrooms` | 1 | 1 | 1 |
| `images` | ["https://a0.muscache.com/im/pictures/2dc4bc27-9d56-498e-82ee-3295cdae3efd.jpg"… | ["https://a0.muscache.com/im/pictures/93448ebd-f1e5-4413-b9e4-84e1d2a59aff.jpg"… | ["https://a0.muscache.com/im/pictures/6d3da3b5-d49a-4c5a-9413-c5a60a83c3f3.jpg"… |
| `beds` | 2 | 1 | 2 |
| `description` | This cozy apartment in the vibrant neighborhood of Graça is everything you’ve b… | A cozy studio nestled in the heart of Mouraria, one of Lisbon’s most historic n… | Patio São Vicente is a collection of restored cottages surrounding a peaceful c… |
| `isGuestFavorite` | true | false | true |
| `policies` | {"cancellationPolicy":"","houseRules":["Up to 4 overnight guests","No pets","No… | {"cancellationPolicy":"","houseRules":["Up to 3 overnight guests","No pets","No… | {"cancellationPolicy":"","houseRules":["Up to 4 overnight guests","No pets","No… |
| `listingHighlights` | [{"headline":"In Graça near hilltop viewpoints","body":"About a 5-min walk to M… | [{"headline":"In central Lisbon","body":"Martim Moniz Square is right outside, … | [{"headline":"Top 10% of homes","body":"This home is highly ranked based on rat… |
| `overview` | {"title":"Entire rental unit in Lisbon, Portugal","items":["4 guests","1 bedroo… | {"title":"Entire rental unit in Lisbon, Portugal","items":["3 guests","1 bedroo… | {"title":"Entire cottage in Lisbon, Portugal","items":["4 guests","1 bedroom","… |
| `safetyAndProperty` | ["Carbon monoxide alarm installed","Smoke alarm installed","Must climb stairs"] | ["Not suitable for infants (under 2 years)","Carbon monoxide alarm installed","… | ["Exterior security cameras on property","Carbon monoxide alarm installed","Smo… |
| `reviewTags` | [{"name":"Location","count":477},{"name":"Walkability","count":141},{"name":"Cl… | [{"name":"Hospitality","count":430},{"name":"Noise","count":61},{"name":"Locati… | [{"name":"Location","count":234},{"name":"Decor","count":91},{"name":"Quiet","c… |
| `capacitySummary` | ["Entire rental unit","2 beds","1 bath"] | ["Entire rental unit","1 bed","1 bath"] | ["Entire cottage","2 beds","1 bath"] |
| `roomType` | ENTIRE_HOME | ENTIRE_HOME | ENTIRE_HOME |
| `subRatings` | {"cleanliness":4.9,"accuracy":4.9,"checkin":4.9,"communication":5,"location":4.… | {"cleanliness":4.9,"accuracy":5,"checkin":5,"communication":5,"location":4.7,"v… | {"cleanliness":5,"accuracy":5,"checkin":5,"communication":5,"location":4.9,"val… |
| `addressCheck` | {"status":"ok","precision":"district","countryCode":"PT","distanceKm":1.97,"ref… | {"status":"ok","precision":"district","countryCode":"PT","distanceKm":1.59,"ref… | {"status":"ok","precision":"district","countryCode":"PT","distanceKm":2.17,"ref… |
| `cohosts` |  | (hidden in sample) |  |

Full calendar availability, temporary booking holds, sold-out dates, and Airbnb Experiences or Services are not included.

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
Use the OpenData MCP server to collect Airbnb Stays data. Request: Destination Osaka, a weekend Check-in and Check-out stay, Room types Entire home/apt, Airbnb country site Japan. Return up to 20 rows (one row per entity) as a table with these columns: platform, name, url, price, priceIsTotal, priceQualifier, totalPrice, nights, currency, rating. Tell me how many rows were delivered and what they cost before showing them.
```

**Prompt to analyse the CSV**

```text
I attached a CSV export of Airbnb Stays (49 columns, one row per entity). Sort by star rating and number of reviews to find established stays. Divide the stay total by the number of nights to compare average nightly costs. Filter by property type to compare similar stays. Use only the values in the file and point out empty columns instead of guessing. Note: Full calendar availability, temporary booking holds, sold-out dates, and Airbnb Experiences or Services are not included.
```

## n8n, Clay and Make

All three run `lentic_clockss/airbnb-listings-scraper` with your Apify token; cap spending with `maxTotalChargeUsd`.

**Apify API**

```bash
curl -X POST "https://api.apify.com/v2/acts/lentic_clockss~airbnb-listings-scraper/run-sync-get-dataset-items?maxTotalChargeUsd=1" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"destination": "Paris", "market": "FR", "currency": "EUR", "maxResults": 3}'
```

**n8n**: Apify node ([integration docs](https://docs.apify.com/platform/integrations/n8n)) → *Run an Actor and get dataset* → Actor `lentic_clockss/airbnb-listings-scraper` → paste the example input. Or the [n8n-nodes-opendata-actors](https://github.com/kaneliu120/n8n-nodes-opendata-actors) community node with *Max Total Charge (USD)* (`maxTotalChargeUsd`, default $1).

**Clay**: *Run Apify Actor* ([Clay × Apify](https://www.clay.com/integrations/data-provider/apify)); replace the `{{…}}` placeholder with a column reference.

```json
{
  "actorId": "lentic_clockss/airbnb-listings-scraper",
  "input": {
    "destination": "{{Destination}}",
    "market": "FR",
    "currency": "EUR",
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

### How much does it cost to scrape Airbnb?

Pricing is pay-per-event. The start event costs $0.005 per allocated GB, with at least one event. At the default 512 MB, one start costs $0.005. Platform usage is included in these prices.

| Apify plan | Start at 512 MB | Price per row | Price per 1,000 rows |
| --- | --- | --- | --- |
| Free | $0.005 | $0.002 | $2.00 |
| Starter | $0.005 | $0.0018 | $1.80 |
| Scale | $0.005 | $0.0016 | $1.60 |
| Business | $0.005 | $0.0014 | $1.40 |
| Platinum | $0.005 | $0.0014 | $1.40 |
| Diamond | $0.005 | $0.0014 | $1.40 |

`maxResults` applies per destination, category tag, search URL or detail URL. It defaults to `70`; larger requests are collected in parts of 70. It is an upper bound, not a guaranteed row count. Reviews embedded in a listing are included in that row's price.

Free Apify plan runs are capped at 200 rows and 10 runs of this Actor, as set by the developer. The whole run stops at your **Maximum cost per run** (`maxTotalChargeUsd` in the API).

Example: 3 delivered rows on the Free plan at 512 MB cost `3 × $0.002 + $0.005 = $0.011`.

- The Apify Free plan includes **$5.00** in monthly usage credit (about **2,499 rows** at `$0.002` per row across Free-plan runs capped at 200 rows per run).

### Limitations

- Prices cover 2 adults over your chosen dates across 90+ Airbnb country sites, without an Airbnb account.
- Full calendar availability, temporary booking holds and sold-out dates are not included.
- Category browsing sections, price-range choices, Airbnb Experiences and Airbnb Services are not included.
- You can request 1 to 100,000 rows, but narrow dates or a small destination may return fewer matching stays.

- Search results are not a complete inventory of every Airbnb property.
- Dates, availability and filters affect results; prices are snapshots, not booking guarantees.
- Details and optional additions may be unavailable. Failed additions do not necessarily discard the listing row; check `detailExtrasFailed` and `detailExtrasErrors`.
- Public host profiles do not provide private contacts or exact street addresses. Coordinates are often approximate.
- `similarListings` is not collected. Reviews remain nested inside listing rows.
- A plain (not graceful) abort stops the run immediately and delivers nothing.

## FAQ

**What information is in the Airbnb stays file?**

Each row describes a stay from Airbnb search results. You can compare the type of property, its location and guest ratings, with review counts for context. You get Airbnb's price for your dates, usually the whole stay total, with the number of nights and currency. Divide the total by the number of nights for a nightly average. You get photo links and a listing link, plus the country site used for the search. The sample on this page shows the exact column names.

**How do I set the destination and dates for an Airbnb export?**

Enter a Destination, Check-in date and Check-out date; prices are quoted for that stay. You can choose Room types, such as Entire home/apt or Private room. The Airbnb country site sets the currency, such as JPY, EUR, GBP or USD. Prices are for 2 adults.

**Does the Airbnb file include calendars or host details?**

No calendars, but some host details. Rows describe stays shown in search results, plus the host's public name, host's account number and profile link. Street addresses, map positions and any phone or email written on the listing page may be included; street addresses, phones and emails can be empty. Full calendar availability, temporary booking holds and sold-out dates are not included, nor are Experiences and Services. Coverage spans 90+ Airbnb country sites. Narrow dates or a small destination may return fewer stays than requested. An order can ask for 1 to 100,000 rows.

**Can a host use Airbnb data to price against nearby listings?**

Yes. Order stays like yours in the same market, for example entire homes in Osaka for 2 adults on an upcoming weekend. Filter by property type to compare similar stays. Sort by star rating and number of reviews to find established listings. Divide the stay total by the number of nights to compare average nightly costs.

**How fast does an Airbnb stays order arrive?**

The stays shown in search results are collected after you pay, so rates are those Airbnb shows for your dates at that time. Most orders arrive within 24–48 hours and all within 72 hours of payment; download the file from the order page. If the destination has fewer matching stays than you paid for, the amount for the missing rows is credited to your account balance automatically.

**Is it legal to scrape Airbnb?**

This Actor collects public data and is not affiliated with Airbnb. You are responsible for complying with Airbnb's terms and applicable data-protection law. Processing personal data requires a lawful basis; public visibility alone does not establish permission for every use.

**Why did my run end as ABORTED?**

Runs no longer pause as ABORTED when the timeout is too short; they end SUCCEEDED with partial results, as described above. ABORTED means the run was aborted. Use Abort gracefully to keep the rows collected so far and get a cursor.

**How many results can I get?**

maxResults accepts 1 – 500 per input. Availability, filters, detail limits and your spending cap can produce fewer rows. Free-plan runs stop at 200 rows.

**Why are some fields empty?**

Airbnb may not publish them, or enrichment may not have run. not_on_platform means unavailable publicly; not_extracted means a checked page lacked the field; not_verified means it was not checked successfully.

**Can I scrape without an Airbnb login or API key?**

Yes. You need an Apify account, but no Airbnb login or Airbnb developer key.

**Does it collect Experiences or Services?**

No. It collects Stays only.

**How do I get prices in JPY, EUR or GBP?**

Choose the matching market or set currency . If you leave market empty, the storefront is detected from domain or from your Airbnb links, across all supported storefronts. Compare prices using each row's currency and price qualifier, especially when supplying dated search links.

## Related travel sources

- [Agoda Stays | Hotel Prices, Guest Ratings & Review Counts](agoda-com.md)
- [Booking.com Hotels & Lodging | Nightly Rates & Ratings](booking-com.md)
- [Despegar Latin America Hotels | Prices, Scores & Reviews](despegar-com.md)
- [Expedia Hotels & Car Rentals | Rates, Ratings & Links](expedia-com.md)
- [Skyscanner Flight Offers | Fares, Airlines & Partners](skyscanner-net.md)
- [Traveloka Hotel Stays | Nightly Rates, Stars & Reviews](traveloka-com.md)
- [Travelstart Flight Offers | Fares, Airlines & Baggage Rules](travelstart-com.md)
- [Trip.com Hotels | Prices, Ratings & Review Counts](trip-com.md)
- [TripAdvisor Places | Hotels, Restaurants & Attractions](tripadvisor-com.md)

_Generated 2026-11-30 from the live shop catalog, the Actor schemas and README, and the channel configs. Every link returned HTTP 200 when generated._
