<div align="center">
<img width="1584" height="396" alt="trustarc-linkedin-top50" src="https://github.com/user-attachments/assets/e11b6ae2-8f1c-4de9-9864-42847ae03474" /><br>

<br><b>🍪 Integrate TrustArc's Cookie Consent Manager with Google Tag Manager.</b><br>

[About](#-about)&nbsp;&nbsp;•&nbsp;&nbsp;[Contents](#-contents)&nbsp;&nbsp;•&nbsp;&nbsp;[Documentation](#-documentation)&nbsp;&nbsp;•&nbsp;&nbsp;[Integration Methodologies & Variable Options](#-integration-methodologies--variable-options)&nbsp;&nbsp;•&nbsp;&nbsp;[Quick Start](#-quick-start)<br>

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
&#9500;&#9472;&nbsp;Documentation<br>
&#9474;&nbsp;&nbsp;&nbsp;&nbsp;&#9500;&#9472;&nbsp;Cookie Consent Manager - GTM Google Consent Mode Diagnostics FAQ.pdf<br>
&#9474;&nbsp;&nbsp;&nbsp;&nbsp;&#9500;&#9472;&nbsp;Cookie Consent Manager - GTM Google Consent Mode Implementation Guide.pdf<br>
&#9474;&nbsp;&nbsp;&nbsp;&nbsp;&#9500;&#9472;&nbsp;Cookie Consent Manager - GTM Standard Implementation Guide.pdf<br>
&#9474;&nbsp;&nbsp;&nbsp;&nbsp;&#9492;&#9472;&nbsp;README.md<br>
&#9492;&#9472;&nbsp;README.md <i>(this file)</i><br>

## 📄 Documentation

<p>The documentation provided in this GitHub repo aims to provide our most up to date guidance, in a publicly available environment.</p>

<details>

<summary><b>Cookie Consent Manager - GTM Standard Implementation Guide.pdf</b></summary><br>

This is TrustArc's Standard GTM integration guide, leveraging cookie or JavaScript value based Firing Triggers logic for managing Tags.<br>

<b>Link:</b> [Standard Implementation Guide](https://github.com/rat-trustarc/ccm-gtm-sample/blob/8c7f4b5557a0903e2f21a8bdab83607e47a52f53/Documentation/Cookie%20Consent%20Manager%20-%20GTM%20Standard%20Implementation%20Guide.pdf)<br>

</details>
<details>

<summary><b>Cookie Consent Manager - GTM Google Consent Mode Implementation Guide.pdf</b></summary><br>

This is TrustArc's GCM GTM integration guide, leveraging the publicly available template for mapping GCM's Consent Types to CCM's consent categories for managing Tags.<br>

<b>Link:</b> [Google Consent Mode Implementation Guide](https://github.com/rat-trustarc/ccm-gtm-sample/blob/8c7f4b5557a0903e2f21a8bdab83607e47a52f53/Documentation/Cookie%20Consent%20Manager%20-%20GTM%20Google%20Consent%20Mode%20Implementation%20Guide.pdf)<br>

</details>
<details>

<summary><b>Cookie Consent Manager - GTM Google Consent Mode Diagnostics FAQ.pdf</b></summary><br>

This is TrustArc's GCM Diagnostics guide, provided as an accessible means to troubleshoot the integration.<br>

<b>Link:</b> [Google Consent Mode Diagnostics FAQ](https://github.com/rat-trustarc/ccm-gtm-sample/blob/8c7f4b5557a0903e2f21a8bdab83607e47a52f53/Documentation/Cookie%20Consent%20Manager%20-%20GTM%20Google%20Consent%20Mode%20Diagnostics%20FAQ.pdf)<br>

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

## 🔧 Quick Start

<div align="center">
<sub>🚧 Work in Progress 🚧</sub>
</div>
