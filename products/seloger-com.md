# SeLoger France Property Listings | Prices, Rooms & DPE

**SeLoger 法国房产房源｜价格、房间数与 DPE**

Real estate / 房产 · Source: seloger.com · Full web page: [https://kaneliu120.github.io/datasets/seloger-com/](https://kaneliu120.github.io/datasets/seloger-com/)

This page offers public SeLoger listings for flats, houses, land, parking spaces and offices across metropolitan France as a CSV, collected for the city or town and sale or rent option you name.

| | |
|---|---|
| Coverage | French apartments, houses, land and commercial real estate for sale and rent from SeLoger.com, one row per entity. |
| Collection modes | Location search, Search URLs, Listing URLs, Agency profiles |
| Row contract | 1 row = 1 entity. Each row is one public SeLoger listing for the French city or town you enter. |
| Output fields | 60 documented; free sample has 53 columns, collected 2026-11-27 |
| Order size | 1–100,000 rows per shop order (default 200) |

## Where to get it

| Channel | Link |
|---|---|
| OpenData Shop | [Order as CSV or Excel (English product page)](https://shop.opendata.best/products/seloger-listings) |
| OpenData Shop | [中文商品页](https://shop.opendata.best/products/seloger-listings?lang=zh) |
| Free sample | [Online sample preview](https://shop.opendata.best/samples/seloger-listings) |
| Free sample | [Download the sample CSV (no login)](https://shop.opendata.best/samples/seloger-listings.csv) |
| Claude | [Connect Claude to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-claude) |
| Gemini | [Connect Gemini CLI to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-gemini) |
| MCP gateway | [OpenAPI description of this source's MCP tool](https://ai.opendata.best/s/seloger-com/openapi.json) |
| Apify Store | [Apify Actor seloger-property-scraper](https://apify.com/lentic_clockss/seloger-property-scraper) |
| x402 (USDC on Base) | [OpenAPI description, pay per row without an account](https://x402.opendata.best/s/seloger-com/openapi.json) |
| RapidAPI | [RapidAPI listing (Regional Property Data team)](https://rapidapi.com/opendata-best-regional-property-data/api/seloger-france-property-listings-data) |
| APIHub.io gateway | [OpenAPI 3.0 description of the APIHub.io gateway](https://ah-seloger-com.opendata.best/s/seloger-com/openapi.json) |
| n8n | [n8n-nodes-opendata-actors (OpenData Catalog node, source seloger-com)](https://www.npmjs.com/package/n8n-nodes-opendata-actors) |
| Wiki | [Encyclopedia article for this Actor / Worker](https://kaneliu120.github.io/wiki/actors/seloger-com/) |
| Wiki | [Directory of all public Apify Actors and Workers](https://kaneliu120.github.io/wiki/apify-actors/) |
| Hugging Face | [Sample CSV on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/samples/seloger-listings.csv) |
| Hugging Face | [Product documentation on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/products/seloger-com.md) |
| Web page | [https://kaneliu120.github.io/datasets/seloger-com/](https://kaneliu120.github.io/datasets/seloger-com/) |

MCP endpoint for this source: `https://ai.opendata.best/s/seloger-com/mcp` · all sources: `https://ai.opendata.best/mcp` (MCP clients only).

x402 pay-per-call endpoint: `https://x402.opendata.best/s/seloger-com/v1/search` (402 quote, USDC on Base).

## Overview

You get a file with one row per listing, read from public SeLoger pages for your chosen French city or town.

You can compare prices in EUR, room counts, floor area and the DPE energy rating when disclosed. Locations, photos and listing links help you review properties. Published advertiser names, phones and websites may be included. Email addresses appear only when available and can be empty.

Coverage includes flats, houses, land, parking spaces and offices across metropolitan France.

### What the file contains

- **Property and location.** You can see the property type, city and district, with photos and listing links to review each property.
- **Prices and room sizes.** You can compare prices in EUR, room counts and floor area, with deposit details when available.
- **Energy and home details.** You get available property features and disclosed DPE energy ratings, with the rating empty for unrated homes.
- **Published advertiser contacts.** You get public advertiser contacts when available; email addresses can be empty.

### What does SeLoger Scraper do?

SeLoger Scraper collects public property data from SeLoger.com in France. Each dataset row represents one listing or one agency profile, not an entire search page. Use the rows for price comparisons, property research, agency directories, or scheduled snapshots.

- **Location search:** fill `location`, then choose `channel` and `propertyType`.
- **Search URL:** put a SeLoger search page in `startUrls` to use that search.
- **Listing URL:** put a property page in `startUrls` to extract that listing.
- **Agency URL:** put a professional profile in `startUrls` to extract one agency row.
- **Detail enrichment:** `scrapeDetails` is on by default. It adds available detail fields to the same listing row, rather than creating a separately billed detail row.

### What data can you extract from SeLoger?

#### Property listing rows

`sourceLayer` is `srp` for search results, `ldp` for a listing detail page (including a search row enriched by its detail page), or `agency` for a professional profile. Field availability depends on the page. Examples below illustrate the format, not a verified current property.

| Field | Description | Example |
| --- | --- | --- |
| `id` | Listing identifier | `EXAMPLE-LISTING` |
| `url` | Property page | `https://www.seloger.com/annonces/achat/appartement/paris-10eme/275134013.htm` |
| `sourceLayer` | Source page type | `ldp` |
| `sourceSearchUrl` | Search page that supplied the listing | A SeLoger search URL |
| `title` | Listing title | `Appartement à vendre` |
| `channel` | Sale or rental | `BUY` |
| `searchPropertyType` | Category requested in the search | `appartement` |
| `propertyType` | Category supplied by the listing | `appartement` |
| `priceAmount` | Numeric advertised price | `299000` |
| `priceFormatted` | Price as displayed | `299 000 €` |
| `pricePerSqm` | Price per square metre, when present | `9645` |
| `rooms` | Room count | `2` |
| `bedrooms` | Bedroom count | `1` |
| `surface` | Surface area in square metres | `31` |
| `energyClass` | DPE energy grade | `D` |
| `city` | City or arrondissement | `Paris` |
| `zipCode` | Postal code | `75010` |
| `description` | Available listing description | `Example property description` |
| `features` | Available property features | An object, or `null` |
| `coOwnership` | Co-ownership information | An object, or `null` |
| `deposit` | Rental deposit from the detail page | `1200` |
| `provider` | Agency summary | `{"name":"Example Agency"}` |
| `phones` | Available phone numbers and types | `[{"value":"+1 555 0100","type":null}]` |
| `emails` | Empty on listing rows | `[]` |
| `org` | Agency name and identifier | `{"name":"Example Agency","id":"EXAMPLE"}` |
| `geo` | Coordinates, when available | `{"lat":48.85,"lng":2.35}` |
| `images` | Available image URLs | An array of URLs |
| `imageCount` | Number of image URLs | `4` |
| `detailError` | Reason detail enrichment failed, if applicable | `missing_classified` |
| `scrapedAt` | Collection timestamp | `2026-10-24T08:00:00+00:00` |

#### Agency profile rows

Agency rows have `sourceLayer: "agency"`. They describe the agency, not its entire property inventory, and do not contain property prices or room counts.

| Field | Description | Example |
| --- | --- | --- |
| `id` | Agency profile identifier | `EXAMPLE-AGENCY` |
| `url` | Professional profile URL | `https://www.seloger.com/professionnels-immobilier/EXAMPLE-AGENCY` |
| `sourceLayer` | Row type | `agency` |
| `title` | Agency display name | `Example Agency` |
| `phones` | Published agency telephone numbers | `[{"value":"+1 555 0100","type":null}]` |
| `emails` | Published agency email addresses | `[{"value":"name@example.com","type":"agency"}]` |
| `address` | Agency address, when present | `{"locality":"Paris","postalCode":"75010"}` |
| `geo` | Agency coordinates | `null` |
| `org` | Company name and identifier | `{"name":"Example Agency","id":"EXAMPLE"}` |
| `web` | Website and social links | `{"website":"https://example.com","socials":[]}` |
| `leadAbsences` | Why an empty contact field is empty (`not_verified` on agency rows); filled fields have no entry | `{"web.socials":"not_verified"}` |
| `scrapedAt` | Collection timestamp | `2026-10-24T08:00:00+00:00` |

### How to scrape SeLoger

1. Open SeLoger Scraper in Apify Console.
2. Fill `location` or `startUrls`. Clear the example URL before using a location alone.
3. Set `maxItems` to 3 for your first run.
4. Click **Start** and wait for completion.
5. Open the dataset and download the rows, or retrieve them through the API.

An empty input uses the form's Nantes house-rental example and returns at most 3 rows. Normal start and row charges apply. A target field is enough to choose the appropriate collection path; there is no `mode` setting. When both targets are supplied, `startUrls` takes priority over `location`.

#### Location search

Use a French place such as `nantes`, `paris`, or `ile-de-france/paris-75000`. The defaults are `channel: "RENT"` and `propertyType: "maison"`. Set `channel: "BUY"` for sale listings.

#### Search URLs

Paste the search URL from SeLoger into `startUrls`. Prefer a complete `/immobilier/...` search URL. Its filters define the search; the location-based settings do not rebuild it. You can supply several URLs.

#### Listing URLs

Supply a property URL to retrieve that listing directly. The examples use URL forms accepted by the Actor; replace the example with a current listing before running it.

#### Agency profiles

Supply a `/professionnels-immobilier/...` profile URL. The Actor returns the agency's available public information as one row, billed at the same rate as a listing row.

### What you can do with it

- Sort by floor area to compare similarly sized properties.
- Filter by disclosed DPE energy rating to compare homes in the same class.
- Compare rents for properties with similar room counts.

### Why use this SeLoger scraper?

- **Row-based billing:** the result fee applies to delivered rows, plus the start fee.
- **Keep delivered results.** A run that reaches its timeout delivers the rows collected so far and gives you a cursor to continue.
- **Explicit missing values:** unavailable fields stay empty rather than being invented.
- **Several inputs:** collect separate searches or URLs in one run, with a limit for each input.
- **Less setup:** you do not need to set up proxies.
- **Repeatable exports:** schedule snapshots for your own comparisons; the Actor does not calculate historical price changes for you.

## 中文说明

每条是一处来自所填“法国城市或城镇”的 SeLoger 公开房源。选择“出售或出租”，可选填“房产类型”，比较价格、住房面积及有提供的 DPE 能效评级。

你会得到一份文件，每条是一处房源，来自你所选法国城市或城镇的 SeLoger 公开页面。

你可以比较以 EUR 计的价格、房间数量、建筑面积和已公开的 DPE 能效评级。位置、照片和房源链接方便你了解房产。文件可能包含已公开的发布者姓名、电话和网站。邮箱仅在有提供时包含，可能为空。

覆盖法国本土各地的公寓、独栋、土地、车位和写字楼。

- **房产与位置**：你可以查看房产类型、城市和城区，通过照片和房源链接了解各处房产。
- **价格与房屋大小**：你可以比较 EUR 价格、房间数量和建筑面积，有提供时还含押金详情。
- **能效与住房详情**：你会得到有提供的房产特点及已公开的 DPE 能效评级，未评级住房的评级留空。
- **发布者公开联系方式**：有提供时，你会得到发布者公开的联系方式；邮箱可能为空。

**用法**

- 按建筑面积排序，比较面积相近的房产。
- 按已公开的 DPE 能效评级筛选，比较同等级住房。
- 比较房间数量相近的房产租金。

**限制**

- 每笔订单覆盖法国本土一个城市或城镇，不含 Leboncoin、PAP 或未公开挂牌房源，也不协调看房。
- 填写城市名，或小城镇名加邮编，如 villeurbanne-69100；不接受省名或单独邮编。
- 无法识别的城镇不会返回房源；“房产类型”留空时搜索公寓，能效评级需下载后筛选。
- 可要 1 至 100,000 条，预设有 200、1,000 和 5,000 条，但只交付匹配的房源。

## Input parameters

All 11 parameters of the Apify Actor `lentic_clockss/seloger-property-scraper` (from its input schema).

| Parameter | Title | Type | Default / allowed | What it does |
|---|---|---|---|---|
| `startUrls` | Search, listing, or agency URLs | array | — | SeLoger search, listing, or professional profile URLs. Use this or location; supplied URLs take priority over location-based search settings. |
| `location` | Location | string | — | French city or area to search when startUrls is empty, such as nantes, lyon, or ile-de-france/paris-75000. |
| `channel` | Sale or rental | string | default `"RENT"`; one of `BUY`, `RENT` | Choose BUY for sale listings or RENT for rental listings. Applies when searching by location. |
| `propertyType` | Property type | string | default `"maison"`; one of `appartement`, `maison`, `terrain`, `immeuble`, `parking`, `local-commercial`, `bureaux`, `loft`, `boutique`, `batiment`, `chalet`, `ferme`, `chateau`, `hotel-particulier`, `all` | Choose a main-site SeLoger category for a location search. Use all to omit the category filter; this setting does not select a sister-brand website. |
| `maxItems` | Maximum rows per URL or location | integer | default `70`; 1–500 | Maximum billed rows for each URL, or for the location search when no URLs are supplied; default 70, maximum 500. The whole run also respects the maximum run cost and, on the Free Apify plan, a 200-row cap and 10-run limit. |
| `maxPages` | Maximum search pages | integer | default `1`; 1–50 | Maximum number of search pages to collect, from 1 to 50. The row limit may stop collection before this page limit is reached. |
| `scrapeDetails` | Include listing details | boolean | default `true` | Add available descriptions, DPE information, features, and other detail fields to search-result rows. This enriches the existing row rather than adding a separate billed row. |
| `onlySeloger` | Only SeLoger listings | boolean | default `true` | Skip search cards whose listing URLs point outside seloger.com. Set false to allow sister-brand URLs, where extraction may be incomplete. |
| `requestDelayMillis` | Delay between requests (ms) | integer | default `1500`; 0–20000 | Delay between page requests in milliseconds. Keep the default unless you have a reason to change it. |
| `workerBaseUrl` | Developer testing URL | string | default `""` | Leave empty. Used only by the developer for testing. |
| `cursor` | Continue from cursor | string | — | Continue a run that stopped at its time limit or was aborted gracefully: paste RUN_SUMMARY.nextCursor from that run and keep the rest of the input the same. A cursor works once and is valid for 6 hours. Usually leave empty. |

### Example input

**Example input**

```json
{
  "location": "paris",
  "channel": "BUY",
  "propertyType": "appartement",
  "maxItems": 3
}
```

**Example input**

```json
{
  "startUrls": [
    {
      "url": "https://www.seloger.com/immobilier/locations/immo-nantes-44/bien-maison/"
    }
  ],
  "maxItems": 3,
  "scrapeDetails": false
}
```

**Example input**

```json
{
  "startUrls": [
    "https://www.seloger.com/annonces/achat/appartement/paris-10eme/275134013.htm"
  ],
  "maxItems": 1
}
```

## Output fields

| Field | Type | Title | Description |
|---|---|---|---|
| `id` | string |  | Listing or agency identifier. Alternate listing identifiers may appear in cps and legacyId. |
| `cps` | string \| null |  | Secondary SeLoger listing identifier, which may differ from id. |
| `legacyId` | string \| number \| null |  | Legacy listing identifier when supplied by SeLoger. |
| `url` | string |  |  |
| `source` | string |  |  |
| `sourceLayer` | string \| null |  | Page type: srp for a search result, ldp for a listing detail (a search row enriched by its detail page also reports ldp), or agency for a professional profile. |
| `sourceSearchUrl` | string \| null |  | Search page URL that supplied this listing; absent for direct profile or listing inputs. |
| `brand` | string \| null |  | Brand shown on the listing, such as seloger, bellesdemeures, or selogerneuf. |
| `portal` | string \| null |  | Property portal attributed to the listing; falls back to its brand when unavailable. |
| `status` | string \| null |  | Listing status as supplied by SeLoger, such as online. |
| `channel` | string \| null |  | BUY for sale listings or RENT for rental listings. |
| `searchPropertyType` | string \| null |  | Property category requested in the search. |
| `propertyType` | string \| null |  | Property category supplied by the listing, such as appartement or maison. |
| `title` | — |  |  |
| `headline` | string \| null |  | Listing headline; may be the same as title. |
| `description` | string \| null |  |  |
| `priceAmount` | — |  |  |
| `priceFormatted` | — |  |  |
| `pricePerSqm` | number \| null |  |  |
| `priceLayout` | string \| null |  | Price display format supplied by the listing detail page. |
| `chargesLabel` | string \| null |  | Text indicating whether charges are included in the displayed price. |
| `deposit` | — |  | Rental deposit when shown on the listing detail page. |
| `priceAdditional` | array \| null |  | Additional price or fee entries shown on the listing detail page. |
| `rooms` | — |  |  |
| `bedrooms` | number \| null |  |  |
| `surface` | — |  |  |
| `energyClass` | — |  |  |
| `energy` | object \| null |  | Available energy-performance information, including DPE details. |
| `address` | object \| null |  | Available address components. Contact address objects use street, unit, locality, region, postalCode, country, and full; fields may be empty. |
| `city` | — |  |  |
| `zipCode` | — |  |  |
| `district` | string \| null |  |  |
| `geometry` | object \| null |  | Location as a GeoJSON Point with coordinates ordered longitude, latitude. |
| `features` | object \| null |  | Available property features from the listing detail page. |
| `coOwnership` | — |  | Available co-ownership information from the listing detail page. |
| `provider` | object \| null |  | Available agency summary, such as its name, logo, rating, and contact information. Also see org, phones, and web. |
| `contact` | object \| null |  | Flags indicating whether the listing shows a contact form or phone information. |
| `images` | array \| null |  | Available image URLs with duplicates removed. |
| `imageCount` | integer \| null |  |  |
| `tags` | — |  | Labels supplied with the listing. |
| `keyFacts` | — |  | Property facts shown on the search-result card. |
| `seo` | — |  | Search metadata supplied by the listing detail page. |
| `creationDate` | string \| null |  | Advert creation timestamp when provided; not necessarily its publication date. |
| `updateDate` | string \| null |  | Listing update timestamp when provided. |
| `rawData` | object \| null |  | Additional source listing data; this object can be large. |
| `enriched` | object \| null |  | Additional listing information matched to the search result when available. |
| `detailError` | string \| null |  | Reason detail enrichment failed. The search-result row can still be delivered. |
| `externalBrandHost` | string \| null |  | External website hostname when an enriched listing URL points outside seloger.com. |
| `engine` | string \| null |  | Collection method metadata; not needed to interpret the property fields. |
| `phones` | array |  | Available phone numbers as objects containing value and type. |
| `emails` | array |  | Published agency emails as objects containing value and type. Listing rows return an empty array. |
| `geo` | object \| null |  | Available coordinates as an object containing lat and lng, unlike the GeoJSON geometry field. |
| `person` | — |  | Individual contact information is not supplied; this field is null. |
| `org` | object \| null |  | Available organization name and identifier, as name and id. |
| `web` | object \| null |  | Available website URL and social links, as website and socials. |
| `leadSource` | string \| null |  | Origin of contact information: search, detail, or entity for an agency profile. |
| `leadReveal` | string \| null |  | Contact visibility indicator; visible means the information was publicly shown. |
| `leadAbsences` | object \| null |  | Why each empty contact field is empty: not_verified (not checked on this row) or gated (listing emails, behind the contact form). A field that has a value has no entry. not_verified is not evidence that the agency has no such contact. |
| `schemaVersion` | string \| null |  | Output row format version. |
| `scrapedAt` | string |  |  |

## Sample preview

All 3 rows of the free sample, one column per line; personal contact columns removed and emails masked. [Full sample CSV](https://shop.opendata.best/samples/seloger-listings.csv)

| Column | Row 1 | Row 2 | Row 3 |
|---|---|---|---|
| `id` | 269WVUFYGLXJ | 26SUJU6PDV9I | 26DEXSDAVENU |
| `cps` | 269WVUFYGLXJ | 26SUJU6PDV9I | 26DEXSDAVENU |
| `legacyId` | 286878773 | 286805673 | 287556235 |
| `url` | https://www.seloger.com/annonce/location/ile-de-france/paris-75/paris-75000/269… | https://www.seloger.com/annonce/location/ile-de-france/paris-75/paris-75000/26S… | https://www.seloger.com/annonce/location/ile-de-france/paris-75/paris-75000/26D… |
| `source` | seloger | seloger | seloger |
| `sourceLayer` | ldp | ldp | ldp |
| `sourceSearchUrl` | https://www.seloger.com/recherche/location/appartement/ile-de-france/paris-7500… | https://www.seloger.com/recherche/location/appartement/ile-de-france/paris-7500… | https://www.seloger.com/recherche/location/appartement/ile-de-france/paris-7500… |
| `brand` | seloger | seloger | seloger |
| `portal` | seloger | seloger | seloger |
| `status` | Published | Published | Published |
| `channel` | RENT | RENT | RENT |
| `searchPropertyType` | appartement | appartement | appartement |
| `propertyType` | APARTMENT | APARTMENT | APARTMENT |
| `title` | Appartement en location de vacances | Studio à louer | Appartement à louer |
| `headline` | Blueground ID392, Passy | Appartement - 2ème étage - 35,51 m2 - 1 pièce - Meublé | 1 chambre à Muette / Passy |
| `description` | Sentez-vous comme chez vous avec Blueground. Vous allez adorer ce charmant meub… | Réf. AN006507 - Coup de cœur assuré pour ce charmant studio meublé disponible i… | Trouvez votre logement à Paris avec Tokiwa, un appartement de 52 m² comprenant … |
| `priceAmount` | 4730 | 1625 | 3550 |
| `priceFormatted` | 4 730 €/mois | 1 625 €/mois | 3 550 €/mois |
| `pricePerSqm` |  |  |  |
| `chargesLabel` | cc | cc | cc |
| `rooms` | 3 | 1 | 2 |
| `bedrooms` | 2 |  | 1 |
| `surface` | 92 | 35 | 52 |
| `energyClass` |  | F | D |
| `address` | {"street":null,"unit":null,"locality":"Paris 16ème arrondissement","region":nul… | {"street":null,"unit":null,"locality":"Paris 5ème arrondissement","region":null… | {"street":null,"unit":null,"locality":"Paris 16ème arrondissement","region":nul… |
| `city` | Paris 16ème arrondissement | Paris 5ème arrondissement | Paris 16ème arrondissement |
| `zipCode` | 75016 | 75005 | 75016 |
| `district` | Muette | Jardin des Plantes | Muette |
| `provider` | {"id":null,"name":null,"brand":null,"logo":null,"phone":null,"email":null,"webs… | {"id":null,"name":null,"brand":null,"logo":null,"phone":null,"email":null,"webs… | {"id":null,"name":null,"brand":null,"logo":null,"phone":null,"email":null,"webs… |
| `images` | ["https://cdnihddipa.cloudimg.io/8/8/a/e/88ae54c4-26dc-4c5a-bcb3-c88adc86d054.j… | ["https://cdnihddipa.cloudimg.io/e/b/2/3/eb23cd2e-0040-449b-84d3-3f0f75681218.j… | ["https://cdnihddipa.cloudimg.io/4/8/7/2/4872089e-a5a1-4a29-aa23-dad0f1566793.j… |
| `imageCount` | 25 | 10 | 8 |
| `tags` | {"isExclusive":true,"has3DVisit":true,"hasBrokerageFee":false,"isNew":false} | {"isExclusive":false,"has3DVisit":false,"hasBrokerageFee":false,"isNew":false} | {"isExclusive":true,"has3DVisit":false,"hasBrokerageFee":false,"isNew":true} |
| `keyFacts` | ["3 pièces","2 chambres","92 m²","Étage 2/7"] | ["1 pièce","35 m²","2ème étage","dès le 01/12/2026"] | ["2 pièces","1 chambre","52 m²","Étage 2/4"] |
| `creationDate` | 2026-11-19T18:10:00Z | 2026-11-19T10:47:00Z | 2026-11-24T08:29:00Z |
| `updateDate` | 2026-11-24T12:11:15.377Z | 2026-11-25T02:31:10.957Z | 2026-11-25T02:36:21.247Z |
| `rawData` | {"distributionType":"RENT","propertyType":"APARTMENT","geoIdHierarchy":[{"id":"… | {"distributionType":"RENT","propertyType":"APARTMENT","geoIdHierarchy":[{"id":"… | {"distributionType":"RENT","propertyType":"APARTMENT","geoIdHierarchy":[{"id":"… |
| `geo` | {"lat":48.8561611514806,"lng":2.285464101452511} | {"lat":48.84017074982179,"lng":2.351392358469326} |  |
| `org` | {"name":"BLUEGROUND FRANCE","id":null} | {"name":"IMODIRECT","id":null} | {"name":"Ukio","id":null} |
| `web` | {"website":"https://www.seloger.com/professionnels-immobilier/S7TuxPjwpB3nQe3QP… | {"website":"https://www.seloger.com/professionnels-immobilier/RqKbnEW8AJA4omcge… | {"website":"https://www.seloger.com/professionnels-immobilier/H9JHTpwWTHfTz9NSc… |
| `leadSource` | detail | detail | detail |
| `leadReveal` | visible | visible | visible |
| `leadAbsences` | {"emails":"gated","address.street":"not_verified","address.unit":"not_verified"… | {"emails":"gated","address.street":"not_verified","address.unit":"not_verified"… | {"emails":"gated","address.street":"not_verified","address.unit":"not_verified"… |
| `scrapedAt` | 2026-11-27T01:13:41.142733+00:00 | 2026-11-27T01:13:43.371016+00:00 | 2026-11-27T01:13:45.586107+00:00 |
| `priceLayout` | DEFAULT | DEFAULT | DEFAULT |
| `deposit` | 4730 | 3139.08 | 3000 |
| `priceAdditional` | [{"label":"Dépôt de garantie","text":"4730"}] | [{"label":"Dépôt de garantie","text":"3139.08"}] | [{"label":"Dépôt de garantie","text":"3000"}] |
| `energy` | {"features":[{"type":"yearOfConstruction","label":"Année de construction","valu… | {"features":[{"type":"heatingSystem","label":"Type de chauffage","value":"Chauf… | {"features":[{"type":"state","label":"État","value":"Rénovation nécessaire"},{"… |
| `geometry` | {"type":"Point","coordinates":[2.285464101452511,48.8561611514806]} | {"type":"Point","coordinates":[2.351392358469326,48.84017074982179]} | {"type":"MultiPolygon","coordinates":[[[[2.27983,48.85774],[2.27995,48.85775],[… |
| `features` | {"preview":[{"icon":"floors","value":"Étage 2ème / 7"},{"icon":"kitchen","value… | {"preview":[{"icon":"availability","value":"Disponible à partir du 01/12/2026"}… | {"preview":[{"icon":"floors","value":"Étage 2ème / 4"},{"icon":"kitchen","value… |
| `seo` | {"breadcrumb":{"type":"cdp-breadcrumb","name":"breadcrumb","title":"cdp-breadcr… | {"breadcrumb":{"type":"cdp-breadcrumb","name":"breadcrumb","title":"cdp-breadcr… | {"breadcrumb":{"type":"cdp-breadcrumb","name":"breadcrumb","title":"cdp-breadcr… |
| `engine` | curl-direct | curl-direct | curl-direct |
| `schemaVersion` | 2026-09-10.1 | 2026-09-10.1 | 2026-09-10.1 |
| `addressCheck` | {"status":"ok","precision":"postal","countryCode":"FR","distanceKm":1.57,"refer… | {"status":"ok","precision":"postal","countryCode":"FR","distanceKm":0.34,"refer… | {"status":"ok","precision":"postal","countryCode":"FR","reference":{"postal":{"… |

Unrated properties have no DPE rating; published contacts can be empty, and the sample hides phone numbers.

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
Use the OpenData MCP server to collect SeLoger France Property Listings data. Request: French city or town: Paris; For sale or to rent: To rent; Property type: Flat (appartement). Return up to 20 rows (one row per entity) as a table with these columns: id, cps, legacyId, url, source, sourceLayer, sourceSearchUrl, brand, portal, status. Tell me how many rows were delivered and what they cost before showing them.
```

**Prompt to analyse the CSV**

```text
I attached a CSV export of SeLoger France Property Listings (53 columns, one row per entity). Sort by floor area to compare similarly sized properties. Filter by disclosed DPE energy rating to compare homes in the same class. Compare rents for properties with similar room counts. Use only the values in the file and point out empty columns instead of guessing. Note: Unrated properties have no DPE rating; published contacts can be empty, and the sample hides phone numbers.
```

## n8n, Clay and Make

All three run `lentic_clockss/seloger-property-scraper` with your Apify token; cap spending with `maxTotalChargeUsd`.

**Apify API**

```bash
curl -X POST "https://api.apify.com/v2/acts/lentic_clockss~seloger-property-scraper/run-sync-get-dataset-items?maxTotalChargeUsd=1" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"location": "paris", "channel": "BUY", "propertyType": "appartement", "maxItems": 3}'
```

**n8n**: Apify node ([integration docs](https://docs.apify.com/platform/integrations/n8n)) → *Run an Actor and get dataset* → Actor `lentic_clockss/seloger-property-scraper` → paste the example input. Or the [n8n-nodes-opendata-actors](https://github.com/kaneliu120/n8n-nodes-opendata-actors) community node with *Max Total Charge (USD)* (`maxTotalChargeUsd`, default $1).

**Clay**: *Run Apify Actor* ([Clay × Apify](https://www.clay.com/integrations/data-provider/apify)); replace the `{{…}}` placeholder with a column reference.

```json
{
  "actorId": "lentic_clockss/seloger-property-scraper",
  "input": {
    "location": "paris",
    "channel": "BUY",
    "propertyType": "appartement",
    "maxItems": 3,
    "startUrls": [
      "{{Search, listing, or agency URLs}}"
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

### How much does it cost to scrape SeLoger?

The Actor uses pay-per-event pricing. The start event costs $0.005 per GB of allocated memory, with a minimum of one event. At the default **512 MB**, one start costs **$0.005**. Platform usage is included in these prices.

| Apify plan | Start at 512 MB | Price per row | Price per 1,000 rows |
| --- | --- | --- | --- |
| Free | $0.005 | $0.003 | $3.00 |
| Starter | $0.005 | $0.0027 | $2.70 |
| Scale | $0.005 | $0.0024 | $2.40 |
| Business | $0.005 | $0.0021 | $2.10 |
| Platinum | $0.005 | $0.0021 | $2.10 |
| Diamond | $0.005 | $0.0021 | $2.10 |

`maxItems` applies to each input, with a default of 70 and a maximum of 500. Larger requests can be collected in parts. `maxPages` and available listings can reduce the number returned. The whole run is also bounded by **Maximum cost per run** (`maxTotalChargeUsd` in the API), not just the per-input row limit.

The Free Apify plan is limited to 200 rows per run and 10 runs of this Actor. These are developer-set limits. Paid plans remove the 10-run restriction, not the input limits.

Example: three search URLs returning 3 rows each deliver 9 rows. On the Free plan, one start at 512 MB costs $0.005 and 9 rows cost $0.027: **$0.032 total**. Fewer delivered rows mean a smaller row charge.

- The Apify Free plan includes **$5.00** in monthly usage credit (about **1,666 rows** at `$0.003` per row across Free-plan runs capped at 200 rows per run).

### Limitations

- Each order covers one city or town in metropolitan France, not Leboncoin, PAP or off-market listings, and viewing coordination is excluded.
- Use a city name or a smaller town joined to its postal code, such as villeurbanne-69100; departments and postal codes alone are not accepted.
- Unrecognized towns return no listings; an empty Property type searches flats, and energy ratings must be filtered after download.
- You can order 1 to 100,000 rows, with 200, 1,000 and 5,000 as presets, but only matching listings are delivered.

- Coverage is French SeLoger data, not a worldwide property search.
- `maxItems` is a ceiling, not a promise of that many available rows.
- Search results and details can change or disappear between requests.
- Agency rows describe a profile, not every property that agency advertises.
- Listing email addresses and individual staff profiles are not supplied.
- Sister-brand extraction and contact-field completeness are not guaranteed.
- Historical changes require your own stored snapshots and comparisons.
- A plain (not graceful) abort stops the run immediately and delivers nothing.

## FAQ

**What information is in the SeLoger listings file?**

Each row describes a property, its location, sale or rental status and listing link. You can compare prices in EUR, room counts and floor area. DPE energy ratings stay empty for unrated properties. Published advertiser names, phones, emails and websites may be included; emails can be empty. The sample on this page shows the exact column names.

**How do I order SeLoger listings for Paris, and is there a DPE filter?**

Name the French city, for example Paris, Lyon or Marseille, or a smaller town with its postal code joined by a dash, such as villeurbanne-69100, and sale or rent. The order form asks for French city or town, For sale or To rent under For sale or to rent, and an optional Property type: Flat (appartement), House (maison), Land (terrain), Parking space (parking) or Office (bureaux); flats are searched when it is left empty. There is no DPE filter: the energy rating is a column you can filter after download.

**Does the SeLoger file include other French portals or off-market homes?**

No. It covers public SeLoger listings across metropolitan France for flats, houses, land, parking spaces and offices; other French property portals and off-market pocket listings are not included. You can order any whole number of rows from 1 to 100,000, with presets of 200, 1,000 and 5,000. If fewer listings match your city, only those are delivered.

**Can I compare Paris rents by DPE energy class using SeLoger data?**

Yes. Order Paris with For sale or to rent set to To rent and the number of rows. Compare monthly rents for flats of similar floor area and room count across disclosed DPE energy ratings. Energy ratings stay empty for unrated properties. Lyon homes for sale are ordered the same way.

**When is a SeLoger listings order delivered?**

SeLoger listings for your city or town are collected after payment. Most orders arrive within 24–48 hours of paying, and every order within 72 hours; you download the CSV from the order page. If fewer listings match than the rows you paid for, the amount for the missing rows is credited to your account balance automatically, or held with a guest order until you sign in.

**Is it legal to scrape SeLoger?**

Use public data only. You are responsible for checking SeLoger's terms and applicable data-protection law. Publicly visible personal data still needs a lawful basis for collection and use; public access is not permission for every use.

**Why did my run end as ABORTED?**

Runs no longer pause as ABORTED when the timeout is too short; they end SUCCEEDED with partial results, as described above. ABORTED means the run was aborted. Use Abort gracefully to keep the rows collected so far and get a cursor.

**How many results can I get?**

Request 1–500 rows per URL or location with maxItems . The page limit, available inventory, Free-plan cap, and maximum run cost can reduce delivery. The default one-page limit may return fewer than 70 rows.

**Why are some fields empty?**

Listings do not all publish the same information. DPE, bedrooms, coordinates, and contacts may be absent. If detail enrichment fails, a search row can still be returned with detailError .

**Why do `leadAbsences` reasons look different from earlier runs?**

From November 2026 the reasons are English codes; earlier runs used Chinese labels. If you filter on the old labels, switch to the new codes: Field Earlier label (JSON-escaped) New value Empty phones , person , org ; agency-row emails "\u672a\u9a8c\u8bc1" not_verified Listing-row emails "\u95f8\u95e8\u9501" gated Empty address.street , address.unit , geo , web.website , web.socials "\u672c\u7ad9\u65e0\uff1a " not_verified Those five fields no longer get a quality entry.

**Can I collect both sale and rental listings?**

Yes. Use separate location runs with BUY and RENT , or provide both types of search URLs in startUrls .

**Can I get email addresses?**

Listing rows leave emails empty. Agency profiles can provide published email addresses, but availability is not guaranteed. The Actor does not submit contact forms.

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
- [SUUMO Japan Property Listings | Rent & Sale Homes](suumo-com.md)
- [Zillow US Home Listings | Prices, Comps & Zestimates](zillow-com.md)
- [Zonaprop Argentina Listings | Prices, Expensas & Area](zonaprop-com-ar.md)
- [Zoopla UK Property Listings | Sale, Rent & Sold Prices](zoopla-co-uk.md)
- [Zumper US Rental Listings | Rent Ranges, Beds & Phones](zumper-com.md)

_Generated 2026-11-30 from the live shop catalog, the Actor schemas and README, and the channel configs. Every link returned HTTP 200 when generated._
