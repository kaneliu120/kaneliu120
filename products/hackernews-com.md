# Hacker News feed | Ask, Show, Jobs

**Hacker News 信息流｜Ask / Show / Jobs**

Social media & ads / 社媒与广告 · Source: news.ycombinator.com · Full web page: [https://kaneliu120.github.io/datasets/hackernews-com/](https://kaneliu120.github.io/datasets/hackernews-com/)

A spreadsheet of Hacker News posts, either from lists such as Front page, Ask HN, Show HN or Jobs, or from the results of a keyword search.

| | |
|---|---|
| Coverage | Hacker News stories, Ask HN, Show HN, jobs, polls and nested comments by keyword search, live feeds or item IDs, one row per entity. |
| Collection modes | Keyword search, Live feeds, Known item IDs |
| Row contract | 1 row = 1 entity. Each row is one public Hacker News item, such as a post or comment. |
| Output fields | 38 documented; free sample has 35 columns, collected 2026-11-26 |
| Order size | 1–100,000 rows per shop order (default 200) |

## Where to get it

| Channel | Link |
|---|---|
| OpenData Shop | [Order as CSV or Excel (English product page)](https://shop.opendata.best/products/hacker-news-feed) |
| OpenData Shop | [中文商品页](https://shop.opendata.best/products/hacker-news-feed?lang=zh) |
| Free sample | [Online sample preview](https://shop.opendata.best/samples/hacker-news-feed) |
| Free sample | [Download the sample CSV (no login)](https://shop.opendata.best/samples/hacker-news-feed.csv) |
| Claude | [Connect Claude to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-claude) |
| Gemini | [Connect Gemini CLI to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-gemini) |
| MCP gateway | [OpenAPI description of this source's MCP tool](https://ai.opendata.best/s/hackernews-com/openapi.json) |
| Apify Store | [Apify Actor hacker-news-scraper](https://apify.com/lentic_clockss/hacker-news-scraper) |
| x402 (USDC on Base) | [OpenAPI description, pay per row without an account](https://x402.opendata.best/s/hackernews-com/openapi.json) |
| RapidAPI | [RapidAPI listing (Jobs and Talent Data team)](https://rapidapi.com/opendata-best-jobs-and-talent-data/api/hacker-news-stories-jobs-and-comments) |
| APIHub.io gateway | [OpenAPI 3.0 description of the APIHub.io gateway](https://ah-hackernews-com.opendata.best/s/hackernews-com/openapi.json) |
| n8n | [n8n-nodes-opendata-actors (OpenData Catalog node, source hackernews-com)](https://www.npmjs.com/package/n8n-nodes-opendata-actors) |
| Wiki | [Encyclopedia article for this Actor / Worker](https://kaneliu120.github.io/wiki/actors/hackernews-com/) |
| Wiki | [Directory of all public Apify Actors and Workers](https://kaneliu120.github.io/wiki/apify-actors/) |
| Hugging Face | [Sample CSV on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/samples/hacker-news-feed.csv) |
| Hugging Face | [Product documentation on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/products/hackernews-com.md) |
| Web page | [https://kaneliu120.github.io/datasets/hackernews-com/](https://kaneliu120.github.io/datasets/hackernews-com/) |

MCP endpoint for this source: `https://ai.opendata.best/s/hackernews-com/mcp` · all sources: `https://ai.opendata.best/mcp` (MCP clients only).

x402 pay-per-call endpoint: `https://x402.opendata.best/s/hackernews-com/v1/search` (402 quote, USDC on Base).

## Overview

You get a file with one row per item, read from public Hacker News lists and the public Algolia search index.

You can see item types and titles, with links to discussions and shared pages; item text is included when the site shows it and can be empty. You can compare public point counts, comment counts and publication dates to see which discussions attracted attention. You get public author usernames, search words and result positions.

Coverage includes public Hacker News lists and its public search index.

### What the file contains

- **Posts and discussions.** You can see item types and titles, with links to discussions and shared pages; item text is included when the site shows it and can be empty.
- **Points and timing.** You can compare public point counts, comment counts and publication dates to see which discussions attracted attention.
- **Authors and search results.** You get public author usernames, search words and result positions.

### What does Hacker News Scraper do?

Hacker News Scraper collects public content from `news.ycombinator.com`. Each dataset row represents one item, identified by `id` and `rowType`. Ask HN and Show HN posts are stories, not separate row types.

- **Search:** use `searchQuery` for matching stories, comments, jobs, polls, or poll options.
- **Feeds:** use `feeds` for `top`, `new`, `best`, `ask`, `show`, or `job`.
- **Known items:** use `itemIds` for specific posts or comments.
- **Descendants:** `includeDescendants` is off by default. In feed and item-ID modes, enabling it adds separate comment and poll-option rows, billed at the same price as other rows.
- **Public profile details:** `enrichDetails` is on by default and supplements website and social links in existing rows, not extra profile rows.

### What data can you extract from Hacker News?

All five row types share these fields. Values depend on what the public item supplies.

| Field | Description | Example |
| --- | --- | --- |
| `id` | Stable string identifier. | `"8863"` |
| `itemId` | Same Hacker News identifier. | `"8863"` |
| `rowType` | Item category; also available as `type`. | `story` |
| `by` | Public author username. | `jane_doe` |
| `createdAt` | Publication time in UTC. | `2026-10-01T00:00:00+00:00` |
| `hnUrl` | Direct discussion link. | `https://news.ycombinator.com/item?id=8863` |
| `rootItemId` | Selected root or associated story ID. | `"8863"` |
| `depth` | Distance below the root; sometimes unknown. | `1` |
| `sourceSearchQuery` | Search input that produced the row. | `AI agents` |
| `searchRank` | Position in search results. | `1` |
| `emails` | Attributable public email records. | `[{"value":"name@example.com","type":"public"}]` |
| `phones` | Currently empty; phone extraction is not verified. | `[]` |
| `address` | Explicit public location text and recognized components. | `{"full":"Example City"}` |
| `geo` | Coordinates are not inferred. | `null` |
| `person` | Username and an explicit role, when recognizable. | `{"name":"jane_doe","role":null}` |
| `org` | Organization named in a job title. | `{"name":"Example Company","id":null}` |
| `web` | Attributable website and social links. | `{"website":"https://example.com","socials":[]}` |
| `leadSource` | Where contact clues appeared. | `detail` |
| `leadReveal` | Whether a public identity or contact value was visible. | `visible` |
| `leadAbsences` | Reasons for missing contact values. | Keys such as `phones` |

#### Story rows (`story`)

| Field | Description | Example |
| --- | --- | --- |
| `title` | Story, Ask HN, or Show HN headline. | `Show HN: Example project` |
| `url` | Linked article or project, if present. | `https://example.com/project` |
| `score` | Published score. | `42` |
| `descendants` | Published total comment count. | `12` |

#### Comment rows (`comment`)

| Field | Description | Example |
| --- | --- | --- |
| `text` | Comment body; may contain HTML. | `<p>Example reply</p>` |
| `parentId` | Immediate parent item. | `"8863"` |
| `rootTitle` | Associated story title, when available. | `Show HN: Example project` |

#### Job rows (`job`)

| Field | Description | Example |
| --- | --- | --- |
| `title` | Hiring post headline. | `Example Company is hiring` |
| `url` | Public job or careers link. | `https://example.com/careers` |
| `org` | Organization name parsed from the job title. | `{"name":"Example Company","id":null}` |

#### Poll rows (`poll`)

| Field | Description | Example |
| --- | --- | --- |
| `title` | Poll question. | `Which example do you prefer?` |
| `parts` | Up to 50 option IDs; unknown in search rows. | `["9001","9002"]` |
| `partsCount` | Total options before truncation; unknown in search rows. | `2` |

#### Poll-option rows (`pollopt`)

| Field | Description | Example |
| --- | --- | --- |
| `text` | Option label. | `Option A` |
| `score` | Published option score. | `8` |

`kids` also holds at most 50 child IDs; `kidsCount` keeps the total. Search rows use `null` for these relationship lists and counts, not an invented zero. Search comment and poll-option `depth` is also `null`.

### How to scrape Hacker News

1. Open Hacker News Scraper in Apify Console.
2. Fill one target field: `searchQuery`, `itemIds`, or `feeds`.
3. Set `maxResults` to `5` for a small first run.
4. Click **Start** and wait for the run to finish.
5. Download the dataset or read it through the API.

An empty input, including `{}`, starts the form's example search for `AI`, limited to 3 rows. Normal start and row prices apply; this is not a free preview. Filling one target field selects its mode automatically. If several are filled, `searchQuery` wins over `itemIds`, which wins over `feeds`; ignored targets add no rows or row charges. Clear the prefilled search keyword before selecting another mode.

#### Keyword search

Enter one phrase in `searchQuery`. Use `recordTypes` to select the types you want. Search returns matching rows directly; `includeDescendants` and `maxDepth` do not expand search hits into full threads.

#### Live feeds

Select one or more feeds. Use `ask` and `show` for discussions and projects, or `job` for hiring posts. To include replies, enable `includeDescendants` and retain `comment` in `recordTypes`.

#### Known item IDs

Enter positive IDs from the number after `item?id=` in a Hacker News link. With `searchQuery` empty, only those roots and any enabled descendants are considered, not additional feed roots.

### What you can do with it

- Sort by point count to compare which posts attracted attention.
- Sort by publication date to compare discussions over time.
- Compare point counts with comment counts for each post.

### Why use this Hacker News scraper?

- **Pay for delivered rows.** Candidate reads do not create separate row charges.
- **Keep delivered data.** A run that reaches its timeout delivers the rows collected so far and gives you a cursor to continue.
- **Understand failures.** Inspect the status message and `ERROR_SUMMARY` rather than treating every empty dataset as no matches.
- **Preserve missing values.** Unavailable fields remain empty, with contact gaps explained in `leadAbsences`.
- **Combine inputs.** Several feeds or item IDs can share a run; keyword input is one phrase.
- **No proxy setup.** You do not need to set up proxies.

## 中文说明

每条是 Hacker News 的一条公开内容，例如帖子或评论。填写“搜索词”，或留空并选择“首页”、Ask HN、Show HN、“招聘”等“Hacker News 列表”，再选择“要保留的条目类型”。

你会得到一份文件，每条是一条内容，来自 Hacker News 公开列表和 Algolia 公开搜索索引。

你可以查看内容类型和标题，以及讨论页面和分享页面的链接。正文仅在网站展示时包含，也可能留空。你可以比较公开得分、评论数和发布日期，了解哪些讨论受到关注。文件还包含作者的公开用户名、搜索词和结果中的位置。

覆盖范围包括 Hacker News 的公开列表及其公开搜索索引。

- **帖子与讨论**：包含内容类型、标题、讨论和分享页面链接；正文在网站展示时包含，可能留空。
- **得分与时间**：可比较公开得分、评论数和发布日期，了解哪些讨论受到关注。
- **作者与搜索结果**：你会得到作者的公开用户名、搜索词和结果中的位置。

**用法**

- 按得分排序，比较哪些帖子受到关注。
- 按发布日期排序，比较不同时期的讨论。
- 对照每篇帖子的得分和评论数量。

**限制**

- 须填写“搜索词”或选择“Hacker News 列表”；搜索词优先于列表，因此关键词搜索不能限定为 Ask HN 或 Show HN。
- 不提供私人账户信息、电话或点赞者身份；公开评论中的邮箱、链接或地址可能出现。
- 招聘记录是公开帖子，不是求职申请收件箱；可订购 1 到 100,000 条。

## Input parameters

All 12 parameters of the Apify Actor `lentic_clockss/hacker-news-scraper` (from its input schema).

| Parameter | Title | Type | Default / allowed | What it does |
|---|---|---|---|---|
| `searchQuery` | Search keyword | string | — | Keyword or phrase to search on Hacker News. When set, Specific item IDs and Hacker News feeds are ignored; clear it to use those inputs. |
| `itemIds` | Specific item IDs (optional) | array | — | Positive Hacker News item IDs (the number after item?id= in a news.ycombinator.com link), used when Search keyword is empty. Ignored when Search keyword is set (they are not collected or billed). Each item ID gets its own Maximum rows per search, feed, or item ID. |
| `feeds` | Hacker News feeds | array | — | Choose live feeds: top, new, best, ask, show, or job. Used when Search keyword and Specific item IDs are both empty. |
| `recordTypes` | Record types to keep | array | default `["story", "comment", "job", "poll", "pollopt"]` | Choose which item types to keep as dataset rows: story, comment, job, poll, or pollopt. Applies to search, feed, and item-ID modes. |
| `includeDescendants` | Include comment and poll descendants | boolean | default `false` | Add separate comment and poll-option rows beneath selected roots in feed or item-ID mode, up to Maximum descendant depth. Each added row is billed like any other row; search mode returns matching rows without expanding threads. |
| `enrichDetails` | Enrich public author profiles | boolean | default `true` | Add website and social links from public author profiles, without creating extra profile rows. Limited to 25 distinct authors and about 20 seconds per collection part of up to 70 rows; gaps are recorded in leadAbsences. |
| `skipNoLeads` | Only keep records with outreach clues | boolean | default `false` | When enabled, omit records without an email, phone, location, organization, website, or social profile. Author username alone does not count as an outreach clue. |
| `maxDepth` | Maximum descendant depth | integer | default `2`; 0–10 | Depth below each selected root to traverse when descendants are enabled. A root has depth 0. Not used in keyword-search mode. |
| `maxResults` | Maximum rows per search, feed, or item ID | integer | default `70`; 1–2000 | Most Dataset rows for each search query, feed, or explicit item ID (1–2,000). Default 70; larger values are collected in parts of 70. Root and descendant row types count together for that input. The run stops at your maximum total charge. Free Apify plan: 200 rows per run and 10 runs of this Actor. |
| `maxFetches` | Maximum candidate reads | integer | default `500`; 1–5000 | Most candidate items to read per collection part of up to 70 rows; must be at least Maximum rows per search, feed, or item ID. Reading stops once the row allowance is filled; public profile enrichment has a separate 25-author and 20-second limit. |
| `workerBaseUrl` | Developer testing URL | string | — | Leave empty. Used only by the developer for testing. |
| `cursor` | Continue from cursor | string | — | Continue a run that stopped at its time limit or was aborted gracefully: paste RUN_SUMMARY.nextCursor from that run and keep the rest of the input the same. A cursor works once and is valid for 6 hours. Usually leave empty. |

### Example input

**Example input**

```json
{
  "searchQuery": "AI agents",
  "recordTypes": [
    "story",
    "comment"
  ],
  "maxResults": 5
}
```

**Example input**

```json
{
  "feeds": [
    "ask"
  ],
  "includeDescendants": true,
  "recordTypes": [
    "story",
    "comment"
  ],
  "maxDepth": 1,
  "maxResults": 5
}
```

**Example input**

```json
{
  "itemIds": [
    8863
  ],
  "includeDescendants": true,
  "maxResults": 5
}
```

## Output fields

| Field | Type | Title | Description |
|---|---|---|---|
| `itemId` | string |  |  |
| `rowType` | string |  |  |
| `id` | string |  |  |
| `type` | string |  |  |
| `by` | string \| null |  |  |
| `time` | integer \| null |  |  |
| `createdAt` | string \| null |  |  |
| `title` | string \| null |  |  |
| `text` | string \| null |  |  |
| `url` | string \| null |  |  |
| `hnUrl` | string |  |  |
| `parentId` | string \| null |  |  |
| `kids` | array \| null |  | Direct child item IDs, limited to the first 50; an empty array means no children. Null in keyword-search rows because child lists are not available there. |
| `kidsCount` | integer \| null |  | Total direct children before truncation, including zero when there are none. Null in keyword-search rows; descendants is the published total comment count when available. |
| `parts` | array \| null |  | Poll-option item IDs, limited to the first 50; an empty array means no options. Null in keyword-search rows because option lists are not available there. |
| `partsCount` | integer \| null |  | Total poll options before truncation, including zero when there are none. Null in keyword-search rows. |
| `rootTitle` | string \| null |  |  |
| `score` | integer \| null |  |  |
| `descendants` | integer \| null |  |  |
| `deleted` | boolean |  |  |
| `dead` | boolean |  |  |
| `sourceFeeds` | array |  |  |
| `rootItemId` | string |  |  |
| `depth` | integer \| null |  | Distance from rootItemId (0 for the root). In keyword-search mode story/job/poll hits are 0 and comment/pollopt hits are null because the search source does not give their depth. |
| `sourceSearchQuery` | string \| null |  |  |
| `searchRank` | integer \| null |  |  |
| `source` | string |  |  |
| `scrapedAt` | string |  |  |
| `phones` | array |  | Currently empty because phone extraction is not verified. Numeric item IDs, dates, versions, and time-zone offsets are not treated as phone numbers. |
| `emails` | array |  | Public email addresses attributable to the item author. The Hacker News platform footer address is excluded. |
| `address` | object |  | Explicit public Location text. unit is the street or door number; street, unit, and postalCode are currently unverified. |
| `geo` | object \| null |  | Structured coordinates when supplied by the source. Current measured Hacker News surfaces do not provide them. |
| `person` | object \| null |  | Attributable Hacker News username and a public role when present. role is a text-extraction heuristic, not a structured field. Conservative extraction from explicit self-descriptions; unrecognized or ambiguous roles remain null. |
| `org` | object \| null |  | Hiring organization parsed from an organization-bearing Hacker News job title. |
| `web` | object |  | Attributable websites and social profiles from comment text, public author profiles, or job careers links. Profile enrichment is limited to 25 distinct authors and about 20 seconds per collection part of up to 70 rows. |
| `leadSource` | string |  | Where contact clues appeared. Current rows use search for search results, entity for jobs collected by feed or ID, and detail for other items collected by feed or ID. |
| `leadReveal` | string |  | How the lead was disclosed. Current Hacker News lead values are visible public content or absent. |
| `leadAbsences` | object |  | Per-field honest reasons for missing or unverified lead values. |

## Sample preview

All 3 rows of the free sample, one column per line; personal contact columns removed and emails masked. [Full sample CSV](https://shop.opendata.best/samples/hacker-news-feed.csv)

| Column | Row 1 | Row 2 | Row 3 |
|---|---|---|---|
| `itemId` | 44567857 | 41523070 | 38505211 |
| `type` | story | story | story |
| `by` | (hidden in sample) | (hidden in sample) | (hidden in sample) |
| `time` | 1752554135 | 1726160926 | 1701583709 |
| `createdAt` | 2025-07-15T04:35:35+00:00 | 2024-09-12T17:08:46+00:00 | 2023-12-03T06:08:29+00:00 |
| `title` | LLM Inevitabilism | Learning to Reason with LLMs | LLM Visualization |
| `text` |  |  |  |
| `url` | https://tomrenner.com/posts/llm-inevitabilism/ | https://openai.com/index/learning-to-reason-with-llms/ | https://bbycroft.net/llm |
| `hnUrl` | https://news.ycombinator.com/item?id=44567857 | https://news.ycombinator.com/item?id=41523070 | https://news.ycombinator.com/item?id=38505211 |
| `parentId` |  |  |  |
| `kids` |  |  |  |
| `kidsCount` |  |  |  |
| `parts` |  |  |  |
| `partsCount` |  |  |  |
| `score` | 1773 | 1654 | 1592 |
| `descendants` | 1628 | 1261 | 131 |
| `deleted` | false | false | false |
| `dead` | false | false | false |
| `sourceFeeds` | ["algolia-search"] | ["algolia-search"] | ["algolia-search"] |
| `rootItemId` | 44567857 | 41523070 | 38505211 |
| `depth` | 0 | 0 | 0 |
| `rootTitle` | LLM Inevitabilism | Learning to Reason with LLMs | LLM Visualization |
| `rowType` | story | story | story |
| `id` | 44567857 | 41523070 | 38505211 |
| `sourceSearchQuery` | llm | llm | llm |
| `searchRank` | 1 | 2 | 3 |
| `address` | {"street":null,"unit":null,"locality":null,"region":null,"postalCode":null,"cou… | {"street":null,"unit":null,"locality":null,"region":null,"postalCode":null,"cou… | {"street":null,"unit":null,"locality":null,"region":null,"postalCode":null,"cou… |
| `geo` |  |  |  |
| `org` |  |  |  |
| `web` | {"website":"https://tomrenner.com","socials":[]} | {"website":null,"socials":[]} | {"website":"https://mihir.ch","socials":["https://github.com/(hidden in sample)… |
| `leadSource` | search | search | search |
| `leadReveal` | visible | visible | visible |
| `leadAbsences` | {"phones":"not_verified (recon samples verified no entity phone; numeric IDs, d… | {"phones":"not_verified (recon samples verified no entity phone; numeric IDs, d… | {"phones":"not_verified (recon samples verified no entity phone; numeric IDs, d… |
| `source` | hacker-news-algolia-search | hacker-news-algolia-search | hacker-news-algolia-search |
| `scrapedAt` | 2026-11-26T00:06:17.876328+00:00 | 2026-11-26T00:06:17.967820+00:00 | 2026-11-26T00:06:18.053372+00:00 |

Item text can be empty in your file; public author usernames are hidden only in the sample.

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
Use the OpenData MCP server to collect Hacker News feed data. Request: Search words: llm; Item types to keep: Stories (posts). Return up to 20 rows (one row per entity) as a table with these columns: itemId, type, by, time, createdAt, title, text, url, hnUrl, parentId. Tell me how many rows were delivered and what they cost before showing them.
```

**Prompt to analyse the CSV**

```text
I attached a CSV export of Hacker News feed (35 columns, one row per entity). Sort by point count to compare which posts attracted attention. Sort by publication date to compare discussions over time. Compare point counts with comment counts for each post. Use only the values in the file and point out empty columns instead of guessing. Note: Item text can be empty in your file; public author usernames are hidden only in the sample.
```

## n8n, Clay and Make

All three run `lentic_clockss/hacker-news-scraper` with your Apify token; cap spending with `maxTotalChargeUsd`.

**Apify API**

```bash
curl -X POST "https://api.apify.com/v2/acts/lentic_clockss~hacker-news-scraper/run-sync-get-dataset-items?maxTotalChargeUsd=1" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"searchQuery": "AI agents", "recordTypes": ["story", "comment"], "maxResults": 5}'
```

**n8n**: Apify node ([integration docs](https://docs.apify.com/platform/integrations/n8n)) → *Run an Actor and get dataset* → Actor `lentic_clockss/hacker-news-scraper` → paste the example input. Or the [n8n-nodes-opendata-actors](https://github.com/kaneliu120/n8n-nodes-opendata-actors) community node with *Max Total Charge (USD)* (`maxTotalChargeUsd`, default $1).

**Clay**: *Run Apify Actor* ([Clay × Apify](https://www.clay.com/integrations/data-provider/apify)); replace the `{{…}}` placeholder with a column reference.

```json
{
  "actorId": "lentic_clockss/hacker-news-scraper",
  "input": {
    "searchQuery": "{{Search keyword}}",
    "recordTypes": [
      "story",
      "comment"
    ],
    "maxResults": 5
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

### How much does it cost to scrape Hacker News?

The Actor uses pay-per-event pricing. Platform usage is included in these prices.

| Apify plan | Price per start event | Price per row | Price per 1,000 rows |
| --- | --- | --- | --- |
| Free | $0.005 | $0.0015 | $1.50 |
| Starter | $0.005 | $0.00135 | $1.35 |
| Scale | $0.005 | $0.0012 | $1.20 |
| Business | $0.005 | $0.00105 | $1.05 |

Platinum and Diamond have the same row price as Business. Start events are charged per GB of run memory, with a minimum of one event. At the default **512 MB**, the start charge is **$0.005**.

- `maxResults` applies to each search input, feed, or item ID. It defaults to `70`; larger requests are collected in parts of up to 70 rows.
- Root and descendant rows share that input's allowance; comments are not free extras.
- Free Apify plan runs are capped at **200 rows per run** and **10 total runs** of this Actor, as set by the developer. Paid plans remove that run-count restriction.
- The whole run stops at your **Maximum cost per run** (`maxTotalChargeUsd` in the API). Availability and filters can reduce the delivered count.
- The Apify Free plan includes **$5.00** in monthly usage credit (about **3,333 rows** at `$0.0015` per row across Free-plan runs capped at 200 rows per run).

Example: one search returning 5 rows on the Free plan at 512 MB costs `5 × $0.0015 + $0.005 = $0.0125`.

### Limitations

- You must enter Search words or choose Hacker News lists; search words override lists, so a keyword search cannot be limited to Ask HN or Show HN.
- Private account details, phone numbers and who upvoted are unavailable; public comment emails, links or addresses may appear.
- Jobs rows are public postings, not an application inbox; you can request 1 to 100,000 rows.

- Live feeds and rankings change; a run is a snapshot, not a complete historical archive.
- Search accepts one phrase, with no date-window or automatic translation controls.
- Descendant depth and row limits can prevent a complete thread export.
- Public profile enrichment is limited to 25 distinct authors and about 20 seconds per collection part. Failures or limits leave gaps in `leadAbsences`.
- Phones, street numbers, postal codes, and coordinates are not verified outputs. Organization IDs are not supplied; roles require explicit recognizable wording.
- Individual malformed items can be skipped; collection failures may produce partial results or an error, not necessarily a complete dataset.
- A plain (not graceful) abort stops the run immediately and delivers nothing.

## FAQ

**What information is in the Hacker News feed file?**

Each row describes a public item, with its type, title and discussion link. You can compare author usernames, point counts and dates, plus the search or list that found it and its search position. Text is included if available and can be empty. The sample on this page shows the exact column names.

**Can I get only Show HN or Ask HN posts?**

Yes. Leave Search words empty and pick Show HN or Ask HN under Hacker News lists; Front page, Newest posts, Best recent posts and Jobs are lists too. Search words such as llm eval search all of Hacker News instead, and then the lists are not used. Under Item types to keep you can filter for Stories (posts), Comments, Job posts, Polls or Poll options, or leave it empty for all types. No Hacker News account is needed for any of these requests.

**Does the Hacker News file show who voted or private data?**

No. Only the public score is included, not who upvoted, and there is no private account voting history or phone number; emails, links or addresses that users wrote publicly in comments can appear in the rows. Jobs rows are public postings, not an application inbox. The rows come from public Hacker News pages and its public search index. An order can ask for 1 to 100,000 rows.

**How can I follow Hacker News discussion of a topic?**

Order a keyword search, for example llm eval, and sort the file by point count or publication date to see which posts drew attention and when. The search words and result position record the search that found each item and where it ranked. For product launches, a Show HN only file lists recent submissions with their score and discussion link.

**How quickly do I receive a Hacker News feed file?**

The front page or search is read after you pay, so the file shows the feed at collection time. Most orders arrive within 24–48 hours of payment, all within 72 hours, and the file is downloaded from the order page. If the search returns fewer items than the rows you paid for, the amount for the missing rows is credited to your account balance automatically.

**Is it legal to scrape Hacker News?**

This Actor collects public data. You are responsible for checking applicable terms and data protection law; processing personal data requires a lawful basis. Public visibility alone is not permission for every use.

**Why did my run end as ABORTED?**

Runs no longer pause as ABORTED when the timeout is too short; they end SUCCEEDED with partial results, as described above. ABORTED means the run was aborted. Use Abort gracefully to keep the rows collected so far and get a cursor.

**How many results can I get?**

Request 1 – 2000 rows per input with maxResults . Actual counts depend on available matches, filters, descendant depth, reading limits, and your cost cap. Free-plan runs stop at 200 rows.

**Why are some fields empty?**

Not every item has a title, external URL, contact detail, or score. Search rows omit relationship lists that the search results do not supply. Empty values are not fabricated or replaced with guessed data.

**Can I collect comments without collecting whole threads?**

Yes. Search with recordTypes: ["comment"] . For replies beneath known posts, use item IDs or feeds with includeDescendants: true and include comment in recordTypes .

**Why can a selected type have zero results?**

A selected feed or keyword may have no matching items of that type. Polls and jobs are not guaranteed in every search. Filters and skipNoLeads can further reduce results.

**Does a username count as a contact clue?**

No. With skipNoLeads: true , a username alone does not qualify. The row needs a contact, location, organization, website, or social clue. An article URL is not automatically the author's website.

## Related social media & ads sources

- [Douban Films, Books & Music | Ratings, Genres & Synopses](douban-com.md)
- [Facebook Ad Library Public Ads Database](facebook-com.md)
- [Google Ads Transparency Creatives | Headlines & Formats](google-ads-transparency-vn.md)
- [IMDb Film & TV Titles | Ratings, Votes, Genres & Cast](imdb-com.md)
- [Nextdoor Local Businesses | Phones, Addresses & Categories](nextdoor-com.md)
- [Public Telegram Channel Posts | Views, Forwards & Reactions](telegram-com.md)
- [Reddit posts | subreddit and score](reddit-com.md)
- [TikTok Ad Creative Intelligence & Commercial Library](tiktok-ads-com.md)
- [TikTok Hashtag Videos | Plays, Likes & Sound Titles](tiktok-com.md)
- [YouTube Shorts | Views, Channels & Video Links](youtube-shorts-scraper.md)
- [YouTube Videos | Views, Length & Channels](youtube-research-scraper.md)

_Generated 2026-11-30 from the live shop catalog, the Actor schemas and README, and the channel configs. Every link returned HTTP 200 when generated._
