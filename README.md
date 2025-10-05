# MyCarlendar (万能日历)

一个基于 SwiftUI 开发的跨平台日历应用程序，支持 iOS 和 macOS 平台。

## 项目简介

MyCarlendar（中文名：万能日历）是一个使用 Swift 和 SwiftUI 框架开发的现代化日历应用。该项目采用了 Apple 最新的应用开发技术栈，旨在为用户提供简洁、高效的日历管理体验。

## 主要特性

- **跨平台支持**：单一代码库同时支持 iOS 和 macOS 平台
- **SwiftUI 框架**：使用声明式 UI 框架构建，界面简洁现代
- **原生性能**：纯 Swift 开发，充分利用 Apple 平台的原生性能
- **沙盒安全**：macOS 版本启用了应用沙盒，确保应用安全性

## 技术栈

- **开发语言**：Swift 5.0
- **UI 框架**：SwiftUI
- **开发工具**：Xcode 13.4.1
- **最低系统要求**：
  - iOS: 15.5+
  - macOS: 12.0+

## 项目结构

```
MyCarlendar/
├── Shared/                      # 共享代码目录（iOS 和 macOS 共用）
│   ├── MyCarlendarApp.swift    # 应用程序入口点
│   ├── ContentView.swift       # 主视图界面
│   └── Assets.xcassets/        # 应用资源文件（图标、颜色等）
├── macOS/                       # macOS 平台特定文件
│   └── macOS.entitlements      # macOS 应用权限配置
└── MyCarlendar.xcodeproj/      # Xcode 项目文件
```

### 核心文件说明

- **MyCarlendarApp.swift**：应用程序的入口文件，定义了应用的生命周期和主窗口
- **ContentView.swift**：主界面视图，包含应用的核心 UI 组件
- **macOS.entitlements**：macOS 应用的安全权限配置，包括沙盒设置和文件访问权限

## 开发环境配置

### 前置要求

1. macOS 操作系统
2. Xcode 13.4.1 或更高版本
3. Apple Developer 账号（用于真机调试和发布）

### 安装步骤

1. 克隆项目到本地
   ```bash
   git clone <repository-url>
   cd MyCarlendar
   ```

2. 使用 Xcode 打开项目
   ```bash
   open MyCarlendar.xcodeproj
   ```

3. 选择目标平台（iOS 或 macOS）并运行
   - 在 Xcode 顶部选择运行目标：`MyCarlendar (iOS)` 或 `MyCarlendar (macOS)`
   - 点击运行按钮或使用快捷键 `Cmd + R`

## 构建说明

### iOS 版本构建

- **产品名称**：万能日历
- **Bundle Identifier**：com.wodedata.MyCarlendar
- **支持设备**：iPhone 和 iPad
- **支持方向**：竖屏、横屏

### macOS 版本构建

- **产品名称**：MyCarlendar
- **Bundle Identifier**：com.wodedata.MyCarlendar
- **最低系统版本**：macOS 12.0
- **安全特性**：启用沙盒和硬化运行时

## 应用配置

### macOS 权限

应用在 macOS 上配置了以下权限：
- `com.apple.security.app-sandbox`：启用应用沙盒
- `com.apple.security.files.user-selected.read-only`：允许读取用户选择的文件

## 开发信息

- **创建日期**：2022年8月23日
- **开发者**：Wei Luo
- **开发团队 ID**：G3A2KYKYBU
- **项目版本**：1.0

## 代码风格

项目遵循 Swift 官方编码规范：
- 使用 SwiftUI 声明式语法
- 采用 MVVM 架构模式
- 代码清晰，注释完整

## 未来规划

该项目目前处于初始开发阶段，后续可以考虑添加以下功能：
- 日历视图展示
- 事件添加和管理
- 提醒功能
- iCloud 同步
- 多语言支持
- 主题定制

## 许可证

请根据实际情况添加许可证信息。

## 联系方式

如有问题或建议，欢迎通过以下方式联系：
- 开发者：Wei Luo
- 项目地址：[GitHub Repository]

---

**注意**：本项目使用 SwiftUI 框架，需要较新版本的 Xcode 和操作系统支持。
