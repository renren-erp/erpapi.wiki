# 一、 对接准备 #
- 先找业务人员，在人人平台创建一个账号。
- 联系技术对接人员提供测试的 sessionId、appkey、appSecret 进行测试环境调试。
- 测试环境调试完成，确认商品的基础信息是否正确。
- 对接人员分配正式的 sessionId、appkey、appSecret 进行正式环境的接口服务对接。



# 二、 API调用方式 #
## 说明 ##
开发者通过 HTTP 协议的POST请求方式调用人人平台接口方法，接口方法以JSON格式返回预期处理结果。请求统一采用 utf-8 编码方式，请求参数大小写敏感。

## 系统参数 ##
| 参数名称   | 类型    |必填  | 参数说明  |
| --------- |:------  |:-----: |:----------|
| method    | String  | 是     |调用API名称 |
| appkey    | String  | 是     |平台分配给应用的AppKey|
| sessionId | String  | 是     |商城分配给用户的SessionId|
|timestamp  | String  | 是     |时间戳，格式为yyyy-MM-dd HH:mm:ss，例如：2016-09-06 00:00:00。检查发起请求时间与服务器时间相差多大，判断是否回放请求
|v          |String   | 是     |服务方法的版本号，默认值"2.0"|
|format     |String   | 是	   |通信格式，当前只支持json格式,默认值"json"|
|sign       |String   | 是     |签名，平台通过它验证请求数据的合法性。加密算法平台提供|

## 签名 sign ##
1. 将***所有请求参数***按照***参数名***(不包含sign)升序排序，使用UTF-8 编码;
1. 请求参数名与值用”=”进行串联，再用&拼接成字符串，格式如下所示：<参数1>=<参数值1>&<参数2>=<参数值2>，例如：将c=3,a=1,b=2 排序为a=1,b=2,c=3，参数名和参数值链接后，得到拼装字符串a=1&b=2&c=3 
1. 将应用密钥(appSecret)分别添加到以上请求参数串的头部和尾部，格式如下：<应用密钥appSecret><请求参数字符串><应用密钥appSecret>。例如: appSecret="xxx",拼接完的字符串为 xxxa=1&b=2&c=3xxx
1. 将拼接后的“<应用密钥appSecret><请求参数字符串><应用密钥appSecret>”字符串参数进行MD5加密成字符串得到sign签名值;
1. 把生成的sign签名值以及系统级输入参数和其它参数一起通过HTTP POST 请求发送给人人系统服务开放平台；

## URL ##
- 正式环境的url：
- 测试环境的url：

# 接口订单及说明 #
## 基础 ##
### 物流公司查询接口 ###
#### 业务说明 ####
获取平台物流公司信息，对接订单发货业务可能货用到。
#### 方法名称 ####
expressSearch
#### 请求参数 ####
|参数名称   |类型 |必填 |描述|
|:------   |:--- |----|:---|
|
#### 返回结果 ####



## 订单 ##
###  订单查询接口 ###
#### 业务说明 ####
查询人人平台订单
#### URL ####
[url]/orders/ordersSearch
#### 请求参数 ####
|参数名称   |类型 |必填 |描述|
|:------   |:--- |----|:---|
|start_time|String|否|查询开始时间，格式：yyyy-MM-dd HH:mm:ss,例如:2016-09-06 00:00:00 |
|end_time|String|否|查询结束时间,格式：yyyy-MM-dd HH:mm:ss 例如:2016-09-06 00:00:00 |
|page_no|Number|否|页码，取值范围:大于零的整数。例如：10，默认值：1|
|page_size|Number|否|每页记录数，取值范围:大于零的整数，例如:80,默认值：100|
|status|String|否|WAIT_BUYER_PAY:等待买家付款,WAIT_SELLER_CHECK:买家已支付,SELLER_CONSIGNED_PART:卖家部分发货,WAIT_SELLER_SEND_GOODS:等待卖家发货 ,WAIT_BUYER_CONFIRM_GOODS :卖家已发货,TRADE_BUYER_SIGNED:买家已签收,TRADE_FINISHED:交易成功,TRADE_CLOSED:取消订单,TRADE_CLOSED_BY_RENREM:关闭订单，默认值：WAIT_SELLER_SEND_GOODS|
|date_type|Number|否|1按创建时间，2按修改时间，3下单时间。默认：1|
|flow_id|String|否|订单号。填写这个参数，其它业务参数不传值|
### 返回值 ###
|名称|类型|实例值|默认值|描述|
|---|----|-----|------|----|
|code|Number|0|-1|返回状态码|
|description|String|成功/失败||状态说明|
|totalCount|Number|20||结果总记录数|
|pageNo|Number|1||当前页数|
|pageSize|Number|100||当前页记录数|
|data|List<Orders>|||Json字符串|