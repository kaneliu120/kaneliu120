# Agoda Stays | Hotel Prices, Guest Ratings & Review Counts

**Agoda 住宿｜酒店价格、住客评分与评价数**

Travel / 旅游出行 · Source: agoda.com · Full web page: [https://kaneliu120.github.io/datasets/agoda-com/](https://kaneliu120.github.io/datasets/agoda-com/)

A spreadsheet of Agoda search results for one destination, one row per stay with the price as displayed, guest rating and review count.

| | |
|---|---|
| Coverage | Agoda hotel listings, nightly prices, ratings, addresses, rooms and optional guest reviews worldwide, one row per entity. |
| Collection modes | City search, City page, Hotel pages |
| Row contract | 1 row = 1 entity. Each row is one stay shown in public Agoda search results, with prices and guest ratings to compare. |
| Output fields | 157 documented; free sample has 10 columns |
| Order size | 1–20,000 rows per shop order (default 200) |

## Where to get it

| Channel | Link |
|---|---|
| OpenData Shop | [Order as CSV or Excel (English product page)](https://shop.opendata.best/products/agoda-stays-list) |
| OpenData Shop | [中文商品页](https://shop.opendata.best/products/agoda-stays-list?lang=zh) |
| Free sample | [Online sample preview](https://shop.opendata.best/samples/agoda-stays-list) |
| Free sample | [Download the sample CSV (no login)](https://shop.opendata.best/samples/agoda-stays-list.csv) |
| Claude | [Connect Claude to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-claude) |
| Gemini | [Connect Gemini CLI to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-gemini) |
| MCP gateway | [OpenAPI description of this source's MCP tool](https://ai.opendata.best/s/agoda-com/openapi.json) |
| Apify Store | [Apify Actor agoda-scraper](https://apify.com/lentic_clockss/agoda-scraper) |
| x402 (USDC on Base) | [OpenAPI description, pay per row without an account](https://x402.opendata.best/s/agoda-com/openapi.json) |
| RapidAPI | [RapidAPI listing (Travel and Events Data team)](https://rapidapi.com/opendata-best-travel-and-events-data/api/agoda-hotels-prices-rooms-and-reviews-data) |
| APIHub.io gateway | [OpenAPI 3.0 description of the APIHub.io gateway](https://ah-agoda-com.opendata.best/s/agoda-com/openapi.json) |
| n8n | [n8n-nodes-opendata-actors (OpenData Catalog node, source agoda-com)](https://www.npmjs.com/package/n8n-nodes-opendata-actors) |
| Wiki | [Encyclopedia article for this Actor / Worker](https://kaneliu120.github.io/wiki/actors/agoda-com/) |
| Wiki | [Directory of all public Apify Actors and Workers](https://kaneliu120.github.io/wiki/apify-actors/) |
| Hugging Face | [Sample CSV on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/samples/agoda-stays-list.csv) |
| Hugging Face | [Product documentation on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/products/agoda-com.md) |
| Web page | [https://kaneliu120.github.io/datasets/agoda-com/](https://kaneliu120.github.io/datasets/agoda-com/) |

MCP endpoint for this source: `https://ai.opendata.best/s/agoda-com/mcp` · all sources: `https://ai.opendata.best/mcp` (MCP clients only).

x402 pay-per-call endpoint: `https://x402.opendata.best/s/agoda-com/v1/search` (402 quote, USDC on Base).

## Overview

You get a file with one row per stay, read from public Agoda search results for your destination. You can compare hotels for the dates and number of adults you choose.

You can see hotel names and links, with identifying numbers to tell stays apart. Prices keep the wording Agoda displays, with the currency used by the country site. Guest ratings and review counts help you compare stays. Area numbers group stays in the same district, and sponsored results are marked.

The file covers stays worldwide, with more depth in the Asia-Pacific region.

### What the file contains

- **Stays and locations.** You get hotel names, listing links and identifying numbers, with Agoda area numbers to group stays in the same district.
- **Prices for your stay.** You can compare prices as displayed by Agoda, with the currency of your chosen country site.
- **Ratings and promotion.** You can compare guest ratings and review counts, and see which stays have a sponsored badge.

### What does Agoda Scraper do?

Agoda Scraper collects accommodation data from Agoda. Use it for travel research, hotel comparisons, mapping or repeated price checks. It covers hotels and other accommodation listed in Agoda's hotel searches, not flights, packages or activities. It does not require an Agoda account.

- **City search:** `destination` or `regionId` finds hotels for specified dates and guests.
- **City page:** `cityPageUrl` collects hotel names and links, without dated prices.
- **Hotel pages:** `detailUrls` reads specific properties, including dated prices when available.
- **Details:** `enrichDetails` is on by default; `enrichLimit` is `1` for search results.
- **Guest reviews:** `includeReviews` is off by default. Each review is a billed row.
- **Room variants:** `includeRooms` is off by default. Each sellable room plan is a billed row.
- **Country markets:** `market` (two-letter country code such as `JP`, `DE` or `GB`) and `currency` (three-letter code such as `JPY`) pick the Agoda country site, language and currency. Many country sites and locales are supported; an unsupported combination falls back to the closest supported one.
- **Daily price trend:** `includePriceTrend` returns one row per day with the lowest nightly price in the city, for up to 180 days (`calendarDays`, default `30`). It is off by default; each day is a billed row.
- **Review order:** `reviewSorting` sets the review order when `includeReviews` is on: `1` recommended, `2` most recent, `3` highest score, `7` lowest score.

### What data can you extract from Agoda?

Fields depend on the input and what Agoda returns. A hotel row represents one property; a review row represents one review. Hotel rows do not contain a nested `reviews` list.

#### Hotel rows

| Field | Description | Example |
| --- | --- | --- |
| `rowType` | Entity represented by this row. | `hotel` |
| `id` | Row identifier; use with `rowType`. | `5649836` |
| `hotelId` | Agoda hotel identifier, when available. | `5649836` |
| `name` | Property name. | `Hotel Crescendo Seoul` |
| `url` | Agoda hotel page. | `https://www.agoda.com/alcove-hotel-seoul-managed-by-accorhotels-ambassador/hotel/seoul-kr.html` |
| `price` | Nightly room price; check `priceBasis` when present. | `101.25` |
| `priceIncludingTaxes` | Nightly room price including taxes, when supplied. | `111.37` |
| `currency` | Currency code for the price. | `USD` |
| `rating` | Overall guest rating, on a 0–10 scale. | `8.1` |
| `reviewCount` | Total review count shown by Agoda. | `5614` |
| `starRating` | Property star classification, not guest rating. | `3` |
| `area` | Neighborhood or area. | `Gangnam` |
| `address` | Available street, city, postal code and country. | `{"locality":"Seoul","country":"South Korea"}` |
| `geo` | Latitude and longitude. | `{"lat":37.511051,"lng":127.046768}` |
| `description` | Short property description. | `Hotel near local transport.` |
| `amenities` | Available named facilities, up to 50. | `["Free Wi-Fi"]` |
| `faq` | Available hotel questions and answers. | `[]` |
| `policyCheckIn` | Hotel check-in time, distinct from travel dates. | `15:00` |
| `checkin` | Search check-in date. | `2026-12-15` |
| `checkout` | Search check-out date. | `2026-12-17` |
| `sponsored` | Whether Agoda marked the listing as sponsored. | `false` |
| `scrapedAt` | Collection timestamp. | `2026-10-24T12:00:00Z` |

Optional details include `descriptionLong`, `images`, `imageCount`, `ugcImages`, `amenityGroups`, `highlights`, `localInformation`, `experience`, `landmarks`, `nearestLandmark`, `awards`, `categoryScores`, `policies`, `policyCheckOut` and `canonicalUrl`; `leadAbsences` explains missing contact or address fields.

#### Review rows

| Field | Description | Example |
| --- | --- | --- |
| `rowType` | Identifies a review row. | `review` |
| `id` | Unique review-row identifier. | `5649836:review:332:1187182385` |
| `reviewId` | Original review identifier. | `1187182385` |
| `parentId` | Links the review to its hotel row. | `5649836` |
| `parentName` | Hotel name copied onto the review. | `Hotel Crescendo Seoul` |
| `parentUrl` | Hotel page link. | `https://www.agoda.com/alcove-hotel-seoul-managed-by-accorhotels-ambassador/hotel/seoul-kr.html` |
| `text` | Review text, when available. | `Clean room near the station.` |
| `rating` | This review's rating, when supplied. | `9` |
| `reviewDate` | Date the review was written. | `2026-10-01` |
| `responseText` | Property's reply, when supplied. | `Thank you for your feedback.` |

Reviews can also include `positives`, `negatives`, `reviewSourceId`, `reviewProvider`, `reviewerCountry`, `reviewerGroup`, `lengthOfStay`, `responderName`, `responseDate`, `reviewImages` and `parentLocation`.

#### Room rows

| Field | Description | Example |
| --- | --- | --- |
| `rowType` | Identifies a room row. | `room` |
| `id` | Unique room-row identifier. | `5649836:room:12345` |
| `roomId` | Agoda room identifier. | `12345` |
| `roomName` | Room type name. | `Standard Double Room` |
| `parentId` | Links the room to its hotel row. | `5649836` |
| `price` | Nightly price for this room plan. | `101.25` |
| `priceInclusive` | Nightly price including taxes and fees. | `111.37` |
| `crossedOutPrice` | Original price before a discount. | `130.00` |
| `discountPercentage` | Discount shown by Agoda. | `22` |
| `totalPriceInclusive` | Total stay price including taxes and fees. | `222.74` |
| `isFreeCancellation` | Whether the plan has free cancellation. | `true` |
| `freeCancelUntil` | Last date for free cancellation. | `2026-12-13` |
| `isBreakfastIncluded` | Whether breakfast is included. | `false` |
| `bedConfiguration` | Bed setup for the room. | `1 double bed` |
| `maxOccupancy` | Maximum guests. | `2` |

### How to scrape Agoda

1. Open Agoda Scraper in Apify Console.
2. Fill one target field, such as `destination` with `Chiang Mai`.
3. Set `maxResults` to `3` for a small first run. Adjust dates if needed.
4. Click **Start** and wait for the run to finish.
5. Download the dataset or read its rows through the Apify API.

An empty input, including `{}`, starts an example search for Bangkok capped at one row, with details enabled for one hotel; the status message identifies it as an example run and normal charges still apply. Filling one target field selects the matching search automatically.

#### City search

Enter one city in `destination`, or an Agoda city ID in `regionId`, such as `9395` for Bangkok. Agoda must recognize the city; search a city rather than a neighborhood or hotel name, then filter `area` or `geo` afterward.

#### City page

Set `cityPageUrl` to a public Agoda `/city/*.html` page. This returns hotel names and links, plus available ratings and optional property details. It is not a dated availability search and does not return dated prices.

#### Hotel pages

Set `detailUrls` to up to 20 distinct Agoda hotel page links. Each readable property can produce a hotel row and optional review rows; a property can be returned without a price.

When several targets are filled, the order is `detailUrls`, `cityPageUrl`, `regionId`, then `destination`. Country-site links and links without `https://` are read on `www.agoda.com`.

### What you can do with it

- Sort by price and guest rating to compare costs with guest scores.
- Group stays by Agoda area number to compare districts.
- Filter out sponsored results to compare the other stays.

### Why use this Agoda scraper?

- **Pay for delivered rows.** Failed page attempts do not generate row charges.
- **Use partial answers.** If some property details cannot be read, available hotel rows can still be delivered with a warning; a run that reaches its timeout delivers the rows collected so far and gives you a cursor to continue.
- **Keep missing values honest.** Missing source fields stay empty or absent.
- **Read several properties.** Supply several hotel links in `detailUrls`.
- **Compare consistent searches.** Reuse the same dates, guests and market.
- **Avoid extra setup.** You do not need to set up proxies.

## 中文说明

每条是 Agoda 公开搜索结果中的一家住宿，可比较价格和住客评分。填写“目的地城市”，可选填日期，并选择“Agoda 国家站”和“成人数”。

你会得到一份文件，每条是你所选目的地的 Agoda 公开搜索结果中的一家住宿。你可以按所选日期和成人数比较酒店。

文件包含酒店名称、链接和用于区分住宿的编号。价格保留 Agoda 显示的文字，币种采用所选国家站的币种。住客评分和评价数方便你比较住宿；区域编号可将同一区域的住宿归在一起，赞助结果也会标明。

文件覆盖全球住宿，亚太地区的覆盖更深入。

- **住宿与位置**：你会得到酒店名称、房源链接和识别编号，还可用 Agoda 区域编号将同一区域的住宿归在一起。
- **住宿价格**：你可以比较 Agoda 显示的价格，币种与所选国家站一致。
- **评分与推广**：你可以比较住客评分和评价数，并查看哪些住宿带有赞助标记。

**用法**

- 按价格和住客评分排序，对照住宿费用与住客评分。
- 按 Agoda 区域编号分组，比较不同区域的住宿。
- 筛除赞助结果，比较其余住宿。

**限制**

- 仅覆盖住宿；填写日期时支持 1 到 30 晚，每单可订购 1 到 20,000 条。
- 未填日期时，入住日期为订单执行 3 周后，住 2 晚；默认按 2 位成人、www.agoda.com 的美元价格查询。
- 表单没有评分或价格筛选，请在交付后用 Excel 筛选这些信息。
- 不含 VIP 会员折扣和房东电话号码；不会代订住宿，也不需要 Agoda 账户。

## Input parameters

All 24 parameters of the Apify Actor `lentic_clockss/agoda-scraper` (from its input schema).

| Parameter | Title | Type | Default / allowed | What it does |
|---|---|---|---|---|
| `destination` | Destination | string | — | A city name such as Chiang Mai, Seoul or Tokyo, in a language Agoda recognizes. A name that is not recognized as a city returns no rows; hotel page URLs, a city page URL or a city ID take precedence. |
| `regionId` | Agoda city ID | string | — | Numeric Agoda city ID, such as 9395 for Bangkok. Used instead of destination, unless hotel page URLs or a city page URL are set. |
| `cityPageUrl` | City page URL | string | — | Agoda city page URL, such as https://www.agoda.com/city/bangkok-th.html. Returns listed hotels without dated prices; takes precedence over destination and regionId, but not detailUrls. |
| `detailUrls` | Hotel page URLs | array | — | Up to 20 distinct Agoda hotel page URLs, such as https://www.agoda.com/asia-hotel-bangkok/hotel/bangkok-th.html. These take precedence over other targets; readable pages return hotel rows, with dated prices when available and optional review rows. |
| `checkin` | Check-in date | string | — | Check-in date in YYYY-MM-DD format. Leave empty to use 21 days from today. |
| `checkout` | Check-out date | string | — | Check-out date in YYYY-MM-DD format, 1 to 30 nights after check-in. Leave empty to use two nights after check-in. Stays above 14 nights discover hotels with a 14-night window and price the full stay. |
| `adults` | Adults | integer | default `2`; 1–10 | Number of adults, from 1 to 10. |
| `children` | Children | integer | default `0`; 0–10 | Number of children, from 0 to 10. Optional childAges can specify each child's age. |
| `childAges` | Children ages | array | — | Optional ages in years for each child (0-17). When set, provide one entry per child. |
| `rooms` | Rooms | integer | default `1`; 1–10 | Number of rooms, from 1 to 10. |
| `maxResults` | Max results per search or hotel URL | integer | default `70`; 1–500 | Most rows for each destination search, city page URL, or hotel page URL. Default 70; larger numbers are collected in parts of 70. Hotels, reviews and room variants count together. The whole run stops at your maximum total charge. Free Apify plan: up to 200 rows per run and 10 runs of this Actor. |
| `enrichDetails` | Read hotel pages | boolean | default `true` | Add descriptions, amenities, FAQs and available address details to the first search-result hotels. Guest reviews are separate rows only when includeReviews is enabled. |
| `enrichLimit` | Hotel pages to read | integer | default `1`; 0–20 | Number of search-result hotels to enrich, from 0 to 20. Direct hotel page inputs are read separately from this setting. |
| `includeReviews` | Return guest reviews | boolean | default `false` | Return each available guest review as a separate billed row. Hotel and review rows share maxResults; this also enables hotel details. |
| `includeSponsored` | Include sponsored hotels | boolean | default `false` | Keep hotels Agoda marks as sponsored. |
| `includeRooms` | Return room variants | boolean | default `false` | Return each sellable room variant (room type, bed configuration, price plan) as a separate billed row, in addition to hotel and review rows. Room rows share maxResults. |
| `market` | Market country code | string | — | Optional two-letter country code such as JP, DE or GB. Picks the matching Agoda country site, language and currency. Leave empty to use the Agoda site setting. |
| `currency` | Currency code | string | — | Optional three-letter currency code such as USD, JPY or EUR. Leave empty to use the market's default currency. |
| `includePriceTrend` | Return daily city price trend | boolean | default `false` | Return one row per day with the lowest nightly price in the city, as a separate billed row. Needs a destination or city ID. Price trend rows share maxResults. |
| `calendarDays` | Price trend horizon (days) | integer | default `30`; 1–180 | Number of days ahead for the daily price trend, from 1 to 180. Used only when Return daily city price trend is on. |
| `reviewSorting` | Review sort order | integer | default `1`; 1–7 | How guest reviews are ordered when Return guest reviews is on: 1 recommended, 2 most recent, 3 highest score, 7 lowest score. |
| `domain` | Agoda site | string | default `"www.agoda.com"` | Agoda site, such as www.agoda.com, www.agoda.co.th or www.agoda.co.jp. A supported country site determines the language and currency. |
| `locale` | Language (www.agoda.com) | string | default `"en-us"` | Language and currency setting on www.agoda.com, such as en-us for USD or ja-jp for JPY. A supported country site overrides this setting. |
| `cursor` | Continue from cursor | string | — | Continue a run that stopped at its time limit or was aborted gracefully: paste RUN_SUMMARY.nextCursor from that run and keep the rest of the input the same. A cursor works once and is valid for 6 hours. Usually leave empty. |

### Example input

**City search example**

```json
{
  "destination": "Chiang Mai",
  "maxResults": 3
}
```

**City page example**

```json
{
  "cityPageUrl": "https://www.agoda.com/city/tokyo-jp.html",
  "maxResults": 3,
  "enrichDetails": false
}
```

**Hotel pages example**

```json
{
  "detailUrls": [
    "https://www.agoda.com/asia-hotel-bangkok/hotel/bangkok-th.html"
  ],
  "includeReviews": true,
  "maxResults": 3
}
```

## Output fields

| Field | Type | Title | Description |
|---|---|---|---|
| `rowType` | string | Row type | Entity represented by this row: hotel, review, room or price_trend (one day of the city price trend). |
| `id` | string | Row ID | Row identifier, unique together with rowType. Review rows have their own IDs and link to a hotel through parentId. |
| `parentId` | string | Parent hotel ID | Hotel id copied onto review rows. |
| `parentName` | string | Parent hotel name |  |
| `parentUrl` | string | Parent hotel URL |  |
| `parentLocation` | object | Parent hotel location |  |
| `reviewId` | string \| null | Agoda review ID |  |
| `text` | string | Review text |  |
| `reviewSampleCount` | integer | Sampled review count |  |
| `source` | string | Source | Always 'agoda.com'. |
| `service` | string | Service | Accommodation service, with the value hotels when present. The type and listingType fields are aliases. |
| `listingId` | string | Listing ID | Property identifier, usually the same as hotelId when known. Review rows use id for the review identity and parentId to link to the hotel. |
| `hotelId` | string \| null | Hotel ID | Agoda numeric hotel id; null when the page does not give it. |
| `name` | string | Name | Hotel or accommodation name. |
| `area` | string | Area | Neighborhood / area text when shown on the card. |
| `domain` | string | Domain | Agoda regional site selected for the search. The authority field is an alias. |
| `destination` | string | Destination | Search destination echoed from input. |
| `url` | string | URL | Agoda hotel page URL. The listingUrl field is an alias; canonicalUrl may provide a standardized link. |
| `price` | number \| null | Price | Room price when available. Check priceBasis for the rate basis and currency for the currency code. |
| `priceDisplay` | string | Price display | Raw price text from the card. |
| `currency` | string \| null | Currency | ISO currency code of the price; null when the row has no price. |
| `rating` | number \| null | Rating | Agoda guest review score (0-10); null when the source has none. |
| `reviewCount` | integer \| null | Review count | Number of reviews; null when the source does not give it. |
| `country` | string \| null | Country | Hotel country code given by the source; null when the source has none. |
| `status` | string \| null | Status | Availability status, such as available or soldout, when supplied. May be empty when no availability information is returned. |
| `starRating` | number \| null | Star rating | Hotel star class; null when the source has none. |
| `hotelProviderId` | integer \| null | Hotel provider ID | Agoda provider id of the hotel; null when the source does not give it. |
| `sponsored` | boolean | Sponsored | True when the card is a sponsored ad. |
| `scrapedAt` | string | Scraped at | ISO timestamp when the row was collected. |
| `phones` | array | Phones |  |
| `emails` | array | Emails |  |
| `address` | object \| null | Address |  |
| `geo` | object \| null | Coordinates |  |
| `person` | object \| null | Person |  |
| `org` | object \| null | Organization |  |
| `web` | object \| null | Website and socials |  |
| `leadSource` | string \| null | Lead source |  |
| `leadReveal` | string \| null | Lead reveal |  |
| `leadAbsences` | object | Lead absences | Per-field reason a lead field is empty: not on this site, or not read (only the hotel page has it). |
| `type` | string | Service (alias) | Alias of service, with the value hotels when present. |
| `listingType` | string | Listing type (alias) | Alias of service, with the value hotels when present. |
| `listingUrl` | string | Listing URL (alias) | Alias of `url`. Prefer `canonicalUrl` for the canonical form when present. |
| `authority` | string | Authority (alias) | Alias of domain, the Agoda regional site selected for the search. |
| `locale` | string | Locale | Language and currency setting used for the row, such as en-us. |
| `regionId` | string | Region ID | Agoda city ID supplied in the input, when present. |
| `cityId` | string | City ID | Agoda city ID identified for the search, when known. |
| `checkin` | string | Check-in date (search) | Search check-in date in YYYY-MM-DD format. This is different from the hotel check-in time in policyCheckIn. |
| `checkout` | string | Check-out date (search) | Search check-out date in YYYY-MM-DD format. This is different from the hotel check-out time in policyCheckOut. |
| `discountText` | string | Discount text | Promotional banner / discount copy when shown on the card. |
| `priceBasis` | string | Price basis | Rate basis when supplied. The value per_room_per_night_excluding_taxes means price is the nightly rate for one room before taxes. |
| `priceIncludingTaxes` | number \| null | Price (tax inclusive) | Nightly room price including taxes, when available. Compare with price only when both fields use the same rate basis. |
| `propertyType` | string \| null | Property type | Human-readable accommodation name, e.g. "Hotel", "Resort", "NHA Villa". |
| `accommodationType` | integer \| null | Accommodation type | Agoda accommodation type ID. Non-hotel accommodation types 28, 29, 103 and 131 may include houseRules or hostProfile. |
| `canonicalUrl` | string \| null | Canonical URL | Standardized Agoda hotel page URL, when available. |
| `policyCheckIn` | string \| null | Check-in time (policy) | Hotel check-in time, such as 15:00. This is not the search check-in date. |
| `policyCheckOut` | string \| null | Check-out time (policy) | Hotel check-out time, such as 12:00. This is not the search check-out date. |
| `description` | string | Short description | Short hotel description, when available. |
| `descriptionLong` | string | Long description | Longer hotel description, when available. |
| `amenities` | array | Amenities | Available named property amenities, capped at 50 entries. |
| `amenitiesTruncated` | boolean | Amenities truncated | True when the amenity list was capped at 50. |
| `amenitiesMissing` | boolean | Amenities missing | True when Agoda returned no amenity entries for the property. |
| `policies` | object | Policies | Hotel policies: {adult, extraBed, additional, minAge} as lists/strings. |
| `spokenLanguages` | array | Spoken languages | Agoda language IDs for languages spoken by property staff, when supplied. |
| `restaurantOnSite` | array | On-site restaurants | On-site restaurant information, including names, cuisines and meals served when available. |
| `houseRules` | string \| null | House rules | House rules for non-hotel accommodation, when available. The value may contain HTML. |
| `hostProfile` | object \| null | Host profile | Host information for non-hotel accommodation, when supplied, including display name, ratings and response information. |
| `messaging` | object | Messaging | Property messaging information, such as host name, response rate and whether messages are allowed before or after booking. |
| `companyTraceabilityData` | object \| null | Company traceability | Seller identity information when Agoda provides it; may be null. |
| `reviewScore` | number \| null | Review score (detail) | Combined guest review score from the property details, on a 0-10 scale, when available. |
| `reviewSnippets` | array | Review snippets | Short review excerpts with available dates and ratings. These are property attributes, not full review rows. |
| `faq` | array | FAQ | Hotel questions and answers when available and details were read. |
| `images` | array | Images | Available hotel image URLs, capped at 50 entries. |
| `usefulInfoGroups` | array | Useful info groups | Grouped property information, such as check-in times, children, extra beds and pet policies. |
| `contentImages` | object | Content images metadata | Image counts and available video or virtual-tour references. Hotel image URLs are in images. |
| `contentHighlights` | object | Content highlights | Property and location highlights, including notable facilities when available. |
| `contentLocalInformation` | object | Local information | Local information, such as walkable places, attractions and nearby restaurants. |
| `contentExperience` | object | Experience | Property experience categories and nearby experiences when supplied. |
| `isAvailable` | boolean \| null | Available | Whether Agoda reports an available offer for the selected dates, when supplied. |
| `isReady` | boolean \| null | Ready | Whether Agoda marked the price as ready. A false value indicates it may still be provisional. |
| `isLuxuryHotel` | boolean \| null | Luxury hotel | Whether Agoda identifies the property as a luxury hotel, when supplied. |
| `hasHostExperience` | boolean \| null | Has host experience | Whether Agoda marks the property as offering a host-stay experience, when supplied. |
| `reviewSourceId` | string \| null | Review source id | Review source identifier supplied by Agoda, useful for distinguishing review sources. |
| `positives` | string \| null | Positives | Positive segment of the review text. |
| `negatives` | string \| null | Negatives | Negative segment of the review text. |
| `title` | string \| null | Review title | Review title when present. |
| `reviewDate` | string \| null | Review date | ISO/date string of when the review was written. |
| `checkInDate` | string \| null | Stay check-in date | Guest-reported check-in date for this review. |
| `reviewer` | string \| null | Reviewer name | Reviewer display name, when supplied. |
| `reviewerCountry` | string \| null | Reviewer country | Reviewer country, when supplied. |
| `reviewerRoomType` | string \| null | Reviewer room type | Room type associated with the review, when supplied. |
| `helpfulVotes` | integer \| null | Helpful votes | Helpful votes count on this review. |
| `responseText` | string \| null | Hotel response | Property's reply text when present. |
| `kind` | string \| null | Row kind (alias) | Alias of rowType on review and room rows. |
| `searchRank` | integer \| null | Search rank | 1-based rank among returned search results. |
| `searchPosition` | integer \| null | Search position | 1-based position in the upstream search list. |
| `soldOut` | boolean \| null | Sold out | Whether the property is sold out for the requested stay. |
| `imageCount` | integer \| null | Image count | Total distinct hotel images available before the 50-item row cap. |
| `ugcImages` | array | Guest photos | Guest-contributed property photos, capped at 50 entries. |
| `amenityGroups` | array | Amenity groups | Grouped available hotel facilities. |
| `highlights` | array | Highlights | Favorite features and location highlights. |
| `localInformation` | array | Local information | Walkable places and nearby area categories. |
| `experience` | array | Experience | Experience categories and nearby activities. |
| `landmarks` | array | Landmarks | Nearby landmarks sorted by distance in kilometers. |
| `nearestLandmark` | string \| null | Nearest landmark | Closest listed landmark name. |
| `distanceToNearestLandmarkKm` | number \| null | Nearest landmark distance (km) | Distance in kilometers to the closest listed landmark. |
| `awards` | array | Awards | Property awards such as Agoda Gold Circle Award. |
| `categoryScores` | object | Category scores | Per-category guest review scores. |
| `scoreDistribution` | array | Score distribution | Guest review count breakdown by rating bucket. |
| `reviewGrades` | array | Review grades | Per-category review grade scores from the room grid payload. |
| `reviewFilterAndSort` | object | Review filters | Available review filter buckets and sort metadata. |
| `roomId` | string \| null | Room variant ID | Agoda room offer identifier. |
| `masterRoomId` | string \| null | Master room ID | Agoda room-type identifier. |
| `masterRoomName` | string \| null | Master room name | Room-type headline name. |
| `roomName` | string \| null | Room name | Sellable room plan or room-type name. |
| `maxOccupancy` | integer \| null | Max occupancy | Maximum guests allowed for this room plan. |
| `bedConfiguration` | string \| null | Bed configuration | Bed setup summary for the room type. |
| `roomSize` | string \| null | Room size | Room size label when supplied. |
| `benefits` | array | Room benefits | Included benefits on this rate plan. |
| `isBreakfastIncluded` | boolean \| null | Breakfast included | Whether breakfast is included in this rate plan. |
| `priceInclusive` | number \| string \| null | Nightly price incl. taxes | Per-room-per-night price including taxes and fees, or formatted display string on summary rows. |
| `crossedOutPrice` | number \| null | Crossed-out price | Reference crossed-out nightly price before discount. |
| `beforeDiscountPrice` | number \| null | Before-discount price | Master-room reference price before discount. |
| `discountPercentage` | integer \| null | Discount (%) | Advertised percentage discount on this rate plan. |
| `totalPrice` | number \| null | Total stay price (excl. taxes) | Full-stay price excluding taxes and fees. |
| `totalPriceInclusive` | number \| null | Total stay price (incl. taxes) | Full-stay charge total including taxes and fees. |
| `payAtHotel` | number \| null | Pay at hotel amount | Amount payable at the property when applicable. |
| `isPayLater` | boolean \| null | Pay later / at hotel | Whether the rate supports paying later or at the property. |
| `cancellationPolicy` | string \| null | Cancellation policy | Headline cancellation policy label. |
| `cancellationCode` | string \| null | Cancellation code | Structured Agoda cancellation window code. |
| `cancellationDescription` | string \| null | Cancellation description | Detailed cancellation terms text. |
| `isFreeCancellation` | boolean \| null | Free cancellation | Whether the rate includes free cancellation. |
| `freeCancelUntil` | string \| null | Free cancel until | ISO YYYY-MM-DD deadline for free cancellation derived from check-in and cancellation window. |
| `availableRooms` | integer \| null | Available rooms | Remaining sellable rooms reported for this variant. |
| `urgencyMessage` | string \| null | Urgency message | Scarcity or urgency notice on the room variant. |
| `reviewProvider` | string \| null | Review provider | Human-readable review source name (e.g. Agoda, Booking.com, Priceline). |
| `responderName` | string \| null | Responder name | Name of the property responder when a verified reply exists. |
| `responseDate` | string \| null | Response date | Date of the property's reply when present. |
| `reviewerGroup` | string \| null | Reviewer traveler type | Traveler group label such as Couple or Solo traveler. |
| `lengthOfStay` | integer \| null | Reviewer length of stay | Nights stayed by the reviewer. |
| `reviewerFlag` | string \| null | Reviewer country code | Reviewer country flag code when supplied. |
| `reviewerCountryId` | integer \| null | Reviewer country ID | Numeric reviewer country identifier. |
| `isExpertReviewer` | boolean \| null | Expert reviewer | Whether Agoda marks the reviewer as an expert reviewer. |
| `unhelpfulVotes` | integer \| null | Unhelpful votes | Unhelpful vote count on the review. |
| `originalTitle` | string \| null | Original review title | Original untranslated review title when distinct. |
| `originalComment` | string \| null | Original review text | Original untranslated review comment when distinct. |
| `translateSource` | string \| null | Translation source language | Source language code when translated. |
| `isTranslated` | boolean \| null | Is translated | Whether translation metadata or toggle is present. |
| `reviewImages` | array | Review photos | Guest photo URLs attached to this review. |
| `priceTrendType` | string \| null | Price trend type | Kind of price trend point, such as lowest nightly price for the day (price_trend rows). |
| `exclusivePrice` | number \| null | Nightly price excl. taxes | Per-room-per-night price excluding taxes and fees (room rows). |
| `payAtHotelExclusive` | number \| null | Pay at hotel amount (excl. taxes) | Amount payable at the property excluding taxes and fees (room rows). |
| `totalPriceCrossedOut` | number \| null | Total price before discount | Total stay price before the discount, shown crossed out on the page (room rows). |
| `paymentModel` | integer \| string \| null | Payment model | Agoda payment model code or label for how the room rate is paid (room rows). |
| `quantity` | integer \| null | Room quantity | Room quantity covered by this rate plan (room rows). |
| `roomFacilities` | array \| null | Room facilities | Facilities listed for this room variant (room rows). |
| `responseDateIso` | string \| null | Hotel response date | Date the hotel replied to this review, in ISO format (review rows). |
| `responseDelayDays` | integer \| null | Hotel response delay (days) | Days between the review and the hotel reply (review rows). |

## Sample preview

All 2 rows of the free sample, one column per line; personal contact columns removed and emails masked. [Full sample CSV](https://shop.opendata.best/samples/agoda-stays-list.csv)

| Column | Row 1 | Row 2 |
|---|---|---|
| `service` | example | example |
| `name` | Example Riverside Inn | Sample Park Hotel |
| `hotelId` | 10481234 | 20489901 |
| `area` | 1840 | 1840 |
| `price` | $142 | $98 |
| `priceDisplay` | $142 | $98 |
| `currency` | USD | USD |
| `rating` | 4.5 | 4.5 |
| `reviewCount` | 128 | 128 |
| `destination` | example | example |

Prices are those Agoda displays at collection time; VIP member discounts and host phone numbers are not included.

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
Use the OpenData MCP server to collect Agoda Stays data. Request: Destination city: Bangkok; Check-in date: 2027-01-15; Check-out date: 2027-01-17. Return up to 20 rows (one row per entity) as a table with these columns: service, name, hotelId, area, price, priceDisplay, currency, rating, reviewCount, destination. Tell me how many rows were delivered and what they cost before showing them.
```

**Prompt to analyse the CSV**

```text
I attached a CSV export of Agoda Stays (10 columns, one row per entity). Sort by price and guest rating to compare costs with guest scores. Group stays by Agoda area number to compare districts. Filter out sponsored results to compare the other stays. Use only the values in the file and point out empty columns instead of guessing. Note: Prices are those Agoda displays at collection time; VIP member discounts and host phone numbers are not included.
```

## n8n, Clay and Make

All three run `lentic_clockss/agoda-scraper` with your Apify token; cap spending with `maxTotalChargeUsd`.

**Apify API**

```bash
curl -X POST "https://api.apify.com/v2/acts/lentic_clockss~agoda-scraper/run-sync-get-dataset-items?maxTotalChargeUsd=1" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"destination": "Chiang Mai", "maxResults": 3}'
```

**n8n**: Apify node ([integration docs](https://docs.apify.com/platform/integrations/n8n)) → *Run an Actor and get dataset* → Actor `lentic_clockss/agoda-scraper` → paste the example input. Or the [n8n-nodes-opendata-actors](https://github.com/kaneliu120/n8n-nodes-opendata-actors) community node with *Max Total Charge (USD)* (`maxTotalChargeUsd`, default $1).

**Clay**: *Run Apify Actor* ([Clay × Apify](https://www.clay.com/integrations/data-provider/apify)); replace the `{{…}}` placeholder with a column reference.

```json
{
  "actorId": "lentic_clockss/agoda-scraper",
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
- x402: $0.005 per delivered row in USDC on Base.

### How much does it cost to scrape Agoda?

The Actor uses pay-per-event pricing. The start event costs $0.005 (minimum one event at the default 256 MB memory). Platform usage is included.

| Apify plan | Start fee | Price per row | Price per 1,000 rows |
| --- | --- | --- | --- |
| Free | $0.005 | $0.003 | $3.00 |
| Starter | $0.005 | $0.0027 | $2.70 |
| Scale | $0.005 | $0.0024 | $2.40 |
| Business | $0.005 | $0.0021 | $2.10 |
| Platinum | $0.005 | $0.0021 | $2.10 |
| Diamond | $0.005 | $0.0021 | $2.10 |

All row types (`hotel`, `review`, `room`, `price_trend`) share `maxResults` and have the same row price:

- `maxResults` applies per input (default `70`, max `500`), stopping early at your **Maximum cost per run** (`maxTotalChargeUsd`).
- Free Apify plan runs are capped at 200 rows (up to 10 runs); the **$5.00** monthly credit covers about **1,665 rows**.
- Example: five delivered rows on Free cost `5 × $0.003 + $0.005 = $0.020`. Zero delivered rows incur no row charge.

### Limitations

- Only stays are covered, with 1 to 30 nights when dates are set and 1 to 20,000 rows per order.
- Without dates, check-in is three weeks after the order runs for 2 nights; the default is 2 adults on www.agoda.com in US dollars.
- The form has no rating or price filter, so filter those details in Excel after delivery.
- VIP member discounts and host phone numbers are excluded; nothing is booked and no Agoda account is needed.

- Hotels and accommodation only: no flights, packages, transportation, activities, deals catalog or eSIM products.
- Search results depend on dates, guests and availability; properties without bookable prices are excluded from dated city searches.
- City pages are not a complete inventory or availability guarantee.
- Prices can change after collection and are not booking guarantees; phone numbers and email addresses are not guaranteed contact data.
- The Actor accepts up to 20 hotel links; unavailable pages may produce no hotel row.
- Images, amenities, review categories, FAQs and review snippets are capped at 50 entries per hotel row.
- A plain (not graceful) abort stops the run immediately and delivers nothing.

## FAQ

**What information is in the Agoda hotels file?**

Each row describes a stay, with its hotel name, listing link and identifying numbers. You can compare displayed prices and currencies, plus guest ratings and review counts. Agoda area numbers group stays in the same district. The file marks sponsored results and shows the destination and country site used.

**What do I enter to order Agoda hotel data?**

Enter the destination city, for example Bangkok, and, if you like, a check-in and check-out date; left empty, check-in is three weeks after the order runs and the stay is 2 nights. You can also pick the Agoda country site, which sets the price currency, and the number of adults, 2 if left empty. There is no rating or price filter, so to keep high-rated stays, filter the rating column. No Agoda account is needed.

**Which destinations does Agoda data cover?**

Public Agoda search results worldwide, with more depth in the Asia-Pacific region. Only stays are covered. Prices follow how Agoda displays them at the moment of collection. VIP member discounts and host phone numbers are not included, and nothing is booked. An order can ask for 1 to 20,000 rows.

**How can I compare hotel rates in one Agoda destination?**

Order the stays for a destination, for example central Bangkok, then sort by price and rating to set rates against guest scores, and group by area to see which districts cost more. The sponsored column separates promoted stays from regular results. For an upscale shortlist, order Singapore and filter by rating and the number of reviews.

**When is an Agoda hotels order delivered?**

The search results are read after payment, so prices reflect what Agoda shows for your destination at that time. Most orders arrive within 24–48 hours and every order within 72 hours of payment; download the file from the order page. If fewer stays match than the rows you paid for, the amount for the missing rows is credited to your account balance automatically.

**Is it legal to scrape Agoda?**

This unofficial Actor collects publicly available data and is not affiliated with Agoda. You are responsible for your use of the data; processing personal data requires a lawful basis.

**Why did my run end as ABORTED?**

Runs no longer pause as ABORTED when the timeout is too short; they end SUCCEEDED with partial results, as described above. ABORTED means the run was aborted. Use Abort gracefully to keep the rows collected so far and get a cursor.

**How many results can I get?**

Set maxResults from 1 to 500 per input. Charge caps, free-plan limits and matching data can reduce delivery. The Actor does not guarantee the requested number of rows.

**Why are some fields empty?**

Agoda may not publish a field, or the hotel details may not have been read. Only the first enrichLimit results receive extra details; city-page and some hotel-page prices may be unavailable.

**Do I need an Agoda login or partner API?**

No Agoda login or partner API account is required. You need an Apify account and, for API calls, an Apify token.

**Why did my run return no hotels?**

Check RUN_SUMMARY.emptyReason : LOCATION_UNRESOLVED means the city was not recognized, NO_MATCH means no hotels matched. Collection failures are reported as failures, not successful empty searches.

**Can I collect every review of a hotel?**

Reviews are optional and limited by the available data and row budget. A hotel's reviewCount is not the number of review rows delivered.

## Related travel sources

- [Airbnb Stays | Stay Totals, Guest Ratings & Photos](airbnb-com.md)
- [Booking.com Hotels & Lodging | Nightly Rates & Ratings](booking-com.md)
- [Despegar Latin America Hotels | Prices, Scores & Reviews](despegar-com.md)
- [Expedia Hotels & Car Rentals | Rates, Ratings & Links](expedia-com.md)
- [Skyscanner Flight Offers | Fares, Airlines & Partners](skyscanner-net.md)
- [Traveloka Hotel Stays | Nightly Rates, Stars & Reviews](traveloka-com.md)
- [Travelstart Flight Offers | Fares, Airlines & Baggage Rules](travelstart-com.md)
- [Trip.com Hotels | Prices, Ratings & Review Counts](trip-com.md)
- [TripAdvisor Places | Hotels, Restaurants & Attractions](tripadvisor-com.md)

_Generated 2026-11-30 from the live shop catalog, the Actor schemas and README, and the channel configs. Every link returned HTTP 200 when generated._
