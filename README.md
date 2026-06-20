# Industry Leader Analysis — WorkBuddy Skill

[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](LICENSE)
[![WorkBuddy Skill](https://img.shields.io/badge/WorkBuddy-Skill-648cff)](https://www.codebuddy.cn)

> A WorkBuddy Skill for in-depth analysis of leading A-share listed companies in any industry sector.

## Overview

**Industry Leader Analysis** (`industry-leader-analysis`) is a WorkBuddy skill that systematically analyzes the top publicly traded companies in any given industry. It generates a comprehensive, structured report covering:

- 📊 **Industry Overview** — Market size, growth drivers, competitive landscape
- 🏢 **Company Profiles** — Detailed financials, business segments, and competitive advantages for top 5–8 companies
- 📈 **Index Membership** — Coverage across CSI 300, CSI 500, STAR 50, ChiNext, thematic indices, and MSCI China
- ⚠️ **Risk Matrix** — Industry-wide and company-specific risks with severity ratings (🔴 High / 🟡 Medium / 🟢 Low)
- 🔥 **Sentiment Tracker** — Major public sentiment events with direction, impact level, duration, and heat scoring
- ⭐ **Investment Evaluation** — Attractiveness scoring, company ranking, and key tracking indicators

### 🆕 HTML Interactive Report

In addition to Markdown output, this skill generates an interactive HTML report featuring:

- Tab-based navigation across 6 sections
- Sortable and filterable data tables
- Real-time risk keyword search
- Visualized score bars for industry attractiveness
- Dark-themed glassmorphism design

## Quick Start

### Installation

This skill is designed for [WorkBuddy](https://www.codebuddy.cn). Install it via the WorkBuddy skill marketplace or manually:

1. Download the latest release
2. Copy the skill folder to `~/.workbuddy/skills/` (personal) or `.workbuddy/skills/` (project)
3. Restart WorkBuddy or reload skills

### Usage

Simply ask WorkBuddy a question like:

- "分析人工智能行业的头部上市公司"
- "新能源行业有哪些龙头？"
- "半导体行业最近有什么风险？"
- "帮我看看医药行业的上市公司情况"
- "Analyze the leading companies in the AI industry"

WorkBuddy will automatically trigger this skill and generate a full analysis report.

## Skill Structure

```
industry-leader-analysis/
├── SKILL.md                              # Main skill definition & workflow
├── README.md                             # This file
├── README_zh.md                          # Chinese documentation
├── LICENSE                               # Apache 2.0
├── CHANGELOG.md                          # Version history
├── .gitignore
├── assets/
│   └── report_template.html              # Interactive HTML report template
└── references/
    ├── report_template.md                # Markdown report structure template
    ├── analysis_framework.md             # Risk & sentiment scoring methodology
    └── html_fill_guide.md                # HTML template filling guide
```

## Report Sections

| # | Section | Content |
|---|---------|---------|
| 1 | Industry Overview | Definition, market size, growth drivers, development stage |
| 2 | Leading Companies | Comparison table + detailed profiles with financial metrics |
| 3 | Index Membership | CSI 300/500/STAR 50/ChiNext coverage matrix, ETF flows |
| 4 | Risk Matrix | Industry risks + company-level risks (24 risk items tracked) |
| 5 | Sentiment Tracker | Major events timeline, sentiment scores, price-linkage analysis |
| 6 | Evaluation | Attractiveness scoring, stock ranking, key tracking indicators |

## Key Features

- **Multi-layered Analysis**: 4 risk dimensions (systemic, operational, financial, valuation)
- **Sentiment Scoring**: 5-axis scoring system (direction, impact, duration, heat, probability)
- **Cross-analysis Matrix**: Risk × Sentiment correlation for nuanced interpretation
- **Search-enhanced**: Builds targeted keyword groups for comprehensive data gathering
- **Dual Output**: Both Markdown (easy to share) and HTML (interactive, presentation-ready)

## Requirements

- WorkBuddy with internet access (for real-time market data search)
- Optional: `westock-data` CLI for local financial data integration

## License

This skill is licensed under the Apache License 2.0. See [LICENSE](LICENSE) for details.

## Credits

Created for the [WorkBuddy](https://www.codebuddy.cn) skill ecosystem. Part of the stock analysis toolkit used by the stock-partner-roundtable team.
