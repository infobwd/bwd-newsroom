# Release WDNEWS-2569-0005 — พิชิต O-NET

- Issue date: 2026-12-10 (รอบจดหมายข่าว; not independently verified activity date).
- School owner confirmed the saved Canva issue image and instructed website completion on 2026-12-13; authorization covers this single newsletter page, not a separate Gallery or unselected photos.
- Canonical Canva design: `DAHdkxnwalI`, WD-03, approved v01. Persisted Canva copy had the matching title, date, and body before the owner supplied the accepted JPEG.
- Approved source: user-supplied JPEG 1087x1536, 581781 bytes, SHA-256 `d6f0726a7b0e2f2e7f2d8126ed01aac5e5fe1c58c35e535e02c182d70f29e0ff`. Restricted school Drive archive; no private links in repo.
- WebP reader: 1087x1536, 318258 bytes, SHA-256 `2d9b2fdbea61d76acdff00390bcb3c6160d14a6be526cc0a096a5a056cab2bfb`.
- WebP thumbnail: 480x678, 69838 bytes, SHA-256 `6fce7798d64d6466dac18ddbe7facf2b0ceb52169206fab678d535dacbfc63ea`.
- PDF: one A4 portrait page derived from approved JPEG, 835416 bytes, SHA-256 `2351d699cd770239122b690427e79f3307da3068990f0dbf42562293718ea793`; raster-only, not Canva native PDF or 300-dpi print master.

## QA
- PASS: visual review of supplied approved page and rendered PDF; title/date, four classroom photographs, two WD Media screenshots, school branding and QR artwork retained without editing. QR destination scan not independently verified.
- PASS: derived WebP files re-encoded without EXIF/GPS; original retained privately; Drive checksum readback matched all three generated files.
- PASS: text accurately represents the 50 registered O-NET media items, not 50 completed products; example labelled draft.
- PASS: public catalogue uses local versioned assets; no source folder or Canva edit link; existing issues preserved.
- CI and live Pages verification recorded separately via PR/check runs. Real-device QA not run.

Rollback: revert the scoped publication commit and redeploy; retain restricted source and immutable v01 archive.
