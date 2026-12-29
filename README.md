# ebike_display_fw

显示屏固件（OTA 固件包）发布仓库。

## 发布规则

- 每个固件版本对应一个 Release，tag 与固件版本号一致，例如 `C101S_AA00001_XKY_02`
- 附件名与版本号一致：`C101S_AA00001_XKY_02.bin`
- 上传命令：

```powershell
gh release create C101S_AA00001_XKY_02 "C101S_AA00001_XKY_02.bin" --title "C101S_AA00001_XKY_02" --notes "更新说明"
```

- 下载地址（写入 `ota-index.json` 的 `items[].url`）：

```
https://github.com/senhom-tech/ebike_display_fw/releases/download/C101S_AA00001_XKY_02/C101S_AA00001_XKY_02.bin
```

- 仓库内不存放固件等二进制文件，分发只走 Releases 附件，避免 git 历史膨胀
- 固件版本号需与 `ota-index.json` 中 `items[].latest` 保持一致，发布后同步更新索引
