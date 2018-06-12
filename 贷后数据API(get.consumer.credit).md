<br/>[<<返回文档首页](https://github.com/xinyongfei/sdk-document/wiki/home)<br/>

### 功能描述
* method: get.consumer.credit
* 指定商户通过信用飞渠道支付后，用户贷款数据明细。

### 请求参数说明
参数|参数名称|类型|必填|描述|范例 
----|------|----|----|----|----
merchant_ids|商户号|String|否|商户在首付侧开通的分配的商户号|'10302100008, 10302100011, 10302100019'
start_time|记录开始时间|String|否|用户贷款记录生成开始时间|2018-12-01 00:00:00, 默认此刻向前一月
end_time|记录开始时间|String|否|用户贷款记录生成结束时间|2019-01-01 00:00:00, 默认此刻

### 请求参数示例
```json
{
    "merchant_ids":"10302100008, 10302100011, 10302100019",
    "start_time":"2018-12-01 00:00:00",
    "end_time":"2019-01-01 00:00:00"
}
```

### 相应参数说明
参数|参数名称|类型|描述 
----|------|----|----
id |表自增id|String|
bill_number|账单号|String|
name|用户名称|String|
mobile|手机号码|String|
id_card_number|身份证号|String|
external_bill_number|京东分期单号|String|
period_number|第几期|String|
payment_deadline|还款期限|String|
paid_time|还款时间|String|
payment_type|支付渠道|String|
payment_number|支付单号|String|
amount|付款金额|String|
overdue_fee|逾期天数|String|
should_pay_amount|应付金额|String|
order_number|订单号|String|
created_time|创建时间|String|
last_modified_time|最后更新时间|String|
loan_number|请款号|String|
days_overdue|逾期天数|String|
refund_amount|退款金额|String|
refund_overdue_fee|退逾期费|String|
bill_type|账单类型|String|free、installment
pay_status|支付状态|String|paid、sub_paid、unpaid、transferred、unpaid
channel|贷款类型|String|credit、cash

### 响应参数示例
```json
{
    "data":[
        {
            "id":1885625,
            "bill_number":"201805061055290164901",
            "name":"刘诗韵",
            "mobile":"18016448569",
            "id_card_number":"31010719960911132X",
            "external_bill_number":"",
            "period_number":1,
            "payment_deadline":"2018-06-06 23:59:59",
            "paid_time":null,
            "payment_type":"",
            "payment_number":"",
            "amount":93184,
            "overdue_fee":0,
            "should_pay_amount":93184,
            "order_number":"20180506104308518",
            "created_time":"2018-05-06 10:55:29",
            "last_modified_time":"2018-05-06 10:55:29",
            "loan_number":"201805061055044840",
            "days_overdue":0,
            "refund_amount":0,
            "refund_overdue_fee":0,
            "bill_type":"installment",
            "channel":"credit"
        },
        {
            "id":1885626,
            "bill_number":"201805061055290164902",
            "name":"刘诗韵",
            "mobile":"18016448569",
            "id_card_number":"31010719960911132X",
            "external_bill_number":"",
            "period_number":2,
            "payment_deadline":"2018-07-06 23:59:59",
            "paid_time":null,
            "payment_type":"",
            "payment_number":"",
            "amount":93184,
            "overdue_fee":0,
            "should_pay_amount":93184,
            "order_number":"20180506104308518",
            "created_time":"2018-05-06 10:55:29",
            "last_modified_time":"2018-05-06 10:55:29",
            "loan_number":"201805061055044840",
            "days_overdue":0,
            "refund_amount":0,
            "refund_overdue_fee":0,
            "bill_type":"installment",
            "channel":"cash"
        }
    ],
    "code":"10000",
    "message":"请求成功"
}
```