# Email Header Debugging Cheatsheet (SPF, DKIM, DMARC & Delivery Delays)

> [Back to Main Cheatsheet](../README.md) | [简体中文主目录](../README.zh-CN.md) | [550 Bounce Codes](../troubleshooting/bounce-codes-550-cheatsheet.md)

When a message lands in spam or arrives 20 minutes late, DNS lookups alone only show what you _published_—not what actually happened during SMTP transit. Raw email headers show the exact verdict recorded by the receiving mail gateway.

---

## 1. How to Copy Raw Email Headers

Copy everything **above the first blank line** (the header block) and strip sensitive customer names or subject lines before sharing.

| Email Client | Steps to View Raw Headers |
| :--- | :--- |
| **Gmail (Web)** | Open message -> `⋮` (More) -> **Show original** -> **Copy to clipboard** |
| **Outlook / Microsoft 365** | Open message -> `...` -> **View** -> **View message source** |
| **Apple Mail (macOS)** | Select message -> **View** -> **Message** -> **All Headers** (or **Raw Source**) |
| **QQ Mail / 163 / Enterprise Webmail** | Open message -> **More** -> **Show original message (显示邮件原文)** |

**Privacy note:** Never upload full client emails containing quotes, invoices, or PII to unknown third-party websites. You can inspect headers **100% locally in your browser** (zero server upload, discards message body at the first blank line) with the free [Browser-Local Email Header Analyzer](https://mailsuro.com/en/tools/header-analyzer/?utm_source=github).

---

## 2. Reading `Authentication-Results` in 10 Seconds

Look for the topmost `Authentication-Results:` header written by the **receiving** mail provider (e.g., `mx.google.com` or `outlook.com`):

```txt
Authentication-Results: mx.google.com;
       dkim=pass header.i=@yourdomain.com header.s=default header.b=AbCd1234;
       spf=pass (google.com: domain of hello@yourdomain.com designates 203.0.113.10 as permitted sender) smtp.mailfrom=hello@yourdomain.com;
       dmarc=pass (p=QUARANTINE sp=QUARANTINE dis=NONE) header.from=yourdomain.com
```

### Quick Verdict Decoder

| Field | Healthy Value | Common Failure Pattern | Root Cause & Fix |
| :--- | :--- | :--- | :--- |
| **SPF** | `spf=pass` | `spf=softfail` / `spf=fail` | Sending IP is missing from your `v=spf1` record |
| **SPF** | `spf=pass` | `spf=permerror` | Duplicate `v=spf1` TXT records or > 10 recursive DNS lookups ([RFC 7208](https://datatracker.ietf.org/doc/html/rfc7208)) |
| **DKIM** | `dkim=pass header.d=yourdomain.com` | `dkim=pass header.d=gmail.com` | Sent via Gmail SMTP relay instead of native domain SMTP — fails DMARC alignment |
| **DKIM** | `dkim=pass` | `dkim=fail (body hash did not verify)` | Mailing list or security gateway modified message body/footer in transit |
| **DMARC** | `dmarc=pass` | `dmarc=fail` even when `spf=pass` | **Alignment failure**: `Return-Path` domain and `DKIM d=` domain do not match the visible `Header From:` domain |

---

## 3. Tracing Delivery Delays Across `Received:` Hops

`Received:` headers are added from **bottom (origin) to top (final mailbox)**. Read them bottom-up:

1. Compare consecutive timestamps (convert to UTC first).
2. A **30+ second jump** on a single hop typically indicates greylisting, outbound queue congestion, or content scanning at that relay.
3. Negative hop delays (e.g., `-2s`) are normal **server clock skew** between two unrelated mail hosts.
4. Confirm each external hop includes `with ESMTPS` (TLS encrypted) rather than plain `with SMTP`.

---

## 4. Red Flags for Spoofing & Phishing

- **`Reply-To:` domain differs from `From:` domain** (e.g., `From: billing@vendor.com`, `Reply-To: vendor-billing@free-mail.example`).
- **`Return-Path:` does not align with `From:`** and DKIM is missing or signed by an unrelated domain.
- **Missing `Message-ID`** or malformed `Date:` headers from custom scripts.

---

## Free Zero-Login Diagnostic Tools

- [100% Browser-Local Email Header Analyzer](https://mailsuro.com/en/tools/header-analyzer/?utm_source=github) — Zero upload, automatic body discard, hop-by-hop latency & alignment checks.
- [Free Email DNS Health Checker](https://mailsuro.com/en/tools/dns-check/?utm_source=github) — Live MX, SPF, DKIM, and DMARC inspection.
- [SPF & DMARC Generator / Merger](https://mailsuro.com/en/tools/spf-dmarc-generator/?utm_source=github) — Safely merge providers under the 10-lookup ceiling.
- [How to Fix Custom Domain Email Landing in Spam](https://mailsuro.com/en/guides/fix-custom-domain-email-spam/?utm_source=github) — Complete step-by-step troubleshooting flow.
