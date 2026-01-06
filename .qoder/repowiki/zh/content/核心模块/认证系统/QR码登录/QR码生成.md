# QR码生成

<cite>
**本文引用的文件**
- [AuthQrCode.tsx](file://src/components/auth/AuthQrCode.tsx)
- [auth.ts（方法）](file://src/api/gramjs/methods/auth.ts)
- [auth.ts（客户端）](file://src/lib/gramjs/client/auth.ts)
- [updates.ts](file://src/api/types/updates.ts)
- [initial.ts（apiUpdaters）](file://src/global/actions/apiUpdaters/initial.ts)
- [serverTime.ts](file://src/util/serverTime.ts)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能考量](#性能考量)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)

## 简介
本文件围绕 telegram-tt 中的“二维码登录”能力，系统性梳理从会话标识创建、随机令牌生成与会话状态初始化，到二维码数据编码、刷新策略（轮询间隔、过期处理、错误恢复），再到前端组件渲染与交互的完整链路。文档以 AuthQrCode 组件为核心入口，结合后端 API 方法与客户端流程，给出可操作的实现参考与可视化时序图，帮助开发者快速理解并扩展 QR 登录功能。

## 项目结构
与 QR 登录相关的关键模块分布如下：
- 前端组件：AuthQrCode.tsx 负责渲染 QR 容器、调用 QR 库生成 SVG、在连接就绪后注入数据并挂载动画。
- 后端 API 方法：auth.ts（方法）负责将服务端生成的登录令牌与过期时间封装为更新消息，触发授权状态切换。
- 客户端流程：auth.ts（客户端）通过 ExportLoginToken 循环拉取新令牌，结合过期时间进行超时控制；监听 UpdateLoginToken 更新以判定扫描完成。
- 全局状态更新：initial.ts（apiUpdaters）接收授权状态更新，写入全局状态并驱动 UI 切换。
- 时间同步：serverTime.ts 提供服务端时间偏移计算，用于过期判断。

```mermaid
graph TB
subgraph "前端"
AQC["AuthQrCode.tsx<br/>渲染QR容器与SVG"]
end
subgraph "后端API"
AM["auth.ts方法<br/>onRequestQrCode封装令牌与过期"]
end
subgraph "客户端"
AC["auth.ts客户端<br/>ExportLoginToken循环+过期超时+UpdateLoginToken监听"]
end
subgraph "全局状态"
IU["initial.tsapiUpdaters<br/>updateAuthorizationState写入qrCode"]
end
ST["serverTime.ts<br/>getServerTime()"]
AC --> AM
AM --> IU
IU --> AQC
AC --> ST
```

图表来源
- [AuthQrCode.tsx](file://src/components/auth/AuthQrCode.tsx#L31-L140)
- [auth.ts（方法）](file://src/api/gramjs/methods/auth.ts#L72-L85)
- [auth.ts（客户端）](file://src/lib/gramjs/client/auth.ts#L263-L329)
- [initial.ts（apiUpdaters）](file://src/global/actions/apiUpdaters/initial.ts#L130-L175)
- [serverTime.ts](file://src/util/serverTime.ts#L11-L13)

章节来源
- [AuthQrCode.tsx](file://src/components/auth/AuthQrCode.tsx#L31-L140)
- [auth.ts（方法）](file://src/api/gramjs/methods/auth.ts#L72-L85)
- [auth.ts（客户端）](file://src/lib/gramjs/client/auth.ts#L263-L329)
- [initial.ts（apiUpdaters）](file://src/global/actions/apiUpdaters/initial.ts#L130-L175)
- [serverTime.ts](file://src/util/serverTime.ts#L11-L13)

## 核心组件
- AuthQrCode.tsx
  - 使用 useAsync 初始化 QR 库实例，配置尺寸、圆角、纠错等级等参数。
  - 使用 useLayoutEffect 在连接就绪且存在令牌时，将令牌拼接为 tg://login?token=... 的数据字符串，调用 QR 实例更新并挂载到容器。
  - 通过 StrictDOM 开关与延迟，避免 DOM 操作对布局造成抖动。
  - 未挂载时显示加载态，支持返回上一步与切换语言等交互。

章节来源
- [AuthQrCode.tsx](file://src/components/auth/AuthQrCode.tsx#L31-L140)
- [AuthQrCode.tsx](file://src/components/auth/AuthQrCode.tsx#L102-L136)

## 架构总览
QR 登录的端到端流程如下：
- 客户端发起导出登录令牌请求，服务端返回令牌与过期时间。
- 客户端将令牌与过期时间通过回调传给前端，前端进入等待扫描状态。
- 前端渲染 QR 并在连接就绪后注入数据。
- 扫描完成后，服务端推送 UpdateLoginToken，客户端据此完成登录并进入就绪状态。
- 全局状态更新驱动 UI 切换与后续流程。

```mermaid
sequenceDiagram
participant Client as "客户端(auth.ts)"
participant API as "后端API(auth.ts)"
participant Front as "前端(AuthQrCode.tsx)"
participant Store as "全局状态(initial.ts)"
Client->>API : 导出登录令牌(ExportLoginToken)
API-->>Client : 返回{token, expires}
Client->>Front : 回调qrCode({token, expires})
Front->>Front : useAsync初始化QR库并配置样式
Front->>Front : 连接就绪后生成data=tg : //login?token=...
Front->>Front : qr.update({data})并append到容器
Store-->>Front : updateAuthorizationState(authorizationStateWaitQrCode, qrCode)
Client->>Client : 监听UpdateLoginToken或超时(基于expires-serverTime)
Client-->>Store : 授权成功后updateAuthorizationState(authorizationStateReady)
Store-->>Front : 触发UI切换
```

图表来源
- [auth.ts（客户端）](file://src/lib/gramjs/client/auth.ts#L263-L329)
- [auth.ts（方法）](file://src/api/gramjs/methods/auth.ts#L72-L85)
- [AuthQrCode.tsx](file://src/components/auth/AuthQrCode.tsx#L76-L136)
- [initial.ts（apiUpdaters）](file://src/global/actions/apiUpdaters/initial.ts#L130-L175)

## 详细组件分析

### 会话标识创建与令牌生成
- 令牌生成与过期时间由客户端循环请求导出登录令牌获得，随后携带过期时间回调前端。
- 服务端封装令牌为更新消息，前端据此进入等待扫描状态。

关键点
- 客户端循环导出登录令牌，每次拿到新的 token 与 expires。
- 基于 expires 与服务端时间差计算超时，避免无限轮询。
- 将 token 通过回调传递给前端，前端写入全局状态并渲染 QR。

章节来源
- [auth.ts（客户端）](file://src/lib/gramjs/client/auth.ts#L263-L329)
- [auth.ts（方法）](file://src/api/gramjs/methods/auth.ts#L72-L85)
- [initial.ts（apiUpdaters）](file://src/global/actions/apiUpdaters/initial.ts#L130-L175)

### 会话状态初始化
- 当收到 authorizationStateWaitQrCode 更新时，全局状态写入 qrCode 字段，前端组件读取该字段并开始渲染。
- 前端组件在连接就绪后才执行 QR 注入，确保 DOM 可用。

章节来源
- [initial.ts（apiUpdaters）](file://src/global/actions/apiUpdaters/initial.ts#L130-L175)
- [AuthQrCode.tsx](file://src/components/auth/AuthQrCode.tsx#L102-L136)

### 二维码数据编码机制
- 数据前缀固定为 tg://login?token=，后接服务端下发的 Base64URL 风格令牌。
- QR 库配置包含尺寸、圆角、纠错等级等，最终输出 SVG 渲染到容器。

章节来源
- [AuthQrCode.tsx](file://src/components/auth/AuthQrCode.tsx#L37-L41)
- [AuthQrCode.tsx](file://src/components/auth/AuthQrCode.tsx#L76-L98)
- [AuthQrCode.tsx](file://src/components/auth/AuthQrCode.tsx#L112-L122)

### QR 码刷新策略与过期处理
- 客户端在每次导出令牌后，同时启动一个基于 expires-serverTime 的超时任务，若超时则重新导出下一轮令牌。
- 客户端还监听 UpdateLoginToken 更新，一旦收到即认为扫描完成，提前结束轮询。
- 前端仅在连接就绪时注入 QR 数据，避免网络异常导致的无效渲染。

章节来源
- [auth.ts（客户端）](file://src/lib/gramjs/client/auth.ts#L263-L329)
- [serverTime.ts](file://src/util/serverTime.ts#L11-L13)

### 错误恢复机制
- 若用户在扫描界面返回常规手机号登录，客户端捕获错误并重启电话号码登录流程。
- 若扫描失败或出现特定错误，客户端会抛出异常并交由上层处理，前端根据全局状态提示或重试。

章节来源
- [auth.ts（客户端）](file://src/lib/gramjs/client/auth.ts#L306-L320)

### AuthQrCode 组件实现要点
- 使用 useAsync 异步加载 QR 库并初始化实例，避免阻塞首屏。
- 使用 useLayoutEffect 在连接就绪且存在令牌时注入数据并挂载到容器。
- 通过 StrictDOM 开关与延迟，减少布局抖动风险。
- 未挂载时显示加载态，提升用户体验。

章节来源
- [AuthQrCode.tsx](file://src/components/auth/AuthQrCode.tsx#L76-L136)

## 依赖关系分析

```mermaid
graph LR
AQC["AuthQrCode.tsx"] --> IU["initial.tsapiUpdaters"]
IU --> UPD["updates.ts授权状态类型"]
AC["auth.ts客户端"] --> AM["auth.ts方法"]
AC --> ST["serverTime.ts"]
AM --> IU
```

图表来源
- [AuthQrCode.tsx](file://src/components/auth/AuthQrCode.tsx#L102-L136)
- [initial.ts（apiUpdaters）](file://src/global/actions/apiUpdaters/initial.ts#L130-L175)
- [updates.ts](file://src/api/types/updates.ts#L54-L83)
- [auth.ts（客户端）](file://src/lib/gramjs/client/auth.ts#L263-L329)
- [auth.ts（方法）](file://src/api/gramjs/methods/auth.ts#L72-L85)
- [serverTime.ts](file://src/util/serverTime.ts#L11-L13)

章节来源
- [AuthQrCode.tsx](file://src/components/auth/AuthQrCode.tsx#L102-L136)
- [initial.ts（apiUpdaters）](file://src/global/actions/apiUpdaters/initial.ts#L130-L175)
- [updates.ts](file://src/api/types/updates.ts#L54-L83)
- [auth.ts（客户端）](file://src/lib/gramjs/client/auth.ts#L263-L329)
- [auth.ts（方法）](file://src/api/gramjs/methods/auth.ts#L72-L85)
- [serverTime.ts](file://src/util/serverTime.ts#L11-L13)

## 性能考量
- QR 初始化采用异步懒加载，避免首屏阻塞。
- 仅在连接就绪时注入数据，降低无效渲染成本。
- 通过 StrictDOM 开关与延迟，减少 DOM 操作对布局的影响。
- 轮询与过期超时结合，避免长时间空转。

[本节为通用建议，不直接分析具体文件]

## 故障排查指南
- 无 QR 显示
  - 检查连接状态是否为就绪，以及是否存在令牌。
  - 确认 useLayoutEffect 分支条件满足。
- 二维码不更新
  - 确认前端已注入 data=tg://login?token=... 并调用 qr.update。
  - 检查是否处于 StrictDOM 环境，确认延迟开启与关闭时机。
- 扫描后无响应
  - 确认客户端是否收到 UpdateLoginToken 或是否因过期而提前结束轮询。
  - 检查全局状态 authorizationState 是否切换至 ready。
- 令牌过期
  - 确认服务端时间偏移正确，避免过期判断偏差。

章节来源
- [AuthQrCode.tsx](file://src/components/auth/AuthQrCode.tsx#L102-L136)
- [auth.ts（客户端）](file://src/lib/gramjs/client/auth.ts#L263-L329)
- [initial.ts（apiUpdaters）](file://src/global/actions/apiUpdaters/initial.ts#L130-L175)
- [serverTime.ts](file://src/util/serverTime.ts#L11-L13)

## 结论
telegram-tt 的 QR 登录通过“客户端轮询导出令牌 + 服务端推送扫描结果”的双通道设计，实现了稳定可靠的扫码登录体验。前端组件仅负责渲染与注入数据，后端负责令牌生成与状态推进，全局状态统一协调 UI 切换。遵循本文所述的数据编码、刷新策略与错误恢复机制，可为 QR 登录功能提供清晰的实现路径与扩展空间。