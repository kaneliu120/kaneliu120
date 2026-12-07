# Dot Property Listings | Price, Beds & Indoor Area

**Dot Property 房源｜价格、卧室与室内面积**

Real estate / 房产 · Source: dotproperty.co.th · Full web page: [https://kaneliu120.github.io/datasets/dotproperty-com/](https://kaneliu120.github.io/datasets/dotproperty-com/)

A CSV of public Dot Property listings from the Thai, Philippine, Malaysian and Vietnamese portals, one row per property for the market, city and sale or rent choice you give.

| | |
|---|---|
| Coverage | Southeast Asian condos, houses, villas and land listings across Thailand, Philippines, Malaysia and Vietnam, one row per entity. |
| Collection modes | Auto (default: Property listings) (`auto`), Property listings (`listings`), Developers directory (`developers`), Real estate agents directory (`agents`), Condo/property projects directory (`projects`) |
| Markets (6) | Thailand (TH), Philippines (PH), Malaysia (MY), Vietnam (VN), Indonesia (ID), All active markets |
| Row contract | 1 row = 1 entity. Each row is one public Dot Property listing, with prices and home details to compare. |
| Output fields | 74 documented; free sample has 58 columns, collected 2026-11-26 |
| Order size | 1–100,000 rows per shop order (default 200) |

## Where to get it

| Channel | Link |
|---|---|
| OpenData Shop | [Order as CSV or Excel (English product page)](https://shop.opendata.best/products/dotproperty-listings) |
| OpenData Shop | [中文商品页](https://shop.opendata.best/products/dotproperty-listings?lang=zh) |
| Free sample | [Online sample preview](https://shop.opendata.best/samples/dotproperty-listings) |
| Free sample | [Download the sample CSV (no login)](https://shop.opendata.best/samples/dotproperty-listings.csv) |
| Claude | [Connect Claude to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-claude) |
| Gemini | [Connect Gemini CLI to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-gemini) |
| MCP gateway | [OpenAPI description of this source's MCP tool](https://ai.opendata.best/s/dotproperty-com/openapi.json) |
| Apify Store | [Apify Actor dot-property-th-scraper](https://apify.com/lentic_clockss/dot-property-th-scraper) |
| x402 (USDC on Base) | [OpenAPI description, pay per row without an account](https://x402.opendata.best/s/dotproperty-com/openapi.json) |
| RapidAPI | [RapidAPI listing (Regional Property Data team)](https://rapidapi.com/opendata-best-regional-property-data/api/dot-property-southeast-asia-real-estate) |
| APIHub.io gateway | [OpenAPI 3.0 description of the APIHub.io gateway](https://ah-dotproperty-com.opendata.best/s/dotproperty-com/openapi.json) |
| n8n | [n8n-nodes-opendata-actors (OpenData Catalog node, source dotproperty-com)](https://www.npmjs.com/package/n8n-nodes-opendata-actors) |
| Wiki | [Encyclopedia article for this Actor / Worker](https://kaneliu120.github.io/wiki/actors/dotproperty-com/) |
| Wiki | [Directory of all public Apify Actors and Workers](https://kaneliu120.github.io/wiki/apify-actors/) |
| Hugging Face | [Sample CSV on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/samples/dotproperty-listings.csv) |
| Hugging Face | [Product documentation on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/products/dotproperty-com.md) |
| Web page | [https://kaneliu120.github.io/datasets/dotproperty-com/](https://kaneliu120.github.io/datasets/dotproperty-com/) |

MCP endpoint for this source: `https://ai.opendata.best/s/dotproperty-com/mcp` · all sources: `https://ai.opendata.best/mcp` (MCP clients only).

x402 pay-per-call endpoint: `https://x402.opendata.best/s/dotproperty-com/v1/search` (402 quote, USDC on Base).

## Overview

You get a file with one row per property, read from public Dot Property listings for your chosen country site and area. You can compare properties for sale or rent.

You can see property descriptions and locations, with bedroom and bathroom counts and indoor area. Prices use the local currency. Photos and listing links help you review homes. Thailand listings include published contact phones and whether the lister is an owner or agent. The other covered sites give the agent or brand name but keep phones empty behind login.

Coverage spans Thailand, the Philippines, Malaysia and Vietnam, priced in THB, PHP, MYR or VND.

### What the file contains

- **Homes and locations.** You get property descriptions, types and addresses, with bedroom and bathroom counts and indoor area.
- **Prices and country sites.** You can compare prices in the country site's local currency, with sale or rental status for each listing.
- **Photos and property links.** You get photos, map positions and listing links, with listing numbers to match properties across searches.
- **Listers and phone numbers.** Thailand rows show the lister's role and public phone; other covered sites give agent or brand names but phones stay empty behind login.

### What does Dot Property Scraper do?

Dot Property Scraper collects listings and directory profiles from `dotproperty.co.th` (`thailand-property.com` URLs also supported), `dotproperty.com.ph`, `dotproperty.com.my`, `dotproperty.com.vn`, and `dotproperty.id`. Each row represents one property listing or one directory entity (`rowType`). Use it to compare prices or track a location over time.

You can run:

- **Searches:** fill `market`, `location`, `channel`, and a property type (or `mode` for `developers`, `agents`, `projects`).
- **Specific pages:** provide search, listing, or directory URLs in `startUrls`.
- **Several markets:** use `markets` or set `market` to `all`.
- **Thailand areas:** use `areaSlugs` in Thailand, or expand a location with `sliceByArea`.
- **Detail enrichment:** `scrapeDetails` (on by default) adds descriptions, features, and photos to the same row at no extra row charge.

### What data can you extract from Dot Property?

Fields depend on the listing and on `scrapeDetails`. Examples are illustrative.

| Field | Description | Example |
| --- | --- | --- |
| `id` | Listing identifier | `5782686` |
| `url` | Listing page link | `https://www.dotproperty.co.th/en/ads/example_1234567` |
| `source` | Source site name | `dotproperty` |
| `market` | Country site code | `TH` |
| `category` | Search category | `condos` |
| `channel` | Sale or rental channel | `BUY` |
| `title` | Listing title | `1 Bedroom Condo for sale in Bangkok` |
| `projectName` | Project name when shown | `Example Residence` |
| `price` | Displayed price text | `฿2,700,000` |
| `priceAmount` | Numeric asking price | `2700000` |
| `currency` | Currency code | `THB` |
| `numBedrooms` | Bedroom count | `1` |
| `numBathrooms` | Bathroom count | `1` |
| `propertyType` | Displayed property type | `Condo` |
| `indoorArea` | Indoor area with units | `24 SqM` |
| `plotSize` | Land area when listed | `100 SqM` |
| `address` | Area-level address object | `{"full":"Bangkok","country":"TH"}` |
| `geo` | Available coordinates | `{"lat":13.75,"lng":100.56}` |
| `description` | Listing description | `One-bedroom condo with balcony.` |
| `features` | Amenity labels | `["Swimming Pool"]` |
| `images` | Photo URLs | `["https://example.com/property.jpg"]` |
| `listedBy` | Lister type on Thailand listings | `Agent` |
| `person` | Available name or lister role | `{"name":null,"role":"Agent"}` |
| `org` | Available seller or organization name | `{"name":"Example Agency"}` |
| `phones` | Available contact numbers | `[{"value":"+1 555 0100","type":"agent"}]` |
| `emails` | Available emails, including their type | `[{"value":"name@example.com","type":"platform"}]` |
| `web` | Website and contact-channel values | `{"website":null,"socials":[]}` |
| `leadSource` | Search or detail source of contact fields | `detail` |
| `leadReveal` | Contact availability classification | `visible` |
| `leadAbsences` | Reasons for missing contact fields | Reason keyed by `address.unit` |
| `scrapedAt` | Collection timestamp | `2026-10-24T00:00:00+00:00` |

#### Additional detail and search fields

Filled when the search result or listing page provides them, mostly through `scrapeDetails`.

| Group | Fields |
| --- | --- |
| Source and identity | `rowType`, `name`, `slug`, `uuid`, `sourceLayer`, `sourceSearchUrl`, `unitCode`, `localizedUrls` |
| Price | `priceSpecification`, `pricePerSqm`, `camFee`, `rentalYield` |
| Listing text and media | `descriptionTitle`, `thumbnail`, `videoCode`, `totalViews` |
| Type and project | `propertyTypeSlug`, `projectSlug`, `projectDetail`, `building`, `floor`, `storey` |
| Location | `location`, `city`, `region`, `country`, `latitude`, `longitude` |
| Status and dates | `isNewListing`, `isSale`, `isRental`, `isSold`, `isCompleted`, `completionDate`, `isFWListing`, `listedAt`, `updatedAt`, `verificationAt` |
| Terms | `furnitureStatus`, `propertyOwnership`, `landOwnership`, `petPolicy`, `parking` |

Read `address.full` for the address text. Do not assume `address` is a string. On Thailand listings, `listedBy` describes a role: it is not a person's name. `web.socials` can contain platform contact channels rather than the lister's private accounts.

### How to scrape Dot Property

1. Open Dot Property Scraper in Apify Console.
2. Choose `mode` (`listings` default, or `developers`, `agents`, `projects`) and fill a target such as `location`, `market`, or `startUrls`.
3. Set `maxItems` to `5` for a small first run.
4. Click **Start** and wait for the results.
5. Open the dataset and download an export, or read it through the API.

An empty input starts a one-row example using the form's sample values: Thailand and `bangkok`. This is a billed run, not a free preview. Leaving `mode` empty defaults to `listings`.

#### Property listings & public directories

For a listing search, choose `BUY` or `RENT` and a category such as `condos`, `houses`, `land`, or `offices`. `propertyTypes` overrides `propertyType` when non-empty. `properties` searches all property types together; `all` expands the main categories supported for the chosen channel.

With no location, the market defaults are `bangkok` for Thailand, `metro-manila` for the Philippines, `kuala-lumpur` for Malaysia, national search for Vietnam, and `jakarta` for Indonesia. These defaults do not mean a whole-country search in every market.

To collect public directories instead of property listings, set `mode` to `developers`, `agents`, or `projects`, or provide directory URLs in `startUrls`. Each emitted row includes `rowType` (`listing`, `developer`, `agent`, or `project`).

For known pages, use `startUrls`. Their country, category, and location come from the URLs rather than the search fields. Search, listing, and directory links across Dot Property domains (including `thailand-property.com`) are accepted. A listing link targets that listing, not its neighboring properties.

### What you can do with it

- Filter by bedroom and bathroom counts to compare similar homes.
- Compare prices for properties with similar indoor areas.
- Count listings by property type within one area.

### Why use this Dot Property scraper?

- **Row-based charges:** pay for delivered rows, not pages attempted.
- **Partial results:** timeout stops deliver collected rows plus a resume cursor.
- **Readable failures:** input validation names the field and fix.
- **Missing values stay missing:** unavailable fields are not guessed.
- **Multiple inputs:** combine URLs, markets, and directory modes.
- **No proxy configuration:** exits are managed for you.

## 中文说明

每条是一个 Dot Property 公开房源，含价格和房屋详情，便于比较。选择“国家站”，填写“城市或地区”，设置“出售或出租”，还可选择“房产类型”。

你会得到一份文件，每条对应一处房产，来自所选国家站和地区的 Dot Property 公开房源。你可以比较出售或出租的房产。

你可以查看房产描述、地点、卧室数、卫生间数和室内面积，价格使用当地币种。照片和房源链接便于查看房屋。泰国房源含已公开的联系电话，并说明发布者是业主还是经纪人。其他覆盖站点提供经纪人或品牌名称，但电话需登录才能查看，因此保持为空。

覆盖泰国、菲律宾、马来西亚和越南，价格以 THB、PHP、MYR 或 VND 计。

- **房屋与地点**：你会得到房产描述、类型和地址，以及卧室数、卫生间数和室内面积。
- **价格与国家站**：你可以比较以国家站当地币种计的价格，每个房源都标明出售或出租状态。
- **照片与房源链接**：你会得到照片、地图位置和房源链接，并可用房源编号对应不同搜索中的房产。
- **发布者与电话**：泰国记录显示发布者身份和公开电话；其他覆盖站点提供经纪人或品牌名称，但电话因需登录查看而保持为空。

**用法**

- 按卧室数和卫生间数筛选，比较相似房屋。
- 比较室内面积相近房产的价格。
- 统计同一地区内各房产类型的房源数量。

**限制**

- 覆盖泰国、菲律宾、马来西亚和越南，不含印度尼西亚、新加坡或开发商未公开房源，也不含开发商价目表。
- 填写一个地区，写法与 Dot Property 搜索网址一致；交付后可在 Excel 中按卧室数筛选。
- 可选择 1 至 100,000 条，200、1,000 和 5,000 为预设条数；匹配房源较少时，收到的条数也较少。

## Input parameters

All 19 parameters of the Apify Actor `lentic_clockss/dot-property-th-scraper` (from its input schema).

| Parameter | Title | Type | Default / allowed | What it does |
|---|---|---|---|---|
| `startUrls` | Start URLs | array | — | Dot Property search, listing, or directory page links on TH/PH/MY/VN/ID sites (including thailand-property.com). When given, they replace market, location and category. |
| `mode` | Collection mode | string | default `"auto"`; one of `auto`, `listings`, `developers`, `agents`, `projects` | What kind of entities to collect: property listings (auto/listings default) or public directories (developers, agents, projects). |
| `market` | Market | string | one of `TH`, `PH`, `MY`, `VN`, `ID`, `all` | Country site to search. Use all for TH+PH+MY+VN+ID. Ignored when Markets is set. Leave empty to use Thailand. |
| `markets` | Markets | array | — | Optional multi-select of markets. Overrides market when non-empty. |
| `location` | Location slug | string | — | Place name or slug, such as bangkok, metro-manila, kuala-lumpur, ho-chi-minh, or jakarta. Leave empty for the market default. |
| `areaSlugs` | Area slugs (TH) | array | — | Thailand areas to search, such as bangkok or bangkok/watthana. Each area is searched separately within the same market row limit; other markets ignore this setting. |
| `maxItems` | Max listings per URL or market | integer | default `70`; 1–2000 | Maximum listing rows per start URL, or per market when URLs are absent; categories share the market limit. Default 70, larger requests collected in parts of 70, subject to your maximum run charge and Free-plan limits of 200 rows per run and 10 runs. |
| `channel` | Channel | string | default `"BUY"`; one of `BUY`, `RENT` | BUY (for sale) or RENT (for rent). |
| `propertyType` | Property type | string | default `"properties"`; one of `properties`, `all`, `condos`, `houses`, `apartments`, `townhouses`, `villas`, `land`, `serviced-apartments`, `commercial-property`, `offices`, `shophouse`, `warehouses`, `hotels`, `retail-spaces` | Single category. Use all to expand primary residential + commercial types for the channel. |
| `propertyTypes` | Property types | array | default `[]` | Optional multi-select categories. Overrides propertyType when non-empty. all expands primary types. |
| `scrapeDetails` | Scrape detail pages | boolean | default `true` | Add available descriptions, amenities, photos, and contact information to each listing row. Enrichment does not create extra billed rows. |
| `locale` | Page language | string | default `""`; one of ``, `en`, `th`, `vi`, `id`, `ms` | Choose a supported portal language (en, th, vi, id, ms). Leave empty for the market default. |
| `postedSince` | Posted since (date or age) | string | — | Optional cutoff filter for listing dates: relative age (e.g. 7d, 24h, 2w) or ISO date (YYYY-MM-DD). |
| `useGraphql` | Alternative search (Thailand) | boolean | default `false` | Use the alternative search option for Thailand, returning the same listing fields. Other markets ignore this option. |
| `sliceByArea` | Search component areas (Thailand) | boolean | default `false` | Search the component areas of a Thailand location separately, within your row limit. Other markets ignore this option. |
| `nationalSlice` | Whole-country slicing (TH) | boolean | default `false` | Search all included Thailand regions and cities when sliceByArea is on and location is empty. Other markets ignore this option. |
| `requestDelayMillis` | Delay between requests (ms) | integer | default `800`; 0–15000 | Delay between requests in milliseconds. Increase it to space requests further apart. |
| `maxConcurrency` | Request concurrency | integer | default `2`; 1–8 | Maximum number of listing detail requests made at the same time. |
| `cursor` | Continue from cursor | string | — | Continue a run that stopped at its time limit or was aborted gracefully: paste RUN_SUMMARY.nextCursor from that run and keep the rest of the input the same. A cursor works once and is valid for 6 hours. Usually leave empty. |

### Example input

**Example input**

```json
{
  "market": "TH",
  "location": "bangkok",
  "channel": "BUY",
  "propertyType": "condos",
  "maxItems": 5,
  "scrapeDetails": true
}
```

## Output fields

| Field | Type | Title | Description |
|---|---|---|---|
| `rowType` | string |  | Output entity type: listing, developer, agent, or project. |
| `id` | string \| number |  |  |
| `uuid` | string \| null |  |  |
| `url` | string |  |  |
| `name` | string \| null |  | Directory entity name for developers, agents, and projects. |
| `slug` | string \| null |  | Directory entity URL slug. |
| `source` | string |  |  |
| `sourceLayer` | string |  | Source-page classification: srp means search results, ldp means listing details, srp+ldp means both, and directory means developer/agent/project directories. |
| `market` | string |  |  |
| `category` | string \| null |  |  |
| `channel` | string |  |  |
| `title` | string \| null |  |  |
| `descriptionTitle` | string \| null |  | Heading of the description section on a Thailand listing page. |
| `description` | string \| null |  | Plain-text listing description (full text on detail rows, preview on search rows). |
| `price` | string \| null |  |  |
| `priceAmount` | number \| null |  |  |
| `pricePerSqm` | string \| number \| null |  | Price per square meter as rendered by the site. |
| `priceSpecification` | object \| null |  | Rental price, currency, and time unit when supplied by the listing. |
| `currency` | string \| null |  |  |
| `numBedrooms` | string \| number \| null |  |  |
| `numBathrooms` | string \| number \| null |  |  |
| `propertyType` | string \| null |  | Human-readable type (Condo, House, Land…). |
| `propertyTypeSlug` | string \| null |  | Site slug for the property type (detail rows). |
| `indoorArea` | string \| null |  | Interior/building area as rendered (e.g. "24 SqM"). |
| `plotSize` | string \| null |  | Land plot area (detail rows). |
| `floor` | string \| number \| null |  | Floor number (detail rows). |
| `storey` | string \| number \| null |  | Total storeys in the building (detail rows). |
| `building` | string \| null |  | Building name when shown on a Thailand listing. |
| `address` | object \| string \| null |  | Area-level address; full contains the readable address text. Street and unit numbers are not supplied; older rows may contain an address string. |
| `location` | string \| null |  | Sub-district name (detail rows) or slug (search rows). |
| `city` | string \| null |  | District name (detail rows) or slug (search rows). |
| `region` | string \| null |  | Province name (detail rows) or slug (search rows). |
| `country` | string \| null |  |  |
| `latitude` | number \| null |  | GPS latitude (listing level). |
| `longitude` | number \| null |  | GPS longitude (listing level). |
| `listedBy` | string \| null |  | Lister role shown on a Thailand listing, such as Private Owner or Agent. This is not a personal name. |
| `listedAt` | string \| null |  | Listing date as rendered (detail rows). |
| `updatedAt` | string \| null |  | Last update timestamp as rendered (detail rows). |
| `verificationAt` | string \| null |  | Listing verification date or time when shown by the site. |
| `unitCode` | string \| number \| null |  | Property reference code assigned by Dot Property. |
| `furnitureStatus` | string \| null |  | Furnishing state (detail rows). |
| `propertyOwnership` | string \| null |  | Ownership quota, e.g. Foreign Quota (detail rows). |
| `landOwnership` | string \| null |  | Land ownership type (detail rows). |
| `petPolicy` | string \| null |  | Pet policy (detail rows). |
| `parking` | string \| number \| null |  | Parking info (detail rows). |
| `camFee` | string \| number \| null |  | Common-area / CAM fee per month (detail rows). |
| `rentalYield` | string \| number \| null |  | Advertised rental yield (detail rows). |
| `totalViews` | number \| null |  | Site-reported listing view count (detail rows). |
| `features` | array \| null |  | Amenity / feature labels (detail rows). |
| `images` | array \| null |  | Photo URLs from the search result and listing details. |
| `thumbnail` | string \| null |  | Main photo URL from the search result. |
| `projectName` | string \| null |  | Project name shown in a Thailand search result. |
| `projectSlug` | string \| null |  | Project URL slug shown in a Thailand search result. |
| `isNewListing` | boolean \| null |  | Whether a Thailand listing is marked as new by the site. |
| `isSale` | boolean \| null |  | Site-flagged sale listing (detail rows). |
| `isRental` | boolean \| null |  | Site-flagged rental listing (detail rows). |
| `isSold` | boolean \| null |  | Site-flagged sold listing (detail rows). |
| `isCompleted` | boolean \| null |  | Whether the project/unit is flagged completed (Thailand detail rows). |
| `completionDate` | string \| null |  | Project completion date or year when supplied (Thailand detail rows). |
| `isFWListing` | boolean \| null |  | Whether the listing is a FazWaz direct/managed listing. |
| `projectDetail` | object \| null |  | Structured project metadata summary (id, name, slug, developerName, totalUnits, completionYear, floors) when supplied. |
| `videoCode` | string \| null |  | Site-hosted video id (detail rows). |
| `localizedUrls` | object \| null |  | Alternate language links for the listing, when the Thailand or Vietnam (and sibling market) detail page provides them. |
| `sourceSearchUrl` | string \| null |  | Search page URL where the listing was found. |
| `phones` | array \| null |  |  |
| `emails` | array \| null |  |  |
| `geo` | object \| null |  |  |
| `person` | object \| null |  | Thailand rows can provide a role but not a personal name. Other supported markets can provide the displayed agent or seller name. |
| `org` | object \| null |  | Thailand detail rows: developer or organisation name, plus its numeric ID when linked, when the page names one (about 60% of Thailand listings). Philippines, Malaysia, and Vietnam: the displayed seller or brand name. |
| `web` | object \| null |  |  |
| `leadSource` | string \| null |  |  |
| `leadReveal` | string \| null |  |  |
| `leadAbsences` | object \| null |  | Reasons for missing contact fields, such as restricted access, information absent from the site, or information not verified. Reasons can also identify platform contact channels instead of private contacts. |
| `scrapedAt` | string |  |  |

## Sample preview

All 3 rows of the free sample, one column per line; personal contact columns removed and emails masked. [Full sample CSV](https://shop.opendata.best/samples/dotproperty-listings.csv)

| Column | Row 1 | Row 2 | Row 3 |
|---|---|---|---|
| `id` | 6171845 | 6003334 | 6776221 |
| `uuid` | 851d1fc4e5e8-5c30-3c62-ad6b-ef73c089 | e21182b1cc8a-d94e-1162-929d-22eae089 | 6efebefdc1d8-f100-8772-b773-a7b09f89 |
| `url` | https://www.dotproperty.co.th/en/ads/1-bedroom-condo-for-sale-in-the-line-sukhu… | https://www.dotproperty.co.th/en/ads/1-bedroom-condo-for-sale-in-the-line-phaho… | https://www.dotproperty.co.th/en/ads/2-bedroom-condo-for-sale-in-ideo-phaholyot… |
| `source` | dotproperty | dotproperty | dotproperty |
| `sourceLayer` | rsc_srp+ldp | rsc_srp+ldp | rsc_srp+ldp |
| `market` | TH | TH | TH |
| `category` | condos | condos | condos |
| `channel` | BUY | BUY | BUY |
| `title` | 1 Bedroom Condo for sale at The Line sukhumvit 101 | 1 Bedroom Condo for sale at THE LINE Phahol - Pradipat | 2 Bedroom Condo for sale at Ideo Phaholyothin Chatujak |
| `descriptionTitle` | Cheapest Unit 1BR Condo Sukhumvit 101 High Floor 16.88% below market price Near… | Don’t Miss This 38th-Floor City-View Condo Near Ari, Chatuchak & BTS | 2 Bed 2 Bath Condo for sale in Ideo Phaholyothin Chatujak |
| `description` | More open views, a high-floor setting and a newly reduced price at The [hidden … | An attractive opportunity to own a high-floor condo in the connected Phahon–Pra… | Come home to 34th-floor city views at Ideo Phaholyothin Chatuchak. This 58.33 s… |
| `price` | ฿3,075,000 | ฿3,590,000 | ฿6,500,000 |
| `priceAmount` | 3075000 | 3590000 | 6500000 |
| `pricePerSqm` | ฿111,778 | ฿133,408 | ฿111,435 |
| `currency` | THB | THB | THB |
| `numBedrooms` | 1 | 1 | 2 |
| `numBathrooms` | 1 | 1 | 2 |
| `propertyType` | Condo | Condo | Condo |
| `indoorArea` | 28 | 27 | 58 |
| `address` | {"full":"Bang Chak, Phra Khanong, Bangkok","locality":"Phra Khanong","region":"… | {"full":"Phaya Thai, Phaya Thai, Bangkok","locality":"Phaya Thai","region":"Ban… | {"full":"Phaya Thai, Phaya Thai, Bangkok","locality":"Phaya Thai","region":"Ban… |
| `location` | Bang Chak | Phaya Thai | Phaya Thai |
| `city` | Phra Khanong | Phaya Thai | Phaya Thai |
| `region` | Bangkok | Bangkok | Bangkok |
| `projectName` | The Line sukhumvit 101 | THE LINE Phahol - Pradipat | Ideo Phaholyothin Chatujak |
| `projectSlug` | the-line-sukhumvit-101 | the-line-phahol-pradipat | ideo-phaholyothin-chatujak |
| `latitude` | 13.6919363 | 13.790541 | 13.7955988 |
| `longitude` | 100.6081631 | 100.5461021 | 100.5502715 |
| `images` | ["https://cdn.fazwaz.com/wbr/F4IQgVyA6X8dM9DgD3GH_JGBUGo/0x0/unit/6171845/gemin… | ["https://cdn.fazwaz.com/wbr/NyyxH3zRDOlyfa1BCNylAzxH-I4/0x0/unit/6003334/55876… | ["https://cdn.fazwaz.com/wbr/I7EYPDS0SXwIIRhVuz2d9VWtwaI/0x0/unit/6776221/c6e51… |
| `thumbnail` | https://cdn.fazwaz.com/wbr/T6pTOSKQkKmMpp0IBz8zzvfq-oM/374x249/unit/6171845/gem… | https://cdn.fazwaz.com/wbr/qM2mQghlsun11TsBWjS_3Re7tAg/374x249/unit/6003334/558… | https://cdn.fazwaz.com/wbr/1rSpf0jD8Qn-4kWvp0pOgX9dk8A/374x249/unit/6776221/c6e… |
| `isNewListing` | false | false | false |
| `isSold` | false | false | false |
| `verificationAt` | 2026-04-07 11:38:46 | 2026-08-03 10:03:14 | 2026-09-15 15:36:16 |
| `sourceSearchUrl` | https://www.dotproperty.co.th/en/condos-for-sale/bangkok | https://www.dotproperty.co.th/en/condos-for-sale/bangkok | https://www.dotproperty.co.th/en/condos-for-sale/bangkok |
| `scrapedAt` | 2026-11-26T00:07:11.346618+00:00 | 2026-11-26T00:07:11.368884+00:00 | 2026-11-26T00:07:13.867801+00:00 |
| `geo` | {"lat":13.6919363,"lng":100.6081631} | {"lat":13.790541,"lng":100.5461021} | {"lat":13.7955988,"lng":100.5502715} |
| `org` | {"name":"Sansiri Public Co.,Ltd","id":"20719"} | {"name":"Sansiri Public Co.,Ltd","id":"20719"} | {"name":"Ananda Development Public Company Limited","id":"21489"} |
| `web` | {"website":null,"socials":["https://m.me/fazwazproperty","(hidden in sample)","… | {"website":null,"socials":["https://m.me/fazwazproperty","(hidden in sample)","… | {"website":null,"socials":["https://m.me/fazwazproperty","(hidden in sample)","… |
| `leadSource` | detail | detail | detail |
| `leadReveal` | visible | visible | visible |
| `leadAbsences` | {"social":"not_verified (enquirySettings.contactFormCta lists site platform cha… | {"social":"not_verified (enquirySettings.contactFormCta lists site platform cha… | {"social":"not_verified (enquirySettings.contactFormCta lists site platform cha… |
| `propertyTypeSlug` | condo | condo | condo |
| `floor` | 22 | 38 | 34 |
| `country` | Thailand | Thailand | Thailand |
| `furnitureStatus` | Fully Furnished | Fully Furnished | Unfurnished |
| `propertyOwnership` | Foreign Quota | Foreign Quota | Quota |
| `petPolicy` | Not Allowed | Not Allowed | Not Allowed |
| `listedBy` | Private Owner | Private Owner | Private Owner |
| `listedAt` | Apr 7, 2026 | Aug 3, 2026 | Sep 15, 2026 |
| `updatedAt` | Nov 23, 2026 | Nov 2, 2026 | Nov 19, 2026 |
| `unitCode` | U6171845 | U6003334 | U6776221 |
| `features` | ["Balcony","Microwave","TV"] | ["Garden Access","Balcony","Washing Machine","Microwave","TV","Air Conditioning… | ["Balcony","Washing Machine","TV","Bedroom","Bathroom"] |
| `isSale` | true | true | true |
| `isRental` | false | false | false |
| `camFee` | ฿1,788/mo | ฿1,399/mo | ฿2,333/mo |
| `totalViews` | 1409 | 2285 | 1093 |
| `localizedUrls` | {"en":"/en/ads/1-bedroom-condo-for-sale-in-the-line-sukhumvit-101-bang-chak-ban… | {"en":"/en/ads/1-bedroom-condo-for-sale-in-the-line-phahol-pradipat-phaya-thai-… | {"en":"/en/ads/2-bedroom-condo-for-sale-in-ideo-phaholyothin-chatujak-phaya-tha… |
| `addressCheck` | {"status":"ok","precision":"district","countryCode":"TH","distanceKm":1.31,"ref… | {"status":"ok","precision":"district","countryCode":"TH","distanceKm":1.2,"refe… | {"status":"ok","precision":"district","countryCode":"TH","distanceKm":1.89,"ref… |
| `videoCode` |  | h2Y4mnGv7Fk |  |

Thailand phones can belong to private owners; phones stay empty behind login on the Philippines, Malaysia and Vietnam sites. The sample hides Thailand phones.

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
Use the OpenData MCP server to collect Dot Property Listings data. Request: Country site: Thailand; City or area: bangkok; Sale or rent: For sale; Property type: Condos. Return up to 20 rows (one row per entity) as a table with these columns: id, uuid, url, source, sourceLayer, market, category, channel, title, descriptionTitle. Tell me how many rows were delivered and what they cost before showing them.
```

**Prompt to analyse the CSV**

```text
I attached a CSV export of Dot Property Listings (58 columns, one row per entity). Filter by bedroom and bathroom counts to compare similar homes. Compare prices for properties with similar indoor areas. Count listings by property type within one area. Use only the values in the file and point out empty columns instead of guessing. Note: Thailand phones can belong to private owners; phones stay empty behind login on the Philippines, Malaysia and Vietnam sites. The sample hides Thailand phones.
```

## n8n, Clay and Make

All three run `lentic_clockss/dot-property-th-scraper` with your Apify token; cap spending with `maxTotalChargeUsd`.

**Apify API**

```bash
curl -X POST "https://api.apify.com/v2/acts/lentic_clockss~dot-property-th-scraper/run-sync-get-dataset-items?maxTotalChargeUsd=1" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"market": "TH", "location": "bangkok", "channel": "BUY", "propertyType": "condos", "maxItems": 5, "scrapeDetails": true}'
```

**n8n**: Apify node ([integration docs](https://docs.apify.com/platform/integrations/n8n)) → *Run an Actor and get dataset* → Actor `lentic_clockss/dot-property-th-scraper` → paste the example input. Or the [n8n-nodes-opendata-actors](https://github.com/kaneliu120/n8n-nodes-opendata-actors) community node with *Max Total Charge (USD)* (`maxTotalChargeUsd`, default $1).

**Clay**: *Run Apify Actor* ([Clay × Apify](https://www.clay.com/integrations/data-provider/apify)); replace the `{{…}}` placeholder with a column reference.

```json
{
  "actorId": "lentic_clockss/dot-property-th-scraper",
  "input": {
    "market": "TH",
    "location": "bangkok",
    "channel": "BUY",
    "propertyType": "condos",
    "maxItems": 5,
    "scrapeDetails": true,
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

### How much does it cost to scrape Dot Property?

Pay-per-event pricing: **$0.005** per started GiB of memory (minimum one event; **$0.005** at 256 MB) plus per-row charges including platform usage:

| Apify plan | Start at 256 MB | Price per row | Price per 1,000 rows |
| --- | --- | --- | --- |
| Free | $0.005 | $0.003 | $3.00 |
| Starter | $0.005 | $0.003 | $3.00 |
| Scale | $0.005 | $0.0026 | $2.60 |
| Business | $0.005 | $0.0022 | $2.20 |
| Platinum | $0.005 | $0.002 | $2.00 |
| Diamond | $0.005 | $0.0016 | $1.60 |

`maxItems` applies per start URL or per market (default `70`; requests over `70` run in parts of `70`). Categories in one market share its allowance, and detail enrichment adds no extra row charge. Free runs cap at **200 rows** and **10 runs**; `maxTotalChargeUsd` limits total run spend. Three URLs of 50 rows on Free at 256 MB cost `$0.455`.

### Limitations

- Coverage is Thailand, the Philippines, Malaysia and Vietnam, not Indonesia, Singapore or unlisted developer allocations; developer price sheets are excluded.
- Enter one area as written in a Dot Property search address; filter bedroom counts in Excel after delivery.
- You can request 1 to 100,000 rows, with 200, 1,000 and 5,000 as presets; fewer arrive when fewer listings match.

- Singapore, Hong Kong, Laos, Cambodia, and Myanmar are not supported markets.
- Land is a sale category; serviced apartments are a rental category.
- `areaSlugs`, `sliceByArea`, `nationalSlice`, and `useGraphql` apply only to Thailand. Area expansion does not remove row or cost limits.
- Addresses are area-level. Thailand lister roles are not personal names. Thailand `org` is filled on about 60% of detail pages and is absent otherwise.
- One Thailand search query returns at most about 9,990–9,999 results; split large areas with `sliceByArea` or `nationalSlice`. Philippines, Malaysia, Vietnam, and Indonesia searches stop at 50 pages (about 1,250 results) per search URL.
- Philippines, Malaysia, Vietnam, and Indonesia phone numbers are login-gated and not collected. Photo, coordinate, and contact completeness varies by listing.

## FAQ

**What information is in the Dot Property listings file?**

Each row describes a property, with prices, room counts, indoor area and location. The country site is Thailand (TH), Philippines (PH), Malaysia (MY) or Vietnam (VN), with prices in THB, PHP, MYR or VND. Thailand rows give the lister's role and published phone, which may belong to a private owner. Other covered sites give agent or brand names, with phones empty behind login. Developer price sheets are excluded. The sample on this page shows the exact column names.

**How do I pick the country, city and sale or rent on a Dot Property order?**

Pick a Country site: Thailand, Philippines, Malaysia or Vietnam. Enter a City or area and choose For sale or For rent under Sale or rent. You can select a Property type such as Condos, Villas or Houses. To narrow by bedrooms, filter bedroom counts in Excel.

**Which countries does Dot Property data cover and which are left out?**

The file covers public listings on the four Dot Property portals for Thailand, the Philippines, Malaysia and Vietnam. Indonesia, Singapore and unlisted developer allocations are not included. You may request any whole number of rows from 1 to 100,000; 200, 1,000 and 5,000 are only presets. When fewer listings match the market and city than you asked for, you receive the ones that exist.

**Can I compare Bangkok condo sale prices using Dot Property listings?**

Yes. Order the Thailand country site, Bangkok as the location and sale listings, and add condos as the property type if you only want condos. Each row gives the total price in Thai baht with bedroom and bathroom counts and indoor area, so you can line up condos of similar size in a spreadsheet. The same approach works for Manila rentals or Kuala Lumpur properties.

**When will my Dot Property CSV be delivered?**

The Dot Property listings for your market and city are collected after payment. Most orders arrive within 24–48 hours of payment, and delivery happens within 72 hours at the latest; the finished CSV is downloaded from the order page. If the portal shows fewer matching listings than the rows you paid for, the amount for the missing rows is credited to your account balance automatically.

**Is it legal to scrape Dot Property?**

This Actor reads publicly accessible pages; you remain responsible for site terms and applicable data-protection law.

**Why did my run end as ABORTED?**

Timeout stops now finish SUCCEEDED with partial results. ABORTED occurs only on ungraceful user aborts; use Abort gracefully to retain rows and nextCursor .

**How many results can I get?**

Up to 2000 rows per URL or market via maxItems , bounded by available pages, Free-plan caps, and maxTotalChargeUsd .

**Why are some fields empty?**

Search cards carry fewer fields than detail pages, and not every listing supplies every attribute. Keep scrapeDetails enabled for detail fields and read leadAbsences for missing contact reasons.

**Why do `leadAbsences` reasons look different from earlier runs?**

Since 2026-11-13 08:44 UTC, reasons use standardized English codes ( gated , partial , not_verified , not_on_list_page ) replacing earlier localized labels. Thailand details expose only a role in person.role ; PH, MY, VN, and ID platform emails carry type: "platform" .

**Can I search several countries at once?**

Yes. Use markets with TH , PH , MY , VN , and ID , or market: "all" . Leave location empty to use each market's default area; one explicit location is applied across the selected markets.

**Will I get agent phone numbers and emails?**

Not for every listing. Thailand details can provide a visible phone number, and org names the developer or agency when the page shows one (about 60% of Thailand detail pages). Philippines, Malaysia, Vietnam, and Indonesia phone numbers sit behind a login form, so phones stays empty and leadAbsences gives the reason. An email with type: "platform" belongs to the platform, not the listing agent. Do not treat it as a personal contact.

## Related real estate sources

- [99.co Singapore Property Listings | Prices, Area & Type](ninetynine-co-sg.md)
- [Apartments.com Rentals | US & Canada Apartments & Houses](apartments-com.md)
- [Bayut Listings | UAE, Saudi Arabia, Egypt & Gulf Property](bayut-com.md)
- [Booli Sweden Homes | List Prices, Sold Prices & Agencies](booli-se.md)
- [Craigslist Housing | City Site Rentals & For-Sale Posts](craigslist-com.md)
- [Daft.ie Irish Listings | Ireland Residential Sale & Rent](daft-ie.md)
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
