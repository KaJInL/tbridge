# TBridge

[![npm version](https://img.shields.io/npm/v/@kajin/tbridge)](https://www.npmjs.com/package/@kajin/tbridge)
[![Maven Central](https://img.shields.io/maven-central/v/com.kajlee/tbridge)](https://central.sonatype.com/artifact/com.kajlee/tbridge)
[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

TBridge 是一个轻量级、类型安全的 JSBridge 解决方案，提供 JavaScript 与 iOS/Android 原生应用之间的双向通信能力。

## ✨ 特性

- 🚀 **轻量高效**：核心代码简洁，零依赖
- 🔒 **类型安全**：完整的 TypeScript 类型定义
- 🔄 **双向通信**：支持 JS 调用原生、原生调用 JS
- ⚡ **多种调用方式**：支持 Promise、Callback 两种调用模式
- 🎯 **自动回调管理**：自动处理 callbackId，无需手动管理
- 📱 **跨平台**：统一的 API，支持 iOS 和 Android
- ⏱️ **超时控制**：支持自定义超时时间

## 📦 安装

### 前端 (TypeScript/JavaScript)

使用 npm:
```bash
npm install @kajin/tbridge
```

使用 yarn:
```bash
yarn add @kajin/tbridge
```

### Android

在 `build.gradle.kts` 中添加依赖：

```kotlin
dependencies {
    implementation("com.kajlee:tbridge:1.0.0")
}
```

### iOS

通过 Swift Package Manager 添加依赖：

1. 在 Xcode 中选择 `File` > `Add Package Dependencies...`
2. 输入仓库 URL：
```
https://github.com/KaJInL/tbridge-ios.git
```
3. 选择版本规则（推荐使用 Tag）

## 🚀 快速开始

### 前端使用

```typescript
import { TBridge } from '@kajin/tbridge'

// 初始化
const bridge = new TBridge()

// 调用原生方法（Promise 方式）
try {
  const result = await bridge.callNative('getUserInfo', { userId: '123' })
  console.log('用户信息:', result)
} catch (error) {
  console.error('调用失败:', error)
}

// 调用原生方法（Callback 方式）
bridge.callNative('getUserInfo', { userId: '123' }, (data, error) => {
  if (error) {
    console.error('调用失败:', error)
  } else {
    console.log('用户信息:', data)
  }
})

// 接收原生调用
bridge.setNativeHandler((method, data) => {
  console.log('原生调用:', method, data)
})
```

### Android 使用

```kotlin
// 初始化
val webView = findViewById<WebView>(R.id.webView)
val bridge = TBridge(webView, object : OnJsMessage {
    override fun onJsMessage(
        method: String,
        params: String?,
        callbackId: String?,
        context: Context,
        callback: JsCallback
    ) {
        when (method) {
            "getUserInfo" -> {
                // 处理业务逻辑
                val userInfo = mapOf("name" to "张三", "age" to 25)
                callback.onSuccess(userInfo)
            }
            else -> {
                callback.onError(mapOf("error" to "未知方法"))
            }
        }
    }
})

// 注入到 WebView
webView.addJavascriptInterface(bridge, bridge.getBridgeName())

// 调用 JS 方法
bridge.callJS("onUserLogin", mapOf("userId" to "123"))
```

### iOS 使用

```swift
import TBridge
import WebKit

// 初始化
let webView = WKWebView()
let bridge = TBridge(webView: webView, messageHandler: self)

// 实现消息处理器
extension YourViewController: OnTBridgeMessage {
    func onTBridgeMessage(
        method: String,
        params: String?,
        callbackId: String?,
        callback: TBridgeCallback
    ) throws {
        switch method {
        case "getUserInfo":
            // 处理业务逻辑
            let userInfo = ["name": "张三", "age": 25] as [String: Any]
            callback.onSuccess(params: userInfo)
        default:
            callback.onError(params: ["error": "未知方法"])
        }
    }
}

// 调用 JS 方法
bridge.callJS(method: "onUserLogin", params: ["userId": "123"])
```

## 📚 详细文档

### 核心文档

- [🔧 集成指南](./docs/INTEGRATION_GUIDE.md) - 详细的三端集成步骤和配置
- [📘 API 参考](./docs/API_REFERENCE.md) - 完整的 API 文档和接口说明
- [💡 示例代码](./docs/EXAMPLES.md) - 各种使用场景的完整示例
- [🔄 版本兼容性](./docs/COMPATIBILITY.md) - 三端版本兼容性说明

### 开发文档

- [📝 更新日志](./CHANGELOG.md) - 版本历史和变更记录

### 平台文档

- [前端文档 (TypeScript/JavaScript)](https://github.com/KaJInL/tbridge-ts/blob/main/README.md)
- [Android 文档 (Kotlin)](https://github.com/KaJInL/tbridge_android/blob/main/README.md)
- [iOS 文档 (Swift)](https://github.com/KaJInL/tbridge_android/blob/main/README.md)

## 🔗 仓库链接

| 平台 | 仓库地址 | 包管理器 |
|------|---------|---------|
| **TypeScript/JavaScript** | [tbridge-ts](https://github.com/KaJInL/tbridge-ts.git) | npm / yarn |
| **Android** | [tbridge_android](https://github.com/KaJInL/tbridge_android.git) | Maven Central |
| **iOS** | [tbridge-ios](https://github.com/KaJInL/tbridge-ios.git) | Swift Package Manager |

## 🏗️ 调用流程

### 双向调用流程图

```
┌──────────────────┐                                    ┌──────────────────┐
│                  │                                    │                  │
│   JavaScript     │                                    │  Native (原生)    │
│                  │                                    │  iOS / Android   │
└──────────────────┘                                    └──────────────────┘
         │                                                      │
         │                                                      │
         │  ① JS 调用原生                                        │
         │                                                      │
         │  bridge.callNative('method', params)                 │
         │ ───────────────────────────────────────────────────> │
         │                                                      │
         │                                       Android: onJsMessage()
         │                                       iOS: onTBridgeMessage()
         │                                                      │
         │  ② 原生返回结果                                        │
         │                                                      │
         │  Promise.resolve(result)             callback.onSuccess(result)
         │ <─────────────────────────────────────────────────── │
         │                                                      │
         │                                                      │
         │  ③ 原生调用 JS                                        │
         │                                                      │
         │  nativeHandler(method, data)        bridge.callJS('method', params)
         │ <───────────────────────────────────────────────────│
         │                                                      │
         │  bridge.setNativeHandler()                          │
         │                                                      │

```

### 方法对照表

| 方向 | JavaScript 端 | Android 端 | iOS 端 |
|------|--------------|-----------|--------|
| **JS → Native** | `bridge.callNative('method', params)` | `onJsMessage(method, params, ...)` | `onTBridgeMessage(method:params:...)` |
| **Native 回调** | `Promise.resolve(result)` | `callback.onSuccess(result)` | `callback.onSuccess(params:)` |
| **Native → JS** | `bridge.setNativeHandler((method, data) => {})` | `bridge.callJS("method", params)` | `bridge.callJS(method:params:)` |

### 架构分层

```
┌─────────────────────────────────────────┐
│          业务层 (Business Layer)         │
│  - 自定义响应格式 (code, message, data)  │
│  - 业务逻辑处理                          │
└─────────────────────────────────────────┘
                    ↕️
┌─────────────────────────────────────────┐
│          核心层 (Core Layer)             │
│  - 消息传递 (method, params, callbackId)│
│  - 回调管理                              │
│  - 平台适配                              │
└─────────────────────────────────────────┘
```

### 核心概念

1. **消息格式**
```typescript
interface Message {
  method: string        // 方法名
  params?: any         // 参数
  callbackId?: string  // 回调 ID（自动管理）
}
```

2. **平台检测**
- 自动检测运行环境（iOS、Android、Web）
- 统一的 API，无需手动判断平台

3. **回调机制**
- 自动生成唯一 callbackId
- 支持 Promise 和 Callback 两种方式
- 自动超时处理（默认 5 秒）

## 🤝 贡献

欢迎提交 Issue ！

## 📄 许可证

MIT License - 详见 [LICENSE](LICENSE) 文件

## 👤 作者

KaJIn Lee

## 🙋 常见问题

### 1. 如何处理超时？

```typescript
// 自定义超时时间（单位：毫秒）
const result = await bridge.callNative({
  method: 'longOperation',
  params: { data: 'xxx' },
  timeout: 10000  // 10 秒
})
```

### 2. 如何自定义响应格式？

使用响应转换器：

```typescript
const bridge = new TBridge((response) => {
  // 自定义业务格式
  if (response.code === 0) {
    return response.data  // 成功返回数据
  } else {
    return new Error(response.message)  // 失败返回错误
  }
})
```

### 3. 如何防止内存泄漏？

- **Android**: 在 Activity/Fragment 销毁时调用 `bridge.destroy()`
- **iOS**: 在 ViewController 销毁时调用 `bridge.destroy()`
- TBridge 内部使用弱引用持有 WebView

### 4. 支持哪些平台？

- ✅ iOS 12+
- ✅ Android 5.0+ (API 21+)
- ✅ 现代浏览器（用于调试）

## 🔄 更新日志

查看 [CHANGELOG.md](CHANGELOG.md) 了解版本历史。

---

如有问题或建议，欢迎提交 [Issue](https://github.com/KaJInL/tbridge/issues)

