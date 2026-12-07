# Booking.com Hotels & Lodging | Nightly Rates & Ratings

**Booking.com 酒店与住宿｜每晚价格与住客评分**

Travel / 旅游出行 · Source: booking.com · Full web page: [https://kaneliu120.github.io/datasets/booking-com/](https://kaneliu120.github.io/datasets/booking-com/)

A spreadsheet of Booking.com hotel and lodging search results for one destination, one row per property with its rate, guest rating and review count.

| | |
|---|---|
| Coverage | Booking.com worldwide hotel and property listings with stay prices, review scores and property details, one row per entity. |
| Collection modes | Destination search, Hotel URLs |
| Row contract | 1 row = 1 entity. Each row is one property from public Booking.com search results, with prices and guest ratings to compare. |
| Output fields | 56 documented; free sample has 49 columns, collected 2026-11-26 |
| Order size | 1–100,000 rows per shop order (default 200) |

## Where to get it

| Channel | Link |
|---|---|
| OpenData Shop | [Order as CSV or Excel (English product page)](https://shop.opendata.best/products/booking-hotels-list) |
| OpenData Shop | [中文商品页](https://shop.opendata.best/products/booking-hotels-list?lang=zh) |
| Free sample | [Online sample preview](https://shop.opendata.best/samples/booking-hotels-list) |
| Free sample | [Download the sample CSV (no login)](https://shop.opendata.best/samples/booking-hotels-list.csv) |
| Claude | [Connect Claude to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-claude) |
| Gemini | [Connect Gemini CLI to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-gemini) |
| MCP gateway | [OpenAPI description of this source's MCP tool](https://ai.opendata.best/s/booking-com/openapi.json) |
| Apify Store | [Apify Actor booking-hotels-scraper](https://apify.com/lentic_clockss/booking-hotels-scraper) |
| x402 (USDC on Base) | [OpenAPI description, pay per row without an account](https://x402.opendata.best/s/booking-com/openapi.json) |
| RapidAPI | [RapidAPI listing (Travel and Events Data team)](https://rapidapi.com/opendata-best-travel-and-events-data/api/booking-com-hotels-prices-and-availability-data) |
| APIHub.io gateway | [OpenAPI 3.0 description of the APIHub.io gateway](https://ah-booking-com.opendata.best/s/booking-com/openapi.json) |
| n8n | [n8n-nodes-opendata-actors (OpenData Catalog node, source booking-com)](https://www.npmjs.com/package/n8n-nodes-opendata-actors) |
| Wiki | [Encyclopedia article for this Actor / Worker](https://kaneliu120.github.io/wiki/actors/booking-com/) |
| Wiki | [Directory of all public Apify Actors and Workers](https://kaneliu120.github.io/wiki/apify-actors/) |
| Hugging Face | [Sample CSV on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/samples/booking-hotels-list.csv) |
| Hugging Face | [Product documentation on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/products/booking-com.md) |
| Web page | [https://kaneliu120.github.io/datasets/booking-com/](https://kaneliu120.github.io/datasets/booking-com/) |

MCP endpoint for this source: `https://ai.opendata.best/s/booking-com/mcp` · all sources: `https://ai.opendata.best/mcp` (MCP clients only).

x402 pay-per-call endpoint: `https://x402.opendata.best/s/booking-com/v1/search` (402 quote, USDC on Base).

## Overview

You get a file with one row per property, read from public Booking.com hotel and lodging search results. Prices reflect your chosen dates and number of adults.

You can compare nightly prices, stay totals and currencies alongside guest ratings and review counts. Property types and locations help you compare similar stays. Photos, amenities and listing links let you review each property. Public phone numbers and emails appear only when the property's Booking.com page lists them and can be empty.

The file covers hotel and lodging searches worldwide.

### What the file contains

- **Properties and locations.** You can see property names, lodging types and locations, with listing links and identifying numbers to match stays.
- **Prices and dates.** You get nightly prices, stay totals, currencies and the number of nights for your chosen dates.
- **Guest ratings and amenities.** You can compare guest ratings and review counts, with photos and listed amenities to review the stay.
- **Property contact details.** Phone numbers and emails appear only when the Booking.com property page publishes them and can be empty.

### What does Booking.com Scraper do?

Booking.com Scraper collects accommodation data from Booking.com for travel research, price comparisons and property inventories. Each row represents one property, not one room or guest review. Prices describe the dates and guests you request; they are not booking guarantees.

- **Destination search:** enter `destination` to find matching properties.
- **Hotel URLs:** enter `detailUrls` to collect named properties without a destination search. These URLs take priority when both target fields are filled.
- **Detail enrichment:** `enrichDetails` defaults to `true`, with `detailEnrichLimit` set to `3`. It adds fields to existing property rows rather than creating separately billed add-on rows.
- **Search controls:** choose dates, adults, children, rooms, currency, language, filters and sorting.

### What data can you extract from Booking.com?

Both search and hotel-URL collection produce property rows. A field can be empty or absent if the source does not supply it or the property was not enriched.

| Field | Description | Example |
| --- | --- | --- |
| `hotelId` | Property identifier derived from its Booking.com URL. | `fr/hotelauroremontmartre` |
| `name` | Property name. | `Hotel Pilime` |
| `url` | Booking.com property link. | `https://www.booking.com/hotel/fr/hotelauroremontmartre.html` |
| `price` | Nightly price: stay total divided by nights. | `150` |
| `totalPrice` | Whole-stay price for the requested guests. | `300` |
| `originalTotalPrice` | Previous stay price when a discount is shown. | `340` |
| `currency` | Currency actually used by the row's price. | `EUR` |
| `nights` | Number of nights priced. | `2` |
| `rating` | Guest review score, separate from hotel stars. | `8.5` |
| `reviewCount` | Number of guest reviews when shown. | `1200` |
| `propertyType` | Accommodation category; empty when none is stated. | `Hotel` |
| `location` | Area or city displayed for the property. | `Paris` |
| `roomType` | Room selection behind the price, when supplied. | `Double Room` |
| `amenities` | Detail amenity labels; empty on search rows without enrichment. | `["Free WiFi"]` |
| `description` | Property description from successful enrichment. | `null` |
| `starRating` | Official hotel star rating when available. | `4` |
| `address` | Structured postal address; `street` keeps the house number. | `{"street":"76 Rue De Clichy","unit":null}` |
| `geo` | Latitude and longitude, when available. | `null` |
| `phones` | Public property phone entries, not Booking.com support numbers. | `[]` |
| `emails` | Public property email entries. | `[]` |
| `org` | Property organization identity. | `{"name":"Hotel Pilime","id":null}` |
| `web` | Hotel's own website and property social links, not its Booking.com page. | `{"website":null,"socials":[]}` |
| `leadAbsences` | Reasons some contact fields are empty (short reason codes). | `{}` |
| `destination` | Requested search location. | `Paris` |
| `checkin` | Date used for arrival. | `2027-03-12` |
| `checkout` | Date used for departure. | `2027-03-14` |
| `adults` | Adult guest count. | `2` |
| `imageUrl` | Main property image URL, when shown. | `""` |
| `scrapedAt` | Collection timestamp. | `2026-10-24T08:00:00+00:00` |

Enriched rows can also include `spokenLanguages`, `roomTypes`, `paymentMethods`, `allowChildren` and check-in/out windows such as `checkinFrom` and `checkoutUntil`. `address.unit` holds an apartment, suite, floor or room designation, not the house number. `addressCorrected` identifies address parts filled from postal references. Coordinates are independent of whether a street address is present.

### How to scrape Booking.com

1. Open Booking.com Scraper in Apify Console.
2. Enter `destination` or paste hotel links into `detailUrls`.
3. Set `maxResults` to `3` for a small first run. Check the dates and maximum cost.
4. Click **Start** and wait for the run to finish.
5. Download the dataset or read its rows through the API.

An empty input starts the form's example: Singapore, at most three rows. This is a normal billed run, not a free preview. Filling either target field selects the appropriate collection path automatically; there is no `mode` field to set.

#### Destination search

Enter one place in `destination`. Leave `propertyTypes` empty for all accommodation categories, or select categories such as `hotel`, `apartment`, `hostel` or `resort`. Use the form's remaining categories for other accommodation types. A search can return fewer properties than requested.

#### Hotel URLs

Use Booking.com `/hotel/<country>/<name>.html` links in `detailUrls`. Keep `enrichDetails` enabled. This path processes up to the smaller of `maxResults` and `detailEnrichLimit`, so increase both if you want more than three URLs processed. Duplicate links are removed. Invalid links are dropped when valid links remain; an entirely invalid list is rejected.

### What you can do with it

- Sort by nightly price to compare stays for the same dates.
- Filter by property type to compare hotels with hotels.
- Sort by guest rating and number of reviews to shortlist well-reviewed stays.

### Why use this Booking.com scraper?

- **Pay for delivered rows:** the row charge applies to properties written to the dataset, not unsuccessful attempts. A start fee also applies.
- **Keep delivered results:** rows already in the dataset remain available if the run stops. Do not assume unfinished collection has been delivered.
- **Understand short results:** `RUN_SUMMARY` explains unavailable properties, skipped URLs and limits; `ERROR_SUMMARY` records collection errors.
- **Compare like-for-like stays:** specify the same dates, guests, rooms and currency across runs.
- **Collect several known properties:** provide a list of hotel URLs within the detail limits.
- **No proxy setup:** you do not need to set up proxies or supply a Booking.com account.
- **Partial results:** a run that reaches its timeout delivers the rows collected so far and gives you a cursor to continue.

## 中文说明

每条是一处 Booking.com 公开搜索结果中的住宿，附价格和住客评分，方便比较。填写“目的地城市或地区”、“入住日期”和“退房日期”，可选填“成人数”和“住宿类型”。

你会得到一份文件，每条是一处住宿，来自 Booking.com 公开酒店及住宿搜索结果。价格反映你所选的日期和成人数。

你可以结合住客评分和评价数量，比较每晚价格、住宿总价和币种。住宿类型和位置方便你比较同类住宿。照片、设施和房源链接可用于了解各处住宿。公开电话和邮箱仅在住宿的 Booking.com 页面列出时提供，可能为空。

文件覆盖全球酒店和住宿搜索结果。

- **住宿与位置**：你可以查看住宿名称、类型和位置，并通过房源链接和识别编号对应各处住宿。
- **价格与日期**：你会得到所选日期的每晚价格、住宿总价、币种和晚数。
- **住客评分与设施**：你可以比较住客评分和评价数量，通过照片及列出的设施了解住宿。
- **住宿联系方式**：电话和邮箱仅在 Booking.com 住宿页面公开时提供，可能为空。

**用法**

- 按每晚价格排序，比较相同日期的住宿。
- 按住宿类型筛选，只拿酒店和酒店比较。
- 按住客评分和评价数量排序，筛选口碑好的住宿。

**限制**

- 价格按所选日期和成人数计算，成人数留空则按 2 人；每笔订单可要 1 至 100,000 条。
- 不包含机票、租车、机场接送、Genius 会员专享折扣，也不代你预订。
- 表单没有星级或住客评分筛选，下载文件后可按这些信息自行筛选。

## Input parameters

All 23 parameters of the Apify Actor `lentic_clockss/booking-hotels-scraper` (from its input schema).

| Parameter | Title | Type | Default / allowed | What it does |
|---|---|---|---|---|
| `destination` | Destination | string | — | City, region, country, area or landmark, such as Tokyo or Lombardia. Fill this or detailUrls; leaving both empty starts a small example search. |
| `detailUrls` | Hotel detail URLs | array | — | Booking.com hotel page URLs; these take priority over destination search and require enrichDetails=true. The list shares maxResults and detailEnrichLimit (at most 30); fewer properties may be returned when details are unavailable. |
| `maxResults` | Max results per destination | integer | default `70`; 1–500 | Maximum property rows for the destination, default 70; larger searches are collected in parts of 70, subject to the maximum cost per run. Hotel URL lists share this limit and detailEnrichLimit; Free-plan users have a 200-row run cap and a 10-run allowance set by the publisher. |
| `cursor` | Continue from cursor | string | — | Continue a run that stopped at its time limit or was aborted gracefully: paste RUN_SUMMARY.nextCursor from that run and keep the rest of the input the same. A cursor works once and is valid for 6 hours. Usually leave empty. |
| `checkin` | Check-in Date | string | — | Arrival date in YYYY-MM-DD, today or later and no more than 500 days ahead. Leave both dates empty for arrival in 21 days and a two-night stay. |
| `checkout` | Check-out Date | string | — | Departure date in YYYY-MM-DD, after arrival. If only one date is supplied, the missing date completes a two-night stay. |
| `adults` | Number of Adults | integer | default `2`; 1–10 | Number of adult guests, from 1 to 10. |
| `children` | Number of Children | integer | default `0`; 0–10 | Number of children, from 0 to 10. Missing child ages are filled with 8. |
| `childAges` | Child Ages | array | default `[]` | Child ages from 0 to 17. When children is set, the list is padded with age 8 or shortened to match; otherwise valid ages determine the child count. |
| `rooms` | Number of Rooms | integer | default `1`; 1–10 | Number of rooms requested, from 1 to 10. |
| `currency` | Currency | string | default `"USD"` | Preferred ISO currency code (e.g. 'USD', 'EUR', 'SGD'). Each row's currency field says which currency the shown price is in. |
| `lang` | Language | string | default `"en-us"` | Display language for property information, such as en-us, en-gb, de, fr or ja. |
| `sort` | Sort | string | default `"popularity"`; one of `popularity`, `price`, `review_score`, `review_and_price`, `stars_desc`, `stars_asc`, `distance`, `homes_first` | Order of properties in destination search results. |
| `propertyTypes` | Property Types | array | default `[]` | Accommodation categories to include. Leave empty to include all categories. |
| `stars` | Star Ratings | array | default `[]` | Hotel star classes to include, from 1 to 5. Leave empty for no star filter. |
| `minReviewScore` | Minimum Review Score | number | 0–10 | Minimum guest review score, from 0 to 10. Leave empty for no review-score filter. |
| `freeCancellation` | Free Cancellation Only | boolean | default `false` | Restrict destination searches to offers with free cancellation. |
| `enrichDetails` | Enrich hotel details | boolean | default `true` | Add available public hotel details to up to detailEnrichLimit property rows. Contact fields can remain empty; rows without enrichment include reasons for missing information. |
| `detailEnrichLimit` | Detail enrichment limit | integer | default `3`; 1–30 | Maximum properties to enrich, from 1 to 30, default 3. This also limits the number of supplied hotel URLs processed; other search rows remain in the results without enrichment. |
| `destId` | Destination ID | string | default `""` | Known Booking.com destination identifier. Supply it with destType to use that destination directly. |
| `destType` | Destination Type | string | default `""`; one of ``, `city`, `region`, `country`, `landmark`, `airport`, `district`, `hotel`, `coordinates` | Destination kind paired with destId, such as city, region, country or landmark. |
| `customNfltFilters` | Custom nflt Filters | array | default `[]` | Additional Booking.com filter fragments, such as class=5, oos=1 or review_score=80. These are combined with the selected accommodation filters. |
| `country` | Country hint | string | default `""` | Country name or code, such as US, GB or Germany. Use as a hint when a postal code or address cannot be matched to a destination. |

### Example input

**Example input**

```json
{
  "destination": "Paris",
  "propertyTypes": [
    "apartment"
  ],
  "sort": "price",
  "currency": "EUR",
  "maxResults": 3
}
```

**Example input**

```json
{
  "detailUrls": [
    "https://www.booking.com/hotel/sg/marina-bay-sands.html"
  ],
  "enrichDetails": true,
  "detailEnrichLimit": 1,
  "maxResults": 1
}
```

## Output fields

| Field | Type | Title | Description |
|---|---|---|---|
| `source` | string | Source | Always 'booking'. |
| `hotelId` | string | Hotel ID | Booking.com property identifier derived from the listing URL when available, for example sg/marina-bay-sands. |
| `hotelNumericId` | string | Hotel numeric ID | Booking.com numeric property identifier when supplied. Empty when the result does not include one. |
| `name` | string | Name | Hotel or accommodation listing name. |
| `destination` | string | Destination | Search destination echoed from the Actor input. |
| `scopeLevel` | string | Scope level | Geographic search scope that produced the property, such as district, city, region or country. |
| `distanceKm` | number \| null | Distance from requested place | Distance in kilometres from the requested place when property coordinates are available. |
| `destId` | string | Destination ID | Booking.com destination identifier used for the search. |
| `destType` | string | Destination type | Destination kind used for the search, such as city, region or district. |
| `checkin` | string | Check-in | Check-in date the search used (3 weeks from the run date when the input left dates empty). |
| `checkout` | string | Check-out | Check-out date the search used. |
| `adults` | integer \| null | Adults | Adults in the search. |
| `url` | string | URL | Canonical listing URL on Booking.com. |
| `price` | number \| null | Price | Nightly price: totalPrice divided by nights. Null when no price was available for the requested stay. |
| `totalPrice` | number \| null | Total price | Whole-stay price for the requested dates and guests. Hotel URL rows use recommended rooms and omit the price when the recommendation cannot cover the requested rooms; rates can differ from search offers. |
| `originalTotalPrice` | number \| null | Original total price | Struck-through stay price before a discount, when the card shows one. |
| `nights` | integer \| null | Nights | Number of nights priced (checkout minus checkin). |
| `priceNote` | string | Price note | Taxes and charges note accompanying the price. Empty when not supplied. |
| `currency` | string | Currency | Currency actually used for the price. Hotel URL prices use the requested currency when a Booking.com conversion rate is available; otherwise they retain the property currency. |
| `rating` | number \| null | Rating | Parsed numeric review score (typically 1–10 on Booking.com). |
| `ratingText` | string | Rating text | Review-score text displayed for the property. Empty when not supplied. |
| `reviewCount` | integer \| null | Review count | Number of guest reviews on the card; null when none are shown. |
| `propertyType` | string | Property type | Accommodation type such as Hotel, Apartment, or Hostel when the source states one. Empty when the source gives no type. |
| `location` | string | Location | Area and city shown on the search card (e.g. 'Ota Ward, Tokyo'). |
| `distanceFromCenter` | string | Distance from center | Distance-from-center text when displayed for the property. Empty when not supplied. |
| `imageUrl` | string | Image URL | Primary image URL from the listing card. |
| `roomType` | string | Room type | Room selection associated with the price, when supplied. Hotel URL rows describe recommended rooms; some search rows have no room description. |
| `pageName` | string | Page name | Property URL slug when supplied, such as seminaris-campus-berlin. Absent when unavailable. |
| `stayText` | string | Stay text | Displayed stay-length text, such as for 2 nights. Absent when not supplied. |
| `subtitle` | string | Card subtitle | Additional property subtitle shown in search results. Absent when not supplied. |
| `amenities` | array | Amenities | Amenity labels available through hotel detail enrichment. Empty on search rows without enrichment and when detail enrichment did not run or supplied no labels. |
| `phones` | array | Phones | Public property phone entries when available. An empty list does not establish that no phone number exists elsewhere. |
| `emails` | array | Emails | Public property email entries when available. An empty list does not establish that no email address exists elsewhere. |
| `address` | object | Address | Structured hotel postal address: street keeps the house number, while unit contains only a written apartment, suite, floor or room designation. Region can be filled from postal references; addressCorrected identifies supplemented fields. |
| `geo` | object \| null | Geo | Property latitude and longitude when available; otherwise null. |
| `person` | object \| null | Person | Named public property contact when available; otherwise null. |
| `org` | object \| null | Organization | Property organization name and identifier when available; the name may come from the listing title. |
| `web` | object | Web | Public web leads: website is the hotel's own site only (never a booking.com page), plus public social links. |
| `leadSource` | string | Lead source | Origin of the contact or address fields: search for a listing, detail for a hotel page, or mobile-api for mobile property information. |
| `leadReveal` | string | Lead reveal |  |
| `leadAbsences` | object | Lead absences | Reasons that contact or address fields are missing or unverified, distinguishing values not found on the checked source from values that were not verified rather than proven absent. |
| `scrapedAt` | string | Scraped at | ISO timestamp when the listing was normalized. |
| `description` | string | Description | Property description when detail enrichment succeeds and supplies this field. |
| `starRating` | number | Star rating | Official star rating (e.g. 4.0). Only when enrichDetails=true and the row is within detailEnrichLimit. |
| `spokenLanguages` | array | Spoken languages | ISO language codes spoken at the property. Only when enrichDetails=true and the row is within detailEnrichLimit. |
| `checkinFrom` | string | Check-in from | Earliest check-in time (house rules). Only when enrichDetails=true and the row is within detailEnrichLimit. |
| `checkinUntil` | string | Check-in until | Latest check-in time (house rules). Only when enrichDetails=true and the row is within detailEnrichLimit. |
| `checkoutFrom` | string | Check-out from | Earliest check-out time (house rules). Only when enrichDetails=true and the row is within detailEnrichLimit. |
| `checkoutUntil` | string | Check-out until | Latest check-out time (house rules). Only when enrichDetails=true and the row is within detailEnrichLimit. |
| `paymentMethods` | array | Payment methods | Accepted credit cards at the property. Only when enrichDetails=true and the row is within detailEnrichLimit. |
| `allowChildren` | boolean | Children allowed | Whether children are allowed (house rules). Only when enrichDetails=true and the row is within detailEnrichLimit. |
| `hotelUfi` | integer | Hotel UFI | Booking.com identifier for the property destination, when provided by detail enrichment. |
| `mobileCurrency` | string | Mobile currency | Original property currency supplied with mobile property details, before any price conversion. |
| `roomTypes` | array | Room types | Up to ten room names supplied by property details. Available only for enriched rows. |
| `addressCheck` | object \| null | Address check | Postal-address verification information, when available, including status, precision and suggested corrections. |
| `addressCorrected` | object \| null | Address fields filled | Address parts supplemented from postal references, with the source for each field. Absent when no fields were supplemented. |

## Sample preview

All 3 rows of the free sample, one column per line; personal contact columns removed and emails masked. [Full sample CSV](https://shop.opendata.best/samples/booking-hotels-list.csv)

| Column | Row 1 | Row 2 | Row 3 |
|---|---|---|---|
| `source` | booking | booking | booking |
| `hotelId` | fr/mattle | fr/mirific | fr/paris-la-sorbonne |
| `hotelNumericId` | 242392 | 59015 | 57103 |
| `name` | WIT Hotel | Ibis Styles Paris Batignolles | Hotel Mercure La Sorbonne Saint-Germain-des-Prés |
| `url` | https://www.booking.com/hotel/fr/mattle.html | https://www.booking.com/hotel/fr/mirific.html | https://www.booking.com/hotel/fr/paris-la-sorbonne.html |
| `price` | 153.11 | 152.45 | 470.63 |
| `totalPrice` | 306.229544301644 | 304.904775804665 | 941.264439853446 |
| `originalTotalPrice` |  |  |  |
| `currency` | USD | USD | USD |
| `nights` | 2 | 2 | 2 |
| `priceNote` |  |  |  |
| `rating` | 7.7 | 8.3 | 8.8 |
| `ratingText` |  |  |  |
| `reviewCount` | 2828 | 3216 | 369 |
| `propertyType` | Hotels | Hotels | Hotels |
| `location` | 8, Rue De La Boule Rouge, Paris, fr | 119 Avenue De Clichy, Paris, fr | 14 Rue de la Sorbonne, Paris, fr |
| `distanceFromCenter` |  |  |  |
| `imageUrl` | https://cf.bstatic.com/xdata/images/hotel/square600/888479650.webp?k=b0381b9d92… | https://cf.bstatic.com/xdata/images/hotel/square600/753148428.webp?k=8696699f6b… | https://cf.bstatic.com/xdata/images/hotel/square600/749361245.webp?k=91575d6a2a… |
| `roomType` |  |  |  |
| `amenities` | ["Wifi","Non-smoking rooms","24-hour front desk","Elevator","Heating","Daily ho… | ["Wifi","Family rooms","Non-smoking rooms","Pet friendly","24-hour front desk",… | ["Wifi","Non-smoking rooms","24-hour front desk","Facilities for disabled guest… |
| `destination` | Paris | Paris | Paris |
| `destId` | -1456928 | -1456928 | -1456928 |
| `destType` | city | city | city |
| `checkin` | 2027-01-15 | 2027-01-15 | 2027-01-15 |
| `checkout` | 2027-01-17 | 2027-01-17 | 2027-01-17 |
| `adults` | 2 | 2 | 2 |
| `scrapedAt` | 2026-11-26T00:07:04Z | 2026-11-26T00:07:04Z | 2026-11-26T00:07:04Z |
| `address` | {"street":"8","unit":null,"locality":"Paris","region":"Île-de-France","postalCo… | {"street":"119 Avenue De Clichy","unit":null,"locality":"Paris","region":"Île-d… | {"street":"14 Rue de la Sorbonne","unit":null,"locality":"Paris","region":"Île-… |
| `geo` | {"lat":48.873637733903315,"lng":2.344880998134613} | {"lat":48.88985257129384,"lng":2.321208715384273} | {"lat":48.84941277105371,"lng":2.343228757381439} |
| `starRating` | 3 | 3 | 4 |
| `pageName` | mattle | mirific | paris-la-sorbonne |
| `org` | {"name":"WIT Hotel","id":"242392"} | {"name":"Ibis Styles Paris Batignolles","id":"59015"} | {"name":"Hotel Mercure La Sorbonne Saint-Germain-des-Prés","id":"57103"} |
| `web` | {"website":null,"socials":[]} | {"website":null,"socials":[]} | {"website":null,"socials":[]} |
| `leadSource` | mobile-api | mobile-api | mobile-api |
| `leadReveal` | visible | visible | visible |
| `leadAbsences` | {"phones":"not_verified (the mobile detail is not read for a phone)","emails":"… | {"phones":"not_verified (the mobile detail is not read for a phone)","emails":"… | {"phones":"not_verified (the mobile detail is not read for a phone)","emails":"… |
| `description` | WIT Hotel is a 15-minute walk from Paris’s Opera Garnier and the Galeries Lafay… | This hotel is just a 1-minute walk from Brochant Metro Station and 2789 feet fr… | This Mercure Hotel is located across from the University of Paris La Sorbonne. … |
| `spokenLanguages` | ["en","fr"] | ["ar","en","es","fr","pt","ru"] | ["en","es","fr","pt"] |
| `checkinFrom` | 15:00 | 14:00 | 14:00 |
| `checkinUntil` | 23:00 |  | 00:00 |
| `checkoutFrom` | 01:00 |  | 07:00 |
| `checkoutUntil` | 11:00 | 12:00 | 12:00 |
| `paymentMethods` | ["Visa","Mastercard","Cash only"] | ["American Express","Visa","Mastercard","Diners Club","Maestro"] | ["American Express","Visa","Mastercard","Diners Club","JCB","Maestro","Discover… |
| `allowChildren` | true | true | true |
| `hotelUfi` | -1456928 | -1456928 | -1456928 |
| `mobileCurrency` | EUR | EUR | EUR |
| `roomTypes` | ["Twin Room"] | ["Standard Double Room"] | ["Standard Double Room"] |
| `addressCheck` | {"status":"ok","precision":"postal","countryCode":"FR","distanceKm":0.93,"refer… | {"status":"ok","precision":"address","countryCode":"FR","distanceKm":0.01,"refe… | {"status":"ok","precision":"address","countryCode":"FR","distanceKm":0.01,"refe… |
| `addressCorrected` | {"region":"postal_code"} | {"region":"postal_code"} | {"region":"postal_code"} |

Prices reflect your dates and adult count at collection time; property phones and emails can be empty.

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
Use the OpenData MCP server to collect Booking.com Hotels & Lodging data. Request: Destination city or region: Paris; Check-in date: 2027-01-15; Check-out date: 2027-01-17; Adults: 2. Return up to 20 rows (one row per entity) as a table with these columns: source, hotelId, hotelNumericId, name, url, price, totalPrice, originalTotalPrice, currency, nights. Tell me how many rows were delivered and what they cost before showing them.
```

**Prompt to analyse the CSV**

```text
I attached a CSV export of Booking.com Hotels & Lodging (49 columns, one row per entity). Sort by nightly price to compare stays for the same dates. Filter by property type to compare hotels with hotels. Sort by guest rating and number of reviews to shortlist well-reviewed stays. Use only the values in the file and point out empty columns instead of guessing. Note: Prices reflect your dates and adult count at collection time; property phones and emails can be empty.
```

## n8n, Clay and Make

All three run `lentic_clockss/booking-hotels-scraper` with your Apify token; cap spending with `maxTotalChargeUsd`.

**Apify API**

```bash
curl -X POST "https://api.apify.com/v2/acts/lentic_clockss~booking-hotels-scraper/run-sync-get-dataset-items?maxTotalChargeUsd=1" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"destination": "Paris", "propertyTypes": ["apartment"], "sort": "price", "currency": "EUR", "maxResults": 3}'
```

**n8n**: Apify node ([integration docs](https://docs.apify.com/platform/integrations/n8n)) → *Run an Actor and get dataset* → Actor `lentic_clockss/booking-hotels-scraper` → paste the example input. Or the [n8n-nodes-opendata-actors](https://github.com/kaneliu120/n8n-nodes-opendata-actors) community node with *Max Total Charge (USD)* (`maxTotalChargeUsd`, default $1).

**Clay**: *Run Apify Actor* ([Clay × Apify](https://www.clay.com/integrations/data-provider/apify)); replace the `{{…}}` placeholder with a column reference.

```json
{
  "actorId": "lentic_clockss/booking-hotels-scraper",
  "input": {
    "destination": "{{Destination}}",
    "propertyTypes": [
      "apartment"
    ],
    "sort": "price",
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

### How much does it cost to scrape Booking.com?

The Actor uses pay-per-event pricing. A start event costs $0.005 per GB of selected memory, with at least one event charged. At the default 512 MB, the start charge is $0.005. Platform usage is included in these prices.

| Apify plan | Start at 512 MB | Price per row | Price per 1,000 rows |
| --- | --- | --- | --- |
| Free | $0.005 | $0.002 | $2.00 |
| Starter | $0.005 | $0.0018 | $1.80 |
| Scale | $0.005 | $0.0016 | $1.60 |
| Business | $0.005 | $0.0014 | $1.40 |
| Platinum | $0.005 | $0.0014 | $1.40 |
| Diamond | $0.005 | $0.0014 | $1.40 |

- For destination search, `maxResults` applies to that destination. It defaults to 70; larger requests are collected in parts of 70, up to the input maximum of 500.
- For `detailUrls`, the list shares the row limit and the separate enrichment limit; it is not 70 rows per hotel URL.
- Free Apify plan users are limited to 200 rows per run and 10 runs of this Actor. These limits are set by the publisher; paid plans remove the 10-run cap.
- **Maximum cost per run** (`maxTotalChargeUsd` in the API) caps the whole run. A smaller budget can reduce the number of rows delivered.
- The Apify Free plan includes **$5.00** in monthly usage credit (about **2,499 rows** at `$0.002` per row across Free-plan runs capped at 200 rows per run).

Example: one destination returning 50 rows at 512 MB costs `50 × $0.002 + $0.005 = $0.105` on the Free plan. Asking for 50 does not charge for 50 if fewer rows are delivered.

### Limitations

- Prices follow your chosen dates and adult count, with 2 adults used if left empty and 1 to 100,000 rows allowed per order.
- Flights, rental cars, airport transfers, Genius member-only discounts and reservations on your behalf are not included.
- The form has no star or review-score filters, so use those details to filter the file after download.

- One `destination` per run; a list of destinations is not supported.
- This Actor collects accommodations, not flights, restaurant listings or individual guest reviews.
- Detail enrichment is bounded and can fail without removing an otherwise usable search row.
- Some hotel URLs cannot be collected. A fallback limit can restrict a hotel-URL run to ten properties even when `detailEnrichLimit` is higher.
- Public contact information, complete amenities and exact price agreement across Booking.com offers are not guaranteed.
- A plain (not graceful) abort stops the run immediately and delivers nothing.

## FAQ

**What information is in the Booking.com hotels file?**

Each row describes a property and its lodging type, location and listing link. You can compare nightly prices, stay totals and currencies for your dates, with guest ratings and review counts. Photos and amenities help you review the stay. Property phones and emails appear only if the Booking.com page publishes them and can be empty. The sample on this page shows the exact column names.

**What do I enter to search Booking.com hotels?**

Enter the destination city or region, for example Paris, with check-in and check-out dates and, if you like, the number of adults, 2 if left empty. You can also limit the list to kinds of lodging such as Hotels, Apartments or Guest houses; there is no star or review score filter, so filter the file on star classification or guest rating for a quality shortlist.

**Does the Booking.com export include flights or private contacts?**

No. The file is dedicated to hotel and lodging search results worldwide; flights, rental cars and airport transfers are not included. Rows can include the property's phone number and e-mail address only when its Booking.com page lists them, so they can be empty; Genius member rates and bookings are not part of it. Rates change with dates and occupancy. An order can ask for 1 to 100,000 rows.

**How can I compare hotel rates for a weekend on Booking.com?**

Order the destination for your dates, for example an Osaka weekend for 2 adults, then sort by price and rating to see rates against guest scores and filter by lodging type to compare hotels with hotels. For a quality shortlist, keep rows with a guest review rating of 8.0 or higher and sort them by the number of reviews.

**When will my Booking.com file arrive?**

Search results are read after the order is paid, so rates reflect the dates and occupancy at that time. Most orders arrive within 24–48 hours and the latest is 72 hours after payment; you download the file from the order page. If the destination returns fewer properties than you paid for, the amount for the missing rows is credited to your account balance automatically.

**Is it legal to scrape Booking.com?**

This Actor collects publicly accessible property data. You are responsible for checking applicable terms and data-protection law. Processing personal data requires a lawful basis; public availability alone does not establish one.

**Why did my run end as ABORTED?**

Runs no longer pause as ABORTED when the timeout is too short; they end SUCCEEDED with partial results, as described above. ABORTED means the run was aborted. Use Abort gracefully to keep the rows collected so far and get a cursor.

**How many results can I get?**

Destination searches accept maxResults up to 500, subject to availability and cost limits. Free-plan runs stop at 200 rows. Hotel-URL runs also have the 1–30 detailEnrichLimit , defaulting to three.

**Why are some fields empty?**

Search results do not contain every hotel detail. Enrichment is limited, and even enriched properties may lack phones, emails or other fields. Check leadAbsences ; an unverified field is not proof of absence.

**Why do `leadAbsences` reasons look different from earlier runs?**

From 13 November 2026 each reason is an English code with a note; earlier runs returned Chinese-language labels. On mobile-detail rows, phones , emails , person , web.website and web.socials now say not_verified because that detail is never read for them. leadSource Now mobile-api (most enriched rows) not_verified with a note, such as not_verified (the mobile detail is not read for a phone) detail (hotel page, used when the mobile detail fails) phones , emails and web.socials read Not on source: only when the page's hotel JSON-LD has that field and it is empty or invalid, otherwise not_verified . A missing web.website is always not_verified (the JSON-LD url is the Booking.com page), and person is always not_verified . search (not enriched) not_verified (detail enrichment did not succeed) ; org reads not_verified No reason was added or removed.

**Can I search any country?**

You can enter destinations worldwide; results depend on available inventory and resolution. An empty propertyTypes list includes all categories.

**Why do hotel-URL prices differ from search prices?**

Hotel-URL rows use recommended rooms for the requested party; rates can differ from search offers, and no total is supplied when the rooms cannot be covered. Read the row's currency .

## Related travel sources

- [Agoda Stays | Hotel Prices, Guest Ratings & Review Counts](agoda-com.md)
- [Airbnb Stays | Stay Totals, Guest Ratings & Photos](airbnb-com.md)
- [Despegar Latin America Hotels | Prices, Scores & Reviews](despegar-com.md)
- [Expedia Hotels & Car Rentals | Rates, Ratings & Links](expedia-com.md)
- [Skyscanner Flight Offers | Fares, Airlines & Partners](skyscanner-net.md)
- [Traveloka Hotel Stays | Nightly Rates, Stars & Reviews](traveloka-com.md)
- [Travelstart Flight Offers | Fares, Airlines & Baggage Rules](travelstart-com.md)
- [Trip.com Hotels | Prices, Ratings & Review Counts](trip-com.md)
- [TripAdvisor Places | Hotels, Restaurants & Attractions](tripadvisor-com.md)

_Generated 2026-11-30 from the live shop catalog, the Actor schemas and README, and the channel configs. Every link returned HTTP 200 when generated._
