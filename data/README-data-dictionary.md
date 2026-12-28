# Data Dictionary

## campaign-register.csv

- `campaign_id`: Unique local identifier (e.g. SA-2026-001).
- `campaign_name`: Descriptive name; do not invent an actor name.
- `country_targeted`: Country evidenced as targeted; use `multiple` or `unknown` where appropriate.
- `sector_targeted`: Sector, if supported.
- `impersonated_brand`: Brand or institution impersonated, if supported.
- `delivery_channel`: Email, SMS, messaging app, social media, malvertising, other.
- `campaign_type`: Phishing, smishing, BEC, credential theft, scam, other.
- `phaas_or_kit`: Name only if reported by a credible source.
- `first_observed_utc` / `last_observed_utc`: ISO 8601 or `unknown`.
- `evidence_status`: observed, reported, assessed, unconfirmed.
- `confidence`: high, moderate, low, not_assessed.
- `source_id`: ID in source-register.csv.
- `source_url`: Original source URL.
- `analyst_notes`: Concise notes and limitations.

## indicator-register.csv

- `indicator_id`: Unique local identifier.
- `indicator_type`: domain, url, ipv4, ipv6, sha256, email_subject, other.
- `indicator_value`: Sanitized indicator. Defang malicious URLs/domains in public narrative where appropriate.
- `campaign_id`: Related campaign ID, if known.
- `first_seen_utc` / `last_seen_utc`: ISO 8601 or `unknown`.
- `status`: active, inactive, unknown.
- `confidence`: high, moderate, low, not_assessed.
- `source_id` / `source_url`: Provenance.
- `context`: Why the indicator is relevant.
- `handling_note`: Any restriction or revalidation requirement.

Never store passwords, authentication tokens, session cookies or personal victim data.
