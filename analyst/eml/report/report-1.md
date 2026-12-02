# Email Phishing Analysis Report

Ticket ID: INC-2026-001  
Analyst: Andra  
Investigation Date: 20 November 2026  
Sample File: sample-1.eml  
Sample Source: Public phishing pot repository — `github.com/rf-peixoto/phishing_pot` (already sanitized at source)  
Threat Type: Credential Phishing / VPS Abuse  
Status: Confirmed Phishing — High Severity  
Context: Independent analysis for portfolio purposes — not a client engagement.

## 1. Bottom Line

This is a confirmed credential-phishing email impersonating Banco do Bradesco (Livelo). It was sent from an abused low-cost VPS, failed SPF/DMARC authentication, and lures recipients to a fake `.me` domain to steal banking credentials.

## 2. Key Evidence

- **Sending infrastructure mismatch:** Return-Path and Message-ID point to `ubuntu-s-1vcpu-1gb-35gb-intel-sfo3-06...`, a default VPS hostname (likely DigitalOcean), not a Bradesco mail server.
- **Authentication failure:** SPF and DMARC returned `temperror`; DKIM was not signed. Legitimate bank email should pass authentication cleanly.
- **Sender/domain mismatch:** The display name claims `atendimento.com.br`, but the actual sending host and the Message-ID/Return-Path domains are unrelated — a clear spoofing indicator.

## 3. Attack Method

The email uses false urgency: “92,990 points expiring today” and a fake “35% discount.” The body is Base64-encoded to bypass text-based spam filters. The “Resgatar Agora” button redirects to:

`hxxps://blog1seguimentmydomaine2bra[.]me/`

## 4. Response

- Block `blog1seguimentmydomaine2bra[.]me` at the mail gateway/proxy.
- Delete or quarantine the email from affected inboxes.
- Check whether any user clicked or submitted credentials. If yes: force password reset and enable MFA immediately.
- Notify users: do not click emails about expiring points or large discounts; report them first.

## 5. Tools & Methodology

- **Header inspection:** manual review of Return-Path, Message-ID, and Authentication-Results.
- **Payload decoding:** CyberChef (Base64 decode).
- **URL/threat intel:** VirusTotal, urlscan.io.
- **Analysis flow:** header analysis → authentication check → body/payload inspection → IoC extraction → response recommendation.

**Environment:** Android + Termux as the primary device. Header fields were reviewed manually from the raw `.eml` in a text viewer; Base64 decoding was done in CyberChef for visual verification; URL/IP reputation checks used browser-based threat intel (VirusTotal, urlscan.io). CLI tooling (`grep`, `awk`, `dig`, `whois`) is planned as a follow-up efficiency comparison.

**Sample provenance:** obtained from a public phishing pot repository — `github.com/rf-peixoto/phishing_pot`; the sample was already sanitized by the source before publication. No credentials were exfiltrated or used during analysis.

**Limitations:** the malicious URL was offline at analysis time, so live detonation was not possible. Assessment relies on header and payload artifacts.

## 6. Evidence References

- Header analysis: ![](./evidence/sample-1/header-analysis.png)
- Decoded payload: ![](./evidence/sample-1/payload-decoded.png)
- Raw HTML payload: ![Click here to see the full payload](./evidence/sample-1/source-code/email-payload.html.txt)
