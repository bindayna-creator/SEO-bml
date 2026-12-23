# SEO fixes – bahrainmedicallab.com

Drafted fixes from the SEO audit of https://bahrainmedicallab.com/ (crawled 30 Nov 2026: 164 sitemap URLs, all returning 200).

Work through the files in this order:

| # | File | What it fixes | Effort |
|---|---|---|---|
| 1 | [`fixes/03-cleanup-and-redirects.md`](fixes/03-cleanup-and-redirects.md) | Deletes demo posts, sample pages and Lorem Ipsum; merges duplicate test pages; Yoast sitemap settings; speed | ~2 h |
| 2 | [`fixes/01-structured-data.html`](fixes/01-structured-data.html) | Replaces structured data with `REPLACE-WITH-PHONE` placeholders; adds all 4 branches; corrects the FAQ data | 30 min |
| 3 | [`fixes/02-titles-and-meta-descriptions.csv`](fixes/02-titles-and-meta-descriptions.csv) | New SEO title, meta description and H1 for every URL (154 pages have no description today) | ~3 h, or bulk import |
| 4 | [`fixes/05-package-pages.md`](fixes/05-package-pages.md) | Unique H1 and copy for the 9 health package pages | ~2 h |
| 5 | [`fixes/04-test-page-template.md`](fixes/04-test-page-template.md) | Template and worked example to grow the 131 test pages beyond 25–50 words | ongoing |

## Notes

- **Things to confirm before publishing** are marked *(confirm)*. These include opening hours (the site has two different versions), prices, fasting rules, turnaround times and the Instagram profile URL.
- **Bulk-importing the CSV:** WP All Import (with its Yoast add-on) or the "Yoast SEO bulk editor" (Yoast › Tools › Bulk editor) can apply the `new_seo_title` and `new_meta_description` columns. Rows whose `action` is not `rewrite` are handled in file 03 instead.
- **Arabic version:** not drafted here, but it's the next biggest opportunity. Use WPML or Polylang with hreflang, and start with the homepage, the health packages and the pre-marriage checkup page.

## Outreach agent (Sellbird)

[Sellbird](https://github.com/ethanplusai/sellbird) is an AI agent that finds companies, drafts personal emails to them and handles replies. It's included as a git submodule in `tools/sellbird`, with this lab's settings in [`outreach/`](outreach/README.md). Start with that guide.
