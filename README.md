# Obsidian Prism Theme for Antigravity

一套面向 **Google Antigravity** 的官方原生 UI 主题插件（无客户端注入、无补丁、完全合规），包含成套的 **深色（Dark）** 与 **浅色（Light）** 配色预设、代码语法高亮，以及 **60 FPS GPU 原生动态 SVG 壁纸**。

## 特性亮点 / Features

- **烟熏黑曜石 & 磨砂石英双模式**：成套 Dark / Light 配色与 Prism 代码高亮，对比度满足 WCAG AA 标准。
- **双侧对角圆角流光框（`chatColumn`）**：
  - 顶部采用无封顶渐隐设计，聊天内容向上滚动时不会压线穿框；
  - 180° 对角双光源（月光银/鸢尾紫 + 冰蓝）搭配三层高斯模糊与 `non-scaling-stroke`，在任意窗口宽度下保持 1px 锐利玻璃倒角与双向均匀羽化。
- **60 FPS 光学散景与萤火虫微光壁纸（`home` & `chat`）**：
  - 纯矢量平涂光圈圆盘 + 高斯虚化 + `mix-blend-mode: screen` 叠加增亮，零压缩棋盘格、零 CPU 解码卡顿；
  - 对话页散景与萤火虫仅分布在左右外侧留白区，中间正文阅读区保持纯净无干扰；
  - 完整支持系统 `prefers-reduced-motion: reduce` 减弱动态效果设置。

## 安装方式 / Installation

将本仓库克隆到 Antigravity 全局插件目录即可自动加载：

### Windows (PowerShell)
```powershell
git clone https://github.com/mofinnear/antigravity-obsidian-prism-theme.git "$env:USERPROFILE\.gemini\config\plugins\obsidian-prism-theme"
```

### macOS / Linux
```bash
git clone https://github.com/mofinnear/antigravity-obsidian-prism-theme.git ~/.gemini/config/plugins/obsidian-prism-theme
```

## 启用方法 / Usage

1. 打开 Antigravity → **Plugins / Customizations**，找到 **Obsidian Prism Theme** 并确保其已启用；
2. 在插件页 **Themes** 栏点击 **Apply**，或前往 **Settings > Appearance > Preset** 选择 **Obsidian Prism**。

## 文件结构 / Structure

```text
obsidian-prism-theme/
├── plugin.json
├── themes/
│   ├── obsidian-prism-dark.json
│   └── obsidian-prism-light.json
└── assets/
    ├── prism-home-dark.svg
    ├── prism-chat-dark.svg
    ├── prism-chat-column-dark.svg
    ├── prism-home-light.svg
    ├── prism-chat-light.svg
    └── prism-chat-column-light.svg
```

## License

[AI Equilibrium License 1.0 (AEL-1.0)](LICENSE) ([spec](https://github.com/mofinnear/ai-equilibrium-license))