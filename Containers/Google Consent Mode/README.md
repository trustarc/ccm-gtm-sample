# Google Consent Mode Implementation

Sample GTM containers for TrustArc's **Google Consent Mode (GCM) Integration** — the `TrustArc CMP (Consent Mode)` custom template maps each CCM consent category to Google's consent types (`ad_storage`, `analytics_storage`, etc.) and gates demo tags via GTM's Additional Consent Checks, instead of blocking triggers.

| File | Consent Signal | Deploys the CCM/CMP script? |
|---|---|---|
| `GCM Implementation - Consent Model.json` | `window.truste.eu.bindMap.consentModel` | No — assumes CCM is already on the page |
| `GCM Implementation - Consent Model + Deploy.json` | `window.truste.eu.bindMap.consentModel` | Yes, via the GTM tag |
| `GCM Implementation - Tracker Behavior.json` | `notice_behavior` Cookie | No — assumes CCM is already on the page |
| `GCM Implementation - Tracker Behavior + Deploy.json` | `notice_behavior` Cookie | Yes, via the GTM tag |

Each container includes the `TrustArc CMP (Consent Mode)` template tag, an `Event Generation` tag, and 7 demo tags (one per Google consent type) gated by Additional Consent Checks rather than blocking triggers.

**If you import a `+ Deploy` variant**, update the `cmpID` placeholder (`REPLACE_WITH_YOUR_CMP_ID`) on the `TrustArc CCM - Consent Mode` tag with your real CCM/CMP ID before publishing.

See the root [README](../../README.md#-choosing-a-container) for full import steps and which file matches your setup.
