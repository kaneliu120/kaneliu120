# Metrocuadrado Colombia Listings | Prices, Area & Estrato

**Metrocuadrado 哥伦比亚房源｜价格、面积与 Estrato**

Real estate / 房产 · Source: metrocuadrado.com · Full web page: [https://kaneliu120.github.io/datasets/metrocuadrado-com/](https://kaneliu120.github.io/datasets/metrocuadrado-com/)

A spreadsheet of a Colombian city’s Metrocuadrado properties, with one row per listing for sale (venta) or rent (arriendo), collected after you order.

| | |
|---|---|
| Coverage | Colombian real estate listings, new projects and agencies from Metrocuadrado.com with price, area and stratum, one row per entity. |
| Collection modes | Auto (infer from the fields you fill) (`auto`), Search listings (`search`), Map points with prices and coordinates (`map`), Listing details by id or URL (`detail`), New-build project units (`project`), Agency / builder page (`agency`), Find location slugs (`locations`), Filter values (amenities, types, age) (`catalog`) |
| Row contract | 1 row = 1 entity. Each row is one Metrocuadrado property listing in Colombia. |
| Output fields | 84 documented; free sample has 15 columns |
| Order size | 1–100,000 rows per shop order (default 200) |

## Where to get it

| Channel | Link |
|---|---|
| OpenData Shop | [Order as CSV or Excel (English product page)](https://shop.opendata.best/products/metrocuadrado-listings) |
| OpenData Shop | [中文商品页](https://shop.opendata.best/products/metrocuadrado-listings?lang=zh) |
| Free sample | [Online sample preview](https://shop.opendata.best/samples/metrocuadrado-listings) |
| Free sample | [Download the sample CSV (no login)](https://shop.opendata.best/samples/metrocuadrado-listings.csv) |
| Claude | [Connect Claude to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-claude) |
| Gemini | [Connect Gemini CLI to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-gemini) |
| MCP gateway | [OpenAPI description of this source's MCP tool](https://ai.opendata.best/s/metrocuadrado-com/openapi.json) |
| Apify Store | [Apify Actor metrocuadrado-scraper](https://apify.com/lentic_clockss/metrocuadrado-scraper) |
| x402 (USDC on Base) | [OpenAPI description, pay per row without an account](https://x402.opendata.best/s/metrocuadrado-com/openapi.json) |
| RapidAPI | [RapidAPI listing (Regional Property Data team)](https://rapidapi.com/opendata-best-regional-property-data/api/metrocuadrado-colombia-real-estate-data) |
| APIHub.io gateway | [OpenAPI 3.0 description of the APIHub.io gateway](https://ah-metrocuadrado-com.opendata.best/s/metrocuadrado-com/openapi.json) |
| n8n | [n8n-nodes-opendata-actors (OpenData Catalog node, source metrocuadrado-com)](https://www.npmjs.com/package/n8n-nodes-opendata-actors) |
| Wiki | [Encyclopedia article for this Actor / Worker](https://kaneliu120.github.io/wiki/actors/metrocuadrado-com/) |
| Wiki | [Directory of all public Apify Actors and Workers](https://kaneliu120.github.io/wiki/apify-actors/) |
| Hugging Face | [Sample CSV on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/samples/metrocuadrado-listings.csv) |
| Hugging Face | [Product documentation on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/products/metrocuadrado-com.md) |
| Web page | [https://kaneliu120.github.io/datasets/metrocuadrado-com/](https://kaneliu120.github.io/datasets/metrocuadrado-com/) |

MCP endpoint for this source: `https://ai.opendata.best/s/metrocuadrado-com/mcp` · all sources: `https://ai.opendata.best/mcp` (MCP clients only).

x402 pay-per-call endpoint: `https://x402.opendata.best/s/metrocuadrado-com/v1/search` (402 quote, USDC on Base).

## Overview

You get a file with one row per property listing, read from public Metrocuadrado pages in Colombia.

You can see listing titles, property types and neighborhoods, with sale or rental status and listing links. You can compare prices in Colombian pesos and administration fees, with floor area in square meters and bedroom, bathroom and parking counts. You can see the property’s estrato classification and any published map position, with no fixed coverage rate for map details. You get agency names and published phone or WhatsApp numbers, including private sellers if listed, but not individual agent names or emails.

Coverage is public Metrocuadrado property listings in Colombia.

### What the file contains

- **Properties and neighborhoods.** You can see listing titles, property types and neighborhoods, with sale or rental status and listing links.
- **Prices and property size.** You can compare prices in Colombian pesos and administration fees, with floor area in square meters and bedroom, bathroom and parking counts.
- **Local classification and location.** You can see the property’s estrato classification and any published map position, with no fixed coverage rate for map details.
- **Agencies and public phones.** You get agency names and published phone or WhatsApp numbers, including private sellers if listed, but not individual agent names or emails.

### What does Metrocuadrado Scraper do?

Metrocuadrado Scraper collects public data from Metrocuadrado.com in Colombia. Use it to compare asking prices, monitor advertised inventory or build a property spreadsheet. Each listing or project unit is a separate row; other modes return agencies, locations or catalog entries.

- **Search and map:** filter by city, neighborhood, operation and property characteristics.
- **Detail and project:** look up known listings or units within a new-build project.
- **Agency:** collect a property agency or builder's published information.
- **Locations and catalog:** find location slugs and supported filter values.
- **Optional rows:** `includeSimilar` and `includeAgencyListings` are off by default. Each suggested listing or agency listing is a separate billed row, sharing the input's `maxResults` limit.

### What data can you extract from Metrocuadrado?

Fields depend on the mode and what the source publishes. Examples below are illustrative, not current offers.

#### Listing rows: `rowType=listing`

Search, map, detail and project modes use this row type. Map rows are sparse: they do not contain listing URLs, titles or contact details.

| Field | Description | Example |
| --- | --- | --- |
| `listingId` | Listing or project-unit identifier | `512-M4491547` |
| `listingUrl` | Property page, when available | `https://www.metrocuadrado.com/inmueble/example/512-M4491547` |
| `title` | Published listing title | `Apartamento en venta` |
| `operation` | Sale or rent | `venta` |
| `propertyType` | Property category | `Apartamento` |
| `price` | Asking price for the operation | `450000000` |
| `currency` | Currency when a price is present | `COP` |
| `priceSale` | Sale asking price | `450000000` |
| `priceLease` | Monthly rent | `2500000` |
| `priceAdmin` | Monthly administration fee | `300000` |
| `areaM2` | Floor area in square metres | `85` |
| `areaPrivate` / `areaBuilt` | Detail areas in square metres | `80` / `85` |
| `bedrooms` / `bathrooms` / `garages` | Published room and parking counts | `2` / `2` / `1` |
| `estrato` | Colombian socioeconomic stratum | `4` |
| `city` / `neighborhood` | Published location | `Bogotá` / `Usaquén` |
| `latitude` / `longitude` | Map coordinates, when available | `4.69` / `-74.03` |
| `phone` / `whatsapp` | Published contact numbers | `+1 555 0100` |
| `phones` | Contact entries with type and normalized number | `[{"value":"+1 555 0100","type":"phone","e164":"+15550100"}]` |
| `companyName` / `companyLink` | Agency or builder name and page | `Example Agency` |
| `description` | Property description from details | `Two-bedroom apartment` |
| `features` / `amenities` | Grouped features and amenity text | `Ascensor` |
| `images` / `video` | Photo URLs and video information | `[]` / `null` |
| `project` | Project name, builder, delivery date and price/area ranges | `{"priceMin":450000000}` |
| `leadAbsences` | Explanations for missing contact or location data | `{"phones":"listing shows no phone"}` |

#### Suggested listing rows: `rowType=similarListing`

| Field | Description | Example |
| --- | --- | --- |
| `sourceListingId` | Parent listing that supplied the suggestion | `512-M4491547` |
| `listingId` | Suggested listing identifier | `MC6652570` |
| `listingUrl` | Suggested property page | `https://www.metrocuadrado.com/inmueble/example/MC6652570` |

#### Agency listing rows: `rowType=agencyListing`

| Field | Description | Example |
| --- | --- | --- |
| `agencyId` / `agencyName` | Owning agency identifier and name | `4455` / `Example Agency` |
| `listingId` / `listingUrl` | Listing identifier and property page | `512-M4491547` |
| `phone` / `whatsapp` | Contact shown on the agency listing | `+1 555 0100` |

#### Agency rows: `rowType=agency`

| Field | Description | Example |
| --- | --- | --- |
| `agencyId` / `agencyUrl` | Agency or builder identifier and page | `4455` |
| `name` | Published organization name | `Example Agency` |
| `phones` | Published numbers associated with its listings | `[]` |
| `listingCount` | Number of listings found on the agency page | `12` |

#### Location rows: `rowType=location`

| Field | Description | Example |
| --- | --- | --- |
| `kind` | City, neighborhood, zone or point | `neighborhood` |
| `label` | Location label | `Chapinero` |
| `urlFragment` | Slug path to use in search filters | `bogota/chapinero` |
| `city` / `neighborhood` | Location components, when returned | `bogota` / `chapinero` |

#### Catalog rows: `rowType=catalog`

| Field | Description | Example |
| --- | --- | --- |
| `kind` | Catalog entry type | `amenity` |
| `label` / `value` | Display label and filter value | `Piscina` / `conPiscina` |
| `filter` | Corresponding input field, if supported | `amenities` |

### How to scrape Metrocuadrado

1. Open Metrocuadrado Scraper in Apify Console.
2. Fill one target field, such as `city`, or paste a Metrocuadrado URL into `startUrls`.
3. Set `maxResults` to a small number such as `3`.
4. Click **Start** and wait for completion.
5. Download the dataset or read its rows through the API.

An empty input starts an example search for Bogotá apartments for sale, limited to three rows using the form's sample values. Normal charges apply. With `mode=auto`, one target field selects the corresponding mode. Remove unrelated sample targets before entering your own.

#### Search

Fill `city`, for example `bogota`, and use `operation=venta` for sale or `arriendo` for rent. Search URLs also work in `startUrls`. Use `neighborhood` with its city; identical neighborhood names can occur in different cities.

#### Map

Set `mode=map` and `city`. This returns listing identifiers, prices and coordinates rather than full property details. The requested row limit still applies.

#### Detail

Fill `ids` or listing `startUrls`. To add suggestions, enable `includeSimilar` and leave room for them in `maxResults` after the parent listing.

#### Project

Fill `projectCodes` with a project-unit identifier, such as `21477-C0001-03`. Returned units can include project price ranges, builder information and delivery date.

#### Agency

Fill `agencyUrls` with an `/inmobiliaria/` or `/constructora/` page. Enable `includeAgencyListings` for individual listing rows in addition to the agency row.

#### Locations

Fill `query` with part of a city or neighborhood name. Use returned slug components in `city` and `neighborhood`.

#### Catalog

Set `mode=catalog`; no location target is required. Choose `catalog` to retrieve amenities, age bands, types or property types. Only entries with a corresponding `filter` identify an exposed input field.

### What you can do with it

- Compare price per square meter across neighborhoods.
- Filter estrato and bedrooms to match a buyer's brief.
- Group by neighborhood to compare districts side by side.

### Why use this Metrocuadrado scraper?

- **Row-based billing:** pay for delivered rows, plus the start event, rather than attempted pages.
- **Useful partial data:** a run that reaches its timeout delivers the rows collected so far and gives you a cursor to continue.
- **Readable failures:** input errors name the field; `ERROR_SUMMARY` and `RUN_SUMMARY` provide run information.
- **No invented values:** missing source fields remain null or absent; `leadAbsences` explains contact gaps.
- **Several inputs:** pass multiple listing identifiers, project codes or URLs in the matching array.
- **No proxy configuration:** you do not need to set up proxies.

## 中文说明

每条是哥伦比亚的一套 Metrocuadrado 房源。选择“哥伦比亚城市”“出售或出租”和“房产类型”，还可选择“街区”及“二手房或新房”，比较不同房产。

你会得到一份文件，每条是一套房产，来自哥伦比亚 Metrocuadrado 的公开页面。

你可以查看房源标题、房产类型、街区、出售或出租状态和房源链接；比较哥伦比亚比索价格、物业管理费、平方米面积，以及卧室、卫生间和车位数量。文件包含房产的 estrato 分层及已公布的地图位置，但地图信息没有固定覆盖率。还包含中介名称和公开的电话或 WhatsApp 号码，包括已列出的私人卖家，但不含经纪人个人姓名或邮箱。

覆盖范围为哥伦比亚 Metrocuadrado 的公开房源。

- **房产与街区**：可查看房源标题、房产类型、街区、出售或出租状态和房源链接。
- **价格与房产大小**：可比较哥伦比亚比索价格、物业管理费、平方米面积，以及卧室、卫生间和车位数量。
- **当地分层与位置**：可查看房产的 estrato 分层和已公布的地图位置，地图信息没有固定覆盖率。
- **中介与公开电话**：包含中介名称、公开电话或 WhatsApp 号码，包括已列出的私人卖家，但不含经纪人个人姓名或邮箱。

**用法**

- 比较不同街区的每平方米价格。
- 按 estrato 分层和卧室数筛选，匹配买家需求。
- 按街区分组，并排比较不同区域。

**限制**

- 仅覆盖哥伦比亚，城市或街区无法匹配时不会返回记录。
- 默认二手房；卧室数和价格可在文件中筛选，不是表单选项。
- 不提供街道地址、门牌号、邮箱和经纪人姓名；地图位置和电话没有固定覆盖率，也不会代发咨询。
- 可订购 1 到 100,000 条，预设为 200、1,000 和 5,000 条；匹配房产较少时收到的条数也较少。

## Input parameters

All 33 parameters of the Apify Actor `lentic_clockss/metrocuadrado-scraper` (from its input schema).

| Parameter | Title | Type | Default / allowed | What it does |
|---|---|---|---|---|
| `mode` | Mode | string | default `"auto"`; one of `auto`, `search`, `map`, `detail`, `project`, `agency`, `locations`, `catalog` | Choose auto to select a mode from your target fields, or select search, map, detail, project, agency, locations or catalog. Map returns sparse property rows; the other modes return listings, project units, agencies, locations or filter entries. |
| `city` | City | string | — | Enter a Metrocuadrado city slug, such as bogota, medellin or cali; use locations mode to find one. With no target fields, the Actor runs a three-row example search for Bogota apartments for sale. |
| `startUrls` | Start URLs | array | — | Enter Metrocuadrado search, listing (/inmueble/), project (/proyecto/), agency (/inmobiliaria/) or builder (/constructora/) page URLs. For example: https://www.metrocuadrado.com/apartamentos/arriendo/bogota/usaquen/. |
| `ids` | Listing ids | array | — | Enter listing identifiers, such as 512-M4491547. With this target alone, auto mode selects detail. |
| `projectCodes` | Project unit ids | array | — | Enter a unit identifier from each project, such as 21477-C0001-03. Project mode returns available units within that development, up to the row limit. |
| `agencyUrls` | Agency / builder URLs | array | — | Enter Metrocuadrado agency or builder page URLs containing /inmobiliaria/ or /constructora/. Enable includeAgencyListings to add individual listings as separate billed rows. |
| `query` | Location query | string | — | Enter part of a city or neighborhood name, such as chapinero. Locations mode returns matching places and available slug paths. |
| `maxResults` | Max results per input | integer | default `70`; 1–10000 | Maximum billed rows per Start URL, listing id, project code or agency URL; search, map, locations and catalog each have one scalar input, and all row types share its allowance. Default 70, larger requests use parts of 70, the whole run stops at your maximum total charge, and the Free plan allows 200 rows per run and 10 runs. |
| `operation` | Operation | string | default `"venta"`; one of `venta`, `arriendo` | venta (sale) or arriendo (rent). |
| `propertyType` | Property type | string | default `"apartamentos"`; one of ``, `apartamentos`, `casas`, `apartaestudios`, `oficinas`, `consultorios`, `locales`, `bodegas`, `fincas`, `lotes`, `edificio-de-apartamentos`, `edificio-de-oficinas`, `proyectos-vivienda` | Property type; empty = every type. New-build projects = proyectos-vivienda. |
| `neighborhood` | Neighborhood | string | default `""` | Neighborhood slug inside the city (e.g. usaquen, el-poblado). Slugs repeat across cities, so the city is always used with it. |
| `scrapeDetails` | Full details | boolean | default `true` | Add descriptions, features, areas, estrato, photos and agency or project information to search rows when available. Published phone and WhatsApp fields do not require this option. |
| `includeGeo` | Coordinates | boolean | default `true` | Add available map coordinates to search rows when full details are off. Full detail rows may include coordinates regardless of this setting. |
| `includeProjects` | Include new-build project units | boolean | default `false` | Allow new-build units in search when status is empty. When off, search selects used listings unless status explicitly selects new-build listings. |
| `includeSimilar` | Similar listings | boolean | default `false` | In detail mode, add each suggested listing as a separate row with rowType=similarListing and sourceListingId. These rows are off by default, share the input maxResults limit and cost the same as other rows. |
| `includeAgencyListings` | Agency listings as rows | boolean | default `false` | In agency mode, add each listing as a separate row with rowType=agencyListing and agencyId. Off by default; enabled rows share the input maxResults limit with the agency row and cost the same as other rows. |
| `catalog` | Catalog | string | default `"all"`; one of `all`, `amenities`, `antiquity`, `types`, `propertyTypes` | In catalog mode, choose all, amenities, antiquity, types or propertyTypes. Entries with a filter value identify a supported input field; age bands are reference data only. |
| `zone` | Zone | string | default `""`; one of ``, `norte`, `sur`, `centro`, `oriente`, `occidente` | Choose a city zone: north (norte), south (sur), center (centro), east (oriente) or west (occidente). Availability depends on the city. |
| `bedrooms` | Bedrooms | integer | 0–20 | Filter search or map rows by the bedroom count requested from the site, from 0 to 20. |
| `bathrooms` | Bathrooms | integer | 0–20 | Filter search or map rows by the bathroom count requested from the site, from 0 to 20. |
| `stratum` | Stratum (estrato) | integer | 1–6 | Filter search or map rows by Colombian socioeconomic stratum (estrato), from 1 to 6. |
| `garages` | Parking spaces | integer | 0–20 | Filter search or map rows by the parking-space count requested from the site, from 0 to 20. |
| `amenities` | Amenities | array | default `[]` | Enter amenity values such as ascensor, conPiscina or conGimnasio. Use catalog mode with catalog=amenities to find available values. |
| `status` | Condition | string | default `""`; one of ``, `usado`, `nuevo` | Select used (usado) or new-build (nuevo) listings for search or map. An explicit value takes precedence over includeProjects. |
| `keyword` | Keyword | string | — | Enter a term for the site to match in listings, such as chico. |
| `minArea` | Min area m² | integer | 0–… | Minimum floor area in square metres for search or map. If both bounds are set, maxArea must be at least minArea. |
| `maxArea` | Max area m² | integer | 0–… | Maximum floor area in square metres for search or map. If both bounds are set, this must be at least minArea. |
| `minPrice` | Min price (COP) | integer | 0–… | Minimum asking price in COP for search or map rows. If both bounds are set, maxPrice must be at least minPrice. |
| `maxPrice` | Max price (COP) | integer | 0–… | Maximum asking price in COP for search or map rows. If both bounds are set, this must be at least minPrice. |
| `workerBaseUrl` | Development URL option | string | default `""` | Leave empty. Used only by the developer for testing. |
| `useSeedPool` | Development lookup option | boolean | default `true` | Leave at its default value. Used only by the developer for testing. |
| `seedPoolMaxAge` | Development lookup age (seconds) | integer | default `86400`; 60–604800 | Leave at its default value. Used only by the developer for testing. |
| `cursor` | Continue from cursor | string | — | Continue a run that stopped at its time limit or was aborted gracefully: paste RUN_SUMMARY.nextCursor from that run and keep the rest of the input the same. A cursor works once and is valid for 6 hours. Usually leave empty. |

### Example input

**Example input**

```json
{
  "city": "bogota",
  "operation": "arriendo",
  "bedrooms": 2,
  "stratum": 4,
  "amenities": [
    "conPiscina"
  ],
  "maxResults": 3
}
```

**Example input**

```json
{
  "mode": "map",
  "city": "medellin",
  "neighborhood": "el-poblado",
  "maxResults": 3
}
```

**Example input**

```json
{
  "mode": "detail",
  "ids": [
    "512-M4491547"
  ],
  "includeSimilar": true,
  "maxResults": 3
}
```

## Output fields

| Field | Type | Title | Description |
|---|---|---|---|
| `name` | string \| null |  | Title/name from the source; null when it carries none (e.g. mode=map rows). |
| `type` | string |  |  |
| `status` | string \| null |  | Operation for listing rows (venta/arriendo); usado/nuevo for catalog type rows; null on other non-listing rows. |
| `country` | string |  |  |
| `authority` | string |  |  |
| `listingId` | string \| null |  |  |
| `listingUrl` | string \| null |  | Property page URL when available; map rows do not contain a listing URL. |
| `operation` | string \| null |  |  |
| `propertyType` | string \| null |  |  |
| `city` | string \| null |  |  |
| `neighborhood` | string \| null |  |  |
| `price` | number \| null |  |  |
| `currency` | string \| null |  |  |
| `bedrooms` | number \| null |  |  |
| `bathrooms` | number \| null |  |  |
| `areaM2` | number \| null |  |  |
| `estrato` | number \| null |  |  |
| `latitude` | number \| null |  |  |
| `longitude` | number \| null |  |  |
| `phone` | string \| null |  | Primary published listing phone number, when available; map rows do not contain phone numbers. |
| `whatsapp` | string \| null |  | Published listing WhatsApp number, when available; map rows do not contain WhatsApp numbers. |
| `whatsappUrl` | string \| null |  | https://wa.me/ when whatsapp is set. |
| `whatsappBot` | string \| null |  | Agency WhatsApp bot number when published with listing details. |
| `companyName` | string \| null |  |  |
| `companyLink` | string \| null |  |  |
| `companyAddress` | string \| null |  |  |
| `listingKind` | string \| null |  | project for Metrocuadrado project codes (-C...) or /proyecto/ links, used for inmueble codes (-M...) or isUsed=true; null when the source does not say. |
| `phones` | array \| null |  |  |
| `emails` | array \| null |  |  |
| `address` | object \| null |  |  |
| `geo` | object \| null |  |  |
| `person` | object \| null |  |  |
| `org` | object \| null |  |  |
| `web` | object \| null |  |  |
| `leadSource` | string \| null |  |  |
| `leadReveal` | string \| null |  |  |
| `leadAbsences` | object \| null |  |  |
| `title` | string \| null |  | Listing title as published on Metrocuadrado; map rows do not contain titles. |
| `subtitle` | string \| null |  | Detail subtitle. |
| `description` | string \| null |  | Full listing description (scrapeDetails). |
| `propertyState` | string \| null |  | Usado / Nuevo as reported by the site. |
| `priceSale` | number \| null |  | Sale price (COP); null when not for sale. |
| `priceLease` | number \| null |  | Monthly rent (COP); null when not for rent. |
| `priceAdmin` | number \| null |  | Monthly administration fee (COP). |
| `adminIncluded` | boolean \| null |  | Whether the administration fee is included in the rent. |
| `garages` | number \| null |  | Parking spaces. |
| `imageUrl` | string \| null |  | Main property photo URL when available; map rows do not contain photo URLs. |
| `images` | array \| null |  | Up to 50 photo URLs from listing details. |
| `spotlight` | string \| boolean \| number \| object \| null |  | Published listing highlight value, which may be text, a boolean, a number or an object; absent on map rows. |
| `propertyTypeId` | string \| null |  | Metrocuadrado property-type number (1 Apartamento, 2 Casa, ... 15 Lote). |
| `businessTypeId` | string \| null |  | Metrocuadrado business-type number. |
| `isSale` | boolean \| null |  | Offered for sale. |
| `isLease` | boolean \| null |  | Offered for rent. |
| `isUsed` | boolean \| null |  | Used (true) or new-build project unit (false). |
| `isOccasional` | boolean \| null |  | Short-term listing flag. |
| `age` | string \| null |  | Building age band. |
| `features` | array \| null |  | Feature groups [{group, items[]}] (detail). |
| `amenities` | array \| null |  | Up to 50 amenity texts from the detail feature groups. |
| `areaPrivate` | number \| null |  | Private area m². |
| `areaBuilt` | number \| null |  | Built area m². |
| `neighborhoodCatastral` | string \| null |  | Cadastral neighborhood name. |
| `video` | string \| object \| null |  | Video link when the listing has one. |
| `project` | object \| null |  | New-build project: name, builder, deliveryDate, price and area ranges. |
| `projectCode` | string \| null |  | Project unit id the units were listed from (mode=project). |
| `rowType` | string \| null |  | Row category: listing, agency, location, catalog, agencyListing or similarListing. Optional agencyListing and similarListing rows share the input maxResults limit and cost the same as other rows. |
| `sourceListingId` | string \| null |  | On similarListing rows: the detail listing this suggestion came from. |
| `sourceLayer` | string \| null |  | search, map, detail, project, agency, locations or catalog. |
| `scrapedAt` | string \| null |  | When the row was collected (UTC). |
| `source` | string \| null |  | metrocuadrado.com |
| `kind` | string \| null |  | Row kind for non-listing modes (inmobiliaria, constructora, city, neighborhood, zone, point, amenity, antiquity, type, propertyType). |
| `agencyId` | string \| null |  | Agency or builder id (mode=agency rows and their agencyListing child rows). |
| `agencyUrl` | string \| null |  | Agency or builder page (mode=agency rows and their agencyListing child rows). |
| `agencyName` | string \| null |  | Agency or builder name on agencyListing child rows. |
| `listingCount` | number \| null |  | Listings shown on the agency page (agency row only; the listings themselves are agencyListing rows when includeAgencyListings is on). |
| `label` | string \| null |  | Display label (locations / catalog). |
| `value` | string \| null |  | Value to pass back as a filter (catalog: amenities value, propertyType slug). |
| `id` | number \| string \| null |  | Numeric id (catalog propertyType). |
| `filter` | string \| null |  | Input field this catalog value belongs to. |
| `verified` | boolean \| null |  | True for a predefined property-type mapping; false for a catalog entry returned by the site. |
| `zone` | string \| null |  | Zone (locations). |
| `region` | string \| null |  | Department / region (locations). |
| `urlFragment` | string \| null |  | Site slug path, e.g. bogota/usaquen — use city/neighborhood from it. |
| `normalizedLocation` | string \| null |  | Site-normalized location label. |
| `raw` | object \| null |  | Original web location point. |

## Sample preview

All 2 rows of the free sample, one column per line; personal contact columns removed and emails masked. [Full sample CSV](https://shop.opendata.best/samples/metrocuadrado-listings.csv)

| Column | Row 1 | Row 2 |
|---|---|---|
| `listingId` | 512-EXAMPLE0142 | 512-EXAMPLE0199 |
| `title` | Apartamento en venta | Apartamento en arriendo |
| `operation` | venta | arriendo |
| `propertyType` | Apartamento | Apartamento |
| `city` | Bogotá | Medellín |
| `neighborhood` | Usaquén | El Poblado |
| `price` | 450000000 | 3200000 |
| `currency` | COP | COP |
| `areaM2` | 85 | 70 |
| `bedrooms` | 2 | 2 |
| `bathrooms` | 2 | 2 |
| `garages` | 1 | 1 |
| `estrato` | 4 | 5 |
| `companyName` | Example Inmobiliaria | Sample Propiedades |
| `listingUrl` | https://www.metrocuadrado.com/inmueble/example/512-EXAMPLE0142 | https://www.metrocuadrado.com/inmueble/example/512-EXAMPLE0199 |

Phone and WhatsApp numbers appear only where the listing publishes them; street addresses, door numbers, emails and agent names are not provided.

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
Use the OpenData MCP server to collect Metrocuadrado Colombia Listings data. Request: City in Colombia: bogota, For sale (venta), Property type: Apartments (apartamentos), Neighborhood: usaquen. Return up to 20 rows (one row per entity) as a table with these columns: listingId, title, operation, propertyType, city, neighborhood, price, currency, areaM2, bedrooms. Tell me how many rows were delivered and what they cost before showing them.
```

**Prompt to analyse the CSV**

```text
I attached a CSV export of Metrocuadrado Colombia Listings (15 columns, one row per entity). Compare price per square meter across neighborhoods. Filter estrato and bedrooms to match a buyer's brief. Group by neighborhood to compare districts side by side. Use only the values in the file and point out empty columns instead of guessing. Note: Phone and WhatsApp numbers appear only where the listing publishes them; street addresses, door numbers, emails and agent names are not provided.
```

## n8n, Clay and Make

All three run `lentic_clockss/metrocuadrado-scraper` with your Apify token; cap spending with `maxTotalChargeUsd`.

**Apify API**

```bash
curl -X POST "https://api.apify.com/v2/acts/lentic_clockss~metrocuadrado-scraper/run-sync-get-dataset-items?maxTotalChargeUsd=1" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"city": "bogota", "operation": "arriendo", "bedrooms": 2, "stratum": 4, "amenities": ["conPiscina"], "maxResults": 3}'
```

**n8n**: Apify node ([integration docs](https://docs.apify.com/platform/integrations/n8n)) → *Run an Actor and get dataset* → Actor `lentic_clockss/metrocuadrado-scraper` → paste the example input. Or the [n8n-nodes-opendata-actors](https://github.com/kaneliu120/n8n-nodes-opendata-actors) community node with *Max Total Charge (USD)* (`maxTotalChargeUsd`, default $1).

**Clay**: *Run Apify Actor* ([Clay × Apify](https://www.clay.com/integrations/data-provider/apify)); replace the `{{…}}` placeholder with a column reference.

```json
{
  "actorId": "lentic_clockss/metrocuadrado-scraper",
  "input": {
    "city": "{{City}}",
    "operation": "arriendo",
    "bedrooms": 2,
    "stratum": 4,
    "amenities": [
      "conPiscina"
    ],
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

### How much does it cost to scrape Metrocuadrado?

Pricing is pay-per-event: a start event plus each delivered row. Platform usage is included in these prices. The start event costs $0.005 per GB of memory, with a minimum of one event. Default memory is **512 MB**, so a normal start costs **$0.005**.

| Apify plan | Start at 512 MB | Price per row | Price per 1,000 rows |
| --- | --- | --- | --- |
| Free | $0.005 | $0.003 | $3.00 |
| Starter | $0.005 | $0.0027 | $2.70 |
| Scale | $0.005 | $0.0024 | $2.40 |
| Business | $0.005 | $0.0021 | $2.10 |
| Platinum | $0.005 | $0.0021 | $2.10 |
| Diamond | $0.005 | $0.0021 | $2.10 |

`maxResults` applies to each input, not the entire run: default `70`, maximum `10000`, with larger requests collected in parts of 70. Search, map, locations and catalog each have one scalar input. All row types share that input's allowance.

Free-plan runs are capped at **200 rows per run** and **10 runs of this Actor**, limits set by the publisher. Paid plans are not subject to the 10-run cap. The whole run also stops at your **Maximum cost per run** setting (`maxTotalChargeUsd` in the API).

Example: one search delivering three rows on the Free plan at 512 MB costs `3 × $0.003 + $0.005 = $0.014`. A run delivering no rows incurs no row charge; the start event still applies. Fewer available matches mean fewer delivered rows.

- The Apify Free plan includes **$5.00** in monthly usage credit (about **1,666 rows** at `$0.003` per row across Free-plan runs capped at 200 rows per run).

### Limitations

- Coverage is Colombia only, and an unmatched city or neighborhood returns no rows.
- Resale is the default; bedrooms and price are filters in the file, not choices on the form.
- Street addresses, door numbers, emails and agent names are not provided; map positions and phones have no fixed coverage rate, and no inquiries are sent.
- You can request 1 to 100,000 rows, with 200, 1,000 and 5,000 as presets; fewer arrive if fewer properties match.

- Colombia and public Metrocuadrado pages only; no private account data or inquiry submissions.
- Residential street addresses, door numbers, listing emails and individual agent names are not supplied.
- Coordinates and contacts have no guaranteed coverage rate.
- Price bounds filter search/map rows; they are not detail or project-mode filters.
- Map mode is not a radius-search input and does not promise complete city coverage.
- Detail photos and flattened amenities are each limited to 50 entries.
- Catalog age bands are reference data; there is no age-filter input.
- A plain (not graceful) abort stops the run immediately and delivers nothing.

## FAQ

**What information is in the Metrocuadrado listings file?**

Each row describes one property, with its type, city, neighborhood and listing link. You can compare prices in Colombian pesos, administration fees, floor area and room counts, plus parking and estrato classification. Agency names, map positions and published phone or WhatsApp numbers can appear. Street addresses, door numbers, emails and individual agent names are not provided.

**How do I filter a Metrocuadrado order by neighborhood, price and property type?**

The form asks for a Colombian city such as bogota, medellin or cali and For sale (venta) or For rent (arriendo). Then pick the Property type, such as Apartments (apartamentos), Houses (casas), Offices (oficinas) or Land plots (lotes), or All property types; optional choices are Resale or new-build, with Resale (usado) or New-build projects (nuevo), and a Neighborhood such as usaquen. Bedrooms and price are not form choices; they are columns you can filter in the file.

**Does Metrocuadrado data include new-build projects and phone numbers?**

Used listings are the default; set Resale or new-build to New-build projects (nuevo) to get new developments. Phone and WhatsApp numbers appear only where the listing shows them, with no fixed coverage rate, and the same holds for map positions. Coverage is Colombia only. You can order any whole number of rows from 1 to 100,000; 200, 1,000 and 5,000 are presets, and fewer rows arrive if fewer listings match.

**Can I compare price per m² across Bogotá neighborhoods with Metrocuadrado?**

Yes. Order bogota with For sale (venta) and a Property type such as Apartments (apartamentos), leaving the neighborhood empty, or name one like usaquen to price a single area. Divide the price by floor area in square meters in the sheet for a quick price-per-m² read, then group by neighborhood and estrato to compare districts side by side. A request like apartments for sale in Bogotá, Usaquén, 100 rows is a typical start.

**How long does a Metrocuadrado order take to arrive?**

Each order runs a live Metrocuadrado search after payment rather than reading a cached copy, so the asking prices are those shown at collection time. Most orders arrive within 24–48 hours of payment and all within 72 hours; download the file from the order page. If your city and filters match fewer listings than the rows you paid for, the missing rows are credited to your account balance automatically.

**Is it legal to scrape Metrocuadrado?**

The Actor collects public data. You are responsible for complying with the site's terms and applicable data-protection law. Personal data requires a lawful basis for collection and use. Public visibility is not permission for every use.

**Why did my run end as ABORTED?**

Runs no longer pause as ABORTED when the timeout is too short; they end SUCCEEDED with partial results, as described above. ABORTED means the run was aborted. Use Abort gracefully to keep the rows collected so far and get a cursor.

**How many results can I get?**

Up to maxResults per input, subject to available matches, the whole-run cost cap and Free-plan limits. A limit is not a guaranteed row count. Narrow filters and missing listings can produce fewer rows or none.

**Why are some fields empty?**

The source may not publish them, or the selected mode may not provide them. Map rows omit contacts and titles. Agency, location and catalog rows normally have no property price. Full details may be incomplete if a listing cannot be read.

**Will every listing have phone numbers and coordinates?**

No. Published contacts and coordinates are returned when available. The Actor does not submit inquiry forms to obtain additional information.

**Should I use arriendo or alquiler?**

Use arriendo for rent and venta for sale. Accepted operation aliases include rent , rental and sale ; alquiler is not an offered value.

**How do I include new-build homes?**

Enable includeProjects for search without a condition filter, or explicitly use status=nuevo . For units within a known development, use mode=project and projectCodes .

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
