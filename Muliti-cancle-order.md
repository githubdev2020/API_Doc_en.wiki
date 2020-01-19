> Interface address：https://api.bitforex.com/api/v1/trade/cancelMultiOrder   

> Request method：POST

> Parameters

| parameter name | Types | Is required | Defaults | Description |
| --- | --- | --- | --- |--- |
| symbol | String | Yes |-|Transaction pairs such as coin-usd-btc, coin-usd-eth, etc. |
| orderIds | String | Yes |-|Order IDs(The multiple orders split by ",",50 orders can be cancelled one time as most) |
| accessKey | String | Yes |-| API access key |
| nonce | long | Yes |-| Request timestamp, milliseconds |
| signData | String | Yes |-| Signing information |

> Example
```
# request
POST https://api.bitforex.com/api/v1/trade/cancelMultiOrder
# Response
{
	"success": true,
	"data": {
		"success":"1234312,1234313",
		"error":[
			{"orderId":"1234314","code":code,"message","message"},
			{"orderId":"1234314","code":code,"message","message"}
		]
	}
}
```
> Return value description  

| Parameter Name | Type | Description |
| --- | --- |--- |
| orderId | String | Order ID |
