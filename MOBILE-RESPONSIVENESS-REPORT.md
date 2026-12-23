# YARD Bronze Sculpture Casting — Mobile responsiveness report

Audit date: 2026-12-23  
Architecture: standalone HTML/CSS/JavaScript

## Findings

The local stylesheet has a mobile-only portfolio filter strip that used a negative right margin to bleed to the viewport edge (`.portfolio-filters`). It is designed to scroll internally, but extending beyond the content wrapper is an avoidable page-width risk at narrow widths. I changed it to remain inside the wrapper while retaining its own horizontal scrolling.

Other source-level pressure points were intrinsic minimum widths in mobile grid/flex children, media controls/iframes, and long user-entered or contact text. I added mobile-only `min-width: 0`, `max-width: 100%`, and wrapping safeguards. No body-level `overflow-x: hidden` was added. The live site could not be inspected, so these are verified local-source risks/fixes, not a browser-confirmed root cause for the deployed page.

## Files and selectors changed

- `index.html`
  - `.portfolio-filters`: removed the negative right bleed and kept the horizontal scroll contained within `.wrap`.
  - Mobile (`max-width: 650px`) safeguards for `.wrap`, `.nav-inner`, section grids, cards, form controls, media, map iframe, long text and buttons.
  - Kept existing mobile column choices: services and videos remain one column; gallery, process showcase, why list and footer remain two columns where already intended.
- `MOBILE-RESPONSIVENESS-REPORT.md`
  - This audit and manual test record.

Desktop/tablet rules were not changed; all new layout safeguards are scoped to the existing mobile breakpoint.

## Static checks

- Inline JavaScript syntax check: passed.
- No `overflow-x: hidden` rule was added to `body` or `html`.
- Global `box-sizing: border-box` remains in place.
- Local fragment links, image paths, labels, media/container sizing and viewport breakpoints were inspected in source.
- Portfolio filter scrolling remains on the filter element itself.

## Browser viewport testing

No mobile browser test was completed. Google Chrome is installed, but both headless and normal launches terminated before loading the page due to sandbox/Crashpad permission errors. Starting a local HTTP server was also denied (`PermissionError` binding port 8000), and the live URL could not be opened by the available web inspector. I therefore did not measure `document.documentElement.scrollWidth` or claim overflow-free results.

| Viewport | Browser result |
|---:|---|
| 320px | Not tested; browser unavailable |
| 360px | Not tested; browser unavailable |
| 375px | Not tested; browser unavailable |
| 390px | Not tested; browser unavailable |
| 414px | Not tested; browser unavailable |
| 430px | Not tested; browser unavailable |
| 768px tablet | Not tested; browser unavailable |
| 1366px laptop | Not tested; browser unavailable |
| 1920px desktop | Not tested; browser unavailable |

## Remaining verification

The deployed site may not yet match this local source. After deployment, open the site in a browser and, at each width above, run this in DevTools:

```js
({ viewport: window.innerWidth, document: document.documentElement.scrollWidth })
```

Confirm the values match, then inspect the header, hero, signature artwork, founder, service cards, process, videos, gallery and contained filter scroller, lightbox, contact form, map and footer. Check console and Network errors. Also test a narrow viewport with the filter strip and lightbox open; the filter strip may scroll internally, while the page itself should not scroll sideways.
