# WakaTime 主页统计配置

`Waka Readme` 每天定时运行，也可以在 Actions 页面手动运行。

在本仓库的 **Settings → Secrets and variables → Actions → New repository secret** 中添加：

| Secret 名称 | 内容 |
| --- | --- |
| `WAKATIME_API_KEY` | 从 <https://wakatime.com/settings/api-key> 获取的个人 WakaTime API Key。 |
| `GH_TOKEN` | 用于读取个人统计的 GitHub personal access token。按 [waka-readme-stats 官方说明](https://github.com/anmol098/waka-readme-stats#pre-requisites)，配置 `repo` 和 `user` 权限；该令牌可读取私有仓库，仅将其保存为 Actions secret。 |

README 的提交使用工作流自动提供的 `GITHUB_TOKEN`，更新任务已配置 `contents: write`。

缺少任一 secret 时，工作流会在运行摘要中说明缺失项，并跳过统计更新，不改动主页。补齐后手动运行 **Waka Readme → Run workflow** 即可开始更新。

`readme.md` 中的 `<!--START_SECTION:waka-->` 和 `<!--END_SECTION:waka-->` 是统计内容插入位置，请保留。
