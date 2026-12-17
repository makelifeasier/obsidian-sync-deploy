# Obsidian 三端同步｜用 Google Drive 同步，把漏传的笔记找出来

[English quick start](#english-quick-start) · [留言 / Feedback](https://github.com/makelifeasier/obsidian-sync-deploy/discussions/1) · [mklfesr@outlook.com](mailto:mklfesr@outlook.com)

**电脑上写好的笔记，手机上少了几篇？** 用 GSync 和 Google Drive 在 Windows、Android、iPhone 或 iPad 之间同步同一份 Obsidian 笔记库。先用一篇测试笔记跑通三端，再同步主库。

[**从第一篇笔记开始同步**](references/sync.md) · [手机上找不到笔记](references/acceptance.md) · [项目主页](https://makelifeasier.github.io/obsidian-sync-deploy/)

同步完成后，可以用附带的脚本对照两份本地副本，按路径和 SHA-256 找出缺失、多余或内容不同的文件。[完整手册](SKILL.md)还包括 Google OAuth 正式发布和 Gemini Helper 跨设备检索配置。

使用 Python 3.11 或更高版本，在仓库根目录运行以下命令。

```bash
python scripts/compare_vaults.py source-vault target-vault
```

默认只显示文件计数和差异数量。可以用 `--approved-manifest` 指定允许同步的路径，用 `--list-paths` 查看差异详情。对比时请使用稳定的副本，并按手册明确排除私人资料。

## English quick start

Set up GSync with Google Drive on Windows, Android and iOS. Back up your vault first. Test with one note on each device before syncing the whole vault.

[Setup guide (Chinese)](https://github.com/makelifeasier/obsidian-sync-deploy/blob/main/references/sync.md) · [All projects](https://makelifeasier.github.io/) · [Leave a message](https://github.com/makelifeasier/obsidian-sync-deploy/discussions/1)
