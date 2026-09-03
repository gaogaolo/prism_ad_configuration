# Ad Configuration Generator Memory

## Current capabilities

- Single-page HTML tool for generating ad aggregation JSON; it does not dispatch configuration to production.
- Supports mediation platforms: `ADMOB`, `MAX`, `XCOLOR`, `TOPON`.
- Supports ad types: `rewarded`, `interstitial`, `Audio`, `appopen`, `native`, `banner`.
- Supports `MULTI_MEDIATION` and `SINGLE` strategy modes.
- Supports importing either a local JSON file or a pasted JSON string, editing the parsed values, and exporting JSON.
- Empty values, empty arrays, and empty objects are omitted from exported JSON.
- Enabled mediation platforms require App ID/App Key as applicable and App Open, Rewarded, and Interstitial ad unit IDs before export.
- Platform cards are ordered by priority descending; dragging a card updates its priority between adjacent cards.

## XColor export contract

- Sources: `admob`, `applovin`, `bigo`, `mobvista`, `fyber`, `monetrix`.
- Each source has an enable switch; only enabled sources with values are exported.
- Each ad type starts with empty Waterfall and Bidding lists; rows are added manually.
- Waterfall rows export `ad_source`, `adUnitId`, required `ecpm`, and optional `placementId`.
- Bidding rows export `ad_source`, `adUnitId`, and optional `placementId`.
- XColor Waterfall/Bidding rows do not export the legacy `id` field.
- Bidding rows do not export `ecpm`.

## Deployment

- GitHub repository: `gaogaolo/prism_ad_configuration`
- Pages source: `main` branch, repository root.
- Pages URL: `https://gaogaolo.github.io/prism_ad_configuration/`
