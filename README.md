# 个人主页 · Yuwen Shen

单文件静态站点（`index.html`），无依赖、无需构建。双击即可在浏览器打开。

## 发布上线（任选其一）

**GitHub Pages（免费、最常用）**
1. 在 GitHub 新建仓库，例如 `yuwen-shen.github.io`
2. 把 `index.html` 上传到仓库根目录
3. Settings → Pages → Source 选 `main` 分支 / root → 保存
4. 一两分钟后访问 `https://<你的用户名>.github.io`

**想要独立域名**：买一个域名（如 `yuwenshen.com`），在仓库 Settings → Pages → Custom domain 填写，并按提示在域名商处添加 CNAME 记录。

**Vercel / Netlify / Cloudflare Pages**：注册后直接把仓库连过去，无需任何配置，自动部署 + 免费 HTTPS，速度比 GitHub Pages 在国内更好一些。

**国内访问更稳**：腾讯云 COS / 阿里云 OSS 开启「静态网站托管」，上传 `index.html` 即可，需备案域名。

## 需要改内容时

- 所有文案都在 `index.html` 里，中英双语分别写在 `data-en` / `data-zh` 属性中
- 想换配色：改文件开头 `:root` 里的 `--cyan`（主色）、`--violet`（辅色）、`--bg`（背景）
- 想换头像：把 `<div class="avatar"><span>YS</span></div>` 那段替换成 `<img src="photo.jpg" alt="Yuwen Shen">`（照片放同目录）

## 关于隐私

简历里的手机号（国内外两个）**没有上网页**，公开页面上只保留了邮箱和微信，避免被爬虫抓取。需要的话可以自行加回。

## 建议后续加的东西

- Google Scholar / ORCID / GitHub 链接（目前只有 ResearchGate 和 IEEE）
- 一页 PDF 版 CV 下载（把 PDF 放同目录，加一个 `<a href="cv.pdf">` 按钮）
- 如果有实验室主页或个人 GitHub 仓库，可在 Uplink 区块补上
