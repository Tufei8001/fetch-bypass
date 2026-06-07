# Bypass Domain Lists & Strategy Reference

## Googlebot 白名单（SEO 全文豁免）

```
wsj.com|barrons.com|ft.com|economist.com|theaustralian.com.au
thetimes.co.uk|telegraph.co.uk|zeit.de|handelsblatt.com
leparisien.fr|nzz.ch|usatoday.com|quora.com|lefigaro.fr
lemonde.fr|spiegel.de|sueddeutsche.de|frankfurter-allgemeine.de
wires.com|brisbanetimes.com.au|smh.com.au|theage.com.au
```

## Bingbot 白名单

```
haaretz.com|nzherald.co.nz|stratfor.com|themarker.com
```

## 社交 Referer 豁免

```
law.com|ftm.nl|law360.com|sloanreview.mit.edu
```

## AMP 版本可用

```
wsj.com|bostonglobe.com|latimes.com|chicagotribune.com
seattletimes.com|theatlantic.com|wired.com|newyorker.com
washingtonpost.com|smh.com.au|theage.com.au|brisbanetimes.com.au
```

## 完整付费墙域名（300+）

```
nytimes.com|wsj.com|ft.com|economist.com|bloomberg.com
washingtonpost.com|newyorker.com|wired.com|theatlantic.com
medium.com|businessinsider.com|technologyreview.com|scmp.com
seattletimes.com|bostonglobe.com|latimes.com|chicagotribune.com
theglobeandmail.com|afr.com|thetimes.co.uk|telegraph.co.uk
spiegel.de|zeit.de|sueddeutsche.de|barrons.com|forbes.com
foreignaffairs.com|foreignpolicy.com|harvard.edu|newscientist.com
scientificamerican.com|theinformation.com|statista.com
handelsblatt.com|nzz.ch|leparisien.fr|lefigaro.fr|lemonde.fr
haaretz.com|nzherald.co.nz|theaustralian.com.au|smh.com.au
theage.com.au|quora.com|usatoday.com
```

## 绕过策略详解

### L1: Proxy Services
- `r.jina.ai` — 保留图片链接，软付费墙直接绕过
- `defuddle.md` — 输出带 YAML frontmatter 的干净 Markdown

### L2: Search Engine UA
Googlebot / Bingbot UA 伪装。站点为 SEO 对爬虫提供全文。配合 `X-Forwarded-For` 伪造成 Google IP。

### L3: Social Referral + Cookie Clear
许多付费墙通过 cookie 计量剩余免费文章数。清空了 cookie 再加社交 Referer（Google/Facebook/Twitter）伪装成社交引流流量。

### L4: AMP Pages
AMP 版本付费墙实现弱于主站。尝试 `/amp`，`?outputType=amp`，`.amp.html`，`?amp` 等模式。

### L5: archive.today
`https://archive.today/newest/{URL}` — 网页存档。返回请求时如果有 CAPTCHA，退出码 75 交由上游处理。

### L6: Google Cache
`https://webcache.googleusercontent.com/search?q=cache:{URL}`

### L7: agent-fetch (npx)
`npx agent-fetch {URL}` — Node 工具兜底，处理 JS 渲染页面。
