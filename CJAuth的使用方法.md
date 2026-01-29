## 前提
### 使用前，先阅读并参考[CJSDK接入指引](CJSDK接入指引)引入

## 一、Xcode 配置
1.Info.plist加入以下配置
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
## 二、CJAuth 初始化