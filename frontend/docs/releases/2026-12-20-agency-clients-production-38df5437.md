# Re-Model · Production · 20 December 2026

Published the approved [agency and private directory update](2026-12-20-rmu-staging-5467ea9a.md) and [company and CRM presentation update](2026-12-20-rmu-staging-38df5437.md) through the existing Cloudways release process.

The [homepage](https://re-model.co/#rm-companies) and metadata identify Re-Model as a global social impact agency. The footer lists the Australian and US companies, links the ABN to the Australian Business Register and retains the acknowledgement and design credit. The [wiki](https://re-model.co/read/), [reading guide](https://re-model.co/llms.txt), [full text](https://re-model.co/llms-full.txt), [JSON](https://re-model.co/read/resources.json) and [reading sitemap](https://re-model.co/read/sitemap.xml) now cover [Entertainment](https://re-model.co/together/) and [Critical Minerals](https://re-model.co/cm/). The existing WordPress sitemap remains available.

## Verification

- All nine agency release files and all nine final CRM files matched their deployed hashes. Rollback copies were verified. Authentication, profile IDs and record storage are unchanged.
- All 41 standard and ten mobile URL checks passed. The wiki includes 11 sections and 16 canonical sitemap entries. A muted browser verified links from five entry points at four sizes, including touch and keyboard navigation. The reader also worked without JavaScript.
- The public guide returned OpenAI text answers for the agency summary, company registrations, the proposed Australian pilot and the Together presentation. The interface matched the responses and displayed the requested links.
- Signed-in checks covered both planning views at five sizes, directory totals, a regional contact and an entertainment profile opened from another category. The CRM notice explains the use of names and roles. Private notes and email addresses stayed outside the tested assistant requests. Signed-out requests for private state and assistant access were denied. No CRM records were edited and no outreach was sent.

## SHA-256

- `llms.txt` · `805b6f7e63c7a54de6732f523c84e985378ab499756762ddfb996f1865fdf28f`
- `llms-full.txt` · `4e979ec4e0de6e281f36ddbfa45739e4a46a8f2fee7b326ba268113e68f50f71`
- `ask/agency.js` · `05a4679bde196c76110ac524e552857fe99271ec03bda082f4e2e1af913b0608`
- `read/index.html` · `106cb4e47882285c1924c68664ec7cf48b98b06658924aad9889e1a53d137a94`
- `read/resources.json` · `cb0aa92147954ba6db9c8826d94c5735f3e9d3cfcf5e4563a74cb57d5d64ca38`
- `read/sitemap.xml` · `d31e0edfad1a979026ac9df989deddf1e270741585ce12e3e80f4dea9c4765d7`
- `wp-content/mu-plugins/re-model-wiki.php` · `8c55c2d2bcfa2ac49a15a1ab2e622e0046ce5af8c2a14518a68a99bf101a8e36`
