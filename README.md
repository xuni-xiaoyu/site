# SiteName 静态站点（GitHub Pages 就绪）

www 目录结构：

```
site/
├── index.html          ← 主页面，改这里
├── .nojekyll           ← 必须保留，关掉 Jekyll 处理
├── assets/
│   ├── style.css       ← 样式
│   └── icon.svg        ← 图标，可换成 icon.png
└── README.md
```

## 5 分钟上线（不需要命令行、不需要 token）

1. 打开 https://github.com/new ，仓库名填 `site`（或任意名字），**Public**，勾选 `Add a README`，创建。
2. 进仓库 → `Add file` → `Upload files` → 把本目录里 **所有文件**（含 `.nojekyll`）拖进去 → `Commit changes`。
   - 手机上不能上传隐藏文件的话，先传其余文件，再 `Add file` → `Create new file`，文件名写 `.nojekyll`，内容留空，提交。
3. 仓库 → `Settings` → 左侧 `Pages` → Source 选 `Deploy from a branch`，Branch 选 `main`，目录 `/ (root)`，`Save`。
4. 等 1–2 分钟，页面上方会显示访问地址：`https://你的用户名.github.io/site/`。
   - 若仓库名就叫 `你的用户名.github.io`，地址直接是 `https://你的用户名.github.io/`。

## 绑自己的域名（可选）

1. 域名商 DNS 加记录：
   - 根域 `@` → A 记录 `185.199.108.153`、`185.199.109.153`、`185.199.110.153`、`185.199.111.153`
   - 子域 `www` / `blog` → CNAME 到 `你的用户名.github.io`
2. 仓库 Settings → Pages → Custom domain 填入域名，勾 `Enforce HTTPS`。
3. 也可在站点根目录放一个 `CNAME` 文件，内容只写域名一行。

## 改内容的地方

| 要改什么 | 改哪里 |
|---|---|
| 标题、文案、按钮链接 | `index.html` 里 `SiteName`、`USERNAME/REPO`、各段 `<p>` |
| 配色 | `assets/style.css` 顶部 `:root` 里的变量 |
| 图标 | 用你自己的 `icon.svg` 覆盖 |
| 截图 | 把 `<div class="ph">截图 1</div>` 换成 `<img src="assets/shot1.png" alt="">` |

## 注意

- 仓库必须 **Public**（GitHub 免费账号的 Pages 不支持私有仓库）。
- 页面是纯静态：无后端、无数据库，表单要走第三方（Formspree / Cloudflare Worker）。
- 国内访问 `*.github.io` 时快时慢，介意就换 Cloudflare Pages（`项目名.pages.dev`，免费无限带宽，支持私有仓库）。
