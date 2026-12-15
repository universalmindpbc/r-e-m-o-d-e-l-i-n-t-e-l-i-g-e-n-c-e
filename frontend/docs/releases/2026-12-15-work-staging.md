# Re-Model Work | Staging | 15 December 2026

[Work](https://rmu.universalmind.tv/proof/work/) · RMU staging version `f4ac6abc-45aa-4faf-b029-ebb6feccd413`

The black footer keeps “We create change through culture.” and Contact Us in view. Only the portfolio scrolls. The header stays accessible. Wide screens show pairs side by side. Phones stack the pair, with a single-card layout for very short portrait screens.

1. USAID and Myanmar
2. I Want In and We Love Sounds
3. We Love Space
4. IFES and Google.org
5. Good Design and Vivid Sydney

The portfolio generator retained the same five groups on a repeat build. Production Work and global navigation remain unchanged.

## Checks

- The existing RMU staging deployment script published only to `rmu.universalmind.tv`. The build passed with one existing image lint warning in AtomicPrompt.
- All nine staging destinations returned HTTP 200. The HTML and CSS served at the proof URL matched the source files byte for byte.
- Local and public staging tests in muted headless Chromium produced matching measurements across 16 viewport sizes. All five groups passed at each size with no clipped text, partial neighbours at rest, overflow or obscured footer.
- Wheel, Page Down, End, menu, Escape and return of focus passed at 1470 × 833 and 390 × 844. The 360 × 640 check used reduced motion.

## SHA-256

| File | Digest |
| --- | --- |
| Proof Work HTML | 7ff8dfa409db5b01d4e61e51f5aecf68d158b2db4cefb02d1a3a4706535bdbc2 |
| Work CSS | 6fd6722de64f5933ee7fe277a81d4054163ac6a8b18ca34ffe7680a4ead0124a |
| Work HTML with public paths, held locally | 71a1da1723c17eac7aa4d475a86774638371f644b08595c6e8ff4d64b57f1204 |
