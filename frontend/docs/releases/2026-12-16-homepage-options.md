# Re-Model homepage callouts | Staging | 16 December 2026

[In context under client logos](https://rmu.universalmind.tv/proof/homepage-options/?placement=context#brands) · [In context beside downloads](https://rmu.universalmind.tv/proof/homepage-options/?placement=context#downloads) · [Fixed homepage bar](https://rmu.universalmind.tv/proof/homepage-options/?placement=bar)

These two design studies share an isolated homepage mockup on RMU staging. A places View case studies beneath the client logos and Explore Re-Model Intelligence beside the two PDF links. B keeps both destinations in a bar on this homepage only. The A/B selector is for review. Links open the existing staging Work collection and Intelligence project selection screen. The production homepage and global navigation are unchanged.

RMU staging version `769cf93b-eb0d-4fe9-93fc-96338aa21acb` via the existing `scripts/deploy-rmu-staging.sh` script. The isolated build used the existing lockfile and offline package store. The build completed with the existing image lint warning.

## Verification

- Tested local and public layouts at 13 desktop, tablet, portrait and landscape sizes in separate muted Chromium sessions. Checks covered switching, width, logo navigation, the menu, keyboard dismissal, focus return and the dock while scrolling.
- Followed each placement to the nine-project collection and Intelligence project selection on staging at 1470 × 836 and 390 × 844. Verified direct section links, headline sequence, reduced motion and clearance for the contact footer. Both linked PDF endpoints returned HTTP 200.
- All three new proof files matched the local source over HTTPS.

## SHA-256

| File under public/proof/homepage-options | Digest |
| --- | --- |
| index.html | e1d0aaec1410ba9569c22e006ce65fb72119d872a3dc1ac658b703af2e504f5d |
| options.css | 99871b131fc81977e8ae8eb1dac0eb1e250c284bcea586faa7a285f682abd759 |
| options.js | e513f9bfcd98ba55d0057abc04a773de4ef21b0ceba7129eabb6eb0a72936d3d |
