# BotForge 插件市场

BotForge 的插件索引仓库。应用内置地址指向本仓库 `main` 分支的 `index.json`，
在 App 的「插件 → 市场」里即可浏览与安装。

## 插件一览

| 插件 | ID | 版本 | 作用域 | 说明 | 指令 |
| --- | --- | --- | --- | --- | --- |
| 去 AI 味 | `botforge-detone` | 1.0.0 | 私聊 + 群聊 | 对一段中文文本做去 AI 味处理：按数据化规则清单统计命中项与总分，只改被判定为 AI 味的部分，输出改写文本与问题清单。 | `/去味 文本` `/查味 文本` |
| 表情包 | `botforge-meme` | 1.1.0 | 私聊 + 群聊 | 本地表情包库：扫描目录建索引、按标签检索。按心情直接发图——说「无语」「开心」「生气」等，插件挑一条匹配命名的图并当场发出，不用先检索再调工具。 | `/表情发 [心情]` `/表情 <关键词>` `/表情随机 [标签]` `/表情索引 [目录]` `/表情标签 <文件名> <标签1,标签2>` `/表情状态` |
| 分段发送 | `botforge-split` | 1.0.0 | 私聊 + 群聊 | 把一段长文本按句子切成若干段，依次发到当前会话，段间留出自然的间隔。没有可用会话时只打印切分结果。 | `/分段 [每段字数] 要说的话` `/split [每段字数] text` |
| 天气 | `botforge-weather` | 1.0.0 | 私聊 + 群聊 | 查某个城市现在和未来三天的天气。城市名走 Open-Meteo 的地理编码，天气取同一家，不需要填任何密钥。 | `/weather 城市` `/天气 城市` |
| 设备信息 | `botforge-device` | 1.0.0 | 私聊 + 群聊 | 读取当前手机的机型、系统版本、CPU 架构、内存与存储占用、开机时长等真实信息，数据来自应用侧而非容器内的虚拟环境。 | `/设备` `/设备详情` |
| 时间 | `botforge-clock` | 1.0.0 | 私聊 + 群聊 | 读取当前日期时间、星期与时区，支持计算距离某个时刻还有多久。时间取应用侧系统时钟，不受容器时区影响。 | `/现在` `/时差 18:00` `/时间戳` |
| 位置 | `botforge-locale` | 1.0.0 | 仅私聊 | 读取手机当前所在位置，可反查成中文地名或直接返回坐标。定位由应用侧获取，需要系统定位权限。 | `/位置` `/坐标` |

共 7 个插件。

## 安装

1. 打开 BotForge，进入「插件」。
2. 切到「市场」页签，下拉刷新即可看到上表。
3. 点插件进详情页，按「安装」下载 `.bfpack` 并导入。

也可以直接下载 `packages/<id>.bfpack` 后从本地导入。安装前应用会校验 `sha256`，
不匹配则拒绝安装。

## 运行要求

- 插件运行在 App 内置的 proot Linux 环境里，需要先装好终端运行时。
- `manifest.json` 位于包根，`api` 为 2，`runtime` 为 `proot`。
- 「设备信息」「时间」「位置」通过 App 侧的 `device.info` / `device.time` /
  `device.location` 桥接取真实数据，不依赖容器环境；「位置」还需系统定位权限，
  未授权时会如实报错而不是编造。

## 插件联动

装有 BotForge 1.10.0 及以上版本时，插件可以通过桥接调用另一个插件：

```sh
. "$BF_BRIDGE_SH"
bf_call plugin.invoke '{"package":"botforge-clock","command":"现在"}'
```

`packages` 用插件 ID，`command` 用该插件 manifest 里的命令名（不带斜杠）。
递归层级上限为 3，超出会直接报错。

## 提交插件

想让自己的插件上架，走 Pull Request，不需要仓库写权限。

1. **Fork** 本仓库，在你自己的分支上改。
2. 把插件目录压缩成 `.bfpack`（zip 格式，包根直接是 `manifest.json`，不要多套一层文件夹），
   放到 `packages/<插件 id>.bfpack`。
3. 在 `index.json` 的 `packages` 数组里追加一条，字段照现有条目填：

```json
{
  "id": "your-plugin-id",
  "name": "插件名",
  "version": "1.0.0",
  "author": "你的名字",
  "description": "一句话说清它做什么",
  "homepage": "https://github.com/you/your-plugin",
  "download": "https://raw.githubusercontent.com/a2006-dev/BotForge-Plugins/main/packages/your-plugin-id.bfpack",
  "sizeBytes": 12345,
  "sha256": "包的 sha256",
  "tags": ["标签"],
  "permissions": []
}
```

`sizeBytes` 与 `sha256` 必须和你要提交的 `.bfpack` 完全一致，App 安装前会校验，
对不上会直接拒绝安装。

4. 发起 PR，说明插件做什么、需要哪些权限、怎么触发。

**审核以这几点为准：**

- `manifest.json` 里 `api` 为 2、`runtime` 为 `proot`，`entry` 指向的文件真实存在
- 声明的 `permissions` 与插件实际行为相符，能少声明就少声明
- 不读取与本插件功能无关的文件，不把用户数据外传
- 报错时说人话：没权限就说没权限，别编造结果
- 插件自身能跑通一遍，PR 里贴一下实际输出

合并后即可在 App 的「插件市场」里看到并安装。

## 目录结构

- `index.json`：市场索引，App 按此渲染列表。
- `packages/*.bfpack`：插件包，zip 格式，包根必须含 `manifest.json`。

## 打包

将插件目录压缩为 zip，排除 `__pycache__` 与 `.pyc`，
再重新生成 `index.json` 中该条目的 `sizeBytes` 与 `sha256`。
