#### Steps

1.  Create a new API Key

    To create the key, go to https://kkex.com/manage-api and click 'Add API Key'.
    After set permissions and  whitelist, Just click 'Confirm'.
    Then you will get your new API Key and Secret Key.

2.  serialize request paramters

    All parameters except for "sign" must be signed. The parameters must be re-ordered according to the initials of the parameter name, alphabetically.

    For example:

    ```json
    {
      "api_key": "c821db84-6fbd-11e4-a9e3-c86000d26d7c",
      "symbol": "btc_cny",
      "type": "buy",
      "price": "680",
      "amount": "1.0"
      }
    ```

    The result would be:

        amount=1.0&api_key=c821db84-6fbd-11e4-a9e3-c86000d26d7c&price=680&symbol=btc_cny&type=buy


  3.  MD5

    Add secretKey to the paramters string, the result:

        amount=1.0&api_key=c821db84-6fbd-11e4-a9e3-c86000d26d7c&price=680&symbol=btc_cny&type=buy&secret_key=secretKey

    Use MD5 to sign this string, turn result to uppercase,  then add the result signature to parameters too.

        amount=1.0&api_key=c821db84-6fbd-11e4-a9e3-c86000d26d7c&price=680&symbol=btc_cny&type=buy&secret_key=secretKey&sign=xxxx


#### Code

```python
def build_sign(params, secretKey):
    data = sorted(params.items()) + [('secret_key', secretKey)]
    data = urlencode(data)
    return hashlib.md5(data.encode("utf8")).hexdigest().upper()
```
