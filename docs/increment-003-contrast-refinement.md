# Increment 003 — colour contrast refinement

## Scope

Correct text and accent colours that did not meet the applicable WCAG contrast thresholds on the homepage's light surfaces.

## Changes

- Darkened the large italic accent heading colour to improve contrast while preserving the lime/olive visual identity.
- Darkened muted body, proof, metadata, method and card text used on paper and pale-card backgrounds.
- Left decorative lime-on-ink accents and dark-section text treatments unchanged where their measured contrast was already sufficient.

## Contrast measurements

Ratios below were calculated from the CSS colour values using the WCAG relative-luminance formula:

| Text and surface | Before | After | Applicable threshold |
|---|---:|---:|---:|
| Large accent heading on paper | 2.74:1 | 3.75:1 | 3:1 |
| Body/proof text on paper | 4.49:1 | 4.85:1 | 4.5:1 |
| Metadata text on paper | 3.42:1 | 5.13:1 | 4.5:1 |
| Card text on pale card | 4.18:1 | 4.77:1 | 4.5:1 |
| Lime accent on ink | 14.43:1 | 14.43:1 | 4.5:1 |
| Dark-section body text on ink | 9.01:1 | 9.13:1 | 4.5:1 |

## Verification boundaries

- These are colour-pair calculations for identified text/surface combinations, not a complete page-wide accessibility audit.
- Browser rendering, actual font weights/sizes, interactive states, images, overlays and third-party font loading still require browser-based review.
- No claim of WCAG conformance or certification is made.

## Release boundary

Source-level visual refinement only. No merge, production deployment, domain changes, paid services or secrets are authorised.
