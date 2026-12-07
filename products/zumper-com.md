# Zumper US Rental Listings | Rent Ranges, Beds & Phones

**Zumper 美国租房房源｜租金区间、卧室与电话**

Real estate / 房产 · Source: zumper.com · Full web page: [https://kaneliu120.github.io/datasets/zumper-com/](https://kaneliu120.github.io/datasets/zumper-com/)

A spreadsheet of Zumper rental listings for one US city, one row per listing or building, with rent range, size, pet policy and leasing phone where shown.

| | |
|---|---|
| Coverage | US Zumper rental apartments, building fees, neighborhoods and home sale listings by city, one row per entity. |
| Collection modes | City search, Specific listing URLs |
| Row contract | 1 row = 1 entity. Each row is one Zumper rental listing or building for the US city and state you enter. |
| Output fields | 49 documented; free sample has 51 columns, collected 2026-11-27 |
| Order size | 1–100,000 rows per shop order (default 200) |

## Where to get it

| Channel | Link |
|---|---|
| OpenData Shop | [Order as CSV or Excel (English product page)](https://shop.opendata.best/products/zumper-rentals) |
| OpenData Shop | [中文商品页](https://shop.opendata.best/products/zumper-rentals?lang=zh) |
| Free sample | [Online sample preview](https://shop.opendata.best/samples/zumper-rentals) |
| Free sample | [Download the sample CSV (no login)](https://shop.opendata.best/samples/zumper-rentals.csv) |
| Claude | [Connect Claude to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-claude) |
| Gemini | [Connect Gemini CLI to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-gemini) |
| MCP gateway | [OpenAPI description of this source's MCP tool](https://ai.opendata.best/s/zumper-com/openapi.json) |
| Apify Store | [Apify Actor us-real-estate-scraper](https://apify.com/lentic_clockss/us-real-estate-scraper) |
| x402 (USDC on Base) | [OpenAPI description, pay per row without an account](https://x402.opendata.best/s/zumper-com/openapi.json) |
| RapidAPI | [RapidAPI listing (Global Real Estate Data team)](https://rapidapi.com/opendata-best-global-real-estate-data/api/zumper-us-rentals-and-property-listings) |
| APIHub.io gateway | [OpenAPI 3.0 description of the APIHub.io gateway](https://ah-zumper-com.opendata.best/s/zumper-com/openapi.json) |
| n8n | [n8n-nodes-opendata-actors (OpenData Catalog node, source zumper-com)](https://www.npmjs.com/package/n8n-nodes-opendata-actors) |
| Wiki | [Encyclopedia article for this Actor / Worker](https://kaneliu120.github.io/wiki/actors/zumper-com/) |
| Wiki | [Directory of all public Apify Actors and Workers](https://kaneliu120.github.io/wiki/apify-actors/) |
| Hugging Face | [Sample CSV on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/samples/zumper-rentals.csv) |
| Hugging Face | [Product documentation on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/products/zumper-com.md) |
| Web page | [https://kaneliu120.github.io/datasets/zumper-com/](https://kaneliu120.github.io/datasets/zumper-com/) |

MCP endpoint for this source: `https://ai.opendata.best/s/zumper-com/mcp` · all sources: `https://ai.opendata.best/mcp` (MCP clients only).

x402 pay-per-call endpoint: `https://x402.opendata.best/s/zumper-com/v1/search` (402 quote, USDC on Base).

## Overview

You get a file with one row per rental listing or building, read from public Zumper search and listing pages for your chosen US city and state.

You can compare advertised rent and bedroom ranges, bathroom counts and floor area. Building names, addresses, neighborhoods and map positions help you compare locations. Photos, amenities, pet rules and listing links help you review rentals. Published leasing phones and managing agency names may be included.

Coverage includes United States rental listings.

### What the file contains

- **Rentals and neighborhoods.** You get building names, addresses and neighborhoods, with map positions, photos and listing links.
- **Rent ranges and room sizes.** You can compare advertised rent and bedroom ranges, bathroom counts and floor area across rental listings or buildings.
- **Amenities and pet rules.** You can review listed amenities and whether pets are allowed, alongside property descriptions.
- **Leasing contacts.** Published leasing phones and managing agencies may be included.

### What does Zumper Scraper do?

Zumper Scraper collects property listings from `zumper.com` in the United States. The same Actor also accepts Zillow inputs for sale and recently sold listings. Both sources use one dataset, with `source` identifying where each row came from.

- **City search:** enter a city and state in `location`. Zumper rentals are selected by default.
- **Listing URLs:** fill `startUrls` to collect specific properties instead of searching a city.
- **Sale listings:** select `zillow` in `sites` and choose `sale` or `sold` in `listingType`.
- **Mixed search:** select both sites and set `listingType` to `any`. One location's row allowance is shared between them.
- **Detail enrichment:** enabled by default; adds available details to the same listing row, not a separate billed row.

This is a listing collection tool, not a property valuation service or a complete ownership register.

### What data can you extract from Zumper?

Each row describes a listing or a rental building. A building may advertise a range of rents and bedroom counts. Availability varies by source and property; these examples are illustrative, not a promise that every field will be filled.

| Field | Description | Example |
| --- | --- | --- |
| `source` | Source site | `zumper` |
| `listingId` | Source listing identifier | `12345678` |
| `listingUrl` | Link to the property page | `https://www.zumper.com/apartment-buildings/p123456/example-property` |
| `propertyName` | Building or property name | `Example Apartments` |
| `address` | Structured street, city, state, ZIP and country | `{"street":"123 Example Street","locality":"Tucson","region":"AZ"}` |
| `city` | City shown for the listing | `Tucson` |
| `state` | State | `AZ` |
| `zipCode` | ZIP code | `85701` |
| `price` | Sale price or minimum monthly rent in USD | `1500` |
| `priceMax` | Upper end of an advertised rent range | `1800` |
| `beds` | Bedroom count or minimum in a range | `1` |
| `bedsMax` | Maximum bedroom count in a range | `2` |
| `baths` | Bathroom count | `1.5` |
| `sqft` | Floor area in square feet | `850` |
| `propertyType` | Source property category | `Apartment` |
| `status` | Listing status | `For Rent` |
| `geo` | Latitude and longitude | `{"lat":32.22,"lng":-110.97}` |
| `imageUrl` | Representative photo URL | `https://example.com/property.jpg` |
| `images` | Available photo URLs | `["https://example.com/property.jpg"]` |
| `amenities` | Listed facilities and features | `["Parking","Pool"]` |
| `petsAllowed` | Published pet-policy flag | `true` |
| `rating` | Rating supplied by the source | `8.7` |
| `phones` | Phone values, contact types and normalized numbers | `[{"value":"+1 202 555 0100","type":"leasing","e164":"+12025550100"}]` |
| `emails` | Available email contacts; Zumper currently leaves this empty | `[]` |
| `person` | Available contact name and role | `{"name":"Jane Doe","role":null}` |
| `org` | Brokerage or property organization | `{"name":"Example Property Management"}` |
| `web` | Available property website and social links | `{"website":"https://example.com","socials":[]}` |
| `leadAbsences` | Reasons contact fields are missing | `{"emails":"gated (Check availability/Apply lead form)"}` |
| `scrapedAt` | Run timestamp in UTC | `2026-10-24T10:00:00Z` |

Absence reasons indicate when a contact field is unavailable on the site or remains unverified. Empty contact fields are not verified contact details.

### How to scrape Zumper

1. Open Zumper Scraper in Apify Console. A free Apify account is enough to try it.
2. Enter a city and state in `location`, such as `Tucson, AZ`.
3. Set `maxResults` to `5` for a small first run.
4. Click **Start** and wait for the run to finish.
5. Open the dataset and download the rows, or read them through the API.

Empty input starts an example run for `Tucson, AZ`, using the input form's sample values and a limit of 3 rows. Normal start and row charges still apply. Filling `location` selects search; filling `startUrls` selects direct listing collection. No separate mode field is needed.

#### City search

Use one US city and state per run. For rentals, keep `sites` as `["zumper"]` and `listingType` as `rent`. Add price filters if needed. Start broadly before narrowing the search: a limit requests up to that many rows, not a guaranteed number of matches.

For Zillow sale listings, choose `["zillow"]` and `sale`; use `sold` for recently sold listings. With both sites selected, `rent` selects only Zumper, while `sale` and `sold` select only Zillow. Choose `any` to include both.

#### Specific listing URLs

Paste property detail URLs into `startUrls` and include their sites in `sites`. These URLs take priority over `location`. Repeated URLs are deduplicated without regard to letter case. A Zumper detail URL normally produces one property row, not one row per apartment unit in the building. Replace example URLs with current listings before running.

### What you can do with it

- Sort by price to see the cheapest buildings first.
- Filter by bedroom count, property type and pet rules to match your needs.
- Compare lowest and highest advertised rents across buildings.

### Why use this Zumper scraper?

- **Pay per delivered row.** Listing detail enrichment does not create an additional row charge.
- **Comparable columns.** Source, price, size and address fields can be used together across rental and sale results.
- **Traceable listings.** Property links let you check the source before relying on a price or contacting an agent.
- **Visible input decisions.** Read `INPUT_REPORT` to see whether a filter was ignored.
- **Partial delivery.** When one selected site fails and another returns rows, those returned rows can still be delivered; inspect `ERROR_SUMMARY` for failures. A run that reaches its timeout delivers the rows collected so far and gives you a cursor to continue.
- **No proxy setup.** You do not need to set up proxies.

## 中文说明

每条是你填写的美国城市和州内的一条 Zumper 租房房源或一个楼盘。可选填月租上下限和“最少卧室数”，比较公布的租金范围、住宅大小和宠物规定。

你会得到一份文件，每条是一条租房房源或一个出租楼盘，来自你所选美国城市和州的 Zumper 公开搜索页及房源页面。

你可以比较公布的租金范围、卧室数范围、浴室数和房屋面积。楼盘名称、地址、社区和地图位置方便比较地点。照片、设施、宠物规定和房源链接帮助你查看出租住宅。可能包含已公布的招租电话和管理机构名称。

覆盖美国的租房房源。

- **租房与社区**：你会得到楼盘名称、地址和社区，以及地图位置、照片和房源链接。
- **租金范围与房屋大小**：你可以比较各租房房源或楼盘公布的租金范围、卧室数范围、浴室数和面积。
- **设施与宠物规定**：你可以查看所列设施、是否允许宠物，以及房产介绍。
- **招租联系方式**：可能包含已公布的招租电话和管理机构信息。

**用法**

- 按价格从低到高排序，先看租金较低的楼盘。
- 按卧室数、房产类型和宠物规定筛选，匹配你的需求。
- 比较各楼盘公布的最低和最高租金。

**限制**

- 仅覆盖美国租房，不提供表单中的房产类型筛选或粘贴房源链接下单。
- 楼盘记录汇总各户型，而非逐套可租房源。
- 另一种搜索方式可能返回超出租金或卧室数限制的记录，请在文件中核对这些信息。
- 不包含邮箱、产权和税务记录以及估值；可订购 1 至 100,000 条，默认 200 条。

## Input parameters

All 15 parameters of the Apify Actor `lentic_clockss/us-real-estate-scraper` (from its input schema).

| Parameter | Title | Type | Default / allowed | What it does |
|---|---|---|---|---|
| `location` | Location | string | — | City and state to search, e.g. 'Tucson, AZ' or 'Phoenix, AZ'. Fill in this or Start URLs. If both are empty, the run collects a few example listings for Tucson, AZ. |
| `startUrls` | Start URLs (detail mode) | array | — | Listing detail URLs from zillow.com or zumper.com to scrape directly. When filled, search is skipped and Location is ignored. |
| `maxResults` | Max results per input | integer | default `70`; 1–500 | Maximum listing rows for the location or for each start URL. Zillow and Zumper share one location's allowance. The whole run also stops at your maximum total charge. Free Apify plan: up to 200 rows per run and 10 runs. |
| `sites` | Sites to search | array | default `["zumper"]` | Sites to scrape. Zillow supports For Sale and Recently Sold; Zumper supports For Rent. When both are selected, the listing type automatically chooses the compatible site. |
| `listingType` | Listing type | string | default `"rent"`; one of `any`, `sale`, `rent`, `sold` | Filter by listing type. 'For Sale' and 'Recently Sold' use Zillow; 'For Rent' uses Zumper. If no selected site offers this type, the filter is skipped. |
| `propertyType` | Property type | string | default `"any"`; one of `any`, `house`, `condo`, `townhouse`, `apartment`, `land` | Request a property category for searches. Leave as Any to avoid this filter; support can vary by source. |
| `minPrice` | Min price ($) | integer | 0–… | Minimum sale price or monthly rent in USD for searches. Optional. |
| `maxPrice` | Max price ($) | integer | 0–… | Maximum sale price or monthly rent in USD for searches. Optional. |
| `scrapeDetails` | Scrape detail pages | boolean | default `true` | Add available detail-page information to search rows. If enrichDetails is also supplied, its value takes precedence; set both switches to false to disable search enrichment. |
| `enrichDetails` | Enrich with details | boolean | default `true` | Add available detail-page information, including contact fields, to search rows. This setting takes precedence over scrapeDetails when both are supplied. |
| `includeFees` | Include fee details | boolean | default `false` | Zumper location searches only. Add a fee breakdown for the first few listings, each as its own row with rowType 'fee'. Each row is charged like a listing. |
| `includeBuildings` | Include building details | boolean | default `false` | Zumper location searches only. Add building details for the first few listings, each as its own row with rowType 'building'. Each row is charged like a listing. |
| `includeHoods` | Include neighborhoods | boolean | default `false` | Zumper location searches only. Add the neighborhoods inside the searched location, each as its own row with rowType 'hood'. Each row is charged like a listing. |
| `includePhones` | Include phone numbers | boolean | default `true` | Include leasing phone numbers on Zumper dataset rows. Turn off to strip phone and phones fields while preserving all other listing data. |
| `cursor` | Continue from cursor | string | — | Continue a run that stopped at its time limit or was aborted gracefully: paste RUN_SUMMARY.nextCursor from that run and keep the rest of the input the same. A cursor works once and is valid for 6 hours. Usually leave empty. |

### Example input

**Example input**

```json
{
  "location": "Tucson, AZ",
  "sites": [
    "zumper"
  ],
  "listingType": "rent",
  "maxPrice": 2000,
  "maxResults": 5
}
```

**Example input**

```json
{
  "location": "Austin, TX",
  "sites": [
    "zillow"
  ],
  "listingType": "sale",
  "propertyType": "house",
  "maxResults": 5
}
```

**Example input**

```json
{
  "startUrls": [
    "https://www.zumper.com/apartment-buildings/p123456/example-property"
  ],
  "sites": [
    "zumper"
  ],
  "maxResults": 1
}
```

## Output fields

| Field | Type | Title | Description |
|---|---|---|---|
| `source` | string \| null | Source site |  |
| `listingId` | string \| null | Listing ID |  |
| `address` | object | Address (lead) |  |
| `phones` | array | Phone numbers (lead) |  |
| `emails` | array | Email addresses (lead) |  |
| `geo` | object | Geo coordinates (lead) |  |
| `person` | object | Contact person (lead) |  |
| `org` | object | Organization / brokerage (lead) |  |
| `web` | object | Website / socials (lead) |  |
| `leadSource` | string \| null | Lead source (search/detail/entity) |  |
| `leadReveal` | string \| null | Lead reveal (visible/click/xhr/gated/absent) |  |
| `leadAbsences` | object | Lead absences (reasons for null lead fields) |  |
| `city` | string \| null | City |  |
| `state` | string \| null | State / region |  |
| `zipCode` | string \| null | ZIP / postal code |  |
| `country` | string \| null | Country |  |
| `price` | integer \| null | Price | Monthly rent floor. Search rows carry the building's lowest unit rent; with detail enrichment the price, priceMax and price text all come from the detail payload together. |
| `priceText` | string \| null | Price text |  |
| `priceMax` | integer \| null | Maximum price |  |
| `pricePerSqm` | number \| null | Price per sqm |  |
| `currency` | string \| null | Currency |  |
| `beds` | integer \| null | Bedrooms |  |
| `bedsMax` | integer \| null | Maximum bedrooms |  |
| `baths` | number \| null | Bathrooms |  |
| `bathsMax` | number \| null | Maximum bathrooms |  |
| `rooms` | number \| null | Rooms |  |
| `sqft` | integer \| null | Square feet |  |
| `sqm` | number \| null | Square meters |  |
| `propertyType` | string \| null | Property type |  |
| `propertyName` | string \| null | Property name |  |
| `status` | string \| null | Listing status |  |
| `yearBuilt` | integer \| null | Year built |  |
| `latitude` | number \| null | Latitude |  |
| `longitude` | number \| null | Longitude |  |
| `listingUrl` | string \| null | Listing URL |  |
| `imageUrl` | string \| null | Image URL |  |
| `daysOnMarket` | integer \| null | Days on market |  |
| `phone` | string \| null | Phone |  |
| `neighborhood` | string \| null | Neighborhood |  |
| `rating` | number \| null | Rating |  |
| `petsAllowed` | boolean \| null | Pets allowed |  |
| `amenities` | array \| null | Amenities |  |
| `description` | string \| null | Description |  |
| `agencyName` | string \| null | Agency name |  |
| `isPrivateOwner` | boolean \| null | Private owner |  |
| `floor` | string \| null | Floor |  |
| `balcony` | boolean \| null | Balcony |  |
| `garden` | boolean \| null | Garden |  |
| `scrapedAt` | string \| null | Scraped at |  |

## Sample preview

All 3 rows of the free sample, one column per line; personal contact columns removed and emails masked. [Full sample CSV](https://shop.opendata.best/samples/zumper-rentals.csv)

| Column | Row 1 | Row 2 | Row 3 |
|---|---|---|---|
| `listingId` | 64196674 | 64196803 | 64197548 |
| `listingIdType` | listing | listing | listing |
| `buildingId` | 357604 | 359424 | 1906532 |
| `listingType` | rent | rent | rent |
| `name` | The Blackwood | Woodlawn Terrace | Regents Park |
| `type` | Apartment Complex | Apartment Complex | Apartment Complex |
| `status` | For Rent | For Rent | For Rent |
| `country` | United States | United States | United States |
| `authority` | zumper.com | zumper.com | zumper.com |
| `source` | zumper.com | zumper.com | zumper.com |
| `address` | {"street":"S Blackstone Ave","unit":null,"locality":"Chicago","region":"IL","po… | {"street":"S Woodlawn Ave","unit":null,"locality":"Chicago","region":"IL","post… | {"street":"S East End Ave","unit":null,"locality":"Chicago","region":"IL","post… |
| `suburb` | Hyde Park | Kenwood | Kenwood |
| `city` | Chicago | Chicago | Chicago |
| `state` | IL | IL | IL |
| `zipCode` | 60615 | 60615 | 60615 |
| `neighborhood` | Hyde Park | Kenwood | Kenwood |
| `price` | 1595 | 1140 | 1875 |
| `priceDisplay` | $1,595/mo | $1,140/mo | $1,875/mo |
| `priceMax` | 2370 | 1799 | 3510 |
| `beds` | 1 | 1 | 1 |
| `bedsMax` | 2 | 2 | 3 |
| `baths` | 1 | 1 | 1 |
| `bathsMax` | 2 | 1 | 3 |
| `sqft` | 450 | 547 | 715 |
| `propertyType` | Apartment Complex | Apartment Complex | Apartment Complex |
| `propertyName` | The Blackwood | Woodlawn Terrace | Regents Park |
| `yearBuilt` | 1929 | 1924 |  |
| `latitude` | 41.800675 | 41.808623 | 41.803854 |
| `longitude` | -87.590668 | -87.597351 | -87.585319 |
| `listingUrl` | https://www.zumper.com/apartment-buildings/p16277/the-blackwood-hyde-park-chica… | https://www.zumper.com/apartment-buildings/p14979/woodlawn-terrace-kenwood-chic… | https://www.zumper.com/apartment-buildings/p289649/regents-park-kenwood-chicago… |
| `imageUrl` | https://img.zumpercdn.com/894277268/1280x960?auto=format | https://img.zumpercdn.com/894278305/1280x960?auto=format | https://img.zumpercdn.com/894287412/1280x960?auto=format |
| `images` | ["https://img.zumpercdn.com/894277268/1280x960?auto=format","https://img.zumper… | ["https://img.zumpercdn.com/894278305/1280x960?auto=format","https://img.zumper… | ["https://img.zumpercdn.com/894287412/1280x960?auto=format","https://img.zumper… |
| `daysOnMarket` | 0 | 0 | 0 |
| `amenities` | ["Elevator","Residents Lounge","Bike Storage","Onsite Laundry","Dry Cleaning Se… | ["Storage","Bike Storage","Onsite Laundry","Close to Major Highways","Gated Acc… | ["Onsite Laundry","Concierge Service","Fitness Center","Package Service","Resid… |
| `rating` | 9.9 | 9.9 | 9.6 |
| `feedName` | yardi | yardi | yardi |
| `providerUrl` |  |  |  |
| `external` |  |  |  |
| `isPad` | false | false | false |
| `description` | Originally one of Chicago’s most elegant 1920's hotels, The Blackwood high-rise… | In the true spirit of early 20th century Hyde Park architecture, the central fo… | Regents Park is a luxury high-rise lakefront apartment community conveniently l… |
| `agencyName` | Mac Properties | Mac Properties | Fernwood Property Management |
| `petsAllowed` | true | true | true |
| `businessHours` | ["mon 8 am-6 pm","tue 8 am-6 pm","wed 8 am-6 pm","thu 8 am-6 pm","fri 8 am-6 pm… | ["mon 8 am-6 pm","tue 8 am-6 pm","wed 8 am-6 pm","thu 8 am-6 pm","fri 8 am-6 pm… | ["mon 8 am-6 pm","tue 8 am-6 pm","wed 8 am-6 pm","thu 8 am-6 pm","fri 8 am-6 pm… |
| `scrapedAt` | 2026-11-27T01:13:49.436694+00:00 | 2026-11-27T01:13:49.436694+00:00 | 2026-11-27T01:13:49.436694+00:00 |
| `geo` | {"lat":41.800675,"lng":-87.590668} | {"lat":41.808623,"lng":-87.597351} | {"lat":41.803854,"lng":-87.585319} |
| `org` | {"name":"The Blackwood","id":"357604"} | {"name":"Woodlawn Terrace","id":"359424"} | {"name":"Regents Park","id":"1906532"} |
| `web` | {"website":"http://www.macapartments.com/property/The-Blackwood?utm_source=zump… | {"website":"http://www.macapartments.com/property/Woodlawn-Terrace?utm_source=z… | {"website":"http://www.macapartments.com/property/Regents-Park?utm_source=zumpe… |
| `leadSource` | detail | detail | detail |
| `leadReveal` | visible | visible | visible |
| `leadAbsences` | {"emails":"gated (Check availability/Apply lead form)","socials":"not_verified … | {"emails":"gated (Check availability/Apply lead form)","socials":"not_verified … | {"emails":"gated (Check availability/Apply lead form)","socials":"not_verified … |
| `addressCheck` | {"status":"ok","precision":"street","countryCode":"US","distanceKm":1.81,"refer… | {"status":"ok","precision":"street","countryCode":"US","distanceKm":1.26,"refer… | {"status":"ok","precision":"street","countryCode":"US","distanceKm":2.19,"refer… |

Building rows summarize floor-plan rent ranges rather than unit availability; emails, ownership records, tax records and valuations are not included.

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
Use the OpenData MCP server to collect Zumper US Rental Listings data. Request: US city and state: Tucson, AZ; Minimum bedrooms: 2; Maximum monthly rent (US dollars): 2000. Return up to 20 rows (one row per entity) as a table with these columns: listingId, listingIdType, buildingId, listingType, name, type, status, country, authority, source. Tell me how many rows were delivered and what they cost before showing them.
```

**Prompt to analyse the CSV**

```text
I attached a CSV export of Zumper US Rental Listings (51 columns, one row per entity). Sort by price to see the cheapest buildings first. Filter by bedroom count, property type and pet rules to match your needs. Compare lowest and highest advertised rents across buildings. Use only the values in the file and point out empty columns instead of guessing. Note: Building rows summarize floor-plan rent ranges rather than unit availability; emails, ownership records, tax records and valuations are not included.
```

## n8n, Clay and Make

All three run `lentic_clockss/us-real-estate-scraper` with your Apify token; cap spending with `maxTotalChargeUsd`.

**Apify API**

```bash
curl -X POST "https://api.apify.com/v2/acts/lentic_clockss~us-real-estate-scraper/run-sync-get-dataset-items?maxTotalChargeUsd=1" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"location": "Tucson, AZ", "sites": ["zumper"], "listingType": "rent", "maxPrice": 2000, "maxResults": 5}'
```

**n8n**: Apify node ([integration docs](https://docs.apify.com/platform/integrations/n8n)) → *Run an Actor and get dataset* → Actor `lentic_clockss/us-real-estate-scraper` → paste the example input. Or the [n8n-nodes-opendata-actors](https://github.com/kaneliu120/n8n-nodes-opendata-actors) community node with *Max Total Charge (USD)* (`maxTotalChargeUsd`, default $1).

**Clay**: *Run Apify Actor* ([Clay × Apify](https://www.clay.com/integrations/data-provider/apify)); replace the `{{…}}` placeholder with a column reference.

```json
{
  "actorId": "lentic_clockss/us-real-estate-scraper",
  "input": {
    "location": "{{Location}}",
    "sites": [
      "zumper"
    ],
    "listingType": "rent",
    "maxPrice": 2000,
    "maxResults": 5
  }
}
```

**Make**: Apify *Run an Actor* ([integration docs](https://docs.apify.com/platform/integrations/make)) with *Run synchronously* → *Get Dataset Items* (`defaultDatasetId`) → Google Sheets / CRM.

## Pricing, billing and limits

- One delivered row = one billable unit on every channel. A confirmed empty result, an input error, a source failure or a timeout creates no billable rows.
- OpenData Shop: first 1,000 rows $5.00 per 1,000, additional rows $3.00 per 1,000, $1.00 minimum. Missing rows are credited to your account balance automatically ([refund policy](https://shop.opendata.best/pages/refund)).
- Apify: $0.003 per delivered row (Free plan) plus a $0.005 start event per GB of memory.
- MCP gateway: $0.005 per delivered row (prepaid OpenData balance).
- x402: $0.003 per delivered row in USDC on Base.

### How much does it cost to scrape Zumper?

The Actor uses pay-per-event pricing: a start event plus each row written to the dataset. Platform usage is included in these prices.

The start event costs $0.005 per GB of allocated memory, with a minimum of one event. At the default 512 MB, the start charge is $0.005.

| Apify plan | Price per row | Price per 1,000 rows |
| --- | --- | --- |
| Free | $0.003 | $3.00 |
| Starter | $0.0027 | $2.70 |
| Scale | $0.0024 | $2.40 |
| Business | $0.0021 | $2.10 |
| Platinum | $0.0021 | $2.10 |
| Diamond | $0.0021 | $2.10 |

`maxResults` defaults to 70 and allows up to 500 rows per input. A location's allowance is split across selected sites: with both sites and `listingType: "any"`, a limit of 5 allocates 3 rows to the first site and 2 to the second. An unused share is not automatically reassigned.

Each distinct detail URL is an input, but one URL does not guarantee multiple rows. The Free plan allows up to 200 rows per run and 10 runs of this Actor. The whole run also stops at the **Maximum cost per run** you set in run options (`maxTotalChargeUsd` in the API).

Example: one location returning 50 rows on the Free plan at 512 MB costs 50 × $0.003 + $0.005 = **$0.155**. Fewer delivered rows mean fewer row charges; an empty dataset does not remove the start charge.

- The Apify Free plan includes **$5.00** in monthly usage credit (about **1,666 rows** at `$0.003` per row across Free-plan runs capped at 200 rows per run).

### Limitations

- Only US rentals are covered, without property-type form filters or pasted listing-link orders.
- Building rows summarize floor plans rather than unit-by-unit availability.
- An alternative search route may return rows outside your rent or bedroom limits, so verify those details in the file.
- Emails, ownership and tax records and valuations are excluded; you can order 1 to 100,000 rows, with 200 as the default.

- No guarantee of complete city inventory, a fixed completion time or a requested number of matches.
- Rental building rows can summarize several unit types; they are not an apartment-by-apartment availability list.
- Listing availability, prices and contact details can change. Check the linked property page before acting.
- Price and property filters are search settings, not guarantees about direct URL results or every source response.
- No ownership verification, tax records, valuation estimates or historical transaction database.
- A plain (not graceful) abort stops the run immediately and delivers nothing.

## FAQ

**What information is in the Zumper rentals file?**

Each row describes a rental listing or building with its address, amenities, pet rules and listing link. You can compare lowest and highest advertised rents, bedroom ranges, bathrooms and floor area. Published leasing phones and managing agency details may be included. The sample on this page shows the exact column names.

**What do I enter to order Zumper listings for a city?**

Enter a US city and state, for example Tucson, AZ. You can narrow the search by minimum and maximum monthly rent and a minimum number of bedrooms. Then choose how many rows you want; 200 is the default and the presets are only shortcuts.

**Does Zumper data cover rentals outside the US or unit availability?**

No. Coverage is United States rental listings visible in public Zumper search; other countries are out of scope. A building row sums up several floor plans with a rent range and is not a unit-by-unit availability list. Emails, ownership records, tax records and valuation estimates are not included. An order can ask for 1 to 100,000 rows.

**How can I run a rent survey of one city with Zumper data?**

Order rentals in the city and sort by the lowest advertised rent to compare buildings. Review floor area alongside rent ranges rather than assuming every floor plan has the same size. For a shortlist, order Tucson, AZ with at least 2 bedrooms, then filter by property type and pet rules. Published leasing phones help you contact property managers.

**How long does a Zumper rentals order take to deliver?**

The rental listings are searched live on Zumper after you order. Most files are ready within 24–48 hours of payment and every order is delivered within 72 hours; download it from the order page. If the city has fewer matching listings than the rows you paid for, the amount for the missing rows goes back to your account balance automatically.

**Is it legal to scrape Zumper?**

This Actor is intended for public listing data. You are responsible for checking the site's terms and applicable data protection law. Processing personal data requires a lawful basis; a publicly visible phone number is not permission for unsolicited outreach.

**Why did my run end as ABORTED?**

Runs no longer pause as ABORTED when the timeout is too short; they end SUCCEEDED with partial results, as described above. ABORTED means the run was aborted. Use Abort gracefully to keep the rows collected so far and get a cursor.

**How many results can I get?**

Request 1–500 rows per input. One location shares its allowance across sites. Actual delivery also depends on available listings, the Free-plan limits and your maximum run cost.

**Why are some fields empty?**

Listings expose different details. Missing values can be null or empty; leadAbsences explains some contact gaps. Zumper emails and social links are currently empty. Detail enrichment does not guarantee contact information.

**Why do `leadAbsences` reasons look different from earlier runs?**

Since 13 November 2026, leadAbsences reasons are English codes with a short note (for example not_verified (no phone parsed) ); earlier runs returned Chinese-language text. Zillow rows switched the same day; the Zillow Group Scraper FAQ lists their earlier values. Filter on the code before the parenthesis.

**Can I collect rentals and sale listings together?**

Yes. Set sites to ["zillow", "zumper"] and listingType to any . Compare source and status before treating a sale price as monthly rent.

**Can I search outside the United States?**

This Actor documents US inputs only. Canadian and European coverage is not offered here, even where the source site has listings in those markets.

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

_Generated 2026-11-30 from the live shop catalog, the Actor schemas and README, and the channel configs. Every link returned HTTP 200 when generated._
