# TBridge 集成指南

本指南将帮助你快速集成 TBridge 到你的项目中。

## 📋 目录

- [前期准备](#前期准备)
- [前端集成](#前端集成)
- [Android 集成](#android-集成)
- [iOS 集成](#ios-集成)
- [测试验证](#测试验证)
- [常见问题](#常见问题)
- [最佳实践](#最佳实践)

## 前期准备

### 1. 确认环境要求

**前端:**
- Node.js 14+
- npm 或 yarn
- 支持 ES6+ 的构建工具（如 Webpack, Vite, Rollup）

**Android:**
- Android Studio 2021.1+
- Kotlin 1.8+
- Gradle 7.0+
- minSdkVersion 21 (Android 5.0)
- targetSdkVersion 34 (Android 14)

**iOS:**
- Xcode 14+
- Swift 5.0+
- iOS 12.0+

### 2. 规划接口设计

在开始集成前，建议先规划好 JS 和原生之间的接口：

**示例接口设计文档:**

```typescript
// 用户模块
interface UserBridge {
  // JS 调用原生
  getUserInfo(params: { userId: string }): Promise<UserInfo>
  updateUserInfo(params: UserInfo): Promise<void>
  logout(): Promise<void>
  
  // 原生调用 JS
  onUserLogin(data: { userId: string, token: string }): void
  onUserLogout(): void
}

// 系统模块
interface SystemBridge {
  // JS 调用原生
  showToast(params: { message: string }): Promise<void>
  vibrate(): Promise<void>
  openUrl(params: { url: string }): Promise<void>
  
  // 原生调用 JS
  onAppBackground(): void
  onAppForeground(): void
}
```

## 前端集成

### 第 1 步：安装依赖

```bash
npm install @kajin/tbridge
# 或
yarn add @kajin/tbridge
```

### 第 2 步：创建 Bridge 实例

创建一个单例的 Bridge 实例，方便全局使用：

**`src/utils/bridge.ts`:**

```typescript
import { TBridge } from '@kajin/tbridge'

// 定义业务响应格式
interface BusinessResponse<T = any> {
  code: number
  message: string
  data?: T
}

// 创建 Bridge 实例，配置响应转换器
const bridge = new TBridge((response: BusinessResponse) => {
  // 统一处理业务响应格式
  if (response.code === 0) {
    return response.data  // 成功返回数据
  } else {
    return new Error(response.message || '请求失败')  // 失败返回错误
  }
})

// 设置原生调用处理器
bridge.setNativeHandler((method, data) => {
  console.log('[Bridge] 收到原生调用:', method, data)
  
  // 分发到具体的处理函数
  switch (method) {
    case 'onUserLogin':
      handleUserLogin(data)
      break
    case 'onUserLogout':
      handleUserLogout()
      break
    case 'onAppBackground':
      handleAppBackground()
      break
    case 'onAppForeground':
      handleAppForeground()
      break
    default:
      console.warn('[Bridge] 未知的原生调用:', method)
  }
})

// 原生调用的处理函数
function handleUserLogin(data: any) {
  console.log('用户登录:', data)
  // 更新应用状态
  // store.dispatch(login(data))
}

function handleUserLogout() {
  console.log('用户登出')
  // 清理应用状态
  // store.dispatch(logout())
}

function handleAppBackground() {
  console.log('应用进入后台')
}

function handleAppForeground() {
  console.log('应用进入前台')
}

export default bridge
```

### 第 3 步：封装业务方法

创建业务模块，封装具体的调用方法：

**`src/services/userService.ts`:**

```typescript
import bridge from '@/utils/bridge'

// 用户信息类型
export interface UserInfo {
  userId: string
  userName: string
  email: string
  avatar: string
}

// 获取用户信息
export async function getUserInfo(userId: string): Promise<UserInfo> {
  return await bridge.callNative('getUserInfo', { userId })
}

// 更新用户信息
export async function updateUserInfo(userInfo: UserInfo): Promise<void> {
  await bridge.callNative('updateUserInfo', userInfo)
}

// 退出登录
export async function logout(): Promise<void> {
  await bridge.callNative('logout')
}
```

**`src/services/systemService.ts`:**

```typescript
import bridge from '@/utils/bridge'

// 显示提示
export async function showToast(message: string): Promise<void> {
  await bridge.callNative('showToast', { message })
}

// 震动
export async function vibrate(): Promise<void> {
  await bridge.callNative('vibrate')
}

// 打开 URL
export async function openUrl(url: string): Promise<void> {
  await bridge.callNative('openUrl', { url })
}

// 分享文本
export async function shareText(text: string): Promise<void> {
  await bridge.callNative('shareText', { text })
}
```

### 第 4 步：在组件中使用

**React 示例:**

```tsx
import React, { useState, useEffect } from 'react'
import { getUserInfo, updateUserInfo, logout } from '@/services/userService'
import { showToast } from '@/services/systemService'
import type { UserInfo } from '@/services/userService'

function UserProfile() {
  const [user, setUser] = useState<UserInfo | null>(null)
  const [loading, setLoading] = useState(false)

  useEffect(() => {
    loadUserInfo()
  }, [])

  const loadUserInfo = async () => {
    try {
      setLoading(true)
      const info = await getUserInfo('123')
      setUser(info)
    } catch (error) {
      console.error('获取用户信息失败:', error)
      await showToast('获取用户信息失败')
    } finally {
      setLoading(false)
    }
  }

  const handleLogout = async () => {
    try {
      await logout()
      setUser(null)
      await showToast('已退出登录')
    } catch (error) {
      console.error('退出失败:', error)
    }
  }

  if (loading) return <div>加载中...</div>
  if (!user) return <div>未登录</div>

  return (
    <div>
      <h2>{user.userName}</h2>
      <p>{user.email}</p>
      <img src={user.avatar} alt="Avatar" />
      <button onClick={handleLogout}>退出登录</button>
    </div>
  )
}

export default UserProfile
```

**Vue 示例:**

```vue
<template>
  <div>
    <div v-if="loading">加载中...</div>
    <div v-else-if="!user">未登录</div>
    <div v-else>
      <h2>{{ user.userName }}</h2>
      <p>{{ user.email }}</p>
      <img :src="user.avatar" alt="Avatar" />
      <button @click="handleLogout">退出登录</button>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, onMounted } from 'vue'
import { getUserInfo, logout } from '@/services/userService'
import { showToast } from '@/services/systemService'
import type { UserInfo } from '@/services/userService'

const user = ref<UserInfo | null>(null)
const loading = ref(false)

onMounted(() => {
  loadUserInfo()
})

const loadUserInfo = async () => {
  try {
    loading.value = true
    user.value = await getUserInfo('123')
  } catch (error) {
    console.error('获取用户信息失败:', error)
    await showToast('获取用户信息失败')
  } finally {
    loading.value = false
  }
}

const handleLogout = async () => {
  try {
    await logout()
    user.value = null
    await showToast('已退出登录')
  } catch (error) {
    console.error('退出失败:', error)
  }
}
</script>
```

## Android 集成

### 第 1 步：添加依赖

在 `build.gradle.kts` 中添加：

```kotlin
dependencies {
    implementation("com.kajlee:tbridge:1.0.0")
}
```

### 第 2 步：配置 WebView

**`MainActivity.kt`:**

```kotlin
class MainActivity : AppCompatActivity() {
    private lateinit var webView: WebView
    private lateinit var bridge: TBridge

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)

        webView = findViewById(R.id.webView)
        setupWebView()
        setupBridge()
        
        // 加载本地 HTML
        webView.loadUrl("file:///android_asset/index.html")
        
        // 或加载远程 URL
        // webView.loadUrl("https://your-app.com")
    }

    private fun setupWebView() {
        webView.settings.apply {
            // 启用 JavaScript
            javaScriptEnabled = true
            
            // 启用 DOM 存储
            domStorageEnabled = true
            
            // 允许文件访问
            allowFileAccess = true
            
            // 允许混合内容（如果需要）
            if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.LOLLIPOP) {
                mixedContentMode = WebSettings.MIXED_CONTENT_ALWAYS_ALLOW
            }
            
            // 缓存设置
            cacheMode = WebSettings.LOAD_DEFAULT
        }
        
        // 设置 WebViewClient
        webView.webViewClient = object : WebViewClient() {
            override fun onPageFinished(view: WebView?, url: String?) {
                super.onPageFinished(view, url)
                Log.d("WebView", "页面加载完成: $url")
            }
        }
    }

    private fun setupBridge() {
        bridge = TBridge(webView, BridgeMessageHandler(this))
        webView.addJavascriptInterface(bridge, bridge.getBridgeName())
    }

    override fun onDestroy() {
        super.onDestroy()
        bridge.destroy()
    }
}
```

### 第 3 步：实现消息处理器

创建一个消息路由器，分发到不同的业务模块：

**`BridgeMessageHandler.kt`:**

```kotlin
class BridgeMessageHandler(private val activity: MainActivity) : OnJsMessage {
    private val userHandler = UserBridgeHandler(activity)
    private val systemHandler = SystemBridgeHandler(activity)

    override fun onJsMessage(
        method: String,
        params: String?,
        callbackId: String?,
        context: Context,
        callback: JsCallback
    ) {
        Log.d("Bridge", "收到 JS 调用: method=$method, params=$params")
        
        // 根据方法名前缀分发
        when {
            method == "getUserInfo" || method == "updateUserInfo" || method == "logout" -> {
                userHandler.handle(method, params, callback)
            }
            method == "showToast" || method == "vibrate" || method == "openUrl" || method == "shareText" -> {
                systemHandler.handle(method, params, callback)
            }
            else -> {
                callback.onError(createErrorResponse(-1, "未知方法: $method"))
            }
        }
    }
    
    private fun createErrorResponse(code: Int, message: String): Map<String, Any> {
        return mapOf(
            "code" to code,
            "message" to message
        )
    }
}
```

### 第 4 步：实现业务模块

**`UserBridgeHandler.kt`:**

```kotlin
class UserBridgeHandler(private val activity: Activity) {
    fun handle(method: String, params: String?, callback: JsCallback) {
        when (method) {
            "getUserInfo" -> getUserInfo(params, callback)
            "updateUserInfo" -> updateUserInfo(params, callback)
            "logout" -> logout(callback)
            else -> callback.onError(mapOf("code" to -1, "message" to "未知方法"))
        }
    }

    private fun getUserInfo(params: String?, callback: JsCallback) {
        try {
            // 解析参数
            val json = JSONObject(params ?: "{}")
            val userId = json.optString("userId")
            
            // 获取用户信息（实际应从数据库或网络获取）
            val userInfo = mapOf(
                "userId" to userId,
                "userName" to "张三",
                "email" to "zhangsan@example.com",
                "avatar" to "https://example.com/avatar.jpg"
            )
            
            callback.onSuccess(mapOf(
                "code" to 0,
                "message" to "成功",
                "data" to userInfo
            ))
        } catch (e: Exception) {
            callback.onError(mapOf(
                "code" to -1,
                "message" to "获取用户信息失败: ${e.message}"
            ))
        }
    }

    private fun updateUserInfo(params: String?, callback: JsCallback) {
        try {
            val json = JSONObject(params ?: "{}")
            val userName = json.optString("userName")
            val email = json.optString("email")
            
            // 更新用户信息
            // saveUserInfo(userName, email)
            
            callback.onSuccess(mapOf(
                "code" to 0,
                "message" to "更新成功"
            ))
        } catch (e: Exception) {
            callback.onError(mapOf(
                "code" to -1,
                "message" to "更新失败: ${e.message}"
            ))
        }
    }

    private fun logout(callback: JsCallback) {
        try {
            // 清理用户数据
            // clearUserSession()
            
            callback.onSuccess(mapOf(
                "code" to 0,
                "message" to "退出成功"
            ))
        } catch (e: Exception) {
            callback.onError(mapOf(
                "code" to -1,
                "message" to "退出失败: ${e.message}"
            ))
        }
    }
}
```

**`SystemBridgeHandler.kt`:**

```kotlin
class SystemBridgeHandler(private val activity: Activity) {
    fun handle(method: String, params: String?, callback: JsCallback) {
        when (method) {
            "showToast" -> showToast(params, callback)
            "vibrate" -> vibrate(callback)
            "openUrl" -> openUrl(params, callback)
            "shareText" -> shareText(params, callback)
            else -> callback.onError(mapOf("code" to -1, "message" to "未知方法"))
        }
    }

    private fun showToast(params: String?, callback: JsCallback) {
        try {
            val json = JSONObject(params ?: "{}")
            val message = json.optString("message", "")
            
            activity.runOnUiThread {
                Toast.makeText(activity, message, Toast.LENGTH_SHORT).show()
            }
            
            callback.onSuccess(mapOf("code" to 0, "message" to "成功"))
        } catch (e: Exception) {
            callback.onError(mapOf("code" to -1, "message" to e.message))
        }
    }

    private fun vibrate(callback: JsCallback) {
        try {
            val vibrator = activity.getSystemService(Context.VIBRATOR_SERVICE) as Vibrator
            if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.O) {
                vibrator.vibrate(VibrationEffect.createOneShot(200, VibrationEffect.DEFAULT_AMPLITUDE))
            } else {
                vibrator.vibrate(200)
            }
            callback.onSuccess(mapOf("code" to 0, "message" to "成功"))
        } catch (e: Exception) {
            callback.onError(mapOf("code" to -1, "message" to e.message))
        }
    }

    private fun openUrl(params: String?, callback: JsCallback) {
        try {
            val json = JSONObject(params ?: "{}")
            val url = json.optString("url")
            
            val intent = Intent(Intent.ACTION_VIEW, Uri.parse(url))
            activity.startActivity(intent)
            
            callback.onSuccess(mapOf("code" to 0, "message" to "成功"))
        } catch (e: Exception) {
            callback.onError(mapOf("code" to -1, "message" to e.message))
        }
    }

    private fun shareText(params: String?, callback: JsCallback) {
        try {
            val json = JSONObject(params ?: "{}")
            val text = json.optString("text")
            
            val intent = Intent(Intent.ACTION_SEND).apply {
                type = "text/plain"
                putExtra(Intent.EXTRA_TEXT, text)
            }
            activity.startActivity(Intent.createChooser(intent, "分享到"))
            
            callback.onSuccess(mapOf("code" to 0, "message" to "成功"))
        } catch (e: Exception) {
            callback.onError(mapOf("code" to -1, "message" to e.message))
        }
    }
}
```

### 第 5 步：添加权限

在 `AndroidManifest.xml` 中添加必要的权限：

```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android">
    <!-- 网络权限 -->
    <uses-permission android:name="android.permission.INTERNET" />
    
    <!-- 震动权限 -->
    <uses-permission android:name="android.permission.VIBRATE" />
    
    <!-- 文件访问权限（如需要） -->
    <uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE" />
    <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
</manifest>
```

## iOS 集成

### 第 1 步：添加依赖

通过 Swift Package Manager 添加：

1. 在 Xcode 中选择 `File` > `Add Package Dependencies...`
2. 输入：`https://github.com/KaJInL/tbridge-ios.git`
3. 选择版本并添加

### 第 2 步：配置 WebView

**`ViewController.swift`:**

```swift
import UIKit
import WebKit
import TBridge

class ViewController: UIViewController {
    private var webView: WKWebView!
    private var bridge: TBridge!
    
    override func viewDidLoad() {
        super.viewDidLoad()
        
        setupWebView()
        setupBridge()
        
        // 加载本地 HTML
        if let url = Bundle.main.url(forResource: "index", withExtension: "html") {
            webView.loadFileURL(url, allowingReadAccessTo: url.deletingLastPathComponent())
        }
        
        // 或加载远程 URL
        // if let url = URL(string: "https://your-app.com") {
        //     webView.load(URLRequest(url: url))
        // }
    }
    
    private func setupWebView() {
        let config = WKWebViewConfiguration()
        
        // 允许内联播放媒体
        config.allowsInlineMediaPlayback = true
        
        // 自动播放媒体
        if #available(iOS 10.0, *) {
            config.mediaTypesRequiringUserActionForPlayback = []
        }
        
        webView = WKWebView(frame: view.bounds, configuration: config)
        webView.autoresizingMask = [.flexibleWidth, .flexibleHeight]
        webView.navigationDelegate = self
        view.addSubview(webView)
    }
    
    private func setupBridge() {
        bridge = TBridge(webView: webView, messageHandler: self)
    }
    
    deinit {
        bridge.destroy()
    }
}

// MARK: - WKNavigationDelegate
extension ViewController: WKNavigationDelegate {
    func webView(_ webView: WKWebView, didFinish navigation: WKNavigation!) {
        print("页面加载完成")
    }
    
    func webView(_ webView: WKWebView, didFail navigation: WKNavigation!, withError error: Error) {
        print("页面加载失败: \(error.localizedDescription)")
    }
}
```

### 第 3 步：实现消息处理器

**`ViewController+TBridge.swift`:**

```swift
extension ViewController: OnTBridgeMessage {
    func onTBridgeMessage(
        method: String,
        params: String?,
        callbackId: String?,
        callback: TBridgeCallback
    ) throws {
        print("收到 JS 调用: method=\(method), params=\(params ?? "nil")")
        
        // 根据方法名分发
        switch method {
        case "getUserInfo", "updateUserInfo", "logout":
            handleUserMethod(method: method, params: params, callback: callback)
        case "showToast", "showAlert", "vibrate", "openUrl", "shareText":
            handleSystemMethod(method: method, params: params, callback: callback)
        default:
            callback.onError(params: [
                "code": -1,
                "message": "未知方法: \(method)"
            ])
        }
    }
    
    private func handleUserMethod(method: String, params: String?, callback: TBridgeCallback) {
        let handler = UserBridgeHandler(viewController: self)
        handler.handle(method: method, params: params, callback: callback)
    }
    
    private func handleSystemMethod(method: String, params: String?, callback: TBridgeCallback) {
        let handler = SystemBridgeHandler(viewController: self)
        handler.handle(method: method, params: params, callback: callback)
    }
}
```

### 第 4 步：实现业务模块

**`UserBridgeHandler.swift`:**

```swift
class UserBridgeHandler {
    private weak var viewController: UIViewController?
    
    init(viewController: UIViewController) {
        self.viewController = viewController
    }
    
    func handle(method: String, params: String?, callback: TBridgeCallback) {
        switch method {
        case "getUserInfo":
            getUserInfo(params: params, callback: callback)
        case "updateUserInfo":
            updateUserInfo(params: params, callback: callback)
        case "logout":
            logout(callback: callback)
        default:
            callback.onError(params: ["code": -1, "message": "未知方法"])
        }
    }
    
    private func getUserInfo(params: String?, callback: TBridgeCallback) {
        // 解析参数
        guard let params = params,
              let data = params.data(using: .utf8),
              let json = try? JSONSerialization.jsonObject(with: data) as? [String: Any],
              let userId = json["userId"] as? String else {
            callback.onError(params: ["code": -1, "message": "参数错误"])
            return
        }
        
        // 获取用户信息（实际应从数据库或网络获取）
        let userInfo: [String: Any] = [
            "userId": userId,
            "userName": "张三",
            "email": "zhangsan@example.com",
            "avatar": "https://example.com/avatar.jpg"
        ]
        
        callback.onSuccess(params: [
            "code": 0,
            "message": "成功",
            "data": userInfo
        ])
    }
    
    private func updateUserInfo(params: String?, callback: TBridgeCallback) {
        guard let params = params,
              let data = params.data(using: .utf8),
              let json = try? JSONSerialization.jsonObject(with: data) as? [String: Any] else {
            callback.onError(params: ["code": -1, "message": "参数错误"])
            return
        }
        
        let userName = json["userName"] as? String ?? ""
        let email = json["email"] as? String ?? ""
        
        // 更新用户信息
        // saveUserInfo(userName: userName, email: email)
        
        callback.onSuccess(params: [
            "code": 0,
            "message": "更新成功"
        ])
    }
    
    private func logout(callback: TBridgeCallback) {
        // 清理用户数据
        // clearUserSession()
        
        callback.onSuccess(params: [
            "code": 0,
            "message": "退出成功"
        ])
    }
}
```

**`SystemBridgeHandler.swift`:**

```swift
class SystemBridgeHandler {
    private weak var viewController: UIViewController?
    
    init(viewController: UIViewController) {
        self.viewController = viewController
    }
    
    func handle(method: String, params: String?, callback: TBridgeCallback) {
        switch method {
        case "showAlert":
            showAlert(params: params, callback: callback)
        case "vibrate":
            vibrate(callback: callback)
        case "openUrl":
            openUrl(params: params, callback: callback)
        case "shareText":
            shareText(params: params, callback: callback)
        default:
            callback.onError(params: ["code": -1, "message": "未知方法"])
        }
    }
    
    private func showAlert(params: String?, callback: TBridgeCallback) {
        guard let params = params,
              let data = params.data(using: .utf8),
              let json = try? JSONSerialization.jsonObject(with: data) as? [String: Any],
              let message = json["message"] as? String else {
            callback.onError(params: ["code": -1, "message": "参数错误"])
            return
        }
        
        DispatchQueue.main.async { [weak self] in
            let alert = UIAlertController(title: "提示", message: message, preferredStyle: .alert)
            alert.addAction(UIAlertAction(title: "确定", style: .default) { _ in
                callback.onSuccess(params: ["code": 0, "message": "成功"])
            })
            self?.viewController?.present(alert, animated: true)
        }
    }
    
    private func vibrate(callback: TBridgeCallback) {
        import AudioToolbox
        AudioServicesPlaySystemSound(kSystemSoundID_Vibrate)
        callback.onSuccess(params: ["code": 0, "message": "成功"])
    }
    
    private func openUrl(params: String?, callback: TBridgeCallback) {
        guard let params = params,
              let data = params.data(using: .utf8),
              let json = try? JSONSerialization.jsonObject(with: data) as? [String: Any],
              let urlString = json["url"] as? String,
              let url = URL(string: urlString) else {
            callback.onError(params: ["code": -1, "message": "参数错误"])
            return
        }
        
        DispatchQueue.main.async {
            UIApplication.shared.open(url) { success in
                callback.onSuccess(params: ["code": 0, "message": "成功"])
            }
        }
    }
    
    private func shareText(params: String?, callback: TBridgeCallback) {
        guard let params = params,
              let data = params.data(using: .utf8),
              let json = try? JSONSerialization.jsonObject(with: data) as? [String: Any],
              let text = json["text"] as? String else {
            callback.onError(params: ["code": -1, "message": "参数错误"])
            return
        }
        
        DispatchQueue.main.async { [weak self] in
            let activityVC = UIActivityViewController(activityItems: [text], applicationActivities: nil)
            self?.viewController?.present(activityVC, animated: true) {
                callback.onSuccess(params: ["code": 0, "message": "成功"])
            }
        }
    }
}
```

## 测试验证

### 1. 创建测试页面

创建一个简单的 HTML 页面用于测试：

**`index.html`:**

```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>TBridge Test</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      padding: 20px;
      max-width: 600px;
      margin: 0 auto;
    }
    button {
      display: block;
      width: 100%;
      padding: 15px;
      margin: 10px 0;
      font-size: 16px;
      background: #007AFF;
      color: white;
      border: none;
      border-radius: 8px;
      cursor: pointer;
    }
    button:active {
      background: #0051D5;
    }
    .log {
      background: #f5f5f5;
      padding: 10px;
      margin: 10px 0;
      border-radius: 4px;
      max-height: 300px;
      overflow-y: auto;
      font-family: monospace;
      font-size: 12px;
    }
  </style>
</head>
<body>
  <h1>TBridge 测试</h1>
  
  <button onclick="testGetUserInfo()">获取用户信息</button>
  <button onclick="testShowToast()">显示提示</button>
  <button onclick="testVibrate()">震动</button>
  <button onclick="testOpenUrl()">打开链接</button>
  <button onclick="testShareText()">分享文本</button>
  
  <h2>日志输出</h2>
  <div class="log" id="log"></div>

  <script type="module">
    import { TBridge } from './tbridge.js'  // 根据实际路径调整
    
    const bridge = new TBridge((response) => {
      if (response.code === 0) {
        return response.data
      } else {
        return new Error(response.message)
      }
    })
    
    // 设置原生调用处理器
    bridge.setNativeHandler((method, data) => {
      log(`[原生调用] ${method}:`, data)
    })
    
    // 日志函数
    function log(...args) {
      const logEl = document.getElementById('log')
      const message = args.map(arg => 
        typeof arg === 'object' ? JSON.stringify(arg, null, 2) : String(arg)
      ).join(' ')
      logEl.innerHTML += `<div>${new Date().toLocaleTimeString()}: ${message}</div>`
      logEl.scrollTop = logEl.scrollHeight
      console.log(...args)
    }
    
    // 测试函数
    window.testGetUserInfo = async () => {
      try {
        log('[测试] 获取用户信息...')
        const result = await bridge.callNative('getUserInfo', { userId: '123' })
        log('[成功]', result)
      } catch (error) {
        log('[失败]', error.message)
      }
    }
    
    window.testShowToast = async () => {
      try {
        log('[测试] 显示提示...')
        await bridge.callNative('showToast', { message: 'Hello from JS!' })
        log('[成功] 已显示提示')
      } catch (error) {
        log('[失败]', error.message)
      }
    }
    
    window.testVibrate = async () => {
      try {
        log('[测试] 震动...')
        await bridge.callNative('vibrate')
        log('[成功] 已震动')
      } catch (error) {
        log('[失败]', error.message)
      }
    }
    
    window.testOpenUrl = async () => {
      try {
        log('[测试] 打开链接...')
        await bridge.callNative('openUrl', { url: 'https://www.google.com' })
        log('[成功] 已打开链接')
      } catch (error) {
        log('[失败]', error.message)
      }
    }
    
    window.testShareText = async () => {
      try {
        log('[测试] 分享文本...')
        await bridge.callNative('shareText', { text: '这是分享的内容' })
        log('[成功] 已打开分享')
      } catch (error) {
        log('[失败]', error.message)
      }
    }
    
    log('TBridge 已初始化')
    log('当前平台:', bridge.getPlatform())
  </script>
</body>
</html>
```

### 2. 验证检查清单

- [ ] 前端能成功调用原生方法
- [ ] 原生能正确返回数据给前端
- [ ] 错误处理正常工作
- [ ] 超时机制正常工作
- [ ] 原生能成功调用前端方法
- [ ] 内存无泄漏（多次打开关闭页面）
- [ ] 在 iOS 和 Android 上都正常工作

## 常见问题

### 1. Android WebView 无法加载本地文件

**解决方案:**

```kotlin
webView.settings.apply {
    allowFileAccess = true
    allowContentAccess = true
    if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.JELLY_BEAN) {
        allowFileAccessFromFileURLs = true
        allowUniversalAccessFromFileURLs = true
    }
}
```

### 2. iOS WKWebView 无法加载本地文件

**解决方案:**

```swift
if let url = Bundle.main.url(forResource: "index", withExtension: "html") {
    // 使用 loadFileURL 并指定允许读取的目录
    webView.loadFileURL(url, allowingReadAccessTo: url.deletingLastPathComponent())
}
```

### 3. JavaScript 调用原生方法没有响应

**检查项:**
1. Android: 是否调用了 `webView.addJavascriptInterface(bridge, bridge.getBridgeName())`
2. iOS: 是否正确实现了 `OnTBridgeMessage` 协议
3. WebView 的 JavaScript 是否启用
4. 检查浏览器控制台是否有错误信息

### 4. 原生调用 JavaScript 方法没有响应

**检查项:**
1. 是否调用了 `bridge.setNativeHandler()`
2. 检查方法名是否正确
3. 检查浏览器控制台是否有错误信息

## 最佳实践

### 1. 统一响应格式

定义统一的响应格式，便于处理：

```typescript
interface Response<T = any> {
  code: number      // 0 表示成功，其他表示失败
  message: string   // 提示信息
  data?: T          // 返回数据
}
```

### 2. 错误处理

始终使用 try-catch 处理错误：

```typescript
try {
  const result = await bridge.callNative('method', params)
  // 处理成功
} catch (error) {
  // 处理失败
  console.error('调用失败:', error)
}
```

### 3. 超时控制

为耗时操作设置合理的超时时间：

```typescript
// 默认 5 秒
await bridge.callNative('quickMethod', params)

// 自定义超时（如文件上传）
await bridge.callNative('uploadFile', params, 30000)  // 30 秒
```

### 4. 内存管理

- 及时销毁 Bridge 实例
- 使用弱引用避免循环引用
- 避免在全局作用域持有大对象

### 5. 安全性

- 验证所有来自 JS 的参数
- 不要在 Bridge 中暴露敏感信息
- 对文件操作进行权限检查

### 6. 调试技巧

使用浏览器开发者工具调试：

**Android:**
1. 在 Chrome 中打开 `chrome://inspect`
2. 连接设备后即可看到 WebView
3. 点击 `inspect` 开始调试

**iOS:**
1. 在 Mac 的 Safari 中打开 `开发` 菜单
2. 选择设备和对应的 WebView
3. 开始调试

---

恭喜！你已经完成了 TBridge 的集成。如有问题，请查阅 [API 文档](../README.md) 或提交 [Issue](https://github.com/KaJInL/tbridge/issues)。

