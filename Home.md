# 欢迎使用HangTool
HangTool 是作者在工作中的一些总结，致力于对接，如支付宝支付、微信支付、直播、短信等种常见的第三方接口。希望能让广大开发人员从第三方的各种文档中解脱出来，提高开发效率，走上人生巅峰。

## 初始化 HangTool 支付宝当面付
在使用当面付之前，毫无疑问你需要初始化配置，你可以在引入jar包之后实例化出AliPayUtils对象，也可以通过配置Bean的方式进行初始化。
### 方式一：YML+配置Bean
#### 1.yml配置内容
```
hangtool:
  alipay:
    app-public-key: xxx #应用公钥
    ali-pay-public-key: xxx #支付宝公钥
    app-private-key: xxx #应用私钥
    sign-type: xxx #加密方式 RSA和RSA2 支付宝官方强烈建议使用RSA2
    app-id: xxx #appId
    gate-way: xxx #支付宝网关
    uid: xxx #商户UID
    charset: xxx #请求使用的编码格式
    notify-url: xxx #支付宝服务器主动通知商户服务器里指定的页面http/https路径。
    return-url: xxx #支付成功后往这里配置的URL跳转
```
#### 2.配置Bean
```
@Configuration
@ConfigurationProperties("hangtool.alipay")
public class AliPayConf extends AliPayConfig {

    @Bean
    public AliPayUtils aliPayUtils() {
        return AliPayUtils.build(this);
    }
}
```
### 方式二：new AliPayUtils()
#### 1.配置AliPayConfig对象
```
AliPayConfig aliPayConfig = new AliPayConfig();
//配置支付宝支付需要的参数
//1.支付宝支付公钥
aliPayConfig.setAliPayPublicKey("xxx");
//appId
aliPayConfig.setAppId("xxx");
//应用私钥
aliPayConfig.setAppPrivateKey("xxx");
//应用公钥
aliPayConfig.setAppPublicKey("xxx");
//请求与响应内容的编码格式，utf-8,gbk,gb2312等
aliPayConfig.setCharset("utf-8");
//支付宝网关，有沙箱环境与正式环境的，这里是配的沙箱环境
aliPayConfig.setGateWay("https://openapi.alipaydev.com/gateway.do");
//支付成功的支付宝回调URL，这里配置自己的接口
aliPayConfig.setNotifyUrl("http://xxx");
//支付成功之后往哪个页面跳转，在用支付宝自己的网页支付时会用到这个
aliPayConfig.setReturnUrl("http://xxx");
//加密方式，支付宝推荐使用RSA2
aliPayConfig.setSignType("RSA2");
//商户ID
aliPayConfig.setUid("xxx");
```
#### 2.实例化AliPayUtils
```
AliPayUtils aliPayUtils = AliPayUtils.build(aliPayConfig);
```
## HangTool 支付宝当面付API
这里仅仅介绍最简单的使用方式，更多参数请直接看源码，1和2是用户主动扫描二维码，然后输入密码在支付。3是用户展示自己支付宝APP上的付款二维码进行支付
```
//1.预下单，如果成功的话，会返回一个字符串，可通过其他工具类将字符串转换成二维码,用户扫描二维码即可完成支付。根据实际情况选择调用1或者2预下单
AliPayPrecreateReqParam alipayPrecreateReqParam
        = new AliPayPrecreateReqParam("商户系统订单号", "总价，单位元","订单标题");
AlipayTradePrecreateResponse alipayTradePrecreateResponse = aliPayUtils.prePay(alipayPrecreateReqParam);

//2.预下单，调用此方法，支付宝返回一堆HTML表单，将此表单渲染到页面上会看到有二维码，用户扫码完成之后返回到return_url,根据实际情况选择调用1或者2预下单
AlipayTradePagePayReqParam alipayTradePagePayReqParam = new AlipayTradePagePayReqParam("订单编号", "订单总金额", "订单的一个标题", "订单的描述");
aliPayUtils.prePagePay(alipayTradePagePayReqParam);

//3.用户出示自己的付款二维码发起支，
AliPayPayParam aliPayPayParam = new AliPayPayParam("商户系统订单号", "通过扫描用户支付二维码获得的字符串", "订单的一个标题", "订单金额");
aliPayUtils.pay(aliPayPayParam);


//4.用户扫码之后 查询支付结果 商户系统订单号与支付宝支付流水号任传其一就好，如都传，以支付宝支付流水号为准
AliPayQueryParam aliPayQueryParam = new AliPayQueryParam("商户系统订单号", "支付宝支付流水号");
aliPayUtils.query(aliPayQueryParam);

//5.关闭订单
AliPayCloseParam aliPayCloseParam = new AliPayCloseParam("商户系统订单号", "支付宝支付流水号");
aliPayUtils.close(aliPayCloseParam);

//6.退款，如果涉及到多次退款，则本次退款请求的唯一编号必传，
AliPayRefundParam aliPayRefundParam = new AliPayRefundParam("本次退款请求的唯一编号", "订单编号" ,"支付宝支付流水号" ,"退款金额");
aliPayUtils.refund(aliPayRefundParam);

//7.退款结果查询
AliPayRefundQueryParam aliPayRefundQueryParam = new AliPayRefundQueryParam("商户系统订单号","支付宝支付流水号","退款请求的唯一编号");
aliPayUtils.refundQuery(aliPayRefundQueryParam);


```

