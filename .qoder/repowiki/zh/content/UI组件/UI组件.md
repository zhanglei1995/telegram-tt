# UI组件

<cite>
**本文档引用的文件**   
- [App.tsx](file://src/components/App.tsx)
- [App.module.scss](file://src/components/App.module.scss)
- [LeftColumn.tsx](file://src/components/left/LeftColumn.tsx)
- [MiddleColumn.tsx](file://src/components/middle/MiddleColumn.tsx)
- [RightColumn.tsx](file://src/components/right/RightColumn.tsx)
- [themes.json](file://src/styles/themes.json)
- [theme.ts](file://src/util/theme.ts)
- [Button.tsx](file://src/components/ui/Button.tsx)
- [Composer.tsx](file://src/components/common/Composer.tsx)
- [Transition.tsx](file://src/components/ui/Transition.tsx)
- [useAppLayout.ts](file://src/hooks/useAppLayout.ts)
</cite>

## 目录
1. [简介](#简介)
2. [三栏布局设计](#三栏布局设计)
3. [组件库组织结构](#组件库组织结构)
4. [样式管理机制](#样式管理机制)
5. [响应式设计实现](#响应式设计实现)
6. [主题系统](#主题系统)
7. [关键UI组件使用示例](#关键ui组件使用示例)
8. [无障碍访问(ARIA)支持](#无障碍访问aria支持)
9. [国际化(i18n)实现](#国际化i18n实现)
10. [组件状态图](#组件状态图)

## 简介
本项目采用三栏布局设计，包含左侧栏（聊天列表、文件夹、设置）、中间栏（消息列表、编辑器、媒体查看器）和右侧栏（用户资料、统计、管理）。UI组件系统基于React和Teact构建，通过模块化设计实现组件的可复用性和可维护性。系统支持响应式布局，能够适配不同屏幕尺寸的设备，并提供完整的主题切换功能。

**Section sources**
- [App.tsx](file://src/components/App.tsx#L1-L280)

## 三栏布局设计
应用采用三栏式布局，通过`App.tsx`中的主组件协调三个主要区域的显示和交互。布局根据屏幕尺寸动态调整，支持桌面和移动设备的适配。

```mermaid
graph TB
A[App组件] --> B[左侧栏]
A --> C[中间栏]
A --> D[右侧栏]
B --> E[聊天列表]
B --> F[文件夹]
B --> G[设置]
C --> H[消息列表]
C --> I[编辑器]
C --> J[媒体查看器]
D --> K[用户资料]
D --> L[统计]
D --> M[管理]
```

**Diagram sources**
- [App.tsx](file://src/components/App.tsx#L1-L280)
- [LeftColumn.tsx](file://src/components/left/LeftColumn.tsx#L1-L625)
- [MiddleColumn.tsx](file://src/components/middle/MiddleColumn.tsx#L1-L938)
- [RightColumn.tsx](file://src/components/right/RightColumn.tsx#L1-L445)

### 左侧栏
左侧栏主要负责导航和全局信息展示，包含聊天列表、文件夹管理和设置入口。通过`LeftColumn.tsx`实现，支持多种内容类型的切换。

**Section sources**
- [LeftColumn.tsx](file://src/components/left/LeftColumn.tsx#L1-L625)

### 中间栏
中间栏是应用的核心交互区域，包含消息列表、消息编辑器和媒体查看器。通过`MiddleColumn.tsx`实现，支持复杂的交互逻辑和状态管理。

**Section sources**
- [MiddleColumn.tsx](file://src/components/middle/MiddleColumn.tsx#L1-L938)

### 右侧栏
右侧栏提供上下文相关的详细信息和操作，包含用户资料、统计信息和管理功能。通过`RightColumn.tsx`实现，支持多种内容类型的动态切换。

**Section sources**
- [RightColumn.tsx](file://src/components/right/RightColumn.tsx#L1-L445)

## 组件库组织结构
UI组件库按照功能和用途进行组织，采用模块化设计，便于维护和扩展。

```mermaid
graph TD
A[组件库] --> B[auth]
A --> C[calls]
A --> D[common]
A --> E[left]
A --> F[middle]
A --> G[right]
A --> H[ui]
A --> I[modals]
A --> J[payment]
A --> K[story]
A --> L[test]
B --> B1[认证相关组件]
C --> C1[通话相关组件]
D --> D1[通用组件]
E --> E1[左侧栏组件]
F --> F1[中间栏组件]
G --> G1[右侧栏组件]
H --> H1[基础UI组件]
I --> I1[模态框组件]
J --> J1[支付相关组件]
K --> K1[故事相关组件]
L --> L1[测试组件]
```

**Diagram sources**
- [App.tsx](file://src/components/App.tsx#L1-L280)

## 样式管理机制
样式系统采用SCSS和CSS变量相结合的方式，通过`themes.json`定义主题变量，实现主题的动态切换。

```mermaid
graph LR
A[themes.json] --> B[CSS变量]
B --> C[SCSS文件]
C --> D[组件样式]
D --> E[运行时主题切换]
```

**Diagram sources**
- [themes.json](file://src/styles/themes.json#L1-L79)
- [theme.ts](file://src/util/theme.ts#L1-L113)

## 响应式设计实现
通过`useAppLayout.ts`钩子实现响应式设计，根据屏幕尺寸动态调整布局和组件显示。

```mermaid
flowchart TD
Start([屏幕尺寸检测]) --> Mobile{"移动设备?"}
Mobile --> |是| MobileLayout["应用移动布局"]
Mobile --> |否| Tablet{"平板设备?"}
Tablet --> |是| TabletLayout["应用平板布局"]
Tablet --> |否| DesktopLayout["应用桌面布局"]
MobileLayout --> End([布局完成])
TabletLayout --> End
DesktopLayout --> End
```

**Diagram sources**
- [useAppLayout.ts](file://src/hooks/useAppLayout.ts#L1-L87)

## 主题系统
主题系统通过CSS变量和JavaScript结合实现，支持深色和浅色主题的动态切换。

```mermaid
classDiagram
class ThemeManager {
+setVariable(name, lightValue, darkValue)
+updatePeerColors(peerColors)
+generateColorVariations(baseColor)
+generatePeerColorGradient(colors)
}
ThemeManager --> CSSVariables : "使用"
ThemeManager --> JavaScript : "实现"
CSSVariables --> ThemeSwitcher : "支持"
JavaScript --> ThemeSwitcher : "控制"
```

**Diagram sources**
- [theme.ts](file://src/util/theme.ts#L1-L113)
- [themes.json](file://src/styles/themes.json#L1-L79)

## 关键UI组件使用示例

### 按钮组件
按钮组件`Button.tsx`支持多种样式和状态，通过props配置实现不同的视觉效果。

```mermaid
stateDiagram-v2
[*] --> 默认状态
默认状态 --> 悬停状态 : 鼠标悬停
悬停状态 --> 按下状态 : 鼠标按下
按下状态 --> 激活状态 : 鼠标释放
激活状态 --> 默认状态 : 状态重置
默认状态 --> 禁用状态 : disabled=true
禁用状态 --> 默认状态 : disabled=false
```

**Diagram sources**
- [Button.tsx](file://src/components/ui/Button.tsx#L1-L285)

### 输入框组件
输入框组件通过`Composer.tsx`实现，支持文本输入、附件添加和富文本编辑。

**Section sources**
- [Composer.tsx](file://src/components/common/Composer.tsx#L1-L2722)

### 对话框组件
对话框组件通过`Transition.tsx`实现，支持多种动画效果和过渡效果。

**Section sources**
- [Transition.tsx](file://src/components/ui/Transition.tsx#L1-L544)

### 列表组件
列表组件通过`MessageList.tsx`实现，支持消息列表的滚动、加载和交互。

**Section sources**
- [MiddleColumn.tsx](file://src/components/middle/MiddleColumn.tsx#L1-L938)

## 无障碍访问(ARIA)支持
组件系统通过ARIA属性提供无障碍访问支持，确保所有用户都能正常使用应用。

```mermaid
flowchart TD
A[ARIA支持] --> B[语义化标签]
A --> C[键盘导航]
A --> D[屏幕阅读器支持]
A --> E[焦点管理]
B --> F[正确的HTML结构]
C --> G[Tab键导航]
D --> H[aria-label属性]
E --> I[focus管理]
```

**Diagram sources**
- [Button.tsx](file://src/components/ui/Button.tsx#L1-L285)
- [Composer.tsx](file://src/components/common/Composer.tsx#L1-L2722)

## 国际化(i18n)实现
国际化系统通过`useLang.ts`和`useOldLang.ts`钩子实现，支持多语言切换和本地化。

```mermaid
graph LR
A[语言包] --> B[useLang钩子]
B --> C[组件使用]
C --> D[界面显示]
D --> E[用户选择语言]
E --> A
```

**Diagram sources**
- [useLang.ts](file://src/hooks/useLang.ts)
- [useOldLang.ts](file://src/hooks/useOldLang.ts)

## 组件状态图
以下为关键组件的状态转换图：

```mermaid
stateDiagram-v2
[*] --> 未认证
未认证 --> 认证中 : 开始认证
认证中 --> 已认证 : 认证成功
认证中 --> 认证失败 : 认证失败
认证失败 --> 认证中 : 重试
已认证 --> 锁定 : 屏幕锁定
锁定 --> 已认证 : 解锁
已认证 --> 非活跃 : 其他客户端活跃
非活跃 --> 已认证 : 恢复活跃
```

**Diagram sources**
- [App.tsx](file://src/components/App.tsx#L1-L280)