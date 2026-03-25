# Amazon Campaign Auditor

> Automated health checks and restructuring recommendations for Amazon PPC campaigns.

**Coming Soon** - Under active development.

## What It Does

Feed it your campaign data, get actionable recommendations:

- **Structure Audit** - Detect naming violations, orphan campaigns, missing match types
- **Performance Triage** - Classify campaigns as Keep / Pause / Restructure based on configurable thresholds
- **Cannibalization Detection** - Find overlapping targeting across campaigns
- **Budget Waste Alerts** - Identify campaigns burning budget with no conversions
- **Restructuring Plan** - Get a step-by-step migration plan with bulk sheet output

## Audit Checks

| Check | What It Catches |
|-------|----------------|
| Naming Convention | Inconsistent or missing campaign naming patterns |
| Match Type Coverage | ASINs without broad/phrase/exact coverage |
| Negative Keyword Gaps | Missing cross-negation between campaigns |
| Zombie Campaigns | Active campaigns with zero sales in 30+ days |
| ACOS Outliers | Campaigns significantly above target ACOS |
| Budget Capping | Campaigns hitting daily budget before end of day |

## Roadmap

- [ ] Core audit engine
- [ ] Campaign data import (bulk sheet CSV)
- [ ] Configurable thresholds and rules
- [ ] Restructuring plan generator
- [ ] Report output (Markdown + Excel)
- [ ] CLI interface

## Built By

**[Adlevate](https://adlevate.de)** — Amazon PPC Agency building AI-powered tools for sellers and agencies.

## License

MIT
