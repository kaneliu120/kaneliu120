# realestate.com.au Listings | AU Sale, Rent & Sold Properties

**realestate.com.au 澳洲房源表｜租售与已售数据**

Real estate / 房产 · Source: realestate.com.au · Full web page: [https://kaneliu120.github.io/datasets/ealestate-com-au/](https://kaneliu120.github.io/datasets/ealestate-com-au/)

This page sells a CSV of public realestate.com.au residential listings, collected for the suburb and state you name and the for sale, for rent or recently sold status.

| | |
|---|---|
| Coverage | Australian real estate listings from realestate.com.au across sale, rent and sold properties with price and bedroom attributes, one row per entity. |
| Collection modes | Location search, Specific listing URLs |
| Row contract | 1 row = 1 entity. Each row is one public realestate.com.au listing for the Suburb and state you enter, such as Parramatta, NSW. |
| Output fields | 43 documented; free sample has 59 columns, collected 2026-11-26 |
| Order size | 1–100,000 rows per shop order (default 200) |

## Where to get it

| Channel | Link |
|---|---|
| OpenData Shop | [Order as CSV or Excel (English product page)](https://shop.opendata.best/products/realestate-au-listings) |
| OpenData Shop | [中文商品页](https://shop.opendata.best/products/realestate-au-listings?lang=zh) |
| Free sample | [Online sample preview](https://shop.opendata.best/samples/realestate-au-listings) |
| Free sample | [Download the sample CSV (no login)](https://shop.opendata.best/samples/realestate-au-listings.csv) |
| Claude | [Connect Claude to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-claude) |
| Gemini | [Connect Gemini CLI to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-gemini) |
| MCP gateway | [OpenAPI description of this source's MCP tool](https://ai.opendata.best/s/ealestate-com-au/openapi.json) |
| Apify Store | [Apify Actor realestate-com-au-scraper](https://apify.com/lentic_clockss/realestate-com-au-scraper) |
| x402 (USDC on Base) | [OpenAPI description, pay per row without an account](https://x402.opendata.best/s/ealestate-com-au/openapi.json) |
| RapidAPI | [RapidAPI listing (Global Real Estate Data team)](https://rapidapi.com/opendata-best-global-real-estate-data/api/realestate-com-au-australia-property-data) |
| APIHub.io gateway | [OpenAPI 3.0 description of the APIHub.io gateway](https://ah-ealestate-com-au.opendata.best/s/ealestate-com-au/openapi.json) |
| n8n | [n8n-nodes-opendata-actors (OpenData Catalog node, source ealestate-com-au)](https://www.npmjs.com/package/n8n-nodes-opendata-actors) |
| Wiki | [Encyclopedia article for this Actor / Worker](https://kaneliu120.github.io/wiki/actors/ealestate-com-au/) |
| Wiki | [Directory of all public Apify Actors and Workers](https://kaneliu120.github.io/wiki/apify-actors/) |
| Hugging Face | [Sample CSV on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/samples/realestate-au-listings.csv) |
| Hugging Face | [Product documentation on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/products/ealestate-com-au.md) |
| Web page | [https://kaneliu120.github.io/datasets/ealestate-com-au/](https://kaneliu120.github.io/datasets/ealestate-com-au/) |

MCP endpoint for this source: `https://ai.opendata.best/s/ealestate-com-au/mcp` · all sources: `https://ai.opendata.best/mcp` (MCP clients only).

x402 pay-per-call endpoint: `https://x402.opendata.best/s/ealestate-com-au/v1/search` (402 quote, USDC on Base).

## Overview

You get a file with one row per residential listing, read from public realestate.com.au pages for your chosen suburb and state.

You can compare the displayed price, property type, bedroom and bathroom counts and parking spaces. Addresses, land sizes and map positions help you compare locations. Photos, descriptions and listing links help you review the homes. Published agency and agent names, phone numbers and emails may be included.

The file covers homes for sale, for rent and recently sold across Australian states and territories.

### What the file contains

- **Home and location.** You can compare home types, room counts and parking alongside addresses, land sizes and map positions.
- **Prices and listing status.** You get the displayed price and sale or rental status, with sold prices and dates only when disclosed.
- **Photos and property details.** You can review photos, descriptions, property features and listing links, with inspection details when available.
- **Agents and agencies.** You get published agency and agent contacts when available.

### What does realestate.com.au Scraper do?

realestate.com.au Scraper collects residential listing data for property comparisons, rental research and agency monitoring. Each dataset row represents one listing, with `rowType` set to `listing`. Contact information and photos are attributes of that listing, not separately billed rows.

- **Location search:** enter `location` or `locations` and choose `listingType`.
- **Specific listings:** fill `detailUrls`; these take precedence over both location fields.
- **Sold listings:** set `listingType` to `sold` to collect recently sold properties with their sold price and date when shown.
- **Combined searches:** `both` collects sale and rent; `all` adds sold listings. These choices share the row limit for each location rather than multiplying it by channel.
- **Available contact data:** agent names, agency details, phone numbers and emails are included when returned by the source. No contact field is guaranteed.

### What data can you extract from realestate.com.au?

The following fields belong to listing rows. Empty values mean the information was unavailable in the collected data. Display prices remain text, so they can contain an auction notice or a price range rather than a number.

| Field | Description | Example |
| --- | --- | --- |
| `rowType` | Entity represented by this row. | `listing` |
| `listingId` | Source listing identifier. | `123456789` |
| `listingUrl` | Link to the listing. | `https://www.realestate.com.au/property-house-vic-richmond-123456789` |
| `name` | Listing address or available title. | `123 Example Street` |
| `listingType` | Sale, rent or sold channel. | `sale` |
| `status` | Normalized listing status. | `for_sale` |
| `propertyType` | Property category shown by the source. | `House` |
| `country` | Listing country. | `Australia` |
| `address` | Structured street, unit, locality, region and postal code. | `{"street":"123 Example Street","locality":"Richmond"}` |
| `suburb` | Suburb name. | `Richmond` |
| `state` | Australian state or territory abbreviation. | `VIC` |
| `zipCode` | Postcode. | `3121` |
| `geo` | Coordinates when available. | `{"lat":-37.82,"lng":145.00}` |
| `priceDisplay` | Advertised price, rent or sold-price text. | `$750 per week` |
| `soldPriceDisplay` | Separate sold-price text, when supplied. | `$900,000` |
| `soldDate` | Sold date, when supplied. | `2026-10-18` |
| `bondDisplay` | Rental bond text, when supplied. | `$3,000` |
| `availableDateDisplay` | Rental availability text, when supplied. | `Available now` |
| `listingStatus` | Source listing status, when supplied. | `Under offer` |
| `resultTier` | Listing placement tier (`1` exact, `2` surrounding). | `1` |
| `beds` | Bedroom count. | `3` |
| `baths` | Bathroom count. | `2` |
| `parking` | Parking-space count. | `1` |
| `landSize` | Land size text, when supplied. | `450 m²` |
| `buildingSize` | Building size text, when supplied. | `180 m²` |
| `propertyFeatures` | Listed property features, when supplied. | `["Air conditioning"]` |
| `featuresGeneral` | Grouped general features, when supplied. | `null` |
| `constructionStatus` | New or established build status, when supplied. | `established` |
| `statementOfInformation` | Statement of information details, when supplied. | `null` |
| `childListingFlags` | Flags for listings inside a project, when supplied. | `null` |
| `agencyListingId` | The agency's own listing reference, when supplied. | `EX-1234` |
| `authority` | Agency name. | `Example Property Agency` |
| `person` | First available agent's identifier, name and role. | `{"id":"1001","name":"Jane Doe","role":"Agent"}` |
| `org` | Agency name, identifier and logo URL. | `{"name":"Example Property Agency","id":"EXAMPLE","logo":null}` |
| `listingCompany` | Agency details as shown on the listing. | `{"name":"Example Property Agency"}` |
| `phones` | Available phone numbers and classifications. | `[{"value":"+1 555 0100","type":"mobile"}]` |
| `emails` | Available agent or agency email addresses. | `[{"value":"name@example.com","type":"agent"}]` |
| `web` | Available agency website and social links. | `{"website":null,"socials":[]}` |
| `imageUrl` | Main listing image URL, when supplied. | `null` |
| `description` | Listing description, when supplied. | `Example listing description` |
| `inspections` | Inspection information, when supplied. | `null` |
| `nearbySchools` | Nearby schools when `includeSchools` is on. | `[{"schoolName":"Example Primary School","distanceKm":0.6}]` |
| `leadAbsences` | Reasons for missing contact fields. | `{}` |

The row also retains `fullAddress` for consumers that need a single address string. Agent and media attribute lists are capped at 50 entries each; they are not complete directories or photo archives.

### How to scrape realestate.com.au

1. Open realestate.com.au Scraper in Apify Console.
2. Enter an Australian suburb and state, such as `Richmond, VIC`, in `location`.
3. Choose a listing type and set `maxResults` to `3` for a small first run.
4. Click **Start** and wait for the run to finish.
5. Open the dataset to export rows or read them through the API.

An empty input starts an example search for `Melbourne, VIC`, limited to 3 sale listings. This is a normal billed run, not a free preview. Filling a target field selects search or specific-listing collection automatically; there is no mode field to configure.

#### Location search

Use `location` for one place, or `locations` for several. If only `locations` is filled, its first entry becomes the main location. If both are filled, the main location is included with the additional locations. Include a state abbreviation to distinguish suburbs with the same name.

#### Specific listing URLs

Use `detailUrls` to skip location searches, even if the form still contains its example location. Accepted links belong to realestate.com.au, including subdomains, and start with `/property-`, `/sold/property-` or `/project/`. Use links with a numeric listing ID at the end. Agency profiles, agent profiles and search-result URLs are not accepted here. Acceptance of a project URL does not guarantee project data is available.

### What you can do with it

- Filter by bedroom count to compare similarly sized homes.
- Compare displayed prices for homes in the same suburb.
- Sort by parking spaces to find homes with more parking.

### Why use this realestate.com.au scraper?

- **Row-based billing:** the result charge applies to delivered listing rows, not attempted pages.
- **Partial delivery:** A run that reaches its timeout delivers the rows collected so far and gives you a cursor to continue.
- **Comparable fields:** sale, rental and sold listings use the same core columns.
- **No invented contacts:** missing source information stays empty rather than being guessed.
- **Several locations:** collect a small comparison across suburbs in one run.
- **No extra setup:** fill in the input and start the run.

## 中文说明

每条是按你填写的“城区和州”（如 Parramatta, NSW）查询的一套 realestate.com.au 公开房源。选择“房源类型”，可选“房产类型”，比较出售、出租或近期成交住房。

你会得到一份文件，每条是一套住宅房源，来自所选城区和州的 realestate.com.au 公开页面。

你可以比较页面显示的价格、房产类型、卧室数、卫生间数和车位数。地址、土地面积和地图位置方便比较地点；照片、介绍和房源链接方便进一步了解住房。文件可能包含公开的中介机构及经纪人名称、电话和邮箱。

文件覆盖澳大利亚各州和领地的出售、出租及近期成交住房。

- **住房与位置**：可比较住房类型、房间数、车位、地址、土地面积和地图位置。
- **价格与房源状态**：包含页面显示的价格及出售或出租状态，成交价和日期仅在披露时出现。
- **照片与房产详情**：可查看照片、介绍、房产特点、房源链接，以及可获取的看房信息。
- **经纪人与中介**：可获取时会包含已公开的中介机构和经纪人联系方式。

**用法**

- 按卧室数筛选，比较大小相近的住房。
- 比较同一城区住房的页面显示价格。
- 按车位数排序，查找停车空间更多的住房。

**限制**

- 填写城区和 2 或 3 个字母的州缩写，不要填邮编。
- 成交价仅在披露时出现，已成交房源没有日期范围筛选。
- 不含 Domain.com.au 等其他澳大利亚房产网站、业主或房东私人联系方式，也不会代发咨询。
- 可订购 1 到 100,000 条，预设为 200、1,000 和 5,000 条。

## Input parameters

All 17 parameters of the Apify Actor `lentic_clockss/realestate-com-au-scraper` (from its input schema).

| Parameter | Title | Type | Default / allowed | What it does |
|---|---|---|---|---|
| `location` | Location | string | — | Australian suburb or city and state, such as Melbourne, VIC. Leave all targets empty for an example search of up to 3 rows; ignored when detailUrls is filled. |
| `locations` | Extra locations | array | — | Additional Australian locations, or the only location field for a multi-location search. Ignored when detailUrls is filled. |
| `detailUrls` | Detail URLs (optional) | array | — | Property or project listing links on realestate.com.au with paths starting /property-, /sold/property- or /project/ and ending in a numeric listing ID. Location searches are skipped; agent, agency and search-result links are not accepted. |
| `maxResults` | Max results per location or URL | integer | default `70`; 1–500 | Maximum rows per location or detail URL: default 70, with larger requests collected in parts of 70 and the whole run limited by your maximum charge. Free Apify plan: up to 200 rows per run and 10 runs of this Actor, as set by the developer. |
| `listingType` | Listing type | string | default `"sale"`; one of `sale`, `rent`, `sold`, `both`, `all` | Choose sale, rent, sold, sale plus rent, or all three channels; combined channels share each location's row limit. An unknown value is ignored and falls back to sale. |
| `propertyTypes` | Property types | array | default `[]` | Optional search filters such as house, apartment, townhouse, land, rural or retire. Leave empty for all supported property types. |
| `minBeds` | Min bedrooms | integer | 0–10 | Minimum bedrooms, from 0 to 10. Reversed minimum and maximum bedroom values are swapped. |
| `maxBeds` | Max bedrooms | integer | 0–10 | Maximum bedrooms, from 0 to 10. Leave unset for no maximum bedroom filter. |
| `minPrice` | Min price | integer | 0–… | Minimum search price in AUD. Reversed minimum and maximum price values are swapped. |
| `maxPrice` | Max price | integer | 0–… | Maximum search price in AUD. Leave unset for no maximum price filter. |
| `maxPages` | Max pages | integer | default `1`; 1–50 | Compatibility setting from 1 to 50; it does not limit pagination in normal Actor searches. Use maxResults to limit rows. |
| `enrichDetails` | Enrich from detail pages | boolean | default `true` | Compatibility setting with no effect on current default collection. Available agent and agency contacts are included without changing this setting. |
| `includeSchools` | Include nearby schools | boolean | default `false` | Add nearby schools to each listing row when the source lists them. Off by default; it does not add extra rows. |
| `useLexaDetails` | Read full listing details | boolean | default `false` | Read each listing's detail data for extra fields such as land size, building size, features and statement of information. Off by default; runs can take longer when it is on. |
| `failover` | Collection fallback (compatibility) | boolean | default `true` | Compatibility setting with no effect on current default collection. Leave it at its default value. |
| `workerBaseUrl` | Developer test setting | string | default `""` | Leave empty. Used only by the developer for testing. |
| `cursor` | Continue from cursor | string | — | Continue a run that stopped at its time limit or was aborted gracefully: paste RUN_SUMMARY.nextCursor from that run and keep the rest of the input the same. A cursor works once and is valid for 6 hours. Usually leave empty. |

### Example input

**Example input**

```json
{
  "location": "Richmond, VIC",
  "listingType": "rent",
  "propertyTypes": [
    "apartment"
  ],
  "minBeds": 2,
  "maxResults": 3
}
```

**Example input**

```json
{
  "detailUrls": [
    "https://www.realestate.com.au/property-house-vic-richmond-123456789"
  ],
  "maxResults": 1
}
```

## Output fields

| Field | Type | Title | Description |
|---|---|---|---|
| `listingId` | string |  |  |
| `listingUrl` | string |  |  |
| `name` | string |  |  |
| `rowType` | string \| null |  |  |
| `listingType` | string \| null |  |  |
| `type` | string \| null |  |  |
| `propertyType` | string \| null |  |  |
| `status` | string \| null |  |  |
| `listingStatus` | string \| null |  |  |
| `resultTier` | integer \| string \| null |  |  |
| `priceDisplay` | string \| null |  |  |
| `soldPriceDisplay` | string \| null |  |  |
| `soldDate` | string \| null |  |  |
| `bondDisplay` | string \| null |  |  |
| `availableDateDisplay` | string \| null |  |  |
| `suburb` | string \| null |  |  |
| `state` | string \| null |  |  |
| `zipCode` | string \| number \| null |  |  |
| `beds` | number \| null |  |  |
| `baths` | number \| null |  |  |
| `parking` | number \| null |  |  |
| `landSize` | string \| number \| null |  |  |
| `buildingSize` | string \| number \| null |  |  |
| `constructionStatus` | string \| null |  |  |
| `agencyListingId` | string \| null |  |  |
| `country` | string |  |  |
| `authority` | string \| null |  |  |
| `address` | object \| string \| null |  |  |
| `geo` | object \| null |  |  |
| `person` | object \| null |  |  |
| `org` | object \| null |  |  |
| `listingCompany` | object \| null |  |  |
| `phones` | array \| null |  |  |
| `emails` | array \| null |  |  |
| `web` | object \| null |  |  |
| `propertyFeatures` | array \| null |  |  |
| `featuresGeneral` | object \| array \| null |  |  |
| `statementOfInformation` | object \| string \| null |  |  |
| `childListingFlags` | object \| array \| null |  |  |
| `nearbySchools` | array \| null |  |  |
| `leadSource` | string \| null |  |  |
| `leadReveal` | string \| null |  |  |
| `leadAbsences` | object \| null |  |  |

## Sample preview

All 3 rows of the free sample, one column per line; personal contact columns removed and emails masked. [Full sample CSV](https://shop.opendata.best/samples/realestate-au-listings.csv)

| Column | Row 1 | Row 2 | Row 3 |
|---|---|---|---|
| `rowType` | listing | listing | listing |
| `name` | 58 Fitzgerald Road | 15/51-53 Station Rd | 61 Station St |
| `type` | house | unit | house |
| `status` | for_sale | for_sale | for_sale |
| `country` | Australia | Australia | Australia |
| `authority` | LJ Hooker Parramatta \| Granville \| Guildford \| Merrylands - | Laing + Simmons Auburn \| Lidcombe - AUBURN | Laing + Simmons Auburn \| Lidcombe - AUBURN |
| `listingId` | 152782576 | 151090264 | 151090408 |
| `propertyId` | 152782576 | 151090264 | 151090408 |
| `listingType` | sale | sale | sale |
| `address` | {"street":"58 Fitzgerald Road","unit":null,"locality":"Ermington","region":"NSW… | {"street":"51-53 Station Rd","unit":"15","locality":"Auburn","region":"NSW","po… | {"street":"61 Station St","unit":null,"locality":"Guildford","region":"NSW","po… |
| `fullAddress` | 58 Fitzgerald Road, Ermington NSW 2115 | 15/51-53 Station Rd, Auburn NSW 2144 | 61 Station St, Guildford NSW 2161 |
| `suburb` | Ermington | Auburn | Guildford |
| `city` | Ermington | Auburn | Guildford |
| `state` | NSW | NSW | NSW |
| `zipCode` | 2115 | 2144 | 2161 |
| `priceDisplay` | Guide $2100000 - $2300000 | Price Guide $625,000 | Price Guide $1,620,000 - $1,670,000 |
| `soldPriceDisplay` |  |  |  |
| `beds` | 5 | 3 | 5 |
| `baths` | 3 | 1 | 2 |
| `parking` | 7 | 1 | 4 |
| `studies` |  |  |  |
| `buildingSize` |  |  |  |
| `landSize` | 599 m² | 104 m² | 968 m² |
| `propertyType` | house | unit | house |
| `propertyTypeId` | house | unit | house |
| `latitude` | -33.8058228 | -33.84675513 | -33.85778708 |
| `longitude` | 151.06700455 | 151.03762559 | 150.98548813 |
| `listingUrl` | https://www.realestate.com.au/property-house-nsw-ermington-152782576 | https://www.realestate.com.au/property-unit-nsw-auburn-151090264 | https://www.realestate.com.au/property-house-nsw-guildford-151090408 |
| `imageUrl` | https://i3.au.reastatic.net/800x600/9424df68f8bc0337d95bd25278af18d98da50a4d815… | https://i3.au.reastatic.net/800x600/4174a51cfb492eb46ddcd30bddbcbd330b5f82ccb35… | https://i3.au.reastatic.net/800x600/13d912480274a6acbf97be441f01d7686452bdc718c… |
| `description` | Set on a generous 598.9m² block, this brand-new freestanding residence offers s… | A wonderful opportunity for a first home or an attractive investment is this ge… | Positioned in a quiet no through road on a huge block of land 967.5 sqm with 20… |
| `productDepth` | signature | signature | signature |
| `bondDisplay` |  |  |  |
| `availableDateDisplay` |  |  |  |
| `inspections` | [{"dateDisplay":"Inspection Today","startTimeDisplay":"5:00 PM","endTimeDisplay… |  |  |
| `auction` |  |  |  |
| `listingCompany` | {"name":"LJ Hooker Parramatta \| Granville \| Guildford \| Merrylands - ","id":"PJ… | {"name":"Laing + Simmons Auburn \| Lidcombe - AUBURN","id":"VNWFXA","agencyId":"… | {"name":"Laing + Simmons Auburn \| Lidcombe - AUBURN","id":"VNWFXA","agencyId":"… |
| `listers` | [{"mobilePhoneNumber":"(hidden in sample)","website":"http://www.ljhooker.com.a… | [{"mobilePhoneNumber":"(hidden in sample)","website":"http://www.lsre.com.au/au… | [{"mobilePhoneNumber":"(hidden in sample)","website":"http://www.lsre.com.au/au… |
| `media` | {"images":[{"server":"https://i3.au.reastatic.net","name":"photo","uri":"/8586b… | {"images":[{"server":"https://i3.au.reastatic.net","name":"photo","uri":"/517ab… | {"images":[{"server":"https://i3.au.reastatic.net","name":"photo","uri":"/2c75b… |
| `badge` |  |  |  |
| `listingMetrics` |  |  |  |
| `scrapedAt` | 2026-11-26T00:07:12.086154+00:00 | 2026-11-26T00:07:12.086154+00:00 | 2026-11-26T00:07:12.086154+00:00 |
| `source` | realestate.com.au | realestate.com.au | realestate.com.au |
| `streetAddress` | 58 Fitzgerald Road | 15/51-53 Station Rd | 61 Station St |
| `raw` | {"id":"152782576","listingId":"152782576","propertyType":{"id":"house","display… | {"id":"151090264","listingId":"151090264","propertyType":{"id":"unit","display"… | {"id":"151090408","listingId":"151090408","propertyType":{"id":"house","display… |
| `resultTier` | 1 | 1 | 1 |
| `agencyListingId` | 1P19935 | L21183866 | L12486969 |
| `constructionStatus` | established | established | established |
| `propertyFeatures` | [{"features":["Garage: 2","Open Spaces: 5"],"section":"outdoor","label":"Outdoo… | [{"features":["Garage: 1"],"section":"outdoor","label":"Outdoor Features"}] | [{"features":["Open Spaces: 4"],"section":"outdoor","label":"Outdoor Features"}] |
| `featuresGeneral` | {"bedrooms":5,"bathrooms":3,"parkingSpaces":7} | {"bedrooms":3,"bathrooms":1,"parkingSpaces":1} | {"bedrooms":5,"bathrooms":2,"parkingSpaces":4} |
| `childListingFlags` | {"isExternalChildListing":false,"isInternalChildListing":false,"isLinkedExterna… | {"isExternalChildListing":false,"isInternalChildListing":false,"isLinkedExterna… | {"isExternalChildListing":false,"isInternalChildListing":false,"isLinkedExterna… |
| `advertising` | {"region":"nsw_parramatta___greater_region","priceRange":"020S"} |  |  |
| `calculator` | {"_links":{"logoPng":{"href":"https://visualidentity.cachefly.net/realestate.co… | {"_links":{"logoPng":{"href":"https://visualidentity.cachefly.net/realestate.co… | {"_links":{"logoPng":{"href":"https://visualidentity.cachefly.net/realestate.co… |
| `geo` | {"lat":-33.8058228,"lng":151.06700455} | {"lat":-33.84675513,"lng":151.03762559} | {"lat":-33.85778708,"lng":150.98548813} |
| `org` | {"name":"LJ Hooker Parramatta \| Granville \| Guildford \| Merrylands -","id":"PJT… | {"name":"Laing + Simmons Auburn \| Lidcombe - AUBURN","id":"VNWFXA","logo":{"ima… | {"name":"Laing + Simmons Auburn \| Lidcombe - AUBURN","id":"VNWFXA","logo":{"ima… |
| `web` | {"website":"http://www.ljhooker.com.au/granville","socials":[]} | {"website":"http://www.lsre.com.au/auburn","socials":[]} | {"website":"http://www.lsre.com.au/auburn","socials":[]} |
| `leadSource` | search | search | search |
| `leadReveal` | visible | visible | visible |
| `leadAbsences` | {"socials":"not_verified (social links are not read from realestate.com.au list… | {"socials":"not_verified (social links are not read from realestate.com.au list… | {"socials":"not_verified (social links are not read from realestate.com.au list… |
| `addressCheck` | {"status":"ok","precision":"postal","countryCode":"AU","distanceKm":1.76,"refer… | {"status":"ok","precision":"address","countryCode":"AU","distanceKm":0,"referen… | {"status":"ok","precision":"address","countryCode":"AU","distanceKm":0,"referen… |

Undisclosed sold prices stay empty; the sample hides personal contact details rather than changing what listings publish.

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
Use the OpenData MCP server to collect realestate.com.au Listings data. Request: Suburb and state: Parramatta, NSW; Listing type: For sale. Return up to 20 rows (one row per entity) as a table with these columns: name, type, status, country, authority, listingId, propertyId, listingType, address, fullAddress. Tell me how many rows were delivered and what they cost before showing them.
```

**Prompt to analyse the CSV**

```text
I attached a CSV export of realestate.com.au Listings (59 columns, one row per entity). Filter by bedroom count to compare similarly sized homes. Compare displayed prices for homes in the same suburb. Sort by parking spaces to find homes with more parking. Use only the values in the file and point out empty columns instead of guessing. Note: Undisclosed sold prices stay empty; the sample hides personal contact details rather than changing what listings publish.
```

## n8n, Clay and Make

All three run `lentic_clockss/realestate-com-au-scraper` with your Apify token; cap spending with `maxTotalChargeUsd`.

**Apify API**

```bash
curl -X POST "https://api.apify.com/v2/acts/lentic_clockss~realestate-com-au-scraper/run-sync-get-dataset-items?maxTotalChargeUsd=1" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"location": "Richmond, VIC", "listingType": "rent", "propertyTypes": ["apartment"], "minBeds": 2, "maxResults": 3}'
```

**n8n**: Apify node ([integration docs](https://docs.apify.com/platform/integrations/n8n)) → *Run an Actor and get dataset* → Actor `lentic_clockss/realestate-com-au-scraper` → paste the example input. Or the [n8n-nodes-opendata-actors](https://github.com/kaneliu120/n8n-nodes-opendata-actors) community node with *Max Total Charge (USD)* (`maxTotalChargeUsd`, default $1).

**Clay**: *Run Apify Actor* ([Clay × Apify](https://www.clay.com/integrations/data-provider/apify)); replace the `{{…}}` placeholder with a column reference.

```json
{
  "actorId": "lentic_clockss/realestate-com-au-scraper",
  "input": {
    "location": "{{Location}}",
    "listingType": "rent",
    "propertyTypes": [
      "apartment"
    ],
    "minBeds": 2,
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
- x402: $0.003 per delivered row in USDC on Base.

### How much does it cost to scrape realestate.com.au?

The Actor uses pay-per-event pricing: a start event costs **$0.005**, plus the price of each delivered row. Start billing is one event per GB of allocated memory, with a minimum of one event. At the default **256 MB**, the start fee is **$0.005**. Platform usage is included in these prices.

| Apify plan | Price per row | Price per 1,000 rows |
| --- | --- | --- |
| Free | $0.003 | $3.00 |
| Starter | $0.0027 | $2.70 |
| Scale | $0.0024 | $2.40 |
| Business | $0.0021 | $2.10 |
| Platinum | $0.0021 | $2.10 |
| Diamond | $0.0021 | $2.10 |

- `maxResults` applies to each location or detail URL. Its default is 70; larger requests are collected in parts of 70, up to the input maximum of 500.
- The Free Apify plan allows up to 200 rows per run and 10 runs of this Actor. These are developer-set limits. Paid plans remove this trial run-count limit.
- The whole run is limited by **Maximum cost per run**, named `maxTotalChargeUsd` in the API. A low spending limit can reduce delivery below the requested row count.
- The Apify Free plan includes **$5.00** in monthly usage credit (about **1,666 rows** at `$0.003` per row across Free-plan runs capped at 200 rows per run).

Example: two locations with `maxResults: 5` can deliver 10 rows. On the Free plan at 256 MB, 10 × $0.003 + $0.005 = **$0.035**. Fewer delivered rows mean a smaller row charge; the start fee is separate.

### Limitations

- Enter a suburb and two- or three-letter state abbreviation without a postcode.
- Sold prices appear only if disclosed, and there is no date-window filter for sold listings.
- Other Australian portals, including Domain.com.au, private homeowner or landlord contacts and inquiries on your behalf are excluded.
- You can order 1 to 100,000 rows, with 200, 1,000 and 5,000 as presets.

- Supported URLs do not guarantee an active or returned listing.
- Agent profiles, agency directories, map-pin dumps and full New Homes inventories are not supported modes.
- Empty verified filter matches can finish as **SUCCEEDED** with 0 rows (start fee applies).
- Contact details and sold prices are never fabricated when absent.
- `enrichDetails` and `failover` are legacy flags; use `useLexaDetails` and `includeSchools` for extra detail lookups.
- Un-graceful aborts discard undelivered rows; use **Abort gracefully** to retain collected rows and a cursor.

## FAQ

**What information is in the realestate.com.au listings file?**

Each row describes a residential listing with its address, home type and sale or rental status. You can compare the displayed price, room counts and parking, then review photos and listing links. Sold prices and dates appear only when disclosed; undisclosed prices stay empty. Published agency and agent contacts may be included, but homeowner and landlord contacts are excluded. The sample on this page shows the exact column names.

**How do I order realestate.com.au listings for a suburb and state?**

Name the Australian suburb and state, for example Bondi in NSW, or a suburb in VIC or QLD, and the listing type: For sale, For rent or Recently sold. The order form asks for the suburb and state, such as Parramatta, NSW, the listing type and, if you like, one or more property types.

**Does the realestate.com.au file include sold prices and other portals?**

Recently sold listings can be ordered, but sold prices appear only where realestate.com.au discloses them. Coverage is public residential listings across Australian states and territories; listings from other Australian portals are not included. You can order any whole number of rows from 1 to 100,000, with 200, 1,000 and 5,000 as presets.

**Can I get recently sold homes in Brisbane from realestate.com.au?**

Yes. Order Brisbane City, QLD with the listing type Recently sold and the number of rows you want. Each row gives the displayed price, room counts, parking and home type, so you can compare sold homes of similar size. Melbourne inner-city rentals are ordered the same way with For rent.

**How long does a realestate.com.au order take?**

realestate.com.au listings for your suburb and status are collected after payment. Most orders arrive within 24–48 hours of payment and all within 72 hours; download the CSV from the order page. If the suburb has fewer for sale, for rent or sold listings than the rows you paid for, the amount for the missing rows is credited to your account balance automatically.

**Is it legal to scrape realestate.com.au?**

Public availability is not blanket permission to collect or reuse data. Check the site's terms and data-protection law; agent names and contacts may be personal data needing a lawful basis. Seek legal advice if unsure.

**Why did my run end as ABORTED?**

Runs no longer pause as ABORTED when the timeout is too short; they end SUCCEEDED with partial results, as described above. ABORTED means the run was aborted. Use Abort gracefully to keep the rows collected so far and get a cursor.

**How many results can I get?**

Request 1–500 rows per input, subject to matches, the spending limit and trial caps. A maximum is not a promised count. Combined channels share each location's limit, so small requests may not reach every channel.

**Why are some fields empty?**

Listings differ in what they disclose. Search rows already carry landSize , bondDisplay , availableDateDisplay , soldDate , and statementOfInformation when returned by the source; buildingSize , extra features, or school lists may require useLexaDetails or includeSchools . Photos, coordinates, emails, and phones can be absent—check leadAbsences for missing contact explanations.

**Why do `leadAbsences` reasons look different from earlier runs?**

Rows since 2026-11-13 09:47 UTC use English leadAbsences explanations ( not_verified (...) ), including socials , absent web , and incomplete soldDetail on sold stubs; earlier runs stored Chinese JSON-escaped strings ( "\u672c\u7ad9\u65e0" etc.). Compare which fields are empty rather than the reason wording.

**Why can a sold price appear only in priceDisplay?**

priceDisplay holds any advertised or sold display price; soldPriceDisplay is populated on sold rows when sold pricing is present.

**Can I scrape commercial property or Flatmates?**

No. This Actor only covers residential realestate.com.au listings, not realcommercial.com.au or Flatmates.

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
