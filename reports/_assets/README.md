# Assets

Screenshots, exports, and evidence used for audits and monthly reports.

## Drop full-size screenshots here first

**Inbox:** [`../drop/`](../drop/) — put original Desktop/Finder screenshots there, then say **“process drop”** in chat.

I’ll rename, file into the folders below, log them, and update the report. Prefer this over pasting into chat (chat downsizes images).

**Rule:** Every filed asset gets logged in `activity-log.md` and referenced in findings / monthly reports.

## Subfolders

Screenshots are grouped by **report month**, then by source: `YYYY-MM/<source>/YYYY-MM-DD_name.ext`. The report month is the month the report covers, so a Nov 4 capture for the October report lives in `2026-10/`. Each month folder has a `README.md` checklist of the screens to capture. Undated references live in `reference/`.

| Folder | Put here |
|--------|----------|
| `drop/` → see repo root `drop/` | Inbox only — do not leave files here long-term |
| `YYYY-MM/gbp/` | Google Business Profile (info, categories, services, hours, photos, dashboard) |
| `YYYY-MM/reviews/` | Review list, individual reviews, reply UI |
| `YYYY-MM/squarespace/` | Pages list, SEO settings, domains, analytics, AI Visibility |
| `YYYY-MM/gsc/` | Search Console (coverage, sitemaps, queries, experience) |
| `YYYY-MM/ga4/` | Analytics reports / traffic screenshots |
| `YYYY-MM/vendors/` | Invoices, dashboards, tool UIs for SEO/review vendors |
| `YYYY-MM/reports/` | Exported PDFs or images of finished monthly reports (optional) |
| `YYYY-MM/misc/` | Anything else (Maps SERP, competitor, email confirmations) |

## Naming convention

```
YYYY-MM-DD_short-description.ext
```

Examples:
- `2026-08-25_gbp-info.png`
- `2026-08-25_gbp-reviews-overview.png`
- `2026-08-25_sqsp-pages-list.png`
- `2026-08-25_gsc-sitemaps.png`

Optional month subfolders later if volume grows (`gbp/2026-08/…`). For now, flat + dated filenames is enough.

## Index

| Date | File | Folder | Used in |
|------|------|--------|---------|
| 2026-08-25 | `2026-08/gbp/2026-08-25_gbp-serp-manager-overview.png` | gbp | findings, monthly-reports/2026-08.md, reports/2026-08-digital-presence.html |
| 2026-08-25 | `2026-08/gbp/2026-08-25_gbp-performance-overview.png` | gbp | findings/2026-08-gbp-performance.md, reports/2026-08-digital-presence.html |
| 2026-08-25 | `2026-08/gbp/2026-08-25_gbp-performance-calls.png` | gbp | findings/2026-08-gbp-performance.md, reports/2026-08-digital-presence.html |
| 2026-08-25 | `2026-08/gbp/2026-08-25_gbp-performance-directions.png` | gbp | findings/2026-08-gbp-performance.md, reports/2026-08-digital-presence.html |
| 2026-08-25 | `2026-08/gbp/2026-08-25_gbp-performance-website-clicks.png` | gbp | findings/2026-08-gbp-performance.md, reports/2026-08-digital-presence.html |
| 2026-08-25 | `2026-08/gbp/2026-08-25_gbp-service-areas.png` | gbp | Reference (service areas listed in Wilson review copy) |
| 2026-08-25 | `2026-08/squarespace/2026-08-25_ai-visibility-openai-run.png` | squarespace | findings/2026-08-ai-visibility.md, monthly-reports/2026-08.md, reports/2026-08-digital-presence.html |
| 2026-08-25 | `2026-08/gsc/2026-08-25_gsc-verified-squarespace.png` | gsc | findings/2026-08-gsc-verified.md, inputs/gsc.md, reports/2026-08-digital-presence.html |
| 2026-08-25 | `2026-08/gsc/2026-08-25_gsc-sitemaps-success.png` | gsc | findings/2026-08-gsc-sitemaps.md, inputs/gsc.md, reports/2026-08-digital-presence.html |
| 2026-08-25 | `2026-08/squarespace/2026-08-25_traffic-last-30-days.png` | squarespace | findings/2026-08-squarespace-traffic.md, monthly-reports/2026-08.md, reports/2026-08-digital-presence.html |
| 2026-08-25 | `2026-08/squarespace/2026-08-25_traffic-last-year-2025.png` | squarespace | findings/2026-08-squarespace-traffic-2025.md, monthly-reports/2026-08.md, reports/2026-08-digital-presence.html |
| 2026-08-25 | `2026-08/squarespace/2026-08-25_engagement-site-content.png` | squarespace | findings/2026-08-engagement-pages.md, monthly-reports/2026-08.md, reports/2026-08-digital-presence.html |
| 2026-08-25 | `2026-08/squarespace/2026-08-25_form-button-conversions.png` | squarespace | findings/2026-08-conversions.md, monthly-reports/2026-08.md, reports/2026-08-digital-presence.html |
| 2026-08-25 | `2026-08/squarespace/2026-08-25_seo-ai-visibility-overview.png` | squarespace | findings/2026-08-squarespace-seo-score.md, monthly-reports/2026-08.md, reports/2026-08-digital-presence.html |
| 2026-08-25 | `2026-08/squarespace/2026-08-25_ai-prompt-schedule-meeting-miss.png` | squarespace | findings/2026-08-ai-prompt-schedule-miss.md, monthly-reports/2026-08.md, reports/2026-08-digital-presence.html |
| 2026-08-25 | `2026-08/squarespace/2026-08-25_ai-prompt-probate-roanoke-hit.png` | squarespace | findings/2026-08-ai-prompt-probate-hit.md, monthly-reports/2026-08.md, reports/2026-08-digital-presence.html |
| 2026-08-25 | `reference/misc/SEO_Report_Legacy-Advisors_R3_design-ref.pdf` | misc | reports design system |
| 2026-08-25 | `reference/misc/report-design-ref/*.png` | misc | design reference frames |
| 2026-10-29 | `2026-10/squarespace/2026-10-29_traffic-last-30-days.webp` | squarespace | monthly-reports/2026-10.md, reports/src/2026-10-digital-presence.html |
| 2026-10-29 | `2026-10/squarespace/2026-10-29_traffic-sources.webp` | squarespace | monthly-reports/2026-10.md, reports/src/2026-10-digital-presence.html |
| 2026-10-29 | `2026-10/squarespace/2026-10-29_engagement-site-content.webp` | squarespace | monthly-reports/2026-10.md, reports/src/2026-10-digital-presence.html |
| 2026-10-29 | `2026-10/gbp/2026-10-29_gbp-performance-overview.webp` | gbp | monthly-reports/2026-10.md, reports/src/2026-10-digital-presence.html |
| 2026-10-29 | `2026-10/gbp/2026-10-29_gbp-performance-discovery.webp` | gbp | monthly-reports/2026-10.md, reports/src/2026-10-digital-presence.html |
| 2026-10-29 | `2026-10/gbp/2026-10-29_gbp-serp-manager-overview.webp` | gbp | monthly-reports/2026-10.md, reports/src/2026-10-digital-presence.html |
| 2026-10-29 | `2026-10/gbp/2026-10-29_gbp-profile-last-month.webp` | gbp | monthly-reports/2026-10.md, reports/src/2026-10-digital-presence.html |
| 2026-10-30 | `2026-10/squarespace/2026-10-30_seo-ai-visibility-overview.webp` | squarespace | monthly-reports/2026-10.md, reports/src/2026-10-digital-presence.html |
| 2026-10-30 | `2026-10/squarespace/2026-10-30_ai-visibility-prompt-run.webp` | squarespace | monthly-reports/2026-10.md, reports/src/2026-10-digital-presence.html |
| 2026-10-30 | `2026-10/squarespace/2026-10-30_form-button-conversions.webp` | squarespace | monthly-reports/2026-10.md, reports/src/2026-10-digital-presence.html |
