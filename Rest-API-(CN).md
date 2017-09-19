#### 产品列表

* 请求地址: /api/v1/products
* 请求方法: GET
* 请求频率: 240 次每分钟
* 返回示例:
```json
{
    "products": [
        {
            "status": "OPEN",
            "min_bid_amount": "0.00000001",
            "code": 79019,
            "base_asset": "BTC",
            "fee_policy": {
                "ask_fee_rate": "0.003",
                "bid_fee_rate": "0.005",
                "fee_type": "hybrid"
            },
            "symbol": "btc2eth",
            "price_scale": 100,
            "min_bid_size": "0.00000001",
            "max_bid_amount": "92233720368.54775807",
            "mark_asset": "ETH",
            "merge": [
                "0.01",
                "0.1",
                "1"
            ],
            "min_ask_size": "0.00000001",
            "min_price": "0.00001",
            "max_ask_size": "92233720368.54775807",
            "max_price": "10000",
            "max_bid_size": "92233720368.54775807"
        },
        {
            "status": "OPEN",
            "min_bid_amount": "0.00000001",
            "code": 48292,
            "base_asset": "BTC",
            "fee_policy": {
                "ask_fee_rate": "0.003",
                "bid_fee_rate": "0.005",
                "fee_type": "hybrid"
            },
            "symbol": "btc2bcc",
            "price_scale": 100,
            "min_bid_size": "0.0001",
            "max_bid_amount": "92233720368.54775807",
            "mark_asset": "BCC",
            "merge": [
                "0.01",
                "0.1",
                "1"
            ],
            "min_ask_size": "0.0001",
            "min_price": "0.00001",
            "max_ask_size": "922337203685477.5807",
            "max_price": "10000",
            "max_bid_size": "922337203685477.5807"
        }
    ],
    "result": true
}
```

字段 | 释义
--- | ---
status      |    产品状态
code    |   产品代码
base_asset  |    用于购买的资产类型
price_scale |   用于 kline 绘图，决定默认的深度 merge
mark_asset  |    用于卖出的资产类型
max_bid_amount  |    单笔市价买单最大量
min_bid_amount  |    单笔市价买单最小量
max_ask_size    |      单笔限价买单最大量
min_ask_size    |      单笔限价买单最大量
max_bid_size    |      单笔限价卖单最大量
min_bid_size    |      单笔限价卖单最大量
symbol  |    用于后续所有 API 请求
merge   | 产品的默认 depth merge 精度
fee_policy  |  收费策略信息
ask_fee_rate  |  卖方费率
bid_fee_rate  |  买方费率
fee_type  |  收费策略, ask(按 base_asset 资产收费)/bid(按 ask_asset 资产收费)/hybrid(按交易各方入帐资产收费)

#### 资产列表
* 请求地址: /api/v1/assets
* 请求方法: GET
* 请求频率: 240 次每分钟
* 返回示例:
```json
{
    "result": true,
    "assets": [
        "ETH",
        "BTC",
        "BCC"
    ]
}
```

#### 批量行情
* 请求地址: /api/v1/tickers
* 请求方法: GET
* 请求频率: 240 次每分钟
* 请求参数:

参数名 | 必填 | 类型 | 释义
--- | --- | --- | ---
symbols | 是 | 字符串 | 以逗号分隔的产品名称列表

* 返回示例:
```json
{
    "date": 1504767477,
    "tickers": [
        {
            "btc2bcc": {
                "sell": "0",
                "buy": "0",
                "last": "0.65660490",
                "vol": "207.0000",
                "high": "0.79195392",
                "low": "0.42496241",
                "open": "0.54842505"
            }
        },
        {
            "btc2eth": {
                "sell": "0",
                "buy": "0",
                "last": "0",
                "vol": "0",
                "high": "0",
                "low": "0",
                "open": "0"
            }
        }
    ],
    "result": true
}
```

#### 行情
* 请求地址: /api/v1/ticker
* 请求方法: GET
* 请求频率: 240 次每分钟
* 请求参数:

参数名 | 必填 | 类型 | 释义
--- | --- | --- | ---
symbol | 是 | 字符串 | 产品名称

* 返回示例:
```json
{
    "date": 1504767505,
    "ticker": {
        "sell": "0",
        "buy": "0",
        "last": "0.65660490",
        "vol": "207.0000",
        "high": "0.79195392",
        "low": "0.42496241",
        "open": "0.54842505"
    },
    "result": true
}
```

字段 | 释义
--- | ---
sell  |  卖一价
buy  |  买一价
last  |  最新成交价
low | 最低价
vol  |  成交量(最近的24小时)
high  |  最高价
open  |  开盘价

#### 市场深度
* 请求地址: /api/v1/depth
* 请求方法: GET
* 请求频率: 240 次每分钟
* 请求参数:

参数名 | 必填 | 类型 | 释义
--- | --- | --- | ---
symbol  | 是  |  字符串 |  产品名称
size  |  否(默认 5) |  整型  |  结果数目(1-200)
merge | 否(默认 1/price_scale) | 整型 | 合并精度

* 返回示例：
```json
{
    "bids": [
        [
            "0.424",
            "3.0000"
        ],
        [
            "0.375",
            "9.0000"
        ],
        [
            "0.359",
            "12.0000"
        ]
    ],
    "result": true,
    "asks": [
        [
            "0.616",
            "13.0000"
        ],
        [
            "0.656",
            "10.0000"
        ],
        [
            "0.659",
            "13.0000"
        ]
    ]
}
```

#### order book
* 请求地址: /api/v1/orderbook
同 /api/v1/depth

#### 最新交易信息
* 请求地址: /api/v1/trades
* 请求方法： GET
* 请求频率: 240 次每分钟
* 请求参数:

参数名 | 必填 | 类型 | 释义
--- | --- | --- | ---
symbol  | 是  |  字符串 |  产品名称

* 返回示例:
```json
[
    {
        "price": "0.61610592",
        "date_ms": "1504683365870",
        "tid": "182",
        "amount": "13.0000",
        "date": "1504683366",
        "type": "sell"
    },
    {
        "price": "0.71254849",
        "date_ms": "1504683364840",
        "tid": "181",
        "amount": "8.0000",
        "date": "1504683365",
        "type": "sell"
    }
]
```

字段 | 释义
--- | ---
price  |  交易价格
date_ms  |  交易时间(ms)
tid  |  交易生成ID
amount  |  交易数量
date  |  交易时间
type  |  buy/sell

#### K线图数据
* 请求地址: /api/v1/kline
* 请求方法: GET
* 请求频率: 240 次每分钟
* 请求参数:

参数名 | 必填 | 类型 | 释义
--- | --- | --- | ---
symbol  | 是  |  字符串 |  产品名称
type  |  是 |  字符串 |  1min,5min,15min,30min,1hour,4hour,12hour,1day,1week,1month
size  |  否(默认 1) |  整型 |  获取数据的条目
since  |  否(默认当前时间) |  长整型 |  时间戳，返回该时间戳以后的数据

* 返回示例
```json
[
    [
        "1503386472040",
        "1.03434930",
        "1.03434930",
        "0.16706512",
        "0.60102752",
        "0.00000727"
    ]
]
```

字段(按顺序) | 释义
--- | ---
1  |  时间戳
2  |  开
3  |  高
4  |  低
5  |  收
6  |  交易量

#### 用户详情
* 请求地址: /api/v1/profile
* 请求方法: POST
* 请求频率: 240 次每分钟
* 请求参数:


参数名 | 必填 | 类型 | 释义
--- | --- | --- | ---
api_key  | 是  | 字符串  |  用户申请的apiKey
sign  |  是 |  字符串 |  请求参数的签名

* 返回示例:
```json
{
    "profile": {
        "username": "test",
        "pusher_channel": "bx_b16c9776359a453da8ac0673c6f0afbb",
        "user_id": 1,
        "identification_info": {
            "idcard": {
                "verified": true,
                "card_number": "120934718965120",
                "real_name": "haha"
            },
            "bankcard": {
                "verified": true,
                "card_number": "12307140718"
            },
            "passport": {
                "verified": false
            },
            "face": {
                "verified": true
            }
        },
        "avatar_url": "http://127.0.0.1:9999/res/user_profile_default2.png",
        "fullname": ""
    },
    "result": true
}
```

字段 | 释义
--- | ---
username  |  用户名
pusher_channel | websocket 推送通道名称
user_id  |  用户 id
identification_info  |  用户实名认证信息
idcard  |  身份证信息
bankcard  |  银行卡信息
passport  |  护照信息
face  |  面部识别信息
verified  |  认证通过与否
avatar_url  |  用户头像
fullname  |  用户全名

#### 用户资产信息
* 请求地址: /api/v1/userinfo
* 请求方法: POST
* 请求频率: 240 次每分钟
* 请求参数:

参数名 | 必填 | 类型 | 释义
--- | --- | --- | ---
api_key  | 是  | 字符串  |  用户申请的apiKey
sign  |  是 |  字符串 |  请求参数的签名

* 返回示例:
```json
{
    "info": {
        "funds": {
            "freezed": {
                "ETH": "0",
                "BCC": "145",
                "BTC": "25.65323311",
                "CNY": "0.00"
            },
            "free": {
                "ETH": "1000",
                "BCC": "838",
                "BTC": "972.87120380",
                "CNY": "0.00"
            }
        }
    },
    "result": true
}
```

字段 | 释义
--- | ---
freezed  |  冻结资产信息
free  |  可用资产信息

#### 下单交易
* 请求地址: /api/v1/trade
* 请求方法: POST
* 请求频率: 240 次每分钟
* 请求参数:

参数名 | 必填 | 类型 | 释义
--- | --- | --- | ---
api_key  | 是  | 字符串  |  用户申请的apiKey
sign  |  是 |  字符串 |  请求参数的签名
symbol  | 是  |  字符串 |  产品名称
type | 是 | 字符串 | 订单类型 buy: 限价买入 sell: 限价卖出 buy_market: 市价买入 sell_market: 市价卖出
price | (对于限价单与市价买入必填) | 字符串 | 限价单：下单价格，市价购买：支付总金额
amount | (对于限价单与市价卖出必填) | 字符串 | 下单数量

* 返回示例
```json
{
    "order_id": 204,
    "result": true
}
```

字段 | 释义
--- | ---
order_id | 所下订单的 id

#### 历史交易信息
* 请求地址: /api/v1/trade_history
* 请求方法: POST
* 请求频率: 240 次每分钟
* 请求参数:

参数名 | 必填 | 类型 | 释义
--- | --- | --- | ---
api_key  | 是  | 字符串  |  用户申请的apiKey
sign  |  是 |  字符串 |  请求参数的签名
symbol  | 是  |  字符串 |  产品名称
since   | 否  | 字符串  | 交易ID 从某一tid开始访问600条数据

* 返回示例:
```json
[
    {
        "price": "0.38682057",
        "date_ms": "1503474730680",
        "tid": "92",
        "amount": "7.000000",
        "date": "1503474731",
        "type": "sell"
    },
    {
        "price": "0.38682057",
        "date_ms": "1503474730300",
        "tid": "91",
        "amount": "7.000000",
        "date": "1503474730",
        "type": "sell"
    },
    {
        "price": "0.45962291",
        "date_ms": "1503474730100",
        "tid": "90",
        "amount": "1.000000",
        "date": "1503474730",
        "type": "buy"
    }
]
```

字段 | 释义
--- | ---
price | 交易价格
date_ms |  交易时间(ms)
amount  |  交易数量
date  |  交易时间
tid  |  交易生成ID
type  |  buy/sell

#### 批量下单
* 请求地址: /api/v1/batch_trade
* 请求方法: POST
* 请求频率: 240 次每分钟
* 请求参数:

参数名 | 必填 | 类型 | 释义
--- | --- | --- | ---
api_key  | 是  | 字符串  |  用户申请的apiKey
sign  |  是 |  字符串 |  请求参数的签名
symbol  | 是  |  字符串 |  产品名称
orders_data | 是 | 字符串 | 下单信息列表，例如 [{"price": 3, "type": "sell", "amount": 5}, {"price": 3, "type": "buy", "amount": 3}]

* 返回示例(按下单顺序)
```json
{
    "result": true,
    "order_info": [
        {
            "order_id": 207
        },
        {
            "order_id": 208
        }
    ]
}
```

#### 撤销订单
* 请求地址: /api/v1/cancel_order
* 请求方法: POST
* 请求频率: 240 次每分钟
* 请求参数:

参数名 | 必填 | 类型 | 释义
--- | --- | --- | ---
api_key  | 是  | 字符串  |  用户申请的apiKey
sign  |  是 |  字符串 |  请求参数的签名
symbol  | 是  |  字符串 |  产品名称
order_id  | 是 | 字符串 | 要撤销的订单 id ，可以使用逗号作为分隔来同时撤销同个订单， 如 '123,387'

* 返回示例:

```json

{
    "order_id": 213,
    "result": true
}
{
    "result": true,
    "success": "25,27",
    "error": "23,21"
}
  ```
单订单时返回 order_id；多订单时返回 success 为成功撤销的订单列表，error 为失败的列表

#### 撤销所有订单
* 请求地址: /api/v1/cancel_all_orders
* 请求方法: POST
* 请求频率: 240 次每分钟
* 请求参数:

参数名 | 必填 | 类型 | 释义
--- | --- | --- | ---
api_key  | 是  | 字符串  |  用户申请的apiKey
sign  |  是 |  字符串 |  请求参数的签名
symbol  | 是  |  字符串 |  产品名称

* 返回示例:

```json

{
    "result": true
}
  ```

#### 订单详情
* 请求地址: /api/v1/order_info
* 请求方法: POST
* 请求频率: 240 次每分钟
* 请求参数:

参数名 | 必填 | 类型 | 释义
--- | --- | --- | ---
api_key  | 是  | 字符串  |  用户申请的apiKey
sign  |  是 |  字符串 |  请求参数的签名
symbol  | 是  |  字符串 |  产品名称

* 返回示例:
```json
{
    "result": true,
    "order": {
        "status": 2,
        "source": "NORMAL",
        "amount": "8.00000000",
        "create_date": 1504085481624,
        "avg_price": "0.00000000",
        "order_id": "5",
        "price": "0.75163781",
        "type": "buy",
        "symbol": "btc2bcc",
        "deal_amount": "8.00000000"
    }
}
```

字段 | 释义
--- | ---
status  |  -1:已撤销  0:未成交  1:部分成交  2:完全成交 4:撤单处理中
source  |  订单请求来源， NORMAL: 正常下单 API: 通过 API 下单 POLICY: 策略下单
amount  |  委托数量
create_date | 委托时间
avg_price  |  平均成交价
order_id  |  订单ID
price  |  委托价格
type  |  buy:限价买入 sell:限价卖出 buy_market:市价买入 sell_market:市价卖出
symbol  |  产品名称
deal_amount  |  成交数量

#### 批量获取订单详情
* 请求地址: /api/v1/orders_info
* 请求方法: POST
* 请求频率: 240 次每分钟
* 请求参数:

参数名 | 必填 | 类型 | 释义
--- | --- | --- | ---
api_key  | 是  | 字符串  |  用户申请的apiKey
sign  |  是 |  字符串 |  请求参数的签名
symbol  | 是  |  字符串 |  产品名称
order_id  | 是 | 字符串 | 订单列表，以逗号分隔 "5,4,3"

* 返回示例:
```json
{
    "result": true,
    "orders": [
        {
            "status": 2,
            "source": "NORMAL",
            "amount": "8.00000000",
            "create_date": 1504085481624,
            "avg_price": "0.00000000",
            "order_id": "5",
            "price": "0.75163781",
            "type": "buy",
            "symbol": "btc2bcc",
            "deal_amount": "8.00000000"
        },
    ]
}
```

字段 | 释义
--- | ---
status  |  -1:已撤销  0:未成交  1:部分成交  2:完全成交 4:撤单处理中
source  |  订单请求来源， NORMAL: 正常下单 API: 通过 API 下单 POLICY: 策略下单
amount  |  委托数量
create_date | 委托时间
avg_price  |  平均成交价
order_id  |  订单ID
price  |  委托价格
type  |  buy:限价买入 sell:限价卖出 buy_market:市价买入 sell_market:市价卖出
symbol  |  产品名称
deal_amount  |  成交数量

#### 查询历史订单
* 请求地址: /api/v1/order_history
* 请求方法: POST
* 请求频率: 240 次每分钟
* 请求参数:

参数名 | 必填 | 类型 | 释义
--- | --- | --- | ---
api_key  | 是  | 字符串  |  用户申请的apiKey
sign  |  是 |  字符串 |  请求参数的签名
symbol  | 是  |  字符串 |  产品名称
status  | 是 | 整型 | 0 未完成, 1 已完成
current_page  | 否(默认 1) | 整型 | 请求结果页号码，订单按从新到旧的顺序排列
page_length   | 否(默认 20) | 整型 | 请求结果每页数量

* 返回示例:
```json
{
    "total": 24,
    "page_length": 2,
    "result": true,
    "orders": [
        {
            "status": 0,
            "source": "NORMAL",
            "amount": "9.00000000",
            "create_date": 1504085507251,
            "avg_price": "0.00000000",
            "order_id": "25",
            "price": "0.80102141",
            "type": "buy",
            "symbol": "btc2bcc",
            "deal_amount": "0.00000000"
        },
    ],
    "current_page": 3
}
```

字段 | 释义
--- | ---
status  |  -1:已撤销  0:未成交  1:部分成交  2:完全成交 4:撤单处理中
source  |  订单请求来源， NORMAL: 正常下单 API: 通过 API 下单 POLICY: 策略下单
amount  |  委托数量
create_date | 委托时间
avg_price  |  平均成交价
order_id  |  订单ID
price  |  委托价格
type  |  buy:限价买入 sell:限价卖出 buy_market:市价买入 sell_market:市价卖出
symbol  |  产品名称
deal_amount  |  成交数量

#### 获取平台资产兑换汇率
* 请求地址: /api/v1/exchange_rate
* 请求方法: GET
* 请求频率: 240 次每分钟
* 请求参数:

参数名 | 必填 | 类型 | 释义
--- | --- | --- | ---
base  |  否(默认 cny) | 字符串  |  cny: 人民币 usd: 美元

* 返回示例
```json
{
    "result": true,
    "rates": {
          "BTC": "28000.00",
          "BCC": "...",
    }
}
```
