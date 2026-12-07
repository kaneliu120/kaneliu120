# Google Maps US Businesses | Phones, Websites & Ratings

**Google Maps 美国本地商户｜电话、网站与评分**

Local business / 本地商家 · Source: maps.google.com · Full web page: [https://kaneliu120.github.io/datasets/google-maps-scraper/](https://kaneliu120.github.io/datasets/google-maps-scraper/)

A lead list of the US local businesses Google Maps shows for your city and category, with phones, websites, ratings and addresses, delivered as a CSV file for Excel.

| | |
|---|---|
| Coverage | US Google Maps business listings, addresses, phone numbers, websites, coordinates, ratings and optional reviews, one row per entity. |
| Collection modes | Search by category or business name, Search an area, Include reviews |
| Row contract | 1 row = 1 entity. Each row is one US business or place from public Google Maps listings, with location and contact details to help you compare it. |
| Output fields | 60 documented; free sample has 44 columns, collected 2026-11-26 |
| Order size | 1–100,000 rows per shop order (default 200) |

## Where to get it

| Channel | Link |
|---|---|
| OpenData Shop | [Order as CSV or Excel (English product page)](https://shop.opendata.best/products/google-maps-local-businesses) |
| OpenData Shop | [中文商品页](https://shop.opendata.best/products/google-maps-local-businesses?lang=zh) |
| Free sample | [Online sample preview](https://shop.opendata.best/samples/google-maps-local-businesses) |
| Free sample | [Download the sample CSV (no login)](https://shop.opendata.best/samples/google-maps-local-businesses.csv) |
| Claude | [Connect Claude to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-claude) |
| Gemini | [Connect Gemini CLI to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-gemini) |
| MCP gateway | [OpenAPI description of this source's MCP tool](https://ai.opendata.best/s/google-maps-scraper/openapi.json) |
| Apify Store | [Apify Actor google-maps-scraper](https://apify.com/lentic_clockss/google-maps-scraper) |
| x402 (USDC on Base) | [OpenAPI description, pay per row without an account](https://x402.opendata.best/s/google-maps-scraper/openapi.json) |
| RapidAPI | [RapidAPI listing (Developer AI and Web Data team)](https://rapidapi.com/opendata-best-developer-ai-and-web-data/api/google-maps-us-places-and-reviews-data) |
| APIHub.io gateway | [OpenAPI 3.0 description of the APIHub.io gateway](https://ah-gmaps.opendata.best/s/google-maps-scraper/openapi.json) |
| n8n | [n8n-nodes-opendata-actors (OpenData Catalog node, source google-maps-scraper)](https://www.npmjs.com/package/n8n-nodes-opendata-actors) |
| n8n | [Dedicated n8n node package for this source](https://www.npmjs.com/package/n8n-nodes-google-maps-leads-opendata) |
| Wiki | [Encyclopedia article for this Actor / Worker](https://kaneliu120.github.io/wiki/actors/google-maps-scraper/) |
| Wiki | [Directory of all public Apify Actors and Workers](https://kaneliu120.github.io/wiki/apify-actors/) |
| Hugging Face | [Sample CSV on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/samples/google-maps-local-businesses.csv) |
| Hugging Face | [Product documentation on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/products/google-maps-scraper.md) |
| Web page | [https://kaneliu120.github.io/datasets/google-maps-scraper/](https://kaneliu120.github.io/datasets/google-maps-scraper/) |

MCP endpoint for this source: `https://ai.opendata.best/s/google-maps-scraper/mcp` · all sources: `https://ai.opendata.best/mcp` (MCP clients only).

x402 pay-per-call endpoint: `https://x402.opendata.best/s/google-maps-scraper/v1/search` (402 quote, USDC on Base).

## Overview

You get a file with one row per US business or place, read from public Google Maps listings. You can compare places matching the business type and city you choose.

You can see what each business does and where it is, with street addresses and map locations. Published phone numbers, websites and opening hours help you plan contact. Ratings and review counts help you compare reputation. You also get price levels and Google Maps links where shown. The file highlights missing contact details, low ratings and whether recent reviews are present.

The file covers public United States listings in English.

### What the file contains

- **Business and location.** You can see what each business does, its street address and map location, with a link to its Google Maps listing.
- **Contact and visiting.** You get published phone numbers, websites and opening hours where shown, while work emails and executive titles are not included.
- **Ratings and prices.** You can compare star ratings, review counts and price levels where shown, with indications of low ratings and recent reviews.
- **Missing information.** The file shows which places have contact details and which lack information such as a website or opening hours.

### What does Google Maps Scraper do?

Google Maps Scraper collects public place information from maps.google.com for the United States. Use it to build prospect lists, fill missing business details in a CRM, or collect snapshots for review monitoring. Each run accepts one search query, not a list of queries.

- **Search:** enter `searchQuery`, such as `coffee in Chicago`. A business name plus its city can narrow an enrichment search; check the returned identity before updating your CRM.
- **Area search:** add `gridBbox` to search within a US rectangle. This is an option on the same search, not a separate input mode.
- **Review rows:** set `includeReviews` to `true`. Reviews are off by default; each review is a separate row billed at the same price as a place row.

### What data can you extract from Google Maps?

#### Place rows

| Field | Description | Example |
| --- | --- | --- |
| `rowType` | Identifies a business row. | `place` |
| `name` | Business name. | `Example Coffee Shop` |
| `place_id` | Hexadecimal place identifier; links places and reviews. | `0x1234:0x5678` |
| `google_place_id` | Google place ID, when available. | `ChIJ...` |
| `category` | Main business category. | `Coffee shop` |
| `address` | Address shown for the business. | `123 Example St, Chicago, IL` |
| `addressParts` | Street, unit, city, region, postal code and country. | `{"unit":"100"}` |
| `phone` | Published phone number. | `+1 312-555-0100` |
| `phones` | Phone details, including normalized number when available. | `[{"value":"+1 312-555-0100","type":"unknown","e164":"+13125550100"}]` |
| `website` | Published website or social-page URL. | `https://example.com` |
| `web` | Separates an independent website from social links. | `{"website":"https://example.com","socials":[]}` |
| `geo` | Latitude and longitude. | `{"lat":41.88,"lng":-87.63}` |
| `opening_hours` | Published opening hours by day. | `["Monday: 8 AM–6 PM"]` |
| `rating` | Average place rating; `null` when absent. | `4.5` |
| `review_count` | Total review count shown by Google. | `120` |
| `price_range` | Spend-per-person range and votes, when shown. | `null` |
| `photos` | Place photo URLs, when available. | `[]` |
| `is_contactable` | Whether a phone or website URL is present. | `true` |
| `missing_fields` | Missing phone, website or opening hours. | `["opening_hours"]` |
| `leadAbsences` | Explanations for unavailable contact fields. | `{"emails":"Google Maps does not publish business email addresses"}` |

`emails` stays empty and `person.name` stays `null`: this Actor does not find business-owner emails or names. Phone `type` is `unknown`, not a verified mobile or landline classification. `locatedIn` is always `null` and `located_in` is always empty. Additional fields include categories, Plus Codes, popular times and detailed photos when available.

#### Review rows

| Field | Description | Example |
| --- | --- | --- |
| `rowType` | Identifies a review row. | `review` |
| `place_id` | Identifier of the reviewed business. | `0x1234:0x5678` |
| `review_id` | Review identifier. | `example-review-id` |
| `reviewer_name` | Public reviewer display name, not an owner contact. | `Jane Doe` |
| `rating` | This review's star rating. | `5` |
| `text` | Review text; empty for a rating without text. | `Friendly service.` |
| `relative_date` | Date wording shown by Google. | `3 days ago` |
| `place_rating` | Business average, not the individual review score. | `4.5` |
| `place_review_count` | Business total review count. | `120` |
| `photos` | Photos attached to this review. | `[]` |

Review rows also carry the place name and location. Food, service and atmosphere scores are included when supplied. Count review rows sharing a `place_id`; `review_count_scraped` on the place row is `null`. Reviews are not nested inside place rows.

### How to scrape Google Maps

1. Open Google Maps Scraper in Apify Console. A free Apify account is enough to try it.
2. Enter a US search in `searchQuery`.
3. Set `maxResults` to `5` for a first run and leave reviews off.
4. Click **Start** and wait for the run to finish.
5. Open the dataset and download JSON, CSV or Excel, or read the rows through the API.

An empty input starts the example search `coffee in Chicago`, limited to 3 rows, with reviews off. This is a billable run, not a free preview. Filling `searchQuery` selects the search automatically; there is no mode selector. A supplied query without a row limit uses the default of 70.

#### Search by category or business name

Use a category and city, such as `dentists in Denver`. For enrichment, use a specific business name and city. A single result is the first match, not guaranteed to be the business you intended.

#### Search an area

Supply `gridBbox` as `min_lat,min_lng,max_lat,max_lng`. Keep the city out of `searchQuery`, for example use `coffee`. The rectangle is divided into at most 100 cells; cell size grows if necessary. Only places inside the rectangle are returned, and all cells share the same row limit.

#### Include reviews

Turn on `includeReviews` and set `maxReviewsPerPlace`. Reviews are requested newest first. Place and review rows share `maxResults`, so reviews can reduce the businesses returned; a small limit can be used entirely by one business and its reviews.

### What you can do with it

- Sort by star rating or number of reviews to compare local businesses.
- Filter for places with a phone number to build a call list.
- Filter for places without a website to spot gaps in their online presence.

### Why use this Google Maps scraper?

- **Pay per delivered row.** A place and a review each count as one row, not one attempted page.
- **Keep available results.** A run that reaches its timeout delivers the rows collected so far and gives you a cursor to continue.
- **See missing data.** Absent ratings and coordinates remain `null`, not zero. Contact flags help identify rows needing enrichment.
- **No proxy setup.** You do not need to set up proxies or provide Google login cookies.
- **Repeatable snapshots.** Schedule the same search and compare exported rows yourself to track ratings, hours or reviews. The Actor does not calculate changes between runs.

## 中文说明

每条是 Google Maps 公开列出的一家美国商户或一个地点，位置和联系方式方便比较。在“商家类型和美国城市”中填写搜索内容，例如 dentists in Chicago。

你会得到一份文件，每条是 Google Maps 公开列出的一家美国商户或一个地点。你可以比较符合所选商家类型和城市的地点。

你可以了解每家商户的业务和位置，查看街道地址及地图位置。公开的电话号码、网站和营业时间方便安排联系；评分和评价数方便比较口碑。页面显示时，还会包含价位和 Google Maps 链接。文件会标出联系方式缺失、评分偏低以及是否有近期评价。

文件覆盖美国的英文公开商户和地点信息。

- **商户与位置**：你可以了解商户的业务、街道地址和地图位置，并查看其 Google Maps 链接。
- **联系与到访**：包含页面显示的公开电话、网站和营业时间，不含工作邮箱和高管头衔。
- **评分与价位**：可比较页面显示的星级评分、评价数和价位，并查看低评分及近期评价的提示。
- **缺失信息**：文件显示哪些地点有联系方式，哪些缺少网站或营业时间等信息。

**用法**

- 按星级评分或评价数排序，比较本地商户。
- 筛选有电话号码的地点，整理电话联系名单。
- 筛选没有网站的地点，发现其线上展示的不足。

**限制**

- 在线订单仅覆盖美国的英文信息，不含顾客评价或照片文件。
- 其他国家、语言、评价或照片，需在付款前评估可行性并单独报价。
- 一次搜索通常返回约 20 到 60 个地点；若要扩大覆盖范围，请按街区或附近城镇分别订购。
- 美国大城市不加州名效果较好，小城镇请加州名；部分记录的网站或价位可能留空。

## Input parameters

All 10 parameters of the Apify Actor `lentic_clockss/google-maps-scraper` (from its input schema).

| Parameter | Title | Type | Default / allowed | What it does |
|---|---|---|---|---|
| `searchQuery` | Search query | string | — | One Google Maps search in the United States, such as coffee in Chicago. An empty input runs that example with a limit of 3 rows; normal charges apply. |
| `maxResults` | Max rows per search query | integer | default `70`; 1–10000 | Maximum combined place and review rows for this search. Default 70; larger requests are collected in parts of 70, subject to your maximum run cost. Free-plan users are limited to 200 rows per run and 10 runs of this Actor. |
| `includeReviews` | Include reviews | boolean | default `false` | Collect reviews as separate rows, requested newest first. Off by default; each review is billed at the same price as a place and counts toward maxResults. |
| `maxReviewsPerPlace` | Max reviews per place | integer | default `0`; 0–5000 | Maximum reviews for each place when includeReviews is true. Zero means up to 500 available reviews per place; all reviews still share the maxResults limit with places. |
| `language` | Language | string | default `"en"` | Google language code, such as en, es, es-419 or zh-TW. It does not change the US market or guarantee translated review text. |
| `country` | Market country | string | default `"US"`; one of `US` | Supported market: United States only. Leave this set to US. |
| `gridBbox` | Grid bounding box (optional) | string | default `""` | Optional US rectangle as min_lat,min_lng,max_lat,max_lng. Searches up to 100 cells and returns only places inside the rectangle; use a category without a city in searchQuery. |
| `gridCellSizeKm` | Grid cell size (km) | number | default `1.0`; 0.1–10.0 | Requested grid cell size in kilometers, used only with gridBbox. It increases automatically if needed to keep the rectangle within 100 cells. |
| `runMode` | Developer test setting | string | default `"real"`; one of `real`, `fixture` | Leave at real. The fixture option is used only by the developer for testing. |
| `cursor` | Continue from cursor | string | — | Continue a run that stopped at its time limit or was aborted gracefully: paste RUN_SUMMARY.nextCursor from that run and keep the rest of the input the same. A cursor works once and is valid for 6 hours. Usually leave empty. |

### Example input

**Example input**

```json
{
  "searchQuery": "coffee in Chicago",
  "maxResults": 5
}
```

**Example input**

```json
{
  "searchQuery": "coffee",
  "gridBbox": "41.87,-87.65,41.90,-87.61",
  "gridCellSizeKm": 1,
  "maxResults": 5
}
```

**Example input**

```json
{
  "searchQuery": "restaurants in Chicago",
  "maxResults": 5,
  "includeReviews": true,
  "maxReviewsPerPlace": 2
}
```

## Output fields

| Field | Type | Title | Description |
|---|---|---|---|
| `rowType` | string |  | Row type; each place and each review is its own billed row. |
| `id` | string |  | Stable row id. Place row: the hex place ID. Review row: : . |
| `place_id` | string |  | Google Maps hexadecimal place identifier, shared by a place and its review rows. |
| `name` | string |  | Place row: business name. Review row: name of the reviewed place. |
| `category` | string |  | Business category (e.g. Restaurant, Hotel) |
| `address` | string |  | Full address |
| `phone` | string |  | Phone number |
| `website` | string |  | Website URL |
| `has_phone` | boolean |  | Whether a phone number was found for this place. |
| `has_website` | boolean |  | Whether a website URL was found for this place. |
| `is_contactable` | boolean |  | True when at least one direct contact channel (phone or website) is present. |
| `missing_fields` | array |  | Names of missing business fields: phone, website or opening_hours. |
| `needs_enrichment` | boolean |  | True when a phone, website or opening hours is missing. |
| `latitude` | number \| null |  | Latitude of the place (also on review rows); null when Maps shows no coordinates. |
| `longitude` | number \| null |  | Longitude of the place (also on review rows); null when Maps shows no coordinates. |
| `rating` | number \| null |  | Place row: average rating, 1-5. Review row: the reviewer's star rating, 1-5. Null when Google shows none (never 0). |
| `rating_bucket` | string |  | Simple rating band: unknown (no rating), low, solid, strong, or top. |
| `is_low_rating` | boolean |  | True when the place rating is below 4.0; false when the rating is unknown. |
| `review_count` | integer \| null |  | Place row: total review count on Google; null when the place shows no count. |
| `review_id` | string |  | Review row: Google's review ID (a stable hash when Google gives none). |
| `reviewer_name` | string |  | Review row: reviewer's display name. |
| `reviewer_avatar` | string |  | Review row: reviewer's avatar URL; empty when not shown. |
| `reviewer_profile` | string |  | Review row: reviewer's Google Maps profile URL; empty when not shown. |
| `relative_date` | string |  | Review row: when the review was posted, as Google shows it ("3 days ago"). |
| `text` | string |  | Review row: review text; empty for a rating without text. |
| `language` | string \| null |  | Review row: two-letter language of the review text; null when Google does not say. |
| `photo_count` | integer |  | Review row: number of photos attached to the review (up to 10 kept). |
| `food_rating` | integer \| null |  | Review row: food score 1-5; null when the reviewer gave none. |
| `service_rating` | integer \| null |  | Review row: service score 1-5; null when the reviewer gave none. |
| `atmosphere_rating` | integer \| null |  | Review row: atmosphere score 1-5; null when the reviewer gave none. |
| `place_rating` | number \| null |  | Review row: the reviewed place's average rating; null when Google shows none. |
| `place_review_count` | integer \| null |  | Review row: the reviewed place's total review count; null when not shown. |
| `price_level` | string |  | Price level indicator ($, $$, $$$, $$$$) derived from the price-range votes when the place lists one; empty when the place publishes none. |
| `price_range` | object \| null |  | Spend-per-person range most reviewers picked: enum (E:USD_ _TO_ ), display ($10–20), label, votes, level 1–4. Null when the place has no price block. |
| `popular_times` | object \| null |  | Busy-hours summary and weekly histogram when the place lists them. |
| `guided_attributes` | array |  | Google review-question codes for topics such as dining, parking and noise, when available. |
| `guided_attribute_details` | array |  | Place row: available review questions and answers, with scores and vote counts when shown. Up to 50 questions, sorted by key; empty when unavailable. |
| `opening_hours` | array |  | Opening hours by day |
| `photos` | array |  | Place row: place photo URLs. Review row: photos attached to the review (up to 10). |
| `photos_detailed` | array |  | Place row: the same place photos as photos (up to 10), each with its Google photo id and upload date (YYYY-MM-DD) when known. Empty when the place has no photos. |
| `google_maps_url` | string |  | Direct Google Maps URL |
| `has_recent_reviews` | boolean |  | True when scraped reviews include activity from the last days or weeks. |
| `monitoring_flags` | array |  | Place row flags: low_rating (below 4.0), recent_review_activity, no_reviews (Google shows 0 reviews). |
| `review_count_scraped` | integer \| null |  | Always null on place rows; count the review rows with the same place_id instead. |
| `phones` | array \| null |  | Published place phone numbers with value, type and e164 fields. Type is unknown; an empty list means no public number was found. |
| `emails` | array \| null |  | Always empty on Google Maps; see leadAbsences.emails. |
| `addressParts` | object \| null |  | Structured address from Google's components; unit is the suite/unit on the street line. |
| `geo` | object \| null |  | lat/lng in addition to street address |
| `person` | object \| null |  | Owner or business-contact information is not collected. Name and role stay null. |
| `org` | object \| null |  | Place name and hex feature id |
| `web` | object \| null |  | Independent website and social-page URLs, separated into website and socials. |
| `leadSource` | string \| null |  | search when the place came from a search result, detail when it was read by place ID or URL. |
| `leadReveal` | string \| null |  | Visible when a phone number or address is present; absent otherwise. |
| `leadAbsences` | object \| null |  | Why a lead field is empty, in plain English. |
| `plusCode` | string \| null |  | Plus Code derived from place coordinates; null when coordinates are absent. |
| `locatedIn` | string \| null |  | Always null: the Maps data this Actor reads does not name a parent mall or building. |
| `google_place_id` | string \| null |  | Google place ID (ChIJ...) |
| `categories` | array |  | All categories Google lists for the place |
| `plus_code` | string \| null |  | Plus Code derived from place coordinates; empty when coordinates are absent. |
| `located_in` | string \| null |  | Always empty; kept for compatibility (see locatedIn). |

## Sample preview

All 3 rows of the free sample, one column per line; personal contact columns removed and emails masked. [Full sample CSV](https://shop.opendata.best/samples/google-maps-local-businesses.csv)

| Column | Row 1 | Row 2 | Row 3 |
|---|---|---|---|
| `place_id` | 0x8644b50037aecfa1:0xd7b28666d836e36b | 0x8644b5c58dec06d1:0xc09764ef28121427 | 0x8644b4fda2c12fd5:0x66b58cb4722b37b |
| `google_place_id` | ChIJoc-uNwC1RIYRa-M22GaGstc | ChIJ0QbsjcW1RIYRJxQSKO9kl8A | ChIJ1S_Bov20RIYRe7MiR8tYawY |
| `name` | Cielito Lindo Cafe | Café Crème - Downtown | Jo's Coffee – South Congress |
| `category` | Coffee shop | Coffee shop | Coffee shop |
| `categories` | ["Coffee shop"] | ["Coffee shop","Breakfast restaurant","Brunch restaurant","Cafe","Cocktail bar"… | ["Coffee shop","Cafe","Takeout Restaurant","Sandwich shop"] |
| `address` | 411 Brazos St APT 101, Austin, TX 78701 | 710 W Cesar Chavez St, Austin, TX 78701 | 1300 S Congress Ave, Austin, TX 78704 |
| `website` |  | https://cafecremeaustin.com/locations/downtown | https://www.joscoffee.com/south-congress-jos |
| `latitude` | 30.266410999999998 | 30.2661527 | 30.2510458 |
| `longitude` | -97.74162779999999 | -97.7513939 | -97.7493717 |
| `rating` | 4.8 | 4.7 | 4.4 |
| `review_count` | 64 | 606 | 2021 |
| `price_level` |  |  |  |
| `price_range` |  |  |  |
| `popular_times` |  |  |  |
| `guided_attributes` | [] | [] | [] |
| `guided_attribute_details` | [] | [] | [] |
| `opening_hours` | [] | ["Monday: 7 AM–9 PM","Tuesday: 7 AM–9 PM","Wednesday: 7 AM–9 PM","Thursday: Clo… | ["Monday: 7 AM–7 PM","Tuesday: 7 AM–7 PM","Wednesday: 7 AM–7 PM","Thursday: 7 A… |
| `photos` | ["https://lh3.googleusercontent.com/grass-cs/AABkmLcrNeXEhIgRN2Aa8-aOoW0XXVQp3j… | ["https://lh3.googleusercontent.com/grass-cs/AABkmLfOiMms1dGzCnpikVM1V3_uWZrI5j… | ["https://lh3.googleusercontent.com/grass-cs/AABkmLfFTTjGtphn5XBCW0fsLn_2kSbDeO… |
| `photos_detailed` | [{"url":"https://lh3.googleusercontent.com/grass-cs/AABkmLcrNeXEhIgRN2Aa8-aOoW0… | [{"url":"https://lh3.googleusercontent.com/grass-cs/AABkmLfOiMms1dGzCnpikVM1V3_… | [{"url":"https://lh3.googleusercontent.com/grass-cs/AABkmLfFTTjGtphn5XBCW0fsLn_… |
| `google_maps_url` | https://www.google.com/maps/search/?api=1&query=Cielito%20Lindo%20Cafe&query_pl… | https://www.google.com/maps/search/?api=1&query=Caf%C3%A9%20Cr%C3%A8me%20-%20Do… | https://www.google.com/maps/search/?api=1&query=Jo%27s%20Coffee%20%E2%80%93%20S… |
| `plus_code` | 86247785+H8 | 8624768X+FC | 86247722+C7 |
| `located_in` |  |  |  |
| `review_count_scraped` |  |  |  |
| `has_phone` | false | true | true |
| `has_website` | false | true | true |
| `is_contactable` | false | true | true |
| `missing_fields` | ["phone","website","opening_hours"] | [] | [] |
| `needs_enrichment` | true | false | false |
| `rating_bucket` | top | strong | solid |
| `is_low_rating` | false | false | false |
| `has_recent_reviews` | false | false | false |
| `monitoring_flags` | [] | [] | [] |
| `addressParts` | {"street":"411 Brazos St APT 101","unit":"101","locality":"Austin","region":"TX… | {"street":"710 W Cesar Chavez St","unit":null,"locality":"Austin","region":"TX"… | {"street":"1300 S Congress Ave","unit":null,"locality":"Austin","region":"TX","… |
| `geo` | {"lat":30.266410999999998,"lng":-97.74162779999999} | {"lat":30.2661527,"lng":-97.7513939} | {"lat":30.2510458,"lng":-97.7493717} |
| `org` | {"name":"Cielito Lindo Cafe","id":"0x8644b50037aecfa1:0xd7b28666d836e36b"} | {"name":"Café Crème - Downtown","id":"0x8644b5c58dec06d1:0xc09764ef28121427"} | {"name":"Jo's Coffee – South Congress","id":"0x8644b4fda2c12fd5:0x66b58cb4722b3… |
| `web` | {"website":null,"socials":[]} | {"website":"https://cafecremeaustin.com/locations/downtown","socials":[]} | {"website":"https://www.joscoffee.com/south-congress-jos","socials":[]} |
| `leadSource` | search | search | search |
| `leadReveal` | visible | visible | visible |
| `leadAbsences` | {"emails":"Google Maps does not publish business email addresses","person":"Goo… | {"emails":"Google Maps does not publish business email addresses","person":"Goo… | {"emails":"Google Maps does not publish business email addresses","person":"Goo… |
| `plusCode` | 86247785+H8 | 8624768X+FC | 86247722+C7 |
| `locatedIn` |  |  |  |
| `id` | 0x8644b50037aecfa1:0xd7b28666d836e36b | 0x8644b5c58dec06d1:0xc09764ef28121427 | 0x8644b4fda2c12fd5:0x66b58cb4722b37b |
| `rowType` | place | place | place |
| `addressCheck` | {"status":"ok","precision":"address","countryCode":"US","distanceKm":0.02,"refe… | {"status":"ok","precision":"address","countryCode":"US","distanceKm":1.46,"refe… | {"status":"ok","precision":"address","countryCode":"US","distanceKm":0.01,"refe… |

Public US places in English only; websites and price levels may be empty, and work emails, executive titles and reviews are not included.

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
Use the OpenData MCP server to collect Google Maps US Businesses data. Request: Type of business and US city: dentists in Chicago. Return up to 20 rows (one row per entity) as a table with these columns: place_id, google_place_id, name, category, categories, address, phone, website, latitude, longitude. Tell me how many rows were delivered and what they cost before showing them.
```

**Prompt to analyse the CSV**

```text
I attached a CSV export of Google Maps US Businesses (44 columns, one row per entity). Sort by star rating or number of reviews to compare local businesses. Filter for places with a phone number to build a call list. Filter for places without a website to spot gaps in their online presence. Use only the values in the file and point out empty columns instead of guessing. Note: Public US places in English only; websites and price levels may be empty, and work emails, executive titles and reviews are not included.
```

## n8n, Clay and Make

All three run `lentic_clockss/google-maps-scraper` with your Apify token; cap spending with `maxTotalChargeUsd`.

**Apify API**

```bash
curl -X POST "https://api.apify.com/v2/acts/lentic_clockss~google-maps-scraper/run-sync-get-dataset-items?maxTotalChargeUsd=1" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"searchQuery": "coffee in Chicago", "maxResults": 5}'
```

**n8n**: Apify node ([integration docs](https://docs.apify.com/platform/integrations/n8n)) → *Run an Actor and get dataset* → Actor `lentic_clockss/google-maps-scraper` → paste the example input. Or the [n8n-nodes-opendata-actors](https://github.com/kaneliu120/n8n-nodes-opendata-actors) community node with *Max Total Charge (USD)* (`maxTotalChargeUsd`, default $1).

**Clay**: *Run Apify Actor* ([Clay × Apify](https://www.clay.com/integrations/data-provider/apify)); replace the `{{…}}` placeholder with a column reference.

```json
{
  "actorId": "lentic_clockss/google-maps-scraper",
  "input": {
    "searchQuery": "{{Search query}}",
    "maxResults": 5
  }
}
```

**Make**: Apify *Run an Actor* ([integration docs](https://docs.apify.com/platform/integrations/make)) with *Run synchronously* → *Get Dataset Items* (`defaultDatasetId`) → Google Sheets / CRM.

## Pricing, billing and limits

- One delivered row = one billable unit on every channel. A confirmed empty result, an input error, a source failure or a timeout creates no billable rows.
- OpenData Shop: first 1,000 rows $5.00 per 1,000, additional rows $3.00 per 1,000, $1.00 minimum. Missing rows are credited to your account balance automatically ([refund policy](https://shop.opendata.best/pages/refund)).
- Apify: $0.0018 per delivered row (Free plan) plus a $0.005 start event per GB of memory.
- MCP gateway: $0.005 per delivered row (prepaid OpenData balance).
- x402: $0.003 per delivered row in USDC on Base.

### How much does it cost to scrape Google Maps?

The Actor uses pay-per-event pricing. Each start event costs **$0.005**, with one event per GB of memory and a minimum of one event. At the default **1024 MB**, the start charge is **$0.005**. Each delivered place or review row costs **$0.0018**. Platform usage is included in these prices.

| Apify plan | Price per row | Price per 1,000 rows |
| --- | --- | --- |
| Free | $0.0018 | $1.80 |
| Starter | $0.00162 | $1.62 |
| Scale | $0.00144 | $1.44 |
| Business | $0.00126 | $1.26 |
| Platinum | $0.00126 | $1.26 |
| Diamond | $0.00126 | $1.26 |

- `maxResults` applies to the single search input, including all grid cells and reviews. Default: 70 rows. Larger requests are collected in parts of 70.
- Free Apify plan users are limited to 200 rows per run and 10 runs of this Actor. These are limits set by the publisher; Free-plan rows still use the prices above.
- **Maximum cost per run** (`maxTotalChargeUsd` in the API) caps the run's charges. If the remaining allowance cannot cover another row, collection and delivery stop.
- The Apify Free plan includes **$5.00** in monthly usage credit (about **2,777 rows** at `$0.0018` per row across Free-plan runs capped at 200 rows per run).

Example: one search delivering 50 rows at 1024 MB costs `50 × $0.0018 + $0.005 = $0.095`, including one start event. Fifty rows could be 50 places, or a mixture of places and reviews.

### Limitations

- Online orders cover United States listings in English only, without customer reviews or photo files.
- Other countries, languages, reviews or photos need a feasibility review and a separate quote before payment.
- One search usually returns about 20 to 60 places, so order by neighborhood or nearby town for wider coverage.
- Big US cities work best without the state; add the state for smaller towns, and expect websites or price levels to be empty on some listings.

- US market only; no promise of complete business coverage, exact search ranking or a fixed delivery time.
- Searches can contain sponsored or loosely matching results. Filter returned names and categories before using them.
- The public input does not offer a place-ID list, a URL list, minimum-rating filters or date-window filters.
- Review limits and available source data can leave fewer review rows than requested. Place and review rows share the same allowance.
- Fields such as price ranges, popular times, photo dates and detailed review scores depend on what Google shows. Lists of attributes are bounded, not exhaustive.
- A contactable flag means a phone or website exists; it is not verification of ownership, consent or deliverability.
- A plain (not graceful) abort stops the run immediately and delivers nothing.

## FAQ

**What information is in the Google Maps business file?**

Each row describes a place, with its business type, location and Google Maps link. You get published contact details and opening hours, plus star ratings, review counts and price levels. The file highlights missing contact details, low ratings and whether recent reviews are present. Websites or price levels can be empty on listings with little detail. The sample on this page shows the exact column names.

**What do I enter to order Google Maps leads for a city?**

Type the kind of business and the US city into Type of business and US city, as in Google Maps, for example dentists in Chicago or auto repair in Los Angeles. Then set the maximum records. Online orders collect US listings in English; for a larger area, place separate orders for its neighborhoods or nearby towns.

**How many places does one Google Maps search return, and which countries are covered?**

One search usually returns about 20 to 60 places, however many exist in the area, so larger orders are split by neighborhood or grid. Online orders cover United States listings in English only. Other countries, languages, reviews or photos need a feasibility review and a separate quote before payment. The data is local business listings, not work emails or executive titles.

**How do I build a call list of dentists in Chicago from Google Maps?**

Order dentists in Chicago with a row maximum such as 50 or 200. In the file, filter for places with phone numbers to keep places you can call. Sort by star rating or number of reviews to set priorities. Placing the same search again each week lets you spot rating drops and new openings among competitors.

**How fresh is Google Maps business data, and when is it delivered?**

Each order runs a live search after payment, not a saved copy. Most files arrive within 24–48 hours of payment and at the latest within 72 hours. If your city and category have fewer places than the rows you paid for, the amount for the missing rows is credited to your account balance automatically, or kept with the order until you sign in.

**Is it legal to scrape Google Maps?**

Public visibility is not blanket permission to collect or reuse data. Review Google's terms and data-protection rules for your use. Personal data needs a lawful basis; reviewer names are not business-owner contacts.

**Why did my run end as ABORTED?**

Runs no longer pause as ABORTED when the timeout is too short; they end SUCCEEDED with partial results, as described above. ABORTED means the run was aborted. Use Abort gracefully to keep the rows collected so far and get a cursor.

**How many results can I get?**

maxResults accepts 1–10,000 combined rows, defaulting to 70. It is a ceiling, not a guaranteed count; availability, the free-plan cap, your cost limit and collection time can reduce delivery.

**Why are some fields empty?**

Not every place publishes a phone, website, price range or full schedule. Emails and owner names are not collected. Read leadAbsences and missing_fields rather than treating every empty field as a failure.

**Do reviews cost extra?**

Each review costs the same as a place row and uses the same row limit. Reviews are off by default. Turning them on does not add a second allowance beyond maxResults .

**Which countries and languages work?**

The supported market is the United States. English is the default language; the form accepts Google language codes. Changing language does not select another country or guarantee translated review text.

**Can I search several cities in one run?**

The public input takes one searchQuery , not an array. Use separate runs for separate queries, or a US bounding box for one area search. Review the price of each run before scheduling a batch.

## Related local business sources

- [AlloVoisins Providers | Ratings, SIRET & Registry Data](allovoisins-com.md)
- [Angi Contractors | Ratings, Review Counts & Award Flags](angi-com.md)
- [Care.com Caregivers & Care Businesses | Ratings & Cities](care-com.md)
- [HomeStars Contractors | Ratings, Phones & Websites](homestars-com.md)
- [Jiffy Home-Service Pros | Ranks, Ratings & Contacts](jiffyondemand-com.md)
- [TaskRabbit Featured Taskers | Ratings, Tasks & Badges](taskrabbit-com.md)
- [US Building Permits & Licenses | Cost, Contractor & Status](us-permits-licenses.md)
- [Yelp Business Leads | Ratings, Phones & Addresses by City](yelp-com.md)

_Generated 2026-11-30 from the live shop catalog, the Actor schemas and README, and the channel configs. Every link returned HTTP 200 when generated._
