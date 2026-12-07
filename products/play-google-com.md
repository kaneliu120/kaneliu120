# Google Play Apps | Installs, Ratings & Developer Contacts

**Google Play 应用｜安装量、评分与开发者联系方式**

Apps & developers / 应用与开发者 · Source: play.google.com · Full web page: [https://kaneliu120.github.io/datasets/play-google-com/](https://kaneliu120.github.io/datasets/play-google-com/)

Get a CSV of Android apps from Google Play for one country. Compare popularity and recent updates, with developer contacts included only if published on the app page.

| | |
|---|---|
| Coverage | Google Play app details, search results, category top lists, developer pages, data-safety summaries and reviews across many markets, one row per entity. |
| Collection modes | Auto (infer from the fields you fill) (`auto`), Search by keyword (`search`), Category top charts (`category`), Home page (`home`), Developer's apps (`developer`), App details (`detail`), Data safety (`datasafety`) |
| Markets (183) | us, ph, gb, au, jp, tw, de, fr, in, br, ca, sg, ae, ag, ai, al, am, ao, ar, at, az, ba, bb, bd, be, bf, bg, bh, bj, bm, bn, bo, bs, bt, bw, by, bz, cd, cf, cg, ch, ci, cl, cm, co, cr, cv, cy, cz, dk, dm, do, dz, ec, ee, eg, es, et, fi, fj |
| Row contract | 1 row = 1 entity. Each row is one Android app from Google Play, with details to compare apps and their developers. |
| Output fields | 70 documented; free sample has 13 columns |
| Order size | 1–100,000 rows per shop order (default 200) |

## Where to get it

| Channel | Link |
|---|---|
| OpenData Shop | [Order as CSV or Excel (English product page)](https://shop.opendata.best/products/google-play-apps) |
| OpenData Shop | [中文商品页](https://shop.opendata.best/products/google-play-apps?lang=zh) |
| Free sample | [Online sample preview](https://shop.opendata.best/samples/google-play-apps) |
| Free sample | [Download the sample CSV (no login)](https://shop.opendata.best/samples/google-play-apps.csv) |
| Claude | [Connect Claude to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-claude) |
| Gemini | [Connect Gemini CLI to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-gemini) |
| MCP gateway | [OpenAPI description of this source's MCP tool](https://ai.opendata.best/s/play-google-com/openapi.json) |
| Apify Store | [Apify Actor google-play-scraper](https://apify.com/lentic_clockss/google-play-scraper) |
| x402 (USDC on Base) | [OpenAPI description, pay per row without an account](https://x402.opendata.best/s/play-google-com/openapi.json) |
| RapidAPI | [RapidAPI listing (kaneliu10 team)](https://rapidapi.com/kaneliu10/api/google-play-apps-and-reviews) |
| APIHub.io gateway | [OpenAPI 3.0 description of the APIHub.io gateway](https://ah-play-google-com.opendata.best/s/play-google-com/openapi.json) |
| n8n | [n8n-nodes-opendata-actors (OpenData Catalog node, source play-google-com)](https://www.npmjs.com/package/n8n-nodes-opendata-actors) |
| Wiki | [Encyclopedia article for this Actor / Worker](https://kaneliu120.github.io/wiki/actors/play-google-com/) |
| Wiki | [Directory of all public Apify Actors and Workers](https://kaneliu120.github.io/wiki/apify-actors/) |
| Hugging Face | [Sample CSV on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/samples/google-play-apps.csv) |
| Hugging Face | [Product documentation on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/products/play-google-com.md) |
| Web page | [https://kaneliu120.github.io/datasets/play-google-com/](https://kaneliu120.github.io/datasets/play-google-com/) |

MCP endpoint for this source: `https://ai.opendata.best/s/play-google-com/mcp` · all sources: `https://ai.opendata.best/mcp` (MCP clients only).

x402 pay-per-call endpoint: `https://x402.opendata.best/s/play-google-com/v1/search` (402 quote, USDC on Base).

## Overview

You get a file with one row per Android app, read from public Google Play app pages for the country you choose.

You can see app names, developers and categories, with links to app listings and privacy policies. You can compare ratings, rating counts, displayed install ranges and the date each app was last updated. You can see whether an app is paid, includes ads or offers in-app purchases, alongside its age suitability rating. You get the email, phone, website and address a developer publishes on the app page, with unpublished details left empty.

Coverage is public Google Play app pages in 183 country stores.

### What the file contains

- **Apps and developers.** You can see app names, developers and categories, with links to app listings and privacy policies.
- **Popularity and updates.** You can compare ratings, rating counts, displayed install ranges and the date each app was last updated.
- **Costs and suitability.** You can see whether an app is paid, includes ads or offers in-app purchases, alongside its age suitability rating.
- **Developer contacts.** You get the email, phone, website and address a developer publishes on the app page, with unpublished details left empty.

### What does Google Play Scraper do?

Google Play Scraper collects public Android app listings from `play.google.com` for app-store research, competitor comparisons or refreshing known apps. You do not need a Google account.

- **Search, category and home:** collect apps from a keyword or storefront shelf.
- **Developer:** list apps for a numeric developer ID.
- **Detail:** look up package IDs or app URLs.
- **Data safety:** retrieve the developer's public declarations for an app.
- **Reviews:** `includeReviews` is off by default. Each review is a separate row, billed like an app row.
- **Related information:** `includeSimilar` and `includeDataSafety` are off by default. Their lists stay on the app row, without separate charges.

### What data can you extract from Google Play?

#### App rows

Each app row has `rowType` set to `app`.

| Field | Description | Example |
| --- | --- | --- |
| `packageId` | Android package name; identifies the app | `com.spotify.music` |
| `name` | App title | `Spotify` |
| `listingUrl` | Google Play app link | `https://play.google.com/store/apps/details?id=com.spotify.music` |
| `country` | Storefront country code | `US` |
| `developer` | Publisher name | `Example Studio` |
| `developerId` | Numeric publisher ID, when published | `5700313618786177705` |
| `developerSlug` | Name-form publisher identifier | `Example Studio` |
| `ratingValue` | Aggregate star rating | `4.5` |
| `ratingCount` | Number of ratings | `1200` |
| `installs` | Displayed install range, not an exact count | `1M+` |
| `price` | Listed price as text | `0` |
| `priceCurrency` | Price currency | `USD` |
| `isPaid` | Whether the listed app has a purchase price | `false` |
| `inAppPurchases` | Whether in-app purchases are indicated | `true` |
| `contentRating` | Displayed age/content rating | `Everyone` |
| `description` | Store description | `A sample app description.` |
| `screenshots` | Screenshot URL list | `[]` |
| `emails` | Published support contacts | `[{"value":"name@example.com","type":"support"}]` |
| `phones` | Published developer phone numbers | `[{"value":"+1 555 0100","type":"developer"}]` |
| `address.full` | Published postal address, without inferred components | `123 Example Street` |
| `web.website` | Developer website | `https://example.com` |
| `privacyUrl` | Privacy-policy link | `https://example.com/privacy` |
| `dataSafety` | Optional developer-declared safety information | `{}` |
| `similarApps` | Optional recommendations from other developers | `[]` |
| `moreByDeveloper` | Optional other apps by the same developer | `[]` |

#### Review rows

Review rows have `rowType` set to `review` and copy the parent app's `packageId`, `name` and `developer`. Filter by `rowType` before comparing counts.

| Field | Description | Example |
| --- | --- | --- |
| `rowType` | Identifies a review row | `review` |
| `id` | Review identifier | `sample-review-id` |
| `packageId` | App the review belongs to | `com.spotify.music` |
| `author` | Public review author | `Jane Doe` |
| `body` | Review text | `Useful features and clear navigation.` |
| `rating` | Review's star rating | `4` |
| `reviewedAt` | Review date | `2026-01-15T10:00:00Z` |
| `helpfulCount` | Helpful votes | `3` |
| `version` | Reviewed app version, when available | `1.2.3` |
| `developerReply` | Reply text and date, when available | `{"body":"Thank you."}` |

### How to scrape Google Play

1. Open Google Play Scraper in Apify Console.
2. Fill one target field, such as `q`, and choose a `market`.
3. Set `maxResults` to `3` for a small first run.
4. Click **Start** and wait for the run to finish.
5. Download the dataset or read it through the API.

Empty `{}` input starts the form's example: search for `flashlight` in `us`, with at most 3 rows. Normal start and row charges still apply. With `mode` set to `auto`, one filled target field selects its mode.

#### Search

Fill `q` with one keyword or phrase. Keep `c` set to `apps`, including for game searches.

#### Category

Fill `category` with a listed code such as `GAME`, `TOOLS` or `WATCH_FACE`. For `FAMILY`, optionally select `age`.

#### Home

Set `mode` to `home` and choose a market. No target field is needed.

#### Developer

Fill `developerId` with the numeric value from a `/store/apps/dev?id=...` link.

#### Detail

Fill `packageIds` or `detailUrls`. You can supply several apps in one run. Every app row includes available details; `enrichDetails` off does not remove them.

#### Data safety

Set `mode` to `datasafety` with package IDs or app links. Alternatively, use `includeDataSafety` with another mode.

### What you can do with it

- Filter for apps with a published email to build a developer contact list.
- Sort by the number of ratings to compare how much feedback apps receive.
- Sort by the last update date to find apps that have not changed recently.

### Why use this Google Play scraper?

- **Pay for delivered rows:** failed page attempts do not create row charges; the start fee is separate.
- **Keep partial results:** rows collected before a stop or timeout can be delivered, with the reason recorded in `RUN_SUMMARY`.
- **No invented contacts:** unavailable values remain empty or absent. Developer websites are not crawled for extra contacts.
- **Several app inputs:** refresh a list of package IDs or app links in one run.
- **Simple setup:** you do not need to set up proxies.

## 中文说明

每条是一款 Google Play 安卓应用，含便于比较应用及其开发者的详情。填写“在 Google Play 上搜索的词”或“应用包名（每行一个）”，并选择“Google Play 国家”。

你会得到一份文件，每条对应一款安卓应用，内容来自所选国家的 Google Play 公开应用页面。

你可以查看应用名称、开发者和分类，以及应用页面和隐私政策链接。可以比较评分、评分人数、页面显示的安装量区间和最近更新日期。还可查看应用是否付费、含广告或提供应用内购买，以及适龄分级。文件提供开发者在应用页公开的邮箱、电话、网站和地址，未公开的详情保持为空。

覆盖 183 个国家商店的 Google Play 公开应用页面。

- **应用与开发者**：你可以查看应用名称、开发者和分类，以及应用页面和隐私政策链接。
- **受欢迎程度与更新**：你可以比较评分、评分人数、显示的安装量区间和每款应用的最近更新日期。
- **费用与适龄情况**：你可以查看应用是否付费、含广告或提供应用内购买，以及适龄分级。
- **开发者联系方式**：你会得到开发者在应用页公开的邮箱、电话、网站和地址，未公开的详情保持为空。

**用法**

- 筛选有公开邮箱的应用，整理开发者联系名单。
- 按评分人数排序，比较应用收到的反馈数量。
- 按最近更新日期排序，找出近期未更新的应用。

**限制**

- 覆盖 183 个国家商店；国家决定页面语言，填写包名后不再使用搜索词。
- 每次关键词搜索返回一页 Google Play 结果；不含免费榜、付费榜、畅销榜和单条评论。
- 安装量是 Google 显示的区间，不是精确数量；未公开的开发者联系方式保持为空。
- 请合法使用开发者联系方式；不会代你发送消息。

## Input parameters

All 18 parameters of the Apify Actor `lentic_clockss/google-play-scraper` (from its input schema).

| Parameter | Title | Type | Default / allowed | What it does |
|---|---|---|---|---|
| `mode` | Mode | string | default `"auto"`; one of `auto`, `search`, `category`, `home`, `developer`, `detail`, `datasafety` | Choose what to collect, or use auto to select a mode from your app links, package IDs, numeric developer ID, search keyword or category. Home needs no target field. |
| `q` | Search keyword | string | — | Words to search for on Google Play, e.g. flashlight. Used in Search mode. |
| `packageIds` | Package ids | array | — | Google Play package names, e.g. com.spotify.music (the id= part of an app link). Used for app details and data safety; each package name gets its own row limit. |
| `detailUrls` | Detail URLs | array | — | Google Play app links, e.g. https://play.google.com/store/apps/details?id=com.spotify.music. Each link gets its own row limit. |
| `developerId` | Developer id | string | — | Numeric ID from a Google Play developer link such as /store/apps/dev?id=5700313618786177705. Name-form links under /store/apps/developer are not supported for this input. |
| `category` | Category CODE | string | one of `GAME`, `SPORTS`, `TRAVEL_AND_LOCAL`, `FAMILY`, `VIDEO_PLAYERS`, `WEATHER`, `FOOD_AND_DRINK`, `EDUCATION`, `COMICS`, `BOOKS_AND_REFERENCE`, `SOCIAL`, `LIFESTYLE`, `ENTERTAINMENT`, `PHOTOGRAPHY`, `PRODUCTIVITY`, `SHOPPING`, `ART_AND_DESIGN`, `AUTO_AND_VEHICLES`, `BEAUTY`, `BUSINESS`, `COMMUNICATION`, `DATING`, `EVENTS`, `FINANCE`, `HEALTH_AND_FITNESS` … | Choose a Google Play category code, such as GAME, APPLICATION or WATCH_FACE. Some category shelves are empty; this mode does not collect Top Free, Top Paid or Top Grossing charts. |
| `age` | FAMILY age range | string | one of `AGE_RANGE1`, `AGE_RANGE2`, `AGE_RANGE3` | Optional FAMILY age filter: AGE_RANGE1 for ages 5 and under, AGE_RANGE2 for ages 6–8, or AGE_RANGE3 for ages 9 and over. Availability varies by storefront. |
| `c` | Search catalog | string | default `"apps"`; one of `apps`, `games` | Use apps for keyword searches, including searches for games. The games catalog is not supported; use category GAME to browse games. |
| `maxResults` | Max rows per query, category, developer, or app input | integer | default `70`; 1–1000 | Most app and review rows for each search query, category, developer, package ID, or detail URL (1–1,000). Default 70; larger numbers are collected in parts of 70. All row types count together. The whole run stops at your maximum total charge. Free Apify plan: up to 200 rows per run and 10 runs of this Actor. |
| `market` | Market preset | string | default `"us"`; one of `us`, `ph`, `gb`, `au`, `jp`, `tw`, `de`, `fr`, `in`, `br`, `ca`, `sg`, `ae`, `ag`, `ai`, `al`, `am`, `ao`, `ar`, `at`, `az`, `ba`, `bb`, `bd`, `be` … | Choose one of 183 Google Play country presets. Set hl or gl to override the preset language or country; app availability varies by market. |
| `hl` | Language (hl) | string | — | Language code such as en, de or pt-BR. Overrides the language selected by market. |
| `gl` | Country (gl) | string | — | Two-letter country code such as US or DE. Overrides the country selected by market; countries outside the presets are not verified. |
| `enrichDetails` | Detail page for every row (always on) | boolean | default `true` | Every app row is built from its details page, so support email, developer phone, website, address, privacy URL, price and rating are filled when the app lists them. Kept for compatibility: turning it off does not change the rows. |
| `includeDataSafety` | Include data-safety summary | boolean | default `false` | Attach the app developer's public data-safety declarations to each app row when available. This is a summary, not an independent assessment of the app. |
| `includeReviews` | Include review rows | boolean | default `false` | Add public reviews as separate billed rows, including review text, rating and available author details. App and review rows share each input's maxResults limit; off by default. |
| `includeSimilar` | Include similar apps | boolean | default `false` | Attach similarApps recommendations and moreByDeveloper lists to each app row when available. These lists are not separate billed rows; off by default. |
| `workerBaseUrl` | Developer testing setting | string | — | Leave empty. Used only by the developer for testing. |
| `cursor` | Continue from cursor | string | — | Continue a run that stopped at its time limit or was aborted gracefully: paste RUN_SUMMARY.nextCursor from that run and keep the rest of the input the same. A cursor works once and is valid for 6 hours. Usually leave empty. |

### Example input

**Example input**

```json
{
  "q": "tide chart",
  "market": "us",
  "maxResults": 3
}
```

**Example input**

```json
{
  "category": "FAMILY",
  "age": "AGE_RANGE2",
  "market": "us",
  "maxResults": 3
}
```

**Example input**

```json
{
  "mode": "home",
  "market": "jp",
  "maxResults": 3
}
```

## Output fields

| Field | Type | Title | Description |
|---|---|---|---|
| `rowType` | string | Row type |  |
| `id` | string | Row ID |  |
| `packageId` | string | Package ID | Play package name (primary key) |
| `listingId` | string | Listing ID |  |
| `name` | string | Name |  |
| `type` | string | Record type |  |
| `status` | string | Status |  |
| `country` | string | Country |  |
| `authority` | string | Authority |  |
| `listingType` | string | Listing type |  |
| `channel` | string | Channel |  |
| `listingUrl` | string | Listing URL |  |
| `imageUrl` | string \| null | Image URL |  |
| `developer` | string \| null | Developer |  |
| `ratingValue` | number \| null | Rating |  |
| `installs` | string \| null | Installs |  |
| `price` | string \| null | Price |  |
| `priceCurrency` | string \| null | Price currency |  |
| `priceDisplay` | string \| null | Price display |  |
| `isPaid` | boolean \| null | Is paid |  |
| `inAppPurchases` | boolean \| null | In-app purchases |  |
| `screenshots` | array \| null | Screenshots |  |
| `phones` | array \| null | Phones | Published developer or support phone numbers as objects with value and type fields. |
| `emails` | array \| null | Emails | Published support email addresses as objects with value and type fields. |
| `address` | object \| null | Address | Published developer postal address in full. Address components are not inferred when the page does not provide them separately. |
| `geo` | object \| null | Geo |  |
| `person` | object \| null | Person |  |
| `org` | object \| null | Organization |  |
| `web` | object \| null | Web |  |
| `leadSource` | string \| null | Lead source |  |
| `leadReveal` | string \| null | Lead reveal |  |
| `leadAbsences` | object \| null | Lead absences | Why a contact field is empty: a not_verified code with a short English explanation. |
| `phone` | string \| null | Phone (flat alias of phones[0]) |  |
| `email` | string \| null | Email (flat alias of emails[0]) |  |
| `website` | string \| null | Website (flat alias of web.website) |  |
| `fax` | string \| null | Fax (flat alias) |  |
| `developerId` | string \| null | Developer ID | Numeric Play developer id; null when the page only exposes the name-form developer link. |
| `developerSlug` | string \| null | Developer slug | Name form from /store/apps/developer?id= . |
| `developerUrl` | string \| null | Developer URL |  |
| `developerWebsite` | string \| null | Developer website |  |
| `developerPhone` | string \| null | Developer phone |  |
| `developerAddress` | string \| null | Developer address | Postal address block from the detail page contact section (also in address.full). |
| `privacyUrl` | string \| null | Privacy policy URL |  |
| `developerLinks` | array \| null | Other developer links |  |
| `supportEmails` | array \| null | Support emails |  |
| `ratingCount` | integer \| null | Rating count |  |
| `ratingCountDisplay` | string \| null | Rating count display |  |
| `updatedOn` | string \| null | Updated on |  |
| `contentRating` | string \| null | Content rating |  |
| `applicationCategory` | string \| null | Application category |  |
| `operatingSystem` | string \| null | Operating system |  |
| `containsAds` | boolean \| null | Contains ads |  |
| `availability` | string \| null | Availability |  |
| `description` | string \| null | Description |  |
| `dataSafetyUrl` | string \| null | Data safety URL |  |
| `jsonLd` | boolean \| null | Structured app details available |  |
| `ds5Probed` | boolean \| null | Developer contact section checked |  |
| `dataSafety` | object \| null | Data safety summary | Public developer declarations included with mode=datasafety or includeDataSafety=true. Missing or unreadable declarations remain unavailable. |
| `similarApps` | array \| null | Similar apps | Play similar-apps recommendations on the app row (includeSimilar=true); not separate billed rows. |
| `moreByDeveloper` | array \| null | More by developer | Other apps by the same developer on the app row (includeSimilar=true); not separate billed rows. |
| `author` | string \| null | Review author |  |
| `avatar` | string \| null | Review author avatar |  |
| `developerReply` | object \| null | Developer reply |  |
| `version` | string \| null | Review app version |  |
| `url` | string \| null | Row URL |  |
| `body` | string \| null | Review body |  |
| `rating` | integer \| null | Review rating |  |
| `reviewedAt` | string \| null | Review date |  |
| `helpfulCount` | integer \| null | Helpful count |  |
| `reviewsFetched` | integer \| null | Reviews emitted with app row | Review rows delivered alongside this app row in the same part of collection. For totals across later parts, count review rows with the same packageId. |

## Sample preview

All 2 rows of the free sample, one column per line; personal contact columns removed and emails masked. [Full sample CSV](https://shop.opendata.best/samples/google-play-apps.csv)

| Column | Row 1 | Row 2 |
|---|---|---|
| `packageId` | com.example.flashlight | com.sample.budget |
| `name` | Example Flashlight | Sample Budget Planner |
| `developer` | Example Apps Studio | Sample Finance Labs |
| `developerId` | 5700000000000000001 | 5700000000000000002 |
| `applicationCategory` | TOOLS | FINANCE |
| `ratingValue` | 4.6 | 4.3 |
| `ratingCount` | 182340 | 9120 |
| `installs` | 10M+ | 500K+ |
| `isPaid` | false | false |
| `containsAds` | true | false |
| `updatedOn` | 2026-09-18 | 2026-08-02 |
| `website` | https://exampleapps.example | https://samplefinance.example |
| `listingUrl` | https://play.google.com/store/apps/details?id=com.example.flashlight | https://play.google.com/store/apps/details?id=com.sample.budget |

Developer contacts are filled only where the app page lists them; installs are ranges, not exact counts.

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
Use the OpenData MCP server to collect Google Play Apps data. Request: Words to search on Google Play: flashlight; Google Play country: United States. Return up to 20 rows (one row per entity) as a table with these columns: packageId, name, developer, developerId, applicationCategory, ratingValue, ratingCount, installs, isPaid, containsAds. Tell me how many rows were delivered and what they cost before showing them.
```

**Prompt to analyse the CSV**

```text
I attached a CSV export of Google Play Apps (13 columns, one row per entity). Filter for apps with a published email to build a developer contact list. Sort by the number of ratings to compare how much feedback apps receive. Sort by the last update date to find apps that have not changed recently. Use only the values in the file and point out empty columns instead of guessing. Note: Developer contacts are filled only where the app page lists them; installs are ranges, not exact counts.
```

## n8n, Clay and Make

All three run `lentic_clockss/google-play-scraper` with your Apify token; cap spending with `maxTotalChargeUsd`.

**Apify API**

```bash
curl -X POST "https://api.apify.com/v2/acts/lentic_clockss~google-play-scraper/run-sync-get-dataset-items?maxTotalChargeUsd=1" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"q": "tide chart", "market": "us", "maxResults": 3}'
```

**n8n**: Apify node ([integration docs](https://docs.apify.com/platform/integrations/n8n)) → *Run an Actor and get dataset* → Actor `lentic_clockss/google-play-scraper` → paste the example input. Or the [n8n-nodes-opendata-actors](https://github.com/kaneliu120/n8n-nodes-opendata-actors) community node with *Max Total Charge (USD)* (`maxTotalChargeUsd`, default $1).

**Clay**: *Run Apify Actor* ([Clay × Apify](https://www.clay.com/integrations/data-provider/apify)); replace the `{{…}}` placeholder with a column reference.

```json
{
  "actorId": "lentic_clockss/google-play-scraper",
  "input": {
    "q": "{{Search keyword}}",
    "market": "us",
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

### How much does it cost to scrape Google Play?

Pricing is per event: a start event costs $0.005, plus a charge for each delivered app or review row. Start events are counted per GB of run memory, with a minimum of one. The default 1,024 MB run incurs one start event.

| Apify plan | Start event | Price per row | Price per 1,000 rows |
| --- | --- | --- | --- |
| Free | $0.005 | $0.003 | $3.00 |
| Starter | $0.005 | $0.0027 | $2.70 |
| Scale | $0.005 | $0.0024 | $2.40 |
| Business | $0.005 | $0.0021 | $2.10 |
| Platinum | $0.005 | $0.0021 | $2.10 |
| Diamond | $0.005 | $0.0021 | $2.10 |

- `maxResults` applies per query, category, developer, package ID or app URL. The default is 70; larger requests are collected in parts of 70, up to the input limit of 1,000.
- App and review rows share that limit. With one app and `maxResults=3`, reviews can use the remaining two rows.
- Free-plan users are limited to 200 rows per run and 10 runs; paid plans remove these free-plan caps, not the input or charge limits.
- The whole run stops at **Maximum cost per run** (`maxTotalChargeUsd` in the API).
- The Free plan includes **$5.00** in monthly usage credit (about **1,666 rows** at `$0.003` per row across Free-plan runs capped at 200 rows).

Example: 10 delivered app rows on the Free plan cost `10 × $0.003 + $0.005 = $0.035`. An empty shelf produces no row charge, but the start event still applies.

### Limitations

- Coverage spans 183 country stores; the country sets the page language, and supplied package names override search words.
- Each keyword search returns one Google Play results page; Top Free, Top Paid and Top Grossing charts and individual reviews are not included.
- Install counts are the ranges Google displays, not exact numbers, and unpublished developer contacts stay empty.
- Use developer contacts lawfully; no messages are sent on your behalf.

- Search, home, category and developer modes cover available shelves, not exhaustive enumeration.
- Top Free, Top Paid and Top Grossing charts are not supported.
- The 183 presets are input choices, not a guarantee every app exists in every country.
- Developer mode needs a numeric ID; a `developerSlug` is not interchangeable.
- Login-only data, exact install counts and unpublished contacts are unavailable.
- A plain (not graceful) abort stops the run immediately and delivers nothing.
- Reviews, recommendations and data-safety summaries depend on source availability. Safety declarations do not verify actual app behavior.

## FAQ

**What information is in the Google Play apps file?**

Each row describes one Android app and its developer, with the category and links to the app and privacy policy. You can compare ratings, install ranges and update dates. You can see whether the app is paid, contains ads or offers in-app purchases. Developer emails, phones, websites and addresses appear only if published.

**What do I enter to order Google Play apps for a market?**

Enter one of: a search keyword such as flashlight in Words to search on Google Play, or package names such as com.spotify.music under App package names, one per line. Pick the Google Play country, for example United States, United Kingdom, Japan or Germany; left empty, it is the United States store.

**Does every Google Play app row have a developer email and exact installs?**

No. Email, phone, website and address appear only when the developer lists them on the app page; empty stays empty. Installs are the ranges Google displays, such as 1M+, not exact numbers. Top Free, Top Paid and Top Grossing charts are not available; use a keyword or package names. The product covers 183 market presets; one keyword search returns only the apps on one Google Play results page, so use several keywords for more rows.

**How can I build a list of app developers to contact in one niche?**

Search the niche keyword in one market, for example flashlight in the United States store, and set the number of apps you want. Each row carries the email, website and phone the developer publishes on the app page, next to ratings, install ranges and update dates, so you can sort by size and activity. Use the contacts lawfully; no messages are sent on your behalf.

**How soon is a Google Play apps file delivered?**

The app pages are read after you order, so ratings and update dates are current at collection. Most orders arrive within 24–48 hours of payment, and delivery happens within 72 hours at the latest; you download the file from your order page. When a keyword or package list yields fewer apps than you paid for, the amount for the missing rows is credited to your account balance automatically.

**Is it legal to scrape Google Play?**

The Actor collects public data, but public availability does not grant unrestricted reuse. You are responsible for Google Play's terms, applicable laws and data protection. Personal data requires a lawful basis; do not use developer contacts for spam.

**Why did my run end as ABORTED?**

Runs no longer pause as ABORTED when the timeout is too short; they end SUCCEEDED with partial results, as described above. ABORTED means the run was aborted. Use Abort gracefully to keep the rows collected so far and get a cursor.

**How many results can I get?**

Request 1–1,000 rows per input with maxResults . Available apps, shared app/review limits, the free-plan cap and your charge cap can reduce delivery.

**Why are some fields empty?**

Google Play may not publish that information, or a page may not provide it in the selected language. Unavailable fields can be absent. leadAbsences can explain missing contacts.

**Why do `leadAbsences` reasons look different from earlier runs?**

From November 2026 the reasons are English codes. Earlier runs returned Chinese-language labels; the table shows which new code each one became. is the rest of the earlier label, which was already English. Field Earlier label (JSON-escaped) New value geo on every app row "\u672c\u7ad9\u65e0" not_verified (Google Play pages carry no map location) person when the developer name is missing or looks like a company Same not_verified (Google Play does not say whether the developer is a person) org when no developer name is read Same not_verified (developer name not read for this row) phones , app page read, no phone found "\u672c\u7ad9\u65e0\uff1ads:5 contact block probed on the detail page: no phone slot" not_verified (no phone read from the page's ds:5 contact block) emails , app page read, no email found "\u672c\u7ad9\u65e0\uff1ads:5 contact block probed on the detail page: no email" not_verified (no email read from the page's ds:5 contact block or mailto links) web , app page read, no website found "\u672c\u7ad9\u65e0\uff1ads:5 contact block probed on the detail page: no website" not_verified (no website read from the page's ds:5 contact block or links) address , app page read, no address found "\u672c\u7ad9\u65e0\uff1ads:5 contact block probed on the detail page: no address" not_verified (no address read from the page's ds:5 contact block) phone , email , website , developerPhone , developerLinks "\u672c\u7ad9\u65e0\uff1ads:5 contact block probed on the detail page: no " , for example "\u672c\u7ad9\u65e0\uff1ads:5 contact block probed on the detail page: no developerLinks slot" No entry moreByDeveloper "\u672c\u7ad9\u65e0\uff1ads:8 'More by developer' shelf absent from the detail page" No entry quality.missingFields no longer marks the contact fields above or moreByDeveloper as not_present ; geo , person and fax stay unavailable_in_surface .

**Can I scrape reviews?**

Yes. includeReviews adds review rows beyond the visible selection; each costs one row. Raise maxResults above 1 to leave room after the app row. Complete history is not guaranteed.

**Can I get similar apps?**

Yes. includeSimilar adds similarApps and moreByDeveloper on the app row, not as separately billed rows. Lists can be empty when unavailable.

## Related apps & developers sources

- [Apple App Store Apps | Search Rank, Ratings & Versions](apps-apple-com.md)
- [GitHub Repository Lists | Stars, Forks, Language & Topics](github-com.md)
- [Hugging Face Models | Tasks, Downloads & Licenses](huggingface-co.md)

_Generated 2026-11-30 from the live shop catalog, the Actor schemas and README, and the channel configs. Every link returned HTTP 200 when generated._
