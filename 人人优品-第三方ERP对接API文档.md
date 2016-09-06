# 一、 对接准备 #
- 先找业务人员，在人人平台创建一个账号。
- 联系技术对接人员提供测试的 sessionId、appkey、appSecret 进行测试环境调试。
- 测试环境调试完成，确认商品的基础信息是否正确。
- 对接人员分配正式的 sessionId、appkey、appSecret 进行正式环境的接口服务对接。

# 二、 API调用方式 #
## 说明 ##
开发者通过 HTTP 协议的POST请求方式调用人人平台接口方法，接口方法以JSON格式返回预期处理结果。请求统一采用 utf-8 编码方式，请求参数大小写敏感。

## 系统参数 ##
| 参数名称   | 类型    |是否必填  | 参数说明  |
| --------- |:------  |:-----: |:----------|
| method    | String  | 是     |调用API名称 |
| appkey    | String  | 是     |平台分配给应用的AppKey|
| sessionId | String  | 是     |商城分配给用户的SessionId|
|v          |String   | 是     |服务方法的版本号，默认值"2.0"|
|format     |String   | 是	   |通信格式，当前只支持json格式,默认值"json"|
|sign       |String   | 是     |签名，平台通过它验证请求数据的合法性。加密算法平台提供|
