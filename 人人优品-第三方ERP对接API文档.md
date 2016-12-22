# 一、 对接准备 #
- 先找业务人员，在人人平台创建一个账号。
- 联系技术对接人员提供测试的 appid、session_key、appsecret 进行测试环境调试。
- 测试环境调试完成，确认商品的基础信息是否正确。
- 对接人员分配正式的 appid、session_key、appsecret 进行正式环境的接口服务对接。



# 二、 API调用方式 #
## 说明 ##
开发者通过 HTTP 协议的POST请求方式调用人人平台接口方法，接口方法以JSON格式返回预期处理结果。请求统一采用 utf-8 编码方式，请求参数大小写敏感。

## 系统请求参数 ##
| 参数名称   | 类型    |必填  | 参数说明  |
| --------- |:------  |:-----: |:----------|
| appid | String  | 是     |商城分配给用户的 appid|
| session_key| String  | 是     |平台分配给应用的 session_key|
| method    | String  | 是     |调用API名称 |
|timestamp  | String  | 是     |时间戳，格式为yyyy-MM-dd HH:mm:ss，例如：2016-09-06 00:00:00。检查发起请求时间与服务器时间相差多大，判断是否回放请求(前后5分钟)
|v          |String   | 是     |服务方法的版本号，默认值"2.0"|
|format     |String   | 是	   |通信格式，当前只支持json格式,默认值"json"|
|sign       |String   | 是     |签名，平台通过它验证请求数据的合法性。加密算法平台提供|

## 系统响应参数
|名称|类型|实例值|默认值|描述|
|---|----|-----|------|----|
|code|Number|0|0|返回状态码|
|description|String|成功/失败||状态说明|


## 签名 sign ##
1. 将***所有请求参数***按照***参数名***(不包含sign)升序排序，使用UTF-8 编码;
1. 请求参数名与值用”=”进行串联，再用&拼接成字符串，格式如下所示：<参数1>=<参数值1>&<参数2>=<参数值2>，例如：将c=3,a=1,b=2 排序为a=1,b=2,c=3，参数名和参数值链接后，得到拼装字符串a=1&b=2&c=3 
1. 将应用密钥(appsecret)分别添加到以上请求参数串的头部和尾部，格式如下：<应用密钥appsecret><请求参数字符串><应用密钥appsecret>。例如: appSecret="xxx",拼接完的字符串为 xxxa=1&b=2&c=3xxx
1. 将拼接后的“<应用密钥appsecret><请求参数字符串><应用密钥appsecret>”字符串参数进行MD5加密成32位大写字符串得到sign签名值;
1. 把生成的sign签名值以及系统级输入参数和其它参数一起通过HTTP POST 请求发送给人人系统服务开放平台；

## URL ##
- 正式环境的url：
- 测试环境的url：http://112.74.27.159:8090

# 接口订单及说明 #
## 基础 ##
### 物流公司查询接口 (method = batchQueryExpresses) ###
#### 业务说明 ####
获取平台物流公司信息，对接订单发货业务可能货用到。
#### 方法名称 ####
[url]/base/batchQueryExpresses
#### 请求参数 ####
只需系统请求参数
#### 返回结果 ####
|名称|类型|实例值|默认值|描述|
|---|----|-----|------|----|
|code|Number|0|0|返回状态码|
|description|String|成功/失败||状态说明|
|totalCount|Number|20||结果总记录数|
|data|```List<Expresses>```|||Json字符串|


#### 返回示例 ####


```
{
    "code": "0",
    "data": [
        {
            "code": "shunfeng",
            "name": "顺丰速运"
        },
        {
            "code": "zhongtong",
            "name": "中通快递"
        }
    ],
    "description": "请求处理成功",
    "totalCount": 2
}
```


### Expresses ###
|名称|类型|描述|
|---|---|---|
|code|String|物流公司编号|
|name|String|物流公司名称|



## 订单 ##
###  批量订单查询接口 (method = batchQueryOrder) ###
#### 业务说明 ####
按照时间段批量查询人人平台订单
#### URL ####
[url]/orders/batchQueryOrder
#### 请求参数 ####
|参数名称   |类型 |必填 |描述|
|:------   |:--- |----|:---|
|start_time|String|是|查询开始时间，格式：yyyy-MM-dd HH:mm:ss,例如:2016-09-06 00:00:00 |
|end_time|String|是|查询结束时间,格式：yyyy-MM-dd HH:mm:ss 例如:2016-09-06 00:00:00 |
|page_no|Number|否|页码，取值范围:大于零的整数。例如：10，默认值：1|
|page_size|Number|否|每页记录数，取值范围:1-100的整数，例如:80,默认值：50|
|out_status|String|否|WAIT_BUYER_PAY:等待买家付款,WAIT_SELLER_CHECK:买家已支付,SELLER_CONSIGNED_PART:卖家部分发货,WAIT_SELLER_SEND_GOODS:等待卖家发货 ,WAIT_BUYER_CONFIRM_GOODS :卖家已发货,TRADE_BUYER_SIGNED:买家已签收,TRADE_FINISHED:交易成功,TRADE_CLOSED:取消订单,TRADE_CLOSED_BY_RENREM:关闭订单，默认值：WAIT_SELLER_SEND_GOODS|
|date_type|Number|否|1按创建时间，2按修改时间，3下单时间。默认：1|
#### 返回值 ####
|名称|类型|实例值|默认值|描述|
|---|----|-----|------|----|
|code|Number|0|0|返回状态码|
|description|String|成功/失败||状态说明|
|totalCount|Number|20||结果总记录数|
|pageNo|Number|1||当前页数|
|pageSize|Number|100||当前页记录数|
|data|```List<Orders>```|||Json字符串|

#### 返回示例 ####
```
{
    "code": "0",
    "description": "请求处理成功",
    "totalCount": 376,
    "pageNo": 2,
    "pageSize": 1,
    "data": [
        {
            "flow_id": "201607010002433459",
            "type": "SALES",
            "provider_name": "HK World Trade",
            "invoice": "",
            "invoice_type": "general",
            "pay_status": "PAYED",
            "ship_status": "SENDING",
            "out_status": "TRADE_FINISHED",
            "itemnum": 2,
            "mark_text": "",
            "payed": 138,
            "pmt_amount": 0,
            "provider_pmt_amount": 0,
            "ship_fee": 0,
            "total_amount": 138,
            "total_cost": 76,
            "final_amount": 138,
            "memo": "",
            "created": "2016-07-01 00:02:43",
            "payed_time": "2016-07-01 00:02:51",
            "deliver_time": "2016-07-01 10:00:19",
            "consignee_name": "张琳",
            "consignee_mobile": "13877599061",
            "real_name": "",
            "consignee_passport": "",
            "province": "广西壮族自治区",
            "city": "玉林市",
            "district": "玉州区",
            "address": "广西玉林市玉州区金玉路377号东方巴黎小区8栋一单元1302",
            "express_code": "",
            "express_name": "",
            "express_no": "",
            "pay_name": "微信支付",
            "out_trade_no": "4003122001201607018157064839",
            "ctime": "2016-07-01 00:02:43",
            "mtime": "2016-09-14 15:49:18",
            "order_items": [
                {
                    "item_id": 1622418,
                    "goods_id": 64,
                    "product_id": 57216,
                    "nums": 2,
                    "price": 69,
                    "cost": 38,
                    "amount": 138,
                    "pmt_amount": 0,
                    "final_amount": 138,
                    "name": "膜界神话！韩国 Leaders丽得姿第三代水库面膜10片",
                    "spec_value_name": "10片/盒",
                    "bn": "R0001GH000038",
                    "sku": "R0001GH00003801"
                }
            ]
        }
    ]
}
```

###  单个订单查询接口 (method = singleQueryOrder) ###
#### 业务说明 ####
通过订单编号查询人人平台订单
#### URL ####
[url]/orders/singleQueryOrder
#### 请求参数 ####
|参数名称   |类型 |必填 |描述|
|:------   |:--- |----|:---|
|flow_id|String|是|订单编号。例如：201611171645316465|
#### 返回值 ####
|名称|类型|实例值|默认值|描述|
|---|----|-----|------|----|
|code|Number|0|0|返回状态码|
|description|String|成功/失败||状态说明|
|data|```Orders```|||Json字符串|

#### 返回示例 ####

```
{
    "code": "0",
    "description": "请求处理成功",
    "data": {
        "flow_id": "201608272242326700",
        "type": "SALES",
        "provider_name": "HK World Trade",
        "invoice": "",
        "invoice_type": "general",
        "pay_status": "PAYED",
        "ship_status": "NOT_SHIP",
        "out_status": "WAIT_SELLER_SEND_GOODS",
        "itemnum": 1,
        "mark_text": "",
        "payed": 89,
        "pmt_amount": 0,
        "provider_pmt_amount": 0,
        "ship_fee": 0,
        "total_amount": 89,
        "total_cost": 70,
        "final_amount": 89,
        "memo": "",
        "created": "2016-08-27 22:42:32",
        "payed_time": "2016-08-27 22:42:39",
        "deliver_time": null,
        "consignee_name": "奉华强",
        "consignee_mobile": "13617386250",
        "real_name": "",
        "consignee_passport": "",
        "province": "湖南省",
        "city": "娄底市",
        "district": "新化县",
        "address": "水车镇水车村1组",
        "express_code": "",
        "express_name": "",
        "express_no": "",
        "pay_name": "微信支付",
        "out_trade_no": "4003912001201608272409371436",
        "ctime": "2016-10-13 11:29:55",
        "mtime": "2016-10-13 11:29:55",
        "order_items": [
            {
                "item_id": 2144639,
                "goods_id": 5415,
                "product_id": 23093,
                "nums": 1,
                "price": 89,
                "cost": 70,
                "amount": 89,
                "pmt_amount": 0,
                "final_amount": 89,
                "name": "日本东美堂TBD 308生酵素天然果蔬浓缩酵素排毒60粒",
                "spec_value_name": "数量:60粒/包",
                "bn": "R0001YY000005",
                "sku": "R0001YY00000501"
            }
        ]
    }
}
```


### Orders ###
|名称|类型|描述|
|---|---|---|
|flow_id|String|订单编号|
|type|String|订单类型(SALES销售订单，REPLACE换货订单，REPARATION理赔订单，RE_DELIVERY补发货订单，SECKILLS抢购订单)|
|provider_name|String|供应商名称|
|invoice|String|发票抬头|
|invoice_type|String|发票类型: general-普票，added-增值发票|
|pay_status|String|支付状态(PENDING-待付款,PAYED-已支付,REFUND_PROCESSING-退款处理中,REFUND_SUCCESS-退款成功,PARTIAL_REFUND-部分退款)|
|ship_status|String|发货状态(NOT_SHIP-未发货,SENDING-已发货,DELIVERED-已签收,PARTIAL_RETURN-部分退货, FULL_RETURN-全部退货,PARTIAL_SENDING-部分发货,RETURN_PROCESSING-退货中)|
|out_status|String|对外状态(WAIT_BUYER_PAY-等待买家付款,WAIT_SELLER_CHECK-买家已支付等待平台审核,买家已付款,SELLER_CONSIGNED_PART-卖家部分发货,WAIT_SELLER_SEND_GOODS-等待卖家发货,即:买家已付款,WAIT_BUYER_CONFIRM_GOODS-等待买家确认收货,即:卖家已发货,TRADE_BUYER_SIGNED-买家已签收,TRADE_FINISHED-交易成功,TRADE_CLOSED-付款以后用户退款成功，交易自动关闭,TRADE_CLOSED_BY_RENREM-付款以前，卖家或买家主动关闭交易)|
|itemnum|Number|订单商品数量|
|mark_text|String|客服备注|
|payed|Double|支付金额,格式:0.00|
|pmt_amount|Double|平台优惠金额,格式:0.00|
|provider_pmt_amount|Double|供应商优惠金额,格式:0.00|
|ship_fee|Double|邮费,格式:0.00|
|total_amount|Double|商品总金额,格式:0.00|
|total_cost|Double|供应商结算金额,格式:0.00|
|final_amount|Double|最终金额,格式:0.00|
|memo|String|买家留言|
|created|String|下单时间,请使用ctime获取增量数据,格式:格式：yyyy-MM-dd HH:mm:ss,例如:2016-09-06 00:00:00|
|payed_time|String|支付时间,格式：yyyy-MM-dd HH:mm:ss,例如:2016-09-06 00:00:00,时间为空返回'null'|
|deliver_time|String|发货时间,格式：yyyy-MM-dd HH:mm:ss,例如:2016-09-06 00:00:00|
|consignee_name|String|收货人|
|consignee_mobile|String|收货人手机号|
|real_name|String|真实姓名|
|consignee_passport|String|收货人证件号|
|province|String|省|
|city|String|市|
|district|String|区|
|address|String|详细地址|
|express_code|String|物流公司代码|
|express_name|String|物流公司名称|
|express_no|String|运单号|
|pay_name|String|支付方式名称|
|out_trade_no|String|支付流水号|
|ctime|String|创建时间,格式：yyyy-MM-dd HH:mm:ss,例如:2016-09-06 00:00:00|
|mtime|String|最新改时间,格式：yyyy-MM-dd HH:mm:ss,例如:2016-09-06 00:00:00|
|order_items|```List<OrderItems>```|订单明细信息|

### OrderItems ###
|名称|类型|描述|
|---|---|-----|
|item_id|String|子订单号|
|goods_id|String|商品编号|
|product_id|String|商品规格编号|
|nums|Number|商品数量|
|price|Double|销售商品单价|
|cost|Double|供货商品单价|
|amount|Double|销售商品总价|
|pmt_amount|Double|优惠金额|
|final_amount|Double|最终价格 = 总价格 - 优惠金额|
|name|String|商品名称|
|spec_value_name|String|商品规格名称|
|bn|String|商品编码|
|sku|String|商品条码，SKU|



###  订单拣货接口 (method = pickOrder) ###
#### 业务说明 ####
将订单标记为拣货状态，供应商平台获取订单以后应该将订单标记为拣货状态
#### URL ####
[url]/orders/pickOrder
#### 请求参数 ####
|参数名称   |类型 |必填 |描述|
|:------   |:--- |----|:---|
|flow_id|String|是|订单编号。例如：201611171645316465|
### 返回值 ###
|名称|类型|实例值|默认值|描述|
|---|----|-----|------|----|
|code|Number|0|0|返回状态码|
|description|String|成功/失败||状态说明|

#### 返回示例 ####
```
{
    "code": "0",
    "description": "请求处理成功"
}
```

###  订单发货接口 (method = deliverOrder) ###
#### 业务说明 ####
供应商调用发货接口，在我们平台发货
#### URL ####
[url]/orders/deliverOrder
#### 请求参数 ####
|参数名称   |类型 |必填 |描述|
|:------   |:--- |----|:---|
|flow_id|String|是|订单编号。例如：201611171645316465|
|express_code|String|是|物流公司编号(调用物流接口获取)|
|express_no|String|是|快递单号|
|description|String|否|发货说明|

### 返回值 ###
|名称|类型|实例值|默认值|描述|
|---|----|-----|------|----|
|code|Number|0|0|返回状态码|
|description|String|成功/失败||状态说明|

#### 返回示例 ####
```
{
    "code": "0",
    "description": "请求处理成功"
}
```


### 取消订单查询接口 (method = batchQueryCancelOrder) ###
#### 业务说明 ####
查询顾客取消订单申请
#### URL ####
[url]/orders/batchQueryCancelOrder
#### 请求参数 ####
|参数名称   |类型 |必填 |描述|
|:------   |:--- |----|:---|
|start_time|String|否|查询开始时间，格式：yyyy-MM-dd HH:mm:ss,例如:2016-09-06 00:00:00 |
|end_time|String|否|查询结束时间,格式：yyyy-MM-dd HH:mm:ss 例如:2016-09-06 00:00:00 |
|refund_status|String|否|退款状态:REFUND_WAIT_AGREE(申请退款，待客服/卖家同意),REFUND_SELLER_AGREE(客服/卖家同意退款),REFUND_CLOSED(退款关闭，用户主动取消退款),REFUND_SUCCESS(退款成功，财务已打款),默认:REFUND_WAIT_AGREE|
|page_no|Number|否|页码，取值范围:大于零的整数。例如：10，默认值：1|
|page_size|Number|否|每页记录数，取值范围:1-100的整数，例如:80,默认值：50|
|date_type|Number|否|1按创建时间，2按修改时间。默认：1|
|flow_id|String|否|订单编号。例如：201611171645316465|

### 返回值 ###
|名称|类型|实例值|默认值|描述|
|---|----|-----|------|----|
|code|Number|0|0|返回状态码|
|description|String|成功/失败||状态说明|
|totalCount|Number|20||结果总记录数|
|pageNo|Number|1||当前页数|
|pageSize|Number|100||当前页记录数|
|data|String|List```<RefundOrder>```||Json字符串|

#### 返回结果示例 ####
```
```

### RefundOrder ####
|名称|类型|描述|
|---|----|----|
|refund_flow_id|String|平台退款单号,例如:RF201606021424580205|
|flow_id|String|订单编号。例如：201611171645316465|
|created|String|申请退款时间。格式：yyyy-MM-dd HH:mm:ss 例如:2016-09-06 00:00:00|
|refund_time|String|退款时间。格式：yyyy-MM-dd HH:mm:ss 例如:2016-09-06 00:00:00|
|total_amount|Double|订单总金额,格式:0.00|
|refund_amount|Double|退款金额,格式:0.00|
|refund_status|String|退款状态:REFUND_WAIT_AGREE(申请退款，待客服/卖家同意),REFUND_SELLER_AGREE(客服/卖家同意退款),REFUND_CLOSED(退款关闭，用户主动取消退款),REFUND_SUCCESS(退款成功，财务已打款)|
|ctime|String|创建时间:格式：yyyy-MM-dd HH:mm:ss 例如:2016-09-06 00:00:00|
|mtime|String|修改时间:格式：yyyy-MM-dd HH:mm:ss 例如:2016-09-06 00:00:00|


###  同意取消订单接口 (method = agreeRefundOrder) ###
#### 业务说明 ####
供应商调用发货接口，在我们平台发货
#### URL ####
[url]/orders/agreeRefundOrder
#### 请求参数 ####
|参数名称   |类型 |必填 |描述|
|:------   |:--- |----|:---|
|flow_id|String|是|平台退款单号,例如:RF201606021424580205|

### 返回值 ###
|名称|类型|实例值|默认值|描述|
|---|----|-----|------|----|
|code|Number|0|0|返回状态码|
|description|String|成功/失败||状态说明|

#### 返回示例 ####
```
{
    "code": "0",
    "description": "请求处理成功"
}
```

## 商品 ##
### 商品查询接口 (method = batchQueryGoods) ###
#### 业务说明 ####
查询平台的商品
#### URL ####
[url]/goods/batchQueryGoods
#### 请求参数 ####
|参数名称   |类型 |必填 |描述|
|:------   |:--- |----|:---|
|start_time|String|否|查询开始时间，格式：yyyy-MM-dd HH:mm:ss,例如:2016-09-06 00:00:00 |
|end_time|String|否|查询结束时间,格式：yyyy-MM-dd HH:mm:ss 例如:2016-09-06 00:00:00 |
|page_no|Number|否|页码，取值范围:大于零的整数。例如：10，默认值：1|
|page_size|Number|否|每页记录数，取值范围:1-100的整数，例如:80,默认值：50|
|date_type|Number|否|1按创建时间，2按修改时间。默认：1|
|bn|String|否|商品编码，一个商品包含多个sku|
|sku|String|否|商品SKU|

### 返回值 ###
|名称|类型|实例值|默认值|描述|
|---|----|-----|------|----|
|code|Number|0|0|返回状态码|
|description|String|成功/失败||状态说明|
|totalCount|Number|20||结果总记录数|
|pageNo|Number|1||当前页数|
|pageSize|Number|100||当前页记录数|
|data|String|List```<Items>```||Json字符串|

#### 返回结果示例 ####
```
{
    "code": "0",
    "description": "请求处理成功",
    "totalCount": 2,
    "pageNo": 1,
    "pageSize": 50,
    "data": [
        {
            "goods_id": "117",
            "product_id": "55",
            "title": "【开始抢购25元】韩国The face shop天然草本洗面奶170g",
            "sku_name": "规格:水蜜桃味|深层去黑头",
            "bn": "RA042004",
            "sku": "8806364010684",
            "marketable": "instock",
            "price": 25,
            "cost": 15,
            "nums": 0,
            "frozen_stocks": 0,
            "ctime": "2016-08-19 12:34:00",
            "mtime": "2016-08-19 12:34:00"
        },
        {
            "goods_id": "117",
            "product_id": "58",
            "title": "【开始抢购25元】韩国The face shop天然草本洗面奶170g",
            "sku_name": "规格:绿豆味|消炎抗痘",
            "bn": "RA042004",
            "sku": "8806364010646",
            "marketable": "instock",
            "price": 25,
            "cost": 15,
            "nums": 0,
            "frozen_stocks": 0,
            "ctime": "2016-08-19 12:34:00",
            "mtime": "2016-08-19 12:34:00"
        }
    ]
}
```

### Items ####
|名称|类型|描述|
|---|----|----|
|goods_id|String|平台商品编号(id)|
|product_id|String|规格ID|
|titel|String|商品名称|
|sku_name|String|规格名称|
|bn|String|商品编码|
|sku|String|商品sku|
|marketable|String|上架状态(instock:下架,onsale:出售中)|
|price|Double|商品销售价格|
|cost|Double|商品供货价格|
|nums|Number|实际库存|
|frozen_stocks|Number|冻结库存|
|ctime|String|创建时间，格式：yyyy-MM-dd HH:mm:ss,例如:2016-09-06 00:00:00 |
|mtime|String|修改时间, 格式：yyyy-MM-dd HH:mm:ss,例如:2016-09-06 00:00:00 |


## 库存 ##
### 库存查询接口 (method = batchQueryStock) ###
#### 业务说明 ####
查询商品的库存
#### URL ####
[url]/stocks/batchQueryStock
### 请求参数 ###
|参数名称   |类型 |必填 |描述|
|:------   |:--- |----|:---|
|start_time|String|否|查询开始修改时间，格式：yyyy-MM-dd HH:mm:ss,例如:2016-09-06 00:00:00 |
|end_time|String|否|查询结束修改时间,格式：yyyy-MM-dd HH:mm:ss 例如:2016-09-06 00:00:00 |
|page_no|Number|否|页码，取值范围:大于零的整数。例如：10，默认值：1|
|page_size|Number|否|每页记录数，取值范围:1-100的整数，例如:80,默认值：50|
|bn|String|否|商品编码，一个商品包含多个sku|
|sku|String|否|商品SKU|

### 返回值 ###
|名称|类型|实例值|默认值|描述|
|---|----|-----|------|:----|
|code|Number|0|0|返回状态码|
|description|String|成功/失败||状态说明|
|totalCount|Number|20||结果总记录数|
|pageNo|Number|1||当前页数|
|pageSize|Number|100||当前页记录数|
|data|String|List```<Stocks>```||Json字符串|

#### 返回值示例 ####
```
{
    "code": "0",
    "description": "请求处理成功",
    "totalCount": 2,
    "pageNo": 1,
    "pageSize": 50,
    "data": [
        {
            "goods_id": "117",
            "product_id": "55",
            "bn": "RA042004",
            "sku": "8806364010684",
            "nums": 0,
            "frozen_stocks": 0,
            "marketable": "false"
        },
        {
            "goods_id": "117",
            "product_id": "58",
            "bn": "RA042004",
            "sku": "8806364010646",
            "nums": 0,
            "frozen_stocks": 0,
            "marketable": "false"
        }
    ]
}
```


### Stocks ###
|名称|类型|描述|
|---|---|-----|
|goods_id|String|商品编号|
|product_id|String|商品规格编号|
|bn|String|商品编码|
|sku|String|商品条码，SKU|
|nums|Number|库存|
|frozen_stocks|Number|冻结库存|
|marketable|String|上架状态(ture:上架,false:下架)|

### 库存更新接口 (method = updateStock) ###
#### 业务说明 ####
更新商品的库存
#### URL ####
[url]/stocks/updateStock

### 请求参数
|参数名称   |类型 |必填 |描述|
|:------   |:--- |----|:---|
|sku|String|是|商品SKU|
|nums|Number|是|库存|

### 返回值 ###
|名称|类型|实例值|默认值|描述|
|---|----|-----|------|----|
|code|Number|0|0|返回状态码|
|description|String|成功/失败||状态说明|

#### 返回示例 ####
```
{
    "code": "0",
    "description": "请求处理成功"
}
```
## 状态码说明
|状态码   |描述   |
|---    |-------   |
|0|请求处理成功|
|1| 其他错误|
|2| Content-Type错误 (允许的类型：application/json;charset=UTF-8 或 application/x-www-form-urlencoded;charset=UTF-8)|
|3| 解析请求内容错误|
|4| 缺少请求参数|
|5| 缺少'appid'参数|
|6| 缺少'session_key'参数|
|7| 缺少'method'参数|
|8| 缺少'timestamp'参数|
|9| 缺少'format'参数|
|10| 缺少'v'参数|
|11| 缺少'sign'参数|
|12| 无效的'appid'参数|
|13| 无效的'session_key'参数|
|14| 无效的'method'参数|
|15| 'method'参数不匹配|
|16| 无效的'timestamp'参数|
|17| 'timestamp'参数格式错误|
|18| 无效的'format'参数|
|19| 无效的'v'参数|
|20| 签名错误|
|21| 缺少'start_time'参数|
|22| 缺少'end_time'参数|
|23| 'start_time'参数格式错误|
|24| 'end_time'参数格式错误|
|25| 无效的'page_no'参数|
|26| 无效的'page_size'参数|
|27| 缺少'flow_id'参数|
|28| 无效的'flowId'参数|
|29| 无效的订单'date_type'参数|
|30| 无效的'out_status'参数|
|31|订单不存在|
|32| 订单是已拣货状态|
|33| 订单是已发货状态|
|34| 订单状态不匹配当前操作所要求的订单状态（如，调用发货接口需要订单为待发货状态）|
|35| 缺少'express_no'参数|
|36| 缺少'express_code'参数|
|37| 无效的'express_code'参数|
|38| 无效的商品'date_type'参数|
|39| 缺少'sku'参数|
|40| 缺少'nums'参数|
|41| 无效的'refund_status'参数|