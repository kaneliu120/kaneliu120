# Naver Land Listings | South Korea Real Estate & Jeonse

**Naver Land 房源表｜韩国住宅买卖、全租与月租**

Real estate / 房产 · Source: new.land.naver.com · Full web page: [https://kaneliu120.github.io/datasets/naver-com/](https://kaneliu120.github.io/datasets/naver-com/)

A CSV of public Naver Real Estate (Naver Land) listings across South Korea, collected for the district or city you name, with sale, jeonse and monthly rent trade types.

| | |
|---|---|
| Coverage | South Korean apartment complexes, jeonse, monthly rentals and officetels from Naver Land (new.land.naver.com), one row per entity. |
| Collection modes | Search by place, coordinates or map URL |
| Row contract | 1 row = 1 entity. Each row is one public Naver Land home listing in South Korea. |
| Output fields | 204 documented; free sample has 170 columns, collected 2026-11-27 |
| Order size | 1–100,000 rows per shop order (default 200) |

## Where to get it

| Channel | Link |
|---|---|
| OpenData Shop | [Order as CSV or Excel (English product page)](https://shop.opendata.best/products/naver-land-listings) |
| OpenData Shop | [中文商品页](https://shop.opendata.best/products/naver-land-listings?lang=zh) |
| Free sample | [Online sample preview](https://shop.opendata.best/samples/naver-land-listings) |
| Free sample | [Download the sample CSV (no login)](https://shop.opendata.best/samples/naver-land-listings.csv) |
| Claude | [Connect Claude to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-claude) |
| Gemini | [Connect Gemini CLI to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-gemini) |
| MCP gateway | [OpenAPI description of this source's MCP tool](https://ai.opendata.best/s/naver-com/openapi.json) |
| Apify Store | [Apify Actor naver-land-scraper](https://apify.com/lentic_clockss/naver-land-scraper) |
| x402 (USDC on Base) | [OpenAPI description, pay per row without an account](https://x402.opendata.best/s/naver-com/openapi.json) |
| RapidAPI | [RapidAPI listing (Regional Property Data team)](https://rapidapi.com/opendata-best-regional-property-data/api/naver-land-korea-property-listings) |
| APIHub.io gateway | [OpenAPI 3.0 description of the APIHub.io gateway](https://ah-naver-com.opendata.best/s/naver-com/openapi.json) |
| n8n | [n8n-nodes-opendata-actors (OpenData Catalog node, source naver-com)](https://www.npmjs.com/package/n8n-nodes-opendata-actors) |
| Wiki | [Encyclopedia article for this Actor / Worker](https://kaneliu120.github.io/wiki/actors/naver-com/) |
| Wiki | [Directory of all public Apify Actors and Workers](https://kaneliu120.github.io/wiki/apify-actors/) |
| Hugging Face | [Sample CSV on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/samples/naver-land-listings.csv) |
| Hugging Face | [Product documentation on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/products/naver-com.md) |
| Web page | [https://kaneliu120.github.io/datasets/naver-com/](https://kaneliu120.github.io/datasets/naver-com/) |

MCP endpoint for this source: `https://ai.opendata.best/s/naver-com/mcp` · all sources: `https://ai.opendata.best/mcp` (MCP clients only).

x402 pay-per-call endpoint: `https://x402.opendata.best/s/naver-com/v1/search` (402 quote, USDC on Base).

## Overview

You get a file with one row per home, read from public Naver Real Estate listings across South Korea.

You can compare complex names, property types and locations, with listing links, photos and published home descriptions. You get Korean won prices as printed and the sale, jeonse or monthly-rent label, with published maintenance fees if available. You can compare published floor areas, floor levels and room counts, with building details such as heating and parking. You can see broker names, offices and published office or mobile phones.

Coverage is South Korean residential listings, including apartments, officetels, villas and detached or multi-family houses.

### What the file contains

- **Homes and complexes.** You can compare complex names, property types and locations, with listing links, photos and published home descriptions.
- **Prices and rental arrangements.** You get Korean won prices as printed and the sale, jeonse or monthly-rent label, with published maintenance fees if available.
- **Space and building details.** You can compare published floor areas, floor levels and room counts, with building details such as heating and parking.
- **Brokers and public contacts.** You can see broker names, offices and published office or mobile phones.

### What does Naver Land Scraper do?

Naver Land Scraper collects property data from Naver Land and its iSale new-development pages. One search mode accepts a place name, coordinates, a district code or map URLs. The selected category determines which kind of row you receive.

- **Complexes:** apartment and officetel summaries; set `scrapeDetails` to `true` for individual article listings instead.
- **Articles:** houses, rooms, shops, offices, factories and land already return individual listings.
- **iSale:** new-development rows, with optional details in `isaleDetail`.
- **Realtors:** property broker office rows using `propertyType: "realtors"`.

Details are off by default. Article rows each count as a billed row; extra fields added to an existing row do not create another billed row. `propertyTypes` selects several categories and overrides `propertyType`. `all` includes six groups: `complexes`, `houses`, `rooms`, `offices`, `isale` and `realtors`.

### What data can you extract from Naver Land?

Fields depend on the row type and what the source shows. Prices are asking prices, not confirmed transaction prices. Numeric `priceAmount` values use units of 10,000 Korean won; `priceFormatted` preserves Korean price notation.

#### Complex rows

| Field | Description | Example |
| --- | --- | --- |
| `id` | Row type and source identifier | `complex:14219` |
| `recordType` | Entity represented by the row | `complex` |
| `complexNo` | Naver complex identifier | `14219` |
| `title` | Complex name | `Example Apartments` |
| `url` | Map link to the complex | `https://new.land.naver.com/complexes/14219` |
| `totalHousehold` | Household count, when supplied | `480` |
| `priceMissing` | Whether usable price data is absent | `true` |

#### Article rows

| Field | Description | Example |
| --- | --- | --- |
| `articleNo` | Individual listing identifier | `2637464869` |
| `articleUrl` | Canonical listing link | `https://fin.land.naver.com/articles/2637464869` |
| `category` | Property category code | `APT` |
| `channel` | Sale or rental selection | `BUY` |
| `priceAmount` | Price in units of 10,000 won, when available | `85000` |
| `priceFormatted` | Source-style price text | `8억 5,000` |
| `area` | Listing area, when supplied | `84.9` |
| `floor` | Listing floor information | `8/20` |
| `geo` | Property coordinates, not necessarily office coordinates | `{"lat":37.4979,"lng":127.0276}` |
| `scrapedAt` | Collection timestamp | `2026-10-24T04:00:00+00:00` |

#### iSale rows

| Field | Description | Example |
| --- | --- | --- |
| `syCode` | Development identifier | `EXAMPLE001` |
| `buildingName` | Development name | `Example Development` |
| `status` | Source development status | `Recruiting` |
| `recruitDate` | Published recruitment date | `2026-10-01` |
| `moveInDate` | Published move-in date | `2028-06` |
| `isaleDetail` | Additional development details when requested | `{"relatedTotal":0}` |

#### Realtor rows and article contact fields

| Field | Description | Example |
| --- | --- | --- |
| `realtorId` | Office identifier | `example-office` |
| `phones` | Available office or mobile contacts | `[{"value":"+1 555 0100","type":"landline"}]` |
| `address` | Structured address; inspect `full` when parts are empty | `{"country":"KR","full":"Example office address"}` |
| `person` | Named property broker, when shown | `{"name":"Jane Doe","role":"공인중개사"}` |
| `org` | Office name and identifier | `{"name":"Example Realty","id":"example-office"}` |
| `web` | Office website when details supply one | `{"website":null,"socials":[]}` |
| `leadAbsences` | Reasons contact fields are empty | `{"emails":"not_verified"}` |

`not_verified` means not checked on this row; `Not on source: <evidence>` means the payload carried the key with an empty value. Email fields remain empty. Office websites can be present after detail collection, unlike the empty website value on basic rows. A contact address can be the office address rather than the property's address.

### How to scrape Naver Land

1. Open Naver Land Scraper in Apify Console.
2. Enter `location`, such as `gangnam`, or a Naver Land map URL in `startUrls`.
3. Choose a category and channel. Set `maxItems` to `3` for your first run.
4. Click **Start** and wait for the run to finish.
5. Open the dataset and download your rows or read them through the API.

With no target field, input `{}` starts an example search for apartments for sale in Seoul, capped at 3 rows. A smaller requested limit is preserved. This is a normal billed run, not a free preview. Filling a target selects the single search mode automatically; there is no `mode` field to set.

#### Search by place, coordinates or map URL

Use a South Korean place name, a 10-digit `cortarNo`, or both `lat` and `lon`. Recognized Korean, English, Chinese and Japanese place-name spellings are supported. Add the city to ambiguous district names; otherwise Seoul matches take precedence.

Map URLs can select the area, property category and trade type. Supported search paths include `/complexes`, `/houses`, `/rooms`, `/offices` and iSale's `/iSale/Map/`. Prefer a URL with map coordinates. URL search settings override the location-built search; explicit coordinates override the location name. Avoid combining conflicting targets.

### What you can do with it

- Group by complex name to compare homes in the same complex.
- Compare floor area and room counts to find similarly sized homes.
- Compare published price text for homes in the same complex and sale or rental category.

### Why use this Naver Land scraper?

- **Pay per delivered row:** pages tried are not additional result charges.
- **Keep delivered rows:** a run that reaches its timeout delivers the rows collected so far and gives you a cursor to continue.
- **Inspect missing values:** absent source fields stay empty, with contact absence reasons where available.
- **Combine inputs:** supply multiple URLs or property types rather than preparing separate runs.
- **No proxy setup:** you do not need to set up proxies.

## 中文说明

每条是韩国 Naver Land 上的一条公开住宅房源。填写“韩国区或城市”，选择“出售、全租或月租”，还可选择“房产类型”，比较不同住宅。

你会得到一份文件，每条是一处住宅，来自韩国各地 Naver 房地产的公开房源。

你可以比较小区名称、房产类型和位置，查看房源链接、照片和已公布的住宅介绍。价格保留页面上的韩元写法，并注明出售、全租或月租，已公布时还会提供管理费。你可以比较已公布的面积、楼层和房间数，以及供暖和停车等建筑信息。还可查看中介姓名、事务所和已公布的办公电话或手机号。

覆盖韩国住宅房源，包括公寓、商住两用公寓、多户住宅，以及独栋或多户住宅。

- **住宅与小区**：你可以比较小区名称、房产类型和位置，查看房源链接、照片和已公布的住宅介绍。
- **价格与租售方式**：你会得到页面原样显示的韩元价格和出售、全租或月租标签，以及已公布的管理费。
- **面积与建筑信息**：你可以比较已公布的面积、楼层和房间数，以及供暖和停车等建筑信息。
- **中介与公开联系方式**：你可以查看中介姓名、事务所和已公布的办公电话或手机号。

**用法**

- 按小区名称分组，比较同一小区的住宅。
- 比较面积和房间数，寻找大小相近的住宅。
- 比较同一小区、同一租售类别住宅公布的价格文字。

**限制**

- 默认为公寓；也覆盖商住两用公寓、多户住宅，以及独栋或多户住宅。
- 首尔以外的区请先写城市名；不能单独订购某个公寓小区或未公开的预售权。
- 除非房源页面本身直接列出，否则不采集私人房主的手机号。
- 可订购 1 至 100,000 条，预设为 200、1,000 和 5,000 条；匹配住宅较少时返回条数也会较少。

## Input parameters

All 16 parameters of the Apify Actor `lentic_clockss/naver-land-scraper` (from its input schema).

| Parameter | Title | Type | Default / allowed | What it does |
|---|---|---|---|---|
| `startUrls` | Start URLs | array | — | Naver Land map URLs for complexes, houses, rooms, offices or iSale new developments. URL search settings take precedence over a location-built search; use URLs with map coordinates. |
| `location` | Location | string | — | South Korean city, district or neighbourhood; recognized Korean, English, Chinese and Japanese spellings are supported. Use a city name to disambiguate districts; if all target fields are empty, the Actor runs a Seoul example capped at 3 rows. |
| `cortarNo` | Cortar (district) code | string | — | Optional 10-digit Naver district code, such as 1168010100. If omitted, the district is resolved from the search area. |
| `lat` | Latitude | number | — | Map center latitude. Supply with lon to override the location name. |
| `lon` | Longitude | number | — | Map center longitude. Supply with lat to override the location name. |
| `maxItems` | Max rows per URL or property type | integer | default `70`; 1–500 | Maximum rows per start URL or selected property type, shared by all row types for that input. Default 70; larger allowances are collected in parts of 70, subject to your maximum cost and the Free plan cap of 200 rows per run. |
| `channel` | Channel | string | default `"BUY"`; one of `BUY`, `RENT`, `JEONSE`, `MONTHLY`, `SHORT_TERM` | Choose sale (BUY), jeonse and monthly rent together (RENT), jeonse only (JEONSE), monthly rent (MONTHLY), or short-term rent (SHORT_TERM). Map URL trade settings take precedence when present. |
| `propertyType` | Property type (single) | string | default `"APT"`; one of `APT`, `ABYG`, `JGC`, `OPST`, `OBYG`, `JGB`, `VL`, `DDDGG`, `JWJT`, `SGJT`, `rooms`, `SG`, `SMS`, `GJCG`, `APTHGJ`, `GM`, `TJ`, `ISALE`, `complexes`, `houses`, `offices`, `isale`, `APT:ABYG:JGC`, `REALTORS`, `realtors` … | One property category or group; propertyTypes takes precedence when non-empty. Choose all to include complexes, houses, rooms, offices, new developments and realtor offices. |
| `propertyTypes` | Property types (multi) | array | default `[]` | Multiple property categories or groups; each selection receives its own maxItems allowance. A non-empty list overrides propertyType. |
| `scrapeDetails` | Collect property and realtor details | boolean | default `false` | Return individual article rows instead of apartment complex summaries, and add available details to article, iSale and realtor rows. Off by default; each delivered row is billed once. |
| `zoom` | Map zoom | integer | default `16`; 10–19 | Map zoom level from 10 to 19. Higher values select a smaller map area. |
| `maxComplexes` | Max complexes | integer | default `30`; 1–200 | Maximum complexes considered per category, with or without article details. A smaller value can reduce the number of delivered rows. |
| `maxPages` | Max list pages | integer | default `3`; 1–50 | Maximum list pages per category for houses, rooms, offices and realtor searches. A smaller value can reduce the number of delivered rows. |
| `includeRaw` | Include original source data | boolean | default `false` | Include original Naver Land or iSale source data in the raw field. Off by default to keep rows smaller. |
| `requestDelayMillis` | Delay between requests (ms) | integer | default `1500`; 0–20000 | Delay between requests in milliseconds, from 0 to 20000. |
| `cursor` | Continue from cursor | string | — | Continue a run that stopped at its time limit or was aborted gracefully: paste RUN_SUMMARY.nextCursor from that run and keep the rest of the input the same. A cursor works once and is valid for 6 hours. Usually leave empty. |

### Example input

**Example input**

```json
{
  "location": "gangnam",
  "propertyType": "APT",
  "channel": "BUY",
  "scrapeDetails": true,
  "maxItems": 3
}
```

**Example input**

```json
{
  "startUrls": [
    {
      "url": "https://new.land.naver.com/rooms?ms=37.4979,127.0276,16&aa=SMALLSPCRENT&b=B1:B2"
    }
  ],
  "maxItems": 3,
  "maxPages": 1
}
```

## Output fields

| Field | Type | Title | Description |
|---|---|---|---|
| `id` | string |  | Row type followed by the source identifier, separated by a colon. |
| `recordType` | string \| null |  |  |
| `url` | string \| null |  |  |
| `articleUrl` | string \| null |  | Canonical Naver Land article URL for an individual property listing. |
| `source` | string |  |  |
| `sourceLayer` | string \| null |  |  |
| `channel` | string \| null |  |  |
| `tradeType` | string \| null |  |  |
| `tradeTypeName` | string \| null |  |  |
| `tradeLabel` | string \| null |  |  |
| `category` | string \| null |  |  |
| `categoryLabel` | string \| null |  |  |
| `market` | string \| null |  |  |
| `title` | string \| null |  |  |
| `complexName` | string \| null |  |  |
| `buildingName` | string \| null |  |  |
| `complexNo` | string \| null |  |  |
| `articleNo` | string \| null |  |  |
| `realtorId` | string \| null |  |  |
| `syCode` | string \| null |  |  |
| `buildDtlCd` | string \| null |  |  |
| `suppCd` | string \| null |  |  |
| `cortarNo` | string \| null |  |  |
| `priceAmount` | number \| integer \| null |  | Price in units of 10,000 Korean won, when a numeric value is available. |
| `priceFormatted` | string \| null |  | Price formatted in Korean notation as shown by the source. |
| `priceMissing` | boolean \| null |  |  |
| `dealPrice` | number \| integer \| null |  |  |
| `warrantPrice` | number \| integer \| null |  |  |
| `monthlyRent` | number \| integer \| null |  |  |
| `leasePrice` | number \| integer \| null |  |  |
| `rentPrice` | number \| integer \| null |  |  |
| `dealOrWarrantPrice` | number \| integer \| string \| null |  |  |
| `pricePerSpace` | number \| integer \| null |  |  |
| `priceChangeState` | string \| null |  |  |
| `isPriceModification` | boolean \| string \| null |  |  |
| `area` | number \| integer \| string \| null |  |  |
| `supplyArea` | number \| integer \| string \| null |  |  |
| `areaName` | string \| null |  |  |
| `exclusiveRate` | number \| integer \| string \| null |  |  |
| `floor` | number \| integer \| string \| null |  |  |
| `floorLayer` | string \| null |  |  |
| `totalFloors` | number \| integer \| string \| null |  |  |
| `floorNumber` | number \| integer \| string \| null |  |  |
| `rooms` | number \| integer \| string \| null |  |  |
| `bathrooms` | number \| integer \| string \| null |  |  |
| `direction` | string \| null |  |  |
| `entranceType` | string \| null |  |  |
| `feature` | string \| null |  |  |
| `tags` | array \| null |  |  |
| `moveInType` | string \| null |  |  |
| `subwayWalkMinutes` | number \| integer \| null |  |  |
| `heating` | string \| null |  |  |
| `heatingFuel` | string \| null |  |  |
| `parkingCount` | number \| integer \| string \| null |  |  |
| `parkingPerHousehold` | number \| integer \| string \| null |  |  |
| `totalHousehold` | number \| integer \| string \| null |  |  |
| `constructionCompany` | string \| null |  |  |
| `approvedYmd` | string \| null |  |  |
| `completionYear` | number \| integer \| string \| null |  |  |
| `buildingCoverageRatio` | number \| integer \| string \| null |  |  |
| `floorAreaRatio` | number \| integer \| string \| null |  |  |
| `directionBaseTypeCode` | string \| null |  |  |
| `directionTypeCode` | string \| null |  |  |
| `entranceTypeCode` | string \| null |  |  |
| `buildingHighestFloor` | number \| integer \| string \| null |  |  |
| `complexHighestFloor` | number \| integer \| string \| null |  |  |
| `undergroundFloorCount` | number \| integer \| string \| null |  |  |
| `uppergroundFloorCount` | number \| integer \| string \| null |  |  |
| `floorInputMethodCode` | string \| null |  |  |
| `floorTypeCode` | string \| null |  |  |
| `buildingSpace` | number \| integer \| null |  |  |
| `expectSpace` | number \| integer \| null |  |  |
| `groundShareSpace` | number \| integer \| null |  |  |
| `groundSpace` | number \| integer \| null |  |  |
| `totalSpace` | number \| integer \| null |  |  |
| `allRentPrice` | number \| integer \| null |  |  |
| `allWarrantPrice` | number \| integer \| null |  |  |
| `bondPrice` | number \| integer \| null |  |  |
| `financePrice` | number \| integer \| null |  |  |
| `financeTypeCode` | string \| null |  |  |
| `isalePrice` | number \| integer \| null |  |  |
| `middlePayment` | number \| integer \| null |  |  |
| `premiumPrice` | number \| integer \| null |  |  |
| `latitude` | number \| null |  |  |
| `longitude` | number \| null |  |  |
| `confirmYmd` | string \| null |  |  |
| `verificationTypeCode` | string \| null |  |  |
| `articleStatus` | string \| null |  |  |
| `sameAddrCnt` | number \| integer \| null |  |  |
| `sameAddrDirectCnt` | number \| integer \| null |  |  |
| `sameAddrMaxPrc` | number \| integer \| string \| null |  |  |
| `sameAddrMinPrc` | number \| integer \| string \| null |  |  |
| `vrExposed` | boolean \| null |  |  |
| `isLocationShow` | boolean \| string \| null |  |  |
| `tradeCheckedByOwner` | boolean \| string \| null |  |  |
| `isDirectTrade` | boolean \| string \| null |  |  |
| `isInterest` | boolean \| string \| null |  |  |
| `isComplex` | boolean \| string \| null |  |  |
| `detailAddress` | string \| null |  |  |
| `detailAddressYn` | string \| null |  |  |
| `isSafeLessorOfHug` | boolean \| string \| null |  |  |
| `mapLocationIndicationYn` | string \| null |  |  |
| `householdCountByPtp` | number \| integer \| string \| null |  |  |
| `totalDongCount` | number \| integer \| null |  |  |
| `parkingPossibleYN` | string \| null |  |  |
| `parkingPerHouseholdCount` | number \| integer \| string \| null |  |  |
| `grandPlanList` | array \| null |  |  |
| `hasBuildingUnitInfo` | boolean \| string \| null |  |  |
| `isaleDealRestrictionCode` | string \| null |  |  |
| `tradeBuildingTypeCode` | string \| null |  |  |
| `tradeCompleteYN` | string \| null |  |  |
| `articleSubName` | string \| null |  |  |
| `articleTypeCode` | string \| null |  |  |
| `buildNo` | string \| null |  |  |
| `cityNo` | string \| null |  |  |
| `ptpNo` | string \| null |  |  |
| `duplexYN` | string \| null |  |  |
| `exposeStartYMD` | string \| null |  |  |
| `exposeEndYMD` | string \| null |  |  |
| `isFalseHoodDeclared` | boolean \| string \| null |  |  |
| `isOwnerTradeCompleted` | boolean \| string \| null |  |  |
| `kisoConnectionYN` | string \| null |  |  |
| `moveInDiscussionPossibleYN` | string \| null |  |  |
| `moveInTypeCode` | string \| null |  |  |
| `originBuildingName` | string \| null |  |  |
| `principalUse` | string \| null |  |  |
| `applyYN` | string \| null |  |  |
| `realEstateType` | string \| null |  |  |
| `realEstateTypeName` | string \| null |  |  |
| `realEstateTypeCode` | string \| null |  |  |
| `articleRealEstateTypeCode` | string \| null |  |  |
| `articleRealEstateTypeName` | string \| null |  |  |
| `realEstateTypeList` | array \| null |  |  |
| `status` | string \| null |  |  |
| `suppClass` | string \| null |  |  |
| `badgeType` | string \| null |  |  |
| `recruitDate` | string \| null |  |  |
| `moveInDate` | string \| null |  |  |
| `previewImage` | string \| null |  |  |
| `images` | array \| null |  |  |
| `imageCount` | number \| integer \| null |  |  |
| `siteImageCount` | number \| integer \| null |  |  |
| `representativeImgUrl` | string \| null |  |  |
| `representativeImgTypeCode` | string \| null |  |  |
| `representativeImgThumb` | string \| null |  |  |
| `cpid` | string \| null |  |  |
| `cpName` | string \| null |  |  |
| `cpPcArticleUrl` | string \| null |  |  |
| `cpPcArticleBridgeUrl` | string \| null |  |  |
| `cpMobileArticleUrl` | string \| null |  |  |
| `cpPcArticleLinkUseAtArticleTitleYn` | string \| boolean \| null |  |  |
| `cpPcArticleLinkUseAtCpNameYn` | string \| boolean \| null |  |  |
| `cpMobileArticleLinkUseAtArticleTitleYn` | string \| boolean \| null |  |  |
| `cpMobileArticleLinkUseAtCpNameYn` | string \| boolean \| null |  |  |
| `agentName` | string \| null |  |  |
| `agentAddress` | string \| null |  |  |
| `establishRegistrationNo` | string \| null |  |  |
| `interlockId` | string \| null |  |  |
| `isCellPhoneExposure` | boolean \| string \| null |  |  |
| `isRepresentativeTelExposure` | boolean \| string \| null |  |  |
| `profileImageUrl` | string \| null |  |  |
| `profileFullImageUrl` | string \| null |  |  |
| `dealCount` | number \| integer \| null |  |  |
| `leaseCount` | number \| integer \| null |  |  |
| `rentCount` | number \| integer \| null |  |  |
| `shortTermRentCount` | number \| integer \| null |  |  |
| `tradeCompleteCount` | number \| integer \| null |  |  |
| `ownerArticleCount` | number \| integer \| null |  |  |
| `taxInfo` | object \| null |  |  |
| `landPrice` | object \| null |  |  |
| `maintenanceFee` | number \| integer \| null |  |  |
| `chargeCodeType` | string \| null |  |  |
| `chargeCriteriaCode` | string \| null |  |  |
| `complexAreas` | array \| null |  |  |
| `grandPlanUrl` | string \| null |  |  |
| `pyeongNames` | array \| null |  |  |
| `schedule` | string \| null |  |  |
| `isaleDetail` | object \| null |  |  |
| `relatedComplexes` | array \| null |  |  |
| `relatedTotal` | number \| integer \| null |  |  |
| `meta` | object \| null |  |  |
| `viewText` | string \| null |  |  |
| `complexText` | string \| null |  |  |
| `addInfoText` | string \| null |  |  |
| `linkData` | — |  |  |
| `vrData` | — |  |  |
| `shortClipData` | — |  |  |
| `googleCode` | — |  |  |
| `scrapedAt` | string |  |  |
| `sourceUrl` | string \| null |  |  |
| `fallback` | boolean \| null |  |  |
| `fallbackReason` | string \| null |  |  |
| `detailFetched` | boolean \| null |  |  |
| `raw` | object \| null |  |  |
| `address` | object \| null |  |  |
| `phones` | array \| null |  |  |
| `emails` | array \| null |  | Empty list: this Actor does not return email addresses from Naver Land. |
| `geo` | object \| null |  |  |
| `person` | object \| null |  |  |
| `org` | object \| null |  |  |
| `web` | object \| null |  |  |
| `leadSource` | string \| null |  |  |
| `leadReveal` | string \| null |  |  |
| `leadAbsences` | object \| null |  | Reasons contact fields are empty: 'not_verified' means not checked on this row; 'Not on source: ' means this row's payload carried the key with an empty value (quality.evidence quotes it, only for web.website). A field that has a value has no entry. |

## Sample preview

All 3 rows of the free sample, one column per line; personal contact columns removed and emails masked. [Full sample CSV](https://shop.opendata.best/samples/naver-land-listings.csv)

| Column | Row 1 | Row 2 | Row 3 |
|---|---|---|---|
| `id` | article:2663194725 | article:2663596279 | article:2662858360 |
| `complexNo` | 3113 | 13408 | 13408 |
| `articleNo` | 2663194725 | 2663596279 | 2662858360 |
| `recordType` | article | article | article |
| `realEstateTypeCode` | APT | APT | APT |
| `realEstateTypeName` | 아파트 | 아파트 | 아파트 |
| `url` | https://new.land.naver.com/complexes/3113?ms=37.526605%2C127.123276%2C16&a=APT%… | https://new.land.naver.com/complexes/13408?ms=37.546948%2C127.138927%2C16&a=APT… | https://new.land.naver.com/complexes/13408?ms=37.546948%2C127.138927%2C16&a=APT… |
| `articleUrl` | https://fin.land.naver.com/articles/2663194725 | https://fin.land.naver.com/articles/2663596279 | https://fin.land.naver.com/articles/2662858360 |
| `source` | naver | naver | naver |
| `sourceLayer` | articles | articles | articles |
| `channel` | BUY | BUY | BUY |
| `tradeType` | A1 | A1 | A1 |
| `tradeTypeName` | 매매 | 매매 | 매매 |
| `tradeLabel` | 매매 | 매매 | 매매 |
| `title` | 삼성파크타워 | 베스트빌 | 베스트빌 |
| `buildingName` | 1동 | 101동 | 101동 |
| `complexName` | 삼성파크타워 | 베스트빌 | 베스트빌 |
| `priceAmount` | 220000 | 79000 | 79000 |
| `priceFormatted` | 22억 | 7억 9,000 | 7억 9,000 |
| `priceMissing` | false | false | false |
| `dealOrWarrantPrice` | 22억 | 7억 9,000 | 7억 9,000 |
| `rentPrice` |  |  |  |
| `area` | 216.08 | 84.75 | 84.75 |
| `supplyArea` | 260.67 | 99.48 | 99.48 |
| `floor` | 중/13 | 7/7 | 고/7 |
| `rooms` | 5 | 3 | 3 |
| `direction` | 남서향 | 남향 | 남향 |
| `feature` | AT 빠른소통 대형평수 환상적인 올림픽공원뷰 주차2대 저렴한관리비 | 방3화2 특올수리 내년2월세입자만기 | 공간좋은 특올수리 아파트 세안고매매 굽은다리역세권 |
| `tags` | ["25년이상","대형평수","방네개이상","화장실두개"] | ["25년이내","올수리","탑층","방세개"] | ["25년이내","올수리","화장실두개","방세개"] |
| `confirmYmd` | 20261121 | 20261123 | 20261119 |
| `verificationTypeCode` | NDOC1 | OWNER | NDOC1 |
| `articleStatus` | R0 | R0 | R0 |
| `sameAddrCnt` | 3 | 5 | 5 |
| `sameAddrDirectCnt` | 0 | 0 | 0 |
| `sameAddrMaxPrc` | 22억 | 7억 9,000 | 7억 9,000 |
| `sameAddrMinPrc` | 22억 | 7억 9,000 | 7억 9,000 |
| `cpid` | gongsilclub | fine | SERVE |
| `cpName` | 공실클럽 | 부동산포스 | 부동산써브 |
| `cpPcArticleUrl` | http://n.gongsilclub.com/etc/rd.asp?uid=2663194725 | https://www.rfine.kr/rd/rd.php?UID=2663596279 | https://www.serve.co.kr/redirect/nland?UID=2662858360 |
| `cpPcArticleBridgeUrl` |  |  |  |
| `cpMobileArticleUrl` |  |  | https://www.serve.co.kr/redirect/nland?UID=2662858360 |
| `cpPcArticleLinkUseAtArticleTitleYn` | false | false | false |
| `cpPcArticleLinkUseAtCpNameYn` | false | true | true |
| `cpMobileArticleLinkUseAtArticleTitleYn` | false | false | false |
| `cpMobileArticleLinkUseAtCpNameYn` | false | false | true |
| `representativeImgUrl` | /20261121_254/1795219670486jRYPn_JPEG/2663194725_20261121090748682859.jpg |  |  |
| `representativeImgTypeCode` | 10 |  |  |
| `representativeImgThumb` | f130_98 |  |  |
| `siteImageCount` | 0 | 0 | 0 |
| `isLocationShow` | false | false | false |
| `tradeCheckedByOwner` | false | false | false |
| `isDirectTrade` | false | false | false |
| `isInterest` | false | false | false |
| `isComplex` | true | true | true |
| `detailAddress` |  |  |  |
| `detailAddressYn` | N | N | N |
| `isSafeLessorOfHug` | false | false | false |
| `priceChangeState` | SAME | SAME | SAME |
| `isPriceModification` | false | false | false |
| `articleRealEstateTypeCode` | A01 | A01 | A01 |
| `articleRealEstateTypeName` | 아파트 | 아파트 | 아파트 |
| `realtorId` | (hidden in sample) | (hidden in sample) | (hidden in sample) |
| `latitude` | 37.526605 | 37.546948 | 37.546948 |
| `longitude` | 127.123276 | 127.138927 | 127.138927 |
| `cortarNo` | 1171000000 | 1171000000 | 1171000000 |
| `sourceUrl` | https://new.land.naver.com/complexes?ms=37.5145%2C127.1059%2C16&a=APT&e=RETAIL&… | https://new.land.naver.com/complexes?ms=37.5145%2C127.1059%2C16&a=APT&e=RETAIL&… | https://new.land.naver.com/complexes?ms=37.5145%2C127.1059%2C16&a=APT&e=RETAIL&… |
| `scrapedAt` | 2026-11-27T01:13:18.507166+00:00 | 2026-11-27T01:13:38.455880+00:00 | 2026-11-27T01:13:38.456100+00:00 |
| `address` | {"street":"성내동","unit":null,"locality":"강동구","region":"서울시","postalCode":null,"… | {"street":"천호동","unit":null,"locality":"강동구","region":"서울시","postalCode":null,"… | {"street":"천호동","unit":null,"locality":"강동구","region":"서울시","postalCode":null,"… |
| `geo` | {"lat":37.526605,"lng":127.123276} | {"lat":37.546948,"lng":127.138927} | {"lat":37.546948,"lng":127.138927} |
| `org` | {"name":"(hidden in sample)","id":"aethersyj"} | {"name":"(hidden in sample)","id":"(hidden in sample)"} | {"name":"로또공인중개사사무소","id":"(hidden in sample)"} |
| `web` | {"website":"http://www.aether-realty.com","socials":[]} | {"website":null,"socials":[]} | {"website":"https://naver.me/xDCDKFy8","socials":[]} |
| `leadSource` | detail | detail | detail |
| `leadReveal` | visible | visible | visible |
| `leadAbsences` | {"emails":"not_verified","web.socials":"not_verified"} | {"emails":"not_verified","web.socials":"not_verified","web.website":"not_verifi… | {"emails":"not_verified","web.socials":"not_verified"} |
| `dealPrice` | 220000 | 79000 | 79000 |
| `warrantPrice` |  |  |  |
| `monthlyRent` |  |  |  |
| `pricePerSpace` | 2790 | 2625 | 2625 |
| `areaName` | 260B | 99 | 99 |
| `exclusiveRate` | 83 | 85 | 85 |
| `floorLayer` | 단층 | 단층 | 단층 |
| `totalFloors` | 13 | 7 | 7 |
| `floorNumber` | 중 | 7 | 고 |
| `bathrooms` | 2 | 2 | 2 |
| `entranceType` | 계단식 | 계단식 | 계단식 |
| `moveInType` | 즉시입주 | 즉시입주 | 즉시입주 |
| `subwayWalkMinutes` | 10 | 8 | 8 |
| `heating` | 개별난방 | 개별난방 | 개별난방 |
| `heatingFuel` | 도시가스 | 도시가스 | 도시가스 |
| `parkingCount` | 48 | 27 | 27 |
| `parkingPerHousehold` | 2.52 | 1.5 | 1.5 |
| `totalHousehold` | 19 | 18 | 18 |
| `constructionCompany` | (주)삼성중공업 | 티티건설(주) | 티티건설(주) |
| `approvedYmd` | 19950828 | 20021218 | 20021218 |
| `vrExposed` | false | false | false |
| `mapLocationIndicationYn` | Y | Y | Y |
| `householdCountByPtp` | 16 | 6 | 6 |
| `totalDongCount` | 1 | 1 | 1 |
| `parkingPossibleYN` |  | Y | Y |
| `parkingPerHouseholdCount` | 2.5 | 1.5 | 1.5 |
| `grandPlanList` |  |  |  |
| `hasBuildingUnitInfo` | false | false | false |
| `isaleDealRestrictionCode` | N | N | N |
| `tradeBuildingTypeCode` | APT | APT | APT |
| `tradeCompleteYN` | N | N | N |
| `articleSubName` |  |  |  |
| `articleTypeCode` | A01 | A01 | A01 |
| `buildNo` | 2 | 1 | 1 |
| `cityNo` | 1100000000 | 1100000000 | 1100000000 |
| `ptpNo` | 3 | 1 | 1 |
| `duplexYN` | N | N | N |
| `exposeStartYMD` | 20261121 | 20261123 | 20261119 |
| `exposeEndYMD` | 20261221 | 20261223 | 20261219 |
| `isFalseHoodDeclared` | false | false | false |
| `isOwnerTradeCompleted` | false | false | false |
| `kisoConnectionYN` | Y | Y | Y |
| `moveInDiscussionPossibleYN` |  | 협의가능 |  |
| `moveInTypeCode` | MV001 | MV001 | MV001 |
| `originBuildingName` | 1 | 101 | 101 |
| `principalUse` | 공동주택 | 공동주택 | 공동주택 |
| `applyYN` | N | N | N |
| `buildingCoverageRatio` | - | - | - |
| `floorAreaRatio` | - | - | - |
| `directionBaseTypeCode` | LVRM | LVRM | LVRM |
| `directionTypeCode` | WS | SS | SS |
| `entranceTypeCode` | 10 | 10 | 10 |
| `buildingHighestFloor` | 13 | 7 | 7 |
| `complexHighestFloor` | 13 | 7 | 7 |
| `undergroundFloorCount` | - | - | - |
| `uppergroundFloorCount` | - | - | - |
| `floorInputMethodCode` | 20 | 10 | 20 |
| `floorTypeCode` | 20 | 00 | 10 |
| `buildingSpace` | 0 | 0 | 0 |
| `expectSpace` | 0 | 0 | 0 |
| `groundShareSpace` | 0 | 0 | 0 |
| `groundSpace` | 0 | 0 | 0 |
| `totalSpace` | 0 | 0 | 0 |
| `allRentPrice` | 0 | 0 | 0 |
| `allWarrantPrice` | 0 | 45000 | 0 |
| `bondPrice` | 0 | 0 | 0 |
| `financePrice` | 0 | 0 | 0 |
| `financeTypeCode` |  |  |  |
| `isalePrice` | 0 | 0 | 0 |
| `middlePayment` | 0 | 0 | 0 |
| `premiumPrice` | 0 | 0 | 0 |
| `images` | ["https://landthumb-phinf.pstatic.net/20261121_254/1795219670486jRYPn_JPEG/2663… |  |  |
| `imageCount` | 15 |  |  |
| `taxInfo` | {"acquisitionTax":66000000,"brokerFee":15400000,"totalPrice":77000000,"digitalR… | {"acquisitionTax":17933000,"brokerFee":3160000,"totalPrice":19726300,"digitalRe… | {"acquisitionTax":17933000,"brokerFee":3160000,"totalPrice":19726300,"digitalRe… |
| `maintenanceFee` | 400000 |  | 100000 |
| `chargeCodeType` | 02 | 01 | 02 |
| `chargeCriteriaCode` | 01 | 01 | 02 |
| `landPrice` | {"price":"1384000000","prevPrice":"1259000000","stdYmd":20260101,"stdYear":2026… | {"price":"326000000","prevPrice":"326000000","stdYmd":20260101,"stdYear":2026,"… | {"price":"326000000","prevPrice":"326000000","stdYmd":20260101,"stdYear":2026,"… |
| `agentAddress` | 서울특별시 강남구 삼성동 124-25 정해빌딩 101호 | 서울특별시 강동구 천호동 243-168, 1층 | 서울특별시 강동구 상암로4길 51, 101호 (암사동) |
| `badgeType` | noBadge | noBadge | noBadge |
| `dealCount` | 553 | 35 | 329 |
| `leaseCount` | 45 | 3 | 31 |
| `rentCount` | 87 | 34 | 119 |
| `shortTermRentCount` | 1 | 1 | 0 |
| `tradeCompleteCount` | 0 | 0 | 0 |
| `ownerArticleCount` | 336 | 45 | 165 |
| `establishRegistrationNo` | 11680-2025-00111 | 11740-2023-00063 | 11740-2022-00033 |
| `isCellPhoneExposure` | true | true | true |
| `isRepresentativeTelExposure` | true | true | true |
| `detailFetched` | true | true | true |
| `category` | APT | APT | APT |
| `categoryLabel` | 아파트 | 아파트 | 아파트 |
| `market` | complexes | complexes | complexes |
| `engine` | naver_http | naver_http | naver_http |
| `addressCheck` | {"status":"ok","precision":"city","countryCode":"KR","reference":{"city":"Seoul… | {"status":"ok","precision":"city","countryCode":"KR","reference":{"city":"Seoul… | {"status":"ok","precision":"city","countryCode":"KR","reference":{"city":"Seoul… |
| `profileImageUrl` |  |  | (hidden in sample) |

Prices keep the Korean notation shown by Naver; the sample hides broker names and public office or mobile phone numbers.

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
Use the OpenData MCP server to collect Naver Land Listings data. Request: District or city in South Korea: Songpa-gu; Sale, jeonse or monthly rent: For sale (매매); Property type: Apartments (아파트). Return up to 20 rows (one row per entity) as a table with these columns: id, complexNo, articleNo, realEstateTypeCode, realEstateTypeName, url, articleUrl, source, sourceLayer, channel. Tell me how many rows were delivered and what they cost before showing them.
```

**Prompt to analyse the CSV**

```text
I attached a CSV export of Naver Land Listings (170 columns, one row per entity). Group by complex name to compare homes in the same complex. Compare floor area and room counts to find similarly sized homes. Compare published price text for homes in the same complex and sale or rental category. Use only the values in the file and point out empty columns instead of guessing. Note: Prices keep the Korean notation shown by Naver; the sample hides broker names and public office or mobile phone numbers.
```

## n8n, Clay and Make

All three run `lentic_clockss/naver-land-scraper` with your Apify token; cap spending with `maxTotalChargeUsd`.

**Apify API**

```bash
curl -X POST "https://api.apify.com/v2/acts/lentic_clockss~naver-land-scraper/run-sync-get-dataset-items?maxTotalChargeUsd=1" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"location": "gangnam", "propertyType": "APT", "channel": "BUY", "scrapeDetails": true, "maxItems": 3}'
```

**n8n**: Apify node ([integration docs](https://docs.apify.com/platform/integrations/n8n)) → *Run an Actor and get dataset* → Actor `lentic_clockss/naver-land-scraper` → paste the example input. Or the [n8n-nodes-opendata-actors](https://github.com/kaneliu120/n8n-nodes-opendata-actors) community node with *Max Total Charge (USD)* (`maxTotalChargeUsd`, default $1).

**Clay**: *Run Apify Actor* ([Clay × Apify](https://www.clay.com/integrations/data-provider/apify)); replace the `{{…}}` placeholder with a column reference.

```json
{
  "actorId": "lentic_clockss/naver-land-scraper",
  "input": {
    "location": "gangnam",
    "propertyType": "APT",
    "channel": "BUY",
    "scrapeDetails": true,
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

### How much does it cost to scrape Naver Land?

The Actor uses pay-per-event pricing. The start event costs **$0.005**, charged once per GB of run memory with a minimum of one event. At the default **512 MB**, that is one $0.005 start event. Each delivered complex, article, iSale or realtor row has the same plan-specific row price.

| Apify plan | Price per row | Price per 1,000 rows |
| --- | --- | --- |
| Free | $0.003 | $3.00 |
| Starter | $0.0027 | $2.70 |
| Scale | $0.0024 | $2.40 |
| Business | $0.0021 | $2.10 |

Platinum and Diamond use the Business row price. Platform usage is included in these prices.

- `maxItems` applies to each start URL or selected property type. The default is 70; larger allowances are collected in parts of 70. All row types for that input share its allowance.
- Free Apify plan runs are capped at 200 rows across the run. This Actor also allows 10 runs in its free-plan trial; paid plans remove that trial run-count limit.
- The whole run stops at the **Maximum cost per run** you set (`maxTotalChargeUsd` in the API). This budget can reduce delivery below the requested allowance.
- The Apify Free plan includes **$5.00** in monthly usage credit (about **1,666 rows** at `$0.003` per row across Free-plan runs capped at 200 rows per run).

Example: two property types returning 3 rows each give 6 rows. On the Free plan at 512 MB, one start plus those rows costs **$0.005 + 6 × $0.003 = $0.023**. Fewer delivered rows mean fewer row charges.

### Limitations

- Apartments are the default; coverage also includes officetels, villas and detached or multi-family houses.
- Write districts outside Seoul with the city first; single apartment complexes and off-market pre-sale rights cannot be ordered.
- Private homeowner mobile numbers are not collected unless printed on the listing itself.
- You can request 1 to 100,000 rows, with 200, 1,000 and 5,000 as presets; fewer arrive if fewer homes match.

- Coverage is South Korean Naver Land property data, not general Naver search or overseas property portals.
- Results reflect the chosen area, category and available listings, not a complete national inventory.
- URL acceptance does not mean every Naver page is a supported search. Prefer the map paths described above.
- Apartment detail searches omit complexes whose article lists cannot be retrieved; they do not replace missing articles with billed complex summaries.
- Contact fields are not guaranteed. Office addresses and property coordinates may refer to different places.
- `complexAreas` is capped at 50 entries and `isaleDetail.relatedComplexes` at 20. These are attributes on a parent row, not separately billed rows.
- A plain (not graceful) abort stops the run immediately and delivers nothing.

## FAQ

**What information is in the Naver Land listings file?**

Each row describes one home, with its complex, property type, location and link. You can compare floor area, floor level and room counts. Prices keep the Korean won text as printed, and labels distinguish 매매 sale, 전세 jeonse and 월세 monthly rent. Public broker names and office or mobile phones can appear. Private homeowner phones are excluded unless printed on the listing itself. The sample on this page shows the exact column names.

**How do I order Naver Land listings for Gangnam or another district?**

Name a Korean district or city such as Gangnam, Bundang or Busan; for a district outside Seoul put the city first, as in Busan Haeundae-gu. Then choose For sale (매매), Jeonse lease (전세), Monthly rent (월세) or Jeonse or monthly rent (전세/월세), and if you like a Property type: Apartments (아파트), Officetels (오피스텔), Villas and row houses (빌라/연립), or Detached and multi-family (단독/다가구). A single apartment complex (danji) cannot be ordered on its own.

**Are jeonse listings included in Naver Land data?**

Yes. All publicly listed trade types are covered: sale, jeonse and monthly rent, from public residential listings on Naver Real Estate across South Korea. Off-market pre-sale rights are not covered. You can order any whole number of rows from 1 to 100,000, with 200, 1,000 and 5,000 as presets; if fewer listings match, you receive only those.

**Can I track jeonse listings in Busan from Naver Land?**

Yes. Order Busan as the district with Jeonse lease (전세) and the number of rows you need. Each row holds the displayed price, floor area, floor level and complex name, so you can compare jeonse deposits across complexes and floors in a spreadsheet. For Gangnam apartment sales, enter Gangnam and choose For sale (매매) instead.

**When will I receive my Naver Land CSV?**

Naver Land listings for your district or city are collected after payment. Most orders arrive within 24–48 hours of paying and every order within 72 hours; you download the CSV from your order page. If the district has fewer listings of your trade type than the rows you paid for, the amount for the missing rows is credited to your account balance automatically.

**Is it legal to scrape Naver Land?**

Public availability does not grant unrestricted reuse. You are responsible for Naver's terms and applicable data-protection law. Using personal data, including named broker contacts, requires a lawful basis. Seek legal advice for your intended use.

**Why did my run end as ABORTED?**

Runs no longer pause as ABORTED when the timeout is too short; they end SUCCEEDED with partial results, as described above. ABORTED means the run was aborted. Use Abort gracefully to keep the rows collected so far and get a cursor.

**How many results can I get?**

Set maxItems from 1 to 500 per input. Available matches, maxComplexes , maxPages , the free-plan cap and your maximum cost can reduce the count. A requested count is an upper limit, not a guarantee.

**Why are some fields empty?**

Different row types expose different information. Basic complex rows are not individual listings. Details are off by default; enable them when needed. Email addresses remain empty, and phone or address completeness varies.

**Why do `leadAbsences` reasons look different from earlier runs?**

From November 2026 the reasons are English codes; earlier runs used Chinese labels. If you filter on the old labels, switch to the new codes: Field Earlier label (JSON-escaped) New value Empty phones , person , org "\u672a\u9a8c\u8bc1" not_verified emails , web.socials "\u672c\u7ad9\u65e0\uff1a " not_verified Empty web.website , homePageUrl key present and empty "\u672c\u7ad9\u65e0\uff1a " Not on source: articleRealtor.homePageUrl is empty on this payload ( realtor.homePageUrl on realtor details) Empty web.website , any other case "\u672c\u7ad9\u65e0\uff1a " not_verified Only Not on source keeps a quality entry.

**How do I collect jeonse, monthly rentals or officetels?**

Use JEONSE , MONTHLY or RENT in channel . Choose OPST for officetels or rooms for one-room and two-room rentals. Map URL trade settings take precedence when present.

**Can I collect iSale and property broker offices?**

Use ISALE or isale for new developments, and realtors for offices; enable scrapeDetails for additional available fields.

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
