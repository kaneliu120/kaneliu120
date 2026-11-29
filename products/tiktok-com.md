# TikTok Hashtag Videos | Plays, Likes & Sound Titles

**TikTok 话题标签视频｜播放量、点赞与配乐名称**

Social media & ads / 社媒与广告 · Source: pages and data you supply · Full web page: [https://kaneliu120.github.io/datasets/tiktok-com/](https://kaneliu120.github.io/datasets/tiktok-com/)

A spreadsheet of public TikTok videos for the hashtags you name, one row per video with its engagement counts.

| | |
|---|---|
| Coverage | Extract public TikTok videos, user profiles, hashtag feeds, search results, and available comments with engagement counts, bios, and media links. Export structured JSON, CSV, or Excel for social analytics, APIs, and AI agents via MCP. |
| Collection modes | Auto (infer from the fields you fill) (`auto`), Hashtag videos (`hashtag`), Creator videos and available profile data (`user`), Search results (`search`), Specific video URLs (`video`), Profile metadata only (`profile`) |
| Row contract | 1 row = 1 entity. Each row is one public TikTok video for up to 10 hashtags you enter without #, one per line. |
| Output fields | 52 documented; free sample has 11 columns |
| Order size | 1–70 rows per shop order (default 200) |

## Where to get it

| Channel | Link |
|---|---|
| OpenData Shop | [Order as CSV or Excel (English product page)](https://shop.opendata.best/products/tiktok-topic-heat) |
| OpenData Shop | [中文商品页](https://shop.opendata.best/products/tiktok-topic-heat?lang=zh) |
| Free sample | [Online sample preview](https://shop.opendata.best/samples/tiktok-topic-heat) |
| Free sample | [Download the sample CSV (no login)](https://shop.opendata.best/samples/tiktok-topic-heat.csv) |
| Apify Store | [Apify Actor tiktok-scraper](https://apify.com/lentic_clockss/tiktok-scraper) |
| n8n | [n8n-nodes-opendata-actors (OpenData Catalog node, source tiktok-com)](https://www.npmjs.com/package/n8n-nodes-opendata-actors) |
| Wiki | [Encyclopedia article for this Actor / Worker](https://kaneliu120.github.io/wiki/actors/tiktok-com/) |
| Wiki | [Directory of all public Apify Actors and Workers](https://kaneliu120.github.io/wiki/apify-actors/) |
| Hugging Face | [Sample CSV on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/samples/tiktok-topic-heat.csv) |
| Hugging Face | [Product documentation on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/products/tiktok-com.md) |
| Web page | [https://kaneliu120.github.io/datasets/tiktok-com/](https://kaneliu120.github.io/datasets/tiktok-com/) |

## Overview

You get a file with one row per public TikTok video, read from the hashtag pages you choose without a TikTok account.

You can read captions and hashtags, compare video lengths and posting times, and open video links. Plays, likes, comments, shares and saves show audience response. Sound titles and artists help you find recurring audio. Creator names, follower counts and video counts let you compare accounts. Public biographies may include phone numbers or emails if the creator has published them.

### What the file contains

- **Videos and topics.** You can read captions and hashtags, compare video lengths and posting times, and open links to the videos.
- **Audience response.** You can compare plays, likes, comments, shares and saves to find videos that draw more responses.
- **Sounds and creators.** You get sound titles and artists alongside creator names, follower counts and total video counts.
- **Public creator biographies.** You get public creator biographies, including any phone numbers or email addresses the creator has published there.

### What does TikTok Scraper do?

TikTok Scraper collects publicly available content from tiktok.com. Results depend on what TikTok makes available for each input; the Actor does not promise every post or every field, nor coverage in a particular market.

- **Creator videos (`user`)**: enter `profiles` to request a creator's videos; available profile rows may also be returned.
- **Profile only (`profile`)**: enter `profiles` for public profile metadata without requesting posts.
- **Hashtags (`hashtag`)**: enter `hashtags` for tagged videos.
- **Search (`search`)**: enter `keywords` for matching videos.
- **Specific videos (`video`)**: enter `videoUrls` for individual video details.
- **Comments**: `includeComments` is off by default. Available comments become separate rows, billed at the same price as video and profile rows.

### What data can you extract from TikTok?

The `_type` field distinguishes video, profile and comment rows; fields vary by row type and availability.

#### Video rows

| Field | Description | Example |
| --- | --- | --- |
| `_type` | Row type | `video` |
| `videoId` | TikTok video identifier | `7352941836204917025` |
| `videoUrl` | Link to the video page | `https://www.tiktok.com/@example/video/7352941836204917025` |
| `description` | Video caption | `A cooking idea #recipe` |
| `author` | Creator's username | `example` |
| `playCount` | Reported views | `12000` |
| `likeCount` | Reported likes | `850` |
| `commentCount` | Reported comment count, not collected comment rows | `45` |
| `shareCount` | Reported shares | `30` |
| `collectCount` | Reported saves | `120` |
| `duration` | Duration in seconds | `42` |
| `hashtags` | Tags attached to the video | `["recipe"]` |
| `playUrl` | Source media link, which may expire | `https://example.com/video.mp4` |
| `downloadUrl` | Saved file link after a successful download | `https://api.apify.com/v2/key-value-stores/STORE_ID/records/video_7352941836204917025.mp4` |

Video rows can also contain `authorName`, `authorVerified`, `coverUrl`, `width`, `height`, `musicTitle`, `musicAuthor`, `createTime` and `scrapedAt`.

#### Profile rows

| Field | Description | Example |
| --- | --- | --- |
| `_type` | Row type, also used in profile-only mode | `user` |
| `uniqueId` | TikTok username | `example` |
| `nickname` | Public display name | `Jane Doe` |
| `signature` | Profile bio | `Cooking ideas` |
| `followerCount` | Reported followers | `12000` |
| `followingCount` | Reported accounts followed | `150` |
| `heartCount` | Total profile likes | `45000` |
| `videoCount` | Reported number of videos | `85` |
| `profileUrl` | Public profile link | `https://www.tiktok.com/@example` |
| `web` | Website and social links when available | `{"website":"https://example.com","socials":[]}` |

Profile rows may include `verified` and `avatar`. A limited profile response can have `metadataOnly: true` and omit statistics. Public contact fields such as `phones` and `emails` can be empty; `leadAbsences` explains missing contact details. A public handle is not proof of a legal name or company identity.

#### Comment rows

| Field | Description | Example |
| --- | --- | --- |
| `_type` | Row type | `comment` |
| `commentId` | Comment identifier | `7352941836204917001` |
| `videoId` | Parent video identifier when supplied | `7352941836204917025` |
| `text` | Comment text | `Thanks for sharing` |
| `author` | Commenter's public username | `example` |
| `replyCount` | Reported reply count, not collected replies | `2` |

Comment rows can also contain `authorName`, `likeCount`, `createTime` and `scrapedAt`.

### How to scrape TikTok

1. Open TikTok Scraper in Apify Console. A free Apify account is enough to try it.
2. Leave `mode` on `auto` and fill one target list, such as `profiles`.
3. Set `maxResults` to 5 for your first run.
4. Click **Start** and wait for completion.
5. Open the dataset and download JSON, CSV or Excel, or read rows through the API.

An empty input (`{}`) starts an example run for the sample profile `openai`, using `user` mode and at most 3 rows. It uses the normal pricing, not a separate free preview. Filling one target list selects its mode automatically; profile-only collection requires `mode: "profile"`.

#### Creator videos

Fill `profiles` with usernames or profile URLs. Automatic mode selects `user`. Profile rows and video rows share the limit. If posts are unavailable, available profile rows can still be saved; check `RUN_SUMMARY` and the status message for missing videos.

#### Profile only

Set `mode` to `profile` and fill `profiles`. This requests one profile row per available account, without posts. Increasing the row limit does not create extra profile rows.

#### Hashtag videos

Fill `hashtags` with tags such as `travel`, without `#`. Availability can differ from profile collection; the requested feed may return no usable rows.

#### Keyword search

Fill `keywords` with search phrases such as `cooking tips`. The input has no date filter or country selector. Results are not a complete catalogue of matching TikTok videos.

#### Specific videos

Fill `videoUrls` with full TikTok video-page URLs. Duplicate video targets are collected once. Without comments, one available video yields one video row. Enable `downloadVideos` to attempt saving its media file.

### What you can do with it

- Compare likes with plays to find videos with more audience response.
- Filter by posting date to keep only recent videos.
- Count videos by sound title to spot recurring audio.

### Why use this TikTok scraper?

- **Pay per delivered row.** Video, profile and comment rows use the same price.
- **Keep delivered results.** A run that reaches its timeout delivers the rows collected so far and gives you a cursor to continue. A missing target does not erase other delivered rows.
- **Understand missing data.** Unavailable counts can be null or omitted; missing videos are reported rather than treated as proof of an empty account.
- **Several inputs per run.** Submit multiple targets of the same mode, with a limit for each.
- **No setup.** No proxies, TikTok account or cookies needed.

## 中文说明

最多填写 10 个话题标签，不带 #，每行一个；每条是对应的一条 TikTok 公开视频。你可以比较文案、播放、点赞和其他互动数量，以及配乐名称和创作者活跃情况。

你会得到一份文件，每条是一条 TikTok 公开视频，来自所选话题标签页面，无需 TikTok 账户。

你可以阅读文案和话题标签，比较视频时长和发布时间，并打开视频链接。播放、点赞、评论、分享和收藏数反映观众反馈。配乐名称和艺人方便找出反复出现的音频。创作者名称、粉丝数和视频数方便比较账户。若创作者公开了电话或邮箱，公开简介中也可能包含这些信息。

- **视频与话题**：可阅读文案和话题标签，比较视频时长及发布时间，并打开视频链接。
- **观众互动**：可比较播放、点赞、评论、分享和收藏数，找出互动更多的视频。
- **配乐与创作者**：包含配乐名称、艺人，以及创作者名称、粉丝数和视频总数。
- **创作者公开简介**：包含创作者公开简介，以及他们在简介中公布的任何电话或邮箱。

**用法**

- 对照点赞数和播放量，找出观众互动更多的视频。
- 按发布日期筛选，只保留近期视频。
- 按配乐名称统计视频数，找出反复出现的音频。

**限制**

- 最多填写 10 个不带 # 的话题标签，每行一个；不接受用户名、搜索词和视频链接。
- 每单最多包含 70 条公开自然发布的视频，无需登录 TikTok。
- 不含视频下载、会过期的视频流链接和 TikTok Ads Creative Center 的付费信息。

## Input parameters

All 15 parameters of the Apify Actor `lentic_clockss/tiktok-scraper` (from its input schema).

| Parameter | Title | Type | Default / allowed | What it does |
|---|---|---|---|---|
| `mode` | Scrape mode | string | default `"auto"`; one of `auto`, `hashtag`, `user`, `search`, `video`, `profile` | Choose what to collect. Auto sorts TikTok links into target lists, then prefers videos, profiles, hashtags and keywords. |
| `profiles` | User profiles | array | — | TikTok usernames or profile URLs. Use user mode for available creator videos and profile rows, or profile mode for metadata without posts; missing videos are noted in RUN_SUMMARY. |
| `hashtags` | Hashtags | array | — | Hashtags without #. Select hashtag mode, or leave mode on Auto and fill only this list. |
| `keywords` | Search keywords | array | — | Search phrases for matching TikTok videos. Select search mode, or leave mode on Auto and fill only this list. |
| `videoUrls` | Video URLs | array | — | Full TikTok video-page URLs for individual video details. Turn on includeComments to request available comments as separate billed rows. |
| `startUrls` | Start URLs (optional) | array | — | TikTok profile, /tag/, /search?q= or /video/ URLs, sorted into their matching target lists. If the selected mode has no matching targets, the Actor selects one from the available targets. |
| `maxResults` | Max results per input | integer | default `70`; 1–1000 | Maximum rows per profile, hashtag, keyword or video URL (1-1,000); all row types share this limit and the run stops at your maximum total charge. Free-plan users can receive up to 200 rows per run and use this Actor 10 times. |
| `includeComments` | Include comment rows | boolean | default `false` | Include available comments as separate billed rows, off by default. Comments share the per-input limit and the spending limit for the whole run; complete comment or reply coverage is not guaranteed. |
| `enrichDetails` | Include public profile details | boolean | default `true` | Include available public identity, bio links and contact details on returned rows. Missing contact details may be empty and accompanied by an explanation. |
| `downloadVideos` | Download videos | boolean | default `false` | Attempt to save video files to the run's key-value store and add downloadUrl after successful downloads. Files over 50 MiB are skipped; downloads can take extra time and are not guaranteed. |
| `maxScrolls` | Max scroll actions | integer | default `15`; 1–50 | Content-loading limit, from 1 to 50. A larger value can take longer but does not guarantee more rows. |
| `pageTimeout` | Page timeout (seconds) | integer | default `120`; 60–300 | Time allowed for a page to load, from 60 to 300 seconds. This is separate from the timeout for the whole run. |
| `resultsPerPage` | Results per input (alias) | integer | 1–1000 | Alternative name for maxResults. When supplied, it overrides the per-input row limit. |
| `workerBaseUrl` | Developer testing URL | string | default `""` | Leave empty. Used only by the developer for testing. |
| `cursor` | Continue from cursor | string | — | Continue a run that stopped at its time limit or was aborted gracefully: paste RUN_SUMMARY.nextCursor from that run and keep the rest of the input the same. A cursor works once and is valid for 6 hours. Usually leave empty. |

### Example input

**Example input**

```json
{
  "mode": "user",
  "profiles": [
    "openai"
  ],
  "maxResults": 5
}
```

**Example input**

```json
{
  "mode": "profile",
  "profiles": [
    "openai"
  ],
  "maxResults": 1
}
```

**Example input**

```json
{
  "mode": "hashtag",
  "hashtags": [
    "travel"
  ],
  "maxResults": 5
}
```

## Output fields

| Field | Type | Title | Description |
|---|---|---|---|
| `_type` | string | Row type | Row type: video, user for a profile, or comment when includeComments is enabled and comments are available. |
| `videoId` | string | Video ID |  |
| `videoUrl` | string | Video URL |  |
| `description` | string | Description |  |
| `author` | string | Author username |  |
| `authorName` | string | Author display name |  |
| `authorAvatar` | string | Author avatar |  |
| `authorVerified` | boolean | Author verified |  |
| `authorFollowerCount` | integer \| null | Author follower count |  |
| `authorVideoCount` | integer \| null | Author video count |  |
| `authorHeartCount` | integer \| null | Author heart count |  |
| `coverUrl` | string | Cover URL |  |
| `playUrl` | string | Playable video URL |  |
| `downloadUrl` | string | Downloaded video URL | Link to a video file saved in the run's key-value store after a successful download with downloadVideos enabled. |
| `playCount` | integer \| null | Play count |  |
| `likeCount` | integer \| null | Like count |  |
| `commentCount` | integer \| null | Comment count |  |
| `shareCount` | integer \| null | Share count |  |
| `collectCount` | integer \| null | Save count |  |
| `hashtags` | array | Hashtags |  |
| `location` | string | Location |  |
| `createTime` | integer \| string \| null | Creation time |  |
| `duration` | integer \| null | Duration |  |
| `width` | integer \| null | Video width |  |
| `height` | integer \| null | Video height |  |
| `musicTitle` | string | Music title |  |
| `musicAuthor` | string | Music author |  |
| `userId` | string | User ID |  |
| `uniqueId` | string | Username |  |
| `nickname` | string | Nickname |  |
| `signature` | string | Profile bio |  |
| `avatar` | string | Profile avatar |  |
| `verified` | boolean | Verified |  |
| `followerCount` | integer \| null | Follower count |  |
| `followingCount` | integer \| null | Following count |  |
| `heartCount` | integer \| null | Total profile likes |  |
| `videoCount` | integer \| null | Video count |  |
| `profileUrl` | string | Profile URL |  |
| `commentId` | string | Comment ID |  |
| `text` | string | Comment text |  |
| `replyCount` | integer \| null | Reply count |  |
| `phones` | array | Phones |  |
| `emails` | array | Emails |  |
| `address` | object \| null | Address |  |
| `geo` | object \| null | Coordinates |  |
| `person` | object \| null | Person |  |
| `org` | object \| null | Organization |  |
| `web` | object \| null | Website and social links |  |
| `leadSource` | string \| null | Lead source |  |
| `leadReveal` | string \| null | Contact visibility |  |
| `leadAbsences` | object \| null | Missing contact details |  |
| `scrapedAt` | string | Scraped at |  |

## Sample preview

All 2 rows of the free sample, one column per line; personal contact columns removed and emails masked. [Full sample CSV](https://shop.opendata.best/samples/tiktok-topic-heat.csv)

| Column | Row 1 | Row 2 |
|---|---|---|
| `videoId` | 7123456789012345678 | 7123456789012345679 |
| `description` | skincare routine tip | homechef dinner idea |
| `playCount` | 1200000 | 540000 |
| `likeCount` | 84000 | 31000 |
| `commentCount` | 2100 | 980 |
| `shareCount` | 6400 | 1900 |
| `collectCount` | 3100 | 1200 |
| `hashtags` | skincare, routine | homechef, dinner |
| `duration` | 18 | 24 |
| `musicTitle` | original sound - glowlab | original sound - weeknightpan |
| `videoUrl` | https://www.tiktok.com/@glowlab/video/7123456789012345678 | https://www.tiktok.com/@weeknightpan/video/7123456789012345679 |

Audience response details and links only; video downloads, expiring stream links and paid TikTok Ads Creative Center information are excluded.

## Use it from Claude and Gemini

Not on the OpenData MCP server yet; Claude and Gemini can run `lentic_clockss/tiktok-scraper` through the [Apify MCP server](https://docs.apify.com/platform/integrations/mcp).

**Prompt to collect data**

```text
Use the OpenData MCP server to collect TikTok Hashtag Videos data. Request: Hashtags, one per line, without #: homeworkout. Return up to 20 rows (one row per entity) as a table with these columns: videoId, description, author, authorName, playCount, likeCount, commentCount, shareCount, collectCount, hashtags. Tell me how many rows were delivered and what they cost before showing them.
```

**Prompt to analyse the CSV**

```text
I attached a CSV export of TikTok Hashtag Videos (11 columns, one row per entity). Compare likes with plays to find videos with more audience response. Filter by posting date to keep only recent videos. Count videos by sound title to spot recurring audio. Use only the values in the file and point out empty columns instead of guessing. Note: Audience response details and links only; video downloads, expiring stream links and paid TikTok Ads Creative Center information are excluded.
```

## n8n, Clay and Make

All three run `lentic_clockss/tiktok-scraper` with your Apify token; cap spending with `maxTotalChargeUsd`.

**Apify API**

```bash
curl -X POST "https://api.apify.com/v2/acts/lentic_clockss~tiktok-scraper/run-sync-get-dataset-items?maxTotalChargeUsd=1" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"mode": "user", "profiles": ["openai"], "maxResults": 5}'
```

**n8n**: Apify node ([integration docs](https://docs.apify.com/platform/integrations/n8n)) → *Run an Actor and get dataset* → Actor `lentic_clockss/tiktok-scraper` → paste the example input. Or the [n8n-nodes-opendata-actors](https://github.com/kaneliu120/n8n-nodes-opendata-actors) community node with *Max Total Charge (USD)* (`maxTotalChargeUsd`, default $1).

**Clay**: *Run Apify Actor* ([Clay × Apify](https://www.clay.com/integrations/data-provider/apify)); replace the `{{…}}` placeholder with a column reference.

```json
{
  "actorId": "lentic_clockss/tiktok-scraper",
  "input": {
    "mode": "user",
    "profiles": [
      "{{User profiles}}"
    ],
    "maxResults": 5
  }
}
```

**Make**: Apify *Run an Actor* ([integration docs](https://docs.apify.com/platform/integrations/make)) with *Run synchronously* → *Get Dataset Items* (`defaultDatasetId`) → Google Sheets / CRM.

## Pricing, billing and limits

- One delivered row = one billable unit on every channel. A confirmed empty result, an input error, a source failure or a timeout creates no billable rows.
- OpenData Shop: first 1,000 rows $5.00 per 1,000, additional rows $3.00 per 1,000, $1.00 minimum. Missing rows are credited to your account balance automatically ([refund policy](https://shop.opendata.best/pages/refund)).
- Apify: $0.002 per delivered row (Free plan) plus a $0.0001 start event per GB of memory.

### How much does it cost to scrape TikTok?

The Actor uses pay-per-event pricing. Each delivered row costs $0.002. The start event costs $0.00005 per GB of allocated memory, with a minimum of one event. At the default 1024 MB, one start costs $0.00005. Platform usage is included in these prices.

| Apify plan | Price per row | Price per 1,000 rows |
| --- | --- | --- |
| Free | $0.002 | $2.00 |
| Starter | $0.0018 | $1.80 |
| Scale | $0.0016 | $1.60 |
| Business | $0.0014 | $1.40 |
| Platinum | $0.0014 | $1.40 |
| Diamond | $0.0014 | $1.40 |

- `maxResults` applies to each input: default 70, maximum 1,000. All row types share that allowance; it is not a promised result count.
- The Free plan allows up to 200 rows per run and 10 total runs of this Actor (developer-set limits; paid plans have no 10-run cap).
- The whole run is bounded by **Maximum cost per run** (`maxTotalChargeUsd` in the API). A smaller spending allowance reduces the rows delivered.
- The Apify Free plan includes **$5.00** in monthly usage credit (about **2,499 rows** at `$0.002` per row).

Example: 3 inputs delivering 5 rows each produce 15 rows. At 1024 MB, one start plus those rows costs `15 × $0.002 + $0.00005 = $0.03005` on the Free plan. Enabling comments does not create a separate free allowance.

### Limitations

- Enter up to 10 hashtags without #, one per line; usernames, search terms and video links are not accepted.
- One order holds up to 70 rows of public organic videos, without a TikTok login.
- Video downloads, expiring stream links and paid TikTok Ads Creative Center information are excluded.

- Private accounts, login-only content and complete historical coverage are not supported.
- Search, hashtag feeds and creator posts may be unavailable even when a profile or direct video works. No usable rows can mean a failed run, not zero matching content.
- No country, date-range or guaranteed ranking filter is offered.
- Contact details are limited to available public information; a location label is not a verified address.
- Downloads depend on an available media link. Retain your own copy if long-term access matters.
- A plain (not graceful) abort stops the run immediately and delivers nothing.

## FAQ

**What information is in the TikTok hashtag file?**

Each row describes a public video with its caption, hashtags, length, posting time and link. You can compare plays, likes, comments, shares and saves. Sound titles and artists help you compare audio choices. Creator names, follower counts and total video counts put each video’s response in context.

**What do I enter to order TikTok videos by hashtag?**

Enter up to 10 hashtags without #, one per line, as they appear in a TikTok link such as tiktok.com/tag/homeworkout, and choose the row count. Usernames, search terms and video links cannot be entered in this product. No TikTok login is needed.

**How many TikTok videos can one order include?**

One order holds up to 70 rows. The file covers public organic video posts with engagement counts, captions, sound titles and links, plus each creator's public name, bio and any phone number or email address the bio shows. Video files are not downloaded, since their stream links expire quickly, and paid ad data from the TikTok Ads Creative Center is not covered by this product.

**How do I find TikTok hooks that perform in my niche?**

Order a hashtag such as homeworkout and sort by plays, then compare likes with plays to find videos that draw responses. Compare sound titles to spot recurring audio and filter by posting date to keep recent posts. Group by creator to compare video responses alongside follower counts.

**When does a TikTok hashtag order arrive?**

The videos and their counts are read from public TikTok pages after payment, so plays and likes are those shown at collection time. Most orders arrive within 24–48 hours and all within 72 hours of payment; download the file from the order page. If the hashtag yields fewer videos than you paid for, the amount for the missing rows is credited to your account balance automatically.

**Is it legal to scrape TikTok?**

This Actor targets public data, not private accounts. You are responsible for TikTok's terms, applicable data protection law and a lawful basis for processing personal data.

**Why did my run end as ABORTED?**

Runs no longer pause as ABORTED when the timeout is too short; they end SUCCEEDED with partial results, as described above. ABORTED means the run was aborted. Use Abort gracefully to keep the rows collected so far and get a cursor.

**How many results can I get?**

Up to maxResults rows per input, subject to availability, spending limits and the Free-plan cap. A profile-only input normally yields one row, even with a larger limit.

**Why are some fields empty?**

TikTok may not expose a statistic, contact detail or media link. Missing counts can be null or omitted. metadataOnly: true identifies a limited profile response; an absent count should not be read as zero.

**Why do `leadAbsences` reasons look different from earlier runs?**

From 12 November 2026 the reasons are English codes. Update filters to match: Earlier label (JSON-escaped) Fields New value "\u672c\u7ad9\u65e0\uff08\u5f53\u524d profile \u6837\u672c\uff09" address , phones , emails on profile rows not_verified (not in the profile samples checked) "\u672a\u9a8c\u8bc1\uff08oembed \u4e0d\u5305\u542b\u7b80\u4ecb\uff09" phones , emails on metadataOnly: true profile rows not_verified (oembed has no bio) "\u672c\u7ad9\u65e0\uff08\u5f53\u524d video detail \u6837\u672c\uff09" address , phones , emails on video rows not_verified (not in the video detail samples checked) "\u672a\u9a8c\u8bc1\uff08locationCreated \u4e0d\u662f\u5750\u6807\uff09" geo on video rows not_verified (locationCreated is not a coordinate) "\u672a\u63d0\u4f9b\u6709\u6548\u7684\u975e\u793e\u4ea4\u7f51\u7ad9\u94fe\u63a5\uff08web.website\uff09" web on profile and video rows not_verified (no valid non-social website link in the profile bio) "\u672a\u9a8c\u8bc1" all remaining fields on every row type not_verified "\u672a\u9a8c\u8bc1\uff08 \uff09" a field that came with no reason not_verified ( ) , same English note None of these codes means TikTok lacks the value; no row says Not on source .

**Can I collect profiles without videos?**

Yes. Use mode: "profile" with profiles . Automatic profile input instead selects user , which requests creator videos and may return profile rows.

**Can I download video files?**

Set downloadVideos to true . Successful downloads add downloadUrl without another dataset row. Files over 50 MiB are skipped. Download success and permanent storage are not guaranteed.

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
- [YouTube Shorts | Views, Channels & Video Links](youtube-shorts-scraper.md)
- [YouTube Videos | Views, Length & Channels](youtube-research-scraper.md)

_Generated 2026-11-30 from the live shop catalog, the Actor schemas and README, and the channel configs. Every link returned HTTP 200 when generated._
