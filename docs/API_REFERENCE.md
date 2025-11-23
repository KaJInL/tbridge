# TBridge API 参考文档

完整的 TBridge API 文档，包含所有平台的详细接口说明。

## 目录

- [消息格式](#消息格式)
- [JavaScript/TypeScript API](#javascripttypescript-api)
- [Android API](#android-api)
- [iOS API](#ios-api)
- [错误代码](#错误代码)

## 消息格式

### 核心消息结构

```typescript
interface NativeMessage {
  method?: string        // 方法名
  params?: any          // 参数（可以是任意 JSON 可序列化的值）
  callbackId?: string   // 回调 ID（由 TBridge 自动管理）
}
```

### 业务响应格式（推荐）

```typescript
interface BusinessResponse<T = any> {
  code: number      // 状态码（0 表示成功）
  message: string   // 提示信息
  data?: T          // 返回数据
}
```

**示例:**

成功响应：
```json
{
  "code": 0,
  "message": "成功",
  "data": {
    "userId": "123",
    "userName": "张三"
  }
}
```

失败响应：
```json
{
  "code": -1,
  "message": "用户不存在"
}
```

## JavaScript/TypeScript API

### TBridge 类

#### 构造函数

```typescript
constructor(responseTransformer?: ResponseTransformer)
```

创建一个新的 TBridge 实例。

**参数:**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| responseTransformer | ResponseTransformer | 否 | 响应转换函数 |

**ResponseTransformer 类型:**

```typescript
type ResponseTransformer = (params: any) => any | Error
```

如果返回 `Error` 对象，Promise 会被 reject；否则会被 resolve。

**示例:**

```typescript
// 不使用转换器
const bridge = new TBridge()

// 使用转换器
const bridge = new TBridge((response) => {
  if (response.code === 0) {
    return response.data  // 成功
  } else {
    return new Error(response.message)  // 失败
  }
})
```

---

#### callNative()

调用原生方法。支持 Promise 和 Callback 两种方式。

##### 重载 1: Promise 方式

```typescript
callNative<T = any>(
  method: string,
  params?: Record<string, any>,
  timeout?: number
): Promise<T>
```

**参数:**

| 参数 | 类型 | 必填 | 默认值 | 说明 |
|------|------|------|--------|------|
| method | string | 是 | - | 方法名 |
| params | Record<string, any> | 否 | undefined | 参数对象 |
| timeout | number | 否 | 5000 | 超时时间（毫秒） |

**返回值:**

返回一个 Promise，resolve 时返回原生响应的数据。

**示例:**

```typescript
// 基本调用
const result = await bridge.callNative('getUserInfo', { userId: '123' })

// 自定义超时
const result = await bridge.callNative('longOperation', { data: 'xxx' }, 10000)

// 无参数调用
const result = await bridge.callNative('checkLogin')
```

##### 重载 2: 选项对象方式

```typescript
callNative<T = any>(options: CallNativeOptions<T>): Promise<T> | void
```

**CallNativeOptions 接口:**

```typescript
interface CallNativeOptions<T = any> {
  method: string
  params?: Record<string, any>
  timeout?: number
  callback?: CallbackFunction
}
```

**参数:**

| 参数 | 类型 | 必填 | 默认值 | 说明 |
|------|------|------|--------|------|
| method | string | 是 | - | 方法名 |
| params | Record<string, any> | 否 | undefined | 参数对象 |
| timeout | number | 否 | 5000 | 超时时间（毫秒） |
| callback | CallbackFunction | 否 | undefined | 回调函数 |

**返回值:**

- 如果提供了 callback，返回 void
- 否则返回 Promise

**示例:**

```typescript
// Promise 方式
const result = await bridge.callNative({
  method: 'getUserInfo',
  params: { userId: '123' },
  timeout: 8000
})

// Callback 方式
bridge.callNative({
  method: 'getUserInfo',
  params: { userId: '123' },
  callback: (data, error) => {
    if (error) {
      console.error('失败:', error)
    } else {
      console.log('成功:', data)
    }
  }
})
```

##### 重载 3: 回调函数方式

```typescript
callNative(
  method: string,
  params: Record<string, any> | undefined,
  callback: CallbackFunction
): void
```

**参数:**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| method | string | 是 | 方法名 |
| params | Record<string, any> \| undefined | 是 | 参数对象或 undefined |
| callback | CallbackFunction | 是 | 回调函数 |

**CallbackFunction 类型:**

```typescript
type CallbackFunction = (data?: any, error?: Error) => void
```

**示例:**

```typescript
bridge.callNative('getUserInfo', { userId: '123' }, (data, error) => {
  if (error) {
    console.error('调用失败:', error)
  } else {
    console.log('用户信息:', data)
  }
})
```

---

#### getPlatform()

获取当前运行的平台。

```typescript
getPlatform(): Platform
```

**Platform 类型:**

```typescript
type Platform = 'android' | 'ios' | 'web' | 'unknown'
```

**返回值:**

| 值 | 说明 |
|----|------|
| 'android' | Android 环境 |
| 'ios' | iOS 环境 |
| 'web' | 浏览器环境 |
| 'unknown' | 未知环境 |

**示例:**

```typescript
const platform = bridge.getPlatform()

if (platform === 'ios') {
  // iOS 特定逻辑
} else if (platform === 'android') {
  // Android 特定逻辑
} else {
  // Web 或未知环境
}
```

---

#### setNativeHandler()

设置原生调用 JS 的处理器。

```typescript
setNativeHandler(handler: (method: string, data: any) => void): void
```

**参数:**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| handler | (method: string, data: any) => void | 是 | 处理函数 |

**示例:**

```typescript
bridge.setNativeHandler((method, data) => {
  console.log('收到原生调用:', method, data)
  
  switch (method) {
    case 'onUserLogin':
      handleUserLogin(data)
      break
    case 'onPushMessage':
      handlePushMessage(data)
      break
    default:
      console.warn('未知方法:', method)
  }
})
```

---

#### removeNativeHandler()

移除原生调用处理器。

```typescript
removeNativeHandler(): void
```

**示例:**

```typescript
bridge.removeNativeHandler()
```

---

#### setResponseTransformer()

动态设置响应转换函数。

```typescript
setResponseTransformer(transformer: ResponseTransformer): void
```

**参数:**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| transformer | ResponseTransformer | 是 | 响应转换函数 |

**示例:**

```typescript
bridge.setResponseTransformer((response) => {
  if (response.code === 0) {
    return response.data
  } else {
    return new Error(response.message || '请求失败')
  }
})
```

---

#### removeResponseTransformer()

移除响应转换函数。

```typescript
removeResponseTransformer(): void
```

**示例:**

```typescript
bridge.removeResponseTransformer()
```

---

## Android API

### TBridge 类

#### 构造函数

```kotlin
TBridge(
    webView: WebView,
    messageHandler: OnJsMessage
)
```

**参数:**

| 参数 | 类型 | 说明 |
|------|------|------|
| webView | WebView | WebView 实例 |
| messageHandler | OnJsMessage | 消息处理器 |

**示例:**

```kotlin
val bridge = TBridge(webView, object : OnJsMessage {
    override fun onJsMessage(
        method: String,
        params: String?,
        callbackId: String?,
        context: Context,
        callback: JsCallback
    ) {
        // 处理 JS 调用
    }
})

// 注入到 WebView
webView.addJavascriptInterface(bridge, bridge.getBridgeName())
```

---

#### callJS()

调用 JavaScript 方法。

```kotlin
fun callJS(method: String, params: Any?)
```

**参数:**

| 参数 | 类型 | 说明 |
|------|------|------|
| method | String | JS 方法名 |
| params | Any? | 参数（支持 Map, List, String, Number 等） |

**示例:**

```kotlin
// 传递 Map
bridge.callJS("onUserLogin", mapOf(
    "userId" to "123",
    "userName" to "张三"
))

// 传递 List
bridge.callJS("updateList", listOf(1, 2, 3))

// 传递字符串
bridge.callJS("showMessage", "Hello")

// 无参数
bridge.callJS("refresh", null)
```

---

#### destroy()

清理资源，防止内存泄漏。

```kotlin
fun destroy()
```

**示例:**

```kotlin
override fun onDestroy() {
    super.onDestroy()
    bridge.destroy()
}
```

---

#### getBridgeName()

获取 Bridge 名称。

```kotlin
fun getBridgeName(): String
```

**返回值:**

返回 `"AndroidBridge"`。

**示例:**

```kotlin
val bridgeName = bridge.getBridgeName()  // "AndroidBridge"
```

---

### OnJsMessage 接口

处理来自 JavaScript 的调用。

```kotlin
interface OnJsMessage {
    fun onJsMessage(
        method: String,
        params: String?,
        callbackId: String?,
        context: Context,
        callback: JsCallback
    )
}
```

**参数:**

| 参数 | 类型 | 说明 |
|------|------|------|
| method | String | JS 调用的方法名 |
| params | String? | JS 传递的参数（JSON 字符串） |
| callbackId | String? | 回调 ID（如有值会自动回调 JS） |
| context | Context | Android Context |
| callback | JsCallback | 回调接口 |

**示例:**

```kotlin
object : OnJsMessage {
    override fun onJsMessage(
        method: String,
        params: String?,
        callbackId: String?,
        context: Context,
        callback: JsCallback
    ) {
        when (method) {
            "getUserInfo" -> {
                val userInfo = mapOf("userId" to "123", "userName" to "张三")
                callback.onSuccess(mapOf("code" to 0, "data" to userInfo))
            }
            else -> {
                callback.onError(mapOf("code" to -1, "message" to "未知方法"))
            }
        }
    }
}
```

---

### JsCallback 接口

用于返回结果给 JavaScript。

```kotlin
interface JsCallback {
    fun onSuccess(params: Any?)
    fun onError(params: Any?)
}
```

#### onSuccess()

成功回调。

```kotlin
fun onSuccess(params: Any?)
```

**参数:**

| 参数 | 类型 | 说明 |
|------|------|------|
| params | Any? | 返回的数据 |

**示例:**

```kotlin
callback.onSuccess(mapOf(
    "code" to 0,
    "message" to "成功",
    "data" to mapOf("userId" to "123")
))
```

---

#### onError()

失败回调。

```kotlin
fun onError(params: Any?)
```

**参数:**

| 参数 | 类型 | 说明 |
|------|------|------|
| params | Any? | 错误信息 |

**示例:**

```kotlin
callback.onError(mapOf(
    "code" to -1,
    "message" to "用户不存在"
))
```

---

## iOS API

### TBridge 类

#### 初始化

```swift
public init(webView: WKWebView, messageHandler: OnTBridgeMessage)
```

**参数:**

| 参数 | 类型 | 说明 |
|------|------|------|
| webView | WKWebView | WKWebView 实例 |
| messageHandler | OnTBridgeMessage | 消息处理器 |

**示例:**

```swift
let bridge = TBridge(webView: webView, messageHandler: self)
```

---

#### callJS()

调用 JavaScript 方法。

```swift
public func callJS(method: String, params: Any?)
```

**参数:**

| 参数 | 类型 | 说明 |
|------|------|------|
| method | String | JS 方法名 |
| params | Any? | 参数（支持 Dictionary, Array, String, Number 等） |

**示例:**

```swift
// 传递 Dictionary
bridge.callJS(method: "onUserLogin", params: [
    "userId": "123",
    "userName": "张三"
])

// 传递 Array
bridge.callJS(method: "updateList", params: [1, 2, 3])

// 传递字符串
bridge.callJS(method: "showMessage", params: "Hello")

// 无参数
bridge.callJS(method: "refresh", params: nil)
```

---

#### destroy()

清理资源，防止内存泄漏。

```swift
public func destroy()
```

**示例:**

```swift
deinit {
    bridge.destroy()
}
```

---

#### getBridgeName()

获取 Bridge 名称。

```swift
public func getBridgeName() -> String
```

**返回值:**

返回 `"iOSBridge"`。

**示例:**

```swift
let bridgeName = bridge.getBridgeName()  // "iOSBridge"
```

---

### OnTBridgeMessage 协议

处理来自 JavaScript 的调用。

```swift
public protocol OnTBridgeMessage {
    func onTBridgeMessage(
        method: String,
        params: String?,
        callbackId: String?,
        callback: TBridgeCallback
    ) throws
}
```

**参数:**

| 参数 | 类型 | 说明 |
|------|------|------|
| method | String | JS 调用的方法名 |
| params | String? | JS 传递的参数（JSON 字符串） |
| callbackId | String? | 回调 ID（如有值会自动回调 JS） |
| callback | TBridgeCallback | 回调接口 |

**示例:**

```swift
extension ViewController: OnTBridgeMessage {
    func onTBridgeMessage(
        method: String,
        params: String?,
        callbackId: String?,
        callback: TBridgeCallback
    ) throws {
        switch method {
        case "getUserInfo":
            let userInfo = ["userId": "123", "userName": "张三"]
            callback.onSuccess(params: ["code": 0, "data": userInfo])
        default:
            callback.onError(params: ["code": -1, "message": "未知方法"])
        }
    }
}
```

---

### TBridgeCallback 协议

用于返回结果给 JavaScript。

```swift
public protocol TBridgeCallback {
    func onSuccess(params: Any?)
    func onError(params: Any?)
}
```

#### onSuccess()

成功回调。

```swift
func onSuccess(params: Any?)
```

**参数:**

| 参数 | 类型 | 说明 |
|------|------|------|
| params | Any? | 返回的数据 |

**示例:**

```swift
callback.onSuccess(params: [
    "code": 0,
    "message": "成功",
    "data": ["userId": "123"]
])
```

---

#### onError()

失败回调。

```swift
func onError(params: Any?)
```

**参数:**

| 参数 | 类型 | 说明 |
|------|------|------|
| params | Any? | 错误信息 |

**示例:**

```swift
callback.onError(params: [
    "code": -1,
    "message": "用户不存在"
])
```

---

## 错误代码

### 推荐的错误代码规范

| 代码 | 说明 |
|------|------|
| 0 | 成功 |
| -1 | 通用错误 |
| -2 | 参数错误 |
| -3 | 未授权 |
| -4 | 未找到 |
| -5 | 网络错误 |
| -6 | 超时 |
| -7 | 取消 |
| -100 到 -199 | 用户模块错误 |
| -200 到 -299 | 系统模块错误 |
| -300 到 -399 | 支付模块错误 |
| -400 到 -499 | 文件模块错误 |

### 内置错误

TBridge 会自动抛出以下错误：

| 错误信息 | 触发条件 |
|---------|---------|
| `JSBridge callNative timeout: methodName` | 调用超时（默认 5 秒） |
| `WebView has been garbage collected` | WebView 已被回收 |
| `ViewController 已释放` | ViewController 已释放（iOS） |

---

## 最佳实践

### 1. 统一错误处理

```typescript
interface Response<T = any> {
  code: number
  message: string
  data?: T
}

const bridge = new TBridge((response: Response) => {
  if (response.code === 0) {
    return response.data
  } else {
    return new Error(`[${response.code}] ${response.message}`)
  }
})
```

### 2. 类型安全

```typescript
interface UserInfo {
  userId: string
  userName: string
  email: string
}

// 指定返回类型
async function getUserInfo(userId: string): Promise<UserInfo> {
  return await bridge.callNative<UserInfo>('getUserInfo', { userId })
}
```

### 3. 超时控制

```typescript
// 快速操作：默认 5 秒
await bridge.callNative('quickMethod', params)

// 慢速操作：自定义超时
await bridge.callNative('uploadFile', params, 30000)  // 30 秒
```

### 4. 错误恢复

```typescript
async function getUserInfo(userId: string): Promise<UserInfo | null> {
  try {
    return await bridge.callNative('getUserInfo', { userId })
  } catch (error) {
    console.error('获取用户信息失败:', error)
    // 返回默认值或缓存数据
    return null
  }
}
```

---

如有疑问，请参考 [集成指南](./INTEGRATION_GUIDE.md) 或提交 [Issue](https://github.com/KaJInL/tbridge/issues)。

