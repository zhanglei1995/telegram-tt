# Service Worker缓存

<cite>
**本文引用的文件**
- [index.ts](file://src/serviceWorker/index.ts)
- [assetCache.ts](file://src/serviceWorker/assetCache.ts)
- [progressive.ts](file://src/serviceWorker/progressive.ts)
- [download.ts](file://src/serviceWorker/download.ts)
- [pushNotification.ts](file://src/serviceWorker/pushNotification.ts)
- [share.ts](file://src/serviceWorker/share.ts)
- [config.ts](file://src/config.ts)
- [setupServiceWorker.ts](file://src/util/setupServiceWorker.ts)
- [cacheApi.ts](file://src/util/cacheApi.ts)
- [schedulers.ts](file://src/util/schedulers.ts)
- [mediaLoader.ts](file://src/util/mediaLoader.ts)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能与优化](#性能与优化)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)
10. [附录](#附录)

## 简介
本文件系统性梳理并深入解析本仓库中 Service Worker 的缓存实现，重点覆盖以下方面：
- 静态资源缓存：基于资源指纹与扩展名的缓存优先级策略
- 动态内容缓存：渐进式媒体分片下载与流式传输
- 离线支持：通过缓存命中与回退策略提升弱网体验
- 生命周期管理：安装、激活与更新期间的缓存处理
- 版本控制与清理：多账户槽位隔离、缓存命名与清理
- 性能监控与调试：超时控制、日志开关与错误处理
- 不同网络条件下的行为：网络优先与缓存优先策略

## 项目结构
Service Worker 相关代码集中在 src/serviceWorker 目录，并由前端入口在运行时注册与订阅消息。关键文件如下：
- 入口与路由：index.ts
- 资源缓存：assetCache.ts
- 渐进式缓存与下载：progressive.ts、download.ts
- 推送通知与分享：pushNotification.ts、share.ts
- 配置与常量：config.ts
- 客户端注册与消息订阅：setupServiceWorker.ts
- 通用缓存API与调度器：cacheApi.ts、schedulers.ts
- 媒体加载器（调用渐进式/下载接口）：mediaLoader.ts

```mermaid
graph TB
subgraph "浏览器"
UI["页面应用<br/>setupServiceWorker.ts"]
SW["Service Worker<br/>index.ts"]
end
subgraph "SW内部模块"
AC["资产缓存<br/>assetCache.ts"]
PR["渐进式缓存/下载<br/>progressive.ts / download.ts"]
PN["推送通知<br/>pushNotification.ts"]
SH["分享处理<br/>share.ts"]
end
subgraph "配置与工具"
CFG["配置常量<br/>config.ts"]
CA["通用缓存API<br/>cacheApi.ts"]
SCH["调度器<br/>schedulers.ts"]
ML["媒体加载器<br/>mediaLoader.ts"]
end
UI --> |"注册/订阅"| SW
SW --> AC
SW --> PR
SW --> PN
SW --> SH
AC --> CFG
PR --> CFG
PR --> CA
PR --> SCH
PR --> ML
AC --> SCH
PN --> UI
SH --> UI
```

图表来源
- [index.ts](file://src/serviceWorker/index.ts#L1-L93)
- [assetCache.ts](file://src/serviceWorker/assetCache.ts#L1-L70)
- [progressive.ts](file://src/serviceWorker/progressive.ts#L1-L211)
- [download.ts](file://src/serviceWorker/download.ts#L1-L102)
- [pushNotification.ts](file://src/serviceWorker/pushNotification.ts#L1-L283)
- [share.ts](file://src/serviceWorker/share.ts#L1-L82)
- [config.ts](file://src/config.ts#L1-L120)
- [cacheApi.ts](file://src/util/cacheApi.ts#L1-L131)
- [schedulers.ts](file://src/util/schedulers.ts#L1-L226)
- [mediaLoader.ts](file://src/util/mediaLoader.ts#L1-L129)

章节来源
- [index.ts](file://src/serviceWorker/index.ts#L1-L93)
- [config.ts](file://src/config.ts#L55-L70)

## 核心组件
- 资产缓存策略（assetCache.ts）
  - 网络优先策略：对特定扩展名与根路径请求优先尝试网络，失败则回退缓存
  - 缓存优先策略：对带指纹的静态资源使用缓存优先，并在命中无效时清理
  - 超时保护：统一的 withTimeout 包装避免长时间阻塞
- 渐进式缓存与下载（progressive.ts、download.ts）
  - 渐进式分片：按固定大小切片，支持 Range 请求与 206 响应
  - 多账户槽位隔离：为每个账户槽位维护独立缓存空间
  - 下载流式传输：客户端排队并发拉取，服务端以 ReadableStream 输出
- 推送通知与分享（pushNotification.ts、share.ts）
  - 推送：解析数据、去重、展示、点击聚焦、静音/震动等
  - 分享：接收表单数据，转发给对应窗口客户端
- 生命周期与路由（index.ts）
  - 安装：立即跳过等待进入激活阶段
  - 激活：清理旧缓存、claim 所有页面
  - fetch：根据路径与协议选择不同响应策略
- 注册与订阅（setupServiceWorker.ts）
  - 注册 Service Worker，监听 ready，订阅消息并通知客户端已就绪

章节来源
- [assetCache.ts](file://src/serviceWorker/assetCache.ts#L1-L70)
- [progressive.ts](file://src/serviceWorker/progressive.ts#L1-L211)
- [download.ts](file://src/serviceWorker/download.ts#L1-L102)
- [pushNotification.ts](file://src/serviceWorker/pushNotification.ts#L1-L283)
- [share.ts](file://src/serviceWorker/share.ts#L1-L82)
- [index.ts](file://src/serviceWorker/index.ts#L1-L93)
- [setupServiceWorker.ts](file://src/util/setupServiceWorker.ts#L1-L104)

## 架构总览
Service Worker 在安装阶段即激活，在激活阶段清理旧资产缓存并接管所有页面；fetch 事件根据请求路径与协议选择网络优先或缓存优先策略；渐进式与下载路径由专用处理器负责；推送与分享通过消息通道与页面交互。

```mermaid
sequenceDiagram
participant Browser as "浏览器"
participant Reg as "注册器<br/>setupServiceWorker.ts"
participant SW as "Service Worker<br/>index.ts"
participant AC as "资产缓存<br/>assetCache.ts"
participant PR as "渐进式/下载<br/>progressive.ts / download.ts"
participant PN as "推送通知<br/>pushNotification.ts"
participant SH as "分享处理<br/>share.ts"
Browser->>Reg : 加载页面
Reg->>Browser : 注册 Service Worker
Browser-->>Reg : 注册成功
Reg->>SW : 订阅消息
SW->>SW : install(立即激活)
SW->>SW : activate(清理旧缓存, claim)
Browser->>SW : fetch(静态/动态/分享)
alt 静态资源
SW->>AC : 网络优先/缓存优先
AC-->>Browser : 返回响应
else 渐进式/下载
SW->>PR : 处理分片/流式下载
PR-->>Browser : 返回响应
else 分享
SW->>SH : 解析表单并转发
SH-->>Browser : 重定向
end
Browser->>SW : push/notificationclick/message
SW->>PN : 处理推送/点击/消息
```

图表来源
- [setupServiceWorker.ts](file://src/util/setupServiceWorker.ts#L48-L103)
- [index.ts](file://src/serviceWorker/index.ts#L19-L85)
- [assetCache.ts](file://src/serviceWorker/assetCache.ts#L9-L48)
- [progressive.ts](file://src/serviceWorker/progressive.ts#L32-L126)
- [download.ts](file://src/serviceWorker/download.ts#L30-L101)
- [pushNotification.ts](file://src/serviceWorker/pushNotification.ts#L168-L283)
- [share.ts](file://src/serviceWorker/share.ts#L14-L27)

## 详细组件分析

### 资产缓存策略（assetCache.ts）
- 策略选择
  - 网络优先：针对根路径与特定扩展名（如 wasm、html），先尝试网络，失败再回退缓存
  - 缓存优先：对带指纹的静态资源（如 js/css/woff2/json 等），先查缓存，无效则删除并从网络获取
- 超时保护
  - 统一 withTimeout 包裹 fetch/caches 操作，避免长时间阻塞导致 UI 卡顿
- 清理
  - 激活阶段调用 clearAssetCache 删除旧缓存，确保新版本资源生效

```mermaid
flowchart TD
Start(["进入 respondWithCacheNetworkFirst"]) --> TryNet["尝试网络请求(带超时)"]
TryNet --> NetOk{"网络成功?"}
NetOk -- 否 --> Fallback["回退到缓存优先"]
NetOk -- 是 --> Clone["克隆响应用于缓存"]
Clone --> OpenCache["打开资产缓存"]
OpenCache --> PutCache["写入缓存"]
PutCache --> ReturnNet["返回网络响应"]
Fallback --> CacheLookup["打开缓存并匹配"]
CacheLookup --> Hit{"命中且有效?"}
Hit -- 是 --> ReturnCache["返回缓存响应"]
Hit -- 否 --> DelCache["删除无效条目"]
DelCache --> FetchNet["从网络获取"]
FetchNet --> Ok{"网络成功?"}
Ok -- 是 --> PutCache2["写入缓存并返回"]
Ok -- 否 --> ReturnErr["返回错误响应"]
```

图表来源
- [assetCache.ts](file://src/serviceWorker/assetCache.ts#L9-L48)

章节来源
- [assetCache.ts](file://src/serviceWorker/assetCache.ts#L1-L70)
- [index.ts](file://src/serviceWorker/index.ts#L72-L84)

### 渐进式缓存与下载（progressive.ts、download.ts）
- 渐进式缓存
  - Range 解析与默认分片大小：按 0.5MB 切片，限制最大缓存范围（前 2MB）
  - 多账户槽位隔离：为每个账户槽位维护独立缓存名称
  - 缓存键：将起止位置与原始 URL 组合，分别缓存 ArrayBuffer 与 headers
  - 超时控制：单个分片请求超时保护
  - Safari 优化：对首字节进行快速响应，减少预检开销
- 下载流式传输
  - 首包校验：先请求小块数据确认类型与全尺寸
  - 并发队列：固定队列长度，按固定大小持续拉取，使用 ReadableStream 推送
  - 响应头：包含 Content-Length、Content-Type、Content-Disposition

```mermaid
sequenceDiagram
participant Client as "页面客户端"
participant SW as "Service Worker<br/>progressive.ts"
participant Cache as "缓存<br/>cacheApi.ts"
participant Worker as "页面工作线程"
Client->>SW : 发起 ./progressive/xxx (带Range)
SW->>SW : 解析Range/计算分片边界
SW->>Cache : 查询缓存(按账户槽位)
alt 命中
Cache-->>SW : 返回ArrayBuffer与headers
SW-->>Client : 206 Partial Content
else 未命中
SW->>Worker : postMessage 请求分片
Worker-->>SW : 返回分片数据
SW->>Cache : 写入ArrayBuffer与headers(受容量限制)
SW-->>Client : 206 Partial Content
end
```

图表来源
- [progressive.ts](file://src/serviceWorker/progressive.ts#L32-L126)
- [cacheApi.ts](file://src/util/cacheApi.ts#L1-L131)
- [mediaLoader.ts](file://src/util/mediaLoader.ts#L119-L129)

章节来源
- [progressive.ts](file://src/serviceWorker/progressive.ts#L1-L211)
- [download.ts](file://src/serviceWorker/download.ts#L1-L102)
- [cacheApi.ts](file://src/util/cacheApi.ts#L1-L131)
- [mediaLoader.ts](file://src/util/mediaLoader.ts#L1-L129)

### 推送通知与分享（pushNotification.ts、share.ts）
- 推送通知
  - 数据解析：从 PushEvent 中提取自定义字段与通知选项
  - 去重与批量：按时间窗口与聊天标签聚合，避免重复显示
  - 点击处理：聚焦目标聊天或打开新窗口，支持静音与震动
  - 客户端同步：通过消息通道通知页面准备就绪后聚焦消息
- 分享处理
  - 表单解析：从 POST 请求中提取 title/text/url/files
  - 客户端就绪：等待目标窗口 ready，再发送 share 消息

```mermaid
sequenceDiagram
participant Push as "推送事件"
participant SW as "Service Worker<br/>pushNotification.ts"
participant Clients as "页面客户端"
Push->>SW : handlePush
SW->>SW : 解析数据/去重/生成通知
SW-->>Clients : showNotification
Clients->>SW : notificationclick
SW->>Clients : focusChatMessage(必要时openWindow)
Clients->>SW : message(clientReady)
SW->>Clients : focusChatMessage(延迟处理)
```

图表来源
- [pushNotification.ts](file://src/serviceWorker/pushNotification.ts#L168-L283)

章节来源
- [pushNotification.ts](file://src/serviceWorker/pushNotification.ts#L1-L283)
- [share.ts](file://src/serviceWorker/share.ts#L1-L82)

### 生命周期管理（index.ts）
- 安装阶段
  - 立即 skipWaiting，避免长时间等待导致的白屏
- 激活阶段
  - race 超时与清理任务：清理资产缓存、claim 所有页面
  - 通过超时避免 iOS 上 UI 卡顿
- fetch 路由
  - 渐进式路径：./progressive/
  - 下载路径：./download/
  - 分享路径：./share/
  - 静态资源：根路径或匹配网络优先正则的资源走网络优先；匹配缓存优先正则的资源走缓存优先

```mermaid
stateDiagram-v2
[*] --> 安装
安装 --> 激活 : "skipWaiting"
激活 --> 就绪 : "清理缓存/claim完成"
就绪 --> 处理请求 : "fetch事件"
处理请求 --> 就绪 : "返回响应"
```

图表来源
- [index.ts](file://src/serviceWorker/index.ts#L19-L85)

章节来源
- [index.ts](file://src/serviceWorker/index.ts#L1-L93)

### 配置与常量（config.ts）
- 缓存命名
  - ASSET_CACHE_NAME：资产缓存
  - MEDIA_PROGRESSIVE_CACHE_NAME：渐进式媒体缓存（含账户槽位后缀）
  - MEDIA_CACHE_NAME、MEDIA_CACHE_NAME_AVATARS、LANG_CACHE_NAME、CUSTOM_BG_CACHE_NAME：其他缓存
- 渐进式缓存参数
  - MEDIA_PROGRESSIVE_CACHE_DISABLED：是否禁用渐进式缓存
  - MEDIA_CACHE_MAX_BYTES：单分片最大缓存字节数
- 调试开关
  - DEBUG、DEBUG_MORE：影响日志输出与部分行为

章节来源
- [config.ts](file://src/config.ts#L55-L70)

## 依赖关系分析
- 资产缓存依赖
  - 依赖配置常量（缓存名）、调度器（超时）
- 渐进式缓存依赖
  - 依赖配置常量（缓存名、开关、阈值）、通用缓存API、调度器、媒体加载器（构造 URL）
- 下载依赖
  - 依赖渐进式请求封装、队列与流式传输
- 推送/分享依赖
  - 依赖客户端消息通道与页面动作分发
- 注册器依赖
  - 依赖浏览器环境能力检测与消息订阅

```mermaid
graph LR
AC["assetCache.ts"] --> CFG["config.ts"]
AC --> SCH["schedulers.ts"]
PR["progressive.ts"] --> CFG
PR --> CA["cacheApi.ts"]
PR --> SCH
PR --> ML["mediaLoader.ts"]
DL["download.ts"] --> PR
PN["pushNotification.ts"] --> UI["页面动作分发"]
SH["share.ts"] --> UI
REG["setupServiceWorker.ts"] --> SW["index.ts"]
SW --> AC
SW --> PR
SW --> DL
SW --> PN
SW --> SH
```

图表来源
- [assetCache.ts](file://src/serviceWorker/assetCache.ts#L1-L70)
- [progressive.ts](file://src/serviceWorker/progressive.ts#L1-L211)
- [download.ts](file://src/serviceWorker/download.ts#L1-L102)
- [pushNotification.ts](file://src/serviceWorker/pushNotification.ts#L1-L283)
- [share.ts](file://src/serviceWorker/share.ts#L1-L82)
- [config.ts](file://src/config.ts#L55-L70)
- [cacheApi.ts](file://src/util/cacheApi.ts#L1-L131)
- [schedulers.ts](file://src/util/schedulers.ts#L1-L226)
- [mediaLoader.ts](file://src/util/mediaLoader.ts#L1-L129)
- [setupServiceWorker.ts](file://src/util/setupServiceWorker.ts#L1-L104)
- [index.ts](file://src/serviceWorker/index.ts#L1-L93)

## 性能与优化
- 超时与节流
  - withTimeout 与 pause 提供统一的超时保护，避免长时间阻塞
  - 下载采用固定队列长度与固定分片大小，平衡内存占用与吞吐
- 缓存策略
  - 静态资源区分网络优先与缓存优先，兼顾新鲜度与稳定性
  - 渐进式缓存仅缓存前 2MB，避免大文件占满缓存
- 多账户隔离
  - 渐进式缓存按账户槽位命名，避免跨账号污染
- iOS 适配
  - 激活阶段引入超时，缓解 iOS 上 UI 卡顿问题
- 日志与调试
  - DEBUG/DEBUG_MORE 控制日志级别，便于定位问题

章节来源
- [assetCache.ts](file://src/serviceWorker/assetCache.ts#L50-L65)
- [progressive.ts](file://src/serviceWorker/progressive.ts#L25-L31)
- [download.ts](file://src/serviceWorker/download.ts#L1-L102)
- [index.ts](file://src/serviceWorker/index.ts#L19-L46)
- [config.ts](file://src/config.ts#L55-L70)

## 故障排查指南
- 安装/激活失败
  - 检查注册流程与 ready 状态；确认未被忽略路径覆盖
  - 查看激活阶段 race 超时与清理任务是否执行
- 缓存不生效
  - 确认请求路径是否命中网络优先/缓存优先正则
  - 检查资产缓存清理是否成功
- 渐进式分片异常
  - 关注分片超时、缓存容量限制、Safari 首字节优化
  - 核对账户槽位是否正确，避免缓存键冲突
- 下载流卡顿
  - 检查队列长度与分片大小，确认网络状况
- 推送/分享无响应
  - 确认客户端 ready 消息是否到达，页面动作分发是否正常

章节来源
- [setupServiceWorker.ts](file://src/util/setupServiceWorker.ts#L48-L103)
- [index.ts](file://src/serviceWorker/index.ts#L19-L85)
- [progressive.ts](file://src/serviceWorker/progressive.ts#L151-L211)
- [download.ts](file://src/serviceWorker/download.ts#L30-L101)
- [pushNotification.ts](file://src/serviceWorker/pushNotification.ts#L244-L283)
- [share.ts](file://src/serviceWorker/share.ts#L14-L67)

## 结论
该 Service Worker 实现了清晰的资源缓存分层与动态内容的渐进式/流式处理，结合多账户槽位隔离与超时保护，能在不同网络条件下提供稳定与高效的用户体验。安装阶段即时激活与激活阶段的清理与 claim，确保了缓存的及时生效与页面接管。通过配置项可灵活控制缓存行为与调试信息，便于在生产环境中进行监控与优化。

## 附录
- 关键配置项
  - 资产缓存名：ASSET_CACHE_NAME
  - 渐进式缓存名：MEDIA_PROGRESSIVE_CACHE_NAME
  - 渐进式缓存开关：MEDIA_PROGRESSIVE_CACHE_DISABLED
  - 单分片最大缓存字节数：MEDIA_CACHE_MAX_BYTES
  - 调试开关：DEBUG、DEBUG_MORE
- 常见问题定位清单
  - 是否正确注册 Service Worker
  - 激活阶段是否成功清理旧缓存
  - 请求路径是否命中预期策略
  - 渐进式缓存是否受容量限制影响
  - 客户端 ready 消息是否送达

章节来源
- [config.ts](file://src/config.ts#L55-L70)
- [setupServiceWorker.ts](file://src/util/setupServiceWorker.ts#L48-L103)
- [index.ts](file://src/serviceWorker/index.ts#L19-L85)
- [progressive.ts](file://src/serviceWorker/progressive.ts#L117-L126)