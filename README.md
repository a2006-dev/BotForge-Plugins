# BotForge 插件市场

BotForge 的扩展包索引。这里只有一份列表，每个插件都在各自的独立仓库里维护，
源码、打包脚本与说明都在那边。

## 客户端怎么用

BotForge 的「插件市场」页读取本仓库的 [`index.json`](index.json)。
列表每项给出插件名、说明、版本与仓库地址；点条目跳到仓库页，按仓库里的说明安装。

## 列表

| 插件 | 说明 | 仓库 |
| --- | --- | --- |
| 群管 | 维护群规则表，对消息文本做命中检查并留痕；受接口限制不能禁言或踢人 | [BotForge-Plugin-DaFeiYu-TTS](https://github.com/a2006-dev/BotForge-Plugin-DaFeiYu-TTS) |

## 提交新插件

1. 新建一个独立仓库，里面放 `manifest.json`、入口脚本、`README.md` 与打包脚本
2. 在本地能打出一个 zip（根目录含 `manifest.json` 的 `.bfpack`）
3. 在本仓库 `index.json` 的 `packages` 数组追加一项，填 `repo` 与 `install` 提示
4. 更新上面这张表
5. 提 PR

插件仓库的清单字段规范见
[BotForge 统一包规范](https://github.com/a2006-dev/BotForge/blob/main/docs/TOOLPKG.md)。

## 免责声明

扩展包以 BotForge 自身权限运行，可以读写本机文件、访问网络。安装前请阅读清单里声明的
权限与风险等级，只安装来源可信的包。本仓库只提供索引，不保证第三方仓库的内容。
