# Re-Model Work filters | 15 December 2026

[Interactive proof](https://rmu.universalmind.tv/proof/work-filters/) · [Music in Australia](https://rmu.universalmind.tv/proof/work-filters/?focus=music&territory=australia) · [Existing layout](https://rmu.universalmind.tv/proof/work/)

RMU staging version `d244b702-24a8-4ad3-9ddc-cc63bd4e780c` via `scripts/deploy-rmu-staging.sh`. No production or global menu changes.

Focus and Territory share the existing title row with the barcode. Small screens use a single Filter button. A compact header control keeps the filters accessible after the title scrolls away. The footer stays visible. Clear filters restores the original order and groups. The eight focus areas and six territories are proposed classifications for this proof.

## Checks

- Local and public staging runs passed across 16 viewport sizes in muted Chromium. Each run exercised every focus and territory, combinations, clearing, disabled empty combinations, a single result, filter access after scrolling, Escape, keyboard focus and the existing navigation.
- An independent mobile tap check opened the selector. Loading the filtered URL directly returned I Want In and We Love Sounds.
- The three proof files matched their source bytes. The existing proof HTML and CSS retained their prior hashes. All nine case study links returned HTTP 200.
- The staging build passed with one existing image lint warning in AtomicPrompt.

## SHA-256

| Proof file | Digest |
| --- | --- |
| index.html | 961d6b7470b1a6786c666132495e0d869bb32f88c94c91c9ba62efafc8706097 |
| filters.js | 3ccd62ede1b15a93bd45b6b353b63dac766304f074181960a71c19dabd1cb180 |
| filters.css | 2af88dd56f58eb61e8afa37419bc292a9628b536daf29dcc6a7bc4acd09b266a |
