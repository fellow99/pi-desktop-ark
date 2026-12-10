# 014 — 插件机制（plugin-platform）· pi-desktop-ark 落点（ArkWeb + 进程内 Node）

> **需求编号:** 014-plugin-platform · **端:** HarmonyOS（ArkWeb + `@fellow99/node-bridge` 进程内 Node）
> **权威规格:** 父工程 [`../../../specs/014-plugin-platform/spec.md`](../../../specs/014-plugin-platform/spec.md)
> **Status:** Implemented（适配层）；构建 ⬜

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

## 3. 验证状态

| 项 | 状态 |
|---|---|
| 适配层代码 | ✅ |
| HAP 构建 | ⬜ 需重装载荷（`assemble-payload --apply`） |
| 真机功能 | ⬜ 待安排 |
