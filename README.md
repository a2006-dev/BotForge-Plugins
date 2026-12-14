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

## 一句话原则：插件是能力，不是嘴

BotForge 是 harness：模型是唯一说话的一方，框架负责执行动作、提供事实、守住权限。

插件要按这个前提写：

- **不要做「命中关键词 → 回固定文案」的旁路。** 用户说「加微信」时，插件不该自己回一句写死的提示，
  而应该把判断结果交给模型，让模型按当下语境和人设去说。
- 插件负责的是**动作和事实**：查到了什么、改了什么、失败了为什么失败。
  至于怎么措辞，那是模型的事。
- 因此插件的输出尽量是**结构化事实**（谁、命中什么规则、做了什么、结果如何），
  而不是一整句面向用户的话。群管插件就是这么写的：它输出「小明 第 1 次命中：辱骂·脏话」，
  由模型决定怎么提醒这个人。
- 唯一例外是**必须即时、且不能经过模型的场景**（例如撤回后立刻补一条说明，避免用户看到消息凭空消失）。
  这类情况在 README 里写清理由。

这条原则决定了下面所有规范：配置项要能被 AI 读到和改到，错误要说清原因，能力要能被发现。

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

## 清单：让框架和 AI 都能读懂你

`manifest.json` 不只是给安装器看的，它同时是**给模型的能力说明书**。写清楚，模型才能用对。

```json
{
  "id": "botforge-example",
  "name": "示例插件",
  "version": "1.0.0",
  "api": 2,
  "runtime": "android_sh",
  "category": "tool",
  "description": "一句话说清它做什么，以及它不改什么",
  "permissions": ["sensitive_data"],
  "events": [{ "event": "group.message", "entry": "hook.sh", "timeout": 60 }],
  "commands": [],
  "config": [
    {
      "name": "TIP",
      "label": "提示语",
      "type": "text",
      "default": "",
      "hint": "留空则不提示。占位符 {user} {reason}"
    }
  ]
}
```

### category

和 LLBot 一样用固定分类，不要自创：`chat`（消息互动）、`tool`（工具）、
`service`（依赖组件）、`protocol`（协议端）、`adapter`（适配器）、`theme`（主题）、`other`。
未知值会被归入 `other`。

### config：每一项都要能被 AI 改

这是 harness 的关键。用户在界面上能改的，AI 也必须能改 —— 否则「直接跟 AI 说」就是句空话。

`config` 里每一项都会：

1. 在 App 的插件详情页渲染成输入控件；
2. 以 `BF_CFG_<NAME>` 注入给脚本；
3. **出现在 `list_plugin_config` 的结果里，并可通过 `set_plugin_config` 修改**（限主人）。

所以：

- 凡是行为上的可调项，都要声明成 `config`，**不要写死在脚本里**。
- `hint` 要写清取值范围和单位（`秒`、`毫秒`、`留空表示…`），模型据此判断怎么改。
- 类型用对：`boolean` / `number` / `text` / `select`（`select` 必须给 `options`）。
- **需要「选一个模型」时不要自己造字段让用户填地址和 Key**，用 `"type": "select"` +
  `"source": "models"`，框架会把 App 里已配置的模型列出来，选中后自动注入
  `BF_MODEL_BASE_URL` / `BF_MODEL_API_KEY` / `BF_MODEL_NAME_IN_API`：

```json
{
  "name": "LLM_PICK",
  "label": "用哪个模型",
  "type": "select",
  "source": "models",
  "hint": "从 BotForge 已配置的模型里选，地址和密钥会自动带过来"
}
```

`BF_MODELS` 里有全部模型的 id/名字/模型名（不含密钥），可用于展示；
完整凭据只注入被选中的那一个，不把全部密钥摊给脚本。

### commands：给 AI 的调用入口，不是给用户的斜杠

`commands` 声明的是**模型可以调用的能力**（通过 `run_plugin`），
不是让用户敲 `/xxx`。BotForge 已经关闭了用户侧斜杠入口 ——
用户打 `/任意文字` 不会触发插件。

所以：

- `commands` 照常声明，`description` 写成「做什么、什么时候该用」，模型靠它选能力。
- 不需要写 `usage` 里的斜杠形式，它不再展示给用户。
- 不要把插件设计成「必须敲命令才有功能」。事件钩子 + 自然语言调用才是主路径。

### 可选能力：先检查，再调用

和 LLBot 的「标准方法均为可选，调用前检查」一个道理：BotForge 的动作不是每个都一定可用。

- 群管类动作要求机器人是管理员；昵称接口是内邀能力，未开放时返回 11253。
- 调用前先判断前置条件，或者**接受失败并如实说明原因**，不要假设一定成功。
- 失败时输出「为什么失败 + 怎么才能成功」，这条信息会进到模型的上下文里，
  模型据此向用户解释。含糊的 `error` 会让模型只能编。

```sh
# 好：说清卡在哪
if ! bf_call2 group.mute_name '{"names":"小明","seconds":600}'; then
  echo "禁言失败：机器人可能不是管理员，或者这个名字在群里查不到"
fi
```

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
往当前会话发内容：

```sh
bf_call reply.image '{"path":"/sdcard/Pictures/表情包/开心.png"}'
```

**但注意上面那条原则**：`reply.text` 发的是你自己写死的话。
除非是「必须即时、不能经过模型」的场景，否则应该把结果作为钩子输出返回，
让模型去说。

两条路径的权限差别：

- **插件之间互相调用**（`plugin.invoke`）不经过插件白名单检查，插件内部的联动总能走通。
- **模型主动调用插件**（`run_plugin`）要过白名单：私聊要求你在白名单里，群聊还要求
  群插件已开启、群在白名单里，并且发话人是管理员或所有者。

## 事件钩子（群消息）

`manifest.json` 可以声明 `events`：不是等用户敲指令，而是每条群消息都调一次脚本：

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
| `BF_USER_NAME` | 触发者的称呼：备注优先，其次 QQ 昵称，都没有才是「成员+尾号」。**提示语一律用它，不要拼 `BF_USER`** |
| `BF_SCENE` | `group` 或 `c2c` |
| `BF_BOT_ID` | 机器人 appId |
| `BF_BOT_NAME` | 机器人名字 |
| `BF_FRAMEWORK` | 框架自描述 JSON：动作清单、参数边界、副作用、事件字段 |
| `BF_CONTRACT_VERSION` | 契约版本号 |
| `BF_MODELS` | 已配置模型的 id/名字/模型名（不含密钥） |
| `BF_MODEL_*` | 插件选中的那个模型的地址、密钥、模型名、超时 |

必须知道的几点：

- 钩子在独立后台线程上串行执行，不堵收消息；积压超过 32 条会丢弃并记日志。
  脚本里可以放网络请求，但别写死循环。
- 只有过「允许的插件」白名单的群才会触发：插件总开关要开、群在白名单、该群允许了本插件。
- 插件自己发出的消息也会回流成 `group.message`。发提示语时要能认出自己，否则会自触发。
- 撤回受 QQ 限制：仅 2 分钟内、且机器人是管理员。撤回后再拿被撤回的消息做引用回复容易失败，
  提示语建议带 `"quote":"false"`：

```sh
bf_call reply.text '{"text":"已处理","quote":"false"}'
```

- 要私聊告知当事人，用 `"target":"private"`。
- `timeout` 上限 120 秒，够一次模型往返；模型慢就简化规则，不要靠加大超时硬撑。

### 输出怎么给模型

钩子的 **stdout 就是事实**。框架会把它作为「本轮刚发生的事」交给模型，
模型据此组织回复。所以：

- 输出**事实**，不要输出**台词**：`小明 第1次命中：辱骂·脏话` 而不是 `小明 你骂人了，已禁言！`
- 一行一件事，用短句。模型会自己把它揉进自然回复。
- 没有命中就什么都不要输出。空输出表示「这一条没问题」，模型照常处理消息。
- 需要多步操作时，把每一步的结果都写出来（成功/失败/原因），别只写最后一步。

### 不要把人话换成 openid

用户和模型只会说名字，不会说 openid。框架为此提供三个东西：

- `BF_USER_NAME`：当前触发者的称呼，直接用。
- `member.find`：按名字查成员，返回 openid 与称呼。
- `group.mute_name` / `group.kick_name`：按名字禁言、踢人，不用自己解析 openid。

昵称来自 QQ 的「获取群成员列表」接口，它返回 `username`。**这个接口目前是内邀能力**，
机器人没被开放时调用会返回 11253，此时 `BF_USER_NAME` 退回「成员+尾号」。所以：

- 提示语永远用 `BF_USER_NAME`，不要用 `BF_USER`，否则群里会看到一串 32 位哈希。
- 按名字操作要接受「查不到」这个结果，查不到就说明原因，不要拿相似的名字凑数。
- 重名时框架会失败并列出候选，不要替用户挑一个 —— 禁言和踢人不可撤销。

```sh
# 推荐写法：只输出事实
echo "$BF_USER_NAME 第 ${count} 次命中：$reason"

# 按名字禁言，不用自己查 openid
bf_call2 group.mute_name '{"names":"小明","seconds":600}'
```

「群管」就是按这套写的，可以直接把它的 `hook.sh` 当模板。

## 和 LLBot 的对应关系

如果你写过 LLBot 插件，下面是概念对照：

| LLBot | BotForge | 说明 |
| --- | --- | --- |
| `llbot` 字段 | `manifest.json` | 都是自描述清单，安装器和界面都读它 |
| `category` 枚举 | `category` 枚举 | 用同一套分类名，别自创 |
| `bot.features` 能力声明 + 自动降级 | `BF_FRAMEWORK` 契约 + 失败如实报错 | BotForge 不做元素降级，但要求失败说清原因 |
| 可选管理方法，调用前检查 | 可选动作，失败给原因 | 都要求先判断前置条件 |
| `bot.internal` 平台原生接口 | 桥接动作（`group.*` 等） | 都是「标准能力不够时的逃生口」 |
| WebUI 配置面板 | `config` + `list/set_plugin_config` | BotForge 额外要求 AI 也能改同一份配置 |
| 指令（`ctx.command`） | `commands` + `run_plugin` | BotForge 的 commands 只给 AI 调用，不给用户敲 |

**最大差别**：LLBot 插件常常自己回消息（`session.send`），BotForge 要求把事实交回模型。
这不是限制，而是为了避免同一个机器人有两套说话风格。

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