# Monika 大容量软件源

LiveContainer 大容量软件源，100+ 个 iOS 应用，**每 2 天更新一次**。

- 与现有 19 个应用的小源（`asac123/wwww` 的 `apps.json`）完全分开，互不影响。
- 所有应用均来自 GitHub Release 里带 `.ipa` 文件的仓库（跳过 draft / prerelease，版本去 `v` 前缀）。
- 每个应用带 name、bundleIdentifier、version、versionDate、downloadURL（GitHub Release `.ipa` 直链）、localizedDescription（中文一句话）、iconURL（找不到留空，不瞎编）。

## 文件

- `apps-big.json`：软件源主文件（LiveContainer 添加此地址即可订阅）。
- 生成器在 RackNerd VPS：`/root/source-big/generate_apps_big.py` + `repos-big.json`，每 2 天由 cron 自动重新生成 `apps-big.json`。
- 本地副本：`~/workspace/source-big-push/apps-big.json`。

## 类别

模拟器、影音、社交增强、工具、游戏、隐私 / VPN 等。

> 注意：GitHub 上传与同步定时任务由主 agent 负责；本目录只放本地生成结果。
