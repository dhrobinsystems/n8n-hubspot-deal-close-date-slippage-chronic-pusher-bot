```markdown
# Disclaimer & Liability Limitation

**Project:** `n8n-hubspot-deal-close-date-slippage-chronic-pusher-bot`  
**Copyright:** © 2026 dhRobin Systems

## 1. General Notice

Use at your own risk. The code, n8n workflows, configurations, documentation, and sample files provided in this repository (`n8n-hubspot-deal-close-date-slippage-chronic-pusher-bot`) are provided for educational and architectural demonstration purposes on an "AS IS" and "AS AVAILABLE" basis, without warranties of any kind, express or implied, including but not limited to warranties of merchantability, fitness for a particular purpose, accuracy, completeness, or non-infringement.

## 2. No Liability

The author and dhRobin Systems assume no responsibility or liability for any direct, indirect, incidental, special, exemplary, or consequential damages—including, without limitation, loss of revenue, loss of pipeline or forecast accuracy, data corruption or loss, service interruptions, API rate-limit throttling, or reputational harm—resulting from the use, misuse, modification, or deployment of these scripts and workflows.

## 3. CRM Data, Pipeline Reporting & Alerting Risks

CRM and revenue operations automation carries inherent operational risks:

- **Incorrect Property Mutations:** Misconfigured property names, stale baseline dates (`last_seen_closedate`), or race conditions during concurrent edits can increment counters unexpectedly or overwrite deal tracking fields.
- **Misleading Deal Slippage & Stall Flags:** Automated thresholds for push count or inactivity days do not capture all commercial context (such as customer-requested procurement delays or legal reviews) and may misclassify normal deal progression as chronic pushing or stalling.
- **Alert Fatigue & Channel Noise:** Misconfigured thresholds, broad filters, or test runs pointed at live channels can flood sales management channels with noisy or inaccurate escalations.
- **API Rate Limits & Quota Exhaustion:** Polling or patching large deal volumes without proper batching, pagination limits, or retry backoff can consume HubSpot API quotas or trigger HTTP `429` rate limits across connected integrations.

Always verify write/mutation behavior (`dryRun: true` first), isolate synthetic test records (`zzz_TEST_`), and validate outputs in a non-production environment before running against live CRM records.

## 4. User Responsibility & Compliance

You are solely responsible for:

- Compliance with all applicable laws, regulations, and contractual obligations, including data-protection and privacy laws (such as GDPR, CCPA, and CASL) and workplace or sales-performance monitoring rules that may apply when reporting deal slippage metrics associated with sales representatives.
- Adhering to API rate limits, fair-use policies, and Terms of Service for HubSpot, Slack, n8n, and any third-party services connected to this workflow.
- Conducting thorough testing in a safe/staging environment with synthetic or non-production records before enabling live CRM mutations or production notifications.