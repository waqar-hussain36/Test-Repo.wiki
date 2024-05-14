# Blockcypher    
**Free Plan**   
The free plan provides us 1000 requests per day, 100 requests per hour, and 3 requests per second. At the moment, we are using the free plan.    
**Paid Plan**  
The paid plan provides us 5000 Requests Per Day,500 Requests Per Hour and 5 Requests Per Second. The prices of the monthly plan is $100/mo.  
Visit Blockcypher website for more pricing detail  [Blockcypher](https://www.blockcypher.com/pricing.html)      
## Utilizing BlockCypher for Bitcoin Transaction in Our Application  
We've integrated BlockCypher into our application, focusing on three key areas: failure order refunds, payment confirmation, and transaction history management.  
## Failure Order Refunds    
We utilize Blockcypher APIs for Bitcoin (BTC) refunds in the event of order failures. Throughout this process, we employ various APIs, including those for checking wallet balances, estimating gas fees, and creating and sending transactions. Following a successful transaction, we proceed to confirm its status using Blockcypher API to determine whether it was successful or not.  
## Payment Confirmation    
We also support BTC for Sahal pre-orders. In the event of a successful order, we utilize the Blockcypher API for payment confirmation. Payment confirmation is verified through a cron job, ensuring that confirmations are equal to or greater than 6.  
# Quicknode    

**Free Plan**  
The free plan provides us with 50 million API credits and 330 credits/sec for one endpoint, which will be sufficient now a moment if it's used just for backend purposes. We only utilize one QuickNode endpoint, consuming 10 credits per request.    
**Paid Plan**  
The paid plan provides us with 100 million API credits/mo and 550 credits/sec for two endpoint. The price of the monthly plan is $10. At the moment, we are using the paid plan  
Visit Quicknode website for more pricing detail  [Quicknode](https://www.quicknode.com/pricing)   
**Insert Transaction History**    
We use QuickNode to retrieve BTC transaction details for confirming transactions status at the time of inserting transaction history.    
When we insert transactions into our history, some of them are not found from QuickNode. In such cases, we check BlockCypher. If the transaction is found, we insert it into our history otherwise, we decline it.  
**Reason for using QuickNode **   
Due to the limited request rate of BlockCypher, as mentioned above, all request rates are consumed when used for the confirmation of inserting transaction history. Therefore, we utilize QuickNode for this purpose.   
## Enhancing Reliability with Dual Sources
By using both BlockCypher and QuickNode, we make sure our transaction history is reliable and complete, keeping our records accurate and current all the time.    
# Moralis   

**Fetching NFTs from Moralis**  
We utilize Moralis to fetch NFTs (Non-Fungible Tokens) associated with a specific wallet address. By querying Moralis's NFT API endpoint, we retrieve detailed information about NFTs, including their attributes and metadata.   
**Syncing Supported Tokens address with Moralis Streams**  
To keep our application updated with the latest token address, we sync supported tokens address with Moralis streams. This involves configuring Moralis stream settings with relevant token information, such as contract addresses.  
