## 🔐 Passive Security Assessment: client-domain.com

![Method](https://img.shields.io/badge/Method-Passive%20OSINT-blue) ![Tool](https://img.shields.io/badge/Tool-dig-informational) ![Tool](https://img.shields.io/badge/Tool-WHOIS-informational) ![Tool](https://img.shields.io/badge/Tool-SSL%20Labs-orange) ![Tool](https://img.shields.io/badge/Tool-crt.sh-orange) ![Grade](https://img.shields.io/badge/TLS%20Grade-B-yellow) ![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

### 📌 Project Overview

A passive, OSINT only external security assessment of a live domain (`client-domain.com`), done as a cybersecurity internship practical task framed as a vendor risk assessment for a client's security steering committee. Passive means no active scanning or probing of the target's systems. Everything here comes from public DNS lookups, WHOIS records, certificate transparency logs, third party scanning services, and simply loading public pages in a browser the way any visitor would.

### 🧰 Tools Used

| Tool | Role |
|---|---|
| `dig` (Kali Linux) | DNS record enumeration |
| [WHOIS](https://who.is) | Domain registration lookup |
| [Qualys SSL Labs](https://www.ssllabs.com/ssltest/) | TLS/certificate configuration analysis |
| [crt.sh](https://crt.sh) | Certificate Transparency log search (subdomain discovery) |

### 🌐 Part 1: DNS Records

An initial `dig client-domain.com ANY` returned an `HINFO "RFC8482"` placeholder. That is expected; modern DNS providers deliberately refuse bulk `ANY` queries (RFC 8482), since they were historically abused for DNS amplification DDoS attacks. So I queried record types individually instead:

| Record | Finding |
|---|---|
| A | `172.67.177.252`, `104.21.51.90`, both Cloudflare managed IPs |
| NS | `oswald.ns.cloudflare.com`, `joyce.ns.cloudflare.com`, DNS managed through Cloudflare |
| MX | Routed through a third party provider, `mx1/mx2/mx3-hosting.jellyfish.systems` |
| SOA | Standard Cloudflare managed record |
| TXT | Google site verification token, MailerLite verification token, SPF record |

Two gaps turned up in the email authentication records. SPF uses `~all` (softfail) instead of `-all` (hardfail); `~all` tells receiving mail servers to flag unauthorised senders as suspicious but deliver the message anyway, where `-all` would reject them outright. DMARC is present but set to `p=none`. DKIM itself is configured fine (RSA key, `default` selector), but with DMARC in monitoring only mode, an email that fails both SPF and DKIM still gets delivered normally, since nothing actually enforces the policy. Moving this to `p=quarantine` or `p=reject` would fix that.

### 🧾 Part 2: Domain / WHOIS Findings

| Field | Value |
|---|---|
| Registrar | NameCheap, Inc. |
| Nameservers | Match the DNS findings above (Cloudflare) |
| Created | August 30, 2022 |
| Expires | August 30, 2026 (about 5 weeks from assessment date) |
| Domain status | `clientTransferProhibited` |
| Registrant contact | Shielded via WHOIS privacy protection |

The domain is reasonably established rather than a throwaway one, but the approaching expiry date is worth flagging, since an expired domain can be re-registered by someone else and used for phishing against the organisation's former contacts. On the positive side, `clientTransferProhibited` locks the domain against being moved to another registrar without authorisation, and WHOIS privacy protection cuts down on spam and social engineering attempts aimed at the registrant.

### 🔒 Part 3: TLS Configuration

All four resolved Cloudflare IPs were tested through SSL Labs. All four came back identical, graded **B**.

| Strengths | Weaknesses |
|---|---|
| 256-bit ECDSA key (`SHA256withECDSA`), roughly equivalent to a 3072-bit RSA key | Still accepts TLS 1.0 and 1.1, both deprecated since 2021 |
| TLS 1.3 supported, including post-quantum key exchange (`X25519MLKEM768`) | Some cipher suites use CBC mode, flagged weak by SSL Labs |
| Forward secrecy supported | No DNS CAA record |
| No known vulnerabilities (Heartbleed, Ticketbleed, ROBOT) | No OCSP stapling; no HSTS |

None of this needs new infrastructure to fix. Disabling TLS 1.0/1.1 and the weak CBC suites, turning on HSTS and OCSP stapling, and adding a CAA record are all configuration changes that can be made at the Cloudflare edge.

### 🧭 Part 4: Subdomain Exposure (Certificate Transparency)

A crt.sh lookup turned up several subdomains beyond the main site. Two stood out.

| Subdomain | Finding |
|---|---|
| `stage.client-domain.com` | Fully live, functional replica of the production site, including working "Apply Now" and registration buttons for interns and employers |
| `cpanel.client-domain.com` | Resolves to a live login page for the hosting control panel, confirming the hosting backend is internet facing |

Staging environments are usually less hardened than production (weaker authentication, outdated dependencies, less monitoring), so an unrestricted public staging site is a real exposure rather than a theoretical one. The exposed cPanel login is a potential target for brute force, phishing, or credential reuse attacks against the hosting account, one step removed from the website itself.

A handful of other subdomains from crt.sh, such as `webmail.`, `webdisk.`, and `autodiscover.`, are standard auto-provisioned cPanel service subdomains rather than anything custom built, so they were noted without being treated as separate findings.

**Recommendation:** put the staging environment behind VPN or IP allowlisting and keep it out of public indexing; protect the cPanel login with two factor authentication and IP allowlisting.

### 📸 Screenshots

| # | File | Description |
|---|---|---|
| 1 | ![Fig1](screenshots/01-dig-any-query.png) | `dig ANY` returning the RFC 8482 placeholder |
| 2 | ![Fig1](screenshots/02-dig-a-record.png) | A record lookup |
| 3 | ![Fig1](screenshots/03-dig-mx-record.png) | MX record lookup |
| 4 | ![Fig1](screenshots/04-dig-ns-record.png) | NS record lookup |
| 5 | ![Fig1](screenshots/05-dig-txt-record.png) | TXT record lookup (SPF, verification tokens) |
| 6 | ![Fig1](screenshots/06-dig-soa-record.png) | SOA record lookup |
| 7 | ![Fig1](screenshots/07-dig-dmarc-record.png) | DMARC record (`p=none`) |
| 8 | ![Fig1](screenshots/08-dig-dkim-record.png) | DKIM record (`default` selector) |
| 9 | ![Fig1](screenshots/09-whois-contact-info.png) | WHOIS contact/privacy information |
| 10 | ![Fig1](screenshots/10-whois-registrar-info.png) | WHOIS registrar, dates, nameservers |
| 11 | ![Fig1](screenshots/11-ssllabs-summary.png) | SSL Labs summary across all 4 IPs (B grade) |
| 12 to 15 | ![Fig1](screenshots/12-15-ssllabs-detail-*.png) | SSL Labs protocol/cipher/certificate breakdown |
| 16 to 18 | ![Fig1](screenshots/16-18-crtsh-subdomains-*.png) | crt.sh Certificate Transparency subdomain results |
| 19 | ![Fig1](screenshots/19-stage-subdomain-live.png) | Live staging site, publicly accessible |
| 20 | ![Fig1](screenshots/20-intern-subdomain-unresolved.png) | Unresolved dangling subdomain reference |

### ⚠️ Limitations

- Assessment stayed passive end to end; no active vulnerability scanning, no authentication attempts, nothing beyond loading public pages as an ordinary visitor would.
- Findings reflect the domain's state at the time of testing (July 2026) and may no longer be current.
- Everything here is reconstructable from public DNS, WHOIS, Certificate Transparency logs, and third party scanning services.

## 👤 Author

**Toochukwu Praise Ajoku**
MSc Cyber Security - Keele University (2026)
Student Member, CIISec

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat&logo=linkedin)](https://www.linkedin.com/in/toochukwu-praise-ajoku/)

---

*This assessment was done on a domain explicitly provided for a cybersecurity internship practical task. Shared here for portfolio and educational purposes only.*
