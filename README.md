# 卡面替换 · CardFace

> 致敬前作者 **AI丿质子（zhizi42）**：原创「DIY NFC Card / DIY NFC卡面图片」为小米 NFC 卡面替换打下了基础，本项目延续其思路，面向 HyperOS 4 与新版小米智能卡重新实现。
>
> 致敬自动选卡思路作者 **tinelese**：「NFC 卡片控制（NFC-Card-Control）」的场景学习式智能选卡为本模块的自动选卡增强提供了重要参考；其项目按 Apache License 2.0 with Commons Clause 发布，许可与声明见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。

给**小米智能卡**换卡面的 LSPosed 模块，面向 **HyperOS 4 / 小米智能卡 26.10.09.4.f** 重新实现。

不是皮肤包，也不是改系统：卡包用 Glide 加载卡面图时，模块在 URL 进入图片库之前把它换成
`file:///data/data/com.miui.tsmclient/files/images/…`，图片由本应用用 root 拷进卡包私有目录。
卡包本身不需要任何额外权限。

- 自动选卡（场景记忆）：只按真实刷卡记录学习 Wi-Fi / 蓝牙场景与可刷卡的对应关系，哈希后本机保存；同场景自动切换，手动换卡立即覆盖，无信号或无记录时保持小米原生选卡
- 包名：`io.github.wumisc.cardface`
- 版本：4.4.1 (60)
- NFC 读写：内置「NFC」页，支持读取 NDEF 标签信息/记录，也支持写入链接/批量链接、音乐链接、文本/密码、Wi-Fi、联系人、电话、短信、邮件、位置、应用启动
- 界面结构：底部「卡面 / NFC / 设置」液态玻璃悬浮导航栏；原「学习」页并入首页，通过顶部「卡面 / 学习」二级切换进入，展示学习统计、最近场景与一键清除
- 作用域：`com.miui.tsmclient`
- 最低：Android 13 (API 33)，libxposed API 101/102

---

## 为什么旧模块在 HyperOS 4 上不工作

旧版（DIY NFC 卡面 2.4 一类）用 DexKit 按**固定条件**去找钩子点：包名 + `CustomGlideUrl.java`
源文件名 + 某个方法签名。卡包 26.10.09.4.f 里这个类被混淆成 `com.miui.tsmclient.util.o0`，
入口方法变成：

```
static Object i(String)   // 把卡面 URL 包成 GlideUrl；空串则原样返回
```

只要定位规则里带了「返回 String」之类的旧条件，就会得到 0 个结果——模块看起来装上了，
但一个钩子都没挂，卡面自然全是官方样式。

这一版不再依赖混淆后的类名，也不写死方法名：

1. 直接解析 APK 里所有 `classes*.dex`（纯 Kotlin，自带解析器）；
2. 找 **源文件名 = `CustomGlideUrl.java`**、且同时具备
   `static (String) -> Object/String` 和 `getCacheKey()` 的类；
3. 再找 **源文件名 = `RequestManager.java`** 里 `(String) -> RequestBuilder` 的
   `Glide.load(String)`；
4. 定位结果按「APK 大小 + 修改时间」缓存，下次冷启动不再扫 dex。

定位逻辑有 JVM 单测（`TargetFinderTest`），可以直接拿真实卡包 APK 跑，不用装机。

两个进程之间不用 RemotePreferences，而是走卡包私有目录里的三个文件：

| 文件 | 写入方 | 读取方 | 内容 |
| --- | --- | --- | --- |
| `files/cardface/config.json` | App（root 拷贝） | Hook | 开关、映射、黑名单 |
| `files/cardface/seen.json` | Hook | App（root 读取） | 识别到的卡面 URL |
| `files/cardface/status.json` | Hook | App（root 读取） | 挂载点、数量、时间、错误 |

这样 App 拿到的永远是**当前**数据，不会像 RemotePreferences 那样停在绑定瞬间的快照。

## 它到底改了什么

| 位置 | 方法 | 处理 |
| --- | --- | --- |
| 卡包自己的 URL 包装器 | `com.miui.tsmclient.util.o0#i(String)` | 命中映射时返回 `file://…`，否则返回原对象 |
| Glide 请求入口 | `com.bumptech.glide.l#u(String)` | 命中映射时把参数换成 `file://…` |

两条路径覆盖了卡堆、卡详情、门卡列表、卡面选择页；卡包升级后如果方法结构再变，
模块会按结构重新定位，而不是等作者发新版。

## 安装

1. 安装 `CardFace-1.0.0.apk`（首次打开会请求 root，用于读写卡包目录）；
2. LSPosed 里启用「卡面替换」，作用域勾选「小米智能卡」；
3. 强制停止小米智能卡（模块里有一键重启）；
4. 打开小米智能卡，把卡包里的卡面滑一遍；
5. 回到「卡面替换」，列表里会出现识别到的卡面。

## 使用

- 点一张卡面 → 选择图片 → 双指缩放/拖动 → 应用；
- 应用时会把图裁成 **960×606（160:101）**，用 Lanczos3 重采样，再 root 拷进卡包；
- 换完需要重启卡包（弹窗里可以直接重启）；
- 同一张图的 `w270h480` / `w1080h1920` 等尺寸会一起映射，列表缩略图不会残留旧图；
- 「忽略这张卡面」会加入黑名单，不再出现在列表里；
- 「清除全部替换」会把映射和 `cf_*.png` 一起清掉，恢复官方卡面。


## NFC 读写（4.1）

底部「NFC」页提供读取和写入两个模式，使用 Android 标准 `Ndef` / `NdefFormatable` 接口，不需要 root，也不依赖第三方库。

**读取**
- 显示标签 UID、标签类型、容量/已用字节、是否可写、支持技术；
- 解码标准 NDEF 记录：文本、链接、Wi-Fi 配置、联系人 vCard、MIME、外部类型等；
- 非 NDEF 的加密门禁卡/交通卡只能读到芯片 UID 与技术信息，无法解出加密数据。

**写入**
- 链接 / 批量链接：网页、视频、网盘、社交主页等任意 URI；支持一行一个链接写入同一条 NDEF 消息，未写协议时自动补 `https://`；
- 音乐链接：直接粘贴网易云、QQ 音乐、酷狗、汽水等分享文案，自动提取第一个链接写入标签；
- 文本 / 密码：原样写入文本记录，可写密码、账号、备注等内容；
- Wi-Fi：按标准 WSC（`application/vnd.wfa.wsc`）写入 SSID、密码与安全类型，支持 WPA2 / WPA+WPA2 / WPA / WEP / 开放网络；
- 联系人（vCard）、电话、短信、邮件、地图位置、应用启动（标准 AAR 记录）；
- 写入前显示预计字节数与 NTAG 选型提示；写入会覆盖原有内容，写入后自动回读确认；
- 仅支持 NDEF 标签（NTAG213/215/216、MIFARE Ultralight 等），不提供破解、克隆加密卡或写卡锁死。

功能设计参考了开源市场中的 Android NFC 读写项目（如 `romellfudi/FudiNFC`、`nmssalman/kotlin-nfc-sample`、`sajedul-karim/NFC-UTILS`）、NFC Tools 的记录类型划分，以及「NFC 物料」2.2.3 的部分功能分类（音乐链接、批量链接、应用记录等）；本项目基于 Android 官方 NDEF API 独立实现，未复制上述项目的代码或资源。出于安全与兼容性考虑，不提供加密门禁卡/交通卡克隆、MIFARE 扇区 dump 或写卡锁死。

## 自动选卡与学习页（3.1.3）

在模块设置里开启「自动选卡（场景记忆）」后：

1. 在某个有 Wi-Fi 或已连接蓝牙设备的场景下，于小米智能卡/钱包里手动切换并**实际刷卡**一张可刷卡（普通门卡或交通卡，不需要指纹验证且未常驻激活）；
2. 模块在真实刷卡回调 `SmartSelectCardCommunicateUtil#f(CardInfo)` 之后记录「当前场景指纹 → 卡片 AID」，记录的是哈希后的场景指纹，不保存原始 SSID / 蓝牙名，也不上传网络；
3. 下次在同一场景靠近读卡器，小米智能卡走到换卡投递回调 `i5.h#z(CardInfo)` 时，模块把候选卡替换成该场景记住的可刷卡；
4. **手动优先**：在小米智能卡里手动换卡并刷卡后，当前场景记录会立刻被新卡覆盖；
5. **不把激活当成功**：单纯激活卡片不会产生学习记录；没有可区分的 Wi-Fi / 蓝牙信号时不学习、不自动切卡；
6. 没有学习记录的场景完全沿用小米原生选卡；设置里可关闭自动选卡，或「清除自动选卡学习」删除本机记录；
7. 学习表最多保存 60 个场景，超出后淘汰最久未使用的记录；自动选卡依赖小米智能卡原生的智能选卡投递流程，若原生流程没有走到换卡回调则保持原生行为。

**3.1.2 界面更新**：首页新增「智能选卡」状态横幅（显示开关状态与已学习场景数，点击进入学习页）；底部导航改为「卡面 / 学习 / 设置」三栏；「学习」页展示已学习场景数、自动选卡状态、最近更新时间和最近学习记录（场景指纹 → 卡片名、时间），支持关闭自动选卡与一键清除学习记录。

**3.1.3 更新**：底部导航替换为 wumisc/liquid-glass-navbar-api 的液态玻璃悬浮导航栏，支持玻璃折射、拖动跟手和连续胶囊指示器；同时修复卡包 SELinux 限制下无法新建 `auto.json` 的问题，root 预建状态文件并保留原地覆盖回退，学习记录可正常落盘与展示。

实现时借鉴了 [tinelese/NFC-Card-Control](https://github.com/tinelese/NFC-Card-Control) 的以下设计优点：以真实刷卡证据为学习依据、手动选择优先、使用场景指纹并避免把无特征环境硬归类、对学习数据做容量限制且可一键清理；代码为独立实现，未复制其源码。其项目按 Apache License 2.0 with Commons Clause 发布，署名与许可详见 `THIRD_PARTY_NOTICES.md` 与 `licenses/`。

## 权限与边界

- **需要 root**：只有 root 能往 `/data/data/com.miui.tsmclient/files/images/` 写文件；
  LSPosed 本身也意味着设备已 root。
- 只处理**字符串 URL**这条 Glide 路径。系统桌面、超级岛、通知栏里的卡面由 SystemUI
  自己绘制，不在本模块作用域内。
- 图片只存在本机，不上传任何服务器；模块不联网，除了在列表里加载卡面缩略图。
- 卡包升级后如果结构大改，模块会重新扫描；仍失败时看 LSPosed 日志里 `CardFace` 标签，
  或应用内「设置 → 复制诊断信息」。

## 构建

环境：JDK 21、Android SDK Platform 37、Gradle 9.6、AGP 9.4.1、Kotlin 2.4.21。

```bash
export JAVA_HOME=/path/to/jdk21
./gradlew :app:assembleRelease
```

签名配置在 `keystore.properties`（已随工程附带 `cardface.jks`，口令都是 `cardface2026`，
仅用于自用升级；真要发布请换成自己的密钥并妥善保管）。

## 测试

```bash
CARDFACE_TEST_APK=/path/to/小米智能卡_26.10.09.4.f.apk ./gradlew :app:testDebugUnitTest
```

会输出实际定位到的钩子点，例如：

```
slot0 = com.miui.tsmclient.util.o0#i (CustomGlideUrl)
slot1 = com.bumptech.glide.l#u
```

## 目录

```
app/src/main/java/io/github/wumisc/cardface/
├── CardFaceModule.kt      # libxposed 入口
├── xposed/
│   ├── DexScan.kt         # 纯 Kotlin dex 解析
│   ├── TargetFinder.kt    # 结构定位
│   └── HookEngine.kt      # 挂载、替换、URL 采集
├── Store.kt               # UI 状态 + 配置落盘
├── WalletBridge.kt        # App ⇄ 卡包的文件桥（config/seen/status）
├── RootShell.kt           # su 拷贝 / 重启卡包
├── ImagePipeline.kt       # 解码、裁剪、Lanczos3、PNG
├── nfc/NfcCodec.kt        # NDEF 编解码 / Wi-Fi WSC / vCard / 读写标签
└── ui/                    # Miuix + Compose 界面（含 NfcScreen、HomeHub）
```

## 已知限制

- 换图必须重启卡包才会重新走 Glide（Glide 内存/磁盘缓存按模型 key 命中）；
- 首次定位要扫 dex（约 1 秒），之后走缓存；
- 只识别「图片 URL」维度，不解析卡名；列表用缩略图区分，重卡同名时按图片认；
- 超级岛 / 桌面小组件卡面暂不覆盖。

## 状态一直显示「未挂载」怎么查

1.1.0 起模块在注入卡包进程的第一时间就会写 `files/cardface/status.json`（`target=loading`）和 `log.txt`，
所以「有没有被 LSPosed 注入」和「注入了但没找到入口」是两种完全不同的表现：

| 界面表现 | 含义 | 下一步 |
| --- | --- | --- |
| 已接管 2 个图片入口 | 正常 | 去换卡面 |
| 模块已注入卡包，正在定位… | 注入成功，但钩子没挂上 | 等两秒再刷新；仍不行把日志发出来 |
| 一直「读取不到卡包状态」 | root 没给或卡包未安装 | 授予 root |
| 一直「钩子尚未挂上」且日志为空 | 模块没有被注入卡包进程 | 检查 LSPosed 作用域是否勾选小米智能卡、LSPosed 是否支持 libxposed API 102、LSPosed 日志里 CardFace 的报错 |

应用内「诊断信息」现在会带 `log.txt` 的尾部，直接复制即可。

**4.4.1 更新**：修复「已拥有的卡片」一直为 0：卡包首页实际走 `CardInfoManager#getAll(CacheLauncher)` 和单卡 `CardInfo#getCardArt()`，不再只挂 `getLocalCards()`；同时从 `CardInfo.mCardUIInfo` 读取个性化卡面地址，多个入口合并写入 `owned.json`，首页刷新后即可把已持有卡片归到「已拥有的卡片」。

**4.4 更新**：卡面列表拆分为「已拥有的卡片」与「未拥有的卡片」两类：通过卡包本地卡列表 `CardInfoManager#getLocalCards` 采集已拥有卡片及其卡面 URL，写入 `owned.json`；首页已拥有卡片置顶展示，卡面库加载过的未拥有卡面默认收起。修复识别列表时有时无：四个桥接目录中的 `seen.json` 按 URL 数量与更新时间取最全快照，合并本地持久化列表与 LSPosed 日志兜底，只增不减；`seen.json` 写入前先合并磁盘旧记录，不再因临时空文件把卡片清空。

**4.3.1 更新**：底部导航栏恢复项目里的夜店风液态玻璃样式（`AuroraGlassNavBar`，紫红霓虹配色 hue 300）：霓虹光晕、液态能量胶囊、棱镜边、周期扫光与选中火花；底部内容留白同步调整，避免导航栏遮挡列表。

**4.3 更新**：功耗、稳定性与 NFC / 智能选卡优化。`CardFace` 的 3 秒全量 root 轮询改为仅前台 RESUMED 时 15 秒轻量轮询，`prepareDirs`/`pushIntoCardApp`/LSPosed 日志/目录检查降到首次、手动刷新或每 45 秒一次（目录权限每 10 分钟一次）；SharedPreferences 相同状态不再重复落盘。智能选卡增加场景查询 15 秒缓存、无学习记录时跳过 Wi-Fi/蓝牙查询，出行习惯指向的卡不可用时自动回退到场景记录，超过 90 天的场景记录不再自动选卡。NFC 读卡模式只在读取页或点“写入”等待贴卡时开启，退到后台立即关闭，并监听 NFC 开关状态；写入/读取错误改为可读提示（标签过快离开感应区等），读取页支持一键复制全部记录，写入后回读失败会明确提示。

**4.2 更新**：修复 4.1 卡面替换仍不生效的根因：HyperOS 4 下 `restorecon -R` 只改到 `files` 目录本身，`files/cardface` 子目录/文件残留错误 SELinux 类型，卡包进程能列目录却读不到 `config.json`。现在对 `cardface` 整棵目录树显式执行 `chcon --reference=files`（失败回退 `u:object_r:nfc_data_file:s0`），并新增 `/data/adb/cardface`、`/data/local/tmp/cardface` 双共享兜底、钩子启动 `bootstrapFromReadOnly()` 自举配置、打开小米智能卡后进入其 mount namespace 二次同步。同时「卡面已替换」弹窗文案改为“已重启小米智能卡，重新打开卡包即可看到新卡面。”。

**3.1.4 更新**：补挂智能卡进程的 `com.bumptech.glide.k#D0(String)`（RequestBuilder.load）入口，修复刷卡后的桌面通知 / 超级岛图标仍显示旧卡面的问题；此前只挂了 RequestManager.load，通知图标走的是 RequestBuilder，未经过旧钩子。定位缓存升级为 v2，安装后首次启动卡包会自动重新挂载全部三个入口。

**3.1.5 更新**：模块未生效时，顶部状态卡片直接提示“请先打开一次「小米智能卡」”，并提供一键打开按钮，避免卡包进程未启动时误以为模块失效。

**4.0 更新**：整合 3.1.6 的自动选卡“出行习惯”和 3.1.3 起全部卡面修复：恢复卡包目录 SELinux 上下文、配置读取失败强制重读、升级/换图后自动关闭卡包旧进程、诊断日志按时间排序；保留三个图片入口（CustomGlideUrl、RequestManager、RequestBuilder）用于主卡面与刷卡通知/超级岛。versionCode 54，可直接覆盖安装。

**3.1.7 更新**：修复模块升级后小米智能卡旧进程仍运行上一版钩子的问题：打开 CardFace 检测到版本升级会主动关闭卡包旧进程；应用新卡面后也会自动关闭卡包并引导重新打开，不再依赖用户手动点“立即重启”。诊断日志按时间排序并显示真实日志时间，避免把旧进程的 `hooks=3` 当成本次挂载结果。

**3.1.6 更新**：增强自动选卡的学习能力，参考 NFC-Card-Control 的前后行程思路独立实现「出行习惯」：记录真实刷卡的前后卡片顺序、出现次数和时段，重复出现「地铁 → 电动车」这类习惯后，刚刷完地铁再打开卡包会优先预选电动车，即使离开地铁后 Wi-Fi/蓝牙场景已经切走也能衔接；学习页新增「出行习惯」列表和规则说明，最近一次刷卡超过 4 小时或证据打平时不猜，仍保持手动优先。同时修复卡面替换在部分机型上失效的问题：同步目录后恢复卡包 files 树的 SELinux 上下文，钩子读不到配置时会强制重读一次，不再被启动时序卡住。
