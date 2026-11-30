# Changelog

All notable changes to `n8n-hubspot-deal-close-date-slippage-chronic-pusher-bot` will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [v1.0.0] - 2026-11-30

### Added
- Importable n8n workflow (`workflow.json`) with daily schedule trigger, runtime config node, HubSpot open-deal search, UTC month/quarter close-date slippage detection, `close_date_push_count` tracking, stalled/past-due deal flagging, dry-run mutation gate, and manager alert summary builder.
- Comprehensive engineering documentation in `README.md`, liability and automation risk notice in `DISCLAIMER.md`, MIT license in `LICENSE`, environment template in `.env.example`, Git ignore rules in `.gitignore`, and sanitized sample output in `examples/sample-output.md`.