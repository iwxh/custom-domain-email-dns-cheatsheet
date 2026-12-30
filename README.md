# Custom Domain Email DNS Cheatsheet & Troubleshooting Handbook

> **English** | [简体中文](./README.zh-CN.md) | [Email Header Debugging](./guides/email-header-debugging-cheatsheet.md) | [Business Email Naming](./guides/business-email-naming-guide.md) | [Email Without a Website](./guides/no-website-custom-domain-email.md) | [Zoho Free IMAP Math](./guides/zoho-free-imap-alternative-math.md) | [Registrar DNS Templates](./templates/dns-records-by-registrar.md) | [550 Bounce Decoder](./troubleshooting/bounce-codes-550-cheatsheet.md) | [Launch & Migration Checklist](./CHECKLIST.md)

A practical, vendor-neutral quick reference for configuring **MX, SPF, DKIM, and DMARC** on custom domains, avoiding registrar-specific traps, and fixing `550 5.7.1`, `SPF PermError`, and spam-folder delivery issues.

---

## 1. The 4 Essential Email DNS Records

| Record                 | Host / Name             | Purpose                                                     | Example Value                                          |
| :--------------------- | :---------------------- | :---------------------------------------------------------- | :----------------------------------------------------- |
| **MX**                 | `@`                     | Routes incoming mail to your mail server                    | `10 mail.example-host.com`                             |
| **TXT (SPF)**          | `@`                     | Declares which servers may send mail for your domain        | `v=spf1 include:_spf.example-host.com ~all`            |
| **TXT / CNAME (DKIM)** | `<selector>._domainkey` | Publishes the public key receivers use to verify signatures | `v=DKIM1; k=rsa; p=MIIBIjANBgkq...`                    |
| **TXT (DMARC)**        | `_dmarc`                | Requires SPF/DKIM alignment with `From:` and sets policy    | `v=DMARC1; p=quarantine; rua=mailto:dmarc@example.com` |

> **Golden Rules**
>
> 1. **One SPF record per domain**: RFC 7208 forbids multiple `v=spf1` TXT records on the same host. Merge multiple senders into a single record.
> 2. **10 DNS lookup ceiling**: Mechanisms like `include:`, `a`, `mx`, and `redirect=` count toward SPF's hard limit of 10 lookups. Exceeding 10 triggers `SPF PermError`.
> 3. **Never proxy mail records**: On Cloudflare DNS, keep MX, SPF, DKIM (including CNAME DKIM), and DMARC set to **DNS only (grey cloud)**.
> 4. **Avoid root `@` CNAME + MX conflict**: DNS standards forbid putting both `CNAME` and `MX` on the root apex (`@`).

---

## 2. Common Provider SPF `include:` Reference

Verify live values in your provider's dashboard before publishing:

| Mail / Transactional Provider | Common SPF Mechanism                                                          |
| :---------------------------- | :---------------------------------------------------------------------------- |
| Google Workspace              | `include:_spf.google.com`                                                     |
| Microsoft 365                 | `include:spf.protection.outlook.com`                                          |
| Zoho Mail                     | `include:zoho.com` _(regional variants: `zoho.eu`, `zoho.in`, `zoho.com.cn`)_ |
| Fastmail                      | `include:spf.messagingengine.com`                                             |
| Mailsuro                      | `include:_spf.mailsuro.com`                                                   |
| Amazon SES                    | `include:amazonses.com`                                                       |
| SendGrid                      | `include:sendgrid.net`                                                        |
| Mailgun                       | `include:mailgun.org`                                                         |
| Postmark                      | `include:spf.mtasv.net`                                                       |
| Brevo (Sendinblue)            | `include:spf.brevo.com`                                                       |
| Tencent Exmail                | `include:spf.mail.qq.com`                                                     |
| Alibaba Mail                  | `include:spf.qiye.aliyun.com`                                                 |
| NetEase Enterprise Mail       | `include:spf.qiye.163.com`                                                    |

**Example merged SPF (human mailbox + Amazon SES):**

```txt
v=spf1 include:_spf.mailsuro.com include:amazonses.com ~all
```

> **Tip**: For high-volume OTP/transactional email, isolate automated sending on a subdomain (e.g. `mail.yourdomain.com`) with its own SPF/DKIM so signup spikes never risk your root domain's human email reputation.

---

## 3. Registrar-Specific Gotchas

| DNS Host / Registrar         | Most Common Mistake                                                          | Fix                                                                                                                                                 |
| :--------------------------- | :--------------------------------------------------------------------------- | :-------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Cloudflare**               | Leaving DKIM `CNAME` set to orange-cloud **Proxied**                         | Switch to grey-cloud **DNS only** ([full guide](https://mailsuro.com/en/guides/cloudflare-email-dns-setup/))                                        |
| **Cloudflare Email Routing** | Trying to send/reply from a forwarding-only setup                            | Disable Email Routing before adding a full mailbox host's MX ([comparison](https://mailsuro.com/en/guides/cloudflare-email-routing-alternative/))   |
| **Alibaba Cloud (Aliyun)**   | Selecting an ISP line (Telecom/Unicom) instead of Default                    | Keep **ISP Line = Default** on all MX/TXT mail records ([full guide](https://mailsuro.com/en/guides/aliyun-email-dns-setup/))                       |
| **Tencent Cloud (DNSPod)**   | Root `@` CNAME colliding with MX                                             | Move CDN CNAME to `www` and use `A` record on `@` ([full guide](https://mailsuro.com/en/guides/dnspod-tencent-email-dns-setup/))                    |
| **Namecheap**                | Leaving **Email Forwarding** active instead of **Custom MX**                 | Switch Mail Settings to **Custom MX** ([full guide](https://mailsuro.com/en/guides/namecheap-email-dns-setup/))                                     |
| **GoDaddy / Porkbun**        | Pasting full domain suffix into Host/Name (`_dmarc.example.com.example.com`) | Enter only the relative host (`@`, `_dmarc`, `selector._domainkey`) ([full guide](https://mailsuro.com/en/guides/godaddy-porkbun-email-dns-setup/)) |

---

## 4. SMTP Bounce Code Quick Decoder

| Error / Code                  | Likely Root Cause                                                              | First Action                                                                                                               |
| :---------------------------- | :----------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------- |
| `550 5.7.1` / `550-5.7.26`    | Unauthenticated sender (missing/failing SPF or DKIM) or recipient policy block | Verify live MX/SPF/DKIM/DMARC alignment                                                                                    |
| `550 5.1.1` / `User unknown`  | Invalid recipient address or missing recipient MX                              | Double-check spelling; stop retrying dead addresses                                                                        |
| `SPF PermError`               | Duplicate `v=spf1` records or > 10 DNS lookups                                 | Delete duplicate record and flatten/trim includes to <= 10                                                                 |
| `DKIM Fail` / `bad signature` | Broken key, stray quotes/line breaks, or proxied CNAME                         | Republish exact key as DNS-only                                                                                            |
| `421 4.7.0` / `451 4.7.1`     | Temporary throttling (typical on brand-new domains)                            | Slow volume and follow a [14-day manual warm-up plan](https://mailsuro.com/en/guides/new-domain-email-warmup-14-day-plan/) |
| `552 5.2.2` / `552 5.3.4`     | Recipient mailbox full or attachment over server cap                           | Compress attachment or link to a hosted file                                                                               |

Full troubleshooting playbook: [SMTP Bounce Codes Cheatsheet](./troubleshooting/bounce-codes-550-cheatsheet.md) · [Fix 550 5.7.1, SPF PermError & DKIM Bounces](https://mailsuro.com/en/guides/email-bounce-codes-550-spf-dkim-fix/)

---

## 5. Safe 3-Stage DMARC Rollout

Never jump straight to `p=reject` before verifying every legitimate sender (mailbox, CRM, storefront, billing, website forms):

```txt
# Stage 1 — Monitor only (1–2 weeks): collect aggregate reports, block nothing
v=DMARC1; p=none; rua=mailto:dmarc@example.com

# Stage 2 — Quarantine gradually (1–2 weeks): send failing mail to Spam
v=DMARC1; p=quarantine; pct=50; rua=mailto:dmarc@example.com

# Stage 3 — Full anti-spoofing enforcement: reject unaligned forged mail
v=DMARC1; p=reject; adkim=r; aspf=r; rua=mailto:dmarc@example.com
```

Learn how to read `.xml.gz` aggregate reports: [Read DMARC Reports & Stop Domain Spoofing](https://mailsuro.com/en/guides/understand-dmarc-reports-prevent-spoofing/)

---

## 6. Custom Domain Email Hosting Quick Comparison (2026)

If you are choosing a custom-domain mail host for a solo project, indie SaaS, or small team before configuring DNS, here is a quick architectural comparison:

| Hosting Path | Native SMTP + Own DKIM | Standard IMAP / SMTP Apps | Typical Pricing | Key Trade-offs |
| :--- | :---: | :---: | :--- | :--- |
| **Google Workspace** | Yes | Yes | ~$7+ / user / month | Full productivity suite, but per-seat pricing multiplies fast for role addresses (`hello@`, `support@`, `billing@`) |
| **Zoho Mail Free** | Yes | **No** (Web/App only) | $0 (up to 5 users) | Great for webmail-only use, but IMAP/SMTP requires upgrading to a paid tier |
| **Cloudflare Email Routing** | **No** (Forwarding only) | Forwarding only | $0 | Great for receiving; spoofing `From:` via Gmail SMTP fails DMARC alignment under modern bulk/sender rules |
| **Mailsuro** ([mailsuro.com](https://mailsuro.com/en/)) | **Yes** | **Yes** (Webmail + IMAP/SMTP) | **30-day self-service trial** (1 domain, 1 mailbox, no auto-charge; domain separate); Starter $19/yr (3), Team $39/yr (10) | Flat-tier bundled pricing, no website or company paperwork required, ad-free global servers, full IMAP export anytime |

New to custom-domain email? Read **[Can You Create a Custom Domain Email Without a Website?](./guides/no-website-custom-domain-email.md)** or **[Zoho Free IMAP/SMTP Alternative Cost Math](./guides/zoho-free-imap-alternative-math.md)**.

---

## 7. Free Browser-Based Diagnostic Tools (No Login Required)

Maintained as free public utilities by [Mailsuro](https://mailsuro.com/en/):

- **[Email DNS Health Checker](https://mailsuro.com/en/tools/dns-check/)** — Live check for MX, SPF (duplicate & 10-lookup check), DMARC, and common DKIM selectors with a 0–100 score.
- **[SPF & DMARC Record Generator](https://mailsuro.com/en/tools/spf-dmarc-generator/)** — Merge existing SPF records with 13+ mail providers while counting DNS lookups live.
- **[100% Browser-Local Email Header Analyzer](https://mailsuro.com/en/tools/header-analyzer/)** — Zero-upload parser for raw headers: checks `Authentication-Results`, hop-by-hop delays, clock skew, and TLS encryption strictly in your browser.
- **[Business Email Name & HTML Signature Generator](https://mailsuro.com/en/tools/email-name-generator/)** — Plan role addresses (`hello@`, `support@`, `billing@`) and export client-safe HTML signatures locally.
- **[Custom Domain Email Cost Calculator](https://mailsuro.com/en/tools/email-cost-calculator/)** — Compare bundled custom-domain email pricing vs per-seat Google Workspace, Microsoft 365, Fastmail, and Zoho Mail (including role aliases & IMAP/SMTP rules).

Looking for copy-paste DNS templates per provider? See [Registrar DNS Templates](./templates/dns-records-by-registrar.md).

---

## 8. Quick CLI Verification Commands

```bash
# Check MX records
dig +short MX example.com

# Check SPF TXT record (confirm exactly ONE v=spf1 line)
dig +short TXT example.com | grep "v=spf1"

# Check DMARC policy
dig +short TXT _dmarc.example.com

# Check a specific DKIM selector (replace "default" with your selector)
dig +short TXT default._domainkey.example.com
```

Windows PowerShell equivalent:

```powershell
Resolve-DnsName -Type MX example.com
Resolve-DnsName -Type TXT example.com | Where-Object { $_.Strings -match 'v=spf1' }
Resolve-DnsName -Type TXT _dmarc.example.com
```

---

## Contributing & License

Pull requests adding registrar edge cases, updated provider SPF mechanisms, or bounce-code fixes are welcome!  
Released under the [MIT License](./LICENSE).
