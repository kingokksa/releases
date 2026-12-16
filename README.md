# releases

这个仓库只存放我自己各项目已经构建好的安装包和版本清单，不包含源码。

- 每个项目用独立标签：`<project>-v<version>`
- 最新版本清单：`projects/<project>/latest.json`
- 全部项目索引：`index.json`
- 安装包附件旁边附有 `SHA256SUMS.txt`

下载或接入更新检查时，以 `latest.json` 里的版本号、下载地址和 sha256 为准。

清单更新方式：在项目里运行 release-publish.py。
