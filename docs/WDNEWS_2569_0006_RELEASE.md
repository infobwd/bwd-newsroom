# Release candidate WDNEWS-2569-0006 — กิจกรรมวันคริสต์มาส

- Issue date: 2026-12-25, as shown on the school-supplied finished newsletter.
- Owner supplied the exact JPEG and requested publication in BWD Newsroom and explicitly approved public publication of this entire newsletter page on BWD Newsroom and GitHub at 08:42 ICT on 2026-12-29. Scope is the single newsletter page; no separate Gallery or source photographs.
- School-supplied JPEG 1086×1536, 783412 bytes, SHA-256 `5e348d23b7436dada2f9582685be8bec6594904a8afab63d15117f1d10007ddc`. Canonical Canva ID not supplied; no Canva edit or export claimed. Catalogue template class WD-05 denotes special event; actual supplied layout preserved.
- Web reader WebP 1086×1536, 471016 bytes, SHA-256 `c8d115861ec0d0732b25979a6d3d0a78480da002af9d8eb9d8d1b3401cbdb5d1`.
- Thumbnail WebP 480×679, 118890 bytes, SHA-256 `ecae837b8ac17b561a4fd6232674304347a4eae10d37bc5c6f7ff92d9bf51ece`.
- One-page A4 raster PDF derived from the supplied page, 590404 bytes, SHA-256 `7da1590a8e9f3db6feeae107e416227ca532088048fb93c1daa4aa97a1ed8535`. Not a native Canva export or 300 DPI print master.
- Original retained in private supplied file; school Drive archive folder not accessible through current connector. No new public Drive permissions, links, or source originals in repo.

## QA
- PASS: visual inspection of source, full WebP and rendered A4 PDF; all content, school name, date, imagery and footer retained. EXIF stripped from public derivatives.
- PASS: catalogue, books, galleries, share-page validators; all existing JS regression tests and six Python tests.
- NOT RUN: local Chromium mobile/desktop visual test (browser binary unavailable); live Pages and physical iPhone QA pending publication. Existing app shell, Gallery, books, earlier issues and PWA untouched.

Rollback: revert the scoped publication commit and redeploy, preserving prior published issues.
