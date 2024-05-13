# Blockcypher  
We've chosen BlockCypher as our trusted solution for handling Bitcoin transactions in our application.  
* **Robust Infrastructure:** BlockCypher offers a robust infrastructure ensuring reliable and stable processing of Bitcoin transactions.  
* **Comprehensive APIs:** BlockCypher's APIs cover a wide range of functionalities including transaction creation, monitoring, and retrieval of transaction details. 
## Utilizing BlockCypher for Bitcoin Transaction Management in Our Application
We've integrated BlockCypher into our application to manage Bitcoin transactions efficiently and securely, particularly focusing on three key areas: failure order refunds, payment confirmation, and transaction history management.  
## Failure Order Refunds  
We utilize Blockcypher APIs for Bitcoin (BTC) refunds in the event of order failures. Throughout this process, we employ various APIs, including those for checking wallet balances, estimating gas fees, and creating and sending transactions. Following a successful transaction, we proceed to confirm its status using Blockcypher API to determine whether it was successful or not.  
## Payment Confirmation  
We also support BTC payments for Sahal pre-orders. In the event of a successful order, we utilize the Blockcypher API for payment confirmation. Payment confirmation is verified through a cron job, ensuring that confirmations are equal to or greater than 6.  
# QuickNood  
QuickNode provides comprehensive transaction data, including block confirmations, transaction IDs (TXIDs), inputs, outputs, and timestamps, enabling developers to gain valuable insights into Bitcoin transactions.  
## Transaction History Management  
Maintaining a comprehensive record of transaction history is vital for transparency and accountability. With QuickNood, we can retrieve detailed transaction data, including block confirmations, to update transaction statuses accurately.  
## Handling Missing Transactions
When we insert transactions into our history, some of them are not found using QuickNode. In such cases, we check BlockCypher. If the transaction is found, we insert it into our history; otherwise, we decline it.
## Enhancing Reliability with Dual Sources
By leveraging both BlockCypher and QuickNode, we enhance the reliability and completeness of our transaction history management, ensuring that our records are accurate and up-to-date at all times.  
# Moralis  
By leveraging Moralis in our application, we streamline blockchain integration and enhance our application's functionality with features such as NFT retrieval and real-time event synchronization. Moralis's managed infrastructure, comprehensive features, and ease of use empower us to build powerful blockchain-powered applications efficiently and effectively.  

**Fetching NFTs from Moralis**
We utilize Moralis to fetch NFTs (Non-Fungible Tokens) associated with a specific wallet address. By querying Moralis's NFT API endpoint, we retrieve detailed information about NFTs, including their attributes and metadata.  

**Syncing Supported Tokens with Moralis Streams**  
To keep our application updated with the latest token transfer events, we sync supported tokens with Moralis streams. This involves configuring Moralis stream settings with relevant token information, such as contract addresses and event topics.  

**Retrieving Moralis Supported EVM Tokens**  
We retrieve a list of EVM-compatible tokens supported by Moralis, filtering them based on chains supported by our application. This ensures that we only sync tokens supported by both Moralis and our application.  

**Configuring Moralis Stream**  
We generate a Moralis stream configuration object tailored to our application's requirements, including event topics and token filters. This configuration is used to subscribe to relevant blockchain events and update our application in real-time.
