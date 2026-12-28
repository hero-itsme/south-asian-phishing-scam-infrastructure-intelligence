# Research Methodology

## 1. Scope

This project examines publicly documented phishing and scam activity affecting South Asia. Initial country coverage: India, Bangladesh, Pakistan, Nepal, Sri Lanka, Bhutan and the Maldives.

The study includes phishing, smishing, credential harvesting, brand impersonation, PhaaS, publicly documented phishing kits, scam infrastructure and relevant public Telegram ecosystem observations.

## 2. Collection principles

1. Prefer primary sources: national CERTs, law-enforcement advisories, original vendor research, original incident reports and public technical artefacts.
2. Record the publication date and the date accessed.
3. Preserve the original source URL and relevant quoted/paraphrased claim.
4. Separate direct observations from third-party reporting and analytical inference.
5. Collect the minimum information needed for defensive analysis.
6. Do not interact with live phishing sites beyond safe, authorized passive analysis.
7. Never submit credentials, personal data or authentication tokens to suspicious infrastructure.

## 3. Source hierarchy

| Tier | Source type | Examples | Use |
|---|---|---|---|
| 1 | Official primary source | CERT, regulator, law enforcement, affected organization | Confirm official warnings and incident statements |
| 2 | Original technical research | Security vendor research, independent researcher write-up | Campaign and technical analysis |
| 3 | Public intelligence database | PhishTank, OpenPhish, URLhaus, urlscan | Indicator discovery and enrichment |
| 4 | Public media reporting | Reputable news organizations | Context and leads; corroborate technical claims |
| 5 | Public social content | Public Telegram posts, social posts, forums | Leads only; treat claims as unverified until corroborated |

## 4. Campaign inclusion criteria

Include a campaign when at least one of the following applies:

- A relevant national CERT, law-enforcement body or affected organization has published an alert.
- A reputable research team has published technical evidence.
- Public technical artefacts can be safely and lawfully reviewed and linked to a credible report.
- Multiple independent sources corroborate a material campaign claim.

Do not include a campaign solely because a social-media post claims it exists.

## 5. Infrastructure analysis

For each relevant domain or URL, where available, record:

- Indicator type and normalized value.
- First-seen and last-seen timestamps, including timezone.
- Source and source confidence.
- Registrar and registration dates from RDAP/WHOIS.
- DNS records and nameservers.
- Hosting IP and ASN, with observation timestamp.
- TLS certificate metadata and certificate transparency observations.
- Redirect chain and page behaviour, only from safe public scans.
- Impersonated brand or service.
- Campaign relationship and supporting evidence.

Infrastructure overlap is not, by itself, proof of common ownership or operator attribution. Shared hosting, CDN, registrar, certificate authority and commodity kits are common sources of false association.

## 6. PhaaS and kit analysis

Record publicly documented service/kit name, reporting source, observed features, claimed capabilities, distribution method, targeting, evidence and confidence.

Distinguish:
- Kit developer from kit user/affiliate.
- Service advertising from confirmed operational use.
- Claimed capabilities from technically observed capabilities.
- PhaaS from generic phishing kits and one-off phishing pages.

## 7. Telegram OSINT

Only public, lawfully accessible content is in scope. Record public channel identifiers and post URLs only when necessary and appropriate. Do not join private groups, impersonate users, contact operators, buy services, download suspicious files or access criminal panels.

A public advertisement is evidence that a claim was advertised, not proof that the advertised service works or was used in a specific victim campaign.

## 8. Regional analysis

For each country, compare:
- Targeted sectors and brands.
- Lure themes and languages.
- Delivery channels.
- Reported kit/PhaaS families.
- Infrastructure patterns.
- Public reporting coverage and collection gaps.

Avoid comparing raw counts across countries without accounting for differences in reporting volume, source coverage, population, detection capability and collection period.

## 9. Reporting

Every finding should contain:
- Finding ID.
- Claim.
- Evidence status (observed/reported/assessed/unconfirmed).
- Source(s) and access date.
- Confidence.
- Limitations.
- Defensive relevance.

## 10. Reproducibility

Keep source URLs, timestamps, query notes and transformation steps. Do not modify raw source data. Store derived data separately and document normalization or deduplication logic.
