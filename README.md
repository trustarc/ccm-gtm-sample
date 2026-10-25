<div align="center">
<img width="1584" height="396" alt="trustarc-linkedin-top50" src="https://github.com/user-attachments/assets/e11b6ae2-8f1c-4de9-9864-42847ae03474" /><br>

<br><b>🍪 Integrate TrustArc's Cookie Consent Manager with Google Tag Manager.</b><br>

[About](#-about)&nbsp;&nbsp;•&nbsp;&nbsp;[Contents](#-contents)&nbsp;&nbsp;•&nbsp;&nbsp;[Documentation](#-documentation)&nbsp;&nbsp;•&nbsp;&nbsp;[Integration Methodologies & Variable Options](#-integration-methodologies--variable-options)&nbsp;&nbsp;•&nbsp;&nbsp;[Choosing a Container](#-choosing-a-container)&nbsp;&nbsp;•&nbsp;&nbsp;[Quick Start](#-quick-start)<br>

<hr>
</div>

## 💡 About

<p>This repository has been created to provide guidance for TrustArc's CCM integration with Google Tag Manager, in an accessible manner.</p>
<p>It includes documentation and sample containers for both the Standard and Google Consent Mode implementations, designed to support compliance efforts and reduce implementation efforts.</p>

## 🔍 Contents

<b>&#9484;&nbsp;ccm-gtm-sample</b><br>
&#9500;&#9472;&nbsp;Containers<br>
&#9474;&nbsp;&nbsp;&nbsp;&nbsp;&#9500;&#9472;&nbsp;Google Consent Mode<br>
&#9474;&nbsp;&nbsp;&nbsp;&nbsp;&#9474;&nbsp;&nbsp;&nbsp;&nbsp;&#9500;&#9472;&nbsp;GCM Implementation - Consent Model.json<br>
&#9474;&nbsp;&nbsp;&nbsp;&nbsp;&#9474;&nbsp;&nbsp;&nbsp;&nbsp;&#9500;&#9472;&nbsp;GCM Implementation - Consent Model + Deploy.json<br>
&#9474;&nbsp;&nbsp;&nbsp;&nbsp;&#9474;&nbsp;&nbsp;&nbsp;&nbsp;&#9500;&#9472;&nbsp;GCM Implementation - Tracker Behavior.json<br>
&#9474;&nbsp;&nbsp;&nbsp;&nbsp;&#9474;&nbsp;&nbsp;&nbsp;&nbsp;&#9500;&#9472;&nbsp;GCM Implementation - Tracker Behavior + Deploy.json<br>
&#9474;&nbsp;&nbsp;&nbsp;&nbsp;&#9474;&nbsp;&nbsp;&nbsp;&nbsp;&#9492;&#9472;&nbsp;README.md<br>
&#9474;&nbsp;&nbsp;&nbsp;&nbsp;&#9500;&#9472;&nbsp;Standard<br>
&#9474;&nbsp;&nbsp;&nbsp;&nbsp;&#9474;&nbsp;&nbsp;&nbsp;&nbsp;&#9500;&#9472;&nbsp;README.md<br>
&#9474;&nbsp;&nbsp;&nbsp;&nbsp;&#9474;&nbsp;&nbsp;&nbsp;&nbsp;&#9500;&#9472;&nbsp;Standard Implementation - Consent Model.json<br>
&#9474;&nbsp;&nbsp;&nbsp;&nbsp;&#9474;&nbsp;&nbsp;&nbsp;&nbsp;&#9492;&#9472;&nbsp;Standard Implementation - Tracker Behavior.json<br>
&#9474;&nbsp;&nbsp;&nbsp;&nbsp;&#9492;&#9472;&nbsp;README.md<br>
&#9492;&#9472;&nbsp;README.md <i>(this file)</i><br>

## 📄 Documentation

<p>The documentation provided in this GitHub repo aims to provide our most up to date guidance, in a publicly available environment.</p>

<details>

<summary><b>CCM Advanced GTM Integration Guide</b></summary><br>

TrustArc's advanced GTM integration guide, hosted on the TrustArc Help Center.<br>

<b>Link:</b> [CCM Advanced GTM Integration Guide](https://trustarchelp.zendesk.com/hc/en-us/articles/36268740854163-CCM-Advanced-GTM-Integration-Guide)<br>

</details>
<details>

<summary><b>Google Consent Mode Implementation</b></summary><br>

TrustArc's Google Consent Mode documentation hub, covering GCM implementation and diagnostics, hosted on the TrustArc Help Center.<br>

<b>Link:</b> [Google Consent Mode Implementation](https://trustarchelp.zendesk.com/hc/en-us/sections/37935772697875-Google-Consent-Mode-Implementation)<br>

</details>

## ❓ Integration Methodologies & Variable Options

While TrustArc's CCM can be integrated using either methodology, their logic and mechanisms differs from one another, so it is important to understand the key differences of them, as well as the different variables which can be used in this process.<br>

### Standard & GCM Integrations

<details>

<summary><b>Standard Integration</b></summary><br>

Functionality based on Firing Triggers, which are configured with Custom Event logic, dependent on CCM's `cmapi_cookie_privacy` Cookie value.

</details>
<details>

<summary><b>GCM Integration</b></summary><br>

Functionality based on GCM's Consent Types, dependent on the configuration of the publicly available template, which maps each Consent Type to CCM's consent categories.

</details>

### Consent Model & Tracker Behavior

<details>

<summary><b>Consent Model</b></summary><br>

Prior to consent being recorded by CCM, the Firing Triggers (Standard Integration) or the GCM Template (GCM Integration) will check for the value of the `window.truste.eu.bindMap.consentModel` JavaScript.

</details>
<details>

<summary><b>Tracker Behavior</b></summary><br>

Prior to consent being recorded by CCM, the Firing Triggers (Standard Integration) or the GCM Template (GCM Integration) will check for the value of the `notice_behavior` Cookie.

</details>

## 🧭 Choosing a Container

<p>Every container in <code>Containers/</code> implements the same CCM integration, split across two choices: which methodology you use, and which consent signal it reads. Pick the file that matches your setup — see <a href="#-integration-methodologies--variable-options">Integration Methodologies & Variable Options</a> above if you're not sure which methodology or signal applies to you.</p>

| Integration | Consent Signal | CCM/CMP script already on your site? | Import this file |
|---|---|---|---|
| Standard | Consent Model | — | `Containers/Standard/Standard Implementation - Consent Model.json` |
| Standard | Tracker Behavior | — | `Containers/Standard/Standard Implementation - Tracker Behavior.json` |
| Google Consent Mode | Consent Model | Yes | `Containers/Google Consent Mode/GCM Implementation - Consent Model.json` |
| Google Consent Mode | Consent Model | No, let GTM deploy it | `Containers/Google Consent Mode/GCM Implementation - Consent Model + Deploy.json` |
| Google Consent Mode | Tracker Behavior | Yes | `Containers/Google Consent Mode/GCM Implementation - Tracker Behavior.json` |
| Google Consent Mode | Tracker Behavior | No, let GTM deploy it | `Containers/Google Consent Mode/GCM Implementation - Tracker Behavior + Deploy.json` |

<p><sub>The Standard integration has no <code>+ Deploy</code> variant — it only reads CCM's <code>cmapi_cookie_privacy</code> cookie via Firing Triggers and doesn't deploy the CMP script itself.</sub></p>

<details>

<summary><b>What does <code>+ Deploy</code> mean?</b></summary><br>

The <code>+ Deploy</code> GCM containers configure the <code>TrustArc CMP (Consent Mode)</code> tag to deploy the CCM/CMP script itself (<code>deployCmpScript: true</code>). Only import one of these if CCM isn't already loaded on your page another way — otherwise the CMP will load twice. If CCM is already deployed (e.g. hardcoded in your site's `<head>`), use the plain variant instead.

</details>

## 🔧 Quick Start

<p>These steps import one of the sample containers into your own GTM account. Use <a href="#-choosing-a-container">Choosing a Container</a> above to pick the right file first.</p>

<ol>
<li>In GTM, open the <b>workspace</b> you want to import into, then go to <b>Admin → Import Container</b>.</li>
<li>Choose the <code>.json</code> file for your scenario from <code>Containers/</code>.</li>
<li>Select the target <b>workspace</b>, then choose <b>Merge</b> (recommended — keeps your existing tags/triggers/variables) or <b>Overwrite</b> (replaces the whole container; only use this on an empty or test container).</li>
<li>If prompted on a naming conflict, choose <b>Rename conflicting tags, triggers, and variables</b> so nothing in your existing setup gets overwritten unintentionally.</li>
<li>Click <b>Confirm</b> to complete the import.</li>
<li>If you imported a <code>+ Deploy</code> container, open the <b>TrustArc CCM - Consent Mode</b> tag and replace the <code>cmpID</code> placeholder (<code>REPLACE_WITH_YOUR_CMP_ID</code>) with your actual CCM/CMP ID before publishing.</li>
<li>Use GTM's <b>Preview</b> mode to confirm tags fire and block as expected based on CCM consent, then <b>Publish</b> when ready.</li>
</ol>

<p><sub>Demo tags (e.g. <code>Functional Tag</code>, <code>analytics_storage Tag</code>) are placeholders — replace their contents with your real vendor tags. The <code>X</code> / <code>Template</code> tag and triggers are an extra placeholder set; duplicate and rename them to match any additional consent category your CCM notice defines, or delete them if levels 2 and 3 cover everything you need.</sub></p>
