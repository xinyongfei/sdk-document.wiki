<br/>[<<返回文档首页](https://github.com/xinyongfei/sdk-document/wiki/home)<br/>

### 功能描述  
method: /score/apply-line  
商户请求首付游取消订单  

### http请求方式
type: Get  

### 请求参数说明  

 参数 | 参数名称 | 类型 | 必填 | 描述 | 范例   
 --| :--:| :--:|:--:|:--:| --:  
 userName | 用户真实姓名 | String | 是 | 用户在商户预留的真实姓名 | 张**  
 idCardNumber | 身份证号 | String | 是 | 用户在商户预留的真实身份证号 | 320000190001010911  
 phoneNumber | 用户真实手机号 | String | 是 | 手机号来接受验证码 | 18900009999  

### 请求参数示例

https://m.xinyongfei.cn/score/apply-line?userName=张**&idCardNumber=320000190001010911&phoneNumber=18900009999
