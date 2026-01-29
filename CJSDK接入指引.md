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

## 2、引入工程
在主工程的Podfile文件中，先指定podspec文件源：  
```
source 'https://github.com/hnchjkj/specs.git'  
source 'https://cdn.cocoapods.org/'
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

## 如何使用
每个pod