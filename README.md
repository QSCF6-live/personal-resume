# 李知骏（Lorin）· 个人作品站

面向公开展示的单页个人站，定位「招聘运营 / HRBP（招聘与组织方向）」。内容真源为个人简历，视觉为原创编辑式排版：暖白纸底 + 深墨绿 + 信号橙，衬线大字主张、等宽小字标注。

线上地址：<https://qscf6-live.github.io/personal-resume/>

## 技术方案

- 单文件 `index.html`，CSS 与 JavaScript 全部内联，无框架、无构建、无外部字体与 CDN 请求。
- 版式与图示全部由 CSS + 内联 SVG 绘制（首屏关系图、项目示意图表），不含位图截图。
- 肖像照以 Base64 内联在页面中，避免额外文件与请求。
- 动效仅限层级揭示、悬停位移、图表呼吸与弹窗过渡，`prefers-reduced-motion` 下全部关闭。
- 响应式断点 1080 / 880 / 760 / 420；指标条在 880px 以下由五列转两列，保证长数字与短数字同字号不换行。
- 外链共三处，均为本站自有页面：AI 简历初筛工具产品页 <https://qscf6-live.github.io/>、招聘分析与面试工具包官网 <https://qscf6-live.github.io/hire-insight-site/>，以及分享图与页面所在的 GitHub Pages 自身；其余只有 `mailto:` 与 `assets/resume.pdf`。
- GitHub Pages 从 `main` 分支根目录部署，无需构建。

## 目录结构

```text
.
├── index.html                                  # 站点唯一真源文件
├── README.md
├── .gitignore
├── .nojekyll
└── assets/
    ├── resume.pdf                              # 可下载简历（公开版，见下）
    ├── og-cover.png                            # 当前使用的分享卡片图 1200×630
    ├── favicon.svg                             # 旧版图标，当前由 head 内联 SVG 取代
    ├── og-image.png                            # 旧版分享图，当前不引用
    ├── workbench.jpg / dashboard.jpg / job-profile.jpg      # 旧版项目截图，当前不引用
    ├── gallery-geo.jpg / gallery-data.jpg / gallery-ai.jpg / gallery-interview.jpg  # 旧版画廊素材，当前不引用
    └── interview-scorecard-sample.pdf          # 面试评分表样例，当前不引用
```

`redesign/` 为本地预览副本目录，未纳入版本库；它与根 `index.html` 同源，唯一差异是简历链接的相对路径。

## 本地预览

```bash
python3 -m http.server 4173
```

访问 `http://127.0.0.1:4173/`。

## 如何更新内容

1. **文案与数据**：编辑 `index.html` 中对应模块。首屏五项指标为累计口径，修改时需同步 `aria-label` 与「截至」角标。
2. **项目详情弹窗**：编辑页面底部 `projectData` 对象；新增外链项目时填 `link` 与 `linkLabel`，未填则弹窗内不显示 CTA 按钮。需要「前后对照」折叠区时再加 `compare`（`{ note, rows: [{ label, before, after }] }`），未填该项目就不出现这块；展开状态每次打开弹窗自动重置为收起。
3. **简历 PDF**：覆盖 `assets/resume.pdf`，上传前务必确认正文不含手机号、出生年月、性别。
4. **分享图**：覆盖 `assets/og-cover.png`，保持 1200×630；若仓库名或用户名变化，同步修改 `og:url`、`og:image`、`twitter:image`。
5. **提交推送**：`main` 分支推送后 GitHub 自动发布，一般 15–45 秒生效。

## 内容与隐私说明

- 教育经历、工作经历、证书与成果依据个人简历整理。
- **不公开手机号、出生年月与性别**；`assets/resume.pdf` 是在简历原件上做文本级脱敏后的版本，版式与原件一致。
- 网站不包含任何真实候选人信息、密钥、授权二维码或内部筛选参数。
- 旧版素材（项目截图、画廊图、旧 OG 图、评分表样例）仍保留在仓库中但已不被引用，仅作历史留存。

## 验收记录

- 1440 / 1280 / 1080 / 900 / 768 / 430 / 390 / 360 八档宽度无横向溢出，指标条数字同字号且不换行。
- 弹窗键盘可达（Tab 至 CTA、Esc 关闭）、移动端菜单、锚点导航、邮箱复制均正常。
- `prefers-reduced-motion` 降级通过；浏览器控制台无错误。
- 外链产品页可访问，`rel="noopener noreferrer"` + 新标签。
