<p align="center">
  <img src="icons/dsh-service-portal-64.png" width="64" alt="dsh-service-portal" />
</p>

<h1 align="center">dsh-service-portal</h1>

<p align="center"><b>一个随机域名 + 一个随机口令，把本机的服务按需对外开放。</b></p>

<p align="center">
  <a href="README.en.md">English</a> ·
  <a href="#安装">安装</a> ·
  <a href="#工作原理">工作原理</a> ·
  <a href="#在设置里管理节点">节点管理</a> ·
  <a href="CHANGELOG.md">更新日志</a> ·
  <a href="https://github.com/dingminhua/dsh-service-portal/issues">问题反馈</a>
</p>

<p align="center">
  <a href="https://www.npmjs.com/package/dsh-service-portal"><img src="https://img.shields.io/npm/v/dsh-service-portal?style=flat-square&label=npm&color=cb3837" alt="npm version"></a>
  <a href="https://www.npmjs.com/package/dsh-service-portal"><img src="https://img.shields.io/npm/d18m/dsh-service-portal?style=flat-square&label=downloads&color=cb3837" alt="npm downloads"></a>
  <a href="LICENSE"><img src="https://img.shields.io/github/license/dingminhua/dsh-service-portal?style=flat-square" alt="MIT license"></a>
  <a href="https://github.com/dingminhua/dsh-service-portal/stargazers"><img src="https://img.shields.io/github/stars/dingminhua/dsh-service-portal?style=flat-square" alt="GitHub stars"></a>
</p>

**dsh-service-portal（对外服务门户）** 是一个 [DeepSeek Harness (DSH)](https://github.com/deepseek-ai/deepseek-harness) 插件。
它把**任意本机服务**按需暴露到外网：`cloudflared` 建一个**随机域名**，一道**口令登录**
（只需口令，没有账号）守住入口，设置页一键开关并显示连接与口令。

它最初长在 `ld-rl-poker` 里（为了把训练配置台/模型查看台放到外网），但门户本身与德州扑克无关——
**任何本地服务**都能用同一套「一个域名 + 一个口令 + 按需挂载」。

## 功能特性

- **装好即用，不用先点开关** —— 插件加载后门户自动起来（**只开内网**，不会自动把本机
  服务挂到公网）。打开设置页就能看到内网地址和二维码，扫一下就进。
  外网暴露必须由你显式点「开启公网访问」。
- **记得你上次的选择** —— 点过「停止门户」，下次打开 DSH 就不再自动启动它；点过
  「启动」，下次打开照旧自动启动（**仍然只开内网，公网永远是手动开**）。
  也就是"默认开着，之后跟着你走"：它写回插件配置的 `autoStart`，可以在配置里手改，
  与点按钮等效。设置页会明说当前是哪一种，不让你猜。
- **设置页就是 dsh-pocket 那个形态** —— 局域网、公网两个区块，各自带开关 + 二维码 +
  地址 + 访问密码行 + 高级（手动选地址）。
- **节点管理就在设置页里**（设置 → 左侧导航「对外服务门户」）—— 添加节点（名称 / 对外路径 / 本机端口 / 备注）、
  **开放 / 屏蔽**（路由闸门）、编辑、删除，以及每个节点的**两个访问入口**：
  「内网访问」（走局域网地址）与「公网访问」（走隧道地址）。
  两者**各自按自己的开关判断能否点击** —— 关掉局域网后内网按钮变灰、公网照常可用；
  没开公网时公网按钮变灰，并写明"先点「开启公网访问」"。
  **不用改配置文件、不用重启**。
- **只管路由，不管启停** —— 「屏蔽」只表示门户不再把这条路由转过去，
  **不会**停止上游程序；上游由你自己的方式启动（插件不猜它的启动命令）。
- **自带门户网页（只读）** —— 扫码打开的是**测试页 + 引导页**：
  列出已发布的节点，每个节点有「访问」（打开它）和「测试」
  （**就地**探一次通不通并把结论写在卡片里，不用跳走）：
  - 「通了：HTTP 200」= 门户转发成功且上游有响应；
  - 「不通：HTTP 502 … 请用它自己的方式启动那个程序」= 上游没起；
  - 「上游有响应，但它自己返回了 HTTP 502」= 上游在线、是它内部出错。
    最后这条必须和上一条**分开说** —— 状态码一样，把上游自己的错报成
    「没启动」会让人去启动一个本来就在跑的程序。
  **没有任何设置功能** —— 要改配置请到 DSH **设置 → 对外服务门户**。
- **内网 + 外网两种访问** —— 同一张页面，两条入口：
  - 内网（`http://192.168.x.x:8899`）默认**免密**，同一 WiFi 下手机/平板直接打开。
    可开「局域网访问密码」，也可以直接关掉整个局域网访问；
    关掉后内网请求**直接 403**（一张说明页，不是登录页 —— 手机那边不是决策者，
    看到的是「请到电脑上开启」），公网与本机不受影响；
  - 外网（`https://<随机>.trycloudflare.com`）**必须口令**，人在外面也能用。
    每次开启要先用**勾选式免责声明**确认一次（服务端也校验，防绕过前端直接打接口）。
  - 两个开关**改完立即生效**，不用重启门户（重启会换掉隧道域名，代价太大）。
  - **本机访问永远免密** —— 否则你在电脑上连自己的门户都进不去。
- **手机扫码即用** —— 设置页与门户页都显示二维码（内联 SVG，不依赖外部请求），
  手机扫一下就到；页面按窄屏自适应。
- **只需口令，不要账号** —— 自定义登录页（只有口令输入框），不弹浏览器原生
  「账号 + 密码」框；口令可**每次随机**或**你自己设固定值**。
- **登录限速** —— 单 IP 连续失败 5 次锁 60 秒，另有全局阈值防分布式撞码。
- **服务状态一目了然** —— 每个服务显示 已启用/未启用/存活探测失败，未启用的不可点；
  健康检查是**真探测**（TCP 连上游端口），不是标记位。
- **控制检验**（本仓库硬纪律）—— 27 个 Python 控制检验脚本 + 8 个端到端脚本 + 161 项 Node
  检验；**依赖缺失必须「跳过并返回 2」，不得静默通过**。

## 界面

两张图都是**真页面渲染出来的截图**（无头 Chrome 实拍，不是设计稿），且**全部用演示数据**
（设置页那张由 `tools/render_panel_preview.mjs` 的 `?s=svcboth` 渲染）：
`192.168.71.10` 是占位内网地址、`warm-dawn-1234.trycloudflare.com` 是占位域名、
口令是示例串。README 里不放任何真实地址或口令。

<p align="center">
  <img src="docs/assets/panel-both.png" width="760" alt="设置页：局域网与公网两条入口，各带二维码、地址与口令">
  <br>
  <sub><b>设置页</b>（设置 → 左侧导航「对外服务门户」）：内网 / 公网两条入口并排，
  各自判断开关；扫码即开，节点增删在此</sub>
</p>

门户页是**扫码打开的那个页面**——只读的测试页与入口页：点「访问」直接打开节点，
点「测试」就地探一次通不通。它刻意做得极简：没有设置功能，设置只在上面那个页面里。

<p align="center">
  <img src="docs/assets/portal-console.png" width="760" alt="门户控制台：节点列表，每个节点有访问与测试按钮">
  <br>
  <sub><b>门户页</b>：节点列表 —「访问」打开，「测试」就地探通不通</sub>
</p>

### 窄屏与深色

门户页是**给手机扫进来的**，所以窄屏与深色是主场景，不是附属：

| 窄屏（浅色） | 窄屏（深色） | 宽屏 |
| :---: | :---: | :---: |
| <img src="https://raw.githubusercontent.com/dingminhua/dsh-service-portal/main/docs/assets/portal-phone.png" width="220" alt="门户页 窄屏 浅色"> | <img src="https://raw.githubusercontent.com/dingminhua/dsh-service-portal/main/docs/assets/portal-phone-dark.png" width="220" alt="门户页 窄屏 深色"> | <img src="https://raw.githubusercontent.com/dingminhua/dsh-service-portal/main/docs/assets/portal-wide.png" width="420" alt="门户页 宽屏"> |

## 工作原理

```
                    ┌─────────── 门户进程（一个端口，默认 8899）───────────┐
 内网 http://192.168.x.x:8899 ──┤                                        │
                                ├──▶ 按 Host 分类：loopback / lan / public │
 外网 https://<随机>.trycloudflare.com ─┘    │                            │
                                            ├─ /            → 门户页（只读：测试 + 引导）
                                            ├─ /_auth/login → 口令登录（外网）
                                            ├─ /_api/*      → 门户 API（受 DSH 插件设置调用）
                                            └─ /<路由路径>/… → 转发到对应服务
```

**认证强度按来源区分**（照搬 dsh-pocket 的模型，见[致谢](#致谢)）：

| Host 分类 | 判定 | 门户页 / 服务 |
| :--- | :--- | :--- |
| `loopback` | `localhost`、`127.x`、`::1` | 免密 |
| `lan` | RFC1918 私网、CGNAT(100.64/10)、`.local`、单标签名 | 免密 |
| `public` | **其余一切**（含你自建域名） | **必须口令** |

> 兜底方向是**安全的一侧**：认不出的 Host 一律当公网。反着写（只把 `*.trycloudflare.com`
> 当外网、其余当内网）会让人挂个自己的域名就绕过认证——dsh-pocket 踩过这个坑
> （它的 issue #66），本项目直接按 fail-closed 实现。

## 安装

### 方式一：npm（发布后）

```powershell
$dsh = "$env:LOCALAPPDATA\Programs\DeepSeek Harness\resources\runtime\cli\bin\dsh.cmd"
& $dsh plugin --profile desktop add dsh-service-portal
```

### 方式二：link 本地插件（开发中）

```powershell
$dsh = "$env:LOCALAPPDATA\Programs\DeepSeek Harness\resources\runtime\cli\bin\dsh.cmd"
& $dsh plugin --profile desktop add "link:D:/DshProject/dsh-service-portal"
```

装完**需要重启 DSH**（插件在宿主进程里加载）。

> 若旧 profile 仍装有已删除的子插件 `dsh-poker-viewer`，先移除再装根插件：
> `& $dsh plugin --profile desktop remove dsh-poker-viewer`。

### ⚠ 装完还要「启用」这一步（最常见的"装完没反应"）

`dsh plugin add` 实质是 **pnpm 的包装**：它只把包装进 profile 的 `dependencies`。
真正让宿主加载一个 bundle 的，是 profile 清单里的 **`dsh.profile.bundles` 名单**
（`~/.dsh/profiles/<profile>/package.json`）。**只在 dependencies 里、不在 bundles 里
= 宿主根本不加载这个插件**：设置页没有这一项、`/service-portal/api/*` 全部 404，
而且**不报任何错**。

所以装完还要在宿主里把这条 bundle 打开，任选一种：

- **应用内**：「插件」面板里找到 `dsh-service-portal`，把开关打开（由应用内的插件管理器写入
  `dsh.profile.bundles`，并立刻生效，无需重启）；
- **命令行**：`dsh plugin` 只转发 pnpm，**不能**改 bundles 名单，所以命令行没有等价操作；
  要改就编辑 `~/.dsh/profiles/<profile>/package.json` 的 `dsh.profile.bundles`
  （加上 `"dsh-service-portal"`）后重启宿主。

> **宿主升级后请先查这一条**：新版本宿主重建 profile 清单时有可能把这条从 bundles 里漏掉，
> 表现就是"升级前好好的，升级后插件页空白、接口 404"。症状与处理见
> [已知限制](#已知限制) 里的「宿主升级后插件被静默跳过」。

### 兼容的 DSH 版本

从 **1.0.1** 起，本插件在 `package.json` 里声明了新版 DSH 的版本门禁字段：

| 字段 | 值 | 作用 |
| :--- | :--- | :--- |
| `engines.node` | `>=24` | 对齐 DSH 自带运行时（Node 24.21.0） |
| `engines.dsh` | `>=0.2.1-rc.5 <0.5.0-0` | **DSH 版本门禁**：声明了它，宿主就只按它判定，忽略 `@deepseek-ai/dsh*` 的 peer 区间 |
| `dsh.manifestVersion` | `1` | 插件清单格式标识（前瞻声明，当前宿主不强制） |

为什么必须写 `engines.dsh`：旧写法只声明 `@deepseek-ai/cordis` / `schemastery` 的 peer 区间，
**对 DSH 自身版本没有任何约束** —— 装到不兼容的宿主上会在启动期失败，而发版时毫无提示。
新版宿主（0.2.1-rc.1 起）的判定顺序是：有 `engines.dsh` 就只看它；没有才逐个检查
`@deepseek-ai/dsh` / `@deepseek-ai/dsh-*` 的 peer。两条都不写 = 任何版本都放行。

> 升级 DSH 大版本时，先跑 `npm run test:host`：一条命令用**宿主自己的运行时**跑完
> 四个套件（161 项，含下面两组需要宿主的契约检验）。宿主装在 `app.asar` 里时它会自动
> 用宿主自带的 Electron 当 node；找不到宿主时**返回 2 = 跳过**，不会把 skip 显示成通过。
> 只想单独跑其中一组：`npm run test:manifest`（调用**宿主自己的**
> `evaluatePluginCompatibility()` 判定本插件）、`npm run test:contract`（读**宿主随包分发的
> 槽位目录**，逐个核对插件注册的槽位还在不在、形状变没变）。

**已验证的宿主版本**：DSH **0.4.0-rc.1**（当前）、**0.3.0-rc.1**、**0.2.2-rc.5**、**0.2.2-rc.3**、
**0.2.2-rc.2**、**0.2.2-rc.1** 与 **0.2.1-rc.5**。

宿主 0.3.0-rc.1 → **0.4.0-rc.1** 的升级索引（`v0.3.0-rc.1` 至 `v0.4.0-alpha.3`，共七节）
逐项核对后**没有一项要求改本插件的代码** —— 运行期代码与补丁零改动，只有 `engines.dsh` 的
上限从 `<0.4.0-0` 放宽到 `<0.5.0-0`（否则 0.4.0-rc.1 会被门禁挡下、插件被静默跳过）：

| 升级指南条目 | 与本插件的关系 |
| :--- | :--- |
| v0.3.0-rc.1 · CUA 改为内置插件设置 | **不涉及**：插件不使用 `ui-cua`，也不在依赖里声明 CUA 组合包 |
| v0.3.0-rc.2 · Chat / 会话 / 子代理 / 模型目录；v0.3.0-rc.3 · 执行主机、会话历史、workflow/Ralph 移除；v0.3.0-rc.4 · Agent 工厂、Compaction、凭据条目、工具注册表、子代理结果 | **不涉及**：插件不 import 这些包，不监听 `agent/*` 事件、不注册会话侧槽位、不写 preset 或工具行；`credentials` 条目由宿主 profile 提供，本插件不是凭据存储 |
| v0.4.0-alpha.1 · `workspace` 环境与 `workspaceId`、`auxiliary-model`、`agentCarrier`、Forge 子服务、pi-ai 模型目录、`newFilePreview` | **不涉及**：未使用工作区、辅助模型、agent 事件分发、forge 或 pi-ai；不注册文档预览 |
| v0.4.0-alpha.1 · Cordis 关联服务键名改用 `:`、监听器选项改为对象 | **不涉及**：插件只注入普通服务名 `webServer` / `slots`（不用关联键名）；未调用 `ctx.on()` / `ctx.once()`，清理走 apply 返回的 disposer 与 `process.once` |
| v0.4.0-alpha.2 · `std:timer`、Workspace Files 坐标、`session/searchStream`、`sessionSearch`、`team` 默认值、`agentLoop.create` | **不涉及**：定时用的是 JS `setTimeout` / `setInterval`，`inject` 里没有 `timer`；不调用 session/workspace/team 的 RPC 或 `ctx.agentLoop` |
| v0.4.0-alpha.2 · 对话正文内容宽度变量不再继承 | **不涉及**：设置页样式只用自己的 `.dsp-*` 与 `--dsp-*`（兜底到 `--dsw-*` 主题令牌），没有使用 `--dsh-chat-content-width` / `--dsh-composer-card-max-width` |
| v0.4.0-alpha.2 · 自定义 Web 组合需先装载 `client-commands` / `input-trigger` | **不涉及**：本插件不是组合包，不声明自定义 Web 组合；宿主标准 Web 组合已包含这两行 |
| v0.4.0-alpha.3 · LLM map 条目声明改到 `@deepseek-ai/dsh-llm/types` | **不涉及**：不接触 LLM 消息来源或 LLM 映射表 |

宿主 0.2.2-rc.5 → **0.3.0-rc.1** 跨了一个大版本线。随包的升级索引共六节需要逐节核对
（`v0.2.2-rc.5`、`v0.2.3-alpha.1` 至 `-alpha.4`、`v0.3.0-alpha.1`），其中**没有一项
要求改本插件的代码** —— 运行期代码与补丁零改动，只有 `engines.dsh` 的上限从
`<0.3.0-0` 放宽到 `<0.4.0-0`：

| 升级指南条目 | 与本插件的关系 |
| :--- | :--- |
| v0.2.3-alpha.2 · 客户端运行在 React 19 上 | **不涉及**：客户端只从共享模块表 `require("react")`，用的全是 `createElement` / hooks / `useRef(null)`，没有已移除 API，也没有自带 React 副本；浏览器侧模块表提供的就是 React 19 |
| v0.2.3-alpha.2 · ui-slots / ui-primitives / ui-dockkit 改为动态插件包 | **不涉及**：不 import 这三个包，只通过 `inject: ["slots"]` 用宿主服务；浏览器侧包根 require 仍与 `/client` 等价 |
| v0.2.3-alpha.2 · list slot 新增 `[data-slot-item]` 行根 | **不涉及**：只注册设置页那两个槽位，CSS 选择器都在自己的 `.dsp-*` 类名内，没有跨 slot 出口的直接子元素选择器 |
| v0.2.3-alpha.2 · `useTheme` / 响应式标准 props | **不涉及**：没有注入私有主题源，也不手工构造完整 Slot props，主题走宿主 CSS 变量 + 本地兜底 |
| v0.2.3-alpha.2 · bundle 插件行加载自己的包 | **不涉及**：本插件插入的行就是自己的包名，没有在 `dependencies` 里声明同名 DSH 包去替换内置行 |
| v0.2.3-alpha.1 · Node 24.22.3 / 26.13.1 | 宿主的运行时最低要求；插件 `engines.node: >=24` 不变 |
| v0.3.0-alpha.1 · 移除 client-ui-rewind | **不涉及**：不注册 rewind、不调用 `ctx.rewind` |

宿主 0.2.2-rc.3 → **0.2.2-rc.5** 的差异来自两份随包升级指南，**没有一项触及本插件** ——
插件运行期代码、清单、补丁在这一版里一行没改：

| 宿主版本 | 升级指南改了什么 | 与本插件的关系 |
| :--- | :--- | :--- |
| rc.3 → rc.4 | DeepSeek 流式内容拒答的错误码 `MALFORMED_RESPONSE` → `CONTENT_REFUSED` | **不涉及**：本插件不对 LLM 错误终止块或 `turn/end` 错误分类 |
| rc.4 → rc.5 | 基础组合不再固定 `web.searchProvider`，DeepSeek 模型会话的网页搜索默认走 Messages 搜索（新事件 `web/deepseek-search-llm-request`）；设置页新增「自动选择」 | **不涉及**：本插件不设置、不读取搜索提供方；无 `/api/deepseek-chat-import/*` 以外的路由交集，本插件路由前缀是 `/service-portal/api` |

宿主 0.2.2-rc.2 → **0.2.2-rc.3** 的差异只有下表三行，**没有一项触及本插件** ——
插件运行期代码、清单、补丁在这一版里一行没改：

| 宿主 rc.3 改了什么 | 与本插件的关系 |
| :--- | :--- |
| 新增 `@deepseek-ai/dsh-deepseek-chat-import`（可选的 DeepSeek 对话导出导入器） | **不涉及**：它挂在 `sidebar.session.action` 槽位上，且不在本机 profile 的 `dsh.profile.bundles` 名单里 —— 未加载。它的上传路由 `/api/deepseek-chat-import/archive` 与本插件的 `/service-portal/api` 前缀无交集 |
| 客户端槽位目录 114 → **116**（产物 108 → 110）：新增 `sidebar.session.action`（`hoc` / `root`）、`workspace.picker.directoryFlow`（`single` / `root`） | **不涉及**：本插件只注册设置页那两个槽位，两者仍是 `list` / `root` / `id` 必填 |
| CLI 的 `lib/` 与 `src/` 逐字节相同；`package.json` 只是把 88 个 `@deepseek-ai/dsh-*` 钉到 rc.3 | 已覆盖：cordis 4.1.0 / schemastery 3.19.0 取值未变，门禁 23/23 |

宿主 0.2.2-rc.1 → **0.2.2-rc.2** 的差异只有下表四行，其中**唯一真正影响本仓库**的一项是
我们的检验读不懂宿主的**新产物格式** —— 插件运行期代码一行没改：

| 宿主 rc.2 改了什么 | 与本插件的关系 |
| :--- | :--- |
| 客户端槽位目录产物重新压平，引号从双引号换成模板字面量（`` key:`settings.section`,kind:`list`,scope:`root` ``） | **目录内容一字未变**（109 → 114 个槽位，只新增 5 个会话侧槽位；`settings.section` / `settings.section.icon` 仍是 `list` / `root` / `id` 必填）。但 `test/host-contract.test.mjs` 的解析正则只认双引号 → 解析出 0 条 → 三条契约检验一起变红。1.1.2 已把解析改成**只认字段名与顺序、不认引号种类** |
| 新增 5 个槽位：`conversation.chat.markdown.fence`、`conversation.hero.frame`、`conversation.input.model.options`、`conversation.session.header.actions.subagent.footer`、`settings.launcher.notifications` | 不涉及：本插件只注册设置页那两个槽位 |
| `@deepseek-ai/dsh-cua-bundle` 进入依赖、`experimental-agent-team-profile` 移出 | 不涉及：与 Web 设置页无关 |
| cordis 4.1.0 / schemastery 3.19.0 的取值未变 | 已覆盖：宿主仍在本插件声明的区间内，Config schema 照常投影 |

宿主 rc.5 → 0.2.2-rc.1 的破坏性变更都落在**插件作者才碰的层面**，本插件一处没用到
（宿主不随包发 changelog，下表来自 npm 同版本构件逐文件 diff + 实时 inspect）：

| 宿主 0.2.2 改了什么 | 与本插件的关系 |
| :--- | :--- |
| Cordis 4.1.0：移除 `Fiber.store`、`update()` 可 await | 不涉及：只用 `ctx.inject` / `ctx.logger`，无 fiber、无 store |
| Loader 1.1.0 / Include 1.1.0：`write()` → `commit()`、删除 `Include.write()` | 不涉及：只发声明式 `cordis.patch.yml`，不写配置树 |
| 清单新增 `dsh.bundle.platforms` / `listedByDefault` | 不声明：两个字段都可选；声明 `platforms` 反而会挡掉未列出的平台 |
| schemastery 3.19.0、cordis 4.1.0 版本抬升 | 已覆盖：宿主成功投影本插件的 Config schema，门禁 23/23 |
| `plugin-manager` 服务新增 `listVersions` / `updateBundle` / `readBundleDetail` | 不涉及：本插件不调用该服务（模型侧工具仍只有原来 8 个 action） |

宿主 rc.3 → rc.5 的全部代码改动只有 12 个文件，**没有触及本插件用到的任何接口**：

| 宿主这一版改了什么 | 与本插件的关系 |
| :--- | :--- |
| 推理 Body Slot 新增 `rawText`（`conversation.chat.reasoning.body`） | 不涉及：本插件不注册会话侧的槽位 |
| 会话页签 tooltip 只在文字溢出时出现（纯 UI 行为） | 不涉及 |
| DeepSeek 账号目录、MCP 资源列表的诊断从 **stdout 挪到 stderr** | **同一条纪律**：本插件运行期本来就不写 stdout（见下） |

本插件依赖的接口逐项复核，全部未变：

| 插件用到的 | 0.4.0 之后的现状（0.4.0-rc.1 实测） |
| :--- | :--- |
| `settings.section` / `settings.section.icon` 槽位 | 仍是 `list` / `root` / `id` 必填；图标的 id 必须等于页面的 id（1.1.0 起用它们） |
| `webServer.register({kind:'prefix', path, handler})` | 未变：0.4.0-rc.1 的 `@deepseek-ai/dsh-host-webserver` 源码仍接受 `exact` / `prefix` 路由并返回 disposer；实时 `/service-portal/api/status` 需重启宿主加载放宽门禁后的插件再复核（放宽前被 `incompatible-version` 跳过，返回 404） |
| `Config`（schemastery `z.object` + `volatile()`） | 未变；宿主随包分发的 schemastery 3.21.0 / cordis 4.3.0 在插件区间内 |
| `dsh.client` 清单字段（`platform: web` + `exports["./client"]`） | 未变 |
| `engines.dsh` 版本门禁 | 已放宽：`>=0.2.1-rc.5 <0.5.0-0` 判 0.4.0-rc.1 相容（放宽前 0.4.0-rc.1 被 `incompatible-version` 挡下、插件被跳过） |
| 主题令牌（`button-primary-fill`、`label-primary-foreground` 等） | 未变：插件用到的 33 个 `--dsw-*` 令牌全部仍在宿主主题产物里（插件侧本来每条都带兜底） |

宿主 rc.4 的那组改动值得单独记一笔，因为它是一种**新的失败形态**：
ACP 运行线把 **stdout 留给 JSON-RPC 协议**，任何 `console.log` 都会插进协议流，
表现是"整条会话无响应"而不是一条明显的报错。本插件在这条线上一直是干净的
（日志走 `ctx.logger`，客户端走 `console.error`，子进程一律重定向到文件或管道），
但从 1.0.8 起有检验把它钉住 —— 不再依赖"当时写对了"。

```bash
# 一条命令跑完四个套件（161/161，0 skip）。它会自动定位宿主；找不到时返回 2（跳过）。
npm run test:host

# 等价的手工写法（0.4.0-rc.1 实测 24/24 通过）：
# 注意：宿主装在 app.asar 里，普通 node 读不到 —— 用宿主自带的 Electron 当 node 用。
APP="/Applications/DeepSeek Harness.app/Contents/Resources"
DSH_APP_BOOT="$APP/app.asar/dsh/node_modules/@deepseek-ai/dsh-app-boot" \
ELECTRON_RUN_AS_NODE=1 "$APP/../MacOS/DeepSeek Harness" \
  --test test/manifest.test.mjs test/host-contract.test.mjs
```

## 配置（DSH 设置页）

| 字段 | 默认 | 说明 |
| :--- | :--- | :--- |
| `infraPath` | 本仓库根 | 基础设施仓库：含 `tools/` 与 `runs/`（隧道/代理/凭据） |
| `repoPath` | **空** | 宿主仓库根：被开放的服务本体在这里。**必须自己填** |
| `pythonPath` | 空 | 拉服务用的解释器；留空则自动选 `.venv313` → `.runtime` → PATH |
| `cloudflaredPath` | 空 | `cloudflared` 可执行文件路径；留空则自动探测（`~/.dsh/dsh-pocket/bin` → `~/.dsh/bin` → `~/.local/bin` → `/usr/local/bin` → `/opt/homebrew/bin` → PATH）|
| `passwordMode` | `random` | 口令形态：`random` 每次开启自动生成 / `fixed` 用固定口令 |
| `fixedPassword` | 空 | `passwordMode = fixed` 时使用，至少 12 字符（保存时即校验） |
| `portalPort` | `8899` | 门户端口。只接受 1–65535 的整数，非法值回落默认 |
| `autoStart` | `true` | 打开 DSH 时自动启动门户（**只开内网**，不建隧道）。**跟随你的启停动作**：点「停止门户」会被写成 `false`，点「启动」写回 `true` |
| `lanAuthEnabled` | `false` | 内网访问是否要口令（`false` = 免密） |
| `webEnabled` | `true` | 是否挂载 `/service-portal/api` 路由 |

所有字段都是 `.volatile()`：改设置即时生效，不需要重挂插件。
「局域网访问密码」「局域网访问」两个开关走门户的 `/_api/settings`，
**改完立即生效且立即落盘**，不受「运行中不可改」限制。
**口令形态是安全相关设置**：口令模式与固定口令在门户**运行中**不可改（先「关闭」再改），
避免出现「界面显示的口令」与「实际生效的口令」不一致。

### 为什么 `autoStart` 默认开、但只开内网

对齐 dsh-pocket 的「装好即用」：装了插件打开设置页就该看到内网地址和二维码，
而不是一片空白等着你点按钮。但**外网暴露是另一回事** —— 那是把本机服务放到公网上，
必须由你显式决定（点「开启公网访问」），不能因为装了插件就自动发生。

**用户停过之后不该再自己起来。** 所以 `autoStart` 不是"厂家决定的一次性设置"，而是
**跟随你的启停动作**：点「停止门户」→ 写 `false`（下次打开 DSH 不自动起）；点「启动」→
写回 `true`。两条纪律：

- **只在动作真的成功时写**：停不掉（门户僵死、端口还被占着）时不改偏好 —— 否则会出现
  "界面说已停止、下次开机它又自己起来"这种最难查的错位；启动失败同理，记成"要自动起"
  只会让下次开机再白试一遍。
- **只认启停动作**：自动启动本身、开/关公网、崩溃退出都不碰它。否则自动启动会把用户
  "停掉"的决定又改回来，形成"永远关不掉"的循环。

平台重启后才生效 —— 它是"下次打开 DSH 时要不要自动起"的偏好，不影响当前这次运行。

### 口令的两种形态

| | `random`（默认） | `fixed` |
| :--- | :--- | :--- |
| 谁生成 | 门户每次开启自动生成 16 字符随机口令 | 你自己设定（≥12 字符） |
| 何时变 | 每次点「开启」都换 | 只有你改它才变 |
| 泄漏后果 | 只在本次开启期间有效，重启即作废 | **长期有效**，直到你改口令 |
| 适用 | 分享给临时协作者、不想记口令 | 常用设备，省去每次复制口令 |
| 安全代价 | 需重新分发口令 | 口令一旦外泄就是长期敞口 |

> 固定口令**不会**进入进程命令行（那会让本机任意进程通过 `Win32_Process` 读到它）：
> 插件把它写进 `runs/` 下的临时文件并以 `--password-file` 传路径，启动器读完即删。

## HTTP 接口

挂在宿主 webServer 上（`prefix` 路由，路径 `/service-portal/api`）：

| 方法 | 路径 | 作用 |
| :--- | :--- | :--- |
| GET | `/service-portal/api/status` | 当前状态：是否运行、模式、地址、口令、口令形态、端点列表 |
| GET | `/service-portal/api` | 等同 `/status` |
| GET | `/service-portal/api/settings` | 口令形态设置（模式 + 固定口令 + 最小长度） |
| POST | `/service-portal/api/settings` | 保存口令形态（body：`{"passwordMode":"fixed","fixedPassword":"..."}`） |
| POST | `/service-portal/api/start` | 启动（body 可选 `{"singleDomain": true}`，默认单域名+路径） |
| POST | `/service-portal/api/stop` | 停止 |

未知子路径返回 **404**（不拿 status 兜底——拼错的路径不许「看起来能用」）。

## 在设置里管理节点

在 DSH 里打开 **设置 → 左侧导航「对外服务门户」**，
就在那里管理要对外发布的路由（注册在宿主的 `settings.section` 槽位，
与左侧的「通用 / 模型 / 插件」平级；导航图标是本插件的品牌标记，不是默认齿轮）。
每个节点一条卡片：

| 操作 | 说明 |
| :--- | :--- |
| **添加节点** | 填 名称 / 对外路径（如 `/ollama`）/ 本机端口（如 `127.0.0.1:11434`）/ 备注 |
| **访问** | 点了直接在新标签打开该路由（`/<对外路径>/`）。屏蔽时**置灰不可点** |
| **开放 · 屏蔽** | **路由闸门**：开放 = 门户把请求转过去；屏蔽 = 不转（该路由**立即 404**）。**不启停上游程序** |
| **编辑 / 删除** | 改对外路径、上游、备注；删除只从注册表移除 |
| **状态** | 绿=开放中，灰=已屏蔽；上游没响应时另给一行提示（**不影响**路由开放与否） |

> **「屏蔽」不是"停服务"** —— 上游程序照跑不误。本插件不负责启动/停止上游
> （那需要知道它的启动命令、工作目录、就绪判定，是一整套配置，且容易做出
> "以为在管、其实没管住"的假象）。上游请用它自己的方式启动。

改动**立即落盘**（`runs/portal_registry.json`）并生效，不用重启门户、不用重建隧道。

**门户页面是只读的**（扫码后的落地页）：列出已发布的节点，每个节点两个动作 ——
「访问」（打开它）与「测试」（就地探一次，把通/不通与原因写在卡片里）。
那是**测试页 + 引导页**，没有任何设置功能。
页首左侧是插件 logo（与设置页同一张图），右侧是「鼓励一下 ★」（去 GitHub 点星）；
窄屏自动换行，按钮拉成全宽。
页面上**不再列访问地址**：进门户本来就是扫码/点链接来的，地址就在浏览器
地址栏里；要复制地址或看二维码，到 **设置 → 对外服务门户**。

「测试」的三种结论（真机用 Chrome 点过，三种都对且各不相同）：

| 上游状态 | 页面结论 |
| :--- | :--- |
| 活着 | 通了：HTTP 200 —— 门户转发成功且上游有响应 |
| 没启动 | 不通：HTTP 502 —— 门户转发过去了但上游没响应，**请用它自己的方式启动** |
| 在线但自己 502 | 上游有响应，但它自己返回了 HTTP 502 —— 上游在线，请看它自己的日志 |

> 最后两条状态码都是 502，只能靠正文区分（门户自己发的那条固定含
> `Bad Gateway` 与 `上游`）。分开说是必须的：把上游自己的错报成「没启动」，
> 用户会去启动一个本来就在跑的程序。契约由 `tools/check_portal_probe.py` 钉住。

节点字段：

| 字段 | 必填 | 说明 |
| :--- | :--- | :--- |
| `key` | ✓ | 唯一标识，`[a-zA-Z0-9_-]{1,32}`，不能与保留字冲突。**从对外路径自动派生**（`/rltrain` → `rltrain`），界面不必填 |
| `name` | ✓ | 显示名（≤64 字符，页面会 HTML 转义） |
| `mount` | ✓ | 对外路径，以 `/` 开头；不能与其他开放项重复、不能占用 `/_auth` `/_api` |
| `target` | ✓ | 本机上游 `host:port` |
| `enabled` | | **路由是否开放**（开放 / 屏蔽） |
| `script` / `cwd` / `autoStart` | | **已废弃**：老数据仍能读，但插件不再拿它们去启动任何进程 |

> 命令行也能直接改（等同设置页操作）：
> `POST /_api/services`、`POST /_api/services/<key>/open|block|delete|update`
> （`enable` / `disable` 作为老别名仍可用）。

## 工具（也可脱离插件直接用）

| 文件 | 作用 |
| :--- | :--- |
| `tools/portal_run.py` | **门户启动器**：起门户页 + 内网/外网双入口（**不管上游进程**） |
| `tools/portal_proxy.py` | 按 Host 分类认证的反向代理（内网免密 / 外网口令） |
| `tools/portal_console.py` | 门户页（只读：测试 + 引导）+ 二维码（纯 Python，无依赖） |
| `tools/portal_registry.py` | 服务注册表（运行时增删改查 + 原子落盘） |
| `tools/portal_login.py` | 口令登录 + 签名会话 cookie |
| `tools/start_public_gui.py` | 旧版启动器（静态清单 + 单/多域名两种形态，仍可用） |
| `tools/tunnel_auth.py` | 旧版认证代理（口令登录 + 多挂载点路径分流） |

```powershell
python -X utf8 tools/portal_run.py                 # 起门户（内网 + 外网隧道）
python -X utf8 tools/portal_run.py --lan-only      # 只开内网
python -X utf8 tools/portal_run.py --port 8899     # 指定端口
python -X utf8 tools/portal_run.py --status / --stop
```

## 控制检验

| 检查 | 项数 | 拦的 bug |
| :--- | ---: | :--- |
| `tools/check_portal_parity.py` | 172 | 设置页三处对标：缺右上角求 Star 区块、局域网口令与公网共用、**「自动选地址」只是显示不生效**；未启动状态逻辑；排版（字号刻度、只引用真实主题令牌、动作与说明分层、警示块去重）；公网密码自定义与警告提示；**节点开关必须是"路由闸门"而不是启停上游**、门户页只读无管理入口；节点卡片的内网/公网两个访问入口各自判断开关 |
| `tools/check_portal_stop_scope.py` | 13 | **`--stop` 顺手杀掉同端口上别人的进程**（用户正在跑的门户被检验脚本干掉）；停止后口令/候选被整份删掉 |
| `tools/check_portal_shutdown.py` | 6 | 门户自退接口：局域网/公网来源必须被拒（不能从手机把门户关掉）、GET 不生效、**端口松了进程没退** |
| `tools/check_plugin_stop.py` | 6 | 设置页「停止门户」真能停：**宿主派生进程杀不掉门户却报成功**（沙箱/作业隔离），改走"请门户自己退" |
| `tools/check_portal_settings_forward.py` | 7 | 设置页局域网三项（总开关 / 口令开关 / 手动选地址）被宿主**静默忽略**：返回 ok:true、toast 说改了，门户其实一点没变 |
| `tools/check_public_pin.py` | 18 | 公网密码自定义：**新密码真能登录、旧密码真的作废**（拿会话 cookie 当判据）、重启后仍在；安全负例：不能用局域网口令当公网密码、太短/空白被拒 |
| `tools/check_portal_service_api.py` | 13 | 节点接口：门户侧增删、**开放/屏蔽（open/block）**、`enable/disable` 老别名仍可用、**`restart` 被明确拒绝**；**反例**——门户没跑时转发必须返回 ok:false（上一轮的"静默忽略却弹成功"就是栽在这） |
| `tools/check_portal_add_route.py` | 12 | 添加节点走**宿主 HTTP 路由**的端到端：真 `createHandler` + 真门户 + 真磁盘；**开放/屏蔽**、反例（`restart` 必须被拒、target 非法必须 400 + 明确 error） |
| `tools/check_gate_does_not_stop_upstream.py` | 17 | **「屏蔽」不得停止上游进程**（用户最关心的一条）：起真上游进程，验屏蔽后 PID 仍活、绕过门户直连仍通、门户不再转发（404）；删除节点也不动上游 |
| `tools/check_portal_status_running_services.py` | 6 | **添加节点后设置页看不到**：宿主原来从不去问活门户要服务清单（判据漏了 services），修后能读回；反例——门户没跑时必须空数组，不许编造 |
| `tools/check_state_ready_before_tunnel.py` | 6 | **状态文件晚于端口监听才写**：「端口在听」与「runs/portal_state.json 可读」之间有一整段窗口（建隧道时可达数秒），宿主撞进去就拿到 `null`（CI 在 Windows 上红的 `Cannot read properties of null`）。用「cloudflared 指向解释器自己」把隧道阶段稳定拖到一分钟量级，窗口因此必然可观测（早先造的假可执行文件在 Windows 上 Popen 直接 WinError 193，那条检验在最该保护的平台上永远绿） |
| `tools/check_shutdown_self_exit.py` | 8 | **第二次点「停止」失败**：`serve_forever` 先起、关闭钩子晚装，那个窗口里 `/_api/shutdown` 回 503「门户还没就绪」，宿主退到 `--stop` 兜底而兜底在沙箱里杀不掉（`stoppedBy=stop-command`）。含源码顺序断言 + 实测「端口一在听就能自退」 |
| `tools/check_portal_lan_pin.py` | 23 | 局域网口令刷新/自定义；**公网拿局域网口令能进来**（安全边界）、候选列表没落盘 |
| `tools/check_portal_form.py` | 8 | **控制台表单提交被当成坏 JSON**（页面上点「添加服务」永远失败）、表单没有 key 字段导致必然失败 |
| `tools/check_portal_tunnel.py` | 11 | **门户已在跑时「开启公网访问」什么都不做**（幂等检查把建隧道也跳过了）、「关闭公网」把整个门户停掉 |
| `tools/check_portal_bind.py` | 7 | **只绑 127.0.0.1**（手机永远连不上）、Windows `SO_REUSEADDR` 重复绑定（流量随机分流）、端口被占不换端口 |
| `tools/check_portal_websocket.py` | 8 | 升级头被过滤（握手失败）、101 响应没原样回传、握手后没有双向管道（实时数据不刷新） |
| `tools/check_portal_integration.py` | — | **畸形 Host 被判成内网**（`garbage value` 竟免密）、控制台链接双斜杠、局域网总开关只改界面不改认证 |
| `tools/check_portal_registry.py` | 88 | 路由重复/非法、key 冲突、**改完不落盘**（重启就丢）、坏文件崩溃 |
| `tools/check_portal_console.py` | 41 | 未启用服务可点、服务名里塞 `<script>`（存储型 XSS）、二维码不确定；**测试页**（按钮/结果容器/屏蔽节点禁用/不用 opaque-redirect）、页脚「鼓励一下」、美化令牌（语义变量、深浅色、44px 触控、焦点环、reduced-motion） |
| `tools/check_portal_probe.py` | 21 | 门户「测试」按钮的**服务端契约**：上游活->200、上游死->门户 502 且正文含 `Bad Gateway`+`上游`（界面靠它区分是谁发的 502）、上游自己的 502 原样透传、302 透传。含真上游 + 真门户的端到端 |
| `tools/check_probe_button_browser.py` | 4 | **真机端到端**：CDP 驱动真 Chrome 点门户页的「测试」按钮，逐节点核对结论（活的/死的/自崩的三种文案必须各不相同 —— 把上游自己的 502 报成「没启动」，用户会去启动一个本来就在跑的程序） |
| `tools/check_portal_proxy.py` | — | **自建域名被误判成内网**、认证未前置、限速失效、`cf-connecting-ip` 被伪造 |
| `tools/check_portal_auth.py` | 35 | 未登录可访问、会话被伪造/篡改/过期、口令进 cookie |
| `tools/check_tunnel_auth.py` | 35 | 认证绕过、前缀没剥、上游错、未知前缀 200 兜底 |
| `tools/check_tunnel_domain.py` | 10 | 复用**上一次**的域名（追加日志里读到旧行） |
| `tools/check_plugin.py` | 41 | 插件导出契约、服务已死却报「运行中」、口令形态非法 |

### 端到端（真起门户进程，不是单元级）

| 脚本 | 项数 | 覆盖 |
| :--- | ---: | :--- |
| `test/acceptance_portal.py` | 30 | 页面增删改开关服务、路由改动生效、内网免密/外网口令、二维码/手机端/限速/健康检查真实性、三分类 fail-closed、依赖缺失返回 2 |
| `test/test_autostart.py` | 4 | **插件加载后门户自动跑起来**（「装好即用」）、只开内网、内网地址可用 |
| `test/test_lan_address.py` | 16 | **网卡评分选地址**（物理网卡优先、198.18.x 降权）、手动选地址立即生效、非法地址被拒、覆盖值落盘 |
| `test/test_lan_toggle.py` | 10 | 内网口令开关**立即生效**（不重启门户）、本机永远免密、公网不受影响 |
| `test/test_lan_switch.py` | 6 | 局域网访问总开关：关掉后内网**直接 403**（不是要口令）、本机不受影响、重开恢复 |
| `test/test_public_link.py` | 12 | **真实公网链路**：域名可达、公网首页是登录页、未登录拿不到 API 数据、内网免密、畸形 Host fail-closed |
| `test/test_settings_data.py` | 10 | 设置页数据链：状态字段、二维码生成、二维码只给本门户地址（防图床） |
| `test/test_host_buttons.py` | 10 | **走插件宿主 API**（设置页按钮真正调用的路径）：开启→状态→重复开启→停止；停止走的是"门户自退"；**收尾恢复用户原本在跑的门户** |

**依赖缺失必须「跳过并返回 2」，不得静默通过** —— 这是本仓库的硬纪律。

**检验不许动用户正在跑的门户**：脚本一律用临时端口 + 临时 `PORTAL_RUNS_DIR`，
不碰用户真实的 `runs/`（那里面存着局域网口令和你注册的节点）。
这条是踩出来的：一句裸的 `portal_run.py --stop` 曾把用户的门户干掉，
用户看到的是「二维码和访问地址一起消失」。

```powershell
$node = "$env:LOCALAPPDATA\Programs\DeepSeek Harness\resources\runtime\primary-runtime\dependencies\node\bin\node.exe"
# 四个 Node 套件一条命令跑完（自动定位宿主；找不到时返回 2 = 跳过）
npm run test:host

# 分套件跑法（可选；普通 node 下需要宿主的项会 skip）：
& $node --test test/host.test.mjs         # 91 项宿主端控制检验
& $node --test test/client.test.mjs       # 46 项客户端分发契约检验
& $node --test test/manifest.test.mjs     # 14 项清单与版本门禁（需宿主运行时）
& $node --test test/host-contract.test.mjs # 10 项宿主契约（槽位/stdout/依赖，需宿主运行时）

# Python 控制检验
python -X utf8 tools\check_portal_bind.py
python -X utf8 tools\check_portal_websocket.py
python -X utf8 tools\check_portal_integration.py
python -X utf8 tools\check_portal_registry.py
python -X utf8 tools\check_portal_console.py
python -X utf8 tools\check_portal_proxy.py
python -X utf8 tools\check_portal_auth.py
python -X utf8 tools\check_portal_stop_scope.py
python -X utf8 tools\check_portal_shutdown.py
python -X utf8 tools\check_plugin_stop.py
python -X utf8 tools\check_state_ready_before_tunnel.py
python -X utf8 tools\check_tunnel_auth.py
python -X utf8 tools\check_tunnel_domain.py
python -X utf8 tools\check_plugin.py

# 端到端（会真起门户进程，几十秒）
python -X utf8 test\acceptance_portal.py
python -X utf8 test\test_autostart.py
python -X utf8 test\test_lan_address.py
python -X utf8 test\test_lan_toggle.py
python -X utf8 test\test_lan_switch.py
python -X utf8 test\test_settings_data.py
python -X utf8 test\test_host_buttons.py   # 需要 DSH 在跑；宿主代码过期会跳过并返回 2
```

### 改样式时怎么看效果（人工看图，不是自动检验）

`tools/render_panel_preview.mjs` 把设置面板**真渲染**出来（直接 require
`lib/client.js`，最小 React 替身 + 假 fetch），用无头 Chrome 截图肉眼核对：

```powershell
node tools\render_panel_preview.mjs          # 打印地址
# 然后访问 /?s=running|public|off[&dark=1] 截图
```

它是**人工工具**，不进控制检验（要人看图，没法自动判过），而且有已知局限：
替身 React 的文本排版不真实（截图里标题与副标题会"看起来压在一起"），
只适合看结构顺序、颜色、胶囊形状、层级差别。局限写在文件头。

> **它现在能反映真实布局了**（0.8.4 修的）：替身工厂原来把 `className` 当成
> 字面量属性设上去（`className="..."`），而外观在 0.8.4 起改由注入的 CSS 类承担，
> 于是预览会画出一个**和真实渲染完全不同**的页面（两栏不并排、hover 没有）。
> 这种"预览骗人"比没有预览更糟，已改成映射 `className` → `class`。

### 看门户页（访问页）的效果

`tools/shoot_portal.py` 在**临时端口**用当前代码起一个**真门户**（真 HTTP、
真状态文件、真注册表），再用无头 Chrome 截三张图（窄屏 / 窄屏深色 / 宽屏）：

```powershell
python -X utf8 tools\shoot_portal.py     # 输出到 runs/shots/
```

为什么不直接截你线上那个 8899：那个进程里是**改动前**的 `portal_console` 模块
（Python 一 import 就固定），要看新页必须重启你的门户 —— 而重启会换掉
cloudflared 隧道域名（你发出去的地址就废了）。所以另起一个临时的来看。

## 外观：一份注入的 CSS，而不是内联 style

面板的外观（底色、描边、圆角、尺寸、hover、焦点环、窄屏媒体查询）都在
`client/index.jsx` 顶部的 `CARD_CSS` 里，模块加载时注入一个 `<style>`
（照 workbuddy 的做法，按 `data-plugin-css` 查重做幂等）。

**为什么不用内联 style**：内联的优先级高于类选择器，连 `:hover` 也压不过它 ——
内联一旦写了底色，类里的 hover 就成了死代码。而"可点击元素要有按压反馈""键盘
焦点要可见""窄屏要塌单栏"这三条都只能靠 `:hover` / `:focus-visible` / `@media`
实现。所以按钮原语的 style 对象是**空的**，颜色与尺寸一律走 `.dsp-*` 类
（类名统一 `dsp-` 前缀，避免与宿主或其他插件撞车）。

## 安全边界（必须如实理解）

- 口令是**明文**存在 `runs/public_gui_credentials.json` 并明文显示在设置页。
- **拿到口令 == 能改对外发布的路由**。持有效会话者可以调用 `/api/services*`
  增删节点、开放或屏蔽路由。但它**不能**启停你的上游程序 —— 本插件已不做启停
  （所以拿口令的人无法借这里去停 5090 上的训练）。对 ld-rl-poker 而言，
  风险面从"能启停训练"缩小到"能改发布出去的路由"。
- **局域网免密时，同 WiFi 上的人也能读改节点**（`/_api/services` 不需要口令）。
  这是"内网免密"体验的代价；不想承担就开「局域网访问密码」或关掉局域网访问。
  节点管理搬到设置页后，日常操作走宿主转发（127.0.0.1），不必再开着控制台页面。
- 有些本地服务**自身没有认证**（两个 GUI、Ollama 等），挂出去就等于公开——
  门户这层口令是它们唯一的关卡。
- 本插件**不会**碰 dsh-pocket 自己的隧道（目标 3081）；`--stop` 只停自己记录的进程。
- **登录后的会话是签名 cookie**（HttpOnly，默认 12 小时到期）：不必每次请求都带口令，
  但这也意味着**在这段时间内，那个浏览器就等于已授权**。会话密钥随门户进程随机生成，
  关掉门户即全体登出。
- **选固定口令就要接受它的代价**：门户重启后口令不变，一次外泄就是长期敞口。
  只想临时分享就保持默认的 `random`。
- 门户跑在本机 `127.0.0.1` 上，口令校验也发生在这一层；**不要把入口端口直接暴露到公网**，
  否则认证层会被绕过（cloudflared 隧道才是唯一的对外通道）。

## 测试

```powershell
$node = "$env:LOCALAPPDATA\Programs\DeepSeek Harness\resources\runtime\primary-runtime\dependencies\node\bin\node.exe"
# 四个 Node 套件一条命令跑完（自动定位宿主；找不到时返回 2 = 跳过）
npm run test:host

# 分套件跑法（可选；普通 node 下需要宿主的项会 skip）：
& $node --test test/host.test.mjs         # 91 项宿主端控制检验
& $node --test test/client.test.mjs       # 46 项客户端分发契约检验
& $node --test test/manifest.test.mjs     # 14 项清单与版本门禁（需宿主运行时）
& $node --test test/host-contract.test.mjs # 10 项宿主契约（槽位/stdout/依赖，需宿主运行时）

# 端到端验收：真起门户进程，逐条验证「内网免密/外网口令/页面管理服务/限速/健康检查」
python -X utf8 test\acceptance_portal.py    # 30 项

# 认证层与路由层的控制检验（纯标准库）
python -X utf8 tools\check_portal_auth.py    # 35 项：登录页/会话/认证前置
python -X utf8 tools\check_tunnel_auth.py    # 35 项：路由/前缀剥离/多挂载/502
```

## 与同族插件的关系

`dsh-service-portal` 是 LaoDing 插件家族的一员（家族品牌图标与 `dsh-connect-workbuddy` /
`dsh-connect-trae` 等一致）。家族成员共享：

- 设置页外观、品牌图标与 `row.*` 文案约定（1.1.0 起配置页是宿主设置导航里的一整页，
  与家族兄弟 `dsh-subagent-default-model` 2.2.0 同一形态）；
- 手写 CommonJS 客户端分发格式（`window.__ModuleLoader__.load`），零构建依赖；
- 「启动器，不是第二份实现」的复用纪律：隧道/认证等已完成并验收的实现不在插件里重写。

> 历史上门户功能曾是专用子插件 `dsh-poker-viewer`（ld-rl-poker 外网开关）；2026-10-15
> 已将其功能**吸收进根插件**成为通用门户能力（服务清单驱动，不绑定任何具体服务），
> 子插件目录已删除。

## 市场收录与展示

插件已包含可安装的 `dsh.bundle` manifest，并发布到 npm。社区市场通常从
[Awesome DSH Plugin](https://github.com/awesome-dsh-plugin/awesome-dsh-plugin)
注册表同步条目；仓库内的提交草稿位于
[`awesome-dsh-plugin-submission/dingminhua__dsh-service-portal.yml`](https://github.com/dingminhua/dsh-service-portal/blob/main/awesome-dsh-plugin-submission/dingminhua__dsh-service-portal.yml)。

> 上面这个链接用 GitHub 绝对地址，不是相对路径 —— `awesome-dsh-plugin-submission/`
> 与 `screenshots.json` **不在 `package.json` 的 `files` 白名单里**（它们只服务于
> 仓库与收录流程，不该进 npm 包）。用相对路径的话，npm 页面上的链接会 404。

**收录目录规范**（依据 Awesome DSH Plugin 的 `contributing.md`）：

- 每个插件一个 YAML：`data/plugins/<owner>__<repo>.yml`，字段为 `url`（与仓库地址完全一致）、
  `name`（`owner/repo`）、`category`（有效值之一，本项目为 `remote`）、
  `description.en`（必填，以句号结尾）/ `description.zh`（可选）；描述中含 `: ` 必须加引号。
- 仓库必须声明 `dsh.bundle` manifest（本项目 `dsh.bundle.patch: ./cordis.patch.yml`），
  且被 `dsh-plugin` topic 标记；提交数 ≥ 10、仓库满 1 天由 CI 自动检查。
- 一个 PR 最多收录 3 条；只改自己的条目，不动其他插件。

市场卡片中的截图与 GitHub README 徽章是两套机制：

- **GitHub 徽章**由本 README 顶部的 Shields 图片链接生成。
- **市场截图**按当前约定由插件自己仓库根目录的
  [`screenshots.json`](https://github.com/dingminhua/dsh-service-portal/blob/main/screenshots.json)
  声明，注册表 `data/screenshots.json` 是旧约定下的回退，不再添加新键。
- **市场图标/占位图**由具体市场的展示规则决定，并不是 npm `package.json` 的通用字段，
  也不是 README 徽章。

## 已知限制

- **本机 API 不经过宿主鉴权**：`/service-portal/api` 只监听回环地址，但宿主的连接鉴权
  （`connection.admit`）只盖 `/api`，插件的路由是裸 handler —— 所以**同机的任意本地进程**
  可以直接 `GET /status` 读到明文门户口令。这是既有的本地信任边界（不是 0.2.2 引入的）；
  需要更强隔离时，把 DSH 跑在独立账户/沙箱里，或等后续版本把 `requestRejection`
  接进 handler 后再收紧。
- **随机域名，不固定**：每次启动都是一次性的 `*.trycloudflare.com`，关闭或重启后失效，
  且可能被他人复用为陌生网站。需要**固定自有域名**得用 named tunnel + ingress，本插件不支持。
  界面因此反复提醒「请勿收藏，每次从本页扫当前二维码」。
- **cloudflared 要自己装**：本项目复用本机已有的那份，**不会自动下载**
  （同族的 dsh-pocket 会多镜像源下载）。装好插件后在设置页**就会看到缺什么、怎么装**：
  `GET /status` 带出 `prereqs` 检测结果，缺 Python 3 时两个启动按钮直接禁用（内网也起不来），
  缺 cloudflared 时只有「启动并开公网」禁用、「启动（只内网）」照常可点。
- **存活探测只在刷新时发生**：门户页与设置页打开时探一次上游端口，没有后台定时器，
  所以一个服务刚挂掉时，页面可能要刷新一次才会变「上游未响应」。
- **公网可达性受 quick tunnel 与 Cloudflare 边缘影响**：DNS 传播可能需要几秒到几十秒，
  `check_portal_tunnel.py` 会等传播完成再判定；失败时先看 cloudflared 日志再怀疑插件。
- **内网免密是默认值，不是安全建议**：同一 WiFi 下任何设备无需口令即可打开门户。在不可信的
  网络上请打开「局域网访问密码」。这是刻意的取舍（扫码即用的便利），界面已如实说明。
- **Node ≥ 24 与宿主 API 版本**：插件依赖 DSH 提供的 `webServer` / `settings` 能力；
  宿主缺这些能力时插件会 fail-closed（不挂路由），而不是半残运行。
- **宿主升级后插件被静默跳过**：宿主只会加载 profile 清单 `dsh.profile.bundles` 里的 bundle。
  新版宿主重建 profile 清单时若漏掉这一条，本插件会**整体消失且不报错** —— 设置页没有这一项、
  `/service-portal/api/status` 返回 404。判据：`curl http://127.0.0.1:<端口>/service-portal/api/status`
  连不上就是没加载（不是"没启动门户"）。处理：在「插件」面板里把 `dsh-service-portal` 重新打开，
  或把 `"dsh-service-portal"` 写回 `~/.dsh/profiles/<profile>/package.json` 的
  `dsh.profile.bundles` 后重启宿主。
- **Windows / macOS / Linux 均已验证**：`cloudflared` 的探测路径按平台与常见安装位置推导，
  若你的安装位置不在候选内，在设置页填 `cloudflaredPath` 即可显式指定
  （填了不存在的路径时，设置页会明确说是"填错了"而不是"没装"，两者要分别处理）。

## 免责声明

- 本项目**仅供个人学习和研究使用**，仅用于把**你自己拥有或有权访问**的本机服务对外提供，
  请勿用于商业用途或超出个人合理使用的场景。
- **公网暴露是你自己的决定，风险自担**。开启公网访问后，任何拿到该地址与口令的人都能访问
  你发布的节点（能增删、开放或屏蔽节点，但动不了上游程序）。请勿在公网长期暴露管理口令，
  用完后及时「关闭公网」。
- 使用者需遵守 Cloudflare 的服务条款；因使用本项目产生的任何后果（包括但不限于域名被回收、
  隧道被限制、服务中断、数据暴露），由使用者自行承担。
- 本项目作者不对任何因使用或滥用本项目产生的直接或间接损失负责。
- 本项目与 Cloudflare、DeepSeek 均无关联，未获其授权或认可；文中出现的名称仅用于描述
  兼容关系，其商标权利归各自所有。

## 未做

- **固定自有域名**：需要 named tunnel + ingress。现在每次启动都是随机 trycloudflare 域名。
- **cloudflared 自动下载**：本项目复用本机已有的那份（dsh-pocket 会多镜像源下载）。
- **服务健康检查定时刷新**：现在是页面刷新时探测存活，没有后台定时器。

## 致谢

本项目的实现建立在他人已公开的工作之上。以下内容如实标注来源与许可证，我们对此保持充分尊重：

### 连接内核的参照

本项目的**门户形态**（门户网页、内网+外网双入口、按 Host 分类的认证强度）明确参照了
[shaobeichen/dsh-pocket](https://github.com/shaobeichen/dsh-pocket)：

> 「把 DeepSeek Harness 装进你的口袋：一个包、一个设置页，手机扫码即同步访问电脑上的
> DSH（局域网 + 公网，实时同屏）。」 —— GPL-2.0

**我们从它学到的设计**（逐条对应到本项目的实现）：

| 它的做法 | 我们的实现 |
| :--- | :--- |
| `classifyHost()` 把 Host 分成 `loopback` / `lan` / `public`，按类别决定认证强度 | `tools/portal_proxy.py::classify_host()`，同一套三分类 |
| **fail-closed**：认不出的 Host 一律当公网（它曾因反着写被绕过，issue #66） | 同样 fail-closed，并有 20 项分类控制检验（含「自建域名必须判为公网」） |
| 公网始终要密码；局域网可开关；loopback 免密 | 内网免密、外网必须口令（用户选定） |
| 登录限速：单 IP 5 次失败锁 60s + 全局阈值 | `RateLimiter`，同样的阈值策略 |
| `cf-connecting-ip` 只在源地址是 loopback 时信任 | `client_ip()`，同一条判定（防伪造绕过限速） |
| 自定义登录页（不弹浏览器原生认证框） | `tools/portal_login.py` |
| 手机扫码即用（二维码 + 移动端适配） | `tools/portal_console.py`（纯 Python 生成 SVG 二维码，不引入依赖） |

**同时说明清楚**：本项目**没有复制 dsh-pocket 的任何代码**。

- 它是 JavaScript（`lib/proxy.mjs` / `lib/tunnel.mjs` / `client/`），本项目的门户是独立的
  Python 实现（`tools/portal_*.py`），两侧语言、结构与命名均不同；
- 双方暴露的 HTTP 接口、口令存储格式、配置文件格式都不兼容；
- 我们借用的是**设计判断**（尤其是 fail-closed 的兜底方向、限速阈值、IP 信任边界这类
  「用血换来的结论」），实现是从零写的。

因此本项目的 MIT 许可不受其 GPL-2.0 **传染**：GPL 约束的是衍生作品的代码分发，而
「参考设计思路、独立实现」不构成衍生作品。我们仍在此**明确致谢并标注其许可**，
一是尊重原作者，二是让读者能自己判断。

> 如果将来要在本项目里**直接搬运它的代码**，那就必须整体转为 GPL-2.0 ——
> 请勿在未确认的情况下混入其源码片段。

### 插件呈现与结构的基线

- [dingminhua/dsh-connect-workbuddy](https://github.com/dingminhua/dsh-connect-workbuddy)
  （MIT，Copyright (c) 2026 LaoDing）— 插件的呈现方式与其保持一致：设置卡片的结构与交互、
  只读的 host↔client 路由形态、`dsh.bundle` manifest 与 npm 发布工程。**品牌图标**
  （`client/icon.ts` 内联的 64px data URI）与其**逐字节相同**，为的是同族插件外观一致。
- [dingminhua/dsh-connect-trae](https://github.com/dingminhua/dsh-connect-trae)（MIT，
  Copyright (c) 2026 LaoDing）、[dingminhua/dsh-subagent-default-model](https://github.com/dingminhua/dsh-subagent-default-model)
  （MIT，Copyright (c) 2026 LaoDing）— `dsm-*` 卡片风格体系与 `row.*` 双语文案键约定的来源，
  经 `dsh-connect-workbuddy` 转引。

### 其他

- [cloudflared](https://github.com/cloudflare/cloudflared)（Apache-2.0）—— 公网隧道。
- [mexiaosqwq/dsh-web-mobile](https://github.com/mexiaosqwq/dsh-web-mobile)（MIT）——
  dsh-pocket 的移动端适配移植自它，本项目未直接使用，但移动端设计的源头在此。

### 说明

以上项目的版权归各自作者所有。本项目采用**借鉴设计思路 + 独立实现**的方式，未整体复制任何
参考项目的源码；关键模块均为独立编写，并在源文件头部注释中标注了所参考的具体项目与模式。
若你发现本项目的标注有遗漏或不当之处，请提交 issue，我们会立即更正。

## 第三方开源依赖

本项目参考的开源项目、其许可证与合规说明，完整记录见
[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。引入新的外部依赖或复用其他项目代码时，
请同步更新该文件并遵守对应许可证要求。

## 许可证

MIT，Copyright (c) 2026 LaoDing。第三方致谢见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。
