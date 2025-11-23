# TBridge 示例集合

本文档包含各种常见使用场景的最小化实现示例。

## 📋 目录

- [基础调用](#基础调用)
- [用户认证](#用户认证)
- [文件上传](#文件上传)
- [系统功能](#系统功能)

## 基础调用

### 前端调用原生

```typescript
import { TBridge } from '@kajin/tbridge'

const bridge = new TBridge()

// Promise 方式
const result = await bridge.callNative('methodName', { key: 'value' })

// Callback 方式
bridge.callNative('methodName', { key: 'value' }, (data, error) => {
  if (error) {
    console.error('失败:', error)
  } else {
    console.log('成功:', data)
  }
})
```

### 原生调用前端

```typescript
// 设置处理器
bridge.setNativeHandler((method, data) => {
  console.log('原生调用:', method, data)
})
```

### Android 实现

```kotlin
val bridge = TBridge(webView, object : OnJsMessage {
    override fun onJsMessage(
        method: String,
        params: String?,
        callbackId: String?,
        context: Context,
        callback: JsCallback
    ) {
        callback.onSuccess(mapOf("result" to "success"))
    }
})

// 调用 JS
bridge.callJS("methodName", mapOf("key" to "value"))
```

### iOS 实现

```swift
let bridge = TBridge(webView: webView, messageHandler: self)

extension ViewController: OnTBridgeMessage {
    func onTBridgeMessage(
        method: String,
        params: String?,
        callbackId: String?,
        callback: TBridgeCallback
    ) throws {
        callback.onSuccess(params: ["result": "success"])
    }
}

// 调用 JS
bridge.callJS(method: "methodName", params: ["key": "value"])
```

## 用户认证

### 前端

```typescript
// 登录
async function login(username: string, password: string) {
  const result = await bridge.callNative('login', { username, password })
  localStorage.setItem('token', result.token)
  return result
}

// 登出
async function logout() {
  await bridge.callNative('logout')
  localStorage.removeItem('token')
}

// 监听登录状态变化
bridge.setNativeHandler((method, data) => {
  if (method === 'onLoginExpired') {
    window.location.href = '/login'
  }
})
```

### Android

```kotlin
class AuthHandler(private val activity: Activity) {
    fun handle(method: String, params: String?, callback: JsCallback) {
        when (method) {
            "login" -> {
                val json = JSONObject(params ?: "{}")
                val username = json.optString("username")
                // 执行登录逻辑
                callback.onSuccess(mapOf(
                    "token" to "mock_token",
                    "userId" to "123"
                ))
            }
            "logout" -> {
                // 清除 token
                callback.onSuccess(mapOf("success" to true))
            }
        }
    }
}
```

### iOS

```swift
class AuthHandler {
    func handle(method: String, params: String?, callback: TBridgeCallback) {
        switch method {
        case "login":
            guard let params = params,
                  let data = params.data(using: .utf8),
                  let json = try? JSONSerialization.jsonObject(with: data) as? [String: Any],
                  let username = json["username"] as? String else {
                callback.onError(params: ["error": "参数错误"])
                return
            }
            // 执行登录逻辑
            callback.onSuccess(params: [
                "token": "mock_token",
                "userId": "123"
            ])
        case "logout":
            // 清除 token
            callback.onSuccess(params: ["success": true])
        default:
            callback.onError(params: ["error": "未知方法"])
        }
    }
}
```

## 文件上传

### 前端

```typescript
// 选择图片
const imageData = await bridge.callNative('selectImage', {
  maxSize: 1024 * 1024 * 5  // 5MB
})

// 上传文件
const result = await bridge.callNative('uploadFile', {
  fileData: imageData.base64,
  fileName: imageData.fileName
}, 30000)  // 30秒超时

console.log('上传完成:', result.url)
```

### Android

```kotlin
class FileHandler(private val activity: Activity) {
    private val PICK_IMAGE = 1001
    private var callback: JsCallback? = null

    fun handle(method: String, params: String?, cb: JsCallback) {
        when (method) {
            "selectImage" -> {
                callback = cb
                val intent = Intent(Intent.ACTION_PICK).apply { type = "image/*" }
                activity.startActivityForResult(intent, PICK_IMAGE)
            }
            "uploadFile" -> {
                val json = JSONObject(params ?: "{}")
                val base64 = json.optString("fileData")
                // 上传逻辑
                cb.onSuccess(mapOf("url" to "https://example.com/file.jpg"))
            }
        }
    }

    fun onActivityResult(requestCode: Int, resultCode: Int, data: Intent?) {
        if (requestCode == PICK_IMAGE && resultCode == Activity.RESULT_OK) {
            data?.data?.let { uri ->
                // 读取图片并转 Base64
                callback?.onSuccess(mapOf(
                    "base64" to "...",
                    "fileName" to "image.jpg"
                ))
            }
        }
    }
}
```

### iOS

```swift
class FileHandler: NSObject {
    private var callback: TBridgeCallback?
    
    func handle(method: String, params: String?, cb: TBridgeCallback) {
        switch method {
        case "selectImage":
            callback = cb
            let picker = UIImagePickerController()
            picker.delegate = self
            viewController?.present(picker, animated: true)
        case "uploadFile":
            guard let params = params,
                  let data = params.data(using: .utf8),
                  let json = try? JSONSerialization.jsonObject(with: data) as? [String: Any],
                  let base64 = json["fileData"] as? String else {
                cb.onError(params: ["error": "参数错误"])
                return
            }
            // 上传逻辑
            cb.onSuccess(params: ["url": "https://example.com/file.jpg"])
        default:
            cb.onError(params: ["error": "未知方法"])
        }
    }
}

extension FileHandler: UIImagePickerControllerDelegate, UINavigationControllerDelegate {
    func imagePickerController(_ picker: UIImagePickerController, didFinishPickingMediaWithInfo info: [UIImagePickerController.InfoKey : Any]) {
        picker.dismiss(animated: true)
        guard let image = info[.originalImage] as? UIImage,
              let imageData = image.jpegData(compressionQuality: 0.8) else {
            callback?.onError(params: ["error": "获取图片失败"])
            return
        }
        let base64 = imageData.base64EncodedString()
        callback?.onSuccess(params: [
            "base64": base64,
            "fileName": "image.jpg"
        ])
    }
}
```

## 系统功能

### 显示提示

**前端:**
```typescript
await bridge.callNative('showToast', { message: 'Hello' })
```

**Android:**
```kotlin
"showToast" -> {
    val json = JSONObject(params ?: "{}")
    val message = json.optString("message")
    Toast.makeText(context, message, Toast.LENGTH_SHORT).show()
    callback.onSuccess(null)
}
```

**iOS:**
```swift
case "showAlert":
    guard let params = params,
          let data = params.data(using: .utf8),
          let json = try? JSONSerialization.jsonObject(with: data) as? [String: Any],
          let message = json["message"] as? String else { return }
    let alert = UIAlertController(title: nil, message: message, preferredStyle: .alert)
    alert.addAction(UIAlertAction(title: "确定", style: .default))
    viewController?.present(alert, animated: true)
    callback.onSuccess(params: nil)
```

### 打开 URL

**前端:**
```typescript
await bridge.callNative('openUrl', { url: 'https://example.com' })
```

**Android:**
```kotlin
"openUrl" -> {
    val json = JSONObject(params ?: "{}")
    val url = json.optString("url")
    val intent = Intent(Intent.ACTION_VIEW, Uri.parse(url))
    context.startActivity(intent)
    callback.onSuccess(null)
}
```

**iOS:**
```swift
case "openUrl":
    guard let params = params,
          let data = params.data(using: .utf8),
          let json = try? JSONSerialization.jsonObject(with: data) as? [String: Any],
          let urlString = json["url"] as? String,
          let url = URL(string: urlString) else { return }
    UIApplication.shared.open(url)
    callback.onSuccess(params: nil)
```

### 震动

**前端:**
```typescript
await bridge.callNative('vibrate')
```

**Android:**
```kotlin
"vibrate" -> {
    val vibrator = context.getSystemService(Context.VIBRATOR_SERVICE) as Vibrator
    vibrator.vibrate(200)
    callback.onSuccess(null)
}
```

**iOS:**
```swift
case "vibrate":
    import AudioToolbox
    AudioServicesPlaySystemSound(kSystemSoundID_Vibrate)
    callback.onSuccess(params: nil)
```

## 💡 提示

### 响应格式化

如果需要统一的业务响应格式，可以使用响应转换器：

```typescript
const bridge = new TBridge((response) => {
  if (response.code === 0) {
    return response.data  // 成功返回数据
  } else {
    return new Error(response.message)  // 失败返回错误
  }
})
```

### 超时控制

```typescript
// 自定义超时时间
await bridge.callNative('method', params, 10000)  // 10秒
```

### 平台检测

```typescript
const platform = bridge.getPlatform()  // 'ios' | 'android' | 'web'
```

---

完整的项目示例请查看 [demos 目录](../demos/)。

如需更多示例，请提交 [Issue](https://github.com/KaJInL/tbridge/issues)。
