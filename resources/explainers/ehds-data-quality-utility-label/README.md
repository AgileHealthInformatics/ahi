# EHDS Data Quality and Utility Label: What Does It Measure?

An independent interactive reconstruction and critical assessment of the December 2026 draft Commission Implementing Regulation on the European Health Data Space (EHDS) data quality and utility label (Ref. Ares(2026)11261333, 2 December 2026).

**Publisher:** Agile Health Informatics Ltd  
**Publication:** https://agilehealthinformatics.com/resources/explainers/ehds-data-quality-utility-label/  
**Status:** Critical educational demonstrator, not an official EU label, legal opinion or compliance assessment.

## What the resource contains

- A reconstruction of the Annex III sunburst label, with stars, category bands and supplementary levels.
- Six synthetic dataset examples and an interactive Annex I / Annex II scoring workbench.
- A comparison between reported data quality and scores awarded for quality-reporting characteristics.
- A proposed alternative that separates transparency, measured quality, management and assurance, and fitness for a stated purpose.
- A traceability matrix for EHDS Article 78(3), the dataset-description requirements and HealthDCAT-AP.
- A register of 51 findings, graded by severity and confidence, together with a source register and browser self-tests.
- Copyable text alternatives and illustrative JSON-LD for the current synthetic assessment.

Dataset identifiers, measured-quality values, evidence statements and purpose thresholds used in the examples are synthetic. The resource distinguishes draft provisions, decisions made when reconstructing the label, analytical conclusions and proposed changes. It does not assert that the draft has been enacted.

## Repository location

```text
resources/
  explainers/
    ehds-data-quality-utility-label/
      index.html
      README.md
index.html
resources.html
```

The URL omits the publication date so it remains stable when subsequent assessments or versions are published.

## Manual deployment

1. Copy `resources/explainers/ehds-data-quality-utility-label/index.html` and `README.md` to their matching repository directory.
2. Replace the site-root `index.html` and `resources.html` with the accompanying updated files.
3. Retain the existing site analytics assets at `/assets/css/analytics-consent.css` and `/assets/js/analytics.js`.
4. Deploy through your normal GitHub Pages workflow and test the canonical URL.

The homepage **New content** section displays **December 2026** entries only. Earlier resources remain available in `resources.html`.

## Site integration

The resource uses the existing Agile Health Informatics logo, sticky header, site navigation, breadcrumbs, theme switch, responsive menu and footer. It uses the standard site colour tokens, the `ahi-theme` preference and the normal privacy-settings link. The official draft's category colours are retained **inside the specimen label** for analytical fidelity. No framework or remote JavaScript library is required for the demonstrator itself.

The original interactive calculations, synthetic datasets, findings register, source references, charts and self-tests are retained. The main working area is written in HTML5 with embedded CSS, vanilla JavaScript and SVG. The source page's earlier automated accessibility-check result is explicitly marked as applying to the source edition; the integrated page requires its own post-deployment accessibility check.

## Google Analytics and consent

This page loads the existing site-wide `/assets/css/analytics-consent.css` and `/assets/js/analytics.js`. The shared script uses GA4 measurement ID `G-EF8ZF37K5H` and blocks Google tracking requests before an affirmative consent decision. It stores consent under `ahi-analytics-consent` with an expiry of 180 days and activates analytics only on the production website hostnames. Visitors can reopen privacy settings using the standard footer's **Privacy settings** link.

Do **not** insert a separate `gtag.js` or Google Analytics tracking snippet into this resource. The synthetic workbench state, dataset answers, measured-quality sliders and example JSON-LD are processed in the browser; no application back end is used.

## Deployment verification

1. Review layout and navigation at 1280, 980, 680 and 390 pixels, in both themes.
2. Verify that the menu and theme switch work using mouse and keyboard, and that breadcrumbs and resource-library links resolve.
3. Run the browser self-tests in the final section and switch between all six examples.
4. Check both proposed and as-drafted label modes, the measured-quality sliders, findings filters and the copy-to-clipboard controls.
5. Check the browser console for errors, scan for duplicate HTML IDs and inspect print output.
6. Test consent in a fresh browser session: confirm no Google requests before acceptance, then test acceptance, rejection and reopening settings.
7. Conduct a fresh accessibility review of the integrated page. The source-edition axe-core result is not a substitute.

## Sources and editorial position

The resource's **Sources, tests and changes** section links to the draft consultation record, Regulation (EU) 2025/327, Implementing Regulation (EU) 2026/2098, HealthDCAT-AP, TEHDAS2 and relevant W3C specifications. The present analysis is a snapshot of the draft examined on 3 December 2026. Later Commission revisions should be documented distinctly from the version reconstructed here.

© Agile Health Informatics Ltd.
