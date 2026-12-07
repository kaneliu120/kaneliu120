# OLX Brazil Classified Ads | Prices, Cities & Categories

**OLX 巴西分类广告｜价格、城市与类目**

E-commerce / 电商 · Source: olx.com.br · Full web page: [https://kaneliu120.github.io/datasets/olx-com-br/](https://kaneliu120.github.io/datasets/olx-com-br/)

A spreadsheet of live OLX Brazil search results: second-hand goods, car and property ads with list price, city, state and seller name, for any keyword across Brazil or in one state.

| | |
|---|---|
| Coverage | Public OLX Brazil ads, vehicle specs, property listings and official-store inventory with BRL prices and locations, one row per entity. |
| Markets (28) | Nationwide, Acre (AC), Alagoas (AL), Amazonas (AM), Amapá (AP), Bahia (BA), Ceará (CE), Distrito Federal (DF), Espírito Santo (ES), Goiás (GO), Maranhão (MA), Minas Gerais (MG), Mato Grosso do Sul (MS), Mato Grosso (MT), Pará (PA), Paraíba (PB), Pernambuco (PE), Piauí (PI), Paraná (PR), Rio de Janeiro (RJ), Rio Grande do Norte (RN), Rondônia (RO), Roraima (RR), Rio Grande do Sul (RS), Santa Catarina (SC), Sergipe (SE), São Paulo (SP), Tocantins (TO) |
| Row contract | 1 row = 1 entity. Each row is one public OLX Brazil classified ad for your Search words. |
| Output fields | 91 documented; free sample has 13 columns |
| Order size | 1–100,000 rows per shop order (default 200) |

## Where to get it

| Channel | Link |
|---|---|
| OpenData Shop | [Order as CSV or Excel (English product page)](https://shop.opendata.best/products/olx-brazil-listings) |
| OpenData Shop | [中文商品页](https://shop.opendata.best/products/olx-brazil-listings?lang=zh) |
| Free sample | [Online sample preview](https://shop.opendata.best/samples/olx-brazil-listings) |
| Free sample | [Download the sample CSV (no login)](https://shop.opendata.best/samples/olx-brazil-listings.csv) |
| Claude | [Connect Claude to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-claude) |
| Gemini | [Connect Gemini CLI to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-gemini) |
| MCP gateway | [OpenAPI description of this source's MCP tool](https://ai.opendata.best/s/olx-com-br/openapi.json) |
| Apify Store | [Apify Actor olx-br-scraper](https://apify.com/lentic_clockss/olx-br-scraper) |
| x402 (USDC on Base) | [OpenAPI description, pay per row without an account](https://x402.opendata.best/s/olx-com-br/openapi.json) |
| RapidAPI | [RapidAPI listing (OpenData Best-Default team)](https://rapidapi.com/opendata-best-opendata-best-default/api/olx-brazil-classifieds-vehicles-and-real-estate) |
| API.market | [API.market listing](https://api.market/store/opendata-best/olx-brazil) |
| APIHub.io gateway | [OpenAPI 3.0 description of the APIHub.io gateway](https://ah-olx-com-br.opendata.best/s/olx-com-br/openapi.json) |
| n8n | [n8n-nodes-opendata-actors (OpenData Catalog node, source olx-com-br)](https://www.npmjs.com/package/n8n-nodes-opendata-actors) |
| Wiki | [Encyclopedia article for this Actor / Worker](https://kaneliu120.github.io/wiki/actors/olx-com-br/) |
| Wiki | [Directory of all public Apify Actors and Workers](https://kaneliu120.github.io/wiki/apify-actors/) |
| Hugging Face | [Sample CSV on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/samples/olx-brazil-listings.csv) |
| Hugging Face | [Product documentation on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/products/olx-com-br.md) |
| Web page | [https://kaneliu120.github.io/datasets/olx-com-br/](https://kaneliu120.github.io/datasets/olx-com-br/) |

MCP endpoint for this source: `https://ai.opendata.best/s/olx-com-br/mcp` · all sources: `https://ai.opendata.best/mcp` (MCP clients only).

API.market native MCP endpoint: `https://api.market/api/mcp/opendata-best/olx-brazil` (API.market key required).

x402 pay-per-call endpoint: `https://x402.opendata.best/s/olx-com-br/v1/search` (402 quote, USDC on Base).

## Overview

You get a file with one row per classified ad, read from public OLX Brazil search results without opening individual ad pages.

You can read ad titles and descriptions, compare prices and currencies, and follow links to listings. You can see cities, states and categories, with public seller display names and whether an ad is professional or private. Vehicle ads include specifications and property ads include home details, while FIPE values, property costs and map positions stay empty.

Coverage is olx.com.br search results across All of Brazil or any of the 27 states.

### What the file contains

- **Ads and asking prices.** You can read ad titles and descriptions, compare prices and currencies, and follow links to listings.
- **Cities and sellers.** You can see cities, states and categories, with public seller display names and whether an ad is professional or private.
- **Vehicles and properties.** Vehicle ads include specifications and property ads include home details, while FIPE values, property costs and map positions stay empty.

### What does OLX Brazil Scraper do?

OLX Brazil Scraper collects public classified ads in Brazil. Each delivered ad is one billed row. Seller information, photos and specifications stay inside that row; they are not separately billed rows.

- **Search:** a keyword in `query`, nationwide or in any of the 27 Brazilian states (with optional `ddd` area-code and `city` filters).
- **Category:** 50+ verified OLX Brazil categories across all 12 verticals selected with `categorySlug` (for example `celulares`, `carros-vans-e-utilitarios`, `motos`, `apartamentos`, `casas`, `moveis`, `vagas-de-emprego`, `servicos`).
- **Vehicles and real estate:** dedicated modes, with an optional keyword.
- **Seller:** inventory from an official store identified by `sellerSlug`.
- **Detail:** specific ads selected with `detailUrls` or `detailIds`.
- **Enrichment:** `enrichDetails` adds available detail fields to the same row. It is off by default.
- **Monitoring:** `incrementalMode` (`off`, `emitChanged`, or `newOnly`; legacy boolean also accepted) compares a scheduled run with the previous snapshot stored in Apify Key-Value Store and delivers only new or changed ads with `changeType` and `previousValue`. It is off by default.

The `hub` option inspects category navigation, but does not produce ad rows. It is not an alternative to category collection.

### What data can you extract from OLX Brazil?

All delivered rows use `rowType: "ad"`. Optional fields depend on the listing and whether detail information is available.

| Field | Description | Example |
| --- | --- | --- |
| `rowType` | Row classification | `ad` |
| `id` | Stable string identifier | `1234567890` |
| `listId` | Listing number for detail input | `1234567890` |
| `subject` | Ad title | `Toyota Corolla 2020` |
| `url` | Public listing URL | `https://sp.olx.com.br/autos-e-pecas/carros-vans-e-utilitarios/corolla-1234567890` |
| `price` | Numeric list price | `95000` |
| `priceValue` | Displayed list-price label | `R$ 95.000` |
| `currency` | Price currency | `BRL` |
| `offerPrice` | Detail price, kept separately | `95000` |
| `city` | Municipality | `São Paulo` |
| `uf` | Two-letter state code | `SP` |
| `ddd` | Two-digit Brazilian area code of the listing location | `11` |
| `categoryName` | Listing category | `Carros, vans e utilitários` |
| `description` | Public ad description | `Toyota Corolla 2020` |
| `images` | Image objects, up to 50 | `[]` |
| `attributes` | Named listing attributes | `{}` |
| `seller` | Public seller information | `{"name":"Jane Doe"}` |
| `vehicle` | Available vehicle specifications | `{}` |
| `vehicle.fipePrice` | FIPE reference price when returned | `98000` |
| `realEstate` | Available property attributes | `{}` |
| `realEstate.priceBreakdown` | Property costs when returned | `[]` |
| `storeProfile` | Official-store information on inventory rows | `{}` |
| `address` | Available locality and postal information | `{"locality":"São Paulo"}` |
| `geo` | Public map coordinates, possibly approximate | `null` |
| `phones` | Valid, openly returned phone numbers only | `null` |
| `phoneStatus` | Contact visibility or absence | `masked` |
| `phoneExist` | Whether the seller has a phone on the ad | `true` |
| `maskedPhone` | Partially hidden phone as shown publicly | `(11) 9****-****` |
| `web.website` | Seller's own external website, or `null` | `null` |
| `changeStatus` | Incremental monitoring only: new, changed, unchanged or expired | `new` |
| `fieldSources` | Per-field source information | `{}` |
| `leadAbsences` | Reasons for missing contact or location fields | `{"emails":"not_returned_by_public_api"}` |

Seller names are public display names, not verified legal identities. `phoneExist: true` indicates the ad has a phone and `maskedPhone` holds the partially hidden public text, while dialable numbers stay behind OLX login and are excluded from `phones`. `web.website` is `null` unless a seller provides an external site (`leadAbsences.web` records absence); emails, street addresses and exact coordinates are never invented.

### How to scrape OLX Brazil

1. Open OLX Brazil Scraper in Apify Console.
2. Fill a target field such as `query` (keep `searchType: "auto"`) and set `maxResults` to `3` for a small test.
3. Click **Start**, then export the dataset as JSON, CSV or Excel.

An empty input runs the billable example search (`sofa`, nationwide, 3 rows). Selecting `vehicles`, `realestate` or `hub` explicitly does not trigger the example.

- **Keyword search:** fill `query` (Portuguese works best) and set `region` to `brasil` or any of the 27 states (`estado-ac` to `estado-to`, or 2-letter codes like `sp`, `ba`, `df`), with optional `ddd` and `city` filters.
- **Category:** set `categorySlug` to any verified category slug such as `celulares`, `carros-vans-e-utilitarios`, `motos`, `apartamentos`, `casas`, `moveis`, `eletrodomesticos`, `vagas-de-emprego`, or `servicos` (optional `query`).
- **Vehicles & real estate:** set `searchType` to `vehicles` or `realestate`, optionally adding `query`, price bounds and `enrichDetails: true` for FIPE or property cost breakdowns.
- **Official store:** set `sellerSlug` to a `/loja-oficial/<slug>` slug or URL.
- **Detail:** pass `detailUrls` or 6–15 digit `detailIds` (`listId`). Duplicate IDs are delivered once.
- **Category navigation (`hub`):** inspects navigation slugs such as `imoveis` and produces no ad rows.

### What you can do with it

- Sort by price to inspect the lowest asking prices first across your results.
- Group by state and city to compare asking prices across Brazil.
- Filter by professional or private ads to compare seller types.

### Why use this OLX Brazil scraper?

- **Pay per delivered row:** detail enrichment stays inside the original ad row.
- **Keep partial results:** runs reaching timeout deliver collected rows and write a resume `nextCursor`.
- **Transparent diagnostics:** `INPUT_REPORT` logs normalized inputs and `RUN_SUMMARY` reports `challengeCount`, `fallbackCount`, `rateLimit429Count` and `incremental` stats.
- **Honest missing fields:** unavailable values stay `null` with a `leadAbsences` reason.
- **No proxy or login setup:** batch `detailUrls`/`detailIds` or search across all 27 states directly.

## 中文说明

每条是符合你所填“搜索词”的一则 OLX 巴西公开分类广告。选择一个“巴西州”或“全巴西”，还可选“广告类别”和价格范围，再比较要价和卖家。

你会得到一份文件，每条是一则分类广告，来自 OLX 巴西公开搜索结果，不打开单则广告页面。

你可以阅读广告标题和介绍，比较价格与币种，并打开广告链接。你可以查看城市、州、类别、卖家公开显示名，以及广告属于商家还是个人。汽车广告包含车辆规格，房产广告包含住宅信息；FIPE 参考价、房产费用和地图位置保持为空。

覆盖 olx.com.br 在“全巴西”或 27 个州中任一州的搜索结果。

- **广告与要价**：你可以阅读广告标题和介绍，比较价格与币种，并打开广告链接。
- **城市与卖家**：你可以查看城市、州、类别、卖家公开显示名，以及广告属于商家还是个人。
- **汽车与房产**：汽车广告包含车辆规格，房产广告包含住宅信息；FIPE 参考价、房产费用和地图位置保持为空。

**用法**

- 按价格排序，先看搜索结果中要价较低的广告。
- 按州和城市分组，比较巴西各地的要价。
- 按商家或个人广告筛选，比较卖家类型。

**限制**

- 覆盖 olx.com.br 的“全巴西”或 27 个州中任一州，不含其他国家的 OLX、官方店铺库存页或粘贴广告链接查询。
- 价格限制须填整数雷亚尔，不带分，并会排除无标价广告；未设价格限制时，这些广告的价格为空。
- 不打开单则广告页面，因此 FIPE 参考价、房产费用、部分隐藏的电话和地图位置保持为空。
- 可拨打的电话需登录 OLX 才能查看；不含邮箱、街道地址和聊天记录，可订购 1 至 100,000 条。

## Input parameters

All 23 parameters of the Apify Actor `lentic_clockss/olx-br-scraper` (from its input schema).

| Parameter | Title | Type | Default / allowed | What it does |
|---|---|---|---|---|
| `query` | Search query | string | — | One keyword or phrase for OLX Brazil listings; Portuguese terms give direct control over the wording. Required for keyword search and optional in category, vehicle, real-estate and official-store modes. |
| `searchType` | Search type | string | default `"auto"`; one of `auto`, `search`, `detail`, `category`, `vehicles`, `realestate`, `seller`, `hub` | Auto selects details, official-store inventory, a category or keyword search from the fields you fill. Vehicles and real estate need no keyword; hub inspects navigation but does not deliver ad rows. |
| `detailUrls` | Detail URLs | array | — | OLX Brazil listing URLs, for example https://sp.olx.com.br/sao-paulo-e-regiao/celulares/iphone-13-1234567890. The URL must end in the listing number. Detail URLs and IDs take precedence over the other fields. |
| `detailIds` | Detail list IDs | array | — | OLX listing numbers (the digits at the end of a listing URL, 6–15 digits). Duplicates are collected once. |
| `sellerSlug` | Official-store slug | string | — | Official-store slug or URL, for example localiza-seminovos or https://www.olx.com.br/loja-oficial/localiza-seminovos. Returns that store's inventory. |
| `categorySlug` | Category slug | string | — | Verified OLX Brazil category slug (all 12 verticals supported), e.g. celulares, carros-vans-e-utilitarios, motos, caminhoes, apartamentos, casas, terrenos, moveis, eletrodomesticos, ciclismo, vagas-de-emprego, servicos, roupas, brinquedos, cachorros, livros-e-revistas. In hub mode, enter a navigation hub such as imoveis. |
| `maxResults` | Maximum rows per input | integer | default `70`; 1–5000 | Maximum rows for each search or supplied detail URL/ID: 1-5,000, default 70. Free-plan use is limited to 10 runs and 200 rows per run; your maximum-cost setting can reduce delivery further. |
| `region` | Region path | string | default `"brasil"`; one of `brasil`, `estado-ac`, `estado-al`, `estado-am`, `estado-ap`, `estado-ba`, `estado-ce`, `estado-df`, `estado-es`, `estado-go`, `estado-ma`, `estado-mg`, `estado-ms`, `estado-mt`, `estado-pa`, `estado-pb`, `estado-pe`, `estado-pi`, `estado-pr`, `estado-rj`, `estado-rn`, `estado-ro`, `estado-rr`, `estado-rs`, `estado-sc` … | Nationwide or any of the 27 Brazilian states (26 states plus the Federal District). Applies to listing modes. Direct detail IDs/URLs retain the listing's own location. |
| `priceMin` | Min price (BRL) | integer | 0–… | Optional minimum price in BRL. Must not exceed priceMax. |
| `priceMax` | Max price (BRL) | integer | 0–… | Optional maximum price in BRL. |
| `ddd` | Area code (DDD) | string | — | Optional 2-digit Brazilian telephone area code (DDD) filter, e.g. 11 (São Paulo), 21 (Rio de Janeiro), 31 (Belo Horizonte), 71 (Salvador). |
| `city` | City / municipality filter | string | — | Optional municipality filter applied within the chosen state, e.g. Campinas, Santos, Niterói, Curitiba. |
| `sort` | Sort | string | default `""`; one of ``, `date`, `price`, `relevance` | Request site-default, newest, price or relevance ordering. OLX may ignore this hint, so global price ordering is not guaranteed. |
| `maxPages` | Page compatibility setting | integer | default `1`; 1–8 | Compatibility setting from 1 to 8, not a total paging cap. Collection continues until maxResults or the source limit is reached; repeated pages stop collection with a warning. |
| `page` | Starting page | integer | default `1`; 1–500 | First result page to fetch, from 1 to 500. |
| `enrichDetails` | Enrich listing details | boolean | default `false` | Add available public phone information, map coordinates, vehicle specifications, FIPE values and property costs to the same ad row. Unavailable values stay empty, and detail offerPrice remains separate from list price. |
| `facetSlices` | Search regional groups | boolean | default `false` | For search and category modes, divide collection into supported regional searches within the selected region. This can reach more matching listings, but does not guarantee complete coverage. |
| `incrementalMode` | Incremental monitoring | string | default `"off"`; one of `off`, `emitChanged`, `newOnly` | Stateful KVS incremental monitoring across scheduled runs using the same state key: off (standard run), emitChanged (only new or changed ads with previousValue), or newOnly (only newly seen ads). Legacy boolean true/false is also accepted. |
| `stateKey` | Monitoring state key | string | default `""` | Name for the saved snapshot used by incremental monitoring, for example sp-iphone-daily. Reuse the same key on each scheduled run; up to 100 characters. Ignored unless incremental monitoring is on. |
| `emitUnchanged` | Include unchanged ads | boolean | default `false` | With incremental monitoring, also deliver ads that have not changed since the previous run. Each delivered ad is a billed row. |
| `emitExpired` | Include expired ads | boolean | default `false` | With incremental monitoring, also deliver ads from the previous snapshot that are no longer listed. Each delivered ad is a billed row. |
| `workerBaseUrl` | Developer testing override | string | default `""` | Leave empty. Used only by the developer for testing. |
| `cursor` | Continue from cursor | string | — | Continue a run that stopped at its time limit or was aborted gracefully: paste RUN_SUMMARY.nextCursor from that run and keep the rest of the input the same. A cursor works once and is valid for 6 hours. Usually leave empty. |

### Example input

**Example input**

```json
{
  "query": "sofa",
  "region": "estado-sp",
  "maxResults": 3
}
```

**Example input**

```json
{
  "categorySlug": "celulares",
  "query": "iphone",
  "maxResults": 3
}
```

**Example input**

```json
{
  "searchType": "vehicles",
  "query": "toyota corolla",
  "priceMin": 70000,
  "priceMax": 150000,
  "enrichDetails": true,
  "maxResults": 3
}
```

## Output fields

| Field | Type | Title | Description |
|---|---|---|---|
| `rowType` | string |  |  |
| `id` | string |  |  |
| `name` | string |  |  |
| `type` | string |  |  |
| `status` | string |  |  |
| `country` | string |  |  |
| `authority` | string |  |  |
| `listId` | string |  | Listing number used for detail input; always present. |
| `adId` | string \| null |  | Additional identifier returned with some details. Use listId, not adId, for detail input or listing URLs. |
| `url` | string |  | Public listing URL on olx.com.br; always present (core field). |
| `subject` | string |  | Listing title; always present (core field). |
| `price` | number \| string \| null |  | Numeric list price when available; priceValue holds the displayed label. |
| `priceValue` | string \| null |  | Display list-price label. |
| `oldPrice` | string \| number \| null |  |  |
| `installments` | string \| null |  |  |
| `currency` | string \| null |  | BRL when priced. |
| `offerPrice` | string \| null |  | Detail-side offer price, separate from list price. |
| `offerCurrency` | string \| null |  |  |
| `city` | string \| null |  | Municipality. |
| `uf` | string \| null |  | Two-letter state code. |
| `ddd` | string \| null |  | Two-digit Brazilian telephone area code (DDD) of the listing location when available; optional. |
| `stateId` | string \| null |  | Numeric state identifier, stored as text when available. |
| `stateName` | string \| null |  | State name when available. |
| `region` | string \| null |  | Named area within a state when available. |
| `zone` | string \| null |  | Named city zone when available; optional. |
| `neighbourhood` | string \| null |  | Neighbourhood of the listing location when available; optional. |
| `categoryName` | string \| null |  |  |
| `listingCategoryId` | string \| number \| null |  |  |
| `mainCategory` | string \| null |  |  |
| `subCategory` | string \| null |  |  |
| `mainCategoryID` | string \| number \| null |  |  |
| `subCategoryID` | string \| number \| null |  |  |
| `searchCategoryLevelZero` | string \| null |  |  |
| `searchCategoryLevelOne` | string \| null |  |  |
| `searchCategoryLevelTwo` | string \| null |  |  |
| `parentCategoryName` | string \| null |  |  |
| `adType` | string \| null |  |  |
| `showChat` | boolean \| null |  |  |
| `hasAutosInspectionReport` | boolean \| null |  |  |
| `thumbnailUrl` | string \| null |  |  |
| `description` | string \| null |  | Plain-text ad description with readable line breaks. |
| `images` | array \| null |  |  |
| `properties` | array \| null |  | Listing attribute pairs, excluding unsupported personal-contact entries. |
| `propertyDetails` | array \| null |  |  |
| `attributes` | object \| null |  | Named listing attributes, excluding unsupported personal-contact entries. |
| `professionalAd` | boolean \| null |  | Whether OLX identifies the seller as a business. |
| `fixedOnTop` | boolean \| null |  |  |
| `featured` | boolean \| null |  | Whether the ad is shown as a featured (highlighted) listing; optional. |
| `featuredBadges` | array \| null |  |  |
| `olxPay` | boolean \| null |  |  |
| `olxPayDetails` | object \| null |  |  |
| `olxDelivery` | boolean \| null |  |  |
| `olxDeliveryDetails` | object \| null |  |  |
| `vehicleReport` | object \| null |  |  |
| `vehicleTags` | array \| null |  |  |
| `realEstateSpecificData` | object \| null |  |  |
| `locationProperties` | array \| null |  |  |
| `breadcrumbUrls` | array \| null |  |  |
| `officialStore` | object \| null |  | Official-store identity when available with the listing details. |
| `lastBumpAgeSecs` | number \| null |  |  |
| `listedAt` | string \| number \| null |  | Original listing timestamp. |
| `kind` | string \| null |  |  |
| `hasAdview` | boolean \| null |  | Whether the listing page includes structured detail information; may be absent. |
| `listIdMatchesUrl` | boolean \| null |  | Whether the detail listing number matches the number in its URL. |
| `listIdFromUrl` | string \| null |  | Identity cross-check extracted from the listing URL. |
| `listPageUrl` | string \| null |  | Listing page URL the row came from; absent on detail-mode rows (there is no list page). |
| `page` | number \| null |  |  |
| `source` | string \| null |  | Always olx.com.br. |
| `channel` | string \| null |  | Source label for the listing fields. A plus sign combines labels when information is merged. |
| `seller` | object \| null |  | Public seller information when available, including a display name and account information. A display name is not a verified legal identity. |
| `vehicle` | object \| null |  | Vehicle attributes; detail can add FIPE price, finance eligibility and structured specifications. |
| `realEstate` | object \| null |  | Available property attributes and, with detail enrichment, public map information and itemized costs in priceBreakdown. |
| `storeProfile` | object \| null |  | Official-store metadata for verified seller inventory rows. |
| `phoneHidden` | boolean \| null |  | Public phone visibility information; absent when not returned. |
| `phoneStatus` | string \| null |  | Whether a phone is visible, masked, hidden, invalid or not returned; absent when visibility information is unavailable. |
| `phoneExist` | boolean \| null |  | Whether the seller has a phone number on the ad; the number itself may still be masked or require an OLX login. Optional. |
| `maskedPhone` | string \| null |  | Partially hidden phone as shown publicly (for example (11) 9****-****); not a dialable number. Optional. |
| `changeStatus` | string \| null |  | Incremental monitoring only: how the ad compares with the previous run that used the same state key (new, changed, unchanged or expired). Absent on standard runs. |
| `changeType` | string \| null |  | Incremental monitoring change classification (new, changed, unchanged or expired). |
| `previousValue` | object \| null |  | Previous tracked field values when changeType is changed or expired. |
| `fieldSources` | object \| null |  | Source labels for individual fields when available. |
| `phones` | array \| null |  | Valid phone numbers explicitly returned with phoneHidden=false; otherwise null. Masked values are excluded, and hidden numbers are not revealed. |
| `emails` | array \| null |  | Not returned by this scraper; null with a source-specific absence reason. |
| `address` | object \| null |  | Public listing location, including neighborhood and postal code when available. Street information is never inferred. |
| `geo` | object \| null |  | Valid public map coordinates when OLX makes the map visible. Coordinates may be approximate rather than an exact address. |
| `person` | object \| null |  | Public seller display name when classified as an individual, not a verified legal identity. |
| `org` | object \| null |  | Public seller display name when the ad identifies a business. Private legal identity is not collected. |
| `web` | object \| null |  | Seller-owned web links when returned; website is null when the seller has no external website. |
| `leadSource` | string \| null |  |  |
| `leadReveal` | string \| null |  | Whether contact information is visible, gated or absent. The scraper does not reveal login-only contacts. |
| `leadAbsences` | object \| null |  | Reasons why a field is absent, hidden or unavailable in the collected listing. A missing value does not mean OLX never exposes that field elsewhere. |

## Sample preview

All 2 rows of the free sample, one column per line; personal contact columns removed and emails masked. [Full sample CSV](https://shop.opendata.best/samples/olx-brazil-listings.csv)

| Column | Row 1 | Row 2 |
|---|---|---|
| `listId` | 1048123401 | 2048990102 |
| `subject` | iPhone 13 128GB azul, bateria 89% | Toyota Corolla XEi 2020 |
| `price` | 2800 | 98000 |
| `currency` | BRL | BRL |
| `city` | São Paulo | Belo Horizonte |
| `uf` | SP | MG |
| `ddd` | 11 | 31 |
| `categoryName` | Celulares e telefonia | Carros, vans e utilitários |
| `seller` | example_vendedor | Sample Seminovos |
| `professionalAd` | false | true |
| `phoneExist` | true | true |
| `maskedPhone` | (11) 9****-**** | (31) 9****-**** |
| `url` | https://sp.olx.com.br/sao-paulo-e-regiao/celulares/iphone-13-example-1048123401 | https://mg.olx.com.br/belo-horizonte-e-regiao/autos-e-pecas/carros-vans-e-utili… |

Dialable phones require OLX sign-in; FIPE values, partly hidden phone numbers and map positions stay empty.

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
Use the OpenData MCP server to collect OLX Brazil Classified Ads data. Request: Search words: iphone 13, Brazilian state: São Paulo, Kind of ad: All categories. Return up to 20 rows (one row per entity) as a table with these columns: listId, subject, price, currency, city, uf, ddd, categoryName, seller, professionalAd. Tell me how many rows were delivered and what they cost before showing them.
```

**Prompt to analyse the CSV**

```text
I attached a CSV export of OLX Brazil Classified Ads (13 columns, one row per entity). Sort by price to inspect the lowest asking prices first across your results. Group by state and city to compare asking prices across Brazil. Filter by professional or private ads to compare seller types. Use only the values in the file and point out empty columns instead of guessing. Note: Dialable phones require OLX sign-in; FIPE values, partly hidden phone numbers and map positions stay empty.
```

## n8n, Clay and Make

All three run `lentic_clockss/olx-br-scraper` with your Apify token; cap spending with `maxTotalChargeUsd`.

**Apify API**

```bash
curl -X POST "https://api.apify.com/v2/acts/lentic_clockss~olx-br-scraper/run-sync-get-dataset-items?maxTotalChargeUsd=1" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"query": "sofa", "region": "estado-sp", "maxResults": 3}'
```

**n8n**: Apify node ([integration docs](https://docs.apify.com/platform/integrations/n8n)) → *Run an Actor and get dataset* → Actor `lentic_clockss/olx-br-scraper` → paste the example input. Or the [n8n-nodes-opendata-actors](https://github.com/kaneliu120/n8n-nodes-opendata-actors) community node with *Max Total Charge (USD)* (`maxTotalChargeUsd`, default $1).

**Clay**: *Run Apify Actor* ([Clay × Apify](https://www.clay.com/integrations/data-provider/apify)); replace the `{{…}}` placeholder with a column reference.

```json
{
  "actorId": "lentic_clockss/olx-br-scraper",
  "input": {
    "query": "{{Search query}}",
    "region": "estado-sp",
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

### How much does it cost to scrape OLX Brazil?

Pay-per-event pricing: **$0.005** per start event (1 event per GB, minimum 1; default **512 MB** = **$0.005**) plus per-row pricing below (platform usage included):

| Apify plan | Start event | Price per row | Price per 1,000 rows |
| --- | --- | --- | --- |
| Free | $0.005 | $0.003 | $3.00 |
| Starter | $0.005 | $0.0027 | $2.70 |
| Scale | $0.005 | $0.0024 | $2.40 |
| Business | $0.005 | $0.0021 | $2.10 |
| Platinum | $0.005 | $0.0021 | $2.10 |
| Diamond | $0.005 | $0.0021 | $2.10 |

- `maxResults` applies per input (default `70`); Free-plan runs cap at 10 runs and 200 rows per run.
- Use `maxTotalChargeUsd` to cap total spend. Enrichment adds no extra row charge.
- Example: 3 ads at 512 MB on Free cost `3 × $0.003 + $0.005 = $0.014`.

### Limitations

- Coverage is olx.com.br across All of Brazil or any of the 27 states, not other OLX countries, official-store inventory pages or pasted ad links.
- Price limits take whole reais without cents and exclude unpriced ads; without price limits, those ads have empty prices.
- Individual ad pages are not opened, so FIPE values, property costs, partly hidden phones and map positions stay empty.
- Dialable phones require OLX sign-in; emails, street addresses and chats are excluded, and you can request 1 to 100,000 rows.

- No private accounts, chat, login-only contacts or home-recommendation pagination.
- Only verified OLX Brazil category slugs are accepted in category mode (unverified slugs fail fast).
- `hub` does not deliver category links as dataset rows.
- Sort hints may be ignored; global price ordering is not guaranteed.
- Attribute lists are capped at 50 entries. Map positions may be approximate.
- Ads can expire or change between search and detail lookup; list price and `offerPrice` may differ.
- Ads without a listed price (job vacancies, donations, price on request) are still delivered and billed as one row; their `price`, `priceValue` and `currency` are empty.
- A plain (not graceful) abort stops the run immediately and delivers nothing.

## FAQ

**What information is in the OLX Brazil ads file?**

Each row describes one ad, with its title, description, asking price and listing link. You can compare cities, states and categories, and see public seller display names and whether ads are professional. Vehicle ads add specifications and property ads add home details. FIPE values, property costs, partly hidden phones and map positions come from individual ad pages, which are not opened, so those details are usually empty.

**How do I narrow an OLX search by state, price or ad type?**

Enter a keyword, in Portuguese such as sofá or corolla, and choose the Brazilian state: All of Brazil or one of the 27 states. Then pick a Kind of ad (All categories, Vehicles or Real estate) and, if you like, a minimum and maximum price in whole Brazilian reais.

**Can I get OLX seller phone numbers or ads from other OLX countries?**

No. Dialable phone numbers stay behind OLX login, and this order reads search results only, so phone columns are usually empty. Only olx.com.br is covered, not other OLX countries. Seller names are public display names, and there are no emails, chats or street addresses. Ads without a price still arrive with an empty price. You can ask for 1 to 100,000 rows.

**How can I spot below-table car offers on OLX Brazil?**

Order a model such as Corolla with the Kind of ad Vehicles and, if you like, a price range. The file does not carry the FIPE reference value, so look it up for the model yourself and compare it with the price column to see which asks sit below it; filter by professional or private ads to separate dealers from private sellers. Sort the file yourself, since OLX may ignore sort hints.

**When will my OLX Brazil file arrive, and is it a live search?**

Each order runs a live OLX search after you pay, not a cached copy, so the ads and prices are those online at collection time. Most files arrive within 24–48 hours of payment and all within 72 hours; you download them from the order page. If fewer ads match than you ordered, the amount for the missing rows is credited to your account balance automatically.

**Is it legal to scrape OLX Brazil?**

This unofficial Actor reads public data and is not affiliated with OLX. You are responsible for checking applicable terms and data-protection requirements, including Brazil's LGPD. Processing personal data requires a lawful basis; public visibility is not permission for unrestricted reuse.

**Why did my run end as ABORTED?**

Runs no longer pause as ABORTED when the timeout is too short; they end SUCCEEDED with partial results, as described above. ABORTED means the run was aborted. Use Abort gracefully to keep the rows collected so far and get a cursor.

**How many results can I get?**

maxResults accepts 1–5,000 per input, defaulting to 70. Availability, source pagination, the free-plan cap and your maximum cost can reduce delivery. The limit is a ceiling, not a promised count.

**Why are some fields empty?**

OLX may not expose them publicly, the ad may omit them, or enrichment may be unavailable. Check phoneStatus and leadAbsences . Enabling enrichment does not guarantee contacts, FIPE values or coordinates.

**Why do `leadAbsences` reasons look different from earlier runs?**

From November 2026, rows read from OLX web pages carry English codes; earlier runs returned Chinese-language labels. If you filter on the old labels, switch to the new codes. Rows from the OLX app data, with channel starting with app- , are unchanged and keep codes such as not_returned_by_public_api . Web-page rows and fields Earlier label contains (JSON-escaped) New value phones and org "\u95f8\u95e8\u9501" gated ( ) emails , address , geo , person and socials with leadSource search (search card) "\u672c\u7ad9\u65e0" not_on_list_page ( ) The same fields with leadSource detail (ad page, or a search card merged with its ad page) "\u672c\u7ad9\u65e0" not_verified ( ) example: not_verified (the detail parser does not read coordinates) . not_verified means the Actor did not read that field from the page, not that the seller has none.

**Can I collect hidden phone numbers?**

No. The Actor does not log in, open chat or reveal hidden numbers. Dialable seller numbers stay behind an OLX account login. You get phoneExist and the public maskedPhone form instead; masked values are not exported as usable phones.

**Why does collection continue beyond maxPages?**

The current ad-row collection continues until the row allowance or source limit is reached. maxPages is retained for compatibility, not as a total paging cap. Repeated pages stop collection with a warning.

## Related e-commerce sources

- [1688 Global Wholesale Products | Sellers, Prices & Sales](alibaba-1688-com.md)
- [Allegro Listings | Offers, Prices & Sellers](allegro-pl.md)
- [Amazon Search Results | ASIN, Price & Rank](amazon-com.md)
- [ASOS Fashion Products | Prices, Markdowns & Colourways](asos-com.md)
- [Cdiscount Products | French Prices, Offers & GTINs](cdiscount-com.md)
- [Costco Retail Prices & Item Numbers | 8 Country Sites](costco-com.md)
- [Coupang Products | South Korea Rocket Prices & Badges](coupang-com.md)
- [DHgate Wholesale | Prices, MOQ & Units Sold](dhgate-com.md)
- [eBay listings | price and condition](ebay-com.md)
- [Etsy Listings | Handmade Prices, Shops & Reviews](etsy-com.md)
- [Instacart Grocery | US CA Store Prices & Stock](instacart-com.md)
- [Lazada Search Results | Prices, Discounts & Sellers](lazada-com.md)
- [Mercado Libre Listings | LatAm Multi-Site Prices & Links](mercadolibre-com.md)
- [Mercari Japan Listings | Secondhand & New Item Prices](mercari-com.md)
- [Rakuten Ichiba Listings | Japan Shop Prices & Reviews](rakuten-com.md)
- [SHEIN Products | Sale Prices, USD Prices & Reviews](shein-com.md)
- [Shopee Products | Prices, Sold Counts & Star Ratings](shopee-com.md)
- [Target Products | Prices, Ratings & Reviews](target-com.md)
- [Temu products | price and sold](temu-com.md)
- [TikTok Shop Products | Global Prices, Sales & Shops](tiktok-shop-com.md)
- [Walmart Product Cards | Price, Brand & Seller](walmart-com.md)
- [Watsons Products | PH HK TW TH Prices & Brands](watsons-com.md)

_Generated 2026-11-30 from the live shop catalog, the Actor schemas and README, and the channel configs. Every link returned HTTP 200 when generated._
