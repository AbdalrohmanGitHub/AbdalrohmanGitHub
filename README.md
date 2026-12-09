<!-- ADAPTIVE KINETIC HERO (AUTO-SWITCHES DARK / LIGHT) -->
<p align="center">
  <a href="https://jaeves.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.svg" />
      <source media="(prefers-color-scheme: light)" srcset="./assets/hero-light.svg" />
      <img src="./assets/hero-dark.svg" width="100%" alt="Abdal Yousef — Full-Stack & AI Systems Engineer" />
    </picture>
  </a>
</p>

<!-- SLEEK ACTION DOCK -->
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
> **Full-Stack & AI Systems Engineer — open to full-time engineering roles.**
> I build production software end to end (`1,734+` contributions in the last year across `85` repositories), specializing in **AI-powered web & agent systems**, **German FinTech compliance engines**, and **cross-platform mobile marketplaces**.

---

### Selected Production Work

<table>
  <tr>
    <td width="50%" valign="top">
      <h4>01 · <a href="https://jaeves.com">JaevesAI</a> <code>flagship</code></h4>
      <p>
        <kbd>Production</kbd> <kbd>AI Systems</kbd> <kbd>Full-Stack</kbd> <kbd>TypeScript / Python</kbd>
      </p>
      <p>
        Flagship AI platform and automation suite built end to end—covering product architecture,
        multi-model LLM orchestration, web interfaces, API integrations, and production deployment.
        <!-- Optional: replace the line above with your exact JaevesAI use-case & traction -->
      </p>
    </td>
    <td width="50%" valign="top">
      <h4>02 · TaxHacker DE <code>steuerpilot</code></h4>
      <p>
        <kbd>Private</kbd> <kbd>TypeScript</kbd> <kbd>Multi-Tier AI</kbd> <kbd>FinTech</kbd>
      </p>
      <p>
        German automated tax &amp; compliance engine built for strict regulatory accuracy:
        <b>Anlage EÜR</b>, <b>§ 11 EStG</b>, <b>§ 13b &amp; § 19 UStG</b>,
        <b>ZUGFeRD / XRechnung (EN 16931)</b>, automated bank reconciliation, and tiered AI document processing.
      </p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4>03 · SyMarket24 <code>syFlutter</code> + <code>syBackend</code></h4>
      <p>
        <kbd>Private</kbd> <kbd>Dart / Flutter</kbd> <kbd>PHP</kbd> <kbd>Real-Time</kbd>
      </p>
      <p>
        Full-stack marketplace platform pairing a cross-platform <b>Flutter</b> mobile client (live
        messaging, social auth, real-time state) with a custom-extended <b>Flynax CMS v4.10.0</b> API,
        plugin layer, and third-party integrations.
      </p>
    </td>
    <td width="50%" valign="top">
      <h4>04 · Automation &amp; Developer Tooling</h4>
      <p>
        <kbd>Private</kbd> <kbd>Python</kbd> <kbd>JavaScript</kbd> <kbd>Agents</kbd>
      </p>
      <p>
        Event-driven Python automation pipelines (<code>tradebot</code>) alongside custom agentic IDE
        workflows and extensions (<code>antigravity-customizations</code>) designed to accelerate
        engineering velocity and code quality.
      </p>
    </td>
  </tr>
</table>

---

### Engineering Topology

*Interactive architecture map — drag to pan or scroll to zoom.*

```mermaid
flowchart LR
    classDef core fill:#0F172A,stroke:#38BDF8,stroke-width:1.5px,color:#F8FAFC
    classDef domain fill:#111827,stroke:#818CF8,stroke-width:1.2px,color:#E2E8F0
    classDef runtime fill:#0B1221,stroke:#2DD4BF,stroke-width:1px,color:#CBD5E1

    ENG(("⚡ Abdal Yousef<br/>Full-Stack & AI")):::core

    ENG --> JAI["🧠 JaevesAI<br/>AI Platform · Orchestration · Web"]:::domain
    ENG --> FIN["🧾 TaxHacker DE<br/>EN 16931 · EÜR · Bank Sync"]:::domain
    ENG --> MKT["📱 SyMarket24<br/>Flutter App + Custom API"]:::domain
    ENG --> AUT["⚙️ Automation & DevTools<br/>Python Pipelines · Agentic Workflows"]:::domain

    JAI --> R1["TypeScript · Python · LLMs"]:::runtime
    FIN --> R2["TypeScript · Multi-Tier AI"]:::runtime
    MKT --> R3["Dart / Flutter · PHP / Flynax"]:::runtime
    AUT --> R4["Python · JavaScript · APIs"]:::runtime
