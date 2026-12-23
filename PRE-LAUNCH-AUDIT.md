# YARD BRONZE SCULPTURE CASTING — Pre-launch website audit

Audit date: 2026-12-23  
Scope: standalone `index.html`, referenced local assets, SEO files, gallery/form scripts, responsive CSS and existing media references.

## Tests performed

- Parsed the page with Python's HTML parser; checked landmark counts, section balance, duplicate IDs, headings, labels, image alt/dimensions, and internal fragment links.
- Ran `node --check` against the inline JavaScript.
- Checked every portfolio record against the image directory and decoded all 33 company photographs with ImageMagick.
- Resolved static local image/logo/favicon references and inspected both MP4 files with `ffprobe` and `ffmpeg`.
- Reviewed portfolio filter/lightbox/swipe code, enquiry validation and message construction, file validation, external link `rel` values, and frontend source for upload requests or embedded credentials.
- Inspected responsive CSS breakpoints and calculated contrast for selected small text colors.
- Attempted a headless Chrome run and a local HTTP server. Chrome exited before loading the page (exit 134), and the server could not bind to port 8000 (`PermissionError: Operation not permitted`). Therefore no browser session was available.

## Passed checks

- One `<main>` landmark and one `<nav>` landmark; all 11 sections close correctly. No duplicate IDs were found.
- All 25 internal fragment links resolve to an existing ID. Every form label points to a field.
- All nine static `<img>` elements have descriptive alt text and intrinsic dimensions. The gallery also sets each photograph's dimensions from portfolio data.
- All 33 company portfolio records are unique by filename, point to existing files, and decode. All company photos remain represented once in the All Works data.
- Local logo, favicon and static image paths resolve. Below-the-fold images use lazy loading; the first portfolio items are eager, later items lazy, and videos use `preload="none"`.
- Inline JavaScript passes `node --check`.
- Every `target="_blank"` link has a `rel` attribute. Form text is placed into text nodes or encoded URLs; no reference-image upload request exists.
- Full name, phone and project description have required validation. File selection allows JPG/JPEG/PNG/WEBP, multiple files, 10 MB per file and 25 MB total. Preview URLs are revoked when the list rerenders/removes entries.
- WhatsApp uses the requested YARD number and opens a prepared draft for customer review. The page does not claim a message was sent. Email is only an editable `mailto:` draft; the page does not claim delivery. Selected files are local previews and are not attached or uploaded.
- No SMTP password, email API key or other delivery credential is present in frontend code.
- The muted placeholder and footer text colors were brightened slightly after contrast checks (approximately 5.5:1 and 5.0:1 on their backgrounds).
- The Google Fonts URL now escapes query-string ampersands correctly.

## Failed checks / launch blockers

- **Browser runtime checks were blocked:** no page was loaded in Chrome, so navigation clicks, portfolio filters, lightbox controls, keyboard/swipe handling, form interactions, responsive rendering at the requested viewport widths, image cropping, map layout, video playback, and browser-console/network errors were not browser-tested.
- A local HTTP server could not start in this environment because socket binding was denied. The installed `tidy` binary is an older HTML checker that rejects HTML5 elements such as `<main>` and `<nav>`; its output is not a valid HTML5 conformance result.

## Issues fixed during audit

- Escaped `&` characters in the Google Fonts URL.
- Added lazy loading and asynchronous decoding to below-the-fold About and monumental images; prioritized the hero image.
- Lightened muted placeholder and footer text colors to meet the checked contrast threshold.
- Confirmed the Contact form has no old auto-submit handler or hidden upload endpoint.

## Remaining issues

- The largest current raster assets are `public/images/google-business/unnamed.png` (2.42 MiB), both Sacred Heart PNG copies (2.40 MiB each), and `public/images/google-business/unnamed (25).jpg` (1.82 MiB). Originals were not modified. Consider creating optimized derivatives after a visual comparison.
- Both videos are present at their exact expected paths and have H.264/AAC streams. `ffmpeg` decoded them, with non-monotonic DTS warnings; browser playback still needs a real browser check.
- Email delivery requires a configured HTTPS backend/email provider; image transmission requires that backend plus an explicit storage/retention policy. Current previews stay in the visitor's browser.
- Replace `your-final-domain.example` and the Google Search Console verification placeholder before production deployment.
- Google Maps and Google Fonts require network access; their live requests were not checked here.

## Manual testing instructions

1. From the project root, run `python3 -m http.server 8000` on a machine that permits local server binding. Open `http://localhost:8000` in Chrome or Safari and inspect the browser console and Network panel.
2. Check the header, hero, signature image, About image, foundry map, and portfolio at widths 375, 430, 768, 1366 and 1920 px. Look for horizontal overflow, overlap and unexpected crops.
3. Click each nav link. Test every gallery filter, open photos, use lightbox previous/next, Escape, left/right arrows, and swipe on a touch device.
4. Click both video controls and confirm playback, pause behavior and the unavailable-file fallback state.
5. Try the form empty, then fill required fields. Add valid JPG/JPEG/PNG/WEBP images, remove one, try unsupported and oversized files, and exceed the aggregate limit. Verify previews are local only.
6. Prepare a WhatsApp draft and inspect its details without sending. Prepare an email draft and confirm a mail client opens if configured; do not interpret opening a draft as delivery.
7. Check at least one narrow and one wide viewport with keyboard-only navigation, visible focus, form labels, status messages, and external-link behavior.
