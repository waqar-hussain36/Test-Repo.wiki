* We already support swapping across all compatible chains, except for `BTC`   
* We use **ChangeNow** for `BTC` swapping, including **SVM to BTC**, **BTC to SVM**, **EVM to BTC** and **BTC to EVM**.   

* We can get **changeNowSupported** tokens in system supported tokens API if we don't want to display all tokens to users & just want to display the ones those can be swapped using changeNow   
* We can pass **changeNowSupported** parameter to get these tokens (If a user has already selected BTC as To or From chain & now clicks to see other tokens to swap)   
## Get System Supported Tokens   
**Request:** GET    
**API:**
```
{{baseUrl}}/supported/tokens?pageSize=5000&changeNowSupported=true   
```
**Response:**
```
  {
                "id": 188,
                "name": "1inch network",
                "symbol": "1inch",
                "unit": null,
                "blockChain": 60,
                "ercType": null,
                "decimals": 18,
                "logoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/8104.png",
                "address": "0x111111111117dc0aa78b770fa6a738034120c302",
                "isSystemToken": true,
                "isNativeToken": false,
                "isEnabled": true,
                "isCommodityToken": false,
                "isStableToken": false,
                "isDefaultEnabled": false,
                "isMoonPayEnabled": false,
                "shariahTokenId": 93,
                "disableDate": null,
                "chainId": 1,
                "enabledForReloadly": false,
                "enabledForMpower": false,
                "changeNowSupported": true,
                "enabledForScreening": false,
                "screeningDiscount": 0,
                "createdAt": "2022-07-26T08:09:43.757Z",
                "updatedAt": "2025-01-30T00:00:10.655Z",
                "price": 0.3098593026466221
            }
```

* We will utilize the existing endpoint to fetch the estimated transactions.   
## Get quotes   
### Response change:   
* We are including **routesId** to replace **steps** in the quote response. The **steps** attribute will be removed in the next release, so please use **routesId** moving forward.   
* We are including **routeExpiryTime(seconds)** in the response, indicating the specific time after the route expires.     
   
**Request:** GET   
**API:**   
```
{{baseUrl}}/swap/quote
```
**Payload:**  
```
fromToken: number, // required, tokenId
toToken: number, // required, tokenId
fromAddress: string, // required
toAddress: string // optional, but required in the case of cross-chain
amount: number // required
```
    
**Response:**
```
{
   {
    "message": "Success",
    "data": {
        "routes": [
            {
                "protocol": "change now",
                "fromAmount": "28000000000000000000",
                "fromAmountUSD": 11.654,
                "gasCostUSD": 0.0022,
                "fromToken": {
                    "symbol": "pol",
                    "decimals": 18,
                    "chainId": 80002,
                    "logoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/3890.png",
                    "blockChain": 966
                },
                "toToken": {
                    "symbol": "btc",
                    "decimals": 8,
                    "chainId": 0,
                    "logoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/1.png",
                    "blockChain": 0
                },
                "toAmount": "10605",
                "toAmountMin": "10605",
                "toAmountUSD": 10.9534,
                "tags": [],
                "executionTime": 0,
                "routeExpiryTime": 120,
                "routesId": "7626de03-c781-42c2-81b9-afa88588518d"
            }
        ]
    },
    "status": 200
}
```   
## Build transaction    
### Payload change:   
* We are including **routesId** to replace **payload** in the build transaction payload. The **payload** attribute will be removed in the next release, so please use **routesId** moving forward.  
* We are including the **version** in the payload, which will be removed in the next release. 
### Response change:   
**New attributes:**  
* **swapId** will be used as transaction hash to check the transaction status     
* **gasCostUSD** including change now fee and transaction gas fee    
     
**Request:** POST  
**API:**  
```
{{baseUrl}}/swap/transactions
```
**payLoad:**
```
protocol: enum, // required and enum values are (lifi, change now)
version: number, // optional, only version = 2 will be acceptable
routesId: string, // required if version = 2
payload: [] // deprecated and will be removed in the next release, will be required without version for now
```
     
**Evm(erc20) to btc swap**      
**Response for evm(erc20) to btc:**  
```
{
    "message": "Success",
    "data": [
        {
            "protocol": "change now",
            "approvalRequired": [],
            "swapId": "62799009eb6a18",
            "fromAmount": "28000000000000000000",
            "fromAmountUSD": 11.597,
            "gasCostUSD": 0.0029,
            "fromToken": {
                "address": "0xdac17f958d2ee523a2206206994597c13d831ec7",
                "chainId": 56,
                "symbol": "usdt",
                "decimals": 18,
                "name": "tether",
                "logoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/825.png",
                "priceUSD": "0.9995375924267239"
            },
            "toToken": {
                "address": "0x0000000dead",
                "chainId": 0,
                "symbol": "btc",
                "decimals": 8,
                "name": "btc",
                "logoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/1.png",
                "priceUSD": "102820.7805"
            },
            "toAmount": "10595",
            "toAmountMin": "10595",
            "toAmountUSD": 10.8939,
            "executionTime": 1195,
            "txReq": {
                "data": "0xa9059cbb00000000000000000000000041bc5f9d74a63a4b037e83e4b8143e766978179a0000000000000000000000000000000000000000000000008ac7230489e80000",
                "to": "0xfD45742D17Eef5Fa754364253807989C675b6e17",
                "value": "0x0",
                "from": "0x57acB29702Ed629A9e81a0936E5428FF84a5c278",
                "chainId": 56,
                "gasPrice": "0x5d21dba2d",
                "gasLimit": "0x5208"
            }
        }
    ],
    "status": 200
}
```
 
**Evm(native) to btc swap**       
**Response for evm(native) to btc:**  
```
{
    "message": "Success",
    "data": [
        {
            "protocol": "change now",
            "approvalRequired": [],
            "swapId": "62799009eb6a18",
            "fromAmount": "28000000000000000000",
            "fromAmountUSD": 11.597,
            "gasCostUSD": 0.0029,
            "fromToken": {
                "address": "0x000dead",
                "chainId": 80002,
                "symbol": "pol",
                "decimals": 18,
                "name": "polygon",
                "logoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/3890.png",
                "priceUSD": "0.4142"
            },
            "toToken": {
                "address": "0x0000000dead",
                "chainId": 0,
                "symbol": "btc",
                "decimals": 8,
                "name": "btc",
                "logoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/1.png",
                "priceUSD": "102820.7805"
            },
            "toAmount": "10595",
            "toAmountMin": "10595",
            "toAmountUSD": 10.8939,
            "executionTime": 1195,
            "txReq": {
                "data": "",
                "to": "0x2b32bE9c3bcAC98c0f4e31957d497eCA06Dbc6e7",
                "value": "0x18493fba64ef00000",
                "from": "0x57acB29702Ed629A9e81a0936E5428FF84a5c278",
                "chainId": 80002,
                "gasPrice": "0x5d21dba2d",
                "gasLimit": "0x5208"
            }
        }
    ],
    "status": 200
}
```
  

**Btc to evm swap**       
* **swapId** is used to check the transaction status and will be stored in the transaction history for tracking purposes.

* In the txReq **data** field contains the transaction created using BlockCypher you can parse and use it to sign the transaction.

* In the txReq **value** field holds the actual amount to transfer represented in hexadecimal format.        

**Method to use data directly to assign the transaction**      
```
  const createTx = JSON.parse(Buffer.from(base64String, 'base64').toString('utf-8'))
        const ECPair = ecfacory.ECPairFactory(secp)
        const keyPair = ECPair.fromWIF(
            WALLET_PRIVATE_KEY,
            bitcoin.networks[BTC_NETWORK]
        )
        createTx.pubkeys = []
        createTx.signatures = createTx.tosign.map(function (tosign) {
            createTx.pubkeys.push(Buffer.from(keyPair.publicKey).toString('hex'))
            // Sign the transaction
            const signature = Buffer.from(keyPair.sign(Buffer.from(tosign, 'hex')))
            // Encode the signature and converting to hex
            return Buffer.from(bitcoin.script.signature.encode(signature, 0x01)).toString('hex')
        })

        const txResponse = (
            await axios.post(`${BLOCKCYPHER_BASE_URL}/txs/send`, JSON.stringify(createTx))
        ).data
```
**Response for btc to evm:**            
```
{
    "message": "Success",
    "data": [
        {
            "protocol": "change now",
            "approvalRequired": [],
            "swapId": "62799009eb6a18",
            "fromAmount": "28000000000000000000",
            "fromAmountUSD": 11.597,
            "gasCostUSD": 0.0029,
            "fromToken": {
                "address": "0x0000000dead",
                "chainId": 0,
                "symbol": "btc",
                "decimals": 8,
                "name": "btc",
                "logoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/1.png",
                "priceUSD": "102820.7805"
            }
,
            "toToken": {
                "address": "0x000dead",
                "chainId": 80002,
                "symbol": "pol",
                "decimals": 18,
                "name": "polygon",
                "logoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/3890.png",
                "priceUSD": "0.4142"
            },
            "toAmount": "10595",
            "toAmountMin": "10595",
            "toAmountUSD": 10.8939,
            "executionTime": 1195,
            "txReq": {
                "data": "eyJ0eCI6eyJibG9ja19oZWlnaHQiOi0xLCJibG9ja19pbmRleCI6LTEsImhhc2giOiJjMTViNTIzNDMzYWZiY2FhYTRiY2Y3YTUzMTEzYjRhMGVmNDkwMDI2YmNjMDNiODg3ODZmZWMzODRiMGViZmRlIiwiYWRkcmVzc2VzIjpbImJjMXFuZXV3bHI1ZnQ1N2FmaDc3bTBhZGg1d2gybGNkcjdoZzdqcXE2cyIsIjNQajFMajVkZUJidXJnTGk2eG5VMW9HUEZ0QTFqNjhqRjEiXSwidG90YWwiOjExODIwLCJmZWVzIjozNzIzLCJzaXplIjoxNTgsInZzaXplIjoxNTgsInByZWZlcmVuY2UiOiJsb3ciLCJyZWxheWVkX2J5IjoiMjQwMDphZGM1OjEwNzo2NzAwOjk1OTg6MzUzNjo0ZjY5OmNlY2YiLCJyZWNlaXZlZCI6IjIwMjUtMDEtMTdUMDc6NTM6MTMuNjQ3Mjc0MTM5WiIsInZlciI6MSwiZG91YmxlX3NwZW5kIjpmYWxzZSwidmluX3N6IjoyLCJ2b3V0X3N6IjoxLCJjb25maXJtYXRpb25zIjowLCJpbnB1dHMiOlt7InByZXZfaGFzaCI6ImQ1NTBkZDlmZjBjYmU1YjE4ZWQxZjNmOTVmZDBlOTNhYjE3Yzc0MGMzNGQ3MDkzNmZjMTNlZjdlNDcwNjBhYzAiLCJvdXRwdXRfaW5kZXgiOjEsIm91dHB1dF92YWx1ZSI6NTEyNiwic2VxdWVuY2UiOjQyOTQ5NjcyOTUsImFkZHJlc3NlcyI6WyJiYzFxbmV1d2xyNWZ0NTdhZmg3N20wYWRoNXdoMmxjZHI3aGc3anFxNnMiXSwic2NyaXB0X3R5cGUiOiJwYXktdG8td2l0bmVzcy1wdWJrZXktaGFzaCIsImFnZSI6ODc5NDgwfSx7InByZXZfaGFzaCI6ImY0MmYyOWQ4MTU4OTE4ZWRlMDkyNGFiMzUyNWRkNzA1ZjZiZWE2M2UxNjVmZDQ2ZjRmNTY3OTY0NTc5NGI4YjciLCJvdXRwdXRfaW5kZXgiOjIsIm91dHB1dF92YWx1ZSI6MTA0MTcsInNlcXVlbmNlIjo0Mjk0OTY3Mjk1LCJhZGRyZXNzZXMiOlsiYmMxcW5ldXdscjVmdDU3YWZoNzdtMGFkaDV3aDJsY2RyN2hnN2pxcTZzIl0sInNjcmlwdF90eXBlIjoicGF5LXRvLXdpdG5lc3MtcHVia2V5LWhhc2giLCJhZ2UiOjg3OTQ4NH1dLCJvdXRwdXRzIjpbeyJ2YWx1ZSI6MTE4MjAsInNjcmlwdCI6ImE5MTRmMWIzMWNjOWMxNGVlMWM1YTZhZjgxMTk2Zjc4Yzg1OGI0YTk0YThhODciLCJhZGRyZXNzZXMiOlsiM1BqMUxqNWRlQmJ1cmdMaTZ4blUxb0dQRnRBMWo2OGpGMSJdLCJzY3JpcHRfdHlwZSI6InBheS10by1zY3JpcHQtaGFzaCJ9XX0sInRvc2lnbiI6WyIxODUxMDBkYjU5YzFlZTg1NTJmYjI4MmM3YjMwZWM0ZDY2YmI5NDZhODE0ZWZkMWE3MmM0Y2MzZjdiYWRhOGQyIiwiYjdlMjlhYWI2MmUyNzViOGZiYWJhZjc0ZmQxMzUzNjNkZTU2NWRkNzljMDlkOWQxMmM3MjkyZjcwNmMwMDU1MSJdfQ==",
                "to": "0x2b32bE9c3bcAC98c0f4e31957d497eCA06Dbc6e7",
                "value": "0x18493fba64ef00000",
                "from": "0x57acB29702Ed629A9e81a0936E5428FF84a5c278",
                "chainId": 0,
            }
        }
    ],
    "status": 200
}
```
**Svm to btc swap**        
* In the **txReq** to, from and chainId are just for information.

* Deserialize **data** given in the txReq and signed the transaction.      

**Method to use data directly to assign the transaction**      
```
const decodedTx = Buffer.from(serializedTxBase64, 'base64')
const deserializedTx = VersionedTransaction.deserialize(decodedTx)
deserializedTx.sign([fromWallet])
const txid = await connection.sendTransaction(deserializedTx)
```

**Response for svm to btc:**         
```
{
    "message": "Success",
    "data": [
        {
            "protocol": "change now",
            "approvalRequired": [],
            "swapId": "8f498dbd8de323",
            "fromAmount": "10000000",
            "fromAmountUSD": 9.999,
            "gasCostUSD": 0.2537,
            "fromToken": {
                "address": "EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v",
                "chainId": 101,
                "symbol": "usdc",
                "decimals": 6,
                "name": "usd coin",
                "logoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/3408.png",
                "priceUSD": "0.9999"
            },
            "toToken": {
                "address": "0x0000000dead",
                "chainId": 0,
                "symbol": "btc",
                "decimals": 8,
                "name": "bitcoin",
                "logoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/1.png",
                "priceUSD": "81748.4268"
            },
            "toAmount": "11215",
            "toAmountMin": "11215",
            "toAmountUSD": 9.1681,
            "executionTime": 1200,
            "txReq": {
                "data": "AQAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAACAAQACBbTEC5RyapJCCBU8oZGE21HBvyiY1YNegcI4OQJwXwfmmZQzr366kHe78t3jFC5Il4k+F4dqstQd7qaQRv7tXVoAePvl6ws/5Kp1/yz/KXCAtzHZ9/JyZhme64l2cdTfCwbd9uHXZaGT2cvhRs7reawctIXtX1s3kTqM9YV+/wCpAwZGb+UhFzL/7K26csOb57yM5bvF9xJrLEObOkAAAAAaTIZXtnnMpGgPI8I6KHonzjvGh0cE6AwQm4Hgtb2KSwIDAwECAAkDgJaYAAAAAAAEAAkDECcAAAAAAAAA",
                "to": "BCTKiDNR3i8ZYCJZp4bXrc33NtAPQr77dJ1ynPS4ZE1q",
                "from": "DAdmbuHd5Viw7bhtpLCYHxq2pf655GHAkaU3AS5JwJff",
                "chainId": 101
            }
        }
    ],
    "status": 200
}
```


**Btc to svm swap**          
* **swapId** is used to check the transaction status and will be stored in the transaction history for tracking purposes.

* In the txReq **data** field contains the transaction created using BlockCypher you can parse and use it to sign the transaction.

* In the txReq **value** field holds the actual amount to transfer represented in hexadecimal format.        

**Method to use data directly to assign the transaction**     
```
  const createTx = JSON.parse(Buffer.from(base64String, 'base64').toString('utf-8'))
        const ECPair = ecfacory.ECPairFactory(secp)
        const keyPair = ECPair.fromWIF(
            WALLET_PRIVATE_KEY,
            bitcoin.networks[BTC_NETWORK]
        )
        createTx.pubkeys = []
        createTx.signatures = createTx.tosign.map(function (tosign) {
            createTx.pubkeys.push(Buffer.from(keyPair.publicKey).toString('hex'))
            // Sign the transaction
            const signature = Buffer.from(keyPair.sign(Buffer.from(tosign, 'hex')))
            // Encode the signature and converting to hex
            return Buffer.from(bitcoin.script.signature.encode(signature, 0x01)).toString('hex')
        })

        const txResponse = (
            await axios.post(`${BLOCKCYPHER_BASE_URL}/txs/send`, JSON.stringify(createTx))
        ).data
```

**Response for btc to svm:**          
```
{
    "message": "Success",
    "data": [
        {
            "protocol": "change now",
            "approvalRequired": [],
            "swapId": "62799009eb6a18",
            "fromAmount": "28000000000000000000",
            "fromAmountUSD": 11.597,
            "gasCostUSD": 0.0029,
            "fromToken": {
                "address": "0x0000000dead",
                "chainId": 0,
                "symbol": "btc",
                "decimals": 8,
                "name": "btc",
                "logoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/1.png",
                "priceUSD": "102820.7805"
            }
,
            "toToken": {
                "address": "EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v",
                "chainId": 101,
                "symbol": "usdc",
                "decimals": 6,
                "name": "usd coin",
                "logoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/3408.png",
                "priceUSD": "0.9999"
            },
            "toAmount": "10595",
            "toAmountMin": "10595",
            "toAmountUSD": 10.8939,
            "executionTime": 1195,
            "txReq": {
                "data": "eyJ0eCI6eyJibG9ja19oZWlnaHQiOi0xLCJibG9ja19pbmRleCI6LTEsImhhc2giOiJjMTViNTIzNDMzYWZiY2FhYTRiY2Y3YTUzMTEzYjRhMGVmNDkwMDI2YmNjMDNiODg3ODZmZWMzODRiMGViZmRlIiwiYWRkcmVzc2VzIjpbImJjMXFuZXV3bHI1ZnQ1N2FmaDc3bTBhZGg1d2gybGNkcjdoZzdqcXE2cyIsIjNQajFMajVkZUJidXJnTGk2eG5VMW9HUEZ0QTFqNjhqRjEiXSwidG90YWwiOjExODIwLCJmZWVzIjozNzIzLCJzaXplIjoxNTgsInZzaXplIjoxNTgsInByZWZlcmVuY2UiOiJsb3ciLCJyZWxheWVkX2J5IjoiMjQwMDphZGM1OjEwNzo2NzAwOjk1OTg6MzUzNjo0ZjY5OmNlY2YiLCJyZWNlaXZlZCI6IjIwMjUtMDEtMTdUMDc6NTM6MTMuNjQ3Mjc0MTM5WiIsInZlciI6MSwiZG91YmxlX3NwZW5kIjpmYWxzZSwidmluX3N6IjoyLCJ2b3V0X3N6IjoxLCJjb25maXJtYXRpb25zIjowLCJpbnB1dHMiOlt7InByZXZfaGFzaCI6ImQ1NTBkZDlmZjBjYmU1YjE4ZWQxZjNmOTVmZDBlOTNhYjE3Yzc0MGMzNGQ3MDkzNmZjMTNlZjdlNDcwNjBhYzAiLCJvdXRwdXRfaW5kZXgiOjEsIm91dHB1dF92YWx1ZSI6NTEyNiwic2VxdWVuY2UiOjQyOTQ5NjcyOTUsImFkZHJlc3NlcyI6WyJiYzFxbmV1d2xyNWZ0NTdhZmg3N20wYWRoNXdoMmxjZHI3aGc3anFxNnMiXSwic2NyaXB0X3R5cGUiOiJwYXktdG8td2l0bmVzcy1wdWJrZXktaGFzaCIsImFnZSI6ODc5NDgwfSx7InByZXZfaGFzaCI6ImY0MmYyOWQ4MTU4OTE4ZWRlMDkyNGFiMzUyNWRkNzA1ZjZiZWE2M2UxNjVmZDQ2ZjRmNTY3OTY0NTc5NGI4YjciLCJvdXRwdXRfaW5kZXgiOjIsIm91dHB1dF92YWx1ZSI6MTA0MTcsInNlcXVlbmNlIjo0Mjk0OTY3Mjk1LCJhZGRyZXNzZXMiOlsiYmMxcW5ldXdscjVmdDU3YWZoNzdtMGFkaDV3aDJsY2RyN2hnN2pxcTZzIl0sInNjcmlwdF90eXBlIjoicGF5LXRvLXdpdG5lc3MtcHVia2V5LWhhc2giLCJhZ2UiOjg3OTQ4NH1dLCJvdXRwdXRzIjpbeyJ2YWx1ZSI6MTE4MjAsInNjcmlwdCI6ImE5MTRmMWIzMWNjOWMxNGVlMWM1YTZhZjgxMTk2Zjc4Yzg1OGI0YTk0YThhODciLCJhZGRyZXNzZXMiOlsiM1BqMUxqNWRlQmJ1cmdMaTZ4blUxb0dQRnRBMWo2OGpGMSJdLCJzY3JpcHRfdHlwZSI6InBheS10by1zY3JpcHQtaGFzaCJ9XX0sInRvc2lnbiI6WyIxODUxMDBkYjU5YzFlZTg1NTJmYjI4MmM3YjMwZWM0ZDY2YmI5NDZhODE0ZWZkMWE3MmM0Y2MzZjdiYWRhOGQyIiwiYjdlMjlhYWI2MmUyNzViOGZiYWJhZjc0ZmQxMzUzNjNkZTU2NWRkNzljMDlkOWQxMmM3MjkyZjcwNmMwMDU1MSJdfQ==",
                "to": "0x2b32bE9c3bcAC98c0f4e31957d497eCA06Dbc6e7",
                "value": "0x18493fba64ef00000",
                "from": "0x57acB29702Ed629A9e81a0936E5428FF84a5c278",
                "chainId": 0,
            }
        }
    ],
    "status": 200
}
```

## Insert transaction history      
         
**Request:** POST  
**API:**  
```
{{baseUrl}}/transaction/history/bulk/insert            
```
      
**payLoad:**   
```
{
    "insertionSecret":string // required
   "bulkTxns": [
     {
      "protocol":enum // optional and will be required if type is SWAP, possible enum values are(lifi, letsexchange, socket, change now)
      "timestamp":string // optional
      "letsExcSwapId":string // optional
      "txHash": string // required
      "amount": string // required
      "tokenId":number // required
      "fromAddr": string // required
      "toAddr": string // required
      "gasFeeTokenId": number // optional
      "gasFee": string // optional
      "swapId": string // optional
      "type": enum // optional and possible enum values are(TRANSFER, RECEIVED, SENT, SWAP, ZAKAT, HALAL SCREENER, MRHB STORE)
      "walletAddres": string // required
    }
  ]
}  
```
    
**Response:**   
```
{
    "message": "Success",
    "data": {},
    "status": 200
}
```

## Get transaction history         
         
**Request:** GET  
**API:**  
```
{{baseUrl}}/transaction/history
```

**Response:**   
```
{
    "message": "Success",
    "data": {
        "history": [
            {
                "id": 43591,
                "toAddr": "0xc9b874cc735793b7dbec07fbc047e6810cd731c7",
                "fromAddr": "0x30ad323136e7bd732cdbd7662e0bb9ff430c4afc",
                "amount": "63.4988025",
                "status": "CONFIRMED",
                "txHash": "0xfd01a067c487dd91e1cda089fc0ae0b726eb2cd9282bc9927c608c21ed7760a1",
                "timestamp": "1744270632",
                "blockChain": 60,
                "chainId": 11155111,
                "blockNum": 8089321,
                "tokenAddress": "0x559abc72c6f18eea58a8e963e483c921c47d39d3",
                "symbol": "USDT",
                "createdAt": "2025-04-10T02:37:18.894Z",
                "tokenIcon": "https://s2.coinmarketcap.com/static/img/coins/64x64/825.png",
                "unit": null,
                "letsExcSwapId": null,
                "swapId": "283926ecaac5dc",
                "confirmations": null,
                "gasFee": null,
                "type": "SWAP",
                "protocol": "change now",
                "gasFeeTokenId": null
            }
        ]
    },
    "status": 200
}
```

## Transaction status      
         
**Request:** GET  
**API:**  
```
{{baseUrl}}/swap/status            
```
      
**payLoad:**   
```
protocol: enum, // required and enum values are (lifi, change now)
txHash: string, // We use the swapId `3a2360771439a3`, generated by ChangeNow, as received in the create transaction response and in the transaction history.  
```
     
**Note:**
* Possible status for change now swap are( PENDING, DONE, FAILED, REFUNDED)
**Response:**   
```
{
    "message": "Transaction status",
    "data": {
        "status": "DONE",
        "sending": {
            "txHash": "c15b523433afbcaaa4bcf7a53113b4a0ef490026bcc03b88786fec384b0ebfde",
            "amount": 0.0001182,
            "chainId": 0,
            "token": {
                "address": "0x0000000dead",
                "chainId": 0,
                "symbol": "BTC",
                "name": "BTC"
            }
        },
        "receiving": {
            "txHash": "0x8866a76973748cb8cc31a68eee8f7e2cd0ecdba3cf121a4c90f6b41edf656bad",
            "amount": 0.0148186,
            "chainId": 97,
            "token": {
                "address": "0x00dead",
                "chainId": 97,
                "symbol": "BNB",
                "name": "BNB COIN"
            }
        }
    },
    "status": 200
}
```