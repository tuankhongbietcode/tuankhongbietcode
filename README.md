### Võ Lê Anh Tuấn · `vlat273`

Cybersecurity student at Swinburne University of Technology, currently interning in IT
operations. I came up through network operations and SIEM before moving toward
offensive security — which means I read an attack path from both sides.

Working through the HTB Certified Penetration Testing Specialist (CPTS) track, and
building case files from authorised lab and internship work.

**[Portfolio →](https://tuankhongbietcode.github.io/cyber-portfolio/)** — case files,
lab builds and home lab operations.

---

### 🛡️ Security Advisories & Public Disclosures

#### 🔴 Official CVEs & Enterprise Advisories
| Target / Organization | CVE / Advisory ID | Vulnerability Summary | Severity |
| :--- | :--- | :--- | :--- |
| **Red Hat (`rhsm-subscriptions`)** | [CVE-2026-142124](https://access.redhat.com/security/cve/CVE-2026-142124) | SQL injection in `EventRecordRepository.findConflictingEvents` (credited as Vo Le Anh Tuan) | **Important (CVSS 8.8)** |

#### 🏛️ Government & Academic Acknowledgements
| Target / Organization | Reference | Summary |
| :--- | :--- | :--- |
| **NL Wallet (`MinBZK/nl-wallet`, Dutch Ministry of the Interior / Logius — via NCSC-NL)** | [v0.8.0 Release Notes](https://github.com/MinBZK/nl-wallet/blob/main/wallet_docs/release-notes/v0.8.0.md#bug-fixes) | Admin Portal OIDC PKCE `code_verifier` not bound to browser cookie session (login CSRF); fixed in `v0.8.0`, credited as Vo Le Anh Tuan (`NCSC-NL #875436`) |
| **Harvard Dataverse (`IQSS/dataverse`)** | [PR #12990](https://github.com/IQSS/dataverse/pull/12990) | Confirmed security reports (`#435084`, `#435085`); LDNInbox IP-checking fix submitted in PR `#12990` (awaiting release; credit confirmed for official release notes) |

#### 🛍️ E-Commerce, APIs & Payment SDKs
| Target / Repository | Advisory ID | Vulnerability Summary | Severity |
| :--- | :--- | :--- | :--- |
| **`botble/api`** | [Release 2.1.24](https://github.com/botble/api/releases/tag/2.1.24) | Unauthenticated cross-account FCM device-token registration allows push notification takeover (`BOTBLE-API-01`, fixed in `2.1.24`, CVE pending) | **High** |
| **`congminh1254/shopee-sdk`** | [GHSA-jxr9-96r9-v98c](https://github.com/congminh1254/shopee-sdk/security/advisories/GHSA-jxr9-96r9-v98c) | Token storage writes access_token with world-readable permissions | **High** |
| **`lehuygiang28/vnpay`** | [GHSA-8qrm-33xq-q6rg](https://github.com/lehuygiang28/vnpay/security/advisories/GHSA-8qrm-33xq-q6rg) | Fail-open response verification when `vnp_SecureHash` is absent | **Moderate** |
| **`lehuygiang28/vnpay`** | [GHSA-24f3-hqw8-j3ff](https://github.com/lehuygiang28/vnpay/security/advisories/GHSA-24f3-hqw8-j3ff) | `verifyReturnUrl`/`verifyIpnCall` return `isSuccess:true` for unverified data | **Moderate** |

#### 🏥 Healthcare & Client Security
| Target / Repository | Advisory ID | Vulnerability Summary | Severity |
| :--- | :--- | :--- | :--- |
| **`smart-on-fhir/client-js`** | [GHSA-57q5-w2q7-jjgq](https://github.com/smart-on-fhir/client-js/security/advisories/GHSA-57q5-w2q7-jjgq) | Access token sent to servers other than the FHIR server | **Moderate** |
| **`smart-on-fhir/client-js`** | [GHSA-88qp-9xrr-g5hm](https://github.com/smart-on-fhir/client-js/security/advisories/GHSA-88qp-9xrr-g5hm) | `iss` and `clientId` URL parameters override values configured in `authorize()` | **Moderate** |

#### 💳 PayOS Open Source Ecosystem (11 Advisories)
| Target / Repository | Advisory ID | Vulnerability Summary |
| :--- | :--- | :--- |
| **`payOSHQ/payos-checkout-react-lib`** | [GHSA-v238-c69x-9mmp](https://github.com/payOSHQ/payos-checkout-react-lib/security/advisories/GHSA-v238-c69x-9mmp) | Checkout iframe trusts unvalidated URLs and unbound postMessage |
| **`payOSHQ/payos-lib-dotnet`** | [GHSA-2wmq-932c-mf92](https://github.com/payOSHQ/payos-lib-dotnet/security/advisories/GHSA-2wmq-932c-mf92) | Ambiguous webhook signature canonicalization allows field substitution |
| **`payOSHQ/payos-lib-dotnet`** | [GHSA-pmp4-56f8-xwjc](https://github.com/payOSHQ/payos-lib-dotnet/security/advisories/GHSA-pmp4-56f8-xwjc) | API response signature verification fails open when signature is missing |
| **`payOSHQ/payos-lib-php`** | [GHSA-h4qh-3qph-xfm6](https://github.com/payOSHQ/payos-lib-php/security/advisories/GHSA-h4qh-3qph-xfm6) | Ambiguous webhook signature canonicalization allows field substitution |
| **`payOSHQ/payos-lib-php`** | [GHSA-fp4v-3mhm-pwjx](https://github.com/payOSHQ/payos-lib-php/security/advisories/GHSA-fp4v-3mhm-pwjx) | API response signature verification fails open when signature is missing |
| **`payOSHQ/payos-lib-java`** | [GHSA-mc2r-v3x7-j5rv](https://github.com/payOSHQ/payos-lib-java/security/advisories/GHSA-mc2r-v3x7-j5rv) | Ambiguous webhook signature canonicalization allows field substitution |
| **`payOSHQ/payos-lib-python`** | [GHSA-7w9h-f6cc-xjmw](https://github.com/payOSHQ/payos-lib-python/security/advisories/GHSA-7w9h-f6cc-xjmw) | Ambiguous webhook signature canonicalization allows field substitution |
| **`payOSHQ/payos-lib-python`** | [GHSA-7884-9wf9-7vgm](https://github.com/payOSHQ/payos-lib-python/security/advisories/GHSA-7884-9wf9-7vgm) | API response signature verification fails open when signature is missing |
| **`payOSHQ/payos-lib-golang`** | [GHSA-ghjh-8q98-fg8g](https://github.com/payOSHQ/payos-lib-golang/security/advisories/GHSA-ghjh-8q98-fg8g) | Ambiguous webhook signature canonicalization allows field substitution |
| **`payOSHQ/payos-lib-node`** | [GHSA-6gcq-x2cf-jqw5](https://github.com/payOSHQ/payos-lib-node/security/advisories/GHSA-6gcq-x2cf-jqw5) | API response signature verification fails open when signature is missing |
| **`payOSHQ/payos-lib-node`** | [GHSA-qrhp-2w9h-73m7](https://github.com/payOSHQ/payos-lib-node/security/advisories/GHSA-qrhp-2w9h-73m7) | Ambiguous webhook signature canonicalization allows field substitution |

#### ⏳ Accepted / Patched (Awaiting Advisory / CVE)
- **`nukeviet/nukeviet` (NukeViet CMS):** [GHSA-jr3h-w8ff-mhx6](https://github.com/nukeviet/nukeviet/security/advisories/GHSA-jr3h-w8ff-mhx6) — Missing authorization in comment attachment download (**Moderate**, CVSS 5.3; accepted & fixed in `4.6.04`, credited in changelog, awaiting public release).
- **DIGG (Agency for Digital Government, Sweden):** Confirmed valid security finding plus one hardening item in wallet infrastructure (technical details withheld pending remediation).
- **RIA (Information System Authority, Estonia):** Confirmed finding (`RK-419983`, scheduled for removal in the next release; technical details withheld pending fix).
- **`vinsoc-cyber/VulnHunterX` (VinSOC):** 6 security findings (`VHX-01`–`VHX-06`, path traversal & input validation hardening) confirmed and patched by maintainer in `v1.0.2`.

---

**Things I have actually done**

- **Authorised web application assessment** — during my network internship I proposed
  and received approval to assess an internal web application, then reproduced,
  root-caused and remediated three vulnerabilities in a production PHP CMS:
  SQL injection leading to admin authentication bypass, HTTP verb tampering leading to
  privilege escalation, and a reflected XSS issue I found myself. I fixed the code,
  deployed to production and re-tested to verify.

- **Distributed Splunk Enterprise lab** — onboarded five log families (Windows Event,
  Sysmon, Linux syslog, web application, firewall), validated ingestion and field
  extraction, normalised time, and shipped dashboards, alerts and POC documentation.

- **Network operations** — multi-VLAN production segments and the training lab behind
  them: Cisco routing and switching, firewalls, VPN, VMware ESXi and EVE-NG, plus the
  runbooks and backups that keep it recoverable.

- **[Event Payment Registration](https://github.com/tuankhongbietcode/Transactions)** —
  event ticketing with payOS payment integration, HMAC-SHA256 verified webhooks, QR
  check-in with duplicate-entry prevention, Supabase storage and Excel reconciliation
  export. Hardened with an admin token gate, CORS allowlist, rate limiting, helmet,
  CI and API smoke tests.

---

**How I work**

Method first, evidence always, no inflated claims. Nothing goes public that I cannot
reproduce from an authorised environment — and nothing that has not been sanitised
first. A case file with a credential or a flag in it is worth less than no case file
at all.

**Interests** — web application security · Active Directory · detection engineering ·
network security
