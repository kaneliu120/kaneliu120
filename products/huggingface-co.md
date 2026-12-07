# Hugging Face Models | Tasks, Downloads & Licenses

**Hugging Face 模型｜任务类型、下载量与许可证**

Apps & developers / 应用与开发者 · Source: huggingface.co · Full web page: [https://kaneliu120.github.io/datasets/huggingface-co/](https://kaneliu120.github.io/datasets/huggingface-co/)

This page offers a spreadsheet of Hugging Face Hub models, with downloads, likes, license and task for each, collected after you order.

| | |
|---|---|
| Coverage | Public Hugging Face models, datasets, Spaces, papers, collections, files and repository metadata, one row per entity. |
| Collection modes | `models`, `datasets`, `spaces`, `papers`, `collections`, `model`, `dataset`, `space`, `paper`, `collection`, `files`, `datasetRows`, `datasetSearch`, `datasetStatistics`, `datasetParquet`, `fileMeta`, `fileDownload`, `pathsInfo`, `spaceRuntime`, `collectionDetail`, `dailyPapers`, `discussions`, `commits`, `refs`, `community` |
| Row contract | 1 row = 1 entity. Each row is one public Hugging Face Hub model, with details to compare AI tools. |
| Output fields | 106 documented; free sample has 26 columns, collected 2026-11-27 |
| Order size | 1–200 rows per shop order (default 200) |

## Where to get it

| Channel | Link |
|---|---|
| OpenData Shop | [Order as CSV or Excel (English product page)](https://shop.opendata.best/products/huggingface-models) |
| OpenData Shop | [中文商品页](https://shop.opendata.best/products/huggingface-models?lang=zh) |
| Free sample | [Online sample preview](https://shop.opendata.best/samples/huggingface-models) |
| Free sample | [Download the sample CSV (no login)](https://shop.opendata.best/samples/huggingface-models.csv) |
| Claude | [Connect Claude to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-claude) |
| Gemini | [Connect Gemini CLI to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-gemini) |
| MCP gateway | [OpenAPI description of this source's MCP tool](https://ai.opendata.best/s/huggingface-co/openapi.json) |
| Apify Store | [Apify Actor huggingface-scraper](https://apify.com/lentic_clockss/huggingface-scraper) |
| x402 (USDC on Base) | [OpenAPI description, pay per row without an account](https://x402.opendata.best/s/huggingface-co/openapi.json) |
| RapidAPI | [RapidAPI listing (Developer AI and Web Data team)](https://rapidapi.com/opendata-best-developer-ai-and-web-data/api/hugging-face-models-datasets-and-spaces-data) |
| APIHub.io gateway | [OpenAPI 3.0 description of the APIHub.io gateway](https://ah-hf.opendata.best/s/huggingface-co/openapi.json) |
| n8n | [n8n-nodes-opendata-actors (OpenData Catalog node, source huggingface-co)](https://www.npmjs.com/package/n8n-nodes-opendata-actors) |
| Wiki | [Encyclopedia article for this Actor / Worker](https://kaneliu120.github.io/wiki/actors/huggingface-co/) |
| Wiki | [Directory of all public Apify Actors and Workers](https://kaneliu120.github.io/wiki/apify-actors/) |
| Hugging Face | [Sample CSV on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/samples/huggingface-models.csv) |
| Hugging Face | [Product documentation on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/products/huggingface-co.md) |
| Web page | [https://kaneliu120.github.io/datasets/huggingface-co/](https://kaneliu120.github.io/datasets/huggingface-co/) |

MCP endpoint for this source: `https://ai.opendata.best/s/huggingface-co/mcp` · all sources: `https://ai.opendata.best/mcp` (MCP clients only).

x402 pay-per-call endpoint: `https://x402.opendata.best/s/huggingface-co/v1/search` (402 quote, USDC on Base).

## Overview

You get a file with one row per model, read from the public Hugging Face Hub model catalog.

You can see model names, publishers and tasks, with topic labels and links to model pages. You can compare download and like counts and creation dates; last update dates appear only if published and can be empty. You can compare licenses and compatible software tools; model size and access restrictions are included when the site shows it and can be empty.

Coverage is the public Hugging Face Hub model catalog.

### What the file contains

- **Models and publishers.** You can see model names, publishers and tasks, with topic labels and links to model pages.
- **Interest and dates.** You can compare download and like counts and creation dates; last update dates appear only if published and can be empty.
- **Licenses and requirements.** You can compare licenses and compatible software tools; model size and access restrictions are included when the site shows it and can be empty.

### What does Hugging Face Scraper do?

Hugging Face Scraper collects public data from huggingface.co without a Hugging Face account, covering the global Hub.

- **Catalogs and details:** models, datasets, Spaces, papers and collections.
- **Dataset content:** sample rows, text search, statistics and Parquet information.
- **Repositories:** file metadata, discussions, commits, references and Space runtime metadata.
- **Author details:** `enrichDetails` is on by default; it adds profile information to existing rows, not separately billed rows.

### What data can you extract from Hugging Face?

Fields depend on `kind` and the selected mode. These tables show shared fields followed by fields specific to each row type.

#### Shared fields

| Field | Description | Example |
| --- | --- | --- |
| `id` | Entity identifier | `openai/whisper-tiny` |
| `name` | Display name | `whisper-tiny` |
| `kind` | Row type | `model` |
| `url` | Public page, where available | `https://huggingface.co/openai/whisper-tiny` |
| `status` | Listing or discussion status | `listed` |
| `country` | Fixed label, not author location | `US` |
| `authority` | Site name | `huggingface.co` |
| `scrapedAt` | Collection time | `2026-10-24T00:00:00Z` |
| `authorName` | Public author name | `Jane Doe` |
| `emails` | Published contact information, usually empty | `[]` |
| `web.socials` | Public profile links | `[]` |

#### Model rows (`model`)

| Field | Description | Example |
| --- | --- | --- |
| `pipelineTag` | Model task | `automatic-speech-recognition` |
| `downloads` | Published download count | `1200` |
| `likes` | Published likes | `50` |
| `license` | License label | `apache-2.0` |
| `tags` | Up to 40 tags | `["pytorch"]` |
| `numParameters` | Parameter count, when supplied | `39000000` |

#### Dataset metadata rows (`dataset`)

| Field | Description | Example |
| --- | --- | --- |
| `description` | Short description | `Example dataset` |
| `languages` | Languages on detail rows | `["en"]` |
| `downloads` | Published download count | `1200` |

#### Space metadata rows (`space`)

| Field | Description | Example |
| --- | --- | --- |
| `sdk` | Application toolkit | `gradio` |
| `runtimeStage` | Reported runtime state | `RUNNING` |

#### Paper rows (`paper`)

| Field | Description | Example |
| --- | --- | --- |
| `title` | Paper title | `Example paper` |
| `summary` | Abstract excerpt | `Example abstract` |
| `authors` | Author names | `["Jane Doe"]` |
| `upvotes` | Published votes | `20` |

#### Collection rows (`collection`)

| Field | Description | Example |
| --- | --- | --- |
| `title` | Collection title | `Example collection` |
| `itemCount` | Number of listed entries | `5` |
| `itemIds` | Up to 20 entry identifiers | `["openai/whisper-tiny"]` |

#### Dataset content rows (`dataset_row`)

| Field | Description | Example |
| --- | --- | --- |
| `dataset` | Dataset identifier | `rajpurkar/squad` |
| `rowIdx` | Row index | `0` |
| `cells` | Column values | `{"question":"Example question"}` |
| `numRowsTotal` | Reported split size | `100` |

#### Dataset statistics rows (`dataset_statistics`)

| Field | Description | Example |
| --- | --- | --- |
| `payload` | Statistics object | `{}` |

#### Dataset Parquet rows (`dataset_parquet`)

| Field | Description | Example |
| --- | --- | --- |
| `payload` | Parquet information object | `{}` |

#### File metadata rows (`file_meta`)

| Field | Description | Example |
| --- | --- | --- |
| `path` | Repository-relative path | `config.json` |
| `location` | Location and file metadata | `{}` |

#### File location rows (`file_download`)

| Field | Description | Example |
| --- | --- | --- |
| `location` | File location information | `{}` |
| `downloadedBytes` | No file content downloaded | `false` |

#### Path rows (`file_entry`)

| Field | Description | Example |
| --- | --- | --- |
| `path` | Repository-relative path | `config.json` |
| `size` | File size in bytes | `1024` |

#### Space runtime rows (`space_runtime`)

| Field | Description | Example |
| --- | --- | --- |
| `stage` | Reported runtime state | `RUNNING` |
| `replicas` | Reported replica count | `1` |

#### Discussion rows (`discussion`)

| Field | Description | Example |
| --- | --- | --- |
| `num` | Discussion number | `1` |
| `title` | Discussion title | `Example discussion` |
| `isPullRequest` | Whether it is a pull request | `false` |

#### Commit rows (`commit`)

| Field | Description | Example |
| --- | --- | --- |
| `message` | Commit message | `Update documentation` |
| `date` | Commit time | `2026-10-24T00:00:00Z` |

#### Reference rows (`ref`)

| Field | Description | Example |
| --- | --- | --- |
| `refType` | Reference type | `branch` |
| `name` | Branch or tag | `main` |

The `files` mode returns one repository row containing `files` and `fileCount`, not one row per file. Each tree preview contains at most 200 entries. Use `pathsInfo` for separate file rows.

### How to scrape Hugging Face

1. Open Hugging Face Scraper in Apify Console.
2. Choose `searchType` and fill the matching input below.
3. Set `maxResults` to `3` for a first run.
4. Click **Start** and wait for completion.
5. Open the dataset and download your rows.

Empty `{}` uses the form example: `query: "bert"`, at most 3 rows. Normal event charges apply. A `query` alone searches models; `detailUrls` selects page types from their URLs. A `repoId` alone does not select detail mode: set `searchType` explicitly.

#### `models`

Search models with `query`; narrow by `pipelineTag` or `author`.

#### `datasets`

Search dataset metadata; `language` and `modality` narrow the catalog.

#### `spaces`

Search Spaces; `spaceFilter` selects a toolkit such as `gradio`.

#### `papers`

List papers; keywords do not filter this catalog.

#### `collections`

List collections; keywords do not filter this catalog.

#### `model`

Get one model using `repoId`.

#### `dataset`

Get one dataset using `repoId`.

#### `space`

Get one Space using `repoId`; the Actor does not launch it.

#### `paper`

Use a paper identifier in `repoId`.

#### `collection`

Use a collection slug in `repoId`.

#### `files`

Read a repository tree preview, without downloading files.

#### `datasetRows`

Supply `repoId`, `datasetConfig` and `datasetSplit` for sample content.

#### `datasetSearch`

Add `query` to search within a dataset split.

#### `datasetStatistics`

Request statistics for a dataset configuration and split.

#### `datasetParquet`

Request Parquet information for `repoId`, not file content.

#### `fileMeta`

Supply `repoId` and `targetPath` for file metadata.

#### `fileDownload`

Return file location information only, despite the mode name.

#### `pathsInfo`

Supply `filePaths` to return separate file metadata rows.

#### `spaceRuntime`

Read reported runtime metadata for a Space.

#### `collectionDetail`

Get collection details using its slug.

#### `dailyPapers`

Get daily papers; an empty `paperDate` means today in UTC.

#### `discussions`

List repository discussions using `repoId` and, if needed, `repoKind`.

#### `commits`

List repository commits; `rev` selects the revision.

#### `refs`

List repository branches and tags.

#### `community`

Use this alternative name for repository discussions.

### What you can do with it

- Sort by downloads to compare how often models have been downloaded.
- Filter by license to compare models with similar usage terms.
- Count models by publisher to compare the publishers in your file.

### Why use this Hugging Face scraper?

- **Pay for delivered rows:** no row charge for an empty dataset.
- **Keep delivered results:** a run that reaches its timeout delivers the rows collected so far and gives you a cursor to continue.
- **Understand the input:** inspect `INPUT_REPORT`, `INPUT_ECHO` and `RUN_SUMMARY`; failures also write `ERROR_SUMMARY`.
- **Batch page inputs:** use `detailUrls` for several pages with a shared cap.
- **No proxy setup:** you do not need to set up proxies.

## 中文说明

每条是一个公开的 Hugging Face Hub 模型，附详情，方便比较 AI 工具。填写“模型名称中的词”，选择“模型任务”或“作者或组织”，再选择“排序方式”。

你会得到一份文件，每条是一个模型，来自 Hugging Face Hub 公开模型目录。

你可以查看模型名称、发布者和任务，以及话题标签和模型页面链接。你可以比较下载量、点赞数和创建日期；最近更新日期仅在公开时提供，可能为空。你可以比较许可证和兼容的软件工具；模型大小和访问限制仅在网站显示时包含，可能为空。

覆盖范围为 Hugging Face Hub 的公开模型目录。

- **模型与发布者**：你可以查看模型名称、发布者和任务，以及话题标签和模型页面链接。
- **关注度与日期**：你可以比较下载量、点赞数和创建日期；最近更新日期仅在公开时提供，可能为空。
- **许可证与使用要求**：你可以比较许可证和兼容的软件工具；模型大小和访问限制在网站显示时包含，可能为空。

**用法**

- 按下载量排序，比较各模型被下载的次数。
- 按许可证筛选，比较使用条款相似的模型。
- 按发布者统计模型数量，比较文件中的发布者。

**限制**

- 只覆盖公开模型列表，不含训练数据集合或 Spaces。
- 不下载模型文件、训练数据内容、论文、讨论或变更历史。
- 不含需登录的私有页面和受限内容；未公开的许可证、大小和软件详情留空。
- “模型名称中的词”、“模型任务”和“作者或组织”至少填一项；每笔订单最多可要 200 条。

## Input parameters

All 31 parameters of the Apify Actor `lentic_clockss/huggingface-scraper` (from its input schema).

| Parameter | Title | Type | Default / allowed | What it does |
|---|---|---|---|---|
| `query` | Search query | string | — | Search models, datasets or Spaces by keyword, or search text within dataset content. Empty targets use the form example; set a listing filter such as author to browse without a keyword. |
| `detailUrls` | Detail URLs | array | — | Hugging Face model, dataset, Space, paper, collection or tree page links; hf.co links and owner/name are accepted. All URLs in this batch share one maxResults allowance. |
| `repoId` | Repository ID | string | — | Repository identifier such as openai/whisper-tiny, paper identifier or collection slug. Set the matching searchType; this field alone does not select detail mode. |
| `owner` | Owner or organization | string | default `""` | Repository owner or organization. Combined with name when repoId is empty. |
| `name` | Repository name | string | — | Repository name. Combined with owner when repoId is empty. |
| `searchType` | Search type | string | default `"models"`; one of `models`, `datasets`, `spaces`, `papers`, `collections`, `model`, `dataset`, `space`, `paper`, `collection`, `files`, `datasetRows`, `datasetSearch`, `datasetStatistics`, `datasetParquet`, `fileMeta`, `fileDownload`, `pathsInfo`, `spaceRuntime`, `collectionDetail`, `dailyPapers`, `discussions`, `commits`, `refs`, `community` | Choose the catalog, detail or metadata mode to collect. Papers and collections do not filter by keyword. |
| `maxResults` | Max results per input | integer | default `70`; 1–200 | Maximum rows per query or repository input; detailUrls shares one allowance across its entire batch. Default 70, collected in parts of 70; your maximum charge also limits delivery, and Free Apify plan users have a 200-row run cap and 10-run allowance for this Actor. |
| `repoKind` | Repository type | string | default `""`; one of ``, `models`, `datasets`, `spaces` | Repository type for files, paths, discussions, commits or references. Leave empty to use the type inferred from searchType, normally models. |
| `pipelineTag` | Pipeline tag | string | default `""` | Filter model listings by task, such as text-generation, text-classification or fill-mask. |
| `modality` | Dataset modality | string | default `""` | Filter dataset listings by content type, such as text, audio or image. |
| `spaceFilter` | Space filter | string | default `""` | Filter Space listings by toolkit, such as gradio, docker, streamlit or static. |
| `filterTags` | Hub filter tags | array | — | Additional catalog tags, such as license:mit, diffusers or task_categories:question-answering. For model tasks, use pipelineTag. |
| `language` | Dataset language | string | default `""` | Dataset language code, such as en, zh, ja or ar. This filters datasets only; it is not a country selector or search translation setting. |
| `author` | Author | string | default `""` | Filter catalog listings by a Hugging Face author or organization name. |
| `sort` | Sort | string | default `""` | Listing order: downloads, likes, createdAt or lastModified. Leave empty for the default order; trending also uses the default order. |
| `maxPages` | Max pages | integer | default `1`; 1–20 | Listing page setting from 1 to 20, with a default of 1. The Actor can increase the number of pages to meet maxResults, up to 20. |
| `enrichDetails` | Include author details | boolean | default `true` | Include public author or organization profile details when available. Enabled by default; does not collect phone numbers or street addresses. |
| `datasetConfig` | Dataset configuration | string | default `""` | Dataset configuration name, such as plain_text or default. Required with an explicit repository for datasetRows; use the matching configuration for datasetSearch and datasetStatistics too. |
| `datasetSplit` | Dataset split | string | default `""` | Dataset split name, such as train, test or validation. Required with an explicit repository for datasetRows; use the matching split for datasetSearch and datasetStatistics too. |
| `datasetOffset` | Dataset offset | integer | default `0`; 0–… | Starting row index for datasetRows or datasetSearch. Default 0. |
| `datasetLength` | Dataset length | integer | default `100`; 1–100 | Page size for datasetRows or datasetSearch, from 1 to 100. Defaults to 100; delivered rows are still limited by maxResults. |
| `filePaths` | File paths | array | — | Repository-relative paths for pathsInfo, such as config.json. For fileMeta or fileDownload, the first path is used when targetPath is empty. |
| `targetPath` | Target path | string | default `""` | Repository-relative file path for fileMeta or fileDownload, such as config.json. Also accepted by pathsInfo when filePaths is empty. |
| `rev` | Revision | string | default `"main"` | Branch, tag or commit identifier for fileMeta, fileDownload, pathsInfo and commits. Default main. |
| `paperDate` | Paper date | string | default `""` | Date for dailyPapers in YYYY-MM-DD format. Leave empty for today in UTC. |
| `commitSha` | Reserved setting | string | default `""` | Reserved setting. Leave empty. |
| `expandFields` | Expand fields | array | — | Additional listing fields to request, such as author, cardData or siblings. Only supported output fields are retained. |
| `wantFull` | Additional listing metadata | boolean | default `false` | Request additional metadata in catalog listings. Disabled by default; available output fields depend on the source. |
| `wantConfig` | Listing configuration information | boolean | default `false` | Request configuration information in catalog listings. Disabled by default; this does not add a raw model configuration object to output rows. |
| `workerBaseUrl` | Developer test setting | string | — | Leave empty. Used only by the developer for testing. |
| `cursor` | Continue from cursor | string | — | Continue a run that stopped at its time limit or was aborted gracefully: paste RUN_SUMMARY.nextCursor from that run and keep the rest of the input the same. A cursor works once and is valid for 6 hours. Usually leave empty. |

### Example input

**Input examples**

```json
{
  "searchType": "models",
  "query": "bert",
  "maxResults": 3
}
```

**Input examples**

```json
{
  "searchType": "datasets",
  "query": "squad",
  "language": "en",
  "maxResults": 3
}
```

**Input examples**

```json
{
  "searchType": "spaces",
  "query": "image",
  "spaceFilter": "gradio",
  "maxResults": 3
}
```

## Output fields

| Field | Type | Title | Description |
|---|---|---|---|
| `name` | string |  | Display name or identifier for this row. Repository listings use a repository name; papers and collections may use a title. Row kinds with no canonical display name on the source (for example dataset_row content rows) omit this field and declare the absence in quality.missingFields rather than shipping a placeholder. |
| `type` | string |  | Row classification, normally matching kind. Path rows may instead contain the file entry type. |
| `status` | string |  | Listed or gated for repository rows; open or closed for discussion rows. |
| `country` | string |  | Fixed US label for compatibility. It does not describe the location of the author, repository or content. |
| `authority` | string |  | Site name: huggingface.co. |
| `id` | string \| null |  | Identifier for the entity, content row, repository file or activity entry. |
| `url` | string \| null |  | Public page URL when available for this row type. |
| `kind` | string \| null |  | Row type: model, dataset, space, paper, collection, file, dataset_row, dataset_statistics, dataset_parquet, file_meta, file_download, file_entry, space_runtime, discussion, commit or ref. |
| `pipelineTag` | string \| null |  | Model task, such as text-generation. |
| `downloads` | integer \| null |  |  |
| `likes` | integer \| null |  |  |
| `gated` | boolean \| null |  |  |
| `license` | string \| null |  | License label from the repository tags or card. |
| `phones` | array |  | Empty array. Phone numbers are not collected. |
| `emails` | array |  | Available public profile email addresses. The Hugging Face organization press address is included only for that organization; most profiles have no email. |
| `address` | object |  | Address fields remain null. Street addresses are not collected. |
| `geo` | object |  | Coordinates remain null. Geographic coordinates are not collected. |
| `person` | object |  |  |
| `org` | object |  |  |
| `web` | object |  |  |
| `leadSource` | string \| null |  | Contact source classification: entity for profile details, search otherwise. |
| `leadReveal` | string \| null |  | Visible when contact or identity details are present, absent otherwise. |
| `leadAbsences` | object |  | Reasons that contact or address fields are unavailable. |
| `quality` | object \| null |  | Field-level data-quality provenance: missingFields records a declared absence (not_present, not_collected, unavailable_in_surface, redacted_by_policy, parse_failed) and evidence holds the proof the source lacked the field. |
| `source` | string \| null |  | Source site for the row. |
| `scrapedAt` | string \| null |  | Collection timestamp in ISO format. |
| `channel` | string \| null |  | Collection category identifying the selected data mode. |
| `downloadedWeights` | boolean \| null |  | False when present. The Actor does not download model weights. |
| `modelId` | string \| null |  | Repository identifier retained on catalog rows. Usually the same value as id. |
| `owner` | string \| null |  | Repository or collection owner. |
| `private` | boolean \| null |  |  |
| `libraryName` | string \| null |  | Model framework, such as transformers or diffusers. |
| `sdk` | string \| null |  | Space toolkit, such as gradio, docker, streamlit or static. |
| `tags` | array |  | Repository tags, limited to 40 entries. |
| `lastModified` | string \| null |  |  |
| `createdAt` | string \| null |  |  |
| `trendingScore` | number \| integer \| null |  |  |
| `authorName` | string \| null |  | Public author or owner name; papers use the first author. |
| `authorType` | string \| null |  | Author classification, such as user or org. |
| `authorPlan` | string \| null |  | Published author account plan, when available. |
| `followerCount` | integer \| null |  |  |
| `numParameters` | integer \| null |  |  |
| `description` | string \| null |  | Description excerpt, limited to 400 characters. |
| `listUrl` | string \| null |  | Source URL associated with a listing row. |
| `detailUrl` | string \| null |  | Source URL associated with a detail row. |
| `treeUrl` | string \| null |  | Source URL associated with a repository tree preview. |
| `sha` | string \| null |  | Repository commit identifier or reference target. |
| `disabled` | boolean \| null |  |  |
| `languages` | array |  | Language list from the repository card. |
| `cardTags` | array |  | Tags from the repository card. |
| `usedStorage` | integer \| null |  | Reported repository storage size in bytes. |
| `safetensorsTotal` | integer \| null |  |  |
| `siblingCount` | integer \| null |  |  |
| `siblingNames` | array |  | Repository filename preview, limited to 80 entries. |
| `subdomain` | string \| null |  | Reported Space subdomain. |
| `spaceHost` | string \| null |  | Reported Space host name. |
| `region` | string \| null |  | Reported Space region, when available. |
| `runtimeStage` | string \| null |  | Reported runtime state on Space details. |
| `xRepoCommit` | string \| null |  | Commit identifier included with repository metadata, when available. |
| `xLinkedEtag` | string \| null |  | File version identifier included with repository metadata, when available. |
| `xLinkedSize` | integer \| null |  | Linked file size in bytes, when available. |
| `title` | string \| null |  | Paper, collection, discussion or commit title. |
| `upvotes` | integer \| null |  | Published votes on paper or collection rows. |
| `publishedAt` | string \| null |  | Paper publication date. |
| `summary` | string \| null |  | Paper abstract excerpt, limited to 500 characters. |
| `authors` | array |  | Paper author names or commit author objects, limited to 30 entries. |
| `authorDetails` | array \| object \| null |  | Public author information on paper, discussion or commit rows. |
| `thumbnailUrl` | string \| null |  |  |
| `linkedModelCount` | integer \| null |  |  |
| `linkedDatasetCount` | integer \| null |  |  |
| `linkedSpaceCount` | integer \| null |  |  |
| `linkedModelIds` | array |  | Linked model identifier preview, limited to 12 entries. |
| `gating` | string \| null |  | Published collection access restriction. |
| `theme` | string \| null |  | Collection theme. |
| `itemCount` | integer \| null |  | Number of entries in the returned collection. |
| `itemIds` | array |  | Collection entry identifier preview, limited to 20 entries. |
| `shareUrl` | string \| null |  | Collection share URL. |
| `fileCount` | integer \| null |  | Tree entries returned on a single fetch (diagnostic; file entities are separate rows). |
| `repoId` | string \| null |  | Repository identifier on file, discussion, commit and reference rows. |
| `path` | string \| null |  | Repository-relative file path. |
| `rev` | string \| null |  | Revision associated with file metadata. |
| `location` | object \| null |  | File location object containing the available URL, expiry, version and size information. |
| `downloadedBytes` | boolean \| null |  | False when present. File content was not downloaded. |
| `oid` | string \| null |  | File object identifier. |
| `size` | integer \| null |  | File size in bytes. |
| `lfs` | object \| null |  | Large-file pointer metadata, when available. |
| `dataset` | string \| null |  | Dataset identifier on dataset content rows. |
| `config` | string \| null |  | Dataset configuration name. |
| `split` | string \| null |  | Dataset split name. |
| `rowIdx` | integer \| null |  | Dataset content row index. |
| `cells` | object \| null |  | Dataset content as column names and values. |
| `truncatedCells` | array |  | Column names with truncated values. |
| `partial` | boolean \| null |  | Whether the dataset content response is partial. |
| `numRowsTotal` | integer \| null |  | Reported total number of rows in the split. |
| `featureNames` | array |  | Dataset column names. |
| `featureSchema` | object \| null |  | Dataset column names and data types. |
| `payload` | object \| null |  | Statistics or Parquet information returned by the source. |
| `num` | integer \| null |  | Discussion number. |
| `isPullRequest` | boolean \| null |  | Whether the discussion represents a pull request. |
| `message` | string \| null |  | Commit message. |
| `date` | string \| null |  | Commit date. |
| `refType` | string \| null |  | Reference type: branch or tag. |
| `stage` | string \| null |  | Reported Space runtime state. |
| `hardware` | string \| null |  | Reported Space hardware. |
| `replicas` | integer \| null |  | Reported Space replica count. |
| `domains` | array |  | Reported Space domain names. |

## Sample preview

All 3 rows of the free sample, one column per line; personal contact columns removed and emails masked. [Full sample CSV](https://shop.opendata.best/samples/huggingface-models.csv)

| Column | Row 1 | Row 2 | Row 3 |
|---|---|---|---|
| `id` | openai-community/gpt2 | Qwen/Qwen3-0.6B | Qwen/Qwen3-14B |
| `modelId` | openai-community/gpt2 | Qwen/Qwen3-0.6B | Qwen/Qwen3-14B |
| `owner` | openai-community | Qwen | Qwen |
| `name` | openai-community / gpt2 | Qwen / Qwen3-0.6B | Qwen / Qwen3-14B |
| `kind` | model | model | model |
| `url` | https://huggingface.co/openai-community/gpt2 | https://huggingface.co/Qwen/Qwen3-0.6B | https://huggingface.co/Qwen/Qwen3-14B |
| `downloads` | 32586689 | 14010062 | 13242858 |
| `likes` | 4378 | 1944 | 558 |
| `private` | false | false | false |
| `pipelineTag` | text-generation | text-generation | text-generation |
| `libraryName` | transformers | transformers | transformers |
| `tags` | ["transformers","pytorch","tf","jax","tflite","rust","onnx","safetensors","gpt2… | ["transformers","safetensors","qwen3","text-generation","conversational","arxiv… | ["transformers","safetensors","qwen3","text-generation","conversational","arxiv… |
| `license` | mit | apache-2.0 | apache-2.0 |
| `createdAt` | 2022-03-02T23:29:04.000Z | 2025-04-27T03:40:08.000Z | 2025-04-27T03:42:45.000Z |
| `source` | huggingface.co | huggingface.co | huggingface.co |
| `scrapedAt` | 2026-11-27T01:14:53.961553+00:00 | 2026-11-27T01:14:53.961553+00:00 | 2026-11-27T01:14:53.961553+00:00 |
| `channel` | hub-rest-list | hub-rest-list | hub-rest-list |
| `listUrl` | https://huggingface.co/api/models?limit=3&pipeline_tag=text-generation&sort=dow… | https://huggingface.co/api/models?limit=3&pipeline_tag=text-generation&sort=dow… | https://huggingface.co/api/models?limit=3&pipeline_tag=text-generation&sort=dow… |
| `quality` | {"missingFields":{"authorPlan":"unavailable_in_surface","authorType":"unavailab… | {"missingFields":{"authorPlan":"unavailable_in_surface","authorType":"unavailab… | {"missingFields":{"authorPlan":"unavailable_in_surface","authorType":"unavailab… |
| `type` | model | model | model |
| `status` | listed | listed | listed |
| `country` | US | US | US |
| `authority` | huggingface.co | huggingface.co | huggingface.co |
| `leadSource` | entity | entity | entity |
| `leadReveal` | visible | visible | visible |
| `leadAbsences` | {"phones":"not_verified (phone is not read from huggingface.co)","geo":"not_ver… | {"phones":"not_verified (phone is not read from huggingface.co)","geo":"not_ver… | {"phones":"not_verified (phone is not read from huggingface.co)","geo":"not_ver… |

Model files are not included; unpublished licenses, sizes, software tools, update dates and access restrictions can be empty.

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
Use the OpenData MCP server to collect Hugging Face Models data. Request: Model task: Text generation, Order: Most downloads first. Return up to 20 rows (one row per entity) as a table with these columns: id, modelId, owner, name, kind, url, downloads, likes, private, pipelineTag. Tell me how many rows were delivered and what they cost before showing them.
```

**Prompt to analyse the CSV**

```text
I attached a CSV export of Hugging Face Models (26 columns, one row per entity). Sort by downloads to compare how often models have been downloaded. Filter by license to compare models with similar usage terms. Count models by publisher to compare the publishers in your file. Use only the values in the file and point out empty columns instead of guessing. Note: Model files are not included; unpublished licenses, sizes, software tools, update dates and access restrictions can be empty.
```

## n8n, Clay and Make

All three run `lentic_clockss/huggingface-scraper` with your Apify token; cap spending with `maxTotalChargeUsd`.

**Apify API**

```bash
curl -X POST "https://api.apify.com/v2/acts/lentic_clockss~huggingface-scraper/run-sync-get-dataset-items?maxTotalChargeUsd=1" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"searchType": "models", "query": "bert", "maxResults": 3}'
```

**n8n**: Apify node ([integration docs](https://docs.apify.com/platform/integrations/n8n)) → *Run an Actor and get dataset* → Actor `lentic_clockss/huggingface-scraper` → paste the example input. Or the [n8n-nodes-opendata-actors](https://github.com/kaneliu120/n8n-nodes-opendata-actors) community node with *Max Total Charge (USD)* (`maxTotalChargeUsd`, default $1).

**Clay**: *Run Apify Actor* ([Clay × Apify](https://www.clay.com/integrations/data-provider/apify)); replace the `{{…}}` placeholder with a column reference.

```json
{
  "actorId": "lentic_clockss/huggingface-scraper",
  "input": {
    "searchType": "models",
    "query": "{{Search query}}",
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

### How much does it cost to scrape Hugging Face?

The Actor uses pay-per-event pricing; platform usage is included.

| Apify plan | Start event | Price per row | Price per 1,000 rows |
| --- | --- | --- | --- |
| Free | $0.005 | $0.003 | $3.00 |
| Starter | $0.005 | $0.0027 | $2.70 |
| Scale | $0.005 | $0.0024 | $2.40 |
| Business | $0.005 | $0.0021 | $2.10 |
| Platinum | $0.005 | $0.0021 | $2.10 |
| Diamond | $0.005 | $0.0021 | $2.10 |

One start event is charged per GB of memory, minimum one. Default memory is 1024 MB, so the start costs $0.005.

- `maxResults` applies per query or repository input; a `detailUrls` batch shares that allowance. Default 70; larger requests are collected in parts of 70, up to the input maximum of 200.
- Free Apify plan users are limited to 200 rows per run and 10 runs of this Actor (publisher limits).
- **Maximum cost per run** (`maxTotalChargeUsd` in the API) limits the whole run and can stop delivery early.
- The Apify Free plan includes **$5.00** in monthly usage credit (about 1,666 rows at `$0.003` each).

Example: one query delivering 5 rows on the Free plan at 1024 MB costs `5 × $0.003 + $0.005 = $0.020`. A zero-row run has no row charge but still incurs the start fee.

### Limitations

- Only public model listings are covered, not training-data collections or Spaces.
- Model files, training-data contents, papers, discussions and change history are not downloaded.
- Private pages and restricted content requiring sign-in are excluded; unpublished license, size and software details stay empty.
- Enter at least one of Words in the model name, Model task or Author or organization; each order can request up to 200 rows.

- The `enterprise`, `home`, `login` and `inference` search types were removed because they are not provided; saved tasks still using one fail input validation.
- Private content and gated content requiring login are not collected.
- Discussion and commit page URLs are unsupported in `detailUrls`; use `discussions` or `commits` with `repoId`.
- Dataset content uses one page of up to 100 rows; use `datasetOffset` for another page. Index preparation can delay or prevent delivery.
- Tree previews are not complete repository inventories. Fields and counters vary by source availability.
- `maxPages` is not a strict one-page guarantee: listing collection can increase it to meet the row request, with a hard ceiling of 20.
- A plain (not graceful) abort stops the run immediately and delivers nothing.

## FAQ

**What information is in the Hugging Face models file?**

Each row describes one public model, with its name, publisher, task, topics and page link. You can compare downloads, likes and creation dates. Licenses and compatible software tools appear if published. Model size, last update dates and access restrictions can be empty. The sample on this page shows the exact column names.

**Can I filter Hugging Face models by task or author?**

Yes. Fill in at least one of these three choices: Words in the model name, such as whisper; Model task, such as Text generation or Automatic speech recognition; or Author or organization, such as openai. Under Order choose Most downloads first, Most likes first, Creation date or Last update date.

**Does the file include model files or content that needs sign-in?**

No. Model files are not downloaded. Private model pages and restricted content requiring sign-in are excluded, though the file can mark access restrictions if the public page shows them. Training-data contents, papers, discussions and change history are not included. One order can ask for up to 200 rows.

**How do I shortlist models for one task by downloads and license?**

Pick Text generation as the Model task and Most downloads first as the Order. Compare downloads, likes and licenses, with compatible software tools and model sizes if published. Size can be empty, so check the model page before ruling it out. Ordering 200 rows covers the most downloaded entries.

**When are the Hugging Face rows collected and delivered?**

The Hub listings are read after you order, so downloads and likes are the counts Hugging Face shows at that time. Most orders arrive within 24–48 hours of payment, and delivery happens within 72 hours at the latest; the file is on your order page. If a task or author has fewer repositories than the rows you paid for, the missing rows are credited to your account balance automatically.

**Is it legal to scrape Hugging Face?**

This Actor collects public data; you are responsible for the site's terms and applicable data-protection law. Processing personal data requires a lawful basis.

**Why did my run end as ABORTED?**

Runs no longer pause as ABORTED when the timeout is too short; they end SUCCEEDED with partial results, as described above. ABORTED means the run was aborted. Use Abort gracefully to keep the rows collected so far and get a cursor.

**How many results can I get?**

maxResults accepts 1–200. Actual delivery depends on available matches and your spending limit; a detail input normally returns one row. Free-plan limits also apply.

**Why are some fields empty?**

The source may not expose them, or that row type may not contain them. Phones and street addresses are not collected. country is a fixed label, not a discovered location.

**Why do `leadAbsences` reasons look different from earlier runs?**

Reasons are now English codes instead of Chinese labels: Earlier label (JSON-escaped) Meaning New value "\u672c\u7ad9\u65e0\uff1a\u672c\u7ad9\u65e0" on phones , geo , address.street , address.unit Not read by the actor not_verified ( ) "\u672c\u7ad9\u65e0\uff1a\u672c\u7ad9\u65e0" on emails Profile read, no email link or name not_verified ( ) "\u672c\u7ad9\u65e0\uff1a\u672c\u7ad9\u65e0" on emails Profile not fetched not_collected ( ) "\u672c\u7ad9\u65e0\uff1a\u672c\u7ad9\u65e0" on person Hugging Face's own account not_verified ( ) "\u672c\u7ad9\u65e0\uff1a " on other fields Response has the key, empty Not on source: "\u672c\u7ad9\u65e0\uff1a " on other fields Response has no such key Entry removed; see quality.missingFields

**Does it download model weights or run Spaces?**

No. File modes return metadata or locations, not file content. Space modes do not launch applications or perform inference.

**Why do papers and collections ignore my keyword?**

These modes list catalogs rather than matching keywords. Use model, dataset or Space search for keyword filtering.

## Related apps & developers sources

- [Apple App Store Apps | Search Rank, Ratings & Versions](apps-apple-com.md)
- [GitHub Repository Lists | Stars, Forks, Language & Topics](github-com.md)
- [Google Play Apps | Installs, Ratings & Developer Contacts](play-google-com.md)

_Generated 2026-11-30 from the live shop catalog, the Actor schemas and README, and the channel configs. Every link returned HTTP 200 when generated._
