# Context Diagram

![auctionSyst-context](https://user-images.githubusercontent.com/9325365/169178940-82b3e8de-9ec0-4492-858a-da7572622639.png)



| External Entity | Role | Rational |
|------------------|------|----------|
| UI Device | Presents an interface allowing Users to interact with the system. This is specifically a desktop computer or mobile computing system that runs a browser application through which users access the auction system. | All use cases except **_Close Auction_** involves users interaction with the system. |
| Data Store | Persist user and auction data. | User information should be retained to support use cases **_Sign In_**, **_Sign Out_**, **_Create Account_**, **_Update Account_**, **_Deactivate Account_**. Auction (including Bid) information should be retained to support use cases **_Browse Auction Catalog_**, **_Place Bid_**, **_Create Auction_**, **_Close Auction_**. |
| Email Server |Ensures the communication of email using protocols including SMTP.  | Email notifications are sent to users as part of use cases **_Deactivate Account_**, **_Close Auction_**. | 
| Credit Processor |Processes users credit card payments.  | Use cases **_Close Auction_**, **_Update Account_** involve processing of users credit card payments.|