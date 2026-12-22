# 瑞鹤图 · 宋青真迹（Antigravity 官方原生主题插件）

以辽宁省博物馆藏北宋宋徽宗《瑞鹤图》超清原绢为蓝本打造的 **Antigravity App (`v2.42.0+`)** 官方原生动态主题插件。

## 画面与动效层级（60fps 动态 SVG + 静雅原绢 WebP，全部 ≤ 512 KiB）
1. **Layer 1（最底层 · 静态）**：完整保留原画碳墨天青丝绢织纹与金色静态祥云，零飞鹤残影。
2. **Layer 2（中层 · 位于宫殿与鹤下方）**：稀疏半透明暖金云气在静云与宣德门殿顶后方极慢无缝流动。
3. **Layer 3（前景 · 静态）**：宣德门殿顶、左右配殿与 2 只神经精抠立鹤稳固锚定在流云之上。
4. **Layer 4（顶层 · 动效）**：18 只 `BiRefNet` / `IS-Net` 精抠飞鹤（完整保留双爪、白颊、黑瞳、丹顶、双色喙与散尾墨羽），9 只外围鹤顺喙滑翔错峰隐现，9 只核心鹤群轻缓盘旋。
5. **双格式 ≤ 512 KiB 严格合规**：主预设采用 60fps CSS 动画内嵌 WebP 的 SVG（`486 KiB`，遵循 `prefers-reduced-motion`），另附 `286 KiB` 静态原绢 WebP 预设。

## 内置配色预设
- **瑞鹤图 · 宋青真迹（暗色 · 60fps 动态）** (`ruihe-desktop`, Dark)
- **瑞鹤图 · 宋青真迹（浅色宣纸 · 60fps 动态）** (`ruihe-desktop-light`, Light)
- **瑞鹤图 · 静雅原绢（暗色 · 静态高清 WebP）** (`ruihe-static`, Dark)

## 安装方法（Antigravity 桌面端 App v2.42.0+）

### 方式一：通过 Antigravity CLI 一键安装（推荐）
```bash
agy plugin install https://github.com/zhangmingchen63-cloud/ruihe-tu
```

### 方式二：直接克隆到全局插件目录（无需 CLI）

**Windows（PowerShell）：**
```powershell
git clone https://github.com/zhangmingchen63-cloud/ruihe-tu "$env:USERPROFILE\.gemini\config\plugins\ruihe-tu"
```

**macOS / Linux：**
```bash
git clone https://github.com/zhangmingchen63-cloud/ruihe-tu ~/.gemini/config/plugins/ruihe-tu
```

## 启用主题
安装完成后，Antigravity App 会自动识别插件（无需重启）：
1. 打开左侧边栏 **Plugins > Installed**，点击 **瑞鹤图 · 宋青真迹**，在 **Themes** 卡片上点击 **Apply**；
2. 或进入 **Settings > Appearance > Preset**，在暗色/浅色预设下拉菜单中选择 **瑞鹤图 · 宋青真迹** 即可立即生效。
