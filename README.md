# BotForge Plugins

BotForge 插件市场索引仓库。应用内置地址指向本仓库 main 分支的 index.json。

## 目录结构

- index.json：市场索引
- packages/*.bfpack：插件包，zip 格式，包根必须含 manifest.json

## 约定

- manifest.json 位于包根，api 为 2，runtime 为 proot
- index.json 里的 sizeBytes 与 sha256 必须与 packages 下的实际文件一致
- 安装前应用会校验哈希，不匹配则拒绝安装

## 打包

将插件目录压缩为 zip，排除 __pycache__ 与 .pyc，并重新生成 index.json 中对应条目的哈希与大小。
