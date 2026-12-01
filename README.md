# Sonicove 官网

https://xuni-xiaoyu.github.io/site/

静态站点，托管在 GitHub Pages。改完推到 `main`，约 1 分钟自动重新发布。

```
site/
├── index.html          ← 页面内容
├── .nojekyll           ← 必须保留
├── assets/
│   ├── style.css       ← 样式，配色在 :root
│   └── appicon.png     ← 来自 Sonicove 仓库的 App 图标
└── README.md
```

## 常见改动

| 想改 | 改哪里 |
|---|---|
| 版本号 | `index.html` 里 `v1.7.53` |
| 功能介绍 | `#features` 的 `.card`，以及 `#all` 的清单 |
| 配色 | `assets/style.css` 顶部 `--acc` / `--acc2` |
| 链接 | 全部指向 `xuni-xiaoyu/Sonicove`，换仓库名时全局替换 |
