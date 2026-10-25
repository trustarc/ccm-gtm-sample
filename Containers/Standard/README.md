# Standard Implementation

Sample GTM containers for TrustArc's **Standard Integration** — Firing Triggers configured with Custom Event logic, gated on CCM's `cmapi_cookie_privacy` cookie value. Demo tags fire via "Allow" Custom Event triggers and are held back by "Block" Custom Event triggers until the relevant consent category is permitted.

| File | Consent Signal |
|---|---|
| `Standard Implementation - Consent Model.json` | `window.truste.eu.bindMap.consentModel` JavaScript value |
| `Standard Implementation - Tracker Behavior.json` | `notice_behavior` Cookie value |

Both containers are otherwise identical: an `Event Generation` tag (listens for CCM consent decisions and pushes `GDPR Pref Allows <level>` events), two real demo tags (`Functional`, `Advertising`), their matching Allow/Block triggers, and a `Template — Additional Category` tag/trigger set as a placeholder for any consent category beyond levels 2 and 3.

See the root [README](../../README.md#-choosing-a-container) for full import steps and which file matches your setup.
