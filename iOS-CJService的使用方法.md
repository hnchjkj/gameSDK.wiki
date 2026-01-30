# 前提
使用前，先阅读并参考[CJSDK接入指引](https://github.com/hnchjkj/gameSDK/wiki/iOS-CJService%E7%9A%84%E4%BD%BF%E7%94%A8%E6%96%B9%E6%B3%95/iOS-CJSDK%E6%8E%A5%E5%85%A5%E6%8C%87%E5%BC%95)引入
## 一、Xcode配置
info.plist中加入相册权限
```
<key>NSPhotoLibraryUsageDescription</key>
<string>App需要访问相册用于反馈内容</string>
```
## 二、如何使用
1.调用该方式时，弹出方式为Present
```
CJAppService.showCustomerServicePage()
```