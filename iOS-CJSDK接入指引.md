## 1、写在开头
本文档是针对iOS端游戏SDK（CJSDK）的说明。  

CJSDK是以二进制pod形式分发的动态库，内部包含四个子库： 
``` 
CJCore.xcframework       //核心库，其他三个子库都必须依赖它，工程中必须引入。支持真机和模拟器  
CJAuth.xcframework       //登录相关的库。仅支持真机  
CJPayment.xcframework    //支付相关的库。支持真机和模拟器  
CJService.xcframework    //客服相关的库。支持真机和模拟器  
```
上面四个子库，CJAuth.xcframework、CJPayment.xcframework、CJService.xcframework彼此独立，但都依赖CJCore.xcframework  

## 2、SDK对环境配置要求
1、最低支持的iOS系统版本：iOS13.0  
2、Swift版本5.0  
3、Xcode Version 16.4 (16F6)  

## 3、引入工程
在主工程的Podfile文件中，先指定podspec文件源：  
```
source 'https://github.com/hnchjkj/specs.git'  // CJSDK的podspec文件存放路径，必须指定，否则找不到下载路径
source 'https://cdn.cocoapods.org/'            // 由于指定了非官方的source，这里必须加上官方的source，否则不能正常下载第三方pod库
```

然后pod引入依赖：  
```
pod 'CJSDK', 'latest version'  
```
这会将CJSDK下的四个子pod全部引入到工程项目中。如果只需要部分功能，比如登录和支付，可按如下引入：
```
pod 'CJSDK/CJAuth', 'latest version'  
pod 'CJSDK/CJPayment', 'latest version'  
```
接入方可参照章节[写在开头](#1写在开头)对各子pod的说明，根据需求自行选择需要的pod引入工程

## 4、初始化
每个pod都需要单独初始化。

在- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(nullable NSDictionary<UIApplicationLaunchOptionsKey, id> *)launchOptions 方法内初始化SDK：

下面以swift代码为例示范：
```
func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplicationLaunchOptionsKey: Any]?) -> Bool {
    // 初始化CJCore
    try? CJAppCore.register(appkey: "你的appkey", appSecret: "你的appSecret")  
    // 初始化CJPayment
    // CJPayManager.initialize() 
    // 初始化CJAuth
    // CJAppAuth.setup()    
    return true
}
```

## 5、如何使用
CJCore不直接对接业务层，因此省略

其他三个子pod的使用请分别查看各自的文档说明

[支付pod CJPayment的使用方法](iOS-CJPayment的使用方法)  

[登录pod CJAuth的使用方法](iOS-CJAuth的使用方法)  

[客服pod CJService的使用方法](iOS-CJService的使用方法)

## 6、多语言支持
目前SDK仅支持简体中文和英文。如还需支持其他语言，可联系我方。
同时上层App应用内的info.plist文件中CFBundleLocalizations必须添加相应的语言支持

下面配置是App工程中添加的简体中文和英文的支持
```
<key>CFBundleLocalizations</key>
<array>
    <string>en</string>
    <string>zh_CN</string>
</array>
```

## 7、调试打印输出
CJCore的初始化方法，有一个配置参数，可以关闭/开启SDK日志输出：
```
 public static func register(appkey: String,
                                appSecret: String,
                                environment: CJEnvironment = .production,
                                delegate: CJAppInitializationDelegate? = nil,
                                logLevel: DDLogLevel = .app)
```
这里的logLevel参数如果传.off，可关闭SDK的日志输出。
