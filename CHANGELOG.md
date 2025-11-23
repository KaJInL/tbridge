# 更新日志

本文档记录 TBridge 的所有重要变更。

格式基于 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.0.0/)，
并遵循 [语义化版本](https://semver.org/lang/zh-CN/)。

## [1.0.0] - 2025-11-22

### 新增
- ✨ TBridge 核心功能首次发布
- 🚀 支持 JavaScript 与 iOS/Android 双向通信
- 📱 完整的 TypeScript/JavaScript SDK
- 🤖 完整的 Android Kotlin SDK
- 🍎 完整的 iOS Swift SDK
- ⚡ 支持 Promise 和 Callback 两种调用模式
- 🎯 自动回调管理（callbackId）
- ⏱️ 超时控制机制
- 🔄 响应转换器支持
- 🛡️ 内存安全（弱引用机制）
- 📚 完整的文档和示例

### TypeScript/JavaScript SDK
- 平台自动检测（iOS/Android/Web/Unknown）
- Promise 和 Callback 调用方式
- 响应转换器（ResponseTransformer）
- 原生调用处理器（NativeHandler）
- 完整的 TypeScript 类型定义
- 零依赖，轻量级设计

### Android SDK
- 基于 Kotlin 实现
- JavascriptInterface 集成
- 消息处理器接口（OnJsMessage）
- 回调接口（JsCallback）

### iOS SDK
- 基于 Swift 实现
- WKScriptMessageHandler 集成
- 消息处理器协议（OnTBridgeMessage）
- 回调协议（TBridgeCallback）
- Console 日志捕获
- 支持 Swift Package Manager

### 文档
- 主仓库 README ([README.md](./README.md))
- 文档中心导航 ([docs/README.md](./docs/README.md))
- 集成指南 ([docs/INTEGRATION_GUIDE.md](./docs/INTEGRATION_GUIDE.md))
- API 参考文档 ([docs/API_REFERENCE.md](./docs/API_REFERENCE.md))
- 示例代码集 ([docs/EXAMPLES.md](./docs/EXAMPLES.md))
- 版本兼容性说明 ([docs/COMPATIBILITY.md](./docs/COMPATIBILITY.md))
- 各平台详细文档
  - TypeScript/JavaScript ([../tbridge-ts/README.md](../tbridge-ts/README.md))
  - Android ([../tbridge_android/README.md](../tbridge_android/README.md))
  - iOS ([../tbridge-ios/README.md](../tbridge-ios/README.md))

## [未来计划]


### 考虑中
- [ ] webview版本更新服务端插件

---

## 贡献指南

如果您发现任何问题或有改进建议，欢迎：
1. 提交 [Issue](https://github.com/KaJInL/tbridge/issues)
2. 创建 [Pull Request](https://github.com/KaJInL/tbridge/pulls)

---

[1.0.0]: https://github.com/KaJInL/tbridge/releases/tag/v0.1.0