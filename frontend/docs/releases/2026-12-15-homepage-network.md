# Re-Model homepage and Climate Justice Network | 15 December 2026

[Homepage](https://re-model.co/) · [Climate Justice Network](https://re-model.co/intelligence/climate-justice/#network)

The homepage opens with “We create change through culture.” The green categories fade in from 2.5 to 4.5 seconds. Both fade out together. The second headline appears alone. The cycle repeats every 20 seconds. Reduced motion keeps the first headline and categories visible.

Evidence & method keeps Close in view as the notes scroll. Closing returns focus to the summary. The panel reopens at the top.

## Production verification

- The approved staging source matched the recorded hashes. The homepage filter passed a PHP 8.2 test against the previous page with the menu and all later sections preserved.
- The original homepage URL served the updated markup on cache hits for Safari desktop and mobile user agents after refreshing the homepage in Breeze and Varnish. The temporary refresh hook was removed.
- The production opening matched the staging headline, barcode and contact positions at 13 viewport sizes. Timed desktop and mobile tests ran through the second cycle. Menu navigation and reduced motion passed.
- At four viewport sizes the Network displayed 20 accounts, scrolled to the last note, retained the Close control, returned focus, reopened at the top and closed with Escape.
- Only the Climate Justice entry switched to the new Intelligence assets. Survey intake, project access and global navigation remain unchanged.

## Release checksums

| File | SHA-256 |
| --- | --- |
| Homepage filter | 19ed27c8fd11c949acdccbfcd56e37f16c3ce12a6374dbf7fec90e77b72ae6d4 |
| Climate Justice entry | a883bb84be5f7fda2476ca0d28d8838500ca290556187ebaed3ed8f273d4b64a |
| app-8f8bed46f78aa4f9.js | 5821d8d10a9c62c63086f7e200d75e69f32023c6789739945e1fe838d23cf48c |
| app-8f8bed46f78aa4f9.css | 46c7f6fca94b1bb22028f9381161af31093cb35d0f5211d40117cc35ed01beef |
