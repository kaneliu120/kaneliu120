# Freelancer.com Projects & Bid Activity

**Freelancer.com 项目表**

Jobs & talent / 招聘 · Source: freelancer.com · Full web page: [https://kaneliu120.github.io/datasets/freelancer-com/](https://kaneliu120.github.io/datasets/freelancer-com/)

Open Freelancer.com projects for the skill you name, delivered as a CSV file with each project's average bid, number of bids and time left.

| | |
|---|---|
| Coverage | Freelancer.com public projects, budgets, skills, freelancer profiles, contests and services worldwide, one row per entity. |
| Collection modes | Auto (infer from the fields you fill) (`auto`), Jobs / projects (`jobs`), Freelancer directory (`freelancers`), Contests (`contests`), Public profiles (needs usernames) (`profiles`), Fixed-price services (`services`) |
| Row contract | 1 row = 1 entity. Each row is one open Freelancer.com project, with details to compare demand and competition. |
| Output fields | 80 documented; free sample has 46 columns, collected 2026-11-26 |
| Order size | 1–100,000 rows per shop order (default 200) |

## Where to get it

| Channel | Link |
|---|---|
| OpenData Shop | [Order as CSV or Excel (English product page)](https://shop.opendata.best/products/freelancer-jobs-list) |
| OpenData Shop | [中文商品页](https://shop.opendata.best/products/freelancer-jobs-list?lang=zh) |
| Free sample | [Online sample preview](https://shop.opendata.best/samples/freelancer-jobs-list) |
| Free sample | [Download the sample CSV (no login)](https://shop.opendata.best/samples/freelancer-jobs-list.csv) |
| Claude | [Connect Claude to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-claude) |
| Gemini | [Connect Gemini CLI to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-gemini) |
| MCP gateway | [OpenAPI description of this source's MCP tool](https://ai.opendata.best/s/freelancer-com/openapi.json) |
| Apify Store | [Apify Actor freelancer-scraper](https://apify.com/lentic_clockss/freelancer-scraper) |
| x402 (USDC on Base) | [OpenAPI description, pay per row without an account](https://x402.opendata.best/s/freelancer-com/openapi.json) |
| RapidAPI | [RapidAPI listing (Jobs and Talent Data team)](https://rapidapi.com/opendata-best-jobs-and-talent-data/api/freelancer-jobs-profiles-and-contests) |
| APIHub.io gateway | [OpenAPI 3.0 description of the APIHub.io gateway](https://ah-freelancer-com.opendata.best/s/freelancer-com/openapi.json) |
| n8n | [n8n-nodes-opendata-actors (OpenData Catalog node, source freelancer-com)](https://www.npmjs.com/package/n8n-nodes-opendata-actors) |
| Wiki | [Encyclopedia article for this Actor / Worker](https://kaneliu120.github.io/wiki/actors/freelancer-com/) |
| Wiki | [Directory of all public Apify Actors and Workers](https://kaneliu120.github.io/wiki/apify-actors/) |
| Hugging Face | [Sample CSV on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/samples/freelancer-jobs-list.csv) |
| Hugging Face | [Product documentation on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/products/freelancer-com.md) |
| Web page | [https://kaneliu120.github.io/datasets/freelancer-com/](https://kaneliu120.github.io/datasets/freelancer-com/) |

MCP endpoint for this source: `https://ai.opendata.best/s/freelancer-com/mcp` · all sources: `https://ai.opendata.best/mcp` (MCP clients only).

x402 pay-per-call endpoint: `https://x402.opendata.best/s/freelancer-com/v1/search` (402 quote, USDC on Base).

## Overview

You get a file with one row per open project, read from public Freelancer.com listings across international markets.

You can read project titles and descriptions, compare requested skills and follow project links. You can compare budget ranges, currencies, average bids and bid counts, with hourly and fixed-price work distinguished. You can see posting dates and days left, with a poster verification badge only when the site shows it; the badge can be empty. The first projects with added details can include bids and bidders’ public names, cities and countries.

### What the file contains

- **Projects and skills.** You can read project titles and descriptions, compare requested skills and follow project links.
- **Budgets and bidding.** You can compare budget ranges, currencies, average bids and bid counts, with hourly and fixed-price work distinguished.
- **Timing and poster details.** You can see posting dates and days left, with a poster verification badge only when the site shows it; the badge can be empty.
- **Public bidder details.** The first projects with added details can include bids and bidders’ public names, cities and countries.

### What does Freelancer.com Scraper do?

Freelancer.com Scraper collects public marketplace records from `www.freelancer.com`. Use it for project monitoring, talent sourcing, or pricing research. It is unofficial and is not affiliated with Freelancer.com.

- **Jobs:** use `skills` to search projects; `projectTypes` filters fixed-price or hourly work.
- **Freelancers:** select `freelancers` and supply `skills` for directory listings.
- **Profiles:** supply `usernames` for specific public profiles.
- **Contests:** select `contests` for active contests; skill filters do not apply.
- **Services:** select `services` for fixed-price offerings, optionally with a search phrase in `skills`.
- **Optional rows:** `includeBids` adds bids in jobs mode; `includeEntries` adds contest entries. Both are off by default. Each added row is billed like any other row and uses the same row allowance.

### What data can you extract from Freelancer.com?

Rows include `recordType`, `id`, and `scrapedAt`. Available fields depend on the mode and what the source publishes. `title` identifies the project, contest, service, or profile headline.

#### Jobs (`job`)

| Field | Description | Example |
| --- | --- | --- |
| `projectUrl` | Public project link | `https://www.freelancer.com/projects/python/example-project` |
| `budgetRange` | Budget with currency when shown | `$250 – $750 USD` |
| `avgBid` | Average bid amount | `420` |
| `bidCount` | Source-reported bid total | `18` |
| `skills` | Listed skill tags | `["Python", "Automation"]` |

#### Freelancer directory (`freelancer`)

| Field | Description | Example |
| --- | --- | --- |
| `hourlyRate` | Rate text shown on the listing | `$25 USD / hour` |
| `reviewCount` | Public review count | `42` |
| `score` | Public rating | `4.9` |
| `location` | Public location text | `London, United Kingdom` |

#### Public profiles (`profile`)

| Field | Description | Example |
| --- | --- | --- |
| `username` | Public account name | `exampleuser` |
| `profileUrl` | Public profile link | `https://www.freelancer.com/u/exampleuser` |
| `hourlyRateAmount` | Numeric rate, without an assured currency | `25` |
| `joinedAt` | Registration timestamp when available | `2020-01-15T00:00:00+00:00` |
| `profileClosed` | Whether the profile is marked closed | `false` |

#### Contests (`contest`)

| Field | Description | Example |
| --- | --- | --- |
| `contestUrl` | Public contest link | `https://www.freelancer.com/contest/example-design-1234567.html` |
| `prize` | Numeric prize amount | `100` |
| `entryCount` | Source-reported entry total | `24` |
| `status` | Contest status | `active` |

#### Services (`service`)

| Field | Description | Example |
| --- | --- | --- |
| `serviceId` | Service identifier | `12345` |
| `price` | Formatted service price | `$50 USD` |
| `baseDuration` | Duration value supplied by Freelancer.com | `3` |

#### Bids (`bid`)

| Field | Description | Example |
| --- | --- | --- |
| `bidId` | Bid identifier | `123456` |
| `projectId` | Parent project identifier | `12345678` |
| `amount` | Public bid amount, when disclosed | `250` |
| `sealed` | Whether bid contents are hidden | `true` |

#### Contest entries (`entry`)

| Field | Description | Example |
| --- | --- | --- |
| `entryId` | Entry identifier | `123456` |
| `contestId` | Parent contest identifier | `1234567` |
| `files` | Public file names supplied for the entry | `["example-design.png"]` |

Bid rows also carry the parent `projectUrl`; entry rows carry `contestUrl`. Source totals such as `bidCount` and `entryCount` are not the number of child rows delivered.

### How to scrape Freelancer.com

1. Open Freelancer.com Scraper in Apify Console. A free Apify account is enough to try it.
2. Enter a skill such as `python` in `skills`.
3. Set `maxItems` to `5` for your first run.
4. Click **Start** and wait for the run to finish.
5. Download the dataset or read the rows through the API.

Empty input starts an example jobs run using the form's `python` sample, limited to 3 rows. Normal start and row charges apply. With `mode` set to `auto`, `skills` selects jobs and `usernames` selects profiles. If both are supplied, usernames take priority and skills are ignored.

#### Jobs

Use `skills` for keywords or skill names. Explicit `jobs` mode with no skills lists public projects without a keyword filter. `expandPools` widens a skill search to related categories and can include neighbouring skills.

#### Freelancers

Set `mode` to `freelancers` and enter at least one skill. `enrichProfiles` adds available public profile fields to directory rows, up to `maxDetailItems`. Do not leave skills empty for this mode.

#### Profiles

Enter usernames, not profile URLs, in `usernames`. Explicit `profiles` mode without usernames stops with an input error. A username returns its public profile, not multiple rows simply because the row allowance is larger.

#### Contests

Set `mode` to `contests`; no target is needed. `skills` is ignored. `scrapeDetails` adds available contest details; `includeEntries` requests separate entry rows.

#### Services

Set `mode` to `services`. Leave skills empty to list active services, or enter a search phrase. Available seller information can be added when `enrichProfiles` or `scrapeDetails` is enabled.

### What you can do with it

- Sort by bid count to find projects with less competition.
- Filter by hourly or fixed-price work before comparing average bids.
- Compare budget ranges for projects requesting similar skills.

### Why use this Freelancer.com scraper?

- **Pay per delivered row.** Rows written to the dataset are billed, not pages attempted.
- **Keep available results.** A run that reaches its timeout delivers the rows collected so far and gives you a cursor to continue.
- **Several inputs.** Supply multiple skills or usernames in one run, with a row allowance for each input.
- **No guessed contact details.** Unavailable values stay empty or are omitted; `leadAbsences` explains missing contact fields.
- **No account setup on Freelancer.com.** You do not need cookies or a Freelancer.com login. You do not need to set up proxies.

## 中文说明

每条是一个开放的 Freelancer.com 项目，提供可用于比较需求和竞争情况的信息。在“技能或关键词”填 python 等词，还可在“项目类型”下选“固定价格”或“按小时计费”。

你会得到一份文件，每条是一个开放项目，来自 Freelancer.com 各国际市场的公开项目列表。

你可以阅读项目标题和介绍，比较所需技能，并打开项目链接。还可比较预算范围、币种、平均出价和竞标数，区分按小时计费与固定价格项目。你可以查看发布日期和剩余天数；网站显示时才会提供发布方认证标识，该信息可能为空。最先补充详情的一批项目可能包含出价，以及竞标者公开的姓名、城市和国家。

- **项目与技能**：你可以阅读项目标题和介绍，比较所需技能，并打开项目链接。
- **预算与竞标**：你可以比较预算范围、币种、平均出价和竞标数，并区分按小时计费与固定价格项目。
- **时间与发布方信息**：你可以查看发布日期和剩余天数，网站显示时才会提供发布方认证标识，该信息可能为空。
- **竞标者公开信息**：最先补充详情的一批项目可能包含出价，以及竞标者公开的姓名、城市和国家。

**用法**

- 按竞标数排序，寻找竞争较少的项目。
- 先筛选按小时计费或固定价格项目，再比较平均出价。
- 比较所需技能相近的项目的预算范围。

**限制**

- 本表单不覆盖竞赛、自由职业者目录搜索或单个项目链接查询。
- 不提供客户电话号码和邮箱，也不代为投标或提交方案。
- 可订购 1 至 100,000 条；预算、出价和剩余天数反映采集时的情况。

## Input parameters

All 14 parameters of the Apify Actor `lentic_clockss/freelancer-scraper` (from its input schema).

| Parameter | Title | Type | Default / allowed | What it does |
|---|---|---|---|---|
| `mode` | Collection mode | string | default `"auto"`; one of `auto`, `jobs`, `freelancers`, `contests`, `profiles`, `services` | Auto picks the mode from what you fill in: usernames run as public profiles, skills or keywords run as job search. Pick a mode to collect freelancers, contests, or services instead. |
| `skills` | Skills or search keywords | array | — | Enter skills or search phrases such as python or logo design; each has its own maxItems allowance. Required for freelancers; optional for jobs and services; ignored for contests. |
| `usernames` | Profile usernames | array | — | Public Freelancer.com usernames (the name in freelancer.com/u/ ). Filling this runs public profiles. Each username gets its own maxItems row allowance. |
| `maxItems` | Maximum results per input | integer | default `70`; 1–500 | Maximum rows per skill, keyword, or username, including optional bid and entry rows; default 70, with larger requests collected in parts. The whole run respects your maximum charge; free Apify plan users are limited to 200 rows per run and 10 runs of this Actor. |
| `maxPages` | Maximum pages | integer | default `1`; 1–50 | Maximum directory pages to visit in freelancers mode. Use maxItems to limit delivered rows in every mode. |
| `projectTypes` | Project types | array | — | In jobs mode, use fixed for fixed-price projects or hourly for hourly projects. Leave empty to include both. |
| `scrapeDetails` | Scrape detail pages | boolean | default `true` | Add available contest details and service seller information, up to maxDetailItems. This can make the run take longer. |
| `maxDetailItems` | Maximum detail pages | integer | default `5`; 0–50 | Limit contest details, directory profile enrichment, and service seller enrichment. Also limits the number of parent rows eligible for bids or entries; 0 disables those additions. |
| `enrichProfiles` | Enrich profiles | boolean | default `true` | Add available public profile fields to freelancer directory rows and seller information to service rows. Limited by maxDetailItems. |
| `expandPools` | Include related skills | boolean | default `false` | Jobs only: extend a skill search to related skill categories after the narrower searches. Results can include neighbouring skills. |
| `includeBids` | Include bids as rows | boolean | default `false` | Jobs mode only: return public bids as separate billed rows. Parent and bid rows share maxItems for that skill or keyword. Default off. |
| `includeEntries` | Include contest entries as rows | boolean | default `false` | Contests mode only: return public entries as separate billed rows. Parent and entry rows share maxItems for that input. Default off. |
| `workerBaseUrl` | Developer testing URL | string | — | Leave empty. Used only by the developer for testing. |
| `cursor` | Continue from cursor | string | — | Continue a run that stopped at its time limit or was aborted gracefully: paste RUN_SUMMARY.nextCursor from that run and keep the rest of the input the same. A cursor works once and is valid for 6 hours. Usually leave empty. |

### Example input

**Example input**

```json
{
  "skills": [
    "python"
  ],
  "projectTypes": [
    "fixed"
  ],
  "maxItems": 5
}
```

**Example input**

```json
{
  "mode": "freelancers",
  "skills": [
    "python"
  ],
  "maxItems": 5
}
```

**Example input**

```json
{
  "usernames": [
    "exampleuser"
  ],
  "maxItems": 1
}
```

## Output fields

| Field | Type | Title | Description |
|---|---|---|---|
| `recordType` | string |  |  |
| `id` | string |  |  |
| `title` | string \| null |  |  |
| `description` | string \| null |  |  |
| `projectUrl` | string \| null |  |  |
| `contestUrl` | string \| null |  |  |
| `profileUrl` | string \| null |  |  |
| `username` | string \| null |  |  |
| `displayName` | string \| null |  |  |
| `skills` | array |  |  |
| `projectType` | string \| null |  |  |
| `budget` | string \| number \| null |  |  |
| `budgetRange` | string \| null |  |  |
| `bidCount` | integer \| string \| null |  |  |
| `avgBid` | string \| number \| null |  |  |
| `daysLeft` | integer \| string \| null |  |  |
| `verified` | boolean \| null |  |  |
| `isHourly` | boolean \| null |  |  |
| `skillQuery` | string \| null |  |  |
| `page` | integer \| null |  |  |
| `resultTotalText` | string \| null |  |  |
| `score` | string \| number \| null |  |  |
| `reviewCount` | integer \| string \| null |  |  |
| `hourlyRate` | string \| number \| null |  |  |
| `hourlyRateAmount` | number \| null |  |  |
| `location` | string \| null |  |  |
| `joinedAt` | string \| null |  |  |
| `recommendations` | string \| number \| null |  |  |
| `portfolioCount` | integer \| null |  |  |
| `postedAgo` | string \| null |  |  |
| `endsIn` | string \| null |  |  |
| `status` | string \| null |  |  |
| `projectId` | integer \| string \| null |  |  |
| `clientLocation` | string \| null |  |  |
| `clientLocality` | string \| null |  |  |
| `clientCountry` | string \| null |  |  |
| `userId` | integer \| string \| null |  |  |
| `publicName` | string \| null |  |  |
| `company` | string \| null |  |  |
| `profileRole` | string \| null |  |  |
| `emailVerified` | boolean \| null |  |  |
| `phoneVerified` | boolean \| null |  |  |
| `profileClosed` | boolean \| null |  |  |
| `phones` | array |  |  |
| `emails` | array |  |  |
| `address` | object \| null |  |  |
| `geo` | object \| null |  |  |
| `person` | object \| null |  |  |
| `org` | object \| null |  |  |
| `web` | object \| null |  |  |
| `leadSource` | string \| null |  |  |
| `leadReveal` | string \| null |  |  |
| `leadAbsences` | object \| null |  |  |
| `scrapedAt` | string |  |  |
| `serviceId` | integer \| string \| null |  |  |
| `price` | string \| null |  |  |
| `baseCost` | number \| null |  |  |
| `baseDuration` | integer \| null |  |  |
| `currency` | string \| null |  |  |
| `subStatus` | string \| null |  |  |
| `timeSubmitted` | integer \| string \| null |  |  |
| `jobIds` | array |  |  |
| `jobCategories` | array |  |  |
| `ownerId` | integer \| null |  |  |
| `editorsChoice` | boolean \| null |  |  |
| `contestId` | integer \| string \| null |  |  |
| `entryId` | integer \| string \| null |  |  |
| `bidId` | integer \| string \| null |  |  |
| `bidderId` | integer \| string \| null |  |  |
| `budgetMin` | number \| null |  |  |
| `budgetMax` | number \| null |  |  |
| `bids` | array \| null |  |  |
| `bidders` | array \| null |  |  |
| `upgrades` | object \| null |  |  |
| `entries` | array \| null |  |  |
| `seller` | object \| null |  |  |
| `extras` | array \| null |  |  |
| `files` | array \| null |  |  |
| `language` | string \| null |  |  |
| `freelancerCount` | integer \| null |  |  |

## Sample preview

All 3 rows of the free sample, one column per line; personal contact columns removed and emails masked. [Full sample CSV](https://shop.opendata.best/samples/freelancer-jobs-list.csv)

| Column | Row 1 | Row 2 | Row 3 |
|---|---|---|---|
| `id` | 40835893 | 40835855 | 40835858 |
| `projectUrl` | https://www.freelancer.com/projects/ai-development/Full-Stack-Developer-for-Ong… | https://www.freelancer.com/projects/ai-chatbot/Telegram-Support-Chatbot | https://www.freelancer.com/projects/typescript/Argentina-Developer-for-Virtual |
| `projectId` | 40835893 | 40835855 | 40835858 |
| `seoUrl` | ai-development/Full-Stack-Developer-for-Ongoing | ai-chatbot/Telegram-Support-Chatbot | typescript/Argentina-Developer-for-Virtual |
| `title` | AI Full-Stack Developer for Ongoing Projects | AI Telegram Support Chatbot | Argentina Developer for Virtual Assistant |
| `status` | active | active | active |
| `frontendStatus` | open | open | open |
| `type` | hourly | fixed | hourly |
| `isHourly` | true | false | true |
| `currency` | USD | USD | USD |
| `budgetMin` | 15 | 750 | 2 |
| `budgetMax` | 25 | 1500 | 8 |
| `budgetRange` | $15.0–$25.0 USD | $750.0–$1500.0 USD | $2.0–$8.0 USD |
| `bidCount` | 162 | 139 | 41 |
| `avgBid` | 19.780864197530864 | 964.9712230215828 | 6.658536585365853 |
| `description` | AI Full-Stack Developer Needed for Multiple Projects (US or Canada) I'm looking… | I need an AI-powered customer-support chatbot that lives on Telegram and uses t… | # Argentina-Based Software / AI Developer — Long-Term Collaboration We are a sm… |
| `previewDescription` | AI Full-Stack Developer Needed for Multiple Projects (US or Canada) I'm looking… | I need an AI-powered customer-support chatbot that lives on Telegram and uses t… | # Argentina-Based Software / AI Developer — Long-Term Collaboration We are a sm… |
| `skills` | ["JavaScript","Python","Software Testing","Node.js","Software Development","Cod… | ["PHP","Java","Python","Software Architecture","Node.js","Docker","API Developm… | ["PHP","Java","JavaScript","Python","Node.js","Software Development","Typescrip… |
| `jobIds` | [9,13,167,500,613,954,979,1088,2376,2986] | [3,7,13,116,500,1002,2164,2719,2917] | [3,7,9,13,500,613,979,1092,1093,2164] |
| `jobCategories` | ["Websites, IT & Software","Artificial Intelligence"] | ["Websites, IT & Software","Artificial Intelligence"] | ["Websites, IT & Software"] |
| `daysLeft` | 7 | 7 | 7 |
| `postedAgo` | 2026-11-25T20:57:12+00:00 | 2026-11-25T20:33:41+00:00 | 2026-11-25T20:29:19+00:00 |
| `timeSubmitted` | 1795640232 | 1795638821 | 1795638559 |
| `timeUpdated` | 1795640232 | 1795638821 | 1795638559 |
| `featured` | false | false | false |
| `urgent` | false | false | false |
| `upgrades` | {"featured":false,"sealed":false,"nonpublic":false,"fulltime":false,"urgent":fa… | {"featured":false,"sealed":false,"nonpublic":false,"fulltime":false,"urgent":fa… | {"featured":false,"sealed":false,"nonpublic":false,"fulltime":false,"urgent":fa… |
| `language` | en | en | en |
| `hireme` | false | false | false |
| `local` | false | false | false |
| `isEscrowProject` | false | false | false |
| `poolIds` | ["freelancer"] | ["freelancer"] | ["freelancer"] |
| `skillQuery` | python | python | python |
| `recordType` | job | job | job |
| `resultTotal` | 138 | 138 | 138 |
| `ownerAbsent` | true | true | true |
| `lockedFieldAbsences` | ["owner_id","owner_info","true_location","local_details","files","recommended_f… | ["owner_id","owner_info","true_location","local_details","files","recommended_f… | ["owner_id","owner_info","true_location","local_details","files","recommended_f… |
| `address` | {"street":null,"unit":null,"locality":null,"region":null,"postalCode":null,"cou… | {"street":null,"unit":null,"locality":null,"region":null,"postalCode":null,"cou… | {"street":null,"unit":null,"locality":null,"region":null,"postalCode":null,"cou… |
| `geo` | {"lat":null,"lng":null} | {"lat":null,"lng":null} | {"lat":null,"lng":null} |
| `org` | {"name":null,"id":null} | {"name":null,"id":null} | {"name":null,"id":null} |
| `web` | {"website":null,"socials":[]} | {"website":null,"socials":[]} | {"website":null,"socials":[]} |
| `leadSource` | search | search | search |
| `leadReveal` | absent | absent | absent |
| `leadAbsences` | {"phones":"not_verified (phone numbers are not read from Freelancer item pages … | {"phones":"not_verified (phone numbers are not read from Freelancer item pages … | {"phones":"not_verified (phone numbers are not read from Freelancer item pages … |
| `bids` | [{"id":"499543800","recordType":"bid","bidId":499543800,"bidderId":91795115,"pe… | [{"id":"499542934","recordType":"bid","bidId":499542934,"bidderId":5601189,"per… | [{"id":"499542428","recordType":"bid","bidId":499542428,"bidderId":45546696,"am… |
| `bidders` | [{"id":"91795115","userId":91795115,"username":"(hidden in sample)","displayNam… | [{"id":"5601189","userId":5601189,"username":"(hidden in sample)","displayName"… | [{"id":"45546696","userId":45546696,"username":"(hidden in sample)","displayNam… |

Client contacts are not provided; the sample hides bidder personal details, which can be included when public.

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
Use the OpenData MCP server to collect Freelancer.com Projects & Bid Activity data. Request: Skill or keyword: python. Return up to 20 rows (one row per entity) as a table with these columns: id, projectUrl, projectId, seoUrl, title, status, frontendStatus, type, isHourly, currency. Tell me how many rows were delivered and what they cost before showing them.
```

**Prompt to analyse the CSV**

```text
I attached a CSV export of Freelancer.com Projects & Bid Activity (46 columns, one row per entity). Sort by bid count to find projects with less competition. Filter by hourly or fixed-price work before comparing average bids. Compare budget ranges for projects requesting similar skills. Use only the values in the file and point out empty columns instead of guessing. Note: Client contacts are not provided; the sample hides bidder personal details, which can be included when public.
```

## n8n, Clay and Make

All three run `lentic_clockss/freelancer-scraper` with your Apify token; cap spending with `maxTotalChargeUsd`.

**Apify API**

```bash
curl -X POST "https://api.apify.com/v2/acts/lentic_clockss~freelancer-scraper/run-sync-get-dataset-items?maxTotalChargeUsd=1" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"skills": ["python"], "projectTypes": ["fixed"], "maxItems": 5}'
```

**n8n**: Apify node ([integration docs](https://docs.apify.com/platform/integrations/n8n)) → *Run an Actor and get dataset* → Actor `lentic_clockss/freelancer-scraper` → paste the example input. Or the [n8n-nodes-opendata-actors](https://github.com/kaneliu120/n8n-nodes-opendata-actors) community node with *Max Total Charge (USD)* (`maxTotalChargeUsd`, default $1).

**Clay**: *Run Apify Actor* ([Clay × Apify](https://www.clay.com/integrations/data-provider/apify)); replace the `{{…}}` placeholder with a column reference.

```json
{
  "actorId": "lentic_clockss/freelancer-scraper",
  "input": {
    "skills": [
      "{{Skills or search keywords}}"
    ],
    "projectTypes": [
      "fixed"
    ],
    "maxItems": 5
  }
}
```

**Make**: Apify *Run an Actor* ([integration docs](https://docs.apify.com/platform/integrations/make)) with *Run synchronously* → *Get Dataset Items* (`defaultDatasetId`) → Google Sheets / CRM.

## Pricing, billing and limits

- One delivered row = one billable unit on every channel. A confirmed empty result, an input error, a source failure or a timeout creates no billable rows.
- OpenData Shop: first 1,000 rows $5.00 per 1,000, additional rows $3.00 per 1,000, $1.00 minimum. Missing rows are credited to your account balance automatically ([refund policy](https://shop.opendata.best/pages/refund)).
- Apify: $0.0015 per delivered row (Free plan) plus a $0.005 start event per GB of memory.
- MCP gateway: $0.005 per delivered row (prepaid OpenData balance).
- x402: $0.003 per delivered row in USDC on Base.

### How much does it cost to scrape Freelancer.com?

The Actor uses pay-per-event pricing: $0.005 per start event plus a price per delivered row. Start billing is one event per GB of memory, with a minimum of one event. The default 512 MB allocation therefore costs $0.005 to start. Platform usage is included in these prices.

| Apify plan | Price per row | Price per 1,000 rows |
| --- | --- | --- |
| Free | $0.0015 | $1.50 |
| Starter | $0.00135 | $1.35 |
| Scale | $0.0012 | $1.20 |
| Business | $0.00105 | $1.05 |
| Platinum | $0.00105 | $1.05 |
| Diamond | $0.00105 | $1.05 |

- `maxItems` applies to each input, with a default of 70 and a maximum of 500. Larger requests are collected in parts. Source availability and other limits can reduce the delivered count.
- Parent rows, bids, and entries share that allowance. For example, one job plus four bids uses all five rows of `maxItems: 5`.
- Free Apify plan users are limited to 200 rows per run and 10 runs of this Actor. These limits are set by the Actor developer.
- The whole run stops at your **Maximum cost per run**, set with `maxTotalChargeUsd` in the API.
- The Apify Free plan includes **$5.00** in monthly usage credit (about **3,333 rows** at `$0.0015` per row across Free-plan runs capped at 200 rows per run).

Example: 3 skills with 5 rows each deliver 15 rows. On the Free plan at 512 MB, the charge is `15 × $0.0015 + $0.005 = $0.0275`, assuming all 15 rows are delivered.

### Limitations

- Contests, freelancer directory searches and individual project-link lookups are not covered by this form.
- Client phone numbers and emails are not provided, and no bids or proposals are submitted for you.
- You can request 1 to 100,000 rows; budgets, bids and days left reflect the time of collection.

- Coverage is the public global Freelancer.com site, not private account data or guaranteed exhaustive marketplace coverage.
- Freelancer directory searches need skills; contest searches cannot be filtered by skill. `maxPages` controls directory paging, not all collection modes.
- `maxDetailItems` limits enrichment and parent rows eligible for child collection. Setting it to `0` prevents bid and entry collection even when their switches are on.
- User phone numbers and emails are not supplied. `phoneVerified` and `emailVerified` are status flags, not contact values.
- Public location may identify only a city and country. Full street addresses, coordinates, user websites, and social links are not promised. Platform contact details are never attributed to a user.
- Search results, profile availability, and public fields can change. Complete contest-detail coverage is not guaranteed.
- A plain (not graceful) abort stops the run immediately and delivers nothing.

## FAQ

**What information is in the Freelancer.com projects file?**

Each row describes an open project, with its title, description, requested skills and link. You can compare budgets, currencies, average bids and bid counts, and separate hourly from fixed-price work. Dates and days left show timing. A public poster verification badge may be empty. The first projects with added details can also include bids and public bidder profiles when bids exist. The sample on this page shows the exact column names.

**How do I pick the skill for a Freelancer.com order?**

Enter a skill in Skill or keyword, such as python, php or website-design; separate several skills with commas, for example php, website-design. Under Project type you can keep only Fixed price or only Hourly projects; leave it empty for both. Then set the row maximum.

**What does the Freelancer.com data cover, and what is left out?**

It covers public open project listings on Freelancer.com across international markets. Budgets, bid counts and days left are as shown at the time of collection. Client email addresses and phone numbers are not provided, and no bids or proposals are sent for you. For some projects the rows also list the freelancers who bid, with their public username, display name, city and country. An order can ask for 1 to 100,000 rows.

**How can I see how many bids python projects get on Freelancer.com?**

Enter python in Skill or keyword, and leave Project type empty or pick Fixed price or Hourly. Each row carries a bid count and average bid, so you can sort projects by competition, spot ones with few bids, and split hourly from fixed jobs by the type of work.

**When will my Freelancer.com project file be ready?**

Most orders are delivered within 24–48 hours of payment and all within 72 hours. Projects are read after you order, so open projects, bids and days left are a copy taken at that time. If the skill has fewer open projects than the rows you paid for, the amount for the missing rows is credited to your account balance automatically. Download the file from the order page.

**Is it legal to scrape Freelancer.com?**

This Actor collects public data only. Check Freelancer.com's terms and data-protection law; public availability does not remove those obligations and personal data needs a lawful basis.

**Why did my run end as ABORTED?**

Runs no longer pause as ABORTED when the timeout is too short; they end SUCCEEDED with partial results, as described above. ABORTED means the run was aborted. Use Abort gracefully to keep the rows collected so far and get a cursor.

**How many results can I get?**

maxItems allows 1–500 rows per input; available records, the charge limit and free-plan limits can stop collection sooner. Increasing the allowance does not create more records.

**Why are some fields empty?**

Not every record publishes the same information. Enrichment can add public fields but cannot supply private contacts; sealed bids and descriptions stay absent when hidden.

**Why do `leadAbsences` reasons look different from earlier runs?**

From November 2026 the reasons are English codes; earlier runs returned Chinese labels, and the table maps each old label to its new code. Each earlier label ended with a full-width-parenthesised note, shown as . Bid and entry rows carry no lead fields. Field and row Earlier label (JSON-escaped) New value phones , emails on profile rows "\u95f8\u95e8\u9501\uff08 \uff09" gated ( ) , for example gated (public profile Contact opens the Sign up/Login overlay; phone_verified is a status flag, not a number) phones , emails on job, freelancer, contest and service rows "\u672c\u7ad9\u65e0\uff08 \uff09" not_verified ( ) , for example not_verified (phone numbers are not read from Freelancer item pages or APIs; platform SMS helper numbers are not attributed to a project or user) person on rows without a parsed display name or username; org on rows without a parsed company "\u672c\u7ad9\u65e0\uff08 \uff09" not_verified ( ) , for example not_verified (organisation names are read only from the company field; none was parsed for this row) address , geo , web on every row "\u672a\u9a8c\u8bc1\uff08 \uff09" not_verified ( ) , for example not_verified (coordinates are not read from Freelancer pages or APIs)

**Is login required?**

No. Only public data is collected; private inboxes and account-only information are excluded.

**Can it place bids or hire freelancers?**

No. It reads public records and does not bid, hire, message users, or make payments.

## Related jobs & talent sources

- [Bayt Job Postings | Company, City & Salary Text](bayt-com.md)
- [Fiverr Gigs & Service Pricing](fiverr-com.md)
- [Glassdoor jobs | US UK DE IN](glassdoor-com.md)
- [Indeed Jobs & Salary Research | 60+ Country Sites](indeed-com.md)
- [LinkedIn Jobs & Hiring Signals | 45+ Markets](linkedin-com.md)
- [SEEK Job Listings | Salary Labels, Companies & Dates](seek-com.md)
- [Upwork Jobs & Freelance Demand](upwork-com.md)

_Generated 2026-11-30 from the live shop catalog, the Actor schemas and README, and the channel configs. Every link returned HTTP 200 when generated._
