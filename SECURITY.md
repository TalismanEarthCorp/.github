# Security & Coordinated Vulnerability Disclosure Policy

**Talisman Earth Corp** ("Talisman Earth") welcomes good-faith security reports from independent researchers to help maintain the integrity, confidentiality, and availability of our public web properties and open-science publications. Our disclosure workflow is structured in alignment with `ISO/IEC 29147:2018` and `ISO/IEC 30111:2019` vulnerability-handling principles *(internally governed and self-assessed; not third-party certified)*.

---

## 1. Authorized First-Party Scope

This Coordinated Vulnerability Disclosure policy and Safe Harbor apply **exclusively** to the following first-party web domains operated directly by Talisman Earth Corp:

* `https://talismanearth.org`
* `https://www.talismanearth.org`
* `https://kanban.talismanearth.org`
* Public open-science and governance files hosted within `https://github.com/TalismanEarthCorp`

### Strictly Out of Scope
The following targets and techniques are **outside** Talisman Earth Corp's authorization boundary and are strictly prohibited:
* Third-party hosting, edge-delivery, DNS, email, or source-control infrastructure not owned by Talisman Earth Corp (including GitHub, Inc. and Cloudflare, Inc. platform infrastructure, which are governed by their respective vendor disclosure programs);
* Dedicated, single-tenant partner or research-consortium environments;
* Volumetric denial-of-service (`DoS` / `DDoS`), automated high-rate fuzzing, or resource-exhaustion testing;
* Social engineering, phishing, physical facility testing, or credential stuffing;
* Accessing, copying, modifying, retaining, or exfiltrating any non-public record. If unauthorized data exposure is encountered while verifying a vulnerability, halt testing immediately and report only the minimum proof-of-concept metadata needed to locate the defect.

---

## 2. How to Submit a Private Vulnerability Report

Please **do not** open public GitHub Issues, Discussions, or pull requests describing a suspected security vulnerability. Submit findings privately through either of the following official channels:

1. **GitHub Private Vulnerability Reporting:** Use the **"Report a vulnerability"** action under the **Security** tab of [`https://github.com/TalismanEarthCorp/.github/security`](https://github.com/TalismanEarthCorp/.github/security).
2. **Direct Security Contact:** Email `hello@talismanearth.org` with the subject line `[SECURITY-DISCLOSURE]` (see also [`https://talismanearth.org/.well-known/security.txt`](https://talismanearth.org/.well-known/security.txt)).

Please include:
* Affected domain, URL, or repository path;
* Clear, reproducible proof-of-concept steps;
* Potential security or privacy impact assessment.

---

## 3. 90-Day Coordinated Disclosure Timeline & Good-Faith Safe Harbor

* **Target Response Windows:** Talisman Earth Corp aims to acknowledge receipt within **5 business days**, provide an initial triage assessment within **10 business days**, and remediate confirmed findings within a **90-day coordinated disclosure window** prior to any mutually agreed public summary.
* **Good-Faith Safe Harbor:** Talisman Earth Corp will not initiate civil legal action or refer a law-enforcement complaint against researchers whose testing remains strictly within Section 1 above, avoids privacy violations, service degradation, and data alteration, does not demand payment or extortionate consideration, and observes the 90-day coordinated remediation window. *(Note: Talisman Earth Corp does not operate a paid monetary bug-bounty program unless separately announced in writing, and cannot authorize testing on behalf of third-party infrastructure providers.)*

---

### Canonical Forwarding & Contact
* **Machine-Readable RFC 9116 Policy:** [https://talismanearth.org/.well-known/security.txt](https://talismanearth.org/.well-known/security.txt)
* **Security & Governance Contact:** `hello@talismanearth.org` (Subject: `[SECURITY-DISCLOSURE]`)
* **Official Website:** [https://talismanearth.org](https://talismanearth.org)
* **Related Governance Statements:** [Data Protection & Research Privacy](./DATA_PROTECTION_AND_PRIVACY.md) · [Responsible AI & Research Integrity](./RESPONSIBLE_AI_AND_RESEARCH_INTEGRITY.md)
