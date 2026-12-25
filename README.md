# Võ Lê Anh Tuấn · `vlat273`

**Web application security · Penetration testing · Responsible disclosure**

Cybersecurity student at Swinburne University of Technology, currently interning in IT
operations. I came up through network operations and SIEM before moving toward
offensive security, so I read an attack path from both sides. Working through the
HTB Certified Penetration Testing Specialist (CPTS) track.

[![Portfolio](https://img.shields.io/badge/Portfolio-case_files-0b7285?style=flat-square)](https://tuankhongbietcode.github.io/cyber-portfolio/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-vlat273-0a66c2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/vlat273/)

> **Disclosure record:** 1 CVE (Red Hat, CVSS 8.8) · 16 published GitHub Security Advisories
> across 10 repositories · credited in Dutch government (NL Wallet) release notes ·
> WHO Vulnerability Hall of Fame (4 accepted reports).

---

## 🛡️ Security advisories

All coordinated with maintainers and published by them. Severity is the maintainer's
rating unless marked otherwise.

| Target | Reference | Issue | Severity |
| :--- | :--- | :--- | :--- |
| **Red Hat** `rhsm-subscriptions` | [CVE-2026-142124](https://access.redhat.com/security/cve/CVE-2026-142124) | SQL injection in `EventRecordRepository.findConflictingEvents` | Important (8.8) |
| **NL Wallet** `MinBZK/nl-wallet` (via NCSC-NL) | [v0.8.0 notes](https://github.com/MinBZK/nl-wallet/blob/main/wallet_docs/release-notes/v0.8.0.md#bug-fixes) | Admin Portal OIDC PKCE `code_verifier` not bound to browser session (login CSRF) | — |
| `botble/api` | [2.1.24](https://github.com/botble/api/releases/tag/2.1.24) | Unauthenticated cross-account FCM device-token registration (push takeover); CVE pending | High *(self-assessed)* |
| `congminh1254/shopee-sdk` | [GHSA-jxr9-96r9-v98c](https://github.com/congminh1254/shopee-sdk/security/advisories/GHSA-jxr9-96r9-v98c) | `access_token` written with world-readable permissions | High |
| `lehuygiang28/vnpay` | [GHSA-8qrm-33xq-q6rg](https://github.com/lehuygiang28/vnpay/security/advisories/GHSA-8qrm-33xq-q6rg) | Fail-open verification when `vnp_SecureHash` is absent | Moderate |
| `lehuygiang28/vnpay` | [GHSA-24f3-hqw8-j3ff](https://github.com/lehuygiang28/vnpay/security/advisories/GHSA-24f3-hqw8-j3ff) | `verifyReturnUrl` / `verifyIpnCall` report success for unverified data | Moderate |
| `smart-on-fhir/client-js` | [GHSA-57q5-w2q7-jjgq](https://github.com/smart-on-fhir/client-js/security/advisories/GHSA-57q5-w2q7-jjgq) | Access token sent to servers other than the FHIR server | Moderate |
| `smart-on-fhir/client-js` | [GHSA-88qp-9xrr-g5hm](https://github.com/smart-on-fhir/client-js/security/advisories/GHSA-88qp-9xrr-g5hm) | `iss` / `clientId` URL parameters override `authorize()` config | Moderate |

<details>
<summary><b>payOS SDK ecosystem — 11 advisories across 7 official libraries (Low)</b></summary>

<br>

Two recurring classes across the official payOS SDKs: **ambiguous webhook-signature
canonicalisation** (field substitution) and **fail-open response-signature verification**
when the signature is missing.

| Repository | Advisories |
| :--- | :--- |
| `payos-checkout-react-lib` | [GHSA-v238-c69x-9mmp](https://github.com/payOSHQ/payos-checkout-react-lib/security/advisories/GHSA-v238-c69x-9mmp) — checkout iframe trusts unvalidated URLs and unbound `postMessage` |
| `payos-lib-node` | [GHSA-qrhp-2w9h-73m7](https://github.com/payOSHQ/payos-lib-node/security/advisories/GHSA-qrhp-2w9h-73m7) · [GHSA-6gcq-x2cf-jqw5](https://github.com/payOSHQ/payos-lib-node/security/advisories/GHSA-6gcq-x2cf-jqw5) |
| `payos-lib-python` | [GHSA-7w9h-f6cc-xjmw](https://github.com/payOSHQ/payos-lib-python/security/advisories/GHSA-7w9h-f6cc-xjmw) · [GHSA-7884-9wf9-7vgm](https://github.com/payOSHQ/payos-lib-python/security/advisories/GHSA-7884-9wf9-7vgm) |
| `payos-lib-php` | [GHSA-h4qh-3qph-xfm6](https://github.com/payOSHQ/payos-lib-php/security/advisories/GHSA-h4qh-3qph-xfm6) · [GHSA-fp4v-3mhm-pwjx](https://github.com/payOSHQ/payos-lib-php/security/advisories/GHSA-fp4v-3mhm-pwjx) |
| `payos-lib-dotnet` | [GHSA-2wmq-932c-mf92](https://github.com/payOSHQ/payos-lib-dotnet/security/advisories/GHSA-2wmq-932c-mf92) · [GHSA-pmp4-56f8-xwjc](https://github.com/payOSHQ/payos-lib-dotnet/security/advisories/GHSA-pmp4-56f8-xwjc) |
| `payos-lib-java` | [GHSA-mc2r-v3x7-j5rv](https://github.com/payOSHQ/payos-lib-java/security/advisories/GHSA-mc2r-v3x7-j5rv) |
| `payos-lib-golang` | [GHSA-ghjh-8q98-fg8g](https://github.com/payOSHQ/payos-lib-golang/security/advisories/GHSA-ghjh-8q98-fg8g) |

</details>

<details>
<summary><b>Accepted, awaiting public release</b></summary>

<br>

- **World Health Organization** — four reports in Go.Data (`GoDataSource-API`) accepted;
  added to the WHO Vulnerability Hall of Fame (page update pending).
- **Joomla! Security Strike Team** — confirmed finding; fix in testing for supported branches,
  credit in the upcoming advisory and CVE record. Details withheld until release.
- **Open Government Products (Singapore)** — SSRF guard bypass in `opengovsg/plumber`,
  fixed in [PR #2719](https://github.com/opengovsg/plumber/pull/2719).
- **Harvard Dataverse** (`IQSS/dataverse`) — two confirmed reports (`#435084`, `#435085`);
  the maintainers' LDNInbox IP-checking fix is in [PR #12990](https://github.com/IQSS/dataverse/pull/12990), credit confirmed for the release notes.
- **NukeViet CMS** — missing authorisation on comment-attachment download (Moderate, CVSS 5.3);
  fixed in `4.6.04`, credited in the changelog, advisory not yet public.
- **DIGG** (Agency for Digital Government, Sweden) — one confirmed finding plus one hardening item in wallet infrastructure; details withheld pending remediation.
- **RIA** (Information System Authority, Estonia) — confirmed finding `RK-419983`; details withheld pending fix.
- **VinSOC** `vinsoc-cyber/VulnHunterX` — six findings (`VHX-01`–`VHX-06`, path traversal and input validation) patched in `v1.0.2`.

</details>

---

## 🔧 Experience

- **Authorised web application assessment.** During my network internship I proposed and
  got approval to assess an internal web application, then reproduced, root-caused and
  fixed three vulnerabilities in a production PHP CMS: SQL injection leading to admin
  authentication bypass, HTTP verb tampering leading to privilege escalation, and a
  reflected XSS I found myself. I patched the code, deployed to production and re-tested.
- **Distributed Splunk Enterprise lab.** Onboarded five log families (Windows Event, Sysmon,
  Linux syslog, web application, firewall); validated ingestion and field extraction,
  normalised time, and shipped dashboards, alerts and POC documentation.
- **Network operations.** Multi-VLAN production segments and the training lab behind them:
  Cisco routing and switching, firewalls, VPN, VMware ESXi and EVE-NG, plus the runbooks
  and backups that keep it recoverable.

## 📂 Projects

| Project | What it is | Stack |
| :--- | :--- | :--- |
| [**Event Payment Registration**](https://github.com/tuankhongbietcode/Transactions) | Event ticketing with payOS payments, HMAC-SHA256 verified webhooks, QR check-in with duplicate-entry prevention and Excel reconciliation. Hardened with an admin token gate, CORS allowlist, rate limiting, helmet, CI and API smoke tests. | React · TypeScript · Express · Supabase |
| [**Cyber portfolio**](https://github.com/tuankhongbietcode/cyber-portfolio) | Case files from authorised work, lab builds and home-lab operations. Hand-built static site with an interactive terminal. | HTML · CSS · JavaScript |
| [**Nuôi Em dashboard**](https://github.com/tuankhongbietcode/nuoiem-dashboard) | Static demo of a charity financial-transparency dashboard (COS40005 team project). Sample data only, real donor data kept out of every public repo. | JavaScript · Python · SQLite |
| [**Dynamic Island for Windows**](https://github.com/tuankhongbietcode/dynamic-island-windows) | Apple-style Dynamic Island for Windows: media controls, synced lyrics, notifications, system stats. Runs fully local. | Python · PySide6 |

## 🧰 Toolbox

**Security:** web app testing · threat modeling · Splunk · Sysmon · detection engineering<br>
**Offensive (lab):** Burp Suite · Nmap · ffuf · NetExec · BloodHound · Impacket · Kerbrute · Wireshark<br>
**Infrastructure:** Cisco routing & switching · firewalls · VPN · VMware ESXi · EVE-NG<br>
**Code:** Python · JavaScript / TypeScript · PHP · React · Node.js / Express · Supabase · SQL

---

**How I work.** Method first, evidence always, no inflated claims. Nothing goes public that
I cannot reproduce from an authorised environment, and nothing that has not been sanitised
first. A case file with a credential or a flag in it is worth less than no case file at all.

**Currently exploring:** Active Directory · detection engineering · network security
