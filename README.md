# Antigravity 主题插件集合

本仓库用于集中存放和同步个人自建的 Antigravity UI 主题插件，每个主题位于独立的子目录下，方便后续继续添加和跨设备同步。

## 当前收录主题

| 目录 | 显示名称 | 模式 | 说明 |
| :--- | :--- | :--- | :--- |
| `warm-pet-studio/` | 暖绒萌宠 | 浅色（`light`） | 源自暖奶油棚拍萌宠实景，内置三宠玩球封面动态 WebP 壁纸、左右分置留白聊天页动态 WebP 壁纸、极简暖金阅读栏微饰，以及取自雪纳瑞中国红毛衣、狸花琥珀与皮球釉蓝的高对比度浅色配色与代码高亮。 |

## 在另一台电脑上使用

### 方式一：通过 `plugins.json` 同步整个仓库（推荐）

适合长期维护和后续新增多套主题。

1. 将仓库克隆到本地目录（例如 `~/antigravity-themes`）：

   ```bash
   git clone https://github.com/chenkai12/theme.git ~/antigravity-themes
   ```

2. 在 `~/.gemini/config/plugins.json`（Windows 为 `%USERPROFILE%\.gemini\config\plugins.json`）中登记该目录：

   ```json
   {
     "entries": [
       { "path": "~/antigravity-themes" }
     ]
   }
   ```

3. 刷新或重启 Antigravity，在插件页打开 **暖绒萌宠** 并点击 **Themes** 卡片上的 **应用（Apply）**（若当前为暗色外观，先切换到浅色模式）。

后续如果本仓库新增或更新了主题，只需在 `~/antigravity-themes` 目录执行一次 `git pull` 即可同步。

### 方式二：手动拷贝单个主题文件夹

1. 克隆本仓库或下载 ZIP 并解压：

   ```bash
   git clone https://github.com/chenkai12/theme.git
   ```

2. 将所需的主题子目录复制到 Antigravity 全局插件目录：
   - **Windows**：`%USERPROFILE%\.gemini\config\plugins\warm-pet-studio`
   - **macOS / Linux**：`~/.gemini/config/plugins/warm-pet-studio`

3. 刷新或重启 Antigravity，在 **设置 > 外观 > 预设（Settings > Appearance > Preset）** 中切换到浅色模式并选择 **暖绒萌宠**。
