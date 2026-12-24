# Custom Domain Email Launch & Zero-Downtime Migration Checklist

Copy and paste either checklist directly into a GitHub Issue or project doc before launching a new custom domain mailbox or switching providers.

---

## A. New Domain Email Launch Checklist (EN)

- [ ] Confirm authoritative DNS host (Cloudflare, Namecheap, GoDaddy, Aliyun, DNSPod, etc.)
- [ ] Verify no conflicting root `@` `CNAME` record exists
- [ ] Add `MX` record(s) with exact priority (DNS-only / Default ISP line)
- [ ] Publish **one** single `v=spf1` TXT record (`<= 10` DNS lookups; merge any transactional senders)
- [ ] Publish `DKIM` TXT or CNAME record (grey cloud / DNS-only on Cloudflare)
- [ ] Publish starter `_dmarc` TXT record (`v=DMARC1; p=none; rua=mailto:dmarc@yourdomain`)
- [ ] Validate live DNS using a [free Email DNS Health Checker](https://mailsuro.com/en/tools/dns-check/)
- [ ] Send a round-trip test email to Gmail & Outlook and inspect raw headers (`spf=pass`, `dkim=pass`, `dmarc=pass`) in a [local Header Analyzer](https://mailsuro.com/en/tools/header-analyzer/)
- [ ] Set up desktop/mobile apps via IMAP (`993` SSL/TLS) and SMTP (`465` SSL/TLS or `587` STARTTLS)
- [ ] Follow a gradual 14-day manual warm-up before high-volume outreach

## B. Zero-Downtime Provider Migration Checklist (EN)

- [ ] **T-24h**: Lower old `MX` record TTL to `300` or `600` seconds
- [ ] **T-2h**: Pre-create every existing mailbox address on the new email host
- [ ] **T-1h**: Copy existing folders via IMAP (e.g. Thunderbird) using explicit server hostnames
- [ ] **Cutover**: Replace `MX` records, update/merge single `SPF`, publish new `DKIM` & `DMARC`
- [ ] **T+15m**: Confirm green DNS status and complete an external Gmail/Outlook round-trip test
- [ ] **T+48h**: Sweep any cached straggler emails from the old inbox, then safely retire the old subscription

---

## C. 新域名邮箱上线 & 零丢信迁移检查清单（中文）

### 新域名首次开通

- [ ] 确认域名当前真实生效的 DNS 托管商（Cloudflare / 阿里云 / 腾讯云 DNSPod / Namecheap / GoDaddy）
- [ ] 确认根域名（`@`）不存在与 MX 冲突的 CNAME 记录
- [ ] 添加 MX 记录（Cloudflare 选灰色“仅 DNS”，阿里云/DNSPod 线路选“默认”）
- [ ] 添加唯一一条 `v=spf1` SPF 记录（查询数 `<= 10`，与现有事务发信合并）
- [ ] 添加 DKIM 公钥记录（无多余双引号或换行，Cloudflare 必须灰色仅 DNS）
- [ ] 添加 `_dmarc` 起步记录（`v=DMARC1; p=none; rua=mailto:dmarc@你的域名`）
- [ ] 用[免费 DNS 健康检测工具](https://mailsuro.com/zh/tools/dns-check/)核验全部变绿
- [ ] 向自己的 Gmail/QQ/Outlook 发一封测试信，用[本地邮件头诊断器](https://mailsuro.com/zh/tools/header-analyzer/)确认 `SPF / DKIM / DMARC` 全部 PASS
- [ ] 在 Apple Mail / Outlook / 手机端完成 IMAP（993 SSL）+ SMTP（465 SSL 或 587 STARTTLS）收发测试
- [ ] 新域名按 14 天节奏自然预热后再放量发商务开发信

### 跨服务商零丢信迁移

- [ ] **切换前 12–24 小时**：把旧 MX 记录 TTL 调低到 300 或 600 秒
- [ ] **切换前 2 小时**：在新邮箱服务商提前建齐全部同名邮箱账号
- [ ] **切换前 1 小时**：用 Thunderbird 同时挂载新旧 IMAP（使用明确主机名），分批**复制**历史文件夹
- [ ] **正式切换**：替换 MX、更新合并唯一 SPF、发布新 DKIM 与 DMARC
- [ ] **切换后 15 分钟**：跑一遍 DNS 检测并完成外网双向收发测试
- [ ] **切换后 48 小时**：最后检查一次旧收件箱补拷零星过渡邮件，确认无误再停用旧服务
