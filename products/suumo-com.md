# SUUMO Japan Property Listings | Rent & Sale Homes

**SUUMO 日本房产房源｜出租与在售住宅**

Real estate / 房产 · Source: suumo.jp · Full web page: [https://kaneliu120.github.io/datasets/suumo-com/](https://kaneliu120.github.io/datasets/suumo-com/)

A spreadsheet of public SUUMO (suumo.jp) residential listings from all 47 prefectures of Japan, collected for the prefecture, city or ward and rent or sale type you choose.

| | |
|---|---|
| Coverage | Japanese apartments, new builds, detached houses and rentals across Japan from SUUMO.jp, one row per entity. |
| Collection modes | Web searches and property URLs, App listings by area code, Map searches |
| Row contract | 1 row = 1 entity. Each row is one public SUUMO residential or land listing for your Prefecture, city or ward in Japan. |
| Output fields | 36 documented; free sample has 58 columns, collected 2026-11-27 |
| Order size | 1–100,000 rows per shop order (default 200) |

## Where to get it

| Channel | Link |
|---|---|
| OpenData Shop | [Order as CSV or Excel (English product page)](https://shop.opendata.best/products/suumo-listings) |
| OpenData Shop | [中文商品页](https://shop.opendata.best/products/suumo-listings?lang=zh) |
| Free sample | [Online sample preview](https://shop.opendata.best/samples/suumo-listings) |
| Free sample | [Download the sample CSV (no login)](https://shop.opendata.best/samples/suumo-listings.csv) |
| Claude | [Connect Claude to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-claude) |
| Gemini | [Connect Gemini CLI to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-gemini) |
| MCP gateway | [OpenAPI description of this source's MCP tool](https://ai.opendata.best/s/suumo-com/openapi.json) |
| Apify Store | [Apify Actor suumo-property-scraper](https://apify.com/lentic_clockss/suumo-property-scraper) |
| x402 (USDC on Base) | [OpenAPI description, pay per row without an account](https://x402.opendata.best/s/suumo-com/openapi.json) |
| RapidAPI | [RapidAPI listing (Regional Property Data team)](https://rapidapi.com/opendata-best-regional-property-data/api/suumo-japan-property-listings-data) |
| APIHub.io gateway | [OpenAPI 3.0 description of the APIHub.io gateway](https://ah-suumo-com.opendata.best/s/suumo-com/openapi.json) |
| n8n | [n8n-nodes-opendata-actors (OpenData Catalog node, source suumo-com)](https://www.npmjs.com/package/n8n-nodes-opendata-actors) |
| Wiki | [Encyclopedia article for this Actor / Worker](https://kaneliu120.github.io/wiki/actors/suumo-com/) |
| Wiki | [Directory of all public Apify Actors and Workers](https://kaneliu120.github.io/wiki/apify-actors/) |
| Hugging Face | [Sample CSV on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/samples/suumo-listings.csv) |
| Hugging Face | [Product documentation on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/products/suumo-com.md) |
| Web page | [https://kaneliu120.github.io/datasets/suumo-com/](https://kaneliu120.github.io/datasets/suumo-com/) |

MCP endpoint for this source: `https://ai.opendata.best/s/suumo-com/mcp` · all sources: `https://ai.opendata.best/mcp` (MCP clients only).

x402 pay-per-call endpoint: `https://x402.opendata.best/s/suumo-com/v1/search` (402 quote, USDC on Base).

## Overview

You get a file with one row per listing, read from public SUUMO pages for your chosen prefecture, city or ward.

You can compare prices in Japanese yen, room layouts such as 1K or 1LDK and living area in square meters. Land area appears when the site shows it and can be empty. Listing addresses, nearby stations, photos and links help you review properties. Published agency contacts may be included; emails can be empty.

Coverage includes residential properties and land on suumo.jp across all 47 prefectures of Japan.

### What the file contains

- **Property and location.** You get property types, listing addresses and nearby station access.
- **Prices and room layouts.** You can compare yen prices, room layouts and living area; land area is included when the site shows it and can be empty.
- **Photos and home details.** You can review photos, building age, floor level and available move-in details, with links to the listings.
- **Published agency contacts.** You get published contact names, phones, fax numbers and emails when available; emails can be empty.

### What does SUUMO Scraper do?

SUUMO Scraper collects property data from `suumo.jp` for Tokyo, Osaka, and other Japanese prefectures. Use the rows to compare asking prices, monitor rental supply, or build a property research dataset. Asking prices are not completed transaction prices.

- **Web searches and details:** use `startUrls` for an existing search or property page, or `location` for an area search.
- **App listings:** set `provider` to `app` and search by `prefectureCode` with an optional `cityCode`.
- **Map searches:** set `provider` to `map` with `bbox` and `prefectureCode`. Rentals also require `cityCode`.
- **Detail fields:** `scrapeDetails` is on by default. It adds available details to the same row, not a separately billed contact row.

### What data can you extract from SUUMO?

Fields vary by property category and source. Examples below are illustrative, not current offers.

| Field | Description | Example |
| --- | --- | --- |
| `id` | Listing identifier; some floor plans use a composite identifier | `12345678` |
| `url` | SUUMO source link | `https://suumo.jp/ms/chuko/tokyo/sc_shinjuku/nc_12345678/` |
| `propertyType` | Property category | `chuko_mansion` |
| `channel` | Sale or rent | `BUY` |
| `title` | Listing headline | `Example condominium` |
| `buildingName` | Building name, when shown | `Example building` |
| `price` | Original asking-price text | `2880万円` |
| `priceAmount` | Numeric amount in JPY; lower end for a range | `28800000` |
| `priceMin` | Lowest amount in a price range | `28800000` |
| `priceMax` | Highest amount in a price range | `32000000` |
| `floorPlan` | Layout | `1LDK` |
| `exclusiveAreaSqm` | Apartment area in square metres | `42.8` |
| `landAreaSqm` | Land area in square metres | `100` |
| `buildingAreaSqm` | House area in square metres | `85.2` |
| `listingAddress` | Property address as shown | `Example property address` |
| `address` | Structured address; may describe the agency rather than the property | `{"country":"JP","full":"Example office address"}` |
| `access` | Station and transport access | `Example Station, 6 minutes on foot` |
| `builtYearMonth` | Construction date text | `2005年3月` |
| `administrationFee` | Management fee text | `8000円` |
| `deposit` | Rental deposit text | `1ヶ月` |
| `keyMoney` | Rental key-money text | `1ヶ月` |
| `images` | Available image URLs | `[]` |
| `geo` | Coordinates, when available | `{"lat":35.69,"lng":139.70}` |
| `phones` | Public agency numbers | `[{"value":"+1 555 0100","type":"agency"}]` |
| `emails` | Public email addresses; placeholders are discarded | `[]` |
| `org` | Agency name, identifier, and license when available | `{"name":"Example agency"}` |
| `person` | Named agent, when shown | `{"name":"Jane Doe","role":"Agent"}` |
| `web` | Public company website and social links when found | `{"website":null,"socials":[]}` |
| `leadAbsences` | Reasons for missing contact fields | `{}` |
| `scrapedAt` | Collection timestamp | `2026-10-24T00:00:00Z` |

Use `listingAddress` for property analysis. Do not assume `address` is the property address. `officeAddress`, when present, holds the agency address separately. `listingCode` can preserve the detail-page identifier when `id` represents a floor plan.

### How to scrape SUUMO

1. Open SUUMO Scraper in Apify Console. A free Apify account is enough to try it.
2. Fill `location`, for example `tokyo/sc_shinjuku`, or paste a search URL into `startUrls`.
3. Set `maxItems` to `5` for your first run.
4. Click **Start** and wait for completion.
5. Download the dataset or read it through the API.

Empty input starts a billed example search for used condominiums in Shinjuku, limited to 3 rows. A target selects the search operation but not `provider`; set that explicitly for App or map searches.

#### Web searches and property URLs

Leave `provider` at the default (Web pages). A `startUrls` search URL sets the area and property category instead of `location` and `propertyType`; use full `suumo.jp`/`www.suumo.jp` HTTPS links (sale detail `nc_`, rental detail `jnc_`).

For area searches, use a city or ward path such as `tokyo/sc_shinjuku` or `osaka/sc_osakashikita`. A bare prefecture can lead to an index rather than listings. Some familiar place names resolve, but explicit paths are less ambiguous.

#### App listings by area code

Use `provider: "app"` with a two-digit `prefectureCode` (e.g. `13` Tokyo, `27` Osaka); a five-digit `cityCode` starting with the prefecture code narrows the area. Leave `startUrls` empty.

#### Map searches

Use `provider: "map"`, `prefectureCode`, and `bbox` (four corners or a centre and radius); rental searches need a matching `cityCode` and `startUrls` empty. With `scrapeDetails: false`, rows contain map identifiers, links and coordinates, not full details; rental markers can represent buildings rather than units.

### What you can do with it

- Sort by living area to compare similarly sized homes.
- Filter by room layout to compare matching rental types.
- Compare yen asking prices for homes with similar living areas.

### Why use this SUUMO scraper?

- **Pay per delivered row.** Failed page attempts do not create billable property rows.
- **Keep delivered results.** A run that reaches its timeout delivers the rows collected so far and gives you a cursor to continue.
- **Understand missing fields.** Unavailable values remain empty or absent, and contact fields can include absence reasons.
- **Use several URLs.** Submit several targets with a row allowance for each and one spending limit for the run.
- **No proxy setup.** You do not need to set up proxies or supply a SUUMO login.

## 中文说明

每条是一处 SUUMO 公开住宅或土地房源，来自所填“日本的都道府县、市或区”。选择“房产类型”来确定租赁或出售，再比较日元价格、户型和有提供的住房面积。

你会得到一份文件，每条是一处房源，来自你所选都道府县、市或区的 SUUMO 公开页面。

你可以比较日元价格、1K 或 1LDK 等户型，以及以平方米计的居住面积。土地面积仅在网站显示时提供，可能为空。房源地址、附近车站、照片和链接方便你了解房产。文件可能包含已公开的中介联系方式；邮箱可能为空。

覆盖日本全部 47 个都道府县在 suumo.jp 上的住宅和土地房源。

- **房产与位置**：你会得到房产类型、房源地址和附近车站的交通信息。
- **价格与户型**：你可以比较日元价格、户型和居住面积；土地面积仅在网站显示时提供，可能为空。
- **照片与住房详情**：你可以查看照片、楼龄、楼层、有提供的入住信息，以及房源链接。
- **中介公开联系方式**：有提供时，你会得到公开的联系人姓名、电话、传真和邮箱；邮箱可能为空。

**用法**

- 按居住面积排序，比较面积相近的住房。
- 按户型筛选，比较同类出租住房。
- 比较居住面积相近的住房的日元挂牌价。

**限制**

- 不提供按铁路线或车站搜索，也不提供户型表单筛选；请下载后筛选户型。
- 不含 REINS 经纪人权限、未公开挂牌房产、日本其他平台、看房或担保人服务。
- 可要 1 至 100,000 条，预设有 200、1,000 和 5,000 条；匹配房源少时交付也会较少。
- 土地面积和公开联系方式可能为空。

## Input parameters

All 16 parameters of the Apify Actor `lentic_clockss/suumo-property-scraper` (from its input schema).

| Parameter | Title | Type | Default / allowed | What it does |
|---|---|---|---|---|
| `startUrls` | Start URLs | array | — | SUUMO search or property detail URLs, each with its own maxItems allowance. Use full HTTPS links on suumo.jp or www.suumo.jp; search URLs select the area and property category. |
| `location` | Location path | string | — | Use a SUUMO city or ward path, such as tokyo/sc_shinjuku or osaka/sc_osakashikita, rather than a bare prefecture. This selects one area when startUrls is empty; some familiar place names are also accepted. |
| `propertyType` | Property type | string | default `"chuko_mansion"`; one of `chuko_mansion`, `shinchiku_mansion`, `ikkodate`, `chukoikkodate`, `tochi`, `chintai` | Property category for an area or code-based search. A web search URL selects its own category. |
| `channel` | Sale or rent (compatibility setting) | string | default `"BUY"`; one of `BUY`, `RENT` | Prefer propertyType for category selection. RENT selects rentals when propertyType is omitted or left at chuko_mansion; an explicit non-default category wins. |
| `maxItems` | Maximum rows per input | integer | default `70`; 1–2000 | Maximum rows for each URL or selected area, from 1 to 2,000, with a default of 70; larger requests are collected in smaller parts. The whole run also respects your spending cap and, on the Free plan, the limits of 200 rows per run and 10 runs total. |
| `maxPages` | Search page setting | integer | default `1`; 1–100 | Page setting from 1 to 100. Collection may continue beyond this value to reach maxItems, so use maxItems and the run spending cap to limit collection. |
| `scrapeDetails` | Scrape detail pages | boolean | default `true` | Include available detail-page fields in each row. App rental detail pages are skipped; existing App listing and contact fields remain included. |
| `provider` | Listing source | string | default `"curl"`; one of `curl`, `app`, `map` | Choose web pages for URLs or location, App listings for administrative codes, or map search for a map area. App and map searches require prefectureCode and do not accept startUrls. |
| `prefectureCode` | Prefecture code | string | — | Two-digit code from 01 to 47, required for App and map searches; use 13 for Tokyo or 27 for Osaka. Leave empty for web searches. |
| `cityCode` | City or ward code | string | — | Five-digit city or ward code, such as 13104 for Shinjuku, starting with prefectureCode. Optional for App and sale map searches; required for map rentals. |
| `bbox` | Map area | object | — | Required for map searches: enter corners {lat1,lng1,lat2,lng2} or a centre and radius {lat,lng,radiusKm}. Coordinates are degrees and the radius is kilometres. |
| `pageSize` | App listings per page | integer | default `50`; 1–50 | Requested App listings per page, from 1 to 50. maxItems limits the delivered rows for the selected area. |
| `requestDelayMillis` | Delay between requests (ms) | integer | default `800`; 0–15000 | Delay between collection requests in milliseconds, from 0 to 15,000. |
| `maxConcurrency` | Request concurrency | integer | default `2`; 1–8 | Requested number of concurrent detail-page requests, from 1 to 8. Map detail collection can use at least 4. |
| `workerBaseUrl` | Developer test URL | string | — | Leave empty. Used only by the developer for testing. |
| `cursor` | Continue from cursor | string | — | Continue a run that stopped at its time limit or was aborted gracefully: paste RUN_SUMMARY.nextCursor from that run and keep the rest of the input the same. A cursor works once and is valid for 6 hours. Usually leave empty. |

### Example input

**Example input**

```json
{
  "location": "tokyo/sc_shinjuku",
  "propertyType": "chuko_mansion",
  "maxItems": 5
}
```

**Example input**

```json
{
  "startUrls": [
    {
      "url": "https://suumo.jp/chintai/tokyo/sc_shinjuku/"
    }
  ],
  "maxItems": 5
}
```

**Example input**

```json
{
  "provider": "app",
  "prefectureCode": "13",
  "cityCode": "13104",
  "propertyType": "chuko_mansion",
  "maxItems": 5
}
```

## Output fields

| Field | Type | Title | Description |
|---|---|---|---|
| `id` | string \| number |  | Listing identifier. Some floor-plan rows use a building identifier plus plan index; listingCode preserves the detail-page identifier when it differs. |
| `url` | string |  |  |
| `source` | string |  |  |
| `sourceLayer` | string |  |  |
| `sourceEndpoint` | string |  | Source link used for the row. Its format depends on the selected listing source. |
| `listingCode` | string \| null |  | Detail-page listing identifier when it differs from a composite floor-plan identifier; otherwise absent. |
| `projectCode` | string \| null |  |  |
| `officeAddress` | object \| null |  |  |
| `totalUnits` | string \| null |  |  |
| `moveIn` | string \| null |  |  |
| `updatedAtSource` | string \| null |  |  |
| `businessHours` | string \| null |  |  |
| `regularHoliday` | string \| null |  |  |
| `propertyType` | string |  |  |
| `channel` | string |  |  |
| `title` | string |  |  |
| `buildingName` | string \| null |  |  |
| `price` | string |  |  |
| `priceAmount` | number \| null |  |  |
| `floorPlan` | string \| null |  |  |
| `exclusiveAreaSqm` | number \| null |  |  |
| `landAreaSqm` | number \| null |  |  |
| `buildingAreaSqm` | number \| null |  |  |
| `address` | string \| object \| null |  |  |
| `access` | string \| null |  |  |
| `scrapedAt` | string |  |  |
| `listingAddress` | string \| null |  |  |
| `phones` | array \| null |  |  |
| `emails` | array \| null |  |  |
| `geo` | object \| null |  |  |
| `person` | object \| null |  |  |
| `org` | object \| null |  |  |
| `web` | object \| null |  |  |
| `leadSource` | string \| null |  |  |
| `leadReveal` | string \| null |  |  |
| `leadAbsences` | object \| null |  |  |

## Sample preview

All 3 rows of the free sample, one column per line; personal contact columns removed and emails masked. [Full sample CSV](https://shop.opendata.best/samples/suumo-listings.csv)

| Column | Row 1 | Row 2 | Row 3 |
|---|---|---|---|
| `id` | 000111084883 | 000110649606 | 000111358053 |
| `buildingId` | 000111084883 | 000110649606 | 000111358053 |
| `planIndex` |  |  |  |
| `url` | https://suumo.jp/chintai/jnc_000111084883/ | https://suumo.jp/chintai/jnc_000110649606/ | https://suumo.jp/chintai/jnc_000111358053/ |
| `source` | suumo | suumo | suumo |
| `sourceLayer` | srp+ldp | srp+ldp | srp+ldp |
| `sourceSearchUrl` | https://suumo.jp/chintai/tokyo/sc_shibuya/ | https://suumo.jp/chintai/tokyo/sc_shibuya/ | https://suumo.jp/chintai/tokyo/sc_shibuya/ |
| `propertyType` | chintai | chintai | chintai |
| `channel` | RENT | RENT | RENT |
| `title` | ＪＲ山手線 恵比寿駅 9階建 築12年 | ＪＲ山手線 恵比寿駅 9階建 築12年 | ＪＲ山手線 恵比寿駅 9階建 築12年 |
| `buildingName` | ＪＲ山手線 | ＪＲ山手線 | ＪＲ山手線 |
| `buildingType` | マンション | マンション | マンション |
| `priceAmount` | 154000 | 161000 | 310000 |
| `priceMin` | 154000 | 161000 | 310000 |
| `priceMax` | 154000 | 161000 | 310000 |
| `currency` | JPY | JPY | JPY |
| `price` | 15.4万円 | 16.1万円 | 31万円 |
| `administrationFee` | 10000円 | 10000円 | 10000円 |
| `administrationFeeAmount` | 10000 | 10000 | 10000 |
| `deposit` | 15.4万円 | 16.1万円 | 31万円 |
| `depositAmount` | 154000 | 161000 | 310000 |
| `keyMoney` | 15.4万円 | 16.1万円 | 46.5万円 |
| `keyMoneyAmount` | 154000 | 161000 | 465000 |
| `landArea` |  |  |  |
| `landAreaSqm` |  |  |  |
| `buildingArea` |  |  |  |
| `buildingAreaSqm` |  |  |  |
| `unitPriceTsubo` |  |  |  |
| `coverageRatio` |  |  |  |
| `balconyArea` |  |  |  |
| `address` | {"street":"広尾1-9-15","unit":null,"locality":"渋谷区","region":"東京都","postalCode":n… | {"street":"本部会員 / （公社）首都圏不動産公正取引協議会加盟 店舗詳細を見る 19時以降も","unit":null,"locality":nu… | {"street":"本部会員 / （公社）首都圏不動産公正取引協議会加盟 店舗詳細を見る 駅徒歩3分以内 19時以降も","unit":null,"loca… |
| `listingAddress` | 東京都渋谷区恵比寿１ | 東京都渋谷区恵比寿１ | 東京都渋谷区恵比寿１ |
| `access` | ＪＲ山手線/恵比寿駅 歩7分 / 東京メトロ日比谷線/広尾駅 歩14分 / 東急東横線/代官山駅 歩19分 | ＪＲ山手線/恵比寿駅 歩7分 / 東京メトロ日比谷線/広尾駅 歩14分 / 東急東横線/代官山駅 歩19分 | ＪＲ山手線/恵比寿駅 歩7分 / 東京メトロ日比谷線/広尾駅 歩14分 / 東急東横線/代官山駅 歩19分 |
| `floor` | 8階 | 8階 | 9階 |
| `buildingAge` | 築12年 | 築12年 | 築12年 |
| `buildingFloors` | 9階建 | 9階建 | 9階建 |
| `builtYearMonth` | 2015年3月 | 2015年3月 | 2015年3月 |
| `images` | ["https://img01.suumo.com/front/gazo/fr/bukken/923/100534120923/100534120923_go… | ["https://img01.suumo.com/front/gazo/fr/bukken/949/100533263949/100533263949_go… | ["https://img01.suumo.com/front/gazo/fr/bukken/120/100538884120/100538884120_go… |
| `imageCount` | 30 | 30 | 30 |
| `scrapedAt` | 2026-11-27T01:13:44.157826+00:00 | 2026-11-27T01:13:44.230565+00:00 | 2026-11-27T01:13:47.174033+00:00 |
| `floorPlan` | 1K | 1K | 2LDK |
| `exclusiveArea` | 28.17m 2 | 28.17m 2 | 50.23m 2 |
| `exclusiveAreaSqm` | 28.17 | 28.17 | 50.23 |
| `sourceEndpoint` | https://suumo.jp/chintai/jnc_000111084883/ | https://suumo.jp/chintai/jnc_000110649606/ | https://suumo.jp/chintai/jnc_000111358053/ |
| `geo` |  |  |  |
| `org` | {"name":"センチュリー21(株)ランドインテリジェンス","id":null,"license":"東京都知事（４）第８６０３７号"} | {"name":"Wiz(株)","id":null,"license":"東京都知事（１）第１０７２５８号"} | {"name":"センター店(株)TORAICHI","id":null,"license":"東京都知事（１）第１１０３９７号"} |
| `web` | {"website":null,"socials":[]} | {"website":null,"socials":[]} | {"website":null,"socials":[]} |
| `leadSource` | detail | detail | detail |
| `leadReveal` | visible | visible | visible |
| `leadAbsences` | {"emails":"not_verified (no email address was found on the pages read for this … | {"emails":"not_verified (no email address was found on the pages read for this … | {"emails":"not_verified (no email address was found on the pages read for this … |
| `orientation` | 北 | 北 | 南 |
| `structure` | 鉄筋コン | 鉄筋コン | 鉄筋コン |
| `description` | 待望の恵比寿エリアH27年築×駅近★分譲仕様人気レジデンス★最新鋭の設備★2口システムキッチン★追焚★浴室乾燥★独立洗面★宅配ボックス★広尾駅徒歩圏 | 巡回管理 | 巡回管理 |
| `rawFields` | {"所在地":"東京都渋谷区恵比寿１","駅徒歩":"ＪＲ山手線/恵比寿駅 歩7分 東京メトロ日比谷線/広尾駅 歩12分","間取り":"1K","専有面積"… | {"所在地":"東京都渋谷区恵比寿１","駅徒歩":"ＪＲ山手線/恵比寿駅 歩7分 東京メトロ日比谷線/恵比寿駅 歩7分 東急東横線/代官山駅 歩15分","… | {"所在地":"東京都渋谷区恵比寿１","駅徒歩":"ＪＲ山手線/恵比寿駅 歩7分 東京メトロ日比谷線/広尾駅 歩14分 東急東横線/代官山駅 歩19分","… |
| `moveIn` | 即 | '26年12月下旬 | 相談 |
| `updatedAtSource` | 2026/11/26 | 2026/11/20 | 2026/11/26 |
| `officeAddress` | {"street":"広尾1-9-15","unit":null,"locality":"渋谷区","region":"東京都","postalCode":n… | {"street":"本部会員 / （公社）首都圏不動産公正取引協議会加盟 店舗詳細を見る 19時以降も","unit":null,"locality":nu… | {"street":"本部会員 / （公社）首都圏不動産公正取引協議会加盟 店舗詳細を見る 駅徒歩3分以内 19時以降も","unit":null,"loca… |
| `addressCheck` | {"status":"ok","precision":"city","countryCode":"JP","reference":{"city":"Shibu… | {"status":"ok","precision":"country","countryCode":"JP","notes":["no_street_add… | {"status":"ok","precision":"country","countryCode":"JP","notes":["no_street_add… |

Land area and emails can be empty; the sample hides phones that may be included when published.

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
Use the OpenData MCP server to collect SUUMO Japan Property Listings data. Request: Prefecture, city or ward in Japan: shibuya; Property type: Homes to rent (chintai). Return up to 20 rows (one row per entity) as a table with these columns: id, buildingId, planIndex, url, source, sourceLayer, sourceSearchUrl, propertyType, channel, title. Tell me how many rows were delivered and what they cost before showing them.
```

**Prompt to analyse the CSV**

```text
I attached a CSV export of SUUMO Japan Property Listings (58 columns, one row per entity). Sort by living area to compare similarly sized homes. Filter by room layout to compare matching rental types. Compare yen asking prices for homes with similar living areas. Use only the values in the file and point out empty columns instead of guessing. Note: Land area and emails can be empty; the sample hides phones that may be included when published.
```

## n8n, Clay and Make

All three run `lentic_clockss/suumo-property-scraper` with your Apify token; cap spending with `maxTotalChargeUsd`.

**Apify API**

```bash
curl -X POST "https://api.apify.com/v2/acts/lentic_clockss~suumo-property-scraper/run-sync-get-dataset-items?maxTotalChargeUsd=1" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"location": "tokyo/sc_shinjuku", "propertyType": "chuko_mansion", "maxItems": 5}'
```

**n8n**: Apify node ([integration docs](https://docs.apify.com/platform/integrations/n8n)) → *Run an Actor and get dataset* → Actor `lentic_clockss/suumo-property-scraper` → paste the example input. Or the [n8n-nodes-opendata-actors](https://github.com/kaneliu120/n8n-nodes-opendata-actors) community node with *Max Total Charge (USD)* (`maxTotalChargeUsd`, default $1).

**Clay**: *Run Apify Actor* ([Clay × Apify](https://www.clay.com/integrations/data-provider/apify)); replace the `{{…}}` placeholder with a column reference.

```json
{
  "actorId": "lentic_clockss/suumo-property-scraper",
  "input": {
    "location": "tokyo/sc_shinjuku",
    "propertyType": "chuko_mansion",
    "maxItems": 5,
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

### How much does it cost to scrape SUUMO?

The Actor uses pay-per-event pricing. The start event costs $0.005 per GB of selected run memory, with a minimum of one event. At the default 512 MB, the start fee is $0.005. Platform usage is included in these prices.

| Apify plan | Price per row | Price per 1,000 rows |
| --- | --- | --- |
| Free | $0.003 | $3.00 |
| Starter | $0.0027 | $2.70 |
| Scale | $0.0024 | $2.40 |
| Business | $0.0021 | $2.10 |
| Platinum | $0.0021 | $2.10 |
| Diamond | $0.0021 | $2.10 |

- `maxItems` applies to each URL or selected area. The default is 70, and the accepted range is 1–2,000. Larger requests are collected in smaller parts.
- Free Apify plan users are limited to 200 rows per run and 10 runs of this Actor in total. These are limits set by the developer.
- The whole run stops at **Maximum cost per run**, named `maxTotalChargeUsd` in the API. The per-input allowance does not override this spending cap.
- The Apify Free plan includes **$5.00** in monthly usage credit (about **1,666 rows** at `$0.003` per row across Free-plan runs capped at 200 rows per run).

Example: one input delivering 5 rows at the default 512 MB costs `5 × $0.003 + $0.005 = $0.020` on the Free plan. Returning fewer rows reduces the row charge; a run with no delivered rows can still incur the start fee.

### Limitations

- Rail-line or station searches and room-layout form filters are not offered; filter layouts after download.
- REINS broker access, off-market properties, other Japanese portals and viewing or guarantor services are excluded.
- You can order 1 to 100,000 rows, with 200, 1,000 and 5,000 as presets, but fewer arrive if fewer listings match.
- Land area and public contacts can be empty.

- Japan only. `/kasu/`, `/chintai/soba/`, specialty `nj_` pages, magazine pages, and rental subtype hubs are not supported listing searches.
- Full HTTPS links are safer than shortened or scheme-less URLs. Acceptance by input validation does not guarantee a supported page.
- Large map areas can be truncated. Split them into smaller areas; map results are not a promise of every listing.
- App rental detail pages are skipped; available App listing and contact fields remain included.
- Missing emails, social links, coordinates, or named agents are not filled with guesses. No member-only information is promised.
- A plain (not graceful) abort stops the run immediately and delivers nothing.

## FAQ

**What information is in the SUUMO listings file?**

Each row describes a property, with its type, listing address and link. You can compare prices in Japanese yen, living area in square meters and layouts such as 1K or 1LDK. Land area is included when the site shows it and can be empty. Published contact names, phones, fax numbers and emails may be included. Emails can be empty. The sample on this page shows the exact column names.

**How do I order SUUMO listings for a prefecture, city or ward?**

Name a prefecture, city or ward in romaji or Japanese, such as tokyo, shibuya or 新宿区, and pick the property type, which also sets rent or sale, for example Homes to rent (chintai) or Used condos for sale (chuko mansion). Searching by rail line or station is not offered. The property type is the only filter; room layout is a column you can filter after download.

**Does the SUUMO file include other Japanese portals or off-market homes?**

No. The file is dedicated to public SUUMO listings across all 47 prefectures; other Japanese portals and unadvertised off-market properties are not included. You can order any whole number of rows from 1 to 100,000, with 200, 1,000 and 5,000 as presets, and fewer are delivered if fewer listings match.

**Can I get Tokyo rental apartments from SUUMO in a spreadsheet?**

Yes. Order tokyo, or a ward such as shibuya, with Homes to rent (chintai) and the number of rows. You can compare rents by room layout and living area and review listing addresses and links. Used condominiums for sale in Osaka are ordered the same way.

**When will my SUUMO listings file arrive?**

SUUMO listings for your prefecture, city or ward are collected after you pay. Most orders arrive within 24–48 hours of payment and all within 72 hours, as a CSV you download from the order page. If fewer rent or sale listings match your area than the rows you paid for, the amount for the missing rows is credited to your account balance automatically.

**Is it legal to scrape SUUMO?**

Public availability is not permission for every use. You are responsible for complying with SUUMO's terms and applicable data-protection law. Personal-data processing needs a lawful basis; seek qualified advice if unsure about your intended use.

**Why did my run end as ABORTED?**

Runs no longer pause as ABORTED when the timeout is too short; they end SUCCEEDED with partial results, as described above. ABORTED means the run was aborted. Use Abort gracefully to keep the rows collected so far and get a cursor.

**How many results can I get?**

Request up to 2,000 rows per input with maxItems . Actual delivery depends on available listings, successful collection, your spending cap, and the Free plan limits. A requested count is not a guarantee of that many matches.

**Why are some fields empty?**

Fields differ across search pages, detail pages, App listings, and map markers. Detail collection can add information but cannot create missing data. Contact availability varies; check leadAbsences and run warnings.

**Why are `leadAbsences` reasons in English now?**

Rows written since 2026-11-13 09:13 UTC carry English leadAbsences codes with a note, such as not_verified (no email address was found on the pages read for this row) . Earlier rows keep the old labels. Earlier label (JSON-escaped) New code "\u672c\u7ad9\u65e0" not_on_list_page for phones and org on search rows and for geo and person on sale search rows; otherwise not_verified "\u672a\u9a8c\u8bc1" not_verified not_on_list_page means the search card lacks the field; scrapeDetails can fill phones, agency names, and (for sale listings) coordinates and the contact person from the detail page. not_verified means the Actor did not confirm the field, not that the listing has none.

**How do I select rentals, new condos, or land?**

Choose chintai , shinchiku_mansion , or tochi in propertyType . For web searches, a matching SUUMO search URL selects the category directly.

**Why did my Free-plan run stop after 10 runs?**

The developer limits Free-plan usage to 10 runs and 200 rows per run; the run reports the limit. A paid Apify plan removes that run-count limit.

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
- [Zillow US Home Listings | Prices, Comps & Zestimates](zillow-com.md)
- [Zonaprop Argentina Listings | Prices, Expensas & Area](zonaprop-com-ar.md)
- [Zoopla UK Property Listings | Sale, Rent & Sold Prices](zoopla-co-uk.md)
- [Zumper US Rental Listings | Rent Ranges, Beds & Phones](zumper-com.md)

_Generated 2026-11-30 from the live shop catalog, the Actor schemas and README, and the channel configs. Every link returned HTTP 200 when generated._
