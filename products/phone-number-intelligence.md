# Phone Number Validator - Bulk Format & Carrier Lookup

Data quality & web tools / 数据质量与网页工具 · Source: pages and data you supply · Full web page: [https://kaneliu120.github.io/datasets/phone-number-intelligence/](https://kaneliu120.github.io/datasets/phone-number-intelligence/)

Bulk phone number validation API for CRM and lead lists. Normalize to E.164; return country, line type, carrier, location, and timezone. Format checks only — not live reachability, ownership, or OTP verification.

| | |
|---|---|
| Coverage | Bulk phone number validation API for CRM and lead lists. Normalize to E.164; return country, line type, carrier, location, and timezone. Format checks only — not live reachability, ownership, or OTP verification. |
| Collection modes | Batch validation |
| Row contract | 1 row = 1 entity. Bulk phone number validation API for CRM and lead lists. |
| Output fields | 22 documented |

## Where to get it

| Channel | Link |
|---|---|
| Apify Store | [Apify Actor phone-number-intelligence](https://apify.com/lentic_clockss/phone-number-intelligence) |
| n8n | [n8n-nodes-opendata-actors (OpenData Catalog node, source phone-number-intelligence)](https://www.npmjs.com/package/n8n-nodes-opendata-actors) |
| Wiki | [Encyclopedia article for this Actor / Worker](https://kaneliu120.github.io/wiki/actors/phone-number-intelligence/) |
| Wiki | [Directory of all public Apify Actors and Workers](https://kaneliu120.github.io/wiki/apify-actors/) |
| Hugging Face | [Product documentation on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/products/phone-number-intelligence.md) |
| Web page | [https://kaneliu120.github.io/datasets/phone-number-intelligence/](https://kaneliu120.github.io/datasets/phone-number-intelligence/) |

## Overview

### What does Phone Number Validator do?

Phone Number Validator turns a list of raw phone strings into a structured dataset of phone intelligence rows. You paste numbers from any country, optionally set a default region for numbers without a `+` country prefix, and the Actor returns one row per number with the checks it ran.

- **Bulk validation**: accepts up to 100,000 numbers per run and writes one dataset row per number, in input order.
- **Normalization**: E.164, international and national display formats for every parseable number.
- **Enrichment** (`includeCarrier`, `includeGeocoding`, `includeTimezone`): original carrier metadata, geographic description and timezones for the number range. All three are on by default.
- **Limits and dedupe**: `maxResults` caps the number of rows written; `dedupe` skips later numbers that normalize to an E.164 already delivered.
- **Clear reporting**: every run writes `INPUT_ECHO` and `RUN_SUMMARY` records to the key-value store, and a failed input writes `ERROR_SUMMARY`.

No external phone API key, account or local setup is needed to run the Actor on Apify.

### What data can you get from Phone Number Validator?

Fields follow what the numbering plan publishes. A value that cannot be determined stays empty or `null`; nothing is guessed.

| Field | Description | Example |
| --- | --- | --- |
| `input` | Original phone string you supplied | `+1 555 0100` |
| `inputIndex` | Zero-based index in `phoneNumbers` | `0` |
| `possible` | Length and structure could be a phone number | `true` |
| `validNumberPlan` | Matches the numbering-plan metadata | `true` |
| `valid` | Compatibility alias equal to `validNumberPlan` | `true` |
| `normalizedE164` | Canonical E.164 form when parse succeeded | `+15550100` |
| `phoneNumberE164` | Same value as `normalizedE164` (alias) | `+15550100` |
| `international` | International display format | `+1 555-0100` |
| `national` | National display format | `(555) 010-0100` |
| `countryCallingCode` | Country calling code | `1` |
| `regionCode` | ISO region for the number | `US` |
| `numberType` | Line type: `MOBILE`, `FIXED_LINE`, `VOIP`, `TOLL_FREE`, `FIXED_LINE_OR_MOBILE` and more | `FIXED_LINE_OR_MOBILE` |
| `originalCarrier` | Carrier the range was originally assigned to | `Example Carrier` |
| `carrierSource` | Where the carrier value came from | `number-range metadata` |
| `isLiveCarrierLookup` | Whether a live carrier lookup ran (always `false`) | `false` |
| `geographicDescription` | Geography of the number range | `Washington D.C.` |
| `timezones` | Possible timezones for the range | `["America/New_York"]` |
| `metadataVersion` | Version of the numbering metadata used | `v8.13.x` |
| `liveReachabilityChecked` | Whether live reachability was checked (always `false`) | `false` |
| `ownershipVerified` | Whether ownership was verified (always `false`) | `false` |
| `error` | Structured message for an unparseable row | `null` |
| `errorCode` | Machine-readable error code | `null` |

Every run also writes a `RUN_SUMMARY` record (counts, limits, finish time) to the key-value store. A failed input writes `ERROR_SUMMARY` instead.

### How to use Phone Number Validator

1. Open Phone Number Validator in Apify Console (a free Apify account is enough to try it).
2. Paste phone numbers into `phoneNumbers`, one per line. Prefer `+` country codes when you have them.
3. Set `defaultRegion` (for example `US`) if some numbers are in national format without a prefix.
4. Keep `maxResults` small, for example `5`, for a first run.
5. Click **Start** and wait for the run to finish.
6. Download the dataset as JSON, CSV or Excel, or read it through the API.

`phoneNumbers` is required: an empty input fails at once with an `InputValidationError` message naming the field to fix, before any row is charged. The input form prefills two sample numbers so you can see the shape of a working request.

#### Batch validation

Enter any list in `phoneNumbers` — mixed formats are fine (`+1 555 0100`, `(555) 010-0101`, `020 7946 0958`). Each number is one input row and produces at most one output row. Numbers that cannot be parsed still produce a row with `error` and `errorCode` set, so the dataset stays aligned with your input order unless `dedupe` removes duplicates.

### Why use this Phone Number validator?

- **Pay per row.** You pay for rows written to the dataset, not for numbers tried.
- **Every input gets a row.** Even an unparseable string produces a row with `error` and `errorCode`, so results stay aligned with your list.
- **Clear errors.** A malformed input stops the run with a message naming the field and the fix; nothing is charged beyond the start event.
- **No made-up data.** A field that cannot be derived from the numbering plan stays empty instead of being filled with a guess.
- **Honest scope.** Rows state plainly that live reachability and ownership were not checked, so downstream tools never over-read the result.
- **No setup.** You do not need proxies, an external phone API key or any local software.

## Input parameters

All 7 parameters of the Apify Actor `lentic_clockss/phone-number-intelligence` (from its input schema).

| Parameter | Title | Type | Default / allowed | What it does |
|---|---|---|---|---|
| `phoneNumbers` (required) | Phone numbers | array | — | Phone numbers to parse and validate. Prefer E.164 (+countrycode...). For national formats without '+', set defaultRegion. Schema allows up to 100,000; recommended batches are 100–5,000 for Console UX. |
| `defaultRegion` | Default region (ISO alpha-2) | string | — | Used when a number has no international prefix (no '+'). Example: US, GB, AU, DE. Leave empty if all numbers are E.164. |
| `maxResults` | Max results | integer | default `1000`; 1–100000 | Maximum number of output rows to write. Free-plan users are capped at 1,000. |
| `includeCarrier` | Include original carrier metadata | boolean | default `true` | When true, include originalCarrier from libphonenumber number-range metadata. This is NOT a live HLR / current-carrier lookup (portability may differ). |
| `includeGeocoding` | Include geographic description | boolean | default `true` | When true, include geographicDescription for the number range (not GPS / user location). |
| `includeTimezone` | Include timezones | boolean | default `true` | When true, include possible timezones for the number range. |
| `dedupe` | Dedupe by E.164 | boolean | default `false` | When true, skip later duplicates that normalize to the same E.164. inputIndex still reflects the first kept occurrence. |

### Example input

**Example input**

```json
{
  "phoneNumbers": [
    "+1 555 0100",
    "+44 20 7946 0958",
    "(415) 555-2671"
  ],
  "defaultRegion": "US",
  "maxResults": 5
}
```

**Example input**

```json
{
  "phoneNumbers": [
    "+1 555 0100",
    "+1-555-0100",
    "+49 30 555010"
  ],
  "defaultRegion": "US",
  "maxResults": 10,
  "dedupe": true
}
```

## Output fields

| Field | Type | Title | Description |
|---|---|---|---|
| `input` | string \| null | Input | Original phone string supplied by the user. |
| `inputIndex` | integer \| null | Input index | Zero-based index in the phoneNumbers array. |
| `possible` | boolean \| null | Possible | Length/structure could be a phone number (is_possible_number). |
| `validNumberPlan` | boolean \| null | Valid number plan | Matches libphonenumber numbering-plan metadata. Does NOT mean the number is assigned, online, or owned by the submitter. |
| `valid` | boolean \| null | Valid (alias) | Compatibility alias equal to validNumberPlan. Not live reachability. |
| `normalizedE164` | string \| null | E.164 | Canonical E.164 form when parse succeeded. |
| `phoneNumberE164` | string \| null | E.164 (alias) | Same as normalizedE164 for competitor field compatibility. |
| `international` | string \| null | International format |  |
| `national` | string \| null | National format |  |
| `countryCallingCode` | integer \| null | Country calling code |  |
| `regionCode` | string \| null | Region code | ISO region for the number when known. |
| `numberType` | string \| null | Number type | MOBILE, FIXED_LINE, VOIP, TOLL_FREE, etc. |
| `originalCarrier` | string \| null | Original carrier | Original number-range carrier metadata — not necessarily the current post-portability carrier. |
| `carrierSource` | string \| null | Carrier source |  |
| `isLiveCarrierLookup` | boolean \| null | Live carrier lookup |  |
| `geographicDescription` | string \| null | Geographic description | Offline number-range geography, not user GPS location. |
| `timezones` | array | Timezones |  |
| `metadataVersion` | string \| null | Metadata version |  |
| `liveReachabilityChecked` | boolean \| null | Live reachability checked |  |
| `ownershipVerified` | boolean \| null | Ownership verified |  |
| `error` | string \| null | Error message |  |
| `errorCode` | string \| null | Error code |  |

## Use it from Claude and Gemini

Not on the OpenData MCP server yet; Claude and Gemini can run `lentic_clockss/phone-number-intelligence` through the [Apify MCP server](https://docs.apify.com/platform/integrations/mcp).

**Prompt to collect data**

```text
Use the OpenData MCP server to collect Phone Number Validator - Bulk Format & Carrier Lookup data. Request: Example input: {"phoneNumbers": ["+1 555 0100", "+44 20 7946 0958", "(415) 555-2671"], "defaultRegion": "US", "maxResults": 5}. Return up to 20 rows (one row per entity) as a table with these columns: input, inputIndex, possible, validNumberPlan, valid, normalizedE164, phoneNumberE164, international, national, countryCallingCode. Tell me how many rows were delivered and what they cost before showing them.
```

**Prompt to analyse the CSV**

```text
I attached a CSV export of Phone Number Validator - Bulk Format & Carrier Lookup (22 columns, one row per entity). Summarise the main patterns in the data. Use only the values in the file and point out empty columns instead of guessing.
```

## n8n, Clay and Make

All three run `lentic_clockss/phone-number-intelligence` with your Apify token; cap spending with `maxTotalChargeUsd`.

**Apify API**

```bash
curl -X POST "https://api.apify.com/v2/acts/lentic_clockss~phone-number-intelligence/run-sync-get-dataset-items?maxTotalChargeUsd=1" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"phoneNumbers": ["+1 555 0100", "+44 20 7946 0958", "(415) 555-2671"], "defaultRegion": "US", "maxResults": 5}'
```

**n8n**: Apify node ([integration docs](https://docs.apify.com/platform/integrations/n8n)) → *Run an Actor and get dataset* → Actor `lentic_clockss/phone-number-intelligence` → paste the example input. Or the [n8n-nodes-opendata-actors](https://github.com/kaneliu120/n8n-nodes-opendata-actors) community node with *Max Total Charge (USD)* (`maxTotalChargeUsd`, default $1).

**Clay**: *Run Apify Actor* ([Clay × Apify](https://www.clay.com/integrations/data-provider/apify)); replace the `{{…}}` placeholder with a column reference.

```json
{
  "actorId": "lentic_clockss/phone-number-intelligence",
  "input": {
    "phoneNumbers": [
      "{{Phone numbers}}"
    ],
    "defaultRegion": "US",
    "maxResults": 5
  }
}
```

**Make**: Apify *Run an Actor* ([integration docs](https://docs.apify.com/platform/integrations/make)) with *Run synchronously* → *Get Dataset Items* (`defaultDatasetId`) → Google Sheets / CRM.

## Pricing, billing and limits

- One delivered row = one billable unit on every channel. A confirmed empty result, an input error, a source failure or a timeout creates no billable rows.
- Apify: $0.0005 per delivered row (Free plan) plus a $0.005 start event per GB of memory.

### How much does it cost to use Phone Number Validator?

The Actor uses pay-per-event pricing: **$0.005** per run start plus a price per row delivered. The start event is charged once per GB of run memory with a minimum of one event; at the default 256 MB that is **$0.005**. Platform usage is included in these prices — you do not pay separate Apify compute on top.

| Apify plan | Price per row | Price per 1,000 rows |
| --- | --- | --- |
| Free | $0.0005 | $0.50 |
| Starter | $0.0005 | $0.50 |
| Scale | $0.0005 | $0.50 |
| Business | $0.0005 | $0.50 |
| Platinum | $0.0005 | $0.50 |
| Diamond | $0.0005 | $0.50 |

`maxResults` caps the rows one run writes. Runs on the free Apify plan are limited by the Actor developer to **10 runs** and **1,000 rows per run**; paid Apify plans remove those caps up to the schema maximum of 100,000 rows. The whole run also stops at the **Maximum cost per run** you set in the run options (`maxTotalChargeUsd` in the API).

Example: validating 1,000 numbers on the Free plan costs `1,000 × $0.0005 + $0.005 = $0.505`. A run that delivers no rows has no row charge; it can still incur the start fee.

- The Apify Free plan includes **$5.00** in monthly usage credit (about **9,990 rows** at `$0.0005` per row across Free-plan runs capped at 1,000 rows per run).

### Limitations


- Results are format and numbering-plan checks only: no live reachability (HLR), no SMS delivery test, no OTP or ownership verification.
- Carrier values reflect the original range assignment, not the carrier after number portability.
- Geographic description is range-level: strong for fixed lines, coarse or country-level for mobile and non-geographic numbers.
- Toll-free, premium and shared-cost ranges can return a `numberType` without a meaningful location.
- Free-plan usage is capped by the developer at 10 runs and 1,000 rows per run; the run finishes with a `FREE_TIER_LIMIT` status when the run quota is reached.
- Numbering metadata changes over time; `metadataVersion` in each row records the version used.

## FAQ

**Is it legal to use this on phone lists?**

The Actor only re-formats and looks up public numbering-plan metadata for numbers you supply. You are responsible for how you obtained the list and for applicable data-protection law; phone numbers can be personal data and need a lawful basis. Validation is not consent for marketing — keep your own opt-in records and do-not-contact processes.

**Why did my run end as ABORTED?**

Check the run's status message and log to see why it stopped, including whether it was aborted by hand or hit your maximum cost. Rows already written stay in the dataset and are billed; inspect the dataset before starting another run.

**How many results can I get?**

maxResults caps the rows a run writes, up to 100,000. Free-plan users get at most 1,000 rows per run and 10 runs in total (a developer-set limit). One input number produces at most one output row.

**Why are some fields empty?**

Not every range publishes every field. originalCarrier is often null outside a few countries, and geographicDescription can be coarse or missing for mobile and non-geographic ranges. Empty means "not published", not "not checked".

**Does `valid=true` mean the number is in service?**

No. validNumberPlan means the string matches the numbering plan — correct length, prefix and structure. It does not prove the number is assigned, online or owned by anyone. liveReachabilityChecked and ownershipVerified are always false .

**Is the carrier the current operator?**

No. originalCarrier comes from number-range metadata. After number portability, the current carrier can differ; isLiveCarrierLookup stays false to make that explicit.

**Is the location the subscriber's real position?**

No. geographicDescription describes the geography of the number range — a city or region for geographic ranges, or just a country for mobile and non-geographic ranges. It is not GPS and not live tracking.

**Do I need an external phone API key?**

No. You only need an Apify account to run the Actor.

## Related data quality & web tools sources

- [Email Risk Validator - Bulk Email Checker & MX Signals](email-risk-validator.md)
- [Stealth Web Scraper - HTML, Text & Contact Data](stealth-web.md)

_Generated 2026-11-30 from the live shop catalog, the Actor schemas and README, and the channel configs. Every link returned HTTP 200 when generated._
