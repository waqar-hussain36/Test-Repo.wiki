This endpoint facilitates crypto transactions on the Binance Smart Chain (BNB) for third-party users. Authorization to perform transactions is granted through an API key provided by our service.   
Users with encrypted keys will be registered manually with us & we will provide the authorization key.  
## Environments  
### Staging  
**Base URL:** https://api-sahal-v2-staging.mrhb.network/  
### Production  
**Base URL:** https://api-sahal.mrhb.network/   
## Supported Chains  
**BNB**  
## Supported Tokens  
* USDT   
* USDC
### Token ids  
**staging**  
* USDT: 192  
* USDC: 140  

**production**  
* USDT: 4  
* USDC: 10   
## Authorization  
API key will be provided to the user manually. use that API key in headers for authorization.
**Example**  
```
{
  headers: { authorization:'api-key' }
}
```  

# Transaction broadcasting  
**API**  
```
{{baseUrl}}/crypto/transfer/
```  
**Request Body**  
```
{
	{
		Param Name: tokenId
		Data Type: number
		Required: true
	},
	{
		Param Name: amount
		Data Type: number
		Required: true
	},
	,
	{
		Param Name: receiverAddress
		Data Type: string
		Required: true
	}
}
```  
**Example**  

**Method:** POST  
**Payload**  
```
{
    "tokenId":140, 
    "amount":14,
    "receiverAddress":"0x2fF29d0Ff5EA1769daB506D5F4664c315b530B27"
}   
```
**Response**  
```
{
    "message": "Transaction broadcasted successfully",
    "data": {
        "id": 91,
        "hash": "0x56a524e63ecf6c31a4bdfac56d5cd83319dc1e4ce77760cc0300edd229b1d257"
    },
    "status": 200
}
```
# Transaction receipt   
The trxReceipt object includes details such as the block hash, block number, contract address, cumulative gas used, sender address (from), gas price, gas used, transaction hash, and more. Additionally, it provides an array of logs associated with the transaction, each containing details like the address, data, topics, transaction hash, and transaction index. The **status** field indicates the status of the transaction (1 for success, 0 for failure), and the to field specifies the recipient address  
**API**  
```
{{baseUrl}}/crypto/transfer/receipt
```  
**Example**  

**Method:** GET  
**Params**  
```
{
    "trxId":90
}   
```
**Response**  
```
{
    "message": "Transaction receipt",
    "data": {
        "trxReceipt": {
            "_type": "TransactionReceipt",
            "blockHash": "0x18c18dd33f5ee0dc519f0d2c68b558282c54749302b79efcd99ce52fe4055572",
            "blockNumber": 40117800,
            "contractAddress": null,
            "cumulativeGasUsed": "1298555",
            "from": "0xc9b874cc735793b7DBeC07fBc047E6810cD731c7",
            "gasPrice": "5000000000",
            "blobGasUsed": null,
            "blobGasPrice": null,
            "gasUsed": "35249",
            "hash": "0x56a524e63ecf6c31a4bdfac56d5cd83319dc1e4ce77760cc0300edd229b1d257",
            "index": 9,
            "logs": [
                {
                    "_type": "log",
                    "address": "0xccF333f913Cc3de37B05DE0087489907265EF524",
                    "blockHash": "0x18c18dd33f5ee0dc519f0d2c68b558282c54749302b79efcd99ce52fe4055572",
                    "blockNumber": 40117800,
                    "data": "0x0000000000000000000000000000000000000000000000000de0b6b3a7640000",
                    "index": 9,
                    "topics": [
                        "0xddf252ad1be2c89b69c2b068fc378daa952ba7f163c4a11628f55a4df523b3ef",
                        "0x000000000000000000000000c9b874cc735793b7dbec07fbc047e6810cd731c7",
                        "0x000000000000000000000000fd45742d17eef5fa754364253807989c675b6e17"
                    ],
                    "transactionHash": "0x56a524e63ecf6c31a4bdfac56d5cd83319dc1e4ce77760cc0300edd229b1d257",
                    "transactionIndex": 9
                }
            ],
            "logsBloom": "0x00000000000000000000200000000000000000000000000000000000000000000000002000000000000000000000000000000000000000000000000000000000000000000000000000000008000000000000000000000000000000000000000000000000000000000008000000000000000000000000000000000010000000100000000000000000000000000000000001400000000000000000000000000000000000000000000000000000000000001000000000002000000000000000000000000002000000000800000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000",
            "status": 1,
            "to": "0xccF333f913Cc3de37B05DE0087489907265EF524"
        }
    },
    "status": 200
}
```