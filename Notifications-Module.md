# How It Works   
Our system uses Firebase Cloud Messaging (FCM) to send notifications. Here's how the process works.   
## User registration   
During the user registration, we collect the Firebase Cloud Messaging (FCM) token from the frontend. This token is unique to each device.   
## Storing FCM tokens   
The collected FCM tokens are securely stored in our database, and associated with the respective user accounts.   
## Sending notifications   
When a notification needs to be sent, our system retrieves the relevant FCM tokens from the database.   
Using Firebase, we then notify all specified devices associated with the users.   
# Transaction Notifications  
Our system manages and sends notifications to users based on the status of their transactions. Users are notified twice for each transaction, once when the transaction status is **pending** and again when the transaction status is **confirmed**. The detailed process is as follows.   
## Pending transaction notification   
* When a transaction status is marked as **pending**, a notification is created with details about the transaction.
* This notification is then sent to the related users and saved in the database.
## Confirmed transaction notification   
* When the transaction status changes to **confirmed**, a new notification content is created reflecting the changed status and details about the transaction.
* The existing notification content in the database is replaced with this new content.
* The notification is then sent to the related users.
# Mpower Notifications   
Our system manages and sends users five types of notifications based on their orders' status. Notifications are sent at various stages of the order process, ensuring users are informed in real time. These notifications are saved in the database to maintain a persistent record. Below is the detailed process:   
## Order awaiting confirmation alert   
**Message:** Your order has been received and is currently awaiting confirmation from the blockchain network.   
**Trigger:** Sent when the order is initially received and is awaiting blockchain confirmation.   
## Order payment confirmed alert   
**Message:** Your transaction has been confirmed. The order will be processed and delivered within 24 hours.   
**Trigger:** Sent when the payment for the order is confirmed by the blockchain.   
## Order confirmed alert   
**Message:** Your order has been completed successfully. You can visit MPower history for further details.   
**Trigger:** Sent when the order is successfully completed.     
## Order failed alert   
**Message:** We regret to inform you that your order has failed. Your payment will be refunded shortly.   
**Trigger:** Sent when the order fails at any stage.    
## Order refund alert
**Message:** Your payment has been refunded. The amount will be credited back to your crypto wallet soon.    
**Trigger:** Sent when the refund process for a failed order is initiated.    
# Get Notifications  
Our system provides an API to get user-specific and promotional notifications.   
**Identification of notifications**   
If the notification scope is set to **Global**, it indicates that the notification is promotional. Conversely, if the scope is **Individual**, it signifies a direct notification.   
**Promotional notification**  
If a user ID is not included in the promotional notification, it means that the notification is still unread by that specific user. Once the user reads the promotional message, and the frontend request is received at the backend to update the notification status, their user ID is added to the userIds array of the promotional notification.  
**Individual notification**   
For individual notifications, we identify them based on the status of the **isRead** field   
* If **isRead** is set to **true**, it means the user has read the notification.   
* If **isRead** is set to **false**, it means the user has not read the notification yet.  
**API:**  
```
{{baseUrl}}/notifications/
```
**Method:** GET  
**Params**   
```
id: number, //optional
isRead: boolean //optional
```
**Response**  
```
{
    "message": "Notifications",
    "data": {
        "notifications": [
            {
                "id": 2597,
                "title": "Notification Title",
                "content": "This notification is being sent for testing process only",
                "isRead": false,
                "scope": "Global",
                "userIds": null,
                "createdAt": "2024-06-03T08:14:50.716Z"
            },
            {
                "id": 3,
                "title": "Transaction notification",
                "content": "You have received 3,000 USDC with transaction status PENDING on chain Ethereum to 0x30ad323136e7bd732cdbd7662e0bb9ff430c4afc wallet",
                "isRead": true,
                "scope": "Individual",
                "userIds": [
                    "4916817854"
                ],
                "createdAt": "2024-05-30T23:51:51.797Z"
            }
        ]
    },
    "status": 200
}
```
# Update Notifications Status  
Our system provides an API to update notifications status.     
**API**  
```
{{baseUrl}}/notifications/
```
**Method:** PUT  
**Request Body**  
```
{
    "ids":[3,2552]
}
```
**Response**  
```
{
    "message": "Notifications status updated successfully",
    "data": {
        "notifications": [
            {
                "id": 3,
                "title": "Transaction notification",
                "content": "You have received 3,000 USDC with transaction status PENDING on chain Ethereum to 0x30ad323136e7bd732cdbd7662e0bb9ff430c4afc wallet",
                "notificationHash": "287d0ba0d53afc2c0e67ae706dc64a830a5a32aae2a00a76e04ed88e83c66546",
                "isRead": true,
                "scope": "Individual",
                "masterPubKey": "0b6f07c81173e5b4bd431f83e989c3601f33d0b30be2cfe558b8f7a97dc18270",
                "userIds": [
                    "4916817854"
                ],
                "createdAt": "2024-05-30T23:51:51.797Z",
                "updatedAt": "2024-06-04T05:16:33.918Z"
            },
            {
                "id": 2552,
                "title": "Mpower Order Alert",
                "content": "Your transaction has been confirmed. The order will be processed and delivered within 24 hours",
                "notificationHash": "0e2bc600043d638226ba72446c8705af0296f22c883bf7ca45af6c43f426fcd6",
                "isRead": true,
                "scope": "Individual",
                "masterPubKey": "0b6f07c81173e5b4bd431f83e989c3601f33d0b30be2cfe558b8f7a97dc18270",
                "userIds": [
                    "4916817854"
                ],
                "createdAt": "2024-06-03T06:53:26.767Z",
                "updatedAt": "2024-06-04T05:16:33.918Z"
            }
        ]
    },
    "status": 200
}
```
# Send Notification Globally  
Our system provides an API for administrators to send promotional notifications to all users.  
**API**    
```
{{baseUrl}}/notifications/admin/send
```
**Method:** POST  
**Request body**  
```
{
    "title":"Notification Title",
    "content":"This notification is being sent for the testing process only"
}
```
**Response**  
```
{
    "message": "Notification sent successfully",
    "data": {},
    "status": 200
}
```