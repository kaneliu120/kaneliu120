# GitHub Repository Lists | Stars, Forks, Language & Topics

**GitHub 开源仓库清单｜星标、Fork、编程语言、话题标签**

Apps & developers / 应用与开发者 · Source: github.com · Full web page: [https://kaneliu120.github.io/datasets/github-com/](https://kaneliu120.github.io/datasets/github-com/)

Compare public GitHub repositories for your search, topic or organization in a spreadsheet. Each project has star and fork counts, language and license details, and links, collected after you order.

| | |
|---|---|
| Coverage | Public GitHub repositories, issues, pull requests, discussions, code, users and organization catalogs, one row per entity. |
| Collection modes | Repository search, Issue search, Pull-request search, Discussion search, User search, Topic repositories, Organization repositories, One repository, One issue, Repository issue list, Direct URLs |
| Row contract | 1 row = 1 entity. Each row is one public GitHub repository, a project page you can compare with other projects. |
| Output fields | 23 documented; free sample has 133 columns, collected 2026-11-27 |
| Order size | 1–7,000 rows per shop order (default 200) |

## Where to get it

| Channel | Link |
|---|---|
| OpenData Shop | [Order as CSV or Excel (English product page)](https://shop.opendata.best/products/github-repositories) |
| OpenData Shop | [中文商品页](https://shop.opendata.best/products/github-repositories?lang=zh) |
| Free sample | [Online sample preview](https://shop.opendata.best/samples/github-repositories) |
| Free sample | [Download the sample CSV (no login)](https://shop.opendata.best/samples/github-repositories.csv) |
| Claude | [Connect Claude to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-claude) |
| Gemini | [Connect Gemini CLI to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-gemini) |
| MCP gateway | [OpenAPI description of this source's MCP tool](https://ai.opendata.best/s/github-com/openapi.json) |
| Apify Store | [Apify Actor github-scraper](https://apify.com/lentic_clockss/github-scraper) |
| x402 (USDC on Base) | [OpenAPI description, pay per row without an account](https://x402.opendata.best/s/github-com/openapi.json) |
| RapidAPI | [RapidAPI listing (Developer AI and Web Data team)](https://rapidapi.com/opendata-best-developer-ai-and-web-data/api/github-repositories-issues-and-profiles-data) |
| n8n | [n8n-nodes-opendata-actors (OpenData Catalog node, source github-com)](https://www.npmjs.com/package/n8n-nodes-opendata-actors) |
| Wiki | [Encyclopedia article for this Actor / Worker](https://kaneliu120.github.io/wiki/actors/github-com/) |
| Wiki | [Directory of all public Apify Actors and Workers](https://kaneliu120.github.io/wiki/apify-actors/) |
| Hugging Face | [Sample CSV on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/samples/github-repositories.csv) |
| Hugging Face | [Product documentation on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/products/github-com.md) |
| Web page | [https://kaneliu120.github.io/datasets/github-com/](https://kaneliu120.github.io/datasets/github-com/) |

MCP endpoint for this source: `https://ai.opendata.best/s/github-com/mcp` · all sources: `https://ai.opendata.best/mcp` (MCP clients only).

x402 pay-per-call endpoint: `https://x402.opendata.best/s/github-com/v1/search` (402 quote, USDC on Base).

## Overview

You get a file with one row per public repository, read from GitHub project pages and search results. A repository is a project's home on GitHub, so you can use the file to compare projects without opening each page.

You can see what a project does, who owns it and which topics it covers. Stars show how many people have marked it, while forks count copies made from the project. The file includes the main programming language, license, project website and links. Creation and update dates help you compare activity. Public owner profiles can add a profile picture, email, location and website.

The file covers public repositories on github.com.

### What the file contains

- **What the project does.** You can read the project name and description, see its owner and topics, and compare the main programming language.
- **Interest in the project.** You get star counts showing how many people have marked the project, and fork counts showing copies made from it.
- **Dates and project activity.** You can compare creation dates, recent updates and changes to the project's code, with counts of open reports and requests.
- **Permissions and links.** You get the license, project website and links, with license and website details empty where the project does not declare them.
- **Owner profile.** You get the owner's account name and profile picture, plus public profile email, location and website where set.

### What does GitHub Scraper do?

GitHub Scraper collects public metadata from github.com for repository research, issue monitoring and organization inventories. It does not download source files or private repositories. It is unofficial and is not affiliated with GitHub.

- **Search:** repositories, issues, pull requests and users; discussion search is also offered but may return no rows.
- **Lists:** repositories under a topic or organization, and issues within a repository.
- **Details:** one repository or issue, identified by its URL or identifiers.
- **Profile enrichment:** `enrichDetails` defaults to `true`. It adds available public profile fields to existing rows, not separate billable rows.

### What data can you extract from GitHub?

Fields depend on the selected mode and what GitHub publishes. Each row represents one entity. `kind` distinguishes the row types below. Examples are illustrative, not current measurements.

#### Common identity and profile fields

| Field | Description | Example |
| --- | --- | --- |
| `id` | Source ID, or an identifier derived from the entity | `123456` |
| `name` | Repository name, title or user display name (`null` if none) | `psf/requests` |
| `url` | Link to the entity | `https://github.com/psf/requests` |
| `kind` | Row type | `repository` |
| `status` | Listing status or issue state | `listed` |
| `country` | Source market; not the person's location | `US` |
| `person.name` | Public display name or login fallback | `Jane Doe` |
| `org.name` | Organization name or profile company text | `Example Organization` |
| `emails` | Public email objects; often empty | `[{"value":"name@example.com","type":"public"}]` |
| `address.full` | Public location text, not a street address | `Example City` |
| `web.website` | Profile website or repository homepage | `https://example.com` |
| `web.socials` | Published social links | `[]` |
| `leadAbsences` | Reasons unavailable contact fields are empty | `{"phones":{"reason":"not_verified (field not on this public surface)","surface":"github.com"}}` |

#### Repository rows: `repository` or `repo`

| Field | Description | Example |
| --- | --- | --- |
| `fullName` | Owner and repository name | `psf/requests` |
| `ownerLogin` | Repository owner's login | `psf` |
| `language` | Primary language, when present | `Python` |
| `stargazerCount` | Published star count | `50000` |
| `forkCount` | Published fork count, when present | `1000` |
| `topics` | Repository topics, when present | `["python"]` |
| `license` | License identifier, when present | `Apache-2.0` |
| `updatedAt` | Source update time, when present | `2026-10-20T12:00:00Z` |

#### Issue rows: `issue`

| Field | Description | Example |
| --- | --- | --- |
| `number` | Issue number within its repository | `123` |
| `name` | Issue title | `Example documentation issue` |
| `status` | Issue state | `open` |
| `numComments` | Comment count, not comment bodies | `4` |
| `author` | Public author login | `example-user` |

#### Pull-request rows: `pullrequest`

| Field | Description | Example |
| --- | --- | --- |
| `number` | Pull-request number | `124` |
| `name` | Pull-request title | `Update documentation` |
| `status` | Open or closed state | `closed` |
| `merged` | Merge indicator when available | `true` |

#### Discussion rows: `discussion`

| Field | Description | Example |
| --- | --- | --- |
| `number` | Discussion number when returned | `125` |
| `name` | Discussion title | `Example usage question` |
| `numComments` | Published comment count | `2` |

#### User rows: `user`

| Field | Description | Example |
| --- | --- | --- |
| `login` | Public account login | `example-user` |
| `person.name` | Display name or login fallback | `Jane Doe` |
| `address.full` | Public location text | `Example City` |

#### Topic repository rows: `topicRepo`

| Field | Description | Example |
| --- | --- | --- |
| `topic` | Topic used for the list | `python` |
| `fullName` | Listed repository | `psf/requests` |
| `stargazerCount` | Star count when available | `50000` |

#### Organization repository rows: `orgRepo`

| Field | Description | Example |
| --- | --- | --- |
| `fullName` | Organization and repository name | `microsoft/vscode` |
| `isFork` | Whether the repository is a fork | `false` |
| `language` | Primary language | `TypeScript` |

### How to scrape GitHub

1. Open GitHub Scraper in Apify Console.
2. Enter a `query` or `detailUrls`; for identifier-based requests, choose `searchType` and fill the matching fields below.
3. Set `maxResults` to `3` for a small first run.
4. Click **Start** and wait for completion.
5. Open the dataset and download your rows.

Empty input `{}` runs the form's example: `query` is `stars:>50000`, `searchType` is `repositories`, and the limit is 3 rows. Normal event prices apply. A query alone uses repository search. Filling `org` or `owner` and `repo` alone does **not** select their modes; set `searchType` explicitly.

#### Repository search

Use `repositories` with a query such as `language:python crawler`. GitHub search qualifiers can narrow the matches.

#### Issue search

Use `issues` with a query. Add `repo:owner/name` to restrict the search to one repository.

#### Pull-request search

Use `pullrequests` with a query. This returns search metadata, not diffs or full pull-request pages.

#### Discussion search

Use `discussions` with a query. This option may return no indexed matches; it is not a complete discussion archive.

#### User search

Use `users` with a query. Leave `enrichDetails` enabled for available public profile information.

#### Topic repositories

Use `topic` with the topic slug in `query`, such as `python`.

#### Organization repositories

Use `orgRepos` with a real organization login in `org`.

#### One repository

Use `repo` with both `owner` and `repo`. The output is metadata, not repository contents.

#### One issue

Use `issue` with `owner`, `repo` and an existing `issueNumber` copied from GitHub.

#### Repository issue list

Use `issuesList` with `owner` and `repo`. This list can include pull requests; inspect `kind` to distinguish them.

#### Direct URLs

Put supported repository, issue, organization-repository or topic links in `detailUrls`. Their paths determine the page type. Links without `https://` are accepted. Pull-request detail URLs, issue-list URLs and other websites are rejected. Use the matching mode above for repository issue lists.

### What you can do with it

- Sort by the number of stars to compare interest in projects.
- Filter by the stated license to compare projects with similar usage permissions.
- Sort by the last update date to find projects that have not changed recently.

### Why use this GitHub scraper?

- **Pay for delivered rows.** Row charges apply to dataset rows, not unsuccessful attempts.
- **Keep delivered data.** A run that reaches its timeout delivers the rows collected so far and gives you a cursor to continue.
- **Understand failures.** Input errors identify the problem; `ERROR_SUMMARY` records failures and `RUN_SUMMARY` records completed runs.
- **See missing information.** Unavailable contact details remain empty rather than being invented.
- **Process several URLs.** Supply multiple supported links in `detailUrls`.
- **Less setup.** You do not need to set up proxies or supply a GitHub account, cookies or personal access token.

## 中文说明

每条是一个公开的 GitHub 仓库，也就是可与其他项目比较的项目页面。填写“GitHub 搜索词和筛选条件”，可选填“主要编程语言”，并选择“排序方式”。

你会得到一份文件，每条是一个公开仓库，来自 GitHub 项目页面和搜索结果。仓库是项目在 GitHub 上的主页，你可以用文件比较项目，不必逐页打开。

你可以查看项目的用途、所有者和涉及的话题。星标数显示有多少人标记了项目，复刻数表示由该项目创建的副本数量。文件包含主要编程语言、许可证、项目网站和链接。创建及更新日期方便比较活跃程度。所有者的公开主页还可提供头像、邮箱、所在地和网站。

文件覆盖 github.com 上的公开仓库。

- **项目用途**：你可以阅读项目名称和描述，查看所有者及话题，并比较主要编程语言。
- **项目受关注程度**：你会得到星标数和复刻数，分别表示有多少人标记项目及从项目创建了多少副本。
- **日期与项目活跃度**：你可以比较创建日期、近期更新和代码变动，并查看尚未关闭的报告和请求数量。
- **使用权限与链接**：你会得到许可证、项目网站和链接，项目未声明许可证或网站时相应内容留空。
- **所有者资料**：你会得到所有者账户名称和头像，以及公开主页中设置的邮箱、所在地和网站。

**用法**

- 按星标数量排序，比较项目受关注的程度。
- 按声明的许可证筛选，比较使用权限相似的项目。
- 按最近更新日期排序，找出近期没有变化的项目。

**限制**

- 只覆盖 github.com 公开仓库，不含私有仓库、GitHub Enterprise 或需登录的页面。
- 不包含问题列表、粘贴的仓库链接列表、代码搜索和项目源文件。
- GitHub 每次搜索最多返回 1,000 个仓库；要更长列表，可分成几个更窄的搜索分别下单。

## Input parameters

All 16 parameters of the Apify Actor `lentic_clockss/github-scraper` (from its input schema).

| Parameter | Title | Type | Default / allowed | What it does |
|---|---|---|---|---|
| `query` | Search query | string | — | Search text with GitHub qualifiers, such as language:python crawler. For Topic repositories, enter a topic slug; leave empty when supplying detail URLs or identifiers. |
| `searchType` | Search type | string | default `"repositories"`; one of `repositories`, `issues`, `code`, `pullrequests`, `discussions`, `users`, `repo`, `issue`, `orgRepos`, `topic`, `issuesList`, `explore`, `dashboard`, `login`, `pull`, `orgPeople`, `githubJapan` | Choose the kind of data to collect. Set this explicitly when using an organization, repository identifiers or a topic; discussion search may return no rows, and options marked not available are not supported for public runs. |
| `detailUrls` | Detail URLs | array | — | Supported GitHub repository, issue, organization-repository or topic links, with or without https://. The link path selects the page type; pull-request details and issue-list URLs are not supported. |
| `owner` | Owner | string | — | Repository owner login. Fill this together with Repository for One repository, One issue or Repository issue list. |
| `repo` | Repository | string | — | Repository name without its owner. Fill this together with Owner for One repository, One issue or Repository issue list. |
| `issueNumber` | Issue number | integer | — | Existing positive issue number for One issue. Copy it from a GitHub issue URL and supply Owner and Repository. |
| `org` | Organization | string | — | Organization login for Organization repositories. Use an organization rather than a personal account, and select the matching search type. |
| `language` | Language | string | default `""` | Optional programming-language filter for searches, such as Python. Leave empty for no language filter. |
| `repoType` | Org repo type filter | string | default `""`; one of ``, `all`, `public`, `source`, `fork`, `archived`, `template` | Filter Organization repositories to all public repositories, original repositories, forks, archived repositories or templates. Leave empty to include all available public repositories. |
| `sort` | Sort | string | default `""` | Optional search sort supported by the chosen search type, such as stars, comments or followers. Leave empty to keep the default order. |
| `order` | Order | string | default `""` | Optional search direction: asc for ascending or desc for descending. Leave empty to keep the default direction. |
| `maxResults` | Max results per input | integer | default `70`; 1–200 | Most rows for each detail URL, or for the single query, topic, organization, repository, or issue input. Default 70; larger numbers are collected in parts of 70 when the input supports continuation. All row types count together. The whole run stops at your maximum total charge. Free Apify plan: up to 200 rows per run and 10 runs of this Actor. |
| `maxPages` | Max pages | integer | default `1`; 1–100 | Maximum pages to read, from 1 to 100. Source pagination may end earlier; this does not guarantee that every match is collected. |
| `enrichDetails` | Add public profile details | boolean | default `true` | Add available public profile names, location text, websites, social links and published emails to existing rows. Enabled by default; private contact details stay unavailable. |
| `workerBaseUrl` | Developer test setting | string | — | Leave empty. Used only by the developer for testing. |
| `cursor` | Continue from cursor | string | — | Continue a run that stopped at its time limit or was aborted gracefully: paste RUN_SUMMARY.nextCursor from that run and keep the rest of the input the same. A cursor works once and is valid for 6 hours. Usually leave empty. |

### Example input

**Example input**

```json
{
  "query": "language:python crawler",
  "searchType": "repositories",
  "maxResults": 3
}
```

**Example input**

```json
{
  "query": "repo:psf/requests documentation",
  "searchType": "issues",
  "maxResults": 3
}
```

**Example input**

```json
{
  "query": "repo:psf/requests documentation",
  "searchType": "pullrequests",
  "maxResults": 3
}
```

## Output fields

| Field | Type | Title | Description |
|---|---|---|---|
| `name` | string \| null |  |  |
| `type` | string |  |  |
| `status` | string |  |  |
| `country` | string |  | Source site market, fixed US for github.com. Not where the entity is located; see address.country. |
| `authority` | string |  |  |
| `id` | string \| integer |  | Source ID when available; otherwise an entity identifier such as owner/name, owner/name#number or a user login. Repository rows on topic pages can use owner/name. |
| `fullName` | string \| null |  |  |
| `ownerLogin` | string \| null |  |  |
| `url` | string \| null |  | github.com page of the entity. |
| `kind` | string \| null |  |  |
| `language` | string \| null |  |  |
| `stargazerCount` | integer \| null |  |  |
| `number` | integer \| null |  |  |
| `phones` | array |  | Empty for this Actor. Phone numbers are not collected; see leadAbsences for missing-field explanations. |
| `emails` | array |  | Public profile emails when available. Private emails are not collected, and this list is often empty. |
| `address` | object |  |  |
| `geo` | object |  |  |
| `person` | object |  |  |
| `org` | object |  |  |
| `web` | object |  |  |
| `leadSource` | string \| null |  |  |
| `leadReveal` | string \| null |  |  |
| `leadAbsences` | object |  |  |

## Sample preview

All 3 rows of the free sample, one column per line; personal contact columns removed and emails masked. [Full sample CSV](https://shop.opendata.best/samples/github-repositories.csv)

| Column | Row 1 | Row 2 | Row 3 |
|---|---|---|---|
| `kind` | repository | repository | repository |
| `id` | 160919119 | 1129940957 | 520969009 |
| `hlName` |  |  |  |
| `language` | Python | Python | Python |
| `topics` | ["api","async","fastapi","framework","json","json-schema","openapi","pydantic",… | ["agent","ai","anthropic","claude-code","compression","context-engineering","co… | ["backend","chatgpt","chatgpt-api","fastapi","frontend","gpt-3","gpt-4","mongod… |
| `repoId` | 160919119 | 1129940957 | 520969009 |
| `repoName` | fastapi | headroom | Hello-Python |
| `ownerLogin` | fastapi | headroomlabs-ai | mouredev |
| `fullName` | fastapi/fastapi | headroomlabs-ai/headroom | mouredev/Hello-Python |
| `name` | fastapi/fastapi | headroomlabs-ai/headroom | mouredev/Hello-Python |
| `stargazerCount` | 105070 | 80951 | 38142 |
| `forkCount` | 10372 | 6357 | 2356 |
| `description` | FastAPI framework, high performance, easy to learn, fast to code, ready for pro… | Compress tool outputs, logs, files, and RAG chunks before they reach the LLM. 2… | Curso para aprender el lenguaje de programación Python desde cero y para princi… |
| `primaryLanguage` | Python | Python | Python |
| `isOrg` | true | true | false |
| `homepage` | https://fastapi.tiangolo.com/ | https://docs.headroomlabs.ai/docs | https://mouredev.link/python |
| `url` | https://api.github.com/repos/fastapi/fastapi | https://api.github.com/repos/headroomlabs-ai/headroom | https://api.github.com/repos/mouredev/Hello-Python |
| `type` | repository | repository | repository |
| `rowType` | repository | repository | repository |
| `status` | listed | listed | listed |
| `country` | US | US | US |
| `authority` | github.com | github.com | github.com |
| `source` | github.com | github.com | github.com |
| `scrapedAt` | 2026-11-27T01:14:21.279608+00:00 | 2026-11-27T01:14:21.279608+00:00 | 2026-11-27T01:14:21.279608+00:00 |
| `searchType` | repositories | repositories | repositories |
| `createdAt` | 2018-12-08T08:21:47Z | 2026-01-07T19:58:51Z | 2022-08-03T17:14:53Z |
| `updatedAt` | 2026-11-27T01:09:03Z | 2026-11-27T00:35:00Z | 2026-11-27T01:04:37Z |
| `pushedAt` | 2026-11-24T11:14:37Z | 2026-11-26T19:44:48Z | 2025-08-11T12:00:01Z |
| `license` | MIT | Apache-2.0 | Apache-2.0 |
| `score` | 1 | 1 | 1 |
| `created_at` | 2018-12-08T08:21:47Z | 2026-01-07T19:58:51Z | 2022-08-03T17:14:53Z |
| `updated_at` | 2026-11-27T01:09:03Z | 2026-11-27T00:35:00Z | 2026-11-27T01:04:37Z |
| `pushed_at` | 2026-11-24T11:14:37Z | 2026-11-26T19:44:48Z | 2025-08-11T12:00:01Z |
| `full_name` | fastapi/fastapi | headroomlabs-ai/headroom | mouredev/Hello-Python |
| `html_url` | https://github.com/fastapi/fastapi | https://github.com/headroomlabs-ai/headroom | https://github.com/mouredev/Hello-Python |
| `stargazers_count` | 105070 | 80951 | 38142 |
| `forks_count` | 10372 | 6357 | 2356 |
| `fork` | false | false | false |
| `node_id` | MDEwOlJlcG9zaXRvcnkxNjA5MTkxMTk= | R_kgDOQ1mH3Q | R_kgDOHw1bMQ |
| `private` | false | false | false |
| `size` | 58785 | 109408 | 5715 |
| `watchers_count` | 105070 | 80951 | 38142 |
| `has_issues` | true | true | true |
| `has_projects` | true | true | true |
| `has_downloads` | false | false | false |
| `has_wiki` | false | true | true |
| `has_pages` | false | true | false |
| `has_discussions` | true | true | false |
| `archived` | false | false | false |
| `disabled` | false | false | false |
| `open_issues_count` | 47 | 337 | 56 |
| `allow_forking` | true | true | true |
| `is_template` | false | false | false |
| `web_commit_signoff_required` | false | false | false |
| `has_pull_requests` | true | true | true |
| `pull_request_creation_policy` | all | all | all |
| `visibility` | public | public | public |
| `forks` | 10372 | 6357 | 2356 |
| `open_issues` | 47 | 337 | 56 |
| `watchers` | 105070 | 80951 | 38142 |
| `default_branch` | master | main | main |
| `mirror_url` |  |  |  |
| `git_url` | git://github.com/fastapi/fastapi.git | git://github.com/headroomlabs-ai/headroom.git | git://github.com/mouredev/Hello-Python.git |
| `ssh_url` | [email removed]:fastapi/fastapi.git | [email removed]:headroomlabs-ai/headroom.git | [email removed]:mouredev/Hello-Python.git |
| `clone_url` | https://github.com/fastapi/fastapi.git | https://github.com/headroomlabs-ai/headroom.git | https://github.com/mouredev/Hello-Python.git |
| `svn_url` | https://github.com/fastapi/fastapi | https://github.com/headroomlabs-ai/headroom | https://github.com/mouredev/Hello-Python |
| `forks_url` | https://api.github.com/repos/fastapi/fastapi/forks | https://api.github.com/repos/headroomlabs-ai/headroom/forks | https://api.github.com/repos/mouredev/Hello-Python/forks |
| `keys_url` | https://api.github.com/repos/fastapi/fastapi/keys{/key_id} | https://api.github.com/repos/headroomlabs-ai/headroom/keys{/key_id} | https://api.github.com/repos/mouredev/Hello-Python/keys{/key_id} |
| `collaborators_url` | https://api.github.com/repos/fastapi/fastapi/collaborators{/collaborator} | https://api.github.com/repos/headroomlabs-ai/headroom/collaborators{/collaborat… | https://api.github.com/repos/mouredev/Hello-Python/collaborators{/collaborator} |
| `teams_url` | https://api.github.com/repos/fastapi/fastapi/teams | https://api.github.com/repos/headroomlabs-ai/headroom/teams | https://api.github.com/repos/mouredev/Hello-Python/teams |
| `hooks_url` | https://api.github.com/repos/fastapi/fastapi/hooks | https://api.github.com/repos/headroomlabs-ai/headroom/hooks | https://api.github.com/repos/mouredev/Hello-Python/hooks |
| `issue_events_url` | https://api.github.com/repos/fastapi/fastapi/issues/events{/number} | https://api.github.com/repos/headroomlabs-ai/headroom/issues/events{/number} | https://api.github.com/repos/mouredev/Hello-Python/issues/events{/number} |
| `events_url` | https://api.github.com/repos/fastapi/fastapi/events | https://api.github.com/repos/headroomlabs-ai/headroom/events | https://api.github.com/repos/mouredev/Hello-Python/events |
| `assignees_url` | https://api.github.com/repos/fastapi/fastapi/assignees{/user} | https://api.github.com/repos/headroomlabs-ai/headroom/assignees{/user} | https://api.github.com/repos/mouredev/Hello-Python/assignees{/user} |
| `branches_url` | https://api.github.com/repos/fastapi/fastapi/branches{/branch} | https://api.github.com/repos/headroomlabs-ai/headroom/branches{/branch} | https://api.github.com/repos/mouredev/Hello-Python/branches{/branch} |
| `tags_url` | https://api.github.com/repos/fastapi/fastapi/tags | https://api.github.com/repos/headroomlabs-ai/headroom/tags | https://api.github.com/repos/mouredev/Hello-Python/tags |
| `blobs_url` | https://api.github.com/repos/fastapi/fastapi/git/blobs{/sha} | https://api.github.com/repos/headroomlabs-ai/headroom/git/blobs{/sha} | https://api.github.com/repos/mouredev/Hello-Python/git/blobs{/sha} |
| `git_tags_url` | https://api.github.com/repos/fastapi/fastapi/git/tags{/sha} | https://api.github.com/repos/headroomlabs-ai/headroom/git/tags{/sha} | https://api.github.com/repos/mouredev/Hello-Python/git/tags{/sha} |
| `git_refs_url` | https://api.github.com/repos/fastapi/fastapi/git/refs{/sha} | https://api.github.com/repos/headroomlabs-ai/headroom/git/refs{/sha} | https://api.github.com/repos/mouredev/Hello-Python/git/refs{/sha} |
| `trees_url` | https://api.github.com/repos/fastapi/fastapi/git/trees{/sha} | https://api.github.com/repos/headroomlabs-ai/headroom/git/trees{/sha} | https://api.github.com/repos/mouredev/Hello-Python/git/trees{/sha} |
| `statuses_url` | https://api.github.com/repos/fastapi/fastapi/statuses/{sha} | https://api.github.com/repos/headroomlabs-ai/headroom/statuses/{sha} | https://api.github.com/repos/mouredev/Hello-Python/statuses/{sha} |
| `languages_url` | https://api.github.com/repos/fastapi/fastapi/languages | https://api.github.com/repos/headroomlabs-ai/headroom/languages | https://api.github.com/repos/mouredev/Hello-Python/languages |
| `stargazers_url` | https://api.github.com/repos/fastapi/fastapi/stargazers | https://api.github.com/repos/headroomlabs-ai/headroom/stargazers | https://api.github.com/repos/mouredev/Hello-Python/stargazers |
| `contributors_url` | https://api.github.com/repos/fastapi/fastapi/contributors | https://api.github.com/repos/headroomlabs-ai/headroom/contributors | https://api.github.com/repos/mouredev/Hello-Python/contributors |
| `subscribers_url` | https://api.github.com/repos/fastapi/fastapi/subscribers | https://api.github.com/repos/headroomlabs-ai/headroom/subscribers | https://api.github.com/repos/mouredev/Hello-Python/subscribers |
| `subscription_url` | https://api.github.com/repos/fastapi/fastapi/subscription | https://api.github.com/repos/headroomlabs-ai/headroom/subscription | https://api.github.com/repos/mouredev/Hello-Python/subscription |
| `commits_url` | https://api.github.com/repos/fastapi/fastapi/commits{/sha} | https://api.github.com/repos/headroomlabs-ai/headroom/commits{/sha} | https://api.github.com/repos/mouredev/Hello-Python/commits{/sha} |
| `git_commits_url` | https://api.github.com/repos/fastapi/fastapi/git/commits{/sha} | https://api.github.com/repos/headroomlabs-ai/headroom/git/commits{/sha} | https://api.github.com/repos/mouredev/Hello-Python/git/commits{/sha} |
| `comments_url` | https://api.github.com/repos/fastapi/fastapi/comments{/number} | https://api.github.com/repos/headroomlabs-ai/headroom/comments{/number} | https://api.github.com/repos/mouredev/Hello-Python/comments{/number} |
| `issue_comment_url` | https://api.github.com/repos/fastapi/fastapi/issues/comments{/number} | https://api.github.com/repos/headroomlabs-ai/headroom/issues/comments{/number} | https://api.github.com/repos/mouredev/Hello-Python/issues/comments{/number} |
| `contents_url` | https://api.github.com/repos/fastapi/fastapi/contents/{+path} | https://api.github.com/repos/headroomlabs-ai/headroom/contents/{+path} | https://api.github.com/repos/mouredev/Hello-Python/contents/{+path} |
| `compare_url` | https://api.github.com/repos/fastapi/fastapi/compare/{base}...{head} | https://api.github.com/repos/headroomlabs-ai/headroom/compare/{base}...{head} | https://api.github.com/repos/mouredev/Hello-Python/compare/{base}...{head} |
| `merges_url` | https://api.github.com/repos/fastapi/fastapi/merges | https://api.github.com/repos/headroomlabs-ai/headroom/merges | https://api.github.com/repos/mouredev/Hello-Python/merges |
| `archive_url` | https://api.github.com/repos/fastapi/fastapi/{archive_format}{/ref} | https://api.github.com/repos/headroomlabs-ai/headroom/{archive_format}{/ref} | https://api.github.com/repos/mouredev/Hello-Python/{archive_format}{/ref} |
| `downloads_url` | https://api.github.com/repos/fastapi/fastapi/downloads | https://api.github.com/repos/headroomlabs-ai/headroom/downloads | https://api.github.com/repos/mouredev/Hello-Python/downloads |
| `issues_url` | https://api.github.com/repos/fastapi/fastapi/issues{/number} | https://api.github.com/repos/headroomlabs-ai/headroom/issues{/number} | https://api.github.com/repos/mouredev/Hello-Python/issues{/number} |
| `pulls_url` | https://api.github.com/repos/fastapi/fastapi/pulls{/number} | https://api.github.com/repos/headroomlabs-ai/headroom/pulls{/number} | https://api.github.com/repos/mouredev/Hello-Python/pulls{/number} |
| `milestones_url` | https://api.github.com/repos/fastapi/fastapi/milestones{/number} | https://api.github.com/repos/headroomlabs-ai/headroom/milestones{/number} | https://api.github.com/repos/mouredev/Hello-Python/milestones{/number} |
| `notifications_url` | https://api.github.com/repos/fastapi/fastapi/notifications{?since,all,participa… | https://api.github.com/repos/headroomlabs-ai/headroom/notifications{?since,all,… | https://api.github.com/repos/mouredev/Hello-Python/notifications{?since,all,par… |
| `labels_url` | https://api.github.com/repos/fastapi/fastapi/labels{/name} | https://api.github.com/repos/headroomlabs-ai/headroom/labels{/name} | https://api.github.com/repos/mouredev/Hello-Python/labels{/name} |
| `releases_url` | https://api.github.com/repos/fastapi/fastapi/releases{/id} | https://api.github.com/repos/headroomlabs-ai/headroom/releases{/id} | https://api.github.com/repos/mouredev/Hello-Python/releases{/id} |
| `deployments_url` | https://api.github.com/repos/fastapi/fastapi/deployments | https://api.github.com/repos/headroomlabs-ai/headroom/deployments | https://api.github.com/repos/mouredev/Hello-Python/deployments |
| `owner.id` | 156354296 | 294291659 | 17043402 |
| `owner.login` | fastapi | headroomlabs-ai | mouredev |
| `owner.type` | Organization | Organization | User |
| `owner.node_id` | O_kgDOCVHG-A | O_kgDOEYqIyw | MDQ6VXNlcjE3MDQzNDAy |
| `owner.avatar_url` | https://avatars.githubusercontent.com/u/156354296?v=4 | https://avatars.githubusercontent.com/u/294291659?v=4 | https://avatars.githubusercontent.com/u/17043402?v=4 |
| `owner.gravatar_id` |  |  |  |
| `owner.url` | https://api.github.com/users/fastapi | https://api.github.com/users/headroomlabs-ai | https://api.github.com/users/mouredev |
| `owner.html_url` | https://github.com/fastapi | https://github.com/headroomlabs-ai | https://github.com/mouredev |
| `owner.followers_url` | https://api.github.com/users/fastapi/followers | https://api.github.com/users/headroomlabs-ai/followers | https://api.github.com/users/mouredev/followers |
| `owner.following_url` | https://api.github.com/users/fastapi/following{/other_user} | https://api.github.com/users/headroomlabs-ai/following{/other_user} | https://api.github.com/users/mouredev/following{/other_user} |
| `owner.gists_url` | https://api.github.com/users/fastapi/gists{/gist_id} | https://api.github.com/users/headroomlabs-ai/gists{/gist_id} | https://api.github.com/users/mouredev/gists{/gist_id} |
| `owner.starred_url` | https://api.github.com/users/fastapi/starred{/owner}{/repo} | https://api.github.com/users/headroomlabs-ai/starred{/owner}{/repo} | https://api.github.com/users/mouredev/starred{/owner}{/repo} |
| `owner.subscriptions_url` | https://api.github.com/users/fastapi/subscriptions | https://api.github.com/users/headroomlabs-ai/subscriptions | https://api.github.com/users/mouredev/subscriptions |
| `owner.organizations_url` | https://api.github.com/users/fastapi/orgs | https://api.github.com/users/headroomlabs-ai/orgs | https://api.github.com/users/mouredev/orgs |
| `owner.repos_url` | https://api.github.com/users/fastapi/repos | https://api.github.com/users/headroomlabs-ai/repos | https://api.github.com/users/mouredev/repos |
| `owner.events_url` | https://api.github.com/users/fastapi/events{/privacy} | https://api.github.com/users/headroomlabs-ai/events{/privacy} | https://api.github.com/users/mouredev/events{/privacy} |
| `owner.received_events_url` | https://api.github.com/users/fastapi/received_events | https://api.github.com/users/headroomlabs-ai/received_events | https://api.github.com/users/mouredev/received_events |
| `owner.user_view_type` | public | public | public |
| `owner.site_admin` | false | false | false |
| `license.key` | mit | apache-2.0 | apache-2.0 |
| `license.url` | https://api.github.com/licenses/mit | https://api.github.com/licenses/apache-2.0 | https://api.github.com/licenses/apache-2.0 |
| `license.node_id` | MDc6TGljZW5zZTEz | MDc6TGljZW5zZTI= | MDc6TGljZW5zZTI= |
| `license.name` | MIT License | Apache License 2.0 | Apache License 2.0 |
| `license.spdx_id` | MIT | Apache-2.0 | Apache-2.0 |
| `address` | {"street":null,"unit":null,"locality":null,"region":null,"postalCode":null,"cou… | {"street":null,"unit":null,"locality":null,"region":null,"postalCode":null,"cou… | {"street":null,"unit":null,"locality":null,"region":null,"postalCode":null,"cou… |
| `geo` | {"lat":null,"lng":null} | {"lat":null,"lng":null} | {"lat":null,"lng":null} |
| `org` | {"name":"FastAPI","id":156354296} | {"name":"Headroom Labs","id":294291659} | {"name":"MoureDev by (hidden in sample)","id":null} |
| `web` | {"website":"https://tiangolo.com/github-fastapi/","socials":["https://x.com/fas… | {"website":"https://headroomlabs.ai","socials":[]} | {"website":"https://moure.dev","socials":[]} |
| `leadSource` | entity | entity | entity |
| `leadReveal` | visible | visible | visible |
| `leadAbsences` | {"phones":{"reason":"not_verified (field not on this public surface)","surface"… | {"phones":{"reason":"not_verified (field not on this public surface)","surface"… | {"phones":{"reason":"not_verified (field not on this public surface)","surface"… |

License and homepage are empty where the repository does not declare them. The sample hides some owner details included when public.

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
Use the OpenData MCP server to collect GitHub Repository Lists data. Request: GitHub search words and filters: language:python fastapi, Order of results: Most stars first. Return up to 20 rows (one row per entity) as a table with these columns: kind, id, hlName, language, topics, repoId, repoName, ownerId, ownerLogin, fullName. Tell me how many rows were delivered and what they cost before showing them.
```

**Prompt to analyse the CSV**

```text
I attached a CSV export of GitHub Repository Lists (133 columns, one row per entity). Sort by the number of stars to compare interest in projects. Filter by the stated license to compare projects with similar usage permissions. Sort by the last update date to find projects that have not changed recently. Use only the values in the file and point out empty columns instead of guessing. Note: License and homepage are empty where the repository does not declare them. The sample hides some owner details included when public.
```

## n8n, Clay and Make

All three run `lentic_clockss/github-scraper` with your Apify token; cap spending with `maxTotalChargeUsd`.

**Apify API**

```bash
curl -X POST "https://api.apify.com/v2/acts/lentic_clockss~github-scraper/run-sync-get-dataset-items?maxTotalChargeUsd=1" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"query": "language:python crawler", "searchType": "repositories", "maxResults": 3}'
```

**n8n**: Apify node ([integration docs](https://docs.apify.com/platform/integrations/n8n)) → *Run an Actor and get dataset* → Actor `lentic_clockss/github-scraper` → paste the example input. Or the [n8n-nodes-opendata-actors](https://github.com/kaneliu120/n8n-nodes-opendata-actors) community node with *Max Total Charge (USD)* (`maxTotalChargeUsd`, default $1).

**Clay**: *Run Apify Actor* ([Clay × Apify](https://www.clay.com/integrations/data-provider/apify)); replace the `{{…}}` placeholder with a column reference.

```json
{
  "actorId": "lentic_clockss/github-scraper",
  "input": {
    "query": "{{Search query}}",
    "searchType": "repositories",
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
- x402: $0.002 per delivered row in USDC on Base.

### How much does it cost to scrape GitHub?

The Actor uses pay-per-event pricing. A start event costs $0.005 per GB of memory, with a minimum of one event. Default memory is 1024 MB, so a normal start costs $0.005. Platform usage is included in these prices.

| Apify plan | Start at 1024 MB | Price per row | Price per 1,000 rows |
| --- | --- | --- | --- |
| Free | $0.005 | $0.003 | $3.00 |
| Starter | $0.005 | $0.003 | $3.00 |
| Scale | $0.005 | $0.0026 | $2.60 |
| Business | $0.005 | $0.0022 | $2.20 |
| Platinum | $0.005 | $0.002 | $2.00 |
| Diamond | $0.005 | $0.0016 | $1.60 |

- `maxResults` applies to each detail URL or to the single query, topic, organization, repository or issue input. Its default is 70; larger requests are collected in parts of 70 where continuation is supported.
- The form accepts at most 200 rows per input. `maxPages` and available matches can reduce delivery.
- Free Apify plan runs are capped at 200 rows across the run and 10 runs of this Actor.
- Set **Maximum cost per run** to cap total charges; the API setting is `maxTotalChargeUsd`.
- The Apify Free plan includes **$5.00** in monthly usage credit (about **1,666 rows** at `$0.003` per row across Free-plan runs capped at 200 rows per run).

Example: a run delivering 100 rows at 1024 MB costs `100 × $0.003 + $0.005 = $0.305` on the Free plan. A run with no delivered rows has no row charges, but still incurs the start fee.

### Limitations

- Only public repositories on github.com are covered, not private repositories, GitHub Enterprise or pages that require sign-in.
- Issue lists, pasted lists of repository links, code search and the project's source files are not included.
- GitHub search returns at most 1,000 repositories per search, so order several narrower searches for a longer list.

- Public github.com only; no GitHub Enterprise, github.co.jp, private repositories or signed-in account pages.
- Code search, Explore, Dashboard, Login, pull-request details and organization people are not available through the documented workflow.
- Search and listing coverage is bounded by `maxPages`, source availability and pagination. A large limit does not guarantee a complete inventory.
- Profile enrichment adds only available public details; it cannot reveal private emails.
- Duplicate entities are removed within a delivered result set. Separate runs can return the same entity again.
- A plain (not graceful) abort stops the run immediately and delivers nothing.

## FAQ

**What information is in the GitHub repository file?**

Each row describes one project, with its name, owner, description and topics. You can compare its main programming language, star and fork counts, and creation and update dates. You get links and any stated license and project website. License and website details stay empty where the project does not declare them. The sample on this page shows the exact column names.

**Can I use GitHub search filters like language:python or stars:>1000?**

Yes. Enter language:python or stars:>1000 in GitHub search words and filters. You can also search a topic or organization with topic:machine-learning or org:microsoft. Main programming language is optional. Order of results offers Most stars first, Most forks first or Recently updated first.

**Does the GitHub file include source code or private repositories?**

No. You get descriptions of public projects and their popularity, topics, licenses and links, not their code or file contents. Owner details include an account name and profile picture, plus email, location and website where publicly shown. Code search, private repositories, GitHub Enterprise and pages that need sign-in are not included. GitHub limits how far you can browse matches. One search returns at most 1,000 repositories, so order several narrower searches for a longer list.

**How do I map the open-source projects under one GitHub topic?**

Enter topic:machine-learning in GitHub search words and filters, with the number of rows you want. You can compare projects by their main programming language, license and popularity in Excel. Set Order of results to Most stars first to see first the projects developers actually adopt.

**How long does a GitHub repository list take to arrive?**

The repositories are read from github.com after you order, so star and fork counts are as of collection. Most orders arrive within 24–48 hours of payment, and delivery happens within 72 hours at the latest; the file is downloaded from your order page. If your query matches fewer repositories than you paid for, the missing rows are credited to your account balance automatically.

**Is it legal to scrape GitHub?**

Public visibility is not permission for every use. You are responsible for GitHub's terms, applicable law and data protection requirements. Processing personal data requires a lawful basis. This is not legal advice.

**Why did my run end as ABORTED?**

Runs no longer pause as ABORTED when the timeout is too short; they end SUCCEEDED with partial results, as described above. ABORTED means the run was aborted. Use Abort gracefully to keep the rows collected so far and get a cursor.

**How many results can I get?**

Request 1–200 rows per input. The default is 70, subject to page limits, available matches and your maximum cost.

**Why are some fields empty?**

GitHub does not publish every field for every entity. Public emails are often absent. The Actor returns no phone numbers, street addresses or coordinates; location text is not a verified postal address.

**Why do `leadAbsences` reasons look different from earlier runs?**

From 13 November 2026, reason inside each leadAbsences object is an English code instead of a Chinese-language label; surface is unchanged. Older runs (to about the end of October 2026) used "\\u672c\\u7ad9\\u65e0" ; switch filters to not_verified (field not on this public surface, not provided in this sample, or name/owner type unknown) or not_collected (profile request failed). labels: [] on an issue or pull request means it has no labels, unless quality.missingFields.labels says unavailable_in_surface (no label list was returned). Earlier runs also added a text entry under leadAbsences.labels and set quality.missingFields.labels to not_present ; neither appears now, and no value says Not on source .

**Do I need a GitHub personal access token?**

No. Do not paste credentials into the input. Authenticated code search and private repositories are not offered through the documented inputs.

**Can I collect issue bodies or repository source files?**

No. Issue, pull-request and discussion rows contain metadata rather than bodies or comments. Repository mode does not clone a repository or download file contents.

## Related apps & developers sources

- [Apple App Store Apps | Search Rank, Ratings & Versions](apps-apple-com.md)
- [Google Play Apps | Installs, Ratings & Developer Contacts](play-google-com.md)
- [Hugging Face Models | Tasks, Downloads & Licenses](huggingface-co.md)

_Generated 2026-11-30 from the live shop catalog, the Actor schemas and README, and the channel configs. Every link returned HTTP 200 when generated._
