# South Asian Phishing and Scam Infrastructure Intelligence

**Tracking Phishing-as-a-Service, Credential Theft Operations, and Regional Targeting**

[![Research](https://img.shields.io/badge/research-OSINT-blue)]()
[![Scope](https://img.shields.io/badge/region-South%20Asia-orange)]()
[![Status](https://img.shields.io/badge/status-research%20in%20progress-yellow)]()
[![TLP](https://img.shields.io/badge/TLP-CLEAR-brightgreen)]()

> An open-source cyber threat intelligence research project examining phishing and scam activity affecting South Asia, with an initial focus on India, Bangladesh, Pakistan, Nepal, Sri Lanka, Bhutan and the Maldives.

## Research objective

This repository documents and analyses publicly available evidence relating to:

1. Regional phishing, smishing and scam campaigns.
2. Phishing-as-a-Service (PhaaS) platforms and publicly documented phishing kits.
3. Credential-harvesting and adversary-in-the-middle (AiTM) operations.
4. Publicly observable scam and phishing infrastructure, including domains, hosting, DNS and certificates.
5. Public Telegram-channel activity where it is relevant and independently corroborated.
6. Targeted sectors, impersonated brands, regional lures and defensive opportunities.

The project aims to produce evidence-led, actionable intelligence. It does **not** attempt to identify private individuals, access criminal services, purchase stolen data, or interact with live criminal infrastructure.

## Geographic scope

| Country | Initial research focus |
|---|---|
| India | Banking/payment impersonation, government and enterprise phishing, smishing and consumer scams |
| Bangladesh | Financial and institutional phishing, smishing, PhaaS reporting |
| Pakistan | Banking, telecom and public-sector impersonation |
| Nepal | Financial and government-related phishing and scams |
| Sri Lanka | Banking, telecom and public-service impersonation |
| Bhutan | Publicly documented campaigns and regional exposure |
| Maldives | Publicly documented campaigns and regional exposure |

Geographic targeting, victim location, infrastructure hosting location and suspected operator location are separate analytical concepts. Do not infer operator nationality or location from a domain, IP address, language or victim geography alone.

## Repository structure

```text
.
├── README.md
├── LICENSE
├── CONTRIBUTING.md
├── CITATION.cff
├── CHANGELOG.md
├── docs/
│   ├── methodology.md
│   ├── analytical-standards.md
│   ├── collection-plan.md
│   ├── source-register.md
│   ├── safety-and-ethics.md
│   └── report-template.md
├── data/
│   ├── README.md
│   ├── campaign-register.csv
│   ├── indicator-register.csv
│   ├── source-register.csv
│   └── README-data-dictionary.md
├── analysis/
│   ├── regional-landscape.md
│   ├── phaass-and-phishing-kits.md
│   ├── telegram-ecosystem.md
│   └── infrastructure-analysis.md
├── figures/
│   └── README.md
└── references/
    └── reading-list.md
```

## Research status

**Status:** Research framework / evidence collection in progress  
**Assessment period:** To be defined after source collection  
**Last repository review:** 2026-12-28  
**Overall assessment:** Not yet assessed  
**Confidence:** Not yet assessed

No campaign prevalence, country ranking, victim count, operator attribution or risk rating is asserted until the underlying evidence has been collected, validated and documented.

## Core analytical questions

- Which phishing and scam themes are publicly reported across South Asia?
- Which sectors, brands and services are impersonated?
- Which delivery channels are observed (email, SMS, messaging applications, social platforms, malicious ads)?
- Which PhaaS services or phishing kits are documented by credible sources?
- What is known about kit distribution, affiliate models and public advertising?
- What infrastructure overlaps are observable across campaigns?
- What defensive controls and detection opportunities can organizations apply?

## Evidence and confidence

Every material claim should be traceable to a source and assigned an evidence status:

- **Observed:** Directly supported by a captured public artefact or reproducible technical observation.
- **Reported:** Described by a named external researcher, vendor, CERT or authority.
- **Assessed:** An analytical judgement derived from documented evidence.
- **Unconfirmed:** A claim that lacks sufficient corroboration.

Use the confidence model in [`docs/analytical-standards.md`](docs/analytical-standards.md). Do not present third-party claims as independently verified findings.

## Sharing and handling

This repository is intended for public defensive research. Default marking: **TLP:CLEAR**, unless a specific source or dataset requires stricter handling. Do not republish personal data, credentials, session tokens, private messages, victim records or sensitive operational details.

## How to contribute

See [`CONTRIBUTING.md`](CONTRIBUTING.md). Submit only lawfully obtained, publicly accessible, defensive research material with source URLs, access dates and evidence notes.

## Disclaimer

This project is independent research and is not affiliated with any government, CERT, vendor or law-enforcement organization. Indicators can become inactive or be reassigned. Validate indicators before operational use. No claim of attribution should be made without sufficient evidence.
