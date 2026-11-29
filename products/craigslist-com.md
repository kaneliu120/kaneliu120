# Craigslist Housing | City Site Rentals & For-Sale Posts

**Craigslist 住房表｜城市站点租售房源帖**

Real estate / 房产 · Source: pages and data you supply · Full web page: [https://kaneliu120.github.io/datasets/craigslist-com/](https://kaneliu120.github.io/datasets/craigslist-com/)

Public Craigslist housing classifieds from the city site you name, apartment rentals or homes for sale, one post per row with price, rooms and square footage, as a CSV.

| | |
|---|---|
| Coverage | Collect public Craigslist housing, jobs, cars, and other classifieds across US and international areas. Get prices, photos, listing details, and available contacts. Pay per delivered listing row plus a start fee. |
| Collection modes | Auto (infer from filled fields) (`auto`), Start URLs (`startUrls`), Locations (`locations`), Coordinates (`coordinates`) |
| Row contract | 1 row = 1 entity. Each row is one public Craigslist housing post, with prices and home details to compare. |
| Output fields | 99 documented; free sample has 71 columns, collected 2026-11-26 |
| Order size | 1–100,000 rows per shop order (default 200) |

## Where to get it

| Channel | Link |
|---|---|
| OpenData Shop | [Order as CSV or Excel (English product page)](https://shop.opendata.best/products/craigslist-housing) |
| OpenData Shop | [中文商品页](https://shop.opendata.best/products/craigslist-housing?lang=zh) |
| Free sample | [Online sample preview](https://shop.opendata.best/samples/craigslist-housing) |
| Free sample | [Download the sample CSV (no login)](https://shop.opendata.best/samples/craigslist-housing.csv) |
| Apify Store | [Apify Actor craigslist-housing-scraper](https://apify.com/lentic_clockss/craigslist-housing-scraper) |
| n8n | [n8n-nodes-opendata-actors (OpenData Catalog node, source craigslist-com)](https://www.npmjs.com/package/n8n-nodes-opendata-actors) |
| Wiki | [Encyclopedia article for this Actor / Worker](https://kaneliu120.github.io/wiki/actors/craigslist-com/) |
| Wiki | [Directory of all public Apify Actors and Workers](https://kaneliu120.github.io/wiki/apify-actors/) |
| Hugging Face | [Sample CSV on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/samples/craigslist-housing.csv) |
| Hugging Face | [Product documentation on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/products/craigslist-com.md) |
| Web page | [https://kaneliu120.github.io/datasets/craigslist-com/](https://kaneliu120.github.io/datasets/craigslist-com/) |

## Overview

You get a file with one row per housing post, read from public Craigslist search and post pages. You can compare rentals or homes for sale on your chosen city sites.

You can see descriptions, locations and posted prices, with bedroom and bathroom counts. Square footage appears only if the poster supplies it. Dates and post links help you review recent ads, and photos show the property. Public street addresses and map positions are kept. Phone numbers and emails are included only if written in the public post and can be empty.

### What the file contains

- **Homes and locations.** You can read housing descriptions and see cities, street addresses and map positions where the post includes them.
- **Prices and size.** You get the posted rent or sale price, with bedroom and bathroom counts and square footage if the poster supplies it.
- **Photos and posting dates.** You get photos, posting dates and post links to review homes and compare recent ads.
- **Public contact details.** Phone numbers and emails are kept only if written in the public post and can be empty; Craigslist relay emails are not bypassed.

### What does Craigslist Scraper do?

Craigslist Scraper returns one row per listing across apartments & rentals, housing, for sale, jobs, gigs, services, community, events, and resumes. Its catalog covers 707 US and international areas such as `phoenix`, `toronto`, `london`, and `sydney`.

- **Apartments & Rentals:** Category `apa` returns apartment and rental listings with rent, bedrooms, bathrooms, floor area, and housing type.
- **Area search:** Supply `locations`, `category`, and optional filters.
- **URL search:** Supply search or listing links in `startUrls`.
- **Coordinate search:** Supply `lat` and `lon` to match a Craigslist area.
- **Sitemap discovery:** Select `discoveryMode: "sitemap"` for date-based discovery.
- **Detail enrichment:** Enabled by default (`scrapeDetails: true`). Body text, attributes, addresses, phones, and emails stay inside the listing row with no extra enrichment fee.

### What data can you extract from Craigslist?

All rows carry `rowType: "listing"`. Available fields depend on the category and what the poster publishes.

| Field | Description | Example |
| --- | --- | --- |
| `rowType` | Row type | `listing` |
| `id` | Listing identity | `1234567890` |
| `postingId` | Numeric Craigslist posting ID | `1234567890` |
| `title` | Listing title | `Two-bedroom apartment` |
| `price` | Numeric asking price or rent | `1800` |
| `priceCurrency` | ISO currency from the Craigslist area | `USD` |
| `priceText` | Displayed price text | `$1,800` |
| `category` | Category code | `apa` |
| `categorySection` | Classified section | `housing` |
| `location` | Craigslist area slug | `phoenix` |
| `city` | Area name | `Phoenix` |
| `country` | Country name | `United States` |
| `cc` | Country code | `us` |
| `url` | Public listing link | `https://www.craigslist.org/view/d/phoenix/example-listing-id` |
| `postedAt` | Posting timestamp | `2026-10-24T10:00:00Z` |
| `scrapedAt` | Collection timestamp (UTC) | `2026-10-24T10:05:00Z` |
| `bedrooms` | Bedroom count | `2` |
| `bathrooms` | Bathroom count | `1` |
| `sqft` | Floor area in square feet | `900` |
| `housingType` | Poster housing type | `apartment` |
| `byOwner` | Owner (`true`) vs broker/dealer (`false`), or unset | `true` |
| `body` | Plain-text listing description | `Two-bedroom apartment with parking.` |
| `images` | Photo URLs | `[]` |
| `attributes` | Key-value attributes map | `{"laundry":"on site"}` |
| `attributeDetails` | Attribute entries (`key`, `label`, `value`) | `[]` |
| `address` | Parsed address parts (`street`, `locality`, `postalCode`) | `{"street":null,"locality":"Phoenix"}` |
| `geo` | Map coordinates | `{"lat":33.45,"lng":-112.07}` |
| `phones` | Public phone objects (`value`, `e164`) | `[]` |
| `emails` | Public or relay emails | `[]` |
| `person` | Poster contact name, when shown | `{"name":"Jane Doe","role":"poster"}` |
| `leadAbsences` | Explanations for uncollected or gated contact fields | `{"emails":{"reason":"not_verified","surface":"search"}}` |
| `hasContactInfo` | Whether poster enabled a contact channel | `false` |
| `contactAvailable` | Whether phone, email, or reply option was observed | `true` |
| `leadScore` | Contact completeness score (0–100) | `40` |
| `leadSource` | Contact surface (`search`, `detail`, `reveal-xhr`) | `detail` |
| `leadReveal` | Contact state (`visible`, `absent`, `gated`, `click`) | `gated` |
| `sourceLayer` | Extraction depth (`sapi`, `sapi+json`, `sapi+detail`, `detail`) | `sapi+json` |
| `quality` | Per-field `missingFields` codes and evidence | `{"missingFields":{}}` |
| `repostOf` | Prior posting ID on reposts | `null` |

The complete schema is declared in `.actor/dataset_schema.json`. Empty contact fields include explanations in `leadAbsences` and do not imply the poster lacks contact details.

### How to scrape Craigslist

1. Open Craigslist Scraper in Apify Console.
2. Fill one target: `locations`, `startUrls`, or both `lat` and `lon`.
3. Choose a `category` and set `maxResults` to `3` for an initial check.
4. Click **Start** and download the dataset or read it via API.

Leaving all inputs empty or at defaults runs the billed `phoenix` / `apa` example (up to 3 rows). Under `mode: "auto"` (default), the Actor picks the mode from filled targets (`startUrls` > `locations` > `lat`/`lon`), or you can set `mode` explicitly.

#### Area search

Use official area slugs (array or comma-separated string). Examples: `apa` (apartments/housing for rent), `roo` (rooms), `cta` (cars/trucks), `sof` (software jobs), `ggg` (gigs), `bbb` (services), and section codes `sss`/`jjj`. `category: "all"` expands housing categories only.

#### Search or listing URLs

Put search or listing URLs in `startUrls`. Search URLs supply their own area, category, and filters (including recognized international domains); direct listing links collect those postings specifically.

#### Coordinates

Set both `lat` and `lon` with `locations` and `startUrls` empty to match a Craigslist area. Supplying only one coordinate is invalid.

#### Sitemap discovery

Set `discoveryMode: "sitemap"` with at least one area in `locations` and a `category`. `sitemapDate` defaults to UTC today; keyword/price filters do not apply to sitemap discovery, and `scrapeDetails` still reads posting details before delivery.

### What you can do with it

- Filter for posts with square footage to compare rent per square foot.
- Compare prices for homes with the same bedroom count.
- Sort by posting date to see recent ads first.

### Why use this Craigslist scraper?

- **Pay per delivered row.** Detail fields stay on the listing row with no second charge.
- **Keep partial results.** Runs reaching timeout flush collected rows and issue a continuation `cursor`.
- **Transparent absences.** Missing fields use `leadAbsences` and `quality.missingFields` codes (`not_verified`, `gated`, `not_present`, `unavailable_in_surface`).
- **Multi-target runs.** Combine areas or search URLs with consistent per-input `maxResults` caps.
- **No setup required.** Works without Craigslist accounts or user-supplied proxies.

## 中文说明

每条是一则公开的 Craigslist 住房帖，附价格和住房详情，方便比较。填写“Craigslist 城市站（每行一个）”或已保存的搜索页，再选择“房屋类别”，还可填写“帖子中的词”。

你会得到一份文件，每条是一则住房帖，来自 Craigslist 公开搜索页和帖子页面。你可以比较所选城市站的出租或出售住房。

你可以查看描述、位置、标出的价格以及卧室和浴室数量。面积以平方英尺计，仅在发帖人提供时包含。日期和帖子链接便于查看近期广告，照片展示房屋。公开的街道地址和地图位置会保留。电话号码和邮箱仅在公开帖子中写出时才会包含，可能为空。

- **住房与位置**：你可以阅读住房描述，并查看帖子提供的城市、街道地址和地图位置。
- **价格与面积**：你会得到标出的租金或售价、卧室和浴室数量，以及发帖人提供的平方英尺面积。
- **照片与发帖日期**：你会得到照片、发帖日期和帖子链接，便于了解住房和比较近期广告。
- **公开联系方式**：电话和邮箱仅在公开帖子中写出时保留，可能为空；不会绕过 Craigslist 匿名转发邮箱。

**用法**

- 筛选填写了面积的帖子，比较每平方英尺租金。
- 比较卧室数量相同的住房价格。
- 按发帖日期排序，先看近期广告。

**限制**

- 每笔订单最多覆盖 5 个小写 Craigslist 城市站或 Craigslist 搜索页；站外链接会导致订单失败。
- 帖子由用户发布、存活期短且常有重发，因此可能出现重复广告。
- 可要 1 至 100,000 条，发帖人未提供的详情保持为空。

## Input parameters

All 50 parameters of the Apify Actor `lentic_clockss/craigslist-housing-scraper` (from its input schema).

| Parameter | Title | Type | Default / allowed | What it does |
|---|---|---|---|---|
| `mode` | Input mode | string | default `"auto"`; one of `auto`, `startUrls`, `locations`, `coordinates` | Choose how targets are supplied, or keep auto to infer from startUrls, locations, or lat/lon coordinates. |
| `locations` | Craigslist area slugs | array | — | Official Craigslist area slugs, such as phoenix, toronto, london, or sydney. Leave all targets empty for a billed example run in phoenix with up to 3 rows. |
| `country` | Country code override | string | default `""` | Optional Craigslist country code, such as us, ca, uk, or au; gb is accepted as uk. Leave empty to use the selected area. |
| `lang` | Language | string | default `""` | Optional language code for the selected area. Leave empty for the area default, normally en or fr for Quebec areas. |
| `category` | Category | string | default `"apa"`; one of `all`, `hhh`, `sss`, `jjj`, `ggg`, `bbb`, `ccc`, `eee`, `rrr`, `apa`, `swp`, `off`, `prk`, `rea`, `roo`, `sub`, `vac`, `hou`, `hsw`, `sha`, `sbw`, `act`, `ats`, `kid`, `cls` … | Select a Craigslist category or a whole section, such as sss for for-sale listings or jjj for jobs. The all option searches housing categories only. |
| `purveyor` | Seller type | string | default `""`; one of ``, `owner`, `dealer` | Filter real-estate or for-sale listings by owner or broker/dealer. Leave empty for all sellers. |
| `query` | Keyword query | string | — | Optional search words. They are sent as entered, without automatic translation. |
| `minPrice` | Minimum price | integer | — | Lowest asking price or rent to include, in the selected market currency. |
| `maxPrice` | Maximum price | integer | — | Highest asking price or rent to include, in the selected market currency. |
| `minBedrooms` | Minimum bedrooms | integer | — | Minimum number of bedrooms for a housing search. |
| `maxBedrooms` | Maximum bedrooms | integer | — | Maximum number of bedrooms for a housing search. |
| `minBathrooms` | Minimum bathrooms | integer | — | Minimum number of bathrooms for a housing search. |
| `maxBathrooms` | Maximum bathrooms | integer | — | Maximum number of bathrooms for a housing search. |
| `minSqft` | Minimum sqft | integer | — | Minimum housing floor area in square feet. |
| `maxSqft` | Maximum sqft | integer | — | Maximum housing floor area in square feet. |
| `housingType` | Housing type | integer | — | Housing type code: 1 apartment, 2 condo, 3 cottage/cabin, 4 duplex, 5 flat, 6 house, 7 in-law, 8 loft, 9 land, 10 manufactured, 11 townhouse, or 12 assisted living. |
| `laundry` | Laundry | integer | — | Laundry code: 1 washer/dryer in unit, 2 hookups, 3 laundry in building, 4 laundry on site, or 5 no laundry on site. |
| `parking` | Parking | integer | — | Parking code: 1 carport, 2 attached garage, 3 detached garage, 4 off-street, 5 street, 6 valet, or 7 no parking. |
| `catsOk` | Cats OK | boolean | default `false` | Only housing listings that allow cats. |
| `dogsOk` | Dogs OK | boolean | default `false` | Only housing listings that allow dogs. |
| `furnished` | Furnished | boolean | default `false` | Only furnished housing listings. |
| `noSmoking` | No smoking | boolean | default `false` | Only housing listings marked no smoking. |
| `wheelchairAccessible` | Wheelchair accessible | boolean | default `false` | Only housing listings marked wheelchair accessible. |
| `evCharging` | EV charging | boolean | default `false` | Only housing listings with electric-vehicle charging. |
| `airConditioning` | Air conditioning | boolean | default `false` | Only housing listings with air conditioning. |
| `privateRoom` | Private room | boolean | default `false` | Only room listings with a private room. |
| `privateBath` | Private bath | boolean | default `false` | Only room listings with a private bathroom. |
| `hasPic` | Only listings with photos | boolean | default `false` | Filter search results to postings that have at least one photo. |
| `postedToday` | Only posted today | boolean | default `false` | Filter search results to postings published today. |
| `searchNearby` | Include nearby areas | boolean | default `false` | Include nearby Craigslist areas in a search. |
| `postal` | Postal / ZIP | string | — | Optional postal or ZIP code for a nearby search. |
| `searchDistance` | Search distance | integer | — | Distance for a nearby search, using the distance units shown by Craigslist for the selected market. |
| `bundleDuplicates` | Bundle duplicates | boolean | default `false` | Ask Craigslist to group duplicate search postings. |
| `saleDate` | Event sale date | string | — | Event calendar date to search, in YYYY-MM-DD format. |
| `sort` | Sort order | string | default `"date"`; one of `date`, `dateoldest`, `priceasc`, `pricedsc` | Order search rows by newest, oldest, lowest price, or highest price. Additional searches for larger requests may affect the final row order. |
| `startUrls` | Start URLs | array | — | Craigslist search or listing URLs, including recognized international domains. Search URLs supply their area, category, and filters; when provided, they take precedence over locations and coordinates. |
| `maxResults` | Max results per input | integer | default `70`; 1–2000 | Maximum delivered and charged rows per Craigslist area or start URL, from 1 to 2,000; default 70. The run charge limit applies across all inputs; Free-plan runs also have a 200-row total cap and a 10-run allowance for this Actor. |
| `scrapeDetails` | Enrich from detail pages | boolean | default `true` | Include listing text, housing attributes, photos, and available public contact or address details; enabled by default. Contact fields may remain empty when information is missing or access is restricted. |
| `readReplyOptions` | Read reply options | boolean | default `false` | Also read which reply channels (email, phone, chat, text) the poster enabled. Adds up to 4 requests per listing and usually returns no contact values, because those stay behind a human check. Disabled by default. |
| `maxDetailConcurrency` | Detail-page concurrency | integer | default `5`; 1–15 | Number of listing detail requests to make at once, from 1 to 15. Lower values reduce simultaneous requests. |
| `imageSize` | Search image size | string | default `"600x450"`; one of `300x300`, `600x450`, `1200x900` | Preferred size for search-result photo URLs: 300x300, 600x450, or 1200x900. |
| `requestDelayMillis` | Delay between requests (ms) | integer | default `250`; 0–10000 | Minimum spacing between applicable requests in milliseconds, from 0 to 10,000. Higher values slow collection. |
| `cursor` | Continue from cursor | string | — | Continue a run that stopped at its time limit or was aborted gracefully: paste RUN_SUMMARY.nextCursor from that run and keep the rest of the input the same. A cursor works once and is valid for 6 hours. Usually leave empty. |
| `workerBaseUrl` | Developer test setting | string | default `""` | Leave empty. Used only by the developer for testing. |
| `discoveryMode` | Discovery mode | string | default `"search"`; one of `search`, `sitemap` | Choose search for normal listing searches or sitemap for dated listing discovery. Sitemap discovery needs at least one area in locations and does not apply normal keyword, price, or amenity filters. |
| `sitemapDate` | Sitemap date | string | — | Date for sitemap discovery in YYYY-MM-DD format. Leave empty for the newest day the sitemap lists. |
| `sitemapIndexes` | Sitemap indexes | array | — | Optional sitemap index identifiers from 00 to 29. Leave empty to use the available indexes. |
| `proxyDetails` | Developer detail setting | boolean | default `false` | Leave at its default. Used only by the developer for testing. |
| `lat` | Latitude | number | — | Latitude to use with longitude to select a Craigslist area. Leave locations and startUrls empty when using coordinates. |
| `lon` | Longitude | number | — | Longitude to use with latitude to select a Craigslist area. Both coordinates are required for this input mode. |

### Example input

**Example input**

```json
{
  "locations": [
    "phoenix"
  ],
  "category": "apa",
  "maxPrice": 2000,
  "maxResults": 3
}
```

**Example input**

```json
{
  "startUrls": [
    {
      "url": "https://sfbay.craigslist.org/search/cta"
    }
  ],
  "maxResults": 3
}
```

## Output fields

| Field | Type | Title | Description |
|---|---|---|---|
| `rowType` | string |  | Row kind; always 'listing'. |
| `id` | string |  | Stable listing identity (postingId, viewId, or url). |
| `scrapedAt` | string |  | UTC date and time when the listing row was prepared. |
| `postingId` | string |  | Numeric Craigslist posting id. |
| `postingUuid` | string |  | Listing identifier from its /view/d URL. |
| `title` | string |  |  |
| `price` | number \| null |  | Numeric price. |
| `priceText` | string \| null |  | Price as displayed, e.g. '$600'. |
| `category` | string |  | Category code, e.g. 'apa'. |
| `categorySection` | string \| null |  | Section name, e.g. 'housing', 'for-sale', 'jobs'. |
| `searchCategory` | string \| null |  | Category used for the search request. |
| `location` | string |  | Area slug, e.g. 'sfbay'. |
| `slug` | string \| null |  | Title segment of the /view/d/{slug}/{uuid} URL; not an area. Use 'location' for the area. |
| `areaId` | number \| null |  | Numeric Craigslist area identifier. |
| `city` | string \| null |  | Craigslist city or area name, such as SF bay area. Search rows only: rows read from a detail URL or a sitemap have no city, use 'location'. |
| `region` | string \| null |  | State or region for the listing area. |
| `country` | string \| null |  | Country name associated with the listing area. |
| `cc` | string \| null |  | Country code, e.g. 'us', 'ca', 'uk'. |
| `lang` | string \| null |  | Locale language, e.g. 'en', 'fr'. |
| `locationIndex` | number \| null |  | Index of the listing's location text in the search response's locationDescriptions list. |
| `locationDescription` | string \| null |  | Neighbourhood / detail location description. |
| `url` | string |  | Canonical /view/d listing URL. |
| `viewId` | string \| null |  | The uuid segment of the /view/d/{slug}/{uuid} URL. |
| `source` | string |  | Constant 'craigslist'. |
| `sourceLayer` | string |  | Listing content included: 'sapi' means search data, 'sapi+json' or 'sapi+detail' means enriched listing data, and 'detail' identifies a row selected from a listing link. |
| `postedAt` | string \| null |  | Posting date and time, when supplied by Craigslist. |
| `postedTimestamp` | number \| null |  | Unix seconds post time. |
| `updatedAt` | string \| null |  | Last update date and time, when supplied by Craigslist. |
| `recordCreated` | number \| null |  | Unix seconds when Craigslist created the posting record. |
| `recordCreatedAt` | string \| null |  | Record creation date and time (ISO 8601). |
| `repostOf` | number \| null |  | Posting ID this listing reposts; only present on reposts. |
| `section` | string \| null |  | Craigslist section of the posting, e.g. 'for sale'. |
| `categoryName` | string \| null |  | Full category name from the posting detail, e.g. 'general for sale - by owner'. |
| `categoryAbbr` | string \| null |  | Category abbreviation from the posting detail, e.g. 'for'. |
| `categoryId` | number \| null |  | Numeric Craigslist category ID. |
| `seeMyOther` | number \| null |  | Craigslist 'see my other postings' value from the posting detail. |
| `notices` | array \| null |  | Notices attached to the posting, passed through as supplied. |
| `hostname` | string \| null |  | Craigslist site hostname of the posting, e.g. 'sfbay'. |
| `subArea` | string \| null |  | Sub-area name of the posting. |
| `subareaAbbr` | string \| null |  | Sub-area abbreviation, e.g. 'eby'. |
| `area` | string \| null |  | Area name of the posting, e.g. 'SF bay area'. |
| `areaAbbr` | string \| null |  | Area abbreviation, e.g. 'sfo'. |
| `locationType` | string \| null |  | Location type reported by Craigslist. |
| `hasContactInfo` | boolean \| null |  | Whether the listing indicates that the poster enabled a contact option. This does not guarantee that contact values are available. |
| `schemaType` | string \| null |  | Content type declared by the listing, such as Product. |
| `body` | string \| null |  | Listing description as plain text. |
| `streetAddress` | string \| null |  | Street address shown in the listing, when available. |
| `addressLocality` | string \| null |  | City or town of the listing address, when the source carries it. |
| `addressRegion` | string \| null |  | State or province of the listing address, when the source carries it. |
| `postalCode` | string \| null |  | Postal code of the listing address, when the source carries it. |
| `addressCountry` | string \| null |  | Country code of the listing address, when the source carries it. |
| `priceCurrency` | string \| null |  | ISO 4217 currency of `price`, from the listing area's country code. |
| `mapAddress` | string \| null |  | Address text displayed next to the listing map. |
| `latitude` | number \| null |  | Latitude shown for the listing map or address. |
| `longitude` | number \| null |  | Map longitude. |
| `mapAccuracy` | number \| null |  | Accuracy code supplied with the listing map. |
| `bedrooms` | number \| null |  | Bedroom count, when stated by the listing. |
| `bathrooms` | number \| null |  | Bathroom count. |
| `sqft` | number \| null |  | Square footage. |
| `attributes` | object \| null |  | Additional listing attributes as name-value pairs. |
| `attributeList` | array \| null |  | Additional listing attributes as text entries. |
| `attributeDetails` | array \| null |  | Attribute objects {key,label,value,specialType,forSearch}. |
| `breadcrumbs` | object \| null |  | Category navigation information associated with the listing. |
| `detailImages` | array \| null |  | Image objects {url,thumb,title}. |
| `images` | array \| null |  | Flat list of image URLs. |
| `thumbnail` | string \| null |  | First image thumbnail URL. |
| `replyPopupUrl` | string \| null |  | Listing contact-page URL, when available. Contact details may still be unavailable. |
| `phones` | array |  |  |
| `emails` | array |  |  |
| `address` | object \| null |  |  |
| `geo` | object \| null |  |  |
| `person` | object \| null |  |  |
| `org` | object \| null |  | Structured agency/org; always empty on Craigslist. |
| `web` | object \| null |  | Poster website/socials; always empty on Craigslist. |
| `leadSource` | string |  | Where contact information was observed: 'search', 'detail', or 'reveal-xhr' for a reply page. |
| `leadReveal` | string |  | Contact availability state: 'visible', 'absent', 'gated', or 'click'. A state does not guarantee that every contact field has a value. |
| `leadAbsences` | object |  | Per-field absence explanation keyed by field name (phones, emails, address.street, person, org, web). |
| `quality` | object |  | fleet/1.1 row-quality absence claims: missingFields maps a field to not_present / unavailable_in_surface / not_collected; evidence maps a field to the proof that was read. |
| `imagesCount` | number \| null |  | Original photo URL count when the list was shortened to 50 entries. |
| `detailImagesCount` | number \| null |  | Original detail-photo count when the list was shortened to 50 entries. |
| `attributeListCount` | number \| null |  | Original text-attribute count when the list was shortened to 50 entries. |
| `phonesCount` | number \| null |  | Original phone count when the list was shortened to 50 entries. |
| `emailsCount` | number \| null |  | Original email count when the list was shortened to 50 entries. |
| `breadcrumbsCount` | number \| null |  | Original navigation-entry count when a list was shortened to 50 entries. |
| `attributesCount` | number \| null |  | Original attribute count when the object was shortened to 50 entries. |
| `purveyor` | string \| null |  | Seller type filter the listing was found under: 'owner' or 'dealer'. |
| `housingText` | string \| null |  | Housing summary as displayed, e.g. '2br - 950ft2'. |
| `petsAllowed` | string \| null |  | Pet policy stated by the listing, e.g. 'cats and dogs ok'. |
| `replyGated` | boolean \| null |  | Whether the reply options are behind a human check. |
| `replyChannels` | array \| null |  | Reply channels the poster enabled, e.g. email, phone, chat, text. |
| `detailError` | string \| null |  | Why the detail page could not be read; the row keeps its search data. |
| `sitemapLastmod` | string \| null |  | Last-modified date from the sitemap entry (sitemap discovery only). |
| `addressCheck` | object \| null |  | Consistency check between the listing address and its area. |
| `bodyTruncated` | boolean \| null |  | Whether the body text was shortened to the row size limit. |
| `bodyLength` | number \| null |  | Original body length in characters when the body was shortened. |
| `housingType` | string \| null |  | Normalized Craigslist housing type (e.g. apartment, house, condo, townhouse). |
| `byOwner` | boolean \| null |  | true for by-owner listings, false for broker/dealer listings, null when unspecified. |
| `contactAvailable` | boolean |  | Whether public contact details or an active reply indicator were observed on the listing. |
| `leadScore` | integer |  | Completeness score (0-100) summarizing extracted phone, email, reply indicator, address, and poster name signals. |

## Sample preview

All 3 rows of the free sample, one column per line; personal contact columns removed and emails masked. [Full sample CSV](https://shop.opendata.best/samples/craigslist-housing.csv)

| Column | Row 1 | Row 2 | Row 3 |
|---|---|---|---|
| `source` | craigslist | craigslist | craigslist |
| `sourceLayer` | sapi+json | sapi+json | sapi+json |
| `postingId` | 8003281647 | 8002196250 | 7995744453 |
| `title` | Relax in your new 715 sq ft 2 bed / 1 bath! Great senior community! | Wow! You'll love this amazing 1 bed 1 bath home in Seatac | Package Lockers, Fitness Center, Linen Closet |
| `price` | 1399 | 1199 | 1625 |
| `priceCurrency` | USD | USD | USD |
| `priceText` | $1,399 | $1,199 | $1,625 |
| `category` | apa | apa | apa |
| `searchCategory` | apa | apa | apa |
| `categorySection` | housing | housing | housing |
| `location` | seattle | seattle | seattle |
| `country` | United States | United States | United States |
| `cc` | us | us | us |
| `lang` | en | en | en |
| `region` | US | US | US |
| `areaId` | 2 | 2 | 2 |
| `city` | seattle-tacoma | seattle-tacoma | seattle-tacoma |
| `postedAt` | 2026-11-25T23:53:39.000Z | 2026-11-25T23:53:35.000Z | 2026-11-25T23:52:47.000Z |
| `postedTimestamp` | 1795650819 | 1795650815 | 1795650767 |
| `bedrooms` | 2 | 1 | 1 |
| `bathrooms` | 1 | 1 | 1 |
| `sqft` | 715 | 544 | 690 |
| `url` | https://www.craigslist.org/view/d/kent-relax-in-your-new-715-sq-ft-bed/bgq6Eaki… | https://www.craigslist.org/view/d/kent-wow-youll-love-this-amazing-bed/1eSSQf9A… | https://www.craigslist.org/view/d/renton-package-lockers-fitness-center/khUCm2H… |
| `viewId` | bgq6Eakiet2Fd8JB2e3T7a | 1eSSQf9A6CJKKrWyvyJaLV | khUCm2H7JTZvAFPQpRJXPm |
| `slug` | kent-relax-in-your-new-715-sq-ft-bed | kent-wow-youll-love-this-amazing-bed | renton-package-lockers-fitness-center |
| `images` | ["https://images.craigslist.org/00202_dUUCV7bz0r3_0dI099_600x450.jpg","https://… | ["https://images.craigslist.org/00202_dUUCV7bz0r3_0dI099_600x450.jpg","https://… | ["https://images.craigslist.org/00i0i_2D4XilnuzgA_0gw0b2_600x450.jpg","https://… |
| `thumbnail` | https://images.craigslist.org/00202_dUUCV7bz0r3_0dI099_50x50c.jpg | https://images.craigslist.org/00202_dUUCV7bz0r3_0dI099_50x50c.jpg | https://images.craigslist.org/00i0i_2D4XilnuzgA_0gw0b2_50x50c.jpg |
| `locationDescription` | Seatac | Seatac | 10408 Southeast 174th Street, Renton, WA |
| `locationIndex` | 1 | 1 | 2 |
| `latitude` | 47.411145 | 47.411145 | 47.4648 |
| `longitude` | -122.296976 | -122.296976 | -122.2075 |
| `postingUuid` | bgq6Eakiet2Fd8JB2e3T7a | 1eSSQf9A6CJKKrWyvyJaLV | khUCm2H7JTZvAFPQpRJXPm |
| `body` | Monthly Price: $1399 *Optional and usage-based charges not included. Contact of… | 1 Bedroom 1 Bathroom \| 544 sq ft Monthly Price: $1199 - $1767 *Optional and usa… | 10408 Southeast 174th Street, Renton, WA 98055 WELCOME TO The Aviator Apartment… |
| `streetAddress` | 21212 International Blvd, Seatac, WA 98198 | 21212 International Blvd, Seatac, WA 98198 | 10408 Southeast 174th Street, Renton, WA 98055 |
| `mapAddress` | 21212 International Blvd | 21212 International Blvd | 10408 Southeast 174th Street |
| `housingType` | apartment | apartment | apartment |
| `attributes` | {"bedrooms":"2","bathrooms":"1","area":"715 ft²","movein_date":"2027-01-10","ap… | {"bedrooms":"1","bathrooms":"1","area":"544 ft²","movein_date":"2026-11-17","ap… | {"bedrooms":"1","bathrooms":"1","area":"690 ft²","movein_date":"2026-11-04","re… |
| `attributeList` | ["bedrooms: 2","bathrooms: 1","area: 715 ft²","move-in date: 2027-01-10","appli… | ["bedrooms: 1","bathrooms: 1","area: 544 ft²","move-in date: 2026-11-17","appli… | ["bedrooms: 1","bathrooms: 1","area: 690 ft²","move-in date: 2026-11-04","rent … |
| `attributeDetails` | [{"key":"bedrooms","label":"bedrooms","value":"2","specialType":"bedrooms"},{"k… | [{"key":"bedrooms","label":"bedrooms","value":"1","specialType":"bedrooms"},{"k… | [{"key":"bedrooms","label":"bedrooms","value":"1","specialType":"bedrooms"},{"k… |
| `detailImages` | [{"url":"https://images.craigslist.org/00202_dUUCV7bz0r3_0dI099_600x450.jpg","t… | [{"url":"https://images.craigslist.org/00202_dUUCV7bz0r3_0dI099_600x450.jpg","t… | [{"url":"https://images.craigslist.org/00i0i_2D4XilnuzgA_0gw0b2_600x450.jpg","t… |
| `updatedAt` | 2026-11-25T23:48:39.000Z | 2026-11-25T23:48:35.000Z | 2026-11-25T23:47:47.000Z |
| `recordCreated` | 1795112120 | 1794941378 | 1793902055 |
| `recordCreatedAt` | 2026-11-19T18:15:20.000Z | 2026-11-17T18:49:38.000Z | 2026-11-05T18:07:35.000Z |
| `section` | housing | housing | housing |
| `categoryName` | apartments / housing for rent | apartments / housing for rent | apartments / housing for rent |
| `categoryAbbr` | apa | apa | apa |
| `categoryId` | 1 | 1 | 1 |
| `seeMyOther` | 0 | 0 | 0 |
| `hostname` | seattle | seattle | seattle |
| `subArea` | south king | south king | south king |
| `subareaAbbr` | skc | skc | skc |
| `area` | seattle | seattle | seattle |
| `areaAbbr` | sea | sea | sea |
| `locationType` | pin | pin | pin |
| `hasContactInfo` | true | true | true |
| `petsAllowed` | yes | yes | yes |
| `housingText` | 2br / 1ba / 715ft² | 1br / 1ba / 544ft² | 1br / 1ba / 690ft² |
| `quality` | {"missingFields":{"postalCode":"unavailable_in_surface","addressLocality":"unav… | {"missingFields":{"postalCode":"unavailable_in_surface","addressLocality":"unav… | {"missingFields":{"postalCode":"unavailable_in_surface","addressLocality":"unav… |
| `leadAbsences` | {"phones":{"reason":"not_verified","surface":"reply-flap","note":"reply options… | {"phones":{"reason":"not_verified","surface":"reply-flap","note":"reply options… | {"phones":{"reason":"not_verified","surface":"reply-flap","note":"reply options… |
| `address` | {"street":"21212 International Blvd","unit":null,"locality":"Seatac","region":"… | {"street":"21212 International Blvd","unit":null,"locality":"Seatac","region":"… | {"street":"10408 Southeast 174th Street","unit":null,"locality":"Renton","regio… |
| `geo` | {"lat":47.411145,"lng":-122.296976} | {"lat":47.411145,"lng":-122.296976} | {"lat":47.4648,"lng":-122.2075} |
| `org` | {"name":null,"id":null} | {"name":null,"id":null} | {"name":null,"id":null} |
| `web` | {"website":null,"socials":[]} | {"website":null,"socials":[]} | {"website":null,"socials":[]} |
| `leadSource` | detail | detail | detail |
| `leadReveal` | visible | visible | visible |
| `rowType` | listing | listing | listing |
| `id` | 8003281647 | 8002196250 | 7995744453 |
| `scrapedAt` | 2026-11-26T00:07:00.845Z | 2026-11-26T00:07:00.845Z | 2026-11-26T00:07:00.845Z |
| `contactAvailable` | true | true | true |
| `leadScore` | 25 | 25 | 25 |
| `addressCheck` | {"status":"ok","precision":"address","countryCode":"US","distanceKm":0.02,"refe… | {"status":"ok","precision":"address","countryCode":"US","distanceKm":0.02,"refe… | {"status":"ok","precision":"address","countryCode":"US","distanceKm":1.99,"refe… |

Repeated ads can appear; square footage and public contact details can be empty when the poster does not supply them.

## Use it from Claude and Gemini

Not on the OpenData MCP server yet; Claude and Gemini can run `lentic_clockss/craigslist-housing-scraper` through the [Apify MCP server](https://docs.apify.com/platform/integrations/mcp).

**Prompt to collect data**

```text
Use the OpenData MCP server to collect Craigslist Housing data. Request: Craigslist city sites, one per line: seattle; Housing category: Apartments for rent. Return up to 20 rows (one row per entity) as a table with these columns: source, sourceLayer, postingId, title, price, priceCurrency, priceText, category, searchCategory, categorySection. Tell me how many rows were delivered and what they cost before showing them.
```

**Prompt to analyse the CSV**

```text
I attached a CSV export of Craigslist Housing (71 columns, one row per entity). Filter for posts with square footage to compare rent per square foot. Compare prices for homes with the same bedroom count. Sort by posting date to see recent ads first. Use only the values in the file and point out empty columns instead of guessing. Note: Repeated ads can appear; square footage and public contact details can be empty when the poster does not supply them.
```

## n8n, Clay and Make

All three run `lentic_clockss/craigslist-housing-scraper` with your Apify token; cap spending with `maxTotalChargeUsd`.

**Apify API**

```bash
curl -X POST "https://api.apify.com/v2/acts/lentic_clockss~craigslist-housing-scraper/run-sync-get-dataset-items?maxTotalChargeUsd=1" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"locations": ["phoenix"], "category": "apa", "maxPrice": 2000, "maxResults": 3}'
```

**n8n**: Apify node ([integration docs](https://docs.apify.com/platform/integrations/n8n)) → *Run an Actor and get dataset* → Actor `lentic_clockss/craigslist-housing-scraper` → paste the example input. Or the [n8n-nodes-opendata-actors](https://github.com/kaneliu120/n8n-nodes-opendata-actors) community node with *Max Total Charge (USD)* (`maxTotalChargeUsd`, default $1).

**Clay**: *Run Apify Actor* ([Clay × Apify](https://www.clay.com/integrations/data-provider/apify)); replace the `{{…}}` placeholder with a column reference.

```json
{
  "actorId": "lentic_clockss/craigslist-housing-scraper",
  "input": {
    "locations": [
      "{{Craigslist area slugs}}"
    ],
    "category": "apa",
    "maxPrice": 2000,
    "maxResults": 3
  }
}
```

**Make**: Apify *Run an Actor* ([integration docs](https://docs.apify.com/platform/integrations/make)) with *Run synchronously* → *Get Dataset Items* (`defaultDatasetId`) → Google Sheets / CRM.

## Pricing, billing and limits

- One delivered row = one billable unit on every channel. A confirmed empty result, an input error, a source failure or a timeout creates no billable rows.
- OpenData Shop: first 1,000 rows $5.00 per 1,000, additional rows $3.00 per 1,000, $1.00 minimum. Missing rows are credited to your account balance automatically ([refund policy](https://shop.opendata.best/pages/refund)).

### How much does it cost to scrape Craigslist?

Pricing is pay per event, including platform usage. The start event costs `$0.005` per GB of allocated memory (minimum one start charge; `$0.005` at the default 256 MB).

| Apify plan | Start fee at 256 MB | Price per row | Price per 1,000 rows |
| --- | --- | --- | --- |
| Free | $0.005 | $0.0018 | $1.80 |
| Starter | $0.005 | $0.0018 | $1.80 |
| Scale | $0.005 | $0.00156 | $1.56 |
| Business | $0.005 | $0.00132 | $1.32 |
| Platinum | $0.005 | $0.0012 | $1.20 |
| Diamond | $0.005 | $0.00096 | $0.96 |

`maxResults` applies per area or start URL (default 70, max 2,000), while `maxTotalChargeUsd` bounds total run spend. Free-plan runs are capped at 200 rows per run across up to 10 runs. Empty results incur zero row charges. The Apify Free plan includes **$5.00** monthly credit (~2,777 rows at `$0.0018`).

### Limitations

- One order covers up to five lowercase Craigslist city sites or Craigslist search pages; links outside Craigslist make the order fail.
- Posts are user-generated, short-lived and often duplicated, so repeated ads can appear.
- You can request 1 to 100,000 rows, and details not supplied by the poster stay empty.

- Public listings only; private accounts and challenge-gated reply forms are not scraped.
- Area slugs match Craigslist's catalog (707 entries) without guaranteeing active inventory per category.
- Prices keep each listing's local currency (`priceCurrency`) without currency conversion.
- Sitemap mode discovers by posting date and ignores keyword, price, and housing attribute filters.
- Attribute and image arrays cap at 50 items; oversized descriptions are safely truncated below row size limits.

## FAQ

**What information is in the Craigslist housing file?**

Each row describes a housing post, with its location, price and post link. You can compare bedroom and bathroom counts and square footage if supplied. Photos and posting dates help you review ads. Public street addresses and map positions are kept. Phones and emails appear only if written in the public post and can be empty. The sample on this page shows the exact column names.

**How do I pick the Craigslist city site and housing category?**

Enter the Craigslist city site in lowercase, for example austin, seattle or newyork (up to five, one per line), and pick the housing category, such as Apartments for rent or Homes for sale. Optional: words that must appear in the post, and the order of results. A Craigslist search page can also be pasted instead of city sites. Then set the row maximum.

**Does Craigslist data include poster phone numbers or emails?**

Only contact details written in the public post text; phone numbers and emails can be empty. Craigslist relay emails are not bypassed; a phone number or email address the poster wrote into the post is kept, as are the street address and map position the post shows. Posts are user-generated, short-lived and often duplicated, so expect repeats and remove them before analysis. The file covers housing on the city subdomains you name. An order can ask for 1 to 100,000 rows.

**How can I check apartment rents on Craigslist New York?**

Order the newyork city site with the Apartments for rent category, then keep the rows where square footage is filled. Each row has price, bedrooms, bathrooms and square footage, so you can work out rent per square foot and compare by bedroom count. The posting date lets you keep only recent posts, and a second order for austin homes for sale gives a sale-side view.

**How long until my Craigslist housing file arrives?**

Most Craigslist orders arrive within 24–48 hours of payment and at the latest within 72 hours. Posts are read after you order, so the file holds the housing ads live on the city site then. If the site has fewer matching posts than the rows you paid for, the amount for the missing rows is credited to your account balance automatically. Download the CSV from your order page.

**Is it legal to scrape Craigslist?**

The Actor collects public listing pages. You remain responsible for complying with Craigslist terms and applicable privacy laws.

**Why did my run end as ABORTED?**

Timed-out runs finish SUCCEEDED with partial results and a continuation cursor rather than pausing. A status of ABORTED means the run was manually or externally aborted; use Abort gracefully to retain collected rows and emit nextCursor .

**How many results can I get?**

Up to maxResults per area or start URL (max 2,000), subject to live inventory, charge limits, and the 200-row Free-plan cap.

**Why are some fields empty?**

Posters frequently omit optional attributes, street lines, or public contact details. Check leadAbsences and quality.missingFields ( not_verified , gated , not_present , unavailable_in_surface ) to see whether a field was restricted or absent on the source record.

**Can I get phones and reply emails?**

Yes, when posted inline in listing text or exposed without a challenge on the reply endpoint. Protected reply channels report gated and never expose unverified guesses. Posting IDs are never misreported as phone numbers.

**Does `category: "all"` search the entire site?**

No. all expands housing categories only; use sss , jjj , ggg , bbb , ccc , eee , or rrr for other sections.

**Why do a run's `nextCursor` or empty reasons matter?**

Zero matching listings end with NO_MATCH , and unresolved area slugs return LOCATION_UNRESOLVED . Transient collection errors are never relabeled as valid empty results.

## Related real estate sources

- [99.co Singapore Property Listings | Prices, Area & Type](ninetynine-co-sg.md)
- [Apartments.com Rentals | US & Canada Apartments & Houses](apartments-com.md)
- [Bayut Listings | UAE, Saudi Arabia, Egypt & Gulf Property](bayut-com.md)
- [Booli Sweden Homes | List Prices, Sold Prices & Agencies](booli-se.md)
- [Daft.ie Irish Listings | Ireland Residential Sale & Rent](daft-ie.md)
- [Dot Property Listings | Price, Beds & Indoor Area](dotproperty-com.md)
- [FINN.no Norway Property Listings | Sale & Rent](finn-no.md)
- [Funda Netherlands Listings | Koop & Huur Home Prices](funda-nl.md)
- [Hepsiemlak Turkey Property Listings | Sale & Rent](hepsiemlak-com.md)
- [Idealista Listings | Spain, Italy & Portugal Real Estate](idealista-com.md)
- [Immobiliare.it Listings | Italy Real Estate & Energy Class](immobiliare-it.md)
- [ImmoScout24 & Fotocasa Listings | Prices, Rooms & Area](immobilienscout24-com.md)
- [Metrocuadrado Colombia Listings | Prices, Area & Estrato](metrocuadrado-com.md)
- [Naver Land Listings | South Korea Real Estate & Jeonse](naver-com.md)
- [OpenSooq Listings | 20 MENA Markets Real Estate Classifieds](opensooq-com.md)
- [Otodom Poland Property Listings | Sale & Rent](otodom-pl.md)
- [Properati Colombia Sale & Rent Listings | Prices & Area](properati-com-co.md)
- [Property Finder Listings | Gulf Real Estate & Agent Contacts](propertyfinder-ae.md)
- [PropertyGuru Listings | Singapore & Malaysia Real Estate](propertyguru-com.md)
- [realestate.com.au Listings | AU Sale, Rent & Sold Properties](ealestate-com-au.md)
- [Realtor.ca Canadian Listings | MLS Residential Sale & Rent](realtor-ca.md)
- [Realtor.com Agents | Directory Profiles & Office Phone](realtor-com-agents.md)
- [Realtor.com US Listings | Sale & Rent Prices, Beds & MLS](realtor-com.md)
- [Rightmove UK Listings | UK Residential Sale & Rent](rightmove-com.md)
- [SeLoger France Property Listings | Prices, Rooms & DPE](seloger-com.md)
- [SUUMO Japan Property Listings | Rent & Sale Homes](suumo-com.md)
- [Zillow US Home Listings | Prices, Comps & Zestimates](zillow-com.md)
- [Zonaprop Argentina Listings | Prices, Expensas & Area](zonaprop-com-ar.md)
- [Zoopla UK Property Listings | Sale, Rent & Sold Prices](zoopla-co-uk.md)
- [Zumper US Rental Listings | Rent Ranges, Beds & Phones](zumper-com.md)

_Generated 2026-11-30 from the live shop catalog, the Actor schemas and README, and the channel configs. Every link returned HTTP 200 when generated._
