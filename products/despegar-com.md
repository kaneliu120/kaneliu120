# Despegar Latin America Hotels | Prices, Scores & Reviews

**Despegar 拉美酒店｜价格、评分与评价**

Travel / 旅游出行 · Source: despegar.com.ar · Full web page: [https://kaneliu120.github.io/datasets/despegar-com/](https://kaneliu120.github.io/datasets/despegar-com/)

A spreadsheet of Despegar search results for hotels in Latin America, one row per hotel with its displayed price and review score.

| | |
|---|---|
| Coverage | Despegar hotel listings, flights, destination suggestions, activities and reviews across Latin America, one row per entity. |
| Collection modes | Auto (choose from your input) (`auto`), Destination suggestions (`suggestions`), Hotel search (`hotelsSearch`), Hotel detail (`hotelDetail`), Flight search (temporarily unavailable) (`flightsSearch`), Package landing offers (temporarily unavailable) (`packagesSeo`), Market config resources (`bffConfig`), Cars (not available) (`cars`), Transfers (not available) (`transfers`), Activities (not available) (`activities`) |
| Row contract | 1 row = 1 entity. Each row is one hotel from public Despegar search results, with displayed prices and guest scores to compare. |
| Output fields | 73 documented; free sample has 24 columns, collected 2026-11-25 |
| Order size | 1–100,000 rows per shop order (default 200) |

## Where to get it

| Channel | Link |
|---|---|
| OpenData Shop | [Order as CSV or Excel (English product page)](https://shop.opendata.best/products/despegar-travel) |
| OpenData Shop | [中文商品页](https://shop.opendata.best/products/despegar-travel?lang=zh) |
| Free sample | [Online sample preview](https://shop.opendata.best/samples/despegar-travel) |
| Free sample | [Download the sample CSV (no login)](https://shop.opendata.best/samples/despegar-travel.csv) |
| Claude | [Connect Claude to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-claude) |
| Gemini | [Connect Gemini CLI to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-gemini) |
| MCP gateway | [OpenAPI description of this source's MCP tool](https://ai.opendata.best/s/despegar-com/openapi.json) |
| Apify Store | [Apify Actor despegar-scraper](https://apify.com/lentic_clockss/despegar-scraper) |
| x402 (USDC on Base) | [OpenAPI description, pay per row without an account](https://x402.opendata.best/s/despegar-com/openapi.json) |
| RapidAPI | [RapidAPI listing (Travel and Events Data team)](https://rapidapi.com/opendata-best-travel-and-events-data/api/despegar-latin-america-hotels-and-flights-data) |
| APIHub.io gateway | [OpenAPI 3.0 description of the APIHub.io gateway](https://ah-despegar-com.opendata.best/s/despegar-com/openapi.json) |
| n8n | [n8n-nodes-opendata-actors (OpenData Catalog node, source despegar-com)](https://www.npmjs.com/package/n8n-nodes-opendata-actors) |
| Wiki | [Encyclopedia article for this Actor / Worker](https://kaneliu120.github.io/wiki/actors/despegar-com/) |
| Wiki | [Directory of all public Apify Actors and Workers](https://kaneliu120.github.io/wiki/apify-actors/) |
| Hugging Face | [Sample CSV on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/samples/despegar-travel.csv) |
| Hugging Face | [Product documentation on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/products/despegar-com.md) |
| Web page | [https://kaneliu120.github.io/datasets/despegar-com/](https://kaneliu120.github.io/datasets/despegar-com/) |

MCP endpoint for this source: `https://ai.opendata.best/s/despegar-com/mcp` · all sources: `https://ai.opendata.best/mcp` (MCP clients only).

x402 pay-per-call endpoint: `https://x402.opendata.best/s/despegar-com/v1/search` (402 quote, USDC on Base).

## Overview

You get a file with one row per hotel, read from public Despegar search results for your destination city. You can compare hotels for the dates and country site you choose.

You can see hotel names, short descriptions and listing links, with hotel numbers to match results. Prices keep the wording shown by Despegar in the country site's currency. Guest scores and review counts help you compare feedback. Check-in and check-out dates show the stay the price refers to.

The seven country sites cover Argentina, Mexico, Colombia, Brazil, Peru, Ecuador and Uruguay.

### What the file contains

- **Hotels and links.** You get hotel names, short descriptions and listing links, with hotel numbers to match results across searches.
- **Prices and stay dates.** You get the displayed price and currency, with check-in and check-out dates and the country site used.
- **Guest feedback.** You can compare guest review scores and review counts for hotels returned by your destination search.

### What does Despegar Scraper do?

Despegar Scraper collects publicly available travel information from Despegar. Choose a country site and one place, hotel or route. Available country settings cover Argentina, Mexico, Colombia, Chile, Brazil, Peru, Ecuador and Uruguay; coverage varies by mode and country.

- `suggestions`: find destination identifiers from a place name.
- `hotelsSearch`: find hotels for a destination and stay dates.
- `hotelDetail`: retrieve one hotel's details by `hotelId`.
- `flightsSearch`: **temporarily unavailable.** The run stops with `INVALID_INPUT` before collecting anything; no rows are charged. Use `hotelsSearch` or `hotelDetail`.
- `packagesSeo`: **temporarily unavailable**, the same way as `flightsSearch`.
- `bffConfig`: collect public market config resources (app resources, bottom-bar, shifu, configs, health-check, and nearby cities when a numeric destination gid is given).
- Optional hotel enrichment uses `enrichDetails`, off by default. Reviews use `maxReviews`, default `0`; each review is a separate row billed at the same rate as a hotel row.

This is an unofficial tool, not affiliated with Despegar. It does not book travel or access private accounts.

### What data can you extract from Despegar?

Rows include `mode`, `countrySite` and `capturedAt`. The tables show representative fields, not guaranteed values. Hotels and reviews have `rowType`; other rows use `type` to identify their kind.

#### Suggestions (`type: suggestion`)

| Field | Description | Example |
| --- | --- | --- |
| `gid` | Despegar destination identifier | `CIT_982` |
| `display` | Place or lodging label | `Buenos Aires, Argentina` |
| `targetType` | Kind of destination | `CITY` |
| `address` | Available parent geography; may contain identifiers | `{"country":"Argentina"}` |
| `geo` | Coordinates, when available | `{"lat":-34.60,"lng":-58.38}` |

#### Hotels (`rowType: hotel`)

| Field | Description | Example |
| --- | --- | --- |
| `hotelId` | Hotel identifier | `289843` |
| `name` | Hotel name | `Example Hotel` |
| `priceText` | Displayed price, when present | `ARS 120000` |
| `currency` | Country-site currency | `ARS` |
| `productUrl` | Hotel or offer link | `https://www.despegar.com.ar/` |
| `reviewScore` | Aggregate guest rating | `8.5` |
| `roomGroups` | Available room descriptions and rate information | `null` |

#### Flights and packages (temporarily unavailable)

Flight (`type: flight`) and package (`type: packageSeo`) rows are not produced while `flightsSearch` and `packagesSeo` are unavailable.

#### Reviews (`rowType: review`)

| Field | Description | Example |
| --- | --- | --- |
| `reviewId` | Source identifier or a derived identifier | `289843:example` |
| `reviewIdDerived` | Whether the identifier was derived | `true` |
| `rating` | Individual review score | `9` |
| `text` | Review text | `Comfortable room.` |
| `goodComment` | Positive comment, if separately supplied | `Quiet room.` |
| `badComment` | Negative comment, if separately supplied | `null` |
| `hotelResponse` | Property's reply, if present | `null` |

Reviews retain the parent `hotelId`. Contact fields can be empty; suggestions do not supply phone numbers or email addresses. `leadAbsences` explains missing contact values rather than filling them with guesses.

### How to scrape Despegar

1. Open Despegar Scraper in Apify Console.
2. Enter one target, such as `query: Argentina`, and choose `countrySite`.
3. Set `maxResults` to `3` for a first run.
4. Click **Start** and wait for completion.
5. Download the dataset or read it through the API.

Empty input `{}` starts an example using `query: Argentina`, the default country site and at most 3 rows. Normal event charges apply. With `mode: auto`, the filled target selects the mode. Conflicting targets are resolved in this order: `hotelId`, `destinationGid`, `query`, then the route. This is not a list of separate searches. A route alone selects `flightsSearch`, which is temporarily unavailable.

#### Suggestions

Fill `query` with a place name. Query text alone selects `suggestions`, not hotel search. Only matching suggestions are kept, so fewer than the requested number may exist.

#### Hotel search

Set `mode: hotelsSearch` with `query`, or fill `destinationGid`. Optionally enable `enrichDetails` and set `enrichLimit` for additional hotel information.

#### Hotel detail

Fill `hotelId`. Set `maxReviews` above zero to request reviews; hotel rows take priority and reviews use the remaining `maxResults` allowance.

#### Flight search and packages (temporarily unavailable)

`flightsSearch` and `packagesSeo` are temporarily unavailable: Despegar blocks automated access to these pages. The modes stay in the form so saved inputs still open, but a run with either mode, or with only `origin` and `destination` filled, stops at once with `INVALID_INPUT: mode=… is temporarily unavailable. Use hotelsSearch or hotelDetail instead.` No rows are charged for that error; the start fee is separate.

#### Market config resources

Set `mode: bffConfig` to read the site's public configuration endpoints (app resources, bottom-bar navigation, shifu marketing config, configs and a health check), one row per endpoint document. A numeric `destinationGid` also returns nearby cities, one per row. `countrySite` chooses the market; `query` is used as a nearby-cities geo id only when numeric.

### What you can do with it

- Compare displayed prices for hotels with the same dates and currency.
- Sort by guest score to compare well-rated hotels.
- Sort by number of reviews to find hotels with more guest feedback.

### Why use this Despegar scraper?

- **Pay for delivered rows.** Unavailable pages are not billed as result rows; the start fee still applies.
- **Keep delivered data.** A run that reaches its timeout delivers the rows collected so far and gives you a cursor to continue.
- **Inspect failures.** Status messages and saved summaries distinguish invalid input, unavailable data and collection errors.
- **Reuse inputs.** Schedule the same place or route for repeated comparisons, checking dates and currency each time.
- **No proxy setup.** You do not need to set up proxies.

## 中文说明

每条是 Despegar 公开搜索结果中的一家酒店，提供显示的价格和住客评分，方便比较。填写“目的地城市”，选择“Despegar 国家站”，还可同时设置入住和退房日期。

你会得到一份文件，每条是一家酒店，来自目的地城市的 Despegar 公开搜索结果。你可以按所选日期和国家站比较酒店。

你可以查看酒店名称、简短介绍和页面链接，通过酒店编号对照结果。价格保留 Despegar 显示的写法，以国家站的币种标示。住客评分和评价数方便你比较反馈。入住日期和退房日期说明价格对应的住宿期间。

7 个国家站覆盖阿根廷、墨西哥、哥伦比亚、巴西、秘鲁、厄瓜多尔和乌拉圭。

- **酒店与链接**：你会得到酒店名称、简短介绍和页面链接，以及用于对照不同搜索结果的酒店编号。
- **价格与住宿日期**：你会得到页面显示的价格和币种、入住与退房日期，以及所用国家站。
- **住客反馈**：你可以比较目的地搜索返回酒店的住客评分和评价数。

**用法**

- 在相同日期和币种下比较酒店显示的价格。
- 按住客评分排序，比较评价较高的酒店。
- 按评价数排序，查找住客反馈较多的酒店。

**限制**

- 请填城市名，不要填酒店名或地区；国家站默认为“阿根廷”，不提供智利站。
- 两个日期要么都填，要么都不填；留空时从下单后第 21 天开始住宿，共 7 晚。
- 不包含机票、度假套餐、旅行社专属后台、分期信贷审批、预订和个人邮箱。
- 你可以订购 1 至 100,000 条，但搜索可能返回较少的匹配酒店。

## Input parameters

All 23 parameters of the Apify Actor `lentic_clockss/despegar-scraper` (from its input schema).

| Parameter | Title | Type | Default / allowed | What it does |
|---|---|---|---|---|
| `mode` | Mode | string | default `"auto"`; one of `auto`, `suggestions`, `hotelsSearch`, `hotelDetail`, `flightsSearch`, `packagesSeo`, `bffConfig`, `cars`, `transfers`, `activities` | Leave on Auto to choose from the target fields you fill. Select hotelsSearch for a place-name hotel search. flightsSearch and packagesSeo are temporarily unavailable and stop with INVALID_INPUT without charging rows; cars, transfers and activities are not available. |
| `query` | Place name | string | — | Enter a city or place name, such as Buenos Aires. With mode auto this returns destination suggestions; choose hotelsSearch to request hotels instead. |
| `hotelId` | Hotel ID | string | — | Enter a Despegar hotel identifier to select hotelDetail automatically. Optional reviews count toward maxResults. |
| `destinationGid` | Destination GID | string | — | Enter a Despegar destination identifier, such as CIT_982, to select hotelsSearch without a place-name lookup. |
| `origin` | Origin | string | — | Departure airport code or origin city slug for flights and packages, which are temporarily unavailable. A route alone selects flightsSearch and stops with INVALID_INPUT. |
| `destination` | Destination | string | — | Arrival airport code or destination city slug for flights and packages, which are temporarily unavailable. |
| `countrySite` | Country site | string | default `"despegar.com.ar"`; one of `despegar.com.ar`, `despegar.com.mx`, `despegar.com.co`, `despegar.com.cl`, `despegar.com.br`, `despegar.com.pe`, `despegar.com.ec`, `despegar.com.uy` | Choose the Despegar country site. Availability and fields can differ between countries and collection modes. |
| `maxResults` | Maximum rows per query, hotel or route | integer | default `70`; 1–200 | Maximum delivered rows for the supplied query, hotel or route, including optional reviews. Default 70; larger requests are collected in parts of 70, subject to your maximum run cost and the Free-plan limits of 200 rows per run and 10 runs. |
| `checkin` | Check-in | string | — | Enter the stay start in YYYY-MM-DD format, today or later. Leave empty for 21 days from today. |
| `checkout` | Check-out | string | — | Hotel check-out date, YYYY-MM-DD. Leave empty for 7 nights after check-in. |
| `departureDate` | Departure date | string | — | Flight departure date, YYYY-MM-DD. Leave empty to use the check-in date. |
| `returnDate` | Return date | string | — | Flight return date, YYYY-MM-DD. Leave empty to use the check-out date. |
| `tripType` | Trip type | string | default `"roundtrip"`; one of `roundtrip`, `oneway` | Choose a round trip or one-way flight search. |
| `adults` | Adults | integer | default `2`; 1–… | Number of adults for the search. Exact child-age and room-by-room allocation is not available. |
| `children` | Children | integer | default `0`; 0–… | Number of children requested. Child ages are not represented, so returned prices are not exact child-inclusive booking quotes. |
| `rooms` | Rooms | integer | default `1`; 1–… | Number of rooms requested. Detailed allocation of travellers between rooms is not available. |
| `currency` | Currency | string | — | Leave empty to use the selected country's currency, such as ARS for Argentina or MXN for Mexico. A different currency is rejected rather than converted. |
| `maxPages` | Maximum hotel search pages | integer | default `1`; 1–20 | Maximum hotel search pages to read, from 1 to 20. Collection can stop earlier when maxResults is reached or no more matching hotels are available. |
| `enrichDetails` | Enrich hotel details | boolean | default `false` | Add available hotel details to hotelsSearch rows. Off by default; use enrichLimit to limit the number of hotels checked. |
| `enrichLimit` | Hotels to enrich | integer | default `3`; 0–20 | Maximum hotels to check for additional details when enrichDetails is true, from 0 to 20. |
| `maxReviews` | Max reviews per hotel | integer | default `0`; 0–50 | Maximum reviews per hotel for hotelDetail or enriched hotelsSearch rows, from 0 to 50. Each review is billed as a separate row; hotel rows come first and reviews share the remaining maxResults allowance. |
| `workerBaseUrl` | Developer test setting | string | — | Leave empty. Used only by the developer for testing. |
| `cursor` | Continue from cursor | string | — | Continue a run that stopped at its time limit or was aborted gracefully: paste RUN_SUMMARY.nextCursor from that run and keep the rest of the input the same. A cursor works once and is valid for 6 hours. Usually leave empty. |

### Example input

**Example input**

```json
{
  "query": "Argentina",
  "maxResults": 3
}
```

**Example input**

```json
{
  "mode": "hotelsSearch",
  "query": "Buenos Aires",
  "maxResults": 3
}
```

**Example input**

```json
{
  "hotelId": "289843",
  "maxReviews": 2,
  "maxResults": 3
}
```

## Output fields

| Field | Type | Title | Description |
|---|---|---|---|
| `source` | string \| null |  |  |
| `type` | string \| null |  |  |
| `mode` | string \| null |  |  |
| `countrySite` | string \| null |  |  |
| `hotelId` | string \| null |  |  |
| `gid` | string \| null |  |  |
| `name` | string \| null |  |  |
| `title` | string \| null |  |  |
| `display` | string \| null |  |  |
| `priceText` | string \| null |  |  |
| `score` | string \| null |  |  |
| `currency` | string \| null |  |  |
| `productUrl` | string \| null |  |  |
| `origin` | string \| null |  |  |
| `destination` | string \| null |  |  |
| `checkin` | string \| null |  |  |
| `checkout` | string \| null |  |  |
| `capturedAt` | string \| null |  |  |
| `rowType` | string \| null |  | Hotel and review rows use hotel and review respectively. Reviews are separate billed rows linked by hotelId. |
| `reviewId` | string \| null |  | Review identifier from the source. When absent, an identifier is derived from hotelId and review content; reviewIdDerived marks this case. |
| `reviewIdDerived` | boolean \| null |  |  |
| `reviewPosition` | integer \| null |  |  |
| `rating` | number \| string \| null |  |  |
| `reviewTitle` | string \| null |  |  |
| `text` | string \| null |  |  |
| `date` | string \| null |  |  |
| `reviewer` | string \| null |  |  |
| `language` | string \| null |  |  |
| `goodComment` | string \| null |  | Positive review text when supplied separately by the source. |
| `badComment` | string \| null |  | Negative review text when supplied separately by the source. |
| `travelType` | string \| null |  | Travel-party label, such as family, couple or business, when available. |
| `roomType` | string \| null |  | Room label associated with the review, when available. |
| `hotelResponse` | object \| null |  | The property reply to a review, when available. |
| `helpfulVotes` | integer \| string \| null |  |  |
| `verified` | boolean \| string \| null |  |  |
| `languageDetails` | object \| null |  |  |
| `reviewerCountry` | string \| null |  |  |
| `reviewerLevel` | string \| null |  |  |
| `reviewerContributions` | integer \| string \| null |  |  |
| `starRating` | string \| number \| null |  | Hotel star rating when shown with the hotel availability information. |
| `amenities` | array \| null |  |  |
| `images` | array \| null |  |  |
| `descriptions` | array \| null |  |  |
| `accommodation` | object \| null |  | Accommodation information supplied with a hotel availability result, when available. |
| `prices` | object \| null |  | Available price details, including displayed amounts, discounts, fees and taxes. |
| `priceValue` | number \| string \| null |  | Numeric total price when the source supplies one. |
| `availability` | object \| null |  | Hotel availability information, which may include rates, rooms, meal plans and cancellation terms. |
| `bookable` | boolean \| string \| null |  |  |
| `rates` | array \| null |  |  |
| `rooms` | array \| null |  | Room information available on a hotel search row. Hotel detail rows use roomGroups for grouped room options. |
| `roomGroups` | array \| null |  | Room groups on a hotel detail row, with available names, prices, availability, meal plans, cancellation terms and rates. |
| `mealPlans` | array \| null |  |  |
| `cancellation` | object \| null |  |  |
| `position` | integer \| null |  | Hotel position in the returned search results. |
| `highlight` | string \| object \| null |  |  |
| `promotions` | array \| null |  |  |
| `badges` | array \| null |  |  |
| `reviewScore` | number \| string \| null |  | Aggregate guest review rating, when available. |
| `continent` | string \| null |  | Continent label supplied with a destination suggestion. |
| `refinements` | array \| null |  | More specific suggestions, such as airports within a city, with available identifiers, labels and destination types. |
| `filterDetails` | array \| null |  | Available destination filters: city, star rating, property type, zone, point of interest, amenity or chain. |
| `days` | integer \| null |  | Package duration in days, only when explicitly stated in the offer. |
| `nights` | integer \| null |  | Package duration in nights, only when explicitly stated in the offer. |
| `phones` | array |  |  |
| `emails` | array |  |  |
| `address` | object \| null |  | Structured address; unit is the street or door number. Suggestions may contain only parent locality, region or country information. |
| `geo` | object \| null |  | Coordinates when both latitude and longitude are available. Coordinates do not establish a street address or door number. |
| `person` | object \| null |  | An individual contact, such as a host or representative, when available. Lodging businesses appear in org instead. |
| `org` | object \| null |  | Lodging or travel business identity. Suggestions use the visible label and available Despegar identifier. |
| `web` | object \| null |  | Entity-owned website and social links, when available. Platform support links are not treated as business contacts. |
| `leadSource` | string \| null |  | Where contact information or business identity was found. Lodging suggestions use entity; other suggestions use search. |
| `leadReveal` | string \| null |  | How the contact information or business identity was presented. Suggestions use visible for directly available information. |
| `leadAbsences` | object |  | Reasons for missing contact fields, distinguishing unavailable, inaccessible and unverified values. |

## Sample preview

All 3 rows of the free sample, one column per line; personal contact columns removed and emails masked. [Full sample CSV](https://shop.opendata.best/samples/despegar-travel.csv)

| Column | Row 1 | Row 2 | Row 3 |
|---|---|---|---|
| `type` | hotel | hotel | hotel |
| `rowType` | hotel | hotel | hotel |
| `mode` | hotelsSearch | hotelsSearch | hotelsSearch |
| `hotelId` | 2018928 | 363478 | 7292546 |
| `name` | Hotel El Amanecer | Ficus Sunset Suites | OutBox Inn |
| `priceText` | $ 702.786 | $ 5.993.752 | $ 448.424 |
| `score` | 7.6 | 9 |  |
| `reviewCount` | 15 | 375 |  |
| `destinationGid` | CIT_85213 | CIT_85213 | CIT_85213 |
| `checkin` | 2026-12-16 | 2026-12-16 | 2026-12-16 |
| `checkout` | 2026-12-23 | 2026-12-23 | 2026-12-23 |
| `currency` | ARS | ARS | ARS |
| `countrySite` | despegar.com.ar | despegar.com.ar | despegar.com.ar |
| `productUrl` | https://www.despegar.com.ar/accommodations/detail/2018928/2026-12-16/2026-12-23… | https://www.despegar.com.ar/accommodations/detail/363478/2026-12-16/2026-12-23/… | https://www.despegar.com.ar/accommodations/detail/7292546/2026-12-16/2026-12-23… |
| `source` | despegar_hotels_dom | despegar_hotels_dom | despegar_hotels_dom |
| `capturedAt` | 2026-11-25T16:59:55.828103+00:00 | 2026-11-25T16:59:55.828116+00:00 | 2026-11-25T16:59:55.828121+00:00 |
| `snippet` | Hotel El Amanecer | Ficus Sunset Suites | OutBox Inn |
| `address` | {"street":null,"unit":null,"locality":null,"region":null,"postalCode":null,"cou… | {"street":null,"unit":null,"locality":null,"region":null,"postalCode":null,"cou… | {"street":null,"unit":null,"locality":null,"region":null,"postalCode":null,"cou… |
| `geo` |  |  |  |
| `org` | {"name":"Hotel El Amanecer","id":"2018928"} | {"name":"Ficus Sunset Suites","id":"363478"} | {"name":"OutBox Inn","id":"7292546"} |
| `web` | {"website":null,"socials":[]} | {"website":null,"socials":[]} | {"website":null,"socials":[]} |
| `leadSource` | search | search | search |
| `leadReveal` | visible | visible | visible |
| `leadAbsences` | {"phones":"not_verified (the collected item did not return this field; the 2026… | {"phones":"not_verified (the collected item did not return this field; the 2026… | {"phones":"not_verified (the collected item did not return this field; the 2026… |

Prices use the chosen country site's currency and reflect your stay dates at collection time; personal emails are excluded.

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
Use the OpenData MCP server to collect Despegar Latin America Hotels data. Request: Destination city: Cancun; Despegar country site: Mexico; Check-in date: 2027-01-10; Check-out date: 2027-01-14. Return up to 20 rows (one row per entity) as a table with these columns: type, mode, hotelId, name, priceText, score, reviewCount, destinationGid, checkin, checkout. Tell me how many rows were delivered and what they cost before showing them.
```

**Prompt to analyse the CSV**

```text
I attached a CSV export of Despegar Latin America Hotels (24 columns, one row per entity). Compare displayed prices for hotels with the same dates and currency. Sort by guest score to compare well-rated hotels. Sort by number of reviews to find hotels with more guest feedback. Use only the values in the file and point out empty columns instead of guessing. Note: Prices use the chosen country site's currency and reflect your stay dates at collection time; personal emails are excluded.
```

## n8n, Clay and Make

All three run `lentic_clockss/despegar-scraper` with your Apify token; cap spending with `maxTotalChargeUsd`.

**Apify API**

```bash
curl -X POST "https://api.apify.com/v2/acts/lentic_clockss~despegar-scraper/run-sync-get-dataset-items?maxTotalChargeUsd=1" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"query": "Argentina", "maxResults": 3}'
```

**n8n**: Apify node ([integration docs](https://docs.apify.com/platform/integrations/n8n)) → *Run an Actor and get dataset* → Actor `lentic_clockss/despegar-scraper` → paste the example input. Or the [n8n-nodes-opendata-actors](https://github.com/kaneliu120/n8n-nodes-opendata-actors) community node with *Max Total Charge (USD)* (`maxTotalChargeUsd`, default $1).

**Clay**: *Run Apify Actor* ([Clay × Apify](https://www.clay.com/integrations/data-provider/apify)); replace the `{{…}}` placeholder with a column reference.

```json
{
  "actorId": "lentic_clockss/despegar-scraper",
  "input": {
    "query": "{{Place name}}",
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
- x402: $0.005 per delivered row in USDC on Base.

### How much does it cost to scrape Despegar?

Pricing is pay-per-event. The start event costs $0.005 per GB of allocated memory, with a minimum of one event. The default 256 MB uses one start event (the minimum). Platform usage is included in these prices.

| Apify plan | Start at 256 MB | Price per row | Price per 1,000 rows |
| --- | --- | --- | --- |
| Free | $0.005 | $0.003 | $3.00 |
| Starter | $0.005 | $0.0027 | $2.70 |
| Scale | $0.005 | $0.0024 | $2.40 |
| Business | $0.005 | $0.0021 | $2.10 |
| Platinum | $0.005 | $0.0021 | $2.10 |
| Diamond | $0.005 | $0.0021 | $2.10 |

`maxResults` applies to the single query, hotel or route supplied. Its default is 70, with larger requests collected in parts of 70, up to the schema maximum of 200. All row types share that allowance. Requested counts are ceilings, not promises of available data.

Free Apify plans are capped at 200 rows per run and 10 runs of this Actor. Set **Maximum cost per run** (`maxTotalChargeUsd` in the API) to cap the whole run's charges.

Example: 3 delivered rows on the Free plan at 256 MB cost `3 × $0.003 + $0.005 = $0.014`. If reviews replace some hotel rows within that total, the row price stays the same.

- The Apify Free plan includes **$5.00** in monthly usage credit (about **1,666 rows** at `$0.003` per row across Free-plan runs capped at 200 rows per run).

### Limitations

- Enter a city name, not a hotel name or region; Argentina is the default country site, and Chile is not offered.
- Fill both dates or neither; without dates, the stay begins 21 days after the order and lasts 7 nights.
- Flights, vacation packages, private agent portals, installment credit approvals, bookings and personal emails are excluded.
- You can request 1 to 100,000 rows, but a search can return fewer matching hotels.

- Country settings do not guarantee identical coverage. Shopping and detail pages may be unavailable even when suggestions work.
- One query, hotel or route is accepted per run; there is no target-list input.
- Suggestions can include name matches outside the intended location. Check returned geography before using a row as a local match.
- Parent geography may contain identifiers instead of readable names. Suggestions do not provide street-level contact completeness.
- Child ages and detailed room allocation are not represented. Multi-room or child pricing should not be treated as an exact booking quote.
- Review counts depend on exposed reviews and the remaining row allowance. Complete review histories are not guaranteed.
- A plain (not graceful) abort stops the run immediately and delivers nothing.

## FAQ

**What information is in the Despegar travel file?**

Each row describes a hotel, with its name, short description and listing link. You can compare the price as displayed in the chosen country site's currency, alongside guest scores and review counts. Check-in and check-out dates identify the stay the price refers to, and hotel numbers help you match results. The sample on this page shows the exact column names.

**What do I enter to order Despegar hotel data?**

Enter the destination city, for example Buenos Aires or Cancun, pick the Despegar country site and, if you like, check-in and check-out dates; fill both dates or neither. Left empty, the stay starts 21 days after the order and lasts 7 nights.

**Which countries does the Despegar data cover?**

Public Despegar hotel listings across Latin America, for example Argentina, Mexico, Colombia, Peru and Brazil. The currency follows the country portal queried. Private agent portals, installment credit approvals, bookings and personal emails are not included. An order can ask for 1 to 100,000 rows.

**Can I compare Cancún hotel prices on Despegar?**

Yes. Order Cancún hotels for your travel dates. Compare displayed prices with guest scores and review counts, and read the short hotel descriptions. The same approach works for Buenos Aires hotel rates with review counts.

**When is a Despegar travel order delivered?**

The hotel listings are read from public Despegar pages after payment, so prices are those shown for your dates at that time. Most orders arrive within 24–48 hours and every order within 72 hours of payment; download the file from the order page. If the search returns fewer hotels than the rows you paid for, the amount for the missing rows is credited to your account balance automatically.

**Is it legal to scrape Despegar?**

This Actor targets public data. You are responsible for complying with Despegar's terms and applicable data protection laws. Personal data requires a lawful basis.

**Why did my run end as ABORTED?**

Runs no longer pause as ABORTED when the timeout is too short; they end SUCCEEDED with partial results, as described above. ABORTED means the run was aborted. Use Abort gracefully to keep the rows collected so far and get a cursor.

**How many results can I get?**

Request 1–200 rows with maxResults . Actual counts depend on matching data, maxPages , optional reviews and the run's cost limit. Suggestions are not a complete destination directory.

**Why are some fields empty?**

The source may omit a price, address, rating or contact field. Different modes expose different information. Empty values are not replaced with invented data.

**Why do `leadAbsences` reasons look different from earlier runs?**

Since 13 November 2026 reasons are English codes: Rows and fields Earlier (JSON-escaped) Now Hotel and vacation-rental suggestions: every lead field except org "\u672c\u7ad9\u65e0\uff08Suggestions opened payload \uff09" not_verified (the collected item …) , naming the field Other suggestions, such as cities and airports: every lead field the same, and for org "\u672c\u7ad9\u65e0\uff08\u8be5 Suggestions item \u4e0d\u662f\u4f4f\u5bbf\u673a\u6784\u5b9e\u4f53\uff09" not_queried (not a lodging record: city suggestion) , with the suggestion type All other rows: each empty lead field "\u672a\u9a8c\u8bc1\uff08\u5f53\u524d\u91c7\u96c6 item \u672a\u8fd4\u56de\uff1b2026-09-08 \u8c03\u7814\u5bf9\u5e94\u8d2d\u7269/\u8be6\u60c5\u9762\u95f8\u95e8\u9501\uff09" not_verified (the collected item did not return this field; the 2026-09-08 recon maps it to a gated shopping or detail surface) Neither version writes a not_present entry to quality.missingFields .

**Is login required, and can it book travel?**

No Despegar login is requested. The Actor reads public information and does not submit reservations, payments or account forms.

**Why is an SEO hotel page different from search results?**

Marketing landing pages are not dated accommodation availability. Use hotelsSearch or hotelDetail for stay-specific information; package landing offers are not confirmed booking quotes.

## Related travel sources

- [Agoda Stays | Hotel Prices, Guest Ratings & Review Counts](agoda-com.md)
- [Airbnb Stays | Stay Totals, Guest Ratings & Photos](airbnb-com.md)
- [Booking.com Hotels & Lodging | Nightly Rates & Ratings](booking-com.md)
- [Expedia Hotels & Car Rentals | Rates, Ratings & Links](expedia-com.md)
- [Skyscanner Flight Offers | Fares, Airlines & Partners](skyscanner-net.md)
- [Traveloka Hotel Stays | Nightly Rates, Stars & Reviews](traveloka-com.md)
- [Travelstart Flight Offers | Fares, Airlines & Baggage Rules](travelstart-com.md)
- [Trip.com Hotels | Prices, Ratings & Review Counts](trip-com.md)
- [TripAdvisor Places | Hotels, Restaurants & Attractions](tripadvisor-com.md)

_Generated 2026-11-30 from the live shop catalog, the Actor schemas and README, and the channel configs. Every link returned HTTP 200 when generated._
