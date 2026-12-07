# Wolt Restaurants & Venues | Ratings, Price Range & Fees

**Wolt 餐厅与商家｜评分、价格区间与配送费**

Food delivery / 外卖 · Source: wolt.com · Full web page: [https://kaneliu120.github.io/datasets/wolt-com/](https://kaneliu120.github.io/datasets/wolt-com/)

Compare public Wolt restaurants and shops for your city or delivery point in a CSV file, with ratings and price bands; delivery fees can be empty.

| | |
|---|---|
| Coverage | Wolt restaurant and grocery store listings, city categories and public menu items across Wolt markets, one row per entity. |
| Collection modes | Auto (infer from the fields you fill) (`auto`), Wolt city catalog (`cities`), Category tiles of a city (`categories`), Venues in a city (discovery feed) (`discovery`), Venues in one category (`category`), Keyword search (`search`), Restaurant details by slug (`restaurant`), Retail / grocery venue by slug (`venue`), Start URLs (`startUrls`) |
| Row contract | 1 row = 1 entity. Each row is one public Wolt restaurant or shop for your Country and City as written in the Wolt web address. |
| Output fields | 39 documented; free sample has 66 columns, collected 2026-11-27 |
| Order size | 1–100,000 rows per shop order (default 200) |

## Where to get it

| Channel | Link |
|---|---|
| OpenData Shop | [Order as CSV or Excel (English product page)](https://shop.opendata.best/products/wolt-menus) |
| OpenData Shop | [中文商品页](https://shop.opendata.best/products/wolt-menus?lang=zh) |
| Free sample | [Online sample preview](https://shop.opendata.best/samples/wolt-menus) |
| Free sample | [Download the sample CSV (no login)](https://shop.opendata.best/samples/wolt-menus.csv) |
| Claude | [Connect Claude to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-claude) |
| Gemini | [Connect Gemini CLI to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-gemini) |
| MCP gateway | [OpenAPI description of this source's MCP tool](https://ai.opendata.best/s/wolt-com/openapi.json) |
| Apify Store | [Apify Actor wolt-scraper](https://apify.com/lentic_clockss/wolt-scraper) |
| x402 (USDC on Base) | [OpenAPI description, pay per row without an account](https://x402.opendata.best/s/wolt-com/openapi.json) |
| RapidAPI | [RapidAPI listing (Food Delivery Data team)](https://rapidapi.com/opendata-best-food-delivery-data/api/wolt-restaurants-stores-and-menus) |
| API.market | [API.market listing](https://api.market/store/opendata-best/wolt-restaurants) |
| APIHub.io gateway | [OpenAPI 3.0 description of the APIHub.io gateway](https://ah-wolt-com.opendata.best/s/wolt-com/openapi.json) |
| n8n | [n8n-nodes-opendata-actors (OpenData Catalog node, source wolt-com)](https://www.npmjs.com/package/n8n-nodes-opendata-actors) |
| Wiki | [Encyclopedia article for this Actor / Worker](https://kaneliu120.github.io/wiki/actors/wolt-com/) |
| Wiki | [Directory of all public Apify Actors and Workers](https://kaneliu120.github.io/wiki/apify-actors/) |
| Hugging Face | [Sample CSV on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/samples/wolt-menus.csv) |
| Hugging Face | [Product documentation on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/products/wolt-com.md) |
| Web page | [https://kaneliu120.github.io/datasets/wolt-com/](https://kaneliu120.github.io/datasets/wolt-com/) |

MCP endpoint for this source: `https://ai.opendata.best/s/wolt-com/mcp` · all sources: `https://ai.opendata.best/mcp` (MCP clients only).

API.market native MCP endpoint: `https://api.market/api/mcp/opendata-best/wolt-restaurants` (API.market key required).

x402 pay-per-call endpoint: `https://x402.opendata.best/s/wolt-com/v1/search` (402 quote, USDC on Base).

## Overview

You get a file with one row per restaurant or shop, read from public Wolt pages for your chosen city or delivery point.

You can compare venue names, descriptions and food or shop categories. Addresses and map positions help you locate venues. Ratings and rating counts show customer feedback, while price bands help you compare relative cost. Delivery estimates and page links add context. Delivery fees appear when the site shows them and can be empty; a separate marker says whether a fee is highlighted.

Coverage includes Wolt restaurants and shops across the 24 countries in the form.

### What the file contains

- **Restaurants and shops.** You can read venue names and descriptions, see food or shop categories and review images and page links.
- **Locations and delivery.** You get addresses and map positions, with delivery estimates and fees when the site shows them, though fees can be empty.
- **Ratings and price bands.** You can compare ratings, rating counts and price bands, with a separate marker showing whether a delivery fee is highlighted.

### What does Wolt Scraper do?

Wolt Scraper collects publicly accessible Wolt city, category, restaurant and store information. Use it for menu comparisons, venue research and scheduled price checks. Coverage depends on what Wolt makes available for the requested city and location; a city appearing in the catalog does not guarantee that every listing or menu is accessible.

- **City catalog and categories:** find city slugs and category names for later inputs.
- **Discovery, category and search:** collect city listings or keyword matches.
- **Restaurant and venue details:** use a slug or a Wolt page URL.
- **Menu rows:** `includeMenu` is off by default. Each added `menuItem` row costs the same as any other row and shares the input's row allowance.

This is an unofficial scraper, not an official Wolt API, and is not affiliated with or endorsed by Wolt. It does not place orders or access private accounts.

### What data can you extract from Wolt?

Fields vary by mode and source availability. Examples below illustrate the format, not a current offer or guaranteed value.

#### City rows

| Field | Description | Example |
| --- | --- | --- |
| `rowType` | City record | `city` |
| `name` | Display name | `Helsinki` |
| `slug` | City path value | `helsinki` |
| `country` | Country code | `FIN` |
| `timezone` | Source timezone | `Europe/Helsinki` |

#### Category rows

| Field | Description | Example |
| --- | --- | --- |
| `rowType` | Category record | `category` |
| `slug` | Value for `categorySlug` | `burgers` |
| `name` | Category name | `Burgers` |
| `section` | Category group when supplied | `primary` |

#### Restaurant and venue rows

These two row types share the following fields.

| Field | Description | Example |
| --- | --- | --- |
| `rowType` | Restaurant or retail venue | `restaurant`, `venue` |
| `id` | Row identifier; may use the slug | `kfc-kamppi` |
| `name` | Venue name or available label | `KFC Kamppi` |
| `url` | Wolt page link | `https://wolt.com/en/fin/helsinki/restaurant/kfc-kamppi` |
| `city` | City slug | `helsinki` |
| `rating` | Source rating, when present | `8.4` |
| `priceRange` | Source price tier | `2` |
| `deliveryPrice` | Delivery fee when supplied | `2.90` |
| `estimateMinutes` | Estimated delivery time | `25` |
| `phones` | Available public phone entries | `[{"value":"+1 555 0100"}]` |
| `emails` | Available public email entries | `[{"value":"name@example.com"}]` |
| `address` | Structured venue address | `{"locality":"Helsinki"}` |
| `geo` | Coordinates | `{"lat":60.17,"lng":24.94}` |
| `leadAbsences` | Reasons contact fields are missing | `{}` |

#### Menu-item rows

| Field | Description | Example |
| --- | --- | --- |
| `rowType` | One menu or search item | `menuItem` |
| `name` | Item name | `Example burger` |
| `price` | Normalized item price | `9.90` |
| `currency` | Currency code | `EUR` |
| `options` | Available choices | `[]` |
| `variantGroups` | Available variant groups | `[]` |
| `venueId` | Parent venue identifier | `kfc-kamppi` |
| `venueName` | Parent venue name | `KFC Kamppi` |
| `venueUrl` | Parent Wolt page | `https://wolt.com/en/fin/helsinki/restaurant/kfc-kamppi` |

Detail-menu rows also carry available parent location fields such as `venueCity`, `venueCountry` and `venueAddress`. Parent rows do not contain embedded `menuItems` or `menuCategories` arrays. Options remain attributes of their menu item rather than separate billed rows.

### How to scrape Wolt

1. Open Wolt Scraper in Apify Console.
2. Fill one target field, such as `city` or `query`. Set `country` for locations outside Finland.
3. Set `maxResults` to `3` or `5` and choose a **Maximum cost per run**.
4. Click **Start** and wait for the run to finish.
5. Open the dataset and download the rows or read them through the API.

Empty input starts a Helsinki discovery example limited to 3 rows. It is a normal billable run, not a free preview. With `mode` set to `auto`, the target priority is `startUrls`, `slug`, `query`, `categorySlug`, then `city`. City context is retained where the selected mode needs it. Explicit `cities`, `categories` and `discovery` modes are not treated as empty-input examples.

#### Cities

Choose `cities` to read the city catalog. The requested city is prioritized when present; `country` does not restrict the returned catalog to that country.

#### Categories

Choose `categories` with a city to get category names and slugs. Use a returned slug in a subsequent category input.

#### Discovery

Fill `city` to collect its discovery listings. Optional coordinates change the location used for the request.

#### Category

Fill `categorySlug` and the city context. Category availability differs by city.

#### Search

Fill `query`, plus city and country when needed. Matches can include venue cards and search-item rows, not just restaurants.

#### Restaurant

Fill `slug`. Add `includeMenu: true` for separate menu rows; leave room for the parent venue row within `maxResults`.

#### Venue

Choose `venue` explicitly for a grocery or retail slug. Menu availability depends on the venue's public catalog.

#### Start URLs

Provide Wolt city, category, restaurant or venue links in `startUrls`. Each URL counts as one input. Unrelated Wolt pages, such as account or checkout pages, are not supported targets.

### What you can do with it

- Sort by rating to compare restaurants and shops.
- Filter by food category to compare similar venues.
- Compare price bands alongside ratings and rating counts.

### Why use this Wolt scraper?

- **Row-based pricing:** each delivered entity has one row charge, including menu additions.
- **Several URLs per run:** reuse the same settings across `startUrls` inputs.
- **Reviewable inputs:** inspect `INPUT_REPORT` when the selected mode or filters differ from your expectation.
- **Linked menu data:** connect menu rows to venues using the parent fields.
- **No account setup on Wolt:** you do not need Wolt cookies or a Wolt login, and you do not need to set up proxies.
- **Keep delivered results.** A run that reaches its timeout delivers the rows collected so far and gives you a cursor to continue.

#### Run diagnostics

A failed run's `ERROR_SUMMARY` has a standard error code and the exception name
(`errorType`). Messages drop URL credentials, query strings and fragments; keep secrets
out of other fields. Leave `workerBaseUrl` empty.

## 中文说明

每条是一家对应所选“国家”和所填“城市（按 Wolt 网址写法）”的 Wolt 公开餐厅或商店。需要时可加配送点，比较商家、评分和价位档次，以及有提供的配送费。

你会得到一份文件，每条是一家餐厅或商店，来自所选城市或配送点的 Wolt 公开页面。

你可以比较商家名称、描述和餐饮或商店类别，通过地址和地图位置找到商家。评分和评分人数反映顾客反馈，价位档次方便比较相对消费水平。预计配送时间和页面链接可供参考。配送费仅在网站显示时提供，可能为空；另有标记说明配送费是否被突出显示。

覆盖表单中 24 个国家的 Wolt 餐厅和商店。

- **餐厅与商店**：你可以阅读商家名称和描述，查看餐饮或商店类别、图片和页面链接。
- **位置与配送**：你会得到地址和地图位置，以及网站显示的预计配送时间和配送费，但费用可能为空。
- **评分与价位档次**：你可以比较评分、评分人数和价位档次，并通过单独标记查看配送费是否被突出显示。

**用法**

- 按评分排序，比较餐厅和商店。
- 按餐饮类别筛选，比较同类商家。
- 结合评分和评分人数比较价位档次。

**限制**

- 覆盖“国家”中的 24 个国家；两个配送点输入框均留空时使用市中心。
- 不含单道菜品和 Wolt Market 杂货商品，表单不接受街道地址文字或菜系关键词。
- 不含配送员详情、司机 GPS 信息、店主私人联系方式、内部销售数据或订餐。
- 可要 1 至 100,000 条；可选商家和配送费取决于配送点，费用可能为空。

## Input parameters

All 26 parameters of the Apify Actor `lentic_clockss/wolt-scraper` (from its input schema).

| Parameter | Title | Type | Default / allowed | What it does |
|---|---|---|---|---|
| `mode` | Mode | string | default `"auto"`; one of `auto`, `cities`, `categories`, `discovery`, `category`, `search`, `restaurant`, `venue`, `startUrls` | Leave on Auto: the mode is picked from the fields you fill (Start URLs > venue slug > search query > category slug > city). Or choose one explicitly. |
| `startUrls` | Start URLs | array | — | Wolt city, category, restaurant or venue URLs. Each URL is one input with its own maxResults allowance; account and checkout pages are not supported. |
| `slug` | Venue slug | string | — | Restaurant or retail venue slug (e.g. kfc-kamppi, wolt-market-kamppi) |
| `query` | Search query | string | — | Keyword for search mode (alias: keyword), e.g. pizza. |
| `categorySlug` | Category slug | string | — | Root tile or cuisine: restaurants, groceries, electronics, burgers, pizza, … |
| `city` | City slug | string | — | Wolt city slug, e.g. helsinki, berlin, taldykorgan. Used by discovery, category, search and categories; empty means Helsinki. |
| `country` | Country | string | default `"FIN"` | Country code for the city, preferably three letters such as FIN, DEU or POL. Set this for locations outside Finland. |
| `maxResults` | Max results per URL or request | integer | default `70`; 1–5000 | Maximum delivered and billed rows for each Start URL; a scalar cities, categories, discovery, category, search, restaurant, or venue request counts as one input. All row types for one input share this allowance. Default 70; larger requests are collected in parts of 70. The whole run stops at your maximum total charge. Free Apify plan: 200 rows per run and 10 runs. |
| `lang` | Language | string | default `"en"` | URL language segment (e.g. en) |
| `lat` | Latitude | number | — | Optional latitude for discovery, category or search. Provide longitude as well to use a specific location. |
| `lon` | Longitude | number | — | Optional longitude for discovery, category or search. Provide latitude as well to use a specific location. |
| `includeMenu` | Include menu items | boolean | default `false` | Add menu items as separate billed rows within the input row limit. Off by default; listing menu expansion also requires enrichDetails. |
| `includeMenuOptions` | Include menu options | boolean | default `true` | Include available choices and variant groups on menu-item rows. These are attributes of the row, not separately billed rows. |
| `menuItemLimit` | Menu item limit | integer | 0–5000 | Optional additional menu-item cap. Zero adds no extra cap; maxMenuItemsPerVenue and the input row limit still apply. |
| `maxMenuItemsPerVenue` | Max menu items per venue | integer | default `25`; 0–200 | Per-parent cap for menuItem rows. All parent and child rows for one input share its maxResults allowance. |
| `autoPaginateMenu` | Auto-paginate menu | boolean | default `true` | Follow available menu pages while menu and row limits allow. Some public menus may still be incomplete. |
| `enrichDetails` | Enrich listing cards | boolean | default `false` | With includeMenu enabled, load venue details and menu rows for collected listing cards. Off by default; does not guarantee that every missing field becomes available. |
| `enrichLimit` | Enrich limit | integer | 0–500 | Maximum listing venues to enrich when menu expansion is enabled. An omitted value or zero uses a limit of 20. |
| `sortBy` | Sort listings | string | one of `rating`, `delivery-estimate`, `delivery-price`, `distance`, `name`, `name_desc` | Sort collected listings by rating, delivery time, delivery price or name. Distance uses delivery time as an approximation; descending name order is not available. |
| `openNow` | Open / delivering now | boolean | — | When true, exclude listings whose available online and delivery flags are false. Listings with neither flag remain included; false does not select closed venues. |
| `includeDynamic` | Include live venue status | boolean | default `false` | Request isOpen, isDeliveryOpen and statusObservedAt when fetching venue details. Provide both lat and lon for location-specific status. Without usable coordinates, the Actor skips the live status request and records dynamic_skipped_no_lat_lon. Status fields remain absent when unavailable. This switch does not enable listing-detail enrichment. |
| `isWoltPlus` | Wolt+ only | boolean | — | Filter by Wolt+ flag |
| `priceRange` | Price range | integer | 1–4 | 1–4 price tier filter |
| `proxyCountry` | Country hint (ISO2) | string | default `"FI"` | Optional two-letter country hint, such as FI. Leave the default unless you need a specific country setting. |
| `workerBaseUrl` | Developer test address | string | — | Leave empty. Used only by the developer for testing. |
| `cursor` | Continue from cursor | string | — | Continue a run that stopped at its time limit or was aborted gracefully: paste RUN_SUMMARY.nextCursor from that run and keep the rest of the input the same. A cursor works once and is valid for 6 hours. Usually leave empty. |

### Example input

**Example input**

```json
{
  "mode": "cities",
  "maxResults": 3
}
```

**Example input**

```json
{
  "mode": "categories",
  "country": "DEU",
  "city": "munich",
  "maxResults": 5
}
```

**Example input**

```json
{
  "city": "helsinki",
  "sortBy": "rating",
  "maxResults": 3
}
```

## Output fields

| Field | Type | Title | Description |
|---|---|---|---|
| `rowType` | string \| null |  |  |
| `recordType` | string \| null |  |  |
| `id` | string \| null |  |  |
| `name` | string \| null |  |  |
| `title` | string \| null |  |  |
| `slug` | string \| null |  |  |
| `type` | string \| null |  |  |
| `productLine` | string \| null |  |  |
| `rating` | number \| integer \| string \| null |  |  |
| `ratingVolume` | number \| integer \| null |  |  |
| `currency` | string \| null |  |  |
| `deliveryPrice` | number \| integer \| string \| null |  |  |
| `estimateMinutes` | number \| integer \| null |  |  |
| `section` | string \| null |  |  |
| `priceRange` | number \| integer \| string \| null |  |  |
| `isWoltPlus` | boolean \| null |  |  |
| `menuItemCount` | number \| integer \| null |  |  |
| `contentDepth` | string \| null |  |  |
| `source` | string \| null |  |  |
| `country` | string \| null |  |  |
| `city` | string \| null |  |  |
| `url` | string \| null |  |  |
| `enriched` | boolean \| null |  |  |
| `venueId` | string \| null |  |  |
| `venueName` | string \| null |  |  |
| `venueUrl` | string \| null |  |  |
| `venueCity` | string \| null |  |  |
| `venueCountry` | string \| null |  |  |
| `venueAddress` | object \| string \| null |  |  |
| `phones` | array |  |  |
| `emails` | array |  |  |
| `address` | object \| null |  |  |
| `geo` | object \| null |  |  |
| `person` | object \| null |  |  |
| `org` | object \| null |  |  |
| `web` | object \| null |  |  |
| `leadSource` | string \| null |  |  |
| `leadReveal` | string \| null |  |  |
| `leadAbsences` | object \| null |  |  |

## Sample preview

All 3 rows of the free sample, one column per line; personal contact columns removed and emails masked. [Full sample CSV](https://shop.opendata.best/samples/wolt-menus.csv)

| Column | Row 1 | Row 2 | Row 3 |
|---|---|---|---|
| `recordType` | venue_card | venue_card | venue_card |
| `type` | venue | restaurant | restaurant |
| `id` | 696f5dee73c77b7a010bb320 | 6a9eb36e9c5a501587194dcd | 6a353b9972120f456f0e0e1b |
| `name` | Flink Karl-Liebknecht-Straße | Indian Chief Restaurant | Top1 Pizzaria |
| `slug` | de-ber-alex | indian-chief-restaurant | top1-pizzaria |
| `shortDescription` | Groceries delivered in minutes | Authentic Indian curries, savory tandoori specialties, and fresh naan 🍛 | Neapolitan-style pizzas, flavorful pasta, juicy burgers and fresh salads |
| `shortDescriptionV2` | {"lang":"en","value":"Groceries delivered in minutes"} | {"lang":"en","value":"Authentic Indian curries, savory tandoori specialties, an… | {"lang":"en","value":"Neapolitan-style pizzas, flavorful pasta, juicy burgers a… |
| `address` | {"street":"This is a virtual venue","unit":null,"locality":"Berlin","region":nu… | {"street":"Petersburger Str. 73","unit":null,"locality":"berlin","region":null,… | {"street":"Heinrich-Heine-Straße 38","unit":null,"locality":"berlin","region":n… |
| `city` | berlin | berlin | berlin |
| `country` | DEU | DEU | DEU |
| `currency` | EUR | EUR | EUR |
| `productLine` | grocery | restaurant | restaurant |
| `tags` | ["Bio","breakfast","gifts"] | ["indian"] | ["pizza","burger","pasta"] |
| `estimateMinutes` | 40 | 50 | 40 |
| `estimateRange` | 35-45 | 45-55 | 35-45 |
| `estimateBox` | {"subtitle":"min","template":"estimate","title":"35-45"} | {"subtitle":"min","template":"estimate","title":"45-55"} | {"subtitle":"min","template":"estimate","title":"35-45"} |
| `deliveryPrice` |  |  |  |
| `deliveryPriceHighlight` | false | false | false |
| `deliveryWithinTimeRange` | false | false | false |
| `deliveryHighlight` | false | false | false |
| `rating` | 9.2 | 7.8 | 7.4 |
| `ratingVolume` | 125 | 10 | 29 |
| `priceRange` | 1 | 2 | 2 |
| `delivers` | false | true | true |
| `online` | false | true | true |
| `isWoltPlus` | false | false | false |
| `location` | [13.4154332,52.5256957] | [13.4528084,52.5196601] | [13.4119089,52.5055533] |
| `image` | https://imageproxy.wolt.com/mes-image/950ad802-d45b-4467-b37c-bfbbd35e615a/8235… | https://imageproxy.wolt.com/assets/6aa25e6e2af77c1f54bcfd68 | https://imageproxy.wolt.com/assets/6a70508e5e4a5e8ba9a1b0a1 |
| `brandImage` | https://imageproxy.wolt.com/assets/6a54b0bc984d4935b6b29550 |  |  |
| `favourite` |  |  |  |
| `showBestOfWolt` | false | false | false |
| `promotions` | [] | [] | [] |
| `promotionsForTelemetry` | [] | [] | [] |
| `venuePreviewItems` | [] | [] | [] |
| `franchise` |  |  |  |
| `badges` | [] | [] | [] |
| `badgesV2` | [] | [] | [] |
| `categories` | [] | [] | [] |
| `section` | Popular right now | Popular right now | Popular right now |
| `sectionName` | hot-this-week-venues | hot-this-week-venues | hot-this-week-venues |
| `url` | https://wolt.com/en/deu/berlin/venue/de-ber-alex | https://wolt.com/en/deu/berlin/restaurant/indian-chief-restaurant | https://wolt.com/en/deu/berlin/restaurant/top1-pizzaria |
| `lang` | en | en | en |
| `contentDepth` | guest_preview | guest_preview | guest_preview |
| `source` | wolt.com | wolt.com | wolt.com |
| `scrapedAt` | 2026-11-27T01:13:47.387202+00:00 | 2026-11-27T01:13:47.387202+00:00 | 2026-11-27T01:13:47.387202+00:00 |
| `ratingRaw` | {"rating":4,"score":9.2,"volume":125} | {"rating":3,"score":7.8,"volume":10} | {"rating":3,"score":7.4,"volume":29} |
| `geo` | {"lat":52.5256957,"lng":13.4154332} | {"lat":52.5196601,"lng":13.4528084} | {"lat":52.5055533,"lng":13.4119089} |
| `addressText` | This is a virtual venue | Petersburger Str. 73 | Heinrich-Heine-Straße 38 |
| `diagnostics` | {"certStatus":"zero_cert"} | {"certStatus":"zero_cert"} | {"certStatus":"zero_cert"} |
| `orderMinimum` | 1800 |  |  |
| `openingTimesSchedule` | [{"day":"Monday","formatted_times":"07:00–23:00"},{"day":"Tuesday","formatted_t… |  |  |
| `deliveryTimesSchedule` | [{"day":"Monday","formatted_times":"07:00–23:00"},{"day":"Tuesday","formatted_t… |  |  |
| `brandSlug` | flink |  |  |
| `brandName` | Flink |  |  |
| `description` | Groceries delivered in minutes Seller: Company: Wolt Enterprises Deutschland Gm… |  |  |
| `menuItemCount` | 0 |  |  |
| `menuCategoryCount` | 32 |  |  |
| `org` | {"name":"Flink Karl-Liebknecht-Straße","id":"696f5dee73c77b7a010bb320"} | {"name":"Indian Chief Restaurant","id":"6a9eb36e9c5a501587194dcd"} | {"name":"Top1 Pizzaria","id":"6a353b9972120f456f0e0e1b"} |
| `web` | {"website":"https://goflink.com","socials":[]} | {"website":null,"socials":[]} | {"website":null,"socials":[]} |
| `leadSource` | detail | search | search |
| `leadReveal` | visible | visible | visible |
| `leadAbsences` | {"phone":"Not on source: venue.phone is empty in the venue static API","email":… | {"phone":"not_verified (detail enrichment failed: detail_unavailable; the list … | {"phone":"not_verified (detail enrichment failed: detail_unavailable; the list … |
| `enriched` | true |  |  |
| `quality` | {"missingFields":{"phone":"not_present"},"evidence":{"phone":"venue.phone is em… |  |  |
| `addressCheck` | {"status":"ok","precision":"postal","countryCode":"DE","distanceKm":0.62,"refer… | {"status":"ok","precision":"address","countryCode":"DE","distanceKm":0.01,"refe… | {"status":"ok","precision":"address","countryCode":"DE","distanceKm":0.02,"refe… |
| `enrichmentError` |  | detail_unavailable | detail_unavailable |

Delivery fees can be empty; the fee-highlight marker is not a fee amount, and some venues have no street address.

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
Use the OpenData MCP server to collect Wolt Restaurants & Venues data. Request: Country: Germany; City as written in the Wolt web address: berlin. Return up to 20 rows (one row per entity) as a table with these columns: type, id, name, slug, shortDescription, shortDescriptionV2, address, city, country, currency. Tell me how many rows were delivered and what they cost before showing them.
```

**Prompt to analyse the CSV**

```text
I attached a CSV export of Wolt Restaurants & Venues (66 columns, one row per entity). Sort by rating to compare restaurants and shops. Filter by food category to compare similar venues. Compare price bands alongside ratings and rating counts. Use only the values in the file and point out empty columns instead of guessing. Note: Delivery fees can be empty; the fee-highlight marker is not a fee amount, and some venues have no street address.
```

## n8n, Clay and Make

All three run `lentic_clockss/wolt-scraper` with your Apify token; cap spending with `maxTotalChargeUsd`.

**Apify API**

```bash
curl -X POST "https://api.apify.com/v2/acts/lentic_clockss~wolt-scraper/run-sync-get-dataset-items?maxTotalChargeUsd=1" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"mode": "cities", "maxResults": 3}'
```

**n8n**: Apify node ([integration docs](https://docs.apify.com/platform/integrations/n8n)) → *Run an Actor and get dataset* → Actor `lentic_clockss/wolt-scraper` → paste the example input. Or the [n8n-nodes-opendata-actors](https://github.com/kaneliu120/n8n-nodes-opendata-actors) community node with *Max Total Charge (USD)* (`maxTotalChargeUsd`, default $1).

**Clay**: *Run Apify Actor* ([Clay × Apify](https://www.clay.com/integrations/data-provider/apify)); replace the `{{…}}` placeholder with a column reference.

```json
{
  "actorId": "lentic_clockss/wolt-scraper",
  "input": {
    "mode": "cities",
    "maxResults": 3,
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

### How much does it cost to scrape Wolt?

Pricing is pay-per-event: a start event costs **$0.005**, plus the price of each delivered row. Start events are billed per GB of allocated memory, with a minimum of one event. The default **1024 MB** uses one start event, so the start charge is **$0.005**. Platform usage is included in these prices.

| Apify plan | Price per row | Price per 1,000 rows |
| --- | --- | --- |
| Free | $0.003 | $3.00 |
| Starter | $0.0027 | $2.70 |
| Scale | $0.0024 | $2.40 |
| Business | $0.0021 | $2.10 |
| Platinum | $0.0021 | $2.10 |
| Diamond | $0.0021 | $2.10 |

`maxResults` applies to each URL. A scalar city, category, query or venue request is one input. The default is 70; larger requests are collected in parts of 70. Venue and menu rows share this allowance.

Free Apify plan runs are capped at 200 rows, with a limit of 10 runs of this Actor. The whole run is also limited by **Maximum cost per run** (`maxTotalChargeUsd` in the API). Set this before starting a multi-URL run.

Example: one input delivering 3 rows on the Free plan at 1024 MB costs `3 × $0.003 + $0.005 = $0.014`. Requested rows are not guaranteed: missing data, filters and row or cost limits can reduce the total.

- The Apify Free plan includes **$5.00** in monthly usage credit (about **1,666 rows** at `$0.003` per row across Free-plan runs capped at 200 rows per run).

### Limitations

- Coverage is the 24 countries in Country; leaving both delivery-point boxes empty uses the city center.
- Individual dishes and Wolt Market grocery products are excluded, and street-address text and cuisine keywords are not form inputs.
- Courier details, driver GPS information, private owner contacts, internal sales and food orders are excluded.
- You can order 1 to 100,000 rows; venue choices and delivery fees depend on the delivery point, and fees can be empty.

- Public guest information only: no orders, checkout, account data or login-only pages.
- Sorting and filters operate on collected listings, not a guaranteed complete city inventory. `distance` uses delivery time as an approximation; `name_desc` is not available.
- `openNow: true` retains listings with unknown status. Setting it to `false` does not select only closed venues.
- Search can return item rows even when optional menu expansion is off.
- `includeDynamic` requests live status when venue details are fetched; it does not enable listing-detail enrichment. Provide both `lat` and `lon` for location-specific status. Without usable coordinates, the Actor skips the live status request and records `dynamic_skipped_no_lat_lon`. Unavailable status fields remain absent, not `false`.
- Menu pages and option groups may be incomplete. Attribute lists such as `options` and `variantGroups` are capped at 50 entries.
- Public phone numbers, emails and precise delivery estimates are not guaranteed for every row.
- A plain (not graceful) abort stops the run immediately and delivers nothing.

## FAQ

**What information is in the Wolt restaurant file?**

Each row describes a restaurant or shop, with its name, address, food or shop categories and page link. You can compare ratings, price bands and delivery estimates. Fees use the stated currency and can be empty. A separate marker indicates whether a fee is highlighted, not its amount. Individual dishes are not separate rows. The sample on this page shows the exact column names.

**How do I set the city and delivery point for a Wolt order?**

Choose the country and write the city as it appears in the Wolt web address, for example berlin from wolt.com/en/deu/berlin. Add Delivery point latitude and Delivery point longitude for one delivery address; with both empty the city center is used. Each venue row carries tags, so you can filter coffee, bakery or pizza places in the file.

**Which cities does the Wolt data cover, and is Wolt Market included?**

The form covers Wolt cities across 24 countries in Country: Albania, Austria, Croatia, Cyprus, Czechia, Denmark, Estonia, Finland, Georgia, Germany, Greece, Hungary, Israel, Japan, Kazakhstan, Latvia, Lithuania, Malta, Norway, Poland, Serbia, Slovakia, Slovenia and Sweden. Which restaurants and shops appear and what the delivery fee is depends on the city or map position you give; Wolt Market grocery products are not part of this file. Courier data and private contacts of owners are not collected. Orders run from 1 to 100,000 rows.

**Can I compare Wolt delivery fees across addresses in Berlin?**

Yes. Order one file per delivery point in Berlin, giving its latitude and longitude. Compare ratings, price bands and delivery fees when the site shows them; fees can be empty. The fee-highlight marker is not a price. You can compare how the venue list changes across addresses, or compare cities such as Berlin and Helsinki.

**When does a Wolt venue file arrive after payment?**

Most Wolt orders arrive within 24–48 hours of payment and none later than 72 hours. Venues, ratings and delivery fees are read for your address after the order, so they reflect that day. If fewer venues match than the rows you paid for, the amount for the missing rows is credited to your account balance automatically, or kept with the order if you bought without an account.

**Is it legal to scrape Wolt?**

This Actor collects public data, but public access is not permission for every use. You are responsible for Wolt's terms and applicable data-protection law. Collecting or using personal data requires an appropriate lawful basis.

**Why did my run end as ABORTED?**

Runs no longer pause as ABORTED when the timeout is too short; they end SUCCEEDED with partial results, as described above. ABORTED means the run was aborted. Use Abort gracefully to keep the rows collected so far and get a cursor.

**How many results can I get?**

Request 1 to 5,000 rows per input with maxResults , subject to available data, free-plan limits and your maximum run cost.

**Why are some fields empty?**

Public listings often omit contact details, ratings or delivery information. Some fields are absent rather than null. leadAbsences can explain missing contact fields. A venue name or identifier may fall back to a slug, so verify important records against their Wolt URL.

**Why do `leadAbsences` reasons look different from earlier runs?**

Earlier label contains (JSON-escaped) New value "\u4e0d\u9002\u7528" not_queried (…) "\u641c\u7d22\u9762" not_verified (…) "\u5217\u8868\u5361" not_on_list_page (…) ; for org , not_verified (…) "\u8bbf\u5ba2\u8be6\u60c5" Not on source: … when Wolt's venue data leaves the field empty, otherwise not_verified (…) "enrichment" not_verified (…) not_verified means no value was read, not that none exists. quality.missingFields marks not_present only next to Not on source .

**Can I scrape every Wolt country?**

There is no all-country coverage guarantee. Use cities to discover catalog entries, then test a small input for the chosen city. A catalog entry alone does not establish current delivery coverage.

**Can I collect grocery and retail menus?**

Use venue with a retail slug or pass the venue URL. Enable includeMenu for menu rows. For listing inputs, enable both includeMenu and enrichDetails to request menus from listed venues.

## Related food delivery sources

- [Deliveroo Restaurants & Menus | Dishes, Prices & Markets](deliveroo-com.md)
- [DoorDash Restaurants | Ratings, Price Ranges & Delivery Fees](doordash-com.md)
- [Foodora Restaurants | Cuisines, Ratings & Delivery Fees](foodora-com.md)
- [Foodpanda Restaurants | Cuisines, Ratings & Vendor Codes](foodpanda-com.md)
- [GrabFood Restaurants & GrabMart Shops | Ratings & Fees](grab-com.md)
- [iFood Brazil Restaurants | Names, Merchant IDs & Links](ifood-com-br.md)
- [PedidosYa Restaurants | Ratings, Delivery Prices & Markets](pedidosya-com.md)
- [Rappi Stores | Ratings, Delivery Costs & Delivery Times](rappi-com.md)
- [Talabat Restaurants & Menus | Dishes, Prices & Area IDs](talabat-com.md)
- [Uber Eats Stores | Ratings, Price Levels & Delivery Times](ubereats-com.md)

_Generated 2026-11-30 from the live shop catalog, the Actor schemas and README, and the channel configs. Every link returned HTTP 200 when generated._
