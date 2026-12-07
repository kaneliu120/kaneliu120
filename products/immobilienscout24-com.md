# ImmoScout24 & Fotocasa Listings | Prices, Rooms & Area

**ImmoScout24 与 Fotocasa 房源｜价格、房间数与面积**

Real estate / 房产 · Source: immobilienscout24.de · Full web page: [https://kaneliu120.github.io/datasets/immobilienscout24-com/](https://kaneliu120.github.io/datasets/immobilienscout24-com/)

A spreadsheet of public ImmoScout24 listings from the German and Austrian sites, or Fotocasa listings for Spain, collected for the city, country site and sale or rent channel you name.

| | |
|---|---|
| Coverage | Real estate listings from ImmoScout24 Germany and Austria plus Spanish partner portals for sale and rent, one row per entity. |
| Collection modes | Location search, Search and listing URLs |
| Markets (2) | Fotocasa, Habitaclia |
| Row contract | 1 row = 1 entity. Each row is one property listing from ImmoScout24 in Germany or Austria, or Fotocasa in Spain. |
| Output fields | 50 documented; free sample has 84 columns, collected 2026-11-26 |
| Order size | 1–100,000 rows per shop order (default 200) |

## Where to get it

| Channel | Link |
|---|---|
| OpenData Shop | [Order as CSV or Excel (English product page)](https://shop.opendata.best/products/immoscout24-listings) |
| OpenData Shop | [中文商品页](https://shop.opendata.best/products/immoscout24-listings?lang=zh) |
| Free sample | [Online sample preview](https://shop.opendata.best/samples/immoscout24-listings) |
| Free sample | [Download the sample CSV (no login)](https://shop.opendata.best/samples/immoscout24-listings.csv) |
| Claude | [Connect Claude to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-claude) |
| Gemini | [Connect Gemini CLI to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-gemini) |
| MCP gateway | [OpenAPI description of this source's MCP tool](https://ai.opendata.best/s/immobilienscout24-com/openapi.json) |
| Apify Store | [Apify Actor immobilienscout24-scraper](https://apify.com/lentic_clockss/immobilienscout24-scraper) |
| x402 (USDC on Base) | [OpenAPI description, pay per row without an account](https://x402.opendata.best/s/immobilienscout24-com/openapi.json) |
| RapidAPI | [RapidAPI listing (Regional Property Data team)](https://rapidapi.com/opendata-best-regional-property-data/api/immoscout24-germany-austria-and-spain) |
| APIHub.io gateway | [OpenAPI 3.0 description of the APIHub.io gateway](https://ah-immobilienscout24-com.opendata.best/s/immobilienscout24-com/openapi.json) |
| n8n | [n8n-nodes-opendata-actors (OpenData Catalog node, source immobilienscout24-com)](https://www.npmjs.com/package/n8n-nodes-opendata-actors) |
| Wiki | [Encyclopedia article for this Actor / Worker](https://kaneliu120.github.io/wiki/actors/immobilienscout24-com/) |
| Wiki | [Directory of all public Apify Actors and Workers](https://kaneliu120.github.io/wiki/apify-actors/) |
| Hugging Face | [Sample CSV on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/samples/immoscout24-listings.csv) |
| Hugging Face | [Product documentation on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/products/immobilienscout24-com.md) |
| Web page | [https://kaneliu120.github.io/datasets/immobilienscout24-com/](https://kaneliu120.github.io/datasets/immobilienscout24-com/) |

MCP endpoint for this source: `https://ai.opendata.best/s/immobilienscout24-com/mcp` · all sources: `https://ai.opendata.best/mcp` (MCP clients only).

x402 pay-per-call endpoint: `https://x402.opendata.best/s/immobilienscout24-com/v1/search` (402 quote, USDC on Base).

## Overview

You get a file with one row per property, read from public ImmoScout24 or Fotocasa listings.

You can read about each property and its neighborhood, with addresses, photos and listing links. You can compare room counts and living space with sale prices or published rent, including base and total rent where published. You can see details such as construction year, energy rating and whether a balcony or elevator is listed. You can see agency details and contact names; phones are included when the site shows it and can be empty, while emails stay empty.

German and Austrian listings come from ImmoScout24, and Spanish listings come from Fotocasa.

### What the file contains

- **Properties and neighborhoods.** You can read about each property and its neighborhood, with addresses, photos and listing links.
- **Prices and living space.** You can compare room counts and living space with sale prices or published rent, including base and total rent where published.
- **Building details.** You can see details such as construction year, energy rating and whether a balcony or elevator is listed.
- **Agencies and public contacts.** You can see agency details and contact names; phones are included when the site shows it and can be empty, while emails stay empty.

### What does ImmoScout24 Scraper do?

ImmoScout24 Scraper collects public property listings from four portals in three countries. Each dataset row represents one listing. Use the rows for price comparisons, investment screening, agency research, or scheduled snapshots of a local market.

- **Germany:** `country: "DE"` selects ImmobilienScout24.de.
- **Austria:** `country: "AT"` selects ImmobilienScout24.at.
- **Spain:** `country: "ES"` selects Fotocasa; `country: "HABITACLIA"` selects Habitaclia.
- **Sale or rent:** choose `channel: "BUY"` or `channel: "RENT"` for a location search.
- **Detail enrichment:** `scrapeDetails` is on by default for Germany, Austria, and Fotocasa. It adds information to the same listing row, without extra billed rows. Habitaclia search results already include structured contact and address fields, and your `scrapeDetails` setting is kept as given.

### What data can you extract from ImmoScout24?

Fields depend on the portal and listing. Empty values mean the information was not available; a row does not guarantee a complete address or contact details.

| Field | Description | Example |
| --- | --- | --- |
| `id` | Portal listing identifier | `123456789` |
| `url` | Listing link | `https://www.immobilienscout24.de/expose/123456789` |
| `source` | Portal identifier | `immobilienscout24` |
| `country` | Country code; both Spanish portals return `ES` | `DE` |
| `market` | Spanish portal, when applicable | `fotocasa` |
| `channel` | Sale or rental category | `BUY` |
| `propertyTypeRequested` | Category requested in the input | `apartment` |
| `rowType` | Row kind, when emitted | `listing` |
| `realEstateType` | Property type reported for the listing | `APARTMENT_BUY` |
| `title` | Listing headline | `Example apartment in Berlin` |
| `priceAmount` | Numeric advertised price | `396000` |
| `priceFormatted` | Display price text | `396.000 €` |
| `priceOnRequest` | Present only when the listing withholds a numeric price | `true` |
| `baseRent` | Base rent, when published | `1200` |
| `totalRent` | Total rent, when published | `1450` |
| `rentScaleWarning` | Note when rent figures may not be comparable, only when emitted | `null` |
| `rooms` | Advertised room count | `3` |
| `livingSpace` | Area in square metres; some categories use another published area | `75` |
| `city` | City or locality | `Berlin` |
| `zipCode` | Postal code | `10115` |
| `quarter` | District or neighbourhood | `Mitte` |
| `address` | Structured address; hidden parts remain empty | `{"locality":"Berlin","country":"DE"}` |
| `geo` | Published coordinates, when available | `{"lat":52.52,"lng":13.405}` |
| `geoCode` | Portal geo code, only when emitted | `null` |
| `realtorCompanyName` | Agency name | `Example Agency` |
| `contactName` | Published contact name | `Jane Doe` |
| `phones` | Available phone entries | `[{"value":"+1 555 0100","type":"mobile"}]` |
| `emails` | Available email entries | `[{"value":"name@example.com","type":"contact"}]` |
| `description` | Listing description, when available | `Example property description` |
| `constructionYear` | Published year of construction | `1998` |
| `publishDate` | Publication date, when the portal shows it | `2026-11-20` |
| `images` | Listing image URLs | `[]` |
| `tags` | Listing features or labels | `[]` |
| `scrapedAt` | Collection timestamp | `2026-10-24T00:00:00+00:00` |

### How to scrape ImmoScout24

1. Open ImmoScout24 Scraper in Apify Console.
2. Enter `location`, paste links into `startUrls`, or list IDs in `listingIds`. For a location outside Germany, select `country` too.
3. Choose the sale/rental channel and property category. The form prefills `maxItems` with `10` for a first run.
4. Click **Start** and wait for completion.
5. Download the dataset or read it through the API.

An empty input starts a 10-row example: apartments for sale in Berlin, billed normally. If you select another country without a target, the example uses Wien for Austria or Madrid for Spain. Filling one target field selects the corresponding search approach automatically; there is no `mode` field.

#### Location search

Enter a city, region, or district with its city in `location`, such as `Berlin`, `Bayern`, or `Kreuzberg, Berlin`. The Actor uses `country`, `market`, `channel`, and `propertyType` to choose the search. Existing location paths such as `berlin/berlin` are also accepted.

#### Search and listing URLs

Use `startUrls` for portal search links or supported listing links. A search URL takes precedence over `location` and supplies its own search filters. The link's portal determines the market. Keep each run's links on one portal; do not assume a mixed-country list creates separate country searches. For Habitaclia, use search URLs rather than individual listing pages. Switzerland (`immoscout24.ch`) is not supported.

### What you can do with it

- Compare base rent and total rent for similarly sized apartments.
- Group by neighborhood to compare rent and living space.
- Filter by room count to compare similar properties.

### Why use this ImmoScout24 scraper?

- **Pay per delivered row.** Listing charges apply to rows written to the dataset, not pages attempted.
- **Keep delivered results.** A run that reaches its timeout delivers the rows collected so far and gives you a cursor to continue.
- **Leave gaps visible.** Unavailable fields stay empty rather than becoming invented prices or contacts.
- **Use several inputs.** Supply multiple links, each with its own `maxItems` allowance, within the run's cost limit.
- **No proxy setup.** Nothing to configure.

## 中文说明

每条是德国或奥地利 ImmoScout24 的一个房源，或西班牙 Fotocasa 的一个房源。选择“国家”“城市”和“租房或买房”，还可设置“房产类型”和“最小居住面积（m²）”。

你会得到一份文件，每条对应一处房产，内容来自 ImmoScout24 或 Fotocasa 的公开房源。

你可以了解房产及所在街区，查看地址、照片和房源链接。可以将房间数、居住面积与售价或公开租金对比，包括公开列出的基本租金和总租金。还可查看建筑年份、能效等级，以及是否列有阳台或电梯等详情。文件含中介详情和联系人姓名；电话仅在网站展示时提供，也可能为空，邮箱则保持为空。

德国和奥地利房源来自 ImmoScout24，西班牙房源来自 Fotocasa。

- **房产与街区**：你可以了解每处房产及其所在街区，查看地址、照片和房源链接。
- **价格与居住面积**：你可以将房间数、居住面积与售价或公开租金对比，包括公开列出的基本租金和总租金。
- **建筑详情**：你可以查看建筑年份、能效等级，以及是否列有阳台或电梯等详情。
- **中介与公开联系方式**：你可以查看中介详情和联系人姓名；电话仅在网站展示时提供，也可能为空，邮箱则保持为空。

**用法**

- 比较面积相近公寓的基本租金和总租金。
- 按街区分组，比较租金与居住面积。
- 按房间数筛选，比较相似房产。

**限制**

- 城市必须属于所选国家；填写其他国家的城市不会返回记录。
- 不含未公开挂牌房产和需登录才能查看的 MieterPlus 房东联系方式。
- 未公开的详情和邮箱保持为空；公开联系人姓名和电话可能出现。
- 可选择 1 至 100,000 条，200、1,000 和 5,000 为预设条数；匹配房产较少时，收到的条数也较少。

## Input parameters

All 20 parameters of the Apify Actor `lentic_clockss/immobilienscout24-scraper` (from its input schema).

| Parameter | Title | Type | Default / allowed | What it does |
|---|---|---|---|---|
| `startUrls` | Start URLs | array | — | Search or listing URLs from immobilienscout24.de, immobilienscout24.at, fotocasa.es, or habitaclia.com; subdomains are accepted. Search URLs take precedence over location and select the portal; use search URLs for Habitaclia. |
| `location` | Location | string | — | Place name, such as Berlin, Kreuzberg, Berlin, Wien, or Madrid; existing location paths are also accepted. Leave all target fields empty for a 10-row example in Berlin, or Wien or Madrid when another country is selected. |
| `listingIds` | Listing IDs | array | — | Optional portal listing or expose IDs to collect directly, one per line. Used when no start URLs are supplied. |
| `country` | Country / market | string | default `"DE"`; one of `DE`, `AT`, `ES`, `HABITACLIA` | Choose DE for Germany, AT for Austria, ES for Fotocasa in Spain, or HABITACLIA for Habitaclia in Spain. The portal in startUrls takes precedence. Switzerland (immoscout24.ch) is not supported. |
| `market` | Spain site (when country=ES) | string | one of `fotocasa`, `habitaclia` | Choose fotocasa or habitaclia for Spain, or leave empty to use Fotocasa when country is ES. The portal can also be selected by startUrls or country set to HABITACLIA. |
| `channel` | Channel | string | default `"BUY"`; one of `BUY`, `RENT` | Choose BUY for properties for sale or RENT for rentals when searching by location. Search URLs supply their own search filters. |
| `propertyType` | Property type / category | string | default `"apartment"`; one of `apartment`, `home`, `house`, `apartment_or_house`, `plot`, `garage`, `parking`, `shared_room`, `short_term`, `foreclosure`, `investment`, `penthouse`, `duplex`, `studio`, `office`, `retail`, `industrial`, `hospitality`, `other_commercial`, `commercial`, `building`, `storage`, `all_listings`, `wohnung`, `haus` … | Choose a property category; availability depends on the country and sale or rental channel. Habitaclia does not support garage, parking, or shared_room; unsupported category combinations fail validation even when URLs are supplied. |
| `minPrice` | Minimum price | number | 0–… | Lowest price in the portal's currency (EUR). Leave empty for no lower limit. |
| `maxPrice` | Maximum price | number | 0–… | Highest price in the portal's currency (EUR). Leave empty for no upper limit. |
| `minArea` | Minimum area (m²) | number | 0–… | Smallest living or usable area in square metres. Leave empty for no lower limit. |
| `maxArea` | Maximum area (m²) | number | 0–… | Largest living or usable area in square metres. Leave empty for no upper limit. |
| `minRooms` | Minimum rooms | number | 0–… | Fewest rooms; half rooms such as 2.5 are allowed. Leave empty for no lower limit. |
| `maxRooms` | Maximum rooms | number | 0–… | Most rooms; half rooms such as 3.5 are allowed. Leave empty for no upper limit. |
| `sortBy` | Sort order | string | one of `relevance`, `newest`, `price_asc`, `price_desc`, `area_asc`, `area_desc` | Order of search results. Leave empty for the portal's default order. Habitaclia does not support area sorting. |
| `publishedAfter` | Published after | string | — | Only keep listings published on or after this point: an ISO date (YYYY-MM-DD) or an ISO-8601 timestamp. Leave empty for no date limit. |
| `onlyNew` | Only new listings | boolean | default `false` | Keep only listings the portal marks as new. |
| `maxItems` | Max listings per input | integer | default `70`; 1–500 | Maximum listing rows for each start URL, or for the location when no URL is supplied; default 70, with larger requests collected in parts of at most 70. Detail enrichment adds no extra rows; the run shares your maximum cost limit, and Free-plan users are limited to 200 rows per run and 10 runs total. |
| `maxPages` | Max search pages (compatibility only) | integer | default `3`; 1–50 | Retained for compatibility; this setting does not limit paging. Use maxItems to set the number of rows requested for each input. |
| `scrapeDetails` | Scrape detail pages | boolean | default `true` | Add detail-page information to the same listing rows where the portal supports it (Germany, Austria, Fotocasa), without extra billed rows. Habitaclia search results already carry structured contact and address fields directly. |
| `requestDelayMillis` | Delay between requests (ms) | integer | default `2000`; 0–20000 | Delay in milliseconds between page requests. The default is 2000 milliseconds. |

### Example input

**Example input**

```json
{
  "location": "Berlin",
  "channel": "BUY",
  "minPrice": 200000,
  "maxPrice": 500000,
  "minRooms": 2.5,
  "sortBy": "newest",
  "maxItems": 3
}
```

**Example input**

```json
{
  "country": "AT",
  "location": "Wien",
  "channel": "RENT",
  "maxItems": 3
}
```

**Example input**

```json
{
  "country": "ES",
  "location": "Madrid",
  "maxItems": 3
}
```

## Output fields

| Field | Type | Title | Description |
|---|---|---|---|
| `id` | — |  |  |
| `url` | string \| null |  |  |
| `source` | string |  |  |
| `country` | string \| null |  |  |
| `market` | string \| null |  |  |
| `sourceLayer` | string \| null |  |  |
| `channel` | string \| null |  |  |
| `propertyTypeRequested` | string \| null |  |  |
| `rowType` | string \| null |  |  |
| `realEstateType` | — |  |  |
| `title` | — |  |  |
| `priceAmount` | — |  |  |
| `priceFormatted` | — |  |  |
| `priceOnRequest` | — |  |  |
| `baseRent` | — |  |  |
| `totalRent` | — |  |  |
| `rentScaleWarning` | — |  |  |
| `rooms` | — |  |  |
| `livingSpace` | — |  |  |
| `propertyCategory` | — |  |  |
| `city` | — |  |  |
| `zipCode` | — |  |  |
| `quarter` | — |  |  |
| `street` | string \| null |  |  |
| `houseNumber` | string \| null |  |  |
| `isFullAddress` | boolean \| null |  |  |
| `region` | string \| null |  |  |
| `latitude` | — |  |  |
| `longitude` | — |  |  |
| `geoCode` | — |  |  |
| `realtorCompanyName` | — |  |  |
| `contactName` | string \| null |  |  |
| `realtorSsoId` | string \| null |  |  |
| `companyWideCustomerId` | string \| null |  |  |
| `description` | string \| null |  |  |
| `constructionYear` | — |  |  |
| `publishDate` | string \| null |  |  |
| `images` | — |  |  |
| `tags` | — |  |  |
| `phones` | — |  |  |
| `emails` | — |  |  |
| `address` | — |  |  |
| `geo` | — |  |  |
| `person` | — |  |  |
| `org` | — |  |  |
| `web` | — |  |  |
| `leadSource` | string \| null |  |  |
| `leadReveal` | string \| null |  |  |
| `leadAbsences` | — |  |  |
| `scrapedAt` | string |  |  |

## Sample preview

All 3 rows of the free sample, one column per line; personal contact columns removed and emails masked. [Full sample CSV](https://shop.opendata.best/samples/immoscout24-listings.csv)

| Column | Row 1 | Row 2 | Row 3 |
|---|---|---|---|
| `id` | 172626075 | 172626069 | 172626061 |
| `url` | https://www.immobilienscout24.de/expose/172626075 | https://www.immobilienscout24.de/expose/172626069 | https://www.immobilienscout24.de/expose/172626061 |
| `source` | immobilienscout24 | immobilienscout24 | immobilienscout24 |
| `sourceLayer` | srp+ldp | srp+ldp | srp+ldp |
| `channel` | RENT | RENT | RENT |
| `realEstateType` | wohnung_miete | wohnung_miete | wohnung_miete |
| `propertyCategory` | residential | residential | residential |
| `title` | Ihr neues Zuhause zu zweit | Für die schönen Seiten des Lebens | Für die schönen Seiten des Lebens |
| `priceAmount` | 2124.12 | 1080.53 | 2227.32 |
| `priceCurrency` | EUR | EUR | EUR |
| `priceMarketingType` | RENT | RENT | RENT |
| `priceIntervalType` | MONTH | MONTH | MONTH |
| `priceFormatted` | 2.124 EUR/mo | 1.081 EUR/mo | 2.227 EUR/mo |
| `baseRent` | 2124.12 | 1080.53 | 2227.32 |
| `totalRent` | 2593.67 | 1319.44 | 2719.83 |
| `purchasePrice` |  |  |  |
| `rooms` | 1 | 1 | 1 |
| `livingSpace` | 116.71 | 59.37 | 122.38 |
| `constructionYear` | 2027 | 2027 | 2027 |
| `city` | Berlin | Berlin | Berlin |
| `zipCode` | 10709 | 10709 | 10709 |
| `quarter` | Charlottenburg Wilmersdorf | Charlottenburg Wilmersdorf | Charlottenburg Wilmersdorf |
| `region` | Berlin | Berlin | Berlin |
| `street` | Johann-Georg-Straße | Johann-Georg-Straße | Johann-Georg-Straße |
| `houseNumber` | 9 A | 9 A | 9 A |
| `latitude` | 52.497 | 52.497 | 52.497 |
| `longitude` | 13.29797 | 13.29797 | 13.29797 |
| `balcony` | true | true | true |
| `garden` | false | false | false |
| `builtInKitchen` | false | false | false |
| `lift` | true | true | true |
| `cellar` | false | false | false |
| `guestToilet` | true |  | true |
| `isBarrierFree` | false | false | false |
| `floorplan` |  |  |  |
| `streamingVideo` |  |  |  |
| `privateOffer` | false | false | false |
| `listingType` |  |  |  |
| `realtorCompanyName` | GESOBAU AG | GESOBAU AG | GESOBAU AG |
| `realtorSsoId` |  |  |  |
| `companyWideCustomerId` | 001.559854 | 001.559854 | 001.559854 |
| `projectId` |  |  |  |
| `tags` | [] | [] | [] |
| `images` | ["https://pictures.immobilienscout24.de/listings/fe5cfa11-580b-4b04-9e2e-382c9b… | ["https://pictures.immobilienscout24.de/listings/007184e2-6ffd-406e-9699-def54f… | ["https://pictures.immobilienscout24.de/listings/afdf3c1e-6fab-4eae-b873-be0dfc… |
| `publishDate` | 2026-11-14T00:07:33.981612Z | 2026-11-14T00:07:33.981738Z | 2026-11-14T00:07:33.981802Z |
| `modificationDate` |  |  |  |
| `creationDate` |  |  |  |
| `hasNewFlag` |  |  |  |
| `numberOfGroupedObjects` |  |  |  |
| `searchPageUrl` | https://www.immobilienscout24.de/Suche/de/berlin/berlin/wohnung-mieten | https://www.immobilienscout24.de/Suche/de/berlin/berlin/wohnung-mieten | https://www.immobilienscout24.de/Suche/de/berlin/berlin/wohnung-mieten |
| `scrapedAt` | 2026-11-26T00:07:34.293119+00:00 | 2026-11-26T00:07:36.037618+00:00 | 2026-11-26T00:07:36.037940+00:00 |
| `country` | DE | DE | DE |
| `address` | {"street":"Johann-Georg-Straße 9 A","unit":null,"locality":"Berlin","region":"B… | {"street":"Johann-Georg-Straße 9 A","unit":null,"locality":"Berlin","region":"B… | {"street":"Johann-Georg-Straße 9 A","unit":null,"locality":"Berlin","region":"B… |
| `geo` | {"lat":52.497,"lng":13.29797} | {"lat":52.497,"lng":13.29797} | {"lat":52.497,"lng":13.29797} |
| `org` | {"name":"GESOBAU AG","id":"001.559854","license":null,"logo":"https://pictures.… | {"name":"GESOBAU AG","id":"001.559854","license":null,"logo":"https://pictures.… | {"name":"GESOBAU AG","id":"001.559854","license":null,"logo":"https://pictures.… |
| `web` | {"website":"(hidden in sample)","socials":[]} | {"website":"(hidden in sample)","socials":[]} | {"website":"(hidden in sample)","socials":[]} |
| `leadSource` | detail | detail | detail |
| `leadReveal` | visible | visible | visible |
| `leadAbsences` | {"emails":"gated","phones":"not_verified (no phone number in the listing data r… | {"emails":"gated","phones":"not_verified (no phone number in the listing data r… | {"emails":"gated","phones":"not_verified (no phone number in the listing data r… |
| `propertyTypeRequested` | apartment | apartment | apartment |
| `engine` | mobile-api | mobile-api | mobile-api |
| `commercializationType` | RENT | RENT | RENT |
| `isFullAddress` | true | true | true |
| `realtorLogo` | https://pictures.immobilienscout24.de/usercontent/c9e73109-7e88-4e3c-9268-6966f… | https://pictures.immobilienscout24.de/usercontent/c9e73109-7e88-4e3c-9268-6966f… | https://pictures.immobilienscout24.de/usercontent/c9e73109-7e88-4e3c-9268-6966f… |
| `isVerifiedRealtor` | true | true | true |
| `isExclusiveExpose` | true | true | true |
| `agencyName` | GESOBAU AG | GESOBAU AG | GESOBAU AG |
| `companyWideId` | 001.559854 | 001.559854 | 001.559854 |
| `agencyProfileUrl` | (hidden in sample) | (hidden in sample) | (hidden in sample) |
| `agencyLogoUrl` | https://pictures.immobilienscout24.de/usercontent/c9e73109-7e88-4e3c-9268-6966f… | https://pictures.immobilienscout24.de/usercontent/c9e73109-7e88-4e3c-9268-6966f… | https://pictures.immobilienscout24.de/usercontent/c9e73109-7e88-4e3c-9268-6966f… |
| `description` | Objektbeschreibung Objektreferenz: (hidden in sample)-1024 „Loft to Live”, viel… | Objektbeschreibung Objektreferenz: (hidden in sample)-1022 „Loft to Live”, viel… | Objektbeschreibung Objektreferenz: (hidden in sample)-1011 „Loft to Live”, viel… |
| `addressLine` | Johann-Georg-Straße 9 A, 10709 Halensee, Berlin | Johann-Georg-Straße 9 A, 10709 Halensee, Berlin | Johann-Georg-Straße 9 A, 10709 Halensee, Berlin |
| `energyEfficiencyClass` | B | B | B |
| `condition` | no_information | no_information | no_information |
| `agency` | {"company":"GESOBAU AG","name":"(hidden in sample)","rating":{"value":4.3,"numb… | {"company":"GESOBAU AG","name":"(hidden in sample)","rating":{"value":4.3,"numb… | {"company":"GESOBAU AG","name":"(hidden in sample)","rating":{"value":4.3,"numb… |
| `srpScrapedAt` | 2026-11-26T00:07:33.981638+00:00 | 2026-11-26T00:07:33.981745+00:00 | 2026-11-26T00:07:33.981807+00:00 |
| `agencyHasEmail` | true | true | true |
| `agencyDetailsUrl` | /anbieter/gesobau-ag/a11c223a99f96571de5 | /anbieter/gesobau-ag/a11c223a99f96571de5 | /anbieter/gesobau-ag/a11c223a99f96571de5 |
| `agencyContactFormUrl` | /anbieter/contact/gesobau-ag/a11c223a99f96571de5 | /anbieter/contact/gesobau-ag/a11c223a99f96571de5 | /anbieter/contact/gesobau-ag/a11c223a99f96571de5 |
| `agencyFocusType` | WOHNUNGSUNTERNEHMEN | WOHNUNGSUNTERNEHMEN | WOHNUNGSUNTERNEHMEN |
| `rowType` | listing | listing | listing |
| `addressCheck` | {"status":"ok","precision":"street","countryCode":"DE","distanceKm":0.48,"refer… | {"status":"ok","precision":"street","countryCode":"DE","distanceKm":0.48,"refer… | {"status":"ok","precision":"street","countryCode":"DE","distanceKm":0.48,"refer… |
| `scopeLevel` | city | city | city |
| `distanceKm` | 8.2 | 8.2 | 8.2 |

The sample hides contact names; public phones may appear or be empty, but emails stay empty on these sites.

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
Use the OpenData MCP server to collect ImmoScout24 & Fotocasa Listings data. Request: Country: Germany; City: Berlin; Rent or buy: To rent; Property type: Apartment. Return up to 20 rows (one row per entity) as a table with these columns: id, url, source, sourceLayer, channel, realEstateType, propertyCategory, title, priceAmount, priceCurrency. Tell me how many rows were delivered and what they cost before showing them.
```

**Prompt to analyse the CSV**

```text
I attached a CSV export of ImmoScout24 & Fotocasa Listings (84 columns, one row per entity). Compare base rent and total rent for similarly sized apartments. Group by neighborhood to compare rent and living space. Filter by room count to compare similar properties. Use only the values in the file and point out empty columns instead of guessing. Note: The sample hides contact names; public phones may appear or be empty, but emails stay empty on these sites.
```

## n8n, Clay and Make

All three run `lentic_clockss/immobilienscout24-scraper` with your Apify token; cap spending with `maxTotalChargeUsd`.

**Apify API**

```bash
curl -X POST "https://api.apify.com/v2/acts/lentic_clockss~immobilienscout24-scraper/run-sync-get-dataset-items?maxTotalChargeUsd=1" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"location": "Berlin", "channel": "BUY", "minPrice": 200000, "maxPrice": 500000, "minRooms": 2.5, "sortBy": "newest", "maxItems": 3}'
```

**n8n**: Apify node ([integration docs](https://docs.apify.com/platform/integrations/n8n)) → *Run an Actor and get dataset* → Actor `lentic_clockss/immobilienscout24-scraper` → paste the example input. Or the [n8n-nodes-opendata-actors](https://github.com/kaneliu120/n8n-nodes-opendata-actors) community node with *Max Total Charge (USD)* (`maxTotalChargeUsd`, default $1).

**Clay**: *Run Apify Actor* ([Clay × Apify](https://www.clay.com/integrations/data-provider/apify)); replace the `{{…}}` placeholder with a column reference.

```json
{
  "actorId": "lentic_clockss/immobilienscout24-scraper",
  "input": {
    "location": "Berlin",
    "channel": "BUY",
    "minPrice": 200000,
    "maxPrice": 500000,
    "minRooms": 2.5,
    "sortBy": "newest",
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
- Apify: $0.003 per delivered row (Free plan) plus a $0.005 start event per GB of memory.
- MCP gateway: $0.005 per delivered row (prepaid OpenData balance).
- x402: $0.003 per delivered row in USDC on Base.

### How much does it cost to scrape ImmoScout24?

The Actor uses pay-per-event pricing. The start event costs $0.005 per GB of selected memory, with at least one event. At the default **256 MB**, a start costs **$0.005**. Platform usage is included in these prices.

| Apify plan | Start at 256 MB | Price per row | Price per 1,000 rows |
| --- | --- | --- | --- |
| Free | $0.005 | $0.003 | $3.00 |
| Starter | $0.005 | $0.0027 | $2.70 |
| Scale | $0.005 | $0.0024 | $2.40 |
| Business | $0.005 | $0.0021 | $2.10 |
| Platinum | $0.005 | $0.0021 | $2.10 |
| Diamond | $0.005 | $0.0021 | $2.10 |

- `maxItems` applies to each start URL, or to the location when no URL is supplied. The default is `70`; larger requests are collected in parts of at most 70, up to the input maximum of `500`.
- Free Apify plan runs are capped at **200 rows total**. This Actor also limits Free-plan users to **10 runs total**.
- The whole run stops at **Maximum cost per run**, set through `maxTotalChargeUsd` in the API. Several inputs share this cost ceiling.
- The Apify Free plan includes **$5.00** in monthly usage credit (about **1,666 rows** at `$0.003` per row across Free-plan runs capped at 200 rows per run).

Example: three search URLs delivering 50 rows each produce 150 rows. On the Free plan, one start at 256 MB costs **150 × $0.003 + $0.005 = $0.455**. Fewer delivered rows mean fewer row charges.

### Limitations

- The city must belong to the selected country; a city in another country returns no rows.
- Off-market properties and MieterPlus landlord contacts that require sign-in are excluded.
- Unpublished details and emails stay empty; public contact names and phones can appear.
- You can request 1 to 100,000 rows, with 200, 1,000 and 5,000 as presets; fewer arrive if fewer properties match.

- Only the four named portals are supported; other real-estate sites require a different scraper.
- Habitaclia does not support `area_asc`/`area_desc` sorting or the `garage`, `parking`, and `shared_room` categories.
- Switzerland (`immoscout24.ch`) is not supported.
- Categories do not map identically across markets. For example, German and Austrian `penthouse`, `duplex`, and `studio` searches use the broader apartment category.
- Missing or unpublished contact information cannot be guaranteed. Property counts, prices, and listing availability can change between runs.
- No historical inventory or complete-market coverage is promised. An empty matching search can finish successfully with zero rows; the start fee still applies.
- A plain (not graceful) abort stops the run immediately and delivers nothing.

## FAQ

**What information is in the ImmoScout24 listings CSV?**

Each row describes an ImmoScout24 property in Germany or Austria, or a Fotocasa property in Spain. You can compare locations, room counts, living space, photos and links. Rent follows the published base or total amount. Public contact names and phones can appear, but phones may be empty. Emails stay empty, and MieterPlus contacts requiring sign-in are excluded. The sample on this page shows the exact column names.

**How do I order ImmoScout24 rentals for Berlin or Vienna?**

Pick Germany, Austria or Spain as the Country, give the city name, and choose To rent or For sale under Rent or buy. The form asks for the Country, the City and Rent or buy, plus an optional Property type and an optional Minimum living space in m². There is no separate quarter filter: for a German quarter, write it before the city, for example Kreuzberg, Berlin.

**Is Spain covered by ImmoScout24 data, and what is excluded?**

Yes: choose Spain and the listings come from fotocasa.es, a Spanish property portal. The file covers public ImmoScout24 listings in Germany and Austria and Fotocasa listings in Spain, but not login-restricted contacts or off-market properties. You can order any whole number of rows from 1 to 100,000, with presets at 200, 1,000 and 5,000. If fewer listings match your city, the file holds only the matching ones.

**Can I compare Berlin apartment rents by quarter with ImmoScout24 data?**

Yes. Order Berlin with Germany as the Country, To rent and the number of rows you want. Each row has the displayed price, room count, living space and neighborhood, so you can group apartments by quarter and compare rent against living space. Vienna properties for sale or Barcelona listings are ordered the same way with Austria or Spain.

**How long does an ImmoScout24 listings order take?**

ImmoScout24 listings for your city and country site are collected after you pay. Most orders arrive within 24–48 hours of payment and every order within 72 hours; the CSV is downloaded from your order page. If fewer listings match your quarter or channel than the rows you paid for, the amount for the missing rows is credited to your account balance automatically.

**Is it legal to scrape ImmoScout24?**

Collect only public data you are entitled to use, and check the portal's terms and applicable data-protection law. Publicly visible personal data still needs a lawful basis for collection and use.

**Why did my run end as ABORTED?**

Runs no longer pause as ABORTED when the timeout is too short; they end SUCCEEDED with partial results, as described above. ABORTED means the run was aborted. Use Abort gracefully to keep the rows collected so far and get a cursor.

**How many results can I get?**

Request 1 – 500 rows per input with maxItems . Actual delivery depends on matching inventory, available pages, time, and your cost limit. The Free plan caps the whole run at 200 rows and allows 10 runs of this Actor.

**Why are some fields empty?**

Listings may hide addresses or omit contacts, rooms, or prices. Commercial properties may lack residential measurements. Detail enrichment can add fields but does not guarantee them. priceOnRequest , rentScaleWarning , and geoCode appear only on listings where they apply; compare baseRent and totalRent before treating prices as equivalent.

**Why do `leadAbsences` reasons look different from earlier runs?**

From 13 November 2026 the reasons are English codes instead of the earlier Chinese-language labels; update any filters on the old labels. gated means the portal withholds the value (emails behind its contact form, some hidden street addresses). not_on_list_page (…) means the search card lacks the field. not_verified (…) means no value was read, not that none exists. A missing price reads Not on source: plus the price text, and quality.missingFields marks only priceAmount as not_present .

**Which countries and transaction types are supported?**

Germany, Austria, and Spain support sale and rental searches. Fotocasa is the default Spanish portal. Category availability differs: foreclosure is Germany-only and sale-only; short_term is Germany-only and rental-only.

**What does Habitaclia return?**

Habitaclia search results already include structured contact and address fields, so rows carry them directly. scrapeDetails is kept as you set it. Area sorting ( area_asc , area_desc ) and the garage , parking , and shared_room categories are not available for Habitaclia; choose another option or Fotocasa. Category checks also apply when you supply URLs.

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
