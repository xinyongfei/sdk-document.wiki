<br/>[<<返回文档首页](https://github.com/xinyongfei/sdk-document/wiki/home)<br/>

### 功能描述
method: apply.close<br/>
商户请求是否关闭白条。<br/>
app接入请尽量将webview上面native bar的底背景置成白色

### 注：本接口为开通或者关闭用户额度时调用。

### 请求参数说明
参数|参数名称|类型|必填|描述|范例 
----|------|----|----|----|----
id_card_number|身份证号码|String|是|绑定的身份证号码|610481199207013453
apply_type|操作状态|String|是|根据状态判断是否开关|'open'打开，'close'关闭

### 响应参数示例
```json
{
    "code":"407208",
    "message":"有未结清账单无法关闭",
}
```
```json
{
    "code":"6040",
    "message":"该用户未开通额度",
}
```
```json
{
    "code":"10000",
    "message":"操作成功",
}
```