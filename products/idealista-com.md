# Idealista Listings | Spain, Italy & Portugal Real Estate

**Idealista 房源表｜西意葡房产租售与中介**

Real estate / 房产 · Source: idealista.com · Full web page: [https://kaneliu120.github.io/datasets/idealista-com/](https://kaneliu120.github.io/datasets/idealista-com/)

A CSV of public Idealista listings from the Spanish, Italian and Portuguese sites, collected for the city, country site and sale or rent search you give when ordering.

| | |
|---|---|
| Coverage | Southern European real estate listings from Idealista across Spain, Italy and Portugal for sale and rent, one row per entity. |
| Collection modes | Search by location, Search by URL, Collect individual listings |
| Markets (3) | Spain (idealista.com), Italy (idealista.it), Portugal (idealista.pt) |
| Row contract | 1 row = 1 entity. Each row is one public Idealista property listing, with prices and details to compare places. |
| Output fields | 46 documented; free sample has 64 columns, collected 2026-11-26 |
| Order size | 1–100,000 rows per shop order (default 200) |

## Where to get it

| Channel | Link |
|---|---|
| OpenData Shop | [Order as CSV or Excel (English product page)](https://shop.opendata.best/products/idealista-listings) |
| OpenData Shop | [中文商品页](https://shop.opendata.best/products/idealista-listings?lang=zh) |
| Free sample | [Online sample preview](https://shop.opendata.best/samples/idealista-listings) |
| Free sample | [Download the sample CSV (no login)](https://shop.opendata.best/samples/idealista-listings.csv) |
| Claude | [Connect Claude to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-claude) |
| Gemini | [Connect Gemini CLI to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-gemini) |
| MCP gateway | [OpenAPI description of this source's MCP tool](https://ai.opendata.best/s/idealista-com/openapi.json) |
| Apify Store | [Apify Actor idealista-scraper](https://apify.com/lentic_clockss/idealista-scraper) |
| x402 (USDC on Base) | [OpenAPI description, pay per row without an account](https://x402.opendata.best/s/idealista-com/openapi.json) |
| RapidAPI | [RapidAPI listing (Regional Property Data team)](https://rapidapi.com/opendata-best-regional-property-data/api/idealista-spain-italy-and-portugal-homes) |
| APIHub.io gateway | [OpenAPI 3.0 description of the APIHub.io gateway](https://ah-idealista-com.opendata.best/s/idealista-com/openapi.json) |
| n8n | [n8n-nodes-opendata-actors (OpenData Catalog node, source idealista-com)](https://www.npmjs.com/package/n8n-nodes-opendata-actors) |
| Wiki | [Encyclopedia article for this Actor / Worker](https://kaneliu120.github.io/wiki/actors/idealista-com/) |
| Wiki | [Directory of all public Apify Actors and Workers](https://kaneliu120.github.io/wiki/apify-actors/) |
| Hugging Face | [Sample CSV on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/samples/idealista-listings.csv) |
| Hugging Face | [Product documentation on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/products/idealista-com.md) |
| Web page | [https://kaneliu120.github.io/datasets/idealista-com/](https://kaneliu120.github.io/datasets/idealista-com/) |

MCP endpoint for this source: `https://ai.opendata.best/s/idealista-com/mcp` · all sources: `https://ai.opendata.best/mcp` (MCP clients only).

x402 pay-per-call endpoint: `https://x402.opendata.best/s/idealista-com/v1/search` (402 quote, USDC on Base).

## Overview

You get a file with one row per property, read from public Idealista listings in Spain, Italy or Portugal.

You can compare property types, neighborhoods and available addresses, with descriptions and map positions. You can compare prices in euros, room counts and living space, with floor levels and other home details if published. You get photos and listing links to review properties, plus details such as available video or home tours. You can see agency names and public advertiser names and phones, including private landlords.

Coverage includes Spain (idealista.com), Italy (idealista.it) and Portugal (idealista.pt).

### What the file contains

- **Properties and places.** You can compare property types, neighborhoods and available addresses, with descriptions and map positions.
- **Prices and size.** You can compare prices in euros, room counts and living space, with floor levels and other home details if published.
- **Photos and links.** You get photos and listing links to review properties, plus details such as available video or home tours.
- **Agencies and public contacts.** You can see agency names and public advertiser names and phones, including private landlords.

### What does Idealista Scraper do?

Idealista Scraper collects property listings from `idealista.com`, `idealista.it` and `idealista.pt`. It returns one property listing per row (`rowType` `listing`) for price comparisons, inventory monitoring or property research. Choose one country per run.

- **Location search:** fill `location`, then choose `country`, `channel` and `propertyType`.
- **Search URLs:** fill `startUrls` with Idealista search pages. The URLs take priority over the location and select the market.
- **Listing URLs:** provide individual property URLs in `startUrls` to collect those listings directly.
- **Detail enrichment:** `scrapeDetails` is on by default. It adds detail fields to the same listing row, not a separately billed row.

Business transfers are supported in all three markets. Holiday categories are supported in Spain and Italy, not Portugal.

### What data can you extract from Idealista?

The fields below belong to listing rows. Availability depends on the page and whether details were collected.

| Field | Description | Example |
| --- | --- | --- |
| `rowType` | Row category | `listing` |
| `id` | Listing identifier, stored as text | `123456789` |
| `url` | Listing page | `https://www.idealista.com/inmueble/123456789/` |
| `country` | Market code | `ES` |
| `channel` | Sale or rental | `BUY` |
| `propertyType` | Local category name | `viviendas` |
| `title` | Listing title | `Example apartment in Madrid` |
| `priceAmount` | Numeric advertised price | `350000` |
| `priceFormatted` | Price text shown on the page | `350.000 €` |
| `rooms` | Room count interpreted from the listing | `3` |
| `livingSpace` | Advertised floor area in square metres | `85` |
| `floor` | Floor description, when shown | `2ª planta` |
| `description` | Available property description | `Example listing description` |
| `address` | Structured address: street, locality, district, neighborhood, region (exact details may be absent) | `{"street":"Calle de Santa Brígida","locality":"Madrid","district":"Centro","neighborhood":"Chueca-Justicia","region":"Madrid"}` |
| `geo` | Coordinates when available on the detail page | `null` |
| `agencyName` | Advertiser or agency label | `Example Agency` |
| `org` | Agency name and identifier when available | `{"name":"Example Agency","id":null}` |
| `images` | Available image URLs | `[]` |
| `plansCount` | Floor-plan count from detail data | `0` |
| `videosCount` | Video count from detail data | `0` |
| `phones` | Phone numbers the site exposes on the listing | `[{"value":"+34910000000","type":"mobile","e164":"+34910000000"}]` |
| `emails` | Email addresses are not collected | `[]` |
| `sourceLayer` | Search, detail or combined data | `srp+ldp` |
| `leadSource` | Source of contact-related fields (`search` = listing row, `detail` = listing page) | `detail` |
| `leadReveal` | How contact data was obtained: `inline` in the row, `click`, `absent` | `inline` |
| `leadAbsences` | Why an empty contact field is empty: `not_verified`, `not_on_list_page`, `not_collected` or `gated` (emails only); filled fields have no entry | `{"emails":"not_verified","person":"not_verified"}` |
| `quality` | For `not_collected` fields: `missingFields` and the reason in `evidence` | `{"missingFields":{"web":"not_collected"},"evidence":{"web":"…"}}` |
| `scrapedAt` | Collection timestamp | `2026-10-24T08:00:00+00:00` |

Search-card agency names can populate `org` without detail enrichment. Exact addresses and coordinates are not guaranteed.

### How to scrape Idealista

1. Open Idealista Scraper in Apify Console. A free Apify account is enough to try it.
2. Fill `startUrls`, or clear its sample URL and fill `location` for your chosen country.
3. Set `maxResults` to `5` for your first run.
4. Click **Start** and wait for the run to finish.
5. Open the dataset and download JSON, CSV or Excel, or read the rows through the API.

An empty input starts a Madrid homes-for-sale example capped at 10 rows; the form's row-count sample is `3`. If only `country` is changed, the example location becomes `roma-roma` for Italy or `lisboa` for Portugal. Filling a target field selects the matching search automatically; there is no mode field.

#### Search by location

Leave `startUrls` empty. Enter a location path such as `madrid-madrid`, `roma-roma` or `lisboa`, or a plain place name such as `Madrid`. For a less ambiguous search, copy a search URL from Idealista.

#### Search by URL

Paste search pages from one market into `startUrls`. Their country, category and search selection take priority over the location-based options. Do not leave the Madrid sample URL in place when you want a different location.

#### Collect individual listings

Use property URLs with paths such as `/inmueble/`, `/immobile/` or `/imovel/`. Spanish `/obra-nueva/` detail URLs are also recognized. This selects the supplied listings rather than searching a city.

### What you can do with it

- Compare prices for properties with similar living space.
- Filter by neighborhood to compare homes in the same area.
- Sort by floor level to compare properties at similar heights.

### Why use this Idealista scraper?

- **Pay per delivered row.** A listing is billed when written to the dataset, not for each page attempted.
- **Keep partial output.** Available partial rows are delivered when collection ends early. Rows already written remain in the dataset; a forced stop before delivery may leave it empty.
- **Understand missing fields.** Missing values stay empty; `leadAbsences` explains gaps in contact data.
- **Use several URLs.** Collect multiple searches or listings from the same country in one run.
- **No proxy setup.** You do not need to set up proxies, provide cookies or supply an Idealista account.

## 中文说明

每条是一条公开的 Idealista 房源，提供价格和详情，方便比较。选择“国家”，填写“城市或地区”，选择“出售或出租”，还可选择“房产类型”。

你会得到一份文件，每条是一处房产，来自西班牙、意大利或葡萄牙的 Idealista 公开房源。

你可以比较房产类型、社区和可获得的地址，查看介绍和地图位置。还可比较欧元价格、房间数和居住面积，以及已公布的楼层和其他住宅信息。照片、房源链接以及可获得的视频或看房导览信息方便你查看房产。你可以查看中介机构名称和公开的发布方姓名与电话，包括个人房东。

覆盖西班牙（idealista.com）、意大利（idealista.it）和葡萄牙（idealista.pt）。

- **房产与地点**：你可以比较房产类型、社区和可获得的地址，查看介绍和地图位置。
- **价格与面积**：你可以比较欧元价格、房间数和居住面积，以及已公布的楼层和其他住宅信息。
- **照片与链接**：你会得到用于查看房产的照片和房源链接，以及可获得的视频或看房导览等信息。
- **中介与公开联系方式**：你可以查看中介机构名称和公开的发布方姓名与电话，包括个人房东。

**用法**

- 比较居住面积相近的房产价格。
- 按社区筛选，比较同一区域的住宅。
- 按楼层排序，比较高度相近的房产。

**限制**

- 每个订单限一个国家和一个地点；“房产类型”下的“单间”始终返回出租房源。
- 居住面积和楼层不是下单筛选条件；未公布的信息保持为空，包括单独的个人资料信息。
- 不包含未公开挂牌房源和中介内部记录，也不代为议价。
- 可订购 1 至 100,000 条，预设为 200、1,000 和 5,000 条；匹配房产较少时返回条数也会较少。

## Input parameters

All 12 parameters of the Apify Actor `lentic_clockss/idealista-scraper` (from its input schema).

| Parameter | Title | Type | Default / allowed | What it does |
|---|---|---|---|---|
| `startUrls` | Start URLs | array | — | Idealista search or listing URLs from one country: idealista.com, idealista.it or idealista.pt. These URLs select the market and search, and take priority over location. |
| `location` | Location path | string | — | Enter an Idealista location path such as madrid-madrid, roma-roma or lisboa, or a place name such as Madrid. Used only when startUrls is empty. |
| `country` | Country / market | string | default `"ES"`; one of `ES`, `IT`, `PT` | Choose Spain (ES), Italy (IT) or Portugal (PT). When startUrls is filled, its URL host selects the country instead. |
| `channel` | Channel | string | default `"BUY"`; one of `BUY`, `RENT` | Choose BUY for properties for sale or RENT for rentals. Rooms use RENT; search URLs select their own operation. |
| `propertyType` | Property type | string | default `"homes"` | Choose homes, new_homes, rooms, garages, storage, offices, commercial, land, buildings or business_transfer; holiday is supported only in Spain and Italy. Local category paths also work; startUrls takes priority when supplied. |
| `maxResults` | Max listings per URL or location | integer | default `70`; 1–300 | Maximum listing rows for each URL or location, from 1 to 300; default 70, with larger requests collected in parts of 70. Your maximum run charge limits the total; free-plan users have 200 rows per run and 10 runs of this Actor; maxItems and limit are accepted aliases. |
| `maxPages` | Search-page setting | integer | default `1`; 1–25 | Search-page setting from 1 to 25. Current row-limited runs follow continuation pages independently of this setting; use maxResults to cap delivered rows. |
| `scrapeDetails` | Scrape detail pages | boolean | default `true` | Add available descriptions, agency information, property attributes and media from detail pages to search results. Default true; false keeps search-card data only, and phone numbers are not promised. |
| `includeRawPayloads` | Include additional page data | boolean | default `false` | Keep additional page text and map-related data, including rawCardText, map, mapConfig and detailSections. Leave false for smaller rows. |
| `requestDelayMillis` | Delay between page visits (ms) | integer | default `3000`; 0–30000 | Requested delay between page visits, in milliseconds, from 0 to 30000. Default 3000. |
| `cursor` | Continue from cursor | string | — | Paste RUN_SUMMARY.nextCursor from an earlier run that stopped at its time limit to continue the same search. The site's own continuation object is pasted as JSON text. Leave empty to start a new search. |
| `workerBaseUrl` | Developer testing URL | string | — | Leave empty. Used only by the developer for testing. |

### Example input

**Example input**

```json
{
  "country": "PT",
  "location": "lisboa",
  "channel": "RENT",
  "propertyType": "homes",
  "maxResults": 5
}
```

**Example input**

```json
{
  "startUrls": [
    {
      "url": "https://www.idealista.it/vendita-case/roma-roma/"
    }
  ],
  "maxResults": 5,
  "scrapeDetails": false
}
```

**Example input**

```json
{
  "startUrls": [
    {
      "url": "https://www.idealista.com/inmueble/123456789/"
    }
  ],
  "maxResults": 1
}
```

## Output fields

| Field | Type | Title | Description |
|---|---|---|---|
| `rowType` | string |  |  |
| `id` | string |  | Idealista listing id (numeric string) |
| `url` | string \| null |  | Detail page URL |
| `source` | string |  |  |
| `country` | string \| null |  |  |
| `sourceLayer` | string \| null |  | 'srp' list row, 'ldp' detail-only task, 'srp+ldp' list row enriched with its detail document |
| `channel` | string \| null |  | SALE/venta/vendita normalized to BUY |
| `propertyType` | string \| null |  | Top-nav category or typologyName; fallback recorded in warnings |
| `title` | string \| null |  |  |
| `priceAmount` | number \| integer \| null |  | Numeric price; '.' thousands separator stripped, ',' decimal |
| `priceFormatted` | string \| null |  | Original localized price string |
| `pricePerArea` | string \| null |  | SRP price-per-area text (e.g. '3.150 €/m²') |
| `rooms` | number \| integer \| null |  | Bedroom count parsed from hab/dorm/locali/quartos/Tn tokens |
| `livingSpace` | number \| integer \| null |  | Area in m² |
| `floor` | string \| null |  | Floor feature text (planta/bajo/ático/...) |
| `detailChars` | array \| null |  | SRP card feature strings |
| `detailFeatures` | array \| null |  | LDP headerFeatures text+subText + dom.features |
| `detailSections` | object \| null |  | dom.detailSections raw object; stripped unless includeRawPayloads=true |
| `address` | object \| null |  | Structured address; App rows read the site's own province / municipality / district / neighborhood slots (the display text is masked to neighborhood level and is only the fallback), Web rows build it from the header map |
| `description` | string \| null |  |  |
| `tags` | array \| null |  | SRP listing-tags / pricedown labels |
| `agencyName` | string \| null |  |  |
| `externalReference` | string \| number \| null |  | config.adExternalReference external listing ref |
| `images` | array \| null |  | Deduped image URLs, capped at 80 |
| `plansCount` | integer \| null |  | LDP floor-plan count |
| `videosCount` | integer \| null |  | LDP video count |
| `has3DTour` | boolean \| null |  | visit3DTour/visit3DTourURL flag |
| `map` | object \| null |  | SRP media.map raw object; null on the current search channel (search cards carry no map data); stripped unless includeRawPayloads=true |
| `mapConfig` | object \| null |  | LDP mapConfig raw object; stripped unless includeRawPayloads=true |
| `hasPhoneButton` | boolean \| null |  | SRP card shows a phone button — marker only, NOT proof a number is retrievable |
| `contactPhoneEndpoint` | string \| null |  | API path for the phone-reveal ajax call (e.g. /es/ajax/ads/{id}/contact-phones) — endpoint location, NOT a phone number |
| `mustShowHousingSeekerProfile` | boolean \| null |  | config.mustShowHousingSeekerProfile passthrough |
| `sourceUrl` | string \| null |  | Search page URL this row was collected from |
| `rawCardText` | string \| null |  | SRP card raw text (≤2000 chars); stripped unless includeRawPayloads=true |
| `detailError` | string \| null |  | Present on rows whose detail enrichment failed (detail_fetch_failed/missing_expose/challenge_page:*/response_*), was cut off by a deadline or cancel (detail_not_fetched), or was skipped after repeated detail failures (detail_skipped_after_failures) |
| `phones` | array \| null |  | Phone numbers: App rows carry them inline on the list, Web rows after a click-reveal; [] when unavailable |
| `emails` | array \| null |  | Always [] — contact e-mail sits behind the lead-form gate (structurally unavailable) |
| `geo` | object \| null |  | {lat,lng} from dom.geo or mapConfig |
| `person` | object \| null |  | Always null — site exposes no person entity |
| `org` | object \| null |  | Advertiser as the listing row states it, plus what the agency profile ( /microsite/{shortName} ) publishes. |
| `web` | object \| null |  | {website,socials}: website comes from the agency profile (null when the agency publishes none — see quality.evidence.web); the site itself has no social-profile field |
| `leadSource` | string \| null |  |  |
| `leadReveal` | string \| null |  | 'inline' = the App REST list row already carries the E.164 number (no click); 'click' = revealed behind the Web click-to-show button; 'absent' = not attempted/failed |
| `leadAbsences` | object \| null |  | Why each empty lead field is empty: not_verified (not checked on this row, sometimes with a note in parentheses), not_on_list_page (website search card), not_collected (not read in this run; reason in quality.evidence) or gated (contact form, emails only). A field that has a value has no entry. Conditional keys on website detail rows: address when the street is missing, addressUnit when the door number is privacy-hidden. |
| `scrapedAt` | string |  | UTC ISO-8601 with +00:00 offset (fleet property-site convention) |
| `quality` | object \| null |  | Set when a field was not read in this run. missingFields[field]=not_collected, evidence[field]=why (for example the agency profile could not be read or was past the per-task cap). |

## Sample preview

All 3 rows of the free sample, one column per line; personal contact columns removed and emails masked. [Full sample CSV](https://shop.opendata.best/samples/idealista-listings.csv)

| Column | Row 1 | Row 2 | Row 3 |
|---|---|---|---|
| `id` | 113165015 | 113158669 | 111156813 |
| `url` | https://www.idealista.com/inmueble/113165015/ | https://www.idealista.com/inmueble/113158669/ | https://www.idealista.com/inmueble/111156813/ |
| `source` | idealista | idealista | idealista |
| `country` | ES | ES | ES |
| `sourceLayer` | srp+ldp | srp+ldp | srp+ldp |
| `channel` | BUY | BUY | BUY |
| `propertyType` | flat | flat | penthouse |
| `title` | Piso en Avenida Diagonal, Sant Gervasi - Galvany, Barcelona | Piso en Calle del Comte d'Urgell, Sant Antoni, Barcelona | Ático en Avenida Diagonal, 535, Les Corts, Barcelona |
| `address` | {"street":"Avenida Diagonal","unit":null,"locality":"Barcelona","region":"Barce… | {"street":"Calle del Comte d'Urgell","unit":null,"locality":"Barcelona","region… | {"street":"Avenida Diagonal, 535","unit":null,"locality":"Barcelona","region":"… |
| `addressText` | Piso en Avenida Diagonal, Sant Gervasi - Galvany, Barcelona | Piso en Calle del Comte d'Urgell, Sant Antoni, Barcelona | Ático en Avenida Diagonal, 535, Les Corts, Barcelona |
| `priceAmount` | 1320000 | 840000 | 2050000 |
| `priceFormatted` | 1.320.000 € | 840.000 € | 2.050.000 € |
| `pricePerArea` | 7.333 €/m² | 8.485 €/m² | 7.621 €/m² |
| `rooms` | 4 | 2 | 4 |
| `livingSpace` | 180 | 99 | 269 |
| `floor` | 7 | 2 | 8 |
| `detailChars` | ["4","2","180.0 m²","ascensor","terraza","aire acondicionado"] | ["2","2","99.0 m²","ascensor","piscina"] | ["4","3","269.0 m²","ascensor","terraza","aire acondicionado"] |
| `description` | Ubicada en una de las zonas más privilegiadas de Barcelona, en el entorno de Fr… | Presentamos una propiedad verdaderamente singular en el corazón del barrio de S… | Ubicado en la Avenida Diagonal, en una de las zonas residenciales más buscadas … |
| `tags` | ["lift","exterior","video","360"] | ["lift","exterior","video"] | ["lift","exterior","video"] |
| `agencyName` | (hidden in sample) | (hidden in sample) | Spain Sotheby's International Realty |
| `images` | ["https://img4.idealista.com/s/v1/yLv6QcFaPGZ6ndqtd3fIzk6Adwsl4inLwTKbMiVSd6Ml4… | ["https://img4.idealista.com/s/v1/yLv6QcFaPGY-ndqtd3fIzjn3dwgl4inLwTKbMiVSd6Ml4… | ["https://img4.idealista.com/s/v1/yLv6QcFaPGZ6ndqtd3fIzk6Adwsl4inLwTKbMiVSd6Ml4… |
| `hasPhoneButton` | true | true | true |
| `sourceUrl` | https://www.idealista.com/venta-viviendas/barcelona-barcelona/ | https://www.idealista.com/venta-viviendas/barcelona-barcelona/ | https://www.idealista.com/venta-viviendas/barcelona-barcelona/ |
| `geo` | {"latitude":41.3938082,"longitude":2.1435486} | {"latitude":41.3791137,"longitude":2.1596069} | {"latitude":41.3906654,"longitude":2.1383989} |
| `org` | {"name":"(hidden in sample)","id":"proddigia-barcelona","microsite":"proddigia-… | {"name":"(hidden in sample)","id":"walterhaus","microsite":"walterhaus","agency… | {"name":"Spain Sotheby's International Realty","id":"barcelona-sothebys-interna… |
| `web` | {"website":"http://www.proddigia.com","socials":[]} | {"website":"http://www.walterhaus.es","socials":[]} | {"website":"http://www.barcelona-sothebysrealty.com","socials":[]} |
| `leadSource` | search | search | search |
| `leadReveal` | inline | inline | inline |
| `leadAbsences` | {"emails":"not_verified","person":"not_verified"} | {"emails":"not_verified","person":"not_verified"} | {"emails":"not_verified","person":"not_verified"} |
| `propertyCode` | 113165015 | 113158669 | 111156813 |
| `exterior` | true | true | true |
| `externalReference` | 16479 | 5758V | 324853 |
| `hasLift` | true | true | true |
| `hasPlan` | true | true | true |
| `hasVideo` | true | true | true |
| `has360` | true | false | false |
| `has3DTour` | true | true | true |
| `hasStaging` | false | false | true |
| `newDevelopment` | false | false | false |
| `newProperty` | false | false | false |
| `status` | good | good | good |
| `locationId` | 0-EU-ES-08-13-001-019-05-005 | 0-EU-ES-08-13-001-019-02-003 | 0-EU-ES-08-13-001-019-04-001 |
| `province` | Barcelona | Barcelona | Barcelona |
| `municipality` | Barcelona | Barcelona | Barcelona |
| `district` | Sarrià-Sant Gervasi | Eixample | Les Corts |
| `neighborhood` | Sant Gervasi - Galvany | Sant Antoni | Les Corts |
| `numPhotos` | 62 | 44 | 52 |
| `showAddress` | false | false | true |
| `distance` |  |  |  |
| `features` | {"hasSwimmingPool":false,"hasTerrace":true,"hasAirConditioning":true,"hasBoxRoo… | {"hasSwimmingPool":true,"hasTerrace":false,"hasAirConditioning":false,"hasBoxRo… | {"hasSwimmingPool":false,"hasTerrace":true,"hasAirConditioning":true,"hasBoxRoo… |
| `priceDrop` | {"value":null,"percentage":null,"date":null,"formerPrice":null} | {"value":null,"percentage":null,"date":null,"formerPrice":null} | {"value":50000,"percentage":2,"date":1795203334000,"formerPrice":2100000} |
| `badges` | {"favourite":false,"savedAd":{},"notes":[],"ribbons":[],"topHighlight":false,"t… | {"favourite":false,"savedAd":{},"notes":[],"ribbons":[],"topHighlight":false,"t… | {"favourite":false,"savedAd":{},"notes":[],"ribbons":[],"topHighlight":false,"t… |
| `appFields` | {"elementList[].propertyCode":"113165015","elementList[].url":"https://www.idea… | {"elementList[].propertyCode":"113158669","elementList[].url":"https://www.idea… | {"elementList[].propertyCode":"111156813","elementList[].url":"https://www.idea… |
| `scrapedAt` | 2026-11-26T00:07:30.331046+00:00 | 2026-11-26T00:07:30.331163+00:00 | 2026-11-26T00:07:30.331277+00:00 |
| `detail` | {"title":"Avenida Diagonal","hasHiddenAddress":true,"locationId":"0-EU-ES-08-13… | {"title":"Calle del Comte d'Urgell","hasHiddenAddress":true,"locationId":"0-EU-… | {"title":"Avenida Diagonal, 535","hasHiddenAddress":false,"locationId":"0-EU-ES… |
| `addressDetail` | Avenida Diagonal | Calle del Comte d'Urgell | Avenida Diagonal, 535 |
| `bathrooms` | 2 | 2 | 3 |
| `usableArea` | 173 |  | 221 |
| `energyPerformance` | 171 | 52 | 148 |
| `appDetailFields` | {"adid":113165015,"price":1320000,"priceInfo.amount":1320000,"priceInfo.currenc… | {"adid":113158669,"price":840000,"priceInfo.amount":840000,"priceInfo.currencyS… | {"adid":111156813,"price":2050000,"priceInfo.amount":2050000,"priceInfo.currenc… |
| `detailFetched` | true | true | true |
| `rowType` | listing | listing | listing |
| `engine` | app-api | app-api | app-api |
| `addressCheck` | {"status":"ok","precision":"district","countryCode":"ES","distanceKm":1.4,"refe… | {"status":"ok","precision":"district","countryCode":"ES","distanceKm":1.08,"ref… | {"status":"ok","precision":"address","countryCode":"ES","distanceKm":0.02,"refe… |

Unpublished details stay empty, and some addresses are partly hidden; public advertiser contacts are hidden in the sample.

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
Use the OpenData MCP server to collect Idealista Listings data. Request: Country: Spain; City or area: barcelona-barcelona; For sale or for rent: For sale. Return up to 20 rows (one row per entity) as a table with these columns: id, url, source, country, sourceLayer, channel, propertyType, title, address, addressText. Tell me how many rows were delivered and what they cost before showing them.
```

**Prompt to analyse the CSV**

```text
I attached a CSV export of Idealista Listings (64 columns, one row per entity). Compare prices for properties with similar living space. Filter by neighborhood to compare homes in the same area. Sort by floor level to compare properties at similar heights. Use only the values in the file and point out empty columns instead of guessing. Note: Unpublished details stay empty, and some addresses are partly hidden; public advertiser contacts are hidden in the sample.
```

## n8n, Clay and Make

All three run `lentic_clockss/idealista-scraper` with your Apify token; cap spending with `maxTotalChargeUsd`.

**Apify API**

```bash
curl -X POST "https://api.apify.com/v2/acts/lentic_clockss~idealista-scraper/run-sync-get-dataset-items?maxTotalChargeUsd=1" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"country": "PT", "location": "lisboa", "channel": "RENT", "propertyType": "homes", "maxResults": 5}'
```

**n8n**: Apify node ([integration docs](https://docs.apify.com/platform/integrations/n8n)) → *Run an Actor and get dataset* → Actor `lentic_clockss/idealista-scraper` → paste the example input. Or the [n8n-nodes-opendata-actors](https://github.com/kaneliu120/n8n-nodes-opendata-actors) community node with *Max Total Charge (USD)* (`maxTotalChargeUsd`, default $1).

**Clay**: *Run Apify Actor* ([Clay × Apify](https://www.clay.com/integrations/data-provider/apify)); replace the `{{…}}` placeholder with a column reference.

```json
{
  "actorId": "lentic_clockss/idealista-scraper",
  "input": {
    "country": "PT",
    "location": "lisboa",
    "channel": "RENT",
    "propertyType": "homes",
    "maxResults": 5,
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

### How much does it cost to scrape Idealista?

The Actor uses pay-per-event pricing: $0.005 per start event plus a price per delivered listing row. The start event is charged once per GB of memory, minimum one; at the default 512 MB, the start fee is $0.005.

| Apify plan | Price per row | Price per 1,000 rows |
| --- | --- | --- |
| Free | $0.003 | $3.00 |
| Starter | $0.0027 | $2.70 |
| Scale | $0.0024 | $2.40 |
| Business | $0.0021 | $2.10 |
| Platinum | $0.0021 | $2.10 |
| Diamond | $0.0021 | $2.10 |

- `maxResults` applies to each input URL, or to the location search. Its default is `70`, with larger requests collected in parts of 70, up to `300`.
- Free-plan runs are capped at 200 rows across the run and 10 runs. A paid Apify plan removes the 10-run restriction, not input limits.
- Set **Maximum cost per run** in the run options (`maxTotalChargeUsd`) to cap the run's event charges.
- The Apify Free plan includes **$5.00** in monthly usage credit (about **1,666 rows** at `$0.003` per row, up to 200 rows per run).

Example: three search URLs delivering 50 rows each produce 150 rows. On the Free plan at default memory, the event charges are `150 × $0.003 + $0.005 = $0.455`. Fewer delivered rows mean fewer row charges.

### Limitations

- Each order covers one country and place; Rooms under Property type always returns rentals.
- Living space and floor are not order filters; unpublished details stay empty, including the separate personal-profile details.
- Off-market listings, agency intranet records and negotiations on your behalf are excluded.
- You can request 1 to 100,000 rows, with 200, 1,000 and 5,000 as presets; fewer arrive if fewer properties match.

- Only the Spanish, Italian and Portuguese Idealista markets are supported. External holiday sites, including Rentalia, are outside scope.
- Phone numbers appear when the listing itself publishes them; ads that hide the number return an empty `phones` list. The agency's own website is filled from its idealista profile when it publishes one (`web.website`, `org.agencyWebUrl`); email addresses, individual contact names and social profiles are not supplied.
- Detail enrichment may be incomplete. Room counts and floor areas can be absent or inapplicable to garages, storage or land.
- `maxPages` is not a strict stop condition in current row-limited runs; use `maxResults` and the cost cap.
- A successful search can return no matching listings. Check the run summary rather than assuming every empty dataset is an error.

## FAQ

**What information is in the Idealista listings CSV?**

Each row describes one property, with its location, type, description, photos and link. You can compare prices in euros, room counts, living space and floor levels if published. Agency names and public advertiser contact names and phones can appear, including private landlords. The separate personal-profile details stay empty. Unpublished values remain empty, and private pocket listings are excluded. The sample on this page shows the exact column names.

**How do I choose Spain, Italy or Portugal when ordering Idealista data?**

Pick Spain, Italy or Portugal as the Country, give the city name, and choose For sale or For rent. The form asks for the Country, the City or area, For sale or for rent and an optional Property type, and you set the number of rows. Living space and floor are not order options; they appear in the file, so you can filter them afterwards.

**Do I need separate Idealista orders per country, and how many rows can I get?**

Yes: pick Spain, Italy or Portugal under Country (one country and place per order); for large files, splitting the order by city is recommended. Coverage is public Idealista listings in Spain, Italy and Portugal, while off-market listings and agency intranet data are excluded. You can order any whole number of rows from 1 to 100,000, with 200, 1,000 and 5,000 as presets, and fewer rows arrive if fewer listings match.

**Can I get Madrid flats for sale from Idealista with living space?**

Yes. Enter madrid-madrid (or a Madrid district such as madrid/chamberi) in City or area with Spain as the Country and For sale under For sale or for rent. Each row lists the displayed price, rooms, living space, floor and agency name, so you can sort flats by size or price in a spreadsheet and use the listing link to review each property. Lisbon rentals in Portugal or Milan listings in Italy are ordered the same way.

**How long until my Idealista file is ready?**

Idealista listings for your city and country site are collected after you pay. Most orders arrive within 24–48 hours of payment and all orders within 72 hours; you download the CSV from the order page. If the city returns fewer matching listings than the rows you paid for, the value of the missing rows is credited to your account balance automatically.

**Is it legal to scrape Idealista?**

Use only data you may lawfully collect and process. You are responsible for Idealista's terms and applicable data-protection law. Public availability does not remove privacy obligations; personal data requires a lawful basis.

**Why did my run end as ABORTED?**

If the status message says the run is queued and will resume automatically, this is a temporary pause; wait for the same run to resume. Manual stops and other aborts do not resume automatically.

**How many results can I get?**

Set maxResults from 1 to 300 per input. Available listings, the run's cost limit and free-plan limits can reduce delivery. The number requested is a ceiling, not a guarantee.

**Why are some fields empty?**

A listing may omit an attribute or hide its exact address. Search-only rows contain fewer fields than enriched rows. leadAbsences explains empty contact fields; empty values are never invented.

**Can I combine Spain, Italy and Portugal in one run?**

Use a separate run for each country. For location searches, choose ES , IT or PT ; for URL searches, use links from the matching Idealista domain.

**Is this the official Idealista API?**

No. This is an independent Actor that collects listing-page data via the Apify API. It is not Idealista's own API.

**What does scrapeDetails change?**

For search results, false keeps search-card data; true adds available descriptions, advertiser information and media details. It can take longer.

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
