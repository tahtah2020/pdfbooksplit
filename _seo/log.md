# SEO / GEO work log – pdfbooksplit.com

Private work log. Not part of the public site (robots.txt has Disallow: /_seo/).

## Fixed facts (confirmed by the owner 2026-10-26)
- The site IS indexed in Google; several pages appear there. WebSearch is not Google: never conclude "not indexed" from it.
- Real source for indexing and ranking: Google Search Console and Bing Webmaster Tools. Ask the owner for exports on Mondays only (Performance: Queries and Pages; Pages indexing report).
- Owner decided (Oct 2026) against competitor comparison pages. Short, dated, honest comparison tables inside guides are used instead.
- Hosting: Cloudflare Pages connected to this repo (push to main deploys). Scheduled runs cannot push (git proxy 403: repo not in the session's authorized set).
- IndexNow key file: /28adaec99d547076cf3b672536aa6785.txt (added 2026-11-14).

## Search Console data
### Week 18–23 Oct 2026
- Total: 5 impressions, 0 clicks.
- /: 5 impressions, avg position 20.6.
- /ar: 2 impressions, avg position 2 (best page).
- Only visible query: "split booklet", position 96.
- Guide pages (by-chapters, by-size, without-bookmarks, calculators, Arabic guides): no impressions yet.
- Priority: (1) Arabic pages, (2) internal links + sitemap for guides, (3) harder English phrases later.

## Target keywords
| Phrase | Page | Last SERP check |
|---|---|---|
| split pdf into chapters without bookmarks | /split-pdf-without-bookmarks | 2026-10-19: forums, HF space, GitHub tools; no product page |
| split pdf by chapters | /split-pdf-by-chapters | 2026-10-19: weak SERP |
| split pdf by size windows | /split-pdf-by-size | 2026-10-19: medium |
| تقسيم كتاب pdf الى فصول | /ar-split-pdf-book-chapters | 2026-10-19: Smallpdf, Sejda, UPDF, WPS Arabic; none about books |
| تقسيم ملف pdf حسب الحجم | /ar-split-pdf-by-size | 2026-10-19 |
| تقسيم ملف pdf حسب العلامات المرجعية | /ar-split-pdf-by-bookmarks | 2026-11-06: Aspose docs, smallppt, Sejda tool page |
| تقسيم ملف pdf الى عدة ملفات / استخراج صفحات من pdf | /ar-split-pdf-by-pages | 2026-12-03: PDF24, WPS, Smallpdf, Sejda, UPDF, Jotform, iLovePDF blog, Canva – all online upload tools; none offline or book-oriented |

## Steps done
- 2026-10-19 → 10-30: FAQPage JSON-LD, sitemap, robots (AI crawlers allowed), og-cover, English + Arabic guides, offset calculators, hreflang, clean URLs, contextual links from home pages, related-guides links.
- 2026-11-06 (pushed 2026-11-13): new Arabic guide /ar-split-pdf-by-bookmarks, linked from /ar and other Arabic guides; sitemap.
- 2026-11-14: IndexNow key file added.
- 2026-11-15 → 2026-12-02: no record in the repo (scheduled runs could not push; any work from those days was delivered only as patches/zips). If the owner applied any, re-check before repeating.
- 2026-12-03: new Arabic guide /ar-split-pdf-by-pages ("تقسيم ملف PDF إلى عدة ملفات حسب أرقام الصفحات"). Why: the three page-number modes (Page ranges, End pages, Every N pages) had no guide in either language; the Arabic SERP for "تقسيم ملف pdf الى عدة ملفات" and "استخراج فصل من كتاب pdf" is all online upload tools. Content: answer-first paragraph, which-mode table, steps and worked examples per mode, outputs, dated honest comparison (Sejda limits, PDF24 uploads), routing to chapter/bookmark guides, limits, 6-question FAQ matching FAQPage JSON-LD, Article + BreadcrumbList. Links: /ar (Page ranges card, Every N pages card, Guides grid first card) and related lists of all 4 other Arabic guides. Sitemap: new URL + lastmod 2026-12-03 for changed Arabic pages. hreflang: ar self-reference only (no English pair yet).
  - Files: ar-split-pdf-by-pages.html (new), ar.html, ar-split-pdf-book-chapters.html, ar-split-pdf-by-size.html, ar-split-pdf-by-bookmarks.html, ar-page-number-offset-calculator.html, sitemap.xml, _seo/log.md (new in repo).
  - Measure later: impressions for /ar-split-pdf-by-pages and queries containing "عدة ملفات" / "استخراج صفحات" in Search Console, 2–4 weeks after deploy.

- 2026-12-04: Custom domains pdfbooksplit.com and www moved from the old Direct Upload project (pdfbooksplit) to the git project pdfbooksplit-git: push to main now deploys the live site. Added _redirects (/_seo/* -> / 301) so this log is not public (owner checked it redirects). IndexNow: all 16 sitemap URLs submitted from the owner's PowerShell, response 202 (accepted). Old project kept as a fallback for now.
- 2026-12-04: Bing Webmaster Tools: pdfbooksplit.com is already added and verified (owner screenshot). Last 7 days: 4 impressions, 0 clicks. Queries and pages not yet seen.

- 2026-12-04: Bing Keywords table (owner screenshot; date range not stated, 1 impression each): firstbook split (7), split pdf book by chapters (7), book to work on split pdf (1), spliting book pf (3), download book split (2), "download book split تحميل" (1, 1 click), spliting book pdf (4), split book in pdf (5), "download book split تحميل كتاب" (1), booklet pdf splitting (2, 1 click), spliting books (2), how to split text book (9), "موقع يقسم الكتب" (3), how to seperate the chapters from book (7), spliting book pdf internet archive (9). Pattern: queries say "book split/splitting books" rather than "pdf splitter"; several want to DOWNLOAD (تحميل); mixed Arabic+English queries. Bing sitemap last crawled 2026-10-19 (8 URLs); owner asked to resubmit.
- 2026-12-04: "Download" intent step (from the Bing keywords). / and /ar: title, meta description and og tags now say Download / تحميل برنامج; the existing free-trial FAQ question renamed to "How do I download PDF BOOK SPLIT (free trial)?" / "كيف أحمّل برنامج تقسيم الكتب PDF BOOK SPLIT (النسخة التجريبية)؟" in both the visible FAQ and FAQPage JSON-LD. H1 and design unchanged. Sitemap lastmod 2026-12-04 for / and /ar. Measure: Bing/Google impressions for queries with download/تحميل in 2-4 weeks.

## Pending (waiting for the owner)
- Repo access for the scheduled task (push 403). Until fixed, every step ships as a patch file.
- Apply the 2026-12-03 patch (or upload the zip), then URL Inspection → Request indexing for /ar-split-pdf-by-pages and /ar-split-pdf-by-bookmarks.
- Search Console: Domain property (DNS), resubmit sitemap.xml; Bing Webmaster Tools (import from Search Console).
- Next Monday: Search Console exports (Queries, Pages, Pages indexing).

## Ideas queue
- IndexNow ping after each deploy (key exists; needs a run that can reach api.indexnow.org after the page is live).
- English pair page for /ar-split-pdf-by-pages (extract pages / split PDF into multiple files offline), then hreflang pair.
- llms.txt (low proven value).
- Canonical tags on privacy.html and terms.html (missing).
- Off-site: AlternativeTo, Softpedia, Product Hunt listings; forum answers with disclosure.
