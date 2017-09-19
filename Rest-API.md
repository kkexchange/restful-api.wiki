#### Products List

* URI: /api/v1/products
* Method: GET
* Rate Limit: 240/m
* Response Example:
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

Column | Description
--- | ---
status      |    product status
code    |   product code
base_asset  |    bid asset
price_scale |   used in kline, default merge is based on this value
mark_asset  |    ask asset
max_bid_amount  |    maximum bid amount per market buy order
min_bid_amount  |    minimum bid amount per market buy order
max_ask_size    |      maximum ask size per limit buy order
min_ask_size    |      minimum ask size per limit buy order
max_bid_size    |      maximum bid size per limit sell order
min_bid_size    |      maximum bid size per limit sell order
symbol  |    a symbol stands for this product, used in apis below
merge   |   default merge for depth api
fee_policy  |  fee policy information
ask_fee_rate  |  fee rate for ask side
bid_fee_rate  |  fee rate for bid side
fee_type  |  fee type, ask(charged in ask asset)/bid(charged in bid asset)/hybrid(charged in gained asset of transaction)

#### Assets List
* URI: /api/v1/assets
* Method: GET
* Rate Limit: 240/m
* Response Example:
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

#### Batch Tickers
* URI: /api/v1/tickers
* Method: GET
* Rate Limit: 240/m
* Parameters:

Name | Optional | Type | Description
--- | --- | --- | ---
symbols | No | String | product names separated by comma

* Response Example:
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

#### Ticker
* URI: /api/v1/ticker
* Method: GET
* Rate Limit: 240/m
* Parameters:

Nmae | Optional | Type | Description
--- | --- | --- | ---
symbol | No | String | product name

* Response Example:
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

Column | Description
--- | ---
sell  |  best ask
buy  |  best bid
last  |  last price
low |   lowest price
vol  |  volume (in the last rolling 24 hours)
high  |  highest price
open  |  open price

#### Market Depth
* URI: /api/v1/depth
* Method: GET
* Rate Limit: 240/m
* Parameters:

Name | Optional | Type | Description
--- | --- | --- | ---
symbol  | No |  String |  product name
size  |  Yes(default 5) |  Integer  |  Number of result(1-200)
merge | Yes(default 1/price_scale) | Integer | merge

* Response Example：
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

#### Order Book
* URI: /api/v1/orderbook
Same with /api/v1/depth

#### Recent Trade
* URI: /api/v1/trades
* Method： GET
* Rate Limit: 240/m
* Parameters:

Name | Optional | Type | Description
--- | --- | --- | ---
symbol  | No  |  String |  Product Name

* Response Example:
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

Column | Description
--- | ---
price  |  transaction price
date_ms  |  transaction time in milliseconds
tid  |  transaction ID
amount  |  transaction amount
date  |  transaction time
type  |  buy/sell

#### Kline
* URI: /api/v1/kline
* Method: GET
* Rate Limit: 240/m
* Parameters:

Name | Optional | Type | Description
--- | --- | --- | ---
symbol  | No  |  String |  Product Name
type  |  No |  String |  1min,5min,15min,30min,1hour,4hour,12hour,1day,1week,1month
size  |  Yes(1 by default) |  Integer |  Number of kline data
since  |  Yes(current time by default) |  Long Integer |  timestamp, data produced since then will be returned

* Response Example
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

Column(in order) | Description
--- | ---
1  |  timestamp
2  |  open
3  |  high 
4  |  low
5  |  close
6  |  transaction volume

#### User Profile
* URI: /api/v1/profile
* Method: POST
* Rate Limit: 240/m
* Parameters:


Name | Optional | Type | Description
--- | --- | --- | ---
api_key  | No  | String  |  apiKey
sign  |  No |  String |  signature of request parameters

* Response Example:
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

Column | Description
--- | ---
username  |  user name
pusher_channel | websocket channel name
user_id  |  user id
identification_info  |  identification info
idcard  |  id card info
bankcard  |  bank card info
passport  |  passport info
face  |  face detaction info
verified  |  id verified or not
avatar_url  |  user avatar url
fullname  |  full name

#### User Asset
* URI: /api/v1/userinfo
* Method: POST
* Rate Limit: 240/m
* Parameters:

Nmae | Optional | Type | Description
--- | --- | --- | ---
api_key  | No  | String  |  apiKey
sign  |  No |  String |  signature of request parameters

* Response Example:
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

Column | Description
--- | ---
freezed  |  freezed asset volume
free  |  free asset volume

#### Make An Order
* URI: /api/v1/trade
* Method: POST
* Rate Limit: 240/m
* Parameters:

Name | Optional | Type | Description
--- | --- | --- | ---
api_key  | No  | String  |  apiKey
sign  |  No |  String |  signature of request parameters
symbol  | No  |  String |  product name
type | No | String | order type buy: limit buy sell: limit sell buy_market: market buy sell_market: market sell
price | No for Limit Order and Market Buy Order | String | Limit: order price, Market: bid amount
amount | No for Limit Order and Market Sell Order | String | amount

* Response Example
```json
{
    "order_id": 204,
    "result": true
}
```

Column | Description
--- | ---
order_id | order id

#### Trade History
* URI: /api/v1/trade_history
* Method: POST
* Rate Limit: 240/m
* Parameters:

Name | Optional | Type | Description
--- | --- | --- | ---
api_key  | No  | String  |  apiKey
sign  |  No |  String |  signature of request parameters
symbol  | No  |  String |  product name
since   | Yes  | String  | transaction id, 600 records returned since 'since'

* Response Example:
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

Column | Description
--- | ---
price | transaction price
date_ms |  transaction time in milliseconds
amount  |  transaction amount
date  |  transaction time
tid  |  transaction id
type  |  buy/sell

#### Batch Order
* URI: /api/v1/batch_trade
* Method: POST
* Rate Limit: 240/m
* Parameters:

Name | Optional | Type | Description
--- | --- | --- | ---
api_key  | No  | String  |  apiKey
sign  |  No |  String |  signature of request parameters
symbol  | No  |  String |  product name
orders_data | No | String | batch orders data [{"price": 3, "type": "sell", "amount": 5}, {"price": 3, "type": "buy", "amount": 3}]

* Response Example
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

#### Cancel Order
* URI: /api/v1/cancel_order
* Method: POST
* Rate Limit: 240/m
* Parameters:

Name | Optional | Type | Description
--- | --- | --- | ---
api_key  | No  | String  |  apiKey
sign  |  No |  String |  signature of request parameters
symbol  | No  |  String |  product name
order_id  | No | String | order id to cancel, multi orders are allowed with order ids separated by comma

* Response Example:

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
order_id returned for single order cancelation;
for multiple orders: success contains orders successfully canceled and error contains orders fail to cancel

#### Cancel All Order
* URI: /api/v1/cancel_all_orders
* Method: POST
* Rate Limit: 240/m
* Parameters:

Name | Optional | Type | Description
--- | --- | --- | ---
api_key  | No  | String  |  apiKey
sign  |  No |  String |  signature of request parameters
symbol  | No  |  String |  product name

* Response Example:

```json

{
    "result": true
}
  ```

#### Order Info
* URI: /api/v1/order_info
* Method: POST
* Rate Limit: 240/m
* Parameters:

Name | Optional | Type | Description
--- | --- | --- | ---
api_key  | No  | String  |  apiKey
sign  |  No |  String |  signature of request parameters
symbol  | No  |  String |  product name

* Response Example:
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

Column | Description
--- | ---
status  |  -1:canceled  0:not filled  1:partially filled  2:fully filled 4:canceling
source  |  source of order NORMAL: requested with user session API: requested with secret key POLICY: requested by policy
amount  |  order amount
create_date | created tiem
avg_price  |  average dealed price
order_id  |  order id
price  |  order price
type  |  buy:limit buy sell:limit sell buy_market:market buy sell_market:market sell
symbol  |  product name
deal_amount  |  deal amount

#### Orders Info
* URI: /api/v1/orders_info
* Method: POST
* Rate Limit: 240/m
* Parameters:

Name | Optional | Type | Description
--- | --- | --- | ---
api_key  | No  | String  |  apiKey
sign  |  No |  String |  signature of request parameters
symbol  | No  |  String |  product name
order_id  | No | String | order ids separated by comma "5,4,3"

* Response Example:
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

Column | Description
--- | ---
status  |  -1:canceled  0:not filled  1:partially filled  2:fully filled 4:canceling
source  |  source of order NORMAL: requested with user session API: requested with secret key POLICY: requested by policy
amount  |  order amount
create_date | created tiem
avg_price  |  average dealed price
order_id  |  order id
price  |  order price
type  |  buy:limit buy sell:limit sell buy_market:market buy sell_market:market sell
symbol  |  product name
deal_amount  |  deal amount


#### Order History
* URI: /api/v1/order_history
* Method: POST
* Rate Limit: 240/m
* Parameters:

Name | Optional | Type | Description
--- | --- | --- | ---
api_key  | No  | String  |  apiKey
sign  |  No |  String |  signature of request parameters
symbol  | No  |  String |  product name
status  | No | Integer | 0 no filled, 1 filled
current_page  | Yes(default 1) | Integer | page number of results
page_length   | Yes(default 20) | Integer | number of results in each page

* Response Example:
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

Column | Description
--- | ---
status  |  -1:canceled  0:not filled  1:partially filled  2:fully filled 4:canceling
source  |  source of order NORMAL: requested with user session API: requested with secret key POLICY: requested by policy
amount  |  order amount
create_date | created tiem
avg_price  |  average dealed price
order_id  |  order id
price  |  order price
type  |  buy:limit buy sell:limit sell buy_market:market buy sell_market:market sell
symbol  |  product name
deal_amount  |  deal amount

#### Exchange Rate
* URI: /api/v1/exchange_rate
* Method: GET
* Rate Limit: 240/m
* Parameters:

Name | Optional | Type | Description
--- | --- | --- | ---
base  |  Yes(default cny) | String  |  cny/usd

* Response Example
```json
{
    "result": true,
    "rates": {
          "BTC": "28000.00",
          "BCC": "...",
    }
}
```
