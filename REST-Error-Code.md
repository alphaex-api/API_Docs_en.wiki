## Error Code
`When sign is generated, the parameters of the encryption are sorted alphabetically(a-z)`

All API method calls will return in JSON format with the associated errors when request fails or unexpected errors exist.

<table class="table table-bordered">
    <thead>
    <tr>
        <th>Field name</th>
        <th>Description</th>
    </tr>
    </thead>
    <tbody>
    <tr>
        <th>code</th>
        <td>error code</td>
    </tr>
    <tr>
        <th>message</th>
        <td>error message</td>
    </tr>
    <tr>
        <th>msg</th>
        <td>error message, compatible with old API version</td>
    </tr>
    </tbody>
</table>

Code meanings are as follows:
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
        <td>Server is busy</td>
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
        <td>Unable to operate liquidating system order</td>
    </tr>
    <tr>
        <th>7</th>
        <td>Abnormal assets, please contact customer service</td>
    </tr>
    <tr>
        <th>8</th>
        <td>User does not exist</td>
    </tr>
    <tr>
        <th>9</th>
        <td>Insufficient USD</td>
    </tr>
    <tr>
        <th>10</th>
        <td>Insufficient BTC</td>
    </tr>
    <tr>
	    <th>11</th>
	    <td>Insufficient LTC</td>
    </tr>
    <tr>
        <th>26</th>
        <td>The order does not exist</td>
    </tr>
    <tr>
        <th>34</th>
        <td>Asset is locked, unable to trade</td>
    </tr>
    <tr>
        <th>38</th>
        <td>Cancellation of order is failed</td>
    </tr>
    <tr>
        <th>39</th>
        <td>Unable to modify market order</td>
    </tr>
    <tr>
        <th>40</th>
        <td>Unable to cancel market order</td>
    </tr>
    <tr>
        <th>41</th>
        <td>The order has ended, can not be canceled or modified</td>
    </tr>
    <tr>
        <th>42</th>
        <td>The order has been canceled, can not be canceled or modified</td>
    </tr>
    <tr>
        <th>43</th>
        <td>The order has been filled, can not be canceled or modified</td>
    </tr>
    <tr>
        <th>48</th>
        <td>Purchase amount can not be less than 1 yuan</td>
    </tr>
    <tr>
        <th>50</th>
        <td>Purchase price of LTC can not be higher than 110% of current price</td>
    </tr>
    <tr>
        <th>52</th>
        <td>BTC transactions can not be less than 0.001</td>
    </tr>
    <tr>
        <th>53</th>
        <td>LTC transactions can not be less than 0.01</td>
    </tr>
    <tr>
        <th>54</th>
        <td>Sell price of LTC can not be 10% lower than current price</td>
    </tr>
    <tr>
        <th>55</th>
        <td>Buy price of BTC can not be 10% higher than current price</td>
    </tr>
    <tr>
        <th>56</th>
        <td>Sell price of BTC can not be 10% lower than current price</td>
    </tr>
    <tr>
        <th>58</th>
        <td>Buy price can not be 5% higher than current price/td>
    </tr>
    <tr>
        <th>59</th>
        <td>Sell price can not be 5% lower than current price</td>
    </tr>
    <tr>
        <th>61</th>
        <td>Request is missing necessary parameters</td>
    </tr>
    <tr>
        <th>63</th>
        <td>Request parameter is not correct</td>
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
        <td>Invalid amount</td>
    </tr>
    <tr>
        <th>70</th>
        <td>Invalid request time</td>
    </tr>
    <tr>
        <th>71</th>
        <td>Too many requests</td>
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
        <td>Account type does not match the currency type</td>
    </tr>
    <tr>
        <th>78</th>
        <td>Invalid trading market</td>
    </tr>
    <tr>
        <th>87</th>
        <td>Trading amount is less than 0.1 BTC, the purchase price can not be 1% higher than the market price</td>
    </tr>
    <tr>
        <th>88</th>
        <td>Trading amount is less than 0.1 BTC, the selling price can not be 1% lower than the market price</td>
    </tr>
    <tr>
        <th>89</th>
        <td>Trading amount is less than 0.1 LTC, the purchase price can not be 1% higher than the market price</td>
    </tr>
    <tr>
        <th>90</th>
        <td>Trading amount is less than 0.1 LTC, the selling price can not be 1% lower than the market price</td>
    </tr>
    <tr>
        <th>91</th>
        <td>Invalid currency type</td>
    </tr>
    <tr>
        <th>94</th>
        <td>Password is wrong {0} times. Account will be frozen for 24 hours if password is wrong for continuing 5 times, please try again</td>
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
        <td>User-defined order number already exists</td>
    </tr>
    <tr>
        <th>110</th>
        <td>Transaction price of limit price order is rounded to 2 decimal places</td>
    </tr>
    <tr>
        <th>111</th>
        <td>Trading volume of limit price order is rounded to 4 decimal places</td>
    </tr>
    <tr>
        <th>112</th>
        <td>Purchase amount of market order is rounded to 2 decimal places</td>
    </tr>
    <tr>
        <th>113</th>
        <td>Selling volume of market order is rounded to 4 decimal places</td>
    </tr>
    <tr>
        <th>114</th>
        <td>Trading price can not be more than 100 thousand yuan</td>
    </tr>
    <tr>
        <th>118</th>
        <td>Submit order failed</td>
    </tr>
    <tr>
        <th>119</th>
        <td>BTC transactions can not be more than 1000</td>
    </tr>
    <tr>
        <th>120</th>
        <td>Purchase price of market order can not be more than 100,000 USD</td>
    </tr>
    <tr>
        <th>122</th>
        <td>BTC transaction price of limit price order can not be less than 0.01</td>
    </tr>
    <tr>
        <th>123</th>
        <td>LTC transaction price of limit price order can not be less than 0.01</td>
    </tr>
    <tr>
        <th>124</th>
        <td>Purchase amount can not be more than 1,000,000 RMB</td>
    </tr>
    <tr>
        <th>140</th>
        <td>BTC withdrawal is rounded to 4 decimal places</td>
    </tr>
    <tr>
        <th>141</th>
        <td>LTC withdrawal is rounded to 4 decimal places/td>
    </tr>
    <tr>
        <th>201</th>
        <td>Minimum transfer is 0.0001</td>
    </tr>
    <tr>
        <th>202</th>
        <td>Transfer amount is rounded to 4 decimal places</td>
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
        <td>RMB Spot assets error</td>
    </tr>
    <tr>
        <th>210</th>
        <td>USD Spot assets error</td>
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
        <td>System does not support LTC transfers for now</td>
    </tr>
    <tr>
        <th>214</th>
        <td>Institutional account is not allowed to transfer</td>
    </tr>
    <tr>
        <th>220</th>
        <td>LTC transactions can not be more than 20,000</td>
    </tr>
        <tr>
            <th>300</th>
            <td>Please use POST to submit requests</td>
        </tr>
        <tr>
            <th>302</th>
            <td>Withdrawals are not allowed</td>
        </tr>
        <tr>
            <th>303</th>
            <td>No access</td>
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
            <td>Withdrawal address does not exists</td>
        </tr>
        <tr>
            <th>307</th>
            <td>Non security authenticated withdrawal address</td>
        </tr>
        <tr>
            <th>308</th>
            <td>Insufficient balance</td>
        </tr>
        <tr>
            <th>309</th>
            <td>Please contact customer service or account manager to make an appointment when you want to withdraw BTC more than 1,000 or LTC more than 10,000</td>
        </tr>
        <tr>
            <th>310</th>
            <td>Minimum BTC withdrawal amount is 0.0100, Minimum LTC withdrawal amount is 0.1</td>
        </tr>
        <tr>
            <th>311</th>
            <td>Lower than withdrawal fee</td>
        </tr>
        <tr>
            <th>312</th>
            <td>Beyond daily amount</td>
        </tr>
        <tr>
            <th>313</th>
            <td>Withdrawal address error</td>
        </tr>
        <tr>
            <th>314</th>
            <td>Withdrawal record does not exist</td>
        </tr>
        <tr>
            <th>315</th>
            <td>User information error</td>
        </tr>
        <tr>
            <th>316</th>
            <td>This withdrawal can not be cancelled</td>
        </tr>
        <tr>
            <th>317</th>
            <td>System is busy</td>
        </tr>
        <tr>
            <th>318</th>
            <td>Unable to meet the requirements of withdrawal security standard</td>
        </tr>
        <tr>
            <th>319</th>
            <td>Too many withdrawals</td>
        </tr>
        <tr>
            <th>320</th>
            <td>Institutional accounts are not allowed to withdraw</td>
        </tr>
    </tbody>
</table>
####application related
<table class="table table-bordered">
    <thead>
    <tr>
        <th>code</th>
        <th>msg/message</th>
    </tr>
    </thead>
    <tbody>
    <tr>
        <th>321</th>
        <td>Account can't apply margin</td>
    </tr>
    <tr>
        <th>322</th>
        <td>Fail to get interest rate</td>
    </tr>
    <tr>
        <th>323</th>
        <td>Margin amount error</td>
    </tr>
    <tr>
        <th>324</th>
        <td>Fail to get latest price</td>
    </tr>
    <tr>
        <th>325</th>
        <td>Fail to get reserved margin amount</td>
    </tr>
    <tr>
        <th>326</th>
        <td>Fail to get VIP margin amount</td>
    </tr>
    <tr>
        <th>327</th>
        <td>Fail to get available amount for application</td>
    </tr>
    <tr>
        <th>328</th>
        <td>Fail to get total margin amount</td>
    </tr>
    <tr>
        <th>329</th>
        <td>Insufficient system balance</td>
    </tr>
    <tr>
        <th>330</th>
        <td>Asset error</td>
    </tr>
    <tr>
	    <th>331</th>
	    <td>Your account is not allowed for margin application</td>
    </tr>
    <tr>
        <th>332</th>
        <td>Application amount is less than minimum amount available</td>
    </tr>
    <tr>
        <th>333</th>
        <td>Application amount is more than maximum amount available</td>
    </tr>
    <tr>
        <th>334</th>
        <td>Fail to calculate the interest</td>
    </tr>
    <tr>
        <th>335</th>
        <td>Fail to change the asset</td>
    </tr>
    <tr>
        <th>336</th>
        <td>Fail to change system asset</td>
    </tr>
    <tr>
        <th>337</th>
        <td>Fail to change account asset</td>
    </tr>
    <tr>
        <th>338</th>
        <td>Fail to add margin records</td>
    </tr>
    <tr>
        <th>339</th>
        <td>Fail to get margin list</td>
    </tr>
    </tbody>
</table>
####repayment related
<table class="table table-bordered">
    <thead>
    <tr>
        <th>code</th>
        <th>msg/message</th>
    </tr>
    </thead>
    <tbody>
    <tr>
        <th>350</th>
        <td>No corresponding record</td>
    </tr>
    <tr>
        <th>351</th>
        <td>Insufficient available balance</td>
    </tr>
    <tr>
        <th>352</th>
        <td>Incorrect repayment amount</td>
    </tr>
    <tr>
        <th>353</th>
        <td>Fail to lock margin record</td>
    </tr>
    <tr>
        <th>354</th>
        <td>Fully repaid</td>
    </tr>
    <tr>
        <th>355</th>
        <td>Repayment amount exceeds the amount owing</td>
    </tr>
    <tr>
        <th>356</th>
        <td>Fail to add repayment record</td>
    </tr>
    <tr>
        <th>357</th>
        <td>Fail to add system asset</td>
    </tr>
    <tr>
        <th>358</th>
        <td>Insufficient available asset</td>
    </tr>
    </tbody>
</table>
####杠杆业务验证
<table class="table table-bordered">
    <thead>
    <tr>
        <th>code</th>
        <th>msg/message</th>
    </tr>
    </thead>
    <tbody>
    <tr>
        <th>370</th>
        <td>Invalid margin type</td>
    </tr>
    <tr>
        <th>371</th>
        <td>Invalid repayment type</td>
    </tr>
    <tr>
        <th>372</th>
        <td>Amount of application or repayment should be rounded to 2 decimal places</td>
    </tr>
    <tr>
        <th>373</th>
        <td>Volume of application or repayment should be rounded to 4 decimal places</td>
    </tr>
    </tbody>
</table>
####application related
<table class="table table-bordered">
    <thead>
    <tr>
        <th>code</th>
        <th>msg/message</th>
    </tr>
    </thead>
    <tbody>
    <tr>
        <th>321</th>
        <td>Account can't apply margin</td>
    </tr>
    <tr>
        <th>322</th>
        <td>Fail to get interest rate</td>
    </tr>
    <tr>
        <th>323</th>
        <td>Margin amount error</td>
    </tr>
    <tr>
        <th>324</th>
        <td>Fail to get latest price</td>
    </tr>
    <tr>
        <th>325</th>
        <td>Fail to get reserved margin amount</td>
    </tr>
    <tr>
        <th>326</th>
        <td>Fail to get VIP margin amount</td>
    </tr>
    <tr>
        <th>327</th>
        <td>Fail to get available amount for application</td>
    </tr>
    <tr>
        <th>328</th>
        <td>Fail to get total margin amount</td>
    </tr>
    <tr>
        <th>329</th>
        <td>Insufficient system balance</td>
    </tr>
    <tr>
        <th>330</th>
        <td>Asset error</td>
    </tr>
    <tr>
	    <th>331</th>
	    <td>Your account is not allowed for margin application</td>
    </tr>
    <tr>
        <th>332</th>
        <td>Application amount is less than minimum amount available</td>
    </tr>
    <tr>
        <th>333</th>
        <td>Application amount is more than maximum amount available</td>
    </tr>
    <tr>
        <th>334</th>
        <td>Fail to calculate the interest</td>
    </tr>
    <tr>
        <th>335</th>
        <td>Fail to change the asset</td>
    </tr>
    <tr>
        <th>336</th>
        <td>Fail to change system asset</td>
    </tr>
    <tr>
        <th>337</th>
        <td>Fail to change account asset</td>
    </tr>
    <tr>
        <th>338</th>
        <td>Fail to add margin records</td>
    </tr>
    <tr>
        <th>339</th>
        <td>Fail to get margin list</td>
    </tr>
    </tbody>
</table>
####repayment related
<table class="table table-bordered">
    <thead>
    <tr>
        <th>code</th>
        <th>msg/message</th>
    </tr>
    </thead>
    <tbody>
    <tr>
        <th>350</th>
        <td>No corresponding record</td>
    </tr>
    <tr>
        <th>351</th>
        <td>Insufficient available balance</td>
    </tr>
    <tr>
        <th>352</th>
        <td>Incorrect repayment amount</td>
    </tr>
    <tr>
        <th>353</th>
        <td>Fail to lock margin record</td>
    </tr>
    <tr>
        <th>354</th>
        <td>Fully repaid</td>
    </tr>
    <tr>
        <th>355</th>
        <td>Repayment amount exceeds the amount owing</td>
    </tr>
    <tr>
        <th>356</th>
        <td>Fail to add repayment record</td>
    </tr>
    <tr>
        <th>357</th>
        <td>Fail to add system asset</td>
    </tr>
    <tr>
        <th>358</th>
        <td>Insufficient available asset</td>
    </tr>
    </tbody>
</table>
####Margin trade criteria check related
<table class="table table-bordered">
    <thead>
    <tr>
        <th>code</th>
        <th>msg/message</th>
    </tr>
    </thead>
    <tbody>
    <tr>
        <th>370</th>
        <td>Invalid margin type</td>
    </tr>
    <tr>
        <th>371</th>
        <td>Invalid repayment type</td>
    </tr>
    <tr>
        <th>372</th>
        <td>Amount of application or repayment should be rounded to 2 decimal places</td>
    </tr>
    <tr>
        <th>373</th>
        <td>Volume of application or repayment should be rounded to 4 decimal places</td>
    </tr>
    </tbody>
</table>