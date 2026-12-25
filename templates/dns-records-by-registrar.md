# Copy-Paste Email DNS Templates by Registrar

> Back to [README (EN)](../README.md) | [简体中文](../README.zh-CN.md) | [Bounce Codes Cheatsheet](../troubleshooting/bounce-codes-550-cheatsheet.md)

Replace `example.com` and the placeholder provider values with the exact MX, SPF, DKIM, and DMARC values shown in your email host's dashboard.

---

## Universal Pre-Flight Rules

Before pasting into any DNS panel:

1. **One SPF record per host**: Never create a second `v=spf1` TXT record on `@`. Merge additional `include:` mechanisms into the existing line.
2. **Stay under 10 DNS lookups**: Check your merged SPF with a [live SPF lookup counter](https://mailsuro.com/en/tools/spf-dmarc-generator/) before publishing.
3. **Zero CDN proxying on mail records**: MX, SPF, DKIM (`TXT` or `CNAME`), and DMARC must resolve directly to DNS, never behind an HTTP proxy.
4. **No root `@` CNAME + MX conflict**: Keep your CDN `CNAME` on `www`, and point `@` with an `A` record (or ALIAS/ANAME if your DNS provider natively flattens apex records without blocking MX).

---

## 1. Cloudflare DNS

**Typical trap**: Cloudflare defaults newly created `CNAME` records to **Proxied (orange cloud)**. If your mail host uses `CNAME`-based DKIM, leaving the orange cloud on breaks DKIM verification completely. Also disable **Cloudflare Email Routing** first if you are moving to a full mailbox host.

| Type  | Name                     | Content / Target                                         | Priority | Proxy Status         | TTL  |
| :---- | :----------------------- | :------------------------------------------------------- | :------- | :------------------- | :--- |
| `MX`  | `@`                      | `mail.your-provider.com`                                 | `10`     | DNS only (grey)      | Auto |
| `TXT` | `@`                      | `v=spf1 include:_spf.your-provider.com ~all`             | —        | DNS only             | Auto |
| `TXT` | `default._domainkey`     | `v=DKIM1; k=rsa; p=MIIBIjANBgkq...`                      | —        | DNS only             | Auto |
| `TXT` | `_dmarc`                 | `v=DMARC1; p=none; rua=mailto:dmarc@example.com`         | —        | DNS only             | Auto |

- Do **not** wrap TXT values in extra literal quotes if Cloudflare already adds them automatically—check with `dig +short TXT example.com`.
- Full walkthrough: [Cloudflare Custom Domain Email DNS Setup](https://mailsuro.com/en/guides/cloudflare-email-dns-setup/)

---

## 2. Namecheap

**Typical trap**: Under **Domain List → Manage → Advanced DNS**, scroll down to **Mail Settings** and change it from `Namecheap BasicDNS / Email Forwarding` to **`Custom MX`**. Otherwise Namecheap hides MX fields or keeps forwarding active.

| Type         | Host                 | Value                                             | Priority | TTL       |
| :----------- | :------------------- | :------------------------------------------------ | :------- | :-------- |
| `MX Record`  | `@`                  | `mail.your-provider.com`                          | `10`     | Automatic |
| `TXT Record` | `@`                  | `v=spf1 include:_spf.your-provider.com ~all`      | —        | Automatic |
| `TXT Record` | `default._domainkey` | `v=DKIM1; k=rsa; p=MIIBIjANBgkq...`               | —        | Automatic |
| `TXT Record` | `_dmarc`             | `v=DMARC1; p=none; rua=mailto:dmarc@example.com`  | —        | Automatic |

- Never append `.example.com` to `Host` in Namecheap; it appends your apex domain automatically.
- Full walkthrough: [Namecheap Email DNS Setup Guide](https://mailsuro.com/en/guides/namecheap-email-dns-setup/)

---

## 3. GoDaddy & Porkbun

**Typical trap**: Pasting `_dmarc.example.com` into the Name/Host box creates `_dmarc.example.com.example.com` and causes DMARC/DKIM lookups to return `NXDOMAIN`.

| Type  | Name / Host (GoDaddy) | Host (Porkbun)       | Value / Answer                                   | Priority | TTL   |
| :---- | :-------------------- | :------------------- | :----------------------------------------------- | :------- | :---- |
| `MX`  | `@`                   | _(leave blank)_      | `mail.your-provider.com`                         | `10`     | 600s  |
| `TXT` | `@`                   | _(leave blank)_      | `v=spf1 include:_spf.your-provider.com ~all`     | —        | 600s  |
| `TXT` | `default._domainkey`  | `default._domainkey` | `v=DKIM1; k=rsa; p=MIIBIjANBgkq...`              | —        | 600s  |
| `TXT` | `_dmarc`              | `_dmarc`             | `v=DMARC1; p=none; rua=mailto:dmarc@example.com` | —        | 600s  |

- On Porkbun, leave the subdomain box blank for root `@` records. On GoDaddy, enter `@`.
- For 2048-bit DKIM keys longer than 255 characters, GoDaddy splits strings automatically in most panels; verify with `dig +short TXT default._domainkey.example.com` to make sure no spaces broke the base64 key.
- Full walkthrough: [GoDaddy & Porkbun Email DNS Setup](https://mailsuro.com/en/guides/godaddy-porkbun-email-dns-setup/)

---

## 4. Alibaba Cloud DNS (Aliyun / 万网)

**Typical trap**: Selecting a regional/ISP resolution line (`境外`, `电信`, `联通`) makes overseas receivers like Gmail or Outlook fail to see your MX/SPF/DKIM records.

| Record Type | Host (主机记录)      | ISP Line (解析线路) | Value (记录值)                                    | MX Priority | TTL   |
| :---------- | :------------------- | :------------------ | :------------------------------------------------ | :---------- | :---- |
| `MX`        | `@`                  | **默认 (Default)**  | `mail.your-provider.com`                          | `10`        | 10min |
| `TXT`       | `@`                  | **默认 (Default)**  | `v=spf1 include:_spf.your-provider.com ~all`      | —           | 10min |
| `TXT`       | `default._domainkey` | **默认 (Default)**  | `v=DKIM1; k=rsa; p=MIIBIjANBgkq...`               | —           | 10min |
| `TXT`       | `_dmarc`             | **默认 (Default)**  | `v=DMARC1; p=none; rua=mailto:dmarc@example.com`  | —           | 10min |

- Full walkthrough: [Alibaba Cloud (Aliyun) Email DNS Setup](https://mailsuro.com/en/guides/aliyun-email-dns-setup/) / [中文教程](https://mailsuro.com/zh/guides/aliyun-email-dns-setup/)

---

## 5. Tencent Cloud DNS (DNSPod)

**Typical trap**: Trying to keep a root `@` `CNAME` for a website CDN alongside a root `@` `MX` record. DNSPod rejects or breaks MX delivery when `@` has a `CNAME`.

| Record Type | Host (主机记录)      | Line (线路类型)    | Value (记录值)                                    | MX Priority | TTL  |
| :---------- | :------------------- | :----------------- | :------------------------------------------------ | :---------- | :--- |
| `MX`        | `@`                  | **默认 (Default)** | `mail.your-provider.com.`                         | `10`        | 600s |
| `TXT`       | `@`                  | **默认 (Default)** | `v=spf1 include:_spf.your-provider.com ~all`      | —           | 600s |
| `TXT`       | `default._domainkey` | **默认 (Default)** | `v=DKIM1; k=rsa; p=MIIBIjANBgkq...`               | —           | 600s |
| `TXT`       | `_dmarc`             | **默认 (Default)** | `v=DMARC1; p=none; rua=mailto:dmarc@example.com`  | —           | 600s |

- Move website CDN `CNAME` to `www`, use an `A` record (or 301 redirect) on `@`, and keep every mail record on **默认 (Default)**.
- Full walkthrough: [Tencent Cloud DNSPod Email DNS Setup](https://mailsuro.com/en/guides/dnspod-tencent-email-dns-setup/) / [中文教程](https://mailsuro.com/zh/guides/dnspod-tencent-email-dns-setup/)

---

## Verify Live Propagation in 10 Seconds

After saving, run either CLI commands or a free browser check:

```bash
dig +short MX example.com
dig +short TXT example.com | grep "v=spf1"
dig +short TXT default._domainkey.example.com
dig +short TXT _dmarc.example.com
```

Or check live MX, SPF (duplicate + 10-lookup check), DKIM, and DMARC in one click (no login):  
**[Free Email DNS Health Checker](https://mailsuro.com/en/tools/dns-check/)**
