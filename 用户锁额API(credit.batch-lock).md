<br/>[<<返回文档首页](https://github.com/xinyongfei/sdk-document/wiki/home)<br/>

### 功能描述
method: credit.batch.lock<br/>
商户请求信用飞批量锁定/解锁用户的额度

### 请求参数说明
参数|参数名称|类型|必填|描述|范例
----|----|----|----|----|----
apply_id|商户申请id|String|必填|本次额度申请的id|10010101
mobile|手机号|String|必填|手机号|18521643212
source_type|端类型|String|必填|端类型|wap
type|类型|String|必填|1锁额2解锁|1
ip|用户ip|String|必填|客户端IP|'127.0.0.1'

### 请求参数示例
```json
[
	{
	    "apply_id":"11111111111",
	    "mobile":"18521643212",
	    "source_type":"wap",
            "type":"1",
	    "ip":"58.37.181.131"
	},
	{
	    "apply_id":"11111111111",
	    "mobile":"18521643212",
	    "source_type":"wap",
            "type":"1",
	    "ip":"58.37.181.131"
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
mobile|手机号|String|必填|手机号|18521643212
status|状态|String|是|'SUCCESS':成功，'FAILED':失败，'NONE':未处理|SUCCESS

### 响应成功参数示例
```json
{
    "code":"10000",
    "message":"请求成功",
    "data" : [
		{
		    "mobile":"手机号",
		    "status":"SUCCESS"
		},
		{
		    "mobile":"手机号",
		    "status":"SUCCESS"
		}
    ]
    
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