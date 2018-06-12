<br/>[<<返回文档首页](https://github.com/xinyongfei/sdk-document/wiki/home)<br/>

### 功能描述
method: rest.bind.card<br/>
商户请求首付游进行订单绑卡。<br/>
app接入请尽量将webview上面native bar的底背景置成白色

### 注：本接口为credit.apply和rest.create在返回绑卡时候进行调用。

### 请求参数说明
参数|参数名称|类型|必填|描述|范例 
----|------|----|----|----|----
trade_number|首付游订单号|String|否|用户在商家的订单侧重旅游业务，称之为业务订单|201803091545072690
name|用户名称|String|是|绑定的用户名称|张三
bank_card|用户卡号|String|是|绑定的卡号|6228480211231755811
id_card_number|身份证号码|String|是|绑定的身份证号码|610481199207013453
mobile|用户手机号码|String|是|绑定的手机号码|18629488128

### 响应参数示例
```json
{
    "code":"10000",
    "message":"请求成功",
}
```