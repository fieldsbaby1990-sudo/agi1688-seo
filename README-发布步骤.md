# 发布说明：把 W1 挂到 seo.agi1688.com（你自己的子域名内容站）

> 背景：代理商只收验证文件，不能帮忙传页面。主站不动，我们用自己的子域名 + 免费静态托管发内容。
> 你只需要：**有 DNS 控制权（已有）** + 注册一个免费 GitHub 账号。

## 这个文件夹是什么

`deploy-subdomain/` 是一个可直接部署的静态网站：

```
index.html                          ← 博客首页（4 篇文章入口）
ai-comic-generator/index.html       ← 核心页（约 1900 词英文）
ai-comic-book-generator/index.html
ai-comic-strip-generator/index.html
ai-comic-generator-from-text/index.html
robots.txt  sitemap.xml  CNAME  .nojekyll  404.html
```

所有文章的 canonical、内链、sitemap 已指向 `https://seo.agi1688.com/...`，页面里的 CTA 链回主站 `https://agi1688.com/`。

## 方案一（推荐）：GitHub Pages，免费 + 自动 HTTPS

### 第 1 步：建仓库并上传文件（浏览器操作即可）
1. 打开 https://github.com 注册或登录（免费账号）。
2. 右上角 `+` → **New repository**：名称填 `agi1688-seo`，选 **Public**，点 **Create repository**。
3. 在仓库页点 **uploading an existing file**（或 Add file → Upload files）。
4. 打开本机 `deploy-subdomain` 文件夹，**把里面的所有文件和 4 个文件夹拖进网页上传区**（不要拖 deploy-subdomain 这一层文件夹本身）。
5. 注意 `.nojekyll` 是隐藏文件，网页拖拽可能漏掉：仓库页 Add file → Create new file → 文件名填 `.nojekyll` → 内容留空 → Commit changes。
6. 底部 Commit changes。

### 第 2 步：开启 Pages
1. 仓库顶部 **Settings** → 左侧 **Pages**。
2. Source 选 **Deploy from a branch** → Branch 选 `main`、目录 `/ (root)` → **Save**。
3. 等 1–2 分钟，页面顶部会出现 `Your site is live at https://<你的用户名>.github.io/agi1688-seo/`，打开确认首页能看到 4 篇文章。

### 第 3 步：绑定子域名 `seo.agi1688.com`
1. 仍在 **Settings → Pages → Custom domain**：填 `seo.agi1688.com` → **Save**（此时提示 DNS 未配置是正常的）。
2. 打开 GNAME 域名解析（和你加 TXT 那个页面一样）：**添加解析**
   - 主机记录：`seo`
   - 记录类型：`CNAME`
   - 记录值：`<你的GitHub用户名>.github.io`（例如 `zhangsan.github.io`，**不要带 https:// 和路径**）
   - 线路：默认，TTL：600 → 保存
   - ⚠️ 已有的 `@` 和 `www` 记录**不要动**。
3. 等 5–30 分钟；回到 GitHub Pages 设置页，等 DNS 检查变绿，勾选 **Enforce HTTPS**。
4. 验证：浏览器打开 https://seo.agi1688.com/ 应看到「AI Comic Generator Guides & Tutorials」；打开 https://seo.agi1688.com/ai-comic-generator/ 看源码里应有正文 `In short, an AI comic generator…`。

### 第 4 步：通知 Google（我来帮着做大部分）
- GSC 的域名资源 `sc-domain:agi1688.com` **默认包含子域名**，不用重新验证。
- 你打开 https://search.google.com/search-console → 选 `agi1688.com`：
  - 左侧「站点地图」→ 提交 `https://seo.agi1688.com/sitemap.xml`
  - 「URL 检查」逐个查这 4 个地址 → 请求编入索引：
    `https://seo.agi1688.com/ai-comic-generator/`
    `https://seo.agi1688.com/ai-comic-book-generator/`
    `https://seo.agi1688.com/ai-comic-strip-generator/`
    `https://seo.agi1688.com/ai-comic-generator-from-text/`
- 或者：**上线后把上面 4 个链接发我，我通过已接通的 GSC 服务账号替你查收录状态、提交 sitemap 并加入监控**。

## 方案二（GitHub 打不开/不想用）：Netlify Drop
1. 打开 https://app.netlify.com/drop ，把 `deploy-subdomain` 整个文件夹拖进去 → 得到一个 `<随机名>.netlify.app` 地址。
2. Site settings → Domain management → Add custom domain → 填 `seo.agi1688.com`。
3. 按它的提示在 GNAME 加 CNAME：`seo` → `<你的站点名>.netlify.app`，TTL 600（同样别动 @ 和 www）。
4. HTTPS 自动签发；之后同方案一第 4 步。

> 方案三（腾讯云 COS 香港静态网站 / EdgeOne Pages）也行，但控制台步骤更多；需要的话我再出逐步截图说明。

## 常见坑

- **别把主站的 `@`、`www` CNAME 改掉**（它们指向 `vv999.link`，改了主站就打不开了）。
- CNAME 的记录值只填域名，不要带 `https://` 或 `/`。
- GitHub Pages 的仓库必须是 **Public**（免费版）。
- 子域名站点是新的，Google 收录通常要几天到几周；先提交 sitemap，再用 `rank_track.py --refresh` 每周看排名。
- 国内网络访问 github.io 可能不稳定，但 **Googlebot 在美国抓取正常**，不影响收录；你自己在浏览器打开自定义域 `seo.agi1688.com` 一般比 github.io 好一些。

## 上线后通知我

回我一句「子域名上线了」，我来做：
1. `curl` 验收 5 个 URL（首页 + 4 篇）内容、状态码、canonical；
2. GSC API 提交/检查 sitemap，URL 检查 4 篇的收录状态；
3. `rank_track.py --refresh` 更新排名台账（约 $0.02），并把子域名页面加进周报跟踪。
