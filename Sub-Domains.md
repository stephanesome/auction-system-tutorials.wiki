# Sub Domains

| Sub-Domain | Type | Description | Rationale |
|------------|------|-------------|-----------|
| Auction | Core | Concepts related to auctions. Captures the information associated to auctions and processes including bidding as closing of auctions. | Creating an managing auctions is the main objective of the system. This domain mainly supports use cases: **_Create Auction_**, **_Place Bid_**, **_Close Auction_**, **_Browse Auction Catalog_**. These are the highest-prioritized use cases.|
| User | Generic | Concepts related to the users and their roles. Responsible for the registration of users, role allocation to users, signing in, signing of,...| Many systems register and manage users. It is likely that reusable solutions exist for this aspect of the application. This domain mainly supports use cases: **_Create Account_**, **_Sign In_**, **_Sign Out_**, **_Update Account_**, **_Deactivate Account_**.|
| Item | Support | Concepts related to items. Provides support for browsing and search based on  specific product category.| This domain mainly supports use cases: **_Create Auction_**, **_Browse Auction Catalog_**.|