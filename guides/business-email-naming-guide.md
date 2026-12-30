# Professional Business Email Naming & Role Address Guide

> [Back to Main Cheatsheet](../README.md) | [简体中文主目录](../README.zh-CN.md) | [Email Without a Website](./no-website-custom-domain-email.md)

Clean email naming makes your domain easier to spell aloud on client calls, avoids hard-to-undo inbox sprawl, and keeps transactional notifications from hurting your founder replies.

---

## 1. Personal Mailbox Naming Conventions

| Team Size / Stage | Recommended Pattern | Example | Notes |
| :--- | :--- | :--- | :--- |
| **Solo founder / freelancer** | `firstname@` | `alex@northpeak.co` | Short, memorable, effortless to type |
| **Growing team (5–50 people)** | `first.last@` | `alex.morgan@northpeak.co` | Prevents name collisions while staying readable |
| **Cross-border / B2B export** | `englishname@` or `englishname.surname@` | `lin.chen@qingmu.co` | Clear pronunciation for international buyers |
| **Avoid in business mail** | Random digits, underscores, titles | `sales8866@`, `ceo_boss@` | Looks disposable and gets mistyped frequently |

---

## 2. Recommended Role-Based Addresses by Business Type

Separate **role mailboxes** from personal names so customer inquiries, invoices, and support tickets survive team changes:

| Business Type | Essential Starter Set (1–3 addresses) | Expansion Set (4–10 addresses) |
| :--- | :--- | :--- |
| **Solo Founder / Freelancer** | `name@`, `hello@` | `billing@`, `press@` |
| **Indie SaaS / Dev Tool** | `founder@`, `support@`, `hello@` | `security@`, `billing@`, `dmarc@` |
| **Design / Dev Studio** | `name@`, `hello@`, `projects@` | `billing@`, `jobs@`, `partners@` |
| **B2B / Cross-Border Export** | `sales@`, `name@`, `export@` | `orders@`, `shipping@`, `accounts@` |

### Subdomain Isolation Rule for Automated Mail

Keep automated app notifications (`no-reply@mail.yourdomain.com`, OTP codes, webhook alerts) on a **dedicated subdomain** with its own SPF/DKIM records. Never mix high-volume automated sends with your root domain's 1-to-1 client inbox.

---

## 3. Lightweight HTML Email Signature Best Practices

- Keep layout to a clean 1–2 column HTML table with inline styles (renders consistently in Gmail, Outlook, and Apple Mail).
- Avoid giant external banner images or multiple tracking pixels—Outlook blocks remote images by default and spam filters penalize image-heavy messages.
- Include only essential contact fields: **Name**, **Role & Company**, **Website**, and optional **Direct Phone / WhatsApp**.

---

## Free Browser-Local Generators & Planners

- [Professional Email Name & HTML Signature Generator](https://mailsuro.com/en/tools/email-name-generator/?utm_source=github) — Generate personal/role formats and copy a clean rich-text or HTML signature locally in your browser (no signup).
- [Custom Domain Email Cost Calculator](https://mailsuro.com/en/tools/email-cost-calculator/?utm_source=github) — See how adding role addresses (`hello@`, `sales@`, `billing@`) changes 1-year and 3-year bills on per-seat vs. bundled plans.
- [Complete Company Email Address Naming Guide](https://mailsuro.com/en/guides/company-email-address/?utm_source=github)
