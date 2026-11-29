# lsa_C6_拿来说明

> 本文件即挑战检查清单中的 `ATTRIBUTION.md`，逐项说明借鉴来源与改动。

作者：lsa

| 拿来什么 | 从哪拿 | 怎么改 | 为什么改 |
| --- | --- | --- | --- |
| 页面信息架构 | 挑战原文 `CHALLENGE.md` 第八节两个场景化示例的「打开 → 输入 → 点击 → 看到结果 → 导出」结构 | 把「上传文件」换成「粘贴目标」，把「分析报告」换成「五章节执行蓝图」，保留导出动作 | 上传文件需要解析模块，粘贴目标更轻、30 秒内可懂 |
| 双栏工作台布局 | shadcn/ui 的 Card 组件思路、Linear 的「输入区 / 结果区」并置模式 | 不用组件库，手写 CSS 变量与 `.card` 类；桌面双栏、手机单栏 | 静态部署首屏只加载 3 个小文件，避免框架与 CDN 阻塞 |
| 配色与徽章 | Tailwind 常用的 slate / indigo 色阶与 pill badge | 收敛为 6 个 CSS 变量，按钮、标签、状态提示复用 | 保持一致性，减少样式体积 |
| AI 调用模式 | OpenAI Chat Completions 消息格式 + Pollinations Classic 公开文档 | 用 `messages` + `stream:false` 统一免费模式与 BYOK 模式；免费模式省略 model 与 Authorization | 一套代码覆盖两种模式，且源码里没有密钥 |
| 固定输出格式 | 挑战 C4/C5 交付物清单与 rubric 的五维评分模型 | 设计为「目标重述 / 交付物清单 / 执行路线 / 风险与对策 / AAR 复盘模板」五个标题 | 让 AI 输出可直接对照挑战的交付与复盘要求 |
| 复盘结构 | AAR（After Action Review）通用四问：目标、结果、差异、改进 | 扩展为七节：目标、结果、时间线、关键决策、问题、教训、下一步，并附评分自评 | 对应 rubric 的 `reflectionQuality` 20 分信号 |
| 源码组织 | lsa 自己的 C5 仓库（`lsat7/-_C5-GitHub-Repository_ihozqu`） | 在仓库内新增 `c6/` 目录，根目录 README 加链接 | 满足挑战「与 C5 联动：C6 源码放在 C5 repo 里」 |
| 录屏与转码 | Playwright `recordVideo` + `@ffmpeg-installer/win32-x64` | Playwright 录 webm，ffmpeg 转 H.264 MP4，加 `+faststart` | 交付格式必须是 `.mp4` |

## 未借用 / 自制部分

- 没有使用任何页面模板、UI 组件库、图标库或图床；图标为手写 SVG。
- 没有 fork 他人的 C5 仓库；C5 仓库是 lsa 本人已有项目。
- 没有复制任何产品文案；标题、说明、提示词、错误提示均为本次编写。
- 没有把 AI 生成内容伪装成人工成果：AI 参与开发的记录见 `lsa_C6_AI日志.md`。

## 许可与第三方

- 项目源码：MIT © 2026 lsa（沿用 C5 仓库许可）。
- Pollinations Classic：公共免费接口，按其文档使用，无密钥、无账号；免费额度与限制由对方决定。
- Playwright 与 ffmpeg-installer：仅用于本地验证与录屏，不进入交付应用运行时。
