## REST Trade API Method
1. Organize your trading requirements

2. Submit POST requests.

3. Header must be declared with Content-Type:application/x-www-form-urlencoded`

4. Huobi.com will process the request and return the corresponding JSON format results.处理请求，并返回相应的JSON格式结果。

5. Trade API only supports https requests.

6. apiV3 Submit to https://api.huobi.com/apiv3 

7. 火币网API类似表单提交

8. MD5 signatures must be lowercased
 
签名时的字符一律采用UTF-8编码。MD5散列后每个byte采用两个16进制小写字母高位在前低位在后表示。如 
```code
md5("比特币你好") = d6b6e11652b0c93c4f14cfb84c380541
md5("ABC123abc") = 85716f0702d2d464803e1366a7678d0b
```