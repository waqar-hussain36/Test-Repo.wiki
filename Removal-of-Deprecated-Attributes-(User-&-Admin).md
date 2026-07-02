**Changelog — Removal of Deprecated Code (User & Admin)**

All deprecated and unused code segments have been identified and removed to improve project maintainability, reduce technical debt, and ensure cleaner, more efficient future development. This update includes the removal of outdated methods, unused modules, and legacy logic that is no longer required.

**Date:** 01-07-2026

The document is split into two parts. The **User** part (at the top) lists all user-facing APIs module-wise, and the **Admin** part (below) lists all admin APIs module-wise.
                         
# User                         
                         
## User                         
### User Registration.                         
This endpoint was deprecated and is not further available.                         
**Method:** POST                         
**API:** `{{baseUrl}}/user/register`.                         
                         
### User And Bulk Wallet Registration With Addresses                         
**Method:** POST                         
**API:** `{{baseUrl}}/user/bulk/register`.                         
**Following deprecated attributes have been removed from the bulk register payload**                         
* `version`                         
* `isForUpdate`                         
* `legacyMasterPubKey` // will be removed from the usersWalletsInfo array of objects                         
                         
**Use the most recent response (previously fetched via version 2).**                         
                         
### Bulk Wallet Registration With Addresses                         
**Method:** POST                         
**API:** `{{baseUrl}}/user/bulk/register/wallet`.                         
**Following deprecated attributes have been removed from the bulk register payload**                         
* `legacyMasterPubKey` // will be removed from the usersWalletsInfo array of objects                         
                         
### Logout User                         
**Method:** POST                         
**API:** `{{baseUrl}}/user/logout`.                         
**Following deprecated attributes have been removed from the payload**                         
* `version`                         
* `walletAddresses` // replaced with **walletAddressInfo**                                                 
                         
### Notification Toggle.                         
**Method:** PUT                         
**API:** `{{baseUrl}}/user/toggleNotification`.                         
**Following deprecated attributes have been removed from the payload**                         
* `version`                         
                         
**Following deprecated attributes have been removed from the response**                         
* `deviceId`, `masterPubKey`, `cosmosPublicKey`, `deviceType`, `fcmToken`, `isBlocked`, `pushNotification`, `callSecret`, `phoneNum`, `email`, `isPhoneNumVerified`, `isEmailVerified`, `isPhone2faEnabled`, `isEmail2faEnabled`, `userApp`, `lastActiveTimestamp`, `socialLoginId` // these raw `User` entity fields are replaced by the equivalent fields already returned under `userDeviceId` / `userWalletId`          

**Use the most recent response (previously fetched via version 2).**                         
                         
### Submit Ambassador Request.                         
**Method:** POST                         
**API:** `{{baseUrl}}/user/ambassador/request`.                         
**Following deprecated attributes have been removed from the payload**                         
* `version`                         
                         
**Following deprecated attributes have been removed from the response**                         
* `userWallet` // ambassador request is now always linked via `userAccountId`                         
                         
**Use the most recent response (previously fetched via version 2).**                         
                         
### Get Ambassador Request.                         
**Method:** GET                         
**API:** `{{baseUrl}}/user/ambassador/request`.                         
**Following deprecated attributes have been removed from the payload**                         
* `version`                         
                         
**Following deprecated attributes have been removed from the response**                         
* `userWalletId` (top-level) and `userWallet` (per ambassador request) // replaced with **userAccountId**                         
* `commissionRate` // removed from the nested `userAccountId` object, replaced by `referralLevels`                         
                         
**Use the most recent response (previously fetched via version 2).**                         
                         
### Get Referral Stats.                         
**Method:** GET                         
**API:** `{{baseUrl}}/user/referral/stats`.                         
**Following deprecated attributes have been removed from the payload**                         
* `version`                         
                         
**Following deprecated attributes have been removed from the response**                         
* `masterPubKey` // referred users are now identified only by a truncated `userAccountId`; the legacy wallet-based referral chain (`UserWallet.referralCode` / `referredBy` / `commissionRate`) has been fully retired                         
                         
**Use the most recent response (previously fetched via version 2).**                                               
                         
### Attach Email and Enable 2FA.                         
This endpoint was deprecated and is not further available.                         
**Method:** POST                         
**API:** `{{baseUrl}}/user/set/email`.                         
                         
### Attach Phone Number and Enable 2FA.                         
This endpoint was deprecated and is not further available.                         
**Method:** POST                         
**API:** `{{baseUrl}}/user/phone/number`.                         
                         
### Verify Two-Factor Authentication (2FA) by Code.                         
This endpoint was deprecated and is not further available.                         
**Method:** POST                         
**API:** `{{baseUrl}}/user/2fa/verification`.                         
                         
### Verify Phone Two-Factor Authentication (2FA) Code.                         
This endpoint was deprecated and is not further available.                         
**Method:** POST                         
**API:** `{{baseUrl}}/user/2fa/phone/verification`.                         
                         
### User Login.                         
This endpoint was deprecated and is not further available.                         
**Method:** POST                         
**API:** `{{baseUrl}}/user/login`.                         
                         
### Toggle Email Two-Factor Authentication.                         
This endpoint was deprecated and is not further available.                         
**Method:** PUT                         
**API:** `{{baseUrl}}/user/email/2fa/toggle`.                         
                         
### Toggle Phone Two-Factor Authentication.                         
This endpoint was deprecated and is not further available.                         
**Method:** PUT                         
**API:** `{{baseUrl}}/user/phone/2fa/toggle`.                         
                         
### Add Contact.                         
This endpoint was deprecated and is not further available.                         
**Method:** POST                         
**API:** `{{baseUrl}}/user/add/contact`.                         
                         
### Add Contact.                         
This endpoint was deprecated and is not further available.                         
**Method:** POST                         
**API:** `{{baseUrl}}/user/contact/add`.                         
                         
### Update Contact Detail.                         
This endpoint was deprecated and is not further available.                         
**Method:** PUT                         
**API:** `{{baseUrl}}/user/rename/contact`.                         
                         
### Update Contact Detail.                         
This endpoint was deprecated and is not further available.                         
**Method:** PUT                         
**API:** `{{baseUrl}}/user/contact/update`.                         
                         
### Delete Contact.                         
This endpoint was deprecated and is not further available.                         
**Method:** DELETE                         
**API:** `{{baseUrl}}/user/remove/contact`.                         
                         
### Get Contacts.                         
This endpoint was deprecated and is not further available.                         
**Method:** GET                         
**API:** `{{baseUrl}}/user/contacts`.                         
                         
### Send SBT Notification to User.                         
This endpoint was deprecated and is not further available.                         
**Method:** POST                         
**API:** `{{baseUrl}}/user/sendSbtNotification`.                         
                         
## User Token.                         
### Enable Token.                         
**Method:** POST                         
**API:** `{{baseUrl}}/user/token/enable`.                         
**Following deprecated attributes have been removed from the payload**                         
* `version`                         
                         
### Enable Bulk Token.                         
**Method:** POST                         
**API:** `{{baseUrl}}/user/token/bulk/enable`.                         
**Following deprecated attributes have been removed from the payload**                         
* `version`                         
                         
### Disable Token.                         
**Method:** PUT                         
**API:** `{{baseUrl}}/user/token/disable`.                         
**Following deprecated attributes have been removed from the payload**                         
* `version`                         
                         
### Toggle Favorite Token.                         
**Method:** PUT                         
**API:** `{{baseUrl}}/user/token/favourite`.                         
**Following deprecated attributes have been removed from the payload**                         
* `version`                         
                         
### Get User Enabled Tokens.                         
**Method:** GET                         
**API:** `{{baseUrl}}/user/token`.                         
**Following deprecated attributes have been removed from the payload**                         
* `version`                         
* `walletAddress`          // replaced with walletsInfo                         
* `walletAddresses`        // replaced with walletsInfo                         
* callSecret             // will be removed from the **walletsInfo** array of objects                         
                         
**Use the most recent response (previously fetched via version 4).**                         
                         
### Get User Custom Tokens.                         
**Method:** GET                         
**API:** `{{baseUrl}}/user/token/custom`.                         
**Following deprecated attributes have been removed from the payload**                         
* `version`                         
* `walletAddresses`         // replaced with walletInfo                         
                         
**Use the most recent response (previously fetched via version 2).**                         
                         
## Supported Token.                         
### Get System Supported Tokens.                         
**Method:** GET                         
**API:** `{{baseUrl}}/supported/tokens`.                         
**Following deprecated attributes have been removed from the payload**                         
* `blockChain`               // replaced with blockChains                         
* `enabledForReloadly`                         
* `enabledForMpower`         // enabledForReloadly and enabledForMpower are replaced with isEnabledForMrhbStore                         
* `version`         
**Following deprecated attributes have been removed from the response**        
* `enabledForReloadly`                         
* `enabledForMpower`         // enabledForReloadly and enabledForMpower are replaced with isEnabledForMrhbStore                       
                         
**Use the most recent response (previously fetched via version 3).**                                    

## Supported Chains.                                                  
### Get Supported Chains for Wallet.                                     
**Method:** GET                                               
**API:** `{{baseUrl}}/supported/chains/wallet`.                                          
**Following deprecated attributes have been removed from the payload**                                      
* `version`                                              
     
**Use the most recent response (previously fetched via version 2).**                                                            

## Supported Addresses.                         
### Add Public Addresses.                         
This endpoint was deprecated and is not further available. Please use the alternative endpoint: `{{baseUrl}}/user/bulk/register/wallet`.                         
**Method:** POST                         
**API:** `{{baseUrl}}/supported/addresses/add`.    // will be removed                         
                         
### Get NFTs.                         
**Method:** GET                         
**API:** `{{baseUrl}}/supported/addresses/nfts`.                         
**Following deprecated attributes have been removed from the payload**                         
* `version`                         
* `walletAddresses`            // replaced with walletsInfo                         
* `address`                    // replaced with walletsInfo                         
                         
## Transaction History.                         
### Insert Btc Transaction History.                         
This endpoint was deprecated and is not further available. Please use the alternative endpoint: `{{baseUrl}}/transaction/history/bulk/insert`.                         
**Method:** POST                         
**API:** `{{baseUrl}}/transaction/history/btc/insert`.                         
                         
### Insert Transaction History.                         
This endpoint was deprecated and is not further available. Please use the alternative endpoint: `{{baseUrl}}/transaction/history/bulk/insert`.                         
**Method:** POST                         
**API:** `{{baseUrl}}/transaction/history/insert`.                         
                         
### Insert Bulk Transactions.                         
**Method:** POST                         
**API:** `{{baseUrl}}/transaction/history/bulk/insert`.                         
**Following deprecated attributes have been removed from the payload**                         
* `tokenAddress`                         
* `blockChain`                         
* `walletAddress`                         
* letsExcSwapId          // inside each `bulkTxns[]` item, replaced with `swapId`                         
                         
### Get Transaction History.                         
**Method:** PUT                         
**API:** `{{baseUrl}}/transaction/history`.                         
**Following deprecated attributes have been removed from the payload**                         
* `version`                         
* `tokenAddress`      // replaced with tokenAddr                         
* `walletAddress`     // replaced with walletAddresses                         
* `contactAddresses`  // replaced with contactAddressesInfo                         
                         
**Following deprecated attributes have been removed from the response**                         
* `letsExcSwapId`  // replaced with `swapId`                         
                         
## Notifications.                         
### Get Notifications.                         
**Method:** GET                         
**API:** `{{baseUrl}}/notifications`.                         
**Following deprecated attributes have been removed from the payload**                         
* `version`        

**Following deprecated attributes have been removed from the response**                         
* `userIds` // individual notifications are now filtered by `userAccountId` only; global notifications track read state via `userDeviceIds`                         

**Following attributes are now returned in the response**                         
* `userDeviceIds` // array of user device IDs that have read a global notification; `null` for unread or individual-scoped notifications                         
* `rawContent` // raw HTML content of the notification; `null` when not set                         

**Use the most recent response (previously fetched via version 2).**                  
                         
### Update Notification.                         
**Method:** PUT                         
**API:** `{{baseUrl}}/notifications`.                         
**Following deprecated attributes have been removed from the payload**                         
* `version`                         

**Following deprecated attributes have been removed from the response**                         
* `userIds`, `userWalletId`, `masterPubKey`                         

 **Use the most recent response (previously fetched via version 2).**                                  

## Swap.                         
### Get Transaction Data.                         
**Method:** GET                         
**API:** `{{baseUrl}}/swap/transactions`.                         
**Following deprecated attributes have been removed from the payload**                         
* `version`                         
* payload    // replaced with routesId                         
                         
## Coinformance.                         
### Update Portfolio.                         
**Method:** PUT                         
**API:** `{{baseUrl}}/coinformance/portfolios/update`.                         
**Following deprecated attributes have been removed from the payload**                         
* `version`                         
                         
**Use the most recent response (previously fetched via version 2).**                         
                         
### Delete Portfolio.                         
**Method:** DELETE                         
**API:** `{{baseUrl}}/coinformance/portfolios/delete`.                         
**Following deprecated attributes have been removed from the payload**                         
* `version`                         
                         
**Use the most recent response (previously fetched via version 2).**                         
                         
### Get All Portfolios.                         
**Method:** GET                         
**API:** `{{baseUrl}}/coinformance/portfolios/all`.                         
**Following deprecated attributes have been removed from the payload**                         
* `version`                         
                         
**Use the most recent response (previously fetched via version 2).**                         
                         
### Portfolio Trades.                         
**Method:** GET                         
**API:** `{{baseUrl}}/coinformance/portfolios/trades`.                         
**Following deprecated attributes have been removed from the payload**                         
* `version`                         
                         
**Use the most recent response (previously fetched via version 2).**                         
                         
### Portfolio API.                         
**Method:** POST                         
**API:** `{{baseUrl}}/coinformance/portfolios/api`.                         
                         
**Following deprecated attributes have been removed from the payload**                         
* `version`                         
                         
**Use the most recent response (previously fetched via version 2).**                         
                         
### Portfolio Pay txs.                         
**Method:** POST                         
**API:** `{{baseUrl}}/coinformance/portfolios/pay/txs`.                         
**Following deprecated attributes have been removed from the payload**                         
* `version`                         
                         
**Use the most recent response (previously fetched via version 2).**                         
                         
### Portfolio Pay.                         
**Method:** POST                         
**API:** `{{baseUrl}}/coinformance/portfolios/pay`.                         
**Following deprecated attributes have been removed from the payload**                         
* `version`                         
                         
**Use the most recent response (previously fetched via version 2).**                         
                         
### Portfolio Pay Done.                         
**Method:** POST                         
**API:** `{{baseUrl}}/coinformance/portfolios/pay/done`.                         
**Following deprecated attributes have been removed from the payload**                         
* `version`                         
                         
**Use the most recent response (previously fetched via version 2).**                         
                         
## Revenue.                         
### Get wallet earning history.                         
**Method:** GET                         
**API:** `{{baseUrl}}/revenue/earning/history`.                         
**Following deprecated attributes have been removed from the payload**                         
* `version`                         
                         
**Following deprecated attributes have been removed from the response**                         
* `userWalletId` // removed from each earning balance entry, replaced by **userAccountId**                         
                         
**Use the most recent response (previously fetched via version 2).**                         
                         
### Earning Withdrawal Request.                         
**Method:** POST                         
**API:** `{{baseUrl}}/revenue/earning/withdrawal/request`.                         
**Following deprecated attributes have been removed from the payload**                         
* `version`                         
                         
### Get Referral Leaderboard.                         
**Method:** GET                         
**API:** `{{baseUrl}}/revenue/leaderboard`.                         
**Following deprecated attributes have been removed from the payload**                         
* `version`                         
                         
**Use the most recent response (previously fetched via version 2).**                         
                         
## Sub-Organizations.                         
### Get Sub-Organizations User Wallets.                         
This endpoint was deprecated and is not further available. Please use the alternative endpoint: `{{baseUrl}}/sub/orgs/user/accounts`                         
**Method:** GET                         
**API:** `{{baseUrl}}/sub/orgs/user/wallets`.                         
                         
### Get Sub-Organization Revenue List.                         
**Method:** GET                         
**API:** `{{baseUrl}}/sub/orgs/revenue`.                         
**Following deprecated attributes have been removed from the payload**                         
* `version`                         
* `userWalletId`  // replaced with **userAccountId**                         
                         
**Following deprecated attributes have been removed from the response**                         
* `commissionRate` // removed from each listed user account, replaced by `referralLevels`                         
                         
### Get Sub-Organization Earnings Graph Data.                         
**Method:** GET                         
**API:** `{{baseUrl}}/sub/orgs/earnings/graph`.                         
**Following deprecated attributes have been removed from the payload**                         
* `userWalletId` // replaced with **userAccountId**                         
                         
## Sahal Info.                         
### Get Sahal Info.                         
**Method:** GET                         
**API:** `{{baseUrl}}/sahalinfo`.                         
**Following deprecated attributes have been removed from the response**                         
* `emplifaiUrl`       // moved in the sahalDocUrls with the attribute name emplifaiGuide                         
* `zakatCalc`         // moved zakatCalc related info in the sahalGiveConfig                         
                         
## MRHB-Store.                         
### Get Supported Countries.                         
This endpoint was deprecated and is not further available. Please use the alternative endpoint: `{{baseUrl}}/geo/countries`.                         
**Method:** GET                         
**API:** `{{baseUrl}}/mrhb/store/countries`. // will be removed                         
                         
### Get Supported Regions.                         
This endpoint was deprecated and is not further available. Please use the alternative endpoint: `{{baseUrl}}/geo/regions`.                         
**Method:** GET                         
**API:** `{{baseUrl}}/mrhb/store/regions`.  // will be removed                         
                         
### Get Esim Orders History.                         
**Method:** GET                         
**API:** `{{baseUrl}}/store/esim/order`.                         
**Following deprecated attributes have been removed from the response, all other fields remain unchanged.**                         
* `masterPubKey`                         
* `userWalletId` // the associated store order is now identified only by **userAccountId**                         
                         
### Get Gift Card Orders History.                         
**Method:** GET                         
**API:** `{{baseUrl}}/store/gift/card/order`.                         
**Following deprecated attributes have been removed from the response, all other fields remain unchanged.**                         
* `masterPubKey`                         
* `userWalletId` // the associated store order is now identified only by **userAccountId**                         
                         
### Get Operator Orders History.                         
**Method:** GET                         
**API:** `{{baseUrl}}/store/operator/order`.                         
**Following deprecated attributes have been removed from the response, all other fields remain unchanged.**                         
* `masterPubKey`                         
* `userWalletId` // the associated store order is now identified only by **userAccountId**                         
                         
### Get Order Transactions.                         
**Method:** GET                         
**API:** `{{baseUrl}}/mrhb/store/order`.                         
**Following deprecated attributes have been removed from the response, all other fields remain unchanged.**                         
* `masterPubKey`                         
* `userWalletId` // orders are now identified only by **userAccountId**                         
                         
## Esim.                         
### Get Esim Supported Countries.                         
This endpoint was deprecated and is not further available.                         
**Method:** GET                         
**API:** `{{baseUrl}}/esim/countries`.                         
                         
### Get Esim Supported Regions.                         
This endpoint was deprecated and is not further available.                         
**Method:** GET                         
**API:** `{{baseUrl}}/esim/regions`.                         
                         
### Get Esim Packages.                         
This endpoint was deprecated and is not further available.                         
**Method:** GET                         
**API:** `{{baseUrl}}/esim/packages`.                         
                         
### Get Esim Orders History.                         
This endpoint was deprecated and is not further available.                         
**Method:** GET                         
**API:** `{{baseUrl}}/esim/orders/history`.                         
                         
### Place a Pre-Order for Esim.                         
This endpoint was deprecated and is not further available.                         
**Method:** POST                         
**API:** `{{baseUrl}}/esim/purchase/package`.                         
                         
### Update Order Payment Info.                         
This endpoint was deprecated and is not further available.                         
**Method:** PUT                         
**API:** `{{baseUrl}}/esim/order/update`.                         
                         
### Update Pre-Order Request.                         
This endpoint was deprecated and is not further available.                         
**Method:** PUT                         
**API:** `{{baseUrl}}/esim/preorder`.                         
                         
### Check Device Compatibility.                         
This endpoint was deprecated and is not further available.                         
**Method:** GET                         
**API:** `{{baseUrl}}/esim/device/compatible`.                         
                         
### Get Esim Supported Networks.                         
This endpoint was deprecated and is not further available.                         
**Method:** GET                         
**API:** `{{baseUrl}}/esim/network/coverage`.                         
                         
## Reloadly.                         
### Get Receiver Wallets.                         
This endpoint was deprecated and is not further available.                         
**Method:** GET                         
**API:** `{{baseUrl}}/reloadly/receiver/wallets`.                         
                         
### Get Countries.                         
This endpoint was deprecated and is not further available.                         
**Method:** POST                         
**API:** `{{baseUrl}}/reloadly/countries`.                         
                         
### Get Order Transactions.                         
This endpoint was deprecated and is not further available.                         
**Method:** GET                         
**API:** `{{baseUrl}}/reloadly/order/txs`.                         
**Following deprecated attributes have been removed from the payload**                         
* `walletAddr`                         
                         
### Get Reloadly Products.                         
This endpoint was deprecated and is not further available.                         
**Method:** POST                         
**API:** `{{baseUrl}}/reloadly/products`.                         
                         
### Get Reloadly Operators.                         
This endpoint was deprecated and is not further available.                         
**Method:** POST                         
**API:** `{{baseUrl}}/reloadly/operators`.                         
                         
### Redeem Gift Card.                         
This endpoint was deprecated and is not further available.                         
**Method:** POST                         
**API:** `{{baseUrl}}/reloadly/gift/redeem`.                         
                         
### Place Order.                         
This endpoint was deprecated and is not further available.                         
**Method:** POST                         
**API:** `{{baseUrl}}/reloadly/place/order`.                         
                         
### Place a Pre-Order for Airtime or Gift Cards.                         
This endpoint was deprecated and is not further available.                         
**Method:** POST                         
**API:** `{{baseUrl}}/reloadly/request/order`.                         
                         
### Update Sahal Order Payment Info.                         
This endpoint was deprecated and is not further available.                         
**Method:** PUT                         
**API:** `{{baseUrl}}/reloadly/order/update`.                         
                         
### Update Pre-Order Request.                         
This endpoint was deprecated and is not further available.                         
**Method:** PUT                         
**API:** `{{baseUrl}}/reloadly/preorder`.                         
                         
### Validate Phone Number.                         
This endpoint was deprecated and is not further available.                         
**Method:** POST                         
**API:** `{{baseUrl}}/reloadly/validate/phone/number`.                         
                         
### Reloadly Webhook to Update Order Status.                         
This endpoint was deprecated and is not further available.                         
**Method:** POST                         
**API:** `{{baseUrl}}/reloadly/order/webhook`.                         
                         
### Get Product Categories for Gift Cards.                         
This endpoint was deprecated and is not further available.                         
**Method:** GET                         
**API:** `{{baseUrl}}/reloadly/product/categories`.                         
                         
## Gate.                         
### Gate Order Status.                         
This endpoint was deprecated and is not further available.                         
**Method:** POST                         
**API:** `{{baseUrl}}/mpower/gate/order/status`.                         
                         
# Admin                         
                         
## Data Sync Utilities.                         
These were one-time, admin-only endpoints used to backfill `userAccountId` (and other account-based fields) onto records that previously only carried the deprecated wallet-based identifiers. Now that the deprecated entity fields listed throughout this document have been removed, these sync jobs no longer have any legacy data left to migrate, so the endpoints have been removed entirely.                         
                         
### Sync User Wallets (User → UserWallet).                         
This endpoint was deprecated and is not further available.                         
**Method:** GET                         
**API:** `{{baseUrl}}/user/sync/wallet`.                         
                         
### Sync Users With Accounts (User → UserDevice).                         
This endpoint was deprecated and is not further available.                         
**Method:** POST                         
**API:** `{{baseUrl}}/user/sync/account`.                         
                         
### Sync User Accounts With Wallet Referral Accounts.                         
This endpoint was deprecated and is not further available.                         
**Method:** POST                         
**API:** `{{baseUrl}}/user/sync/referrals`.                         
                         
### Sync User Country With Devices/Accounts.                         
This endpoint was deprecated and is not further available.                         
**Method:** POST                         
**API:** `{{baseUrl}}/user/sync/country`.                         
                         
### Sync User Tokens With Accounts.                         
This endpoint was deprecated and is not further available.                         
**Method:** POST                         
**API:** `{{baseUrl}}/user/token/sync/account`.                         
                         
### Sync Wallets With Accounts (Revenue, EarningBalance, EarningWithdrawalRequest, SubOrgBalance, AmbassadorRequest, StoreOrder, Notifications, PortId, Esims).                         
This endpoint was deprecated and is not further available.                         
**Method:** POST                         
**API:** `{{baseUrl}}/revenue/sync/wallet/accounts`.                         
                         
### Sync User Wallets With Notifications.                         
This endpoint was deprecated and is not further available.                         
**Method:** GET                         
**API:** `{{baseUrl}}/notifications/sync/wallet`.                         
                         
### Sync User Wallets With Store Orders.                         
This endpoint was deprecated and is not further available.                         
**Method:** GET                         
**API:** `{{baseUrl}}/mrhb/store/sync/wallet`.                         
                         
### Sync User Wallets With Coinformance Portfolios.                         
This endpoint was deprecated and is not further available.                         
**Method:** GET                         
**API:** `{{baseUrl}}/coinformance/sync/wallet`.                         
                         
## User                         
### List Ambassador Requests.                         
**Method:** GET                         
**API:** `{{baseUrl}}/admin/ambassador/request`.                         
**Following deprecated attributes have been removed from the payload**                         
* `version`                         
                         
**Following deprecated attributes have been removed from the response**                         
* `commissionRate` // removed from the nested `userAccountId` object, replaced by `referralLevels`                         
                         
**Use the most recent response (previously fetched via version 2).**                         
                         
### List User Wallets.                         
This endpoint was deprecated and is not further available. Please use the alternative endpoint: `{{baseUrl}}/admin/user/accounts`.                         
**Method:** GET                         
**API:** `{{baseUrl}}/admin/user/wallets`.                         
                         
### Mark Referral As Ambassador.                         
This endpoint was deprecated and is not further available. Please use the alternative endpoint: `{{baseUrl}}/admin/account/ambassador`.                         
**Method:** PUT                         
**API:** `{{baseUrl}}/admin/wallet/ambassador`.                         
                         
### Get Active Users.                         
This endpoint was deprecated and is not further available. Please use the alternative endpoint: `{{baseUrl}}/admin/active/users/account`.                         
**Method:** GET                         
**API:** `{{baseUrl}}/admin/active/users`.                         
                         
## Revenue.                         
### List Revenue Entries.                         
**Method:** GET                         
**API:** `{{baseUrl}}/admin/revenue/list`.                         
**Following deprecated attributes have been removed from the payload**                         
* `version`                         
* `userWalletId` and replaced with **userAccountId**                         
                         
**Following deprecated attributes have been removed from the response**                         
* `userWalletId` // removed from the revenue entry, its nested `earningBalance`, and its nested `subOrgBalance`, replaced by **userAccountId**                         
* `commissionRate` // removed from every nested `userAccountId` object, replaced by `referralLevels`                         
                         
**Use the most recent response (previously fetched via version 2).**                         
                         
### Get Revenue Statistics.                         
**Method:** GET                         
**API:** `{{baseUrl}}/admin/revenue/stats`.                         
**Following deprecated attributes have been removed from the payload**                         
* `version`                         
* `userWalletId`  // replaced with **userAccountId**                         
                         
### List Withdrawal Requests.                         
**Method:** GET                         
**API:** `{{baseUrl}}/admin/revenue/withdrawal/requests`.                         
**Following deprecated attributes have been removed from the payload**                         
* `version`                         
* `userWalletId` // replaced with **userAccountId**                         
                         
**Use the most recent response (previously fetched via version 2).**                         
                         
## Sahal Info.                         
### Update Sahal Info.                         
**Method:** PUT                         
**API:** `{{baseUrl}}/sahalinfo`.                         
**Following deprecated attributes have been removed from the payload**                         
* `emplifaiUrl`                         
                         
**Following deprecated attributes have been removed from the response**                         
* `emplifaiUrl`       // moved in the sahalDocUrls with the attribute name emplifaiGuide                         
* `zakatCalc`         // moved zakatCalc related info in the sahalGiveConfig                         
                         
## Supported Chains.                         
### Get Supported Chains.                         
**Method:** GET                         
**API:** `{{baseUrl}}/admin/supported/chains`.                         
**Following deprecated attributes have been removed from the response**                         
* `isEnabledForReloadly`                         
                         
## MRHB-Store.                         
### Get Supported Countries.                         
This endpoint was deprecated and is not further available. Please use the alternative endpoint: `{{baseUrl}}/admin/geo/countries`.                         
**Method:** GET                         
**API:** `{{baseUrl}}/admin/store/country`.                         
                         
### Get Supported Regions.                         
This endpoint was deprecated and is not further available. Please use the alternative endpoint: `{{baseUrl}}/admin/geo/regions`.                         
**Method:** GET                         
**API:** `{{baseUrl}}/admin/store/region`.                         
                         
### Enable/Disable Country.                         
This endpoint was deprecated and is not further available. Please use the alternative endpoint: `{{baseUrl}}/admin/geo/country/enable/toggle`.                         
**Method:** PUT                         
**API:** `{{baseUrl}}/admin/store/country/toggle`.                         
                         
### Get Order Transactions.                         
**Method:** GET                         
**API:** `{{baseUrl}}/admin/store/order`.                         
**Following deprecated attributes have been removed from the response, all other fields remain unchanged.**                         
* `masterPubKey`                         
* `userWalletId` // orders are now identified only by **userAccountId**                         
                         
## Esim.                         
### Get Esim Supported Countries.                         
This endpoint was deprecated and is not further available.                         
**Method:** GET                         
**API:** `{{baseUrl}}/admin/esim/countries`.                         
                         
### Get Esim Supported Regions.                         
This endpoint was deprecated and is not further available.                         
**Method:** GET                         
**API:** `{{baseUrl}}/admin/esim/regions`.                         
                         
### Get Esim Packages.                         
This endpoint was deprecated and is not further available.                         
**Method:** GET                         
**API:** `{{baseUrl}}/admin/esim/packages`.                         
                         
### Get Esims.                         
This endpoint was deprecated and is not further available.                         
**Method:** GET                         
**API:** `{{baseUrl}}/admin/esim/esims`.                         
                         
### Get Esim Orders History.                         
This endpoint was deprecated and is not further available.                         
**Method:** GET                         
**API:** `{{baseUrl}}/admin/esim/orders`.                         
                         
### Country Enable/Disable Toggle.                         
This endpoint was deprecated and is not further available.                         
**Method:** PUT                         
**API:** `{{baseUrl}}/admin/esim/country/enable/toggle`.                         
                         
### Update Esim Package.                         
This endpoint was deprecated and is not further available.                         
**Method:** PUT                         
**API:** `{{baseUrl}}/admin/esim/package`.                         
                         
### Resolve Esim Orders.                         
This endpoint was deprecated and is not further available.                         
**Method:** PUT                         
**API:** `{{baseUrl}}/admin/esim/resolve/order`.                         
                         
### Set Refund Hash for Esim Orders.                         
This endpoint was deprecated and is not further available.                         
**Method:** PUT                         
**API:** `{{baseUrl}}/admin/esim/sahal/refund`.                         
                         
### Refresh Glosim Countries.                         
This endpoint was deprecated and is not further available.                         
**Method:** PUT                         
**API:** `{{baseUrl}}/admin/esim/refresh/glosim/countries`.                         
                         
### Refresh Glosim Regions.                         
This endpoint was deprecated and is not further available.                         
**Method:** PUT                         
**API:** `{{baseUrl}}/admin/esim/refresh/glosim/regions`.                         
                         
### Refresh Glosim Local Packages.                         
This endpoint was deprecated and is not further available.                         
**Method:** PUT                         
**API:** `{{baseUrl}}/admin/esim/refresh/glosim/local/packages`.                         
                         
### Refresh Glosim Global Packages.                         
This endpoint was deprecated and is not further available.                         
**Method:** PUT                         
**API:** `{{baseUrl}}/admin/esim/refresh/glosim/global/packages`.                         
                         
### Refresh Glosim Regional Packages.                         
This endpoint was deprecated and is not further available.                         
**Method:** PUT                         
**API:** `{{baseUrl}}/admin/esim/refresh/glosim/regional/packages`.                         
                         
### Retry Order.                         
This endpoint was deprecated and is not further available.                         
**Method:** PUT                         
**API:** `{{baseUrl}}/admin/esim/retry/order`.                         
                         
### Miniapp Refund.                         
This endpoint was deprecated and is not further available.                         
**Method:** POST                         
**API:** `{{baseUrl}}/admin/esim/miniapp/refund`.                         
                         
## Reloadly.                         
### Get Reloadly Products.                         
This endpoint was deprecated and is not further available.                         
**Method:** GET                         
**API:** `{{baseUrl}}/admin/reloadly/products`.                         
                         
### Get Reloadly Operators.                         
This endpoint was deprecated and is not further available.                         
**Method:** GET                         
**API:** `{{baseUrl}}/admin/reloadly/operators`.                         
                         
### Get Reloadly orders.                         
This endpoint was deprecated and is not further available.                         
**Method:** GET                         
**API:** `{{baseUrl}}/admin/reloadly/orders`.                         
                         
### Update Reloadly Products.                         
This endpoint was deprecated and is not further available.                         
**Method:** PUT                         
**API:** `{{baseUrl}}/admin/reloadly/product`.                         
                         
### Update Reloadly Operator.                         
This endpoint was deprecated and is not further available.                         
**Method:** PUT                         
**API:** `{{baseUrl}}/admin/reloadly/operator`.                         
                         
### Resolve Reloadly Orders.                         
This endpoint was deprecated and is not further available.                         
**Method:** PUT                         
**API:** `{{baseUrl}}/admin/reloadly/resolve/order`.                         
                         
### Set Refund Hash for Reloadly Orders.                         
This endpoint was deprecated and is not further available.                         
**Method:** PUT                         
**API:** `{{baseUrl}}/admin/reloadly/refund`.                         
                         
### Refresh Reloadly Products.                         
This endpoint was deprecated and is not further available.                         
**Method:** PUT                         
**API:** `{{baseUrl}}/admin/reloadly/refresh/products`.                         
                         
### Refresh Reloadly Operators.                         
This endpoint was deprecated and is not further available.                         
**Method:** PUT                         
**API:** `{{baseUrl}}/admin/reloadly/refresh/operators`.                         
                         
### Refresh Reloadly Countries.                         
This endpoint was deprecated and is not further available.                         
**Method:** PUT                         
**API:** `{{baseUrl}}/admin/reloadly/refresh/countries`.                         
                         
### Items Enable/Disable Toggle.                         
This endpoint was deprecated and is not further available.                         
**Method:** PUT                         
**API:** `{{baseUrl}}/admin/reloadly/resouces/enable/toggle`.                         
                         
### Get Refund Contracts.                         
This endpoint was deprecated and is not further available.                         
**Method:** GET                         
**API:** `{{baseUrl}}/admin/reloadly/refund/contract`.                         
                         
### Retry Order.                         
This endpoint was deprecated and is not further available.                         
**Method:** PUT                         
**API:** `{{baseUrl}}/admin/reloadly/retry/order`.                         
                         
### Miniapp Refund.                         
This endpoint was deprecated and is not further available.                         
**Method:** POST                         
**API:** `{{baseUrl}}/admin/reloadly/miniapp/refund`.                         
                         
### Get Product Categories for Gift Cards.                         
This endpoint was deprecated and is not further available.                         
**Method:** GET                         
**API:** `{{baseUrl}}/admin/reloadly/product/categories`.                         
                         
### Redeem Gift Card.                         
This endpoint was deprecated and is not further available.                         
**Method:** GET                         
**API:** `{{baseUrl}}/admin/reloadly/gift/redeem`.                         
                         