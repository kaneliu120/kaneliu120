# Email Risk Validator - Bulk Email Checker & MX Signals

Data quality & web tools / 数据质量与网页工具 · Source: pages and data you supply · Full web page: [https://kaneliu120.github.io/datasets/email-risk-validator/](https://kaneliu120.github.io/datasets/email-risk-validator/)

Bulk email verification for CRM and lead lists. Check syntax, MX, disposable/free/role domains, typo suggestions, and optional SMTP signals. Risk hygiene only — not ownership or inbox-delivery guarantee.

| | |
|---|---|
| Coverage | Bulk email verification for CRM and lead lists. Check syntax, MX, disposable/free/role domains, typo suggestions, and optional SMTP signals. Risk hygiene only — not ownership or inbox-delivery guarantee. |
| Collection modes | Fast mode (default), SMTP Deep mode |
| Row contract | 1 row = 1 entity. Bulk email verification for CRM and lead lists. |
| Output fields | 23 documented |

## Where to get it

| Channel | Link |
|---|---|
| Apify Store | [Apify Actor email-risk-validator](https://apify.com/lentic_clockss/email-risk-validator) |
| n8n | [n8n-nodes-opendata-actors (OpenData Catalog node, source email-risk-validator)](https://www.npmjs.com/package/n8n-nodes-opendata-actors) |
| Wiki | [Encyclopedia article for this Actor / Worker](https://kaneliu120.github.io/wiki/actors/email-risk-validator/) |
| Wiki | [Directory of all public Apify Actors and Workers](https://kaneliu120.github.io/wiki/apify-actors/) |
| Hugging Face | [Product documentation on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/products/email-risk-validator.md) |
| Web page | [https://kaneliu120.github.io/datasets/email-risk-validator/](https://kaneliu120.github.io/datasets/email-risk-validator/) |

## Overview

### What does Email Risk Validator do?

Email Risk Validator turns a list of raw email strings into an Apify Dataset of structured validation rows. You paste emails, choose Fast or Deep mode, and cap how many addresses to process; the Actor writes one row per email plus a run-level summary.

- **Fast mode** (default, `enableSMTP` off): syntax validation, DNS/MX lookup and domain status, disposable / free-provider / role-account flags, typo suggestion, risk level with reasons and a confidence score.
- **SMTP Deep mode** (`enableSMTP` on): additionally probes RCPT acceptance — `accepted`, `rejected`, `catch_all`, `temp_error`, `blocked` or `timeout` — and with `checkCatchAll` detects catch-all domains. No email body is ever sent.
- **Free-plan guard**: on the free Apify plan the Actor allows 10 runs and up to 1,000 results per run (a limit set by the Actor developer, not Apify); reaching it finishes the run cleanly with a `FREE_TIER_LIMIT` status instead of a cryptic error.

No local setup or third-party email-API key is required.

### What data can you get from Email Risk Validator?

| Field | Description | Example |
| --- | --- | --- |
| `input` | The email string as you pasted it | `user@mailinator.com` |
| `inputIndex` | Position of the input in your list | `0` |
| `email` | The address that was checked | `user@mailinator.com` |
| `normalizedEmail` | Normalized form used for checks | `user@mailinator.com` |
| `localPart` | Part before the `@` | `user` |
| `domain` | Domain part | `mailinator.com` |
| `syntaxValid` | Whether the address passes syntax rules | `true` |
| `valid` | Composite hygiene result — not a delivery or ownership guarantee | `false` |
| `domainStatus` | `mx`, `fallback_a`, `null_mx`, `nxdomain`, `no_mx`, `temp_error` or `unknown` | `mx` |
| `mxFound` | Whether usable MX/A records were found | `true` |
| `mxRecords` | MX hostnames returned | `["mail.mailinator.com"]` |
| `disposable` | Domain is a disposable/temporary mail provider | `true` |
| `freeProvider` | Domain is a free webmail provider | `false` |
| `roleAccount` | Address is a role/generic inbox such as `info@` | `false` |
| `suggestion` | Likely correction for a misspelled domain | `user@gmail.com` |
| `riskLevel` | `low`, `medium` or `high` | `high` |
| `confidence` | Confidence score between 0 and 1 | `0.55` |
| `reasons` | Codes explaining the risk level | `["syntax_ok", "disposable_domain"]` |
| `smtpStatus` | Deep-mode RCPT result; `not_checked` when SMTP is off | `not_checked` |
| `catchAll` | Whether the domain accepts any local part (Deep mode) | `null` |
| `smtpMxHost` | MX host used for the Deep probe | `null` |
| `smtpCode` | SMTP reply code from the Deep probe | `null` |
| `ownershipVerified` | Always `false`; this Actor never verifies ownership | `false` |
| `error` | Per-row error message when a check failed | `null` |
| `errorCode` | Machine-readable error code | `null` |

### How to use Email Risk Validator

1. Open Email Risk Validator in Apify Console (a free Apify account is enough to try it).
2. Paste addresses into `emails` — one per line.
3. Leave `enableSMTP` off for Fast mode, which is the recommended default for large cleanups.
4. Set `maxResults` to a small number such as `5` for your first run.
5. Click **Start** and open the **Dataset** tab when the run finishes.

The `emails` field is required — an empty or missing list stops the run at once with an input error and charges no result rows. The input form's sample values make a good first run.

#### Fast mode (default)

Fill `emails` and keep `enableSMTP` off. Every listed address is checked for syntax, domain status, disposable/free/role flags and typos. Recommended batch: 100–5,000 emails.

#### SMTP Deep mode

Turn `enableSMTP` on for mailbox-acceptance signals, and keep `checkCatchAll` on to detect catch-all domains. Keep Deep batches small (2–50 emails) — probes are slower and some providers rate-limit or block them; in that case `smtpStatus` reports the outcome honestly (`timeout`, `blocked`, `temp_error`) and Fast fields are still delivered.

### Why use this Email Risk validator?

- **Pay per delivered row.** You pay for result rows written to the dataset, not for addresses tried.
- **Two depth levels in one Actor.** Fast mode handles bulk hygiene; Deep mode adds SMTP signals only where you need them.
- **Clear status, not cryptic errors.** Reaching the free-plan limit ends the run cleanly with `FREE_TIER_LIMIT`; a bad input names the field and the fix.
- **Honest signals.** When a provider rate-limits a Deep probe, `smtpStatus` says `timeout`/`blocked`/`temp_error` and the Fast fields are still delivered.
- **Typo rescue.** `suggestion` surfaces likely misspellings such as `gmial.com` so you can correct high-value contacts.
- **No setup.** No local install and no third-party email-API key — everything runs on Apify.

## Input parameters

All 7 parameters of the Apify Actor `lentic_clockss/email-risk-validator` (from its input schema).

| Parameter | Title | Type | Default / allowed | What it does |
|---|---|---|---|---|
| `emails` (required) | Emails | array | — | Email addresses to validate. Schema max 100,000; Fast recommended 100–5,000; Deep SMTP recommended ≤50. |
| `maxResults` | Max results | integer | default `1000`; 1–100000 | Maximum output rows. Free-plan users capped at 1,000. |
| `enableSMTP` | Enable SMTP Deep probe | boolean | default `false` | When true, probe each address for SMTP mailbox acceptance (no email is sent). Results may be accepted/rejected/catch_all/temp_error/blocked/timeout. |
| `checkCatchAll` | Check catch-all | boolean | default `true` | When SMTP Deep is enabled, also RCPT a random local-part to detect catch-all domains. |
| `concurrency` | DNS concurrency | integer | default `10`; 1–20 | Parallel Fast DNS validations (1–20). |
| `dedupe` | Dedupe emails | boolean | default `false` | Skip later case-insensitive duplicates. |
| `workerBaseUrl` | SMTP service URL override | string | — | Leave empty. Used only by the developer for testing. |

### Example input

**Example input**

```json
{
  "emails": [
    "ceo@apple.com",
    "user@mailinator.com",
    "a@gmial.com"
  ],
  "maxResults": 5,
  "enableSMTP": false
}
```

**Example input**

```json
{
  "emails": [
    "info@example.com"
  ],
  "maxResults": 5,
  "enableSMTP": true,
  "checkCatchAll": true
}
```

## Output fields

| Field | Type | Title | Description |
|---|---|---|---|
| `input` | string \| null | Input |  |
| `inputIndex` | integer \| null | Input index |  |
| `email` | string \| null | Email |  |
| `normalizedEmail` | string \| null | Normalized email |  |
| `localPart` | string \| null | Local part |  |
| `domain` | string \| null | Domain |  |
| `syntaxValid` | boolean \| null | Syntax valid |  |
| `domainStatus` | string \| null | Domain status | mx \| fallback_a \| null_mx \| nxdomain \| no_mx \| temp_error \| unknown |
| `mxFound` | boolean \| null | MX found |  |
| `mxRecords` | array | MX records |  |
| `disposable` | boolean \| null | Disposable domain |  |
| `freeProvider` | boolean \| null | Free provider |  |
| `roleAccount` | boolean \| null | Role account |  |
| `suggestion` | string \| null | Typo suggestion |  |
| `smtpStatus` | string \| null | SMTP status | not_checked \| accepted \| rejected \| catch_all \| temp_error \| blocked \| timeout \| unknown |
| `catchAll` | boolean \| null | Catch-all |  |
| `valid` | boolean \| null | Valid (hygiene) | syntax + MX path + not disposable (+ SMTP not hard-rejected when Deep enabled). NOT ownership/delivery guarantee. |
| `riskLevel` | string \| null | Risk level |  |
| `confidence` | number \| null | Confidence |  |
| `reasons` | array | Reasons |  |
| `ownershipVerified` | boolean \| null | Ownership verified |  |
| `error` | string \| null | Error |  |
| `errorCode` | string \| null | Error code |  |

## Use it from Claude and Gemini

Not on the OpenData MCP server yet; Claude and Gemini can run `lentic_clockss/email-risk-validator` through the [Apify MCP server](https://docs.apify.com/platform/integrations/mcp).

**Prompt to collect data**

```text
Use the OpenData MCP server to collect Email Risk Validator - Bulk Email Checker & MX Signals data. Request: Example input: {"emails": ["ceo@apple.com", "user@mailinator.com", "a@gmial.com"], "maxResults": 5, "enableSMTP": false}. Return up to 20 rows (one row per entity) as a table with these columns: input, inputIndex, email, normalizedEmail, localPart, domain, syntaxValid, domainStatus, mxFound, mxRecords. Tell me how many rows were delivered and what they cost before showing them.
```

**Prompt to analyse the CSV**

```text
I attached a CSV export of Email Risk Validator - Bulk Email Checker & MX Signals (23 columns, one row per entity). Summarise the main patterns in the data. Use only the values in the file and point out empty columns instead of guessing.
```

## n8n, Clay and Make

All three run `lentic_clockss/email-risk-validator` with your Apify token; cap spending with `maxTotalChargeUsd`.

**Apify API**

```bash
curl -X POST "https://api.apify.com/v2/acts/lentic_clockss~email-risk-validator/run-sync-get-dataset-items?maxTotalChargeUsd=1" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"emails": ["ceo@apple.com", "user@mailinator.com", "a@gmial.com"], "maxResults": 5, "enableSMTP": false}'
```

**n8n**: Apify node ([integration docs](https://docs.apify.com/platform/integrations/n8n)) → *Run an Actor and get dataset* → Actor `lentic_clockss/email-risk-validator` → paste the example input. Or the [n8n-nodes-opendata-actors](https://github.com/kaneliu120/n8n-nodes-opendata-actors) community node with *Max Total Charge (USD)* (`maxTotalChargeUsd`, default $1).

**Clay**: *Run Apify Actor* ([Clay × Apify](https://www.clay.com/integrations/data-provider/apify)); replace the `{{…}}` placeholder with a column reference.

```json
{
  "actorId": "lentic_clockss/email-risk-validator",
  "input": {
    "emails": [
      "{{Emails}}"
    ],
    "maxResults": 5,
    "enableSMTP": false
  }
}
```

**Make**: Apify *Run an Actor* ([integration docs](https://docs.apify.com/platform/integrations/make)) with *Run synchronously* → *Get Dataset Items* (`defaultDatasetId`) → Google Sheets / CRM.

## Pricing, billing and limits

- One delivered row = one billable unit on every channel. A confirmed empty result, an input error, a source failure or a timeout creates no billable rows.
- Apify: $0.0005 per delivered row (Free plan) plus a $0.005 start event per GB of memory.

### How much does it cost to use Email Risk Validator?

The Actor uses pay-per-event pricing: **$0.005** per run start plus **$0.0005 per result row**. Platform usage is included in these prices — you do not pay separate Apify compute usage on top.

| Apify plan | Price per row | Price per 1,000 rows |
| --- | --- | --- |
| Free | $0.0005 | $0.50 |
| Starter | $0.0005 | $0.50 |
| Scale | $0.0005 | $0.50 |
| Business | $0.0005 | $0.50 |
| Platinum | $0.0005 | $0.50 |
| Diamond | $0.0005 | $0.50 |

- `maxResults` caps the rows of a run; the free Apify plan is further capped at 1,000 results per run and 10 runs of this Actor in total.
- The whole run stops at the **Maximum cost per run** you set in the run options (`maxTotalChargeUsd` in the API).
- The start event is charged once per GB of run memory, minimum once — at the default 512 MB that is a single $0.005 charge.
- The Apify Free plan includes **$5.00** in monthly usage credit (about **9,990 rows** at `$0.0005` per row across Free-plan runs capped at 1,000 results per run).

Example: 100 emails in Fast mode on the Free plan cost `100 × $0.0005 + $0.005 = $0.055`; 10,000 emails cost about `$5.005`.

### Limitations


- Results are hygiene and risk signals only — they do not prove mailbox ownership, marketing consent or inbox delivery.
- Deep SMTP probing can be rate-limited or blocked by the receiving provider; `smtpStatus` then reports `timeout`, `blocked` or `temp_error` rather than a verdict.
- Catch-all domains accept any local part, so a `catch_all` result cannot confirm a specific mailbox exists.
- Free-plan usage is limited to 10 runs and 1,000 results per run, set by the Actor developer.
- Disposable and free-provider lists are maintained snapshots; a brand-new provider may not be flagged yet.
- Do not use Deep probing for abusive mailbox enumeration.

## FAQ

**Is it legal to use Email Risk Validator?**

The Actor checks addresses you provide against public DNS records and its own lists; it does not collect anyone's data from a site. You are responsible for how you use the results: email addresses are personal data in many jurisdictions and need a lawful basis, and validation is never a substitute for consent.

**Why did my run end as ABORTED?**

A run shows ABORTED when it was stopped by hand, hit its timeout or ran out of memory. Check the run log and status message to see which. Rows already delivered stay in the dataset, so inspect it before starting another run.

**Does `valid=true` mean the email will deliver?**

No. It means the address passed the checks you enabled — syntax, DNS/MX and list flags, plus SMTP signals when Deep mode is on. Delivery still depends on the provider, your content, reputation and recipient filters.

**Does SMTP Deep mode send an email?**

No. Deep mode only probes mailbox acceptance signals at the RCPT stage. No message body is sent.

**Can Deep-mode results be timeout or blocked?**

Yes. Some networks and providers rate-limit or block SMTP probes. When that happens the Fast fields still return and smtpStatus reflects the probe outcome honestly ( timeout , blocked , temp_error ).

**Does this prove mailbox ownership or consent?**

No. It does not replace OTP, magic-link or other ownership verification, and validation is not marketing consent — keep your own opt-in records and suppression lists.

**How many results can I get?**

One row per input email, up to maxResults (default 1,000, schema maximum 100,000). Free-plan runs are capped at 1,000 rows and 10 runs of this Actor; your Maximum cost per run can stop a run earlier.

**Why did my run finish with FREE_TIER_LIMIT?**

The Actor's developer allows free Apify plan users 10 runs and 1,000 results per run. When the run quota is reached the run still finishes successfully with that status; upgrade to a paid Apify plan for unlimited runs.

## Related data quality & web tools sources

- [Phone Number Validator - Bulk Format & Carrier Lookup](phone-number-intelligence.md)
- [Stealth Web Scraper - HTML, Text & Contact Data](stealth-web.md)

_Generated 2026-11-30 from the live shop catalog, the Actor schemas and README, and the channel configs. Every link returned HTTP 200 when generated._
