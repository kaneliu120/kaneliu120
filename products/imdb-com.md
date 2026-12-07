# IMDb Film & TV Titles | Ratings, Votes, Genres & Cast

**IMDb 影视作品数据表｜评分、票数、类型、导演主演**

Social media & ads / 社媒与广告 · Source: imdb.com · Full web page: [https://kaneliu120.github.io/datasets/imdb-com/](https://kaneliu120.github.io/datasets/imdb-com/)

A spreadsheet of IMDb search results for titles or keywords, one search per line. You can compare films and series, and matching people may also appear.

| | |
|---|---|
| Coverage | IMDb movie and TV title details, ratings, vote counts, cast profiles, search results and Top 250 charts, one row per entity. |
| Collection modes | Automatic (`auto`), Search (`search`), Title details (`titles`), Person details (`names`), Chart (`chart`) |
| Row contract | 1 row = 1 entity. Each row is one title or person found in public IMDb search results. |
| Output fields | 33 documented; free sample has 18 columns, collected 2026-11-27 |
| Order size | 1–7,000 rows per shop order (default 200) |

## Where to get it

| Channel | Link |
|---|---|
| OpenData Shop | [Order as CSV or Excel (English product page)](https://shop.opendata.best/products/imdb-titles) |
| OpenData Shop | [中文商品页](https://shop.opendata.best/products/imdb-titles?lang=zh) |
| Free sample | [Online sample preview](https://shop.opendata.best/samples/imdb-titles) |
| Free sample | [Download the sample CSV (no login)](https://shop.opendata.best/samples/imdb-titles.csv) |
| Claude | [Connect Claude to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-claude) |
| Gemini | [Connect Gemini CLI to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-gemini) |
| MCP gateway | [OpenAPI description of this source's MCP tool](https://ai.opendata.best/s/imdb-com/openapi.json) |
| Apify Store | [Apify Actor imdb-scraper](https://apify.com/lentic_clockss/imdb-scraper) |
| x402 (USDC on Base) | [OpenAPI description, pay per row without an account](https://x402.opendata.best/s/imdb-com/openapi.json) |
| RapidAPI | [RapidAPI listing (Media and Community Data team)](https://rapidapi.com/opendata-best-media-and-community-data/api/imdb-movies-series-and-people-data) |
| APIHub.io gateway | [OpenAPI 3.0 description of the APIHub.io gateway](https://ah-imdb-com.opendata.best/s/imdb-com/openapi.json) |
| n8n | [n8n-nodes-opendata-actors (OpenData Catalog node, source imdb-com)](https://www.npmjs.com/package/n8n-nodes-opendata-actors) |
| Wiki | [Encyclopedia article for this Actor / Worker](https://kaneliu120.github.io/wiki/actors/imdb-com/) |
| Wiki | [Directory of all public Apify Actors and Workers](https://kaneliu120.github.io/wiki/apify-actors/) |
| Hugging Face | [Sample CSV on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/samples/imdb-titles.csv) |
| Hugging Face | [Product documentation on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/products/imdb-com.md) |
| Web page | [https://kaneliu120.github.io/datasets/imdb-com/](https://kaneliu120.github.io/datasets/imdb-com/) |

MCP endpoint for this source: `https://ai.opendata.best/s/imdb-com/mcp` · all sources: `https://ai.opendata.best/mcp` (MCP clients only).

x402 pay-per-call endpoint: `https://x402.opendata.best/s/imdb-com/v1/search` (402 quote, USDC on Base).

## Overview

You get a file with one row per title or matching person, read from public IMDb keyword search results.

You can see film or series titles, release years, genres and plot summaries, with images and IMDb reference numbers. You can compare audience ratings and vote counts alongside critic scores and age ratings, with missing values left empty. You can compare directors and main stars by name and IMDb reference number, while person results show professions and notable work. You get release years and an ending year when the site shows it; the ending year can be empty.

Coverage is public IMDb keyword search results for films, series and matching people.

### What the file contains

- **Titles and stories.** You can see film or series titles, release years, genres and plot summaries, with images and IMDb reference numbers.
- **Ratings and audience interest.** You can compare audience ratings and vote counts alongside critic scores and age ratings, with missing values left empty.
- **Directors and main stars.** You can compare directors and main stars by name and IMDb reference number, while person results show professions and notable work.
- **Series and release dates.** You get release years and an ending year when the site shows it; the ending year can be empty.

### What does IMDb Scraper do?

IMDb Scraper reads what IMDb publishes for visitors and turns it into one row per film, series, person or chart entry — no login or IMDb account needed.

- **Search** (`keywords`): what IMDb's search box returns for a title, a person's name or a keyword. Titles, people and other matches (keywords, companies, interests) each come back as their own row.
- **Title details** (`titleIds`): one row per film, series or episode, with ratings, runtime, awards totals, keywords, countries and languages.
- **Person details** (`nameIds`): one row per actor, director, writer or other person.
- **Chart** (`chartIds`): the IMDb Top 250 films, one row per ranked title.
- **Adult titles** (`includeAdult`): off by default; switch it on to let search results include titles IMDb marks as adult.

Filling one target field picks the view automatically; every row is one entity (a person is never folded into a title row).

### What data can you extract from IMDb?

Fields depend on the row type and on what IMDb publishes for that title or person. A value IMDb does not show stays empty or `null`; nothing is guessed.

#### Title rows (`rowType`: `title`)

| Field | Description | Example |
| --- | --- | --- |
| `id` | IMDb title ID | `tt0111161` |
| `title` | Title as IMDb shows it | `The Shawshank Redemption` |
| `originalTitle` | Original-language title (title details) | `The Shawshank Redemption` |
| `titleType` | Film, TV series, episode and so on | `Movie` |
| `releaseYear` | Release year | `1994` |
| `endYear` | Last year of a series, `null` for films | `null` |
| `runtimeSeconds` | Running time in seconds (title details) | `8520` |
| `rating` | IMDb user rating out of 10 | `9.3` |
| `voteCount` | Number of IMDb user votes | `3000000` |
| `certificate` | Age rating | `R` |
| `metascore` | Metacritic score, when IMDb shows one | `82` |
| `plot` | Short plot summary | `A banker convicted of uxoricide forms a friendship…` |
| `genres` | Genre list | `["Drama"]` |
| `image` | Poster with URL, width and height (plus a caption on title details) | `{"url": "https://m.media-amazon.com/images/…jpg", "width": 1200, "height": 1800}` |
| `directors` | Directors with their IMDb name IDs | `[{"id": "nm0001104", "name": "Frank Darabont"}]` |
| `stars` | Leading cast with their IMDb name IDs | `[{"id": "nm0000209", "name": "Tim Robbins"}]` |
| `winsTotal`, `nominationsTotal` | Award wins and nominations (title details) | `21`, `43` |
| `keywords` | Plot keywords (title details) | `["prison", "friendship"]` |
| `countriesOfOrigin` | Countries of origin (title details) | `["United States"]` |
| `spokenLanguages` | Spoken languages (title details) | `["English"]` |

#### Person rows (`rowType`: `name`)

| Field | Description | Example |
| --- | --- | --- |
| `id` | IMDb name ID | `nm0000209` |
| `name` | Name as IMDb shows it | `Tim Robbins` |
| `professions` | What the person is known as | `["Actor", "Director", "Writer"]` |
| `image` | Profile photo | `{"url": "https://m.media-amazon.com/images/…jpg", "width": 800, "height": 1200}` |
| `known_for` | IMDb title IDs the person is best known for | `["tt0111161", "tt0325980"]` |
| `birthDate`, `deathDate` | Dates IMDb publishes (person details) | `1958-10-16` |
| `bio` | Biography text (person details) | `Born in West Covina, California…` |
| `winsTotal`, `nominationsTotal` | Award wins and nominations (person details) | `2`, `10` |
| `totalCredits` | Number of credits IMDb lists (person details) | `120` |

#### Chart rows (`rowType`: `chart_entry`)

A chart row carries the search-level title fields above (`id`, `title`, `titleType`, `releaseYear`, `endYear`, `rating`, `voteCount`, `certificate`, `plot`, `genres`, `image`, `metascore`, `directors`, `stars`) plus `rank`, the position in the chart (for example `1`), and `chartId` (`top`).

#### Other search rows (`rowType`: `search_hit`)

| Field | Description | Example |
| --- | --- | --- |
| `id` | IMDb ID of the match | `kw0001234` |
| `title` | The keyword, company or interest name | `prison escape` |
| `kind` | What kind of match it is | `Keyword` |

Every row also carries `rowType`, `scrapedAt` and `source`, which says where the row came from: `find` (search), `chart` (a chart), `ssr` (a title or person page) or `input` (only the ID you gave, when the page could not be read). Search rows carry `searchTerm`, the term that found them.

### How to scrape IMDb

1. Open the Actor in Apify Console. A free Apify account is enough to try it.
2. Fill one target: search terms, title IDs, name IDs or charts.
3. Set `maxResults` to `3` for a small first run.
4. Click **Start** and wait for the run to finish.
5. Download the dataset or read it through the Apify API.

An empty input `{}` starts an example search for `The Shawshank Redemption` (3 rows, a normal priced run). With `mode` on Automatic, the field you filled picks the view: search terms win over title IDs, then name IDs, then charts. `INPUT_REPORT` records which ran and what was ignored.

#### Search

Enter one or more terms in `keywords`. Each term is its own input with its own row allowance. Results come back in the order IMDb ranks them. A term that matches nothing ends as a successful empty run with `emptyReason: NO_MATCH`, which has no row charge.

#### Title details

Put IDs in `titleIds`. A full IMDb link such as `https://www.imdb.com/title/tt0111161/` works as well as the bare `tt0111161`, and duplicates are removed. Each ID gives one row.

#### Person details

Put IDs in `nameIds`, bare (`nm0000209`) or as links. Each ID gives one row.

#### Chart

Put `top` in `chartIds` for the IMDb Top 250 films. The chart has 250 entries; `maxResults` caps how many you take, starting from rank 1. Pass the `nextCursor` value back as `cursor` to read further down the chart.

### What you can do with it

- Sort by vote count to compare how many people rated each title.
- Filter by title type to compare films separately from series.
- Compare release years and genres to group similar titles.

### Why use this IMDb scraper?

- **Pay per delivered row.** A title, a person and a chart entry each cost the same and are counted separately.
- **Linked IDs.** Directors, stars and known-for titles carry their IMDb IDs, so you can feed them straight into a follow-up run.
- **Useful partial results.** If one title or person cannot be read, the rows already collected are still delivered with a warning that says what was left out.
- **Keep delivered results.** A run that reaches its timeout delivers the rows collected so far and gives you a cursor to continue.
- **No made-up data.** A field IMDb does not publish stays empty instead of being filled with a guess.
- **Several inputs per run.** Several search terms or IDs run in one go, each with its own allowance.
- **No setup.** You do not need proxies, cookies or an IMDb account.

## 中文说明

每条是 IMDb 公开搜索结果中的一部作品或一位人物。在“要搜索的片名或关键词（每行一个）”填写 The Godfather 或 star wars 等内容，比较电影、剧集及其主创。

你会得到一份文件，每条是一部作品或一位匹配的人物，来自 IMDb 公开关键词搜索结果。

你可以查看电影或剧集的标题、上映年份、题材、剧情简介、图片和 IMDb 编号，比较观众评分、评分人数、影评人评分和年龄分级；缺失信息会留空。可按姓名和 IMDb 编号比较导演及主要演员，人物结果则展示职业和代表作。文件包含上映年份，网站显示完结年份时也会包含；完结年份可能留空。

覆盖 IMDb 电影、剧集及匹配人物的公开关键词搜索结果。

- **作品与故事**：可查看电影或剧集标题、上映年份、题材、剧情简介、图片和 IMDb 编号。
- **评分与观众关注**：可对照观众评分、评分人数、影评人评分和年龄分级，缺失信息会留空。
- **导演与主要演员**：可按姓名和 IMDb 编号比较导演及主要演员，人物结果则展示职业和代表作。
- **剧集与上映时间**：包含上映年份，以及网站显示的完结年份；完结年份可能留空。

**用法**

- 按评分人数排序，比较各作品有多少人评分。
- 按作品类型筛选，将电影与剧集分开比较。
- 比较上映年份和题材，将相似作品归在一起。

**限制**

- 最多填写 100 行搜索内容，每次搜索最多 70 条，每单最多 7,000 条；不含成人作品。
- 此表单不支持按作品或人物编号查询，也不支持订购 Top 250 等榜单。
- 不含片长、国家、语言和获奖总数。
- 不含用户影评、票房数字、完整演员表和流媒体上架情况，缺失信息会留空。

## Input parameters

All 8 parameters of the Apify Actor `lentic_clockss/imdb-scraper` (from its input schema).

| Parameter | Title | Type | Default / allowed | What it does |
|---|---|---|---|---|
| `keywords` | Title, name or keyword searches | array | — | Anything you would type into IMDb's search box: a film or series title, a person's name or a keyword. Each term is one input, and maxResults applies to each of them. |
| `titleIds` | IMDb title IDs (tt…) or /title/ URLs | array | — | IMDb title IDs such as tt0111161, or full links such as https://www.imdb.com/title/tt0111161/. One row per title. Used only when the search field is empty. |
| `nameIds` | IMDb name IDs (nm…) or /name/ URLs | array | — | IMDb person IDs such as nm0000209, or full links such as https://www.imdb.com/name/nm0000209/. One row per person. |
| `chartIds` | Charts to read | array | — | IMDb charts to read, one row per ranked title. Currently supported: top (the IMDb Top 250 films). |
| `mode` | Mode | string | default `"auto"`; one of `auto`, `search`, `titles`, `names`, `chart` | Leave on Automatic unless you want to force one data view. Automatic picks the view from the field you filled. |
| `maxResults` | Max rows per input | integer | default `70`; 1–70 | Rows delivered and billed for each input (each search term, ID or chart). Default 70. |
| `includeAdult` | Include adult titles | boolean | default `false` | Let search results include titles IMDb marks as adult. Off by default. |
| `cursor` | Continuation | string | — | Leave empty. To read further, pass the nextCursor value from a previous run's RUN_SUMMARY with the same input. |

### Example input

**Example input**

```json
{
  "keywords": [
    "The Shawshank Redemption"
  ],
  "maxResults": 3
}
```

**Example input**

```json
{
  "titleIds": [
    "tt0111161",
    "https://www.imdb.com/title/tt0068646/"
  ],
  "maxResults": 1
}
```

**Example input**

```json
{
  "nameIds": [
    "nm0000209"
  ],
  "maxResults": 1
}
```

## Output fields

| Field | Type | Title | Description |
|---|---|---|---|
| `source` | string |  |  |
| `rowType` | string |  |  |
| `id` | string |  |  |
| `scrapedAt` | string \| null |  |  |
| `searchTerm` | string \| null |  |  |
| `title` | string \| null |  |  |
| `titleType` | string \| object \| null |  |  |
| `releaseYear` | object \| integer \| null |  |  |
| `runtimeSeconds` | integer \| null |  |  |
| `ratingsSummary` | object \| null |  |  |
| `certificate` | string \| object \| null |  |  |
| `metascore` | integer \| null |  |  |
| `plot` | string \| null |  |  |
| `genres` | array \| null |  |  |
| `image` | object \| null |  |  |
| `primaryImage` | object \| null |  |  |
| `directors` | array \| null |  |  |
| `stars` | array \| null |  |  |
| `winsTotal` | integer \| null |  |  |
| `nominationsTotal` | integer \| null |  |  |
| `keywords` | array \| null |  |  |
| `countriesOfOrigin` | array \| null |  |  |
| `spokenLanguages` | array \| null |  |  |
| `rank` | integer \| null |  |  |
| `name` | string \| null |  |  |
| `professions` | array \| null |  |  |
| `primaryProfessions` | array \| null |  |  |
| `known_for` | array \| null |  |  |
| `birthDate` | string \| object \| null |  |  |
| `deathDate` | string \| object \| null |  |  |
| `bio` | string \| null |  |  |
| `totalCredits` | integer \| null |  |  |
| `kind` | string \| null |  |  |

## Sample preview

All 3 rows of the free sample, one column per line; personal contact columns removed and emails masked. [Full sample CSV](https://shop.opendata.best/samples/imdb-titles.csv)

| Column | Row 1 | Row 2 | Row 3 |
|---|---|---|---|
| `rowType` | title | title | title |
| `id` | tt0076759 | tt30825738 | tt28069611 |
| `title` | Star Wars: Episode IV - A New Hope | Star Wars: The Mandalorian and Grogu | Star Wars: Starfighter |
| `titleType` | Movie | Movie | Movie |
| `releaseYear` | 1977 | 2026 | 2027 |
| `endYear` |  |  |  |
| `rating` | 8.6 | 6.7 |  |
| `voteCount` | 1599491 | 127582 | 0 |
| `certificate` | PG | PG-13 |  |
| `plot` | A farmboy joins forces with various allies to save their galaxy from the evil E… | Once a lone bounty hunter, Mandalorian Din Djarin and his apprentice Grogu emba… | A new Star Wars adventure in a previously unexplored period of time. |
| `genres` | ["Action","Adventure","Fantasy","Sci-Fi"] | ["Action","Adventure","Family","Fantasy","Sci-Fi"] | ["Action","Adventure","Fantasy","Sci-Fi"] |
| `image` | {"url":"https://m.media-amazon.com/images/M/MV5BOGUwMDk0Y2MtNjBlNi00NmRiLTk2MWY… | {"url":"https://m.media-amazon.com/images/M/MV5BYjRkYzAzNjktZmRhMy00NjRiLWE0OTM… | {"url":"https://m.media-amazon.com/images/M/MV5BZWFkM2JmMDktNWEyNS00NGRkLTk3NDM… |
| `metascore` | 90 | 53 |  |
| `directors` | [{"id":"nm0000184","name":"George Lucas"}] | [{"id":"nm0269463","name":"Jon Favreau"}] | [{"id":"nm0506613","name":"Shawn Levy"}] |
| `stars` | [{"id":"nm0000434","name":"Mark Hamill"},{"id":"nm0000148","name":"Harrison For… | [{"id":"nm0050959","name":"Pedro Pascal"},{"id":"nm1228007","name":"Brendan Way… | [{"id":"nm0331516","name":"Ryan Gosling"},{"id":"nm5301405","name":"Mia Goth"},… |
| `source` | find | find | find |
| `searchTerm` | star wars | star wars | star wars |
| `scrapedAt` | 2026-11-27T01:14:53.974279+00:00 | 2026-11-27T01:14:53.974279+00:00 | 2026-11-27T01:14:53.974279+00:00 |

User reviews, box-office figures, full cast lists and streaming availability are excluded; missing critic scores and age ratings stay empty.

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
Use the OpenData MCP server to collect IMDb Film & TV Titles data. Request: Titles or keywords to search: The Godfather and Breaking Bad on separate lines. Return up to 20 rows (one row per entity) as a table with these columns: id, title, titleType, releaseYear, endYear, rating, voteCount, certificate, plot, genres. Tell me how many rows were delivered and what they cost before showing them.
```

**Prompt to analyse the CSV**

```text
I attached a CSV export of IMDb Film & TV Titles (18 columns, one row per entity). Sort by vote count to compare how many people rated each title. Filter by title type to compare films separately from series. Compare release years and genres to group similar titles. Use only the values in the file and point out empty columns instead of guessing. Note: User reviews, box-office figures, full cast lists and streaming availability are excluded; missing critic scores and age ratings stay empty.
```

## n8n, Clay and Make

All three run `lentic_clockss/imdb-scraper` with your Apify token; cap spending with `maxTotalChargeUsd`.

**Apify API**

```bash
curl -X POST "https://api.apify.com/v2/acts/lentic_clockss~imdb-scraper/run-sync-get-dataset-items?maxTotalChargeUsd=1" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"keywords": ["The Shawshank Redemption"], "maxResults": 3}'
```

**n8n**: Apify node ([integration docs](https://docs.apify.com/platform/integrations/n8n)) → *Run an Actor and get dataset* → Actor `lentic_clockss/imdb-scraper` → paste the example input. Or the [n8n-nodes-opendata-actors](https://github.com/kaneliu120/n8n-nodes-opendata-actors) community node with *Max Total Charge (USD)* (`maxTotalChargeUsd`, default $1).

**Clay**: *Run Apify Actor* ([Clay × Apify](https://www.clay.com/integrations/data-provider/apify)); replace the `{{…}}` placeholder with a column reference.

```json
{
  "actorId": "lentic_clockss/imdb-scraper",
  "input": {
    "keywords": [
      "{{Title, name or keyword searches}}"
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

### How much does it cost to scrape IMDb?

The Actor uses pay-per-event pricing. The start event costs **$0.005**, charged once per GB of run memory with a minimum of one event. At the default **1,024 MB**, one start costs **$0.005**. Platform usage is included in these prices.

| Apify plan | Price per row | Price per 1,000 rows |
| --- | --- | --- |
| Free | $0.003 | $3.00 |
| Starter | $0.0027 | $2.70 |
| Scale | $0.0024 | $2.40 |
| Business | $0.0021 | $2.10 |
| Platinum | $0.0021 | $2.10 |
| Diamond | $0.0021 | $2.10 |

`maxResults` applies to each input: each search term, title ID, name ID or chart. Its default is 70, not a promise of 70 matches. A larger request is collected in parts of 70.

Free Apify plan runs are capped at **200 rows**, with **10 runs of this Actor** in total. Paid plans remove the run-count limit, but row limits, what IMDb publishes and your spending limit still apply. The whole run is capped by **Maximum cost per run** (`maxTotalChargeUsd` in the API).

Example: the first 10 titles of the Top 250 on the Free plan cost `10 × $0.003 + $0.005 = $0.035`. A run with no rows has no row charge; it can still incur the start fee.

- The Apify Free plan includes **$5.00** in monthly usage credit (about **1,666 rows** at `$0.003` per row across Free-plan runs capped at 200 rows per run).

### Limitations

- You can enter up to 100 search lines, with up to 70 rows per search and 7,000 rows per order; adult titles are excluded.
- Title or person reference-number lookups and charts such as the Top 250 cannot be ordered through this form.
- Runtime, countries, languages and award totals are not included.
- User reviews, box-office figures, full cast lists and streaming availability are excluded, and missing values stay empty.

- Only the IMDb Top 250 films chart is supported in `chartIds`.
- User reviews, full cast lists, box office figures and episode guides are not collected.
- Fields follow what IMDb publishes today. A layout change can leave a field empty until the Actor is updated.
- Ratings, vote counts and chart ranks change; each row reflects the moment of the run.
- When a title or person page cannot be read, its row carries only `id`, `url` and `source: input`, with a warning in the run summary.
- IMDb occasionally refuses a visitor for a while. The Actor reports that as a failed input with a clear reason; running again later usually works.
- A plain (not graceful) abort stops the run immediately and delivers nothing.

## FAQ

**What information is in the IMDb titles file?**

Title rows describe films or series, with release years, genres, plot summaries and images. You can compare audience ratings, vote counts, critic scores and age ratings, with missing details left empty. Directors and main stars have names and IMDb reference numbers. An ending year can be empty. Matching person rows show professions and notable work. The sample on this page shows the exact column names.

**Can I order IMDb data for a list of title IDs?**

Not in this product: the order form takes titles or keywords to search, not IMDb IDs. Enter up to 100 titles or keywords, one per line, such as The Godfather or star wars; each line is searched on its own and gives up to 70 rows. No IMDb account is needed.

**Does the IMDb export include box office or the full cast?**

No. Ratings, votes and title facts only: user reviews, box-office figures, full cast lists and streaming availability are not included; rows list the directors and main stars. One search term gives up to 70 rows, and up to 100 search lines give up to 7,000 rows per order. Adult titles are left out and missing values stay empty.

**How do I compare IMDb ratings across a genre or decade?**

Search titles from one genre or decade, one title or keyword per line. Sort by vote count to compare how many people rated each title, and by rating to compare their scores. Filter by title type to keep films or series. Use IMDb reference numbers to match rows to your own catalog.

**How long does an IMDb titles order take?**

IMDb search results are read after the order is paid, so ratings and vote counts are those shown at that time. Most orders arrive within 24–48 hours and the latest is 72 hours after payment; download the file from the order page. If your searches return fewer titles than the rows you paid for, the amount for the missing rows is credited to your account balance automatically.

**Is it legal to scrape IMDb?**

This Actor collects what IMDb publishes to visitors; you are responsible for IMDb's terms and applicable data-protection law. Person rows describe public figures, but personal data still needs a lawful basis.

**Why did my run end as ABORTED?**

Runs no longer pause as ABORTED when the timeout is too short; they end SUCCEEDED with partial results, as described above. ABORTED means the run was aborted. Use Abort gracefully to keep the rows collected so far and get a cursor.

**How many results can I get?**

maxResults is the row limit for each input, default 70. One title ID or name ID gives one row; a search term gives as many matches as IMDb returns, up to the limit; the Top 250 chart gives up to 250 rows across continued runs. The Free plan caps a run at 200 rows, and your maximum cost can stop a run earlier.

**Why are some fields empty?**

IMDb does not publish every field for every title or person. A new release may have no rating yet, a film may have no Metacritic score, and a person may have no published birth date. Search and chart rows also carry fewer fields than title and person details. Empty means "not published", not "not collected".

**What is the difference between a search row and a title details row?**

A search row is what IMDb's search list shows: title, year, rating, genres and poster. A title details row reads the title's own page and adds runtime, awards totals, keywords, countries and languages. Use search to find IDs, then titleIds for the full row.

**Can I continue a long search or the chart?**

Pass the RUN_SUMMARY.nextCursor value back as cursor with the same input. A cursor continues that input only, and it is left out when the maximum cost stopped delivery early.

**Do I need an IMDb account?**

No. The Actor reads what IMDb shows to visitors and never rates, reviews or adds anything to a list on your behalf.

## Related social media & ads sources

- [Douban Films, Books & Music | Ratings, Genres & Synopses](douban-com.md)
- [Facebook Ad Library Public Ads Database](facebook-com.md)
- [Google Ads Transparency Creatives | Headlines & Formats](google-ads-transparency-vn.md)
- [Hacker News feed | Ask, Show, Jobs](hackernews-com.md)
- [Nextdoor Local Businesses | Phones, Addresses & Categories](nextdoor-com.md)
- [Public Telegram Channel Posts | Views, Forwards & Reactions](telegram-com.md)
- [Reddit posts | subreddit and score](reddit-com.md)
- [TikTok Ad Creative Intelligence & Commercial Library](tiktok-ads-com.md)
- [TikTok Hashtag Videos | Plays, Likes & Sound Titles](tiktok-com.md)
- [YouTube Shorts | Views, Channels & Video Links](youtube-shorts-scraper.md)
- [YouTube Videos | Views, Length & Channels](youtube-research-scraper.md)

_Generated 2026-11-30 from the live shop catalog, the Actor schemas and README, and the channel configs. Every link returned HTTP 200 when generated._
