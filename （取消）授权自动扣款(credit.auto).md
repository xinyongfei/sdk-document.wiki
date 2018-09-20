<br/>[<<返回文档首页](https://github.com/xinyongfei/sdk-document/wiki/home)<br/>

### 功能描述
method: credit.auto<br/>
支付系统请求授权开通自动还款/取消自动还款授权

### 请求参数说明
参数|参数名称|类型|必填|描述|范例
----|----|----|----|----|----
pay_merchant_no|易宝商户号|String|必填|易宝商户号|xxxxxx
merchant_userid|商户用户唯一编号|String|必填|商户用户唯一编号|xxxxxx
mobile|手机号|String|必填|手机号|13341159999
id_card_number|身份证号|String|必填|身份证号|110510199911221619
bank_number|绑卡Id|String|必填|绑卡Id|6226090219298748
type|类型|String|必填|1授权自动还款2取消授权额度|1
ip|类型|String|必填|用户请求的ip|127.0.0.1

### 请求参数示例
```json
{
        "pay_merchant_no":"1234567899999999999",
        "merchant_userid":"1234569999999999999",
        "mobile":"13341159999",
	"id_card_number":"110510199911221619",
        "bank_number":"bank_number",
        "type":"1",
        "ip":"127.0.0.1"
}
```

### 响应参数说明
参数|参数名称|类型|必填|描述|范例
----|----|----|----|----|----
code|返回的结果码|String|是|10000- 成功生成订单；非10000为错误码|10000
message|返回结果码对应的字符串解释|String|是|如code参数里的描述|请求成功


### 响应成功参数示例
```json
{
    "code":"10000",
    "message":"请求成功",
}
```

### 响应失败参数响应说明
参数|参数名称|类型|必填|描述|范例
----|----|----|----|----|----
code|返回的结果码|String|是|20036- 参数错误；非10000为错误码|10000
message|返回结果码对应的字符串解释|String|是|如code参数里的描述|参数错误！

### 响应失败参数示例
```json
{
    "code":"20036",
    "message":"参数校验错误",
}
```