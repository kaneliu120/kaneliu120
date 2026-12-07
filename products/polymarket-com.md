# Polymarket Prediction Events | Odds, Volume & Status

**Polymarket 预测事件｜赔率、交易量与状态**

Events & tickets / 演出票务 · Source: polymarket.com · Full web page: [https://kaneliu120.github.io/datasets/polymarket-com/](https://kaneliu120.github.io/datasets/polymarket-com/)

A spreadsheet of public Polymarket events and markets for your topic, with market title, start, end and creation dates, open or closed status, comment count and link, collected after you order.

| | |
|---|---|
| Coverage | Search Polymarket prediction events and markets with outcome prices, volume and liquidity, one row per entity. |
| Collection modes | Auto (infer from the fields you fill) (`auto`), Events (top events, optional tag/series/sport) (`events`), One event (by slug or ID) (`event`), Markets (`markets`), Search (query) (`search`), Tags (`tags`), Series (`series`), Sports (`sports`), Teams (`teams`), Comments (`comments`), Categories (`categories`), CLOB markets (`clob_markets`), Order book (tokenId) (`book`), Leaderboard (`leaderboard`), Positions (wallet) (`positions`), Trades (`trades`), Holders (`holders`), Resolutions (`resolutions`), Perps (`perps`), Data API status (`data_status`) |
| Markets (9) | English, Chinese, Spanish, German, French, Portuguese, Russian, Korean, Japanese |
| Row contract | 1 row = 1 entity. Each row is one public Polymarket event, with dates and odds for its first market. |
| Output fields | 47 documented; free sample has 48 columns, collected 2026-11-27 |
| Order size | 1–100,000 rows per shop order (default 200) |

## Where to get it

| Channel | Link |
|---|---|
| OpenData Shop | [Order as CSV or Excel (English product page)](https://shop.opendata.best/products/polymarket-odds) |
| OpenData Shop | [中文商品页](https://shop.opendata.best/products/polymarket-odds?lang=zh) |
| Free sample | [Online sample preview](https://shop.opendata.best/samples/polymarket-odds) |
| Free sample | [Download the sample CSV (no login)](https://shop.opendata.best/samples/polymarket-odds.csv) |
| Claude | [Connect Claude to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-claude) |
| Gemini | [Connect Gemini CLI to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-gemini) |
| MCP gateway | [OpenAPI description of this source's MCP tool](https://ai.opendata.best/s/polymarket-com/openapi.json) |
| Apify Store | [Apify Actor polymarket-scraper](https://apify.com/lentic_clockss/polymarket-scraper) |
| x402 (USDC on Base) | [OpenAPI description, pay per row without an account](https://x402.opendata.best/s/polymarket-com/openapi.json) |
| RapidAPI | [RapidAPI listing (kaneliu10 team)](https://rapidapi.com/kaneliu10/api/polymarket-events-and-markets) |
| APIHub.io gateway | [OpenAPI 3.0 description of the APIHub.io gateway](https://ah-polymarket-com.opendata.best/s/polymarket-com/openapi.json) |
| n8n | [n8n-nodes-opendata-actors (OpenData Catalog node, source polymarket-com)](https://www.npmjs.com/package/n8n-nodes-opendata-actors) |
| Wiki | [Encyclopedia article for this Actor / Worker](https://kaneliu120.github.io/wiki/actors/polymarket-com/) |
| Wiki | [Directory of all public Apify Actors and Workers](https://kaneliu120.github.io/wiki/apify-actors/) |
| Hugging Face | [Sample CSV on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/samples/polymarket-odds.csv) |
| Hugging Face | [Product documentation on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/products/polymarket-com.md) |
| Web page | [https://kaneliu120.github.io/datasets/polymarket-com/](https://kaneliu120.github.io/datasets/polymarket-com/) |

MCP endpoint for this source: `https://ai.opendata.best/s/polymarket-com/mcp` · all sources: `https://ai.opendata.best/mcp` (MCP clients only).

x402 pay-per-call endpoint: `https://x402.opendata.best/s/polymarket-com/v1/search` (402 quote, USDC on Base).

## Overview

You get a file with one row per event, read from public Polymarket event pages in your chosen category. You can review the event question, explanation and current status without a Polymarket account.

You can compare creation, start and end dates, comment counts and trading activity. The odds describe the outcomes of the first market in each event, not every market. Images and event links help you review the original pages. The file also shows how many markets an event contains.

### What the file contains

- **Event and topic.** You can read the event question and explanation, see its topic labels, and open its image and page link.
- **Dates and current status.** You can compare creation, start and end dates and see whether an event is active, closed or archived.
- **Odds and trading activity.** You get first-market outcomes and prices, total and recent trading volume, available trading funds and a count of the event's markets.
- **Discussion and public links.** You can compare comment counts and find public Polymarket website and social links.

### What does Polymarket Scraper do?

Polymarket Scraper collects public data from Polymarket for research, monitoring and exports. It is unofficial and not affiliated with Polymarket. Each row has a `recordType`; the fields depend on the selected mode.

- **Discovery:** events, event detail, markets and keyword search.
- **Catalogs:** tags, categories, series, sports, teams and CLOB markets.
- **Activity:** comments, order books, leaderboard, positions, trades and holders.
- **Additional information:** resolutions, perpetual-contract instruments and data freshness.
- **Optional output:** `flattenMarkets` emits separately billed market rows; `expandEvents` returns events from sports or series. Both default to `false`. `includeMarkets` and `enrichPriceHistory` add fields to existing rows and also default to `false`.

### What data can you extract from Polymarket?

These are selected fields, not a guarantee that every row contains every value. Examples are illustrative, not live quotes.

#### Common fields

| Field | Description | Example |
| --- | --- | --- |
| `recordType` | Row kind | `event` |
| `id` | Entity identifier | `12345` |
| `locale` | Requested language | `en` |
| `scrapedAt` | Collection timestamp | `2026-10-24T00:00:00+00:00` |
| `emails` | Organization contacts, not commenter emails | `[{"value":"name@example.com","type":"support"}]` |
| `leadAbsences` | Reasons contact fields are empty | `{"geo":{"reason":"not_on_site"}}` |

Absence reasons indicate when a contact or location field is not available on this site. `phones` is empty, address fields are null, and `geo` is null.

#### Event rows

| Field | Description | Example |
| --- | --- | --- |
| `title` | Event question | `Will the example proposal pass?` |
| `slug` | Event URL identifier | `example-proposal` |
| `url` | Event link | `https://polymarket.com/event/example-proposal` |
| `volume` | Total volume | `120000` |
| `volume24hr` | 24-hour volume | `2500` |
| `liquidity` | Available liquidity | `15000` |
| `marketCount` | Number of markets | `2` |
| `topOutcomes` | First market only: labels, prices, token IDs | `[{"label":"Yes","price":0.62,"tokenId":"123"}]` |
| `rawMarkets` | Nested market data when requested | `[]` |

#### Market rows

| Field | Description | Example |
| --- | --- | --- |
| `question` | Market question | `Will the proposal pass?` |
| `conditionId` | Market condition identifier | `0x...` |
| `clobTokenIds` | Order-book token identifiers | `["123","456"]` |
| `positionIds` | Position identifiers, not CLOB token IDs | `["789"]` |
| `bestBid` | Best displayed bid | `0.61` |
| `bestAsk` | Best displayed ask | `0.63` |
| `priceHistory` | Optional timestamp/price samples | `[{"t":1792800000,"p":0.62}]` |

#### Tag rows

| Field | Description | Example |
| --- | --- | --- |
| `slug` | Category identifier | `crypto` |
| `label` | Display label | `Crypto` |

#### Series rows

| Field | Description | Example |
| --- | --- | --- |
| `title` | Series title | `Example series` |
| `recurrence` | Published recurrence | `weekly` |

#### Sport rows

| Field | Description | Example |
| --- | --- | --- |
| `sport` | Sport code | `nba` |
| `tags` | Associated tag identifiers | `1,2` |

#### Team rows

| Field | Description | Example |
| --- | --- | --- |
| `name` | Team or competitor name | `Example Team` |
| `league` | League code | `nba` |

#### Comment rows

| Field | Description | Example |
| --- | --- | --- |
| `body` | Comment text | `Example public comment.` |
| `userName` | Public display name | `Jane Doe` |
| `xUsername` | Published X handle | `example_user` |
| `positions` | Optional position information | `[]` |

#### Catalog rows

| Field | Description | Example |
| --- | --- | --- |
| `supportedLocales` | Accepted language codes | `["en","es"]` |
| `seedTagSlugs` | Known category identifiers | `["crypto","politics"]` |

#### CLOB market rows

| Field | Description | Example |
| --- | --- | --- |
| `tokens` | Outcome-token data | `[]` |
| `minimumTickSize` | Minimum price increment | `0.01` |

#### Book rows

| Field | Description | Example |
| --- | --- | --- |
| `bids` | Up to 50 bid levels | `[{"price":"0.61","size":"10"}]` |
| `asks` | Up to 50 ask levels | `[{"price":"0.63","size":"12"}]` |
| `bidCount` | Bid levels in the source response | `72` |
| `bidsTruncated` | Whether bids were clipped | `true` |

#### Leaderboard rows

| Field | Description | Example |
| --- | --- | --- |
| `rank` | Published ranking | `1` |
| `pnl` | Profit/loss value | `125.5` |

#### Position rows

| Field | Description | Example |
| --- | --- | --- |
| `size` | Position size | `10` |
| `avgPrice` | Average entry price | `0.52` |
| `currentValue` | Current position value | `6.2` |

#### Trade rows

| Field | Description | Example |
| --- | --- | --- |
| `side` | Trade direction | `BUY` |
| `price` | Execution price | `0.62` |
| `transactionHash` | Transaction identifier | `0x...` |

#### Holder rows

| Field | Description | Example |
| --- | --- | --- |
| `proxyWallet` | Public wallet identifier | `0x...` |
| `amount` | Reported holdings | `10` |

#### Resolution rows

| Field | Description | Example |
| --- | --- | --- |
| `status` | Published resolution status | `resolved` |
| `wasDisputed` | Dispute indicator | `false` |

#### Perpetual-contract instrument rows

| Field | Description | Example |
| --- | --- | --- |
| `baseAsset` | Base asset | `BTC` |
| `quoteAsset` | Quote asset | `USD` |

#### Data-status rows

| Field | Description | Example |
| --- | --- | --- |
| `computedAt` | Published computation time | `2026-10-24T00:00:00Z` |
| `lagSeconds` | Reported data delay | `2` |

### How to scrape Polymarket

1. Open Polymarket Scraper in Apify Console.
2. Fill a target field, such as `query` with `bitcoin`.
3. Set `maxItems` to `3` and review the maximum run cost.
4. Click **Start** and wait for completion.
5. Open the dataset and download your rows.

Empty input searches the form's sample query, `bitcoin`, with at most 3 rows. Normal pricing applies. In `auto`, filling one target field selects a matching mode. Explicit modes that need no target keep their mode and row limit. A mode missing its required target can switch to a compatible mode or the example search; inspect `INPUT_REPORT`.

#### `events`

List events; optionally filter with `tagSlugs`, `seriesSlug` or `sport`.

#### `event`

Look up `eventSlug` or `eventId`; the plural fields accept multiple inputs.

#### `markets`

List markets rather than parent events.

#### `search`

Fill `query` to find matching events.

#### `tags`

List category tags; optionally enable `featuredTagsOnly`.

#### `series`

List series, optionally selecting `seriesSlug`.

#### `sports`

List sports, optionally selecting `sport`.

#### `teams`

List teams or competitors, optionally selecting `league`.

#### `comments`

Use `parentEntityId` or an event slug/ID for public comments.

#### `categories`

Get a coverage catalog followed by category rows within your limit.

#### `clob_markets`

List market trading metadata and tokens.

#### `book`

Provide an actual `tokenId` from a market row for one snapshot.

#### `leaderboard`

Read public trader rankings.

#### `positions`

Provide a public wallet in `user`.

#### `trades`

List trades; optionally filter with `user` or `conditionId`.

#### `holders`

Provide `user`, `conditionId` or `tokenId` for holders.

#### `resolutions`

Provide an event slug/ID for resolution information.

#### `perps`

List public perpetual-contract instruments.

#### `data_status`

Read one public data-freshness row.

### What you can do with it

- Sort by end date to see which events end first.
- Filter by current status to separate open and resolved events.
- Compare comment counts and trading volume across events.

### Why use this Polymarket scraper?

- **Pay per delivered row:** row charges follow dataset delivery, plus the start fee.
- **Keep delivered results:** a run that reaches its timeout delivers the rows collected so far and gives you a cursor to continue.
- **Inspect errors:** input reports and failure summaries help explain empty or failed runs.
- **Keep missing values explicit:** unavailable source values remain empty; some display fields and identifiers are derived.
- **Batch inputs:** submit multiple tags or event identifiers together.
- **No proxy configuration:** you do not need to set up proxies.

## 中文说明

每条是一个公开的 Polymarket 事件，附日期和其第一个市场的赔率。填写“Polymarket 类别”，勾选“仅已结束（已结算）的事件”可获取已结算而非开放中的事件，再选择“事件排序方式”。

你会得到一份文件，每条对应一个公开事件，内容来自所选类别的 Polymarket 公开事件页面。无需 Polymarket 账户，即可查看事件问题、说明和当前状态。

你可以比较创建、开始和结束日期、评论数量及交易活动。赔率描述每个事件中第一个市场的结果，而非所有市场。图片和事件链接便于查看原始页面。文件还会显示每个事件包含多少个市场。

- **事件与话题**：你可以阅读事件问题和说明，查看话题标签，并打开图片和页面链接。
- **日期与当前状态**：你可以比较创建、开始和结束日期，查看事件是否活跃、已结束或已归档。
- **赔率与交易活动**：你会得到第一个市场的结果和价格、总交易量和近期交易量、可用交易资金及事件的市场数量。
- **讨论与公开链接**：你可以比较评论数量，并找到公开的 Polymarket 网站和社交链接。

**用法**

- 按结束日期排序，查看哪些事件最先结束。
- 按当前状态筛选，区分开放中和已结算的事件。
- 比较各事件的评论数量和交易量。

**限制**

- 每笔订单覆盖一个类别，不支持关键词搜索、全部类别或单个事件内所有市场的逐项明细。
- 不包含个人钱包地址、私人持仓和余额，不代你下注或交易，也不提供财务建议。
- 可要 1 至 100,000 条，赔率和交易活动反映采集时情况，不含后续变化。

## Input parameters

All 35 parameters of the Apify Actor `lentic_clockss/polymarket-scraper` (from its input schema).

| Parameter | Title | Type | Default / allowed | What it does |
|---|---|---|---|---|
| `mode` | Collection mode | string | default `"auto"`; one of `auto`, `events`, `event`, `markets`, `search`, `tags`, `series`, `sports`, `teams`, `comments`, `categories`, `clob_markets`, `book`, `leaderboard`, `positions`, `trades`, `holders`, `resolutions`, `perps`, `data_status` | Auto selects a mode from the fields you fill. A chosen mode is kept when its required target is present; otherwise another compatible mode or the example search may be selected. |
| `locale` | Locale | string | default `"en"`; one of `en`, `zh`, `es`, `de`, `fr`, `pt`, `ru`, `ko`, `ja` | Language code for supported titles and links: en, zh, es, de, fr, pt, ru, ko or ja. Availability varies; this does not select a country or translate your search words. |
| `tagSlug` | Tag / category slug | string | — | Category tag for event lists, such as politics, crypto or sports. An unfamiliar tag is still tried and may produce a warning. |
| `tagSlugs` | Multiple tag slugs | array | — | Collect events for each tag. Each tag gets its own maxItems row budget. |
| `seriesSlug` | Series slug | string | — | Series identifier for event lists or series mode, such as nfl. Series-scoped events use offset pagination. |
| `sport` | Sport code | string | — | Sport code, such as nba or ufc. Filters sports mode or supplies an event category when no tag is provided. |
| `league` | Teams league | string | — | League identifier for teams mode, such as nba or nfl. An unfamiliar league is still tried and may produce a warning. |
| `eventSlug` | Event slug | string | — | Event slug for event detail, comments or resolutions. Enter the slug, not the full URL. |
| `eventSlugs` | Event slugs (batch) | array | — | Up to 50 event slugs for event detail, comments or resolutions. Each input has its own maxItems allowance. |
| `eventId` | Event ID | string | — | Polymarket event ID for event detail, comments or resolutions. |
| `eventIds` | Event IDs (batch) | array | — | Up to 50 Polymarket event IDs for event detail, comments or resolutions. Each input has its own maxItems allowance. |
| `query` | Search query | string | — | Search text for search mode, e.g. bitcoin or election. With Auto mode, filling only this field runs a search. |
| `order` | Sort order field | string | default `"volume24hr"`; one of `volume24hr`, `volume`, `liquidity`, `competitive`, `startDate`, `endDate` | Sort field for event lists. Market lists do not apply this setting. |
| `ascending` | Ascending sort | boolean | default `false` | Use ascending order for event lists when true. |
| `closed` | Closed filter | boolean | default `false` | Request closed events or markets when true; false requests open entries where supported. Offset and series-scoped event lists do not enforce false. |
| `active` | Active filter | boolean | — | Filter events and markets by active status when set. Leave unset for no activity filter. |
| `featured` | Featured filter | boolean | — | Filter event lists by featured status when set. Leave unset for no featured filter. |
| `paginationMode` | Events pagination | string | default `"keyset"`; one of `keyset`, `offset` | Paging method for event lists: keyset follows a cursor, while offset uses page positions. Series-scoped event lists always use offset. |
| `maxItems` | Max results per input | integer | default `70`; 1–5000 | Maximum Dataset rows for each tag, event slug/ID, query, series, sport, league, or comments parent. Default 70; larger values are collected in parts of up to 70. All emitted row types share that input's budget. The run also stops at your maximum total charge; free Apify plans are capped at 200 rows per run and 10 runs. |
| `includeMarkets` | Include raw markets on events | boolean | default `false` | Add nested rawMarkets to event rows when true. Leave false for compact events, or use flattenMarkets to deliver separately billed market rows. |
| `tokenId` | CLOB token id | string | — | Required for book mode. Optional for holders. |
| `user` | Public wallet | string | — | Required for positions. Optional for trades and holders. |
| `conditionId` | Condition id | string | — | Optional filter for trades and holders. |
| `flattenMarkets` | Flatten markets to rows | boolean | default `false` | In events or event mode, emit separately billed market rows instead of the parent event where markets exist. These rows share the input maxItems allowance. |
| `expandEvents` | Expand sports/series to events | boolean | default `false` | In sports or series mode, return associated events instead of catalog rows where available. Returned rows count toward maxItems. |
| `enrichPriceHistory` | Include price history | boolean | default `false` | Add available price history for the first token on supported event or market rows. Events and search enrich at most 10 rows per collection part, with at most 500 stored points per row. |
| `enrichDetails` | Enrich commenter profiles (X handle) | boolean | default `true` | Add published profile details, including an X handle when available, to comment rows. Enabled by default; this does not add separately billed rows. |
| `priceHistoryDays` | Price history days | integer | default `7`; 1–90 | Number of days to request when price-history enrichment is enabled, from 1 to 90. |
| `getPositions` | Comments: get positions | boolean | default `false` | Request position information attached to public comments. This adds fields to comment rows rather than separate position rows. |
| `holdersOnly` | Comments: holders only | boolean | default `false` | In comments mode, request comments from holders only. |
| `featuredTagsOnly` | Featured/nav tags only | boolean | default `false` | In tags mode, keep tags marked as featured or included in the known navigation categories. |
| `parentEntityType` | Comments parent type | string | default `"Event"` | Comments parent type: Event, Series, or PerpsAsset. |
| `parentEntityId` | Comments parent id | string | — | Parent entity id for comments mode. |
| `workerBaseUrl` | Developer test setting | string | — | Leave empty. Used only by the developer for testing. |
| `cursor` | Continue from cursor | string | — | Continue a run that stopped at its time limit or was aborted gracefully: paste RUN_SUMMARY.nextCursor from that run and keep the rest of the input the same. A cursor works once and is valid for 6 hours. Usually leave empty. |

### Example input

**Example input**

```json
{
  "mode": "events",
  "tagSlug": "crypto",
  "maxItems": 3
}
```

**Example input**

```json
{
  "mode": "event",
  "eventSlug": "fed-decision-in-july-181",
  "maxItems": 1
}
```

**Example input**

```json
{
  "mode": "markets",
  "maxItems": 3
}
```

## Output fields

| Field | Type | Title | Description |
|---|---|---|---|
| `recordType` | string |  |  |
| `name` | string \| null |  |  |
| `league` | string \| null |  |  |
| `sport` | string \| null |  |  |
| `seriesSlug` | string \| null |  |  |
| `priceHistoryPoints` | integer \| null |  |  |
| `type` | string \| null |  |  |
| `id` | string \| null |  |  |
| `slug` | string \| null |  |  |
| `title` | string \| null |  |  |
| `question` | string \| null |  |  |
| `label` | string \| null |  |  |
| `description` | string \| null |  |  |
| `url` | string \| null |  |  |
| `locale` | string \| null |  |  |
| `volume` | number \| string \| null |  |  |
| `volume24hr` | number \| string \| null |  |  |
| `liquidity` | number \| string \| null |  |  |
| `marketCount` | integer \| null |  |  |
| `negRisk` | boolean \| null |  |  |
| `rawMarkets` | array \| null |  |  |
| `bidsTruncated` | boolean \| null |  |  |
| `asksTruncated` | boolean \| null |  |  |
| `liquidityClob` | number \| string \| null |  |  |
| `volumeClob` | number \| string \| null |  |  |
| `competitive` | number \| string \| null |  |  |
| `updatedAt` | string \| null |  |  |
| `gameId` | string \| null |  |  |
| `live` | boolean \| null |  |  |
| `ended` | boolean \| null |  |  |
| `closed` | boolean \| null |  |  |
| `active` | boolean \| null |  |  |
| `endDate` | string \| null |  |  |
| `topOutcomes` | array |  |  |
| `phones` | array |  |  |
| `emails` | array |  |  |
| `address` | object |  |  |
| `geo` | object \| null |  |  |
| `person` | object |  |  |
| `org` | object |  |  |
| `web` | object |  |  |
| `leadSource` | string \| null |  |  |
| `leadReveal` | string \| null |  |  |
| `leadAbsences` | object |  |  |
| `userName` | string \| null |  |  |
| `xUsername` | string \| null |  |  |
| `scrapedAt` | string |  |  |

## Sample preview

All 3 rows of the free sample, one column per line; personal contact columns removed and emails masked. [Full sample CSV](https://shop.opendata.best/samples/polymarket-odds.csv)

| Column | Row 1 | Row 2 | Row 3 |
|---|---|---|---|
| `type` | event | event | event |
| `id` | 848341 | 79987 | 81557 |
| `ticker` | taipei-mayor-election-winner-20260813125857100 | next-french-presidential-election | who-will-be-the-next-prime-minister-of-israel-after-the-next-election |
| `slug` | taipei-mayor-election-winner-20260813125857100 | next-french-presidential-election | who-will-be-the-next-prime-minister-of-israel-after-the-next-election |
| `title` | Taipei Mayor Election Winner | Next French Presidential Election | Prime Minister of Israel after the next election? |
| `description` | Taiwanese local elections are scheduled to be held on November 28, 2026. This m… | The next French presidential election is currently expected to be held around A… | Legislative elections are schedule to be held in Israel on October 27, 2026. Th… |
| `resolutionSource` |  |  |  |
| `startDate` | 2026-08-14T12:25:31Z | 2025-11-13T23:09:35.8119Z | 2025-11-15T00:27:02.243822Z |
| `creationDate` | 2026-08-14T12:26:25.343528Z | 2025-11-13T23:10:18.574038Z | 2025-11-15T00:35:25.541508Z |
| `endDate` | 2026-11-29T04:59:00Z | 2027-04-19T03:59:00Z | 2026-10-28T03:59:00Z |
| `image` | https://polymarket-upload.s3.us-east-2.amazonaws.com/tw2026-city-taipei-3c45f7a… | https://polymarket-upload.s3.us-east-2.amazonaws.com/france-presidential-electi… | https://polymarket-upload.s3.us-east-2.amazonaws.com/who-will-be-the-next-prime… |
| `active` | true | true | true |
| `closed` | false | false | false |
| `archived` | false | false | false |
| `featured` | true | true | true |
| `restricted` | true | true | true |
| `liquidity` | 1368549.74489 | 24414782.609 | 3863201.27493 |
| `volume` | 9172177.239699 | 185282190.80094102 | 95298656.06693201 |
| `openInterest` | 3882892.7491510003 | 5432535.060794997 | 7206215.847391001 |
| `volume24hr` | 841361.895034 | 791135.678957 | 628581.325834 |
| `volume1wk` | 2437291.941306 | 5284126.321849 | 2297839.223698 |
| `volume1mo` | 7192063.542644001 | 24036615.115289 | 34927831.78308301 |
| `volume1yr` | 9171153.550622 | 90455584.776384 | 77522473.92457402 |
| `liquidityClob` | 1368549.74489 | 24414782.609 | 3863201.27493 |
| `volumeClob` |  |  |  |
| `negRisk` | true | true | true |
| `negRiskMarketID` | 0xbbc8f10af9974f899d491e7d457a30d0cbb60c12a84eef0145226da84b415a00 | 0xdb7fd06931d5f8cec574bc6423d97f0c3a77e814e9b45119084f90e5a1632200 | 0x03c9c6d9f7b20aaa1f33f99bd24bd16e4e0e00cfa892dde097b800655490b200 |
| `commentCount` | 394 | 1565 | 1929 |
| `seriesSlug` |  |  |  |
| `competitive` | 0.9910557221079755 | 0.9967046452665873 | 0.9107725263645877 |
| `updatedAt` | 2026-11-27T01:11:35.071634Z | 2026-11-27T01:11:35.071634Z | 2026-11-27T01:11:35.071634Z |
| `gameId` |  |  |  |
| `live` |  |  |  |
| `ended` |  |  |  |
| `tags` | [{"id":"867","slug":"taiwan","label":"Taiwan","forceShow":false,"publishedAt":"… | [{"id":"100282","slug":"french-election","label":"French Election","forceShow":… | [{"id":"104743","slug":"main-election","label":"Main Election","forceShow":null… |
| `marketCount` | 30 | 128 | 28 |
| `url` | https://polymarket.com/event/taipei-mayor-election-winner-20260813125857100 | https://polymarket.com/event/next-french-presidential-election | https://polymarket.com/event/who-will-be-the-next-prime-minister-of-israel-afte… |
| `locale` | en | en | en |
| `topOutcomes` | [{"label":"Yes","price":0.595,"tokenId":"10020521506772229751759506893725769719… | [{"label":"Yes","price":0.4425,"tokenId":"5576421221146778132298037191261250786… | [{"label":"Yes","price":0.1155,"tokenId":"2000673276567485573352400793599136243… |
| `sourceMarketId` | 3580932 | 679018 | 682705 |
| `sourceQuestion` | Will Chiang Wan-an win the next Taipei Mayor election? | Will Marine Le Pen win the 2027 French presidential election? | Will Benjamin Netanyahu be the next Prime Minister of Israel? |
| `address` | {"street":null,"unit":null,"locality":null,"region":null,"postalCode":null,"cou… | {"street":null,"unit":null,"locality":null,"region":null,"postalCode":null,"cou… | {"street":null,"unit":null,"locality":null,"region":null,"postalCode":null,"cou… |
| `geo` |  |  |  |
| `org` | {"name":"Polymarket","id":null} | {"name":"Polymarket","id":null} | {"name":"Polymarket","id":null} |
| `web` | {"website":"https://polymarket.com","socials":["https://x.com/Polymarket","http… | {"website":"https://polymarket.com","socials":["https://x.com/Polymarket","http… | {"website":"https://polymarket.com","socials":["https://x.com/Polymarket","http… |
| `leadSource` | contact | contact | contact |
| `leadReveal` | visible | visible | visible |
| `leadAbsences` | {"phones":{"reason":"not_verified (no phone field on this page)","surface":"pol… | {"phones":{"reason":"not_verified (no phone field on this page)","surface":"pol… | {"phones":{"reason":"not_verified (no phone field on this page)","surface":"pol… |

Odds and trading activity change after collection; each row covers an event, not every market within it. The sample hides emails included when public.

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
Use the OpenData MCP server to collect Polymarket Prediction Events data. Request: Polymarket category: politics. Return up to 20 rows (one row per entity) as a table with these columns: type, id, ticker, slug, title, description, resolutionSource, startDate, creationDate, endDate. Tell me how many rows were delivered and what they cost before showing them.
```

**Prompt to analyse the CSV**

```text
I attached a CSV export of Polymarket Prediction Events (48 columns, one row per entity). Sort by end date to see which events end first. Filter by current status to separate open and resolved events. Compare comment counts and trading volume across events. Use only the values in the file and point out empty columns instead of guessing. Note: Odds and trading activity change after collection; each row covers an event, not every market within it. The sample hides emails included when public.
```

## n8n, Clay and Make

All three run `lentic_clockss/polymarket-scraper` with your Apify token; cap spending with `maxTotalChargeUsd`.

**Apify API**

```bash
curl -X POST "https://api.apify.com/v2/acts/lentic_clockss~polymarket-scraper/run-sync-get-dataset-items?maxTotalChargeUsd=1" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"mode": "events", "tagSlug": "crypto", "maxItems": 3}'
```

**n8n**: Apify node ([integration docs](https://docs.apify.com/platform/integrations/n8n)) → *Run an Actor and get dataset* → Actor `lentic_clockss/polymarket-scraper` → paste the example input. Or the [n8n-nodes-opendata-actors](https://github.com/kaneliu120/n8n-nodes-opendata-actors) community node with *Max Total Charge (USD)* (`maxTotalChargeUsd`, default $1).

**Clay**: *Run Apify Actor* ([Clay × Apify](https://www.clay.com/integrations/data-provider/apify)); replace the `{{…}}` placeholder with a column reference.

```json
{
  "actorId": "lentic_clockss/polymarket-scraper",
  "input": {
    "mode": "events",
    "tagSlug": "{{Tag / category slug}}",
    "maxItems": 3
  }
}
```

**Make**: Apify *Run an Actor* ([integration docs](https://docs.apify.com/platform/integrations/make)) with *Run synchronously* → *Get Dataset Items* (`defaultDatasetId`) → Google Sheets / CRM.

## Pricing, billing and limits

- One delivered row = one billable unit on every channel. A confirmed empty result, an input error, a source failure or a timeout creates no billable rows.
- OpenData Shop: first 1,000 rows $5.00 per 1,000, additional rows $3.00 per 1,000, $1.00 minimum. Missing rows are credited to your account balance automatically ([refund policy](https://shop.opendata.best/pages/refund)).
- Apify: $0.0015 per delivered row (Free plan) plus a $0.005 start event per GB of memory.
- MCP gateway: $0.005 per delivered row (prepaid OpenData balance).
- x402: $0.002 per delivered row in USDC on Base.

### How much does it cost to scrape Polymarket?

Pricing is pay-per-event. Platform usage is included in these prices.

| Apify plan | Start event | Price per row | Price per 1,000 rows |
| --- | --- | --- | --- |
| Free | $0.005 | $0.0015 | $1.50 |
| Starter | $0.005 | $0.00135 | $1.35 |
| Scale | $0.005 | $0.0012 | $1.20 |
| Business | $0.005 | $0.00105 | $1.05 |
| Platinum | $0.005 | $0.00105 | $1.05 |
| Diamond | $0.005 | $0.00105 | $1.05 |

The start charge counts one event per GB of memory, with a minimum of one. Default memory is 512 MB, so the start charge is $0.005.

`maxItems` applies to each input, defaults to 70, and supports larger requests in parts of up to 70 where pagination exists. All row types share that input's allowance. Free-plan runs are capped at 200 rows across the whole run and 10 runs of this Actor. The **Maximum cost per run** setting (`maxTotalChargeUsd` in the API) caps total charges.

Example: 3 tags delivering 5 rows each means 15 rows. On Free with 512 MB: 15 × $0.0015 + $0.005 = **$0.0275**. Fewer delivered rows reduce the row charge, not the start fee.

- The Apify Free plan includes **$5.00** in monthly usage credit (about **3,333 rows** at `$0.0015` per row across Free-plan runs capped at 200 rows per run).

### Limitations

- Each order covers one category, not keyword searches, all categories or a breakdown of every market within one event.
- Personal wallet addresses, private positions and balances are excluded, and no bets, trades or financial advice are provided.
- You can order 1 to 100,000 rows, and odds and trading activity reflect collection time rather than later changes.

- Search ranking can differ from the website; search and holders requests have limited pagination.
- Series-scoped event lists use `offset`; `closed=false` is not enforced on that path.
- Event `topOutcomes` describes only the first market. Use separate market rows for market-level comparisons.
- Price history uses the first available token, stores at most 500 points, and covers at most 10 rows per collection part in `events`/`search` modes. Availability varies by mode and identifier.
- Catalog entries can become outdated. No mode guarantees complete historical coverage.
- A plain (not graceful) abort stops the run immediately and delivers nothing.

## FAQ

**What information is in the Polymarket CSV file?**

Each row describes a public event, with its question, explanation, image and page link. You can compare creation, start and end dates, current status and comment counts. Trading activity includes total and 24-hour trading volume, available trading funds and the number of markets. The odds show outcomes and prices for the event's first market, not all its markets. The sample on this page shows the exact column names.

**How do I choose Polymarket markets by topic or status?**

Enter a Polymarket category as it appears in its address, for example politics, elections, crypto or fed-rates. Tick Closed (resolved) events only to get resolved events instead of open ones, and under Sort events by pick, for example, Volume in the last 24 hours or All-time volume. Keywords and single event pages cannot be ordered.

**Does the Polymarket file include wallets or trades?**

No. It covers public Polymarket events for the category you choose, without wallet addresses, user positions or portfolio holdings. Nothing is bet or traded for you, and the file is not financial advice. Market odds and volumes change live, so the file is a copy taken at collection time. You can order 1 to 100,000 rows.

**How can I follow Polymarket election markets in a spreadsheet?**

Order the elections category and you get one row per event with its title, creation and end dates, and current status. Filter by status to separate resolved events from open ones. Sort by end date to see which end first, and compare comment counts to see which draw the most discussion.

**How fresh is the Polymarket data when the file arrives?**

Markets are read from Polymarket after you pay, so status and comment counts reflect that moment and keep changing afterwards. Most orders arrive within 24–48 hours of payment and all within 72 hours. If fewer markets match than you paid for, the amount for the missing rows is credited to your account balance automatically.

**Is it legal to scrape Polymarket?**

This Actor collects public data. You are responsible for checking Polymarket's terms and applicable data-protection law. Processing personal data requires a lawful basis; public visibility alone does not establish one.

**Why did my run end as ABORTED?**

Runs no longer pause as ABORTED when the timeout is too short; they end SUCCEEDED with partial results, as described above. ABORTED means the run was aborted. Use Abort gracefully to keep the rows collected so far and get a cursor.

**How many results can I get?**

Request 1–5,000 rows per input with maxItems . Source availability, pagination, the Free-plan limits and your maximum cost can reduce delivery. A book or data-status lookup normally returns one row.

**Why are some fields empty?**

Fields vary by row type and source availability. Published X handles and price history may be absent. Company contact information is not the commenter's personal contact information.

**Can I get order-book depth?**

Yes, with mode=book and a valid tokenId . bids and asks each contain at most 50 levels. bidCount and askCount count source-response levels; bidsTruncated and asksTruncated show clipping.

**Which languages work?**

The accepted codes are en , zh , es , de , fr , pt , ru , ko and ja . Localized titles depend on availability. locale does not select a country or translate search words.

**Are market prices trading advice?**

No. They are snapshots for research, not recommendations or guaranteed executable prices. This Actor does not place trades.

## Related events & tickets sources

- [AXS Event Data | Venues, On-Sale Dates & Ticket Status](axs-com.md)
- [Eventbrite Public Events | Dates, Locations & Organizers](eventbrite-com.md)
- [Eventim European Events | Venues, Cities & Dates](eventim-com.md)
- [SeatGeek Events | Ticket Prices, Deal Scores & Venues](seatgeek-com.md)
- [StubHub Resale Events | Ticket Prices, Venues & Dates](stubhub-com.md)
- [Ticketmaster Events | Dates, Venues & Sale Status](ticketmaster-com.md)

_Generated 2026-11-30 from the live shop catalog, the Actor schemas and README, and the channel configs. Every link returned HTTP 200 when generated._
