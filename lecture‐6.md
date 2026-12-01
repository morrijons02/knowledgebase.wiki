# OSINT (Open Source Intelligence)

## Lecture Topics Covered

1. Open Source Intelligence (OSINT)
2. Data Sources (Data Vectors)
3. OSINT Applications
4. The Dark Side of OSINT
5. Advanced Search Techniques (Google Dorking)
6. DNS Records as Intelligence
7. Certificate Transparency (CT)
8. Documents and Metadata
9. Technology Stack Fingerprinting
10. OPSEC (Operational Security)
11. Protecting Hardware and Software
12. Hiding Location and Identity
13. Behavioral OPSEC (Human Factors)

---

## 1. Open Source Intelligence (OSINT)

**OSINT** is the process of collecting, analyzing and making decisions based on information that is publicly available and legally accessible.

- Information can be free or paid.
- OSINT uses public sources rather than classified or restricted information.
- It is more than simply searching Google.

## 2. Data Sources (Data Vectors)

OSINT information comes from many different sources.

| Source | Examples |
|---|---|
| Internet | Search engines, social media, Reddit, Hacker News |
| Domain information | Whois, domain registrations |
| Government/public records | Court filings, property records, census data, patents, financial reports |
| Grey literature | Technical reports, whitepapers, conference papers |
| Technical data | PDF metadata, GitHub commit history |
| Mass media | News, radio, print media, broadcasts |

**Grey literature:** Material published outside traditional commercial publishing, such as reports, whitepapers and conference proceedings.

## 3. OSINT Applications

### Cybersecurity

**Red Team (offensive testing):**
- Reconnaissance before testing.
- Mapping infrastructure through public DNS records.
- Identifying employees for authorized social-engineering tests.

**Blue Team (defense):**
- Monitoring paste sites for leaked credentials.
- Tracking threat actors.
- Searching for accidentally exposed code repositories.

### Other sectors

- **Law enforcement:** Tracking criminal networks and counter-terrorism intelligence.
- **Business:** Competitive analysis, mergers and acquisitions due diligence, supply-chain verification.
- **Journalism:** Fact-checking and geolocating events using landmarks or satellite imagery.

## 4. The Dark Side of OSINT

Malicious actors can use public information against people and organizations.

- **Target profiling:** Using public information, such as LinkedIn, to identify employees, roles and technologies.
- **Social engineering:** Creating believable messages based on personal interests, hobbies or recent events.
- **Spear-phishing:** Targeted phishing aimed at a specific person.
- **Doxing:** Combining separate pieces of information to expose someone's identity or address, often to intimidate, harass or endanger them.

**Important:** Information that seems harmless individually can become dangerous when combined.

## 5. Advanced Search Techniques (Google Dorking)

Google Dorking uses search operators to narrow down search results.

| Operator | Purpose | Example |
|---|---|---|
| `site:` | Restricts results to a website or domain | `site:linkedin.com "project manager"` |
| `filetype:` | Searches for a specific file type | `filetype:pdf "confidential"` |
| `intitle:` | Searches for words in page titles | `intitle:"index of"` |

## 6. DNS Records as Intelligence

DNS records can reveal information about an organization's infrastructure and service providers.

| DNS Record | What it reveals |
|---|---|
| MX | Which mail servers handle email |
| TXT / SPF | Which senders are authorized to send email for a domain |
| TXT / DMARC | Policy for handling email that fails authentication: none, quarantine or reject |
| NS | Which servers manage DNS for a domain |
| A | IPv4 address |
| AAAA | IPv6 address |
| CNAME | Alias to another domain or hostname |

**Why is this useful?**

DNS records can help identify:
- Email providers.
- Hosting providers and infrastructure.
- IP addresses associated with a domain.
- Other services connected to an organization.

## 7. Certificate Transparency (CT)

**Certificate Transparency** is a system where publicly trusted Certificate Authorities (CAs) publish issued certificates in public logs.

These logs can be searched without contacting the target directly.

### What can CT reveal?

- Subdomains.
- Internal-looking or staging hostnames.
- Hostnames that may not be obvious from the main website.
- When a certificate or hostname first appeared.

**Tool:** `crt.sh`