# Drop folder — full-size screenshots

**Put original screenshots here** (Desktop exports, Finder files — not chat pastes).

Chat compresses images. Files dropped in this folder stay full resolution.

## How to use

1. Copy or drag screenshots into this folder (`drop/`)
2. Tell me in chat: **“process drop”** (or anything that means process new assets)
3. I will:
   - Open each file and identify what it is
   - Rename to `YYYY-MM-DD_short-description.ext`
   - Move it into the right `_assets/` folder
   - Log it in `activity-log.md` + `_assets/README.md`
   - Wire it into the HTML report when it belongs there
4. This folder should end up empty (or only this README)

## Destination folders

| If the screenshot is… | It goes to |
|------------------------|------------|
| Google Business Profile / Maps listing | `_assets/YYYY-MM/gbp/` |
| Google reviews / reply UI | `_assets/YYYY-MM/reviews/` |
| Squarespace (pages, SEO, traffic, AI Visibility) | `_assets/YYYY-MM/squarespace/` |
| Google Search Console | `_assets/YYYY-MM/gsc/` |
| Google Analytics | `_assets/YYYY-MM/ga4/` |
| Vendor / tool invoices or dashboards | `_assets/YYYY-MM/vendors/` |
| Anything else | `_assets/YYYY-MM/misc/` |

## Tips

- Prefer **quality WebP** when filing into `_assets/` (convert from Desktop PNG with `cwebp -q 90` or similar).
- Keep the original filename if you want — I’ll rename.
- Several files at once is fine.
- Optional: prefix with a hint, e.g. `gbp-hours.png` or `gsc-sitemaps.png`, to speed filing.

**Path:** `/Users/ernest/Documents/GitHub/Wilson Law/drop/`
