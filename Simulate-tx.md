# Simulation Integration
Simulation has been integrated for both EVM and SVM chains.    
**Note:**.   

* `simulationResponse` will be null if no transaction simulation is performed.

* `simulationResponse` includes three attributes: `status`, `message`, and `errorDetail`.

* `errorDetail` contains the error message received from the simulation provider (e.g., `Tenderly`).


## MRHB  
Develop an endpoint to perform EVM transaction simulations for Sahal users.  
### Simulate Transaction    
**Request:** POST  
**API:**  
```
{{baseUrl}}/mrhb/simulate/tx
```
**PayLoad:**
```json
    // required
    networkId: CHAIN_IDS // enum and possible enum values are(1, 56, 137, 43114, 250, 42161, 10, 101)
    from: string // sender address
    to: string // receiver address
    input: string // transaction data
    value: string // amount to send in the number string

    // optional
    gas?: number
    gasPrice?: string // number string
    estimateGas?: boolean 
    nonce?: number
    blockNumber?: number
    transactionIndex?: number
    simulationType?: string
    stateObjects?: {
     nonce?: number
     code?: string
     balance?: string
     storage?: string[] // hex string
    }
    generateAccessList?: boolean
    accessList?: [{
     address?: string
     storageKeys?: string[]
    }]
    l1BlockNumber?: number
    l1Timestamp?: number
    l1MessageSender?: string
    depositx?: boolean
```   
**Success Response:**
```json
{
    "message": "Success",
    "data": {
        "simulationResult": {
            "status": true,
            "message": "Success",
            "errorDetail": null
        }
    },
    "status": 200
}
```
**Failed Simulation Response:**
```json
{
    "message": "Success",
    "data": {
        "simulationResult": {
            "status": false,
            "message": "This transaction may not succeed. Do you still want to proceed?",
            "errorDetail": "agent call: insufficient funds for gas * price + value: address 0xfD45742D17Eef5Fa754364253807989C675b6e17 have 130455020542081983 want 230455020542080090: invalid transaction simulation"
        }
    },
    "status": 200
}
```
**For more detail please visit** [SWAGGER-DOC](https://api-sahal-v2-staging.mrhb.network/api#/Mrhb/MrhbController_simulateTx)
