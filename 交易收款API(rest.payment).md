<br/>[<<返回文档首页](https://github.com/xinyongfei/sdk-document/wiki/home)<br/>

###功能描述
method: trade.create<br/>
商户请求首付游生成首付游交易单支付信息。<br/>
###app接入请尽量将webview上面native bar的底背景置成白色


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
         tourists
      </td>
      <td>
         出行人列表(只传大人信息)
      </td>
      <td>
         Array &lt;Tourist&gt;
      </td>
      <td>
         是
      </td>
      <td>
         出行人列表，根据出行人数填写，Tourist定义详见下方。
      </td>
      <td>
         出行人列表，根据出行人数填写，Tourist定义详见下方。
      </td>
   </tr>
</table>
备注：<br/>
* 请求参数务必要真实，必须和商户处的订单信息一致

###请求参数示例
<br />
{<br />
    trade_number:201803091545072690,<br />
    discount_id:256,<br />
    discount_type:order,<br />
    periods:13<br />
}<br />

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
         用户在商家的订单侧重旅游业务，称之为业务订单
      </td>
      <td>
         10010101
      </td>
   </tr>
   <tr>
      <th colspan="6">
         如果成功生成交易单则应答里包含下述结果
      </th>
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
         'WAIT_PAY'，等待支付<br/>'PAY_SUCCESS'，支付成功<br/>'CANCELED'，已取消
      </td>
      <td>
         PAY_SUCCESS
      </td>
   </tr>
  <tr>
      <td>
         bill_url
      </td>
      <td>
         首付游账单链接
      </td>
      <td>
         String
      </td>
      <td>
         是
      </td>
      <td>
       首付游生成的账单地址：
https://m.shoufuyou.com/user/bills?mobile=13888888888
      </td>
      <td>
         https://bill-mobile.shoufuyou.com
      </td>
   </tr>
</table>


###响应参数示例

{
<br/>　　code: "10000",	
　　message: "",<br/>　　trade_number: "201604281451098465",	<br/>
　　trade_status: "PAY_SUCCESS",<br/>
　　merchant_order_id: "201604181725081345"<br/>
　　order_amount:"180000",<br/>
　　bill_url:“https://bill-mobile.shoufuyou.com"<br/>
}