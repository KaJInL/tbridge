# TBridge 版本兼容性

本文档记录 TBridge 各平台 SDK 的版本兼容性信息。

## 📋 当前版本

| 平台 | 版本 | 发布日期 | 状态 |
|------|------|---------|------|
| **TypeScript/JavaScript** | 0.1.0 | 2025-11-22 | ✅ 稳定 |
| **Android (Kotlin)** | 0.1.01 | 2025-11-22 | ✅ 稳定 |
| **iOS (Swift)** | 0.1.0 | 2025-11-22 | ✅ 稳定 |

## ✅ 兼容性矩阵

### 版本组合 v0.1.x

| 前端版本 | Android 版本 | iOS 版本 | 兼容性 | 说明 |
|---------|-------------|---------|--------|------|
| 0.1.0 | 0.1.01 | 0.1.0 | ✅ 完全兼容 | 初始发布版本，核心功能稳定 |

**支持功能**:
- ✅ JS 调用原生方法
- ✅ 原生调用 JS 方法
- ✅ Promise 和 Callback 两种调用方式
- ✅ 自动回调管理
- ✅ 超时控制
- ✅ 响应转换器
- ✅ 平台自动检测

## 📱 平台支持

### TypeScript/JavaScript (0.1.0)

**环境要求**:
- Node.js 14+
- 支持 ES6+ 的浏览器
- TypeScript 4.0+ (可选)

**依赖**:
- 零依赖

**支持的构建工具**:
- ✅ Webpack 5+
- ✅ Vite 3+
- ✅ Rollup 2+
- ✅ Parcel 2+

**支持的框架**:
- ✅ React 16+
- ✅ Vue 2/3
- ✅ Angular 12+
- ✅ 原生 JavaScript

**浏览器兼容性**:
- ✅ Chrome 90+
- ✅ Safari 14+
- ✅ Firefox 88+
- ✅ Edge 90+

### Android (0.1.01)

**环境要求**:
- Android Studio 2021.1+
- Kotlin 1.8+
- Gradle 7.0+

**最低 SDK 版本**:
- minSdkVersion: 21 (Android 5.0)
- targetSdkVersion: 34 (Android 14)
- compileSdkVersion: 34

**测试设备**:
- ✅ Android 5.0 (API 21)
- ✅ Android 8.0 (API 26)
- ✅ Android 10 (API 29)
- ✅ Android 12 (API 31)
- ✅ Android 13 (API 33)
- ✅ Android 14 (API 34)

**依赖**:
- AndroidX WebView
- Kotlin Standard Library

### iOS (0.1.0)

**环境要求**:
- Xcode 14+
- Swift 5.0+

**最低 iOS 版本**:
- iOS 12.0+

**测试设备**:
- ✅ iOS 12.0
- ✅ iOS 13.0
- ✅ iOS 14.0
- ✅ iOS 15.0
- ✅ iOS 16.0
- ✅ iOS 17.0

**依赖**:
- WebKit Framework
- Swift Standard Library

## 🔄 升级指南

### 从无到 v0.1.0

这是初始版本，请按照以下步骤安装：

#### 前端

```bash
npm install @kajin/tbridge@0.1.0
# 或
yarn add @kajin/tbridge@0.1.0
```

#### Android

```kotlin
dependencies {
    implementation("com.kajlee:tbridge:0.1.01")
}
```

#### iOS

```swift
// Package.swift
dependencies: [
    .package(url: "https://github.com/KaJInL/tbridge-ios.git", .exact("0.1.0"))
]
```

## ⚠️ 已知问题

### v0.1.0 / v0.1.01

目前没有已知的严重问题。

## 🔗 相关链接

### 仓库地址

- **npm**: https://www.npmjs.com/package/@kajin/tbridge
- **Maven Central**: https://central.sonatype.com/artifact/com.kajlee/tbridge
- **GitHub Releases**: 
  - TypeScript: https://github.com/KaJInL/tbridge-ts
  - Android: https://github.com/KaJInL/tbridge_android
  - iOS: https://github.com/KaJInL/tbridge-ios

### 文档

- [主文档](../README.md)
- [API 参考](./API_REFERENCE.md)
- [集成指南](./INTEGRATION_GUIDE.md)
- [示例代码](./EXAMPLES.md)

## 📞 反馈

如果遇到兼容性问题，请：

1. 查看 [常见问题](../README.md#常见问题)
2. 搜索 [Issues](https://github.com/KaJInL/t-bridge/issues)
3. 创建新的 Issue 并提供以下信息：
   - 各平台的版本号
   - 设备和系统版本
   - 详细的错误信息
   - 复现步骤

---

最后更新: 2025-11-22

