# 李知骏 · 个人简历作品站

一个面向公开展示的单页个人作品站，定位为「业务型 HR / HRBP 方向」。网站以真实项目、脱敏界面和可验证成果为核心，包含首屏、成果数据、项目作品、工作经历、教育与证书、工具箱、关于我与联系方式。

## 技术方案

- 单文件 `index.html`：CSS 与 JavaScript 全部内联，无需安装依赖或构建。
- 极光光晕、点阵深度与柔和渐变构成的首屏背景，支持 `prefers-reduced-motion` 自动降级。
- 原生 CSS/JS 实现的 ScrollExpand 滚动展开与 AccordionGallery 项目手风琴，不依赖 React 或 GSAP。
- CSS 3D 工作台、卡片聚光、滚动揭示、数字动画、胶囊导航与移动端菜单。
- 静态资源位于 `assets/`，可单独替换。
- GitHub Pages 从 `main` 分支根目录部署，无需构建。

## 目录结构

```text
.
├── index.html
├── README.md
├── .gitignore
├── .nojekyll
└── assets/
    ├── favicon.svg
    ├── og-image.png
    ├── workbench.jpg
    ├── dashboard.jpg
    ├── job-profile.jpg
    ├── gallery-geo.jpg
    ├── gallery-data.jpg
    ├── gallery-ai.jpg
    ├── gallery-interview.jpg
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
6. **提交并推送**：GitHub Pages 会自动从 `main` 分支重新发布。

## 发布方式

仓库已配置为从 `main` 分支根目录部署到 GitHub Pages。后续推送到 `main` 后，GitHub 会自动更新网站，无需安装依赖或执行构建。

如需改为 GitHub Actions 部署，可在 **Settings → Pages → Build and deployment** 中切换来源，并添加具有 `pages: write` 权限的工作流。

如果仓库名或 GitHub 用户名变化，请同步修改 `index.html` 中的：

- `canonical`
- `og:url`
- `og:image`
- `twitter:image`
- JSON-LD 中的 `url`

## 内容与隐私说明

- 教育经历、工作经历与证书信息依据个人简历整理；手机号、出生年月与性别默认不公开。
- 项目截图来自真实工作台，但已移除候选人信息、设置页密钥、授权信息和内部筛选参数。
- `job-profile.jpg` 仅保留安全界面结构，运行参数与详细判据已隐藏。
- `interview-scorecard-sample.pdf` 是结构示例，不包含真实候选人数据。
- 如需补充教育经历或完整工作履历，建议先更新 `assets/resume.pdf`，再按相同事实扩展网站内容。

## 验收记录

- 桌面端 1440×1000 与移动端 390×844 通过。
- ScrollExpand 滚动展开、AccordionGallery 手风琴、项目弹窗、移动端菜单、锚点导航与邮箱复制均正常。
- 移动端手风琴首次点按展开、再次点按打开项目摘要；减少动态效果模式下自动降级。
- 无横向溢出，所有图片与 PDF 资源存在并可访问，浏览器控制台无错误。
- 公开版简历已更新教育与工作经历，并省略手机号、出生年月和性别。
