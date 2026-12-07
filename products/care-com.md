# Care.com Caregivers & Care Businesses | Ratings & Cities

**Care.com 看护者与看护机构｜评分与城市**

Local business / 本地商家 · Source: care.com · Full web page: [https://kaneliu120.github.io/datasets/care-com/](https://kaneliu120.github.io/datasets/care-com/)

The public Care.com caregivers and care businesses for one US city and service, such as nannies in Chicago, delivered as a CSV file that opens in Excel.

| | |
|---|---|
| Coverage | Public caregiver profiles, child care centers, care businesses and jobs from Care.com across US, UK, CA and AU, one row per entity. |
| Collection modes | City listings, Caregiver profile, Business page, Job detail, Job listings, Company contacts, State directory, City directory, Service directory |
| Markets (4) | United States, United Kingdom (not available), Canada (not available), Australia (not available) |
| Row contract | 1 row = 1 entity. Each row is one public Care.com caregiver or care business, with details to help you compare local care. |
| Output fields | 18 documented; free sample has 46 columns, collected 2026-11-27 |
| Order size | 1–1,000 rows per shop order (default 50) |

## Where to get it

| Channel | Link |
|---|---|
| OpenData Shop | [Order as CSV or Excel (English product page)](https://shop.opendata.best/products/care-com-caregivers) |
| OpenData Shop | [中文商品页](https://shop.opendata.best/products/care-com-caregivers?lang=zh) |
| Free sample | [Online sample preview](https://shop.opendata.best/samples/care-com-caregivers) |
| Free sample | [Download the sample CSV (no login)](https://shop.opendata.best/samples/care-com-caregivers.csv) |
| Claude | [Connect Claude to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-claude) |
| Gemini | [Connect Gemini CLI to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-gemini) |
| MCP gateway | [OpenAPI description of this source's MCP tool](https://ai.opendata.best/s/care-com/openapi.json) |
| Apify Store | [Apify Actor care-scraper](https://apify.com/lentic_clockss/care-scraper) |
| x402 (USDC on Base) | [OpenAPI description, pay per row without an account](https://x402.opendata.best/s/care-com/openapi.json) |
| RapidAPI | [RapidAPI listing (Local and Home Services Data team)](https://rapidapi.com/opendata-best-local-and-home-services-data/api/care-com-caregivers-day-care-and-jobs) |
| APIHub.io gateway | [OpenAPI 3.0 description of the APIHub.io gateway](https://ah-care-com.opendata.best/s/care-com/openapi.json) |
| n8n | [n8n-nodes-opendata-actors (OpenData Catalog node, source care-com)](https://www.npmjs.com/package/n8n-nodes-opendata-actors) |
| Wiki | [Encyclopedia article for this Actor / Worker](https://kaneliu120.github.io/wiki/actors/care-com/) |
| Wiki | [Directory of all public Apify Actors and Workers](https://kaneliu120.github.io/wiki/apify-actors/) |
| Hugging Face | [Sample CSV on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/samples/care-com-caregivers.csv) |
| Hugging Face | [Product documentation on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/products/care-com.md) |
| Web page | [https://kaneliu120.github.io/datasets/care-com/](https://kaneliu120.github.io/datasets/care-com/) |

MCP endpoint for this source: `https://ai.opendata.best/s/care-com/mcp` · all sources: `https://ai.opendata.best/mcp` (MCP clients only).

x402 pay-per-call endpoint: `https://x402.opendata.best/s/care-com/v1/search` (402 quote, USDC on Base).

## Overview

You get a file with one row per caregiver or care business, read from public Care.com listing and profile pages. You can compare the people and businesses offering care in your chosen city.

You can see what care they offer, their experience and starting hourly rates. Ratings and review counts help you compare them. Location details show the city, state and ZIP. Caregiver profiles include age, a photo link and a profile link where shown. Business listings add street addresses and published phone numbers where shown.

The file covers public United States listings for caregivers and care businesses, including nannies, day-care centers and senior-care providers.

### What the file contains

- **Who offers care.** You can read about the caregiver or business, the care they offer and their experience, with languages if listed.
- **Rates and reputation.** You can compare starting hourly rates, star ratings, review counts, hiring history and profile badges where shown.
- **Where they work.** You can see the city, state and ZIP, plus a street address for businesses where published.
- **Profiles and photos.** You get profile links, photo links and caregiver ages where shown.
- **Contact details.** Caregiver phones and emails stay empty behind login, while businesses may publish phone numbers, including call-tracking numbers marked as such.

### What does Care.com Scraper do?

Care.com Scraper collects public information from `www.care.com` in the United States. It does not sign in to a Care.com account or submit applications. Contact fields depend on what each page makes available; a caregiver row is not a promise of a phone number.

- **City listings:** `listings` collects caregivers or businesses for a service category.
- **Individual pages:** `caregiver`, `business`, and `job` collect specific pages.
- **Jobs and contacts:** `jobs` collects job listings; `about` collects Care.com and HomePay company contacts.
- **Directories:** `all-states`, `all-cities`, and `all-services` return navigation rows, not contact lists.
- **Detail enrichment:** `enrichDetails` defaults to `true` and adds available details to the same row, not separately billed add-on rows.

Service categories include babysitters, nannies, housekeepers, tutors, senior care, pet sitters, overnight babysitters, special-needs care, day care, preschools, nanny agencies, family day care, and child-care centers. Check returned addresses: a listing can differ from the requested location.

### What data can you extract from Care.com?

Fields vary by page. Missing values remain empty. All row types share these identifiers:

| Field | Description | Example |
| --- | --- | --- |
| `id` | Identifier for the row. | `jane-doe/cc` |
| `entityId` | Key for matching repeated entities. | `caregiver:url:/p/jane-doe/cc` |
| `name` | Person, business, job, or directory label. | `Jane Doe` |
| `url` | Source page. | `https://www.care.com/p/jane-doe/cc` |
| `kind` | Entity category. | `caregiver` |
| `rowType` | Same category as `kind`. | `caregiver` |
| `type` | Dataset category matching `kind`. | `caregiver` |
| `scrapedAt` | Collection timestamp. | `2026-10-24T00:00:00Z` |

#### Caregiver rows

| Field | Description | Example |
| --- | --- | --- |
| `person` | Display name and service role. | `{"name":"Jane Doe","role":"Nanny"}` |
| `address` | Available city, state, and ZIP. | `{"locality":"Chicago","region":"IL","postalCode":"60601"}` |
| `summary` | Available profile biography. | `Experience caring for children.` |
| `hourlyRateFrom` | Published starting hourly rate, when present. | `20` |
| `yearsOfExperience` | Published experience in years. | `5` |
| `leadReveal` | Contact availability; caregiver contacts are restricted. | `gated` |

#### Business rows

| Field | Description | Example |
| --- | --- | --- |
| `phones` | Published numbers; `lead`, `tracking`, and `landline` distinguish number types. | `[{"value":"+1 555 0100","type":"tracking"}]` |
| `address.street` | Published street address. | `123 Example Street` |
| `org` | Business identity. | `{"name":"Example Day Care"}` |
| `avgReviewRating` | Published average rating, when available. | `4.5` |
| `numberOfReviews` | Published review count, not review text. | `12` |

#### Job rows

| Field | Description | Example |
| --- | --- | --- |
| `title` | Job headline. | `Part-time nanny needed` |
| `description` | Available job description. | `Weekday afternoon care.` |
| `hourlyRateTo` | Upper hourly rate, when published. | `25` |
| `startDate` | Published start date, when available. | `2026-11-01` |
| `posterAnonymous` | Whether the poster is anonymous. | `true` |

#### Company/contact rows

These use `kind=company`, including HomePay contact pages.

| Field | Description | Example |
| --- | --- | --- |
| `emails` | Published company contact mailboxes. | `[{"value":"name@example.com","type":"email"}]` |
| `leadAbsences` | Reasons a contact field is missing. | `{}` |

#### Directory rows

These use `kind=seed`. Each row is a link for a separate follow-up run and is billed like any other row.

| Field | Description | Example |
| --- | --- | --- |
| `seedKind` | Kind of destination page. | `listing` |
| `vertical` | Service category. | `nannies` |
| `nextInput` | Input to use in the next run. | `{"searchType":"listings","vertical":"nannies","location":"chicago-il"}` |

### How to scrape Care.com

1. Open Care.com Scraper in Apify Console.
2. Choose `searchType` and fill the target described below.
3. Set `maxResults` to `3` for a small first run.
4. Click **Start** and wait for completion.
5. Open the dataset and download your rows.

Empty input `{}` starts an example of housekeepers in `chicago-il`, capped at three rows. Normal start and row charges apply. Supplying a `location` uses the default `listings` search; `detailUrls` takes priority and the page determines its row type. A username or business slug alone does not select another `searchType` automatically.

#### City listings

Choose `listings`, a `vertical`, and a city-state `location`, such as `chicago-il`. Use `day-care` for facilities. A ZIP code is not a location slug.

#### Caregiver profile

Use `caregiver` with a live profile in `detailUrls`, or provide `username` and the profile's `verticalCode`. Copy these from the page URL rather than guessing them.

#### Business page

Use `business` with a live `/b/l/` link, or a `businessSlug` and `location`. Brand-only `/b/` links are not supported detail pages.

#### Job detail

Use `job` with a live `/job/` URL. Job posters remain anonymous; this is not a way to obtain applicant or household contact details.

#### Job listings

Use `jobs` and the relevant `vertical`. Check the address in each returned row rather than assuming every job matches your requested city.

#### Company contacts

Use `about` for Care.com and HomePay contact information. No profile, business slug, or location is needed.

#### State directory

Use `all-states` with a service `vertical`. Its navigation rows can point to state city directories.

#### City directory

Use `all-cities` with a two-letter state in `location`, such as `il`, plus a `vertical`.

#### Service directory

Use `all-services` with a city-state `location`. Copy a row's `nextInput` into a new run and add a small `maxResults`; directory runs do not automatically collect every linked profile.

### What you can do with it

- Sort by the number of reviews to see which providers have the most reviews.
- Filter for care businesses to compare centers and agencies.
- Count providers by ZIP to compare care supply across neighborhoods.

### Why use this Care.com scraper?

- **Pay for delivered rows.** Pages that produce no dataset rows incur no row charge.
- **Reuse structured data.** Names, source URLs, and typed contact lists can feed your spreadsheet or application.
- **Keep delivered results.** A run that reaches its timeout delivers the rows collected so far and gives you a cursor to continue.
- **Inspect failures.** `ERROR_SUMMARY` records failures; `RUN_SUMMARY` records completed-run counts and warnings.
- **Use several links.** `detailUrls` accepts multiple pages, with duplicate rows removed before delivery.
- **No proxy setup.** You do not need to set up proxies.

## 中文说明

每条是一位公开的 Care.com 看护者或一家看护机构，所含信息方便比较本地看护服务。选择“看护服务”，并填写“美国城市和州代码”，例如 chicago-il。

你会得到一份文件，每条是一位看护者或一家看护机构，来自 Care.com 公开列表和主页。你可以比较所选城市提供看护服务的个人和机构。

你可以了解他们提供的看护服务、经验和每小时起价，并通过评分和评价数进行比较。位置信息包括城市、州和邮编。看护者主页会包含页面显示的年龄、照片链接和主页链接；机构记录还会加入页面显示的街道地址和公开电话号码。

文件覆盖美国公开的看护者和看护机构，包括育儿嫂、托儿机构和养老看护服务者。

- **谁提供看护**：你可以了解看护者或机构、所提供的看护服务及经验，若页面列出语言，也会包含。
- **收费与口碑**：可比较每小时起价、星级评分、评价数，以及页面显示的受雇记录和主页标签。
- **服务地点**：你可以查看城市、州和邮编，以及机构公开的街道地址。
- **主页与照片**：你会得到页面显示的主页链接、照片链接和看护者年龄。
- **联系方式**：看护者电话和邮箱需登录查看，因此留空；机构可能公布电话，包括会注明类型的来电追踪号码。

**用法**

- 按评价数排序，查看哪些服务者获得的评价最多。
- 筛选看护机构，比较托育中心和中介机构。
- 按邮编统计服务者数量，比较各街区的看护供给。

**限制**

- 每单覆盖美国一个城市的一项服务，最多 1,000 条。
- 填写“美国城市和州代码”，不能填邮编或自由关键词。
- 结果可能包含附近城镇；若只需要一个城市，请按记录中的城市筛选。
- 不含招聘帖、求职申请、评价正文和仅会员可见的页面。

## Input parameters

All 15 parameters of the Apify Actor `lentic_clockss/care-scraper` (from its input schema).

| Parameter | Title | Type | Default / allowed | What it does |
|---|---|---|---|---|
| `searchType` | Search type | string | default `"listings"`; one of `listings`, `caregiver`, `business`, `job`, `jobs`, `about`, `all-states`, `all-cities`, `all-services`, `search`, `map`, `login`, `en-gb`, `en-ca`, `en-au` | Choose listings, caregiver, business, job, jobs, about, all-states, all-cities, or all-services. Directory types return navigation rows with nextInput for a separate run; options marked not available return no supported results. |
| `vertical` | Service category | string | default `"housekeepers"`; one of `housekeepers`, `babysitters`, `nannies`, `tutors`, `senior-care`, `pet-sitters`, `overnight-babysitters`, `special-needs`, `day-care`, `preschools`, `nanny-agencies`, `family-day-care`, `child-care-centers`, `child-care`, `all-services` | Service category, such as housekeepers, nannies, tutors, senior-care, pet-sitters, or day-care. Use all-services with searchType=all-services to collect directory links. |
| `location` | City slug | string | — | Use a city-state slug such as chicago-il, or a two-letter state for all-cities, not a ZIP code. Empty input starts a small housekeeper example in chicago-il. |
| `detailUrls` | Detail URLs | array | — | HTTPS Care.com profile (/p/), business (/b/l/), or job (/job/) links, used before other targets. Each link is an input for the row limit; links from other websites are rejected. |
| `maxResults` | Max results per input | integer | default `50`; 1–1000 | Maximum rows per detail URL, or for the selected location without URL inputs; default 50, maximum 1000, counting all row types. Your maximum total charge limits the run; Free Apify plan limits are 200 rows per run and 10 runs of this Actor. |
| `city` | City name | string | — | Alternative city name, used with state. Explicitly set location to an empty string when using this field; omitting location currently retains chicago-il. |
| `state` | State code | string | default `""` | Two-letter US state code used with city. For all-cities, put the state code in location. |
| `username` | Caregiver username | string | — | Caregiver username copied from a /p/ URL. Use with searchType=caregiver and verticalCode when detailUrls is empty. |
| `verticalCode` | Profile vertical code | string | default `""` | Profile service code copied from the last part of a /p/ URL, such as cc, sc, hk, or tu. Use with username for a caregiver profile. |
| `businessSlug` | Business slug | string | — | Business identifier from a /b/l/ URL. Use with searchType=business and location when detailUrls is empty. |
| `market` | Market | string | default `"us"`; one of `us`, `gb`, `ca`, `au` | United States only. The UK, Canada, and Australia choices are not available. |
| `enrichDetails` | Enrich details | boolean | default `true` | Add available profile ZIP codes and business phones or street addresses to listing rows. Enabled by default; unnamed listings may still need detail pages to obtain a name when this is off. |
| `maxPages` | Max pages | integer | 1–51 | Optional upper page bound, from 1 to 51. Omit to page automatically until the row limit or the last page. |
| `workerBaseUrl` | Developer testing option | string | — | Leave empty. Used only by the developer for testing. |
| `cursor` | Continue from cursor | string | — | Continue a run that stopped at its time limit or was aborted gracefully: paste RUN_SUMMARY.nextCursor from that run and keep the rest of the input the same. A cursor works once and is valid for 6 hours. Usually leave empty. |

### Example input

**Example input**

```json
{
  "searchType": "listings",
  "vertical": "nannies",
  "location": "chicago-il",
  "maxResults": 3
}
```

**Example input**

```json
{
  "searchType": "caregiver",
  "detailUrls": [
    "https://www.care.com/p/jane-doe/cc"
  ],
  "maxResults": 1
}
```

**Example input**

```json
{
  "searchType": "business",
  "detailUrls": [
    "https://www.care.com/b/l/example-day-care/chicago-il"
  ],
  "maxResults": 1
}
```

## Output fields

| Field | Type | Title | Description |
|---|---|---|---|
| `id` | string |  |  |
| `name` | string |  |  |
| `url` | string |  |  |
| `type` | string |  |  |
| `kind` | string \| null |  |  |
| `rowType` | string \| null |  |  |
| `entityId` | string \| null |  |  |
| `seedKind` | string \| null |  |  |
| `nextInput` | object \| null |  |  |
| `vertical` | string \| null |  |  |
| `phones` | array |  |  |
| `emails` | array |  |  |
| `address` | object |  |  |
| `person` | object |  |  |
| `org` | object \| null |  |  |
| `leadSource` | string \| null |  |  |
| `leadReveal` | string \| null |  |  |
| `leadAbsences` | object |  |  |

## Sample preview

All 3 rows of the free sample, one column per line; personal contact columns removed and emails masked. [Full sample CSV](https://shop.opendata.best/samples/care-com-caregivers.csv)

| Column | Row 1 | Row 2 | Row 3 |
|---|---|---|---|
| `id` | (hidden in sample)/cc | (hidden in sample)/cc | (hidden in sample)/cc |
| `kind` | caregiver | caregiver | caregiver |
| `name` | (hidden in sample) | (hidden in sample) | (hidden in sample) |
| `title` | College Educated Nanny | Full-Time Nanny | Full-Time Nanny/Assistant/House Manager |
| `url` | (hidden in sample) | (hidden in sample) | (hidden in sample) |
| `username` | (hidden in sample) | (hidden in sample) | (hidden in sample) |
| `verticalCode` | cc | cc | cc |
| `vertical` | nannies | nannies | nannies |
| `location` | chicago-il | chicago-il | chicago-il |
| `city` | Chicago | Chicago | Chicago |
| `state` | IL | IL | IL |
| `summary` | I have many years of professional teaching, tutoring and nanny experience for c… | I worked as a preschool teacher with the public schools for 5 years. I also hav… | My experience ranges from infants to school aged children. I am open to being i… |
| `hourlyRateFrom` | 50 | 22 | 35 |
| `currency` | USD | USD | USD |
| `yearsOfExperience` | 10 | 4 | 10 |
| `avgReviewRating` | 4.809523582458496 | 3.142857074737549 | 5 |
| `numberOfReviews` | 21 | 7 | 3 |
| `hiredTimes` | 21 | 3 | 3 |
| `hasCareCheck` | true | true | true |
| `backgroundChecked` | true | true | true |
| `source` | care.com | care.com | care.com |
| `channel` | graphql-list | graphql-list | graphql-list |
| `sourceLayer` | detail | detail | detail |
| `scrapedAt` | 2026-11-27T01:14:08.626695+00:00 | 2026-11-27T01:14:08.626695+00:00 | 2026-11-27T01:14:08.626695+00:00 |
| `listUrl` | https://www.care.com/nannies/chicago-il | https://www.care.com/nannies/chicago-il | https://www.care.com/nannies/chicago-il |
| `address` | (hidden in sample) | (hidden in sample) | (hidden in sample) |
| `geo` | {"lat":null,"lng":null} | {"lat":null,"lng":null} | {"lat":null,"lng":null} |
| `org` | {"name":null} | {"name":null} | {"name":null} |
| `web` | {"website":null,"socials":[]} | {"website":null,"socials":[]} | {"website":null,"socials":[]} |
| `leadSource` | detail | detail | detail |
| `leadReveal` | gated | gated | gated |
| `leadAbsences` | {"phones":"gated (contact sits behind Join to contact; the page has no show-pho… | {"phones":"gated (contact sits behind Join to contact; the page has no show-pho… | {"phones":"gated (contact sits behind Join to contact; the page has no show-pho… |
| `graphqlMemberId` | (hidden in sample) | (hidden in sample) | (hidden in sample) |
| `firstName` | (hidden in sample) | (hidden in sample) | (hidden in sample) |
| `postalCode` |  |  |  |
| `hiResImageUrl` |  |  |  |
| `imageUrl` | (hidden in sample) | (hidden in sample) | (hidden in sample) |
| `languages` | ["ENGLISH","SPANISH"] | ["ENGLISH"] | ["ENGLISH"] |
| `isPremium` | true | false | false |
| `age` | 49 | 45 | 33 |
| `memberId` | (hidden in sample) | (hidden in sample) | (hidden in sample) |
| `badges` | ["BACKGROUND_CHECK","PREMIUM","VACCINATED"] | ["BACKGROUND_CHECK"] | ["BACKGROUND_CHECK","VACCINATED"] |
| `detailUrl` | (hidden in sample) | (hidden in sample) | (hidden in sample) |
| `rowType` | caregiver | caregiver | caregiver |
| `entityId` | caregiver:graphqlMemberId:(hidden in sample) | caregiver:graphqlMemberId:(hidden in sample) | caregiver:graphqlMemberId:(hidden in sample) |
| `addressCheck` | {"status":"ok","precision":"postal","countryCode":"US","reference":{"postal":{"… | {"status":"ok","precision":"postal","countryCode":"US","reference":{"postal":{"… | {"status":"ok","precision":"postal","countryCode":"US","reference":{"postal":{"… |

Caregiver rows carry no phone or email; business rows show a phone only where Care.com publishes one. The sample hides identifying details included when public.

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
Use the OpenData MCP server to collect Care.com Caregivers & Care Businesses data. Request: Care service: Nannies; US city and state code: chicago-il. Return up to 20 rows (one row per entity) as a table with these columns: id, kind, name, title, url, username, verticalCode, vertical, location, city. Tell me how many rows were delivered and what they cost before showing them.
```

**Prompt to analyse the CSV**

```text
I attached a CSV export of Care.com Caregivers & Care Businesses (46 columns, one row per entity). Sort by the number of reviews to see which providers have the most reviews. Filter for care businesses to compare centers and agencies. Count providers by ZIP to compare care supply across neighborhoods. Use only the values in the file and point out empty columns instead of guessing. Note: Caregiver rows carry no phone or email; business rows show a phone only where Care.com publishes one. The sample hides identifying details included when public.
```

## n8n, Clay and Make

All three run `lentic_clockss/care-scraper` with your Apify token; cap spending with `maxTotalChargeUsd`.

**Apify API**

```bash
curl -X POST "https://api.apify.com/v2/acts/lentic_clockss~care-scraper/run-sync-get-dataset-items?maxTotalChargeUsd=1" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"searchType": "listings", "vertical": "nannies", "location": "chicago-il", "maxResults": 3}'
```

**n8n**: Apify node ([integration docs](https://docs.apify.com/platform/integrations/n8n)) → *Run an Actor and get dataset* → Actor `lentic_clockss/care-scraper` → paste the example input. Or the [n8n-nodes-opendata-actors](https://github.com/kaneliu120/n8n-nodes-opendata-actors) community node with *Max Total Charge (USD)* (`maxTotalChargeUsd`, default $1).

**Clay**: *Run Apify Actor* ([Clay × Apify](https://www.clay.com/integrations/data-provider/apify)); replace the `{{…}}` placeholder with a column reference.

```json
{
  "actorId": "lentic_clockss/care-scraper",
  "input": {
    "searchType": "listings",
    "vertical": "nannies",
    "location": "{{City slug}}",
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

### How much does it cost to scrape Care.com?

The Actor uses pay-per-event pricing. Platform usage is included in these prices.

| Apify plan | Start event | Price per row | Price per 1,000 rows |
| --- | --- | --- | --- |
| Free | $0.005 | $0.003 | $3.00 |
| Starter | $0.005 | $0.0027 | $2.70 |
| Scale | $0.005 | $0.0024 | $2.40 |
| Business | $0.005 | $0.0021 | $2.10 |
| Platinum | $0.005 | $0.0021 | $2.10 |
| Diamond | $0.005 | $0.0021 | $2.10 |

Actor start is charged per GB of memory, with at least one event. At the default **512 MB**, a start costs **$0.005**. Higher plan tiers have the same row price as Business.

- `maxResults` applies per detail URL, or to the selected location without a URL list. Its default is `50`, its maximum `1000`.
- Caregiver, business, job, company, and directory rows all count toward the limit and use the same row price.
- Free Apify plan runs are capped at 200 rows, with 10 runs of this Actor under its free-plan limits.
- Set **Maximum cost per run** in run options (`maxTotalChargeUsd` in the API) to limit whole-run spending.
- The Apify Free plan includes **$5.00** in monthly usage credit (about **1,666 rows** at `$0.003` per row across Free-plan runs capped at 200 rows per run).

Example: one run at 512 MB delivering 10 rows on the Free plan costs `10 × $0.003 + $0.005 = $0.035`. With zero rows only the start fee applies.

### Limitations

- One order covers up to 1,000 rows for one service and city in the United States.
- Enter a US city and state code, not a ZIP code or free-text keywords.
- Results can include nearby towns, so filter by the listed city if you need one city only.
- Job posts, applications, review text and member-only pages are not included.

- US coverage only. UK, Canada, and Australia options are unavailable.
- No login-only contacts, applications, or review-text collection.
- A supported page can disappear, return no matches, or omit fields.
- Detail enrichment is enabled by default but cannot guarantee a ZIP, phone, or street. Turning it off can leave fewer optional fields; unnamed listings may still need a detail page to obtain a name.
- Directory rows are navigation links, not verified counts of caregivers or businesses.
- Large requested totals, exact city coverage, and successful completion of every run are not guaranteed.
- A plain (not graceful) abort stops the run immediately and delivers nothing.

## FAQ

**What information is in the Care.com caregivers file?**

Each row describes a caregiver or care business and the care they offer. You can compare experience, starting hourly rates, star ratings and review counts. Location details include the city, state and ZIP, plus business street addresses where published. Caregiver profiles include names, ages, photo links and profile links where shown. Caregiver phones and emails stay empty; business phones appear only where published. The sample on this page shows the exact column names.

**Can I search Care.com by ZIP code, or only by city?**

Only by city. Pick a Care service from the list, such as Nannies, Babysitters, Senior care, Pet sitters, Tutors, Day care centers, Preschools or Nanny agencies, and enter the US city and state code as city-state, for example chicago-il or austin-tx. ZIP codes and free keywords are not accepted. Listings can include nearby towns, so filter by the listed city when you need one city only.

**How many Care.com rows can I order, and are caregiver phones included?**

One order holds up to 1,000 rows for one service and city. Caregivers are private individuals, so their phones and emails are not public and stay empty. Businesses may show a phone, which can be a call-tracking number, so check its type. Only US listings are covered; job posts, review text and anything behind a Care.com login are not included.

**How do I compare nanny supply between two US cities on Care.com?**

Order Nannies for chicago-il and a second order for another city, such as austin-tx. Each file shows experience, star ratings and review counts, so you can compare the two cities. Count caregivers by ZIP to see where providers cluster in each city.

**How soon will my Care.com listings file be ready?**

Most Care.com orders arrive within 24–48 hours of payment and at the latest within 72 hours. Listings and profiles are read after you order, so ratings and review counts are those shown then. If the city has fewer listings for the service than the rows you paid for, the amount for the missing rows is credited to your account balance automatically. Download the CSV from your order page.

**Is it legal to scrape Care.com?**

Public availability does not remove legal obligations. You are responsible for complying with the site's terms and data-protection law, including a lawful basis to process personal data. This Actor is not affiliated with Care.com.

**Why did my run end as ABORTED?**

Runs no longer pause as ABORTED when the timeout is too short; they end SUCCEEDED with partial results, as described above. ABORTED means the run was aborted. Use Abort gracefully to keep the rows collected so far and get a cursor.

**How many results can I get?**

Request 1 – 1000 rows per input. Listings page automatically up to the row limit; maxPages stops earlier. Source data, free-plan limits, and spending cap can reduce delivery.

**Why are some fields empty?**

Pages expose different information. Caregiver phones and emails are restricted, job posters are anonymous, and directory rows have no contacts. leadAbsences explains missing fields.

**Why do `leadAbsences` reasons look different from earlier runs?**

From November 2026 the reasons are English codes; earlier runs returned Chinese-language labels. If you filter on the old labels, switch to the new codes. Use kind and sourceLayer to tell the rows apart. Rows and fields Earlier label contains (JSON-escaped) New value Caregiver phones and emails "\u95f8\u95e8\u9501" gated ( ) Other caregiver, business and job fields with sourceLayer search "\u672c\u7ad9\u65e0" , "\u672a\u9a8c\u8bc1" , "\u5217\u8868\u5361\u65e0" , "\u4e2a\u4eba\u770b\u62a4\u4eba" or "\u53d1\u5e16\u4eba\u533f\u540d" not_on_list_page ( ) The same fields with sourceLayer detail (caregiver profile, job post) or entity (business page) The same labels not_verified ( ) Company/contact rows ( sourceLayer contact ) "\u672c\u7ad9\u65e0" or "\u516c\u53f8\u95e8\u724c" not_verified ( ) Directory rows with sourceLayer taxonomy , key lead "\u79cd\u5b50\u884c" not_collected ( ) Directory rows with sourceLayer baked no leadAbsences field unchanged example: not_verified (no poster name parsed from the job post; posts are shown anonymously) . not_verified means the Actor did not read that field from the page, not that the contact does not exist. Enriched rows that have an email no longer keep an emails reason.

**Can I get caregiver mobile numbers?**

No. Public caregiver rows do not provide those contacts. Business and company pages can expose published phone numbers, but not every number is a direct line: check each phone's type .

**Can I search by ZIP or keyword?**

No. Use a service vertical and city-state location , or live detail links. The search , map , and login choices are unavailable.

## Related local business sources

- [AlloVoisins Providers | Ratings, SIRET & Registry Data](allovoisins-com.md)
- [Angi Contractors | Ratings, Review Counts & Award Flags](angi-com.md)
- [Google Maps US Businesses | Phones, Websites & Ratings](google-maps-scraper.md)
- [HomeStars Contractors | Ratings, Phones & Websites](homestars-com.md)
- [Jiffy Home-Service Pros | Ranks, Ratings & Contacts](jiffyondemand-com.md)
- [TaskRabbit Featured Taskers | Ratings, Tasks & Badges](taskrabbit-com.md)
- [US Building Permits & Licenses | Cost, Contractor & Status](us-permits-licenses.md)
- [Yelp Business Leads | Ratings, Phones & Addresses by City](yelp-com.md)

_Generated 2026-11-30 from the live shop catalog, the Actor schemas and README, and the channel configs. Every link returned HTTP 200 when generated._
