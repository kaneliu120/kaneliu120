# Stealth Web Scraper - HTML, Text & Contact Data

Data quality & web tools / 数据质量与网页工具 · Source: pages and data you supply · Full web page: [https://kaneliu120.github.io/datasets/stealth-web/](https://kaneliu120.github.io/datasets/stealth-web/)

Extract readable text, rendered HTML, CSS-selected fields, and public contact details (phones, emails, addresses, and social links) from public web URLs. Export structured JSON, CSV, or Excel for page monitoring, APIs, and AI agents via MCP.

| | |
|---|---|
| Coverage | Extract readable text, rendered HTML, CSS-selected fields, and public contact details (phones, emails, addresses, and social links) from public web URLs. Export structured JSON, CSV, or Excel for page monitoring, APIs, and AI agents via MCP. |
| Collection modes | Fetch pages and select fields |
| Row contract | 1 row = 1 entity. Extract readable text, rendered HTML, CSS-selected fields, and public contact details (phones, emails, addresses, and social links) from public web URLs. |
| Output fields | 19 documented |

## Where to get it

| Channel | Link |
|---|---|
| Apify Store | [Apify Actor stealth-web-scraper](https://apify.com/lentic_clockss/stealth-web-scraper) |
| n8n | [n8n-nodes-opendata-actors (OpenData Catalog node, source stealth-web)](https://www.npmjs.com/package/n8n-nodes-opendata-actors) |
| Wiki | [Encyclopedia article for this Actor / Worker](https://kaneliu120.github.io/wiki/actors/stealth-web/) |
| Wiki | [Directory of all public Apify Actors and Workers](https://kaneliu120.github.io/wiki/apify-actors/) |
| Hugging Face | [Product documentation on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/products/stealth-web.md) |
| Web page | [https://kaneliu120.github.io/datasets/stealth-web/](https://kaneliu120.github.io/datasets/stealth-web/) |

## Overview

### What does Stealth Web Scraper do?

Stealth Web Scraper collects the public HTTP or HTTPS pages you supply in `urls`. It is a general page scraper, not a search engine or a site-specific catalog. Use it for page content, business contact pages or scheduled comparisons of the same URLs.

- **Fetch pages:** enter up to 40 URLs. Duplicate URLs are removed after validation, keeping the first occurrence.
- **Choose content:** `outputFormat` returns `text`, `html` or `both`.
- **Select fields:** `extractSelectors` adds named values to the same page row.
- **Read contact details:** available contact attributes are included automatically, not as separately billed rows. There is no contact add-on switch.

The Actor has one URL-fetching mode and no fixed country catalog. `proxyCountry` is an optional country hint, not a guarantee that a regional page is accessible. It does not translate content or follow links to find more pages.

### What data can you extract with Stealth Web Scraper?

#### Successful page rows

| Field | Description | Example |
| --- | --- | --- |
| `rowType` | Identifies a page row. | `page` |
| `id` | Validated requested URL used as the row identity. | `https://example.com` |
| `url` | URL associated with the requested page. | `https://example.com` |
| `title` | Page title, or heading when no title is found. | `Example Domain` |
| `statusCode` | HTTP status of the page result. | `200` |
| `blocked` | Whether the page was blocked. Successful rows are not blocked. | `false` |
| `text` | Readable page text when requested. | `Example Domain...` |
| `html` | Rendered HTML when requested. | `<h1>Example Domain</h1>` |
| `extracted` | Values named by your CSS selector map. | `{"heading":"Example Domain"}` |
| `waitSelectorSatisfied` | Whether the required selector appeared, when supplied. | `true` |
| `dataQuality` | Quality of the delivered content. | `ok` or `partial` |
| `phones` | Phone attributes, including type and normalized number when available. | `[{"value":"+1 555 0100","type":"voice"}]` |
| `emails` | Email attributes found on the page. | `[{"value":"name@example.com","type":"public"}]` |
| `address.street` | Street text, including a house number when shown. | `123 Example Street` |
| `address.unit` | Explicit suite or apartment marker, not the house number. | `Suite 100` |
| `address.locality` | City or locality when identifiable. | `Example City` |
| `org.name` | Organization name when identifiable. | `Example Company` |
| `web.socials` | Social profile URLs found on the page. | `[]` |
| `geo` | Latitude and longitude when present in the source. | `{}` when absent |
| `person` | Explicit person details when available. | `{}` when absent |
| `leadAbsences` | Reasons contact attributes could not be extracted. | `{"phones":{"reason":"not_extracted","surface":"https://example.com"}}` |
| `htmlTruncated` | HTML was shortened. | `true` |
| `textTruncated` | Text was shortened. | `true` |
| `extractedTruncated` | Selector values were shortened. | `true` |
| `scrapedAt` | Collection timestamp. | `2026-10-24T08:00:00+00:00` |

#### Failed page rows

These go to the separate `failures` dataset and are not charged as successful rows.

| Field | Description | Example |
| --- | --- | --- |
| `url` | Page that failed or could not be delivered. | `https://example.com/missing` |
| `reason` | Failure or delivery-limit reason. | `charge_limit_reached` |
| `statusCode` | HTTP status when available. | `404` |
| `blocked` | Whether access was blocked, when known. | `true` |

### How to use Stealth Web Scraper

1. Open Stealth Web Scraper in Apify Console. A free Apify account is enough to try it.
2. Enter one public page in `urls`. Leave the advanced options unchanged.
3. Set `maxResults` to `1` for the example. Each URL produces at most one row; use fewer URLs to make the run smaller.
4. Set your maximum run cost, click **Start**, and wait for completion.
5. Open the default dataset and download JSON, CSV or Excel, or read the rows through the API.

Empty input runs an example on `https://example.com`, `https://example.org` and `https://example.net`, at most three rows. Normal start and row prices apply; supplying `urls` replaces the example targets.

#### Fetch pages and select fields

Set `extractSelectors` when you need specific elements. A selector matching one element returns a single value; multiple matches return a list. Values prefer the element's `content`, `href`, `src` or `value` attribute, then its text. Missing values may be omitted from the delivered row.

Use `waitForSelector` when a particular element must appear. If it does not appear, the page goes to the failures dataset instead of being billed as a successful row.

### Why use Stealth Web Scraper?

- **Pay for delivered rows.** Failed pages have no row charge; the start fee is separate.
- **Keep delivered work.** Rows already written remain available if a later page fails or the run stops. A run that reaches its timeout delivers the rows collected so far and gives you a cursor to continue.
- **Combine URLs.** Supply several pages in one run without repeating duplicate inputs.
- **See missing data.** Empty attributes and `leadAbsences` distinguish missing extraction from a verified absence on the site.
- **Reuse the output.** Store page text for analysis or compare repeated runs by URL and timestamp.
- **No proxy setup.** You do not need to set up proxies for normal use.

## Input parameters

All 15 parameters of the Apify Actor `lentic_clockss/stealth-web-scraper` (from its input schema).

| Parameter | Title | Type | Default / allowed | What it does |
|---|---|---|---|---|
| `urls` | Input URLs (one row per URL) | array | — | Enter 1 to 40 full public HTTP or HTTPS URLs. Each unique URL produces at most one successful row; duplicates are removed. Empty input uses three example pages at normal prices. Private-network and localhost URLs are rejected. |
| `maxResults` | Max results per URL | integer | default `70`; 1–… | Maximum rows per input URL, default 70. Each URL produces at most one page row, so any value of 1 or more gives the same limit; reduce the number of URLs to make the whole run smaller. |
| `extractSelectors` | CSS selectors to extract | object | default `{}` | Map your field names to CSS selectors, for example {"heading":"h1","price":".price"}. Values appear in extracted; matching several elements returns a list. Leave empty for page content and available contact attributes. |
| `outputFormat` | Output format | string | default `"text"`; one of `html`, `text`, `both` | Choose whether to return rendered HTML, plain text, or both. |
| `waitForSelector` | Wait for selector | string | — | Optional CSS selector that must appear before extraction. If it is not found, the page goes to the failures dataset without a successful-row charge. |
| `maxConcurrency` | Pages processed together | integer | default `3`; 1–4 | Requested number of pages to process at the same time, from 1 to 4. The Actor may reduce this number when capacity is limited. |
| `pageTimeout` | Page timeout (seconds) | integer | default `45`; 30–120 | Page-loading allowance in seconds, from 30 to 120. This is separate from the overall run timeout, which defaults to 900 seconds. |
| `proxyGroup` | Connection preference | string | default `"RESIDENTIAL"`; one of `auto`, `RESIDENTIAL`, `BUYPROXIES94952` | Optional connection preference. Leave the default unchanged for normal use; a preference does not guarantee availability. |
| `proxyCountry` | Country hint | string | — | Optional two-letter country hint, such as us, gb or de. Leave empty to use the default location; availability varies by page. |
| `provider` | Developer testing option | string | — | Leave empty. Used only by the developer for testing. |
| `cookies` | Cookies | array | — | Optional cookie objects with name and value, plus applicable URL or domain and path fields. Use only cookies you are authorized to supply; leave empty for normal public-page runs. |
| `headers` | Extra HTTP headers | object | — | Optional object mapping request header names to string values. Leave empty unless a public page needs a specific header. |
| `gotoWaitUntil` | Page loading milestone | string | default `"domcontentloaded"`; one of `commit`, `domcontentloaded`, `load`, `networkidle` | Choose when navigation is considered ready: commit, domcontentloaded, load or networkidle. The default is domcontentloaded; waitForSelector can require a specific element. |
| `blockResources` | Block heavy resources | boolean | default `true` | Skip images, fonts and media where supported. This can reduce page loading, but may affect completeness on pages that depend on those resources. |
| `cursor` | Continue from cursor | string | — | Continue a run that stopped at its time limit or was aborted gracefully: paste RUN_SUMMARY.nextCursor from that run and keep the rest of the input the same. A cursor works once and is valid for 6 hours. Usually leave empty. |

### Example input

**Example input**

```json
{
  "urls": [
    "https://example.com"
  ],
  "maxResults": 1,
  "outputFormat": "both",
  "extractSelectors": {
    "heading": "h1"
  },
  "waitForSelector": "h1"
}
```

## Output fields

| Field | Type | Title | Description |
|---|---|---|---|
| `rowType` | — |  |  |
| `id` | — |  |  |
| `url` | — |  |  |
| `statusCode` | — |  |  |
| `blocked` | — |  |  |
| `title` | — |  |  |
| `text` | — |  |  |
| `html` | — |  |  |
| `extracted` | — |  |  |
| `waitSelectorSatisfied` | — |  |  |
| `dataQuality` | — |  |  |
| `billable` | — |  |  |
| `phones` | — |  |  |
| `emails` | — |  |  |
| `address` | — |  |  |
| `org` | — |  |  |
| `web` | — |  |  |
| `leadReveal` | — |  |  |
| `scrapedAt` | — |  |  |

## Use it from Claude and Gemini

Not on the OpenData MCP server yet; Claude and Gemini can run `lentic_clockss/stealth-web-scraper` through the [Apify MCP server](https://docs.apify.com/platform/integrations/mcp).

**Prompt to collect data**

```text
Use the OpenData MCP server to collect Stealth Web Scraper - HTML, Text & Contact Data data. Request: Example input: {"urls": ["https://example.com"], "maxResults": 1, "outputFormat": "both", "extractSelectors": {"heading": "h1"}, "waitForSelector": "h1"}. Return up to 20 rows (one row per entity) as a table with these columns: rowType, id, url, statusCode, blocked, title, text, html, extracted, waitSelectorSatisfied. Tell me how many rows were delivered and what they cost before showing them.
```

**Prompt to analyse the CSV**

```text
I attached a CSV export of Stealth Web Scraper - HTML, Text & Contact Data (19 columns, one row per entity). Summarise the main patterns in the data. Use only the values in the file and point out empty columns instead of guessing.
```

## n8n, Clay and Make

All three run `lentic_clockss/stealth-web-scraper` with your Apify token; cap spending with `maxTotalChargeUsd`.

**Apify API**

```bash
curl -X POST "https://api.apify.com/v2/acts/lentic_clockss~stealth-web-scraper/run-sync-get-dataset-items?maxTotalChargeUsd=1" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"urls": ["https://example.com"], "maxResults": 1, "outputFormat": "both", "extractSelectors": {"heading": "h1"}, "waitForSelector": "h1"}'
```

**n8n**: Apify node ([integration docs](https://docs.apify.com/platform/integrations/n8n)) → *Run an Actor and get dataset* → Actor `lentic_clockss/stealth-web-scraper` → paste the example input. Or the [n8n-nodes-opendata-actors](https://github.com/kaneliu120/n8n-nodes-opendata-actors) community node with *Max Total Charge (USD)* (`maxTotalChargeUsd`, default $1).

**Clay**: *Run Apify Actor* ([Clay × Apify](https://www.clay.com/integrations/data-provider/apify)); replace the `{{…}}` placeholder with a column reference.

```json
{
  "actorId": "lentic_clockss/stealth-web-scraper",
  "input": {
    "urls": [
      "{{Input URLs (one row per URL)}}"
    ],
    "maxResults": 1,
    "outputFormat": "both",
    "extractSelectors": {
      "heading": "h1"
    },
    "waitForSelector": "h1"
  }
}
```

**Make**: Apify *Run an Actor* ([integration docs](https://docs.apify.com/platform/integrations/make)) with *Run synchronously* → *Get Dataset Items* (`defaultDatasetId`) → Google Sheets / CRM.

## Pricing, billing and limits

- One delivered row = one billable unit on every channel. A confirmed empty result, an input error, a source failure or a timeout creates no billable rows.
- Apify: $0.005 per delivered row (Free plan) plus a $0.005 start event per GB of memory.

### How much does it cost to use Stealth Web Scraper?

The Actor uses pay-per-event pricing: a $0.005 start event plus a charge for each successful page row written to the default dataset. Platform usage is included in these prices.

| Apify plan | Price per row | Price per 1,000 rows |
| --- | --- | --- |
| Free | $0.005 | $5.00 |
| Starter | $0.0045 | $4.50 |
| Scale | $0.004 | $4.00 |
| Business | $0.0035 | $3.50 |
| Platinum | $0.0035 | $3.50 |
| Diamond | $0.0035 | $3.50 |

The start event is counted per GB of memory, with a minimum of one event. At the default **512 MB**, one start costs **$0.005**. For three successful URLs on the Free plan, the example is `3 × $0.005 + $0.005 = $0.020`.

- Each unique URL yields at most one row. `maxResults` defaults to `70`, but does not create more rows or cap the number of supplied URLs.
- This Actor accepts at most **40 URLs per run**, on every plan. It does not split requests into 70-row batches.
- Free-plan users are limited to **5 runs and 40 URLs per run** by this Actor. The smaller 40-URL limit applies here, not a generic 200-row allowance.
- **Maximum cost per run** (`maxTotalChargeUsd` in the API) limits delivery across the run. The Actor stops delivering additional billable rows when the available charge allowance is exhausted.

### Limitations


- Public pages only; login-only dashboards and complex interactive workflows are not supported use cases.
- Success and country-specific availability vary by page. Test one representative URL before a larger run.
- No automatic pagination, link crawling or separate product/review rows.
- No guaranteed phone, email, address or person details for every URL.
- Localhost, private-network and other non-public addresses are rejected.
- Large content can be shortened, and resource blocking can affect page completeness.
- A dedicated site scraper may be more suitable when you need site-specific structured fields.
- A plain (not graceful) abort stops the run immediately and delivers nothing.

## FAQ

**Is it legal to scrape public pages?**

Public availability does not remove your responsibilities. Check the site's terms and applicable data protection law. Collecting or using personal data requires a lawful basis; only process information you are entitled to use.

**Why did my run end as ABORTED?**

Runs no longer pause as ABORTED when the timeout is too short; they end SUCCEEDED with partial results, as described above. ABORTED means the run was aborted. Use Abort gracefully to keep the rows collected so far and get a cursor.

**How many results can I get?**

At most one successful row for each of up to 40 unique URLs per run, subject to the cost allowance. Duplicates and failed pages do not add successful rows. Free-plan users have a five-run allowance.

**Why are some fields empty?**

The page may not show the value, extraction may be ambiguous, or a selector may not match. leadAbsences explains contact gaps. Missing scalar values can be omitted from dataset rows; not_extracted does not prove the site lacks the information.

**Why do `leadAbsences` reasons look different from earlier runs?**

From November 2026 the reasons are English codes; earlier runs returned Chinese-language labels with the same meaning. If you filter on the old labels, switch to the new codes: Earlier label (JSON-escaped) Meaning New value "\u672a\u63d0\u53d6\u5230" Not found in the page not_extracted "\u6765\u6e90\u5b9e\u4f53\u4e0d\u660e\u786e" Several candidate entities, none clearly primary ( address.street , geo , person , org ) not_extracted (source entity is ambiguous) "\u63d0\u53d6\u5931\u8d25" Contact extraction failed on the fetched page (every entry except address.unit ) not_extracted (extraction failed) Only reason changed; entries keep their shape. None of these codes means the site lacks the value.

**Does it find contact pages automatically?**

No. Supply the contact page URL yourself. It does not follow contact links or submit contact forms. Contact attributes belong to the supplied page, not a complete company profile.

**Can I extract prices or links?**

Yes, when they are present and your CSS selectors match. Put your chosen names in extractSelectors . This does not automatically produce one row per product or review on a listing page.

**Am I charged for failed pages?**

There is no successful-row charge for a failed page or a missing required selector. Check the failures dataset. The run start fee still applies.

**Why is page content shortened?**

Compact row JSON is limited to 250,000 bytes. HTML, text, selector values and contact lists may be shortened. Check the truncation flags; htmlChars and textChars record original lengths when present. Contact lists contain at most 50 entries, with totals when capped.

## Related data quality & web tools sources

- [Email Risk Validator - Bulk Email Checker & MX Signals](email-risk-validator.md)
- [Phone Number Validator - Bulk Format & Carrier Lookup](phone-number-intelligence.md)

_Generated 2026-11-30 from the live shop catalog, the Actor schemas and README, and the channel configs. Every link returned HTTP 200 when generated._
