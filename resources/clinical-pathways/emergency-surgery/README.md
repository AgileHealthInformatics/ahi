# Emergency Surgery Pathway Navigator

An interactive HPDS reference catalogue derived from the HSE HPDS Emergency Surgery Pathway Catalogue v0.1. All definitions are draft and unapproved; this is not clinical guidance.

## Contents

- `index.html`: self-contained navigator with embedded catalogue and five interactive views (Navigate, Pathway map, Evidence and impact, Variants, Stakeholder views).
- `catalogue.json`: structured source data for maintenance; not required at runtime.

## Deployment

Publish in `resources/clinical-pathways/emergency-surgery/`. The page uses the AHI site header, footer, logo, shared `ahi-theme` preference, and root-relative navigation. It references `/assets/css/analytics-consent.css` and `/assets/js/analytics.js` and uses the shared `data-ahi-privacy-settings` control. No separate GA tag or measurement ID is introduced. Existing site assets must be retained.

## Acceptance checks

On the deployed site, test a fresh browser profile: decline analytics and check no GA requests; accept and check the existing property receives a page view; reopen Privacy settings, withdraw consent and confirm subsequent analytics is disabled according to the site's consent implementation. Check theme persistence, mobile navigation, and all five views. Local file preview does not load the website consent assets.

## Source and governance

Catalogue v0.1, supplied 27 November 2026. 16 pathway definitions, 117 activities, 37 decisions, 42 evidence sources and 31 relationships. Variant inheritance and stakeholder mappings retain the limitations of the original navigator. Obtain permission to publish the draft catalogue before deployment.
