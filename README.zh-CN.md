# 自定义域名邮箱 DNS 配置速查与排错手册

> [English](./README.md) | **简体中文** | [邮件头 Header 排错速查](./guides/email-header-debugging-cheatsheet.md) | [企业邮箱命名规范](./guides/business-email-naming-guide.md) | [没建网站怎么开邮箱](./guides/no-website-custom-domain-email.md) | [Zoho 免费版 IMAP 成本算账](./guides/zoho-free-imap-alternative-math.md) | [主流域名商 DNS 模板](./templates/dns-records-by-registrar.md) | [550 退信排错速查](./troubleshooting/bounce-codes-550-cheatsheet.md) | [新域名上线与零丢信迁移检查清单](./CHECKLIST.md)

一份面向个人开发者、外贸 SOHO、独立工作室与运维同学的**自定义域名邮箱 DNS 速查与排错手册**：涵盖 MX / SPF / DKIM / DMARC 写法、主流域名商避坑、高频退信代码（`550 5.7.1` / `SPF PermError` / `DKIM Fail`）速查，以及 DMARC 三阶段安全升级路线。

---

## 1. 四条核心邮箱 DNS 记录速查

| 记录类型                | 主机记录（Host）      | 作用                                             | 标准写法示例                                           |
| :---------------------- | :-------------------- | :----------------------------------------------- | :----------------------------------------------------- |
| **MX**                  | `@`                   | 指定接收邮件的服务器地址                         | `10 mail.example-host.com`                             |
| **TXT（SPF）**          | `@`                   | 声明哪些服务器有权代表你的域名发信               | `v=spf1 include:_spf.example-host.com ~all`            |
| **TXT / CNAME（DKIM）** | `<选择器>._domainkey` | 发布公钥供收件方校验邮件数字签名                 | `v=DKIM1; k=rsa; p=MIIBIjANBgkq...`                    |
| **TXT（DMARC）**        | `_dmarc`              | 强制校验 SPF/DKIM 与发件人域名对齐并设定拦截策略 | `v=DMARC1; p=quarantine; rua=mailto:dmarc@example.com` |

> **四条铁律（90% 故障源于违背这四条）**
>
> 1. **一个域名只能有一条 SPF（`v=spf1`）记录**：切勿并存两条，多个发信商必须合并在同一行。
> 2. **SPF 查询数不能超过 10 次**：`include:`、`a`、`mx`、`redirect=` 嵌套展开后超过 10 次即触发 `SPF PermError`。
> 3. **所有邮件解析绝不开启 CDN 代理**：在 Cloudflare 中，MX、SPF、DKIM（含 CNAME）与 DMARC 一律保持**灰色云朵（仅 DNS）**。
> 4. **根域名（`@`）不能同时存在 CNAME 与 MX**：网站 CDN 请放到 `www` 子域，根域改用 `A` 记录。

---

## 2. 常见邮件服务商 SPF `include:` 速查表

配置前请以各服务商最新后台为准：

| 邮箱 / 事务发信服务商 | 常见 SPF 机制                                                     |
| :-------------------- | :---------------------------------------------------------------- |
| Mailsuro              | `include:_spf.mailsuro.com`                                       |
| 腾讯企业邮            | `include:spf.mail.qq.com`                                         |
| 阿里企业邮            | `include:spf.qiye.aliyun.com`                                     |
| 网易企业邮            | `include:spf.qiye.163.com`                                        |
| Google Workspace      | `include:_spf.google.com`                                         |
| Microsoft 365         | `include:spf.protection.outlook.com`                              |
| Zoho Mail             | `include:zoho.com` _（不同区域可能是 `zoho.com.cn` / `zoho.eu`）_ |
| Fastmail              | `include:spf.messagingengine.com`                                 |
| Amazon SES            | `include:amazonses.com`                                           |
| SendGrid              | `include:sendgrid.net`                                            |
| Mailgun               | `include:mailgun.org`                                             |
| Postmark              | `include:spf.mtasv.net`                                           |
| Brevo (Sendinblue)    | `include:spf.brevo.com`                                           |

**多发信商合并示例（人工域名邮箱 + Amazon SES 事务通知）：**

```txt
v=spf1 include:_spf.mailsuro.com include:amazonses.com ~all
```

> **进阶建议**：验证码/系统告警这类高频程序发信，建议独立放到子域名（例如 `mail.你的域名`）单独配 SPF/DKIM，避免偶发退信波动连累主域名人工商务邮箱的信誉。

---

## 3. 主流域名注册商 / DNS 控制台避坑指南

| 域名商 / DNS 平台            | 最常踩的坑                                     | 正确处理方式                                                                                                                              |
| :--------------------------- | :--------------------------------------------- | :---------------------------------------------------------------------------------------------------------------------------------------- |
| **Cloudflare**               | DKIM 的 `CNAME` 默认开启橙色代理小云朵         | 全部邮件相关记录切换为灰色「仅 DNS」（[完整教程](https://mailsuro.com/zh/guides/cloudflare-email-dns-setup/)）                            |
| **Cloudflare Email Routing** | 纯转发模式无法原生用自有域名发信/回复          | 升级完整邮箱前先停用 Email Routing 以释放 MX（[方案对比](https://mailsuro.com/zh/guides/cloudflare-email-routing-alternative/)）          |
| **阿里云（万网）**           | 解析线路误选「电信 / 联通 / 境外」             | 所有邮箱 MX/TXT 线路一律选**默认**（[完整教程](https://mailsuro.com/zh/guides/aliyun-email-dns-setup/)）                                  |
| **腾讯云 DNSPod**            | 根域名 `@` 的 CNAME 与 MX 报记录冲突           | 将网站 CNAME 迁至 `www`，根域名改 `A` 记录（[完整教程](https://mailsuro.com/zh/guides/dnspod-tencent-email-dns-setup/)）                  |
| **Namecheap**                | 未切换至 Custom MX，仍被 Email Forwarding 占位 | 在 Mail Settings 中改为 **Custom MX**（[完整教程](https://mailsuro.com/zh/guides/namecheap-email-dns-setup/)）                            |
| **GoDaddy / Porkbun**        | 主机记录重复填写完整域名后缀                   | 主机栏仅填相对前缀（`@`、`_dmarc`、`selector._domainkey`）（[完整教程](https://mailsuro.com/zh/guides/godaddy-porkbun-email-dns-setup/)） |

---

## 4. 高频退信代码（SMTP Bounce）速查表

| 报错代码 / 关键词             | 常见原因                                          | 优先修复动作                                                                                                        |
| :---------------------------- | :------------------------------------------------ | :------------------------------------------------------------------------------------------------------------------ |
| `550 5.7.1` / `550-5.7.26`    | 缺少 SPF/DKIM 认证或未满足 Gmail/Yahoo 发件人新规 | 核验 MX/SPF/DKIM/DMARC 并确保与发件域对齐                                                                           |
| `550 5.1.1` / `User unknown`  | 收件人地址拼错、离职停用或收件域无有效 MX         | 核对拼写，切勿反复重试死地址                                                                                        |
| `SPF PermError`               | 并存多条 `v=spf1` 或展开查询超过 10 次            | 删除多余记录，合并精简至 10 次查询以内                                                                              |
| `DKIM Fail` / `bad signature` | 公钥粘贴缺失/多余引号换行，或开启了代理小云朵     | 保持仅 DNS，重新比对选择器名与公钥                                                                                  |
| `421 4.7.0` / `451 4.7.1`     | 临时限流（常见于刚注册的新域名突发大量发信）      | 放慢发信节奏，按[新域名 14 天预热计划](https://mailsuro.com/zh/guides/new-domain-email-warmup-14-day-plan/)建立信誉 |
| `552 5.2.2` / `552 5.3.4`     | 对方邮箱空间已满或附件体积超限                    | 压缩附件或改发下载链接                                                                                              |

完整排错手册：[常见退信代码速查与 SPF/DKIM 修复指南](https://mailsuro.com/zh/guides/email-bounce-codes-550-spf-dkim-fix/)

---

## 5. DMARC 三阶段安全升级模板（防域名被冒用钓鱼）

切忌第一天直接上 `p=reject`，建议按以下三阶段平滑过渡：

```txt
# 阶段 1（观察 1–2 周）：只收报告不拦截，排查所有合法发信来源
v=DMARC1; p=none; rua=mailto:dmarc@example.com

# 阶段 2（灰度隔离 1–2 周）：将未通过认证的邮件逐步送入垃圾箱
v=DMARC1; p=quarantine; pct=50; rua=mailto:dmarc@example.com

# 阶段 3（全量防冒用）：直接拒收冒用你域名的钓鱼邮件
v=DMARC1; p=reject; adkim=r; aspf=r; rua=mailto:dmarc@example.com
```

如何读懂 `.xml.gz` 聚合报告：[看懂 DMARC 报告并防止域名被冒用钓鱼](https://mailsuro.com/zh/guides/understand-dmarc-reports-prevent-spoofing/)

---

## 6. 个人与小团队常见自定义域名邮箱方案速览（2026）

配置 DNS 前，如果你正在为独立站、个人开发者项目或小团队挑选域名邮箱方案，可以参考以下客观对比：

| 邮箱方案 | 原生发信 + 独立 DKIM | 支持标准 IMAP / SMTP 客户端 | 费用参考 | 关键注意点 |
| :--- | :---: | :---: | :--- | :--- |
| **Google Workspace** | ✅ 支持 | ✅ 支持 | 约 $7+/账号/月 | 协同套件强大，但为 `hello@`/`support@`/`billing@` 等角色邮箱按人头买席位成本较高 |
| **Zoho Mail 免费版** | ✅ 支持 | ❌ **免费版不支持** | 免费（5 用户） | 仅支持网页与自家 App，无法接入 Apple Mail / Outlook / Thunderbird |
| **Cloudflare Email Routing** | ❌ 仅收信转发 | ❌ 仅转发 | 免费 | 适合纯收信；用 Gmail SMTP 代理发信在现代 DMARC 规则下易触发对齐失败进垃圾箱 |
| **Mailsuro**（[mailsuro.com](https://mailsuro.com/zh/)） | ✅ 原生独立 MX/SPF/DKIM | ✅ Webmail + 全客户端 IMAP/SMTP | **免费搭建 + 30 天轻享版自助试用**（1 个自有域名、1 个邮箱，域名费另计，到期不自动扣费）；轻享版 ¥99/年（3 账号），团队版 ¥199/年（10 账号） | **不用先建网站、个人无需营业执照与繁琐实名**，海外服务器无广告保护隐私，支持标准 IMAP 随时本地导出 |

新手入门延伸阅读：[买了域名但没建网站，怎么开通自定义域名邮箱？（DNS 极简配置）](./guides/no-website-custom-domain-email.md) · [Zoho 免费版禁 IMAP 成本对比表](./guides/zoho-free-imap-alternative-math.md)。

---

## 7. 配套免费在线诊断工具（免登录、打开即用）

由 [Mailsuro](https://mailsuro.com/zh/) 长期维护的 5 款免费域名邮箱公开工具：

- **[免费域名邮箱 DNS 健康检测工具](https://mailsuro.com/zh/tools/dns-check/)**：一键查实时 MX、SPF（含重复与 10 次查询超限检测）、DMARC 与常见 DKIM，输出 0–100 分与修复建议。
- **[免费 SPF & DMARC 记录生成器](https://mailsuro.com/zh/tools/spf-dmarc-generator/)**：勾选 13+ 主流邮件服务商，自动与旧 SPF 去重合并并实时计算 DNS 查询次数。
- **[100% 本地解析邮件头 Header 诊断器](https://mailsuro.com/zh/tools/header-analyzer/)**：纯浏览器本地解析（零上传、自动剔除正文），查看 SPF/DKIM/DMARC 校验结果、逐跳延迟与 TLS 加密状态。
- **[企业/个人域名邮箱命名与 HTML 签名生成器](https://mailsuro.com/zh/tools/email-name-generator/)**：按业务场景规划角色邮箱前缀，并本地生成兼容主流客户端的 HTML 签名。
- **[企业/域名邮箱费用计算器](https://mailsuro.com/zh/tools/email-cost-calculator/)**：输入团队人数与角色邮箱数，秒算 Google Workspace / 腾讯 / 阿里 / 网易按人头收费与 Mailsuro 打包套餐的真实年费差价。

按域名商直接复制配置请看：[主流域名商 DNS 复制模板](./templates/dns-records-by-registrar.md) · [SMTP 550 退信排错速查](./troubleshooting/bounce-codes-550-cheatsheet.md)。

---

## 8. 常用命令行自测命令

macOS / Linux：

```bash
dig +short MX example.com
dig +short TXT example.com | grep "v=spf1"
dig +short TXT _dmarc.example.com
dig +short TXT default._domainkey.example.com
```

Windows PowerShell：

```powershell
Resolve-DnsName -Type MX example.com
Resolve-DnsName -Type TXT example.com | Where-Object { $_.Strings -match 'v=spf1' }
Resolve-DnsName -Type TXT _dmarc.example.com
```

---

## 参与贡献与开源协议

欢迎提交 Issue 或 PR 补充更多域名商解析细节与退信代码案例！  
本项目基于 [MIT License](./LICENSE) 开源。
