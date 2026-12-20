# AGY Themes

精选 Antigravity UI 主题合集插件（支持多主题，持续更新）。安装一次即可使用合集内的全部主题，后续新增主题只需 `git pull` 即可同步。

## 已收录主题

| 主题名称 | 模式 | 风格简介 |
| :--- | :---: | :--- |
| **故宫初雪** (`forbidden-city-snow`) | Light | 宣纸雪白底色 + 故宫朱红与淡鎏金点缀，搭配写实浅景深故宫雪景与柔焦飘雪动态壁纸 |

---

### 故宫初雪 · Forbidden City Snow

- **温润耐读的浅色配色**：宣纸雪白底色（`#f8f5ef`）搭配墨黛深灰正文（`#2a2c34`，对比度 `12.79:1`），全部文本与语法高亮色均满足 WCAG AA 标准。
- **写实雪景与柔焦微动**：85mm 浅景深摄影构图叠加极轻柔的焦外飘雪 CSS 动画（支持 `prefers-reduced-motion`），对话页配备柔边宣纸阅读区衬底，保证长时间阅读清晰舒适。

**主页壁纸**
![Forbidden City Snow Home](docs/forbidden-city-snow/preview-home.jpg)

**对话壁纸**
![Forbidden City Snow Chat](docs/forbidden-city-snow/preview-chat.jpg)

---

## 安装方式

将本仓库克隆到 Antigravity 的全局插件目录：

### macOS / Linux

```bash
git clone https://github.com/poettian/agy-themes.git ~/.gemini/config/plugins/agy-themes
```

### Windows (PowerShell)

```powershell
git clone https://github.com/poettian/agy-themes.git "$env:USERPROFILE\.gemini\config\plugins\agy-themes"
```

### 更新主题合集

```bash
git -C ~/.gemini/config/plugins/agy-themes pull
```

## 启用主题

1. 打开 Antigravity（若未立即显示新插件，刷新或重启应用即可）。
2. 前往 **Settings > Appearance > Preset** 选择喜欢的主题（或在 **Plugins** 页面打开 **AGY Themes**，点击对应主题卡片的 **Apply**）。

## 目录规范（多主题扩展）

```text
agy-themes/
├── plugin.json
├── themes/
│   └── <theme-id>.json                # 每套主题一个配置（最多 32 套）
├── assets/
│   ├── logo.svg
│   └── <theme-id>/                    # 各主题壁纸独立存放
└── docs/
    └── <theme-id>/                    # README 预览图
```

## License

MIT
