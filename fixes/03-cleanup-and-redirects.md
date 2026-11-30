# 03 – Cleanup, redirects and Yoast settings

Do these first. They remove junk that Google is indexing today.

## A. Delete these pages and redirect them (301)

Use Yoast Premium › Redirects or the free **Redirection** plugin. Delete the page, then add the redirect.

| Delete | Redirect to | Why |
|---|---|---|
| `/sample-page/` | `/` | WordPress default page |
| `/global-typography/` | `/` | Elementor style-test page ("H1 : Add Your Heading Text Here") |
| `/equipping-researchers-in-the-developing-world/` | `/blog/` | Theme demo post (filler H1 "Efficiently unleash cross-media information…") |
| `/patient-centered-hospital-labs-start-here/` | `/blog/` | Theme demo post |
| `/microbiologics-introduces-sars-cov-2-synthetic/` | `/blog/` | Theme demo post |
| `/improved-detection-of-acute-lyme-disease/` | `/blog/` | Theme demo post ("Capitalize on low hanging") |
| `/study-focuses-on-drug-development-process/` | `/blog/` | Theme demo post |
| `/the-value-of-osmolality-testing-in-nephrology/` | `/blog/` | Theme demo post |
| `/clinical-research-compliance-manual/` | `/blog/` | Theme demo post |
| `/it-solutions-in-the-clinical-lab/` | `/blog/` | Theme demo post |
| `/blood-protein-signatures-change-across-lifespan/` | `/blog/` | Theme demo post |

If you want to keep a blog post's topic, rewrite it fully and keep the URL instead of deleting it.

After deleting all posts, `/blog/` is empty. Either publish 2–3 real articles first (see section E) or remove **Blog** from the menu until there are some.

## B. Merge duplicate test pages (301)

| Delete | Redirect to |
|---|---|
| `/our_tests/antimullerian-hormone-serum-2/` | `/our_tests/antimullerian-hormone-serum/` |
| `/our_tests/alkaline-phosphatase-total-and-isoenzymes-serum-2/` | `/our_tests/alkaline-phosphatase-total-and-isoenzymes-serum/` |
| `/our_tests/d-dimer-plasma-2/` | `/our_tests/d-dimer-plasma/` |
| `/our_tests/infectious-mononucleosis-rapid-test-serum-2/` | `/our_tests/infectious-mononucleosis-rapid-test-serum/` |

Check these pairs too, which look like the same test under two names. Keep one, redirect the other:

- `/our_tests/anti-mullerin-hormone-amh/` and `/our_tests/antimullerian-hormone-serum/`
- `/our_tests/sex-hormone-binding-globulin-serum/` and `/our_tests/shbg/`
- `/our_tests/calprotectin-feces/` and `/our_tests/feacal-calprotectin-quantitative-assay/`
- `/our_tests/helicobacter-pylori-breath-test/` and `/our_tests/urea-breath-h-pylori-testing/`

## C. Optional: fix misspelled URLs (each needs a 301 from old to new)

| Current slug | Suggested slug |
|---|---|
| `food-intolerence-profile` | `food-intolerance-profile` |
| `extractable-neuclear-andtibodies-profile` | `extractable-nuclear-antigen-antibodies-profile` |
| `feacal-calprotectin-quantitative-assay` | `fecal-calprotectin-quantitative-assay` |
| `t3-triiodothyronine-total-seru` | `t3-triiodothyronine-total-serum` |
| `cytoplasmic-neutrophil-antibodies-serum1` | `cytoplasmic-neutrophil-antibodies-serum` |
| `anti-mullerin-hormone-amh` | (merge, see B) |

Also fix the page titles: "Extractable Neuclear Andtibodies", "Food Intolerence", "Feacal".

## D. Yoast settings

- **Yoast › Settings › Content types › Elementor Header & Footer (elementor-hf)**: Show in search results = **Off**. This removes `/elementor-hf/header/` and `/footer/` from the sitemap.
- **Yoast › Settings › Advanced › Author archives**: **Disable**. This removes `/author/khalid/`.
- **Yoast › Settings › Categories › Show in search results**: **Off** until there are real categories, then rename "Uncategorized" to e.g. "Health Tips".
- **Yoast › Settings › Site representation**: Organization, "Bahrain Medical Laboratory", logo, and social profiles: X `https://x.com/medical_bahrain`, LinkedIn `https://www.linkedin.com/in/bahrain-medical-lab-a92141263`, **Instagram profile URL** (not the single post `…/p/Cr7YyPkoKg6/`), Facebook page.
- **Yoast › Settings › Site basics**: Title separator `|`, Site title "Bahrain Medical Laboratory". The test page titles in `02-…csv` already end in "| BML", so set the **our_tests** title template to `%%title%%` only (no site name) to avoid doubling.
- **Our tests (our_tests) content type › Meta description template** (fallback for any test without a custom one):
  `Book the %%title%% test at Bahrain Medical Laboratory, an ISO 15189 accredited lab in Bahrain. Home sample collection available.`

## E. On-page fixes

1. **`/our-team/`**: remove the Lorem Ipsum text block ("…a small line of blind text by the name of Lorem Ipsum…"). Search the page in Elementor for "Lorem".
2. **Homepage**:
   - The hero section and the "We are now open in Hamad Town" section each appear **twice** in the HTML (probably separate desktop and mobile copies). Keep one responsive copy of each.
   - Some H2s are styling text, not headings: "Mrs Simi Anas”" (stray quote mark), "Mohamed Gayaz Ullah", and two "Our Team" headings. Make team member names H3 or plain text, and use one "Our Team" H2.
   - Fix the footer typo "Bahrain Medical **Labortary** copyright 2025" and update the year.
3. **Make the address details match everywhere** (website, Google Business Profile for each of the 4 branches, Facebook, Instagram, directories): same branch names, addresses and phone numbers as in `01-structured-data.html`. Also confirm the opening hours: the old schema and the Contact page disagree.
4. **The 9 package pages all use the H1 "Laboratory for Testing and Medical Diagnostic"**. Replace it with the new H1 from the CSV, and use the copy in `05-package-pages.md`.
5. **Test pages**: the visible tab text is only "Over View / Clinical & Interpretive / Performance". If the tab content is empty, fill it (see `04-test-page-template.md`). If it loads by JavaScript, make sure it is in the HTML.

## F. Speed (the homepage loads 52 scripts and 52 stylesheets)

- Install a cache and optimisation plugin (LiteSpeed Cache if the host is LiteSpeed, otherwise WP Rocket or FlyingPress). Turn on page cache, CSS/JS minify and combine, delay JS, and lazy-load images.
- Remove overlapping plugins: **elementskit-lite** and **header-footer-elementor** (Elementor Pro already does both), **pro-elements** if Elementor Pro is licensed, and **select-multiselect-field-contact-form-7** if it isn't used.
- Load Contact Form 7 and reCAPTCHA scripts only on `/book-appointment/` and `/contact-us/`.
- Convert large images to WebP and serve them at display size.
- Check before and after with PageSpeed Insights (mobile).

## G. After publishing

1. Google Search Console: submit `https://bahrainmedicallab.com/sitemap_index.xml`, then use URL Inspection › Request indexing for the homepage, `/health-packages/`, `/pre-marriage-checkup/` and `/our-tests/`.
2. Check the structured data in the Rich Results Test (https://search.google.com/test/rich-results).
3. In Search Console › Pages, watch for the deleted URLs to drop out over the next 2–4 weeks.
