# Daft.ie Irish Listings | Ireland Residential Sale & Rent

**Daft.ie 爱尔兰房源表｜爱尔兰住宅买卖与租赁**

Real estate / 房产 · Source: daft.ie · Full web page: [https://kaneliu120.github.io/datasets/daft-ie/](https://kaneliu120.github.io/datasets/daft-ie/)

This page sells a CSV of public Daft.ie residential listings in the Republic of Ireland, collected for the county or city and the sale or rent search you name when ordering.

| | |
|---|---|
| Coverage | Irish property listings from Daft.ie for residential sale, rent, sharing, new homes and commercial properties, one row per entity. |
| Collection modes | Search by location, Search by URL, Only listings updated since a date, Specific listing URLs |
| Row contract | 1 row = 1 entity. Each row is one public Daft.ie residential listing, with prices and home details to compare. |
| Output fields | 46 documented; free sample has 86 columns, collected 2026-11-26 |
| Order size | 1–100,000 rows per shop order (default 200) |

## Where to get it

| Channel | Link |
|---|---|
| OpenData Shop | [Order as CSV or Excel (English product page)](https://shop.opendata.best/products/daft-listings) |
| OpenData Shop | [中文商品页](https://shop.opendata.best/products/daft-listings?lang=zh) |
| Free sample | [Online sample preview](https://shop.opendata.best/samples/daft-listings) |
| Free sample | [Download the sample CSV (no login)](https://shop.opendata.best/samples/daft-listings.csv) |
| Claude | [Connect Claude to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-claude) |
| Gemini | [Connect Gemini CLI to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-gemini) |
| MCP gateway | [OpenAPI description of this source's MCP tool](https://ai.opendata.best/s/daft-ie/openapi.json) |
| Apify Store | [Apify Actor daft-property-scraper](https://apify.com/lentic_clockss/daft-property-scraper) |
| x402 (USDC on Base) | [OpenAPI description, pay per row without an account](https://x402.opendata.best/s/daft-ie/openapi.json) |
| RapidAPI | [RapidAPI listing (Global Real Estate Data team)](https://rapidapi.com/opendata-best-global-real-estate-data/api/daft-ie-ireland-property-sale-and-rent) |
| APIHub.io gateway | [OpenAPI 3.0 description of the APIHub.io gateway](https://ah-daft-ie.opendata.best/s/daft-ie/openapi.json) |
| n8n | [n8n-nodes-opendata-actors (OpenData Catalog node, source daft-ie)](https://www.npmjs.com/package/n8n-nodes-opendata-actors) |
| Wiki | [Encyclopedia article for this Actor / Worker](https://kaneliu120.github.io/wiki/actors/daft-ie/) |
| Wiki | [Directory of all public Apify Actors and Workers](https://kaneliu120.github.io/wiki/apify-actors/) |
| Hugging Face | [Sample CSV on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/samples/daft-listings.csv) |
| Hugging Face | [Product documentation on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/products/daft-ie.md) |
| Web page | [https://kaneliu120.github.io/datasets/daft-ie/](https://kaneliu120.github.io/datasets/daft-ie/) |

MCP endpoint for this source: `https://ai.opendata.best/s/daft-ie/mcp` · all sources: `https://ai.opendata.best/mcp` (MCP clients only).

x402 pay-per-call endpoint: `https://x402.opendata.best/s/daft-ie/v1/search` (402 quote, USDC on Base).

## Overview

You get a file with one row per residential listing, read from public Daft.ie pages in the Republic of Ireland. You can compare homes for sale, rentals, shared homes or new homes.

You can see descriptions, prices and property types, with bedroom counts and photos. Bathroom counts and Building Energy Ratings appear only if disclosed and can be empty. Street addresses, Eircodes and map positions help you locate homes. Listing links let you review them. Public seller names and phone numbers are kept, including an owner's or landlord's own details on private listings.

### What the file contains

- **Homes and prices.** You can read descriptions and compare prices, property types and bedroom counts, with bathroom counts only if disclosed, so they can be empty.
- **Energy and home features.** You get listed facilities and home features, with Building Energy Ratings only if disclosed and empty for exempt or unrated homes.
- **Locations and pictures.** You get street addresses, Eircodes and map positions as published, with photos and listing links to review homes.
- **Seller contact details.** Public seller names and phones are kept, including private owner or landlord details; emails stay behind the contact form.

### What does Daft.ie Scraper do?

Daft.ie Scraper collects property searches and individual listings from Daft.ie. Give it a location or Daft URLs and get rows for market research, price comparison and monitoring.

- **Search by location:** use `location` and `channel` for sale (`BUY`), rent (`RENT`), sharing (`SHARING`), new homes (`NEW_HOMES`), commercial for sale (`COMMERCIAL_BUY`) or commercial to rent (`COMMERCIAL_RENT`).
- **Search by URL:** use `startUrls` for sale, rent, sharing, new-home or commercial search links.
- **Specific listings:** put listing links in `startUrls`.
- **Incremental mode:** `since` returns only recently updated listings.
- **Detail enrichment:** `scrapeDetails` (on by default) enriches each row without another row charge.
- **Build-to-rent units:** `includeUnits` is off by default. When enabled, each available unit with its own ID and link can add a billed row. These rows also use `rowType="listing"`, with `parentId` identifying the development.

### What data can you extract from Daft.ie?

All rows use `rowType="listing"`; unit rows add parent links. Fields depend on what the listing provides.

| Field | Description | Example |
| --- | --- | --- |
| `rowType` | Always `listing`. | `listing` |
| `id`, `url` | Listing ID (string) and link. | `1234567` |
| `title` | Title or address. | `Example Apartment, Dublin` |
| `channel` | `BUY`, `RENT`, `SHARING`, `NEW_HOMES`, `COMMERCIAL_BUY` or `COMMERCIAL_RENT`. | `BUY` |
| `price`, `priceAmount` | Price text and number. | `€1,800 per month` |
| `numBedrooms`, `numBathrooms` | Bedroom and bathroom text. | `2 Bed` |
| `propertyType` | Property category. | `Apartment` |
| `berRating` | Energy rating; Daft's exempt marker `SI_666` is kept. | `B3` |
| `ber` | BER `rating`, `code` and `epi`. | `{"rating":"B3"}` |
| `description` | Text from listing details. | `Example description` |
| `address`, `eircode`, `geo` | Structured address, postal code, coordinates. | `{"lat":53.35,"lng":-6.26}` |
| `phones`, `emails` | Seller numbers; emails currently empty. | `[]` |
| `person`, `org`, `seller` | Seller name, role, agency and seller record. | `{"name":"Jane Doe"}` |
| `images` | Image URLs, largest size first (`size1440x960`), capped at 50. | `[]` |
| `videoUrls`, `virtualTourUrls` | Video and tour links; `media` holds counts and flags. | `[]` |
| `propertyOverview` | `label`/`text` lines, such as commercial floor space. | `[]` |
| `sticker`, `label` | Card badge and label as sent. | `null` |
| `amenities` | Nearest schools and transport (usually 10 each), straight-line distances. | `{}` |
| `savedAd`, `backOnMarket`, `nearbyLive`, `listingViews` | Detail-page flags, nearby live ads, view count. | `false` |
| `facilities`, `features` | Up to 50 each. | `[]` |
| `prs`, `parentId`, `parentTitle`, `parentUrl` | Build-to-rent development and unit parent links. | `7654321` |
| `leadSource`, `leadAbsences` | Contact source and reasons for missing contacts. | `detail` |
| `scrapedAt` | Collection time. | `2026-10-24T08:00:00+00:00` |

`address.unit` holds a prefix such as `Apartment 2`; house numbers stay in `address.street`. Unit rows inherit address and seller from the development. `listingId`, `listingTitle` and `listingUrl` remain aliases for the parent links.

### How to scrape Daft.ie

1. Open Daft.ie Scraper in Apify Console.
2. Enter `location`, or paste supported links into `startUrls`. Clear the sample URLs when using a location.
3. Set `maxItems` to `3` for a first run. Keep `scrapeDetails` enabled if you need addresses and descriptions.
4. Click **Start** and wait for completion, including any automatic resume described below.
5. Open the dataset and download the rows, or read them through the API.

An empty input uses the form's Dublin City sale example with `maxItems=3`, rather than the normal 70-row default. It is a billed example, not a free preview. Providing either target selects the Actor's single collection mode automatically; there is no mode setting to fill.

#### Search by location

Enter a Daft area such as `dublin-city` or `Dublin City` and choose `channel`. Strict geographic filtering is not guaranteed; check returned addresses.

#### Search by URL

Use supported `/property-for-sale/`, `/property-for-rent/`, `/sharing/`, `/new-homes-for-sale/`, `/commercial-property-for-sale/` or `/commercial-property-for-rent/` links. Search links take precedence over `location` and set the listing family. Not every copied URL filter is reproduced; use the input fields.

#### Only listings updated since a date

Set `since` to an ISO date or timestamp, or a window such as `24h`, `7d` or `2w` (turned into a UTC start date). The Actor reads Daft's `sitemap-ad-details-pages.xml` feed of about 200 recently updated listings and keeps those updated since then. `RUN_SUMMARY.nextWatermark` is the next `since`. An empty window succeeds with 0 rows (`NO_MATCH`). Deletions are not reported.

#### Specific listing URLs

Use `/for-sale/.../<id>`, `/for-rent/.../<id>`, `/share/.../<id>` or commercial listing links ending in the listing ID for known properties. Multiple links can be submitted together. Replace the illustrative link below with a current listing URL before running it.

### What you can do with it

- Filter by property type to compare apartments with apartments.
- Sort by price to compare rentals in the same area.
- Filter by bedroom count to compare homes of a similar size.

### Why use this Daft.ie scraper?

- **Pay for delivered rows.** Detail enrichment does not add a separate row charge; optional unit rows do.
- **Keep available partial results.** When a collection stops early and returns partial rows, the Actor delivers them and records the reason. A forced stop can still interrupt delivery.
- **Understand missing fields.** Unavailable values stay empty rather than being invented; contact absence information helps explain gaps.
- **Submit several inputs.** Put several supported URLs in `startUrls`, with a per-input row limit and a total spending limit.
- **No proxy setup.** You do not need to set up proxies or provide a Daft account or cookies.

## 中文说明

每条是 Daft.ie 的一套公开住宅房源，可比较价格和房屋详情。填写“爱尔兰郡、城市或地区”，选择“出售或出租”，还可设置价格和卧室数限制。

你会得到一份文件，每条是一套住宅房源，来自爱尔兰共和国 Daft.ie 的公开页面。你可以比较在售住房、出租住房、合租住房或新房。

你可以阅读房源介绍，比较价格、房产类型和卧室数，并查看照片。卫生间数和建筑能效评级仅在公开时出现，可能留空。街道地址、Eircode 邮编和地图位置帮助你定位房屋，房源链接方便进一步查看。文件保留公开的卖家姓名和电话，包括私人房源中业主或房东本人的信息。

- **住房与价格**：你可以阅读介绍，比较价格、房产类型和卧室数；卫生间数仅在公开时出现，可能留空。
- **能效与住房设施**：包含页面列出的设施和住房特点；建筑能效评级仅在公开时出现，豁免或未评级住房会留空。
- **位置与图片**：包含公开的街道地址、Eircode 邮编和地图位置，以及方便查看住房的照片和房源链接。
- **卖家联系方式**：保留公开的卖家姓名和电话，包括私人业主或房东的信息；邮箱仍隐藏在联系表单后。

**用法**

- 按房产类型筛选，让公寓与公寓进行比较。
- 按价格排序，比较同一区域的出租住房。
- 按卧室数筛选，比较大小相似的住房。

**限制**

- 仅覆盖爱尔兰共和国，不含北爱尔兰、商业地产和未公开挂牌的私人房产。
- 无法识别的地区名不会返回记录；表单没有建筑能效评级筛选。
- 可订购 1 到 100,000 条，预设条数为 200、1,000 和 5,000；匹配房源较少时，收到的条数也会更少。

## Input parameters

All 38 parameters of the Apify Actor `lentic_clockss/daft-property-scraper` (from its input schema).

| Parameter | Title | Type | Default / allowed | What it does |
|---|---|---|---|---|
| `startUrls` | Start URLs | array | — | Supported Daft sale, rent, sharing, new-home or commercial search URLs, or individual listing URLs. Search URLs take precedence over location and channel; an entirely empty input uses the Dublin City example with a 3-row limit. |
| `location` | Location path | string | — | Enter an Irish place name or Daft area slug, such as Dublin City or dublin-city, when no search URL is supplied. The location is resolved to a Daft area filter; a location that cannot be resolved returns an error instead of results. |
| `channel` | Channel | string | default `"BUY"`; one of `BUY`, `RENT`, `SHARING`, `NEW_HOMES`, `COMMERCIAL_BUY`, `COMMERCIAL_RENT` | Choose sale, rental, sharing, new-home or commercial listings when searching by location. |
| `maxItems` | Max rows per location or URL | integer | default `70`; 1–2000 | Maximum delivered rows for each URL or location, from 1 to 2,000; default 70. Larger requests are collected in parts; development and unit rows share the limit, subject to your maximum total charge and the free-plan cap of 200 rows per run and 10 runs. |
| `cursor` | Continue from cursor | string | — | Continue a run that stopped at its time limit or was aborted gracefully: paste RUN_SUMMARY.nextCursor from that run and keep the rest of the input the same. A cursor works once and is valid for 6 hours. Usually leave empty. |
| `maxPages` | Legacy page limit | integer | default `1`; 1–100 | Legacy search-page setting. Actor runs can continue beyond this value to reach the requested row count; use maxItems to limit delivered rows. |
| `scrapeDetails` | Scrape detail pages | boolean | default `true` | Add available descriptions, addresses, photos and other listing details to search rows. Enrichment does not create an extra billed row. |
| `includeUnits` | Include PRS units as rows | boolean | default `false` | Off by default; build-to-rent unit descriptions remain within the development row. When enabled, eligible units also become listing rows with parentId links, count toward maxItems and cost the same per row. |
| `sort` | Sort | string | default `""`; one of ``, `publishDateDesc`, `priceAsc`, `priceDesc` | Choose best match, lowest price or highest price for search results. Recency sorting is not supported by Daft's search service; that option returns results in the default best-match order. |
| `propertyTypes` | Property types | array | — | Optional. Daft property type values to keep, such as houses or apartments. |
| `facilities` | Facilities | array | — | Optional. Daft facility values every listing must have, such as parking. |
| `priceMin` | Minimum price | integer | 0–… | Optional. Lowest price in euro (sale price, or monthly rent for rental channels). |
| `priceMax` | Maximum price | integer | 0–… | Optional. Highest price in euro (sale price, or monthly rent for rental channels). |
| `bedsMin` | Minimum bedrooms | integer | 0–… | Optional. Fewest bedrooms a listing must have. |
| `bathsMin` | Minimum bathrooms | integer | 0–… | Optional. Fewest bathrooms a listing must have. |
| `terms` | Keywords | string | — | Optional. Free-text keywords to search listing text for. |
| `since` | Only listings updated since | string | — | Optional incremental mode. Enter an ISO date or timestamp (2026-11-01 or 2026-11-01T08:00:00Z) or a relative window such as 24h or 7d. Listings are read from Daft's recently-updated sitemap feed and only those updated on or after that point are returned; RUN_SUMMARY carries the next value to use. Leave empty for a normal search. |
| `bedsMax` | Maximum bedrooms | integer | 0–… | Optional. Most bedrooms a listing may have. |
| `bathsMax` | Maximum bathrooms | integer | 0–… | Optional. Most bathrooms a listing may have. |
| `floorSizeMin` | Minimum floor size (m²) | integer | 0–… | Optional. Smallest floor area in square metres. |
| `floorSizeMax` | Maximum floor size (m²) | integer | 0–… | Optional. Largest floor area in square metres. |
| `berMin` | Minimum BER rating | string | one of ``, `EXEMPT`, `G`, `F`, `E`, `D`, `C`, `B`, `A`, `A0`, `0`, `1`, `2`, `3`, `4`, `5`, `6`, `7`, `8` | Optional, residential for sale only. Lowest (least efficient) BER rating to include on Daft's ordinal scale (EXEMPT=0, G=1, F=2, E=3, D=4, C=5, B=6, A=7, A0=8). For example, set berMin='C' to match C and higher efficiency. |
| `berMax` | Maximum BER rating | string | one of ``, `EXEMPT`, `G`, `F`, `E`, `D`, `C`, `B`, `A`, `A0`, `0`, `1`, `2`, `3`, `4`, `5`, `6`, `7`, `8` | Optional, residential for sale only. Highest (most efficient) BER rating to include on Daft's ordinal scale (EXEMPT=0 up to A0=8). |
| `leaseLengthMin` | Minimum rental term (months) | integer | 1–… | Optional, rental channels. Shortest rental term in months. |
| `leaseLengthMax` | Maximum rental term (months) | integer | 1–… | Optional, rental channels. Longest rental term in months. |
| `tenantsMin` | Minimum current tenants | integer | 1–… | Optional, SHARING channel only. Fewest people already living in the property. |
| `tenantsMax` | Maximum current tenants | integer | 1–… | Optional, SHARING channel only. Most people already living in the property. |
| `availableFrom` | Available from | string | — | Optional, rental channels. Earliest move-in date as YYYY-MM-DD. |
| `addedSince` | Added in the last (days) | integer | 1–… | Optional. Only listings added in this many days, such as 1, 3, 7, 14 or 30. |
| `adState` | Listing status | string | — | Optional. Daft listing status, such as published or sale-agreed. |
| `furnishing` | Furnishing | string | — | Optional, rental channels. Furnishing value such as furnished or unfurnished. |
| `roomType` | Room type | string | — | Optional, SHARING channel only. Room type such as single, double, twin or shared. |
| `mediaTypes` | Media types | array | — | Optional. Media every listing must have: video, virtual-tour or floor-plan. |
| `saleType` | Sale type | string | — | Optional, sale channels. Sale method such as private-treaty, auction or tender. |
| `agentIds` | Agent IDs | array | — | Optional. Daft seller (agent) IDs; only listings from these sellers are returned. |
| `requestDelayMillis` | Delay between requests (ms) | integer | default `800`; 0–15000 | Spacing between collection requests in milliseconds, from 0 to 15,000. |
| `maxConcurrency` | Request concurrency | integer | default `2`; 1–8 | Number of detail requests that can run at once, from 1 to 8. |
| `workerBaseUrl` | Developer testing URL | string | — | Leave empty. Used only by the developer for testing. |

### Example input

**Example input**

```json
{
  "location": "dublin-city",
  "channel": "BUY",
  "maxItems": 3,
  "scrapeDetails": true
}
```

**Example input**

```json
{
  "startUrls": [
    {
      "url": "https://www.daft.ie/property-for-rent/cork"
    }
  ],
  "maxItems": 3,
  "includeUnits": true
}
```

**Example input**

```json
{
  "location": "dublin",
  "channel": "COMMERCIAL_RENT",
  "floorSizeMin": 100,
  "maxItems": 3
}
```

## Output fields

| Field | Type | Title | Description |
|---|---|---|---|
| `rowType` | string |  | One Daft listing per row. Build-to-rent units also use listing, with parentId linking to their development. |
| `id` | string |  |  |
| `url` | string |  |  |
| `parentId` | string \| null |  | Development listing ID for a build-to-rent unit row. |
| `parentTitle` | string \| null |  | Development listing title for a build-to-rent unit row. |
| `parentUrl` | string \| null |  | Development listing URL for a build-to-rent unit row. |
| `listingId` | string \| null |  | Alias of parentId, kept for backwards compatibility. |
| `listingTitle` | string \| null |  | Alias of parentTitle, kept for backwards compatibility. |
| `listingUrl` | string \| null |  | Alias of parentUrl, kept for backwards compatibility. |
| `source` | string |  |  |
| `sourceLayer` | string |  | Source label: api for listing data, srp for search results, ldp for listing details, or srp+ldp for enriched search rows. |
| `channel` | string |  | Listing family: BUY (residential for sale), RENT (residential to rent), SHARING (room or flat share), NEW_HOMES (new developments for sale), COMMERCIAL_BUY (commercial property for sale) or COMMERCIAL_RENT (commercial property to let). |
| `category` | string |  |  |
| `title` | string |  |  |
| `price` | string \| null |  | Advertised price text, including a rental period when provided. Missing advertised prices remain null. |
| `priceAmount` | number \| null |  |  |
| `numBedrooms` | string \| null |  |  |
| `numBathrooms` | string \| null |  |  |
| `propertyType` | string |  |  |
| `berRating` | string \| null |  | Advertised BER rating as Daft sends it, for example B3. SI_666 is Daft's marker for an exempt or not-applicable rating (common on commercial listings) and is kept unchanged. |
| `ber` | object \| null |  | Full BER object from the listing. rating keeps Daft's raw value, including the SI_666 exempt marker; code is the BER certificate number and epi the energy performance indicator, when published. May be an empty object. |
| `images` | array \| null |  | Image URLs, highest available resolution first (size1440x960 preferred), capped at 50. |
| `videoUrls` | array \| null |  | Video links published on the listing, capped at 50. Empty when the listing has no video. |
| `virtualTourUrls` | array \| null |  | Virtual tour links published on the listing, capped at 50. Empty when the listing has no virtual tour. |
| `media` | object \| null |  | Media summary: image count, video, virtual tour and brochure flags, plus the same videoUrls and virtualTourUrls lists. |
| `propertyOverview` | array \| null |  | Labelled overview lines from the listing card, mainly the floor-space breakdown on commercial listings. Each entry has a label and a text value; capped at 50. |
| `sticker` | — |  | Promotional sticker shown on the listing card, such as a new-to-market badge, as Daft sends it. |
| `label` | — |  | Listing label shown on the card, as Daft sends it. |
| `amenities` | object \| null |  | Nearby amenities from listing details. Includes primarySchools, secondarySchools and publicTransports lists with straight-line distances from the listing; each list is capped and paired with a Count field holding the source total. |
| `savedAd` | boolean \| object \| string \| null |  | Saved-listing state from the listing detail response. Collection is anonymous, so this is the public default (usually false or null), not any account's saved list. |
| `backOnMarket` | boolean \| object \| string \| null |  | Back-on-market flag from the listing detail response; usually false or null on anonymous pages. |
| `nearbyLive` | array \| object \| null |  | Other live listings Daft shows near this one on its detail page, capped at 20 with nearbyLiveCount holding the source total. Detail-page data only: present when scrapeDetails is on and the page lists nearby ads; often empty on anonymous pages. |
| `seller` | object \| null |  | Seller record from the listing: sellerId, name, branch, phone, alternativePhone, address, licenceNumber, sellerType, premierPartnerSeller and showContactForm, when published. |
| `lead` | object \| null |  | Per-listing enquiry settings when the listing response includes them. The Actor never submits enquiry forms. |
| `listingViews` | integer \| number \| string \| object \| null |  | Listing view count from listing details, when Daft publishes it. |
| `phones` | array \| null |  | Published seller phone numbers with mobile or landline classification. Numbers may be absent; a normalized international value is included when available. |
| `emails` | array \| null |  | Listing email addresses are currently returned empty. The Actor does not submit contact forms or attach area-level agent emails to individual listings. |
| `address` | object \| null |  | Structured listing address when details are available. unit contains an apartment-style prefix; ordinary house numbers remain in street, and postalCode holds the advertised postal code. |
| `geo` | object \| null |  | Listing latitude and longitude when available. |
| `person` | object \| null |  | Seller name and role when available: agent, owner or null. The name may identify a team rather than an individual. |
| `org` | object \| null |  | Seller agency or branch name and identifier when available. |
| `web` | object \| null |  | Seller website and social links are currently unpopulated: website is null and socials is empty. |
| `leadSource` | string \| null |  | Contact information source: search for search results, detail for listing details or enriched rows. |
| `leadReveal` | string \| null |  | Contact visibility label. Published contact values are marked visible; this does not guarantee every contact field is populated. |
| `leadAbsences` | object \| null |  | Reasons for missing contact fields: gated (behind the contact form), not_on_list_page (absent from search results; on the detail page) or not_verified, often with a note. |
| `scrapedAt` | string |  |  |

## Sample preview

All 3 rows of the free sample, one column per line; personal contact columns removed and emails masked. [Full sample CSV](https://shop.opendata.best/samples/daft-listings.csv)

| Column | Row 1 | Row 2 | Row 3 |
|---|---|---|---|
| `rowType` | listing | listing | listing |
| `id` | 4549771 | 5705487 | 6259797 |
| `url` | https://www.daft.ie/for-rent/niche-living-dun-laoghaire-eblana-avenue-dun-laogh… | https://www.daft.ie/for-rent/niche-living-rathmines-ardee-road-rathmines-co-dub… | https://www.daft.ie/for-rent/niche-living-ballsbridge-98-merrion-road-dublin-4/… |
| `source` | daft | daft | daft |
| `sourceLayer` | api | api | api |
| `sourceSearchUrl` | https://www.daft.ie/property-for-rent/dublin-city | https://www.daft.ie/property-for-rent/dublin-city | https://www.daft.ie/property-for-rent/dublin-city |
| `channel` | RENT | RENT | RENT |
| `category` | Rent | Rent | Rent |
| `title` | Niche Living Dun Laoghaire, Eblana Avenue, Dun Laoghaire, Co. Dublin | Niche Living Rathmines, Ardee Road, Rathmines, Co. Dublin | Niche Living Ballsbridge, 98 Merrion Road, Dublin 4 |
| `seoTitle` | Niche Living Dun Laoghaire, Eblana Avenue, Dun Laoghaire, Co. Dublin | Niche Living Rathmines, Ardee Road, Rathmines, Co. Dublin | Niche Living Ballsbridge, 98 Merrion Road, Dublin 4 |
| `displayAddress` | Niche Living Dun Laoghaire, Eblana Avenue, Dun Laoghaire, Co. Dublin | Niche Living Rathmines, Ardee Road, Rathmines, Co. Dublin | Niche Living Ballsbridge, 98 Merrion Road, Dublin 4 |
| `sections` | ["Property","Private Rental Sector","Apartments"] | ["Property","Private Rental Sector","Apartments"] | ["Property","Private Rental Sector","Apartments"] |
| `sectionsCount` | 3 | 3 | 3 |
| `saleType` | ["To Let"] | ["To Let"] | ["To Let"] |
| `saleTypeCount` | 1 | 1 | 1 |
| `price` | From €1,995 per month | From €2,150 per month | From €2,150 per month |
| `abbreviatedPrice` | €2,000 | €2,150 | €2,150 |
| `priceAmount` | 1995 | 2150 | 2150 |
| `numBedrooms` | 1 bed | 1 bed | 1 bed |
| `numBathrooms` |  |  |  |
| `bedrooms` | 1 | 1 | 1 |
| `bathrooms` |  |  |  |
| `propertyType` | Apartments | Apartments | Apartments |
| `daftShortcode` | 914660532 | 919485611 | 922784678 |
| `publishDate` | 2026-11-24 | 2026-11-24 | 2026-11-24 |
| `featuredLevel` | FEATURED | FEATURED | FEATURED |
| `featuredLevelFull` | FEATURED_PLUS | FEATURED_PLUS | FEATURED_PLUS |
| `state` | PUBLISHED | PUBLISHED | PUBLISHED |
| `premierPartner` | false | false | false |
| `betterBest` | false | false | false |
| `berRating` | A3 | A3 | A3 |
| `ber` | {"rating":"A3"} | {"rating":"A3"} | {"rating":"A3"} |
| `sticker` |  |  |  |
| `label` |  |  |  |
| `propertyOverview` |  |  |  |
| `floorArea` |  |  |  |
| `propertySize` |  |  |  |
| `stampDutyValue` |  |  |  |
| `pricePerSqM` |  |  |  |
| `sellingType` |  |  |  |
| `dateOfConstruction` | NA | NA | NA |
| `latitude` | 53.29360621462365 | 53.326369568282 | 53.325444087375 |
| `longitude` | -6.136121698928179 | -6.266982127977 | -6.2229174632285 |
| `point` | {"type":"Point","coordinates":[-6.136121698928179,53.29360621462365]} | {"type":"Point","coordinates":[-6.266982127977,53.326369568282]} | {"type":"Point","coordinates":[-6.2229174632285,53.325444087375]} |
| `media` | {"totalImages":20,"hasVideo":false,"hasVirtualTour":false,"hasBrochure":false,"… | {"totalImages":13,"hasVideo":false,"hasVirtualTour":false,"hasBrochure":false,"… | {"totalImages":11,"hasVideo":false,"hasVirtualTour":false,"hasBrochure":false,"… |
| `images` | ["https://media.daft.ie/eyJidWNrZXQiOiJtZWRpYW1hc3Rlci1zM2V1IiwiZWRpdHMiOnsib3Z… | ["https://media.daft.ie/eyJidWNrZXQiOiJtZWRpYW1hc3Rlci1zM2V1IiwiZWRpdHMiOnsib3Z… | ["https://media.daft.ie/eyJidWNrZXQiOiJtZWRpYW1hc3Rlci1zM2V1IiwiZWRpdHMiOnsib3Z… |
| `videoUrls` | [] | [] | [] |
| `virtualTourUrls` | [] | [] | [] |
| `imagesCount` | 20 | 13 | 11 |
| `mainImage` | https://media.daft.ie/eyJidWNrZXQiOiJtZWRpYW1hc3Rlci1zM2V1IiwiZWRpdHMiOnsib3Zlc… | https://media.daft.ie/eyJidWNrZXQiOiJtZWRpYW1hc3Rlci1zM2V1IiwiZWRpdHMiOnsib3Zlc… | https://media.daft.ie/eyJidWNrZXQiOiJtZWRpYW1hc3Rlci1zM2V1IiwiZWRpdHMiOnsib3Zlc… |
| `seller` | {"sellerId":12561,"name":"(hidden in sample)","branch":"Niche Living","phone":"… | {"sellerId":12561,"name":"(hidden in sample)","branch":"Niche Living","phone":"… | {"sellerId":12561,"name":"(hidden in sample)","branch":"Niche Living","phone":"… |
| `sellerName` | (hidden in sample) | (hidden in sample) | (hidden in sample) |
| `sellerBranch` | Niche Living | Niche Living | Niche Living |
| `sellerPhone` | (hidden in sample) | (hidden in sample) | (hidden in sample) |
| `pageBranding` | {"standardLogo":"https://media.daft.ie/eyJidWNrZXQiOiJtZWRpYW1hc3Rlci1zM2V1Iiwi… | {"standardLogo":"https://media.daft.ie/eyJidWNrZXQiOiJtZWRpYW1hc3Rlci1zM2V1Iiwi… | {"standardLogo":"https://media.daft.ie/eyJidWNrZXQiOiJtZWRpYW1hc3Rlci1zM2V1Iiwi… |
| `prs` | {"totalUnitTypes":1,"subUnits":[{"id":4549770,"price":"€1,995 per month","prope… | {"totalUnitTypes":1,"subUnits":[{"id":5705486,"price":"€2,150 per month","prope… | {"totalUnitTypes":1,"subUnits":[{"id":6259800,"price":"€2,150 per month","numBe… |
| `facilities` | [{"key":"CENTRAL_HEATING","name":"Central Heating"},{"key":"ALARM","name":"Alar… | [{"key":"ALARM","name":"Alarm"},{"key":"CABLE_TELEVISION","name":"Cable Televis… | [{"key":"ALARM","name":"Alarm"},{"key":"CABLE_TELEVISION","name":"Cable Televis… |
| `facilitiesCount` | 18 | 18 | 18 |
| `seoFriendlyPath` | /for-rent/niche-living-dun-laoghaire-eblana-avenue-dun-laoghaire-co-dublin/4549… | /for-rent/niche-living-rathmines-ardee-road-rathmines-co-dublin/5705487 | /for-rent/niche-living-ballsbridge-98-merrion-road-dublin-4/6259797 |
| `scrapedAt` | 2026-11-26T00:07:02.993977+00:00 | 2026-11-26T00:07:02.994392+00:00 | 2026-11-26T00:07:04.065358+00:00 |
| `address` | {"street":"Niche Living Dun Laoghaire, Eblana Avenue, Dun Laoghaire, Co. Dublin… | {"street":"Niche Living Rathmines, Ardee Road, Rathmines, Co. Dublin","unit":nu… | {"street":"Niche Living Ballsbridge, 98 Merrion Road, Dublin 4","unit":null,"lo… |
| `geo` | {"lat":53.29360621462365,"lng":-6.136121698928179} | {"lat":53.326369568282,"lng":-6.266982127977} | {"lat":53.325444087375,"lng":-6.2229174632285} |
| `org` | {"name":"Niche Living","id":12561} | {"name":"Niche Living","id":12561} | {"name":"Niche Living","id":12561} |
| `web` | {"website":null,"socials":[]} | {"website":null,"socials":[]} | {"website":null,"socials":[]} |
| `leadSource` | detail | detail | detail |
| `leadReveal` | visible | visible | visible |
| `leadAbsences` | {"emails":"gated","web":"not_verified (no website or socialMedia field in this … | {"emails":"gated","web":"not_verified (no website or socialMedia field in this … | {"emails":"gated","web":"not_verified (no website or socialMedia field in this … |
| `phonesCount` | 1 | 1 | 1 |
| `emailsCount` | 0 | 0 | 0 |
| `description` | Stay in a contemporary studio apartment with access to exceptional amenities, i… | Stay in a contemporary studio apartment with access to exceptional amenities, i… | Stay in a contemporary studio apartment with access to exceptional amenities, i… |
| `features` | ["1GB Broadband","All Utility Bills included ","TV provided","24/7 Gym access",… | ["1GB Broadband","All Utility Bills included ","TV provided","24/7 Gym access",… | ["1GB Broadband","All Utility Bills included ","TV provided","24/7 Gym access",… |
| `featuresCount` | 10 | 10 | 10 |
| `firstPublishDate` | 2022-12-15 | 2024-05-22 | 2025-08-14 |
| `lastUpdateDate` | 2026-11-26 | 2026-11-25 | 2026-11-25 |
| `primaryAreaId` | 1882 | 2264 | 68 |
| `isInRepublicOfIreland` | true | true | true |
| `areaName` | dun-laoghaire-dublin | rathmines-dublin | dublin-4-dublin |
| `addressDetails` | {"streetAddress":"Niche Living Dun Laoghaire, Eblana Avenue, Dun Laoghaire, Co.… | {"streetAddress":"Niche Living Rathmines, Ardee Road, Rathmines, Co. Dublin","a… | {"streetAddress":"Niche Living Ballsbridge, 98 Merrion Road, Dublin 4","address… |
| `nonFormatted` | {"price":1995,"section":"prs"} | {"price":2150,"section":"prs"} | {"price":2150,"section":"prs"} |
| `listingViews` | 378548 | 189933 | 98591 |
| `streetAddress` | Niche Living Dun Laoghaire, Eblana Avenue, Dun Laoghaire, Co. Dublin | Niche Living Rathmines, Ardee Road, Rathmines, Co. Dublin | Niche Living Ballsbridge, 98 Merrion Road, Dublin 4 |
| `addressLocality` | Dun Laoghaire | Rathmines | Dublin 4 |
| `addressRegion` | Dublin | Dublin | Dublin |
| `amenities` | {"primarySchools":[{"schoolName":"SALLYNOGGIN EDUCATE TOGETHER NATIONAL SCHOOL"… | {"primarySchools":[{"schoolName":"ST. LOUIS NATIONAL SCHOOL","numPupils":622,"d… | {"primarySchools":[{"schoolName":"SHELLYBANKS EDUCATE TOGETHER NATIONAL SCHOOL"… |
| `savedAd` | false | false | false |
| `addressCheck` | {"status":"ok","precision":"district","countryCode":"IE","distanceKm":0.04,"ref… | {"status":"ok","precision":"district","countryCode":"IE","distanceKm":0.72,"ref… | {"status":"ok","precision":"district","countryCode":"IE","reference":{"city":"D… |

Bathroom counts and Building Energy Ratings can be empty; per-listing emails stay behind Daft.ie's contact form. The sample hides names and phones.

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
Use the OpenData MCP server to collect Daft.ie Irish Listings data. Request: Irish county, city or area: Dublin City; For sale or to rent: Homes to rent. Return up to 20 rows (one row per entity) as a table with these columns: id, url, source, sourceLayer, sourceSearchUrl, channel, category, title, seoTitle, displayAddress. Tell me how many rows were delivered and what they cost before showing them.
```

**Prompt to analyse the CSV**

```text
I attached a CSV export of Daft.ie Irish Listings (86 columns, one row per entity). Filter by property type to compare apartments with apartments. Sort by price to compare rentals in the same area. Filter by bedroom count to compare homes of a similar size. Use only the values in the file and point out empty columns instead of guessing. Note: Bathroom counts and Building Energy Ratings can be empty; per-listing emails stay behind Daft.ie's contact form. The sample hides names and phones.
```

## n8n, Clay and Make

All three run `lentic_clockss/daft-property-scraper` with your Apify token; cap spending with `maxTotalChargeUsd`.

**Apify API**

```bash
curl -X POST "https://api.apify.com/v2/acts/lentic_clockss~daft-property-scraper/run-sync-get-dataset-items?maxTotalChargeUsd=1" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"location": "dublin-city", "channel": "BUY", "maxItems": 3, "scrapeDetails": true}'
```

**n8n**: Apify node ([integration docs](https://docs.apify.com/platform/integrations/n8n)) → *Run an Actor and get dataset* → Actor `lentic_clockss/daft-property-scraper` → paste the example input. Or the [n8n-nodes-opendata-actors](https://github.com/kaneliu120/n8n-nodes-opendata-actors) community node with *Max Total Charge (USD)* (`maxTotalChargeUsd`, default $1).

**Clay**: *Run Apify Actor* ([Clay × Apify](https://www.clay.com/integrations/data-provider/apify)); replace the `{{…}}` placeholder with a column reference.

```json
{
  "actorId": "lentic_clockss/daft-property-scraper",
  "input": {
    "location": "dublin-city",
    "channel": "BUY",
    "maxItems": 3,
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
- Apify: $0.0025 per delivered row (Free plan) plus a $0.005 start event per GB of memory.
- MCP gateway: $0.005 per delivered row (prepaid OpenData balance).
- x402: $0.003 per delivered row in USDC on Base.

### How much does it cost to scrape Daft.ie?

The Actor uses pay-per-event pricing. The start event costs **$0.005 per GB of Actor memory, with a minimum of one event**. At the default **256 MB**, the start charge is **$0.005** (the one-event minimum). Platform usage is included in these prices.

| Apify plan | Price per row | Price per 1,000 rows |
| --- | --- | --- |
| Free | $0.0025 | $2.50 |
| Starter | $0.00225 | $2.25 |
| Scale | $0.002 | $2.00 |
| Business | $0.00175 | $1.75 |
| Platinum | $0.00175 | $1.75 |
| Diamond | $0.00175 | $1.75 |

- `maxItems` applies to each URL or location. The normal default is 70; larger requests are collected in parts. Development and unit rows count together.
- Free Apify plan users can make 10 runs of this Actor, with at most 200 rows per run. These are developer-set limits.
- The whole run stops at the **Maximum cost per run** you choose in run options (`maxTotalChargeUsd` in the API).
- The Apify Free plan includes **$5.00** in monthly usage credit (about **1,999 rows** at `$0.0025` per row across Free-plan runs capped at 200 rows per run).

Example: one input delivering 3 rows at 256 MB costs **3 × $0.0025 + $0.005 = $0.0125**. Empty results incur no row charge, but the start charge still applies.

### Limitations

- Coverage is the Republic of Ireland only, excluding Northern Ireland, commercial property and private off-market properties.
- Unresolved area names return no rows, and there is no Building Energy Rating filter on the form.
- You can request 1 to 100,000 rows, with 200, 1,000 and 5,000 as presets, but fewer arrive if fewer listings match.

- Supported Daft listing and search inputs only. The `/estate-agents` agency directory, the Property Price Register and CSO data are not included.
- Public anonymous pages only; no MyDaft login. No proxy setting is needed or exposed.
- Daft publishes no price history; `since` omits deletions.
- Geographic restrictions are not guaranteed in the current collection path. Results can fall outside the requested location; verify returned addresses before regional analysis.
- Copied search-URL filters are not all reproduced. Use documented input fields and inspect a small sample.
- Detail enrichment can fail for single listings, leaving a thinner row.
- Listing emails, seller websites and social links are not populated. The Actor does not submit contact forms.
- Images, videos, virtual tours, facilities, features and other attribute lists are capped at 50, nearby listings at 20; count fields can indicate larger source totals. Large developments may have more units than the returned unit list.
- No field-coverage percentage, fixed completion time or complete inventory is guaranteed.

## FAQ

**What information is in the Daft.ie listings CSV?**

Each row describes a residential listing, with its price, property type and bedroom count. Bathroom counts and Building Energy Ratings appear only if disclosed and can be empty. You get street addresses, Eircodes, map positions, photos and listing links. Published seller names and phone numbers can belong to the private owner or landlord. Emails stay behind Daft.ie's contact form. The sample on this page shows the exact column names.

**How do I choose the county, city and sale or rent for a Daft.ie order?**

Enter an Irish county, city or area, for example Dublin or Cork. For sale or to rent offers Homes for sale, Homes to rent, Rooms in shared homes or New homes for sale. You can also set Lowest price in euro, Highest price in euro and Fewest bedrooms, then choose the number of rows. The form has no BER filter or other extra conditions, so filter by Building Energy Rating in Excel afterward.

**Does the Daft.ie file cover Northern Ireland, and how many rows can I order?**

No, coverage is limited to public Daft.ie residential listings in the Republic of Ireland; Northern Ireland and commercial property are not offered. You can ask for any whole number of rows from 1 to 100,000, with 200, 1,000 and 5,000 offered as presets. If fewer listings match your county and search than you asked for, the file holds only the matching ones. Private off-market inventory is not included.

**Can I get a list of Dublin rental apartments from Daft.ie?**

Yes. Enter Dublin City, choose Homes to rent and set the number of rows. Rentals of every home type come back, so filter by property type to keep apartments. Compare prices and bedroom counts, with bathroom counts only if disclosed, which can be empty. Open listing links to review homes that fit. Order a Cork for-sale list the same way.

**How long does a Daft.ie listings order take to arrive?**

Daft.ie listings are collected after you pay, so the file shows the listings as they stand at collection time. Most orders arrive within 24–48 hours of payment and all within 72 hours; you download the CSV from your order page. If your county or city has fewer matching listings than the rows you paid for, the amount for the missing rows goes back to your account balance automatically.

**Is it legal to scrape Daft.ie?**

Public visibility is not blanket permission to reuse data. You are responsible for checking the site's terms and applicable data-protection law. Personal data needs a lawful basis; collect only what you need and handle it appropriately.

**Why did my run end as ABORTED?**

Read the status message. The automatic-resume message means the same run is waiting for results. A manual abort or another error is different; inspect the run log and summary before retrying.

**How many results can I get?**

maxItems accepts 1–2,000 rows per input, subject to availability and the total spending limit. Free-plan runs stop at 200 rows. A limit is a maximum, not a guarantee that enough listings exist.

**Why are some fields empty?**

Not every listing publishes a price, BER, phone or postal code; search-only rows have fewer details. Listing emails are currently empty, and web.website and web.socials are not populated. Check leadAbsences for available explanations.

**Why do `leadAbsences` reasons look different from earlier runs?**

From 13 November 2026 each reason is an English code: gated (behind the contact form), not_on_list_page (on the detail page; use scrapeDetails=true ) or not_verified . Earlier runs returned Chinese text. web is no longer reported as absent, because a seller record without website fields does not prove the seller has none.

**Can I collect sale and rent in one run?**

Yes. Supply sale and rental search URLs in startUrls . A location-based search uses one channel value per run.

**How do I collect only new or changed listings?**

Schedule runs with since , passing each RUN_SUMMARY.nextWatermark to the next. Run often; the feed holds about 200 listings.

## Related real estate sources

- [99.co Singapore Property Listings | Prices, Area & Type](ninetynine-co-sg.md)
- [Apartments.com Rentals | US & Canada Apartments & Houses](apartments-com.md)
- [Bayut Listings | UAE, Saudi Arabia, Egypt & Gulf Property](bayut-com.md)
- [Booli Sweden Homes | List Prices, Sold Prices & Agencies](booli-se.md)
- [Craigslist Housing | City Site Rentals & For-Sale Posts](craigslist-com.md)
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
- [Zumper US Rental Listings | Rent Ranges, Beds & Phones](zumper-com.md)

_Generated 2026-11-30 from the live shop catalog, the Actor schemas and README, and the channel configs. Every link returned HTTP 200 when generated._
