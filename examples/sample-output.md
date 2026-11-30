# Sample Output — Deal Close Date Slippage & Stalled Deal Report

Below is a sanitized sample of the manager alert payload and final audit summary produced by the workflow during a staging run (`dryRun: true`) with synthetic placeholder data.

## 1. Formatted Manager Alert Payload (`POST` to `slackWebhookUrl`)

```json
{
  "channel": "#YOUR_SLACK_CHANNEL_NAME",
  "text": "*Deal Close Date Slippage & Stalled Deal Report* (`slippage_2026-11-30T08-00-00-000Z` | Mode: *DRY_RUN*)\n• *Evaluated Deals:* 4 | *New Month/Quarter Pushes:* 2 | *Chronic Pushers:* 2 | *Stalled/Past-Due:* 2\n• *Flagged Deals for Managers:* 3 | *Pipeline Amount Flagged:* $185,000\n\n• *ACME Cloud Expansion (Sample)* (`ID: 10000001`) — Owner: `owner_placeholder_01` | Amount: $95,000 | Push Count: *4* | Close Date: `2027-02-15T00:00:00.000Z` | Reason: `pushed_future_period_and_chronic`\n• *Northwind Logistics Rollout (Sample)* (`ID: 10000002`) — Owner: `owner_placeholder_02` | Amount: $55,000 | Push Count: *3* | Close Date: `2027-01-20T00:00:00.000Z` | Reason: `chronic_push_history`\n• *Harborview Security Audit (Sample)* (`ID: 10000003`) — Owner: `owner_placeholder_01` | Amount: $35,000 | Push Count: *1* | Close Date: `2026-11-10T00:00:00.000Z` | Reason: `past_due_open_deal`"
}