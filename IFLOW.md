# Telegram Web A 项目概览

这是 Telegram Web A 项目的技术文档，该项目在 Telegram 轻量级客户端竞赛中获得一等奖 🥇，现在是在 [web.telegram.org/a](https://web.telegram.org/a) 提供的官方 Telegram 客户端。

## 项目架构

### 核心技术栈
- **框架**: 基于 [Teact](https://github.com/Ajaxy/teact) 框架（重新实现 React 范式）
- **MTProto 实现**: 自定义版本的 [GramJS](https://github.com/gram-js/gramjs)
- **语言**: TypeScript + React
- **构建工具**: Webpack
- **样式**: SCSS + CSS Modules
- **桌面应用**: Tauri (Rust 后端)

### 项目特点
- 几乎零依赖，完全基于自研框架
- 使用现代 Web API 和技术：WebSockets、Web Workers、WebAssembly
- 多级缓存和 PWA 支持
- 语音录制和媒体流
- 密码学和原始二进制数据操作
- 乐观和渐进式界面
- 复杂的 CSS/Canvas/SVG 动画
- 响应式数据流

## 开发环境设置

### 初始设置
```bash
# 复制环境变量文件
mv .env.example .env

# 安装依赖
npm i
```

在 [my.telegram.org](https://my.telegram.org) 获取 API ID 和 API hash 并填充 `.env` 文件。

### 开发模式
```bash
npm run dev
```

### Tauri 桌面版开发
```bash
npm run tauri:dev
```

## 构建和部署命令

### Web 构建
```bash
# 开发版本构建
npm run build:dev

# 生产版本构建
npm run build:production

# 预发布版本构建
npm run build:staging

# 模拟客户端版本构建
npm run build:mocked
```

### 桌面应用构建
```bash
# Tauri 应用构建
npm run tauri:build
```

### 发布流程
```bash
# 生产版本发布（包含构建、提交和推送）
npm run web:release:production
```

## 开发工具和脚本

### 代码检查和修复
```bash
# 代码类型检查、样式检查和 ESLint
npm run check

# 自动修复样式和 ESLint 问题
npm run check:fix
```

### 测试
```bash
# Jest 单元测试
npm run test

# Playwright 端到端测试
npm run test:playwright

# 记录 Playwright 测试
npm run test:record
```

### 国际化和资源
```bash
# 生成语言类型定义
npm run lang:ts

# 生成初始语言回退文件
npm run lang:initial

# 构建图标字体
npm run icons:build

# 更新 TL 哈希
npm run tl:rehash

# 生成 GramJS TL 模块
npm run gramjs:tl
```

## 项目结构

```
src/
├── components/          # React 组件
│   ├── auth/           # 认证相关组件
│   ├── calls/          # 通话相关组件
│   ├── common/         # 通用组件
│   ├── left/           # 左侧边栏组件
│   ├── main/           # 主要页面组件
│   ├── middle/         # 中间内容区组件
│   ├── right/          # 右侧边栏组件
│   ├── ui/             # UI 基础组件
│   └── ...
├── lib/                # 核心库文件
│   ├── teact/          # 自研 React 框架
│   ├── gramjs/         # MTProto 实现
│   ├── fasterdom/      # DOM 操作优化
│   └── ...
├── global/             # 全局状态管理
├── hooks/              # 自定义 React Hooks
├── util/               # 工具函数
├── assets/             # 静态资源
├── types/              # TypeScript 类型定义
└── styles/             # 全局样式
```

## API 调用（开发环境）

在开发模式下，可以在控制台中调用 Telegram API：

1. 启动开发服务器
2. 在控制台中找到 GramJS worker
3. 所有构造函数和函数在全局 `GramJs` 变量中可用
4. 运行 `npm run gramjs:tl full` 获取所有可用的 Telegram 请求

示例：
```javascript
await invoke(new GramJs.help.GetAppConfig())
```

## 环境变量

在 `.env` 文件中配置以下变量：

```
NODE_ENV=development
TELEGRAM_API_ID=你的API_ID
TELEGRAM_API_HASH=你的API_HASH
BASE_URL=https://web.telegram.org/a/
```

## 开发约定

### 代码风格
- 使用 TypeScript 严格模式
- 遵循 ESLint 和 Stylelint 规则
- 使用 CSS Modules 进行样式隔离
- 组件文件使用 PascalCase 命名

### Git 工作流
- 使用 Husky 进行 pre-commit 钩子
- 提交前自动运行 lint-staged 检查
- 遵循常规提交格式

### 依赖管理
- 尽可能保持零依赖原则
- 只在必要时引入外部库
- 优先使用自研解决方案

## 调试技巧

1. **全局状态调试**: 在开发模式下双击页面可在控制台查看全局状态
2. **多标签调试**: 项目支持多标签页协同工作
3. **性能分析**: 使用内置的 Statoscope 报告分析构建性能

## 故障排除

### 常见问题
1. **兼容性测试失败**: 确保浏览器兼容性测试通过
2. **API 连接问题**: 检查 API ID 和 API Hash 配置
3. **构建失败**: 清除缓存并重新安装依赖

### 调试命令
```bash
# 清除缓存
rm -rf .cache

# 重新安装依赖
npm ci

# 检查类型错误
npx tsc --noEmit
```

## 贡献指南

1. Fork 项目
2. 创建功能分支
3. 遵循代码规范
4. 添加必要的测试
5. 提交 Pull Request

## 许可证

GPL-3.0-or-later

## 相关链接

- [官方客户端](https://web.telegram.org/a)
- [Teact 框架](https://github.com/Ajaxy/teact)
- [GramJS](https://github.com/gram-js/gramjs)
- [Telegram 竞赛](https://contest.com/javascript-web-3)
- [问题反馈](https://bugs.telegram.org/c/4002)