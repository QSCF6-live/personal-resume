# 网站素材说明

## 当前引用的资源

| 文件 | 来源 | 公开范围 |
|---|---|---|
| `resume.pdf` | 由用户提供的简历原件做文本级脱敏后生成，版式与原件一致 | 已省略手机号、出生年月与性别；姓名栏为「李知骏 LORIN」，文档标题与作者字段同含英文名 |
| `og-cover.png` | 按新版视觉（暖白纸感 + 深墨绿 + 信号橙）由 HTML 渲染导出，1200×630 | 社交分享卡片图，含姓名、定位、主张句与肖像缩略 |

肖像照与站点图标不再以独立文件存在：肖像以 Base64 内联在 `index.html`，图标为 head 内联 SVG。页面所有图示均为 CSS / 内联 SVG 绘制。

## 历史保留但不再引用

旧深蓝版素材，保留在仓库中以便追溯，新版页面不加载：

| 文件 | 原用途 |
|---|---|
| `workbench.jpg` | BOSS-Recruitment 项目 `tmp-shots/wb-steps4.png` 工作台截图 |
| `dashboard.jpg` | `tmp-shots/tab-dashboard.png` 仪表盘空数据截图 |
| `job-profile.jpg` | `tmp-shots/tab-jobs.png` 岗位画像界面，已隐藏运行参数与判据 |
| `gallery-geo.jpg` / `gallery-data.jpg` / `gallery-ai.jpg` / `gallery-interview.jpg` | 旧版手风琴画廊竖版素材 |
| `og-image.png` | 旧版深蓝科技风分享图 |
| `favicon.svg` | 旧版图标 |
| `interview-scorecard-sample.pdf` | 结构化面试评分表示例，非真实候选人数据 |

## 替换素材时的要求

- 不要上传 `.env`、API Key、授权二维码、设置页或候选人明细。
- 新截图需检查姓名、手机号、邮箱、聊天内容、简历正文与内部筛选逻辑。
- 项目截图建议保持 1200px 宽，JPEG 质量控制在 80–86。
- 分享图建议保持 1200×630，PNG 控制在 200KB 以内。
- 替换 `resume.pdf` 后务必复扫文本层：`152`（手机号前缀）、`2003`（出生年）、`男`（性别）三项不得出现。
