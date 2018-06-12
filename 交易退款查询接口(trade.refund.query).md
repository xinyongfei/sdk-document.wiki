<br/>[<<返回文档首页](https://github.com/xinyongfei/sdk-document/wiki/home)<br/>

###功能描述
method: trade.refund.query  
商户查询退款流水 

###请求参数说明
| 参数 | 参数名称 | 类型 | 必填 | 描述 | 范例 |
| -----| ----| ----| ----| ----| ----|
| merchant\_refund\_id  | 退款流水号	| String | 是 | 订单对应的退款流水号 | 2015112518150

###响应参数示例

```
{
　　merchant_refund_id: "2016041817250818"
}
```

###响应参数说明

| 参数 | 参数名称 | 类型 | 必填 | 描述 | 范例 |
| -----| ----| ----| ----| ----| ----|
| code | 返回结果码 | String | 是 | 10000-成功生成订单；非10000为错误码 | 10000
| message  | 返回结果码对应的字符串解释	 | String | 是 | 如code参数里的描述 | 请求成功
| merchant\_order\_id | 商户订单号 | String | 是 | 用户在商家的订单侧重旅游业务，称之为业务订单 | 10010101
| merchant\_refund\_id  | 退款流水号	| String | 是 | 订单对应的退款流水号 | 2015112518150
| refund\_amount  | 本次退款金额 | int | 是 | 商户本次请求的退款金额（单位分） | 12000（120元）
| refund\_total\_amount  | 退款总金额 | int | 是 | 商户订单历史退款总金额（单位分） | 22000（220元）


###响应参数示例

```
{
    code: "10000",
    message: "请求成功",
    merchant_order_id: "201604181725081345",
    merchant_refund_id: "2016041817250818",
    refund_amount: 12000,
    refund_total_amount: 22000
}
```