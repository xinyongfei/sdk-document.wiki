## 功能描述
method: trade.rate
根据订单金额查分期


## 请求参数说明

参数|参数名称|类型|必填|描述||
---|:--:|:--:|:--:|:--:|---:
orderAmount|订单金额| String |是|需要查询的订单金额|16000
userId| 该笔订单的userid|String|否|| 11638
idCardNumber|身份证好|String|是| 用此身份证号查是否有优惠| 32091410010000100001
name|用户姓名|String|否|用户姓名|“邵海洲”
mobile|用户手机号|String|否|用户手机号|13811119999


## 响应参数说明

参数|参数名称|类型|描述||
---|:--:|:--:|:--:|---:
code|返回码| int |判断是否成功码|10000 
message|返回内容| String |如果code != 10000 那么这里写出失败的原因|退款金额不正确
[]data
-- psnTotal | 该用户总共额度 | string |  600000 该用户总共额度
-- checkUserCouponType | 可用优惠券类型 | string |  'none 无优惠券，order:立减；fee:免息；price:折扣
[]result | 返回的分期内容| array ||



- 返回示例

``` 
"code":"",
"message":"",
“data”: {
       "psnTotal": 600000,  // 该用户总共额度
       "checkUserCouponType": 'none', // 无优惠券，order:立减；fee:免息；price:折扣
    },
"result": {
    
    "periodsFeeInfos": [
        {
            "periods": 3, //期数
            "each_period_fee": 0.009, //每期费率
            "max_fund_request": 1200000, //最大请款金额（分）
            "each_period_fee_discount": 1, //费率折扣率
            "each_period_fee_amt": 20, //每期服务费
            "each_period_capital": 100.34 //每期本金
            "discount_id": 1362910,  // 本期可用优惠券
	    "discount_type": "order",  // 本期可用优惠券类型
	    "discount_amount": 3000,   // 本期可用优惠券金额
            "psnAvailableAmtNow": 3000   // 使用优惠券后的所需用的总额度
            “psnAvailableAmtPreTotal” :3100 // 不实用优惠券的所需用的总额度
            "discount_memo": [] // 本次可用的优惠券的说明
        },
        {
            "periods": 6,
            "each_period_fee": 0.008,
            "max_fund_request": 2400000, // 最大可分期金额
            "each_period_fee_discount": 1,
            "each_period_fee_amt": 20, //每期服务费
            "each_period_capital": 100.34 //每期本金
             "discount_id": 1362910,  // 本期可用优惠券
	    "discount_type": "order",  // 本期可用优惠券类型
	    "discount_amount": 3000   // 本期可用优惠券金额
            "psnAvailableAmtNow": 3000   // 使用优惠券后的所需用的总额度
            “psnAvailableAmtPreTotal” :3100 // 不实用优惠券的所需用的总额度
            "discount_memo": [] // 本次可用的优惠券的说明
        },
        {
            "periods": 12,
            "each_period_fee": 0,
            "max_fund_request": 2400000, // 最大可分期金额
            "each_period_fee_discount": 0,
            "each_period_fee_amt": 20, //每期服务费
            "each_period_capital": 100.34 //每期本金
            "discount_id": 1362910,  // 本期可用优惠券
	    "discount_type": "order",  // 本期可用优惠券类型
	    "discount_amount": 3000   // 本期可用优惠券金额
            "psnAvailableAmtNow": 3000   // 使用优惠券后的所需用的总额度
            “psnAvailableAmtPreTotal” :3100 // 不实用优惠券的所需用的总额度
            "discount_memo": [] // 本次可用的优惠券的说明
        },
        {
            "periods": 1,
            "each_period_fee": 0,
            "max_fund_request": 0,  // 最大可分期金额
            "each_period_fee_discount": 1,  
            "each_period_fee_amt": 20, //每期服务费
            "each_period_capital": 100.34 //每期本金
             "discount_id": 1362910,  // 本期可用优惠券
	    "discount_type": "order",  // 本期可用优惠券类型
	    "discount_amount": 3000   // 本期可用优惠券金额
            "psnAvailableAmtNow": 3000   // 使用优惠券后的所需用的总额度
            “psnAvailableAmtPreTotal” :3100 // 不实用优惠券的所需用的总额度
            "discount_memo": [] // 本次可用的优惠券的说明
        }
    ]
}
``` 