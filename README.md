# Pi Desktop · HarmonyOS Edition（`pi-desktop-ark`）

> **定位：HarmonyOS Edition**（HarmonyOS 版）—— Pi Desktop 的鸿蒙版别（另一个 Electron-on-鸿蒙版别
> `pi-desktop-hos` 已**停止维护归档**：[github.com/fellow99/pi-desktop-hos](https://github.com/fellow99/pi-desktop-hos)，
> 本工程自 0.26.1 起不再依赖它的 pi-dist 载荷，改为本工程自闭环产出）。本版**不带任何 Chromium/Electron**：
> **进程内 Node.js 运行时**（`@fellow99/node-bridge`）+ 端上 `pi-web` 服务 + **ArkWeb** 渲染前端；
> 功能目标是与 Electron on HarmonyOS 版对齐。

| 项 | 值 |
| --- | --- |
| 版别 | **HarmonyOS Edition**（`pi-desktop-ark`） |
| 应用名（桌面/窗口标签）/ 包名 | Pi Desktop Ark / `top.fellow99.pi.PiDesktopArk` |
| 目标设备 | `2in1` / `tablet` / `phone` / `tv`（同一产物，四种形态均已声明；已在 2in1、tablet、phone 真机完成第 0 级验证；`tv` 未测） |
| 后端 | `@fellow99/node-bridge` + `@fellow99/node-runtime`（均 ohpm 中心仓包）起的 Node v24.2.0（进程内，`dlopen` + `node::Start`） |
| 前端 | ArkWeb 加载 `http://127.0.0.1:<port>/`（页面由本地服务渲染，同源零 CORS） |
| 当前状态 | **0.27.1（基于 0.27.0 基线的补丁版本：插件平台第二轮 + Windows npm 安装修复）**；0.27.0 已构建并通过 OHOS QEMU 容器验证：HAP 未签名 138,522,459 B / 本地调试签名 138,574,546 B（`pack.info` 2700/0.27.0；载荷 SHA-256 `3af1173d1034…` 包内 `pi-web 0.27.0`）；容器内 `smoke.sh ARK_CHECK=1` 通过（首次 TCG 解包约 5.5 min 超 180s 等待，二次启动 87s 就绪），DeepSeek Key / 沙箱工作区 / 文本与图片对话 / 会话导出 / 选择器 3 根契约通过，终端按能力清单为 unsupported（501）、codemode 在 jitless 下不可用；详见父工程 `logs/20270101-1/TEST_REPORT.md`（上一轮 0.25.0：未签名 HAP 构建通过（138,547,004 B）；debug 签名 HAP 在 HUAWEI MateBook Pro `HAD-W32`（HarmonyOS 7.0.0）真机复验通过**：安装启动、版本徽标 `web 0.25.0 · pi 1.11.0`、历史会话加载与实时文本对话（DeepSeek 回复））；0.17.0 真机已过（新包名 `top.fellow99.pi.PiDesktopArk` 首装轮，2026-11-16）**：启动编排 / 版本徽标（web 0.17.0 · pi 1.5.2）/ DeepSeek Key / 沙箱工作区 / 文本对话 / 图片附件管线（字节级一致；模型视觉受 DeepSeek 端限制，设备端 python3 像素分析替代路径有效）/ **Git 扩展本地生命周期全链（🔧 → ✅）** / 会话导出（🔧 → ✅）/ 设备侧套件 model 2/2 · 204-unit 26/0 · 204-e2e 17/0 · 108-fetch 14/0 · 108-photon 22/0，见 [`docs/004-真机验证记录-0.17.0.md`](docs/004-真机验证记录-0.17.0.md)。历史：第 0 级真机（2in1/tablet/phone）、0.15.0 轮（`docs/003`）。遗留：多设备矩阵、部分能力真机专项（见 [`docs/001-能力复刻评估.md`](docs/001-能力复刻评估.md) 各 E 项与父工程 [`docs/能力对照清单.md`](../docs/能力对照清单.md)） |
| 规划文档 | [`docs/000-工程规划.md`](docs/000-工程规划.md)（v0.1，**结论以它为准**）；运行时契约见 [ohos-node-bridge](https://github.com/fellow99/ohos-node-bridge) `docs/000-工程规划.md` §6 |

## 目录

```
pi-desktop-ark/
├── AppScope/app.json5              # 包名 / 版本 / 图标
├── entry/                          # 主模块（HAP）
│   ├── src/main/ets/entryability/  # EntryAbility（形态取编译期常量；--ps 仅设备侧用例通道）
│   ├── src/main/ets/pages/Index.ets# 主界面：状态条 + ArkWeb（boot 页 → 本地服务页）
│   ├── src/main/ets/app/           # PiDesktopRuntime：启动/探活编排（消费方逻辑）
│   ├── src/main/ets/common/        # 常量与日志（含 BuildConfig：编译期形态开关）
│   ├── src/main/resources/rawfile/ # boot.html（首屏，必须有）
│   └── src/main/resources/resfile/pi-web/  # ← 应用载荷落点（gitignored，见其 README）
├── scripts/                        # 载荷组装等构建脚本（assemble-payload.mjs 为核心）
├── vendor/node-bridge-payload/     # 库载荷三件 vendored（bootstrap/host/tar-extract，不随 HAR 分发）
├── hvigorfile.ts                   # 签名注入（仓库内不落密钥）
└── signing.debug.local.json.sample # 签名材料模板
```

## 插件平台（需求 014-plugin-platform）

与 `pi-desktop` 同套契约，本壳也承载**专属插件平台** —— 三层机制各归各位：

| 层 | 机制 | 归属 |
|---|---|---|
| **pi（agent 内核）** | TypeScript 扩展（`ExtensionAPI`：工具/命令/事件/provider）、Skills、prompt 模板、主题、Pi Packages、MCP —— 从 `~/.pi/agent/` 与 `.pi/` 加载，项目信任门控 | 上游 |
| **pi-web（浏览器 UI）** | 进程内复用 pi 扩展系统，另加三个集成钩子：web 卡片（ADR 0008）、会话行右键菜单、会话保活注册表 | 上游 |
| **本壳** | 插件 = 带 `PiDesktop` manifest 标识的普通 npm/git 包：一个 Node 入口 + 可选自包含 UI 模块（沙箱 iframe）+ 声明式设置分区。槽位来自**一条上游补丁**（`patches/v0.27.0/0000-plugin-platform.patch`，`P014-1`）：右面板标签页、动态注册设置分区、同源 `/api/platform-plugins/*` + SSE | 本工作区 |

- **三层一句话**：pi = harness 扩展系统（`ExtensionAPI`：工具/命令/provider/事件钩子 + skills/prompts/themes/Pi Packages）；pi-web = 进程内复用该扩展系统 + 唯一自有通道 web cards + 给嵌入方三个钩子；本壳 = `PiDesktop` manifest 路由、npm/git 包、构建期补丁开槽位（右面板标签/设置分区注册表/同源 `/api/platform-plugins/*` + SSE）。
- 沟通仍守数据面纪律：同源 HTTP 上行、SSE 下行 —— 无 socket、无额外端口。
- **仅进程内模式**（与 Electron 壳不同）：进程内 Node 运行时（`--jitless`，库进程级）无法 fork 子进程 ⇒ `runtime: "isolated"` 降级为进程内 + WARN；权限为声明/展示/日志口径，不硬强制。
- 插件安装于 `~/.pi-desktop/plugins-install/`，绝不污染 `~/.pi/agent`。
- **设计与契约**：[`../docs/014-插件机制.md`](../docs/014-插件机制.md) · [`../specs/014-plugin-platform/`](../specs/014-plugin-platform/)。

## 构建

```bash
# ⓪ 载荷自闭环（0.26.1 起）：本工程自己产出 pi-dist，不依赖 ../pi-desktop-hos。
#    顺序：prepare-next（pi-web npm ci + 本工程补丁幂等 + next build）→ collect-pi（组装
#    pi-dist：裁剪 node_modules + 内置 WASM SWC + web 品牌）→ assemble-payload（补丁标记
#    校验 → 裁剪 → resfile/pi-web/pi-web.tar.gz + 版本）。
#    前置：同级目录存在 ../pi-web（v0.27.0）、../pi（pi v1.12.0）、../assets（品牌物料）。
#    载荷新鲜度断言以包内 package.json 版本 + 运行时 /api/app-update 为准（docs/004 §7）。

# ⓪½ 依赖安装（主包 API + 运行时引擎，均来自 ohpm 中心仓）—— 必须先做，否则 HAP 里没有 Node
ohpm install                              # @fellow99/node-bridge@0.1.0 + @fellow99/node-runtime@24.2.0

# ① 载荷生产（pi-dist/ 派生目录，不入库）
node scripts/prepare-next.mjs             # pi-web npm ci（缺时）+ 补丁幂等 + next build --webpack + 回退补丁
node scripts/collect-pi.mjs               # 组装 pi-dist/（依赖闭包裁剪 + WASM SWC + 品牌）

# ② 载荷组装（补丁标记校验 → 裁剪 → resfile/pi-web/pi-web.tar.gz + 版本）
node scripts/assemble-payload.mjs --apply

# ③ 构建 HAP
export DEVECO_SDK_HOME='D:\oh-workspace\command-line-tools\sdk'
export PATH="/d/oh-workspace/DevEco Studio/tools/node:$PATH"
cmd //c "D:\oh-workspace\command-line-tools\bin\hvigorw.bat assembleHap --mode module -p product=default -p buildMode=debug --no-daemon"
# 产物：entry/build/default/outputs/default/entry-default-signed.hap（有签名材料时）
#       没有签名材料则产出未签名包
```

## 装机前必须知道的两件事

| # | 事项 | 说明 |
| --- | --- | --- |
| 1 | **调试签名** | 已在 DevEco 为 `top.fellow99.pi.PiDesktopArk` 生成（证书与包名绑定）。材料写在 `build-profile.json5` 的 `signingConfigs` 里；也可改用 `signing.debug.local.json` + 环境变量覆盖 |
| 2 | **运行形态 = compat（--jitless），现役 ACL 0 项** | 声明面 **20 项 requestPermissions + 1 项 definePermissions + `taskKeeping`**（2026-11-03 对齐 `dsh-desktop-ark` 收窄：在上轮剪贴板/桌面/持久化基础上去除 `kernel.ALLOW_WRITABLE_CODE_MEMORY`──运行期按 `BuildConfig.NODE_MODE=compat` 走 `--jitless`，无需 JIT 内存权限；文档/下载两项 normal 级保留用于点 Tab 时授权）。⇒ **签名不再依赖任何 ACL**，DevEco 自动调试 Profile（`allowed-acls` 只需 `READ_WRITE_{DOCUMENTS,DOWNLOAD}_DIRECTORY` 两项）即可通过；背景与代价见 [`docs/ACL配置.md`](docs/ACL配置.md)、[`docs/ACL-无ACL评估.md`](docs/ACL-无ACL评估.md) |

> **签名材料与 git**：DevEco 的「自动生成签名」会把证书路径与**本机加密口令**直接写进
> `build-profile.json5`（该文件本身入库，所以会表现为**本地未提交改动** —— 请勿把它提交进仓库）。
> `hvigorfile.ts` 不会覆盖它：只有提供 `signing.<mode>.local.json` 或证书环境变量时才注入自己的材料，
> 否则如实使用 `build-profile.json5` 里的配置（并补上 `products[].signingConfig` 指针 —— 少了这个指针，
> 即便材料在也**静默产出未签名包**）。

## 运行形态：**编译期固定为 compat（`--jitless`）**

本版**不做运行期形态切换**，形态是构建期常量（`entry/src/main/ets/common/BuildConfig.ets` 的 `NODE_MODE`）：

| 决策 | 内容 |
| --- | --- |
| ① **所有 `deviceTypes` 默认走 compat（`--jitless`）** | `2in1` / `tablet` / `phone` / `tv` 一视同仁，默认 `NODE_MODE = 'compat'` |
| ② **不做运行期切换，只在编译期切换** | 运行期**没有**调试参数（`probeFlags` / `piNodeMode` 已移除）、没有设置项、没有 ACL 探测参与决策；出 jit 变体 = 改 `BuildConfig.NODE_MODE = 'jit'` 后重新构建 |
| ③ **compat 形态禁用 code-mode** | 代码沙箱（`quickjs-wasi`）依赖 `WebAssembly`，compat 下自检即失败 ⇒ code-mode 工具**不注册**，本版不提供替代沙箱 |

为什么是 compat：`--jitless` 是**进程级**形态，而进程内 Node 每进程只能起一次、失败即终态（`@fellow99/node-bridge` 运行时契约 §2.6）——
一次形态误判就是整机不可用（`@fellow99/node-bridge` 运行时契约 §2.6）。且实测证明"权限位授予"不能当 JIT 可用性预检：手机 `JUY-AL80` 上
`ohos.permission.kernel.ALLOW_WRITABLE_CODE_MEMORY` 查询为**已授予**，按 jit 启动仍在 `libnode_bridge` 内
**SIGTRAP** 秒崩（同一 HAP 改 compat 则 1.6 s 正常就绪）。

compat 的代价（逐项核对见 [`docs/ACL-无ACL评估.md`](docs/ACL-无ACL评估.md) §10）：
**真正缺失只有 code-mode**；其余是变慢（V8 热循环 7–10×、超限图重编码最坏 25–30 s）与调试信息降级（无 source map）；
MCP 工具从"预声明"变为经 `tool_search` 按需发现（仍可用）。对话/SSE、图片与视觉识图、Git 扩展、文件与 `bash` 工具、
ArkWeb 页面渲染**均不受影响**（同一份 WASM 依赖链已在载荷侧改掉：`next.config` 预编译 `.mjs`、纯 JS `fetch` 垫片、纯 JS `photon`）。

每台设备的形态判定都会落盘为 `<filesDir>/payload/node-mode.json`（`mode` / `reason` / `flags` / `deviceType` / `deviceModel`），
便于在没有 hilog 的机型（如手机）上归因。

## 运行时状态与被观测的事实

- 运行时与库一律取自 **ohpm 中心仓包**：`@fellow99/node-bridge`（ArkTS API + NAPI 引导件）+
  `@fellow99/node-runtime@24.2.0`（`libnode.so` + `libc++_shared.so` 随 HAP 合并）；
  版本与 SHA-256 锁在库侧 `runtime.lock.json`（随主包 rawfile 分发），`ohpm install` 即得；
  历史 `scripts/provision-runtime.sh` 手工投放已退役（本机同名 `.so` 残留会与包内冲突，两种方式择一）；
- 启动链路：`PiDesktopRuntime.launch()` → `NodeRuntime.start()`（投递）→ **探活** `http://127.0.0.1:<port>/`；
  只有探活成功才是 `READY`（`start()` 返回 ok 只代表已投递）；
- 崩溃是**终态**：进程内 Node 无法在应用内重启，只能靠 `<filesDir>/payload/node.log` 取证 + 提示用户重启应用。

## 已知限制（继承自运行时，见 [ohos-node-bridge/docs/000-工程规划.md](https://github.com/fellow99/ohos-node-bridge/blob/main/docs/000-工程规划.md)）

`node::Start` 每进程一次 · `process.cwd() = /` · `process.execPath = /system/bin/appspawn` ·
`os.cpus()` 长度 0 · `dlopen` 实际命中的候选是设备 ABI 目录 `libs/arm64/`（`libs/arm64-v8a/` 与裸名为兼容分支，
✅ 库侧真机实测纠正） · 无 ACL 时必须 `--jitless`。

## 许可

MIT（见 `LICENSE`）。
