# 014 — 插件机制（plugin-platform）· pi-desktop-ark 落点（ArkWeb + 进程内 Node）

> **需求编号:** 014-plugin-platform · **端:** HarmonyOS（ArkWeb + `@fellow99/node-bridge` 进程内 Node）
> **权威规格:** 父工程 [`../../../specs/014-plugin-platform/spec.md`](../../../specs/014-plugin-platform/spec.md)
> **Status:** Implemented（适配层 + 第二轮插件机制 UI 同步）；构建 ⬜

## 1. 本端职责

本端没有 Electron：Node 由 `node-bridge` 在**应用进程内** `dlopen` + `node::Start` 起一份，pi-web 的 Next 服务就跑在它里面。
插件宿主因此**只能 inprocess**——同一个 Node 进程内 `require` 插件入口。

| 面 | 本端落点 |
|---|---|
| 宿主 | 载荷引导脚本（pi-web server 启动处）里 `createPluginHost({ platform: "ark", filesDir, supportsIsolated: false })` |
| 发布 | 同进程全局注册表，供 Next 路由直调 |
| 独立进程 | ❌ 不支持（进程级 `--jitless`/单次 `node::Start`）；`runtime:"isolated"` 降级 inprocess + WARN |
| 原生能力 | 经既有 Node↔ArkTS 桥回调（dialog / notification / clipboard 等在 ArkTS 侧实现） |
| 配置根 | `<context.filesDir>/pi-desktop/` |
| UI | 同一份 pi-web 补丁（`patches/<tag>/`） |

## 2. 本端特有约束

- **FR-014-A01** 宿主 MUST 与 pi-web 服务器同进程（唯一可用的 Node）。
- **FR-014-A02** `isolated` 请求 MUST 降级为 `inprocess` 并记 WARN；权限只能「声明 + 展示 + 告警」。
- **FR-014-A03** 原生能力 MUST 经既有桥（`node-bridge` 的消息通道），MUST NOT 新建第二条通道。
- **FR-014-A04** 插件安装（npm/git）在端上不可用时，MUST 支持「随载荷预置」的内置插件目录。

## 2.1 第二轮更新（2027-01-02）

- 本端与 desktop 共用同一份 pi-web 补丁 `P014-1`（本工程 `patches/v0.27.0/0000-plugin-platform.patch`），第二轮同步更新：
  - `Settings › 插件` 混合平台插件维护界面（「平台」保存目标/列表分组/详情/启停/删除，走 `/api/platform-plugins`）；
  - 右侧面板标签栏「插件」重开菜单（`reopenPluginPanelTab`，`closedTabs` 仅本页内存）；
  - i18n 七语言新增键。
- 平台插件的宿主包修复（Windows npm 执行）与 UI 补丁均由共享 `@fellow99/pi-desktop-plugin-host` 与同一份 pi-web 补丁携带；本端安装能力限制仍见 FR-014-N03 / FR-014-A04（`npm` 不可用时走随载荷预置）。
- 第二轮本端补丁 MUST 与 pi-desktop 的 `patches/v0.27.0/0001-plugin-platform.patch` 逐字节一致。

## 3. 验证状态

| 项 | 状态 |
|---|---|
| 适配层代码 | ✅ |
| HAP 构建 | ⬜ 需重装载荷（`assemble-payload --apply`） |
| 真机功能 | ⬜ 待安排 |
| 第二轮更新（2027-01-02）：P014-1 同步与补丁往返 | ✅ 三端补丁 SHA-256 一致（`1df49f8f…`），pristine v0.27.0 上 apply/reverse 通过 |
