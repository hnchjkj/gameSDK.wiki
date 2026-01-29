## 前提
### 使用前，先阅读并参考[CJSDK接入指引](CJSDK接入指引)引入

## Xcode 配置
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
```