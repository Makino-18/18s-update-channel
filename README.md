# 18s 更新通道

十八工具箱自动更新器的发布仓库：`index.json` + `manifest-*.json` + `blobs/`。
由 `18s-publish.exe publish` 生成，不要手改文件内容。

- `index.json`：每个通道当前指向哪个 build 与清单
- `manifest-basic-<build>.json`：该版本的完整文件清单（路径 + SHA-256 + 大小）
- `blobs/<sha256>.bin`：内容寻址的文件本体，同一内容只存一份，历史版本共用

Pages 托管根目录就是这个仓库根。