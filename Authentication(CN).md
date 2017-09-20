#### 步骤

1.  获取 API 认证的 apiKey 和 secretKey

    API 认证的申请位置：基本设置 -> 我的 API，点击新增 API Key 即可获得，其中 apiKey 是 KKEX 提供给API用户的访问密钥，secretKey 用于对请求参数签名的私钥。 注意： 请勿向任何人泄露这两个参数，这两个参数关乎账号安全。

2.  生成待签名字符串

    用户提交的参数除 sign 外，都要参与签名。待签名字符串要求按照参数名进行排序（首先比较所有参数名的第一个字母，按 abcd 顺序排列，若遇到相同首字母,则看第二个字母, 以此类推）。
    例如：对于如下的参数进行签名string[] parameters={"api_key=c821db84-6fbd-11e4-a9e3-c86000d26d7c","symbol=btc_cny","type=buy","price=680","amount=1.0"}; 生成待签名字符串为 amount=1.0&api_key=c821db84-6fbd-11e4-a9e3-c86000d26d7c&price=680&symbol=btc_cny&type=buy

3.  MD5签名

    在 MD5 签名时，需要私钥 secretKey 参与签名。将待签名字符串添加私钥参数生成最终待签名字符串，例如：amount=1.0&api_key=c821db84-6fbd-11e4-a9e3-c86000d26d7c&price=680&symbol=btc_cny&type=buy&secret_key=secretKey 注意“&secret_key=secretKey” 为签名必传参数。利用32位MD5算法，对最终待签名字符串进行签名运算，从而得到签名结果字符串(该字符串赋值于参数 sign)，MD5计算结果中字母全部大写。

#### 代码示例

```python
def build_sign(params, secretKey):
    data = sorted(params.items()) + [('secret_key', secretKey)]
    data = urlencode(data)
    return hashlib.md5(data.encode("utf8")).hexdigest().upper()
```
