# Public Telegram Channel Posts | Views, Forwards & Reactions

**Telegram 公开频道帖子导出｜浏览量、转发与表情回应**

Social media & ads / 社媒与广告 · Source: t.me · Full web page: [https://kaneliu120.github.io/datasets/telegram-com/](https://kaneliu120.github.io/datasets/telegram-com/)

A spreadsheet of the newest posts from public Telegram channels you name, collected from t.me pages.

| | |
|---|---|
| Coverage | Public Telegram channel posts, channel profiles, view counts, reactions, links and search results, one row per entity. |
| Collection modes | Channel posts (newest first) (`posts`), Channel profile and counters (`profile`), Single posts by link (`post`), Group members (needs account session) (`members`), Keyword search across public channels (needs account session) (`search`), Comments under a post (needs account session) (`comments`) |
| Row contract | 1 row = 1 entity. Each row is one public Telegram post, with its text, posting time and response counts. |
| Output fields | 59 documented; free sample has 12 columns |
| Order size | 1–7,000 rows per shop order (default 200) |

## Where to get it

| Channel | Link |
|---|---|
| OpenData Shop | [Order as CSV or Excel (English product page)](https://shop.opendata.best/products/telegram-channel-posts) |
| OpenData Shop | [中文商品页](https://shop.opendata.best/products/telegram-channel-posts?lang=zh) |
| Free sample | [Online sample preview](https://shop.opendata.best/samples/telegram-channel-posts) |
| Free sample | [Download the sample CSV (no login)](https://shop.opendata.best/samples/telegram-channel-posts.csv) |
| Claude | [Connect Claude to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-claude) |
| Gemini | [Connect Gemini CLI to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-gemini) |
| MCP gateway | [OpenAPI description of this source's MCP tool](https://ai.opendata.best/s/telegram-com/openapi.json) |
| Apify Store | [Apify Actor telegram-channel-scraper](https://apify.com/lentic_clockss/telegram-channel-scraper) |
| x402 (USDC on Base) | [OpenAPI description, pay per row without an account](https://x402.opendata.best/s/telegram-com/openapi.json) |
| RapidAPI | [RapidAPI listing (Media and Community Data team)](https://rapidapi.com/opendata-best-media-and-community-data/api/telegram-public-channels-and-posts-data) |
| n8n | [n8n-nodes-opendata-actors (OpenData Catalog node, source telegram-com)](https://www.npmjs.com/package/n8n-nodes-opendata-actors) |
| Wiki | [Encyclopedia article for this Actor / Worker](https://kaneliu120.github.io/wiki/actors/telegram-com/) |
| Wiki | [Directory of all public Apify Actors and Workers](https://kaneliu120.github.io/wiki/apify-actors/) |
| Hugging Face | [Sample CSV on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/samples/telegram-channel-posts.csv) |
| Hugging Face | [Product documentation on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/products/telegram-com.md) |
| Web page | [https://kaneliu120.github.io/datasets/telegram-com/](https://kaneliu120.github.io/datasets/telegram-com/) |

MCP endpoint for this source: `https://ai.opendata.best/s/telegram-com/mcp` · all sources: `https://ai.opendata.best/mcp` (MCP clients only).

x402 pay-per-call endpoint: `https://x402.opendata.best/s/telegram-com/v1/search` (402 quote, USDC on Base).

## Overview

You get a file with one row per public Telegram post, newest first, read from the t.me channels or groups you choose.

You can read post text and links, see posting times and identify the channel. A signer appears if the channel signs its posts. Views, forwards, reply counts and reactions help you compare responses. Media types and counts describe attachments, while forwarding details identify the original source. Rounded public view counts are marked as approximate.

The file covers public channels and groups on t.me without a Telegram account.

### What the file contains

- **Posts and their sources.** You can read post text, see its channel and posting time, and identify signers and forwarded sources when provided.
- **Views and responses.** You can compare views, forwards, reply counts and reactions, with rounded view counts marked as approximate.
- **Media and post links.** You get media types and attachment counts alongside post and included links, but media files are not downloaded.

### What does Telegram Channel Scraper do?

Telegram Channel Scraper collects public data from `t.me`. It reads public channels and groups only. It does not read private chats, private groups or invite-only channels, it does not download media files and it does not send messages.

- **Channel posts (`posts`)**: the newest posts of each channel in `channels`, newest first.
- **Channel profile (`profile`)**: one row per channel with title, description, subscribers and counters.
- **Single posts (`post`)**: one row per link in `postUrls`.
- **Group members (`members`)**: members of a public group. Needs an account session.
- **Keyword search (`search`)**: posts that match each keyword in `searchQueries`, across public channels. Needs an account session.
- **Comments (`comments`)**: comments under each post in `postUrls`. Needs an account session.

The three modes marked "needs an account session" can be temporarily unavailable. When that happens the run fails at once with the error `AUTH_SESSION_UNAVAILABLE` and no row is charged. The `posts`, `profile` and `post` modes work from the public pages and do not depend on a session.

Telegram shows rounded counters on public pages, such as `455K` views. The Actor keeps the number it can read in `views` and the text Telegram showed in `viewsDisplay`, and sets `viewsApprox` to `true` when the number was expanded from a rounded value. Turn on `exactCounts` to replace rounded view counts with exact numbers for posts. This uses an account session.

### What data can you extract from Telegram?

Every row has a `rowType` and an `id`. Fields the source does not show stay `null`. These are the most useful fields; the dataset schema lists all of them.

#### Post rows (`channel_post`)

| Field | Description | Example |
| --- | --- | --- |
| `channel` | Channel username | `durov` |
| `postId` | Post number inside the channel | `553` |
| `url` | Link to the post | `https://t.me/durov/553` |
| `publishedAt` | Publication time | `2026-03-14T09:30:00+00:00` |
| `text` | Post text | `Example post text` |
| `links` | Links found in the post | `["https://example.com"]` |
| `views` | View count | `455000` |
| `viewsDisplay` | View count as Telegram showed it | `455K` |
| `viewsApprox` | `true` when `views` was expanded from a rounded value | `true` |
| `forwards` | Forward count | `1200` |
| `repliesCount` | Number of replies, when comments are enabled | `300` |
| `reactions` | List of reactions with `emoji` and `count` | `[{"emoji":"👍","count":5200}]` |
| `mediaType` | Kind of attached media | `photo` |
| `mediaCount` | Number of attached media items | `1` |
| `forwardedFrom` | Original source of a forwarded post: `{name, url}` | `{"name": "Telegram", "url": "https://t.me/telegram"}` |

#### Profile rows (`channel_profile`)

| Field | Description | Example |
| --- | --- | --- |
| `username` | Channel username | `durov` |
| `title` | Channel title | `Example Channel` |
| `about` | Channel description | `Example description` |
| `subscribers` | Subscriber count | `7000000` |
| `subscribersDisplay` | Subscriber count as Telegram showed it | `7M` |
| `verified` | Verified badge | `true` |
| `photosCount` | Number of photos | `250` |
| `videosCount` | Number of videos | `80` |
| `linksCount` | Number of shared links | `120` |
| `linkedChatId` | Linked discussion group, when there is one | `null` |

#### Member rows (`participant`)

| Field | Description | Example |
| --- | --- | --- |
| `channel` | Group username | `examplegroup` |
| `userId` | Numeric user ID | `1000001` |
| `username` | Public username, when set | `example_user` |
| `firstName` | First name | `Jane` |
| `isBot` | Whether the member is a bot | `false` |
| `lastSeen` | Last-seen status shown by Telegram | `recently` |
| `role` | Role in the group | `member` |

#### Search rows (`search_hit`) and comment rows (`comment`)

| Field | Description | Example |
| --- | --- | --- |
| `query` | Keyword that matched (search rows) | `example keyword` |
| `channelTitle` | Title of the channel with the match (search rows) | `Example Channel` |
| `commentId` | Comment number (comment rows) | `42` |
| `authorName` | Display name of the commenter (comment rows) | `Jane Doe` |
| `authorUsername` | Username of the commenter (comment rows) | `example_user` |
| `replyToCommentId` | Comment this one replies to (comment rows) | `null` |

### How to scrape Telegram

1. Open Telegram Channel Scraper in Apify Console (a free Apify account is enough to try it).
2. Fill one target field, for example `channels`. Leave everything else as it is.
3. Set `maxResults` to a small number such as `3` for your first run.
4. Click **Start** and wait for the run to finish.
5. Download the results as JSON, CSV, Excel or another format, or read them through the API.

An empty input starts an example run for the channel `durov` in `posts` mode, limited to 3 rows, so you can see the output format before you spend anything. Fill one target field and the Actor picks the mode by itself: `postUrls` selects `post`, `searchQueries` selects `search` and `channels` selects `posts`. If you fill several target fields, `postUrls` wins over `searchQueries`, and `searchQueries` wins over `channels`.

#### Channel posts

Set `mode` to `posts` and list public channels in `channels`. You can write `durov`, `@durov`, `https://t.me/durov` or `t.me/s/durov`. Each channel has its own `maxResults` allowance.

#### Channel profile

Set `mode` to `profile` and list channels in `channels`. You get one `channel_profile` row per channel.

#### Single posts

Set `mode` to `post` and list links such as `https://t.me/durov/553` in `postUrls`.

#### Group members

Set `mode` to `members` and list public groups in `channels`. Needs an account session.

#### Keyword search

Set `mode` to `search` and list keywords in `searchQueries`. Each keyword is searched across public channels. Needs an account session.

#### Comments

Set `mode` to `comments` and list post links in `postUrls`. You get the comments under each post. Needs an account session.

### What you can do with it

- Sort by views to find the most-read posts.
- Filter by media type to separate photo, video and text posts.
- Compare posting times and response counts across channels.

### Why use this Telegram scraper?

- **Pay per row.** You pay for rows written to the dataset, not for pages tried. One row is one billed result.
- **Partial results are kept.** A run that reaches its timeout delivers the rows collected so far and gives you a cursor to continue.
- **Clear errors.** A failed input names the field and the fix.
- **No made-up data.** A field the source does not show stays `null`.
- **Several inputs per run.** List many channels, links or keywords; each has its own `maxResults` allowance.
- **No setup.** You do not need proxies, cookies or a Telegram account for the public modes.

## 中文说明

每条是一则公开的 Telegram 帖子，含正文、发布时间和回应数量。在“Telegram 公开频道”填写一个或多个频道，如 durov 或 https://t.me/durov，比较它们的最新帖子。

你会得到一份文件，每条是一则公开的 Telegram 帖子，按最新在前排列，来自所选的 t.me 频道或群组。

你可以阅读正文和链接，查看发布时间和所属频道。频道为帖子署名时会显示署名人。浏览量、转发数、回复数和表情回应方便你比较反馈。媒体类型和数量说明附件情况，转发详情标明原始来源。公开浏览量经过取整时，文件会标记为约数。

覆盖 t.me 上无需 Telegram 账户即可查看的公开频道和群组。

- **帖子与来源**：你可以阅读正文、查看频道和发布时间，有提供时还能辨认署名人及转发来源。
- **浏览与回应**：你可以比较浏览量、转发数、回复数和表情回应，取整后的浏览量会标记为约数。
- **媒体与帖子链接**：你会得到媒体类型、附件数量、帖子链接和正文所含链接，但不下载媒体文件。

**用法**

- 按浏览量排序，找出阅读最多的帖子。
- 按媒体类型筛选，区分图片、视频和文字帖子。
- 比较不同频道的发布时间和回应数量。

**限制**

- 只覆盖 t.me 上的公开频道和群组，不含私聊、私密群组或仅限邀请的频道。
- 不含带订阅人数的频道资料、单帖查询、成员名单、电话号码、跨频道关键词搜索和评论。
- 每笔订单最多可列出 50 个频道，最多 7,000 条。
- 可读取多久以前的帖子取决于 Telegram 展示的内容，较大的公开计数可能经过取整。

## Input parameters

All 7 parameters of the Apify Actor `lentic_clockss/telegram-channel-scraper` (from its input schema).

| Parameter | Title | Type | Default / allowed | What it does |
|---|---|---|---|---|
| `mode` | Mode | string | default `"posts"`; one of `posts`, `profile`, `post`, `members`, `search`, `comments` | What to collect. Only public channels and groups are supported. The three modes marked 'needs account session' can be temporarily unavailable. |
| `channels` | Channels | array | — | Public channels or groups for the posts, profile and members modes. Accepts a username (durov), @durov, https://t.me/durov or t.me/s/durov. Only public channels and groups are supported. |
| `postUrls` | Post links | array | — | Links to single posts for the post and comments modes, such as https://t.me/durov/553. |
| `searchQueries` | Search keywords | array | — | Keywords for the search mode. Each keyword is searched across public channels and has its own row allowance. |
| `exactCounts` | Exact counts | boolean | default `false` | Replace rounded view counts (like 455K) with exact numbers. Uses an account session for posts. |
| `maxResults` | Max results per input | integer | default `70`; 1–1000 | Maximum rows per channel / link / keyword (each input has its own allowance). |
| `continueCursor` | Continue from cursor | string | — | Continue a run that stopped at its time limit or was aborted gracefully: paste RUN_SUMMARY.nextCursor from that run and keep the rest of the input the same. A cursor works once and is valid for 6 hours. Usually leave empty. |

### Example input

**Example input**

```json
{
  "mode": "posts",
  "channels": [
    "durov"
  ],
  "maxResults": 5
}
```

**Example input**

```json
{
  "mode": "profile",
  "channels": [
    "durov",
    "@telegram"
  ],
  "maxResults": 1
}
```

**Example input**

```json
{
  "mode": "post",
  "postUrls": [
    "https://t.me/durov/553"
  ],
  "maxResults": 1
}
```

## Output fields

| Field | Type | Title | Description |
|---|---|---|---|
| `rowType` | string |  |  |
| `id` | string |  |  |
| `channel` | string \| null |  |  |
| `postId` | integer \| null |  |  |
| `url` | string \| null |  |  |
| `publishedAt` | string \| null |  |  |
| `editedAt` | string \| null |  |  |
| `edited` | boolean \| null |  |  |
| `text` | string \| null |  |  |
| `links` | array \| null |  |  |
| `author` | string \| null |  |  |
| `forwardedFrom` | object \| null |  |  |
| `replyToPostId` | integer \| null |  |  |
| `views` | integer \| null |  |  |
| `viewsDisplay` | string \| null |  |  |
| `viewsApprox` | boolean \| null |  |  |
| `forwards` | integer \| null |  |  |
| `repliesCount` | integer \| null |  |  |
| `reactions` | array \| null |  |  |
| `mediaType` | string \| null |  |  |
| `mediaCount` | integer \| null |  |  |
| `groupedId` | integer \| string \| null |  |  |
| `source` | string \| null |  |  |
| `scrapedAt` | string \| null |  |  |
| `username` | string \| null |  |  |
| `title` | string \| null |  |  |
| `about` | string \| null |  |  |
| `verified` | boolean \| null |  |  |
| `scam` | boolean \| null |  |  |
| `fake` | boolean \| null |  |  |
| `subscribers` | integer \| null |  |  |
| `subscribersDisplay` | string \| null |  |  |
| `subscribersApprox` | boolean \| null |  |  |
| `photosCount` | integer \| null |  |  |
| `videosCount` | integer \| null |  |  |
| `filesCount` | integer \| null |  |  |
| `linksCount` | integer \| null |  |  |
| `channelId` | integer \| null |  |  |
| `linkedChatId` | integer \| null |  |  |
| `isMegagroup` | boolean \| null |  |  |
| `createdAt` | string \| null |  |  |
| `userId` | integer \| null |  |  |
| `firstName` | string \| null |  |  |
| `lastName` | string \| null |  |  |
| `isBot` | boolean \| null |  |  |
| `isPremium` | boolean \| null |  |  |
| `isVerified` | boolean \| null |  |  |
| `isScam` | boolean \| null |  |  |
| `isFake` | boolean \| null |  |  |
| `lastSeen` | string \| null |  |  |
| `role` | string \| null |  |  |
| `joinedAt` | string \| null |  |  |
| `query` | string \| null |  |  |
| `channelTitle` | string \| null |  |  |
| `commentId` | integer \| null |  |  |
| `authorId` | integer \| null |  |  |
| `authorName` | string \| null |  |  |
| `authorUsername` | string \| null |  |  |
| `replyToCommentId` | integer \| null |  |  |

## Sample preview

All 2 rows of the free sample, one column per line; personal contact columns removed and emails masked. [Full sample CSV](https://shop.opendata.best/samples/telegram-channel-posts.csv)

| Column | Row 1 | Row 2 |
|---|---|---|
| `channel` | examplenews | samplechannel |
| `postId` | 1048 | 2049 |
| `publishedAt` | 2026-03-14T09:30:00+00:00 | 2026-04-02T18:05:00+00:00 |
| `text` | Example post: our new app version is out today | Sample weekly digest with five example links |
| `views` | 455000 | 8120 |
| `viewsDisplay` | 455K | 8.1K |
| `viewsApprox` | true | true |
| `forwards` | 1200 | 45 |
| `repliesCount` | 300 |  |
| `mediaType` | photo |  |
| `mediaCount` | 1 |  |
| `url` | https://t.me/examplenews/1048 | https://t.me/samplechannel/2049 |

Large counts can be rounded on public pages, and approximate view counts are marked in the file.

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
Use the OpenData MCP server to collect Public Telegram Channel Posts data. Request: Public Telegram channels: @durov and https://t.me/telegram, one channel per line. Return up to 20 rows (one row per entity) as a table with these columns: channel, postId, publishedAt, text, views, viewsDisplay, viewsApprox, forwards, repliesCount, mediaType. Tell me how many rows were delivered and what they cost before showing them.
```

**Prompt to analyse the CSV**

```text
I attached a CSV export of Public Telegram Channel Posts (12 columns, one row per entity). Sort by views to find the most-read posts. Filter by media type to separate photo, video and text posts. Compare posting times and response counts across channels. Use only the values in the file and point out empty columns instead of guessing. Note: Large counts can be rounded on public pages, and approximate view counts are marked in the file.
```

## n8n, Clay and Make

All three run `lentic_clockss/telegram-channel-scraper` with your Apify token; cap spending with `maxTotalChargeUsd`.

**Apify API**

```bash
curl -X POST "https://api.apify.com/v2/acts/lentic_clockss~telegram-channel-scraper/run-sync-get-dataset-items?maxTotalChargeUsd=1" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"mode": "posts", "channels": ["durov"], "maxResults": 5}'
```

**n8n**: Apify node ([integration docs](https://docs.apify.com/platform/integrations/n8n)) → *Run an Actor and get dataset* → Actor `lentic_clockss/telegram-channel-scraper` → paste the example input. Or the [n8n-nodes-opendata-actors](https://github.com/kaneliu120/n8n-nodes-opendata-actors) community node with *Max Total Charge (USD)* (`maxTotalChargeUsd`, default $1).

**Clay**: *Run Apify Actor* ([Clay × Apify](https://www.clay.com/integrations/data-provider/apify)); replace the `{{…}}` placeholder with a column reference.

```json
{
  "actorId": "lentic_clockss/telegram-channel-scraper",
  "input": {
    "mode": "posts",
    "channels": [
      "{{Channels}}"
    ],
    "maxResults": 5
  }
}
```

**Make**: Apify *Run an Actor* ([integration docs](https://docs.apify.com/platform/integrations/make)) with *Run synchronously* → *Get Dataset Items* (`defaultDatasetId`) → Google Sheets / CRM.

## Pricing, billing and limits

- One delivered row = one billable unit on every channel. A confirmed empty result, an input error, a source failure or a timeout creates no billable rows.
- OpenData Shop: first 1,000 rows $5.00 per 1,000, additional rows $3.00 per 1,000, $1.00 minimum. Missing rows are credited to your account balance automatically ([refund policy](https://shop.opendata.best/pages/refund)).
- Apify: $0.001 per delivered row (Free plan) plus a $0.005 start event per GB of memory.
- MCP gateway: $0.005 per delivered row (prepaid OpenData balance).
- x402: $0.003 per delivered row in USDC on Base.

### How much does it cost to scrape Telegram?

The Actor uses pay-per-event pricing: **$0.005** per run start and **$0.001** per delivered row on the Free plan. Platform usage is included in these prices.

| Apify plan | Price per row | Price per 1,000 rows |
| --- | --- | --- |
| Free | $0.001 | $1.00 |
| Starter | $0.0009 | $0.90 |
| Scale | $0.0008 | $0.80 |
| Business | $0.0007 | $0.70 |
| Platinum | $0.0007 | $0.70 |
| Diamond | $0.0007 | $0.70 |

- `maxResults` applies to each input. The default is 70; bigger numbers are collected in parts of 70, up to 1000 per input.
- Runs on the free Apify plan stop at 200 rows.
- The run never costs more than the **Maximum cost per run** you set in the run options (`maxTotalChargeUsd` in the API).
- A run that fails with `AUTH_SESSION_UNAVAILABLE` delivers no rows and has no row charge.
- The Apify Free plan includes **$5.00** in monthly usage credit (about **4,999 rows** at `$0.001` per row across Free-plan runs capped at 200 rows per run).

Example: 3 channels with `maxResults` set to 50 in `posts` mode deliver at most 150 rows → `150 × $0.001 + $0.005 = $0.155` on the Free plan.

### Limitations

- Only public channels and groups on t.me are covered, not private chats, private groups or invite-only channels.
- Channel profiles with subscriber counts, single-post lookups, member lists, phone numbers, cross-channel keyword search and comments are excluded.
- You can list up to 50 channels in one order, with up to 7,000 rows.
- How far back a channel can be read depends on what Telegram displays, and large public counts may be rounded.

- Only public channels and groups are supported. Private chats, private groups and invite-only channels are not.
- `members`, `search`, `comments` and `exactCounts` depend on an account session and can be temporarily unavailable.
- Media files are not downloaded; rows carry `mediaType`, `mediaCount` and the post link.
- Without `exactCounts`, counters from public pages can be rounded.
- Phone-number lookup and messaging are not supported.
- How far back a channel can be read depends on what Telegram shows for that channel.
- A plain (not graceful) abort stops the run immediately and delivers nothing.

## FAQ

**What information is in the Telegram channel posts file?**

Each row describes a public post, newest first, with its channel, text, posting time and links. You can compare views, forwards, reply counts and reactions. Media types and counts describe attachments, and forwarding details identify the source. Signers appear when posts are signed. Each row names its channel so you can separate several channels in one file.

**How do I order posts from a Telegram channel?**

Enter one or more public channel usernames or links, one per line, as durov, @durov or https://t.me/durov. Private invite links (t.me/+...) do not work. Each channel you list gets its newest posts. Then set the row count. No Telegram account is needed.

**Can I get private Telegram groups or member lists?**

No. Only public channels and groups on t.me are covered; private chats, private groups and invite-only channels are out of scope. Member lists, phone numbers, keyword search across channels and comments are not included, and media files are not downloaded; the author column shows a post's signer where the channel signs its posts. How far back a channel can be read depends on what Telegram shows. An order holds up to 7,000 rows.

**How do I benchmark competing Telegram channels?**

List the competing channels in one order, for example 20 of them, to get their newest posts side by side. To see which content travels, order posts for each channel and sort by views or forwards, then filter by media type to separate photo, video and text posts. Large counters may be rounded; those counts are marked as approximate.

**When will my Telegram posts file be ready?**

The channel pages are read after your payment, so views and forwards are the counts shown at that moment. Most orders arrive within 24–48 hours and all within 72 hours of payment; download the file from the order page. If a channel shows fewer posts than the rows you paid for, the amount for the missing rows is credited to your account balance automatically.

**Is it legal to scrape Telegram?**

The Actor collects public data from public channels and groups. You are responsible for following Telegram's terms and the data-protection laws that apply to you. Member lists and comments contain personal data, and processing personal data requires a lawful basis. This is an unofficial tool and is not affiliated with Telegram.

**Why did my run end as ABORTED?**

Runs no longer pause as ABORTED when the timeout is too short; they end SUCCEEDED with partial results, as described above. ABORTED means the run was aborted. Use Abort gracefully to keep the rows collected so far and get a cursor.

**How many results can I get?**

Set maxResults from 1 to 1000 for each channel, link or keyword. Actual delivery depends on how many public posts, members or comments exist, the charge ceiling and the free-plan limit.

**Why are some fields empty?**

Telegram does not show every field for every row. A post without media has mediaType set to null , a channel without a linked discussion group has no linkedChatId , and a member may hide the last-seen time. The Actor leaves these fields empty instead of guessing.

**Why do I see `AUTH_SESSION_UNAVAILABLE`?**

The members , search and comments modes, and exactCounts for posts, need an account session. When none is available, the run fails at once and no row is charged. Try again later, or use the posts , profile and post modes, which do not need a session.

**Why is `views` a rounded number?**

Public pages show rounded counters such as 455K . The Actor keeps the expanded number in views , the original text in viewsDisplay and sets viewsApprox to true . Turn on exactCounts to get exact view numbers.

**Does it download photos and videos?**

No. Rows carry mediaType , mediaCount and the post link in url . Media files are not downloaded.

## Related social media & ads sources

- [Douban Films, Books & Music | Ratings, Genres & Synopses](douban-com.md)
- [Facebook Ad Library Public Ads Database](facebook-com.md)
- [Google Ads Transparency Creatives | Headlines & Formats](google-ads-transparency-vn.md)
- [Hacker News feed | Ask, Show, Jobs](hackernews-com.md)
- [IMDb Film & TV Titles | Ratings, Votes, Genres & Cast](imdb-com.md)
- [Nextdoor Local Businesses | Phones, Addresses & Categories](nextdoor-com.md)
- [Reddit posts | subreddit and score](reddit-com.md)
- [TikTok Ad Creative Intelligence & Commercial Library](tiktok-ads-com.md)
- [TikTok Hashtag Videos | Plays, Likes & Sound Titles](tiktok-com.md)
- [YouTube Shorts | Views, Channels & Video Links](youtube-shorts-scraper.md)
- [YouTube Videos | Views, Length & Channels](youtube-research-scraper.md)

_Generated 2026-11-30 from the live shop catalog, the Actor schemas and README, and the channel configs. Every link returned HTTP 200 when generated._
