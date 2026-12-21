# AGY Themes

精选 Antigravity UI 主题合集插件（支持多主题，持续更新）。安装一次即可使用合集内的全部主题，后续新增主题只需 `git pull` 即可同步。

## 已收录主题

| 主题名称 | 模式 | 风格简介 |
| :--- | :---: | :--- |
| **故宫初雪** (`forbidden-city-snow`) | Light | 宣纸雪白底色 + 故宫朱红与淡鎏金点缀，搭配写实浅景深故宫雪景与柔焦飘雪动态壁纸 |
| **千与千寻 · 油屋晨光** (`spirited-away-bathhouse-morning`) | Light | 晨光象牙白底色 + 油屋朱红与庭院嫩叶青点缀，清淡手绘水彩庭院壁纸 + 输入框右侧原地动作小千 |
| **千与千寻 · 油屋夜灯** (`spirited-away-bathhouse-night`) | Dark | 静谧暮蓝夜空底色 + 油屋朱红与琥珀暖灯金高亮，灯火通明的夜间油屋动态壁纸 + 输入框右侧原地动作小千 |

---

### 故宫初雪 · Forbidden City Snow

- **温润耐读的浅色配色**：宣纸雪白底色（`#f8f5ef`）搭配墨黛深灰正文（`#2a2c34`，对比度 `12.79:1`），全部文本与语法高亮色均满足 WCAG AA 标准。
- **写实雪景与柔焦微动**：85mm 浅景深摄影构图叠加极轻柔的焦外飘雪 CSS 动画（支持 `prefers-reduced-motion`），对话页配备柔边宣纸阅读区衬底，保证长时间阅读清晰舒适。

**主页壁纸**
![Forbidden City Snow Home](docs/forbidden-city-snow/preview-home.jpg)

**对话壁纸**
![Forbidden City Snow Chat](docs/forbidden-city-snow/preview-chat.jpg)

---

### 千与千寻 · 油屋晨光 (Spirited Away Morning)

- **清雅温润的浅色配色**：晨光象牙白底色（`#faf6ee`）搭配炭墨灰正文（`#2c2724`，对比度 `13.69:1`）、油屋朱红强调色与庭院嫩叶青/暖金语法高亮。
- **淡雅水彩庭院与原地动作小千**：左右边缘以清淡手绘水彩绣球花、垂柳与朱红木桥轻柔框景，中央保持纯净阅读区；对话页输入框右侧上方常驻 4 帧吉卜力赛璐璐小千，循环演绎打招呼、开心连跳与踏步小跑。

**庭院水彩壁纸**
![Spirited Away Bathhouse Morning](docs/spirited-away-bathhouse-morning/preview.jpg)

---

### 千与千寻 · 油屋夜灯 (Spirited Away Night)

- **静谧护眼的暗色配色**：暮蓝夜空底色（`#171b27`）搭配暖灯宣纸白正文（`#efe8dc`，对比度 `14.11:1`）、油屋朱红主强调色与琥珀暖灯金/翡翠瓦绿语法高亮。
- **灯笼呼吸微光与原地动作小千**：主页呈现暮色星空下灯火通明的油屋与朱红弧桥，对话页将绿瓦飞檐与红灯笼收敛至左右边缘；叠加暖光灯笼呼吸晕染与金色萤火微动，并配备输入框右侧原地动作小千。

**主页壁纸**
![Spirited Away Bathhouse Night Home](docs/spirited-away-bathhouse-night/preview-home.jpg)

**对话壁纸**
![Spirited Away Bathhouse Night Chat](docs/spirited-away-bathhouse-night/preview-chat.jpg)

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
