# Changelog

All notable changes to this WorkBuddy skill "Industry Leader Analysis" will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.1.0] — 2026-06-20

### Added
- Interactive HTML report generation (Phase 5 of analysis workflow)
- `assets/report_template.html` — dark-themed glassmorphism report template with 6-tab navigation
- `references/html_fill_guide.md` — comprehensive guide for filling HTML template placeholders
- Tab-based navigation with smooth animations
- Sortable tables (click column headers to sort by market cap, PE, etc.)
- Real-time company search filtering (by name/code/sector)
- Risk keyword search filter for company risk cards
- Score bar visualization for industry attractiveness ratings
- Responsive design for mobile/tablet viewing

### Changed
- Updated SKILL.md description to mention HTML interactive output
- Added Phase 5 section to SKILL.md workflow documentation
- Updated resource references section

## [1.0.0] — 2026-06-20

### Added
- Initial release of Industry Leader Analysis skill
- 4-phase analysis workflow:
  - Phase 1: Industry scope and overview
  - Phase 2: Identify top 5-8 listed companies by market cap
  - Phase 3: Deep-dive data collection for each company
  - Phase 4: Structured Markdown report generation
- `references/report_template.md` — Markdown report structure with 6 chapters
- `references/analysis_framework.md` — Risk analysis framework (4 dimensions × 12 subcategories) and sentiment scoring methodology (5-axis system)
- Support for company analysis dimensions: basic info, financial metrics, index membership, risk matrix, sentiment tracking
- Chinese market conventions: red for gains/bullish, green for losses/bearish
- Trigger phrase recognition for industry analysis requests
- Project-level skill installation support
