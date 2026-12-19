# Re-Model Clients · Production · 19 December 2026

[Clients](https://re-model.co/clients/) now includes the cross-sector view from [approved staging version b2c8a197](https://github.com/universalmindpbc/r-e-m-o-d-e-l-i-n-t-e-l-i-g-e-n-c-e/blob/35b580a1631c279dfe70917f69602459786f4c87/frontend/docs/releases/2026-12-19-rmu-staging-b2c8a197.md). The update covers the private workspace, the sign-in view selection, the list of editable profile IDs and the Clients entry. The previous entry remains available for rollback. Existing authentication, record storage and assistant settings are unchanged.

## Verification

All nine Cloudways files matched their release hashes after publication. Stored lead file counts and metadata matched the pre-release checks. The live sign-in page matched the approved build. Signed-out requests for session recovery, records and voice access returned HTTP 401.

All 107 tests passed. A muted browser checked the live sign-in page with an isolated session and the verified production workspace at four viewport sizes from 320 to 1440 pixels wide. Tests covered the category link, returning sessions, profiles, regional links, filtering, Network, Zen mode, and saving and reloading sample data. The checks made no live lead edits.

## SHA-256

- Workspace · `eeafe14fcec6c589f5d350a775ca797e8959844eb0d6595b90640230ba177fd9`
- Sign-in · `da9dfa5fc888364ce4e39f8d85fc59e02eb1914919d83a2c7c50023cfc91f19f`
- Profile IDs · `67b215ee5c1e35c32bc994373dd7e449b942776ecc38134fe4839ca1da3f1960`
- Entry · `69bcba81c495516c1899602311bb95dd3ea0fa856e87200e8ad023b6a1fa7c8e`
