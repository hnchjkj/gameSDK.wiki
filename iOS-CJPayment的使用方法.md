## 1、前提
阅读本文之前，请先确保已经阅读[CJSDK接入指引](iOS-CJSDK接入指引)并按照其要求执行操作。

## 2、初始化
在- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(nullable NSDictionary<UIApplicationLaunchOptionsKey, id> *)launchOptions 方法内完成CJPayment初始化：

下面以swift代码为例示范：
```
func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplicationLaunchOptionsKey: Any]?) -> Bool {
    // 初始化CJCore
    try? CJAppCore.register(appkey: "你的appkey", appSecret: "你的appSecret")  
    // 初始化CJPayment
    CJPayManager.initialize() 
    ...其他初始化
  
    return true
}
```

## 3、使用方法
支付模块内部提供苹果原生支付、第三方支付，上层应用可通过参数来配置使用苹果原生支付还是第三方支付。

支付模块开放一个参数模型CJPayArgument，供上层应用配置参数：
```
let args = CJPayArgument(orderDesc: "游戏商品",                     //订单描述
                         productId: "com.gamesdk.testcj.pro1",     //支付产品ID
                         productName: "测试商品",                   //产品名字
                         quantity: 1,                              //购买数量
                         currency: "CNY",                          //货币符号
                         amount: 0.01,                             //支付金额
                         payWay: .thirdPay,                        //支付方式
                         customParams: "");                        //上层其他参数，字典形式传入

CJPayManager.shared.pay(payargs: args)     // 调用拉起支付流程
```

## 4、上层应用感知支付状态
SDK以代理的形式通知上层应用当前支付状态。

需要在发起支付之前，设置代理回调：
```
CJPayManager.shared.delegate = self
CJPayManager.shared.pay(payargs: args)
```

并在当前类实现代理方法：
```
public protocol CJPayDelegate: AnyObject {
    func paymentStatusUpdate(status: CJPayStatus)
}
```

CJPayStatus枚举值如下：
```
public enum CJPayStatus {
    /// 正在购买中
    case purchasing
    
    /// 购买成功
    case purchased
    
    /// 购买失败
    case failed(String?)
    
    /// 恢复购买
    case restored
    
    /// 待定（等待批准）
    case deferred
}
```