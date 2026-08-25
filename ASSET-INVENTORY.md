# Asset Inventory — SKYLOWD Portfolio

Source of truth: the 9 files uploaded by the owner, delivered via the `asset-drop` branch
(commit `9b85ff8`) of this repository. Every original was copied byte-for-byte (sha256-verified)
into `assets/images/` and left untouched. Optimized copies are separate derived files under
`assets/images/web/` — no original was ever overwritten, compressed, or converted in place.

| Asset | Original filename | New filename | Type | Intended website section | Optimization performed |
|---|---|---|---|---|---|
| SKYLOWD logo | `file_00000000cf4c8211961c8cd99805aea7.png` | `assets/images/brand/skylowd-logo.png` | PNG, 2036×772, opaque (no alpha in upload) | Navbar (primary logo), footer | Original kept as-is. Derived: `assets/images/web/skylowd-logo.png` (800w), `assets/images/brand/skylowd-logo-transparent.png` (alpha derived from luminance, background keyed out, wordmark verified intact — RMSE 0.0036 vs original on its own backdrop), `assets/images/web/skylowd-logo-transparent.png` (800w) |
| Profile photo | `1000134373-20kb.jpg` | `assets/images/profile/profile-photo.jpg` | JPEG, 1106×1422 | Hero, About | Derived web copy `assets/images/web/profile-photo.jpg` (700w, q85) |
| At-work photo | `Snapchat-1924430883.jpg` | `assets/images/profile/at-work-photo.jpg` | JPEG, 1080×1920 | Hero badge, About | Derived web copy `assets/images/web/at-work-photo.jpg` (700w, q85) |
| Project 01 — Sydney's Picnic (event promo flyer) | `20250912_100844.jpg` | `assets/images/portfolio/project-01.jpg` | JPEG, 1280×1800 | Portfolio grid, lightbox (full original) | Derived web copy `assets/images/web/project-01.jpg` (900w, q85) |
| Project 02 — AKS Memorial Academy (school admission flyer) | `20251026_033157.jpg` | `assets/images/portfolio/project-02.jpg` | JPEG, 1280×1280 | Portfolio grid, lightbox (full original) | Derived web copy `assets/images/web/project-02.jpg` (900w, q85) |
| Project 03 — Franca's Stitches (fashion brand flyer) | `20251217_141503.jpg` | `assets/images/portfolio/project-03.jpg` | JPEG, 1280×1880 | Portfolio grid, lightbox (full original) | Derived web copy `assets/images/web/project-03.jpg` (900w, q85) |
| Project 04 — Savvy Data Services (telecom price flyer) | `20260130_230113.jpg` | `assets/images/portfolio/project-04.jpg` | JPEG, 1278×1880 | Portfolio grid, lightbox (full original) | Derived web copy `assets/images/web/project-04.jpg` (900w, q85) |
| Project 05 — Radiantskin & Wellness Wave (skincare flyer) | `20251016_233715.jpg` | `assets/images/portfolio/project-05.jpg` | JPEG, 2321×3264 | Portfolio grid, lightbox (full original) | Derived web copy `assets/images/web/project-05.jpg` (900w, q85) |
| Project 06 — Merry Christmas (seasonal greeting card) | `20251219_121438.jpg` | `assets/images/portfolio/project-06.jpg` | JPEG, 1281×1890 | Portfolio grid, lightbox (full original) | Derived web copy `assets/images/web/project-06.jpg` (900w, q85) |

## Notes

- The grid uses the optimized `web/` copies; the lightbox loads the full-resolution originals,
  so the work can be inspected at full quality.
- The navbar uses the **original** logo file as the primary logo (the header background is set
  to the logo's exact backdrop colour, `#FEFEFE`, so it sits seamlessly). The transparent
  variant is kept as a derived/backup asset and used only for the favicon.
- No stock imagery, AI-generated imagery, or images from other repositories are used.
- `main` was not modified; all work lives on `arena/01a039c1-skylowd-portfolio`.
