首付游系统致力于为旅游、商旅等行业的商户提供信用消费解决方案，商户可以通过接入首付游SDK的方式来使用首付游提供的各种服务，这里主要从技术层面来描述接入首付游SDK的方式和交互细节。

### 文档阅读指南
**首付游SDK目前支持PC端、移动端（wap）等终端类型**，详情查看 [应用案例](https://github.com/xinyongfei/sdk-document/wiki/%E5%BA%94%E7%94%A8%E6%A1%88%E4%BE%8B)

了解首付游为商户提供**信用消费解决方案**，请查看 [业务流程](https://github.com/xinyongfei/sdk-document/wiki/%E4%B8%9A%E5%8A%A1%E6%B5%81%E7%A8%8B)

一刻钟搞定首付支付，请参考[快速接入指南](https://github.com/xinyongfei/sdk-document/wiki/%E5%BF%AB%E9%80%9F%E6%8E%A5%E5%85%A5%E6%8C%87%E5%8D%97)

首付游各接口细节：
- [环境配置](https://github.com/xinyongfei/sdk-document/wiki/%E7%8E%AF%E5%A2%83%E9%85%8D%E7%BD%AE)
- [接口公共请求参数](https://github.com/xinyongfei/sdk-document/wiki/%E6%8E%A5%E5%8F%A3%E5%85%AC%E5%85%B1%E8%AF%B7%E6%B1%82%E5%8F%82%E6%95%B0)
- [交易收单接口(trade.create)](https://github.com/xinyongfei/sdk-document/wiki/%E4%BA%A4%E6%98%93%E6%94%B6%E5%8D%95%E6%8E%A5%E5%8F%A3(trade.create))
- [交易查询接口(trade.query)](https://github.com/xinyongfei/sdk-document/wiki/%E4%BA%A4%E6%98%93%E6%9F%A5%E8%AF%A2%E6%8E%A5%E5%8F%A3(trade.query))
- [交易退款接口(trade.refund)](https://github.com/xinyongfei/sdk-document/wiki/%E4%BA%A4%E6%98%93%E9%80%80%E6%AC%BE%E6%8E%A5%E5%8F%A3(trade.refund))
- [交易退款查询接口(trade.refund.query)](https://github.com/xinyongfei/sdk-document/wiki/%E4%BA%A4%E6%98%93%E9%80%80%E6%AC%BE%E6%9F%A5%E8%AF%A2%E6%8E%A5%E5%8F%A3(trade.refund.query))
- [交易利率查询接口(trade.rate.query)](https://github.com/xinyongfei/sdk-document/wiki/%E4%BA%A4%E6%98%93%E5%88%A9%E7%8E%87%E6%9F%A5%E8%AF%A2%E6%8E%A5%E5%8F%A3(trade.rate.query))
- [交易取消接口(trade.cancel)](https://github.com/xinyongfei/sdk-document/wiki/%E4%BA%A4%E6%98%93%E5%8F%96%E6%B6%88%E6%8E%A5%E5%8F%A3(trade.cancel))
- [交易对账单下载地址查询(trade.statement.downloadurl.query)](https://github.com/xinyongfei/sdk-document/wiki/%E4%BA%A4%E6%98%93%E5%AF%B9%E8%B4%A6%E5%8D%95%E4%B8%8B%E8%BD%BD%E5%9C%B0%E5%9D%80%E6%9F%A5%E8%AF%A2(trade.statement.downloadurl.query))
- [异步通知(after_pay_notify)](https://github.com/xinyongfei/sdk-document/wiki/%E5%BC%82%E6%AD%A5%E9%80%9A%E7%9F%A5)
- [额度申请接口(credit.apply)](https://github.com/xinyongfei/sdk-document/wiki/%E9%A2%9D%E5%BA%A6%E7%94%B3%E8%AF%B7%E6%8E%A5%E5%8F%A3)
- [额度查询接口(credit.query)](https://github.com/xinyongfei/sdk-document/wiki/%E9%A2%9D%E5%BA%A6%E7%94%B3%E8%AF%B7%E6%9F%A5%E8%AF%A2%E6%8E%A5%E5%8F%A3)
- [开飞行分接口(score-apply-line)](https://github.com/xinyongfei/sdk-document/wiki/%E9%A3%9E%E8%A1%8C%E4%BF%A1%E7%94%A8%E9%A3%9E%E6%8E%A5%E5%8F%A3(score-apply-line))  

首付游新增API接口：
- [交易创单API(rest.create)](https://github.com/xinyongfei/sdk-document/wiki/%E4%BA%A4%E6%98%93%E5%88%9B%E5%8D%95API(rest.create))
- [交易收款API(rest.payment)](https://github.com/xinyongfei/sdk-document/wiki/%E4%BA%A4%E6%98%93%E6%94%B6%E5%8D%95API(rest.payment))
- [绑卡操作API(rest.bind-card)](https://github.com/xinyongfei/sdk-document/wiki/%E7%BB%91%E5%8D%A1API(rest.bind.card))
- [贷后数据API(get.consumer.credit)](https://github.com/xinyongfei/sdk-document/wiki/%E8%B4%B7%E5%90%8E%E6%95%B0%E6%8D%AEAPI(get.consumer.credit))
- [预查询可用优惠券API(get.available.coupons)](https://github.com/xinyongfei/sdk-document/wiki/%E5%8F%AF%E7%94%A8%E4%BC%98%E6%83%A0%E5%88%B8%E6%9F%A5%E8%AF%A2%E6%8E%A5%E5%8F%A3)
- [用户锁额/解锁API(credit.batch.lock)](https://github.com/xinyongfei/sdk-document/wiki/%E7%94%A8%E6%88%B7%E9%94%81%E9%A2%9DAPI(credit.batch-lock))
- [批量支付处理接口(rest.batch.pay)](https://github.com/xinyongfei/sdk-document/wiki/%E6%89%B9%E9%87%8F%E6%94%AF%E4%BB%98%E5%A4%84%E7%90%86%E6%8E%A5%E5%8F%A3(rest.batch-pay))
- [（取消）授权自动扣款(credit.auto)](https://github.com/xinyongfei/sdk-document/wiki/%EF%BC%88%E5%8F%96%E6%B6%88%EF%BC%89%E6%8E%88%E6%9D%83%E8%87%AA%E5%8A%A8%E6%89%A3%E6%AC%BE(credit.auto))
- [手动还款订单信息同步(order.sync)](https://github.com/xinyongfei/sdk-document/wiki/%E6%89%8B%E5%8A%A8%E8%BF%98%E6%AC%BE%E8%AE%A2%E5%8D%95%E4%BF%A1%E6%81%AF%E5%90%8C%E6%AD%A5(order.sync))
- [手动还款订单信息对比(order.compare)](https://github.com/xinyongfei/sdk-document/wiki/%E6%89%8B%E5%8A%A8%E8%BF%98%E6%AC%BE%E5%89%8D%E5%AF%B9%E6%AF%94%E8%AE%A2%E5%8D%95%E4%BF%A1%E6%81%AF(order.compare))
- [账单和订单查询(user.bills)](https://github.com/xinyongfei/sdk-document/wiki/%E8%B4%A6%E5%8D%95%E5%92%8C%E8%AE%A2%E5%8D%95%E6%9F%A5%E8%AF%A2(user.bills))
- [退款状态查询接口（trade.refund.status）](https://github.com/xinyongfei/sdk-document/wiki/%E9%80%80%E6%AC%BE%E7%8A%B6%E6%80%81%E6%9F%A5%E8%AF%A2%E6%8E%A5%E5%8F%A3%EF%BC%88trade.refund.status%EF%BC%89)
- [订单费率查询接口（trade.rate）](https://github.com/xinyongfei/sdk-document/wiki/%E8%AE%A2%E5%8D%95%E9%87%91%E9%A2%9D%E6%9F%A5%E5%88%86%E6%9C%9F(trade.rate))
- [用户额度状态查询(user.apply.search)](https://github.com/xinyongfei/sdk-document/wiki/%E7%94%A8%E6%88%B7%E9%A2%9D%E5%BA%A6%E7%8A%B6%E6%80%81%E6%9F%A5%E8%AF%A2)
- [用户关闭和开通白条(apply.close)](https://github.com/xinyongfei/sdk-document/wiki/%E5%95%86%E6%88%B7%E8%AF%B7%E6%B1%82%E6%98%AF%E5%90%A6%E5%85%B3%E9%97%AD%E7%99%BD%E6%9D%A1(apply.close))
- [某商户自家支付失败要删除我方订单(order.delete)](https://github.com/xinyongfei/sdk-document/wiki/%E6%9F%90%E5%95%86%E6%88%B7%E7%94%A8%E8%AE%A2%E5%8D%95%E5%88%A0%E9%99%A4%E6%8E%A5%E5%8F%A3)

其他：
- [常见问题](https://github.com/xinyongfei/sdk-document/wiki/%E5%B8%B8%E8%A7%81%E9%97%AE%E9%A2%98)
- 首付游标识应用规范[（点击下载）](https://github.com/xinyongfei/sdk-document/blob/master/%E7%AC%AC%E4%B8%89%E6%96%B9%E5%BA%94%E7%94%A8%E5%B5%8C%E5%85%A5%E9%A6%96%E4%BB%98%E6%B8%B8%E6%A0%87%E8%AF%86%E4%BD%BF%E7%94%A8%E8%A7%84%E8%8C%83.zip)


### 文档内容导航
- [应用案例](https://github.com/xinyongfei/sdk-document/wiki/%E5%BA%94%E7%94%A8%E6%A1%88%E4%BE%8B)
- [业务流程](https://github.com/xinyongfei/sdk-document/wiki/%E4%B8%9A%E5%8A%A1%E6%B5%81%E7%A8%8B)
- [环境配置](https://github.com/xinyongfei/sdk-document/wiki/%E7%8E%AF%E5%A2%83%E9%85%8D%E7%BD%AE)
- [接口公共请求参数](https://github.com/xinyongfei/sdk-document/wiki/%E6%8E%A5%E5%8F%A3%E5%85%AC%E5%85%B1%E8%AF%B7%E6%B1%82%E5%8F%82%E6%95%B0)
- [交易收单接口(trade.create)](https://github.com/xinyongfei/sdk-document/wiki/%E4%BA%A4%E6%98%93%E6%94%B6%E5%8D%95%E6%8E%A5%E5%8F%A3(trade.create))
- [交易查询接口(trade.query)](https://github.com/xinyongfei/sdk-document/wiki/%E4%BA%A4%E6%98%93%E6%9F%A5%E8%AF%A2%E6%8E%A5%E5%8F%A3(trade.query))
- [交易退款接口(trade.refund)](https://github.com/xinyongfei/sdk-document/wiki/%E4%BA%A4%E6%98%93%E9%80%80%E6%AC%BE%E6%8E%A5%E5%8F%A3(trade.refund))
- [交易退款查询接口(trade.refund.query)](https://github.com/xinyongfei/sdk-document/wiki/%E4%BA%A4%E6%98%93%E9%80%80%E6%AC%BE%E6%9F%A5%E8%AF%A2%E6%8E%A5%E5%8F%A3(trade.refund.query))
- [交易利率查询接口(trade.rate.query)](https://github.com/xinyongfei/sdk-document/wiki/%E4%BA%A4%E6%98%93%E5%88%A9%E7%8E%87%E6%9F%A5%E8%AF%A2%E6%8E%A5%E5%8F%A3(trade.rate.query))
- [交易取消接口(trade.cancel)](https://github.com/xinyongfei/sdk-document/wiki/%E4%BA%A4%E6%98%93%E5%8F%96%E6%B6%88%E6%8E%A5%E5%8F%A3(trade.cancel))
- [交易对账单下载地址查询(trade.statement.downloadurl.query)](https://github.com/xinyongfei/sdk-document/wiki/%E4%BA%A4%E6%98%93%E5%AF%B9%E8%B4%A6%E5%8D%95%E4%B8%8B%E8%BD%BD%E5%9C%B0%E5%9D%80%E6%9F%A5%E8%AF%A2(trade.statement.downloadurl.query))
- [异步通知(after_pay_notify)](https://github.com/xinyongfei/sdk-document/wiki/%E5%BC%82%E6%AD%A5%E9%80%9A%E7%9F%A5)
- [京东关联通知接口](https://github.com/xinyongfei/sdk-document/wiki/Jd-%E5%85%B3%E8%81%94%E9%80%9A%E7%9F%A53%E4%B8%AA%E6%8E%A5%E5%8F%A3)

- [常见问题](https://github.com/xinyongfei/sdk-document/wiki/%E5%B8%B8%E8%A7%81%E9%97%AE%E9%A2%98)
- [快速接入指南](https://github.com/xinyongfei/sdk-document/wiki/%E5%BF%AB%E9%80%9F%E6%8E%A5%E5%85%A5%E6%8C%87%E5%8D%97)

### 相关开发语言的SDK和Demo
此外，首付游会提供相关开发语言的SDK和Demo，里面提供相关安全机制和编解码的Library，这里不再赘述。

- [Java版下载](https://github.com/xinyongfei/sdk-document/raw/master/shoufuyou-sdk-java-2.4.2.zip)
- [PHP版下载](https://github.com/xinyongfei/sdk-document/blob/master/shoufuyou-sdk-php-2.5.0.rar)  (5.4或以上)
- [C#版下载](https://github.com/xinyongfei/sdk-document/raw/master/shoufuyou-sdk-csharp-v2.4.0.zip)

### 快速接入指南
以 `shoufuyou-sdk-php-2.4.0` 为例, 讲解[快速接入](https://github.com/xinyongfei/sdk-document/wiki/%E5%BF%AB%E9%80%9F%E6%8E%A5%E5%85%A5%E6%8C%87%E5%8D%97)