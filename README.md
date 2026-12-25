# Multica Theme · Default Full

「Default Full」是 [Multica](https://github.com/multica-ai/multica) 0.17.0 默认主题的可编辑副本：浅色与深色独立配置，保留标签原色、阅读区自适应边距和个人外观设置。

## 安装

- **Desktop**：把整个文件夹放到主题目录下的 `default-full/`，然后在 设置 → 外观 → 主题 里选一次。
  - macOS：`~/Library/Application Support/Multica/themes/`
  - Windows：`%APPDATA%\Multica\themes\`
  - Linux：`$XDG_CONFIG_HOME/Multica/themes/`（默认 `~/.config/Multica/themes/`）
- **Web / 其他电脑**：把 `manifest.json` 和 `theme.css` 打成 `default-full.zip`（`manifest.json` 在 zip 顶层），在 设置 → 外观 → Make your own → Import theme 导入。

## 文件

- `manifest.json`：主题 id `default-full`、名称、版本。
- `theme.css`：在 `.theme-light` / `.theme-dark` 上设置的公开 CSS 变量。

升级时改 `manifest.json` 的 `version` 后重新导入，同 id 会替换旧版。
