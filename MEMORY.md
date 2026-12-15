# Ad Configuration Generator Memory

## Current capabilities

- Single-page HTML tool for generating ad aggregation JSON; it does not dispatch configuration to production.
- Supports mediation platforms: `ADMOB`, `MAX`, `XCOLOR`, `TOPON`.
- Supports ad types: `rewarded`, `interstitial`, `Audio`, `appopen`, `native`, `banner`.
- Supports `MULTI_MEDIATION`, `SINGLE`, and `FORMAT_AUCTION` strategy modes; `FORMAT_AUCTION` includes editable root `formats` with Rewarded/Interstitial defaults and optional App Open.
- Supports optional root `preload` configuration with `onInit`, `afterShow`, `foregroundOnly`, `retryOnFail`, and selectable full-screen `formats`; the default values match the SDK document.
- Supports optional root `readiness.readyRatio` configuration (default `0.5` when enabled), with import/export support and validation limited to the documented `0`–`1` range.
- Supports importing either a local JSON file or a pasted JSON string, editing the parsed values, and exporting JSON.
- Empty values and empty arrays are omitted from exported JSON except meaningful `preload.formats`/root `formats` empty arrays; intentionally enabled XColor sources with no credential fields are retained as `{}`.
- Enabled mediation platforms require App ID/App Key as applicable and Rewarded and Interstitial ad unit IDs before export; App Open is also required for `ADMOB` and `MAX`, and optional for `TOPON`.
- Platform cards are ordered by priority descending; dragging a card updates its priority between adjacent cards.

## XColor export contract

- Sources: `admob`, `applovin`, `bigo`, `mobvista`, `fyber`, `appluck`, `okspin`, `monetrix`, `gameluck`.
- Each source has an enable switch; only enabled sources with values are exported.
- Each ad type starts with empty Waterfall and Bidding lists; rows are added manually.
- Waterfall rows export `ad_source`, canonical `id`, required `ecpm`, and optional `placementId`.
- Bidding rows export `ad_source`, canonical `id`, and optional `placementId`.
- Imports accept both canonical `id` and legacy `adUnitId`; exports use `id`.
- Bidding rows do not export `ecpm`.
- Timeout exports use canonical `auctionMs` (default `15000`, i.e. 15s); imports also accept legacy `formatAuctionMs` and `mediationAuctionMs`.
- Imported credential aliases such as `appid`/`app_id` are normalized to `appId` on export.

## Deployment

- GitHub repository: `gaogaolo/prism_ad_configuration`
- Pages source: `main` branch, repository root.
- Pages URL: `https://gaogaolo.github.io/prism_ad_configuration/`
