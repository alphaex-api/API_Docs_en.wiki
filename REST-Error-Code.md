## Error Code
`When sign is generated, the parameters of the encryption are sorted according to A-Z`

All API method call will return JSON format of the associated error when the request is failed or you encounter an unknown error.

<table class="table table-bordered">
    <thead>
    <tr>
        <th>code</th>
        <th>msg/message</th>
    </tr>
    </thead>
    <tbody>
    <tr>
        <th>1</th>
        <td>Server is too busy</td>
    </tr>
    <tr>
        <th>2</th>
        <td>Insufficient RMB</td>
    </tr>
    <tr>
        <th>5</th>
        <td>Account is locked</td>
    </tr>
    <tr>
        <th>6</th>
        <td>Unable to operate full system list</td>
    </tr>
    <tr>
        <th>7</th>
        <td>Abnormal assets, please contact customer service</td>
    </tr>
    <tr>
        <th>8</th>
        <td>User does not exists</td>
    </tr>
    <tr>
        <th>9</th>
        <td>Insufficient US dollars</td>
    </tr>
    <tr>
        <th>10</th>
        <td>Insufficient Bitcoin</td>
    </tr>
    <tr>
	    <th>11</th>
	    <td>Insufficient Litecoin</td>
    </tr>
    <tr>
        <th>26</th>
        <td>The entrust does not exists</td>
    </tr>
    <tr>
        <th>34</th>
        <td>Asset is locked, unable to trade</td>
    </tr>
    <tr>
        <th>38</th>
        <td>Cancellation of entrust is failed</td>
    </tr>
    <tr>
        <th>39</th>
        <td>Unable to modify market price order</td>
    </tr>
    <tr>
        <th>40</th>
        <td>Unable to cancel market price order</td>
    </tr>
    <tr>
        <th>41</th>
        <td>The entrust has ended, can not be canceled or modified</td>
    </tr>
    <tr>
        <th>42</th>
        <td>The entrust has been canceled, can not be canceled or modified<</td>
    </tr>
    <tr>
        <th>43</th>
        <td>The entrust has finished all transactions, can not be canceled or modified</td>
    </tr>
    <tr>
        <th>48</th>
        <td>Purchase amount can not be less than 1 yuan</td>
    </tr>
    <tr>
        <th>50</th>
        <td>Purchase price of Litecoin can not be higher than 110% of Present price</td>
    </tr>
    <tr>
        <th>52</th>
        <td>Bitcoin transactions can not be less than 0.001</td>
    </tr>
    <tr>
        <th>53</th>
        <td>Litecoin transactions can not be less than 0.01</td>
    </tr>
    <tr>
        <th>54</th>
        <td>Selling price of Litecoin can not be lower than 90% of Present price</td>
    </tr>
    <tr>
        <th>55</th>
        <td>Purchase price of Bitcoin can not be higher than 110% of Present price</td>
    </tr>
    <tr>
        <th>56</th>
        <td>Selling price of Bitcoin can not be lower than 90% of Present price</td>
    </tr>
    <tr>
        <th>58</th>
        <td>Purchase price can not be higher than 105% of Present price/td>
    </tr>
    <tr>
        <th>59</th>
        <td>Selling price can not be lower than 95% of Present price</td>
    </tr>
    <tr>
        <th>61</th>
        <td>Request is missing necessary parameters</td>
    </tr>
    <tr>
        <th>63</th>
        <td>request parameter is not correct</td>
    </tr>
    <tr>
        <th>64</th>
        <td>Invalid request</td>
    </tr>
    <tr>
        <th>65</th>
        <td>Invalid method</td>
    </tr>
    <tr>
        <th>67</th>
        <td>Private key verification is failed</td>
    </tr>
    <tr>
        <th>68</th>
        <td>Invalid price</td>
    </tr>
    <tr>
        <th>69</th>
        <td>Invalid number</td>
    </tr>
    <tr>
        <th>70</th>
        <td>Invalid request time</td>
    </tr>
    <tr>
        <th>71</th>
        <td>Too many times of request</td>
    </tr>
    <tr>
        <th>72</th>
        <td>Invalid order type</td>
    </tr>
    <tr>
        <th>73</th>
        <td>Invalid transaction type</td>
    </tr>
    <tr>
        <th>74</th>
        <td>Request information is not supported</td>
    </tr>
    <tr>
        <th>76</th>
        <td>Invalid asset type</td>
    </tr>
    <tr>
        <th>77</th>
        <td>Account type does not match the type and currency</td>
    </tr>
    <tr>
        <th>78</th>
        <td>Invalid trading market</td>
    </tr>
    <tr>
        <th>87</th>
        <td>Trading volume is less than 0.1 BTC, the purchase price can not be 1% higher than the market price<</td>
    </tr>
    <tr>
        <th>88</th>
        <td>Trading volume is less than 0.1 BTC, the selling price can not be 1% lower than the market price</td>
    </tr>
    <tr>
        <th>89</th>
        <td>Trading volume is less than 0.1 LTC, the purchase price can not be 1% higher than the market price</td>
    </tr>
    <tr>
        <th>90</th>
        <td>Trading volume is less than 0.1 LTC, the selling price can not be 1% lower than the market price</td>
    </tr>
    <tr>
        <th>91</th>
        <td>Invalid currency type</td>
    </tr>
    <tr>
        <th>94</th>
        <td>Password is wrong {0} times, account will be frozen for 24 hours if password is wrong for continuing 5 times, please try again</td>
    </tr>
    <tr>
        <th>95</th>
        <td>Password is wrong more than 5 times, account has been frozen for 24 hours</td>
    </tr>
    <tr>
        <th>97</th>
        <td>Please enter password</td>
    </tr>
    <tr>
        <th>107</th>
        <td>User defined order number already exists</td>
    </tr>
    <tr>
        <th>110</th>
        <td>Transaction price of limit price order can not be more than 2 decimal places</td>
    </tr>
    <tr>
        <th>111</th>
        <td>Trading volume of limit price order can not be more than 4 decimal places</td>
    </tr>
    <tr>
        <th>112</th>
        <td>Purchase amount of market price order can not be more than 2 decimal places</td>
    </tr>
    <tr>
        <th>113</th>
        <td>Selling volume of market price order can not be more than 4 decimal places</td>
    </tr>
    <tr>
        <th>114</th>
        <td>Trading price can not be more than 100 thousand yuan</td>
    </tr>
    <tr>
        <th>118</th>
        <td>Submit order fails</td>
    </tr>
    <tr>
        <th>119</th>
        <td>Bitcoin transactions can not be more than one thousand</td>
    </tr>
    <tr>
        <th>120</th>
        <td>Purchase price of market price order can not be more than 100 thousand dollars</td>
    </tr>
    <tr>
        <th>122</th>
        <td>Bitcoin transaction price of limit price order can not be less than 0.01</td>
    </tr>
    <tr>
        <th>123</th>
        <td>Litecoin transaction price of limit price order can not be less than 0.01</td>
    </tr>
    <tr>
        <th>124</th>
        <td>Purchase amount can not be more than 10 million yuan</td>
    </tr>
    <tr>
        <th>140</th>
        <td>Bitcoin withdraw can not be more than 4 decimal places</td>
    </tr>
    <tr>
        <th>141</th>
        <td>Litecoin withdraw can not be more than 4 decimal places</td>
    </tr>
    <tr>
        <th>201</th>
        <td>Minimum transfer is 0.0001</td>
    </tr>
    <tr>
        <th>202</th>
        <td>Transfer number can not be more than 4 decimal places</td>
    </tr>
    <tr>
        <th>203</th>
        <td>ip error</td>
    </tr>
    <tr>
        <th>204</th>
        <td>Invalid user</td>
    </tr>
    <tr>
        <th>205</th>
        <td>Transfer out account error</td>
    </tr>
    <tr>
        <th>206</th>
        <td>Transfer in account error</td>
    </tr>
    <tr>
        <th>207</th>
        <td>Transfer amount error</td>
    </tr>
    <tr>
        <th>208</th>
        <td>Transfer error</td>
    </tr>
    <tr>
        <th>209</th>
        <td>Spot assets of RMB error</td>
    </tr>
    <tr>
        <th>210</th>
        <td>Spot assets of US dollars error</td>
    </tr>
    <tr>
        <th>211</th>
        <td>Insufficient available assets </td>
    </tr>
    <tr>
        <th>212</th>
        <td>Transfer in account and transfer out account can not be the same account</td>
    </tr>
    <tr>
        <th>213</th>
        <td>System does not support Litecoin transfers for now</td>
    </tr>
    <tr>
        <th>214</th>
        <td>Agency account is not allowed to transfer</td>
    </tr>
    <tr>
        <th>220</th>
        <td>Litecoin transactions can not be more than 20 thousand</td>
    </tr>
        <tr>
            <th>300</th>
            <td>Please Submit POST for requests</td>
        </tr>
        <tr>
            <th>302</th>
            <td>Withdrawals are not allowed</td>
        </tr>
        <tr>
            <th>303</th>
            <td>No authority</td>
        </tr>
        <tr>
            <th>304</th>
            <td>User locked</td>
        </tr>
        <tr>
            <th>305</th>
            <td>Abnormal assets, please contact customer service</td>
        </tr>
        <tr>
            <th>306</th>
            <td>Withdrawals' address does not exists</td>
        </tr>
        <tr>
            <th>307</th>
            <td>Non security authentication withdrawals' address</td>
        </tr>
        <tr>
            <th>308</th>
            <td>Insufficient balance</td>
        </tr>
        <tr>
            <th>309</th>
            <td>Please contact customer service or customer manager to make an appointment when you want to make Bitcoin withdraw more than one thousand or Litecoin withdraw more than 10 thousand</td>
        </tr>
        <tr>
            <th>310</th>
            <td>Minimum Bitcoin withdraw is 0.0100, Minimum Litecoin withdraw is0.1</td>
        </tr>
        <tr>
            <th>311</th>
            <td>Lower than withdraw fee</td>
        </tr>
        <tr>
            <th>312</th>
            <td>Beyond daily amount</td>
        </tr>
        <tr>
            <th>313</th>
            <td>Withdrawals' address error</td>
        </tr>
        <tr>
            <th>314</th>
            <td>Withdrawals' record does not exists</td>
        </tr>
        <tr>
            <th>315</th>
            <td>User information error</td>
        </tr>
        <tr>
            <th>316</th>
            <td>This withdrawals can not be canceled</td>
        </tr>
        <tr>
            <th>317</th>
            <td>System is too busy</td>
        </tr>
        <tr>
            <th>318</th>
            <td>Unable to meet the requirements of withdrawals' security standards</td>
        </tr>
        <tr>
            <th>319</th>
            <td>Reach the limit of withdrawals' times</td>
        </tr>
        <tr>
            <th>320</th>
            <td>Agency account's withdrawals are not allowed</td>
        </tr>
    </tbody>
</table>