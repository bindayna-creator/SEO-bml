# 04 – Test page template (`/our_tests/…`)

The 131 test pages have 25–53 words each. Google treats pages that thin as low value and seldom ranks them. Bringing each one to about 250–400 words of useful, specific text is the biggest long-tail ranking opportunity on the site ("ferritin test Bahrain", "AMH test price Bahrain", …).

**Medical review:** have the lab director or a pathologist approve the wording of each page before publishing. The example below uses general reference information. Patient-facing medical text must match your own methods, reference ranges and turnaround times.

Start with the 20 most-searched tests: CBC, HbA1c, vitamin D, vitamin B12, ferritin, TSH, lipid profile, liver function, kidney function, AMH, PSA, CRP, beta-hCG, testosterone, H. pylori breath test, H. pylori culture, urine culture, HPV PCR, food allergy profile, TB Quantiferon.

## Structure (Elementor template for the our_tests post type)

```
H1: {Test name}                                  ← from 02 CSV "new_h1"
Intro (1–2 sentences): what it measures, in plain language.
[Book this test]  [Request home collection]  [WhatsApp us]   ← buttons, above the fold

Quick facts (table)
  Sample type        | Blood (serum) / Urine / Stool / Swab …
  Fasting needed?    | Yes, 8–12 h / No
  Results in         | Same day / 24 h / 3–5 working days
  Price              | BHD x.xxx   (showing a price brings more clicks; if not, "Call for price")
  Home collection    | Available
  Branches           | Salmaniya, Riffa, Muharraq, Hamad Town

H2: What is the {test} test?
H2: Why might my doctor order it?          (3–5 bullet points)
H2: How to prepare
H2: Understanding your results             (high / low in general terms; "your doctor will interpret…")
H2: Related tests and packages             (internal links to 2–4 tests and the package that includes it)
H2: FAQs                                   (2–3 short questions: "Do I need a doctor's referral?", "How long does it take?")
```

Add `MedicalTest` structured data to the template. Example for one page:

```json
{
  "@context": "https://schema.org",
  "@type": "MedicalTest",
  "name": "Ferritin, Serum",
  "alternateName": "Ferritin blood test",
  "url": "https://bahrainmedicallab.com/our_tests/ferritin-serum/",
  "usedToDiagnose": [
    { "@type": "MedicalCondition", "name": "Iron deficiency anaemia" },
    { "@type": "MedicalCondition", "name": "Iron overload (haemochromatosis)" }
  ],
  "provider": { "@id": "https://bahrainmedicallab.com/#salmaniya" }
}
```

## Worked example: Ferritin, Serum

> **SEO title:** Ferritin Test in Bahrain | BML
> **Meta description:** Book the Ferritin test (serum sample) at Bahrain Medical Laboratory, an ISO 15189 accredited lab. Home collection available.
> **H1:** Ferritin Blood Test

A ferritin test measures how much ferritin, the protein that stores iron, is in your blood. It is the most common test for checking your body's iron stores.

| | |
|---|---|
| Sample | Blood (serum) |
| Fasting | Not usually required *(confirm)* |
| Results | Within 24 hours on WhatsApp *(confirm)* |
| Price | BHD __ *(fill in)* |
| Home collection | Available |

**What is the ferritin test?**
Ferritin stores iron inside your cells and releases it when your body needs it. The small amount in your blood reflects how much iron is stored overall, so a ferritin test shows whether your iron stores are low, normal or too high.

**Why might my doctor order it?**
- Tiredness, weakness, pale skin or hair loss that may be due to low iron
- To investigate anaemia found on a CBC
- To monitor iron supplements or iron infusions
- To check for iron overload
- As part of a general health check, especially during pregnancy or with heavy periods

**How to prepare**
No special preparation is usually needed. Tell us if you take iron supplements, because your doctor may want you to pause them before the test.

**Understanding your results**
Low ferritin usually means your iron stores are depleted. High ferritin can be caused by iron overload, but also by inflammation, infection or liver conditions, so it is interpreted together with other tests. Your doctor will explain your result using the reference range printed on your report.

**Related tests:** [CBC](/our_tests/complete-blood-cell-count-cbc-with-differential-blood/) · [Iron & TIBC](/our_tests/iron-and-total-iron-binding-capacity-serum/) · [Vitamin B12](/our_tests/vitamin-b12-binding-capacity/) · [Folate](/our_tests/folate-serum/) · Included in the [Comprehensive Checkup](/comprehensive-checkup/)

**FAQs**
- *Do I need a doctor's referral?* No referral is needed for most tests; you can book directly. *(confirm)*
- *Can you collect the sample at home?* Yes. Request a home visit online or call +973 1725 5522.
