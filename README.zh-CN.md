# 方块时间 · Time Blocks

[English](README.md) | 简体中文

[![License: MITNC-1.0](https://img.shields.io/badge/License-MITNC--1.0-red.svg)](https://github.com/the-shop/mitnc/blob/main/versions/MITNC-1.0/LICENSE)

把时间画成方块：一天 144 格、一周 168 格、一月与一年，一格一天。

一个本地优先、零依赖的视觉时间工具。全部界面与逻辑都在一个 `index.html` 里，没有构建步骤、后端、分析脚本或外部资源请求。

- 在线使用：<https://sakishum.com/tools/time-blocks/>
- About：<https://sakishum.com/tools/time-blocks/about/>
- 使用条款：<https://sakishum.com/tools/time-blocks/terms.html>
- GitHub：<https://github.com/sakishum/time-blocks>

![Time Blocks 中文界面](https://sakishum.com/images/time-blocks/time-blocks-og-zh.webp)

## 功能

- **日视图**：12×12 共 144 格，每格 10 分钟
- **周视图**：7 天 × 24 小时，共 168 格
- **月 / 年视图**：一格一天
- 点击或键盘选中方块后按 `Enter` / 空格标记
- 方向键、`Home` / `End` 在方格之间移动
- 数字键 `1`–`4` 切换日 / 周 / 月 / 年
- 首次进入默认是日视图的一屏模式；手动退出后会记住选择
- 周 / 月 / 年视图默认仍保持普通图文布局
- `Cmd/Ctrl + E` 切换专注模式：
  - 日视图变为 16×9 的一屏布局，按视口高度自动缩放，144 格完整展示
  - 周 / 月 / 年保持原有专注布局
  - 退出后恢复原来的 12×12 可读布局
- 薄荷绿 / 蜜桃橙两套主题，支持浅色 / 深色模式
- 右上角工具栏提供一屏、浏览器 Full screen 与 12 种语言的 About 说明页
- 顶栏提供博客（sakishum.com）与应用（app.sakishum.com）导航
- 语言、一屏和 About 支持干净路径：`/tools/time-blocks/ja/`、`/ja/focus/`、`/ja/about/`
- 时光回放、涂鸦和分享链接
- 12 种界面语言
- 用 `localStorage` 保存标记、涂鸦、视图、语言、主题、明暗模式和一屏偏好
- 无后端、无 Cookie、无分析、无外部字体 / 脚本 / 图片请求

## 本地运行

不需要安装依赖或构建：

```bash
python3 -m http.server 8000
```

然后打开 <http://localhost:8000/>。

也可以直接双击 `index.html`；如果需要测试分享链接，建议用本地 HTTP 服务。

## 文件

| 文件 | 说明 |
| --- | --- |
| `index.html` | 工具本体，HTML / CSS / JS 全部内联 |
| `terms.html` | 中英双语使用条款，页脚与首页一致 |
| `about.html` | 12 种语言的使用说明，页脚与首页一致 |
| `images/time-blocks/time-blocks-og-zh.webp` | 中文 README 的 1200×630 预览图（WebP） |
| `images/time-blocks/time-blocks-og-en.webp` | 英文 README 的 1200×630 英文界面预览图（WebP） |
| `images/time-blocks/time-blocks-og.png` | 站点 og:image 使用的 1200×630 PNG |
| `favicon.ico`、`favicon.svg`、`apple-touch-icon.png` | 方块时钟 favicon（16 / 32 / 48 / 180px） |
| `README.md` / `README.zh-CN.md` | 英文与中文 README |
| `LICENSE.md` | MITNC-1.0 许可全文 |

## 数据与隐私

标记、涂鸦、视图、语言、主题和一屏偏好只保存在当前浏览器的 `localStorage`。页面不上传这些数据，也没有后端接口。时间计算以当前设备和浏览器时区为准。

## 许可

[MIT + NO CLAUDE License（MITNC-1.0）](LICENSE.md) · SPDX：`LicenseRef-MITNC-1.0`

MITNC 是在 MIT 基础上排除 Anthropic 及其关联方的许可，完整条款见 [LICENSE.md](LICENSE.md)。它不是 OSI 认可的开源许可证。
