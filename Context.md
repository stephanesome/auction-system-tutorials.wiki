# Context Diagram
![auctionSyst-context](https://user-images.githubusercontent.com/9325365/169156720-954398ae-396e-4442-8d8f-21c1602c7c5a.png)


| External Entity | Role | Rational |
|------------------|------|----------|
| UI Device | Presents an interface allowing Users to interact with the system. This is specifically a desktop computer or mobile computing system that runs a browser application through which users access the auction system. | All use cases except **_Close Auction_** involves users interaction with the system. |
| Data Store | Persist user and auction data. | User information should be retained to support use cases **_Sign In_**, **_Sign Out_**, **_Create Account_**, **_Update Account_**, **_Deactivate Account_**. Auction (including Bid) information should be retained to support use cases **_Browse Auction Catalog_**, **_Place Bid_**, **_Create Auction_**, **_Close Auction_**. |