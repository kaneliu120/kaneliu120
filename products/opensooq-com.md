# OpenSooq Listings | 20 MENA Markets Real Estate Classifieds

**OpenSooq 房源表｜中东北非20国房地产租售分类信息**

Real estate / 房产 · Source: opensooq.com · Full web page: [https://kaneliu120.github.io/datasets/opensooq-com/](https://kaneliu120.github.io/datasets/opensooq-com/)

A spreadsheet of public OpenSooq real estate classifieds from about 20 MENA country sites, collected for the country, city and sale or rent channel you name.

| | |
|---|---|
| Coverage | OpenSooq property sale and rental listings across 20 MENA country markets with prices, locations and seller metadata, one row per entity. |
| Collection modes | Property search, Search or listing URLs |
| Markets (21) | United Arab Emirates (AE), Bahrain (BH), Algeria (DZ), Egypt (EG), Iraq (IQ), Jordan (JO), Kuwait (KW), Lebanon (LB), Libya (LY), Morocco (MA), Mauritania (MR), Oman (OM), Palestine (PS), Qatar (QA), Saudi Arabia (SA), Sudan (SD), Syria (SY), Tunisia (TN), Turkey (TR), Yemen (YE), All 20 markets |
| Row contract | 1 row = 1 entity. Each row is one public OpenSooq real estate ad, with prices and home details to compare. |
| Output fields | 78 documented; free sample has 67 columns, collected 2026-11-27 |
| Order size | 1–100,000 rows per shop order (default 200) |

## Where to get it

| Channel | Link |
|---|---|
| OpenData Shop | [Order as CSV or Excel (English product page)](https://shop.opendata.best/products/opensooq-listings) |
| OpenData Shop | [中文商品页](https://shop.opendata.best/products/opensooq-listings?lang=zh) |
| Free sample | [Online sample preview](https://shop.opendata.best/samples/opensooq-listings) |
| Free sample | [Download the sample CSV (no login)](https://shop.opendata.best/samples/opensooq-listings.csv) |
| Claude | [Connect Claude to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-claude) |
| Gemini | [Connect Gemini CLI to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-gemini) |
| MCP gateway | [OpenAPI description of this source's MCP tool](https://ai.opendata.best/s/opensooq-com/openapi.json) |
| Apify Store | [Apify Actor opensooq-real-estate-scraper](https://apify.com/lentic_clockss/opensooq-real-estate-scraper) |
| x402 (USDC on Base) | [OpenAPI description, pay per row without an account](https://x402.opendata.best/s/opensooq-com/openapi.json) |
| RapidAPI | [RapidAPI listing (Global Real Estate Data team)](https://rapidapi.com/opendata-best-global-real-estate-data/api/opensooq-mena-real-estate-listings) |
| APIHub.io gateway | [OpenAPI 3.0 description of the APIHub.io gateway](https://ah-opensooq-com.opendata.best/s/opensooq-com/openapi.json) |
| n8n | [n8n-nodes-opendata-actors (OpenData Catalog node, source opensooq-com)](https://www.npmjs.com/package/n8n-nodes-opendata-actors) |
| Wiki | [Encyclopedia article for this Actor / Worker](https://kaneliu120.github.io/wiki/actors/opensooq-com/) |
| Wiki | [Directory of all public Apify Actors and Workers](https://kaneliu120.github.io/wiki/apify-actors/) |
| Hugging Face | [Sample CSV on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/samples/opensooq-listings.csv) |
| Hugging Face | [Product documentation on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/products/opensooq-com.md) |
| Web page | [https://kaneliu120.github.io/datasets/opensooq-com/](https://kaneliu120.github.io/datasets/opensooq-com/) |

MCP endpoint for this source: `https://ai.opendata.best/s/opensooq-com/mcp` · all sources: `https://ai.opendata.best/mcp` (MCP clients only).

x402 pay-per-call endpoint: `https://x402.opendata.best/s/opensooq-com/v1/search` (402 quote, USDC on Base).

## Overview

You get a file with one row per real estate ad, read from public OpenSooq listings in your chosen country.

You can read titles and descriptions, compare cities and neighborhoods, and see photos and listing links. You can compare prices, home size and furnishings; rental periods appear if published and can be empty for sales. You get public advertiser names, account numbers and ratings, with only the partly hidden phone prefix published by OpenSooq.

Coverage spans the 20 MENA country sites in Country site, with available property details varying by country.

### What the file contains

- **Properties and places.** You can read titles and descriptions, compare cities and neighborhoods, and see photos and listing links.
- **Prices and home details.** You can compare prices, home size and furnishings; rental periods appear if published and can be empty for sales.
- **Advertisers and feedback.** You get public advertiser names, account numbers and ratings, with only the partly hidden phone prefix published by OpenSooq.

### What does OpenSooq Scraper do?

OpenSooq Scraper collects property listings from OpenSooq country sites. Each row represents one listing, whether it is a home for sale, a rental, land or commercial property. Multiple countries and property categories can be included in one run.

- **Property search:** choose `market`, `markets` or `location`, with `channel` set to `BUY` or `RENT`.
- **Supplied URLs:** use `startUrls` for property search pages or individual listing pages.
- **Detail collection:** `scrapeDetails` defaults to `true`, adding available descriptions, attributes and advertiser information to the same row, not a separately billed row.
- **Listing status:** `postStatus` selects `active` or `sold` listings. Sold searches cannot be combined with `location`.

Configured markets are United Arab Emirates (`AE`), Bahrain (`BH`), Algeria (`DZ`), Egypt (`EG`), Iraq (`IQ`), Jordan (`JO`), Kuwait (`KW`), Lebanon (`LB`), Libya (`LY`), Morocco (`MA`), Mauritania (`MR`), Oman (`OM`), Palestine (`PS`), Qatar (`QA`), Saudi Arabia (`SA`), Sudan (`SD`), Syria (`SY`), Tunisia (`TN`), Turkey (`TR`) and Yemen (`YE`). Availability and field coverage vary by market; this list is not a guarantee that every search returns rows.

### What data can you extract from OpenSooq?

#### Listing rows

| Field | Description | Example |
| --- | --- | --- |
| `listingId` | OpenSooq listing identifier | `100000001` |
| `rowType` | Kind of row | `listing` |
| `url` | Listing page | `https://jo.opensooq.com/en/search/100000001` |
| `title` | Advertised property title | `Apartment for sale in Amman` |
| `market` | Country code | `JO` |
| `channel` | Sale or rent | `BUY` |
| `price` | Displayed price | `85,000 JOD` |
| `priceAmount` | Numeric price | `85000` |
| `currency` | Price currency | `JOD` |
| `numBedrooms` | Bedroom count or label | `3` |
| `numBathrooms` | Bathroom count or label | `2` |
| `size` | Property area | `150` |
| `sizeUnit` | Area unit | `m2` |
| `category` | Listing's own property category | `apartment` |
| `requestedPropertyType` | Category requested in the input | `apartment` |
| `city` | City name | `Amman` |
| `neighborhood` | Area within the city, if shown | `null` |
| `address` | Area-level location object | `{"locality":"Amman","country":"Jordan"}` |
| `geo` | Coordinates when available | `{"lat":null,"lng":null}` |
| `furnished` | Furnishing label | `Unfurnished` |
| `rentalPeriod` | Rental interval when shown | `Monthly` |
| `description` | Listing description | `Three-bedroom apartment` |
| `images` | Photo URLs | `[]` |
| `phones` | Visible masked phone snippets | `[{"value":"+1 555 01XX","type":"mobile","partial":true}]` |
| `person` | Individual advertiser information | `{"name":"Jane Doe","role":"owner"}` |
| `org` | Property agency or shop information | `{"name":null}` |
| `leadAbsences` | Reasons contact information is missing | `{"emails":"not_on_site"}` |
| `listingStatus` | Source listing status | `null` |
| `postedAt` | Publication timestamp, when available | `null` |
| `scrapedAt` | Collection timestamp | `2026-10-24T00:00:00+00:00` |

Rows can also include `floor`, `attributes`, `ownerName`, `ownerListings` and `imageCount`. Do not confuse `requestedPropertyType` with the listing's own category. Some values are absent on search pages and require `scrapeDetails: true`.

`leadAbsences` records source reason labels when a contact field is not offered by the site, restricted behind contact access, or unverified. `leadReveal: "click"` describes the site's contact control; it does not mean the Actor retrieved a full phone number.

### How to scrape OpenSooq

1. Open OpenSooq Scraper in Apify Console.
2. Fill a target field, such as `market: "JO"`.
3. Set `maxItems` to `3` for a small first run. If `maxResults` is also filled, clear it or use the same value because it takes precedence.
4. Click **Start** and wait for completion.
5. Open the dataset and download rows, or read them through the API.

An empty input starts an example search for apartments for sale in Amman, Jordan, limited to 3 rows. Normal event prices apply. Filling any target field selects the single search mode automatically.

#### Property search

Choose a country and `BUY` or `RENT`. Use a city slug such as `amman` in `location`; leave it empty for a national search. With only `location` filled, the country is Jordan. A nonempty `markets` list overrides `market`.

Use `propertyType` for one category or `propertyTypes` for several. Categories include apartments, villas, land, offices, shops and warehouses. `hotel-apartment` and `shared-rooms` are rent-only. `all` selects the broad property category; `expandAllCategories: true` expands its categories. Selected categories share each market's row allowance.

#### Search or listing URLs

Put OpenSooq URLs into `startUrls`. These take precedence over generated country and category searches. A search URL returns matching listings; an individual listing URL requests that property. Other page types, such as advertiser profiles, are not supported inputs.

### What you can do with it

- Compare available prices for properties with similar size and bedroom counts.
- Filter by city and neighborhood to compare nearby properties.
- Compare advertiser ratings alongside the number of ratings.

### Why use this OpenSooq scraper?

- **Pay for delivered rows.** Row charges apply to listings written to your dataset, not pages attempted.
- **Keep delivered results.** A run that reaches its timeout delivers the rows collected so far and gives you a cursor to continue.
- **Understand failures.** Invalid input identifies the field; failed collection writes an `ERROR_SUMMARY`.
- **Avoid invented details.** Missing contact values stay empty, and masked phones remain marked partial.
- **Compare several inputs.** Combine countries or URLs, retaining the market and source URL on each row.
- **No proxy configuration.** You do not need to set up proxies.

## 中文说明

每条是 OpenSooq 的一则公开房产广告，可比较价格和房屋详情。选择“国家站”和“出售或出租”，还可选择“房产类型”并填写“城市”，例如 amman。

你会得到一份文件，每条是一则房产广告，来自所选国家的 OpenSooq 公开房源。

你可以阅读标题和介绍，比较城市与街区，查看照片和房源链接；比较价格、房屋大小及家具情况。租期在公布时出现，出售房源中可能留空。文件包含发布者的公开姓名、账户编号和评分，电话仅提供 OpenSooq 公布的部分隐藏号码前缀。

覆盖“国家站”中的 20 个中东和北非国家站，可获取的房产详情因国家而异。

- **房产与地点**：你可以阅读标题和介绍，比较城市及街区，并查看照片和房源链接。
- **价格与房屋详情**：可比较价格、房屋大小和家具情况；租期仅在公布时出现，出售房源中可能留空。
- **发布者与评价**：包含发布者公开姓名、账户编号和评分，电话仅提供 OpenSooq 公布的部分隐藏号码前缀。

**用法**

- 比较面积和卧室数相近房产的已提供价格。
- 按城市和街区筛选，比较附近房产。
- 结合评分人数比较发布者评分。

**限制**

- 每单覆盖 20 个中东和北非国家站中的一个；详情因国家而异，城市无法匹配时不会返回记录。
- 表单不提供卧室数、家具情况和租期筛选，请在文件中筛选。
- 不含车辆、职位、普通商品、WhatsApp 或站内聊天，以及需登录查看的完整电话，也不会代你交易。
- 可订购 1 到 100,000 条，预设为 200、1,000 和 5,000 条；匹配广告较少时收到的条数也较少。

## Input parameters

All 21 parameters of the Apify Actor `lentic_clockss/opensooq-real-estate-scraper` (from its input schema).

| Parameter | Title | Type | Default / allowed | What it does |
|---|---|---|---|---|
| `startUrls` | Start URLs | array | — | OpenSooq property search or individual listing URLs. Each URL has its own maxItems allowance and takes precedence over generated market and category searches. |
| `market` | Market | string | one of `AE`, `BH`, `DZ`, `EG`, `IQ`, `JO`, `KW`, `LB`, `LY`, `MA`, `MR`, `OM`, `PS`, `QA`, `SA`, `SD`, `SY`, `TN`, `TR`, `YE`, `all` | Country to search, or all for all 20 configured markets. A nonempty markets list takes precedence. |
| `markets` | Markets | array | — | Countries to search instead of market. Each country has its own maxItems allowance, shared by its selected property categories. |
| `channel` | Channel | string | default `"BUY"`; one of `BUY`, `RENT` | Choose BUY for properties for sale or RENT for rental listings. |
| `propertyType` | Property type | string | default `"apartment"`; one of `all`, `residential`, `apartment`, `villa`, `townhouse`, `whole-building`, `farm-chalet`, `foreign-property`, `hotel-apartment`, `shared-rooms`, `commercial`, `office`, `shop`, `complex`, `showroom`, `restaurant-cafe`, `warehouse`, `supermarket`, `clinic`, `commercial-villa`, `full-floor`, `hotel`, `factory`, `staff-housing`, `land` | Choose one property category, or all for the broad sale or rent category. hotel-apartment and shared-rooms are available only with RENT. |
| `propertyTypes` | Property types | array | default `[]` | Choose several property categories instead of propertyType. They share each market's maxItems allowance. |
| `expandAllCategories` | Expand all categories | boolean | default `false` | When propertyType is all and propertyTypes is empty, search its supported categories separately. The categories still share each market's row allowance. |
| `location` | Location slug | string | — | City slug such as amman or dubai; leave empty for a national search. Do not combine location with postStatus sold. |
| `locale` | Locale | string | default `""`; one of ``, `en`, `ar` | Choose English or Arabic for listing pages, or leave empty for the market default, English. |
| `postStatus` | Listing status | string | default `"active"`; one of `active`, `sold` | Choose active for current listings or sold for archived listings. Sold searches cannot be combined with location. |
| `maxItems` | Max listings per input | integer | default `70`; 1–2000 | Maximum listing rows per start URL or market; default 70, with larger requests collected in parts of 70 and categories sharing each market's allowance. The run stops at your maximum total charge; Free-plan users are limited to 200 rows per run and 10 runs of this Actor. |
| `maxPages` | Max search pages | integer | default `1`; 1–100 | Maximum search pages to read for each search URL. The run may stop sooner when the row allowance is reached. |
| `maxSearchUrls` | Max search URLs | integer | default `60`; 1–500 | Maximum number of searches generated from selected markets and property categories. Searches beyond this limit are not included. |
| `scrapeDetails` | Scrape detail pages | boolean | default `true` | Add available descriptions, attributes and advertiser information from listing detail pages. These fields remain in the same listing row. |
| `failOnPartial` | Fail on partial collection | boolean | default `false` | Request failure when collection is flagged incomplete, rather than accepting a partial result. Leave false to allow available rows to be returned. |
| `requestDelayMillis` | Delay between requests (ms) | integer | default `800`; 0–15000 | Pause between requests, in milliseconds. The Actor may wait longer when needed. |
| `maxConcurrency` | Request concurrency | integer | default `2`; 1–8 | Maximum number of listing detail pages requested at the same time. |
| `unlockerApiKey` | Developer test key | string | — | Leave empty. Used only by the developer for testing. |
| `workerBaseUrl` | Developer test URL | string | — | Leave empty. Used only by the developer for testing. |
| `maxResults` | Max results per input | integer | default `70`; 1–2000 | Alternative to maxItems; this value takes precedence when both are set. Each start URL or market receives this row allowance (default 70). |
| `cursor` | Continue from cursor | string | — | Continue a run that stopped at its time limit or was aborted gracefully: paste RUN_SUMMARY.nextCursor from that run and keep the rest of the input the same. A cursor works once and is valid for 6 hours. Usually leave empty. |

### Example input

**Example input**

```json
{
  "market": "JO",
  "location": "amman",
  "channel": "BUY",
  "propertyType": "apartment",
  "maxItems": 3
}
```

**Example input**

```json
{
  "markets": [
    "JO",
    "AE"
  ],
  "channel": "RENT",
  "propertyType": "apartment",
  "maxItems": 2
}
```

**Example input**

```json
{
  "startUrls": [
    {
      "url": "https://jo.opensooq.com/en/property/apartments-for-sale"
    }
  ],
  "maxItems": 3
}
```

## Output fields

| Field | Type | Title | Description |
|---|---|---|---|
| `id` | string \| number |  |  |
| `listingId` | string \| null |  |  |
| `rowType` | string \| null |  |  |
| `entityId` | string \| null |  |  |
| `url` | string |  |  |
| `source` | string |  |  |
| `sourceLayer` | string |  |  |
| `market` | string |  |  |
| `category` | string \| null |  |  |
| `categoryKey` | string \| null |  |  |
| `categorySlug` | string \| null |  |  |
| `siteCategory` | string \| null |  |  |
| `subCategory` | string \| null |  |  |
| `catReportingName` | string \| null |  |  |
| `requestedPropertyType` | string \| null |  | Property category requested in the input that produced this row. For the listing's own category, use category, categoryKey or categorySlug. |
| `channel` | string |  |  |
| `title` | string \| null |  |  |
| `description` | string \| null |  |  |
| `price` | string \| null |  |  |
| `priceAmount` | number \| null |  |  |
| `currency` | string \| null |  |  |
| `numBedrooms` | string \| number \| null |  |  |
| `numBathrooms` | string \| number \| null |  |  |
| `propertyType` | string \| null |  |  |
| `size` | number \| null |  |  |
| `sizeUnit` | string \| null |  |  |
| `address` | object \| null |  |  |
| `phones` | array \| null |  |  |
| `emails` | array \| null |  |  |
| `geo` | object \| null |  |  |
| `person` | object \| null |  |  |
| `org` | object \| null |  |  |
| `web` | object \| null |  |  |
| `leadSource` | string \| null |  |  |
| `leadReveal` | string \| null |  |  |
| `leadAbsences` | object \| null |  |  |
| `ownerName` | string \| null |  |  |
| `ownerId` | string \| null |  |  |
| `ownerListings` | number \| null |  |  |
| `ownerMemberSince` | string \| null |  |  |
| `ownerRatingAvg` | number \| null |  |  |
| `ownerRatingCount` | number \| null |  |  |
| `ownerIsShop` | boolean \| null |  |  |
| `chatType` | string \| null |  |  |
| `city` | string \| null |  |  |
| `cityEnName` | string \| null |  |  |
| `neighborhood` | string \| null |  |  |
| `latitude` | number \| null |  |  |
| `longitude` | number \| null |  |  |
| `furnished` | string \| null |  |  |
| `floor` | string \| null |  |  |
| `rentalPeriod` | string \| null |  |  |
| `listerType` | string \| null |  |  |
| `phoneMasked` | string \| null |  |  |
| `phoneRevealKey` | string \| null |  |  |
| `postedAt` | string \| null |  |  |
| `expiredAt` | string \| null |  |  |
| `verified` | boolean \| null |  |  |
| `verificationLevel` | number \| null |  |  |
| `listingStatus` | string \| null |  |  |
| `isActive` | boolean \| null |  |  |
| `postStatus` | string \| null |  |  |
| `postBadges` | array \| null |  |  |
| `attributes` | object \| null |  |  |
| `images` | array \| null |  |  |
| `imageCount` | number \| null |  |  |
| `media` | array \| null |  |  |
| `hasPhone` | boolean \| null |  |  |
| `hasVideo` | boolean \| null |  |  |
| `has360` | boolean \| null |  |  |
| `hasYoutube` | boolean \| null |  |  |
| `hasReels` | boolean \| null |  |  |
| `memberBadges` | array \| null |  |  |
| `memberAvatar` | string \| null |  |  |
| `contactAddons` | object \| null |  |  |
| `searchUrl` | string \| null |  |  |
| `addressCheck` | object \| null |  |  |
| `scrapedAt` | string |  |  |

## Sample preview

All 3 rows of the free sample, one column per line; personal contact columns removed and emails masked. [Full sample CSV](https://shop.opendata.best/samples/opensooq-listings.csv)

| Column | Row 1 | Row 2 | Row 3 |
|---|---|---|---|
| `id` | 290663206 | 290663184 | 289340198 |
| `listingId` | 290663206 | 290663184 | 289340198 |
| `rowType` | listing | listing | listing |
| `entityId` | JO:290663206 | JO:290663184 | JO:289340198 |
| `url` | https://jo.opensooq.com/en/search/290663206 | https://jo.opensooq.com/en/search/290663184 | https://jo.opensooq.com/en/search/289340198 |
| `source` | opensooq | opensooq | opensooq |
| `sourceLayer` | v11+listing_view | v11+listing_view | v11+listing_view |
| `market` | JO | JO | JO |
| `channel` | BUY | BUY | BUY |
| `title` | شقة ارضية مدخل مستقل للبيع | شقة مفروشة فاخرة بطابق مرتفع بمساحة 72 م. طابق 11 للبيع في برج داماك العبدلي لل… | شقة فخمة جدا معفشة 213 متر في St Regis |
| `price` | 65,000 JOD | 135,000 JOD |  |
| `priceAmount` | 65000 | 135000 |  |
| `currency` | JOD | JOD | JOD |
| `numBedrooms` | 3 | 1 | 2 |
| `numBathrooms` | 3 | 1 | 2 |
| `propertyType` | Apartments for Sale | Apartments for Sale | Apartments for Sale |
| `siteCategory` | Property For Sale | Property For Sale | Property For Sale |
| `subCategory` | Apartments for Sale | Apartments for Sale | Apartments for Sale |
| `catReportingName` | RealEstateForSale | RealEstateForSale | RealEstateForSale |
| `category` | apartment | apartment | apartment |
| `categoryKey` | apartment | apartment | apartment |
| `categorySlug` | apartments-for-sale | apartments-for-sale | apartments-for-sale |
| `size` | 150 | 72 | 213 |
| `sizeUnit` | m2 | m2 | m2 |
| `city` | Irbid | Amman | Amman |
| `neighborhood` | Hay Al Worood | Abdali | 5th Circle |
| `cityEnName` | Irbid | Amman | Amman |
| `postedAt` | 2026-11-27T00:27:24+00:00 | 2026-11-27T00:25:00+00:00 | 2026-11-26T23:29:07+00:00 |
| `verified` | false | false | false |
| `verificationLevel` | 0 | 0 | 0 |
| `listingStatus` | reposted | reposted | featured_turbo |
| `postBadges` | ["add_on_chat"] | ["add_on_chat"] | ["add_on_whatsapp","add_on_chat"] |
| `furnished` | Furnished | Furnished | Furnished |
| `rentalPeriod` |  |  |  |
| `floor` | Ground Floor | More than 10 floors | More than 10 floors |
| `attributes` | {"Bedrooms":"3","Bathrooms":"3","Furnished?":"Furnished","Area":"150 meter squa… | {"Bedrooms":"1","Bathrooms":"1","Furnished?":"Furnished","Area":"72 meter squar… | {"Bedrooms":"2","Bathrooms":"2","Furnished?":"Furnished","Area":"213 meter squa… |
| `images` | ["https://opensooqui2.os-cdn.com/previews/600x800/07/b0/07b0de8eb4fee077748790c… | ["https://opensooqui2.os-cdn.com/previews/600x800/60/cf/60cf3082c1f82de4d1ce22f… | ["https://opensooqui2.os-cdn.com/previews/600x800/50/ac/50ac608be9fdac6f4f6935c… |
| `imageCount` | 3 | 15 | 30 |
| `hasPhone` | true | true | true |
| `hasVideo` | false | false | false |
| `has360` | false | false | false |
| `hasYoutube` | false | false | false |
| `hasReels` | false | false | false |
| `memberBadges` | [] | [] | [] |
| `memberAvatar` | (hidden in sample) |  | (hidden in sample) |
| `contactAddons` | {"sms":{"enabled":false,"phone_number":"(hidden in sample)","message":"(hidden … | {"sms":{"enabled":false,"phone_number":"(hidden in sample)","message":"(hidden … | {"sms":{"enabled":false,"phone_number":"(hidden in sample)","message":"(hidden … |
| `ownerRatingAvg` | 5 | 5 | 4.07 |
| `ownerRatingCount` | 1 | 1 | 42 |
| `searchUrl` | api://jo.opensooq.com/v11/[7715]?page=0 | api://jo.opensooq.com/v11/[7715]?page=0 | api://jo.opensooq.com/v11/[7715]?page=0 |
| `scrapedAt` | 2026-11-27T01:13:35.807024+00:00 | 2026-11-27T01:13:35.807203+00:00 | 2026-11-27T01:13:35.807370+00:00 |
| `address` | {"street":null,"unit":null,"locality":"Hay Al Worood","region":"Irbid","postalC… | {"street":null,"unit":null,"locality":"Abdali","region":"Amman","postalCode":nu… | {"street":null,"unit":null,"locality":"5th Circle","region":"Amman","postalCode… |
| `geo` | {"lat":null,"lng":null} | {"lat":null,"lng":null} | {"lat":null,"lng":null} |
| `org` | {"name":null} | {"name":null} | {"name":null} |
| `web` | {"website":null,"socials":[]} | {"website":null,"socials":[]} | {"website":null,"socials":[]} |
| `leadSource` | search | search | search |
| `leadReveal` | click | click | click |
| `leadAbsences` | {"phones":"gated (full number is login-gated; only the masked prefix is visible… | {"phones":"gated (full number is login-gated; only the masked prefix is visible… | {"phones":"gated (full number is login-gated; only the masked prefix is visible… |
| `requestedPropertyType` | apartment | apartment | apartment |
| `description` | شقة للبيع طابق ارضي مدخل مستقل ومدخل من البناية بمساحة 150م ، واجهات شمالي غربي… | شقة فاخرة للبيع في برج داماك الطابق11** فرصة مميزة لامتلاك شقة راقية في برج دام… | شقة فخمة جدا معفشة عفش فخم جدا و جديدة و لم تسكن في الطابق 11 في St Regis سانت … |
| `latitude` | 32.539769 | 31.962933 | 31.960205 |
| `longitude` | 35.87632 | 35.912212 | 35.878265 |
| `isActive` | true | true | true |
| `media` | [{"id":1647307768,"uri":"https://opensooqui2.os-cdn.com/07/b0/07b0de8eb4fee0777… | [{"id":1647307632,"uri":"https://opensooqui2.os-cdn.com/60/cf/60cf3082c1f82de4d… | [{"id":1638709878,"uri":"https://opensooqui2.os-cdn.com/50/ac/50ac608be9fdac6f4… |
| `ownerMemberSince` | 10-01-2017 | 02-03-2015 | 08-11-2013 |
| `ownerIsShop` | false | false | false |
| `addressCheck` | {"status":"ok","precision":"city","countryCode":"JO","reference":{"city":"Irbid… | {"status":"ok","precision":"district","countryCode":"JO","reference":{"city":"A… | {"status":"ok","precision":"district","countryCode":"JO","reference":{"city":"A… |
| `quality` |  |  | {"missingFields":{"price":"not_present","priceAmount":"not_present"},"evidence"… |

Full phone numbers are not collected; the sample hides advertiser details and phone prefixes, and rental periods are empty for sales.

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
Use the OpenData MCP server to collect OpenSooq Listings data. Request: Country site: Jordan; For sale or for rent: For sale; Property type: Apartment. Return up to 20 rows (one row per entity) as a table with these columns: id, listingId, entityId, url, source, sourceLayer, market, channel, title, price. Tell me how many rows were delivered and what they cost before showing them.
```

**Prompt to analyse the CSV**

```text
I attached a CSV export of OpenSooq Listings (67 columns, one row per entity). Compare available prices for properties with similar size and bedroom counts. Filter by city and neighborhood to compare nearby properties. Compare advertiser ratings alongside the number of ratings. Use only the values in the file and point out empty columns instead of guessing. Note: Full phone numbers are not collected; the sample hides advertiser details and phone prefixes, and rental periods are empty for sales.
```

## n8n, Clay and Make

All three run `lentic_clockss/opensooq-real-estate-scraper` with your Apify token; cap spending with `maxTotalChargeUsd`.

**Apify API**

```bash
curl -X POST "https://api.apify.com/v2/acts/lentic_clockss~opensooq-real-estate-scraper/run-sync-get-dataset-items?maxTotalChargeUsd=1" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"market": "JO", "location": "amman", "channel": "BUY", "propertyType": "apartment", "maxItems": 3}'
```

**n8n**: Apify node ([integration docs](https://docs.apify.com/platform/integrations/n8n)) → *Run an Actor and get dataset* → Actor `lentic_clockss/opensooq-real-estate-scraper` → paste the example input. Or the [n8n-nodes-opendata-actors](https://github.com/kaneliu120/n8n-nodes-opendata-actors) community node with *Max Total Charge (USD)* (`maxTotalChargeUsd`, default $1).

**Clay**: *Run Apify Actor* ([Clay × Apify](https://www.clay.com/integrations/data-provider/apify)); replace the `{{…}}` placeholder with a column reference.

```json
{
  "actorId": "lentic_clockss/opensooq-real-estate-scraper",
  "input": {
    "market": "JO",
    "location": "amman",
    "channel": "BUY",
    "propertyType": "apartment",
    "maxItems": 3,
    "startUrls": [
      "{{Start URLs}}"
    ],
    "maxResults": 10
  }
}
```

**Make**: Apify *Run an Actor* ([integration docs](https://docs.apify.com/platform/integrations/make)) with *Run synchronously* → *Get Dataset Items* (`defaultDatasetId`) → Google Sheets / CRM.

## Pricing, billing and limits

- One delivered row = one billable unit on every channel. A confirmed empty result, an input error, a source failure or a timeout creates no billable rows.
- OpenData Shop: first 1,000 rows $5.00 per 1,000, additional rows $3.00 per 1,000, $1.00 minimum. Missing rows are credited to your account balance automatically ([refund policy](https://shop.opendata.best/pages/refund)).
- MCP gateway: $0.005 per delivered row (prepaid OpenData balance).
- x402: $0.003 per delivered row in USDC on Base.

### How much does it cost to scrape OpenSooq?

The Actor uses pay-per-event pricing. The start event costs $0.005 per allocated GB, with at least one event. At the default 512 MB memory, the start charge is $0.005.

| Apify plan | Start charge at 512 MB | Price per row | Price per 1,000 rows |
| --- | --- | --- | --- |
| Free | $0.005 | $0.003 | $3.00 |
| Starter | $0.005 | $0.003 | $3.00 |
| Scale | $0.005 | $0.0026 | $2.60 |
| Business | $0.005 | $0.0022 | $2.20 |
| Platinum | $0.005 | $0.0020 | $2.00 |
| Diamond | $0.005 | $0.0016 | $1.60 |

Platform usage is included in these prices.

- `maxItems` applies to each URL or market, defaults to 70, and accepts up to 2,000. Larger requests are collected in parts of 70; categories share their market's allowance.
- Free Apify plan users are limited to 200 rows per run and 10 runs of this Actor. These are limits set by the Actor developer.
- The whole run stops at your **Maximum cost per run** (`maxTotalChargeUsd` in the API). Page limits, available listings and collection errors can reduce the delivered count.
- The Apify Free plan includes **$5.00** in monthly usage credit (about **1,666 rows** at `$0.003` per row across Free-plan runs capped at 200 rows per run).

Example: two markets returning 3 rows each produce 6 billed rows. On the Free plan, at 512 MB, the charge is $0.005 + 6 × $0.003 = **$0.023**. Detail fields stay in their listing row and do not add another row charge.

### Limitations

- Each order covers one of the 20 MENA country sites; available details vary by country, and an unmatched city returns no rows.
- Bedroom count, furnishings and rental period are not form filters; filter them in the file.
- Vehicles, jobs, general merchandise, WhatsApp or in-app chats, full phones requiring sign-in and transactions on your behalf are excluded.
- You can request 1 to 100,000 rows, with 200, 1,000 and 5,000 as presets; fewer arrive if fewer ads match.

- Supported inputs are property searches and listing URLs, not seller profiles, chats or unrelated OpenSooq categories.
- `postStatus: "sold"` cannot be combined with `location`. It is not a guarantee of a complete historical archive.
- Addresses are area-level; street, unit and postal-code values are not supplied. Coordinates may be missing.
- Advertiser classification as an individual or agency is an estimate, not verified business identity.
- Websites, social links and complete phone numbers are not supplied. Detail collection does not remove those limits.
- A configured country or category may have no matching or accessible listings. A genuine empty search can succeed with zero rows.
- A plain (not graceful) abort stops the run immediately and delivers nothing.

## FAQ

**What information is in the OpenSooq real estate file?**

Each row describes a property, with its type, city, neighborhood, photos and link. You can compare prices and currencies, room counts, size and furnishings. Rental periods can be daily, monthly or annual if published and can be empty for sales. Advertiser names, account numbers and partly hidden phone prefixes can appear. Details vary by country; chats and full phone numbers are not collected. The sample on this page shows the exact column names.

**How do I pick the country and city for an OpenSooq order?**

Pick the Country site, for example Jordan, Kuwait, Saudi Arabia, United Arab Emirates, Iraq or Egypt, then For sale or For rent, and if you like a Property type and a City such as amman, written as in an OpenSooq search address. Bedrooms, furnished status and rental period are columns in the file, so you can filter them after download.

**Does the OpenSooq file include cars, jobs or general classifieds?**

No. It covers only real estate classifieds across about 20 OpenSooq country domains in the MENA region; vehicles, jobs and general merchandise are excluded. Category detail can differ by country. You can order any whole number of rows from 1 to 100,000, with 200, 1,000 and 5,000 as presets, and receive fewer if fewer ads match.

**Can I get Kuwait rental apartments with prices from OpenSooq?**

Yes. Order Kuwait as the Country site with For rent, add a City if you want one, and set the number of rows. Each row shows price, rental period, bedroom count, size and furnishings, so you can compare rents for similar apartments in one sheet. Homes for sale in Amman, Jordan are ordered the same way with For sale.

**How quickly is an OpenSooq listings order delivered?**

OpenSooq ads for your country and city are collected after payment. Most orders arrive within 24–48 hours of paying and all within 72 hours, as a CSV you download from the order page. If the country site has fewer matching ads than the rows you paid for, the amount for the missing rows is credited to your account balance; a guest order keeps the credit until you sign in.

**Is it legal to scrape OpenSooq?**

The Actor collects publicly visible listing information. You are responsible for complying with OpenSooq's terms and applicable data protection law. Public personal data still needs a lawful basis for collection and use; seek legal advice if unsure.

**Why did my run end as ABORTED?**

Runs no longer pause as ABORTED when the timeout is too short; they end SUCCEEDED with partial results, as described above. ABORTED means the run was aborted. Use Abort gracefully to keep the rows collected so far and get a cursor.

**How many results can I get?**

Up to maxItems per URL or market, subject to available listings, maxPages , maxSearchUrls and your spending limit. The default is 70. Free-plan runs stop at 200 rows in total.

**Why are some fields empty?**

Listings do not all show the same attributes. Detail collection can add fields missing from search results, but it cannot supply information absent from the listing or reveal restricted contact details.

**Can I scrape Jordan apartments for sale?**

Yes. Use market: "JO" , channel: "BUY" and propertyType: "apartment" . Add location: "amman" for Amman, or leave it empty for national results.

**Can I search UAE, Egypt or Saudi Arabia together?**

Use markets: ["AE", "EG", "SA"] . Leave location empty unless the same location input is appropriate for every selected country. Each market receives its own row allowance.

**Can I get full phone numbers and email addresses?**

No full-phone reveal is provided. The Actor records visible masked snippets as phones with partial: true . Email lists are empty; advertiser names may be available in person or org .

## Related real estate sources

- [99.co Singapore Property Listings | Prices, Area & Type](ninetynine-co-sg.md)
- [Apartments.com Rentals | US & Canada Apartments & Houses](apartments-com.md)
- [Bayut Listings | UAE, Saudi Arabia, Egypt & Gulf Property](bayut-com.md)
- [Booli Sweden Homes | List Prices, Sold Prices & Agencies](booli-se.md)
- [Craigslist Housing | City Site Rentals & For-Sale Posts](craigslist-com.md)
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
