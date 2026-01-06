# Windows打包

<cite>
**Referenced Files in This Document**   
- [tauri.conf.json](file://tauri/tauri.conf.json)
- [prepareTauriConfig.js](file://deploy/prepareTauriConfig.js)
- [resource.rc](file://tauri/target/debug/build/telegram_air-ecd20a386c8ef2d2/out/resource.rc)
- [build.rs](file://tauri/build.rs)
</cite>

## 目录
1. [项目结构](#项目结构)
2. [核心配置分析](#核心配置分析)
3. [安装程序创建](#安装程序创建)
4. [代码签名过程](#代码签名过程)
5. [MSIX包创建](#msix包创建)
6. [UAC权限和文件关联](#uac权限和文件关联)
7. [常见问题解决方案](#常见问题解决方案)

## 项目结构
项目包含一个Tauri应用，其主要配置文件位于`tauri`目录下。`tauri.conf.json`是主要的配置文件，定义了应用的构建和打包设置。`deploy`目录包含部署脚本，如`prepareTauriConfig.js`，用于在构建过程中准备Tauri配置。

**Diagram sources**
- [tauri.conf.json](file://tauri/tauri.conf.json)
- [prepareTauriConfig.js](file://deploy/prepareTauriConfig.js)

**Section sources**
- [tauri.conf.json](file://tauri/tauri.conf.json)
- [prepareTauriConfig.js](file://deploy/prepareTauriConfig.js)

## 核心配置分析
Tauri配置文件`tauri.conf.json`定义了应用的打包目标，包括NSIS安装程序。配置中指定了Windows特定的设置，如数字摘要算法和NSIS安装程序图标。`prepareTauriConfig.js`脚本用于在构建过程中动态修改配置，例如添加代码签名命令。

**Section sources**
- [tauri.conf.json](file://tauri/tauri.conf.json)
- [prepareTauriConfig.js](file://deploy/prepareTauriConfig.js)

## 安装程序创建
Tauri使用NSIS（Nullsoft Scriptable Install System）创建Windows安装程序。在`tauri.conf.json`中，`bundle.targets`包含`nsis`，表明NSIS是打包目标之一。NSIS配置包括安装程序图标，通过`bundle.windows.nsis.installerIcon`指定。

```mermaid
graph TD
A[tauri.conf.json] --> B[指定NSIS为打包目标]
B --> C[配置NSIS安装程序图标]
C --> D[生成NSIS安装程序]
```

**Diagram sources**
- [tauri.conf.json](file://tauri/tauri.conf.json)

**Section sources**
- [tauri.conf.json](file://tauri/tauri.conf.json)

## 代码签名过程
代码签名通过在`prepareTauriConfig.js`中设置`signCommand`来实现。当环境变量`KEYPAIR_ALIAS`存在时，会添加一个签名命令，使用`smctl.exe`工具对应用进行签名。这确保了安装程序和应用在分发时具有有效的数字签名，提高用户信任度。

**Section sources**
- [prepareTauriConfig.js](file://deploy/prepareTauriConfig.js)

## MSIX包创建
虽然当前配置未直接提及MSIX，但Tauri支持通过额外配置创建MSIX包。MSIX是现代Windows应用包格式，提供更好的安全性和部署体验。创建MSIX包通常需要在`tauri.conf.json`中添加相应的配置，并使用Windows SDK工具进行打包。

**Section sources**
- [tauri.conf.json](file://tauri/tauri.conf.json)

## UAC权限和文件关联
应用通过`Info.plist`文件（尽管是macOS配置文件，但概念类似）定义了对摄像头、麦克风和下载文件夹的访问权限。在Windows上，这些权限通过应用清单文件和UAC（用户账户控制）设置来管理。文件关联可以通过注册表项配置，使应用能够处理特定文件类型。

**Section sources**
- [Info.plist](file://tauri/Info.plist)

## 常见问题解决方案
### 防病毒软件误报
防病毒软件可能将新发布的应用误报为恶意软件。解决方案包括：
- 确保代码签名有效且来自受信任的证书颁发机构。
- 向主要防病毒厂商提交应用进行白名单处理。

### 安装权限问题
安装过程中可能遇到权限不足的问题。确保安装程序以管理员权限运行，并在`tauri.conf.json`中正确配置UAC设置。

### Windows Defender SmartScreen警告
SmartScreen警告通常出现在首次发布的应用上。解决方案包括：
- 累积足够的安装量以建立应用信誉。
- 使用受信任的代码签名证书。

**Section sources**
- [tauri.conf.json](file://tauri/tauri.conf.json)
- [prepareTauriConfig.js](file://deploy/prepareTauriConfig.js)