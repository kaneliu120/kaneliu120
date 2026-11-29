# YouTube Shorts | Views, Channels & Video Links

**YouTube Shorts｜播放量、频道与视频链接**

Social media & ads / 社媒与广告 · Source: pages and data you supply · Full web page: [https://kaneliu120.github.io/datasets/youtube-shorts-scraper/](https://kaneliu120.github.io/datasets/youtube-shorts-scraper/)

A spreadsheet of YouTube Shorts for a search term or one creator's channel, one row per Short with its views and link.

| | |
|---|---|
| Coverage | Collect public YouTube Shorts from channel links and search words. Export titles, view counts, thumbnails, and available channel details. Pay per delivered row plus a start fee. |
| Collection modes | Channel collection, Keyword search |
| Row contract | 1 row = 1 entity. Each row is one public YouTube Short for up to 10 Search terms or Creator channels you enter, one per line. |
| Output fields | 15 documented; free sample has 18 columns, collected 2026-11-26 |
| Order size | 1–100,000 rows per shop order (default 200) |

## Where to get it

| Channel | Link |
|---|---|
| OpenData Shop | [Order as CSV or Excel (English product page)](https://shop.opendata.best/products/youtube-shorts-list) |
| OpenData Shop | [中文商品页](https://shop.opendata.best/products/youtube-shorts-list?lang=zh) |
| Free sample | [Online sample preview](https://shop.opendata.best/samples/youtube-shorts-list) |
| Free sample | [Download the sample CSV (no login)](https://shop.opendata.best/samples/youtube-shorts-list.csv) |
| Apify Store | [Apify Actor youtube-shorts-scraper](https://apify.com/lentic_clockss/youtube-shorts-scraper) |
| n8n | [n8n-nodes-opendata-actors (OpenData Catalog node, source youtube-shorts-scraper)](https://www.npmjs.com/package/n8n-nodes-opendata-actors) |
| Wiki | [Encyclopedia article for this Actor / Worker](https://kaneliu120.github.io/wiki/actors/youtube-shorts-scraper/) |
| Wiki | [Directory of all public Apify Actors and Workers](https://kaneliu120.github.io/wiki/apify-actors/) |
| Hugging Face | [Sample CSV on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/samples/youtube-shorts-list.csv) |
| Hugging Face | [Product documentation on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/products/youtube-shorts-scraper.md) |
| Web page | [https://kaneliu120.github.io/datasets/youtube-shorts-scraper/](https://kaneliu120.github.io/datasets/youtube-shorts-scraper/) |

## Overview

You get a file with one row per public YouTube Short, read from search results or a creator’s Shorts page. Results keep YouTube’s own order.

Titles, preview images and video links help you review the Shorts. You can compare view counts as numbers alongside the wording YouTube displays. Rounded labels remain visible, so the numeric count should not be treated as an exact total. Channel names and references are included for channel orders but can be empty in search results.

Coverage includes public Shorts across 44 country sites.

### What the file contains

- **Shorts and preview images.** You get video titles, preview images and links to open the Shorts on YouTube.
- **Views and displayed counts.** You can compare numeric view counts with YouTube’s displayed wording, which may be rounded rather than exact.
- **Creator channels.** Channel names and references are included for channel orders but can be empty in search results.

### What does YouTube Shorts Scraper do?

YouTube Shorts Scraper collects metadata for Shorts shown on YouTube channel pages and in search results. Use it to compare titles, review visible engagement, or build a spreadsheet of clips for content research. It returns metadata and links, not video files.

- **Channel collection:** fill `channelUrls` with channel links, handles, or channel IDs.
- **Keyword search:** fill `searchQueries` with the topics you want YouTube to search.
- **Combined collection:** fill both lists; no separate mode selector is needed.
- **One row type:** `rowType` is `short`. There are no optional comment or transcript rows.

`gl` selects the YouTube country setting and `hl` selects its interface language. These settings do not guarantee that every result comes from that country or uses that language. Search words are used as supplied, not automatically translated.

### What data can you extract from YouTube Shorts?

Each row describes one Short. Field availability depends on what YouTube shows; search rows often lack channel details.

| Field | Description | Example |
| --- | --- | --- |
| `rowType` | Row category. | `short` |
| `id` | Row identifier, equal to the video ID. | `AbCdEf12345` |
| `videoId` | YouTube video identifier. | `AbCdEf12345` |
| `title` | Title from YouTube or its accessibility label; empty when unavailable. | `Quick pasta tips` |
| `url` | Direct link to the Short. | `https://www.youtube.com/shorts/AbCdEf12345` |
| `viewCount` | Numeric value parsed from the visible label; `null` when the label is missing or unparseable. | `12000` |
| `viewCountText` | View label supplied by YouTube. | `12K views` |
| `likeCount` | Likes when a real source exposes them; `null` on all current surfaces. | `null` |
| `thumbnailUrl` | Thumbnail link; may be constructed from the video ID. | `https://i.ytimg.com/vi/AbCdEf12345/oar2.jpg` |
| `accessibilityText` | Available accessibility label. | `Quick pasta tips, 12K views` |
| `channelName` | Channel name when available. | `Example Channel` |
| `channelId` | Channel identifier when available. | `UC1234567890123456789012` |
| `channelUrl` | Channel link when available. | `https://www.youtube.com/channel/UC1234567890123456789012` |
| `source` | `channel_shorts` or `search`. | `channel_shorts` |
| `scrapedAt` | Collection time in UTC, not publication time. | `2026-10-24T08:00:00Z` |
| `gl` | Country setting used for the input. | `US` |
| `hl` | Interface language used for the input. | `en` |

Keep `viewCountText` alongside `viewCount`: a rounded label is not an exact audience measurement. Neither field represents unique viewers.

### How to scrape YouTube Shorts

1. Open YouTube Shorts Scraper in Apify Console.
2. Fill **Channel URLs**, **Search queries**, or both. Remove sample search words if you only want channels.
3. Set **Max results per input** to `3` or `5` for a small first run.
4. Click **Start** and wait for completion.
5. Open the dataset and download it, or read the rows through the API.

An empty input, including `{}`, starts an example search for `cooking tips` with at most 3 rows. This is a real collection run with normal event charges, not a free preview. Filling either target list selects the appropriate collection automatically; both lists can remain populated.

#### Channel collection

Use a link such as `https://www.youtube.com/@YouTube`, a bare `@YouTube` handle, or a channel ID. Channel paths `/@name`, `/channel/UC...`, `/c/name`, and `/user/name` are accepted. Links from YouTube subdomains and links ending in `/shorts` or `/videos` are normalized to the channel. A watch-page link is not a channel input.

#### Keyword search

Enter one topic per list entry, such as `cooking tips`. The Actor collects Shorts that YouTube returns for that topic. Search is not a complete catalog of every matching upload, and the requested row count is an upper limit rather than a guaranteed result count.

### What you can do with it

- Sort by view count to find the most-watched Shorts.
- Filter titles by a word to compare similar video topics.
- Compare numeric views with the displayed rounded counts.

### Why use this YouTube Shorts scraper?

- **Pay for delivered rows:** row charges apply to rows written to the dataset, plus the start fee.
- **Keep delivered data:**A run that reaches its timeout delivers the rows collected so far and gives you a cursor to continue.
- **Check failures:** invalid targets identify the field to correct; recorded collection failures have an `ERROR_SUMMARY`.
- **Compare inputs:** collect channel and keyword results together, then sort the exported rows by `viewCount`.
- **Understand missing values:** unavailable likes remain `null`, channel details can be empty, and missing view counts can be zero.
- **No proxy setup:** you do not need to set up proxies. No YouTube login or YouTube API key is required.

## 中文说明

每条是一则与你填写的最多 10 个“搜索词”或“创作者频道”匹配的 YouTube 公开 Short，每行填一项。选择“YouTube 国家”，比较标题、播放量和预览图，并查看有提供时的频道详情。

你会得到一份文件，每条对应一则 YouTube 公开 Short，内容来自搜索结果或创作者的 Shorts 页面。结果保留 YouTube 自己的排序。

标题、预览图和视频链接便于查看 Shorts。你可以结合 YouTube 显示的文字比较数字播放量。取整后的显示文字会保留，因此数字播放量不应视为精确总数。按频道下单时包含频道名称和编号，但搜索结果中的这些内容可能为空。

覆盖 44 个国家站的公开 Shorts。

- **短视频与预览图**：你会得到视频标题、预览图，以及可在 YouTube 打开 Shorts 的链接。
- **播放量与显示文字**：你可以比较数字播放量和 YouTube 显示的文字，这些数字可能是取整值而非精确数量。
- **创作者频道**：按频道下单时包含频道名称和编号，但搜索结果中的这些内容可能为空。

**用法**

- 按播放量排序，找出观看次数最多的 Shorts。
- 用词语筛选标题，比较相似视频主题。
- 比较数字播放量与显示的取整播放量。

**限制**

- 每行一个填写最多 10 个搜索词、频道链接或 @handles；“YouTube 国家”有 44 个选项，留空则选美国。
- 结果遵循 YouTube 排序，表单没有播放量排序或 Shorts 专区筛选。
- 不含点赞数、长视频、视频下载和创作者联系方式，无需 YouTube 账户。
- 每个订单可选 1 至 100,000 条，但匹配的 Shorts 可能较少。

## Input parameters

All 7 parameters of the Apify Actor `lentic_clockss/youtube-shorts-scraper` (from its input schema).

| Parameter | Title | Type | Default / allowed | What it does |
|---|---|---|---|---|
| `searchQueries` | Search queries | array | — | Search words for finding YouTube Shorts, with a separate maxResults allowance for each query; you can also fill channelUrls. Leaving both target lists empty runs the cooking tips example with at most 3 rows and normal charges. |
| `channelUrls` | Channel URLs | array | — | Channel links, handles such as @YouTube, or channel IDs to collect Shorts from. Each channel gets its own maxResults allowance; you can also fill searchQueries. |
| `maxResults` | Max results per input | integer | default `70`; 1–5000 | Maximum rows per channel or query, subject to the run cost limit. Free Apify plan users are limited to 200 rows per run and 10 runs of this Actor. |
| `gl` | Country (gl) | string | default `"US"` | Two-letter YouTube country setting, such as US, DE, or JP. This does not restrict every result to content from that country. |
| `hl` | Language (hl) | string | default `"en"` | YouTube interface language, such as en, de, or ja. This does not translate your search words or guarantee the language of every result. |
| `useProxyForSearch` | Retry failed requests | boolean | default `false` | Enable an additional retry option when collection requests fail. Usually leave off; you do not need to set up proxies. |
| `cursor` | Continue from cursor | string | — | Continue a run that stopped at its time limit or was aborted gracefully: paste RUN_SUMMARY.nextCursor from that run and keep the rest of the input the same. A cursor works once and is valid for 6 hours. Usually leave empty. |

### Example input

**Example input**

```json
{
  "channelUrls": [
    "https://www.youtube.com/@YouTube"
  ],
  "maxResults": 3
}
```

**Example input**

```json
{
  "searchQueries": [
    "cooking tips"
  ],
  "maxResults": 3
}
```

**Example input**

```json
{
  "channelUrls": [
    "https://www.youtube.com/@YouTube"
  ],
  "searchQueries": [
    "cooking tips"
  ],
  "maxResults": 3
}
```

## Output fields

| Field | Type | Title | Description |
|---|---|---|---|
| `rowType` | string | Row type |  |
| `id` | string | Stable row ID |  |
| `videoId` | string | Video ID | YouTube video identifier for the Short. |
| `title` | string | Title | Short title from YouTube or its accessibility label; empty when unavailable. |
| `url` | string | Short URL | Direct YouTube Shorts URL. |
| `viewCount` | integer \| null | View count | Numeric value parsed from the visible view label, which may be rounded. Null when the label is missing or cannot be parsed; zero only for an explicit 'No views' label. |
| `viewCountText` | string | View count text | Raw YouTube view-count label, such as '6.4M views'. |
| `likeCount` | integer \| null | Like count | Like count when a real source exposes it; null otherwise. Shorts shelf and search labels carry no like counts. |
| `thumbnailUrl` | string | Thumbnail URL | Thumbnail link for the Short, taken from YouTube or constructed from the video ID. Image dimensions are not guaranteed. |
| `accessibilityText` | string | Accessibility text | YouTube accessibility text when available; may include title and view metadata. |
| `channelName` | string | Channel name | Channel name when available. Usually filled for channel inputs; search rows often leave it empty. |
| `channelId` | string | Channel ID | YouTube channel identifier when available. Usually filled for channel inputs; search rows often leave it empty. |
| `channelUrl` | string | Channel URL | Channel link when available. Usually filled for channel inputs; search rows often leave it empty. |
| `source` | string | Source | Whether the Short came from a channel input (channel_shorts) or a keyword input (search). |
| `scrapedAt` | string | Scraped at | UTC collection timestamp for the row, not the upload time of the Short. |

## Sample preview

All 3 rows of the free sample, one column per line; personal contact columns removed and emails masked. [Full sample CSV](https://shop.opendata.best/samples/youtube-shorts-list.csv)

| Column | Row 1 | Row 2 | Row 3 |
|---|---|---|---|
| `videoId` | aCEoU4WyK8o | _P63NrBN49U | kpUH4moLcHg |
| `title` | Full Body Home Workout NO Equipment | My go to Full Body Workout. No equipment. Anywhere | HOME WORKOUT TO LOSE BELLY AND ARMS FAT FAST BY KIAT JUD DAI DANCE WORKOUT |
| `url` | https://www.youtube.com/shorts/aCEoU4WyK8o | https://www.youtube.com/shorts/_P63NrBN49U | https://www.youtube.com/shorts/kpUH4moLcHg |
| `viewCount` | 3300000 | 65000000 | 28000 |
| `viewCountText` | 3.3M views | 65M views | 28K views |
| `likeCount` |  |  |  |
| `thumbnailUrl` | https://i.ytimg.com/vi/aCEoU4WyK8o/frame0.jpg | https://i.ytimg.com/vi/_P63NrBN49U/frame0.jpg | https://i.ytimg.com/vi/kpUH4moLcHg/frame0.jpg |
| `accessibilityText` | Full Body Home Workout NO Equipment, 3.3 million views - play Short | My go to Full Body Workout. No equipment. Anywhere, 65 million views - play Sho… | HOME WORKOUT TO LOSE BELLY AND ARMS FAT FAST BY KIAT JUD DAI DANCE WORKOUT, 28 … |
| `channelName` |  |  |  |
| `channelId` |  |  |  |
| `channelUrl` |  |  |  |
| `source` | search | search | search |
| `scrapedAt` | 2026-11-26T00:06:47Z | 2026-11-26T00:06:47Z | 2026-11-26T00:06:47Z |
| `rowType` | short | short | short |
| `id` | aCEoU4WyK8o | _P63NrBN49U | kpUH4moLcHg |
| `gl` | US | US | US |
| `hl` | en | en | en |
| `engine` | curl_cffi+innertube | curl_cffi+innertube | curl_cffi+innertube |

Channel details can be empty in search results; view counts may come from rounded public labels, and video files are not downloaded.

## Use it from Claude and Gemini

Not on the OpenData MCP server yet; Claude and Gemini can run `lentic_clockss/youtube-shorts-scraper` through the [Apify MCP server](https://docs.apify.com/platform/integrations/mcp).

**Prompt to collect data**

```text
Use the OpenData MCP server to collect YouTube Shorts data. Request: Search terms: home workout; YouTube country: United States. Return up to 20 rows (one row per entity) as a table with these columns: videoId, title, url, viewCount, viewCountText, likeCount, thumbnailUrl, accessibilityText, channelName, channelId. Tell me how many rows were delivered and what they cost before showing them.
```

**Prompt to analyse the CSV**

```text
I attached a CSV export of YouTube Shorts (18 columns, one row per entity). Sort by view count to find the most-watched Shorts. Filter titles by a word to compare similar video topics. Compare numeric views with the displayed rounded counts. Use only the values in the file and point out empty columns instead of guessing. Note: Channel details can be empty in search results; view counts may come from rounded public labels, and video files are not downloaded.
```

## n8n, Clay and Make

All three run `lentic_clockss/youtube-shorts-scraper` with your Apify token; cap spending with `maxTotalChargeUsd`.

**Apify API**

```bash
curl -X POST "https://api.apify.com/v2/acts/lentic_clockss~youtube-shorts-scraper/run-sync-get-dataset-items?maxTotalChargeUsd=1" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"channelUrls": ["https://www.youtube.com/@YouTube"], "maxResults": 3}'
```

**n8n**: Apify node ([integration docs](https://docs.apify.com/platform/integrations/n8n)) → *Run an Actor and get dataset* → Actor `lentic_clockss/youtube-shorts-scraper` → paste the example input. Or the [n8n-nodes-opendata-actors](https://github.com/kaneliu120/n8n-nodes-opendata-actors) community node with *Max Total Charge (USD)* (`maxTotalChargeUsd`, default $1).

**Clay**: *Run Apify Actor* ([Clay × Apify](https://www.clay.com/integrations/data-provider/apify)); replace the `{{…}}` placeholder with a column reference.

```json
{
  "actorId": "lentic_clockss/youtube-shorts-scraper",
  "input": {
    "channelUrls": [
      "https://www.youtube.com/@YouTube"
    ],
    "maxResults": 3,
    "searchQueries": [
      "{{Search queries}}"
    ]
  }
}
```

**Make**: Apify *Run an Actor* ([integration docs](https://docs.apify.com/platform/integrations/make)) with *Run synchronously* → *Get Dataset Items* (`defaultDatasetId`) → Google Sheets / CRM.

## Pricing, billing and limits

- One delivered row = one billable unit on every channel. A confirmed empty result, an input error, a source failure or a timeout creates no billable rows.
- OpenData Shop: first 1,000 rows $5.00 per 1,000, additional rows $3.00 per 1,000, $1.00 minimum. Missing rows are credited to your account balance automatically ([refund policy](https://shop.opendata.best/pages/refund)).
- Apify: $0.001 per delivered row (Free plan) plus a $0.005 start event per GB of memory.

### How much does it cost to scrape YouTube Shorts?

The Actor uses pay-per-event pricing. The start event costs $0.005 per GB of memory, with a minimum of one event. At the default **1024 MB**, the start charge is **$0.005**. Each delivered Short row costs **$0.001**.

| Apify plan | Start at 1024 MB | Price per row | Price per 1,000 rows |
| --- | --- | --- | --- |
| Free | $0.005 | $0.001 | $1.00 |
| Starter | $0.005 | $0.0009 | $0.90 |
| Scale | $0.005 | $0.0008 | $0.80 |
| Business | $0.005 | $0.0007 | $0.70 |
| Platinum | $0.005 | $0.0007 | $0.70 |
| Diamond | $0.005 | $0.0007 | $0.70 |

Platform usage is included in these prices. There is no additional charge for an optional row type because this Actor only delivers Short rows.

- `maxResults` applies separately to each input and defaults to `70`. Larger requests are collected in parts; YouTube may supply fewer rows than requested.
- Free Apify plan runs are capped at **200 rows for the whole run**, with **10 runs of this Actor** allowed for free-plan users.
- The whole run stops at the **Maximum cost per run** you set in the run options, named `maxTotalChargeUsd` in the API. It is not an Actor input field.
- The Apify Free plan includes **$5.00** in monthly usage credit (about **4,999 rows** at `$0.001` per row across Free-plan runs capped at 200 rows per run).

Example: three queries returning five rows each produce 15 rows. At 1024 MB, the cost is `15 × $0.001 + $0.005 = $0.020` on the Free plan. If fewer rows are delivered, the row charge is lower; the start fee still applies.

### Limitations

- Enter up to 10 search terms or channel links or @handles, one per line; an empty YouTube country selects United States among 44 options.
- Results follow YouTube’s order, without view-count sorting or a Shorts-shelf filter on the form.
- Likes, long-form videos, video downloads and creator contact details are excluded, and no YouTube account is needed.
- You can order 1 to 100,000 rows, but fewer Shorts may match.

- Search results and channel pages do not guarantee complete historical coverage.
- Private, removed, or sign-in-only Shorts are not supported.
- Country and interface-language settings are not strict content filters.
- Likes and channel metadata are not available for every row; thumbnail dimensions are not guaranteed.
- View labels can be rounded, and missing or unparseable counts can appear as zero.
- No date-window filter, publication timestamp, historical engagement series, or guaranteed view-based ordering is provided.
- The HTTP endpoint currently provides discovery routes, not direct collection.
- A plain (not graceful) abort stops the run immediately and delivers nothing.

## FAQ

**What information is in the YouTube Shorts file?**

Each row describes a Short with its title, preview image and video link. You can compare numeric view counts alongside YouTube’s displayed wording, which can be rounded. Channel names and references are filled for channel orders but can be empty in search results. Video files are not downloaded. The sample on this page shows the exact column names.

**Can I get the Shorts of one YouTube creator?**

Yes. Paste up to 10 channel URLs or @handles, one per line, in Creator channels to get their recent Shorts, or enter up to 10 terms, one per line, in Search terms such as home workout. You can also choose one of 44 countries under YouTube country (United States when left empty). Results come in YouTube's own order; sort the file by view count to see the most watched first. No YouTube account is needed.

**Does the Shorts export cover long YouTube videos?**

No. It reads public YouTube Shorts only and delivers short-form figures: views, video IDs and links. Long-form videos are covered by the YouTube video research table in this shop. Creator contact details and video files are not included. An order can ask for 1 to 100,000 rows.

**How do I find viral YouTube Shorts in a niche?**

Order a search term for your niche, for example home workout shorts, then sort by view count to see which videos draw the most attention; channel details can be empty in search results. To follow one creator, order their channel's recent Shorts and repeat the order later to compare the counts.

**When will my YouTube Shorts file be delivered?**

Shorts are read from public YouTube pages after you pay, so view counts are those shown at collection time. Most orders arrive within 24–48 hours and every order within 72 hours of payment; you download the file from the order page. If the search shows fewer Shorts than you paid for, the amount for the missing rows is credited to your account balance automatically.

**Is it legal to scrape YouTube Shorts?**

This Actor collects public data. You are responsible for complying with applicable terms and data protection law. Public availability does not remove those obligations; processing personal data requires a lawful basis.

**Why did my run end as ABORTED?**

Runs no longer pause as ABORTED when the timeout is too short; they end SUCCEEDED with partial results, as described above. ABORTED means the run was aborted. Use Abort gracefully to keep the rows collected so far and get a cursor.

**How many results can I get?**

Request up to 5000 rows per input with maxResults . Actual delivery depends on available Shorts, the run cost limit, and free-plan limits. Two queries with maxResults: 3 request up to six rows, not three total.

**Why are some fields empty?**

YouTube does not expose every field on every result. Search rows often lack channel information. likeCount is null unless a source exposes it; viewCount is null when its label is missing or cannot be parsed — zero only means an explicit "No views" label.

**Do I need a YouTube API key or account?**

No YouTube API key or login is required. You need an Apify account to run the Actor and an Apify token for authenticated API calls.

**Does this include view count history?**

No. Each row is a snapshot. Schedule separate runs and compare videoId , scrapedAt , and counts yourself. scrapedAt is not the upload date.

**Can I search and collect channels in the same run?**

Yes. Fill both target lists. Keep videoId when merging exports so you can identify the same Short across inputs and runs. Do not assume the result order is a global ranking by views.

## Related social media & ads sources

- [Douban Films, Books & Music | Ratings, Genres & Synopses](douban-com.md)
- [Facebook Ad Library Public Ads Database](facebook-com.md)
- [Google Ads Transparency Creatives | Headlines & Formats](google-ads-transparency-vn.md)
- [Hacker News feed | Ask, Show, Jobs](hackernews-com.md)
- [IMDb Film & TV Titles | Ratings, Votes, Genres & Cast](imdb-com.md)
- [Nextdoor Local Businesses | Phones, Addresses & Categories](nextdoor-com.md)
- [Public Telegram Channel Posts | Views, Forwards & Reactions](telegram-com.md)
- [Reddit posts | subreddit and score](reddit-com.md)
- [TikTok Ad Creative Intelligence & Commercial Library](tiktok-ads-com.md)
- [TikTok Hashtag Videos | Plays, Likes & Sound Titles](tiktok-com.md)
- [YouTube Videos | Views, Length & Channels](youtube-research-scraper.md)

_Generated 2026-11-30 from the live shop catalog, the Actor schemas and README, and the channel configs. Every link returned HTTP 200 when generated._
