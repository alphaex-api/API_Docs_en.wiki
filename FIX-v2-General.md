##General Information of Huobi FIX API 
###Brief on FIX Protocol
The Financial Information Exchange("FIX") Protocol is a series of messaging specifications for the electronic communication of financial data, including trade-related messages. It is a globally accepted standard of messaging specifications developed through the collaboration of banks, brokers, exchanges , institutional investors, and information technology providers from around the world. It provides SSL-encrypted data stream and ensures reliable and swift transmission mechanism for all users. The current version of Huobi FIX Protocol is V4.4.
###Data format of Huobi FIX
Huobi uses the standard header and trailer structure for all messages: Header + Body + trailer
Each message is marked by = and separated by "<>". Excluded some of the special specifications, all messages are sorted by random order and ended with "|".

```
8=FIX.4.4|9=144|35=V|34=2|49=234abcxyzc|52=20140411-13:49:41.295|56=EXCHANGE|262=md1397224181279| 263=1|264=100|146=1|55=BTC/CNY|267=6|269=4|269=5|269=7|269=8|269=9|269=B|10=249|
```