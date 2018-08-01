<br/>[<<返回文档首页](https://github.com/xinyongfei/sdk-document/wiki/home)<br/>

### 功能描述
```
method: rest.batch.pay 商户请求首付游生成支付信息。
注意：首付游任何业务场景下，金额的单位均为分。
注意：此接口逻辑包括创单和支付两种操作
```

### 请求参数说明

参数|参数名称|类型|必填|描述|范例 
----|------|----|----|----|----
merchant_order_id |商户订单号 |String |是 |用户在商家的订单侧重旅游业务，称之为业务订单 |10010101
product_type |产品类型 |String |是 |产品类型：free_tour：自由行group_tour：跟团游local_tour：当地游flight：机票 flight-dinner：机上订餐 |flight-dinner
product_name |产品名称 |String |是 |产品名称 |上海到东京五天三晚自由行
product_url |产品url |String |否 |产品url |http://xx.com/products/10847841
product_id |产品id |String |否 |产品id号 |10847841
order_amount |订单总价 |Int |是 |订单总价（单位为分）|200000（2000元）
periods |分期数 |Int |是 |订单分期数，目前支持1,3,6,12 输入0等于输入1 |12
time_limit |订单有效时长 |Int |是 |订单有效时长（分钟），超过有效时间首付游将关闭该交易 |30
tourist_adult_number |成年出行人数 |Int |是 |大于12周岁的是成年 |1
tourist_kid_number |儿童出行人数 |Int |是 |2周岁（含）到12周岁（含）间的是儿童 |0
tourist_baby_number |婴儿出行人数 |Int |是 |小于2周岁的是婴儿 |0
flight_number |航班号 |String |否 |航班号（联程机票只需传输第一个航段的航班号） |Ca9583
departure |出发城市 |String |是 |出发城市（联程机票只需传输第一个出发城市） |上海
arrival |目的地城市 |String |是 |目的地城市（联程机票只需传输最后一个目的地城市） |东京
departure_date |出发日期 |String |是 |出发日期（格式yyyy-MM-dd） |2016-03-04
return_date |返程日期 |String |是 |单程机票该项可为空 |2016-03-26
departure_time |出发时间 |String |是 |出发时间（格式yyyy-MM-dd HH:mm:ss） |2016-03-04 09:52:00
arrival_time |到达时间 |String |是 |到达时间（格式yyyy-MM-dd HH:mm:ss） |2016-03-04 12:35:00
hotel_class |酒店星级 |Int |否 |酒店星级：1, 2, 3, 4, 5 |4
source_type |订单来源类型 |String |是 |订单来源类型：ios, android, pc, wap, sdk可以根据此字段自动路由到pc或mobile. |android
extra_param |额外参数 |String |否 |若使用该字段，则用户传非空值，收单接口原样返回 |android
tourists |出行人列表(只传大人信息) |Array <Tourist> |是 |出行人列表，根据出行人数填写，Tourist定义详见下方。 |[{"name":"刘少帅","name_spelling":"liushaoshuai","id_card_number":"610481199207013453","mobile":"18629488128","email":"lesvere@live.com"}]
loan_user|主贷款人|String|是|主贷款人，有可能与出行人相同，也有可能不同。|{"name":"刘少帅","name_spelling":"liushaoshuai","id_card_number":"610481199207013453","mobile":"18629488128","email":"lesvere@live.com"}
ip|用户ip|String|必填|客户端IP|'127.0.0.1'

### 响应参数说明

参数|参数名称|类型|描述
----|------|----|----
code|状态码|Int|接口状态
message|消息|String|接口返回消息
trade_number|交易号|String|首付游交易号
trade_status|交易状态|Strint|交易状 (CANCELED,PAY_REJECTED,PAY_SUCCESS,LOAN_FAILED,LOAN_SUCCESS,PAY_FAILED,WAIT_PAY)
merchant_order_id|商户订单id|String|商户订单号
order_number|订单金额|String|订单金额
total_fee|总服务费|String|订单总服务费
discount_amount|订单优惠金额|String|订单各种优惠券、活动之后所减金额

### 响应参数示例
```json
{
    "code":"10000",
    "message":"success",
    "data":[
	    {
		    "trade_number":"201604281451098465",
		    "trade_status":"PAY_SUCCESS",
		    "merchant_order_id":"201604181725081345",
		    "order_amount":"180000"
		},
		{
		    "trade_number":"201604281451098465",
		    "trade_status":"PAY_SUCCESS",
		    "merchant_order_id":"201604181725081345",
		    "order_amount":"180000"
		}
	] 
    
}
```