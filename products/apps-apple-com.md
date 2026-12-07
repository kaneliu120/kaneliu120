# Apple App Store Apps | Search Rank, Ratings & Versions

**苹果 App Store 应用｜搜索排名、评分与版本**

Apps & developers / 应用与开发者 · Source: apps.apple.com · Full web page: [https://kaneliu120.github.io/datasets/apps-apple-com/](https://kaneliu120.github.io/datasets/apps-apple-com/)

This page sells a CSV file of Apple App Store apps from one country site: the apps a keyword search returns, collected after you order.

| | |
|---|---|
| Coverage | Apple App Store apps, charts, developer pages, similar-app lists and user reviews across 174 storefronts and all Apple platforms, one row per entity. |
| Collection modes | Auto (infer from the fields you fill) (`auto`), Search apps by term (`search`), Top charts (`charts`), App details (`detail`), Today tab (`today`), Games tab (`games`), Apps tab (`apps`), Arcade (`arcade`), Developer page (`developer`), Collection (grouping) (`grouping`), Editorial collection (`editorial`), Story (`story`), Room (`room`), App reviews (`reviews`), Similar apps (`similar`) |
| Row contract | 1 row = 1 entity. Each row is one public Apple App Store app, with search position and ratings to compare competing apps. |
| Output fields | 31 documented; free sample has 89 columns, collected 2026-11-27 |
| Order size | 1–200 rows per shop order (default 200) |

## Where to get it

| Channel | Link |
|---|---|
| OpenData Shop | [Order as CSV or Excel (English product page)](https://shop.opendata.best/products/app-store-apps) |
| OpenData Shop | [中文商品页](https://shop.opendata.best/products/app-store-apps?lang=zh) |
| Free sample | [Online sample preview](https://shop.opendata.best/samples/app-store-apps) |
| Free sample | [Download the sample CSV (no login)](https://shop.opendata.best/samples/app-store-apps.csv) |
| Claude | [Connect Claude to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-claude) |
| Gemini | [Connect Gemini CLI to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-gemini) |
| MCP gateway | [OpenAPI description of this source's MCP tool](https://ai.opendata.best/s/apps-apple-com/openapi.json) |
| Apify Store | [Apify Actor apple-app-store-scraper](https://apify.com/lentic_clockss/apple-app-store-scraper) |
| x402 (USDC on Base) | [OpenAPI description, pay per row without an account](https://x402.opendata.best/s/apps-apple-com/openapi.json) |
| RapidAPI | [RapidAPI listing (kaneliu10 team)](https://rapidapi.com/kaneliu10/api/apple-app-store-apps-and-reviews) |
| APIHub.io gateway | [OpenAPI 3.0 description of the APIHub.io gateway](https://apihub.opendata.best/s/apps-apple-com/openapi.json) |
| n8n | [n8n-nodes-opendata-actors (OpenData Catalog node, source apps-apple-com)](https://www.npmjs.com/package/n8n-nodes-opendata-actors) |
| Wiki | [Encyclopedia article for this Actor / Worker](https://kaneliu120.github.io/wiki/actors/apps-apple-com/) |
| Wiki | [Directory of all public Apify Actors and Workers](https://kaneliu120.github.io/wiki/apify-actors/) |
| Hugging Face | [Sample CSV on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/samples/app-store-apps.csv) |
| Hugging Face | [Product documentation on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/products/apps-apple-com.md) |
| Web page | [https://kaneliu120.github.io/datasets/apps-apple-com/](https://kaneliu120.github.io/datasets/apps-apple-com/) |

MCP endpoint for this source: `https://ai.opendata.best/s/apps-apple-com/mcp` · all sources: `https://ai.opendata.best/mcp` (MCP clients only).

x402 pay-per-call endpoint: `https://x402.opendata.best/s/apps-apple-com/v1/search` (402 quote, USDC on Base).

## Overview

You get a file with one row per app, read from public Apple App Store search results and app pages. The rows follow the order Apple shows for your search.

You can see what each app does and who publishes it, with categories and app numbers to match it across countries. Ratings and rating counts help you compare interest. Prices and purchase options show whether an app is free or offers purchases within the app. Version details and release dates help you compare updates. App images, store links and any published developer, support and privacy links let you review the apps.

Keyword search covers 174 App Store country sites.

### What the file contains

- **Apps and developers.** You get app descriptions, categories and developer names, with identifying numbers to match apps across country sites.
- **Search position and ratings.** You can compare where apps appear in search results, their average ratings and the number of ratings.
- **Prices and purchase options.** You can see whether an app is free or paid and whether it offers purchases within the app, with prices in the local currency.
- **Versions and compatibility.** You get app versions, release dates and update notes, with supported devices and languages to compare compatibility.
- **Pictures and links.** You get app icons, screenshots and store links, plus developer, support and privacy links when Apple lists them.

### What does App Store Scraper do?

App Store Scraper collects public Apple App Store data for app research, keyword monitoring and review analysis. Search supports 174 storefronts, including `us`, `gb`, `de`, `jp` and `cn`; availability of other modes varies by storefront and platform. It does not require an Apple ID or collect private account data.

- **Discovery:** `search`, `charts` and `developer` return app rows.
- **App-specific data:** `detail`, `reviews` and `similar` use an app ID or URL.
- **Editorial discovery:** `today`, `games`, `apps`, `arcade`, `grouping`, `editorial`, `story` and `room` return available app or collection rows.
- **Additional fields:** `enrichDetails` and `enrichItunes` are both on by default. They add available fields to app rows, not separately billed rows. Reviews require their own mode.

### What data can you extract from App Store?

A row represents one app, review or collection; `recordType` identifies which. Example values below illustrate the format, not current App Store measurements.

#### App rows (`recordType: app`)

| Field | Description | Example |
| --- | --- | --- |
| `adamId` | Numeric app identifier | `422689480` |
| `bundleId` | App bundle identifier | `com.google.Gmail` |
| `title` | App title | `Gmail - Email by Google` |
| `name` | Alternative title field | `Gmail - Email by Google` |
| `developerName` | Developer display name | `Google` |
| `artistId` | Developer identifier | `284417353` |
| `sellerName` | Listed seller | `Example Company` |
| `url` | App Store link | `https://apps.apple.com/us/app/id422689480` |
| `rating` | Average app rating | `4.5` |
| `ratingCount` | Number of app ratings | `1200` |
| `price` | Listed price | `0` |
| `currency` | Price currency | `USD` |
| `isFree` | Whether the app is free to obtain | `true` |
| `hasInAppPurchases` | In-app purchases indicated | `true` |
| `version` | Listed version | `1.0` |
| `rank` | Position when a chart supplies it | `1` |
| `genreId` | Chart category identifier | `6014` |
| `chart` | Chart selection | `top-free` |
| `country` | Storefront code | `us` |
| `platform` | Requested platform | `iphone` |
| `developerWebsite` | Listed developer website | `https://example.com` |
| `supportUrl` | Listed app support link | `https://example.com/support` |
| `privacyUrl` | Listed privacy policy link | `https://example.com/privacy` |
| `web.website` | Available external website | `https://example.com` |
| `scrapedAt` | Collection timestamp | `2026-10-24T00:00:00+00:00` |

#### Review rows (`recordType: review`)

| Field | Description | Example |
| --- | --- | --- |
| `recordType` | Review row marker | `review` |
| `reviewId` | Review identifier | `example-review` |
| `adamId` | Parent app identifier | `422689480` |
| `title` | Review headline | `Useful app` |
| `reviewText` | Review body | `Helps me organize my day.` |
| `reviewerName` | Public display name | `Jane Doe` |
| `rating` | Reviewer's score, not the app average | `4` |
| `createdDate` | Review date when present | `2026-10-24` |
| `country` | Storefront code | `us` |
| `platform` | Requested platform | `iphone` |

#### Collection rows (`recordType: category`)

| Field | Description | Example |
| --- | --- | --- |
| `recordType` | Collection row marker | `category` |
| `groupingId` | Collection identifier | `25236` |
| `title` | Collection title | `Featured apps` |
| `name` | Alternative title field | `Featured apps` |
| `url` | Collection link | `https://apps.apple.com/us/iphone/grouping/25236` |
| `country` | Storefront code | `us` |
| `platform` | Requested platform | `iphone` |
| `source` | Source website | `apps.apple.com` |
| `contentDepth` | Public-page access | `guest` |
| `scrapedAt` | Collection timestamp | `2026-10-24T00:00:00+00:00` |

The scraper does not read developer phone numbers, emails, street addresses, map locations or contact persons from App Store listings. The `phones` and `emails` keys are omitted and address values stay null. `leadAbsences` gives the reason for each missing lead field, for example `not_verified (phone numbers are not read from App Store listings)`. A missing seller name or website is not marked in `quality.missingFields`, because neither the iTunes record nor the App Store page shows that field as empty. Its `leadAbsences` value says what the row read, for example `not_verified (no seller website read from the iTunes record)` or `not_on_list_page (list row has no seller website)`. Category rows are not seller records, so their lead fields read `not_queried (not a seller record: category row)`. Seller names are organizations, not verified personal contacts.

### How to scrape App Store

1. Open App Store Scraper in Apify Console.
2. Fill a target, such as `term`, and choose `country` and `platform`.
3. Set `maxResults` to `3` for your first run.
4. Click **Start** and wait for completion.
5. Open the dataset and download the rows.

Empty input runs the form's `calendar` search example with at most 3 rows. It is billed normally, including the start fee. With `mode: auto`, a target chooses the mode. Competing targets take precedence in this order: `startUrls`, `adamId`, `artistId`, `groupingId`, `term`. A supplied URL determines its page type.

#### Search
Fill `term` with one keyword or phrase. Use separate runs or search URLs for multiple keywords.

#### Charts
Choose `mode: charts`, `chart` and optionally `genreId`: Games is `6014`, Weather is `6001`. Without a genre, the Actor reads the chart landing page.

#### Detail
Fill `adamId` with the digits after `id` in an app URL to collect that app.

#### Reviews
Choose `mode: reviews` with `adamId` to collect available public reviews, not the complete review history.

#### Similar
Choose `mode: similar` with `adamId` to collect available related apps.

#### Developer
Fill `artistId` from a developer URL to collect that developer's apps.

#### Today
Choose `mode: today` for featured apps and collections.

#### Games
Choose `mode: games` for the Games landing page.

#### Apps
Choose `mode: apps` for the Apps landing page.

#### Arcade
Choose `mode: arcade` for available Arcade selections.

#### Grouping
Fill `groupingId` from a collection URL.

#### Editorial
Choose `mode: editorial` and supply the corresponding `groupingId` or URL.

#### Story
Choose `mode: story` and supply the story identifier as `groupingId`, or its URL.

#### Room
Choose `mode: room` and supply the room identifier as `groupingId`, or its URL.

### What you can do with it

- Sort by the number of ratings to compare widely rated apps.
- Filter by free or paid apps and purchases within the app to compare pricing approaches.
- Compare search positions for the same app across country sites.

### Why use this App Store scraper?

- **Pay for delivered rows.** Row fees apply to dataset rows, not attempted pages.
- **Use partial results.** Available partial results can be delivered when collection ends early. Rows already saved remain available; a forced stop before delivery can leave no rows.
- **Understand failures.** Input errors name the field and fix; run records provide failure details.
- **Keep missing data visible.** Missing optional values are omitted, empty or null, not invented.
- **Combine URLs.** Supply several App Store URLs in one run.
- **Skip proxy setup.** You do not need to set up proxies.
- **Partial results:** a run that reaches its timeout delivers the rows collected so far and gives you a cursor to continue.

## 中文说明

每条是一个公开的苹果 App Store 应用，提供搜索位置和评分，方便比较竞品。填写“搜索词”并选择“App Store 国家”，查看该国家搜索返回的应用。

你会得到一份文件，每条是一个应用，来自苹果 App Store 的公开搜索结果和应用页面，顺序与 Apple 展示的搜索结果一致。

你可以了解每个应用的用途和发行商，通过类别和应用编号对照不同国家的同一应用。评分和评分数有助于比较关注度。价格和购买选项说明应用是否免费、是否提供应用内购买。版本信息和发布日期便于比较更新情况。应用图片、商店链接，以及已公布的开发者网站、支持和隐私链接，方便你查看应用。

关键词搜索覆盖 174 个 App Store 国家站。

- **应用与开发者**：你会得到应用介绍、类别和开发者名称，以及用于对照不同国家站同一应用的编号。
- **搜索位置与评分**：你可以比较应用在搜索结果中的位置、平均评分和评分数。
- **价格与购买选项**：你可以查看应用是免费还是付费、是否提供应用内购买，以及以当地币种标示的价格。
- **版本与兼容性**：你会得到应用版本、发布日期、更新说明，以及支持的设备和语言，便于比较兼容性。
- **图片与链接**：你会得到应用图标、截图和商店链接，以及 Apple 列出时提供的开发者网站、支持和隐私链接。

**用法**

- 按评分数排序，比较获得较多评分的应用。
- 按免费或付费、是否有应用内购买来筛选，比较定价方式。
- 对照同一个应用在不同国家站的搜索位置。

**限制**

- 搜索覆盖 174 个国家站，默认为“美国”，每个订单最多返回 200 条，按 Apple 展示的顺序排列。
- 不包含热门榜单、单一开发者作品集、单个应用查询、评论数据和设备平台筛选。
- Apple 不公布下载量和收入，且不包含开发者的电话号码、邮箱和街道地址。

## Input parameters

All 19 parameters of the Apify Actor `lentic_clockss/apple-app-store-scraper` (from its input schema).

| Parameter | Title | Type | Default / allowed | What it does |
|---|---|---|---|---|
| `mode` | Mode | string | default `"auto"`; one of `auto`, `search`, `charts`, `detail`, `today`, `games`, `apps`, `arcade`, `developer`, `grouping`, `editorial`, `story`, `room`, `reviews`, `similar` | What to collect. Auto picks the mode from the fields you fill in (start URL > app id > developer id > collection id > search term). Shelf and chart modes (charts, today, games, apps, arcade) need no other field. |
| `term` | Search term | string | — | Search term, e.g. calendar. Used by search mode; filling only this field runs a search. |
| `startUrls` | Start URLs | array | — | App Store URLs for search, charts, apps, developers, reviews or collections; each URL determines its page type. Include the storefront, and include a platform for search URLs, such as https://apps.apple.com/us/iphone/search?term=notes. |
| `adamId` | App adamId | string | — | Numeric app id (the digits after id in the app link). Used by detail, reviews and similar modes. |
| `artistId` | Developer artistId | string | — | Numeric developer id (the digits after id in the developer link). Used by developer mode. |
| `groupingId` | Grouping id | string | — | Collection id for grouping, editorial, story and room modes, e.g. 25236. |
| `country` | Storefront | string | default `"us"` | Two-letter App Store storefront code, such as us, gb, jp or cn. Search supports 174 storefronts; availability of other modes varies by storefront and platform. |
| `platform` | Platform | string | default `"iphone"`; one of `iphone`, `ipad`, `mac`, `vision`, `watch`, `tv` | Choose the platform path: iphone, ipad, mac, vision, watch or tv. Available data varies by storefront and mode. |
| `chart` | Chart type | string | default `"top-free"`; one of `top-free`, `top-paid` | Collect top-free or top-paid apps in charts mode. Top-grossing charts are not supported. |
| `genreId` | Charts genre id | string | — | Chart category identifier, such as 6014 for Games or 6001 for Weather. Leave empty to collect the chart landing page. |
| `maxResults` | Max results per input | integer | default `70`; 1–200 | Maximum rows per input, from 1 to 200; the default is 70 and the form example uses 3. The run cost cap applies across inputs, and the Free Apify plan is limited to 200 rows per run and 10 runs of this Actor. |
| `cursor` | Continue from cursor | string | — | Continue a run that stopped at its time limit or was aborted gracefully: paste RUN_SUMMARY.nextCursor from that run and keep the rest of the input the same. A cursor works once and is valid for 6 hours. Usually leave empty. |
| `enrichDetails` | Add app details | boolean | default `true` | Add available app detail fields, including developer website, support and privacy links. Enabled by default; enrichLimit limits how many app rows receive additional details. |
| `enrichItunes` | Add catalog details | boolean | default `true` | Add available catalog identity and seller fields to app rows. Enabled by default; unavailable values remain absent. |
| `enrichLimit` | Additional-detail limit | integer | default `0`; 0–50 | Maximum app rows considered for additional details, from 0 to 50 and no more than maxResults. A value of 0 uses the smaller of maxResults and 8. |
| `language` | Language (?l=) | string | — | Optional page-language code for supported App Store pages. This does not translate your search term or guarantee the language of returned text. |
| `proxyCountry` | Connection country | string | default `"US"` | Leave at US. Use country to select the App Store storefront; you do not need to set up proxies. |
| `fields` | Output field selection (not available) | array | — | Leave empty. This Actor version does not apply output field selection; the selected mode determines the returned fields. |
| `workerBaseUrl` | Developer testing | string | — | Leave empty. Used only by the developer for testing. |

### Example input

**Example input**

```json
{
  "mode": "auto",
  "term": "calendar",
  "maxResults": 3
}
```

**Example input**

```json
{
  "mode": "search",
  "term": "photo editor",
  "country": "us",
  "maxResults": 3
}
```

**Example input**

```json
{
  "mode": "charts",
  "genreId": "6014",
  "chart": "top-free",
  "maxResults": 3
}
```

## Output fields

| Field | Type | Title | Description |
|---|---|---|---|
| `adamId` | string \| null | adamId | Apple numeric app id. |
| `bundleId` | string \| null | bundleId | iOS/macOS bundle identifier. |
| `title` | string \| null | Title |  |
| `name` | string \| null | Name |  |
| `developerName` | string \| null | Developer |  |
| `url` | string \| null | URL |  |
| `rating` | number \| string \| null | Rating |  |
| `isFree` | boolean \| null | Free |  |
| `hasInAppPurchases` | boolean \| null | IAP |  |
| `recordType` | string \| null | Type | app \| review \| category |
| `reviewId` | string \| null | reviewId |  |
| `reviewText` | string \| null | Review text |  |
| `reviewerName` | string \| null | Reviewer |  |
| `country` | string \| null | Storefront |  |
| `platform` | string \| null | Platform |  |
| `genreId` | string \| null | Genre id |  |
| `chart` | string \| null | Chart |  |
| `source` | string \| null | Source |  |
| `scrapedAt` | string \| null | Scraped at |  |
| `sellerName` | string \| null | Seller name |  |
| `sellerUrl` | string \| null | Seller URL |  |
| `phones` | array \| null | Phones | Omitted for this Actor; developer phones are not read from App Store listings (leadAbsences.phones gives the reason). |
| `emails` | array \| null | Emails | Omitted for this Actor; developer emails are not read from App Store listings (leadAbsences.emails gives the reason). |
| `address` | object \| null | Address | Street addresses are not supplied by this Actor; address values remain null. |
| `geo` | object \| null | Geo |  |
| `person` | object \| null | Person |  |
| `org` | object \| null | Organization |  |
| `web` | object \| null | Web |  |
| `leadSource` | string \| null | Lead source |  |
| `leadReveal` | string \| null | Lead reveal |  |
| `leadAbsences` | object \| null | Lead absences |  |

## Sample preview

All 3 rows of the free sample, one column per line; personal contact columns removed and emails masked. [Full sample CSV](https://shop.opendata.best/samples/app-store-apps.csv)

| Column | Row 1 | Row 2 | Row 3 |
|---|---|---|---|
| `adamId` | 1069513131 | 295646461 | 300048137 |
| `bundleId` | com.apple.weather | com.weather.TWC | com.yourcompany.TestWithCustomTabs |
| `title` | Weather | The Weather Channel - Radar | AccuWeather: Weather Forecast |
| `name` | Weather | The Weather Channel - Radar | AccuWeather: Weather Forecast |
| `subtitle` | Weather | Live Radar: Snow, Storm Alerts | Local radar & storm tracker |
| `rating` | 4.8169 | 4.76321 | 4.58779 |
| `ageRating` | 4+ | 9+ | 4+ |
| `icon` | https://is1-ssl.mzstatic.com/image/thumb/Purple211/v4/66/d6/cf/66d6cf2c-91a7-6c… | https://is1-ssl.mzstatic.com/image/thumb/Purple211/v4/61/b4/fd/61b4fd39-ba81-a2… | https://is1-ssl.mzstatic.com/image/thumb/Purple221/v4/94/d8/fa/94d8fac2-e35c-54… |
| `isFree` | true | true | true |
| `hasInAppPurchases` | false | true | true |
| `hasExternalPurchases` | false | false | false |
| `isPreorder` | false | false | false |
| `offerType` | app | app | app |
| `url` | https://apps.apple.com/us/app/weather/id1069513131 | https://apps.apple.com/us/app/the-weather-channel-radar/id295646461 | https://apps.apple.com/us/app/accuweather-weather-forecast/id300048137 |
| `platform` | iphone | iphone | iphone |
| `country` | us | us | us |
| `recordType` | app | app | app |
| `source` | itunes.apple.com | itunes.apple.com | itunes.apple.com |
| `contentDepth` | guest | guest | guest |
| `scrapedAt` | 2026-11-27T01:14:04.698989+00:00 | 2026-11-27T01:14:04.698989+00:00 | 2026-11-27T01:14:04.698989+00:00 |
| `developerName` | Apple | The Weather Channel Interactive | AccuWeather International, Inc. |
| `artistName` | Apple | The Weather Channel Interactive | AccuWeather International, Inc. |
| `artistId` | 284417353 | 295646464 | 300048140 |
| `artistViewUrl` | https://apps.apple.com/us/developer/apple/id284417353?mt=12 | https://apps.apple.com/us/developer/the-weather-channel-interactive/id295646464 | https://apps.apple.com/us/developer/accuweather-international-inc/id300048140 |
| `ratingAverage` | 4.8 | 4.8 | 4.6 |
| `ratingCount` | 1881903 | 6156680 | 1496220 |
| `totalNumberOfRatings` | 1881903 | 6156680 | 1496220 |
| `ratingCurrentVersion` | 4.8169 | 4.76321 | 4.58779 |
| `ratingCountCurrentVersion` | 1881903 | 6156680 | 1496220 |
| `price` | 0 | 0 | 0 |
| `formattedPrice` | Free | Free | Free |
| `currency` | USD | USD | USD |
| `genreId` | 6001 | 6001 | 6001 |
| `genreName` | Weather | Weather | Weather |
| `genres` | ["Weather"] | ["Weather","Lifestyle"] | ["Weather","Travel"] |
| `genreIds` | ["6001"] | ["6001","6012"] | ["6001","6003"] |
| `description` | Weather keeps you informed about conditions including temperature, rain, snow, … | The Weather Channel is the World's Most Accurate Forecaster*. In addition to ou… | Download AccuWeather®, The Most Trusted Weather App. Get real-time weather aler… |
| `releaseNotes` | Bug Fixes and Feature Enhancements | The forecast is looking clearer. Our 24-Hr and 72-Hr radar now has sharper, hig… | AccuWeather keeps you safer, better informed and more prepared What's New - Pla… |
| `version` | 2.8 | 16.32.2 | 21.0.30 |
| `releaseDate` | 2016-05-10T18:21:36Z | 2008-11-09T00:02:43Z | 2008-12-22T03:25:52Z |
| `currentVersionReleaseDate` | 2026-10-19T20:47:47Z | 2026-11-24T17:01:55Z | 2026-11-16T16:25:03Z |
| `minimumOsVersion` | 10.0 | 26.0 | 17.0 |
| `fileSizeBytes` | 10507264 | 347385856 | 186134528 |
| `languages` | ["AR","CA","HR","CS","DA","NL","EN","FI","FR","DE","EL","HE","HI","HU","ID","IT… | ["AR","CA","HR","CS","DA","NL","EN","FI","FR","DE","EL","HE","HI","HU","ID","IT… | ["AR","AZ","BN","BS","BG","CA","HR","CS","DA","NL","EN","ET","FI","FR","DE","EL… |
| `supportedDevices` | ["iPhone5s-iPhone5s","iPadAir-iPadAir","iPadAirCellular-iPadAirCellular","iPadM… | ["iPhone5s-iPhone5s","iPadAir-iPadAir","iPadAirCellular-iPadAirCellular","iPadM… | ["iPhone5s-iPhone5s","iPadAir-iPadAir","iPadAirCellular-iPadAirCellular","iPadM… |
| `features` | ["iosUniversal"] | ["iosUniversal"] | ["iosUniversal"] |
| `isGameCenterEnabled` | false | false | false |
| `isVppDeviceBasedLicensingEnabled` | true | true | true |
| `sellerName` | Apple Inc. | The Weather Channel | AccuWeather International, Inc. |
| `kind` | software | software | software |
| `wrapperType` | software | software | software |
| `rank` | 1 | 2 | 3 |
| `identitySource` | itunes-api | itunes-api | itunes-api |
| `trackId` | 1069513131 | 295646461 | 300048137 |
| `trackName` | Weather | The Weather Channel - Radar | AccuWeather: Weather Forecast |
| `trackCensoredName` | Weather | The Weather Channel - Radar | AccuWeather: Weather Forecast |
| `trackViewUrl` | https://apps.apple.com/us/app/weather/id1069513131?uo=4 | https://apps.apple.com/us/app/the-weather-channel-radar/id295646461?uo=4 | https://apps.apple.com/us/app/accuweather-weather-forecast/id300048137?uo=4 |
| `artworkUrl512` | https://is1-ssl.mzstatic.com/image/thumb/Purple211/v4/66/d6/cf/66d6cf2c-91a7-6c… | https://is1-ssl.mzstatic.com/image/thumb/Purple211/v4/61/b4/fd/61b4fd39-ba81-a2… | https://is1-ssl.mzstatic.com/image/thumb/Purple221/v4/94/d8/fa/94d8fac2-e35c-54… |
| `artworkUrl100` | https://is1-ssl.mzstatic.com/image/thumb/Purple211/v4/66/d6/cf/66d6cf2c-91a7-6c… | https://is1-ssl.mzstatic.com/image/thumb/Purple211/v4/61/b4/fd/61b4fd39-ba81-a2… | https://is1-ssl.mzstatic.com/image/thumb/Purple221/v4/94/d8/fa/94d8fac2-e35c-54… |
| `artworkUrl60` | https://is1-ssl.mzstatic.com/image/thumb/Purple211/v4/66/d6/cf/66d6cf2c-91a7-6c… | https://is1-ssl.mzstatic.com/image/thumb/Purple211/v4/61/b4/fd/61b4fd39-ba81-a2… | https://is1-ssl.mzstatic.com/image/thumb/Purple221/v4/94/d8/fa/94d8fac2-e35c-54… |
| `screenshotUrls` | ["https://is1-ssl.mzstatic.com/image/thumb/PurpleSource221/v4/c5/0f/4e/c50f4e8c… | ["https://is1-ssl.mzstatic.com/image/thumb/PurpleSource221/v4/e5/e3/32/e5e33204… | ["https://is1-ssl.mzstatic.com/image/thumb/PurpleSource211/v4/9c/d2/56/9cd256f4… |
| `ipadScreenshotUrls` | ["https://is1-ssl.mzstatic.com/image/thumb/PurpleSource211/v4/6e/38/24/6e3824b3… | ["https://is1-ssl.mzstatic.com/image/thumb/PurpleSource211/v4/8b/a9/2e/8ba92ec2… | ["https://is1-ssl.mzstatic.com/image/thumb/PurpleSource126/v4/54/1e/26/541e264c… |
| `languageCodesISO2A` | ["AR","CA","HR","CS","DA","NL","EN","FI","FR","DE","EL","HE","HI","HU","ID","IT… | ["AR","CA","HR","CS","DA","NL","EN","FI","FR","DE","EL","HE","HI","HU","ID","IT… | ["AR","AZ","BN","BS","BG","CA","HR","CS","DA","NL","EN","ET","FI","FR","DE","EL… |
| `primaryGenreId` | 6001 | 6001 | 6001 |
| `primaryGenreName` | Weather | Weather | Weather |
| `averageUserRating` | 4.8169 | 4.76321 | 4.58779 |
| `userRatingCount` | 1881903 | 6156680 | 1496220 |
| `averageUserRatingForCurrentVersion` | 4.8169 | 4.76321 | 4.58779 |
| `userRatingCountForCurrentVersion` | 1881903 | 6156680 | 1496220 |
| `contentAdvisoryRating` | 4+ | 9+ | 4+ |
| `trackContentRating` | 4+ | 9+ | 4+ |
| `ratingCounts` | [1686229,122095.00000000001,30062.999999999996,11714,31801.999999999996] | [5149469,759215,129297,34751,83948] | [1130447,232203,63492.00000000001,22745,47332.99999999999] |
| `canonicalURL` | https://apps.apple.com/us/app/weather/id1069513131 | https://apps.apple.com/us/app/the-weather-channel-radar/id295646461 | https://apps.apple.com/us/app/accuweather-weather-forecast/id300048137 |
| `pageKind` | ShelfBasedProductPage | ShelfBasedProductPage | ShelfBasedProductPage |
| `isIncomplete` | false | false | false |
| `address` | {"street":null,"unit":null,"locality":null,"region":null,"postalCode":null,"cou… | {"street":null,"unit":null,"locality":null,"region":null,"postalCode":null,"cou… | {"street":null,"unit":null,"locality":null,"region":null,"postalCode":null,"cou… |
| `geo` | {"lat":null,"lng":null} | {"lat":null,"lng":null} | {"lat":null,"lng":null} |
| `org` | {"name":"Apple Inc.","id":"284417353"} | {"name":"The Weather Channel","id":"295646464"} | {"name":"AccuWeather International, Inc.","id":"300048140"} |
| `web` | {"website":null,"socials":[]} | {"website":"https://www.weather.com","socials":[]} | {"website":"https://www.accuweather.com","socials":[]} |
| `leadSource` | search | detail | detail |
| `leadReveal` | visible | visible | visible |
| `leadAbsences` | {"phones":"not_verified (phone numbers are not read from App Store listings)","… | {"phones":"not_verified (phone numbers are not read from App Store listings)","… | {"phones":"not_verified (phone numbers are not read from App Store listings)","… |
| `quality` | {"inferredFields":{"country":"storefront"}} | {"inferredFields":{"country":"storefront"}} | {"inferredFields":{"country":"storefront"}} |
| `developerTagline` |  | Live Radar: Snow, Storm Alerts | Local radar & storm tracker |
| `advisories` |  | ["Infrequent/Mild Cartoon or Fantasy Violence","Infrequent/Mild Horror/Fear The… |  |
| `sellerUrl` |  | https://www.weather.com | https://www.accuweather.com |
| `developerWebsite` |  | https://www.weather.com | https://www.accuweather.com |
| `supportUrl` |  | https://support.weather.com/s | https://www.accuweather.com/en/contact |
| `privacyUrl` |  | https://weather.com/en-US/twc/privacy-policy | https://www.accuweather.com/en/privacy |

Apple does not publish download counts or revenue, and developer phone numbers, emails and street addresses are not included.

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
Use the OpenData MCP server to collect Apple App Store Apps data. Request: Search words: calendar, App Store country: United Kingdom. Return up to 20 rows (one row per entity) as a table with these columns: adamId, bundleId, title, name, subtitle, rating, ageRating, icon, isFree, hasInAppPurchases. Tell me how many rows were delivered and what they cost before showing them.
```

**Prompt to analyse the CSV**

```text
I attached a CSV export of Apple App Store Apps (89 columns, one row per entity). Sort by the number of ratings to compare widely rated apps. Filter by free or paid apps and purchases within the app to compare pricing approaches. Compare search positions for the same app across country sites. Use only the values in the file and point out empty columns instead of guessing. Note: Apple does not publish download counts or revenue, and developer phone numbers, emails and street addresses are not included.
```

## n8n, Clay and Make

All three run `lentic_clockss/apple-app-store-scraper` with your Apify token; cap spending with `maxTotalChargeUsd`.

**Apify API**

```bash
curl -X POST "https://api.apify.com/v2/acts/lentic_clockss~apple-app-store-scraper/run-sync-get-dataset-items?maxTotalChargeUsd=1" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"mode": "auto", "term": "calendar", "maxResults": 3}'
```

**n8n**: Apify node ([integration docs](https://docs.apify.com/platform/integrations/n8n)) → *Run an Actor and get dataset* → Actor `lentic_clockss/apple-app-store-scraper` → paste the example input. Or the [n8n-nodes-opendata-actors](https://github.com/kaneliu120/n8n-nodes-opendata-actors) community node with *Max Total Charge (USD)* (`maxTotalChargeUsd`, default $1).

**Clay**: *Run Apify Actor* ([Clay × Apify](https://www.clay.com/integrations/data-provider/apify)); replace the `{{…}}` placeholder with a column reference.

```json
{
  "actorId": "lentic_clockss/apple-app-store-scraper",
  "input": {
    "mode": "auto",
    "term": "{{Search term}}",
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

### How much does it cost to scrape App Store?

The Actor uses pay-per-event pricing. Platform usage is included in these prices.

| Apify plan | Start event | Price per row | Price per 1,000 rows |
| --- | --- | --- | --- |
| Free | $0.005 | $0.003 | $3.00 |
| Starter | $0.005 | $0.0027 | $2.70 |
| Scale | $0.005 | $0.0024 | $2.40 |
| Business | $0.005 | $0.0021 | $2.10 |
| Platinum | $0.005 | $0.0021 | $2.10 |
| Diamond | $0.005 | $0.0021 | $2.10 |

The start charge is one event per GB of allocated memory, with a minimum of one event. At the default 512 MB, the start fee is $0.005. App, review and collection rows use the same row price.

- `maxResults` applies to each input, defaults to 70 and accepts 1–200.
- Free Apify plan runs are capped at 200 rows per run and 10 runs of this Actor. These are publisher-set limits, not free-of-charge runs.
- Set **Maximum cost per run** (`maxTotalChargeUsd` in the API) to cap the whole run, including multiple inputs.
- The Apify Free plan includes **$5.00** in monthly usage credit (about **1,666 rows** at `$0.003` per row across Free-plan runs capped at 200 rows per run).

Example: 3 delivered rows on the Free plan at 512 MB cost `3 × $0.003 + $0.005 = $0.014`.

### Limitations

- Search covers 174 country sites, defaults to United States and returns up to 200 rows per order in the order Apple shows.
- Top charts, single-developer portfolios, single-app lookups, review rows and platform filters are not included.
- Apple does not publish download counts or revenue, and developer phone numbers, emails and street addresses are not included.

- Mode, storefront and platform combinations do not all expose the same data.
- A larger limit cannot create more source results; no pagination input is exposed.
- Additional details may be incomplete, and source prices or versions may not reflect immediate changes.
- Empty results succeed only when no matching data is confirmed; other empty collections can fail.
- A plain (not graceful) abort stops the run immediately and delivers nothing.

## FAQ

**What information is in the App Store apps file?**

Each row describes an app and its developer, with categories and identifying numbers to match apps across countries. You can compare search position, ratings and rating counts. Pricing details show whether an app is free or offers purchases within the app. Version details and store links help you review it. Developer, support and privacy links appear when Apple lists them. The sample on this page shows the exact column names.

**How do I choose the keyword and country for an App Store order?**

Enter the search words, such as calendar or photo editor, and pick the App Store country, such as United States, United Kingdom or Japan; left empty, the United States is used. Each order runs one keyword search in that country's store, and the rows come back in the order the App Store shows them.

**Does the App Store file include download counts or top grossing charts?**

No. Apple does not publish download counts or revenue, so rows carry ratings, rating counts and search ranks instead. Charts are not part of this product, which covers keyword search only. Search works in 174 country sites. Developer phone numbers, emails and street addresses are not included. One order can ask for up to 200 rows.

**How can I see which apps rank for a keyword in the App Store?**

Order a search for that keyword in one country site: enter the term, for example calendar, and pick the App Store country, such as United Kingdom. The rows come back in the order the App Store shows them, with the rank column filled, so you can compare ratings, the number of ratings and app versions of the apps ahead of yours. Order the same search again later to see how the ranking moved.

**When do I get my App Store apps file after paying?**

The apps are collected after your order, from the App Store pages as they stand at that moment. Most orders arrive within 24–48 hours of payment and delivery happens within 72 hours at the latest; you download the CSV from your order page. If a search returns fewer apps than the rows you paid for, the amount for the missing rows is credited to your account balance automatically.

**Is it legal to scrape App Store?**

The Actor collects public data; you are responsible for Apple's terms and data-protection law. Personal data (e.g. reviewer names) needs a lawful basis.

**Why did my run end as ABORTED?**

Runs no longer pause as ABORTED when the timeout is too short; they end SUCCEEDED with partial results, as described above. ABORTED means the run was aborted. Use Abort gracefully to keep the rows collected so far and get a cursor.

**How many results can I get?**

Request 1–200 rows per input with maxResults ; source availability, cost cap and Free-plan limits can reduce delivery. No complete catalog or deep review history is guaranteed.

**Why are some fields empty?**

Apple may omit a value, or additional details may be unavailable. Rows leave out the phones and emails keys; missing fields are not guessed.

**Why do `leadAbsences` reasons look different from earlier runs?**

From November 2026 the reasons are English codes; earlier runs returned Chinese-language labels. stands for the English text after the label. Field Earlier label (JSON-escaped) New value phones , emails , address.street , geo , person earlier label not_verified ( ) org , web on app rows that read the iTunes record or a complete App Store page earlier label not_verified ( ) org , web on list rows earlier label not_on_list_page ( ) org , web on app rows with an incomplete App Store page earlier label not_verified (incomplete page read) org , web on review rows earlier label not_verified Every lead field on category rows Any earlier label not_queried (not a seller record: category row) Earlier rows also listed these fields as not_present in quality.missingFields ; new rows do not.

**Do I need an Apple ID?**

No. The Actor reads public data and does not log in, buy apps or access private account history. It is not affiliated with Apple.

**Can I collect top-grossing charts?**

No. The supported chart selections are top-free and top-paid .

## Related apps & developers sources

- [GitHub Repository Lists | Stars, Forks, Language & Topics](github-com.md)
- [Google Play Apps | Installs, Ratings & Developer Contacts](play-google-com.md)
- [Hugging Face Models | Tasks, Downloads & Licenses](huggingface-co.md)

_Generated 2026-11-30 from the live shop catalog, the Actor schemas and README, and the channel configs. Every link returned HTTP 200 when generated._
