# Email Phishing Analysis Report

Ticket ID: INC-2026-003  
Analyst: Andra  
Investigation Date: 23 November 2026  
Sample File: sample-2.eml  
Sample Source: Public phishing pot repository — `github.com/rf-peixoto/phishing_pot` (already sanitized at source)  
Threat Type: Malicious Browser Extension Distribution (Credential & Crypto Wallet Theft)  
Status: Confirmed Phishing — High Severity  
Context: Independent analysis for portfolio purposes — not a client engagement.

## 1. Bottom Line

This is a confirmed malicious-extension distribution campaign impersonating OKX, a major cryptocurrency exchange. Unlike traditional phishing that hosts fake login pages, the attacker redirects victims to a **real Chrome Web Store listing** for a cloned OKX Wallet extension. Because the link points to a legitimate Google domain, URL blocklists and reputation-based filters are bypassed. Once installed, the extension can steal browser cookies, passwords, and crypto wallet seed phrases. Severity is high.

## 2. Key Evidence

- **Complete authentication failure:** SPF `none`, DKIM `fail`, DMARC `none`. This is a stronger failure posture than a typical spoof — there is no attempt to pass authentication at all.
- **Infrastructure mismatch (“Frankenstein” email):** the visible From domain is `handpay.com.cn` — which is **a legitimate Chinese third-party payment company** (Shanghai Handpay Information Technology, holder of a PBOC payment license), not an attacker-registered phishing domain. However, the DKIM signing domain `dev.roombird.ru` resolves to `5.188.28.177`, a VPS in St Petersburg, Russia (ASN 200487, OOOVPS-AS, PTR `sb8b3bcb5.fastvps-server.com`). A legitimate payment company does not sign mail from a Russian VPS.
- **List-Unsubscribe header abuse:** the attacker inserted a `List-Unsubscribe` header pointing to a legitimate `chromewebstore.google.com` URL. This is deliberate — it borrows Google’s domain reputation to make the message look like a legitimate system notification to filters such as Microsoft Outlook.
- **Payload is not a fake domain:** the link resolves to a real Chrome Web Store detail page for an extension named “OKX Wallet Dashboard” with ID `inophbikolocipigmkhlfkdkkiccjgpgh`. This is why URL-reputation tools will not flag it — the URL is genuinely Google’s.

## 3. Attack Method

The email uses **authority + FOMO**: it impersonates OKX and claims “over 10 million users” and a “4.7/5 rating” to build trust, then offers “exclusive access to Decentralized Finance Technology.”

The payload is a single Chrome Web Store link:

`hxxps://chromewebstore.google[.]com/detail/okx-wallet-dashboard/inophbikolocipigmkhlfkdkkiccjgpgh`

The extension ID `inophbikolocipigmkhlfkdkkiccjgpgh` is a malicious clone. If installed, it can:

- steal browser cookies and saved passwords,
- access crypto wallet seed phrases / private keys,
- exfiltrate data to attacker-controlled infrastructure.

**Campaign context:** Socket.dev documented a coordinated campaign of **12 OKX Wallet clone extensions** (part of a 16-extension Firefox family also impersonating Rabby Wallet) that intercept 12- or 24-word recovery phrases during wallet import and send them to attacker-controlled Cloudflare Workers[reference:0]. While this sample uses Chrome and a different extension ID, the TTP — cloned wallet UI, seed-phrase interception, legitimate-store hosting — fits the same campaign family. The extension ID was not resolvable on the Chrome Web Store at analysis time, consistent with takedown or delisting.

## 4. Response

- **Block sender infrastructure:** block `handpay.com.cn` and sender IP `180[.]168[.]61[.]82` at the mail gateway.
- **Block DKIM signing domain:** block `roombird.ru` as a sender/signing domain indicator.
- **Report the extension:** submit the extension ID `inophbikolocipigmkhlfkdkkiccjgpgh` to Google for takedown review.
- **Endpoint check:** scan endpoints of any user who clicked the link or installed the extension. If installed: remove the extension, rotate browser-stored credentials, and check for crypto wallet access.
- **Treat wallet as compromised if seed phrase entered:** if any user entered a real recovery phrase into the extension, advise creating a new wallet from a clean environment and moving assets immediately. Changing only the extension password does not revoke a stolen seed phrase[reference:1].
- **Notify users:** legitimate app-store links can still be malicious. Verify the publisher and cross-check the extension against the official vendor’s website before installing.

## 5. Tools & Methodology

- **Header inspection:** manual review of Return-Path, Authentication-Results, DKIM `d=` domain, and `List-Unsubscribe`.
- **Encoding:** Base64 decode of the display name (`T0tYIEV4dGVuc2lvbg==` → “OKX Extension”).
- **URL/threat intel:** VirusTotal, urlscan.io for `roombird.ru` / `5.188.28.177`, Socket.dev campaign research for OKX/Rabby clone extensions.
- **Analysis flow:** header analysis → authentication check → display-name decode → payload/link inspection → infrastructure correlation → response recommendation.

**Environment:** Android + Termux as the primary device. Header fields were reviewed manually from the raw `.eml` in a text viewer; Base64 decoding was done in CyberChef for visual verification; URL/IP reputation checks used browser-based threat intel (VirusTotal, urlscan.io). CLI tooling (`grep`, `awk`, `dig`, `whois`) is planned as a follow-up efficiency comparison.

**Sample provenance:** obtained from a public phishing pot repository — `github.com/rf-peixoto/phishing_pot`; the sample was already sanitized by the source before publication. No credentials were exfiltrated or used during analysis.

**Limitations:** the Chrome Web Store listing was not resolvable at analysis time, so the extension package itself was not downloaded or statically analyzed. Assessment relies on header artifacts, the URL structure, and public campaign research.

## 6. Evidence References

- Header analysis: ![](./evidence/sample-2/header-analysis.png)
- Email body analysis: ![](./evidence/sample-2/email-body-text.png)
- Raw HTML payload: ![Click here to see the full payload](./evidence/sample-2/source-code/email-payload.html.txt)
