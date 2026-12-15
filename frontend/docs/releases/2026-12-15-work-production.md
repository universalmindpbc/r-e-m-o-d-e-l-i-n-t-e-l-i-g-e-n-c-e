# Re-Model Work | Production | 15 December 2026

[Work](https://re-model.co/work/) · [Music in Australia](https://re-model.co/work/?focus=music&territory=australia) · [Staging checks](2026-12-15-work-filter-proof.md) · [Layout checks](2026-12-15-work-staging.md)

The Work page now shows the green tagline throughout the collection. Projects appear in pairs, with We Love Space featured on a separate screen in the original order. Visitors can filter by Focus and Territory, share a filtered link and clear their selection. Small screens and the scrolled header use a single Filter control.

## Scope

Only the Work index and three versioned assets changed. The nine case study pages, global navigation, homepage and noindex policy are unchanged. The page remains publicly accessible by direct link.

The approved staging CSS and JavaScript were deployed through the existing Cloudways application. The index uses the existing production collection paths. The previous index was saved privately. Each new asset matched the local copy over HTTPS before the index switch. The cached directory response was refreshed only for /work/ and the one-use refresh hook was removed.

## Verification

- All 16 checked Work resources matched the expected SHA-256 digests. The homepage still matched its pre-release digest.
- Both the default link and the filtered link served the updated index on cache hits with desktop and mobile Safari user agents.
- Muted Chromium checks passed across 16 desktop, tablet and phone viewport sizes. They covered all eight focus areas, six territories, combined selections, resets, single results, keyboard controls, the mobile selector and the header shortcut.
- Twelve production screenshots matched the staging screenshots byte for byte. These covered the desktop and mobile initial views, both selectors, Music, Music in Australia and Thailand.
- The filtered link returned I Want In and We Love Sounds. Desktop clicks and mobile taps opened We Love Sounds and USAID, and Back to Work restored the nine-project collection on all four journeys.

## Production SHA-256

| Path | Digest |
| --- | --- |
| /work/index.html | c88b975b553e98ab14594bf14ac07c4f80648ba48bf5982946b466a16968a795 |
| /work/assets/work-6fd6722de64f.css | 6fd6722de64f5933ee7fe277a81d4054163ac6a8b18ca34ffe7680a4ead0124a |
| /work/assets/filters-2af88dd56f58.css | 2af88dd56f58eb61e8afa37419bc292a9628b536daf29dcc6a7bc4acd09b266a |
| /work/assets/filters-3ccd62ede1b1.js | 3ccd62ede1b15a93bd45b6b353b63dac766304f074181960a71c19dabd1cb180 |
| Previous /work/index.html | 30dee279a887429c3d371a7a5e4e9c507f9be93a97990de466b4617456fa7901 |
