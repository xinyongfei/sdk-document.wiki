## 功能描述
method: trade.refund.status
商户请求首付游某个退款是否合法


## 请求参数说明

参数|参数名称|类型|必填|描述||
---|:--:|:--:|:--:|:--:|---:
merchant_order_id|商户订单号| String |是|商户需要退款的订单号|162018092001
merchant_refund_id|商户退款流水号| String |是|商户需要退款的流水号多次退款不能重复|162018092001
refund_amount|退款金额|String|是|退款金额，单位分| 12000 （120元）
refund_reason|退款理由|String|是|退款理由| 机票退款
refund_type|退款类型|String|是|退款类型| “search” 查询，“checked” 退款

## 响应参数说明

参数|参数名称|类型|描述||
---|:--:|:--:|:--:|---:
code|返回码| int |判断是否成功码|10000 
message|返回内容| String |如果code != 10000 那么这里写出失败的原因|退款金额不正确