# 一、 对接准备 #
- 先找业务人员，在人人平台创建一个账号。
- 联系技术对接人员提供测试的 appid、session_key、appsecret 进行测试环境调试。
- 测试环境调试完成，确认商品的基础信息是否正确。
- 对接人员分配正式的 appid、session_key、appsecret 进行正式环境的接口服务对接。



# 二、 API调用方式 #
## 说明 ##
开发者通过 HTTP 协议的POST请求方式调用人人平台接口方法，接口方法以JSON格式返回预期处理结果。请求统一采用 utf-8 编码方式，请求参数大小写敏感。

## 系统参数 ##
| 参数名称   | 类型    |必填  | 参数说明  |
| --------- |:------  |:-----: |:----------|
| method    | String  | 是     |调用API名称 |
| session_key| String  | 是     |平台分配给应用的 session_key|
| appid | String  | 是     |商城分配给用户的 appid|
|timestamp  | String  | 是     |时间戳，格式为yyyy-MM-dd HH:mm:ss，例如：2016-09-06 00:00:00。检查发起请求时间与服务器时间相差多大，判断是否回放请求
|v          |String   | 是     |服务方法的版本号，默认值"2.0"|
|format     |String   | 是	   |通信格式，当前只支持json格式,默认值"json"|
|sign       |String   | 是     |签名，平台通过它验证请求数据的合法性。加密算法平台提供|

## 签名 sign ##
1. 将***所有请求参数***按照***参数名***(不包含sign)升序排序，使用UTF-8 编码;
1. 请求参数名与值用”=”进行串联，再用&拼接成字符串，格式如下所示：<参数1>=<参数值1>&<参数2>=<参数值2>，例如：将c=3,a=1,b=2 排序为a=1,b=2,c=3，参数名和参数值链接后，得到拼装字符串a=1&b=2&c=3 
1. 将应用密钥(appsecret)分别添加到以上请求参数串的头部和尾部，格式如下：<应用密钥appsecret><请求参数字符串><应用密钥appsecret>。例如: appSecret="xxx",拼接完的字符串为 xxxa=1&b=2&c=3xxx
1. 将拼接后的“<应用密钥appsecret><请求参数字符串><应用密钥appsecret>”字符串参数进行MD5加密成字符串得到sign签名值;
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
[url]/base/expressSearch
#### 请求参数 ####
无限请求参数，可以直接GET请求
#### 返回结果 ####
|名称|类型|实例值|默认值|描述|
|---|----|-----|------|----|
|code|Number|0|-1|返回状态码|
|description|String|成功/失败||状态说明|
|totalCount|Number|20||结果总记录数|
|pageNo|Number|1||当前页数|
|pageSize|Number|100||当前页记录数|
|data|```List<Expresses>```|||Json字符串|

### Expresses ###
|名称|类型|描述|
|---|---|---|
|code|String|物流公司编号|
|name|String|物流公司名称|
## 订单 ##
###  批量订单查询接口 ###
#### 业务说明 ####
按照时间段批量查询人人平台订单
#### URL ####
[url]/orders/ordersSearch
#### 请求参数 ####
|参数名称   |类型 |必填 |描述|
|:------   |:--- |----|:---|
|start_time|String|是|查询开始时间，格式：yyyy-MM-dd HH:mm:ss,例如:2016-09-06 00:00:00 |
|end_time|String|是|查询结束时间,格式：yyyy-MM-dd HH:mm:ss 例如:2016-09-06 00:00:00 |
|page_no|Number|否|页码，取值范围:大于零的整数。例如：10，默认值：1|
|page_size|Number|否|每页记录数，取值范围:大于零的整数，例如:80,默认值：100|
|out_status|String|否|WAIT_BUYER_PAY:等待买家付款,WAIT_SELLER_CHECK:买家已支付,SELLER_CONSIGNED_PART:卖家部分发货,WAIT_SELLER_SEND_GOODS:等待卖家发货 ,WAIT_BUYER_CONFIRM_GOODS :卖家已发货,TRADE_BUYER_SIGNED:买家已签收,TRADE_FINISHED:交易成功,TRADE_CLOSED:取消订单,TRADE_CLOSED_BY_RENREM:关闭订单，默认值：WAIT_SELLER_SEND_GOODS|
|date_type|Number|否|1按创建时间，2按修改时间，3下单时间。默认：1|
### 返回值 ###
|名称|类型|实例值|默认值|描述|
|---|----|-----|------|----|
|code|Number|0|-1|返回状态码|
|description|String|成功/失败||状态说明|
|totalCount|Number|20||结果总记录数|
|pageNo|Number|1||当前页数|
|pageSize|Number|100||当前页记录数|
|data|```List<Orders>```|||Json字符串|

###  单个订单查询接口 ###
#### 业务说明 ####
通过订单编号查询人人平台订单
#### URL ####
[url]/orders/ordersGet
#### 请求参数 ####
|参数名称   |类型 |必填 |描述|
|:------   |:--- |----|:---|
|flow_id|String|是|订单编号。例如：201611171645316465|
### 返回值 ###
|名称|类型|实例值|默认值|描述|
|---|----|-----|------|----|
|code|Number|0|-1|返回状态码|
|description|String|成功/失败||状态说明|
|totalCount|Number|20||结果总记录数|
|pageNo|Number|1||当前页数|
|pageSize|Number|100||当前页记录数|
|data|```Orders```|||Json字符串|


### Orders ###
|名称|类型|描述|
|---|---|---|
|flow_id|string|订单编号|
|type|string|订单类型(SALES销售订单，REPLACE换货订单，REPARATION理赔订单，RE_DELIVERY补发货订单，SECKILLS抢购订单)|
|provider_name|string|供应商名称|
|invoice|string|发票抬头|
|pay_status|string|支付状态(PENDING-待付款,PAYED-已支付,REFUND_PROCESSING-退款处理中,REFUND_SUCCESS-退款成功,PARTIAL_REFUND-部分退款)|
|ship_status|string|发货状态(NOT_SHIP-未发货,SENDING-已发货,DELIVERED-已签收,PARTIAL_RETURN-部分退货, FULL_RETURN-全部退货,PARTIAL_SENDING-部分发货,RETURN_PROCESSING-退货中)|
|out_status|string|对外状态(WAIT_BUYER_PAY-等待买家付款,WAIT_SELLER_CHECK-买家已支付等待平台审核,买家已付款,SELLER_CONSIGNED_PART-卖家部分发货,WAIT_SELLER_SEND_GOODS-等待卖家发货,即:买家已付款,WAIT_BUYER_CONFIRM_GOODS-等待买家确认收货,即:卖家已发货,TRADE_BUYER_SIGNED-买家已签收,TRADE_FINISHED-交易成功,TRADE_CLOSED-付款以后用户退款成功，交易自动关闭,TRADE_CLOSED_BY_RENREM-付款以前，卖家或买家主动关闭交易)|
|itemnum|int|订单商品数量|
|mark_text|string|客服备注|
|payed|double|支付金额,格式:0.00|
|pmt_amount|double|平台优惠金额,格式:0.00|
|provider_pmt_amount|double|供应商优惠金额,格式:0.00|
|ship_fee|double|邮费,格式:0.00|
|total_amount|double|商品总金额,格式:0.00|
|total_cost|double|供应商结算金额,格式:0.00|
|final_amount|double|最终金额,格式:0.00|
|memo|string|买家留言|
|created|timestamp|下单时间,请使用ctime获取增量数据,格式:格式：yyyy-MM-dd HH:mm:ss,例如:2016-09-06 00:00:00|
|payed_time|timestamp|支付时间,格式：yyyy-MM-dd HH:mm:ss,例如:2016-09-06 00:00:00|
|deliver_time|timestamp|发货时间,格式：yyyy-MM-dd HH:mm:ss,例如:2016-09-06 00:00:00|
|consignee_name|varchar|收货人|
|consignee_mobile|varchar|收货人手机号|
|consignee_passport|varchar|收货人证件号|
|province|varchar|省|
|city|varchar|市|
|district|varchar|区|
|address|varchar|详细地址|
|pay_name|varchar|支付方式名称|
|out_trade_no|varchar|支付流水号|
|real_name|varchar|真实姓名|
|ctime|timestamp|创建时间,格式：yyyy-MM-dd HH:mm:ss,例如:2016-09-06 00:00:00|
|mtime|timestamp|最新改时间,格式：yyyy-MM-dd HH:mm:ss,例如:2016-09-06 00:00:00|
|order_items|```List<OrderItems>```|订单明细信息|

### OrderItems ###
|名称|类型|描述|
|---|---|-----|
|item_id|bigint|子订单号|
|goods_id|bigint|商品编号|
|product_id|bigint|商品规格编号|
|nums|int|商品数量|
|price|double|商品单价|
|cost|double|成本价|
|amount|double|商品总价|
|pmt_amount|double|优惠金额|
|final_amount|double|最终价格 = 总价格 - 优惠金额|
|name|varchar|商品名称|
|spec_value_name|varchar|商品规格名称|
|bn|varchar|商品编码|
|barcode|varchar|商品条码，SKU|



###  订单拣货接口 ###
#### 业务说明 ####
将订单标记为拣货状态，供应商平台获取订单以后应该将订单标记为拣货状态
#### URL ####
[url]/orders/ordersPick
#### 请求参数 ####
|参数名称   |类型 |必填 |描述|
|:------   |:--- |----|:---|
|flow_id|String|是|订单编号。例如：201611171645316465|
### 返回值 ###
|名称|类型|实例值|默认值|描述|
|---|----|-----|------|----|
|code|Number|0|-1|返回状态码|
|description|String|成功/失败||状态说明|
|totalCount|Number|20||结果总记录数|
|pageNo|Number|1||当前页数|
|pageSize|Number|100||当前页记录数|
|data|String|||Json字符串|

###  订单发货接口 ###
#### 业务说明 ####
供应商调用发货接口，在我们平台发货
#### URL ####
[url]/orders/ordersPick
#### 请求参数 ####
|参数名称   |类型 |必填 |描述|
|:------   |:--- |----|:---|
|flow_id|String|是|订单编号。例如：201611171645316465|
|expresses_code|String|是|物流公司编号(调用物流接口获取)|
|express_no|String|是|快递单号|
|description|String|否|发货说明|

### 返回值 ###
|名称|类型|实例值|默认值|描述|
|---|----|-----|------|----|
|code|Number|0|-1|返回状态码|
|description|String|成功/失败||状态说明|
|totalCount|Number|20||结果总记录数|
|pageNo|Number|1||当前页数|
|pageSize|Number|100||当前页记录数|
|data|String|||Json字符串|


## 商品 ##
### 商品查询接口 ###
#### 业务说明 ####
查询平台的商品
#### URL ####
[url]/goods/goodsSearch
#### 请求参数 ####
|参数名称   |类型 |必填 |描述|
|:------   |:--- |----|:---|
|start_time|String|否|查询开始时间，格式：yyyy-MM-dd HH:mm:ss,例如:2016-09-06 00:00:00 |
|end_time|String|否|查询结束时间,格式：yyyy-MM-dd HH:mm:ss 例如:2016-09-06 00:00:00 |
|page_no|Number|否|页码，取值范围:大于零的整数。例如：10，默认值：1|
|page_size|Number|否|每页记录数，取值范围:大于零的整数，例如:80,默认值：100|
|date_type|Number|否|1按创建时间，2按修改时间。默认：1|
|bn|String|否|商品编码，一个商品包含多个sku|
|sku|String|否|商品SKU|

### 返回值 ###
|名称|类型|实例值|默认值|描述|
|---|----|-----|------|----|
|code|Number|0|-1|返回状态码|
|description|String|成功/失败||状态说明|
|totalCount|Number|20||结果总记录数|
|pageNo|Number|1||当前页数|
|pageSize|Number|100||当前页记录数|
|data|String|List```<Items>```||Json字符串|

### Items ####
|名称|类型|实例值|默认值|描述|
|---|----|-----|------|----|
|goods_id|String||平台商品编号(id)|
|product_id|String||规格ID|
|titel|String||商品名称|
|sku_name|String||规格名称|
|bn|String||商品编码|
|sku|String||商品sku|
|marketable|String||上架状态(instock:下架,onsale:出售中)|


## 库存 ##
### 库存查询接口 ###
|参数名称   |类型 |必填 |描述|
|:------   |:--- |----|:---|
|start_time|String|否|查询开始修改时间，格式：yyyy-MM-dd HH:mm:ss,例如:2016-09-06 00:00:00 |
|end_time|String|否|查询结束修改时间,格式：yyyy-MM-dd HH:mm:ss 例如:2016-09-06 00:00:00 |
|page_no|Number|否|页码，取值范围:大于零的整数。例如：10，默认值：1|
|page_size|Number|否|每页记录数，取值范围:大于零的整数，例如:80,默认值：100|
|bn|String|否|商品编码，一个商品包含多个sku|
|sku|String|否|商品SKU|
### 返回值 ###
|名称|类型|实例值|默认值|描述|
|---|----|-----|------|----|
|code|Number|0|-1|返回状态码|
|description|String|成功/失败||状态说明|
|totalCount|Number|20||结果总记录数|
|pageNo|Number|1||当前页数|
|pageSize|Number|100||当前页记录数|
|data|String|List```<Stocks>```||Json字符串|


### Stocks ###
|名称|类型|描述|
|---|---|-----|
|goods_id|bigint|商品编号|
|product_id|bigint|商品规格编号|
|bn|varchar|商品编码|
|barcode|varchar|商品条码，SKU|
|nums|int|库存|
|frozen_stocks|int|冻结库存|
|marketable|String|上架状态(ture:上架,false:下架)|

### 库存更新接口 ###
|参数名称   |类型 |必填 |描述|
|:------   |:--- |----|:---|
|sku|String|是|商品SKU|
|nums|Number|是|库存|

### 返回值 ###
|名称|类型|实例值|默认值|描述|
|---|----|-----|------|----|
|code|Number|0|-1|返回状态码|
|description|String|成功/失败||状态说明|
|totalCount|Number|20||结果总记录数|
|pageNo|Number|1||当前页数|
|pageSize|Number|100||当前页记录数|
|data|String|||Json字符串|