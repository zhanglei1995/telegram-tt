# QR码登录

<cite>
**本文档引用的文件**
- [AuthQrCode.tsx](file://src/components/auth/AuthQrCode.tsx)
- [auth.ts](file://src/lib/gramjs/client/auth.ts)
- [auth.ts](file://src/api/gramjs/methods/auth.ts)
- [updates.ts](file://src/api/types/updates.ts)
- [client.ts](file://src/api/gramjs/methods/client.ts)
- [App.tsx](file://src/components/App.tsx)
</cite>

## 目录
1. [简介](#简介)
2. [QR码生成机制](#qr码生成机制)
3. [QR码扫描验证流程](#qr码扫描验证流程)
4. [安全考虑](#安全考虑)
5. [用户体验设计](#用户体验设计)
6. [代码实现](#代码实现)
7. [交互流程](#交互流程)

## 简介
QR码登录功能为用户提供了一种便捷的登录方式，允许用户通过移动设备扫描桌面或网页应用上的QR码来完成身份验证。该功能通过生成包含会话标识的QR码，实现跨设备的身份验证，避免了手动输入手机号和验证码的繁琐过程。

**Section sources**
- [App.tsx](file://src/components/App.tsx#L133-L180)

## QR码生成机制

### 会话标识创建
QR码登录的会话标识通过Telegram的API `auth.ExportLoginToken` 方法创建。该方法返回一个包含token和过期时间的对象，其中token是用于身份验证的唯一标识符。会话标识的创建过程由客户端在连接到服务器后自动触发。

```mermaid
sequenceDiagram
participant Client as 客户端
participant Server as 服务器
Client->>Server : 调用auth.ExportLoginToken
Server-->>Client : 返回LoginToken(token, expires)
Client->>Client : 生成QR码数据
```

**Diagram sources**
- [auth.ts](file://src/lib/gramjs/client/auth.ts#L280-L289)

### QR码数据编码
QR码的数据编码遵循特定的格式，以 `tg://login?token=` 为前缀，后跟经过Base64编码的token。编码过程中，token中的加号(+)和斜杠(/)分别被替换为连字符(-)和下划线(_)，以确保URL的安全性。最终生成的QR码数据用于渲染QR码图像。

**Section sources**
- [auth.ts](file://src/api/gramjs/methods/auth.ts#L73-L80)

### 刷新策略
QR码具有时效性，其有效期由服务器返回的`expires`字段决定。当QR码即将过期时，系统会自动请求新的登录token并生成新的QR码。如果用户在QR码有效期内未完成扫描，系统将提示用户刷新QR码。

```mermaid
flowchart TD
Start([开始]) --> CheckConnection["检查连接状态"]
CheckConnection --> |已连接| GenerateToken["生成登录token"]
GenerateToken --> EncodeData["编码QR码数据"]
EncodeData --> RenderQR["渲染QR码"]
RenderQR --> CheckExpiry["检查过期时间"]
CheckExpiry --> |即将过期| GenerateToken
CheckExpiry --> |已过期| ShowRefresh["显示刷新提示"]
ShowRefresh --> End([结束])
```

**Diagram sources**
- [auth.ts](file://src/lib/gramjs/client/auth.ts#L291-L294)

## QR码扫描验证流程

### 移动端扫描
用户使用Telegram移动应用扫描桌面或网页应用上显示的QR码。移动应用解析QR码中的`tg://login?token=`链接，提取token并发送到服务器进行验证。扫描过程通过移动应用的相机功能完成，支持自动对焦和光线适应。

**Section sources**
- [auth.ts](file://src/lib/gramjs/client/auth.ts#L307-L309)

### 会话确认
当服务器验证token有效后，会向客户端发送`UpdateLoginToken`更新。客户端接收到此更新后，确认QR码已成功扫描，并继续登录流程。如果用户在移动端取消扫描或超时未响应，客户端将收到错误提示并返回到初始登录界面。

```mermaid
sequenceDiagram
participant Mobile as 移动端
participant Server as 服务器
participant Desktop as 桌面端
Mobile->>Server : 扫描QR码并发送token
Server-->>Desktop : 发送UpdateLoginToken更新
Desktop->>Desktop : 确认会话并继续登录
Desktop-->>Server : 请求新的ExportLoginToken
Server-->>Desktop : 返回LoginTokenSuccess
```

**Diagram sources**
- [auth.ts](file://src/lib/gramjs/client/auth.ts#L298-L304)

### 状态同步
QR码扫描成功后，客户端与服务器之间进行状态同步。客户端调用`auth.ExportLoginToken`方法获取最新的登录状态，如果返回`LoginTokenSuccess`，则表示登录成功；如果返回`LoginTokenMigrateTo`，则表示需要切换到其他数据中心(DC)。

**Section sources**
- [auth.ts](file://src/lib/gramjs/client/auth.ts#L324-L344)

## 安全考虑

### 会话过期
所有QR码登录会话都有明确的过期时间，由服务器在生成token时设置。过期时间通常为几分钟，确保即使QR码被截获，攻击者也无法在过期后使用。系统通过`sleep((expires - getServerTime()) * 1000)`实现超时控制。

**Section sources**
- [auth.ts](file://src/lib/gramjs/client/auth.ts#L293)

### 设备验证
在QR码登录过程中，系统会对设备进行验证。如果检测到异常登录行为（如地理位置突变），会触发额外的验证步骤。用户可以在设置中查看和管理已授权的设备。

```mermaid
flowchart TD
A[生成QR码] --> B[移动端扫描]
B --> C{服务器验证}
C --> |通过| D[检查设备风险]
C --> |失败| E[拒绝登录]
D --> |低风险| F[直接登录]
D --> |高风险| G[要求额外验证]
G --> H[完成验证]
H --> F
F --> I[登录成功]
```

**Diagram sources**
- [UnconfirmedSessionPane.tsx](file://src/components/left/main/panes/UnconfirmedSessionPane.tsx#L45-L92)

### 防重放攻击措施
系统通过一次性token机制防止重放攻击。每个QR码的token只能使用一次，使用后立即失效。此外，token包含时间戳信息，服务器会验证请求的时间有效性，拒绝过期或未来的时间戳。

**Section sources**
- [auth.ts](file://src/lib/gramjs/client/auth.ts#L311-L313)

## 用户体验设计

### 状态指示
QR码界面提供了清晰的状态指示，包括加载状态、扫描状态和成功状态。当QR码正在生成时，显示加载动画；扫描成功后，显示成功动画并自动跳转到主界面。

```mermaid
stateDiagram-v2
[*] --> 生成中
生成中 --> 已生成 : QR码生成完成
已生成 --> 扫描中 : 移动端开始扫描
扫描中 --> 已验证 : 服务器验证通过
扫描中 --> 已过期 : 超时未扫描
已验证 --> 登录成功 : 状态同步完成
已过期 --> 可刷新 : 显示刷新按钮
```

**Diagram sources**
- [AuthQrCode.tsx](file://src/components/auth/AuthQrCode.tsx#L194)

### 错误处理
系统提供了完善的错误处理机制。当QR码扫描失败或登录出现问题时，会显示相应的错误信息，并提供解决方案。常见的错误包括网络连接问题、QR码过期和服务器错误。

**Section sources**
- [auth.ts](file://src/lib/gramjs/client/auth.ts#L344-L349)

### 备用登录选项
QR码登录界面提供了多种备用登录选项，包括返回手机号登录和使用Passkey登录。这些选项确保在QR码登录不可用时，用户仍能通过其他方式登录。

```mermaid
flowchart TD
A[QR码登录] --> B{是否可用}
B --> |是| C[显示QR码]
B --> |否| D[显示备用选项]
D --> E[手机号登录]
D --> F[Passkey登录]
D --> G[语言切换]
C --> H[扫描成功]
H --> I[登录完成]
```

**Diagram sources**
- [AuthQrCode.tsx](file://src/components/auth/AuthQrCode.tsx#L202-L216)

## 代码实现

### AuthQrCode组件渲染逻辑
`AuthQrCode`组件负责渲染QR码登录界面。组件使用`qr-code-styling`库生成QR码，并通过`useLayoutEffect`在DOM更新后插入QR码图像。组件还处理了QR码的加载状态和动画效果。

**Section sources**
- [AuthQrCode.tsx](file://src/components/auth/AuthQrCode.tsx#L51-L220)

### 轮询机制
系统使用Promise.race实现轮询机制，同时监听QR码扫描结果和超时事件。当任一条件满足时，轮询结束。这种机制确保了及时响应用户操作，同时防止无限等待。

```mermaid
flowchart TD
A[开始轮询] --> B[监听UpdateLoginToken]
A --> C[设置超时定时器]
B --> D{收到更新}
C --> E{超时}
D --> |是| F[处理登录成功]
E --> |是| G[处理超时]
F --> H[结束轮询]
G --> H
```

**Diagram sources**
- [auth.ts](file://src/lib/gramjs/client/auth.ts#L298-L309)

### 状态管理
QR码登录的状态由全局状态管理器维护。`auth`状态包含当前授权状态、QR码信息和Passkey选项。状态更新通过`sendApiUpdate`函数广播到所有监听组件。

**Section sources**
- [updates.ts](file://src/api/types/updates.ts#L76-L83)

## 交互流程

### 完整交互流程
从QR码生成到登录完成的完整交互流程包括多个步骤：客户端请求登录token、服务器返回token、客户端生成QR码、移动端扫描QR码、服务器验证并通知客户端、客户端完成登录。

```mermaid
sequenceDiagram
participant Client as 客户端
participant Server as 服务器
participant Mobile as 移动端
Client->>Server : 请求ExportLoginToken
Server-->>Client : 返回LoginToken(token, expires)
Client->>Client : 生成QR码(tg : //login?token=...)
Client->>Client : 显示QR码界面
Mobile->>Client : 扫描QR码
Mobile->>Server : 发送token验证请求
Server-->>Client : 发送UpdateLoginToken更新
Client->>Server : 请求ExportLoginToken确认
Server-->>Client : 返回LoginTokenSuccess
Client->>Client : 完成登录并跳转主界面
```

**Diagram sources**
- [auth.ts](file://src/lib/gramjs/client/auth.ts#L280-L329)
- [auth.ts](file://src/api/gramjs/methods/auth.ts#L73-L80)