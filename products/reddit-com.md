# Reddit posts | subreddit and score

**Reddit 帖子表｜版块与评分**

Social media & ads / 社媒与广告 · Source: reddit.com · Full web page: [https://kaneliu120.github.io/datasets/reddit-com/](https://kaneliu120.github.io/datasets/reddit-com/)

A spreadsheet of public Reddit posts from one subreddit, optionally narrowed by search words, one row per post with its score and number of comments.

| | |
|---|---|
| Coverage | Public Reddit posts, subreddit feeds, search results, comment threads and community metadata, one row per entity. |
| Collection modes | Browse subreddit feeds, Search selected communities, Search across Reddit, Use a topic catalog, Collect specific posts |
| Row contract | 1 row = 1 entity. Each row is one public Reddit post from the Subreddit you enter without r/. |
| Output fields | 81 documented; free sample has 7 columns |
| Order size | 1–100,000 rows per shop order (default 200) |

## Where to get it

| Channel | Link |
|---|---|
| OpenData Shop | [Order as CSV or Excel (English product page)](https://shop.opendata.best/products/reddit-posts-list) |
| OpenData Shop | [中文商品页](https://shop.opendata.best/products/reddit-posts-list?lang=zh) |
| Free sample | [Online sample preview](https://shop.opendata.best/samples/reddit-posts-list) |
| Free sample | [Download the sample CSV (no login)](https://shop.opendata.best/samples/reddit-posts-list.csv) |
| Claude | [Connect Claude to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-claude) |
| Gemini | [Connect Gemini CLI to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-gemini) |
| MCP gateway | [OpenAPI description of this source's MCP tool](https://ai.opendata.best/s/reddit-com/openapi.json) |
| Apify Store | [Apify Actor reddit-scraper](https://apify.com/lentic_clockss/reddit-scraper) |
| x402 (USDC on Base) | [OpenAPI description, pay per row without an account](https://x402.opendata.best/s/reddit-com/openapi.json) |
| RapidAPI | [RapidAPI listing (Media and Community Data team)](https://rapidapi.com/opendata-best-media-and-community-data/api/reddit-posts-comments-and-subreddits-data) |
| n8n | [n8n-nodes-opendata-actors (OpenData Catalog node, source reddit-com)](https://www.npmjs.com/package/n8n-nodes-opendata-actors) |
| Wiki | [Encyclopedia article for this Actor / Worker](https://kaneliu120.github.io/wiki/actors/reddit-com/) |
| Wiki | [Directory of all public Apify Actors and Workers](https://kaneliu120.github.io/wiki/apify-actors/) |
| Hugging Face | [Sample CSV on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/samples/reddit-posts-list.csv) |
| Hugging Face | [Product documentation on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/products/reddit-com.md) |
| Web page | [https://kaneliu120.github.io/datasets/reddit-com/](https://kaneliu120.github.io/datasets/reddit-com/) |

MCP endpoint for this source: `https://ai.opendata.best/s/reddit-com/mcp` · all sources: `https://ai.opendata.best/mcp` (MCP clients only).

x402 pay-per-call endpoint: `https://x402.opendata.best/s/reddit-com/v1/search` (402 quote, USDC on Base).

## Overview

You get a file with one row per public Reddit post, read from the subreddit you choose. You can compare community topics without opening every thread.

You can read post titles and see the community and poster’s Reddit username. Public vote scores and comment counts show how much response a post received. Topic labels, called flair on Reddit, help you group discussions. Posting times and thread links let you place each conversation in context. Phone numbers or emails appear only if someone typed them into the post.

### What the file contains

- **Posts and their authors.** You can read post titles and see which subreddit they came from and the poster’s Reddit username.
- **Votes and discussion.** You can compare public vote scores and comment counts to find posts that drew the most responses.
- **Topics, dates and links.** You get topic labels, posting times and thread links to group discussions and review the original posts.

### What does Reddit Scraper do?

Reddit Scraper collects public content from reddit.com. Use it to find hiring discussions, research community interests or monitor mentions. It returns one entity per row, identified by `rowType`.

- **Subreddit feeds:** fill `subreddits` to browse posts sorted by `new`, `hot` or `top`.
- **Keyword search:** fill `searchQueries`; add `subreddits` to search within selected communities, or leave them empty for site-wide search.
- **Topic catalog:** choose `subredditCatalog` to use a built-in list of communities.
- **Optional rows:** `includeComments`, `includeSubredditMeta` and `includeUserMeta` are off by default; each added row is billed at the post price and shares the row limit.

### What data can you extract from Reddit?

Fields depend on the row type and what Reddit supplies. Optional fields can be absent; an empty field does not mean zero.

#### Post rows

| Field | Description | Example |
| --- | --- | --- |
| `rowType` | Kind of row | `post` |
| `id` | Identifier for this row | `examplepost` |
| `postId` | Reddit post identifier | `examplepost` |
| `subreddit` | Community without the prefix | `forhire` |
| `title` | Post title | `Example hiring discussion` |
| `url` | Link to the Reddit thread | `https://www.reddit.com/r/forhire/comments/examplepost/` |
| `author` | Public username | `example_user` |
| `body` | Self-post text | `Example post text.` |
| `score` | Observed score, not an exact vote count | `12` |
| `upvoteRatio` | Observed positive-vote ratio | `0.9` |
| `numComments` | Comment count reported by Reddit | `8` |
| `createdAt` | Creation time in UTC | `2026-10-20T09:00:00Z` |
| `scrapedAt` | Collection time in UTC | `2026-10-24T09:00:00Z` |

#### Comment rows

| Field | Description | Example |
| --- | --- | --- |
| `rowType` | Kind of row | `comment` |
| `postId` | Parent post identifier | `examplepost` |
| `postAuthor` | Parent post's author | `example_user` |
| `body` | Comment text | `Example reply.` |
| `parentId` | Parent post or comment identifier | `t3_examplepost` |
| `depth` | Zero for top-level comments; higher for replies | `0` |
| `commentTreeComplete` | Whether the returned comment slice was complete | `false` |

#### Subreddit rows

| Field | Description | Example |
| --- | --- | --- |
| `rowType` | Kind of row | `subreddit` |
| `displayName` | Community display name | `forhire` |
| `subscribers` | Reported subscriber count | `100000` |
| `publicDescription` | Community introduction | `Example community description.` |

#### User rows

These describe authors of collected posts, not an independent username search.

| Field | Description | Example |
| --- | --- | --- |
| `rowType` | Kind of row | `user` |
| `author` | Public username | `example_user` |
| `authorFullname` | Identifier for joining author records | `t2_exampleuser` |
| `linkKarma` | Reported post karma | `250` |
| `commentKarma` | Reported comment karma | `800` |

<details>
<summary>Full output schema</summary>

Fields available across the four row types are listed below; not every field appears on every row.

- Identity and content: `rowType`, `id`, `postId`, `subreddit`, `title`, `url`, `permalink`, `author`, `authorFullname`, `body`, `selftextHtml`, `createdAt`, `scrapedAt`.
- Post details: `score`, `upvoteRatio`, `numComments`, `flair`, `flairRichtext`, `flairType`, `flairTemplateId`, `flairBackgroundColor`, `flairTextColor`, `authorFlair`, `authorFlairRichtext`, `authorFlairTemplateId`, `distinguished`, `stickied`, `locked`, `archived`, `isOriginalContent`, `isMeta`, `isNsfw`, `isSelf`, `spoiler`, `thumbnail`, `thumbnailWidth`, `thumbnailHeight`, `externalUrl`, `domain`, `matchedQueries`.
- Comment details: `commentsFetched`, `postAuthor`, `parentId`, `depth`, `commentOffset`, `scoreHidden`, `isSubmitter`, `commentTreeComplete`, `commentTruncated`, `moreChildrenPending`, `permalink`, `editedAt`, `childCount`, `bodyHtml`, `locked`, `archived`, `isRemoved`, `languageCode`, `awardings`.
- Community details: `displayName`, `publicDescription`, `description`, `subscribers`, `activeUserCount`, `accountsActive`, `over18`, `lang`, `headerImg`, `iconImg`, `communityIcon`, `bannerImg`, `submitText`, `submissionType`.
- User details: `linkKarma`, `commentKarma`, `totalKarma`, `awardeeKarma`, `awarderKarma`, `isMod`, `verified`, `hasVerifiedEmail`, `isGold`, `isEmployee`, `profileSubreddit`.
- Size indicators: `rowTruncated`, `rowBytes`.

`author` is the post or comment author; `postAuthor` identifies the parent post author on comment rows. `commentsFetched` counts comment rows for a post in this batch; `matchedQueries` holds up to 10 matching terms; `commentOffset` is a position in the comment slice, not a permanent ranking; `rowTruncated`/`rowBytes` mark shortened content and its original size.

Comment `permalink` points to the comment itself; `url` remains the parent post link. Optional fields are emitted only when the source supplies them. The current APQ comment source does not provide `controversiality`. Post rows without a nonblank `postId`, `title` or `url` are rejected before delivery and billing.

</details>

### How to scrape Reddit

1. Open Reddit Scraper in Apify Console. A free Apify account is enough to try it.
2. Fill a target field, such as `subreddits` with `forhire`.
3. Set `maxResults` to `5` for your first run.
4. Click **Start** and wait for the run to finish.
5. Download the dataset or read it through the API.

An empty input `{}` starts an example run using r/forhire, `sort="new"`, `timeFilter="week"` and at most 3 rows. Comments and metadata are off. Normal start and row charges apply. Filling a target field selects the matching collection behaviour automatically; there is no mode selector.

#### Browse subreddit feeds

Fill `subreddits` with names, with or without `r/`, and leave `searchQueries` empty. Choose `top` for highest-scored posts within `timeFilter`. That time filter does not restrict `new` or `hot` feeds.

#### Search selected communities

Fill both `subreddits` and `searchQueries`. Each community is searched for the supplied terms. Duplicate posts are removed from the delivered results.

#### Search across Reddit

Use `searchQueries` with `subreddits=[]`. A `searchQueries-only` input also searches site-wide. In Console, clear the sample r/forhire value if you want site-wide results.

#### Use a topic catalog

Fill `subredditCatalog` with a supported topic. Its community list is combined with any explicit `subreddits`, without duplicates. This can select several communities, so start with a small row limit and maximum cost.

#### Collect specific posts

Fill `postIds` with post ids, `t3_` fullnames or post links. Each id becomes one row with the post's comments count, gallery, flair, awardings and full self-text; dead ids are reported, not billed. This mode returns details for named ids and does not browse feeds, so do not combine it with `subreddits`, `searchQueries` or `subredditCatalog`.

### What you can do with it

- Sort by public vote score to compare interest in posts.
- Compare comment counts to find topics with more replies.
- Filter by topic label to compare similar discussions.

### Why use this Reddit scraper?

- **Pay per delivered row.** Collection attempts do not count as rows.
- **Keep delivered results.** A run that reaches its timeout delivers the rows collected so far and gives you a cursor to continue.
- **Understand failures.** Input errors name the field to fix; `ERROR_SUMMARY` records collection failures.
- **Avoid invented values.** Missing optional data stays absent or empty.
- **Handle several inputs.** Collect across communities or keywords in one run.
- **No Reddit account setup.** You do not need a Reddit login, Reddit API key or proxy setup.

## 中文说明

每条是一则来自所填“版块（subreddit）”的公开 Reddit 帖子，名称不带 r/。可加“搜索词”，选择“帖子排序方式”和“时间范围”，再设所需条数，比较社区讨论。

你会得到一份文件，每条是一则公开的 Reddit 帖子，来自你选择的版块。你可以比较社区话题，不必逐个打开讨论串。

你可以阅读帖子标题，查看所属社区和发帖人的 Reddit 用户名。公开投票得分和评论数量反映帖子的回应情况。话题标签在 Reddit 上称为 flair，方便将讨论分组。发帖时间和讨论串链接有助于了解每场讨论的背景。电话或邮箱仅在有人写进帖子时提供。

- **帖子与作者**：你可以阅读帖子标题，查看所属版块和发帖人的 Reddit 用户名。
- **投票与讨论**：你可以比较公开投票得分和评论数量，找出回应最多的帖子。
- **话题、日期与链接**：你会得到话题标签、发帖时间和讨论串链接，便于分组讨论和查看原帖。

**用法**

- 按公开投票得分排序，比较帖子受关注的程度。
- 比较评论数量，找出回复较多的话题。
- 按话题标签筛选，比较相似讨论。

**限制**

- 每笔订单覆盖一个无需登录的公开版块，不含私密社区、全站搜索、私信或单独的评论条目。
- 跳过已删除作者和 AutoModerator 发的帖子，并标记成人内容帖子。
- “时间范围”仅适用于“得分最高”和填写“搜索词”的搜索。
- 可要 1 至 100,000 条；电话和邮箱仅在写进帖子时提供。

## Input parameters

All 16 parameters of the Apify Actor `lentic_clockss/reddit-scraper` (from its input schema).

| Parameter | Title | Type | Default / allowed | What it does |
|---|---|---|---|---|
| `subreddits` | Subreddits | array | — | Subreddit names to scrape (with or without r/). Example: ["forhire", "freelance"]. Fill this, Search Queries, or Subreddit catalog topic — any one is enough. Explicitly pass an empty array (subreddits=[]) with searchQueries for a site-wide Reddit search. Omitting subreddits and all other targets defaults to r/forhire; a searchQueries-only input also runs a site-wide search. |
| `searchQueries` | Search Queries | array | — | Keywords to search. With subreddits set, searches inside each subreddit. With subreddits empty, runs a site-wide Reddit search. If empty while subreddits are set, scrapes the subreddit feed (new/hot/top) without keyword filtering. |
| `subredditCatalog` | Subreddit catalog topic | string | one of `hiring`, `programming`, `housing`, `tickets`, `local`, `classifieds`, `remote_jobs`, `startups` | Pick a built-in topic instead of naming subreddits. Its subreddit list is merged with Subreddits (deduplicated). Enough on its own to start a run. |
| `postIds` | Post IDs or URLs | array | — | Collect specific posts by id or link instead of a feed: t3_ fullnames, bare ids, or reddit.com/r/ /comments/ permalinks. Detail mode returns one row per post with the full post record and is not combined with Subreddits or Search Queries. |
| `maxResults` | Max results per subreddit | integer | default `70`; 1–5000 | Most rows for each subreddit (or for each search query when no subreddit is given). Default 70; larger numbers are collected in parts of 70. Posts and optional comment, community and user rows share this limit and are billed at the same price per row. The whole run stops at your maximum total charge. Free Apify plan: up to 200 rows per run and 10 runs of this Actor (limits set by the Actor developer). |
| `sort` | Sort Order | string | default `"new"`; one of `new`, `hot`, `top`, `relevance` | How to sort results. 'new' for latest, 'hot' for trending, 'top' for highest scored, 'relevance' for search relevance (only with searchQueries — listing mode falls back to 'new'). |
| `timeFilter` | Time Filter | string | default `"week"`; one of `hour`, `day`, `week`, `month`, `year`, `all` | Time range filter. Applies to 'top' sort and search results. |
| `includeComments` | Include Comments | boolean | default `false` | Add available comments and nested replies as separate billed rows. Comments share the maxResults limit with posts and other enabled rows; complete threads are not guaranteed. |
| `maxComments` | Max Comments Per Post | integer | default `10`; 1–100 | Maximum comment rows per post, including available nested replies, when includeComments is enabled. The remaining maxResults limit can reduce this number. |
| `expandCommentSubtrees` | Expand Missing Comment Replies | integer | default `0`; 0–25 | When includeComments is on, spend up to this many extra requests filling replies that the comment page left out. Each expansion is one request and still counts against maxComments. Set 0 to turn it off. |
| `allowListingFallback` | Allow top/week fallback | boolean | default `false` | Allow an empty top/week subreddit feed to retry as new, without a time restriction. Leave off to keep the requested sort and time range. |
| `includeSubredditMeta` | Include community details | boolean | default `false` | Add public details for communities found in collected posts as separate subreddit rows. Each row is billed at the same price and counts toward maxResults. |
| `includeUserMeta` | Include author details | boolean | default `false` | Add available public details for post authors as separate user rows, such as karma and account creation time. Each row is billed at the same price and counts toward maxResults. |
| `expandRelatedSubreddits` | Expand related subreddits | boolean | default `false` | When a subreddits entry names a catalog topic (hiring, programming, housing, tickets, local, classifieds, remote_jobs, startups), expand it into the full subreddit list for that topic. Without this flag a topic token is passed through verbatim. |
| `workerBaseUrl` | Developer testing | string | — | Leave empty. Used only by the developer for testing. |
| `cursor` | Continue from cursor | string | — | Continue a run that stopped at its time limit or was aborted gracefully: paste RUN_SUMMARY.nextCursor from that run and keep the rest of the input the same. A cursor works once and is valid for 6 hours. Usually leave empty. |

### Example input

**Example input**

```json
{
  "subreddits": [
    "forhire"
  ],
  "maxResults": 5
}
```

**Example input**

```json
{
  "subreddits": [
    "forhire"
  ],
  "searchQueries": [
    "python jobs"
  ],
  "timeFilter": "month",
  "maxResults": 5
}
```

**Example input**

```json
{
  "subreddits": [],
  "searchQueries": [
    "python jobs"
  ],
  "maxResults": 5
}
```

## Output fields

| Field | Type | Title | Description |
|---|---|---|---|
| `rowType` | string | Row type | Whether this billed row describes a post, comment, community or user. |
| `id` | string | Row ID | Identifier of this row: a post or comment ID, a community or user identifier, or a generated comment identifier when Reddit omits one. |
| `postId` | string | Post ID | Reddit post identifier (t3 short id without the prefix). |
| `subreddit` | string | Subreddit | Source subreddit without the r/ prefix. |
| `title` | string | Title | Reddit post title, or subreddit title when rowType=subreddit. |
| `url` | string | Reddit URL | Canonical Reddit post URL. |
| `permalink` | string | Permalink | Reddit permalink. Comment rows preserve the comment's own absolute link, while url is the parent post link. |
| `author` | string | Author | Reddit username of the post or comment author. |
| `authorFullname` | string | Author fullname | Reddit t2_* fullname of the author — the join key to rowType=user rows. |
| `authorFlair` | string | Author flair | Author flair text on the parent subreddit when present. |
| `authorFlairRichtext` | array | Author flair richtext | Structured author flair (emoji/text segments) from Reddit. |
| `authorFlairTemplateId` | string | Author flair template id | Subreddit flair template id for the author flair. |
| `body` | string | Body | Self-post text or comment body. |
| `selftextHtml` | string | Selftext HTML | Post body formatted as HTML, when Reddit supplies it. |
| `score` | integer \| null | Score | Observed Reddit score at scrape time (not an exact count). |
| `scoreHidden` | boolean | Score hidden | Reddit flag: the comment's score is temporarily hidden. |
| `controversiality` | integer | Controversiality | Legacy Reddit controversiality marker. The current APQ comment source does not provide this field. |
| `bodyHtml` | string | Comment HTML | Comment body HTML when supplied by Reddit. |
| `editedAt` | string | Edited at | Source-reported edit time, distinct from createdAt. |
| `childCount` | integer | Child count | Source-reported child reply count, not the number collected. |
| `distinguished` | string \| null | Distinguished | Moderator/admin distinguished flag (null, 'moderator', 'admin', or a special string). |
| `stickied` | boolean \| null | Stickied | Post or comment is stickied in the listing. |
| `locked` | boolean \| null | Locked | Post is locked against new comments. |
| `archived` | boolean \| null | Archived | Post is archived (read-only). |
| `isSubmitter` | boolean | Is submitter | Whether the comment author is the post author (OP). |
| `isOriginalContent` | boolean | Original content | Reddit OC flag on the post. |
| `isMeta` | boolean | Meta post | Reddit meta flag on the post. |
| `upvoteRatio` | number \| null | Upvote ratio | Reddit upvote ratio at scrape time. |
| `numComments` | integer \| null | Comment count | Number of Reddit comments reported for the post. |
| `flair` | string | Flair | Post flair text when available. |
| `flairRichtext` | array | Flair richtext | Structured post flair (emoji/text segments) from Reddit. |
| `flairType` | string | Flair type | Reddit link_flair_type (text or richtext). |
| `flairTemplateId` | string | Flair template id | Subreddit flair template id for the post flair. |
| `flairBackgroundColor` | string | Flair background color | Hex color for the post flair background. |
| `flairTextColor` | string | Flair text color | 'light' or 'dark' flair text color. |
| `createdAt` | string \| null | Created at | UTC creation timestamp for the entity. |
| `isNsfw` | boolean \| null | NSFW | Whether Reddit marks the post as over 18. |
| `isSelf` | boolean \| null | Self post | Whether the post is a Reddit self-post. |
| `spoiler` | boolean | Spoiler | Reddit spoiler flag on the post. |
| `thumbnail` | string | Thumbnail | Thumbnail URL or Reddit placeholder value (self/default/nsfw/spoiler). |
| `thumbnailWidth` | integer | Thumbnail width | Thumbnail image width in pixels when Reddit supplies it. |
| `thumbnailHeight` | integer | Thumbnail height | Thumbnail image height in pixels when Reddit supplies it. |
| `externalUrl` | string | External URL | Outbound URL for link posts when available. |
| `domain` | string | Domain | Reddit 'domain' of the outbound link (self. for self-posts). |
| `scrapedAt` | string | Scraped at | UTC timestamp when the row was parsed and saved. |
| `commentsFetched` | integer | Comments fetched | Number of comment rows collected with this post in the current batch. |
| `commentTreeComplete` | boolean | Comment tree complete | Whether the returned comment slice was exhausted without additional comment markers or truncation. This does not guarantee a complete historical thread. |
| `commentTruncated` | boolean | Comment truncated | Whether the comment limit stopped collection before the available comment slice was exhausted. |
| `moreChildrenPending` | integer | More-children pending | Number of additional comments indicated by Reddit that were not expanded. |
| `postAuthor` | string | Post author | Author copied from the parent post onto a comment row. |
| `parentId` | string | Parent id | t1_* parent comment fullname for replies, or t3_* post fullname for top-level comments. |
| `depth` | integer | Comment depth | 0 for top-level, 1+ for nested replies. |
| `commentOffset` | integer | Comment offset | Position in the collected comment slice, requested with top sorting; not a permanent ranking. |
| `matchedQueries` | array | Matched queries | Search queries that surfaced this post (merged across targets; capped at 10). |
| `displayName` | string | Display name | Subreddit display_name (rowType=subreddit). |
| `publicDescription` | string | Public description | Subreddit public_description field. |
| `description` | string | Description | Subreddit long description. |
| `subscribers` | integer | Subscribers | Subreddit subscriber count. |
| `activeUserCount` | integer | Active user count | Subreddit active user count. |
| `accountsActive` | integer | Accounts active | Subreddit accounts_active count. |
| `over18` | boolean | Over 18 | Subreddit NSFW flag. |
| `lang` | string | Language | Subreddit language code. |
| `headerImg` | string | Header image | Subreddit header image URL. |
| `iconImg` | string | Icon image | Subreddit or user profile icon URL. |
| `communityIcon` | string | Community icon | Subreddit community_icon URL. |
| `bannerImg` | string | Banner image | Subreddit banner image URL. |
| `submitText` | string | Submit text | Subreddit submit_text helper shown on post forms. |
| `submissionType` | string | Submission type | Subreddit submission_type (any/link/self). |
| `linkKarma` | integer | Link karma | Reddit link_karma on the user about record. |
| `commentKarma` | integer | Comment karma | Reddit comment_karma on the user about record. |
| `totalKarma` | integer | Total karma | Reddit total_karma on the user about record. |
| `awardeeKarma` | integer | Awardee karma | Reddit awardee_karma on the user about record. |
| `awarderKarma` | integer | Awarder karma | Reddit awarder_karma on the user about record. |
| `isMod` | boolean | Is moderator | Whether the user moderates at least one subreddit. |
| `verified` | boolean | Verified | Reddit verified flag on the user. |
| `hasVerifiedEmail` | boolean | Has verified email | Whether the user has verified an email. |
| `isGold` | boolean | Is gold | Reddit premium/gold flag on the user. |
| `isEmployee` | boolean | Is employee | Whether the user is a Reddit employee. |
| `profileSubreddit` | object \| null | Profile subreddit | User profile subreddit metadata (display_name/subscribers/icon_img). |
| `rowTruncated` | boolean | Row truncated | Row payload exceeded the per-row byte cap and was trimmed; see rowBytes. |
| `rowBytes` | integer | Row bytes | Original row size in bytes before truncation. |

## Sample preview

All 2 rows of the free sample, one column per line; personal contact columns removed and emails masked. [Full sample CSV](https://shop.opendata.best/samples/reddit-posts-list.csv)

| Column | Row 1 | Row 2 |
|---|---|---|
| `title` | Best pour-over setup under $50? | Oven spring checklist that actually helped |
| `subreddit` | Coffee | Sourdough |
| `score` | 412 | 228 |
| `numComments` | example | example |
| `flair` | example | example |
| `createdAt` | 2026-03-12T14:00:00Z | 2026-04-02T09:30:00Z |
| `url` | https://www.reddit.com/r/Coffee/comments/10481234/example/ | https://www.reddit.com/r/Coffee/comments/20489901/example/ |

Posts by deleted authors and AutoModerator are skipped; phone numbers and emails appear only if typed into a post.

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
Use the OpenData MCP server to collect Reddit posts data. Request: Subreddit: entrepreneur; Order of posts: Hot (as on the subreddit page). Return up to 20 rows (one row per entity) as a table with these columns: title, subreddit, author, score, numComments, flair, createdAt, url. Tell me how many rows were delivered and what they cost before showing them.
```

**Prompt to analyse the CSV**

```text
I attached a CSV export of Reddit posts (7 columns, one row per entity). Sort by public vote score to compare interest in posts. Compare comment counts to find topics with more replies. Filter by topic label to compare similar discussions. Use only the values in the file and point out empty columns instead of guessing. Note: Posts by deleted authors and AutoModerator are skipped; phone numbers and emails appear only if typed into a post.
```

## n8n, Clay and Make

All three run `lentic_clockss/reddit-scraper` with your Apify token; cap spending with `maxTotalChargeUsd`.

**Apify API**

```bash
curl -X POST "https://api.apify.com/v2/acts/lentic_clockss~reddit-scraper/run-sync-get-dataset-items?maxTotalChargeUsd=1" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"subreddits": ["forhire"], "maxResults": 5}'
```

**n8n**: Apify node ([integration docs](https://docs.apify.com/platform/integrations/n8n)) → *Run an Actor and get dataset* → Actor `lentic_clockss/reddit-scraper` → paste the example input. Or the [n8n-nodes-opendata-actors](https://github.com/kaneliu120/n8n-nodes-opendata-actors) community node with *Max Total Charge (USD)* (`maxTotalChargeUsd`, default $1).

**Clay**: *Run Apify Actor* ([Clay × Apify](https://www.clay.com/integrations/data-provider/apify)); replace the `{{…}}` placeholder with a column reference.

```json
{
  "actorId": "lentic_clockss/reddit-scraper",
  "input": {
    "subreddits": [
      "{{Subreddits}}"
    ],
    "maxResults": 5
  }
}
```

**Make**: Apify *Run an Actor* ([integration docs](https://docs.apify.com/platform/integrations/make)) with *Run synchronously* → *Get Dataset Items* (`defaultDatasetId`) → Google Sheets / CRM.

## Pricing, billing and limits

- One delivered row = one billable unit on every channel. A confirmed empty result, an input error, a source failure or a timeout creates no billable rows.
- OpenData Shop: first 1,000 rows $5.00 per 1,000, additional rows $3.00 per 1,000, $1.00 minimum. Missing rows are credited to your account balance automatically ([refund policy](https://shop.opendata.best/pages/refund)).
- Apify: $0.002 per delivered row (Free plan) plus a $0.005 start event per GB of memory.
- MCP gateway: $0.005 per delivered row (prepaid OpenData balance).
- x402: $0.003 per delivered row in USDC on Base.

### How much does it cost to scrape Reddit?

Pricing is pay per event: $0.005 per start event and $0.002 per delivered row. The start fee is one event per GB of Actor memory, minimum one event; at 512–1,024 MB that is $0.005 per start.

| Apify plan | Price per row | Price per 1,000 rows |
| --- | --- | --- |
| Free | $0.002 | $2.00 |
| Starter | $0.0018 | $1.80 |
| Scale | $0.0016 | $1.60 |
| Business | $0.0014 | $1.40 |
| Platinum | $0.0014 | $1.40 |
| Diamond | $0.0014 | $1.40 |

Higher Apify plans receive automatic volume discounts down to $1.40 per 1,000 rows. Post, comment, subreddit and user rows all count at the same rate.

- `maxResults` applies to each subreddit, or each query when searching site-wide. The default is `70`; larger requests are collected in parts of 70.
- Optional rows share that limit; enabling them can reduce the number of posts delivered.
- Free-plan users are limited to 200 rows per run and 10 runs of this Actor. These are developer-set limits. Paid plans do not have the 10-run cap.
- Set **Maximum cost per run** in run options (`maxTotalChargeUsd` in the API) to cap the whole run, regardless of input count.
- The Apify Free plan includes **$5.00** in monthly usage credit (about **2,499 rows** at `$0.002` per row across Free-plan runs capped at 200 rows per run).

Example: 3 subreddits returning 50 rows each produce 150 rows. On the Free plan, those rows cost 150 × $0.002 + $0.005 for one start = **$0.305**. Fewer delivered rows mean fewer row charges; the start fee still applies.

### Limitations

- Each order covers one public subreddit without login, not private communities, sitewide searches, private messages or individual comment rows.
- Posts by deleted authors and AutoModerator are skipped, and adult-content posts are flagged.
- Time window applies only to Highest score first and searches with Search words.
- You can order 1 to 100,000 rows; phone numbers and emails appear only if typed into a post.

- Public content only; private communities and restricted content are not supported.
- Search results are not a complete archive or a real-time stream.
- Deleted or removed comment bodies are skipped. Missing author details and hidden scores can reduce available fields.
- Comment and metadata collection can fail independently of post collection. A post row does not guarantee accompanying optional rows.
- `timeFilter` does not filter `new` or `hot` feeds. Enabling `allowListingFallback` can replace an empty weekly top feed with unrestricted new posts.
- Source availability, duplicate removal and row limits can leave fewer rows than requested. Read the run summary before treating a short result as exhaustive.
- A plain (not graceful) abort stops the run immediately and delivers nothing.

## FAQ

**What information is in the Reddit posts file?**

Each row describes a public post, with its title, community and poster’s Reddit username. You can compare public vote scores and comment counts to find posts that drew responses. Topic labels, called flair, help you group discussions. Posting times and links let you return to the original threads.

**How do I choose a subreddit or keyword for a Reddit export?**

Enter a subreddit name without r/, for example entrepreneur, and if you like search words such as shopify app to search inside it, then set the number of rows. You can also pick the order of posts, Hot (as on the subreddit page), Newest first or Highest score first, and a time window such as Past week or Past year, which applies to Highest score first and to searches.

**Does the Reddit export include private subreddits or deleted posts?**

No. Only public posts are collected, without a login; private and login-gated subreddits and private messages are out of scope. Posts by deleted authors and AutoModerator are skipped, and adult-content posts are flagged. Rows carry the poster's Reddit username; a phone number or email appears only if the poster typed it into the post. An order can ask for 1 to 100,000 rows.

**How can I research a niche's questions on Reddit?**

Order the hot posts of a subreddit, for example entrepreneur with 50 rows, or a search inside it. Sort by public vote score and comment count to see which questions and topics drew the most replies. Group by topic label, called flair on Reddit, to compare question types.

**When will my Reddit posts file arrive?**

Posts are collected from public Reddit pages after you pay. Most orders arrive within 24–48 hours of payment and the latest is 72 hours; the file is downloaded from the order page. If the subreddit or search returns fewer posts than you paid for, for example after deleted and AutoModerator posts are skipped, the amount for the missing rows is credited to your account balance automatically.

## Related social media & ads sources

- [Douban Films, Books & Music | Ratings, Genres & Synopses](douban-com.md)
- [Facebook Ad Library Public Ads Database](facebook-com.md)
- [Google Ads Transparency Creatives | Headlines & Formats](google-ads-transparency-vn.md)
- [Hacker News feed | Ask, Show, Jobs](hackernews-com.md)
- [IMDb Film & TV Titles | Ratings, Votes, Genres & Cast](imdb-com.md)
- [Nextdoor Local Businesses | Phones, Addresses & Categories](nextdoor-com.md)
- [Public Telegram Channel Posts | Views, Forwards & Reactions](telegram-com.md)
- [TikTok Ad Creative Intelligence & Commercial Library](tiktok-ads-com.md)
- [TikTok Hashtag Videos | Plays, Likes & Sound Titles](tiktok-com.md)
- [YouTube Shorts | Views, Channels & Video Links](youtube-shorts-scraper.md)
- [YouTube Videos | Views, Length & Channels](youtube-research-scraper.md)

_Generated 2026-11-30 from the live shop catalog, the Actor schemas and README, and the channel configs. Every link returned HTTP 200 when generated._
