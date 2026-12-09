<!-- ADAPTIVE KINETIC HERO (AUTO-SWITCHES DARK / LIGHT) -->
<p align="center">
  <a href="https://jaeves.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.svg" />
      <source media="(prefers-color-scheme: light)" srcset="./assets/hero-light.svg" />
      <img src="./assets/hero-dark.svg" width="100%" alt="Abdal Yousef — JaevesAI" />
    </picture>
  </a>
</p>

<!-- SLEEK ACTION DOCK (PROPERLY ALIGNED LOGO + MINIMAL LINKS) -->
<p align="center">
  <a href="https://jaeves.com">
    <img src="https://jaeves.com/hubfs/logos/jaeves-2025-logo.svg" height="24" align="absmiddle" alt="JaevesAI" />
  </a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="https://jaeves.com"><b>jaeves.com</b></a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="https://www.linkedin.com/in/abdal-yousef/"><b>LinkedIn</b></a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="https://x.com/abdal_alyousef"><b>X / @abdal_alyousef</b></a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="mailto:abdalyousef@jaeves.com"><b>abdalyousef@jaeves.com</b></a>
</p>

<br/>

> [!NOTE]
> **Building where deterministic systems meet autonomous AI.**
> Most of my daily commits (`1,734+` in the last year across `85` repos) ship inside private production systems spanning **German tax & e-invoicing compliance**, **real-time mobile marketplaces**, and **LLM-assisted algorithmic execution**.

---

### Selected Systems

<table>
  <tr>
    <td width="50%" valign="top">
      <h4>01 · TaxHacker DE <code>steuerpilot</code></h4>
      <p>
        <kbd>Private</kbd> <kbd>TypeScript</kbd> <kbd>Multi-Tier AI</kbd> <kbd>MIT</kbd>
      </p>
      <p>
        End-to-end German FinTech &amp; tax automation engine built for strict regulatory accuracy:
        <b>Anlage EÜR</b>, <b>§ 11 EStG</b>, <b>§ 13b &amp; § 19 UStG</b>,
        <b>ZUGFeRD / XRechnung (EN 16931)</b>, automated bank reconciliation, and tiered LLM verification.
      </p>
    </td>
    <td width="50%" valign="top">
      <h4>02 · SyMarket24 <code>syFlutter</code> + <code>syBackend</code></h4>
      <p>
        <kbd>Private</kbd> <kbd>Dart / Flutter</kbd> <kbd>PHP</kbd> <kbd>Real-Time</kbd>
      </p>
      <p>
        Full-stack marketplace platform pairing a cross-platform <b>Flutter</b> client (live messaging,
        social auth, real-time state) with a custom-extended <b>Flynax CMS v4.10.0</b> API, plugin
        architecture, and third-party integrations.
      </p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4>03 · <a href="https://github.com/AbdalrohmanGitHub/mt5-trade-split-manager">MT5 AI Trade Split Manager</a></h4>
      <p>
        <kbd>Public</kbd> <kbd>MQL5</kbd> <kbd>REST API</kbd> <kbd>Claude AI</kbd>
      </p>
      <p>
        Agent-ready MetaTrader 5 Expert Advisor designed for Gold/Silver execution pipelines—featuring
        automated <code>60/10/10/10</code> order splitting, dynamic trailing stops, and REST hooks for
        Claude AI orchestration.
      </p>
    </td>
    <td width="50%" valign="top">
      <h4>04 · Autonomous Execution &amp; Dev Tooling</h4>
      <p>
        <kbd>Private</kbd> <kbd>Python</kbd> <kbd>JavaScript</kbd> <kbd>Agents</kbd>
      </p>
      <p>
        Event-driven algorithmic trading infrastructure (<code>tradebot</code>) paired with custom
        agentic IDE &amp; workflow extensions (<code>antigravity-customizations</code>) built to compress
        idea-to-production cycles.
      </p>
    </td>
  </tr>
</table>

---

### System Topology

*Interactive architecture map — drag to pan or scroll to zoom.*

```mermaid
flowchart LR
    classDef core fill:#0F172A,stroke:#38BDF8,stroke-width:1.5px,color:#F8FAFC
    classDef domain fill:#111827,stroke:#818CF8,stroke-width:1.2px,color:#E2E8F0
    classDef runtime fill:#0B1221,stroke:#2DD4BF,stroke-width:1px,color:#CBD5E1

    HUB(("⚡ JaevesAI<br/>Core Studio")):::core

    HUB --> FIN["🧾 TaxHacker DE<br/>EN 16931 · EÜR · Bank Sync"]:::domain
    HUB --> MKT["📱 SyMarket24<br/>Flutter App + Custom API"]:::domain
    HUB --> TRD["📈 Trading Stack<br/>Tradebot + MT5 Claude Bridge"]:::domain

    FIN --> R1["TypeScript · Multi-Tier AI"]:::runtime
    MKT --> R2["Dart/Flutter · PHP/Flynax"]:::runtime
    TRD --> R3["Python · MQL5 · REST"]:::runtime
