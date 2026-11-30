# n8n HubSpot Deal Close Date Slippage Chronic Pusher Bot

An n8n workflow and operational reference kit that audits open HubSpot deals, tracks when `closedate` slips into a future calendar month or quarter, increments a `close_date_push_count` property idempotently, and escalates chronic sandbagging or stalled deals to sales managers.

---

## Contents

- [Why This Design](#why-this-design)
- [Architecture & Node Breakdown](#architecture--node-breakdown)
- [Prerequisites & Required Scopes / Credentials](#prerequisites--required-scopes--credentials)
- [Quick Start & Staged Go-Live Steps](#quick-start--staged-go-live-steps)
- [Configuration / Environment Variables & Parameters](#configuration--environment-variables--parameters)
- [Data / Payload / Field / Assertion Reference](#data--payload--field--assertion-reference)
- [Error Handling, Rate Limits & Edge Cases](#error-handling-rate-limits--edge-cases)
- [Troubleshooting](#troubleshooting)
- [Repository Layout](#repository-layout)
- [Author](#author)
- [⚠️ Disclaimer & Liability Limitation](#️-disclaimer--liability-limitation)
- [License](#license)

---

## Why This Design

Sales forecasting frequently degrades when reps quietly slide deal close dates across month-end and quarter-end boundaries without visibility into how many times a deal has been kicked down the road. Simple webhook listeners or naive date-change counters often double-count minor same-month adjustments, fail during partial API errors, or spam manager channels on every run.

| Engineering Concern | Naive Automation Approach | This Workflow's Design |
| --- | --- | --- |
| **Reliability** | Single-shot HTTP calls that fail on transient 429/5xx responses and abort the run | Built-in HTTP retry backoff (`maxTries: 4`, `2000ms` wait) plus error output branches (`continueErrorOutput`) that preserve telemetry |
| **Idempotency** | Increments push count whenever a daily job runs or on any minor date shift | Compares UTC `YYYY-MM` and `YYYY-QN` between `closedate` and `last_seen_closedate`; only increments on a strictly future month or quarter |
| **Safety Gates** | Writes directly to live CRM records immediately on import | Enforces `dryRun: true` by default, skips `zzz_TEST_` records, and excludes configured closed stage IDs |
| **Observability** | Silent CRM writes with no summary of flagged pipeline value | Builds a structured `runId` audit log and manager digest with deal counts, push counts, stall reasons, and total flagged deal amount |
| **Schema & Data Integrity** | Assumes `closedate`, `amount`, or `close_date_push_count` are always present and numeric | Validates date parsing, sanitizes non-numeric or missing counters to `0`, and isolates malformed responses cleanly |
| **Failure Modes** | Sends duplicate alerts when zero deals are at risk or crashes on webhook failure | Evaluates `hasAlerts` before posting and routes webhook errors into the final telemetry log instead of dropping execution records |

---

## Architecture & Node Breakdown

![Workflow Overview](./assets/workflow-overview.png)

### ASCII Flow Diagram

```text
[Schedule Trigger]
       |
       v
[Load & Normalize Runtime Config]
       |
       v
[Search Open HubSpot Deals (POST /crm/v3/objects/deals/search)]
       |
       v
[Evaluate Close Date Slippage & Risk (Code)]
       |
       +---> (dryRun=false & needsHubspotUpdate=true) ---> [Patch Deal Slippage Properties] ---> [Record Live Patch Outcome] ---+
       |                                                                                                                           |
       +---> (dryRun=true or no update needed) ------------> [Record Dry-Run or Skipped State] -------------------------------------+
                                                                                                                                   |
                                                                                                                                   v
                                                                                                    [Build Manager Escalation Summary]
                                                                                                                    |
                                                                                                                    v
                                                                                                      [Check Whether Alerts Exist]
                                                                                                           /               \
                                                                                            (hasAlerts=true)               (hasAlerts=false)
                                                                                                 /                           \
                                                                                                v                             v
                                                                                [Post Manager Slippage Alert]     [Finalize Audit & Telemetry Log]
                                                                                                \                           /
                                                                                                 +-----------> [Finalize Audit & Telemetry Log]
```

### Mermaid Flow Diagram

```mermaid
flowchart TD
    A["Schedule Daily Close Date Audit"] --> B["Load & Normalize Runtime Config"]
    B --> C["Search Open HubSpot Deals"]
    C --> D["Evaluate Close Date Slippage & Risk"]
    D --> E{"Gate Live HubSpot Property Update"}
    E -->|"Live + Needs Update"| F["Patch Deal Slippage Properties"]
    E -->|"Dry Run or Skipped"| G["Record Dry-Run or Skipped State"]
    F --> H["Record Live Patch Outcome"]
    G --> I["Build Manager Escalation Summary"]
    H --> I
    I --> J{"Check Whether Alerts Exist"}
    J -->|"Yes"| K["Post Manager Slippage Alert"]
    J -->|"No"| L["Finalize Audit & Telemetry Log"]
    K --> L
```

### Stage-by-Stage Breakdown

1. **Triggers (`Schedule Daily Close Date Audit`):** Fires once every 24 hours at `08:00` (`UTC` by default in workflow settings). You can also trigger manually inside n8n during testing.
2. **Config & Normalization (`Load & Normalize Runtime Config`):** Initializes safe default values (`dryRun: true`, `chronicPushThreshold: 3`, `stalledDaysThreshold: 30`, `maxDealsPerRun: 250`, `testRecordPrefix: "zzz_TEST_"`, `closedStageIds: ["closedwon", "closedlost"]`) and generates a unique `runId`.
3. **Data Fetching & Extraction (`Search Open HubSpot Deals`):** Queries `POST /crm/v3/objects/deals/search` for open deals (`hs_is_closed = false`) and requests `dealname`, `amount`, `closedate`, `dealstage`, `pipeline`, `hubspot_owner_id`, `close_date_push_count`, `last_seen_closedate`, `last_slippage_evaluated_at`, `hs_lastmodifieddate`, and `notes_last_updated`.
4. **Validation, Diffing & Risk Matching (`Evaluate Close Date Slippage & Risk`):**
   - Excludes deals whose `dealname` starts with `testRecordPrefix` (`zzz_TEST_` by default) or whose `dealstage` matches `closedStageIds` from live mutations and alerts.
   - Converts `closedate` and `last_seen_closedate` into UTC month (`YYYY-MM`) and quarter (`YYYY-QN`) keys.
   - Detects a push when `currentMonth > prevMonth` or `currentQuarter > prevQuarter`.
   - Increments `close_date_push_count` on a new push and flags deals where `updatedPushCount >= chronicPushThreshold`, `hs_lastmodifieddate` is at least `stalledDaysThreshold` days old, or `closedate` is already in the past while still open.
5. **Safety Gates, Rate Limits & Retries (`Gate Live HubSpot Property Update`, `Patch Deal Slippage Properties`, `Post Manager Slippage Alert`):**
   - Only patches HubSpot when `needsHubspotUpdate === true` and `dryRun === false`.
   - Uses batch throttling (`batchSize: 1`, `batchInterval: 250ms`) and automatic retries (`maxTries: 4` on HubSpot calls, `maxTries: 3` on Slack webhook calls).
6. **Aggregation, Alerting & Cleanup/Telemetry (`Build Manager Escalation Summary`, `Check Whether Alerts Exist`, `Finalize Audit & Telemetry Log`):**
   - Summarizes evaluated deals, push counts, flagged pipeline dollars, and any patch errors.
   - Sends a formatted summary to `slackWebhookUrl` (targeting `#` + `slackChannelName`) only when `hasAlerts === true`, then emits a final audit record.

---

## Prerequisites & Required Scopes / Credentials

### Required HubSpot Custom Deal Properties

Create these three custom deal properties in HubSpot before enabling live writes:

| Internal Property Name | Field Type | Purpose |
| --- | --- | --- |
| `close_date_push_count` | Number | Stores cumulative count of future month/quarter close-date pushes |
| `last_seen_closedate` | Date/Time | Stores the prior close date snapshot used to detect future-period slippage |
| `last_slippage_evaluated_at` | Date/Time | Stores the ISO timestamp of the last slippage audit run |

### Required API Scopes & n8n Setup

- **HubSpot Private App / Token Scopes:** `crm.objects.deals.read` and `crm.objects.deals.write`.
- **n8n Credential Placeholder:** Configure `YOUR_HUBSPOT_CREDENTIAL` (`YOUR_HUBSPOT_CREDENTIAL_ID`) in n8n using a `hubSpotApi` credential.
- **Slack / Alerting Endpoint:** Configure an incoming webhook or alert receiver URL (`https://your-n8n-instance.example/webhook/...` placeholder).
- **n8n Runtime:** n8n `1.x` with `executionOrder: "v1"`.

### Pre-Run Checklist

- [ ] Custom properties `close_date_push_count`, `last_seen_closedate`, and `last_slippage_evaluated_at` exist on HubSpot Deals.
- [ ] `dryRun` is set to `true` for initial validation.
- [ ] Synthetic test deals use the `zzz_TEST_` prefix so they are isolated from manager alerts and live writes.
- [ ] `closedStageIds` matches your pipeline's closed-won and closed-lost stage IDs.

---

## Quick Start & Staged Go-Live Steps

### Stage 1: Import & Configure in Dry-Run Mode

1. Import `workflow.json` into your n8n instance via **Workflows -> Import from File**.
2. Attach your HubSpot credential to **Search Open HubSpot Deals** and **Patch Deal Slippage Properties**.
3. Keep `dryRun` set to `true` in **Load & Normalize Runtime Config** and point `slackWebhookUrl` to a test receiver.

### Stage 2: Execute a Dry Run with Synthetic Test Data

Create synthetic test deals in HubSpot named with `zzz_TEST_` (for example, `zzz_TEST_Enterprise_Renewal_Slip`), run the workflow manually in n8n, and inspect the output of **Evaluate Close Date Slippage & Risk** and **Build Manager Escalation Summary**.

Sample evaluation payload produced in dry-run mode:

```json
{
  "runId": "slippage_2026-11-30T08-00-00-000Z",
  "dryRun": true,
  "dealId": "9001002001",
  "dealName": "zzz_TEST_Enterprise_Renewal_Slip",
  "amount": 48000,
  "previousMonth": "2026-11",
  "currentMonth": "2027-01",
  "previousQuarter": "2026-Q4",
  "currentQuarter": "2027-Q1",
  "pushedToFutureMonth": true,
  "pushedToFutureQuarter": true,
  "isNewPush": true,
  "existingPushCount": 2,
  "updatedPushCount": 3,
  "isChronicPusher": true,
  "requiresManagerAlert": false,
  "needsHubspotUpdate": false,
  "writeMode": "DRY_RUN_SIMULATED",
  "statusReason": "pushed_future_period_and_chronic"
}
```

### Stage 3: Enable Live CRM Updates & Manager Alerts

1. Confirm dry-run counts, push logic, and alert formatting match your RevOps policy.
2. Set `dryRun` to `false` in **Load & Normalize Runtime Config** and update `slackChannelName` and `slackWebhookUrl`.
3. Activate the workflow schedule in n8n and monitor **Finalize Audit & Telemetry Log** across the first several runs.

---

## Configuration / Environment Variables & Parameters

| Parameter / Variable | Type | Default | Operational Behavior |
| --- | --- | --- | --- |
| `dryRun` (`DRY_RUN`) | boolean | `true` | When `true`, skips `PATCH` mutations to HubSpot and marks items as `DRY_RUN_SIMULATED` |
| `chronicPushThreshold` (`CHRONIC_PUSH_THRESHOLD`) | number | `3` | Deals with `updatedPushCount >= chronicPushThreshold` are flagged as chronic pushers |
| `stalledDaysThreshold` (`STALLED_DAYS_THRESHOLD`) | number | `30` | Days since `hs_lastmodifieddate` before an open deal is treated as stalled |
| `maxDealsPerRun` (`MAX_DEALS_PER_RUN`) | number | `250` | Caps the maximum number of deals evaluated per execution |
| `testRecordPrefix` (`TEST_RECORD_PREFIX`) | string | `"zzz_TEST_"` | Any deal whose `dealname` starts with this prefix is excluded from live writes and manager alerts |
| `closedStageIds` (`CLOSED_STAGE_IDS`) | array / CSV | `["closedwon", "closedlost"]` | Stage IDs treated as closed and excluded from mutation/escalation logic |
| `slackChannelName` (`SLACK_CHANNEL_NAME`) | string | `"YOUR_SLACK_CHANNEL_NAME"` | Channel label included in the outbound alert payload |
| `slackWebhookUrl` (`SLACK_WEBHOOK_URL`) | string (URL) | `"https://your-n8n-instance.example/webhook/sales-slippage-alerts"` | Destination URL for `POST` alert payloads when `hasAlerts` is `true` |
| `hubspotBaseUrl` (`HUBSPOT_API_BASE_URL`) | string (URL) | `"https://api.hubapi.com"` | Base URL for HubSpot CRM v3 endpoints |

---

## Data / Payload / Field / Assertion Reference

### HubSpot Patch Payload Sent on Live Updates

When `needsHubspotUpdate` is `true` and `dryRun` is `false`, **Patch Deal Slippage Properties** sends:

```json
{
  "properties": {
    "close_date_push_count": "3",
    "last_seen_closedate": "2027-01-15T00:00:00.000Z",
    "last_slippage_evaluated_at": "2026-11-30T08:00:05.120Z"
  }
}
```

### Classification & Escalation Rules

| Condition / Field | Rule | Effect |
| --- | --- | --- |
| `pushedToFutureMonth` | `currentMonth > prevMonth` (UTC `YYYY-MM`) | Marks `isNewPush = true` |
| `pushedToFutureQuarter` | `currentQuarter > prevQuarter` (UTC `YYYY-QN`) | Marks `isNewPush = true` |
| `isChronicPusher` | `updatedPushCount >= chronicPushThreshold` | Flags chronic close-date sandbagging |
| `isStalled` | `daysSinceModified >= stalledDaysThreshold` OR `closedate < now` | Flags stagnant or past-due open pipeline |
| `requiresManagerAlert` | `!isTestRecord && !isClosedStage && (isChronicPusher || isStalled)` | Includes deal in manager escalation report |

---

## Error Handling, Rate Limits & Edge Cases

- **HTTP 429 / 5xx Errors:** Both HubSpot HTTP nodes use `retryOnFail: true` (`maxTries: 4`, `2000ms` delay) and batch throttling (`batchSize: 1`, `batchInterval: 250ms`) to respect rate limits. **Post Manager Slippage Alert** retries up to 3 times with a `2000ms` interval.
- **Partial Failures:** If a single deal `PATCH` fails, `onError: "continueErrorOutput"` routes the failure into **Record Live Patch Outcome**, which records `patchSucceeded: false` and `patchError` without aborting the rest of the batch or summary report.
- **Empty or Malformed Inputs:** If HubSpot returns no deals or an unexpected payload without `results`, **Evaluate Close Date Slippage & Risk** handles it safely without throwing an unhandled reference error.
- **Concurrency & Re-Runs:** Re-running the workflow on the same day after `last_seen_closedate` already matches `closedate` (and `currentMonth` does not advance further) produces `isNewPush = false`, preventing duplicate counter increments.
- **Rollback / Cleanup:** If a bad live update occurs, revert `close_date_push_count` and `last_seen_closedate` on the affected HubSpot deal records from your audit log or HubSpot property history, and set `dryRun` back to `true` until resolved.

---

## Troubleshooting

| Symptom | Likely Cause | Fix |
| --- | --- | --- |
| HubSpot `PATCH` returns `400` or property not found | Custom properties `close_date_push_count`, `last_seen_closedate`, or `last_slippage_evaluated_at` were not created on Deals | Create all three custom deal properties in HubSpot and re-run |
| HubSpot returns `401` or `403` | Token lacks `crm.objects.deals.read` or `crm.objects.deals.write`, or credential is unassigned | Update scopes on your HubSpot token and re-select `YOUR_HUBSPOT_CREDENTIAL` |
| `close_date_push_count` is not incrementing on a date change | Close date moved within the same UTC month/quarter or moved backward | Verify `previousMonth` vs `currentMonth` and `previousQuarter` vs `currentQuarter` in the code node output |
| No Slack alert is sent despite risky deals existing | `hasAlerts` is `false` because deals match `zzz_TEST_` or `CLOSED_STAGE_IDS`, or no deals meet thresholds | Inspect `isTestRecord`, `isClosedStage`, `isChronicPusher`, and `isStalled` on each evaluated item |
| Webhook post fails in **Post Manager Slippage Alert** | `slackWebhookUrl` is still set to the placeholder URL or unreachable | Set a valid webhook URL in the config node and check network egress |

---

## Repository Layout

```text
n8n-hubspot-deal-close-date-slippage-chronic-pusher-bot/
├── .env.example
├── .gitignore
├── CHANGELOG.md
├── DISCLAIMER.md
├── LICENSE
├── README.md
├── examples/
│   └── sample-output.md
└── workflow.json
```

---

## Author

**DH Robin Systems**  
- Website: [https://dhrobinsystems.com](https://dhrobinsystems.com)  
- GitHub: [https://github.com/dhrobinsystems](https://github.com/dhrobinsystems)  
- LinkedIn: [https://linkedin.com/in/dhrobin](https://linkedin.com/in/dhrobin)  
- Portfolio: [https://behance.net/dhrobinsystems](https://behance.net/dhrobinsystems)  
- Contact: [robin@dhrobinsystems.com](mailto:robin@dhrobinsystems.com)

## ⚠️ Disclaimer & Liability Limitation

Use at your own risk. The code, workflows, and scripts provided in this repository (`n8n-hubspot-deal-close-date-slippage-chronic-pusher-bot`) are for educational and architectural demonstration purposes.

- **No Liability:** The author and dhRobin Systems assume no responsibility or liability for any direct, indirect, incidental, or consequential damages resulting from the use, misuse, or deployment of these scripts and workflows.
- **CRM Data, Lead Routing & Alerting Risks:** CRM automation carries inherent risks. Misconfigured filters, incorrect property mappings, bad API calls, or aggressive polling can produce wrong SLA alerts, reassign lead ownership to the wrong people, overwrite CRM data, exhaust API rate limits, flood Slack channels, or cause leads to be missed or mis-routed. Always verify write/mutation behavior and test safely before running against live records.
- **User Responsibility:** You are solely responsible for compliance with applicable laws, regulations, and contracts, including data-protection and privacy rules (such as GDPR, CCPA, and CASL), employment and workplace-monitoring rules that may apply to rep-level performance reporting, API rate limits, and the terms of service of HubSpot, Slack, n8n, and any other provider you connect. You are also solely responsible for proper testing in a safe/staging environment before connecting any scripts to production environments, live CRM data, or live notification channels.

Full text: [DISCLAIMER.md](DISCLAIMER.md) · Licensed under the MIT License.

## License

MIT © 2026 dhRobin Systems · Provided as-is, see the disclaimer.
