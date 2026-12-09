# BotForge 插件市场

BotForge 的插件索引仓库。应用内置地址指向本仓库 `main` 分支的 `index.json`，
在 App 的「插件 → 市场」里即可浏览与安装。

## 插件一览

| 插件 | ID | 版本 | 运行时 | 作用域 | 说明 | 指令 |
| --- | --- | --- | --- | --- | --- | --- |
| 去 AI 味 | `botforge-detone` | 1.0.0 | `proot` | 私聊 + 群聊 | 对一段中文文本做去 AI 味处理：按数据化规则清单统计命中项与总分，只改被判定为 AI 味的部分，输出改写文本与问题清单。 | `/去味 文本` `/查味 文本` |
| 表情包 | `botforge-meme` | 1.2.1 | `android_sh` | 私聊 + 群聊 | 本地表情包库：扫描目录建索引、按标签检索、随机取图并避开最近用过的。目录会自动探测常见位置，纯 shell 实现，不依赖 python3 与 proot。 | `/表情 <关键词>` `/表情发 [心情]` `/表情随机 [标签]` `/表情索引 [目录]` `/表情标签 <文件名> <标签1,标签2>` `/表情状态` |
| 心情 | `botforge-mood` | 1.0.0 | `android_sh` | 私聊 + 群聊 | 记录 AI 此刻的心情，并按这个心情当场发一张表情包。挑图交给「表情包」插件，复用它的索引与避让逻辑；本插件只存心情、只负责发送。 | `/心情 <心情词>` `/心情词` `/心情状态` `/心情记录` |
| 分段发送 | `botforge-split` | 1.1.0 | `android_sh` | 私聊 + 群聊 | 把一段长文本按句子切成若干段，依次发到当前会话，段间留出自然的间隔。没有可用会话时只打印切分结果。 | `/分段 [每段字数] 要说的话` `/split [每段字数] text` |
| 天气 | `botforge-weather` | 1.1.0 | `proot` | 私聊 + 群聊 | 查某个城市现在和未来三天的天气。城市名走 Open-Meteo 的地理编码，天气取同一家，不需要填任何密钥。 | `/weather 城市` `/天气 城市` |
| 设备信息 | `botforge-device` | 1.1.1 | `android_sh` | 私聊 + 群聊 | 读取当前手机的机型、系统版本、CPU 架构、内存与存储占用、开机时长等真实信息，数据来自应用侧而非容器内的虚拟环境。 | `/设备` `/设备详情` |
| 时间 | `botforge-clock` | 1.1.0 | `proot` | 私聊 + 群聊 | 读取当前日期时间、星期与时区，支持计算距离某个时刻还有多久。时间取应用侧系统时钟，不受容器时区影响。 | `/现在` `/时差 18:00` `/时间戳` |
| 位置 | `botforge-locale` | 1.1.0 | `proot` | 仅私聊 | 读取手机当前所在位置，可反查成中文地名或直接返回坐标。定位由应用侧获取，需要系统定位权限。 | `/位置` `/坐标` |
| 群管 | `botforge-guard` | 1.1.0 | `android_sh` | 仅群聊 | 每条群消息自动审核：刷屏按窗口计数随机禁言；文本命中本地关键词或大模型判定就撤回，按警告次数升级禁言、踢出。关键词、提示词、阈值与文案全部可配。需要 1.15.0 及以上。 | `/guard` `/guard-test <文本>` `/guard-reset` |
| 入群欢迎 | `botforge-welcome` | 1.0.0 | `android_sh` | 仅群聊 | 新成员入群时自动发欢迎语并 @ 对方。欢迎词可自定义，写 `{at}` 的位置会换成对新人的 @，不写就自动补在开头；可关闭 @ 或延迟发送。需要 1.16.0 及以上。 | `/welcome` |

共 10 个插件。上表的版本、运行时与各 `manifest.json` 一致，`index.json` 的
`sizeBytes` / `sha256` 与本目录下的 `.bfpack` 逐字节对应。

## 安装

1. 打开 BotForge，进入「插件」。
2. 切到「市场」页签，下拉刷新即可看到上表。
3. 点插件进详情页，按「安装」下载 `.bfpack` 并导入。

也可以直接下载 `packages/<id>.bfpack` 后从本地导入。安装前应用会校验 `sha256`，
不匹配则拒绝安装。

市场页在已安装时显示的是**已装版本**，不是市场版本，判断有没有更新请看上表的版本列。

## 运行要求

`manifest.json` 位于包根，`api` 为 2。`runtime` 有两种，按插件实际需要选：

**`android_sh`** —— 直接跑 `/system/bin/sh`。不需要任何终端环境，装上就能用，
启动快，看到的就是手机真实路径。凡是 shell 能做完的事都该选这个。

**`proot`** —— 跑在 App 内置的 Linux 容器里。需要先在 设置 → 终端环境 完成初始化，
且容器能正常拉起（二进制与运行时库齐全）。只有确实需要 Linux 用户态或容器内的
包管理器时才用。

这两者有个实际差别，排查问题时很有用：**容器起不来时，`proot` 的插件会全部报
「会话启动失败」，而 `android_sh` 的不受影响**。所以哪个插件能用、哪个不能用，
可以直接判断问题出在容器还是插件本身。

「设备信息」「时间」「位置」通过 App 侧的 `device.info` / `device.time` /
`device.location` 桥接取真实数据，不依赖容器环境；「位置」还需系统定位权限，
未授权时会如实报错而不是编造。

## 插件联动

装有 BotForge 1.10.0 及以上版本时，插件可以通过桥接调用另一个插件：

```sh
. "$BF_BRIDGE_SH"
bf_call plugin.invoke '{"package":"botforge-meme","command":"表情发","args":"开心"}'
```

`package` 用插件 ID，`command` 用该插件 manifest 里的命令名（不带斜杠），
`args` 是空格分隔的参数字符串。递归层级上限为 3，超出会直接报错。

「心情」就是按这个方式工作的：它自己不做选图，把心情词转手给「表情包」的
`表情发`，从输出里取绝对路径，再自己发出去。这样索引、标签、最近使用避让
都只有一份实现。

桥接还提供 `reply.image`、`reply.text`、`reply.card` 等动作，用于在脚本里直接
往当前会话发内容，不经过模型转述：

```sh
bf_call reply.image '{"path":"/sdcard/Pictures/表情包/开心.png"}'
```

这与「模型调用工具」是两条不同的路径，区别在于权限：

- **插件之间互相调用**（`plugin.invoke`）不经过插件白名单检查，插件内部的联动总能走通。
- **模型主动调用插件**（`run_plugin`）要过白名单：私聊要求你在白名单里，群聊还要求
  群插件已开启、群在白名单里，并且发话人是管理员或所有者。群里的普通成员触发不了。

也就是说，「心情」这类由模型主动发起的调用，**在群聊里目前只有管理员和所有者能用**。

## 事件钩子（群消息）

BotForge 1.15.0 起，`plugin.json` 可以声明 `events`：不是等用户敲指令，而是每条群消息都调一次脚本。写法：

```json
{
  "events": [
    { "event": "group.message", "entry": "hook.sh", "timeout": 60 }
  ]
}
```

脚本会多拿到这些环境变量，其余和普通指令一致（`BF_PLUGIN_DIR`、`BF_CFG_*`、`BF_BRIDGE_SH` 都在）：

| 变量 | 内容 |
| --- | --- |
| `BF_EVENT` | 事件名：`group.message` 或 `group.member.add` |
| `BF_TEXT` | 消息正文，纯图片消息为空 |
| `BF_MSG_ID` | 消息 ID；`group.recall` 不传 `message_id` 时默认撤回它 |
| `BF_GROUP` | 群 openid |
| `BF_USER` | 发送者 openid |
| `BF_IMAGES` | 图片地址，空格分隔，无图时为空 |
| `BF_IMAGE_COUNT` | 图片数量 |

必须知道的几点：

- 钩子在独立后台线程上串行执行，不堵收消息；积压超过 32 条会丢弃并记日志。脚本里可以放网络请求，但别写死循环。
- 只有过「允许的插件」白名单的群才会触发：插件总开关要开、群在白名单、该群允许了本插件。
- 插件自己发出的消息也会回流成 `group.message`。发提示语时要能认出自己，否则会自触发。
- 撤回受 QQ 限制：仅 2 分钟内、且机器人是管理员。撤回后再拿被撤回的消息做引用回复容易失败，提示语建议带 `"quote":"false"`：

```sh
bf_call reply.text '{"text":"已处理","quote":"false"}'
```

- 要私聊告知当事人，用 `"target":"private"`。
- `timeout` 上限 120 秒，够一次模型往返；模型慢就简化规则，不要靠加大超时硬撑。

「群管」就是按这套写的，可以直接把它的 `hook.sh` 当模板。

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
对不上会直接拒绝安装。**更新已有插件时，这两项必须跟着重新生成** —— 只换 `.bfpack`
不改 `index.json`，用户点安装会直接失败。

4. 发起 PR，说明插件做什么、需要哪些权限、怎么触发。

**审核以这几点为准：**

- `manifest.json` 里 `api` 为 2，`entry` 指向的文件真实存在
- `runtime` 选得合理：shell 能完成的不要用 `proot`，理由见上面的「运行要求」
- 声明的 `permissions` 与插件实际行为相符，能少声明就少声明
- 不读取与本插件功能无关的文件，不把用户数据外传
- 报错时说人话：没权限就说没权限，别编造结果
- 插件自身能跑通一遍，PR 里贴一下实际输出

合并后即可在 App 的「插件市场」里看到并安装。

## 目录结构

- `index.json`：市场索引，App 按此渲染列表。
- `packages/*.bfpack`：插件包，zip 格式，包根必须含 `manifest.json`。

## 打包与更新

把插件目录压成 zip，包根只放 `manifest.json` 与入口脚本，不要带 `data/`
（运行时生成）和临时文件：

```sh
python3 - <<'EOF'
import zipfile, hashlib
files = ['manifest.json', 'main.sh']
with zipfile.ZipFile('out.bfpack', 'w', zipfile.ZIP_DEFLATED) as z:
    for f in files:
        z.write(f, f)
d = open('out.bfpack', 'rb').read()
print(len(d), hashlib.sha256(d).hexdigest())
EOF
```

然后把 `index.json` 里该条目的 `version`、`sizeBytes`、`sha256` 一起更新。
三项任一对不上，安装都会被拒绝。

发布前用这段脚本自查一遍，能直接看出索引和实际包哪里不一致：

```sh
cd /path/to/BotForge-Plugins
python3 - <<'EOF'
import json, hashlib, zipfile
for p in json.load(open('index.json'))['packages']:
    f = 'packages/%s.bfpack' % p['id']
    d = open(f, 'rb').read()
    m = json.loads(zipfile.ZipFile(f).read('manifest.json'))
    bad = []
    if m['version'] != p['version']:
        bad.append('版本 %s≠%s' % (p['version'], m['version']))
    if len(d) != p['sizeBytes']:
        bad.append('大小 %d≠%d' % (p['sizeBytes'], len(d)))
    if hashlib.sha256(d).hexdigest() != p['sha256']:
        bad.append('sha256 不符')
    print('%-20s %s' % (p['id'], '；'.join(bad) if bad else 'OK'))
EOF
```