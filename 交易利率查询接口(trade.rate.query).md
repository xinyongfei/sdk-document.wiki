<br/>[<<返回文档首页](https://github.com/xinyongfei/sdk-document/wiki/home)<br/>

###功能描述
method: trade.rate.query  
商户请求首付游查询每个月服务费的分期利率。  
#####注：
#####月服务费 = (订单总价 - 首付) x 分期服务费利率 x 服务费折扣
#####首付 = 订单总价 / 期数

###请求参数说明
无
###响应参数说明

| 参数 | 参数名称 | 类型 | 必填 | 描述 | 范例 |
| -----| ----| ----| ----| ----| ----|
| code | 返回结果码 | String | 是 | 10000-成功生成订单；非10000为错误码 | 10000
| message  | 返回结果码对应的字符串解释	 | String | 是 | 如code参数里的描述 | 请求成功
| installment\_rate\_3  | 3期服务费利率 | Double | 否 | 首付游3期服务费利率 | 0.003
| installment\_rate\_6  | 6期服务费利率 | Double | 否 | 首付游6期服务费利率 | 0.003
| installment\_rate\_12 | 12期服务费利率 | Double | 否 | 首付游12期服务费利率 | 0.003
| installment_discount | 服务费折扣 | Double | 否 | 首付游服务费折扣 | 0.5

###响应参数示例

```
{
    installment_rate_3: 0,
    installment_rate_6: 0.005,
    installment_rate_12: 0.006,
    installment_discount: 0.5,
    code: "10000",
    message: "请求成功"
}
```




