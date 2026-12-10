# Deploying Ambient Documentation and Clinical AI

Interactive workflow demonstrator for the deployment and assurance of ambient documentation and clinical AI.

## Deployment

Place this directory at `resources/explainers/ambient-documentation-clinical-ai/` in the Agile Health Informatics website repository. The resource is self-contained in `index.html` and uses the site's shared `/assets/js/analytics.js` loader for consent-aware Google Analytics.

## Coverage

The demonstrator follows a synthetic consultation through patient information and choice, audio capture, draft generation, clinician review, mock EPR write-back and monitoring. Selectors vary jurisdiction, system capability, patient participation and audio retention to show how governance requirements change. A deliberate medication-frequency error demonstrates the need for clinician review before a mock commit.

## Privacy and accessibility

The demonstrator does not access a microphone, accept patient information or create a real EPR record. It uses embedded CSS and vanilla JavaScript, supports the site's `ahi-theme` preference, responsive layouts, keyboard focus, reduced motion and print styling.
