# Bayut Listings | UAE, Saudi Arabia, Egypt & Gulf Property

**Bayut 房源表｜阿联酋沙特埃及海湾多国租售**

Real estate / 房产 · Source: bayut.com · Full web page: [https://kaneliu120.github.io/datasets/bayut-com/](https://kaneliu120.github.io/datasets/bayut-com/)

Public Bayut property listings for the city or community you name, for sale or for rent, delivered as a CSV file with local prices, rooms, size and address.

| | |
|---|---|
| Coverage | Bayut property listings across UAE, Saudi Arabia, Egypt, Bahrain and Qatar with prices, coordinates and agency data, one row per entity. |
| Collection modes | Search by market and location, Search or listing URLs |
| Markets (6) | UAE (bayut.com), Saudi Arabia (bayut.sa), Egypt (bayut.eg), Bahrain (bayut.bh), Qatar (bayut.qa), All active markets |
| Row contract | 1 row = 1 entity. Each row is one public Bayut property listing, with prices and home details to compare. |
| Output fields | 74 documented; free sample has 71 columns, collected 2026-11-26 |
| Order size | 1–100,000 rows per shop order (default 200) |

## Where to get it

| Channel | Link |
|---|---|
| OpenData Shop | [Order as CSV or Excel (English product page)](https://shop.opendata.best/products/bayut-listings) |
| OpenData Shop | [中文商品页](https://shop.opendata.best/products/bayut-listings?lang=zh) |
| Free sample | [Online sample preview](https://shop.opendata.best/samples/bayut-listings) |
| Free sample | [Download the sample CSV (no login)](https://shop.opendata.best/samples/bayut-listings.csv) |
| Claude | [Connect Claude to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-claude) |
| Gemini | [Connect Gemini CLI to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-gemini) |
| MCP gateway | [OpenAPI description of this source's MCP tool](https://ai.opendata.best/s/bayut-com/openapi.json) |
| Apify Store | [Apify Actor bayut-uae-scraper](https://apify.com/lentic_clockss/bayut-uae-scraper) |
| x402 (USDC on Base) | [OpenAPI description, pay per row without an account](https://x402.opendata.best/s/bayut-com/openapi.json) |
| RapidAPI | [RapidAPI listing (Global Real Estate Data team)](https://rapidapi.com/opendata-best-global-real-estate-data/api/bayut-mena-property-sale-and-rent) |
| APIHub.io gateway | [OpenAPI 3.0 description of the APIHub.io gateway](https://ah-bayut-com.opendata.best/s/bayut-com/openapi.json) |
| n8n | [n8n-nodes-opendata-actors (OpenData Catalog node, source bayut-com)](https://www.npmjs.com/package/n8n-nodes-opendata-actors) |
| Wiki | [Encyclopedia article for this Actor / Worker](https://kaneliu120.github.io/wiki/actors/bayut-com/) |
| Wiki | [Directory of all public Apify Actors and Workers](https://kaneliu120.github.io/wiki/apify-actors/) |
| Hugging Face | [Sample CSV on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/samples/bayut-listings.csv) |
| Hugging Face | [Product documentation on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/products/bayut-com.md) |
| Web page | [https://kaneliu120.github.io/datasets/bayut-com/](https://kaneliu120.github.io/datasets/bayut-com/) |

MCP endpoint for this source: `https://ai.opendata.best/s/bayut-com/mcp` · all sources: `https://ai.opendata.best/mcp` (MCP clients only).

x402 pay-per-call endpoint: `https://x402.opendata.best/s/bayut-com/v1/search` (402 quote, USDC on Base).

## Overview

You get a file with one row per property, read from public Bayut listings for your chosen country, area and listing type. You can compare homes for sale or rent.

You can see property descriptions and locations, with bedroom and bathroom counts and floor area. Prices use the local currency, with the rental period stated for rentals. Photos and listing links help you review properties. Agency and public agent details can include a name, phone number and email.

Coverage includes the United Arab Emirates, Saudi Arabia, Egypt, Bahrain and Qatar, with residential and commercial property types offered by each site.

### What the file contains

- **Properties and locations.** You can see the property type, description and location, with bedroom and bathroom counts and floor area.
- **Prices and rental periods.** You get prices in the local currency, with the period charged for rentals so you can compare similar listings.
- **Photos and listing links.** You get photos and listing links to review homes, with map positions and listing numbers to match properties.
- **Agents and agencies.** You get agency details and any public agent or contact name, phone and email.

### What does Bayut Scraper do?

Bayut Scraper collects property listings for sale or rent across five Bayut sites. Each dataset row represents one listing. Use the rows to compare asking prices, review rental stock, or organize property research. This is not a record of completed transactions.

- **Search:** choose a country, location, channel, and property type.
- **URL input:** provide search pages or individual listing pages in `startUrls`.
- **Detail enrichment:** set `scrapeDetails` to `true` to add available detail-page information to search rows. It is off by default, enriches the same listing row, and does not create a separately billed add-on row.

| Market | Site | Default location | Currency |
| --- | --- | --- | --- |
| `AE` — UAE | `bayut.com` | `dubai` | `AED` |
| `SA` — Saudi Arabia | `bayut.sa` | `riyadh` | `SAR` |
| `EG` — Egypt | `bayut.eg` | `cairo` | `EGP` |
| `BH` — Bahrain | `bayut.bh` | `bahrain` | `BHD` |
| `QA` — Qatar | `bayut.qa` | `qatar` | `QAR` |

All five markets return structured listings directly:

| Market | `sourceLayer` | Coverage |
| --- | --- | --- |
| `AE` | `ae_content_api` | Description, images, `isStudio`, `sizeSqft`, agency, agent, phones, emails, `web.website`, `dld`, `titleArabic`, `slugArabic` |
| `SA`, `EG`, `BH`, `QA` | `srp_window_state` | 65–70 fields: phones, geo, amenities, `titleArabic`, `slugArabic`, `amenitiesArabic`; no Arabic description, email only when published |

#### When not to use this Actor

- Full historical Dubai Land Department deeds; `dld` is a building-level summary.
- Kuwait, Oman, Jordan, or other unsupported countries.
- Sending forms, messages, or calls to agents.
- Machine-translated Arabic descriptions.

### What data can you extract from Bayut?

The fields below belong to the same listing row. Optional fields depend on what the listing shows and whether detail enrichment succeeds. Every delivered row has an identifier, title, numeric price, and URL; incomplete rows are not delivered or billed.

| Field | Description | Example |
| --- | --- | --- |
| `id` | Listing identifier | `1234567` |
| `listingId` | Listing identifier as text | `"1234567"` |
| `url` | Link to the listing | `https://www.bayut.com/property/details-1234567.html` |
| `market` | Country code | `AE` |
| `channel` | Sale or rental channel | `BUY` |
| `title` | Listing headline | `Example two-bedroom apartment` |
| `description` | Available listing description | `Apartment with balcony` |
| `price` | Display price including currency | `AED 2,100,000` |
| `priceAmount` | Numeric asking price | `2100000` |
| `currency` | Currency code | `AED` |
| `pricePeriod` | Rental period, when supplied | `yearly` |
| `numBedrooms` | Bedroom count | `2` |
| `numBathrooms` | Bathroom count | `2` |
| `propertyType` | Property category | `Apartments` |
| `size` | Property area when available | `115.5` |
| `sizeUnit` | Area unit | `sqm` |
| `sizeSqft` | Area in square feet, when available | `1243.2` |
| `address` | Structured location; `full` is display text | `{"locality":"Dubai Marina","country":"AE"}` |
| `geo` | Latitude and longitude when available | `null` |
| `person` | Named property agent | `{"name":"Jane Doe","role":"agent"}` |
| `org` | Agency or brokerage | `{"name":"Example Realty","id":"123"}` |
| `phones` | Public contact numbers and source labels | `[{"value":"+1 555 0100","type":null}]` |
| `emails` | Public emails (AE, when published) | `[]` |
| `web` | Agency website and socials | `{"website":null}` |
| `images` | Available image URLs | `[]` |
| `amenities` | Listed features | `["Balcony"]` |
| `titleArabic` | Arabic title, as published | `null` |
| `dld` | Dubai Land Department building summary (AE) | `null` |
| `completionStatus` | Completion status as supplied | `completed` |
| `furnishingStatus` | Furnishing status as supplied | `furnished` |
| `offplanDetails` | Available off-plan information | `null` |
| `paymentPlanSummaries` | Available payment-plan information | `null` |
| `leadSource` | Search-only or detail-enriched contact information | `search` |
| `leadAbsences` | Reasons for missing contact fields | Missing phone or address detail |
| `scrapedAt` | Collection timestamp | `2026-10-24T00:00:00+00:00` |
| `observedAt` | When the source data was observed | `2026-10-24T00:00:00+00:00` |
| `contentHash` | Content hash for change detection | `"9f2c1a7e0b4d"` |

`emails` and `web.website` are filled on AE listings when published; otherwise they stay empty and `leadAbsences` says why. `leadReveal` is `visible`, `click`, or `absent`. Contact fields do not establish that a contact is current or reachable.

### How to scrape Bayut

1. Open Bayut Scraper in Apify Console.
2. Fill a target field such as `market`, `location`, or `startUrls`.
3. Set `maxItems` to `3` for a small first run.
4. Click **Start** and wait for the run to finish.
5. Open the dataset and download the rows, or read them through the API.

The Console form is prefilled with `QA`, `doha`, and 3 rows. In an API call, omitted fields default to `AE`, `dubai`, and 70 rows. There is one search mode; no mode selector is needed.

#### Search by market and location

Use `market` for one country or `markets` for several; a non-empty `markets` wins. Leave `location` empty for each country's default (`dubai` also maps to the local default outside the UAE). Set `channel` to `BUY` or `RENT`, and `propertyType` or `propertyTypes` for categories sharing a market's row limit.

#### Search or listing URLs

Paste Bayut search or listing URLs into `startUrls`. Search URLs set the market, channel, category, and location instead of the form filters; listing URLs select properties directly.

### What you can do with it

- Filter by bedroom count to compare similar apartments.
- Compare rent per square meter using the listed area and rental period.
- Sort by price within one country and listing type.

### Why use this Bayut scraper?

- **Pay for delivered rows.** Listing rows are billed when written to the dataset, not for each page attempted.
- **Keep delivered data.** Rows already written remain in the dataset after a stop; a run that reaches its timeout delivers the rows collected so far and gives you a cursor to continue.
- **Read specific errors.** Input reports and failure records help explain what happened.
- **Keep missing values honest.** Optional fields stay empty rather than being invented.
- **Combine inputs.** Supply several URLs or markets in one run, subject to row and spending limits.
- **Skip proxy setup.** You do not need to set up proxies.

## 中文说明

每条是一条公开的 Bayut 房源，提供价格和房屋信息，方便比较。选择“Bayut 国家站”，填写“城市或地区”，再设置“出售或出租”和“房产类型”。

你会得到一份文件，每条是一处房产，来自你所选国家、地区和租售类型的 Bayut 公开房源，可用于比较出售或出租的房屋。

你可以查看房产介绍和位置、卧室数、浴室数及面积。价格以当地币种标示，出租房源还会注明租金对应的租期。照片和房源链接方便你查看房屋。中介机构和公开的经纪人信息可能包括姓名、电话号码和邮箱。

覆盖阿联酋、沙特阿拉伯、埃及、巴林和卡塔尔，包括各站点提供的住宅和商业房产类型。

- **房产与位置**：你可以查看房产类型、介绍和位置，以及卧室数、浴室数和面积。
- **价格与租期**：你会得到以当地币种标示的价格，以及租金对应的租期，方便比较相似房源。
- **照片与房源链接**：你会得到用于查看房屋的照片和房源链接，以及用于对照房产的地图位置和房源编号。
- **经纪人与中介机构**：你会得到中介机构信息，以及公开的经纪人或联系人姓名、电话和邮箱。

**用法**

- 按卧室数筛选，比较相似的公寓。
- 结合标示的面积和租期，比较每平方米租金。
- 在同一国家和租售类型内按价格排序。

**限制**

- 并非每个国家站都有全部房产类型；不支持的选择，如卡塔尔的联排，不会返回记录。
- 不包含未公开挂牌房源、开发商未公开房源和 WhatsApp 聊天记录，也不提供购房或签证服务。
- 你可以订购 1 至 100,000 条，公开房源中缺失的信息保持为空。

## Input parameters

All 15 parameters of the Apify Actor `lentic_clockss/bayut-uae-scraper` (from its input schema).

| Parameter | Title | Type | Default / allowed | What it does |
|---|---|---|---|---|
| `startUrls` | Start URLs | array | — | Bayut search or listing URLs from bayut.com, bayut.sa, bayut.eg, bayut.bh, or bayut.qa. Recognized search URLs determine the country, sale or rental channel, category, and location instead of the form filters. |
| `location` | Location slug | string | — | Location slug from a Bayut URL, such as dubai or dubai-marina. Leave empty for each country's default location; dubai also changes to the local default outside the UAE. |
| `market` | Market | string | one of `AE`, `SA`, `EG`, `BH`, `QA`, `all` | Choose AE, SA, EG, BH, or QA; all selects all five supported countries. All five markets return structured property listings directly. The Console form is prefilled with QA, doha, and 3 rows; when fields are omitted in an API call, the defaults are AE, dubai, and 70 rows. Jordan, Oman, and Kuwait are not supported. |
| `markets` | Markets | array | — | Optional list of country codes, such as BH and QA. A non-empty list takes precedence over market; all selects the five supported countries. |
| `channel` | Channel | string | default `"BUY"`; one of `BUY`, `RENT` | Choose BUY for properties for sale or RENT for rental properties. Recognized search URLs determine their own channel. |
| `propertyType` | Property type | string | default `"apartments"`; one of `property`, `apartments`, `villas`, `townhouses`, `penthouse`, `hotel-apartments`, `villa-compound`, `residential-plots`, `residential-lands`, `residential-floor`, `residential-building`, `chalets`, `farms`, `office-spaces`, `offices`, `shops`, `warehouses`, `showrooms`, `industrial-land`, `commercial-plots`, `commercial-villas`, `commercial-floors`, `buildings`, `factories`, `labour-camps` | Property category used for searches, such as apartments or villas. Choose property for all property types; availability varies by country. |
| `propertyTypes` | Property types | array | default `[]` | Optional list of property categories that takes precedence over propertyType. All categories within one country share that country's maxItems limit. |
| `expandPrimaryCategories` | Expand primary categories | boolean | default `false` | For an all-property search, search the primary categories separately instead of one combined category. The categories still share the country's row limit. |
| `maxItems` | Max listings per URL or market | integer | default `70`; 1–2000 | Most listing rows for each start URL, or for each market when URLs are not provided. Default 70; larger requests are collected in parts. Property types for one market share its budget. The whole run stops at your maximum total charge. Free Apify plan: up to 200 rows per run and 10 runs of this Actor. Accepted aliases: maxResults, limit, and max_results. |
| `cursor` | Continue from cursor | string | — | Continue a run that stopped at its time limit or was aborted gracefully: paste RUN_SUMMARY.nextCursor from that run and keep the rest of the input the same. A cursor works once and is valid for 6 hours. Usually leave empty. |
| `maxPages` | Max search pages | integer | default `1`; 1–100 | Search-page limit for each search URL, from 1 to 100. Available listings and the row limit can end collection sooner. |
| `scrapeDetails` | Add listing details | boolean | default `false` | Add available detail-page information to search rows, including descriptions, amenities, photos, and public contact details. This can take longer; extra fields are not guaranteed and remain part of the same listing row. |
| `requestDelayMillis` | Request delay (ms) | integer | default `800`; 0–15000 | Delay in milliseconds between detail-page requests when using browser detail enrichment (scrapeDetails=true or detail startUrls). Direct API search channels do not add artificial sleep. |
| `maxMarketConcurrency` | Concurrent markets | integer | default `1`; 1–5 | Number of countries processed at the same time, from 1 to 5. Leave at 1 for a small first run. |
| `strictQuality` | Require complete listing metadata | boolean | default `true` | Exclude rows missing url, source, market, channel, or scrapedAt, or with invalid URLs. Every delivered row must also have an identifier, title, and numeric price. |

### Example input

**Example input**

```json
{
  "market": "AE",
  "location": "dubai",
  "channel": "BUY",
  "propertyType": "apartments",
  "maxItems": 3
}
```

**Example input**

```json
{
  "startUrls": [
    {
      "url": "https://www.bayut.com/for-sale/apartments/dubai/"
    }
  ],
  "maxItems": 3,
  "scrapeDetails": true
}
```

## Output fields

| Field | Type | Title | Description |
|---|---|---|---|
| `id` | string \| number \| null |  |  |
| `listingId` | string \| null |  |  |
| `externalId` | string \| null |  |  |
| `url` | string |  |  |
| `source` | string |  |  |
| `sourceLayer` | string |  | Source classification recorded for the listing row. This is provenance metadata, not a guarantee of optional field completeness. |
| `enriched` | boolean \| null |  | True when detail-page information was merged into the search row. Optional fields may still be empty. |
| `enrichLayer` | string \| null |  | Source classification of the detail information added when enriched is true. |
| `market` | string |  |  |
| `channel` | string |  |  |
| `purpose` | string \| null |  |  |
| `title` | string |  |  |
| `price` | string \| null |  |  |
| `priceAmount` | number |  |  |
| `currency` | string \| null |  |  |
| `pricePeriod` | string \| null |  |  |
| `numBedrooms` | string \| number \| null |  |  |
| `numBathrooms` | string \| number \| null |  |  |
| `propertyType` | string \| null |  |  |
| `size` | number \| null |  |  |
| `sizeUnit` | string \| null |  |  |
| `completionStatus` | string \| null |  |  |
| `furnishingStatus` | string \| null |  |  |
| `address` | object \| null |  |  |
| `phones` | array \| null |  |  |
| `emails` | array \| null |  | Extracted public agency, agent, or listing contact email objects on AE listings when published by the source; empty on markets where email is absent (see leadAbsences). |
| `geo` | object \| null |  |  |
| `person` | object \| null |  |  |
| `org` | object \| null |  |  |
| `web` | object \| null |  | Agency website URL (`agency.companySite`) when published on the source, plus social links if available. |
| `leadSource` | string \| null |  |  |
| `leadReveal` | string \| null |  |  |
| `leadAbsences` | object \| null |  | Reasons for missing contact fields, indicating whether a field is not published on the listing page or was not obtained in this run. |
| `objectId` | string \| null |  |  |
| `referenceNumber` | string \| null |  |  |
| `description` | string \| null |  |  |
| `rentFrequency` | string \| null |  |  |
| `isStudio` | boolean \| null |  |  |
| `categorySlug` | string \| null |  |  |
| `category` | array \| object \| string \| null |  |  |
| `sizeSqft` | number \| null |  |  |
| `plotArea` | number \| null |  |  |
| `location` | array \| null |  |  |
| `latitude` | number \| null |  |  |
| `longitude` | number \| null |  |  |
| `coverPhoto` | string \| null |  |  |
| `images` | array \| null |  |  |
| `photoCount` | integer \| number \| null |  |  |
| `videoCount` | integer \| number \| null |  |  |
| `panoramaCount` | integer \| number \| null |  |  |
| `agency` | object \| null |  |  |
| `contactName` | string \| null |  |  |
| `contactMethodAvailability` | object \| null |  |  |
| `isVerified` | boolean \| null |  |  |
| `verification` | object \| null |  |  |
| `product` | string \| null |  |  |
| `productLabel` | string \| null |  |  |
| `productVariant` | string \| null |  |  |
| `state` | string \| null |  |  |
| `permitNumber` | string \| null |  |  |
| `amenities` | array \| null |  |  |
| `offplanDetails` | object \| null |  |  |
| `completionDetails` | object \| null |  |  |
| `paymentPlanSummaries` | array \| null |  |  |
| `project` | object \| null |  |  |
| `titleArabic` | string \| null |  |  |
| `slugArabic` | string \| null |  |  |
| `amenitiesArabic` | array \| null |  |  |
| `dld` | object \| null |  | Dubai Land Department (DLD) building-level transaction summary matched by building external ID when available. |
| `createdAt` | string \| number \| null |  |  |
| `updatedAt` | string \| number \| null |  |  |
| `observedAt` | string \| null |  |  |
| `contentHash` | string \| null |  |  |
| `scrapedAt` | string |  |  |

## Sample preview

All 3 rows of the free sample, one column per line; personal contact columns removed and emails masked. [Full sample CSV](https://shop.opendata.best/samples/bayut-listings.csv)

| Column | Row 1 | Row 2 | Row 3 |
|---|---|---|---|
| `id` | 17014591 | 17139103 | 6193753 |
| `listingId` | 17014591 | 17139103 | 6193753 |
| `externalId` |  |  |  |
| `objectId` |  |  |  |
| `referenceNumber` | Irina-Cayan | L-313881 | HH-R26-1659 |
| `url` | https://www.bayut.com/property/details-17014591.html | https://www.bayut.com/property/details-17139103.html | https://www.bayut.com/property/details-6193753.html |
| `source` | bayut | bayut | bayut |
| `sourceLayer` | ae_content_api | ae_content_api | ae_content_api |
| `market` | AE | AE | AE |
| `channel` | RENT | RENT | RENT |
| `purpose` | to-rent | to-rent | to-rent |
| `title` | 3BR Apartment \| Cayan Tower \| Marina & City View \| Unfurnished | 2 Bed \| Vacant \| Marina View \| Best Layout | Dubai Eye View \| Deluxe Stay \| Bright Unit |
| `description` | This&nbsp;3-bedroom&nbsp;apartment&nbsp;for&nbsp;rent&nbsp;in&nbsp;<strong>Caya… | Located in the heart of Dubai Marina, DAMAC Heights offers an exceptional water… | haus&nbsp;&amp;&nbsp;haus&nbsp;holiday&nbsp;proudly&nbsp;presents&nbsp;this&nbs… |
| `price` | AED 199,900 / yearly | AED 185,000 / yearly | AED 18,000 / monthly |
| `priceAmount` | 199900 | 185000 | 18000 |
| `currency` | AED | AED | AED |
| `pricePeriod` | yearly | yearly | monthly |
| `rentFrequency` | yearly | yearly | monthly |
| `numBedrooms` | 3 | 2 | 2 |
| `numBathrooms` | 4 | 3 | 2 |
| `isStudio` |  |  |  |
| `propertyType` | Apartments | Apartments | Apartments |
| `categorySlug` | apartments | apartments | apartments |
| `category` | [{"id":4,"name":"Apartments","name_l1":"شقة","slug":"apartments"}] | [{"id":4,"name":"Apartments","name_l1":"شقة","slug":"apartments"}] | [{"id":4,"name":"Apartments","name_l1":"شقة","slug":"apartments"}] |
| `size` | 161.31 | 133.69 | 110 |
| `sizeUnit` | sqm | sqm | sqm |
| `plotArea` |  | 0 | 0 |
| `completionStatus` | completed | completed | completed |
| `furnishingStatus` | unfurnished | furnished | furnished |
| `location` | [{"id":5001,"name":"UAE","slug":null,"level":0,"type":null,"nameArabic":"الإمار… | [{"id":5001,"name":"UAE","slug":null,"level":0,"type":null,"nameArabic":"الإمار… | [{"id":5001,"name":"UAE","slug":null,"level":0,"type":null,"nameArabic":"الإمار… |
| `latitude` | 25.0867827266377 | 25.087214 | 25.071380059249634 |
| `longitude` | 55.1452884078572 | 55.145463 | 55.12499537303634 |
| `coverPhoto` | https://assets.bayut.com/listing-images/IH7oupvk05HlkLjMODBB6dd5nfgECi6S8zjfH68… | https://assets.bayut.com/listing-images/jrQkPD6Qw93HtTmvtrvmaYiJD9mCnWrFDE1mTvA3 | https://assets.bayut.com/listing-images/Y19nTjZJKmpt4R4fBL2E7GEux64UjF3sDI9DnzWI |
| `images` | ["https://assets.bayut.com/listing-images/IH7oupvk05HlkLjMODBB6dd5nfgECi6S8zjfH… | ["https://assets.bayut.com/listing-images/jrQkPD6Qw93HtTmvtrvmaYiJD9mCnWrFDE1mT… | ["https://assets.bayut.com/listing-images/Y19nTjZJKmpt4R4fBL2E7GEux64UjF3sDI9Dn… |
| `photoCount` | 19 | 10 | 47 |
| `videoCount` |  |  |  |
| `panoramaCount` |  |  |  |
| `agency` | {"id":11105,"name":"Home Keys Real Estate","slug":"home-keys-real-estate-11105"… | {"id":10642,"name":"Allsopp & Allsopp Real Estate","slug":"allsopp-allsopp-real… | {"id":8881,"name":"haus & haus Holiday","slug":"haus-haus-holiday-8881","logo":… |
| `contactMethodAvailability` |  |  |  |
| `isVerified` | true | true | true |
| `verification` | {"status":"truchecked","trucheckStatus":"truchecked","verificationState":"truch… | {"status":"truchecked","trucheckStatus":"truchecked","verificationState":"truch… | {"status":"truchecked","trucheckStatus":"truchecked","verificationState":"truch… |
| `product` | listing | listing | listing |
| `productLabel` | Basic | Basic | Basic |
| `productVariant` | premium | premium | premium |
| `state` | active | active | active |
| `permitNumber` |  |  |  |
| `amenities` | [] | [] | [] |
| `offplanDetails` | {"saleType":null,"dldWaiver":null,"originalPrice":null,"amountPaid":null} | {"saleType":null,"dldWaiver":null,"originalPrice":null,"amountPaid":null} | {"saleType":null,"dldWaiver":null,"originalPrice":null,"amountPaid":null} |
| `completionDetails` |  |  |  |
| `paymentPlanSummaries` |  |  |  |
| `project` |  |  |  |
| `createdAt` | 2026-10-28T12:23:57.000000Z | 2026-11-09T07:36:08.000000Z | 2022-08-02T10:11:33.000000Z |
| `updatedAt` | 2026-11-25T19:55:45.000000Z | 2026-11-25T21:30:50.000000Z | 2026-11-25T02:30:11.000000Z |
| `scrapedAt` | 2026-11-26T00:06:59.348273+00:00 | 2026-11-26T00:06:59.348745+00:00 | 2026-11-26T00:06:59.349132+00:00 |
| `observedAt` | 2026-11-26T00:06:59.348273+00:00 | 2026-11-26T00:06:59.348745+00:00 | 2026-11-26T00:06:59.349132+00:00 |
| `titleArabic` | شقة من 3 غرف نوم \| برج كيان \| إطلالة على المارينا والمدينة \| غير مفروشة |  |  |
| `descriptionArabic` | هذه&nbsp;الشقة&nbsp;المكونة&nbsp;من&nbsp;3&nbsp;غرف&nbsp;نوم&nbsp;للإيجار&nbsp;… |  |  |
| `slugArabic` |  |  |  |
| `amenitiesArabic` | [] | [] | [] |
| `sizeSqft` | 1736.32 | 1439 | 1184 |
| `dld` | {"matchStatus":"matched","buildingExternalId":"5080","purposeName":"Rent","tran… | {"matchStatus":"matched","buildingExternalId":"8775","purposeName":"Rent","tran… | {"matchStatus":"matched","buildingExternalId":"8695","purposeName":"Rent","tran… |
| `contentHash` | 32e5b4978c7ee524 | 5f92026e84357846 | f32df1a42f172aa6 |
| `address` | {"street":null,"unit":null,"locality":"Cayan Tower","region":"Dubai Marina","po… | {"street":null,"unit":null,"locality":"DAMAC Heights","region":"Dubai Marina","… | {"street":null,"unit":null,"locality":"5242 Tower 1","region":"5242 Towers","po… |
| `geo` | {"lat":25.0867827266377,"lng":55.1452884078572} | {"lat":25.087214,"lng":55.145463} | {"lat":25.071380059249634,"lng":55.12499537303634} |
| `org` | {"name":"Home Keys Real Estate","id":"11105"} | {"name":"Allsopp & Allsopp Real Estate","id":"10642"} | {"name":"haus & haus Holiday","id":"8881"} |
| `web` | {"website":"https://homekeys.ae/","socials":[]} | {"website":null,"socials":[]} | {"website":"https://hausandhausholidays.com/","socials":[]} |
| `leadSource` | search | search | search |
| `leadReveal` | visible | visible | visible |
| `leadAbsences` | {"address.street":"not_verified (no street or building number obtained this run… | {"address.street":"not_verified (no street or building number obtained this run… | {"address.street":"not_verified (no street or building number obtained this run… |
| `engine` | ae_content_api | ae_content_api | ae_content_api |
| `addressCheck` | {"status":"ok","precision":"district","countryCode":"AE","reference":{"city":"D… | {"status":"ok","precision":"district","countryCode":"AE","reference":{"city":"D… | {"status":"ok","precision":"city","countryCode":"AE","reference":{"city":"Dubai… |

Prices use each country's currency; unsupported property types return no rows and missing details stay empty. The sample hides contacts included when public.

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
Use the OpenData MCP server to collect Bayut Listings data. Request: Bayut country site: Saudi Arabia; City or area: Riyadh; For sale or to rent: For sale; Property type: Villas. Return up to 20 rows (one row per entity) as a table with these columns: id, listingId, externalId, objectId, referenceNumber, url, source, sourceLayer, market, channel. Tell me how many rows were delivered and what they cost before showing them.
```

**Prompt to analyse the CSV**

```text
I attached a CSV export of Bayut Listings (71 columns, one row per entity). Filter by bedroom count to compare similar apartments. Compare rent per square meter using the listed area and rental period. Sort by price within one country and listing type. Use only the values in the file and point out empty columns instead of guessing. Note: Prices use each country's currency; unsupported property types return no rows and missing details stay empty. The sample hides contacts included when public.
```

## n8n, Clay and Make

All three run `lentic_clockss/bayut-uae-scraper` with your Apify token; cap spending with `maxTotalChargeUsd`.

**Apify API**

```bash
curl -X POST "https://api.apify.com/v2/acts/lentic_clockss~bayut-uae-scraper/run-sync-get-dataset-items?maxTotalChargeUsd=1" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"market": "AE", "location": "dubai", "channel": "BUY", "propertyType": "apartments", "maxItems": 3}'
```

**n8n**: Apify node ([integration docs](https://docs.apify.com/platform/integrations/n8n)) → *Run an Actor and get dataset* → Actor `lentic_clockss/bayut-uae-scraper` → paste the example input. Or the [n8n-nodes-opendata-actors](https://github.com/kaneliu120/n8n-nodes-opendata-actors) community node with *Max Total Charge (USD)* (`maxTotalChargeUsd`, default $1).

**Clay**: *Run Apify Actor* ([Clay × Apify](https://www.clay.com/integrations/data-provider/apify)); replace the `{{…}}` placeholder with a column reference.

```json
{
  "actorId": "lentic_clockss/bayut-uae-scraper",
  "input": {
    "market": "AE",
    "location": "dubai",
    "channel": "BUY",
    "propertyType": "apartments",
    "maxItems": 3,
    "startUrls": [
      "{{Start URLs}}"
    ]
  }
}
```

**Make**: Apify *Run an Actor* ([integration docs](https://docs.apify.com/platform/integrations/make)) with *Run synchronously* → *Get Dataset Items* (`defaultDatasetId`) → Google Sheets / CRM.

## Pricing, billing and limits

- One delivered row = one billable unit on every channel. A confirmed empty result, an input error, a source failure or a timeout creates no billable rows.
- OpenData Shop: first 1,000 rows $5.00 per 1,000, additional rows $3.00 per 1,000, $1.00 minimum. Missing rows are credited to your account balance automatically ([refund policy](https://shop.opendata.best/pages/refund)).
- MCP gateway: $0.005 per delivered row (prepaid OpenData balance).
- x402: $0.003 per delivered row in USDC on Base.

### How much does it cost to scrape Bayut?

The Actor uses pay-per-event pricing. The start event costs $0.005 per allocated GB, with a minimum of one event. At the default **256 MB**, a normal run has one start event costing **$0.005** (the minimum is one start event). Platform usage is included in these prices.

| Apify plan | Start at 256 MB | Price per row | Price per 1,000 rows |
| --- | --- | --- | --- |
| Free | $0.005 | $0.0030 | $3.00 |
| Starter | $0.005 | $0.0030 | $3.00 |
| Scale | $0.005 | $0.0026 | $2.60 |
| Business | $0.005 | $0.0022 | $2.20 |
| Platinum | $0.005 | $0.0020 | $2.00 |
| Diamond | $0.005 | $0.0016 | $1.60 |

- `maxItems` applies to each start URL, or each market without URLs. Its default is 70; larger requests are collected in parts. Property types within one market share that market's limit.
- Free Apify plan users can run this Actor up to 10 times, with at most 200 rows across each run. These are developer-set limits. Paid plans remove those free-plan restrictions, not the input or spending limits.
- The whole run stops at the **Maximum cost per run** you set (`maxTotalChargeUsd` in the API).
- The Apify Free plan includes **$5.00** in monthly usage credit (about **1,666 rows** at `$0.003` per row across Free-plan runs capped at 200 rows per run).

For example, three delivered listings on the Free plan at 256 MB cost `3 × $0.003 + $0.005 = $0.014`. Requesting three rows is a ceiling, not a guarantee of three available properties. A run with no delivered rows has no row charge, but can still incur the start event.

### Limitations

- Not every property type exists on each country site; an unsupported choice, such as townhouses in Qatar, returns no rows.
- Off-market and developer off-market properties, WhatsApp chat logs and purchase or visa services are excluded.
- You can request 1 to 100,000 rows, and details missing from the public listing stay empty.

- Only `bayut.com`, `bayut.sa`, `bayut.eg`, `bayut.bh`, and `bayut.qa` property searches and listing pages are supported.
- Field coverage varies by country and listing; `address.unit` is currently empty.
- Emails and agency websites appear only on AE listings that publish them.
- `dld` is a building-level summary, not a full deeds registry.
- No Arabic descriptions on `SA`, `EG`, `BH`, `QA`, and no machine translation.
- `requestDelayMillis` applies only to browser detail-page requests.
- No date-window filters. A plain (not graceful) abort delivers nothing.

## FAQ

**What information is in the Bayut listings file?**

Each row describes a property for sale or rent, with its location, type and listing link. You can compare bedroom and bathroom counts, floor area and prices. Read the currency with the price, such as AED in the UAE or SAR in Saudi Arabia. Public agent names, phones, emails and agency details may be included. Missing details stay empty. The sample on this page shows the exact column names.

**How do I choose the market, city and sale or rent on Bayut?**

Write the city or area in City or area, for example Dubai Marina, Riyadh or New Cairo, pick the Bayut country site (United Arab Emirates, Saudi Arabia, Egypt, Bahrain or Qatar) and choose For sale or To rent. Then pick the Property type, such as Apartments, Villas or Townhouses, or All property types; a type the chosen country site lacks, such as townhouses in Qatar, returns no rows.

**Is the Bayut data only for Dubai, and what is left out?**

No, it covers public Bayut listings across the whole UAE plus Saudi Arabia, Egypt, Bahrain and Qatar. Off-market and developer off-market inventory is not included. Rows can include the name, phone numbers and e-mail address of the listing's agent or contact, and the agency, as shown on the public listing. An order can ask for 1 to 100,000 rows.

**How can I compare Dubai Marina rental apartments on Bayut by size?**

Order Dubai Marina on the United Arab Emirates site, To rent, with the property type Apartments. Each row gives price, bedroom count and floor area, so you can work out rent per unit of size and compare buildings and bedroom counts. A second order for Riyadh villas for sale shows the same view for another market, in its own currency.

**How long does a Bayut listings order take?**

Most Bayut orders arrive within 24–48 hours of payment and at the latest within 72 hours. Property listings are read after you order, so prices and availability are those Bayut shows then. If your community and filters give fewer listings than the rows you paid for, the amount for the missing rows is credited to your account balance automatically. Download the CSV from your order page.

**Is it legal to scrape Bayut?**

The Actor is intended for public listing data. You are responsible for complying with Bayut's terms and applicable data-protection law. Publicly accessible personal data still requires a lawful basis for collection and use; seek legal advice where needed.

**Why did my run end as ABORTED?**

Runs no longer pause as ABORTED when the timeout is too short; they end SUCCEEDED with partial results, as described above. ABORTED means the run was aborted. Use Abort gracefully to keep the rows collected so far and get a cursor.

**How many results can I get?**

Set maxItems from 1 to 2,000 per URL or market. Available listings, page coverage, and your spending limit can reduce the result. Free-plan runs are capped at 200 rows in total. A limit does not guarantee that many matching listings exist.

**Why are some fields empty?**

Coverage depends on the market and on what each listing publishes; see the coverage table above. leadAbsences explains missing contact fields. scrapeDetails can add information, but phones, coordinates, and amenities are not guaranteed.

**Can I scrape Saudi Arabia or Egypt as well as the UAE?**

Yes. SA , EG , BH , and QA are supported, and markets accepts several countries. Jordan, Oman, and Kuwait are not.

**Does detail enrichment create extra billed rows?**

No. It merges information into the same listing row and can take longer.

**Can I collect agent email addresses or contact sellers?**

AE rows include public emails when the source publishes them; other markets usually have none. The Actor does not place calls, send messages, or submit forms.

## Related real estate sources

- [99.co Singapore Property Listings | Prices, Area & Type](ninetynine-co-sg.md)
- [Apartments.com Rentals | US & Canada Apartments & Houses](apartments-com.md)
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
