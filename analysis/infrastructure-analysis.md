# Phishing Infrastructure Analysis

**Status:** Evidence collection pending

## Infrastructure dimensions

| Dimension | Public source | Data to record | Caution |
|---|---|---|---|
| Domain registration | RDAP / ICANN | Registrar, creation date, expiry | Privacy/proxy data is not attribution |
| DNS | Public DNS / passive DNS | A, AAAA, MX, NS, TXT, CNAME | Records change over time |
| Certificate transparency | crt.sh | Certificate dates, SANs | Shared certificates do not prove common control |
| Hosting / ASN | RIPEstat, BGP tools | IP, ASN, network owner | Shared hosting is common |
| Web behaviour | urlscan | Redirects, resources, page metadata | Scan data is time-specific |
| Reputation | PhishTank, OpenPhish, URLhaus | Community/vendor detections | Validate source and status |

## Infrastructure relationship table

| Entity A | Relationship | Entity B | Observation date | Source | Confidence | Alternative explanation |
|---|---|---|---|---|---|---|
| | | | | | | |

## Correlation rules

Do not infer common ownership from a single shared attribute. Seek multiple independent signals and document plausible alternative explanations.
