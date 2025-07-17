We support token swapping on the TON blockchain using both ChangeNOW and STON.fi:     

**ChangeNOW** is used for cross-chain swaps involving TON, as well as same-chain swaps for supported assets.     

**STON.fi** is used exclusively for same-chain swaps within the TON ecosystem, providing deep liquidity and optimal rates for Jetton-to-Jetton or Jetton-to-TON swaps.    

## Swap    
### Get routes    
**toAddress** will be required in the case of cross-ecosystem swap like:     
* TVM <-> SVM
* TVM <-> BTC
* TVM <-> EVM
     
**API:**     
```
{{baseUrl}}/swap/quote
```
**Method:** GET   
**Params:**   
```
fromToken: number // required token id
toToken: number // required token id
fromAddress: string //required
toAddress: string // optional and will be required in the case of cross-ecosystem
amount : number // required
slippage : number // optional and default will be 0.5% max limit is 0.9%
```  
**Response for the same-chain swap:**
```
{
    "message": "Success",
    "data": {
        "routes": [
            {
                "protocol": "stonfi",
                "fromAmount": "15000000",
                "fromAmountUSD": 15.0074,
                "gasCostUSD": 0.0629,
                "fromToken": {
                    "address": "EQCxE6mUtQJKFnGfaROTKOt1lZbDiiX1kCixRv7Nw2Id_sDs",
                    "symbol": "usdt",
                    "name": "dev-usdt",
                    "decimals": 6,
                    "chainId": 1101,
                    "logoURI": "https://storage.googleapis.com/jettons/dev-usdt.svg",
                    "blockChain": 607,
                    "priceUSD": "1.0005"
                },
                "toToken": {
                    "address": "0x00000000000dead",
                    "symbol": "ton",
                    "name": "toncoin",
                    "decimals": 9,
                    "chainId": 1101,
                    "logoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/11419.png",
                    "blockChain": 607,
                    "priceUSD": "3.1465"
                },
                "toAmount": "4778092783",
                "toAmountMin": "4754202320",
                "toAmountUSD": 15.0341,
                "tags": [],
                "executionTime": 1752782869,
                "routeExpiryTime": 298,
                "toolDetails": {
                    "exchangeType": "DEX",
                    "tools": [
                        {
                            "key": "dedust",
                            "name": "DeDust",
                            "logoURI": ""
                        }
                    ]
                },
                "routesId": "46a5a0a1-5fab-4c65-915e-e70d7feb1a63"
            },
             ................................................,
            {
                "protocol": "change now",
                "fromAmount": "15000000",
                "fromAmountUSD": 15.0074,
                "gasCostUSD": 0.2197,
                "fromToken": {
                    "symbol": "usdt",
                    "name": "dev-usdt",
                    "address": "EQCxE6mUtQJKFnGfaROTKOt1lZbDiiX1kCixRv7Nw2Id_sDs",
                    "decimals": 6,
                    "chainId": 1101,
                    "logoURI": "https://storage.googleapis.com/jettons/dev-usdt.svg",
                    "blockChain": 607,
                    "priceUSD": "1.0005"
                },
                "toToken": {
                    "symbol": "ton",
                    "name": "toncoin",
                    "address": "0x00000000000dead",
                    "decimals": 9,
                    "chainId": 1101,
                    "logoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/11419.png",
                    "blockChain": 607,
                    "priceUSD": "3.1465"
                },
                "toAmount": "4633532290",
                "toAmountMin": "4633532290",
                "toAmountUSD": 14.5792,
                "tags": [],
                "executionTime": 0,
                "routeExpiryTime": 120,
                "toolDetails": {
                    "exchangeType": "CEX",
                    "tools": [
                        {
                            "key": "changenow",
                            "name": "Change Now",
                            "logoURI": "https://changenow.io/images/icons/apple/apple-touch-icon-152x152-1.png"
                        }
                    ]
                },
                "routesId": "fa1b6599-0d91-48d8-98e3-36254a36cf24"
            }
        ]
    },
    "status": 200
}
```

**Response for the cross-chain swap:**
```
{
    "message": "Success",
    "data": {
        "routes": [
            {
                "protocol": "change now",
                "fromAmount": "15000000",
                "fromAmountUSD": 15.0082,
                "gasCostUSD": 0.2197,
                "fromToken": {
                    "symbol": "usdt",
                    "name": "dev-usdt",
                    "address": "EQCxE6mUtQJKFnGfaROTKOt1lZbDiiX1kCixRv7Nw2Id_sDs",
                    "decimals": 6,
                    "chainId": 1101,
                    "logoURI": "https://storage.googleapis.com/jettons/dev-usdt.svg",
                    "blockChain": 607,
                    "priceUSD": "1.0005"
                },
                "toToken": {
                    "symbol": "bnb",
                    "name": "bnb coin",
                    "address": "0x00dead",
                    "decimals": 18,
                    "chainId": 97,
                    "logoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/1839.png",
                    "blockChain": 20000714,
                    "priceUSD": "715.7355"
                },
                "toAmount": "20177950000000000",
                "toAmountMin": "20177950000000000",
                "toAmountUSD": 14.4421,
                "tags": [],
                "executionTime": 0,
                "routeExpiryTime": 119,
                "toolDetails": {
                    "exchangeType": "CEX",
                    "tools": [
                        {
                            "key": "changenow",
                            "name": "Change Now",
                            "logoURI": "https://changenow.io/images/icons/apple/apple-touch-icon-152x152-1.png"
                        }
                    ]
                },
                "routesId": "6cefd6f7-711f-437a-acf4-aece12d6cb8d"
            }
        ]
    },
    "status": 200
}
```

### Build transaction    
**Payload change:  **      
* We are including **routesId** to replace **payload** in the build transaction payload. The **payload** attribute will be removed in the next release, so please use **routesId** moving forward.  
* We are including the **version** in the payload, which will be removed in the next release.   
     
**Request:** POST  
**API:**  
```
{{baseUrl}}/swap/transactions
```
**payLoad:**
```
protocol: enum, // required and enum values are (lifi, change now, stonfi)
version: number, // optional, only version = 2 will be acceptable
routesId: string, // required if version = 2
payload: [] // deprecated and will be removed in the next release, will be required without version for now
```   

**Response:**
```
{
    "message": "Success",
    "data": [
        {
            "protocol": "stonfi",
            "swapId": "43294e6087519cbb1edd4bcfb6a0e79ccc986cd41e3752b5ae465fefa6f97fd7",
            "fromAmount": "200000",
            "fromAmountUSD": 0.2001,
            "gasCostUSD": 0.0628,
            "fromToken": {
                "address": "EQCxE6mUtQJKFnGfaROTKOt1lZbDiiX1kCixRv7Nw2Id_sDs",
                "symbol": "usdt",
                "name": "dev-usdt",
                "decimals": 6,
                "chainId": 1101,
                "logoURI": "https://storage.googleapis.com/jettons/dev-usdt.svg",
                "blockChain": 607,
                "priceUSD": "1.0005"
            },
            "toToken": {
                "address": "0x00000000000dead",
                "symbol": "ton",
                "name": "toncoin",
                "decimals": 9,
                "chainId": 1101,
                "logoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/11419.png",
                "blockChain": 607,
                "priceUSD": "3.1388"
            },
            "toAmount": "63779947",
            "toAmountMin": "63461048",
            "toAmountUSD": 0.2002,
            "executionTime": 1752783018,
            "sender": "UQCFhlsRxDJTV4dmjElm9Btra8u4BOIJOPXH1vV37zJCGi31",
            "receiver": "UQCFhlsRxDJTV4dmjElm9Btra8u4BOIJOPXH1vV37zJCGi31",
            "toolDetails": {
                "exchangeType": "DEX",
                "tool": {
                    "key": "dedust",
                    "name": "DeDust",
                    "logoURI": ""
                }
            },
            "txReq": {
                "data": "W3sidGFyZ2V0QWRkcmVzcyI6IkVRQVdUS0IzRUlheF9PUktIbFNLc1NjeGdqYVM2dklBbUd0YlE1RTB3UkxiaXlBYSIsInNlbmRBbW91bnQiOiIxNTAwMDAwMDAiLCJwYXlsb2FkIjoidGU2Y2NrRUJBd0VBc0FBQnJnK0tmcVd1UmwvdnB2bC8xekF3MUFnQU1WVWNYZHFpNlB0Y0JuZ1BOeWNRZXlnNVd4N0tpejVkMDVybzZXMXgycnNBSVdHV3hIRU1sTlhoMmFNU1diMEcydHJ5N2dFNGdrNDljZlc5WGZ2TWtJYUlDK3ZDQVFFQlZlT2cxSUtBQjh2L2xSdS9ubTJHMlQvbzNtS3NWVmFqY3lLUWkxcllUWmU4eVRxeFNyRUVBOGhXdDBBQ0FFc0FBQUFBZ0JDd3kySTRoa3BxOE96UmlTemVnMjF0ZVhjQW5FRW5Icmo2M3E3OTVraERRZlg0T0FnPSIsImpldHRvbldhbGxldFN0YXRlSW5pdCI6IiJ9XQ=="
            }
        }
    ],
    "status": 200
}
```
**Note:** 
* **swapId** is used to check the transaction status and will be stored in the transaction history for tracking purposes.
* In the txReq **data** field contains the transaction created stonfi or sahal backend.  
* **Method to use data directly to assign the transaction** 

* TVM -> SVM
* TVM -> BTC
* TVM -> EVM 

```
const { mnemonicToWalletKey } = require("@ton/crypto")
const { TonClient, internal, Address, WalletContractV5R1, Cell } = require("@ton/ton")
const { getHttpEndpoint } = require('@orbs-network/ton-access');

async function main() {
    try {
        const mnemonic = '********'.split(' ') // replace with your mnemonic
        // open wallet v4 (notice the correct wallet version here)
        const key = await mnemonicToWalletKey(mnemonic);
        const wallet = WalletContractV5R1.create({ publicKey: key.publicKey, workchain: 0 }) // user Correct wallet version
        // initialize ton rpc client on testnet
        const endpoint = await getHttpEndpoint({ network: "mainnet" })
        const client = new TonClient({ endpoint });
        const walletContract = client.open(wallet);
        
        const base64String = "*********" // replace with your base64 string getting from build transaction Response data->txReq->data

        const messages = JSON.parse(Buffer.from(base64String, 'base64').toString('utf-8'))

        const internalMessages = messages.map((msg) =>
            
            internal({
                to: Address.parse(msg.targetAddress),
                value: BigInt(msg.sendAmount),
                body: Cell.fromBoc(Buffer.from(msg.payload, "base64"))[0], // ✅ parsed Cell
                bounce: false,
                init: msg.jettonWalletStateInit
                    ? {
                        code: Cell.fromBoc(Buffer.from(msg.jettonWalletStateInit, "base64"))[0],
                        data: new Cell(),
                    }
                    : undefined,
            })
        );

        const seqno = await walletContract.getSeqno();

        await walletContract.sendTransfer({
                seqno,
                secretKey: key.secretKey,
                messages: internalMessages, // ✅ this matches your expected format
        })
        
        let currentSeqno = seqno;
        while (currentSeqno == seqno) {
            console.log("waiting for transaction to confirm...")
            await sleep(1500);
            currentSeqno = await walletContract.getSeqno()
        }
        console.log("transaction confirmed!");

    } catch (error) {
        console.log(error);
    }
}

main()

function sleep(ms) {
    return new Promise(resolve => setTimeout(resolve, ms));
}
```

### Transaction status      
         
**Request:** GET  
**API:**  
```
{{baseUrl}}/swap/status            
```
      
**payLoad:**   
```
protocol: enum, // required and enum values are (lifi, change now, stonfi)
txHash: string, // required
fromChain : enum, // required
fromAddress: string, // required for stonfi protocol 
swapId: string // required, We use the swapId `3a2360771439a3`, generated by ChangeNow or stonfi, as received in the build transaction response and in the transaction history.  
```
     
**Note:**
* Possible status for swap are( PENDING, DONE, FAILED, NOT FOUND, INVALID)            
**Response:**   
```
{
    "message": "Transaction status",
    "data": {
        "status": "DONE",
        "sending": {
            "txHash": "NAtLyVzGCp8OoROFRFWbYJ1omFA/fGUqxacwpQ8eDEA=",
            "amount": "13",
            "chainId": 1101,
            "token": {
                "address": "EQCxE6mUtQJKFnGfaROTKOt1lZbDiiX1kCixRv7Nw2Id_sDs",
                "chainId": 1101,
                "symbol": "USDT",
                "name": "DEV-USDT"
            }
        },
        "receiving": {
            "txHash": "0xe79cda9c2cda1ce8b30c08ce64e1b9b3766836833bf94ff5775d89b8e1ad2bc5",
            "amount": "0.01812598",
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
## NFTs         
### Get NFTs      
* **Version** will be removed after the Minor release      
* Possible chain types are (evm, svm, tvm)   
* **Note:** BTC chain doesn’t have NFTs support, so don’t send the BTC wallet address to the list NFTs

**API:**   
```
{{baseUrl}}/supported/addresses/nfts   
```
**Method:** GET       
**Params:**   
```
version: number // optional
address: string // deprecated and will be required if version !=2
walletAddresses: [{}] // required if version = 2 , e.g [{"walletAddress":"UQDxA-yXh7YZy3Gq_xdApSt-qXTARZfMISiGc10avnTAuMIT","chainType":"tvm"},...]
blockChain: enum // optional and possible enums are (60,20000714,966,10009000,10000025,10000250,0,10042221,10000070,501,607)
cursor: string //optional
pageNumber: number //optional and default 0
pageSize: number //optional and default 20           
```  
**Response:**
```
{
    "message": "Nfts",
    "data": {
        "nfts": [
            {
                "tokenAddress": "EQAALvLatiLKCWnQfTqnTVIwVILAyRRoTj0I4O6jPMG_87dA",
                "tokenId": "EQDGqxNDhR6GQIGMtfXlo1SQ99IjVXo_xeANgeW-mtFIZ1rQ",
                "quantity": 1,
                "tokenType": "TonNft",
                "name": "Catizen_NFT#1",
                "symbol": "Catizen_NFT#1",
                "tokenUri": "https://cache.tonapi.io/imgproxy/FmiSIBh0R68PWESoR9rJKNx_90dfJaoGSmGXc4SJa58/rs:fill:100:100:1/g:no/aHR0cHM6Ly9zLmdldGdlbXMuaW8vbmZ0L2MvNjYzMGZkMzEyZWZhMTY1Nzc3MTFlMmRiLzAvaW1hZ2UucG5n.webp",
                "metadata": {
                    "marketplace": "getgems.io",
                    "name": "Catizen_NFT#1",
                    "image": "https://s.getgems.io/nft/c/6630fd312efa16577711e2db/0/image.png",
                    "description": "Cats are not just pets, they are members of our families who give boundless love and joy.  Check out our collection of wonderful cats, each with their own unique personality and charm.\n Our collection of cats is diverse and unique, and each family member brings their own special joy and warmth to our hearts.  From playful to independent, shy to affectionate, these cats are truly priceless.\n They are an integral part of the ton ecosystem, our lives, and we cannot imagine our world without their love and charm.  Collecting these furry friends is a privilege we will cherish forever.  And by purchasing cats from our collection, you provide great help for children."
                },
                "tokenMetadata": {
                    "tokenId": "EQDGqxNDhR6GQIGMtfXlo1SQ99IjVXo_xeANgeW-mtFIZ1rQ",
                    "imageUrl": "https://s.getgems.io/nft/c/6630fd312efa16577711e2db/0/image.png",
                    "tokenUri": "https://cache.tonapi.io/imgproxy/FmiSIBh0R68PWESoR9rJKNx_90dfJaoGSmGXc4SJa58/rs:fill:100:100:1/g:no/aHR0cHM6Ly9zLmdldGdlbXMuaW8vbmZ0L2MvNjYzMGZkMzEyZWZhMTY1Nzc3MTFlMmRiLzAvaW1hZ2UucG5n.webp",
                    "tokenName": "Catizen_NFT",
                    "description": "Cats are not just pets, they are members of our families who give boundless love and joy.  Check out our collection of wonderful cats, each with their own unique personality and charm.\n Our collection of cats is diverse and unique, and each family member brings their own special joy and warmth to our hearts.  From playful to independent, shy to affectionate, these cats are truly priceless.\n They are an integral part of the ton ecosystem, our lives, and we cannot imagine our world without their love and charm.  Collecting these furry friends is a privilege we will cherish forever.  And by purchasing cats from our collection, you provide great help for children.",
                    "blockChain": 607,
                    "contractAddress": "EQDGqxNDhR6GQIGMtfXlo1SQ99IjVXo_xeANgeW-mtFIZ1rQ",
                    "createdAt": "2025-07-17T20:55:56.946Z"
                }
            },
            {
                "tokenAddress": "EQAayZbUY-6HjmBHFFRoPouzth1PoQgbUYVqtwxGKqio7i85",
                "tokenId": "EQDMAMeaXbT7DKyHJ1pkgBocLwutgQXwaMjq8_3SMYR_3mjQ",
                "quantity": 1,
                "tokenType": "TonNft",
                "name": "Alley Cats NFT 🐱",
                "symbol": "Alley Cats NFT 🐱",
                "tokenUri": "https://cache.tonapi.io/imgproxy/Fx06KeRTBZ68k5fN5BGQ3OAlOL7awAtyGTMUW-2zUag/rs:fill:100:100:1/g:no/aHR0cHM6Ly9zLmdldGdlbXMuaW8vbmZ0L2MvNjY3MDdmOGNjNzczMzBlYjM3YzMyOTljLzE1L2ltYWdlLnBuZw.webp",
                "metadata": {
                    "image": "https://s.getgems.io/nft/c/66707f8cc77330eb37c3299c/15/image.png",
                    "description": "Without a doubt, Alley Cats NFT 🐱 is an amazing digital project with amazing collectible non-traditional tokens (NFTs). These unique stray cats represent an exciting combination of art, technology, and community.\nEach Alley Cats NFT has its own unique personality, with meticulously crafted details and artistic execution. They reflect the diversity and charm of street cats, attracting the attention of both art lovers and crypto enthusiasts.\nOverall, Alley Cats NFT is a creative and innovative project that gives art lovers and crypto enthusiasts the opportunity to own unique digital treasures, as well as be part of a fascinating cat-loving community.",
                    "marketplace": "getgems.io",
                    "name": "Alley Cats NFT 🐱"
                },
                "tokenMetadata": {
                    "tokenId": "EQDMAMeaXbT7DKyHJ1pkgBocLwutgQXwaMjq8_3SMYR_3mjQ",
                    "imageUrl": "https://s.getgems.io/nft/c/66707f8cc77330eb37c3299c/15/image.png",
                    "tokenUri": "https://cache.tonapi.io/imgproxy/Fx06KeRTBZ68k5fN5BGQ3OAlOL7awAtyGTMUW-2zUag/rs:fill:100:100:1/g:no/aHR0cHM6Ly9zLmdldGdlbXMuaW8vbmZ0L2MvNjY3MDdmOGNjNzczMzBlYjM3YzMyOTljLzE1L2ltYWdlLnBuZw.webp",
                    "tokenName": "Alley Cats NFT 🐱",
                    "description": "Without a doubt, Alley Cats NFT 🐱 is an amazing digital project with amazing collectible non-traditional tokens (NFTs). These unique stray cats represent an exciting combination of art, technology, and community.\nEach Alley Cats NFT has its own unique personality, with meticulously crafted details and artistic execution. They reflect the diversity and charm of street cats, attracting the attention of both art lovers and crypto enthusiasts.\nOverall, Alley Cats NFT is a creative and innovative project that gives art lovers and crypto enthusiasts the opportunity to own unique digital treasures, as well as be part of a fascinating cat-loving community.",
                    "blockChain": 607,
                    "contractAddress": "EQDMAMeaXbT7DKyHJ1pkgBocLwutgQXwaMjq8_3SMYR_3mjQ",
                    "createdAt": "2025-07-17T20:55:56.947Z"
                }
            },
            {
                "tokenAddress": "EQByR7eHOFV-1Pnlnnmf5SBKE597K9wDWBGcKoJKw9v2ksM7",
                "tokenId": "EQB8_NPx8acz91QLdLV-PWGQ1dQdCgJ7ZPUJx-9wlw0tlQ_Q",
                "quantity": 1,
                "tokenType": "TonNft",
                "name": "1K NOT-TON",
                "symbol": "1K NOT-TON",
                "tokenUri": "https://cache.tonapi.io/imgproxy/NhBN97PMPxebHu6oPjlj-QW7imFSLUEDdPa39f1B_H8/rs:fill:100:100:1/g:no/aHR0cHM6Ly9zLmdldGdlbXMuaW8vbmZ0L2MvNjYyNTFiNzk1NjAyMDJhNzViMWE2NDczLzIwMDAxNjkvaW1hZ2UucG5n.webp",
                "metadata": {
                    "description": "Rumor has it that this nft will cost more than 0, but that's not certain.",
                    "marketplace": "getgems.io",
                    "content_type": "video/mp4",
                    "name": "1K NOT-TON",
                    "image": "https://s.getgems.io/nft/c/66251b79560202a75b1a6473/2000169/image.png",
                    "attributes": [
                        {
                            "trait_type": "Value",
                            "value": "1K"
                        }
                    ],
                    "content_url": "https://s.getgems.io/nft/c/66251b79560202a75b1a6473/2000169/video.mp4"
                },
                "tokenMetadata": {
                    "tokenId": "EQB8_NPx8acz91QLdLV-PWGQ1dQdCgJ7ZPUJx-9wlw0tlQ_Q",
                    "imageUrl": "https://s.getgems.io/nft/c/66251b79560202a75b1a6473/2000169/image.png",
                    "tokenUri": "https://cache.tonapi.io/imgproxy/NhBN97PMPxebHu6oPjlj-QW7imFSLUEDdPa39f1B_H8/rs:fill:100:100:1/g:no/aHR0cHM6Ly9zLmdldGdlbXMuaW8vbmZ0L2MvNjYyNTFiNzk1NjAyMDJhNzViMWE2NDczLzIwMDAxNjkvaW1hZ2UucG5n.webp",
                    "tokenName": "NOTTON",
                    "description": "MEME NFT, created in 12 minutes, 0% royalties on sale\nIt's only 500 nft.",
                    "attributes": [
                        {
                            "trait_type": "Value",
                            "value": "1K"
                        }
                    ],
                    "blockChain": 607,
                    "contractAddress": "EQB8_NPx8acz91QLdLV-PWGQ1dQdCgJ7ZPUJx-9wlw0tlQ_Q",
                    "createdAt": "2025-07-17T20:55:56.948Z"
                }
            },
             ................................................
        ],
        "total": 4
    },
    "status": 200
}
```