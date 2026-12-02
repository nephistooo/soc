# Email Phishing Analysis Report

Ticket ID: INC-2026-000  
Analyst: Andra  
Investigation Date: 21 November 2026  
Sample File: sample-0.eml  
Sample Source: Public phishing pot repository — `github.com/rf-peixoto/phishing_pot` (already sanitized at source)  
Threat Type: Promotional Malware / Credential Harvesting  
Status: Confirmed Phishing — High Severity  
Context: Independent analysis for portfolio purposes — not a client engagement.

## 1. Bottom Line

This is a confirmed credential-harvesting / malware-delivery campaign targeting German-speaking recipients with a fake “Speeder Pro Radar” promotion. Unlike INC-2026-001, the attacker did not use a low-reputation VPS: authentication passed (SPF/DKIM/DMARC), but the DKIM signing domain is mismatched, and the payload abuses legitimate Microsoft Azure infrastructure for hosting. Severity remains high.

## 2. Key Evidence

- **Authentication passes but DKIM domain mismatch:** SPF, DKIM, and DMARC all return `pass`, yet the DKIM `header.d` resolves to `aeronovahq.co.uk`, not the visible From domain `naturespaints.com`. This is a strong relay/spoofing indicator even when authentication “passes.”
- **Reputation abuse, not brute force:** the sender domain `naturespaints.com` appears to be a legitimate/aged domain, likely compromised or abused to inherit reputation and bypass spam filters.
- **Payload hosted on Azure via randomized subdomains:** the malicious URLs use `*.cloud-xip.com` subdomains that resolve to `172[.]202[.]98[.]170`, hosted by Microsoft Corporation (AS8075) — confirmed by public threat-intel records showing the same randomized-subdomain pattern (`apcqpipz.172-202-98-170.cloud-xip.com`) marked as suspicious[reference:0][reference:1].

## 3. Attack Method

The email uses German-language false urgency (“Zeitlich begrenztes Angebot 75% Rabatt auf Speeder Pro” — limited-time 75% discount) and greed as bait. The body is plain `7bit` HTML, not Base64 — the attacker relies on domain reputation rather than encoding to evade filters.

Evasion and tracking techniques:

- **Randomized subdomains / wildcard DNS:** multiple subdomains (`oppvfoab`, `kjujzwne`, `uicavxea`) point to the same IP, with the raw IP embedded as a fallback subdomain (`172-202-98-170.cloud-xip.com`), to bypass URL blocklists.
- **Trust abuse via Imgur:** payload images are hosted on `i.imgur.com` to evade image-security filtering.
- **Tracking pixel:** a hidden 1×1 image reports victim IP, device type, and open time back to the attacker.
- **A/B testing:** separate text and image hyperlinks let the attacker measure which element the victim clicked.

## 4. Response

- Block all randomized URLs under `*.cloud-xip.com` used in this sample, plus the tracking URL, and block `172[.]202[.]98[.]170` and `52[.]142[.]184[.]119` at the firewall/proxy.
- Block sender domains `naturespaints.com` and `aeronovahq.co.uk` unless confirmed as legitimate partners.
- Delete or quarantine the email from affected inboxes.
- Check whether any user interacted with the email (opened images, clicked links). If yes: treat as potential malware/credential exposure — isolate, scan, and reset credentials if any were entered.
- Notify users: be cautious of extreme discounts (e.g., 75%) for products they never searched for, especially in a foreign language.

## 5. Tools & Methodology

- **Header inspection:** manual review of Return-Path, Sender IP, Authentication-Results, and DKIM `header.d`.
- **Payload inspection:** raw HTML review (7bit, no decoding required); link and image extraction.
- **URL/threat intel:** VirusTotal, urlscan.io, URLert/ScamLens-style reputation lookups for `cloud-xip.com` and its randomized subdomains.
- **Analysis flow:** header analysis → authentication check → payload/HTML inspection → IoC extraction → infrastructure correlation → response recommendation.

**Environment:** Android + Termux as the primary device. Header fields were reviewed manually from the raw `.eml` in a text viewer; Base64 decoding was done in CyberChef for visual verification; URL/IP reputation checks used browser-based threat intel (VirusTotal, urlscan.io). CLI tooling (`grep`, `awk`, `dig`, `whois`) is planned as a follow-up efficiency comparison.

**Sample provenance:** obtained from a public phishing pot repository — `github.com/rf-peixoto/phishing_pot`; the sample was already sanitized by the source before publication. No credentials were exfiltrated or used during analysis.

**Limitations:** the malicious URLs were not detonated in a live sandbox during this analysis; assessment relies on header artifacts, raw HTML, and public threat-intel corroboration of the hosting infrastructure.

## 6. Evidence References

- Header analysis: ![](./evidence/sample-0/header-analysis.png)
- Payload decoded: ![](./evidence/sample-0/payload-decoded.png)
- Raw HTML payload: ![Click here to see the full payload (decoded)](./evidence/sample-0/source-code/email-payload.html.txt)
