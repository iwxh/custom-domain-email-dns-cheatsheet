# SMTP Bounce Codes & Email Authentication Troubleshooting Cheatsheet

> Back to [README (EN)](../README.md) | [简体中文](../README.zh-CN.md) | [Registrar DNS Templates](../templates/dns-records-by-registrar.md)

A fast, developer-first decoder for `550`, `421`, `552`, `SPF PermError`, `DKIM Fail`, and `DMARC` rejections when sending from a custom domain.

---

## 1. High-Frequency Bounce Code Decoder

| SMTP Code / Keyword | Receiver Meaning | Most Likely Cause | Immediate Fix |
| :------------------ | :--------------- | :---------------- | :------------ |
| **`550-5.7.26`** (Gmail) | Unauthenticated email blocked under Gmail/Yahoo sender rules | Missing or failing both SPF and DKIM, or neither aligns with the `From:` domain | Publish valid SPF + DKIM, confirm `Authentication-Results` passes alignment |
| **`550 5.7.1`** | Policy / reputation / authentication rejection | Missing SPF/DKIM/DMARC, sending IP mismatch, or recipient domain blocklist | Check raw bounce headers, verify SPF includes actual sending host, inspect PTR/rDNS |
| **`550 5.7.25`** (Gmail) | Sending IP lacks valid reverse DNS (PTR) | Self-hosted mail server or misconfigured VPS IP without matching PTR + forward A | Configure PTR on VPS provider or send through an established mail host |
| **`550 5.1.1`** / `User unknown` | Recipient mailbox does not exist | Typo in email address, disabled employee account, or recipient domain has no MX | Verify spelling via another channel; remove address from retry loops |
| **`550 5.4.1`** (Microsoft 365) | Recipient address rejected: Access denied | Recipient's Microsoft 365 tenant does not have that mailbox or has Directory-Based Edge Blocking on | Double-check exact recipient alias; do not retry blindly |
| **`SPF PermError`** | Permanent SPF evaluation error | Two separate `v=spf1` TXT records on `@`, syntax typo, or **> 10 DNS lookups** | Merge into ONE `v=spf1` TXT record and trim/flatten includes to <= 10 |
| **`DKIM=fail (body hash did not verify)`** | Message altered in transit after signing | Mailing list footer injection, antivirus gateway rewriting HTML, or line-wrapping mismatch | Test direct send to a fresh Gmail/Outlook test box to isolate intermediary gateway |
| **`DKIM=fail (no key for signature)`** | Public key lookup returned `NXDOMAIN` | Wrong selector name, duplicated domain suffix (`s._domainkey.example.com.example.com`), or Cloudflare orange-cloud proxy on CNAME | Fix Host name to relative selector, set DNS-only (grey cloud), verify with `dig` |
| **`DMARC=fail`** | Neither SPF nor DKIM aligned with header `From:` | Sending through Gmail SMTP / Cloudflare forwarding hack where `Return-Path` and `d=` belong to another domain | Send natively through a real custom-domain mailbox host whose DKIM `d=` matches your `From:` domain |
| **`421 4.7.0` / `451 4.7.1`** | Temporary deferral / rate limit | Brand-new domain sending a sudden burst, or grey-listing on first contact | Pause bulk sends; ramp volume slowly over a [14-day manual warm-up plan](https://mailsuro.com/en/guides/new-domain-email-warmup-14-day-plan/) |
| **`552 5.2.2` / `552 5.3.4`** | Mailbox full or message size exceeded | Attachment exceeds 10–25 MB limit (base64 adds ~33% overhead) or recipient quota full | Compress attachment or share a download link instead |

---

## 2. Five-Minute Triage Workflow

When a customer reports "I didn't receive your email" or you receive a bounce (`Mail Delivery Subsystem`):

1. **Read the 3-digit + enhanced status code first**
   - `4xx` (`421`, `451`, `452`): Temporary deferral—your server will usually retry; check rate limits and domain age.
   - `5xx` (`550`, `552`, `554`): Permanent rejection—retrying the exact same config will keep failing.
2. **Inspect the raw headers locally (never paste private customer quotes into third-party upload sites)**
   - Look for `Authentication-Results:` and check `spf=`, `dkim=`, and `dmarc=` status plus the `header.d=` / `smtp.mailfrom=` domains.
   - Use the 100% browser-local [Email Header Analyzer](https://mailsuro.com/en/tools/header-analyzer/) (zero network upload, body stripped automatically).
3. **Check live authoritative DNS from the CLI**
   ```bash
   # 1. Confirm MX points to the active mail host
   dig +short MX example.com

   # 2. Confirm EXACTLY ONE v=spf1 record exists
   dig +short TXT example.com | grep "v=spf1"

   # 3. Verify the exact DKIM selector seen in the failing email's DKIM-Signature (s=...)
   dig +short TXT <selector>._domainkey.example.com

   # 4. Inspect active DMARC policy
   dig +short TXT _dmarc.example.com
   ```
4. **Count nested SPF lookups before editing**
   - Remember `include:`, `a`, `mx`, `ptr`, `exists`, and `redirect=` all burn the 10-lookup budget—including nested `include:` records inside third-party ESPs!
   - Merge cleanly with the [SPF & DMARC Generator](https://mailsuro.com/en/tools/spf-dmarc-generator/) and re-verify live with the [DNS Health Checker](https://mailsuro.com/en/tools/dns-check/).

---

## 3. Common Real-World Root Causes Developers Miss

- **Sending transactional OTPs and human founder emails from the exact same root domain**: A password-reset spike or bounced signup form can drag down reputation for `founder@example.com`. Put transactional mail on a subdomain (`mail.example.com` or `notify.example.com`) with its own SPF/DKIM.
- **Forgotten legacy SPF after switching providers**: Leaving `include:spf.old-provider.com` alongside a new host wastes 2–5 lookups and frequently tips a domain over the 10-lookup cliff when adding Stripe, HelpScout, or Mailchimp later.
- **Hidden `Reply-To` mismatch**: Website contact forms that set `From: visitor@gmail.com` instead of `From: noreply@example.com` + `Reply-To: visitor@gmail.com` fail Gmail's `p=reject` DMARC policy immediately.

---

## Related Deep-Dive Guides

- [Complete Bounce Code Playbook (`550 5.7.1`, `SPF PermError`, `DKIM Fail`)](https://mailsuro.com/en/guides/email-bounce-codes-550-spf-dkim-fix/)
- [How to Read DMARC XML Reports & Upgrade Safely to `p=reject`](https://mailsuro.com/en/guides/understand-dmarc-reports-prevent-spoofing/)
- [14-Day Safe Warm-Up Plan for Brand-New Domains](https://mailsuro.com/en/guides/new-domain-email-warmup-14-day-plan/)
