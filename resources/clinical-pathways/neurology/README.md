# Neurology Pathway Navigator (adult acute trust, England)

This is a stand-alone, technology-neutral interactive reference catalogue modelled on the **Endoscopy Pathway Navigator**. The HTML file preserves its visual layout and five exploration views, with neurology-specific data and stakeholder roles.

**Status:** Draft, unapproved service architecture reference, v0.1.0, 26 November 2026. It is **not clinical guidance**, a triage engine, a prescribing tool or an approved local SOP. Clinical escalation, treatment, referral rules and ownership must be governed locally.

## Files

- `index.html`: a self-contained browser application with embedded style, content and vanilla JavaScript.
- `neurology-catalogue.json`: editable structured catalogue used to generate the embedded definitions.
- `README.md`: overview and maintenance guidance.

Open `index.html` in a modern browser. No package installation, server, CDN, network request or build step is required. External NICE and GIRFT links open only if selected and an internet connection is available.

## Views

1. **Navigate**: search and filter the pathway catalogue, inspect entry, stages, decisions, information, care transitions, safety exceptions and evidence references.
2. **Pathway map**: explore `transitionsTo`, `escalatesTo` and `includes` relationships by domain.
3. **Evidence and impact**: inspect authoritative guidance and reveal definitions potentially affected by a revised source.
4. **Variants**: compare *schematic* acute trust delivery configurations such as on-site neurology, networked DGH services, multi-site trusts and tertiary neuroscience centres. They are neither national contractual standards nor descriptions of particular trusts.
5. **Stakeholder views**: see pathway information from eleven perspectives, including ED, acute neurology, GP, stroke, epilepsy nursing, imaging, neurophysiology, inpatient MDT, neuroscience networks, coordinators and person/carer.

## Important clinical boundaries

The design separates general neurology from stroke/TIA, emergency seizures, suspected CNS infection, spinal emergencies and neurocritical care. The interface records detection, escalation and accepted handover rather than prescribing definitive treatment. Specific NICE time standards are identified only in the pathways to which they apply. NICE NG217 first suspected seizure referral within two weeks, NICE NG128 suspected TIA specialist assessment within 24 hours from symptom onset, NICE NG234 suspected MSCC MRI as soon as possible and within 24 hours, and NICE NG240 antibiotics for suspected bacterial meningitis as soon as possible and within one hour of arrival are examples. Recheck guidance currency before implementation.

## Governance and deployment

The application is framed around adults presenting to an acute trust in England, with no local hospital assumed. Before use in a trust, appoint a clinical owner for each definition, approve the emergency specialty interfaces, assess diagnostics and acute neurology capacity across all sites and shifts, agree transfer and result ownership, and validate local decision rights. Add or amend source references when guidelines change. Local sign-off is a separate requirement from technically functioning software.

**Publication path:** `/resources/clinical-pathways/neurology/` on AgileHealthInformatics.com. The page has links to the homepage, main resource library and clinical-pathways collection. It loads the site's existing analytics consent stylesheet and deferred analytics script, so tracking remains subject to the existing site consent implementation. The theme uses the `ahi-theme` local storage key.

## Data model

`neurology-catalogue.json` has: `domains`, `p` (pathway definitions, identifiers `NEU-XXX-NNN`), `s` (source register), `v` (illustrative service models) and `dq` (validation questions). Each pathway records scope, entries/exits, activities, decisions, role descriptions, information, measures, evidence and typed relationships. The browser file embeds the same JSON as its `D` object. If modifying the JSON, regenerate or synchronise the embedded `D` object in `index.html`; the runtime does not fetch the JSON.
