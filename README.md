# 李知骏 · 个人简历作品站

一个面向公开展示的单页个人作品站，定位为「业务型 HR / HRBP 方向」。网站以真实项目、脱敏界面和可验证成果为核心，包含首屏、成果数据、项目作品、工具箱、关于我与联系方式。

## 技术方案

- 单文件 `index.html`：CSS 与 JavaScript 全部内联，无需安装依赖或构建。
- 原生 WebGL 流动线条背景，支持 `prefers-reduced-motion` 自动降级。
- CSS 3D 工作台、卡片聚光、滚动揭示、数字动画、胶囊导航与移动端菜单。
- 静态资源位于 `assets/`，可单独替换。
- GitHub Actions 自动部署到 GitHub Pages。

## 目录结构

```text
.
├── index.html
├── README.md
├── .gitignore
├── .nojekyll
├── .github/
│   └── workflows/
│       └── deploy.yml
└── assets/
    ├── favicon.svg
    ├── og-image.png
    ├── workbench.jpg
    ├── dashboard.jpg
    ├── job-profile.jpg
    ├── resume.pdf
    ├── interview-scorecard-sample.pdf
    └── README.md
```

## 本地预览

在项目目录运行：

```bash
python3 -m http.server 4173
```

然后访问 `http://127.0.0.1:4173/`。

## 如何更新内容

1. **修改文案**：编辑 `index.html` 中对应模块的 HTML 文本。
2. **修改项目摘要**：编辑页面底部 `projectData` 对象。
3. **替换截图**：覆盖 `assets/` 中对应图片，保持 1200px 宽并继续脱敏。
4. **更新简历 PDF**：覆盖 `assets/resume.pdf`。
5. **更新分享图**：覆盖 `assets/og-image.png`，建议保持 1200×630。
6. **提交并推送**：GitHub Actions 会自动重新发布。

## 发布方式

仓库通过 `.github/workflows/deploy.yml` 部署到 GitHub Pages。首次发布时，请在 GitHub 仓库的 **Settings → Pages → Build and deployment** 中选择 **GitHub Actions**。

如果仓库名或 GitHub 用户名变化，请同步修改 `index.html` 中的：

- `canonical`
- `og:url`
- `og:image`
- `twitter:image`
- JSON-LD 中的 `url`

## 内容与隐私说明

- 网站按提供的文案采用「作品站」结构，未虚构教育经历、详细工作履历或候选人信息。
- 项目截图来自真实工作台，但已移除候选人信息、设置页密钥、授权信息和内部筛选参数。
- `job-profile.jpg` 仅保留安全界面结构，运行参数与详细判据已隐藏。
- `interview-scorecard-sample.pdf` 是结构示例，不包含真实候选人数据。
- 如需补充教育经历或完整工作履历，建议先更新 `assets/resume.pdf`，再按相同事实扩展网站内容。

## 验收记录

- 桌面端 1440×1000 与移动端 390×844 通过。
- 无横向溢出，所有图片与 PDF 资源存在并可访问。
- 项目弹窗、移动端菜单、锚点导航、邮箱复制均正常。
- 浏览器控制台无错误。
