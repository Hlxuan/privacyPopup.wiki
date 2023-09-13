## 1. 2023年9月15日之前发布的小程序需要适配隐私授权弹窗吗？
需要的。


## 2. 那我调整下基础库版本不就可以了？
用户的基础库版本开发者无法控制，基础库版本是随着微信客户端更新的，现在大部分都是较高版本了，可参考基础库版本分布：[https://developers.weixin.qq.com/miniprogram/dev/framework/client-lib/version.html](https://developers.weixin.qq.com/miniprogram/dev/framework/client-lib/version.html)


## 3. 低版本的用户怎么办？
低于 **2.32.3** 版本的基础库不会拦截隐私接口调用，无需用户同意即可使用隐私相关组件/接口。

**2.32.3** 及以上基础库版本需要用户同意后才可以使用隐私相关组件/接口。


## 4. 哪些接口/组件需要适配呢？
可参考文档：[https://developers.weixin.qq.com/miniprogram/dev/framework/user-privacy/miniprogram-intro.html](https://developers.weixin.qq.com/miniprogram/dev/framework/user-privacy/miniprogram-intro.html)


## 5. PC端怎么不能用了？
目前PC端隐私功能暂未上线，暂时不会拦截隐私接口调用，后续上线了就需要的，可以先做兼容处理。


## 6. 如何做低版本兼容？
可参考文档：[https://developers.weixin.qq.com/miniprogram/dev/framework/compatibility.html](https://developers.weixin.qq.com/miniprogram/dev/framework/compatibility.html)

```js
// 判断当前是否支持隐私功能
if(wx.getPrivacySetting){

}
```


## 7. 耦合使用不生效？
耦合使用是从基础库 **2.32.3** 版本起支持，低于这个版本的就不用添加`|agreePrivacyAuthorization`，直接调用接口使用即可。


## 8. 企业微信小程序提示not a function？
目前企业微信SDK暂时还不支持，可以先做兼容处理，后续升级后是需要的。
