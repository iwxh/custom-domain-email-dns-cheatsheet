# Can You Create a Custom Domain Email Without a Website? (DNS Guide & FAQ)

> **Short answer: Yes.** Email routing (`MX`, `SPF`, `DKIM`, `DMARC`) and website hosting (`A`, `AAAA`, `CNAME`) live in completely separate DNS records. You only need a registered domain name—**no web server, no landing page, and no website builder required**.

---

## 1. Why a Domain Works for Email With Zero Website Hosting

When someone sends mail to `hello@yourdomain.com`, their mail server **does not** look up your website (`A`/`AAAA`). Instead, it asks DNS exclusively for your domain's **`MX` (Mail Exchanger)** records:

| Service | DNS Record Types Used | Required for Email? |
| :--- | :--- | :---: |
| **Receiving Email** | `MX` on `@` | **Yes** |
| **Sending & Anti-Spoofing** | `TXT` (`SPF`, `DMARC`) + `TXT`/`CNAME` (`DKIM`) | **Yes** |
| **Hosting a Website** | `A`, `AAAA`, or `CNAME` (`www`) | **No** |

That means you can register `yourbrand.com` at Cloudflare Registrar, Porkbun, Namecheap, GoDaddy, Aliyun, or DNSPod, point only the 4 email DNS records to an email host, and start sending and receiving mail on webmail, Apple Mail, Outlook, or Thunderbird within minutes—even if visiting `https://yourbrand.com` shows nothing yet.

---

## 2. Minimal 4-Record DNS Blueprint (No Website Required)

Replace `example-host.com` and the DKIM selector with the exact values provided by your mail host:

| Type | Host / Name | Value | Cloudflare Proxy |
| :--- | :--- | :--- | :---: |
| **MX** | `@` | `10 mail.example-host.com` | N/A (DNS only) |
| **TXT** | `@` | `v=spf1 include:_spf.example-host.com ~all` | DNS only |
| **TXT or CNAME** | `<selector>._domainkey` | Provided DKIM public key or target host | **DNS only (grey cloud)** |
| **TXT** | `_dmarc` | `v=DMARC1; p=none; rua=mailto:dmarc@yourdomain.com` | DNS only |

**Verify live in 10 seconds** with our free, no-login [Email DNS Health Checker](https://mailsuro.com/en/tools/dns-check/?utm_source=github&utm_medium=oss&utm_campaign=v1_2_0) or CLI:

```bash
dig +short MX yourdomain.com
dig +short TXT yourdomain.com | grep "v=spf1"
dig +short TXT _dmarc.yourdomain.com
```

---

## 3. What Happens Later When You Build a Website?

Adding a website later **will not break your email** as long as you follow two rules:

1. **Leave your existing `MX`, `SPF`, `DKIM`, and `DMARC` records untouched.**
2. **Never put a `CNAME` record on the root apex (`@`) alongside `MX`.** DNS RFCs forbid `CNAME` + `MX` on the same hostname. Put your website's `A`/`AAAA` (or provider-supported ALIAS/CNAME flattening) on `@` and `CNAME` on `www`.

If you later add a contact form or newsletter platform on your website, **merge** its `include:` into your single existing `v=spf1` record (never create a second `v=spf1` TXT record, and stay within 10 DNS lookups). Use the [SPF & DMARC Record Generator](https://mailsuro.com/en/tools/spf-dmarc-generator/?utm_source=github&utm_medium=oss&utm_campaign=v1_2_0) to merge safely.

---

## 4. Common Beginner Questions

### Do I need a registered company or business license to open a custom domain email?
No. Most global custom-domain email hosts—including Fastmail, Google Workspace, and [Mailsuro](https://mailsuro.com/en/?utm_source=github&utm_medium=oss&utm_campaign=v1_2_0)—only verify that you control the domain's DNS records. Solo freelancers, indie developers, students, and small studios can create addresses like `hello@northpeak.co` without company paperwork.

### How much does a custom-domain email cost per year (domain + mailbox)?
Keep **domain registration** and **email hosting** separate in your budget:

1. **Domain name**: Typically **$10–$15/year** paid directly to your registrar (Cloudflare, Porkbun, Namecheap, etc.).
2. **Email hosting** (for 1–3 mailboxes with standard IMAP/SMTP support):
   - **Google Workspace Starter**: ~$84/user/yr (1 mailbox ≈ $84/yr; 3 mailboxes ≈ $252/yr)
   - **Fastmail Individual**: ~$60/user/yr (1 mailbox ≈ $60/yr; 3 mailboxes ≈ $180/yr)
   - **Zoho Mail Lite**: ~$12/user/yr (Zoho's $0 Forever Free tier disables IMAP/SMTP desktop clients)
   - **Mailsuro Starter**: **$19/year bundled for up to 3 mailboxes** ($3/month monthly; eligible new users can try 1 mailbox on 1 own domain free for 30 days, domain fees separate, no automatic charge at expiry).

Compare your exact mailbox count with the free [Custom Domain Email Cost Calculator](https://mailsuro.com/en/tools/email-cost-calculator/?utm_source=github&utm_medium=oss&utm_campaign=v1_2_0).

---

## Related Resources

- Full walkthrough: [How to Get a Company Email Address Without a Website](https://mailsuro.com/en/guides/company-email-address/?utm_source=github&utm_medium=oss&utm_campaign=v1_2_0) ([中文指南：没有网站怎么开通公司域名邮箱](https://mailsuro.com/zh/guides/company-email-address/?utm_source=github&utm_medium=oss&utm_campaign=v1_2_0))
- Copy-paste DNS templates by registrar: [Registrar DNS Templates](../templates/dns-records-by-registrar.md)
- Migration & launch verification: [Launch & Migration Checklist](../CHECKLIST.md)
