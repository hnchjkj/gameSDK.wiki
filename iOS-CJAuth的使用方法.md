# 前提
使用前，先阅读并参考[CJSDK接入指引](iOS-CJSDK接入指引)引入

## 一、Xcode 配置
1.Info.plist加入以下配置
其中：
1.twitterkit-`vHF0YRLYA6fIDi1ErshHLWFXM`为推特申请的appid
2.fb`1513446606408426`为Facebook对应的appid
3.app-1-477302354972-ios-ef36486e371b289dc05bd9为GoogleService-Info.plist的客户端ID
4. naver`xJf6CB2Jcng89la4Uycd`为naver平台对应的appid
```
<key>LSApplicationQueriesSchemes</key>
  <array>
    <string>naversearchthirdlogin</string>
    <string>naversearchapp</string>
    <string>twitter</string>
    <string>twitterauth</string>
    <string>fbapi</string>
    <string>fbauth2</string>
    <string>lineauth2</string>
  </array>
	<key>NSAppTransportSecurity</key>
	<dict>
		<key>NSAllowsArbitraryLoads</key>
		<true/>
	</dict>
	<key>NSUserTrackingUsageDescription</key>
	<string>需要访问设备标识符以完成 Facebook 登录</string>
<key>CFBundleURLTypes</key>
	<array>
		<dict>
			<key>CFBundleTypeRole</key>
			<string>Editor</string>
			<key>CFBundleURLName</key>
			<string>com.gamettsdk.twitter</string>
			<key>CFBundleURLSchemes</key>
			<array>
				<string>twitterkit-vHF0YRLYA6fIDi1ErshHLWFXM</string>
			</array>
		</dict>
		<dict>
			<key>CFBundleURLSchemes</key>
			<array>
				<string>fb1513446606408426</string>
			</array>
		</dict>
		<dict>
			<key>CFBundleTypeRole</key>
			<string>Editor</string>
			<key>CFBundleURLSchemes</key>
			<array>
				<string>app-1-477302354972-ios-ef36486e371b289dc05bd9</string>
			</array>
		</dict>
		<dict>
			<key>CFBundleTypeRole</key>
			<string>Editor</string>
			<key>CFBundleURLSchemes</key>
			<array>
				<string>line3rdp.$(PRODUCT_BUNDLE_IDENTIFIER)</string>
			</array>
		</dict>
		<dict>
			<key>CFBundleTypeRole</key>
			<string>Editor</string>
			<key>CFBundleURLSchemes</key>
			<array>
				<string>naverxJf6CB2Jcng89la4Uycd</string>
			</array>
		</dict>
	</array>
```
2.下载 GoogleService-Info.plist 拖到项目中
3.如果项目本身没有添加Universal link,则在Xcode-> Signing & Capabilities 中新增Associated Domains,并添加
```
applinks:cjtest.cc
```
## 二、如何使用
```
 1、初始化CJAuth
 func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?) -> Bool {
        // Override point for customization after application launch.
        try? CJAppCore.register(appkey: "APP-0f2c7e4c-509b7642", appSecret: "5ee12d2645d34f2630cc0abe363302c6", environment: .sandbox)
        /// 如果设置成true的话setUp则必须放在didFinishLaunchingWithOptions 方法里面
        CJAppAuth.setup(showLoginAfterInitialization: false)
        ///设置代理-也可以在自己的单例或者类中去遵循该协议
        CJAppAuth.shared.delegate = self
        return true
    }
2、需要配置以下方法
    func application(_ app: UIApplication, open url: URL, options: [UIApplication.OpenURLOptionsKey: Any] = [:]) -> Bool {
        print("options:\(options)")
        _ = CJAppAuth.shared.application(app, open: url, options: options)
        return true
    }

    func application(_ application: UIApplication, continue userActivity: NSUserActivity, restorationHandler: @escaping ([any UIUserActivityRestoring]?) -> Void) -> Bool {
        _ = CJAppAuth.shared.application(application, continue: userActivity, restorationHandler: restorationHandler)
        return true
    }
3、协议回调监听如示例所示：
extension AppDelegate: CJAuthResultDelegate {
    func accountCancellationSuccess() {
        CJLogger.logVerbose("注销成功")
    }

    func loginFailure(reason: String) {
        CJLogger.logVerbose("登录失败:\(reason)")
    }

    func loginSuccess(result: CJAuth.CJAuthResult) {
        CJLogger.logVerbose("登录成功:头像- \(result.avatar) \n昵称- \(result.nickname) \n用户ID:\(result.userId) \n令牌:\(result.token)")
    }

    func logoutSuccess() {
        CJLogger.logVerbose("登出成功")
    }

    func logoutFailure() {
        CJLogger.logVerbose("登出失败")
    }
}
```
## 三、展示登录页面（方式为**Present**）
1、如果在setup方法没有设置showLoginAfterInitialization = true,则需要主动去调用showLoginController()来弹出登录页面
```
CJAppAuth.shared.showLoginController()
```
2、如果不依赖登录页也可以自定义页面去实现页面并调用对应的登录方法

```
/**
 * 游客登录
 */
CJAppAuth.shared.onGuestSignIn()

/**
 * Apple登录
 */
CJAppAuth.shared.onAppleSignIn()

/**
 * Facebook 登录
 */
CJAppAuth.shared.onFacebookSignIn()

/**
 * Twitter 登录
 */
CJAppAuth.shared.onTwitterSignIn()

/**
 * Line 登录
 */
CJAppAuth.shared.onLineSignIn()

/**
 * Naver 登录（暂未实现）
 */
CJAppAuth.shared.onNaverSignIn()

 /**
  * 发送邮箱验证码
  * emailAddress: 邮箱地址
  * completed: 发送验证码回调，true:表示发送成功，可以做其他的处理
  */
CJAppAuth.shared.sendEmailVerifyCode(emailAddress: String, completed: @escaping (Bool) -> Void)

/**
 * 邮箱登录
 */
CJAppAuth.shared.onEmailSignIn(emailAddress: String, code: String)
```

3、退出登录
```
/**
 * 退出登录
 * showLoginControllerWhenExit: 是否需要在退出登录成功后回到登录页，默认为true
 */
CJAppAuth.shared.onLogout(showLoginControllerWhenExit: Bool = true)
```

4、注销账号
```
/**
 * 注销账号
 * showLoginControllerWhenAccountCancellation 是否在注销登录之后弹出登录
 */
CJAppAuth.shared.onAccountCancellation(showLoginControllerWhenAccountCancellation: Bool = true)
```