# Re-Model Intelligence | Research | Staging | 16 December 2026

[Research](https://rmu.universalmind.tv/intelligence/climate-justice/#research) · [Messaging](https://rmu.universalmind.tv/intelligence/climate-justice/#messaging) · [Report](https://rmu.universalmind.tv/intelligence/climate-justice/#report)

The approved Research page uses a fixed December US pilot snapshot, original questionnaire wording and illustrative SurveyBot replies. The top menu places Research between Messaging and Influence. The lower-right shortcut remains in its existing locations. Overview, Engagement, Alignment, Messaging, Influence, Network and Report use their existing information areas. The pilot is separate from historical X analysis and illustrative scores. There are no changes to network recommendations, collection, API budgets, access or production.

The RMU staging script published version `a67b60f9-789c-48c6-9cb5-d3bb190bd2dd`, followed by `4bbae12f-ebe1-4d76-a7b4-44fb8389b6ca` with the approved menu position and enlarged phone sizing. Only rmu.universalmind.tv is routed to this Worker.

## Verification

- Tested the public staging dashboard using a dedicated muted Chromium process with media blocked. Verified navigation order, active item, the Messaging link, lower-right shortcut, return route, all four lightbox views, cohort changes, Escape and focus return. Checked 1470 × 836, 1366 × 768, 1920 × 1080, 768 × 1024, 844 × 390, 430 × 932, 390 × 844 and 320 × 568. The locked stage scales the top menu down on small portrait screens.
- Compared 216 rendered bounds across seven views at three sizes, excluding the intentional navigation change. No geometry changes detected. All 20 network nodes cleared the headings and hub at maximum pulse and selection size in the eight layouts.
- Checked the grouped totals and subsets, the campaign match conditions, and a browser-only simulated campaign mismatch. No individual responses or identifiers are stored in this record.
- Tested the existing insight panels, stage cards, message model, influence caption, network detail and draft supplement. Checked the embedded and standalone report. Downloaded the December edition from staging and confirmed byte equality with the local PDF. Render comparison preserved all 47 original pages, with the December update inserted after the cover.
- Frontend TypeScript, changed-file lint and staging build passed. The site lint still has the AtomicPrompt image warning. Combining generated Worker declarations and browser types in one TypeScript check produced errors on existing JSON reads typed as unknown. This release leaves the shared API typing unchanged.

## Local source and artefact SHA-256

| Path | SHA-256 |
| --- | --- |
| `app/RmuDashboard.tsx` | abd40b30550764676b57e3fd903d97dcb3696ba14163fb066e124f39a2741ee0 |
| `app/survey/rihanna-clf/pilot.json` | 3ed1b298ad47c4d5a046af8c1cb434fcde285ed06f93fd0fac0905bdb7cd8922 |
| `app/survey/rihanna-clf/pilot.ts` | 890d0a6639e03e5b89c09b743a1de67a5e3eb57f258646f6438d09979f2e5921 |
| `app/survey/rihanna-clf/useClfPilot.ts` | 5cab354ecee0184ef800c31e177298b5c2114d7ce2153a4bb0710492618f6cea |
| `app/survey/rihanna-clf/PilotResearch.tsx` | 7e7fb9acccf6b8034ef77901c389388a644a3e6a4fe4e3355ccda4f96f079a3d |
| `app/survey/rihanna-clf/research.css` | 638f7ed3acfe8b3c0e8e3af2850b1e179721e01a7569d271ef18823a6892b1d7 |
| `app/AlignmentInsight.tsx` | 95f24a30d2023758d3a6510d8d8813a0b971891a10fdc1bde84d7daeb193e239 |
| `app/MessagingBrief.tsx` | ceb7bb2aa181212325fbaffddeec25fa6f08cca59235a82d2b48c3805e99477b |
| `app/PipelineAdmin.tsx` | a39c22cd4f8f0e2a713f440333cb5b0e4c75b861f1bb483246e23f2606f77c93 |
| `app/Intelligence.tsx` | 89d7f4de14629cafb0fa874697a01a178b208bc9b84db8f9c414b177e0c02999 |
| `app/network/Network.tsx` | f855e11a4036e873677b30d601f78f2422fd79e55683c218de58a8dbfd417323 |
| `app/network/report/page.tsx` | bce4bc3d457fe28efaab1cde36885dd6d10393f01333ac04c3c598803ed497c3 |
| `app/report/ReportReader.tsx` | b8c6fce8654bed542a1a92fd2730c690e0c24f06dd65669476bb57d60f5bf103 |
| `app/report/report-content.ts` | 89c68f44a5d2cf87c9509f65a799dcf765f093b79a1a6fe5c23e9112fe9ac5b6 |
| `app/report/canonical-report.md` | 6c6ac5353070ee13709c6d06722b2aacb38d647deb2377b06f7e26495aac3f9a |
| `app/report/canonical-report.ts` | 5425b91a3a00087a7442f936f3ab79a84ff6d9b1b1e1e60fdaf2824805d6af01 |
| `scripts/build-pilot-report.py` | 0d0ded5102098ffe001c1b6bfe932ce8d1c6360e3c9d5204c70bddc5de7c86b6 |
| `public/Rihanna_Climate_Justice_Strategic_Impact_Report_Dec2026.pdf` | 503a255fa69ec9768a32e80b89a6663b8122dd47ea1a2f154553590f01bf0127 |
