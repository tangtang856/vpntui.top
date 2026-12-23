# VPN推（vpntui.top）— 纯 HTML + 原生 CSS 静态网站

零构建器、零外部框架、秒开级加载。所有 CSS、JS、图片及站内页面跳转链接均严格使用**标准相对路径**（如 `css/style.css`、`../css/style.css`、`recommend/index.html`、`../index.html`），确保：

- 在本地**直接双击 `index.html`（`file://` 协议）**即可正常加载样式、图片、菜单、筛选、站内搜索和全部页面跳转。
- 直接上传到任意静态托管或 Nginx 服务器即可秒开上线，无需任何构建命令。

## 目录结构

```text
vpntui.top/
├── index.html                  # 首页
├── 404.html                    # 404 页面
├── favicon.svg                 # 站点图标
├── robots.txt                  # 爬虫规则
├── sitemap.xml                 # 站点地图
├── css/
│   └── style.css               # 原生轻量 CSS（Design Tokens + 响应式布局）
├── js/
│   └── main.js                 # 极少量原生 JS（移动菜单、场景筛选、本地内联搜索）
├── images/                     # 原创轻量 SVG 配图
├── recommend/index.html        # 机场推荐
├── ranking/index.html          # 机场排行
├── reviews/                    # 机场测评列表与 3 篇示例测评详情
├── knowledge/                  # 知识库列表与 2 篇基础科普详情
├── tutorials/                  # 使用教程列表与 2 篇平台配置详情
├── blog/                       # 博客文章列表与 3 篇实用指南详情
├── search/index.html           # 站内搜索（兼容 file://）
├── about/index.html            # 关于本站
├── contact/index.html          # 联系我们
└── privacy/index.html          # 隐私说明
```

## 本地预览与上线

- **本地预览**：直接双击根目录的 `index.html` 即可在浏览器中打开浏览。
- **部署上线**：将整个目录直接上传至 Cloudflare Pages、Vercel、GitHub Pages、Netlify 或自有服务器 Nginx 网站根目录（无需填写 Build Command）。
- **日常维护**：直接编辑对应 `.html` 文件即可；如修改了文章标题或新增页面，同步更新 `js/main.js` 中的 `SEARCH_INDEX` 数组和 `sitemap.xml`。
