# 把主页放到公网 + 让别人能搜到你

分两件事：**先上线**（有网址），**再被收录**（能搜到）。很多人只做了第一步就以为完事，其实搜索引擎需要主动告知。

---

## 一、选托管方式

| 方案 | 费用 | 网址样子 | 适合 |
|---|---|---|---|
| **GitHub Pages** | 免费 | `https://用户名.github.io` | 最省事，学术圈最常见 |
| **Vercel / Netlify / Cloudflare Pages** | 免费 | `https://项目名.vercel.app` | 国内访问比 GitHub 稳，绑域名方便 |
| **腾讯云 COS / 阿里云 OSS 静态托管** | 几元/月 | 自己的域名 | 面向国内访问，**域名需备案** |

> 你人在比利时、目标读者是国际同行，**GitHub Pages 或 Vercel 就够**，不需要备案。

---

## 二、GitHub Pages 上线步骤（约 5 分钟）

1. 注册/登录 GitHub，右上角 **New repository**
2. 仓库名填 **`你的用户名.github.io`**（例如 `yuwenshen.github.io`，必须完全一致）
3. 可见性选 **Public** → Create
4. 点 **uploading an existing file**，把 `index.html`、`robots.txt`、`sitemap.xml`、`preview-top.png` 一起传上去 → Commit
5. 进 **Settings → Pages**：Source 选 `Deploy from a branch`，Branch 选 `main` / `/ (root)` → Save
6. 等 1–2 分钟，访问 `https://你的用户名.github.io`

**或者用命令行：**

```bash
cd personal-site
git init
git add index.html robots.txt sitemap.xml preview-top.png
git commit -m "personal site"
git branch -M main
git remote add origin https://github.com/你的用户名/你的用户名.github.io.git
git push -u origin main
```

### 换成自己的域名（推荐，显得更正式）

1. 在 Namecheap / Cloudflare / 阿里云买域名（`.com` 约 ¥70/年）
2. 仓库 **Settings → Pages → Custom domain** 填 `yuwenshen.com` → Save
3. 到域名商 DNS 添加记录：
   - `CNAME` 记录：主机 `www` → 值 `你的用户名.github.io`
   - `A` 记录（根域名）：`185.199.108.153`、`185.199.109.153`、`185.199.110.153`、`185.199.111.153`
4. 回到 Pages 勾选 **Enforce HTTPS**（证书自动签发，等几分钟）

---

## 三、让搜索引擎收录（关键一步）

### 域名替换（已完成 ✅）

本项目已把占位符替换为真实地址 `https://awenbigprawn.github.io`：

- `index.html`：canonical、og:url、og:image、twitter:image、JSON-LD 里的 url / image
- `robots.txt`：Sitemap 那一行
- `sitemap.xml`：`<loc>`

> 日后如果换域名，需要同步改回这几处。

### Google（最重要）

1. 打开 [Google Search Console](https://search.google.com/search-console) → 添加资源 → 选 **网址前缀**，填你的网址
2. 验证所有权：GitHub Pages 用 **HTML 标记**最方便——把 GSC 给的 `<meta name="google-site-verification" ...>` 粘到 `index.html` 的 `<head>` 里再推一次
3. 左侧 **索引 → 网址检查**，输入首页地址 → **请求编入索引**
4. 左侧 **Sitemap** → 提交 `sitemap.xml`

> 通常 **3 天到 3 周**会出现在搜索结果里。搜 `site:你的域名` 可以确认是否已被收录。

### Bing（顺带，覆盖 ChatGPT/Copilot 的搜索结果）

[Bing Webmaster Tools](https://www.bing.com/webmasters) 支持从 Google Search Console **一键导入**，导入后 Sitemap 也会带过来。

### 百度（只在有备案域名时值得做）

[百度搜索资源平台](https://ziyuan.baidu.com) 提交网址，未备案域名收录率很低。

---

## 四、加快被搜到的实用手段

新站点没有外链，搜索引擎不会主动发现你。**外链是排名的核心**，所以：

1. **Google Scholar 个人主页**：建 profile，把主页地址填进 "Homepage" 字段（学术搜索里权重很高）
2. **ORCID**：注册后填 website，很多人查学者先看 ORCID
3. **ResearchGate / LinkedIn / GitHub profile**：都把网站地址加进去；GitHub 建一个 `用户名/用户名` 仓库写 profile README 并放链接
4. **论文里用**：以后投稿的 PDF 作者简介里写主页地址，等于永久外链
5. 页面标题已经带 `Yuwen Shen`（英文名）+ RT-Linux，别人搜 `Yuwen Shen KU Leuven` 或 `Yuwen Shen RT-Linux` 才有命中机会；如果希望中文名也能搜到，正文里已包含「沈郁文」，无需额外处理

---

## 五、上线后自检清单

- [ ] 手机打开是否正常（导航折叠、机械臂动画不溢出）
- [ ] 中英切换是否正常，刷新后是否记住语言
- [ ] 所有链接（ResearchGate / IEEE / 邮箱）可点且无 404
- [ ] `https://你的域名/robots.txt` 和 `/sitemap.xml` 能直接访问
- [ ] 用 [Rich Results Test](https://search.google.com/test/rich-results) 检查 JSON-LD 是否被识别为 Person
- [ ] 社交分享预览：把链接发到微信/Twitter，看缩略图是否正常（og:image）

---

## 六、常见问题

**GitHub Pages 打开很慢/打不开？**
国内访问 GitHub Pages 不稳定是常态。换 Vercel 或 Cloudflare Pages（免费、绑域名同样简单），或者国内云 + 备案域名。

**改了内容但网页没变？**
浏览器缓存，强制刷新（Ctrl+Shift+R）；GitHub Pages 有 1–2 分钟延迟，看 Actions 里部署是否变绿。

**需要博客功能怎么办？**
现在这版是纯静态单页。要写文章的话，后续可以换 Hugo/Astro，Markdown 写作、自动生成列表页，仍然托管在同一处。
