## 功能描述
method: user.bills
商户请求首付游某个用户的订单和账单。


## 请求参数说明

参数|参数名称|类型|必填|描述||
---|:--:|:--:|:--:|:--:|---:
mobile|用户手机号| String |是|根据手机号查询当前用户的所有的订单和账单|13788889999
order_number|用户订单号|String|否|如果传，表示查当前用户的某个订单及某个订单的所有账单| 20180801193303488

## 响应参数说明

参数|参数名称|类型|描述||
---|:--:|:--:|:--:|---:
order_number|用户订单号| String |首付游订单号号|20180801193303488
periods|总期数| String |当前订单选择的期数|1
amount|总金额| String |当前订单的总金额数（分）|16000
product_name|订单产品名称| String |当前购物的产品名称|上海飞美国一日游
product_type|产品类型| String |当前购物的产品类型|flight 机票 free_tour 机旅
created_time|创建时间| String |订单的创建时间|2018-09-09 15:23:23
departure_date|出发日期| String ||2018-09-19
departure|出发地| String ||上海
arrival|目的地| String ||美国
billsList|账单| array | 当前订单下的所有账单，数组 | []
[]bill_number | 账单号 | string ||
[]period_number | 当前期数 | string | | 1
[]payment_deadline | 应还款日期 | string | | 2018-10-19
[]paid_time | 还款日期 | string | | 2018-10-17
[]payment_type | 还款方式 | string | | 白条
[]amount | 应还款金额 | string | | 18 （分）
[]overdue_fee | 逾期罚金 | string | | 18 （分）
[]should_pay_amount | 应该还款 | string | | 18 （分）
[]pay_status | 还款状态 | string | paid 已还 unpaid 未还 |
[]show_days | 应还天数 | string | 距离还款的天数 |
[]days_overdue | 逾期天数 | string | 已过还款日期的天数 |