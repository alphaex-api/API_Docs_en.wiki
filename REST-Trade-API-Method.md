## REST Trade API Method
1. Organize your trading requirements.

2. Submit POST requests.

3. Header must be declared with Content-Type:application/x-www-form-urlencoded`

4. Huobi will process the request and return associated JSON format results.

5. Trade API only supports https requests.

6. apiV3 Submit to https://api.huobi.com/apiv3 

7. Huobi API is similar to form submission

8. MD5 signatures must be lowercased
 
Use UTF-8 encoding When you sign. After MD5 hashing, use two hexadecimal lowercase letters for each byte, from high to low. For example 
```code
md5("Hello, Bitcoin") = d6b6e11652b0c93c4f14cfb84c380541
md5("ABC123abc") = 85716f0702d2d464803e1366a7678d0b
```