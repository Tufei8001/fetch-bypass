# fetch-bypass 🧱

> 6 层级联付费墙绕过 + 内容提取 · 纯 Bash 无依赖

`fetch-bypass` 是一个 **OpenClaw Skill**，也是一个独立的 CLI 工具。输入一条付费文章 URL，自动执行 6 层级联绕过策略，返回干净的 Markdown 正文。

支持 NYT、WSJ、Bloomberg、FT、Economist、Medium、The Information 等 **300+ 付费网站**。

## 快速开始

```bash
git clone https://github.com/yourname/fetch-bypass
cd fetch-bypass

# 抓一篇付费文章
bash scripts/fetch-url.sh "https://www.nytimes.com/2026/06/.../"
```

不需要 Python，不需要 API Key，不需要配置文件。只要 bash 4+ 和 curl。

## 绕过策略

| 层级 | 策略 | 说明 |
|------|------|------|
| L1 | `r.jina.ai` / `defuddle.md` | 代理服务，覆盖最广 |
| L2 | Googlebot / Bingbot UA + X-Forwarded-For | 爬虫白名单，~50 站全文 |
| L3 | Cookie 清空 + Social Referer | 欺骗计量式付费墙 |
| L4 | AMP 页面 | AMP 版付费墙实现弱 |
| L5 | `archive.today` | 网页存档兜底 |
| L6 | `agent-fetch` (npx) | 本地工具兜底 |

每层校验内容质量（>8 行正文、>500 字符、无 paywall 关键词），失败自动降级到下一层。

## 用法

```bash
# 基础
bash scripts/fetch-url.sh "https://www.wsj.com/article/..."

# 通过代理（支持 socks5/https）
bash scripts/fetch-url.sh "https://..." "socks5://127.0.0.1:1080"

# 嵌入 pipeline
content=$(bash scripts/fetch-url.sh "https://medium.com/...")
echo "$content" | wc -c
```

### 退出码

| 码 | 含义 |
|----|------|
| 0 | 成功，stdout = Markdown 正文 |
| 75 | archive.today 触发 CAPTCHA，需人工验证 |
| 1 | 全部 6 层 + 兜底方法均失败 |

## 项目结构

```
fetch-bypass/
├── SKILL.md                  # OpenClaw Skill 入口
├── README.md                 # 本文件
├── LICENSE                   # MIT
├── scripts/
│   └── fetch-url.sh          # 绕过引擎（Bash）
└── references/
    └── bypass.md             # 域名列表 & 策略详情
```

## 为什么只依赖 Bash + curl？

- **零安装成本**：macOS / Linux 自带，CI/CD 直接用
- **可嵌入任何 pipeline**：`bash fetch-url.sh "url"` 即可
- **完全控制**：没有黑盒依赖，每个 bypass 策略都能独立调试

## OpenClaw 集成

本项目同时也是标准的 **OpenClaw Skill**。通过 ClawHub 安装：

```bash
clawhub install fetch-bypass
```

或在 `claude.json` / `openclaw.json` 中手动配置后，Agent 会自动调用。

## 为项目添加新站点

编辑 `scripts/fetch-url.sh` 中对应的域名列表变量：

- `GOOGLEBOT_DOMAINS` — 确认 Googlebot 能获取全文的站点
- `PAYWALL_DOMAINS` — 需要通用绕过策略的付费网站
- `AMP_DOMAINS` — 有 AMP 版本的站点

提交 PR 即可。

## 原理

付费墙的本质是 **内容分级交付**：

```
搜索引擎爬虫 → 全文（为了 SEO 排名）
社交引流 → 全文或摘要（为了流量）
直接访问 → 付费墙（为了收入）
```

`fetch-bypass` 的每一层都利用了这种分级中的 **授权过度** 现象。当 Googlebot 被赋予全文权限时，这不是 Bug，是 SEO tradeoff。

## License

MIT
