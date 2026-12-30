# ebike_display_fw

显示屏固件（OTA 固件包）发布仓库。同一仓库承载所有客户、所有版本的仪表固件；仓库内只保留本说明文件，固件包不进仓库。

## 下载地址

每个固件版本一个 Release，tag 与固件版本号一致：

```
https://github.com/senhom-tech/ebike_display_fw/releases/download/<固件版本号>/<固件版本号>.bin
```

## 发布规则

- 每个固件版本对应一个 Release，tag 与固件版本号一致，例如 `C101S_AA00001_XKY_02`
- 附件名与版本号一致：`C101S_AA00001_XKY_02.bin`
- 每个版本使用新 tag，不覆盖、不删除历史发行版，保证任意客户的历史版本仍可下载回滚
- 仓库内不存放固件等二进制文件，分发只走 Releases 附件
- 上传后必须到 OTA 索引仓库更新 `ota-index.json`：找到该客户对应条目，把 `items[].latest` 与 `items[].url` 指向新固件，再覆盖发布索引附件；索引不更新，客户端就收不到升级

## 发布流程

1. 准备固件包，文件名必须为 `<固件版本号>.bin`
2. 新建发行版并上传：

```powershell
gh release create C101S_AA00001_XKY_02 "C101S_AA00001_XKY_02.bin" --title "C101S_AA00001_XKY_02" --notes "更新说明"
```

3. 到 OTA 索引仓库更新该客户对应条目：`items[].latest` 改为新版本号，`items[].url` 改为该固件下载地址（GitHub 索引写 GitHub 链接，不得写 Gitee 链接），`size` / `md5` 同步填上
4. 覆盖发布 `ota-index.json` 附件，验证固件地址与索引地址均可下载

## 镜像仓库

- GitHub：<https://github.com/senhom-tech/ebike_display_fw>
- Gitee：<https://gitee.com/senhom-tech/ebike_display_fw>

两个仓库规则一致，仅下载域名与上传方式不同（GitHub 用 `gh` 命令，Gitee 用网页发行版）。
