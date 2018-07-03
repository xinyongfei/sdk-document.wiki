### 功能描述
method: credit.batch-lock<br/>
商户请求信用飞锁定用户的额度(批量申请)

### 请求参数说明
参数|参数名称|类型|必填|描述|范例
----|----|----|----|----|----
apply_id|商户申请id|String|必填|本次额度申请的id|10010101
id_card_number|身份证号|String|必填|身份证号|410568198503035496
name|姓名|String|必填|姓名|张三
mobile|手机号|String|必填|手机号|18521643212
source_type|端类型|String|必填|端类型|wap
extra_param|额外参数|String|选填|额外参数|111
type|类型|String|必填|1锁定额度2解锁额度|1
ip|用户ip|String|必填|客户端IP|'127.0.0.1'

### 请求参数示例
```json
[
	{
	    "apply_id":"11111111111",
	    "id_card_number":"410568198503035496",
	    "name":"张三",
	    "mobile":"18521643212",
	    "source_type":"wap",
	    "return_url":"https://url/retrun_url",
	    "notify_url":"https://url/notify_url",
	    "extra_param":"111",
	    "type":"1"
	},
	{
	    "apply_id":"11111111111",
	    "id_card_number":"410568198503035496",
	    "name":"李四",
	    "mobile":"18521643212",
	    "source_type":"wap",
	    "return_url":"https://url/retrun_url",
	    "notify_url":"https://url/notify_url",
	    "extra_param":"111",
	    "type":"1"
	}
]
```

### 响应参数说明
参数|参数名称|类型|必填|描述|范例
----|----|----|----|----|----
code|返回的结果码|String|是|10000- 成功生成订单；非10000为错误码|10000
message|返回结果码对应的字符串解释|String|是|如code参数里的描述|请求成功
data|数组返回|Array|是||
如果成功生成交易单则应答里包含下述结果
apply_number|信用飞流水号|String|是|信用飞流水号|2017040715205678902
apply_id|商户申请流水号|String|是|商户申请流水号|11111111111111
id_card_number|身份证号|String|必填|身份证号|410568198503035496
name|姓名|String|必填|姓名|张三
mobile|手机号|String|必填|手机号|18521643212
status|状态|String|是|'SUCCESS':成功，'FAILED':失败，'NONE':未处理|SUCCESS
credit_line_amount|消费额度|String|是|消费额度（单位为分）|500000
cash_line_amount|现金额度|String|是|现金额度（单位为分）|200000
lock_amount|锁定额度|String|是|现金额度（单位为分）|200000
extra_param|额外参数|String|是|额外参数，同步通知和异步通知原样返回|测试数据

### 响应参数示例
```json
{
    "code":"10000",
    "message":"请求成功",
    "data" : [
	{
	    "apply_number":"11111111111111",
	    "name":"张三",
	    "id_card_number":"身份证",
	    "mobile":"手机号",
	    "status":"SUCCESS",
	    "credit_line_amount":"500000",
	    "cash_line_amount":"200000",
	    "lock_amount":"20000",
	    "extra_param":"111"
	},
	{
	    "apply_number":"11111111111111",
	    "name":"李四",
	    "id_card_number":"身份证",
	    "mobile":"手机号",
	    "status":"SUCCESS",
	    "credit_line_amount":"500000",
	    "cash_line_amount":"200000",
	    "lock_amount":"20000",
	    "extra_param":"111"
	}
    ]
    
}
```

### 需要绑卡参数响应说明
参数|参数名称|类型|必填|描述|范例
----|----|----|----|----|----
code|返回的结果码|String|是|20036- 成功生成订单；非10000为错误码|10000
message|返回结果码对应的字符串解释|String|是|如code参数里的描述|三一致校验不通过！

### 需要绑卡参数响应实例
```json
{
    "code":"20036",
    "message":"参数校验错误",
}
```