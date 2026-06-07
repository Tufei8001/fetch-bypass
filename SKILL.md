---
name: fetch-bypass
description: Bypass paywalls and extract clean markdown content from 300+ news sites using a 6-layer cascade strategy (r.jina.ai → Googlebot → Bingbot → AMP → archive.today → agent-fetch). Use when standard crawlers return blocked/paywalled content, or when you need full article text from NYT, WSJ, FT, Economist, Bloomberg, Medium, and 300+ other paywalled domains.
---

# fetch-bypass

6 层级联付费墙绕过 + 内容提取工具。输入 URL，输出干净 Markdown。

## Quick Start

```bash
# 单条 URL
bash scripts/fetch-url.sh "https://www.nytimes.com/article/..."
# 输出: 文章标题 + 正文 Markdown

# 通过代理
bash scripts/fetch-url.sh "https://www.wsj.com/article/..." "socks5://127.0.0.1:1080"
```

## Bypass Cascade（自动执行）

| 层级 | 策略 | 适用场景 |
|------|------|---------|
| L1 | r.jina.ai / defuddle.md | 通用代理服务，覆盖最广 |
| L2a | Googlebot UA + X-Forwarded-For | ~50 个站点全文白名单 |
| L2b | Bingbot UA | 对 Bing 友好的站点 |
| L3a | Cookie 清空 + Referer 伪装 | 计量付费墙（Medium 等） |
| L3b | AMP 页面 | AMP 版付费墙实现弱 |
| L4 | EU IP + Googlebot | 欧盟 IP 内容豁免 |
| L5 | archive.today | 网页存档兜底 |
| L6 | Google Cache | 缓存内容 |
| L7 | agent-fetch (npx) | 本地工具兜底 |

每层级失败自动降级到下一层。内容质量校验（>8 行且 >500 字符且无 paywall 关键字）才认为成功。

## Supported Domains（部分）

### Googlebot 白名单
WSJ, Barrons, FT, Economist, The Australian, Times UK, Telegraph, Zeit, Handelsblatt, Le Parisien, NZZ, USA Today, Quora, Le Figaro, Le Monde, Spiegel, Süddeutsche, FAZ

### 通用付费墙（全 6 层）
NYT, Bloomberg, Washington Post, New Yorker, Wired, Atlantic, Medium, Business Insider, MIT Tech Review, SCMP, Boston Globe, LA Times, Chicago Tribune, Forbes, Foreign Affairs, Statista, The Information, Scientific American

### 完整 300+ 域名列表
见 `references/bypass.md`

## Output Format

成功返回 Markdown：
```markdown
# Title
Source: https://...
[clean article body]
```

失败退出码：
- `0` — 成功，stdout 为内容
- `75` — archive.today 触发 CAPTCHA，需人工打开 URL
- `1` — 全部方法失败

## 从脚本中调用

```bash
# 嵌入 pipeline
CONTENT=$(bash scripts/fetch-url.sh "https://...")
if [ $? -eq 0 ]; then
  echo "$CONTENT" | your-processor
elif [ $? -eq 75 ]; then
  echo "NEED_HUMAN_CAPTCHA"
fi
```

## 集成到搜索链

作为 `searxng / firecrawl` 之后的付费墙兜底层：

```
searxng → firecrawl → fetch-url.sh（付费 URL 专用）
```

## 依赖

- `bash` + `curl` — 仅此而已。所有 UA 伪装和内容提取均在脚本内完成。
- 可选: `npx`（L7 agent-fetch 兜底）, 代理环境变量（可选）
