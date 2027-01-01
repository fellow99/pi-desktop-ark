# `patches/` —— 本工程消费的上游补丁集（被 patch 的是 **`pi-web`**）

> 纪律与 `pi-desktop-hos/patches/README.md` §「新增补丁时必须遵守的规则」**同一条**：
> 幂等（先 `--reverse --check`，命中即跳过）· 冲突即终止（绝不 `--3way`）· 可往返
> （应用 → 反向 → 受影响文件 SHA-256 逐条还原）· 按**被 patch 的上游 tag** 建目录 ·
> 只在**独立 detached worktree** 里生成 · 每条登记「触发条件 / 实施时机 / 替代方案」。

> **现状（2027-01-01）**：**6 条**补丁（会话导出守卫 `0004` 已于 v0.26.1 退役），`patches/v0.11.1/` `v0.12.1/` `v0.13.0/` `v0.14.1/` `v0.14.2/` `v0.15.0/` `v0.17.0/` `v0.18.0/` `v0.19.0/` `v0.25.0/` `v0.26.1/` 保留可追溯，当前目录 **`patches/v0.27.0/`**（被 patch 的上游 `pi-web` tag `v0.27.0` `5b5b6ff0`）。
> **v0.24.1（2026-12-24）**：已 rebase 到 `pi-web` tag `v0.24.1`（`21625617`），`patches/v0.24.1/` 7 条全新生成 —— **全部干净应用、零 `.rej`**（仅上下文行号漂移）；pristine v0.24.1 验证 worktree 按序 apply 全绿（7/7）+ 逆序 reverse 回 pristine 全 PASS；`assemble-payload.mjs` 的 `PI_WEB_PATCH_TAG` 已切至 `v0.24.1`（构建脚本常量随本轮发布更新）。
> **v0.22.0（2026-12-10）**：上游 #1979 把 `~/ ` 判断抽出为 `isHomeRelative()`（win32 `~\` 一并支持）并在 `app/api/cwd/validate/route.ts` 导入，致 `0003-cwd-hdc-path-alias-normalize` 与 `0005-directory-picker` 的 validate hunk **上下文漂移**（0005 叠加依赖 0003 先落）。处置：detached worktree 按序应用，0003 的 validate 手工重放 —— **采纳上游 `isHomeRelative`**，保留本补丁的 `if (!requested)` 检查与 hdc 别名归一化；其余 6 条按新基线重生成（hunk 行号顺移，语义逐字不变）；pristine v0.22.0 上按序 apply 全绿（7/7）+ 反向往返回 pristine 全 PASS；`assemble-payload.mjs` `PI_WEB_PATCH_TAG=v0.22.0`。
> **301 退场（2026-11-24）**：`0007-sync-daemon-settings-tab` 已移除（中枢服务同步对接由 `pi-desktop` 单独提供，本工程不再内嵌 sync-daemon）；故目录内编号保留空洞（0006 早在 v0.12.1 并入 0005，0007 本轮退役），不复用既有编号。
> **v0.14.1 重出记录**：上游 **#1462** 在 `components/DirectoryPicker.tsx` 新增 backdrop 按下追踪
> （`backdropPressRef`/`createBackdropPressRef`）并把 `canSelect` 并入 `!loading`、移除 `canCreate`，
> 致 `0005-directory-picker-contract` 与 `0006-directory-picker-permission-flow` **上下文漂移**；
> 已在独立 detached worktree 上**重出**（**保留** #1462 修复语义，在其上重放主目录 Tab 契约 / 权限流），
> `0001/0002/0003/0004` 为 `v0.13.0/` 同内容拷贝。全栈在 pristine v0.14.1 上按序 `git apply` 全 PASS、
> 反向往返回 pristine 全 PASS；`assemble-payload.mjs` `PI_WEB_PATCH_TAG=v0.14.1`。
> **v0.14.2（2026-11-04）**：补丁领域 6 个文件在 v0.14.1→v0.14.2 均无变更 ⇒ `patches/v0.14.1/` 六条直接拷贝为 `patches/v0.14.2/`（逐字节相同），零漂移；已在本轮 pristine v0.14.2 上按序应用 + 反向往返回 pristine PASS；`assemble-payload.mjs` `PI_WEB_PATCH_TAG=v0.14.2`。
> **v0.15.0（2026-11-05）**：上游唯一补丁领域交集是 session-export（`1fbf6c6` 删除被 pi 1.5.0 迭代模板废弃的 `patchExportHtml()`），与本工程 `0004-session-export-runtime-identity-guard` 的 `exportSession()` 改动区域**不重叠** ⇒ `patches/v0.14.2/` 六条直接拷贝为 `patches/v0.15.0/`（逐字节相同）；已在 pristine v0.15.0 上按序累计 dry-run 全绿（14/14，含 hos/android 集合）；`assemble-payload.mjs` `PI_WEB_PATCH_TAG=v0.15.0`。

目录名 = 被 patch 的那一侧的上游 tag（当前 **`v0.27.0`**，即 `pi-web` `5b5b6ff0`）。
上游升级时**新建目录**、旧目录保留可追溯，并同步
`scripts/assemble-payload.mjs` 的 `PI_WEB_PATCH_TAG`。


## 0. 已登记补丁 — `P014-1`

### P014-1 — pi-web 插件平台槽位（面板标签页 + 设置分区注册表化 + `/api/platform-plugins/**`）

| 项 | 内容 |
|---|---|
| 文件 | `patches/v0.27.0/0000-plugin-platform.patch`（UTF-8 / LF，**与 `pi-desktop` 的同名补丁逐字相同**） |
| 全局编号 | `P014-1` |
| 打补丁的上游 | `pi-web` tag **`v0.27.0`**（`5b5b6ff0`） |
| 为什么编号是 `0000-` | 本工程 v0.25.0 目录下已有 `0001`–`0008`；该补丁与它们**无交集**（只新增文件 + 7 处最小插入），但必须先落，故用 `0000` 前缀，避免与既有编号冲突、也不打乱既有补丁的文件名 |
| **触发条件** | 需求 `014-plugin-platform`：pi-web 无 UI 插件插槽（ADR 0008 收窄；CONTRIBUTING 拒收 UI slots beyond a web card）。插件平台需要面板标签页槽与**可动态注册**的设置分区 |
| **实施时机** | 构建期，与其它补丁同一阶段：`prepare-next` / `assemble-payload` 的补丁阶段按文件名排序幂等应用，构建后回退；`../pi-web` 在构建窗口外保持 pristine |
| **替代方案** | ① 复用 web cards（只换工具卡卡体，加不了面板与设置分区，否决）；② 运行时 DOM 注入（依赖上游 DOM、React 重渲染丢弃、升级静默失效，否决）；③ 每插件一条补丁（漂移面随插件数线性增长，否决） |
| **为什么路径是 `/api/platform-plugins/**`** | `/api/plugins/**` 已被 pi-web 自身占用（pi 包管理）。两套概念必须分路径 |
| **载荷门禁** | `assemble-payload` 的 `PI_WEB_PATCH_MARKERS` 含 `platform-plugins` —— 补丁「应用了但没进产物」会被拦下 |
| **回退方式** | 在同一阶段反向应用；本工程关停/回退脚本按登记清单处理 |
| **规格 / 设计** | 父工程 `specs/014-plugin-platform/`、`docs/014-插件机制.md` |

## 0.0 v0.27.0 rebase 记录（2027-01-01）

| 项 | 内容 |
|---|---|
| 上游基线 | `pi-web` tag **`v0.27.0`**（`5b5b6ff0`）· `pi` tag **`v1.12.0`**（`145f6b3a1f`） |
| 生成方式 | 独立 detached worktree @ `v0.27.0`；`v0.26.1` 补丁逐条 `git apply --reject` → 冲突 hunk 手工重放 → 逐条 commit → `git diff` 导出 `patches/v0.27.0/<同名>.patch`；UTF-8 / LF |
| 上游变更（v0.26.1→v0.27.0） | 177 提交 / 528 文件：手机远程访问增强、长会话/多任务性能优化、通知增强、远程桌面插件、复制会话到其他项目、项目移动关联新路径、失败重试、法语界面（新增 `lib/i18n/messages/fr.ts`）、双会话 cookie（#2476）、目录选择器键盘导航（#2597）等 |
| 冲突与处置 | ① `components/DirectoryPicker.tsx`（`0005`）语义冲突：保留我方根 Tab/根围栏/无手动路径输入/权限流，移植上游 #2597 列表键盘导航（方向键/Home/End/左右进目录与返回）、Escape `stopPropagation`、错误提示移出滚动区、`busy` 禁用与 aria 改进；② `app/api/cwd/browse/route.ts`（`0002`/`0003`/`0005`）合并上游 `isPermissionError`（EACCES/EPERM → 403）与现有 roots/contract/路径别名/权限流；③ 新法语包 `fr.ts` 补入 `plugins.*` 7 键 + `directoryPicker.*` 6 键 |
| 验证 | pristine v0.27.0 worktree 顺序 apply 全绿（6/6）；反序 reverse 后 `git status --porcelain` 为空；i18n 七语言包键集/占位符一致 |

## 0.0 v0.26.1 rebase 记录（2026-12-28）

| 项 | 内容 |
|---|---|
| 上游基线 | `pi-web` tag **`v0.26.1`**（`5e5d582f`）· `pi` tag **`v1.12.0`**（`145f6b3a1f`） |
| 生成方式 | 独立 detached worktree @ `v0.26.1`；`v0.25.0` 补丁逐条 `git apply --reject` → 冲突 hunk 手工重放 → 逐条 commit → `git diff HEAD~1 HEAD > patches/v0.26.1/<同名>.patch`；UTF-8 / LF |
| 上游变更（v0.25.0→v0.26.1） | 63 提交 / 250 文件：安卓应用与手机远程访问（beta，#2361）、升级 pi 1.12.0（#2337）、粘贴文件附件（#2314）、Markdown 预览引用（#2354）、系统提示词面板（#2279）、隐藏文件夹排最后（#2318）、移动端 Back 分层关闭（#2278）、会话导出改进程内（#2311）、CLI 启动不写安装目录（#2381）、终端跟随应用主题（#2375）等 UI/性能/安全修复 |
| 冲突与处置 | `SettingsPanel.tsx`（plugin-platform）与 `lib/directory-browser.ts`（directory-picker）上下文冲突：上游 #2278 改 Back 分层、#2318 改排序比较器（隐藏文件夹排最后）；手工重放保留上游语义与本工程目录选择器 / 插件设置分区语义。**`0004-session-export` 丢弃**：上游 #2311 删除 CLI-spawn 路径、改为始终进程内 `exportFromFile`，已取代本工程守卫补丁（用户确认） |
| 验证 | pristine v0.26.1 worktree 顺序 apply 全绿（6/6）；反序 reverse 后 `git status --porcelain` 为空 |

## 0.0 v0.25.0 rebase 记录（2026-12-25）

| 项 | 内容 |
|---|---|
| 上游基线 | `pi-web` tag **`v0.25.0`**（`167d493f`）· `pi` tag **`v1.11.0`**（`968e93846b`，与上轮相同） |
| 生成方式 | 独立 detached worktree @ `v0.25.0`；`v0.24.1` 补丁逐条 `git apply --reject` → 冲突 hunk 手工重放 → 逐条 commit → `git diff HEAD~1 HEAD > patches/v0.25.0/<同名>.patch`；UTF-8 / LF |
| 上游变更（v0.24.1→v0.25.0） | 51 提交 / 206 文件：预览密钥双清单轮换且失败中止启动（`0f36ef55`）、Android Back 用 `CloseWatcher`（`#2229`）、打包启动器改进、i18n 懒加载及 UI/性能修复 |
| 冲突与处置 | `SettingsPanel.tsx`（plugin-platform）、`DirectoryPicker.tsx` / `lib/directory-browser.ts`（选择器补丁）上下文冲突；手工重放保留上游 `useBackToClose` 与 `compareFileNames` 语义，并保留本工程补丁语义；其余补丁带 offset 干净应用 |
| 验证 | pristine v0.25.0 worktree 顺序 apply 全绿（7/7 或 4/4）；反序 reverse 后 `git status --porcelain` 为空 |

## 0.0 v0.24.1 rebase 记录（2026-12-24）

| 项 | 内容 |
|---|---|
| 上游基线 | `pi-web` tag **`v0.24.1`**（`216256170b09d537383fa568cd27c1303ed8bfb4`，`Release v0.24.1`）· `pi` tag **`v1.11.0`**（`968e93846beaa5c881d32ed95dd8b7be072e323f`） |
| 生成方式 | 独立 detached worktree `.tmp/wt-0241`（`git worktree add --detach … v0.24.1`）；按文件名排序逐条 `git apply --reject --whitespace=nowarn` → `git add -A` → 逐条 `git commit` → `git diff HEAD~1 HEAD > patches/v0.24.1/<同名>.patch`（逐条捕获 delta）→ squash 回单提交 `80a6a6e9`「Apply platform patches on v0.24.1」；全目录 **UTF-8 / LF** |
| 上游变更（v0.23.0→v0.24.1） | 45 提交、**197 文件**（+9446/−1079）：`pi` 升级 **1.11.0**、通知开关 #2171、顶栏 Esc 关闭 #2205、工具卡片默认折叠 `8a119efe`、子 agent 环境隔离 #2175/#2176 |
| 冲突与处置 | **7 条全部干净应用，零 `.rej`，无需手工重放**；仅上下文行号漂移（`0000` AppShell/i18n 多处 offset、`0005` i18n offset 5、`0008` offset 33），语义逐字不变。`0000` 仍须先落（新增文件），其余按序依赖前序累计态 |
| 验证 | ① pristine v0.24.1 worktree（`.tmp/wt-verify-0241`）按文件名排序依次 `git apply --check` + `git apply` 全绿（7/7，后序依赖前序）；② 逆序 `git apply --reverse` 后 `git status --porcelain` 为空（完全还原 pristine）；③ 两个 worktree 均已 remove |
| 备注 | `assemble-payload.mjs` 的 `PI_WEB_PATCH_TAG` 仍为 `v0.23.0`，本轮不改脚本 |

## 0.0 v0.22.2 rebase 记录（2026-12-12）

| 项 | 内容 |
|---|---|
| 上游基线 | `pi-web` tag **`v0.22.2`**（`a2d252698c34400704c9bc3bb624ee6025475ed2`，annotated tag，`Release v0.22.2`）· `pi` tag **`v1.10.0`**（`23b38e60d`） |
| 生成方式 | 独立 detached worktree `git worktree add --detach ../.tmp/wt-0222 v0.22.2`；逐条 `git apply`（`0000` 两处 import hunk 手工重放）→ `git add` → `git commit` → `git diff HEAD^ HEAD > patches/v0.22.2/<同名>.patch`；全目录 **UTF-8 / LF** |
| 冲突与处置 | **仅 `0000-plugin-platform` 两处 import 重放**（上游首屏懒加载重构 import 区）；其余 6 条干净应用（上游本轮未触及 ark 补丁所有权区域） |
| 验证 | ① pristine v0.22.2 worktree 按文件名排序依次 `git apply` 全绿（7/7）；② 反序 `git apply --reverse` 后 `git status --porcelain` 为空 |

## 0.0 v0.22.0 rebase 记录（2026-12-10）

| 项 | 内容 |
|---|---|
| 上游基线 | `pi-web` tag **`v0.22.0`**（`50ce24a34544d593df951b905930d95175e9096c`，annotated tag `843212309219f3bb670360a3a3d1f38f22ff3de9`，`Release v0.22.0`）· `pi` tag **`v1.9.0`**（`1a6ac0bd5f435e21e35f1f9314ac24765664820d`） |
| 生成方式 | 独立 detached worktree `git worktree add --detach ../.tmp/wt-022 v0.22.0`；逐条 `git apply`（`0003` validate hunk 手工重放）→ `git add` → `git commit` → `git diff HEAD^ HEAD > patches/v0.22.0/<同名>.patch`；**未经 PowerShell 重定向**，全目录 **UTF-8 / LF** |
| 上游变更（v0.21.0→v0.22.0） | 181 文件（含扩展页脚/页眉、`stop_subagent`、`@` 菜单显式路径、终端多开、samplingParams 编辑等；`isHomeRelative` 自 `lib/directory-browser.ts` 抽出） |
| 冲突与处置 | 7 条中 **5 条无冲突**（`0000`/`0001`/`0002`/`0004`/`0008`，按序累加直接应用）；**`0003-cwd-hdc-path-alias-normalize` 1 处漂移**：`app/api/cwd/validate/route.ts` 导入区 —— 采纳上游 `isHomeRelative`，保留 `if (!requested)` 检查 + hdc 别名归一化 + `describePathForms` hint；`0005-directory-picker` 随 0003 落定后干净应用 |
| 验证 | ① pristine v0.22.0 上按文件名排序**依次** `git apply --check` + `git apply` 全绿（7/7；后序补丁依赖前序已应用）；② 反序 `git apply --reverse` 后 `git status --porcelain` 为空；③ i18n 键集校验：`Object.keys(enMessages)` ⊆ `en` / `zh-CN` / `zh-TW` / `ko` 各语言包键集 |

## 0.0b v0.21.0 rebase 记录（2026-12-06）

| 项 | 内容 |
|---|---|
| 上游基线 | `pi-web` tag **`v0.21.0`**（`0b010e2df52dfedc249a9b573190c46cd7048efb`，annotated tag `e483da43b795eed115a893e000662cf791de14c3`，`Release v0.21.0`）· `pi` tag **`v1.8.0`**（`867444aa64f64a5dd69efe74a620530fa5fd37ea`） |
| 生成方式 | 独立 detached worktree `git worktree add --detach ../.tmp/wt-021 v0.21.0`；逐条 `git apply --reject`（冲突条目手工重放）→ `git add` → `git commit` → `git diff HEAD^ HEAD > patches/v0.21.0/<同名>.patch`；**未经 PowerShell 重定向**，全目录 **UTF-8 / LF** |
| 上游变更（v0.20.0→v0.21.0） | 373 文件，+28978/−13403 |
| 冲突与处置 | 本仓 **2 条**（`0003`、`0005`）上下文漂移；四端合计 6/16 条需手工重放 |
| 验证 | ① pristine v0.21.0 上按文件名排序**依次** `git apply --check` + `git apply` 全绿（6/6；后序补丁依赖前序已应用）；② 反序 `git apply --reverse` 后 `git status --porcelain` 为空；③ i18n 键集校验：`Object.keys(enMessages)` ⊆ `en` / `zh-CN` / `zh-TW` / `ko` 各语言包键集 |

### 本轮变更

| 补丁 | 变更 |
|---|---|
| `0001-terminal-capability-unsupported` | 无冲突，重生成（`app/api/terminal/route.ts`、`lib/terminal-capability.ts` 上游本轮零改动） |
| `0002-cwd-sandbox-root-from-hos-roots` | 无冲突，重生成（`app/api/cwd/browse/route.ts`、`lib/directory-browser.ts` 上游零改动） |
| `0003-cwd-hdc-path-alias-normalize` | **上下文漂移，手工重放**：上游 0.21.0 把 `app/api/agent/new/route.ts` / `app/api/cwd/validate/route.ts` 的错误构造改用 `refusal` / `httpErrorStatus` / `cwdMissingBody`，致本补丁 hunk 拒绝。处置：在上游新版上重放本补丁的 `normalizeHosSandboxPath` 归一化，并**保留上游 `cwdMissingBody` 的 missing-cwd 语义**（ENOENT/ENOTDIR 仍返回 `cwdMissingBody`，叠加本补丁的 `hint`）；`app/api/cwd/browse/route.ts` 可干净应用 |
| `0004-session-export-runtime-identity-guard` | 无冲突，重生成（`app/api/sessions/[id]/export/route.ts` 上游零改动） |
| `0005-directory-picker` | **上下文漂移，三方合并重放**（base=v0.20.0 / ours=本补丁 / theirs=v0.21.0）：保留本补丁的「主目录 Tab + 无自由路径输入 + 权限归因」，**采纳上游的 `motion-open-*` 类与 `var(--danger)` token**，并**保留上游新增的 `browseRef` 乱序响应守卫**（与本补丁的 `navigateTo(directory, rootId)` 合流）；`lib/i18n/messages/{en,ko}.ts` 补入本补丁新增的 6 个 `directoryPicker.*` 键（`zh-CN` / `zh-TW` 可干净应用） |
| `0008-system-back` | 无冲突，重生成。上游重构 `components/AppShell.tsx`，本补丁 `pi-back` 监听 hunk 上下文完整 |

## 0.0c v0.20.0 rebase 记录（2026-12-01）

| 项 | 内容 |
|---|---|
| 上游基线 | `pi-web` tag **`v0.20.0`**（`ef517d7c86c6f2fbc66a901d6ff2f2215f905116`，annotated tag `06b0012e916a188485d5193dc69e2323ca182223`，`Release v0.20.0`）· `pi` tag **`v1.7.0`**（`fb0fe823539f6d04850f6e34748c01f01f212e1f`） |
| 生成方式 | 独立 detached worktree `git worktree add --detach ../.tmp/wt-020 v0.20.0`；逐条 `git apply` → `git add` → `git commit` → `git diff HEAD^ HEAD > patches/v0.20.0/<同名>.patch`；**未经 PowerShell 重定向**，全目录 **UTF-8 / LF** |
| 上游变更（v0.19.0→v0.20.0） | 71 文件，+4089/−988，11 提交 |
| 冲突与处置 | **零冲突**（本仓 6 条；四端合计 16 条）—— 在 pristine v0.20.0 上按文件名排序**依次** `git apply --check` 全绿；仅按新基线重生成 |
| 验证 | ① pristine v0.20.0 上按文件名排序**依次** `git apply --check` + `git apply` 全绿（6/6；后序补丁依赖前序已应用，不可单条孤立校验）；② 反序 `git apply --reverse` 后 `git status --porcelain` 为空 |

### 本轮变更

| 补丁 | 变更 |
|---|---|
| `0001-terminal-capability-unsupported` | 无冲突，重生成（`app/api/terminal/route.ts` 与 `lib/terminal-capability.ts` 上游本轮零改动） |
| `0002-cwd-sandbox-root-from-hos-roots` | 无冲突，重生成（`app/api/cwd/browse/route.ts`、`lib/directory-browser.ts` 上游零改动） |
| `0003-cwd-hdc-path-alias-normalize` | 无冲突，重生成（`app/api/agent/new/route.ts`、`app/api/cwd/validate/route.ts` 上游零改动） |
| `0004-session-export-runtime-identity-guard` | 无冲突，重生成（`app/api/sessions/[id]/export/route.ts` 上游零改动） |
| `0005-directory-picker` | 无冲突，重生成。`components/DirectoryPicker.tsx`、`app/api/cwd/browse/route.ts`、`app/api/host/perm/route.ts`（本补丁新建）、`lib/directory-browser.ts` 上游零改动；`lib/i18n/messages/*.ts` 上游新增键与本补丁键无重叠 |
| `0008-system-back` | 无冲突，仅 hunk 行号随上游更新（`@ -507` → `@ -511`）。上游给 `components/AppShell.tsx` **新增** `handleFileEntryMoved` / `handleFileEntryDeleted` 回调，未触碰 `popstate` / 面板开合逻辑，语义不变 |

## 0.0d v0.19.0 rebase 记录（2026-11-27）

| 项 | 内容 |
|---|---|
| 上游基线 | `pi-web` tag **`v0.19.0`**（`7b77aa1a01a74597280dd5bbc9221195411bddf4`，annotated tag `e5192a7557f73dadea42a76aab785f65597f2197`，`Release v0.19.0`）· `pi` tag **`v1.6.1`**（`ef4a1cfcca62b77ad3558337ff3e1c7f6beeadfe`） |
| 生成方式 | 独立 detached worktree `git worktree add --detach ../.tmp/wt-019 v0.19.0`；逐条 `git apply`（冲突条目手工重放）→ `git add` → `git commit` → `git diff HEAD^ HEAD > patches/v0.19.0/<同名>.patch`；**未经 PowerShell 重定向**，全目录 **UTF-8 / LF** |
| 上游变更（v0.18.0→v0.19.0） | 284 文件，+8976/−2383，44 提交 |
| 冲突与处置 | 见下「本轮变更」 |
| 验证 | ① pristine v0.19.0 上按文件名排序逐条 `git apply --check` + `git apply` 全绿（6/6）；② 反序 `git apply --reverse` 后 `git status --porcelain` 为空 |

### 本轮变更

| 补丁 | 变更 |
|---|---|
| `0001-terminal-capability-unsupported` | **导入重定位**：上游 #1757 给 `app/api/terminal/route.ts` 加了 `import { errorMessage } from "@/lib/errors"`，正好落在本补丁插入 `terminalCapability` 导入的位置。本轮改为插在 `errorMessage` 之后，`GET()` 与 `POST` 能力门位置不变 |
| `0002-cwd-sandbox-root-from-hos-roots` | 无冲突，逐字节沿用 |
| `0003-cwd-hdc-path-alias-normalize` | 无冲突，（**重生成**：hunk 内容逐字不变，`index` 哈希与 hunk 行号随上游重排） |
| `0004-session-export-runtime-identity-guard` | 无冲突（上游改动只在 `Content-Disposition` 抽函数处），（**重生成**：hunk 内容逐字不变，`index` 哈希与 hunk 行号随上游重排） |
| `0005-directory-picker` | **1 处上下文冲突**：同 HOS `0001`，上游把 `components/DirectoryPicker.tsx` 的 `createDirectory` 改用 `readJsonOrThrow` 并把两处错误处理改为 `errorMessage(cause)`。处置：`--exclude=components/DirectoryPicker.tsx` 应用其余文件后，在 v0.19.0 上重放该文件（上游 5 处改动逐一采纳：2 条 import + `createDirectory` + 2 处 `errorMessage(cause)`；`loadDirectories` 仍保留本补丁的 `BrowseError`，需读回 `code`/`permission`/`canRequest`）。补丁 43570 B |
| `0008-system-back` | 无冲突（上游 `components/AppShell.tsx` +45/−22 不在本补丁上下文区间），（**重生成**：hunk 内容逐字不变，`index` 哈希与 hunk 行号随上游重排） |

## 0.0e v0.18.0 rebase 记录（2026-11-22）

| 项 | 内容 |
|---|---|
| 上游基线 | `pi-web` tag **`v0.18.0`**（`2daa0d131eae6c2fd8c2a80872eee01ea3c7a0a1`，annotated tag `38bb6805`，`Release v0.18.0`）· `pi` tag **`v1.6.0`**（`faac585884ae2c013a6b1400f3e9e77f10b34bac`） |
| 生成方式 | 独立 detached worktree `git worktree add --detach ../.tmp/wt-018 v0.18.0`；逐条 `git apply`（冲突条目手工重放）→ `git add` → `git commit` → `git diff HEAD^ HEAD > patches/v0.18.0/<同名>.patch`；**未经 PowerShell 重定向**，全目录 **UTF-8 / LF** |
| 行尾口径修正 | v0.17.0 目录下 19 条补丁中 15 条为 **CRLF**（`pi-desktop/0001` 与四条 `sync-daemon`/`system-back` 系为 LF）。在 LF 工作树（WSL/Linux）上 `git apply` 对 CRLF 补丁必然失败，只有 Git-for-Windows（`core.autocrlf=true`）能容错。本轮起**统一 LF**，与「UTF-8 / LF」纪律一致，并已在 LF 环境下逐条验证可应用 |
| 上游变更（v0.17.0→v0.18.0） | 127 文件，+4874/−946，34 提交 |
| 冲突与处置 | 见下「本轮变更」 |
| 验证 | ① pristine v0.18.0 上按文件名排序逐条 `git apply --check` + `git apply` 全绿；② 反序 `git apply --reverse` 后 `git status --porcelain` 为空（受影响文件 SHA-256 逐条还原） |

### 本轮变更

| 补丁 | 变更 |
|---|---|
| `0001-terminal-capability-unsupported` | **重定位**：上游 #1750 在 `app/api/terminal/route.ts` 顶部新增 `import { cwdMissingBody } from "@/lib/missing-cwd"` 并把 `stat(cwd)` 包进 try/catch 返回 400，致原 hunk 上下文漂移。本轮把能力门的 `import { terminalCapability }` 插到 `cwdMissingBody` 之后、`createTerminal` 之前，`GET()` 与 `POST` 能力门位置不变。语义与上游不重叠（上游判 cwd 存在性，本补丁判 PTY 能力） |
| `0002-cwd-sandbox-root-from-hos-roots` | 无冲突，重新生成 |
| `0003-cwd-hdc-path-alias-normalize` | 无冲突，重新生成 |
| `0004-session-export-runtime-identity-guard` | **删除冗余 hunk 片段**：上游 #1695 已自行加 `/* webpackIgnore: true */`，故本轮保留首 hunk（`runtimeIsSpawnable` 运行时判据）与 `console.warn` 诊断块，删去重复的 import 行改写与 4 行中文说明 |
| `0005-directory-picker` | 无冲突，重新生成 |
| `0008-system-back` | 无冲突，重新生成 |

## 0. 已登记补丁

### `PTY-1` — 终端路由把「平台没有 PTY」报成结构化能力缺失，而不是 500 模块加载错误

| 项 | 内容 |
|---|---|
| 文件 | `patches/v0.12.1/0001-terminal-capability-unsupported.patch`（7,514 B；sha256 `a4589e698cf6cc230c79d2a37687b9efd75bc68d09a3b12aa9813656e4035221`；LF；UTF-8） |
| 全局编号 | `PTY-1`（只增不改、不复用；能力降级补丁，不挂编号需求） |
| 被 patch 的上游 | `pi-web` tag **`v0.12.1`**（`f83b1a502f8e434555a7153fe08e1c135dd65ca9`，与 `Branch_v0.12.1` HEAD 相同） |
| 触及文件（2） | `app/api/terminal/route.ts`（新增 `GET` 能力查询 + `POST` 前置能力门 ⇒ 501）、`lib/terminal-capability.ts`（**新增**，能力事实源与实测 evidence） |
| **触发条件** | 设备上 `POST /api/terminal` 一律 500，`error` 为 `Cannot load the node-pty native terminal module for openharmony-arm64`。平台事实（`pi-desktop-hos/docs/鸿蒙环境能力清单-v0.11.1.md` §REV-2 真机实测）：`/proc/mounts` 325 行里 `devpts` 命中 **0**、`/dev` 是 `devfs`、`/dev/ptmx` 打开返回 `EACCES` ⇒ **平台没有 PTY 设施**，node-pty 永远装不上，重编/重试都不会改变。把「平台能力缺失」报成 500 加载错误会让调用方（和排查者）一直往「装依赖」的方向走。 |
| **实施时机** | `000-scaffold` 收尾（2026-10-17，轮次 5）：应用侧早已把 `terminal.pty = unsupported` 写进能力串（`HostCapabilities.capabilitiesJson()`），但**上游 HTTP 面**仍是 500；本轮把它补上。由 `scripts/assemble-payload.mjs` 在**载荷组装期**幂等应用（见 §1）。 |
| **替代方案** | ① 只在壳侧改文案（诊断面板显示「终端不可用」）：`/api/terminal` 仍对任何调用方返回 500，事实没变（已否决）；② 在 payload 覆盖层里改编译产物（`.next/server/app/api/terminal/route.js`）：那不是上游补丁，升级即碎（已否决）；③ 伪造一个假 PTY：平台没有 `devpts`，做不到，且属「伪造支持」（已否决）。 |
| 语义 | `supported:false` 是**前置门**：`process.platform` ∈ {`openharmony`,`harmonyos`} 时 `POST` 直接返 **501**（不进入 `createTerminal`，因此**永远不会**把原生加载错误抛给客户端）；其余平台走**上游原路径**（失败仍是上游的 500 + 修复指引），行为逐字节不变。`GET /api/terminal` 返回 **200** + 能力标志（与 `/api/web-auth` 的「200 + 标志位」同形；无副作用，供探活/诊断用）。 |
| 状态码为什么是 501（读调用方定的） | 唯一调用方是 `components/TerminalPanel.tsx:191` → `lib/terminal-client.ts#terminalRequest`：`if (!response.ok) throw new Error(data.error ?? …)`，面板 `setError(reason.message)`。所以 `POST` **必须**非 2xx（否则面板会把 `{ok:false}` 当成成功去连 SSE），并且要在 `error` 里给一句人读文案；`501 Not Implemented` 表达「请求合法、本平台无实现可能」，与 400（参数）/403（授权）/500（服务器出错）都区分开。 |
| 往返校验 | 生成时在独立 detached worktree 上验：`git apply --check` 通过 · 应用 → `--reverse --check` 命中（幂等判据）· 应用 → 反向 → `sha256sum` 与 pristine 逐条相同。运行时由 `assemble-payload.mjs` 每次重跑同一套断言，失败即 `exit 2`。 |
| 生成方式 | `git -C ../pi-web worktree add --detach <scratch>/piweb-patch v0.12.1` → 改文件 → `git add -A && git diff --cached > patches/v0.12.1/0001-…patch` → `worktree remove --force`（`../pi-web` 工作树全程零改动）。 |
| 回退方式 | `git -C ../pi-web apply --reverse patches/v0.12.1/0001-terminal-capability-unsupported.patch` |
| 规格 | `pi-desktop-ark/logs/20261016-1/DEV_CHECKLIST.md` §R5、`pi-desktop-hos/docs/鸿蒙环境能力清单-v0.11.1.md` §REV-2 |

### `CWD-1` — 目录选择器的「沙箱」入口取宿主声明的根（`PI_HOS_ROOTS`），不再按父级猜

| 项 | 内容 |
|---|---|
| 文件 | `patches/v0.12.1/0002-cwd-sandbox-root-from-hos-roots.patch`（6,089 B；sha256 `2e37b2ed3fbc5260ac5f0f6f5c033e1447cf119771a1ccb83d246cc88e9cf9a4`；UTF-8） |
| 全局编号 | `CWD-1`（只增不改、不复用；缺陷修复补丁，不挂编号需求） |
| 被 patch 的上游 | `pi-web` tag **`v0.12.1`**（`f83b1a5`） |
| 触及文件（2） | `lib/directory-browser.ts`（新增 `getWorkspaceRoots()`/`findWorkspaceRoot()`；`getBrowseStartDirectory()` 裸打开时用宿主声明的 `sandbox` 根）、`app/api/cwd/browse/route.ts`（新增 `?root=<id>`，未知 id → 400、已声明但不存在 → 404 带 `rootId`/`rootPath`） |
| **触发条件** | 工作区根的**唯一事实源**是宿主应用（ArkTS 侧 `context.filesDir`），上游只认 `homedir()`：选择器只能从沙箱**父级**一层层点进 `workspace`。任何「按父级再拼一个 `workspace`」的写法都会拼出 `…/el2/base/files/workspace`（少了 `haps/<module>`），真机 `GET /api/cwd/browse?path=…` → **404**，用户只能手打绝对路径。 |
| **实施时机** | 本轮缺陷修复（2026-10-17）：由 `scripts/assemble-payload.mjs` 在载荷组装期幂等应用（见 §1）。 |
| **替代方案** | ① 让宿主改 `homedir`：`homedir()` 是库注入的 `HOME`，改它会把 `pi-agent`/`pi-cwd` 等所有派生路径一起挪走（已否决）；② 在 ArkWeb 侧注入 JS 覆盖选择器起点：绕过 API 且随页面重构即碎（已否决）；③ 只报 400 + 提示：用户仍无法一键到达沙箱根（已否决）。 |
| 语义 | `root` 缺失且无 `path` 时：宿主声明的 `sandbox` 根**存在**就落在它上面，不存在退回 `homedir()`（不让选择器停在死目录）；响应新增 `rootId`/`rootPath`，与原状字段并存（向后兼容）。 |
| 生成方式 | `git -C ../pi-web worktree add --detach <scratch>/piweb-patch2 v0.12.1` → 改 → `git diff`（生成后 `worktree remove --force`，`../pi-web` 工作树零改动） |
| 回退方式 | `git -C ../pi-web apply --reverse patches/v0.12.1/0002-cwd-sandbox-root-from-hos-roots.patch` |
| 规格 | `specs/104-host-capabilities-arkts-impl/spec.md` FR-104-026、`docs/已知坑-cwd与沙箱路径.md` |

### `CWD-2` — `hdc shell` 视角的沙箱路径（`/data/app/el2/…`）改写为 el2 别名后再判定

| 项 | 内容 |
|---|---|
| 文件 | `patches/v0.12.1/0003-cwd-hdc-path-alias-normalize.patch`（9,177 B；sha256 `e4cc65c09583298a3dd9f0e1e7fffc42fcdd391e5ac2a42ebe1aec9a30d1acce`；UTF-8） |
| 全局编号 | `CWD-2`（只增不改、不复用；缺陷修复补丁） |
| 被 patch 的上游 | `pi-web` tag **`v0.12.1`**（`f83b1a5`） |
| 触及文件（4） | `lib/hos-sandbox-path.ts`（**新增**：`normalizeHosSandboxPath()` / `describePathForms()`）、`app/api/cwd/validate/route.ts`、`app/api/cwd/browse/route.ts`、`app/api/agent/new/route.ts`（三条 cwd 路由在判定前归一） |
| **触发条件** | 同一个沙箱目录有两种写法：应用认 el2 别名 `/data/storage/el2/base/haps/<module>/files/…`，而开发者在 `hdc shell` 里看到的是 `/data/app/el2/<uid>/base/<bundle>/haps/<module>/files/…`。后者以前一律 **400** `Directory does not exist`（路由把路径直接交给 `statSync`/`existsSync`），把「合法路径」报成「目录不存在」，排查方向从一开始就错。 |
| **实施时机** | 本轮缺陷修复（2026-10-17），与 `CWD-1` 同批应用（`0003` 上下文按 `0002` 之后生成）。 |
| **替代方案** | ① 只在 400 里加提示、不归一：用户仍要手改路径（已否决；本轮取归一，提示同时保留）；② 在宿主侧改写请求体：宿主不在 HTTP 链路上（已否决）；③ 硬编码 uid/bundle：设备/安装形态一变就失效（已否决）。 |
| 语义 | 以 `HOME`（= `context.filesDir`）为锚做**纯字符串重写**：幂等（el2 形态不再匹配）、可逆（不写盘、不缓存，响应回显 el2 形态）、不猜测（`HOME` 不是 el2 形态则原样返回）。400 仍在，并带 `hint`（`received=… expected=… normalized=el2-alias`）。 |
| 生成方式 / 回退方式 | 同上（`--reverse patches/v0.12.1/0003-cwd-hdc-path-alias-normalize.patch`） |
| 规格 | `docs/已知坑-cwd与沙箱路径.md` §2 |

### `FENCE-1` — 目录选择器移除手输路径入口，闭合根围栏（FR-203-007）

| 项 | 内容 |
|---|---|
| 文件 | `patches/v0.15.0/0007-directory-picker-root-fence.patch`（只含 `components/DirectoryPicker.tsx`） |
| 全局编号 | `FENCE-1`（只增不改、不复用；安全属性补丁，挂需求 203） |
| 被 patch 的上游 | `pi-web` tag **`v0.15.0`**（`f130910`），**在 `0006` 之后**（基线 = 0006 应用后的 `DirectoryPicker.tsx`） |
| 触及文件（1） | `components/DirectoryPicker.tsx`：移除 `pathInput` state、`handlePathSubmit`、路径表单 + Go 按钮；`canSelect` 简化；标题栏改为返回按钮 + 只读当前路径，保留「返回上级」 |
| **触发条件** | 0005/0006 的「主目录 Tab + 授权门」已上线，但 **`pathInput` 表单仍可用**：用户可键入任意绝对路径（如 `/`）沿 `?path=` 浏览越出根围栏；而本模块代码注释与 hos 规范（FR-203-007）都宣称「无手动路径输入」—— 代码与声明的安全属性不一致。 |
| **实施时机** | 评审修复（2026-11-07，需求 203 轮）；由 `scripts/assemble-payload.mjs` 载荷组装期幂等应用（`0007` 排最后）。 |
| **替代方案** | ① 就地禁用 input（`disabled`）仍会渲染输入框（误导）；② 只藏 Go 按钮、留回车提交（仍有提交点）；③ 在路由层拒绝任意 `path`（会破坏 pi-web 其它合法用法，也仍留下表单残留）。移除表单是最小且语义一致的闭合。 |
| 往返校验 | pristine v0.15.0 按序 0001…0007 全 PASS；0006 态上正向 → `--reverse --check` 命中（幂等）→ 反向 → 与 0006 态字节一致。 |
| 版本回填 | `v0.14.1/` `v0.14.2/` 的 `DirectoryPicker.tsx` 基座与 v0.15.0 逐字节相同 ⇒ 0007 逐字节拷贝回填；`v0.12.1/` `v0.13.0/` 基座不同（旧式 `canCreate` / 无 `backdropPressRef`），**未回填**（历史 tag 不再构建）。 |
| 规格 | `specs/203-plugin-workspace-picker/` |

## 1. 构建脚本如何消费本目录（已实现，2026-10-17）

`scripts/assemble-payload.mjs` 在 `--apply` 时、**打包 tar.gz 之前**执行「上游补丁阶段」：

```
① 幂等应用 patches/<PI_WEB_PATCH_TAG>/*.patch（按文件名排序，确定性）
   ├ git apply --reverse --check 命中 → 已应用，skip（幂等）
   ├ 否则 git apply --check 命中 → 记录受影响文件 SHA-256（补丁新增的文件记为 null）
   │    ├ git apply → git apply --reverse → 断言 SHA-256 逐条还原（不等即 exit 2）
   │    └ git apply（正式生效）
   └ 两者都失败 → exit 2（绝不 --3way）
② 载荷里没有标记「terminal.pty」⇒ 用**打了补丁的源码**重新编译 pi-web
   （next build --webpack，node 由 --pi-web-node 指定），再把 .next 镜像进 --from（默认 pi-dist）；
   镜像后仍无标记 ⇒ exit 2（不产出「看起来只是没打补丁」的载荷）
③ 打包 → 收尾把 pi-web 还原成 pristine（--keep-patches 可留）
```

因此载荷**不依赖手改 `../pi-web` 工作树**：源码补丁 + 重新编译 + 产物断言三件事都在同一条命令里。
