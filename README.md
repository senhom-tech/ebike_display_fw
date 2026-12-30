# ebike_display_fw

显示屏固件（OTA 固件包）发布仓库。仓库内只保留本说明文件，固件包不进仓库。

## 下载地址

每个固件版本一个 Release，tag 与固件版本号一致：

```
https://github.com/senhom-tech/ebike_display_fw/releases/download/<固件版本号>/<固件版本号>.bin
```

## 发布规则

- 每个固件版本对应一个 Release，tag 与固件版本号一致，例如 `C101S_AA00001_XKY_02`
- 附件名与版本号一致：`C101S_AA00001_XKY_02.bin`
- 每个版本使用新 tag，不复用旧发行版，保证历史版本仍可下载回滚
- 仓库内不存放固件等二进制文件，分发只走 Releases 附件
- 发布后把下载地址写入 `ota-index.json` 的 `items[].url`，版本号需与 `items[].latest` 一致

## 发布流程

1. 准备固件包，文件名必须为 `<固件版本号>.bin`
2. 新建发行版并上传：

```powershell
gh release create C101S_AA00001_XKY_02 "C101S_AA00001_XKY_02.bin" --title "C101S_AA00001_XKY_02" --notes "更新说明"
```

3. 更新 `ota-index.json` 中 `items[].latest` 与 `items[].url`，再覆盖发布索引附件

## 镜像仓库

- GitHub：<https://github.com/senhom-tech/ebike_display_fw>
- Gitee：<https://gitee.com/senhom-tech/ebike_display_fw>

两个仓库规则一致，仅下载域名与上传方式不同（GitHub 用 `gh` 命令，Gitee 用网页发行版）。
