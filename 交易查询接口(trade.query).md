<br/>[<<返回文档首页](https://github.com/xinyongfei/sdk-document/wiki/home)<br/>

###功能描述
method: trade.query<br/>
商户请求首付游查询某一个交易的具体信息。

###请求参数说明

<table>
   <tr>
      <th>
         参数
      </th>
      <th>
         参数名称
      </th>
      <th>
         类型
      </th>
      <th>
         必填
      </th>
      <th>
         描述
      </th>
      <th>
         范例
      </th>
   </tr>
   <tr>
      <td>
         merchant_order_id
      </td>
      <td>
         商户订单号
      </td>
      <td>
         String
      </td>
      <td>
         必填
      </td>
      <td>
         用户在商家的订单侧重具体业务，称之为业务订单
      </td>
      <td>
         10010101
      </td>
   </tr>
</table>

###请求参数示例

{<br/>
　　merchant_order_id: "201604181725081345"<br/>
}

###响应参数说明
<table>
   <tr>
      <th>
         参数
      </th>
      <th>
         参数名称
      </th>
      <th>
         类型
      </th>
      <th>
         必填
      </th>
      <th>
         描述
      </th>
      <th>
         范例
      </th>
   </tr>
   <tr>
      <td>
         code
      </td>
      <td>
         返回的结果码
      </td>
      <td>
         String
      </td>
      <td>
         是
      </td>
      <td>
         10000- 成功生成订单；非10000为错误码
      </td>
      <td>
         10000
      </td>
   </tr>
   <tr>
      <td>
         message
      </td>
      <td>
         返回结果码对应的字符串解释
      </td>
      <td>
         String
      </td>
      <td>
         是
      </td>
      <td>
          如code参数里的描述
      </td>
      <td>
         请求成功
      </td>
   </tr>
   <tr>
      <th colspan="6">
         如果成功生成交易单则应答里包含下述结果
      </th>
   </tr>
<tr>
      <td>
         trade_status
      </td>
      <td>
         交易状态
      </td>
      <td>
         String
      </td>
      <td>
         是
      </td>
      <td>
         'WAIT_PAY'，等待支付
'PAY_SUCCESS'，支付成功
'CANCELED'，已取消
      </td>
      <td>
         PAY_SUCCESS
      </td>
   </tr>
   <tr>
      <td>
         order_amount
      </td>
      <td>
         支付金额
      </td>
      <td>
         Int
      </td>
      <td>
         是
      </td>
      <td>
         用户支付的订单金额（不包含首付游服务费）
      </td>
      <td>
         180000（1800元）
      </td>
   </tr>
   <tr>
      <td>
         merchant_order_id
      </td>
      <td>
         商户订单号
      </td>
      <td>
         String
      </td>
      <td>
         是
      </td>
      <td>
         用户在商家的订单侧重具体业务，称之为业务订单
      </td>
      <td>
         10010101
      </td>
   </tr>
   <tr>
      <td>
         trade_number
      </td>
      <td>
         首付游交易号
      </td>
      <td>
         String
      </td>
      <td>
         是
      </td>
      <td>
         本次请求首付游内部的交易号，可供今后商户查询或者对账使用
      </td>
      <td>
         20151125181509213
      </td>
   </tr>
   
</table>


###响应参数示例

{
<br/>　　merchant_order_id: "201604181725081345",	
　　trade_number: "201604281451098465",<br/>
　　trade_status: "PAY_SUCCESS",<br/>
　　code: "10000",<br/>
　　message: "请求成功"<br/>
}




