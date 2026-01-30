# Android 登录SDK 接入文档

## 1、本文档将向您说明 Android 端 CJAuthSDK 的接入方式及使用说明
## 2、SDK 初始化（必须）
   需要在CJCore初始化成功之后调用  CJAuthSdk.init(mSdkLoginStateListener)
   需要在载体的Activity中创建一个监听器
    private val mSdkLoginStateListener = object : SdkLoginStateListener {
        override fun onLoginSuccess(loginResult: LoginResp) {
            ToastUtils.showShort(getString(com.hacj.sdk.login.R.string.login_success))
        }

        override fun onLoginFailed(code: Int, msg: String?) {
            ToastUtils.showShort("${getString(com.hacj.sdk.login.R.string.login_failed)}：${code} : ${msg}")
        }

        override fun onLoginOutSuccess() {
            ToastUtils.showShort("退出登录")
        }

        override fun onLoginOutOnFailed(code: Int, msg: String?) {
            ToastUtils.showShort("${getString(com.hacj.sdk.login.R.string.login_failed)}：${code} : ${msg}")
        }

        override fun onDeactivateAccountSuccess() {

        }

        override fun oneDactivateAccountFailed(code: Int, msg: String?) {
            super.oneDactivateAccountFailed(code, msg)
        }
    }