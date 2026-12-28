# Analytical Standards

## Evidence status

| Status | Definition |
|---|---|
| Observed | Directly supported by a reproducible public artefact or technical observation |
| Reported | Published by an identified third party; not independently reproduced |
| Assessed | Analytical conclusion based on documented evidence |
| Unconfirmed | Insufficient evidence or corroboration |

## Confidence scale

| Level | Meaning |
|---|---|
| High | Multiple independent, credible sources or strong direct technical evidence |
| Moderate | Credible evidence exists, but coverage, corroboration or technical detail is incomplete |
| Low | Limited evidence, single-source reporting or material uncertainty |
| Not assessed | Evidence has not yet been evaluated |

Confidence applies to a specific claim, not automatically to an entire campaign or actor.

## Attribution safeguards

Do not attribute a campaign to a person, group or country based solely on:
- Hosting location or IP geolocation.
- Domain registrar or name server.
- Language, timezone or spelling.
- Shared phishing templates or commodity kits.
- A Telegram username or channel name.
- Uncorroborated claims in underground advertisements.

Use wording such as "reported by", "assessed by [source]", "infrastructure overlap observed" and "possible relationship" where appropriate.

## Risk assessment

If a risk rating is used, explain the criteria. Consider:
- Exposure and prevalence evidence.
- Target criticality.
- Potential impact.
- Campaign activity and recency.
- Defensive visibility and mitigation availability.

Do not assign "High" risk merely because a campaign sounds sophisticated.

## Time handling

Use ISO 8601 timestamps with timezone, for example `2026-12-28T10:30:00Z`. Distinguish publication date, first-seen date, last-seen date and collection date.

## Indicator quality

An IOC should include:
- Type and value.
- Context and campaign association.
- Source.
- First-seen/last-seen, if known.
- Confidence.
- Status (active, inactive, unknown).
- Expiry/revalidation note.

Do not publish credentials, session cookies, access tokens, victim email addresses or personal data as IOCs.
