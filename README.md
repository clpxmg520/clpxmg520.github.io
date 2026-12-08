# clpxmg520.github.io · 陈丽萍的个人博客

搭在 GitHub Pages 上的纯静态个人网站，无需框架、无需构建工具，一个 `index.html` 即可运行。

## 在线访问

https://clpxmg520.github.io

## 目录结构

```
clpxmg520.github.io/
├── index.html          # 网站首页（样式、脚本全部内联）
├── assets/
│   └── avatar.jpg      # 头像（GitHub 头像）
└── README.md
```

## 本地预览

直接用浏览器打开 `index.html`，或在本目录启动一个本地服务器：

```bash
# 任选其一
python3 -m http.server 8080
npx serve .
```

然后访问 http://localhost:8080

## 如何发布到 GitHub Pages

1. 确认仓库名为 `clpxmg520.github.io`（用户名 + `.github.io`）。
2. 把本目录里的文件上传到仓库根目录，保持 `index.html` 在最外层。
3. 仓库 **Settings → Pages** 中，Source 选择 `Deploy from a branch`，分支选 `main`，目录 `/ (root)`。
4. 等待一两分钟，访问 https://clpxmg520.github.io 即可。

## 如何修改内容

- **改文章**：打开 `index.html`，找到底部 `<script>` 里的 `posts` 数组，照着加一条即可（标题、日期、标签、摘要）。
- **换头像**：把新图片放到 `assets/` 目录，并替换代码里的 `assets/avatar.jpg` 路径。
- **改名字 / 简介 / 邮箱**：直接在 `index.html` 搜索对应文字修改。
- **加相册照片**：照片放入 `assets/`，在 `#gallery` 区域按现有 `figure` 结构添加。

## 搜索引擎收录（可选）

在仓库根目录分别放置：

- Google 站点验证 HTML 文件（在 Google Search Console 提交站点后下载）。
- Bing 站点验证 `BingSiteAuth.xml`。

并在 `index.html` 的 `<head>` 中补充对应验证 `<meta>` 标签即可。
