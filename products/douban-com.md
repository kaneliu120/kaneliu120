# Douban Films, Books & Music | Ratings, Genres & Synopses

**豆瓣电影、图书、音乐数据表｜评分、类型、简介一次导出**

Social media & ads / 社媒与广告 · Source: douban.com · Full web page: [https://kaneliu120.github.io/datasets/douban-com/](https://kaneliu120.github.io/datasets/douban-com/)

A spreadsheet of Douban title pages: search in Chinese or English or send Douban subject IDs, and get one row per title with its Douban rating, votes and details.

| | |
|---|---|
| Coverage | Douban movie, TV, book and music records, ratings, cast, reviews, member profiles and group topics, one row per entity. |
| Collection modes | Automatic (`auto`), Subject search (`search`), Subject details (`subjects`), People (`celebrities`), Members (`users`), Group topics (`groups`), Film tags (`tags`) |
| Row contract | 1 row = 1 entity. Each row is one public Douban film, TV series, book or music title. |
| Output fields | 100 documented; free sample has 16 columns, collected 2026-11-27 |
| Order size | 1–7,000 rows per shop order (default 200) |

## Where to get it

| Channel | Link |
|---|---|
| OpenData Shop | [Order as CSV or Excel (English product page)](https://shop.opendata.best/products/douban-titles) |
| OpenData Shop | [中文商品页](https://shop.opendata.best/products/douban-titles?lang=zh) |
| Free sample | [Online sample preview](https://shop.opendata.best/samples/douban-titles) |
| Free sample | [Download the sample CSV (no login)](https://shop.opendata.best/samples/douban-titles.csv) |
| Claude | [Connect Claude to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-claude) |
| Gemini | [Connect Gemini CLI to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-gemini) |
| MCP gateway | [OpenAPI description of this source's MCP tool](https://ai.opendata.best/s/douban-com/openapi.json) |
| Apify Store | [Apify Actor douban-scraper](https://apify.com/lentic_clockss/douban-scraper) |
| x402 (USDC on Base) | [OpenAPI description, pay per row without an account](https://x402.opendata.best/s/douban-com/openapi.json) |
| RapidAPI | [RapidAPI listing (Media and Community Data team)](https://rapidapi.com/opendata-best-media-and-community-data/api/douban-movies-books-and-community-data) |
| APIHub.io gateway | [OpenAPI 3.0 description of the APIHub.io gateway](https://ah-douban-com.opendata.best/s/douban-com/openapi.json) |
| n8n | [n8n-nodes-opendata-actors (OpenData Catalog node, source douban-com)](https://www.npmjs.com/package/n8n-nodes-opendata-actors) |
| Wiki | [Encyclopedia article for this Actor / Worker](https://kaneliu120.github.io/wiki/actors/douban-com/) |
| Wiki | [Directory of all public Apify Actors and Workers](https://kaneliu120.github.io/wiki/apify-actors/) |
| Hugging Face | [Sample CSV on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/samples/douban-titles.csv) |
| Hugging Face | [Product documentation on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/products/douban-com.md) |
| Web page | [https://kaneliu120.github.io/datasets/douban-com/](https://kaneliu120.github.io/datasets/douban-com/) |

MCP endpoint for this source: `https://ai.opendata.best/s/douban-com/mcp` · all sources: `https://ai.opendata.best/mcp` (MCP clients only).

x402 pay-per-call endpoint: `https://x402.opendata.best/s/douban-com/v1/search` (402 quote, USDC on Base).

## Overview

You get a file with one row per title, read from public Douban search results or subject pages. Search by title, director or author, or provide subject numbers or links for more detail.

You can compare titles, years and ratings with vote counts, alongside short summaries, cover images and links. Film and series lookups describe the story and genre. You can see where and when a title was released and who directed or appeared in it, with languages and running times. Book lookups add authors, publishers, ISBN book numbers and page counts.

Coverage includes films, TV series, books and music, with text in Simplified Chinese and ratings on Douban's 10-point scale.

### What the file contains

- **Titles and pictures.** You get titles, years and categories, with short summaries, cover images and links to the public Douban pages.
- **Ratings and votes.** You can compare Douban ratings on a 10-point scale and the number of votes for each title.
- **Film and series details.** Film and series lookups describe the story and genre, with running times to compare titles.
- **Release and production details.** Film and series lookups add countries, languages and release dates, with director and cast names to explore who made each title.
- **Book details.** Book subject lookups add authors and publishers, with ISBN book numbers and page counts.

### What does Douban Scraper do?

Douban Scraper reads the pages Douban publishes for visitors and turns them into rows. No browser, login or account is involved; nothing is read from a member's private area.

- **Subject search** (`keywords`): matching titles with rating, year and cover, in Chinese or English.
- **Subject details** (`subjectIds` with `subjectType`): one row per film, TV series, book or album.
- **Extra rows** (`includeReviews`, `includeInterests`, `includeCelebrities`, `includePhotos`): one row per review, short comment, cast member or still, each billed toward the same limit.
- **People** (`celebrityIds`): a director or actor, plus a row per work with `includeWorks`.
- **Members** (`userIds`): a public profile's published fields.
- **Group topics** (`groupIds`): topic rows with authors and reply counts.
- **Tags** (`tags` view): the film tag list for building searches.

Filling one target field picks the view automatically. Douban's own site is read in Simplified Chinese as it writes it.

### What data can you extract from Douban?

Fields depend on the row type and on what Douban publishes. A value Douban does not show stays empty or `null`.

#### Subject rows (`rowType`: `movie`, `tv`, `book`, `music`)

| Field | Description | Example |
| --- | --- | --- |
| `id` | Douban subject ID | `1292052` |
| `title` | Title as Douban writes it | `肖申克的救赎` |
| `url` | Subject page | `https://movie.douban.com/subject/1292052/` |
| `rating` | `value`, `max`, `count`; `max` is 10 for a title | `{"value": 9.7, "max": 10, "count": 3353407}` |
| `cardSubtitle` | Country, genre, director and cast summary | `美国 / 剧情 犯罪 / 弗兰克·德拉邦特 / …` |
| `intro` | The synopsis Douban publishes | `一场谋杀案使银行家安迪蒙冤入狱…` |
| `genres` | Genre list | `["剧情", "犯罪"]` |
| `countries` | Country list | `["美国"]` |
| `durations` | Running time as Douban writes it | `["142分钟"]` |
| `languages`, `aka`, `pubdate` | Language, alternate titles and release dates | `["英语"]` |
| `actors`, `directors` | Names with roles, as on the detail page | `[{"name": "蒂姆·罗宾斯"}]` |
| `coverUrl` | Cover image | `https://img9.doubanio.com/view/subject/m/public/s1415705.jpg` |

#### Person rows (`rowType`: `celebrity`)

| Field | Description | Example |
| --- | --- | --- |
| `id` | Douban person ID | `27253735` |
| `name` | Name as Douban writes it | `蒂姆·罗宾斯` |
| `roles`, `character` | On a cast row: the job and the part | `["演员"]`, `安迪` |
| `subjectId` | The title a cast row belongs to | `1292052` |

#### Member rows (`rowType`: `user`)

| Field | Description | Example |
| --- | --- | --- |
| `id` | Douban member ID | `3945601` |
| `name` | Display name | `Jane Doe` |
| `avatar` | Avatar image | `https://img1.doubanio.com/icon/u3945601-1.jpg` |
| `location` | Self-declared place | `上海` |

- `email` and `phone_number` are never published on a visitor's view of a profile, so they are not written.
- `followers_count` reads 0 for every visitor, so it is treated as unavailable rather than as data.
- A cast row and a person row can both appear in one dataset; filter on `rowType` to work with one kind.

#### Review, comment, still and topic rows

| Field | Description | Example |
| --- | --- | --- |
| `id` | Douban ID of the review, comment, still or topic | `17796919` |
| `subjectId`, `groupId` | The title or group it belongs to | `1292052`, `1` |
| `title`, `abstract` | Review or topic heading and opening text | `希望是好事` |
| `comment` | The short comment itself | `看了三遍，还是会哭。` |
| `rating` | On a comment, `max` is 5 | `{"value": 5, "max": 5}` |
| `usefulCount`, `voteCount` | How many readers found it useful | `1204` |
| `createTime` | When it was posted | `2009-06-01 21:04:00` |
| `userId`, `userName`, `userUrl` | The author's public identity | `3945601`, `Jane Doe` |

Every row also carries `source` (`douban.com`), `rowType` and `scrapedAt`.

### How to scrape Douban

1. Open the Actor in Apify Console. A free Apify account is enough to try it.
2. Fill one target: Search terms, Film/book/music IDs, People IDs, Member IDs or Group IDs.
3. Set `maxResults` to `3` for a small first run.
4. Click **Start** and wait for completion.
5. Download the dataset or read it through the Apify API.

Empty input `{}` starts an example search for `肖申克的救赎`, limited to 3 rows. That is a normal priced run, not a free preview. The form prefills use the same example.

With `mode` on Automatic, the field you filled picks the view. Search terms win over subject IDs, which win over people, members and groups. `INPUT_REPORT` records which view ran and what was ignored.

#### Subject search

Enter one or more terms in `keywords`; each is its own input with its own row allowance. A term that matches nothing ends as a successful empty run (`emptyReason: NO_MATCH`) at no row charge.

#### Subject details

Put IDs in `subjectIds` and choose `subjectType`: `movie`, `tv`, `book` or `music`. A full Douban link works as well as the number. Switch on extra row types; each review, comment, person or still is one more billed row.

#### People and members

`celebrityIds` reads a director, actor or writer; `includeWorks` adds one row per work. `userIds` reads a public member profile.

#### Group topics

`groupIds` reads a group's topics; pinned topics appear once at the start of the list.

#### Tags

Pick `mode: tags` for the film tag vocabulary; it takes no target and returns up to `maxResults` tags.

### What you can do with it

- Sort by the rating value and vote count to see the best-received titles first.
- Filter by title type to separate films, TV series, books and music.
- Count titles by year to compare the periods covered by your search.

### Why use this Douban scraper?

- **Pay per delivered row.** A film, a review, a comment, a person and a still each cost the same and are counted separately.
- **Ratings keep their scale.** A title rating stays on Douban's 10-point scale, a comment's on 5, so an average is never silently wrong.
- **Useful partial results.** A run that reaches its timeout delivers the rows collected so far and gives you a cursor to continue.
- **Explainable empty fields.** A field Douban does not publish stays empty rather than being guessed; a blocked query is reported as out of scope, not "no results".
- **Several inputs per run.** Several search terms or IDs run in one go, each with its own allowance.
- **No proxy setup.** You do not need proxies, cookies or a Douban account.

## 中文说明

每条是豆瓣公开的一部电影、剧集、图书或音乐作品。可用中文或英文填写“搜索词（每行一个）”，或填写“豆瓣条目 ID 或链接（每行一个）”获取更详细的作品信息。

你会得到一份文件，每条是一部作品，来自豆瓣公开搜索结果或条目页。可以按作品名、导演或作者搜索，或提供条目编号或链接获取更多详情。

你可以比较作品名称、年份、评分和评价人数，并查看简短摘要、封面图片和链接。查询电影和剧集条目可了解故事与类型，以及发行国家、日期、导演、演员、语言和片长。查询图书条目还会得到作者、出版社、ISBN 图书编号和页数。

覆盖电影、剧集、图书和音乐，文本为简体中文，评分采用豆瓣 10 分制。

- **作品与图片**：你会得到作品名称、年份和类别，以及简短摘要、封面图片和豆瓣公开页面链接。
- **评分与评价人数**：你可以比较各部作品的豆瓣 10 分制评分和评价人数。
- **电影与剧集详情**：查询电影和剧集条目可了解故事和类型，并通过片长比较作品。
- **发行与制作信息**：查询电影和剧集条目还会得到国家、语言、发行日期、导演和演员姓名，便于了解作品的参与者。
- **图书详情**：查询图书条目还会得到作者、出版社、ISBN 图书编号和页数。

**用法**

- 按评分数值和评价人数排序，优先查看高口碑作品。
- 按作品类别筛选，区分电影、剧集、图书和音乐。
- 按年份统计作品数量，比较搜索涵盖的年代。

**限制**

- 搜索词与条目编号或链接只填一组；只要填了搜索词，订单就会使用搜索并忽略条目编号。
- 每个搜索词最多返回 70 条，每个条目编号返回 1 条详情，每个订单最多 7,000 条。
- 不包含长评、短评、演职人员独立行、用户主页、小组话题和剧照；未公开的信息保持为空。

## Input parameters

All 14 parameters of the Apify Actor `lentic_clockss/douban-scraper` (from its input schema).

| Parameter | Title | Type | Default / allowed | What it does |
|---|---|---|---|---|
| `keywords` | Search terms | array | — | Titles, directors, authors or anything else you would type into Douban's search box, in Chinese or English. Each term is one input, and maxResults applies to each of them. |
| `subjectIds` | Film, book or music IDs | array | — | Douban subject IDs such as 1292052, or full links such as https://movie.douban.com/subject/1292052/. Used only when Search terms is empty. |
| `subjectType` | Subject type | string | default `"movie"`; one of `movie`, `tv`, `book`, `music` | Which Douban catalogue the IDs above belong to. Pick TV series for series IDs: Douban serves them on their own route. |
| `celebrityIds` | People IDs | array | — | Douban person IDs such as 27253735, or links such as https://www.douban.com/personage/27253735/. |
| `userIds` | Member IDs | array | — | Public Douban member IDs, as they appear in https://www.douban.com/people/ /. Email addresses and phone numbers are never published on this route and are not collected. |
| `groupIds` | Group IDs | array | — | Douban group IDs, the number in https://www.douban.com/group/ /. Topic rows carry titles, abstracts and authors. |
| `mode` | Mode | string | default `"auto"`; one of `auto`, `search`, `subjects`, `celebrities`, `users`, `groups`, `tags` | Leave on Automatic unless you want to force one data view. Automatic picks the view from the field you filled. |
| `maxResults` | Max rows per input | integer | default `70`; 1–70 | Rows delivered and billed for each input (each search term, ID or group). Child rows such as reviews or cast count toward the same limit. Default 70. |
| `includeReviews` | Include long reviews | boolean | default `false` | Add one row per long review of each subject. Each row is billed and counts toward Max rows per input. |
| `includeInterests` | Include short comments | boolean | default `false` | Add one row per short comment (with the commenter's rating on Douban's 5-point scale). |
| `includeCelebrities` | Include cast and crew | boolean | default `false` | Add one row per director and actor of each film, with their Douban IDs. |
| `includePhotos` | Include stills | boolean | default `false` | Add one row per still, with the uploader's public profile and image links. |
| `includeWorks` | Include filmography | boolean | default `false` | For People mode: add one row per work of each person. |
| `cursor` | Continuation | string | — | Leave empty. To read further, pass the nextCursor value from a previous run's RUN_SUMMARY with the same input. |

### Example input

**Example input**

```json
{
  "keywords": [
    "肖申克的救赎"
  ],
  "maxResults": 3
}
```

**Example input**

```json
{
  "subjectIds": [
    "1292052"
  ],
  "subjectType": "movie",
  "includeCelebrities": true,
  "maxResults": 5
}
```

**Example input**

```json
{
  "celebrityIds": [
    "27253735"
  ],
  "includeWorks": true,
  "maxResults": 5
}
```

## Output fields

| Field | Type | Title | Description |
|---|---|---|---|
| `source` | string |  |  |
| `rowType` | string |  |  |
| `entityType` | string |  |  |
| `id` | string |  |  |
| `url` | string \| null |  |  |
| `title` | string \| null |  |  |
| `scrapedAt` | string |  |  |
| `channel` | string \| null |  |  |
| `cardSubtitle` | string \| null |  |  |
| `coverUrl` | string \| null |  |  |
| `intro` | string \| null |  |  |
| `rating` | object \| null |  |  |
| `nullRatingReason` | string \| null |  |  |
| `year` | string \| null |  |  |
| `genres` | array |  |  |
| `countries` | array |  |  |
| `durations` | array |  |  |
| `languages` | array |  |  |
| `aka` | array |  |  |
| `pubdate` | array |  |  |
| `isTv` | boolean \| null |  |  |
| `episodesCount` | integer \| null |  |  |
| `commentCount` | integer \| null |  |  |
| `actors` | array |  |  |
| `directors` | array |  |  |
| `honors` | array |  |  |
| `vendors` | array |  |  |
| `vendorCount` | integer \| null |  |  |
| `authors` | array |  |  |
| `presses` | array |  |  |
| `pages` | array |  |  |
| `price` | array |  |  |
| `isbn` | string \| null |  |  |
| `authorIntro` | string \| null |  |  |
| `catalog` | string \| null |  |  |
| `reviewCount` | integer \| null |  |  |
| `hasEbook` | boolean \| null |  |  |
| `performers` | array |  |  |
| `albumTypes` | array |  |  |
| `media` | string \| null |  |  |
| `publisher` | string \| null |  |  |
| `releaseDate` | string \| null |  |  |
| `discCount` | integer \| null |  |  |
| `barcode` | string \| null |  |  |
| `isrc` | string \| null |  |  |
| `name` | string \| null |  |  |
| `latinName` | string \| null |  |  |
| `subtype` | string \| null |  |  |
| `followedCount` | integer \| null |  |  |
| `createdAt` | string \| null |  |  |
| `celebrityId` | string \| null |  |  |
| `roles` | array |  |  |
| `character` | string \| null |  |  |
| `subjectId` | string \| null |  |  |
| `subjectType` | string \| null |  |  |
| `uid` | string \| null |  |  |
| `avatar` | string \| null |  |  |
| `kind` | string \| null |  |  |
| `gender` | string \| null |  |  |
| `ipLocation` | string \| null |  |  |
| `location` | string \| null |  |  |
| `locationId` | string \| null |  |  |
| `regTime` | string \| null |  |  |
| `isClub` | boolean \| null |  |  |
| `isPhoneBound` | boolean \| null |  |  |
| `isPhoneVerified` | boolean \| null |  |  |
| `isBanned` | boolean \| null |  |  |
| `isNormal` | boolean \| null |  |  |
| `movieCollectedCount` | integer \| null |  |  |
| `bookCollectedCount` | integer \| null |  |  |
| `joinedGroupCount` | integer \| null |  |  |
| `statusesCount` | integer \| null |  |  |
| `birthdayPrivacy` | string \| null |  |  |
| `hideGender` | boolean \| null |  |  |
| `abstract` | string \| null |  |  |
| `usefulCount` | integer \| null |  |  |
| `commentsCount` | integer \| null |  |  |
| `createTime` | string \| null |  |  |
| `userId` | string \| null |  |  |
| `userUid` | string \| null |  |  |
| `userName` | string \| null |  |  |
| `userUrl` | string \| null |  |  |
| `userAvatar` | string \| null |  |  |
| `userKind` | string \| null |  |  |
| `userIsClub` | boolean \| null |  |  |
| `userRegTime` | string \| null |  |  |
| `userLocation` | string \| null |  |  |
| `userLocationId` | string \| null |  |  |
| `userGender` | string \| null |  |  |
| `comment` | string \| null |  |  |
| `voteCount` | integer \| null |  |  |
| `status` | string \| null |  |  |
| `description` | string \| null |  |  |
| `collectionsCount` | integer \| null |  |  |
| `groupId` | string \| null |  |  |
| `content` | string \| null |  |  |
| `targetType` | string \| null |  |  |
| `typeName` | string \| null |  |  |
| `tag` | string \| null |  |  |
| `isNew` | boolean \| null |  |  |

## Sample preview

All 3 rows of the free sample, one column per line; personal contact columns removed and emails masked. [Full sample CSV](https://shop.opendata.best/samples/douban-titles.csv)

| Column | Row 1 | Row 2 | Row 3 |
|---|---|---|---|
| `source` | douban.com | douban.com | douban.com |
| `rowType` | search_result | search_result | search_result |
| `id` | 1889243 | 33383596 | 26255844 |
| `targetType` | movie | movie | movie |
| `typeName` | 电影 | 电影 | 电影 |
| `layout` | subject | subject | subject |
| `title` | 星际穿越 | 走进《星际穿越》 | 星际穿越：诺兰的奥德赛 |
| `year` | 2014 | 2015 | 2014 |
| `cardSubtitle` | 美国 英国 加拿大 / 剧情 科幻 冒险 / 克里斯托弗·诺兰 / 马修·麦康纳 安妮·海瑟薇 | 美国 / 纪录片 / 克里斯托弗·诺兰 / 克里斯托弗·诺兰 艾玛·托马斯 | 英国 / 纪录片 短片 / 克里斯托弗·诺兰 马修·麦康纳 |
| `coverUrl` | https://qnmob3-sign.doubanio.com/view/photo/large/public/p2614988097.jpg?sa_cv=… | https://qnmob3-sign.doubanio.com/view/photo/large/public/p2618059684.jpg?sa_cv=… | https://qnmob3-sign.doubanio.com/view/photo/large/public/p2573666893.jpg?sa_cv=… |
| `rating` | {"value":9.4,"max":10,"count":2243398,"starCount":4.5} | {"value":9.4,"max":10,"count":2030,"starCount":4.5} | {"value":8.8,"max":10,"count":630,"starCount":4.5} |
| `url` | https://movie.douban.com/subject/1889243/ | https://movie.douban.com/subject/33383596/ | https://movie.douban.com/subject/26255844/ |
| `contentsCount` | 0 | 0 | 0 |
| `quality` | {"missingFields":{"entityType":"not_present","kind":"not_present","tag":"not_pr… | {"missingFields":{"entityType":"not_present","kind":"not_present","tag":"not_pr… | {"missingFields":{"entityType":"not_present","kind":"not_present","tag":"not_pr… |
| `scrapedAt` | 2026-11-27T01:14:10.333301+00:00 | 2026-11-27T01:14:10.333301+00:00 | 2026-11-27T01:14:10.333301+00:00 |
| `leadAbsences` | {"entityType":"本站无：source=search_subjects record has no entityType key","kind":… | {"entityType":"本站无：source=search_subjects record has no entityType key","kind":… | {"entityType":"本站无：source=search_subjects record has no entityType key","kind":… |

Titles and synopses stay in Simplified Chinese; long reviews, short comments, cast rows, member profiles, group topics and stills are not included.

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
Use the OpenData MCP server to collect Douban Films, Books & Music data. Request: Search terms (one per line): Interstellar; or Douban subject IDs: 1292052 with Catalogue set to Film. Return up to 20 rows (one row per entity) as a table with these columns: source, id, targetType, typeName, layout, title, year, cardSubtitle, coverUrl, rating. Tell me how many rows were delivered and what they cost before showing them.
```

**Prompt to analyse the CSV**

```text
I attached a CSV export of Douban Films, Books & Music (16 columns, one row per entity). Sort by the rating value and vote count to see the best-received titles first. Filter by title type to separate films, TV series, books and music. Count titles by year to compare the periods covered by your search. Use only the values in the file and point out empty columns instead of guessing. Note: Titles and synopses stay in Simplified Chinese; long reviews, short comments, cast rows, member profiles, group topics and stills are not included.
```

## n8n, Clay and Make

All three run `lentic_clockss/douban-scraper` with your Apify token; cap spending with `maxTotalChargeUsd`.

**Apify API**

```bash
curl -X POST "https://api.apify.com/v2/acts/lentic_clockss~douban-scraper/run-sync-get-dataset-items?maxTotalChargeUsd=1" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"keywords": ["肖申克的救赎"], "maxResults": 3}'
```

**n8n**: Apify node ([integration docs](https://docs.apify.com/platform/integrations/n8n)) → *Run an Actor and get dataset* → Actor `lentic_clockss/douban-scraper` → paste the example input. Or the [n8n-nodes-opendata-actors](https://github.com/kaneliu120/n8n-nodes-opendata-actors) community node with *Max Total Charge (USD)* (`maxTotalChargeUsd`, default $1).

**Clay**: *Run Apify Actor* ([Clay × Apify](https://www.clay.com/integrations/data-provider/apify)); replace the `{{…}}` placeholder with a column reference.

```json
{
  "actorId": "lentic_clockss/douban-scraper",
  "input": {
    "keywords": [
      "{{Search terms}}"
    ],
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

### How much does it cost to scrape Douban?

The Actor uses pay-per-event pricing. The start event costs **$0.005** per GB of run memory (minimum one event); at the default **512 MB**, one start costs **$0.005**. Platform usage is included.

| Apify plan | Price per row | Price per 1,000 rows |
| --- | --- | --- |
| Free | $0.003 | $3.00 |
| Starter | $0.0027 | $2.70 |
| Scale | $0.0024 | $2.40 |
| Business | $0.0021 | $2.10 |
| Platinum | $0.0021 | $2.10 |
| Diamond | $0.0021 | $2.10 |

`maxResults` applies to each input (search term, subject ID, person ID, member ID or group), default 70; larger requests are collected in parts and all row types share the input's allowance.

Free Apify plan runs are capped at **200 rows** and **10 runs of this Actor**. The whole run is capped by **Maximum cost per run** (`maxTotalChargeUsd` in the API).

Example: one search delivering 3 rows on the Free plan costs `3 × $0.003 + $0.005 = $0.014`. Zero-row runs incur no row charge; the start fee can still apply.

- The Apify Free plan includes **$5.00** in monthly usage credit (about **1,666 rows** at `$0.003` per row across Free-plan runs capped at 200 rows per run).

### Limitations

- Fill search terms or subject numbers and links, not both; any search term makes the order use search and ignore subject numbers.
- Each search term returns up to 70 rows, while each subject number returns one detail row, with up to 7,000 rows per order.
- Long reviews, short comments, separate cast rows, member profiles, group topics and stills are excluded; unpublished details stay empty.

- Fields follow what Douban publishes today. A layout change can leave a field empty until the Actor is updated.
- A member profile shows only the public view: no email address, no phone number, and the follower count Douban reports to visitors is always 0.
- A group's topic rows carry the topic text Douban shows in the list, not the full post body.
- Album pages publish fewer fields than film pages; a track list is not available.
- Ratings and counts are community figures at the time of the run and change over time.
- The site occasionally answers a visitor with a challenge page. The Actor reports that as a failed run; running again later usually works.
- A plain (not graceful) abort stops the run immediately and delivers nothing.

## FAQ

**What information is in the Douban titles file?**

Search rows describe titles and years, with ratings, vote counts, cover images and links. Film and series lookups explain the story and genre, with running times. You can see countries, languages and release dates, plus director and cast names. Book lookups add authors, publishers, ISBN book numbers and page counts. Text stays in Simplified Chinese as Douban writes it. The sample on this page shows the exact column names.

**Can I search Douban by English title or by subject ID?**

Yes. Enter search terms in Chinese or English, one per line, such as titles, directors or authors, or paste Douban subject IDs or links like 1292052 and choose their catalog: Film, TV series, Book or Music. Search terms give one row per matching title and Douban IDs one detail row per title; fill one list, not both. No Douban account is needed.

**How many rows does one Douban search term return?**

Each search term returns up to 70 rows, while each subject ID returns one detail row; add more terms or IDs for a larger file, up to 7,000 rows per order. Public subject pages for films, TV series, books and music are covered; member profiles, group topics and stills are not. Title ratings stay on the 10-point scale, and a value Douban does not publish stays empty.

**How do I check a film's reception in China before licensing it?**

Order the Douban rows for the title, by name or by subject ID, and read the rating value and vote count. A lookup by subject ID also gives a detail row with genres, countries, languages, director and cast names as Douban lists them.

**When do I get my Douban file and what if rows are missing?**

Douban pages are read after you place the order. Most orders arrive within 24–48 hours of payment, and delivery happens within 72 hours at the latest. If your terms or IDs match fewer titles than the rows you paid for, the amount for the missing rows is credited to your account balance automatically. Download the CSV from the order page.

**Is it legal to scrape Douban?**

This Actor collects information Douban publishes to visitors. You are responsible for checking Douban's terms and applicable data-protection law, including China's PIPL; personal data needs a lawful basis.

**Why did my run end as ABORTED?**

Runs no longer pause as ABORTED when the timeout is too short; they end SUCCEEDED with partial results, as described above. ABORTED means the run was aborted. Use Abort gracefully to keep the rows collected so far and get a cursor.

**How many results can I get?**

maxResults is the row limit per input, default 70. A subject ID yields one row per requested row type; a search yields matching titles up to the limit. The Free plan caps a run at 200 rows; your cost cap can stop a run earlier.

**Why are some fields empty?**

Douban does not publish every field. A film without a rating has too few votes; a profile hides its email and phone; an album may lack a barcode. Empty means "not published", not "not collected".

**Why did a rating come back as `null`?**

Douban shows no average until enough people have rated a title. The row still carries the rating scale so you can see what a value would mean.

**Why do two row types have different rating scales?**

A title rating is Douban's 10-point score; a short comment carries the commenter's 5-point score. Each row states its max .

**Why are there several `rowType` values in one dataset?**

Extra row types are opt-in and each is a separate entity, so a review and its film are separate rows. Filter on rowType to work with one kind.

## Related social media & ads sources

- [Facebook Ad Library Public Ads Database](facebook-com.md)
- [Google Ads Transparency Creatives | Headlines & Formats](google-ads-transparency-vn.md)
- [Hacker News feed | Ask, Show, Jobs](hackernews-com.md)
- [IMDb Film & TV Titles | Ratings, Votes, Genres & Cast](imdb-com.md)
- [Nextdoor Local Businesses | Phones, Addresses & Categories](nextdoor-com.md)
- [Public Telegram Channel Posts | Views, Forwards & Reactions](telegram-com.md)
- [Reddit posts | subreddit and score](reddit-com.md)
- [TikTok Ad Creative Intelligence & Commercial Library](tiktok-ads-com.md)
- [TikTok Hashtag Videos | Plays, Likes & Sound Titles](tiktok-com.md)
- [YouTube Shorts | Views, Channels & Video Links](youtube-shorts-scraper.md)
- [YouTube Videos | Views, Length & Channels](youtube-research-scraper.md)

_Generated 2026-11-30 from the live shop catalog, the Actor schemas and README, and the channel configs. Every link returned HTTP 200 when generated._
